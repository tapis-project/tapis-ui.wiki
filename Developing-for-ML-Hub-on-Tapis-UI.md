The notes below are also available on my [Notion notes](https://earthy-storm-959.notion.site/ML-Hub-19ad9c200adf463b97acdcff979ead3a)

## Dependencies
* Docker version 24.0.5 or above | [installation](https://docs.docker.com/engine/install/)
* Install [NVM](https://codedamn.com/news/nodejs/nvm-installation-setup-guide)
* Ensure you are using the appropriate version of Node + NPM, use `nvm` as below:
    1. `nvm install v22.2.0`
    2. `nvm use v22.2.0`

## Running ML Hub’s `hub` API

1. Choose how you want to have a copy of ML Hub’s models API docker image:
    <details markdown='1'><summary>Option 1: Build the image locally</summary>

        1. Ensure you have a copy of ML Hub’s `dev` branch repository in your local machine and have **Docker** installed and running
        2. Navigate to `hub` folder by running the command `cd ml-hub/hub` in your terminal
        3. Run the command `bash ./build.sh` to build the Hub API image

      </details>
    <details markdown='1'><summary>Option 2: Pull the latest image from docker hub</summary>

        1. Ensure **Docker** is installed and running
        2. Navigate to `hub` folder by running the command `cd ml-hub/hub` in your terminal
        3. Pull the latest image by running the command: `docker pull dhannywi/models-api`

      </details>
2. Once you have the latest version of the docker image, run the command `bash ./run.sh` to run the application using the container you just built, and you will get a message like below:
    
    ```bash
     * Serving Flask app 'app'
     * Debug mode: on
    WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
     * Running on all addresses (0.0.0.0)
     * Running on http://127.0.0.1:5000
     * Running on http://172.17.0.2:5000
    Press CTRL+C to quit
     * Restarting with stat
     * Debugger is active!
     * Debugger PIN: 138-753-431
    ```
    
    **Note:** you can check if the  API is indeed running by testing it on **Postman**
    
    - use the routes under `hub-test` collection to test the API if it is running locally
    - use the `MLhub-demo` collection if testing the API that is currently hosted on the tapis pods service

## Developing & running Tapis UI locally

1. On your local copy of the `tapis-ui` repository, pull the latest version of `dev`  branch by running the command `git pull origin dev`
2. Create a new git branch based on your task following naming convention of `task/TUI-<issue#>--<description>`  for example: `git checkout -b task/TUI-373--mlhub-inference-info`
3. If this is the **first time** you are running the project on the new `task` branch, follow the steps in sequence:
    <details markdown='1'><summary>Follow these steps first to prevent errors:</summary>

        1. To prevent errors delete `node_modules` and `dist` folders as well as `package-lock.json` file in each subfolders in the `lib` folder
        2. In the root `tapis-ui` folder, delete the `node_modules` folder and `package-lock.json` file
        3. Check the `/tmp` folder in your machine (use `cd /tmp` command to navigate) - if there is a `tapisui-extensions-core` folder there, use the command `rm -rf tapisui-extensions-core` to delete it
        4. Run the command  `npm run init-project`  from the root `tapis-ui` folder

        </details>
    <details markdown='1'><summary>Getting ML Hub development server running for Tapis UI:</summary>

        - Ensure you have the ML Hub API server running per the steps in the previous section (Running ML Hub’s `hub` API)
        - Navigate to `lib` > `tapis-hooks` > `src` > `ml-hub`   > `models` and change the contents of `basePath.ts` to the following:
            
            ```tsx
            const basePath = 'http://localhost:5000';
            
            export default basePath;
            ```
            
        - On your terminal,  run the command `cd lib/tapisui-hooks` to navigate to `lib` > `tapis-hooks`
        - From within the `tapis-hooks` directory, run the command `npm install` , followed by the command `npm run build` to rebuild `tapis-hooks`
        - On your terminal,  run the command `cd ../../` to navigate back to the `tapis-ui` root directory
        - In the root directory of `tapis-ui` run `npm install` followed by `npm run start`
        - TapisUI will open on http://localhost:3000/#/

        </details>
4. If you had previously ran the project in your machine (for your current `task` branch) by following the steps in #3
    - Use the command `npm install` followed by `npm run start`
    - If you did not encounter any errors so far, TapisUI will open on http://localhost:3000/#/

## Upgrading `@tapis/tapis-typescript` and `@tapis/tapis-typescript-mlhub-models` to the latest versions
- Change the version number of the npm packages in the `package.json` inside `lib` subdirectories of:
    * `tapisui-api`
    * `tapisui-hooks`
    * `tapisui-common`
- Change the version number of the npm packages in the `package.json` on the `tapis-ui` root directory
- Follow the same steps as outlined in "Developing & running Tapis UI locally"

<br><br>

**WARNING - Do this after you are done developing your feature for your current `task` branch and about to submit a PR Request:**

- Navigate to `lib` > `tapis-hooks` > `ml-hub`  > `src` >`models` and change the contents of `basePath.ts` to the following:
    
    ```tsx
    const basePath = 'https://hub.pods.tacc.tapis.io';
    
    export default basePath;
    ```
    
    - If you change this, ML Hub service WILL FAIL when the new development image is pushed
    - Navigate to `lib` > `tapis-hooks` in your terminal, and run the command `npm install` , followed by the command `npm run build` to rebuild `tapis-hooks`
    - In your terminal, navigate back to `tapis-ui` root directory and run `npm install` to reinstall the libraries
- Prior to submitting **Pull Request** run  the linter on the root directory of `tapis-ui`:  `npm run prettier` followed by an `npm run lint`
    - This step ensures that the Github tests on the PR will run smoothly

If the PR is approved & merged to `dev` branch, you can check https://tacc.develop.tapis.io/tapis-ui/#/ml-hub to see if the feature is working as expected