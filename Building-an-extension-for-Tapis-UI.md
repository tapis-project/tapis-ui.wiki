TapisUI comes furnished with a set of tools to aid developers in building extensions onto TapisUI. Each extension with their customizations will be rendered for all configured base urls in the core TapisUI deployment. NOTE: It is not necessary to build extensions for serverless deployments of TapisUI as you have complete control to customize the core codebase of your fork as you see fit.

Extensions can be developed directly in TapisUI in the [packages](https://github.com/tapis-project/tapis-ui/tree/dev/packages) directory or as an external package directly installed in TapisUI core.

The how-to below will cover how to develop a package directly in TapisUI

## Getting Started
1. Clone or fork TapisUI
1. Create a directory with the name of your extension in the [packages](https://github.com/tapis-project/tapis-ui/tree/dev/packages) directory  in the root of the project.
1. Set up this directory as you would any package that you want to push up to the NPM registry. You can use the `icicle-tapisui-extension` directory as a template for your extension
1. `cd` into your packages directory.
1. Ensure that you have the following packages in your package.json.
1. 1. "@tapis/tapis-typescript": "^0.0.51" <- set this to the latest version of Tapis Typescript
    
    "@tapis/tapisui-extensions-core": "file:../tapisui-extensions-core",
    "@tapis/tapisui-common": "file:../tapisui-common",
    "@tapis/tapisui-hooks": "file:../tapisui-hooks",
