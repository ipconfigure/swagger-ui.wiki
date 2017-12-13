## Getting Started

This project requires Node 6.  Check this with `node -v`.  Our other products with Node 4. We use nvm to manage both node versions in parallel.

 - Install nvm.  Instructions are here: `https://github.com/creationix/nvm`
 - `nvm install v6.10.3`
 - `nvm use v6.10.3`
 - When you are done, check your node versions with `nvm ls` and switch back to your Node 4 version.  `nvm use v4.8.3`

Now for the obvious bit:

 - Clone this repository

Workflow looks like this:

 - Make your changes
 - Build with `npm run build`
 - Test by moving a copy of orchid_swagger.yaml in the dist directory and running http-server in the dist directory.

## Branding
 - Replace "@IPC_BRAND_APP_NAME@" 🡺 "My Cool VMS" in `dist/index.html`.
 - Add the `dist/favicon.png` asset.
