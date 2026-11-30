# meticulous project

Commands for the Meticulous project you're authenticated against.

## project show

```bash
meticulous project show [--apiToken=<token>]
```

**Purpose:** Print the project configuration for your current credentials. Useful for confirming which organization and project you're authenticated against before running tests.

**Options:**

| Option       | Type   | Required | Description                                                                    |
| ------------ | ------ | -------- | ------------------------------------------------------------------------------ |
| `--apiToken` | string | no       | Meticulous API token; otherwise use the default auth chain (see `auth whoami`) |

**Output:** Logs the full project object, including organization name, project name, and associated configuration.

**Exit behaviour:** Exits with code 1 if the project cannot be retrieved (invalid or missing credentials).

**Example:**

```bash
meticulous project show
# { name: 'my-app', organization: { name: 'acme-corp' }, ... }
```

## project upload-source

```bash
meticulous project upload-source --commitSha=<sha> --sourceDir=<dir>
```

**Purpose:** Upload a source-code archive for a commit to Meticulous. The directory's contents are packaged as `source.tar.gz` and uploaded verbatim, so first exclude `.git`, `node_modules`, build output and anything else you don't want sent.

| Option        | Type   | Required | Description                       |
| ------------- | ------ | -------- | --------------------------------- |
| `--commitSha` | string | **yes**  | Commit the archive corresponds to |
| `--sourceDir` | string | **yes**  | Directory to package and upload   |
