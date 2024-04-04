# Publishing New Services to `@tapis/tapis-typescript`

Currently, services such as `@tapis/tapis-typescript-systems` must be published individually before they can be included in the main `@tapis/tapis-typescript` npm package. This document describes a general workflow for this process:

0. Create an issue and branch
0. [Build and run the tapis-typescript container locally](#0-build-and-run-the-tapis-typescript-container-locally)
1. [Update the OpenAPI spec and service](#1-update-the-openapi-spec-and-service)
2. [Add the package to `@tapis/tapis-typescript` via file reference](#2-add-the-package-to-tapistapis-typescript-via-file-reference)
3. [Add the service to `@tapis/tapis-typescript`](#3-add-the-service-to-tapistapis-typescript)
4. [Write unit tests](#4-write-unit-tests)
5. [Write end to end tests](#5-write-end-to-end-tests)
6. [Prepare the service for publication](#6-prepare-the-service-for-publication)
7. [Publish the service to npm](#7-publish-the-service-to-npm)
8. [Change the `@tapis/tapis-typescript` file reference to an npm package reference](#8-change-the-tapistapis-typescript-file-reference-to-an-npm-package-reference)
9. [Publish `@tapis/tapis-typescript`](#9-publish-tapistapis-typescript)
10. [Write sample code](#10-write-sample-code)
11. [Make a PR request](#11-make-a-pr-request)

## 0. Build and run the tapis-typescript container locally

- From the tapis-typescript projects root directory, run `./build.sh` to build the container, then `./run.sh` to run it.

- Once the container has started, run `npm install` to install the dependencies inside of the container


**NOTE:** Running the tapis-typescript container ensures that the dependencies required to modify this library do not make their way into your local environment

## 1. Update the OpenAPI spec and service

The OpenAPI spec for each service is frequently updated. To insure that the generated service confirms to the latest spec, please do the following:

- Create a directory for the service in the `services` directory. Ex. For the Files API: `services/files`
- Add an empty `transformed_spec.yml` in the `services/<service_name>` directory
- Copy of the contents of the API spec file from [the live docs](https://tapis-project.github.io/live-docs/) to the `spec.yml` file in the  corresponding `services/<service_name>` directory.
- From the project root directory, run the generator with `./generate.sh <service_name>`
- Commit these changes to the repo
- Rebuild the services locally for development with `./build-services.sh`. The built services will not be committed to the repo, but are important for developing unit tests, integration tests and example code.

## 2. Add the package to `@tapis/tapis-typescript` via file reference

First, make sure that the service is built locally. You can run `./build-services.sh` to recursively build all services locally, or within the service directory you can run `npm run build` to selectively build it. This will create a `dist` folder within the service. `dist` folders are automatically ignored for checkin.

Next, add the service to [`package.json` in the `tapis-typescript` directory](https://github.com/tapis-project/tapis-typescript/blob/main/tapis-typescript/package.json). Find the `dependencies` dictionary and add it as a file reference. For example:

```
  ...
  "dependencies": {
    "@tapis/tapis-typescript-authenticator": "^0.0.1",
    "@tapis/tapis-typescript-systems": "^0.0.1",
    "@tapis/tapis-typescript-tenants": "^0.0.1",
    "@tapis/tapis-typescript-files": "file:../gen/files"
  },
  ...
```

Finally, inside the `tapis-typescript` directory run `npm install`. This should update the [`package-lock.json`] file. You can see an example of the results of this step in [commit 4e65c40](https://github.com/tapis-project/tapis-typescript/commit/4e65c40f92144af3dce312a270469982c027f18c).

## 3. Add the service to `@tapis/tapis-typescript`

The service can now be enabled in the [`index.ts` file in `tapis-typescript`](https://github.com/tapis-project/tapis-typescript/blob/main/tapis-typescript/src/index.ts). You can see how to do this in [commit 9de9e42](https://github.com/tapis-project/tapis-typescript/commit/9de9e42edc53e93c3df24e432b63f3ecef4c692f).

## 4. Write unit tests

Basic tests need to be added to [`tapis-typescript.spec.ts`](https://github.com/tapis-project/tapis-typescript/blob/main/tapis-typescript/tests/tapis-typescript.spec.ts). These tests only confirm that the service can be successfully imported into `tapis-typescript`, and that each of the APIs within the service are present. To run them, run `npm run test` from within the [`tapis-typescript`](https://github.com/tapis-project/tapis-typescript/tree/main/tapis-typescript) subdirectory. To see an example of this, refer to [commit eb52159](https://github.com/tapis-project/tapis-typescript/commit/eb521593a04dc81f687827ea06abc979c33e3326).

## 5. Write end to end tests

This is perhaps the most complicated step in publishing a service. E2E tests insure that the generated API performs as expected.

**If there are any issues that arise due to OpenAPI spec problems, those should be identified here and fixed before publishing.**

### Set up E2E testing environment

The `tapis-typescript` directory has a sample end to end environment file called [`e2e.env.sample`](https://github.com/tapis-project/tapis-typescript/blob/main/tapis-typescript/e2e.env.sample). This should be copied to a file called `e2e.env` in the same directory. This file is ignored by git and will not be committed. The settings should be altered to use a known, working test tenant and user account. (The `https://dev.develop.tapis.io` tenant is only accessible by VPN.)

Once you have configured this file, make sure that existing E2E tests pass by running `npm run e2e` in the `tapis-typescript` directory. All tests should pass.

### Create a new E2E test for the service

Create a new E2E test in the [`tapis-typescript/e2e` directory](https://github.com/tapis-project/tapis-typescript/tree/main/tapis-typescript/e2e). New tests can be patterned from this [commit of `files.spec.ts`](https://github.com/tapis-project/tapis-typescript/commit/1a4eb4fe95f2a146698763fb30bfcbc9855eb490). These tests should at a minimum perform retrieval operations. A few things to note about the tests:

- The [`before`](https://github.com/tapis-project/tapis-typescript/commit/1a4eb4fe95f2a146698763fb30bfcbc9855eb490#diff-f51c4ccbafdc83c247fddb93123cb88719ffa7f69ab5ef48e3c65b693ef2dd5eR16) test hook allows the entire set of tests to acquire a TAPIS token asynchronously and configure the API to use the token
- The [`try catch`](https://github.com/tapis-project/tapis-typescript/commit/1a4eb4fe95f2a146698763fb30bfcbc9855eb490#diff-f51c4ccbafdc83c247fddb93123cb88719ffa7f69ab5ef48e3c65b693ef2dd5eR39) block that wraps the tests allows any API errors to be caught and asynchronously decoded and output before being rethrown. If the error is not decoded, Jest will print `Error: the response {"size":0,"timeout":0} was thrown, throw an Error :)` instead of the API error response

## 6. Prepare the service for publication

Before publishing the service, the version number in the generator configuration must be set and then the service must be re-generated.

### Setting the Generator Configuration Version Number

All services should start at version `0.0.1`. This is done by setting the version number in the corresponding [`configs` file](https://github.com/tapis-project/tapis-typescript/tree/main/services/files/config.json). **NPM does not allow republishing of a previously published version, nor does it allow reducing version numbers**.

### Regenerating the Service

Rather than editing the `package.json` for a service manually, please use the `generate.sh` script for a specific service. This will run the `openapi-generator-cli` for that service. For example, to generate a the `@tapis/tapis-typescript-files` service, run `generate.sh files`. To see the effects of the script, reference [commit b522f6c
](https://github.com/tapis-project/tapis-typescript/commit/b522f6c04751c95b80738d0c82b19ba7702e0f31)

## 7. Publish the service to npm

**This is not reversible.** 

You can publish the individual service by going into its subdirectory in [`gen`](https://github.com/tapis-project/tapis-typescript/tree/main/gen) folder and running `npm publish --access public`. This will publish the service's package to NPM. You can see an example of the [published Files service on NPM](https://www.npmjs.com/package/@tapis/tapis-typescript-files).

## 8. Change the `@tapis/tapis-typescript` file reference to an npm package reference

You can now replace the temporary `file:` package reference for your service in the [`tapis-typescript/package.json`](https://github.com/tapis-project/tapis-typescript/blob/main/tapis-typescript/package.json) file to a matching version number. (See [commit 37e7dfd line 30](https://github.com/tapis-project/tapis-typescript/commit/37e7dfd6cde7053f2bf68ce3ef89d4a0f43daedd#diff-ba58c530d0fa749acfe0dd0c8bb02fb3c404004d64f38d526ffc4607ad94865cL30)) In addition, you should bump up the version of the `@tapis/tapis-typescript` package. (See [commit 37e7dfd line 3](https://github.com/tapis-project/tapis-typescript/commit/37e7dfd6cde7053f2bf68ce3ef89d4a0f43daedd#diff-ba58c530d0fa749acfe0dd0c8bb02fb3c404004d64f38d526ffc4607ad94865cL3)) 

Run `npm install` to update its `package-lock.json`. **Re-Run your tests**. When all of these steps have done, you can push this commit to Github. 

## 9. Publish `@tapis/tapis-typescript`

**This is not reversible.** 

Publish the `@tapis/tapis-typescript` rollup package by running `npm publish --access public` from within the [`tapis-typescript` subdirectory](https://github.com/tapis-project/tapis-typescript/tree/main/tapis-typescript). You can view your [new published version on `npmjs.org`](https://www.npmjs.com/package/@tapis/tapis-typescript/v/0.0.5).

## 10. Write sample code

The [`example`](https://github.com/tapis-project/tapis-typescript/tree/main/example) directory contains an example node project that uses `@tapis/tapis-typescript`. It must be updated to include sample code of your service.

### Update the `@tapis/tapis-typescript` version

Change the version of `@tapis/tapis-typescript` in [`example/package.json`](https://github.com/tapis-project/tapis-typescript/commit/df493baf23fbcb78950e4cbdf1506b5adc7379b1#diff-a593fc14fdef41aaf092f774b92cb74bafeda3e9559f8ae4762374bf4af80c92L15) to your  newly published version of `@tapis/tapis-typescript`. Then run `npm install` to update the `package-lock.json` file. Commit and push these updates.

### Create a new service example

Add [example code](https://github.com/tapis-project/tapis-typescript/blob/task/TTS-13-publish-files-service/example/src/files.ts) for the new service. The code should perform a basic listing operation and will most likely look very similar to the end to end test for the service.

### Add an `npm run` command for your service

Add a new `npm run` command for the service in [`example/package.json](https://github.com/tapis-project/tapis-typescript/blob/main/example/package.json). An example can be found in [commmit 4ffbf04 line 10](https://github.com/tapis-project/tapis-typescript/commit/4ffbf0482d0b92fff0dbe5b3035da9bb8cbda741#diff-a593fc14fdef41aaf092f774b92cb74bafeda3e9559f8ae4762374bf4af80c92R10). To run your example, run the following:

- `npm run build` to rebuild the `dist` folder (which is .gitignored)
- `npm run <service>` to run the compiled example code

## 11. Make a PR request

Make a PR request for your new service branch. A reviewer should be able to pull your branch and run unit tests, e2e tests and example code.