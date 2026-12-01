# CI/CD Practical Guide (GitHub Actions)

A hands-on walkthrough to see CI/CD actually run. Takes about 20 minutes.

## What you will learn

- **CI (Continuous Integration):** every time you push code, tests run automatically.
- **CD (Continuous Deployment):** if tests pass, the app is deployed automatically.

## What you need

- A free GitHub account
- Git installed
- Node.js installed (https://nodejs.org)

Check your setup:

```bash
git --version
node --version
```

---

## Part 1: Create a tiny project

### Step 1: Make a folder and initialize it

```bash
mkdir cicd-demo
cd cicd-demo
git init
npm init -y
```

### Step 2: Create a simple function

Create a file called `math.js`:

```js
function add(a, b) {
  return a + b;
}

module.exports = add;
```

### Step 3: Create a test

Create a file called `math.test.js`:

```js
const add = require("./math");

test("adds 2 + 3 to equal 5", () => {
  expect(add(2, 3)).toBe(5);
});
```

### Step 4: Install Jest (test tool) and set the test command

```bash
npm install --save-dev jest
```

Open `package.json` and change the `scripts` section to:

```json
"scripts": {
  "test": "jest"
}
```

### Step 5: Run the test locally

```bash
npm test
```

You should see the test **pass**. 

---

## Part 2: Create the CI pipeline

### Step 6: Create the workflow file

Create this folder and file exactly:

```
.github/workflows/ci.yml
```

Paste this inside:

```yaml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Get the code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test
```

**What this means in plain words:**

| Part | Meaning |
|------|---------|
| `on: push` | Run whenever code is pushed |
| `runs-on` | Use a fresh Linux machine from GitHub |
| `steps` | The list of things to do, in order |

### Step 7: Add a .gitignore

Create a file called `.gitignore` with this line:

```
node_modules
```

---

## Part 3: Push to GitHub and watch it run

### Step 8: Create an empty repository on GitHub

1. Go to https://github.com/new
2. Name it `cicd-demo`
3. Do **not** add a README
4. Click **Create repository**

### Step 9: Push your code

Replace `YOUR-USERNAME` with your GitHub username:

```bash
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/cicd-demo.git
git push -u origin main
```

### Step 10: Watch the pipeline

1. Open your repo on GitHub
2. Click the **Actions** tab
3. Click the running workflow ("CI Pipeline")
4. Click the `test` job to see each step live

A green check means CI passed. That's CI working.

---

## Part 4: See a failure (important!)

### Step 11: Break the code on purpose

Edit `math.js`:

```js
function add(a, b) {
  return a - b;   // bug!
}
```

Push it:

```bash
git add .
git commit -m "introduce bug"
git push
```

### Step 12: Watch it fail

Go to the **Actions** tab again. You'll see a red X. Click it and read the error in the "Run tests" step.

This is the whole point of CI: **bad code gets caught automatically.**

### Step 13: Fix it

Change `a - b` back to `a + b`, then:

```bash
git add .
git commit -m "fix bug"
git push
```

It turns green again.

---

## Part 5: Add CD (automatic deployment)

We'll deploy a simple web page to **GitHub Pages**, but only if tests pass.

### Step 14: Create a web page

Create `index.html`:

```html
<!DOCTYPE html>
<html>
  <body>
    <h1>Hello from my CI/CD pipeline!</h1>
    <p>Version 1</p>
  </body>
</html>
```

### Step 15: Enable GitHub Pages

1. In your repo go to **Settings → Pages**
2. Under **Source**, choose **GitHub Actions**

### Step 16: Replace the workflow with CI + CD

Replace everything in `.github/workflows/ci.yml` with:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm install
      - run: npm test

  deploy:
    needs: test            # only runs if tests pass
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: .
      - id: deployment
        uses: actions/deploy-pages@v4
```

The key line is `needs: test`. It means **deploy waits for test, and is skipped if test fails.**

### Step 17: Push and watch

```bash
git add .
git commit -m "add deployment"
git push
```

In the **Actions** tab you'll see two jobs: `test` then `deploy`.

### Step 18: Open your live site

When deploy finishes, click the URL shown in the deploy job. It looks like:

```
https://YOUR-USERNAME.github.io/cicd-demo/
```

---

## Part 6: See the full cycle

1. Edit `index.html` and change `Version 1` to `Version 2`
2. Run:

```bash
git add .
git commit -m "update to version 2"
git push
```

3. Watch the pipeline run in **Actions**
4. Refresh your live site. It now says **Version 2**, and you never deployed manually.

That is CI/CD.

---

## Quick summary

```
You push code
     |
     v
 Tests run (CI)
     |
  pass? --- no ---> Pipeline stops, you get a red X
     |
    yes
     v
 Auto deploy (CD)
     |
     v
 Live website updated
```

## Common problems

| Problem | Fix |
|---------|-----|
| No workflow shows in Actions | Check the file path is exactly `.github/workflows/ci.yml` |
| `npm test` fails with "jest not found" | Run `npm install` and make sure the `scripts` section is correct |
| Push rejected | Check the remote URL with `git remote -v` |
| Deploy job fails on permissions | Confirm Pages source is set to **GitHub Actions** (Step 15) |
| Pages URL gives 404 | Wait 1-2 minutes after the first deploy |

## Next ideas to try

- Add a second test
- Add a linting step (`npx eslint .`)
- Make the pipeline run on pull requests only for testing
- Add a build status badge to a README