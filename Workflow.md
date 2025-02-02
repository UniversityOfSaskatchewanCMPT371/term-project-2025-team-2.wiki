## Table of Contents  
- [CI Overview](#ci-overview)  
- [Structure](#structure)  
  - [Workflow Triggers](#workflow-triggers)  
- [Jobs](#jobs)  
  - [Job 1: Build](#job-1-build)  
  - [Job 2: Build-Docker](#job-2-build-docker)  
  - [Job 3: Deploy](#job-3-deploy)  
- [Improvements for Later](#improvements-for-later)  

---

# CI Documentation
## CI Overview
This Github action workflow currently automates the process of building, linting, and testing this application. It ensures quality by linting the code (using Eslint), formatting the code, testing the code by using the Qunit browser runner and building the project.

## Structure
### Workflow triggers
This workflow runs on the following triggers
* **Pushing to the main branch:** Whenever changes are pushed to the main branch, the workflow will run.
* **Pull request events to the main branch** Whenever a pull request is opened or targets the main branch, the workflow runs.
* **Manually triggering:** This workflow can be triggered manually through the Github actions tab.

## CI Jobs
### CI Job 1: **build**
This job is responsible for building the app and linting the given code.
* **Runs on:** windows-latest
* **Steps:**
    * **Checkout code:** Ensures code is available for the build process.
    * **Set up Node.js:** Configures the correct version of Node.js (18 and 20).
    * **Install dependencies:** runs `npm install` to install packages.
    * **Lint with Eslint:** Executes `npm run lint`, this runs Eslint to check for issues in the code.
    * **Validate Directory:** List the contents of test directory to make sure that the directory is populated for testing.
    * **Install PlayWright Browsers:** Installs Playwright browsers to be used for testing.
    * **Run browser test:** Runs `npm run test:browser` to run run_browser_test.js which uses Playwright and Qunit for testing.
    * **Build:** Executes npm run build to compile the app and prepare it for deployment.

### CI Job 2: **build-docker**
This job is responsible for building a docker image for this app
* **Runs on**: ubuntu-latest
* **Steps:**
    * **Checkout code:** Ensures code is available for the build process.
    * **Build docker image:** Executes `docker build -t dicom-app .` to build a docker image.
    * **Run docker container:** Executes `docker run -d -p 80:80 dicom-app` for testing.

# Deploy Documentation
## Deploy Overview
This action workflow is responsible for building the project and using peaceiris to deploy to GitHub pages.

## Structure
### Workflow triggers
This workflow runs on the following triggers
* **Pushing to the main branch:** Whenever changes are pushed to the main branch, the workflow will run.

### deploy Job 1: **build**
This job is responsible for building the app and populating the dist directory.
* **Runs on:** ubuntu-latest
* **Steps:**
    * **Checkout code:** Ensures code is available for the build process.
    * **Set up Node.js:** Configures the correct version of Node.js (18 and 20).
    * **Install dependencies:** runs `npm install` to install packages.
    * **Build:** Executes npm run build to compile the app and prepare it for deployment.
    * **List files in dist:** List the contents of dist directory to make sure that the directory is populated for deployment (might remove).

### Deploy Job 2: **deploy**
This job deploys the build onto Github pages
* **Runs on:** ubuntu-latest
* **Steps:**
    * **Checkout code:** Ensures code is available for the build process.
    * **Download dist artifact:** Downloads the dist artifact to be used in Github pages
    * **List the files in directory (for verification) & List contents of dist (for verification):** Verification steps to ensure the proper files are downloaded.
    * **Deploy to github pages:** Uses peaceiris/actions-gh-pages@v3 to deploy the contents of the dist directory to Github pages.

# Playwright Documentation
## Playwright Overview
This action workflow is responsible for testing using playwright's built-in runner.

### Playwright Job 1: **test**
This job is responsible for testing the project using playwright.
* **Runs on:** ubuntu-latest
* **Steps:**
    * **Checkout code:** Ensures code is available for the build process.
    * **Install dependencies:** runs `npm ci` to install packages.
    * **Install PlayWright Browsers:** Installs Playwright browsers to be used for testing.
    * **Run playwright tests:** runs playwright tests with `npx playwright test`.


## Improvements for later
* **Run Prettier only on changed files:** Configuring prettier to run only on changed files.
* **Include Code Coverage Analysis:** Add tools like jest with coverage reports to track code coverage metrics and identify untested areas.

