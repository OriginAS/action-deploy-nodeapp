# action-deploy-nodeapp

A composite GitHub Action that deploys a Node application to an AWS EC2 server over SSH and runs it as a
systemd service under an unprivileged user.

The action does not install anything on the server. It:

1. validates its inputs,
2. assumes an AWS role through GitHub OIDC,
3. opens port 22 in the given security group for the runner's IP,
4. copies the `.tar.gz` to `work/<application-name>.tar.gz` in the SSH user's home directory,
5. runs `~/deploy-nodeapp-2025` there, and
6. revokes the runner's IP again (also when the deploy fails).

## What the archive must contain

The application **and its production dependencies**. Nothing is installed on the server, so build the archive in CI:

```sh
npm ci --omit=dev
tar czf app.tar.gz --exclude=app.tar.gz .
```

The start file (`index.js` by default) and `node_modules` must be in the archive, or the deploy fails.
Build with the same Node major version that the server runs, and note that native addons built on the runner
must be compatible with the server's OS.

## What the server must provide

- An SSH user (default `actions`) with a `work/` directory in its home and passwordless `sudo` for
  `systemctl`, `mkdir`, `chown`, `chmod` and `cp`.
- A `deploy-nodeapp-2025` script in that user's home directory. The action calls it as

  ```
  ~/deploy-nodeapp-2025 -n <name> -a work/<name>.tar.gz -E <environment> -u <user> -s <start-file> [-p <port>] [-m <memory-max>]
  ```

  The script unpacks the archive to `/opt/<name>`, creates `<name>.service` if it does not exist yet, replaces
  the files, restarts the service and (with `-p`) checks that something is listening on the port.
- Node installed on the server. The service runs the Node binary that `node` resolves to when the unit is first
  created.
- A security group that the given `aws-security-group-id` can open for SSH.

## Usage

```yaml
permissions:
  contents: read
  id-token: write        # required for OIDC

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-node@<sha>
        with:
          node-version: '24.x'
      - name: Build
        run: |
          npm ci --omit=dev
          tar czf app.tar.gz --exclude=app.tar.gz .
      - name: Deploy
        uses: OriginAS/action-deploy-nodeapp@<sha> # vX.Y.Z
        with:
          aws-role-arn: <role-arn>
          aws-region: <region>
          aws-security-group-id: <security-group-id>
          application-name: my-app
          application-file: app.tar.gz
          application-environment: production
          application-port: 4000
          server-host: <server-host-name>
          server-host-key: ${{ vars.SERVER_HOST_KEY }}
          server-ssh-key: ${{ secrets.DEPLOY_SSH_PRIVATE_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `aws-role-arn` | yes | | IAM role assumed through GitHub OIDC. |
| `aws-region` | yes | | Region of the security group. |
| `aws-security-group-id` | yes | | Security group opened for SSH from the runner's IP. |
| `application-name` | yes | | Name on the server: installed in `/opt/<name>`, run as `<name>.service`. Lowercase letters, digits and dashes. |
| `application-file` | yes | | The `.tar.gz` with the application and its `node_modules`. |
| `application-environment` | yes | | Value of `NODE_ENV` for the service, e.g. `production`. |
| `application-user` | no | `nobody` | User the service runs as. |
| `application-start` | no | `index.js` | Start file, relative to the application directory. |
| `application-port` | no | | If set, the deploy fails unless something is listening on this port afterwards. It is a check only: the port itself is chosen by the application. |
| `memory-max` | no | | systemd `MemoryMax` (e.g. `1G`). Only applied when the service is created. |
| `server-host` | yes | | Host name of the server. |
| `server-user` | no | `actions` | SSH user. |
| `server-host-key` | yes | | `known_hosts` entry for the server, for example the output of `ssh-keyscan -t ed25519 <host>` taken from a trusted network. The connection uses `StrictHostKeyChecking=yes` against it, so the deploy fails if the server presents a different key. |
| `server-ssh-key` | yes | | SSH private key for that user. |

## Notes

- The systemd unit is written only the first time. Later deploys replace the files and restart the service, so
  changes to `application-user`, `memory-max` and similar only take effect on a new service, or after editing the
  unit on the server.
- Extra environment for the service can be placed in `/etc/default/<name>` on the server (loaded as an
  `EnvironmentFile`), or shipped in the archive for apps that read their own `.env` files.
- The server's host key is pinned through `server-host-key` and checked on every connection, so the archive (which may
  contain environment files) is never sent to an unverified host. A repository variable is a good place for the key.
