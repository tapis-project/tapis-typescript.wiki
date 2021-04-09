# TAPIS API Transformations

The following transformations are applied to the original TAPIS OpenAPI spec for generator compatibility and naming consistency

## Actors

- `/v3/actors/{actor_id}/executions/{execution_id}/results` tags set to `Executions`
- Schema `NewAlias` renamed to `ReqCreateAlias`
- Schema `NewActor` renamed to `ReqCreateActor`
- Schema `NewActorNonce` renamed to `ReqCreateNonce`

## Apps

-  `/v3/apps/healthcheck` and `/v3/apps/readycheck` tags set to `Health`

## Authenticator

- Schema `NewClient` renamed to `ReqCreateClient`
- Schema `NewToken` renamed to `ReqCreateToken`

## Files

No changes

## Jobs

- `/jobs/ready`, `/jobs/hello`, `/jobs/healthcheck` set tag to `Health`
- prepend all paths with `/v3`
- Remove `v3` at end of server url

## PGRest

This does not generate a valid API, due to `UpdateMultipleItemCollection.properties.where.properties.sub_value.properties`. The generator does not evaluate the `oneOf` properly.

- Schema `NewTable` renamed to `ReqCreateTable`
- Schema `NewCollectionItem` renamed to `ReqCreateInCollection`

## Systems

No changes

## Tenants

- `/v3/tenants` tags set to `Tenants`
- Schema `NewLDAP` renamed to `ReqCreateLdap`
- Schema `NewTenant` renamed to `ReqCreateTenant`
- Schema `NewSite` renamed to `ReqCreateSite`