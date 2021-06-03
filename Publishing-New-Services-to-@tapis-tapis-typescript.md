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

