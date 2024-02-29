# TAPIS API Transformations

The following transformations are applied to the original TAPIS OpenAPI spec for generator compatibility and naming consistency

## Actors

- `/v3/actors/{actor_id}/executions/{execution_id}/results` tags set to `Executions`
- Schema `NewAlias` renamed to `ReqCreateAlias`
- Schema `NewActor` renamed to `ReqCreateActor`
- Schema `NewActorNonce` renamed to `ReqCreateNonce`
- Endpoints have had their response schemas expanded from `BasicResponse` discriminator with additional result property into new schemas following the naming pattern `Resp<Operation>'

## Apps

-  `/v3/apps/healthcheck` and `/v3/apps/readycheck` tags set to `Health`

## Authenticator

- Schema `NewClient` renamed to `ReqCreateClient`
- Schema `NewToken` renamed to `ReqCreateToken`
- **The response schema for `/v3/oauth2/tokens` has been altered to match the actual API end point. The schema is modeled on the `Tokens` service `NewTokenResponse` and `NewAccessTokenResponse` schemas.**
- Endpoints have had their response schemas expanded from `BasicResponse` discriminator with additional result property into new schemas following the naming pattern `Resp<Operation>'

## Files

No changes

## Meta

- All paths prefixed with `/v3`

## Jobs

- `/jobs/ready`, `/jobs/hello`, `/jobs/healthcheck` set tag to `Health`
- prepend all paths with `/v3`
- Remove `v3` at end of server url

## PGRest

- Schema `NewTable` renamed to `ReqCreateTable`
- Schema `NewCollectionItem` renamed to `ReqCreateInCollection`
- **Removed type restrictions from Schema `UpdateMultipleItemCollection.properties.where.properties.sub_value.properties.value`. The generator does not properly create types that observe `oneOf`.**
- Endpoints have had their response schemas expanded from `BasicResponse` discriminator with additional result property into new schemas following the naming pattern `Resp<Operation>'

## Pods

- All paths prefixed with `/v3`

## SK

No changes

## Streams

- `/v3/streams/hello`, `/v3/streams/ready` and `/v3/streams/healthcheck` set tag to `Health`
- Schema `NewProject` renamed to `ReqCreateProject`
- Schema `NewInstrument` renamed to `ReqCreateInstrument`
- Schema `NewSite` renamed to `ReqCreateSite`
- Schema `NewVariable` renamed to `ReqCreateVariable`
- Schema `NewMeasurement` renamed to `ReqCreateMeasurement`
- Schema `NewOntology` renamed to `ReqAddOntology`
- Schema `NewChannel` renamed to `ReqCreateChannel`
- Schema `NewTemplate` renamed to `ReqCreateTemplate`
- Endpoints have had their response schemas expanded from `BasicResponse` discriminator with additional result property into new schemas following the naming pattern `Resp<Operation>'

## Systems

No changes

## Tenants

- `/v3/tenants` tags set to `Tenants`
- Schema `NewLDAP` renamed to `ReqCreateLdap`
- Schema `NewTenant` renamed to `ReqCreateTenant`
- Schema `NewSite` renamed to `ReqCreateSite`
- Endpoints have had their response schemas expanded from `BasicResponse` discriminator with additional result property into new schemas following the naming pattern `Resp<Operation>'

## Tokens

- Schema `NewTokenRequest` renamed to `ReqCreateToken`
- Schema `NewTokenResponse` renamed to `Token`
- Schema `RefreshTokenRequest` renamed to `ReqRefreshToken`
- Endpoints have had their response schemas expanded from `BasicResponse` discriminator with additional result property into new schemas following the naming pattern `Resp<Operation>'

## Workflows

No Changes