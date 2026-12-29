# duotail-docs
Documentation for duotail.com

## Commands
Inside that directory, you can run several commands:

`npm ci`
Installs the exact dependencies from `package-lock.json` without modifying it. Run this before building. Use `npm install <package>` only when adding or updating a dependency.

> **Warning:** Do not run `npm audit fix --force`, even though `npm ci` suggests it. It can downgrade Docusaurus to an older version (3.7.0 as of December 2026) to clear audit warnings. To fix them, upgrade all `@docusaurus/*` packages together to a newer release instead.

`npm start`
Starts the development server.

`npm run build`
Bundles your website into static files for production.

`npm run serve`
Serves the built website locally.

`npm run deploy`
Publishes the website to GitHub pages.

