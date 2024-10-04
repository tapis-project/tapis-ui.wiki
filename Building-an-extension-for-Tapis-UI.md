TapisUI comes furnished with a set of tools to aid developers in building extensions onto TapisUI. Each extension with their customizations will be rendered for all configured base urls in the core TapisUI deployment. **NOTE:** It is not necessary to build an extension if you are running a serverless deployment of TapisUI as you already have complete control to customize your fork as you see fit.

Extensions can be developed directly in TapisUI in the [packages](https://github.com/tapis-project/tapis-ui/tree/dev/packages) directory or as an external package directly installed in TapisUI core.

The how-to below will cover how to develop a package directly in TapisUI

## Getting Started
### 1. Clone or fork TapisUI
If you are cloning the repository, checkout and pull the `dev` branch, then cut a new branch from this for you extension following the pattern `feature/<MY_EXTENSION_NAME_HERE>`. Push this branch up to the repository. This will be merged into `dev` by one of the core developer of TapisUI later. Next, create draft PR [here](https://github.com/tapis-project/tapis-ui/pulls) that merges into the `dev` branch.
### 2. Create a directory for you package
Create a directory with the name of your extension in the [packages](https://github.com/tapis-project/tapis-ui/tree/dev/packages) directory  in the root of the project.
### 3. Prepare your package
Set up this directory as you would any package that you want to push up to the NPM registry. You can use the `icicle-tapisui-extension` package directory as a template for your extension. Ensure your `package.json` looks like the example below. **NOTE** Make sure to go through and replace the values as needed. You package must have a unique name. You will notice that there are already some dependencies and dev dependencies in the JSON below. Keep those values.

```json
{
  "name": "<YOUR_PACKAGE_NAME_HERE>",
  "version": "0.0.1",
  "description": "",
  "main": "./dist/index.js",
  "typings": "./dist/index.d.ts",
  "types": "./dist/index.d.ts",
  "scripts": {
    "clean": "rm -rf dist",
    "test": "echo \"Error: no test specified\" && exit 1",
    "push": "npm run build && npm publish --access public",
    "copy-files": "copyfiles -u 1 \"src/styles/**/*\" \"src/fonts/**/*\" \"src/**/*.scss\" \"src/index.css\" \"src/**/*.css\" \"src/**/*.module.css\" dist/",
    "build": "npm run clean && npx tsc --build ./tsconfig.json && npm run copy-files"
  },
  "repository": {
    "type": "git",
    "url": ""
  },
  "keywords": [
    "typescript",
    "tapisui"
  ],
  "author": "",
  "collaborators": [
    {
      "name": ""
    }
  ],
  "license": "ISC",
  "bugs": {
    "url": ""
  },
  "homepage": "",
  "dependencies": {
    "@tapis/tapis-typescript": "^0.0.51",
    "@tapis/tapisui-extensions-core": "file:../tapisui-extensions-core",
    "@tapis/tapisui-common": "file:../tapisui-common",
    "@tapis/tapisui-hooks": "file:../tapisui-hooks",
    "copyfiles": "^2.4.1",
    "react": "^18.3.1"
  },
  "devDependencies": {
    "@types/node": "^18.19.33",
    "typescript": "^4.9.5",
    "@tapis/tapisui-extension-devtools": "file:../tapisui-extension-devtools",
    "sass": "^1.77.6"
  }
}
```

