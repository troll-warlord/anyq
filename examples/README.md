# Try anyq

Run these commands from the `examples/` directory with `anyq` on your PATH.
All the input files are included here. Only the last example needs a model.

## Query a team

`users.json` contains a team name and an array of members. Read the name
(`"Orchard"`), then list just the admins (`"Ada"` and `"Cleo"`):

```sh
anyq '.name' users.json
anyq '.users[] | select(.role == "admin") | .name' users.json
```

Check the same file against `schema.json`, which requires a team name
and a name and role for each member. A successful check prints `✓ Valid`.

```sh
anyq validate --schema schema.json users.json
```

## Compare service settings

Read the log level from `config.yaml`, then compare it with `updated.yaml`.
The log level changes from `info` to `debug` and the replica count from 2 to 3.

```sh
anyq '.service.logging.level' config.yaml
anyq diff config.yaml updated.yaml
```

## Convert just one section

Print the dependencies in `packages.toml` as YAML, leaving out the package metadata:

```sh
anyq -o yaml '.dependencies' packages.toml
```

## Read a stream

`multi.json` contains three separate JSON objects, not a JSON array.
`--slurp` collects them into an array before the query runs.
This prints `"import"`, `"index"`, then `"publish"`.

```sh
anyq --slurp '.[] | .name' multi.json
```

## Optional: ask for the admins

With an [AI provider configured](../README.md#ai-powered-querying), try the
same filter in words. Compare the generated query and its result with the
explicit filter above.

```sh
anyq --ai "names of all admin users" users.json
```
