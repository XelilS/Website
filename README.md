# Assignment 1: Website Documentation

## Instructions for Accessing the Repository

1. Clone the repository from GitLab:
   Use the terminal or Git Bash and run the following command:
   ```bash
   git clone git@gitlab.lnu.se:1dv528/student/ks223rz/a1-website.git

2. Installing Linters and Dependencies
   Ensure you have Node.js installed. If not, download and install it from https://nodejs.org/.

   Install the necessary linters and dependencies by running the following command in the terminal or Git Bash:
   npm install --save-dev \
    htmlhint \
    stylelint \
    stylelint-config-recommended \
    eslint@8 \
    eslint-config-standard \
    eslint-plugin-import \
    eslint-plugin-jsdoc \
    eslint-plugin-promise \
    eslint-plugin-n \
    http-server \
    jsdoc \
    vite --legacy-peer-deps

3.  Downloading Configuration Files
    To set up the required configuration files, run the following commands:
    curl --silent --output .editorconfig https://gitlab.com/mikael-roos/html-css-js-dev/-/raw/main/.editorconfig
    curl --silent --output .gitignore https://gitlab.com/mikael-roos/html-css-js-dev/-/raw/main/.gitignore
    curl --silent --output .stylelintrc.js https://gitlab.com/mikael-roos/html-css-js-dev/-/raw/main/.stylelintrc.js
    curl --silent --output .eslintrc.js https://gitlab.com/mikael-roos/html-css-js-dev/-/raw/main/.eslintrc.js
    curl --silent --output .jsdoc.json https://gitlab.com/mikael-roos/html-css-js-dev/-/raw/main/.jsdoc.json
    curl --silent --output vite.config.js https://gitlab.com/mikael-roos/html-css-js-dev/-/raw/main/vite.config.js

4.  Running Linters and the Web Server
    Use the following commands to run the linters and test your code:

    Run all linters:
    npm run
    npm test

    run the server:
    npm run http-server (alternatively use the extension live-server for easier access.)

