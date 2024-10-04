TapisUI comes furnished with a set of tools to aid developers in building extensions onto TapisUI. Each extension with their customizations will be rendered for all configured base urls in the core TapisUI deployment. NOTE: It is not necessary to build extensions for serverless deployments of TapisUI as you have complete control to customize the core codebase of your fork as you see fit.

Extensions can be developed directly in TapisUI in the [packages](https://github.com/tapis-project/tapis-ui/tree/dev/packages) directory or as an external package directly installed in TapisUI core.

The how-to below will cover how to develop a package directly in TapisUI

## Getting Started
1. Clone or fork TapisUI
1. Create a directory with the name of your extension in the [packages](https://github.com/tapis-project/tapis-ui/tree/dev/packages) directory  in the root of the project.
1. Set up this directory as you would any package that you want to push up to the NPM registry. You can use the `icicle-tapisui-extension` directory as a template for your extension
1. `cd` into your packages directory.
1. Use the template below for your `package.json`

***

   ```{
  "name": "@icicle/tapisui-extension",
  "version": "0.1.1",
  "description": "TapisUI extension configuration for ICICLE",
  "main": "./dist/index.js",
  "typings": "./dist/index.d.ts",
  "types": "./dist/index.d.ts",
  "scripts": {
    "clean": "rm -rf dist",
    "test": "echo \"Error: no test specified\" && exit 1",
    "push": "npm run build && npm publish --access public",
    "bundle": "npx ts-node src/bundle.ts",
    "copy-files": "copyfiles -u 1 \"src/styles/**/*\" \"src/fonts/**/*\" \"src/**/*.scss\" \"src/index.css\" \"src/**/*.css\" \"src/**/*.module.css\" dist/",
    "build": "npm run clean && npx tsc --build ./tsconfig.json && npm run copy-files"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/ICICLE-ai/tapisui-extension-icicle.git"
  },
  "keywords": [
    "typescript",
    "tapisui",
    "UT",
    "TACC",
    "CIC"
  ],
  "author": "Nathan Freeman",
  "collaborators": [
    {
      "name": "Christian Garcia"
    }
  ],
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/ICICLE-ai/tapisui-extension-icicle/issues"
  },
  "homepage": "https://github.com/ICICLE-ai/tapisui-extension-icicle#readme",
  "dependencies": {
    "@tapis/tapis-typescript": "^0.0.51",
    "@tapis/tapisui-extensions-core": "file:../tapisui-extensions-core",
    "@tapis/tapisui-common": "file:../tapisui-common",
    "@tapis/tapisui-hooks": "file:../tapisui-hooks",
    "copyfiles": "^2.4.1",
    "formik": "^2.2.9",
    "react-dom": "^18.3.1",
    "reactstrap": "^8.10.1",
    "react-router-dom": "^5.2.0",
    "react": "^18.3.1",
    "uuid": "^7.0.2",
    "yup": "^0.32.11"
  },
  "peerDependencies": {
    "@codemirror/lang-json": "^6.0.1",
    "@codemirror/lang-python": "^6.1.6",
    "@uiw/codemirror-theme-vscode": "^4.22.2",
    "@uiw/react-codemirror": "^4.19.7",
    "@uiw/react-textarea-code-editor": "^2.0.6"
  },
  "devDependencies": {
    "@types/node": "^18.19.33",
    "typescript": "^4.9.5",
    "@tapis/tapisui-extension-devtools": "file:../tapisui-extension-devtools",
    "sass": "^1.77.6"
  }
}```