# shipitfast-scratch-node

A test target for shipitfast's Readiness check. It is a minimal Node project
with a lockfile and one test that needs the Postgres in
`docker-compose.test.yml`. It has no `.shipitfast/policy.yml`: the Node
detection row resolves its Environment. Expected result: `ready`.
