### WIP

# Publishing New Services to `@tapis/tapis-typescript`

Currently, services such as `@tapis/tapis-typescript-systems` must be published individually before they can be included in the main `@tapis/tapis-typescript` npm package. This document describes a general workflow for this process:

0. Create an issue and branch
1. Add the package to `@tapis/tapis-typescript` via file reference
2. Write unit tests
3. Write end to end tests
4. Write sample code
5. Prepare the service for publication
6. Publish the service to npm
7. Change the `@tapis/tapis-typescript` file reference to an npm package reference
8. Publish `@tapis/tapis-typescript`

## 1. Add the package to `@tapis/tapis-typescript` via file reference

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

Finally, inside the `tapis-typescript` directory run `npm install`. This should update the [`package-lock.json`] file. You can see an example of the results of this step in [commit 0378b41](https://github.com/tapis-project/tapis-typescript/commit/0378b4109d3bf90ac8b881e73854862050983d7a).
