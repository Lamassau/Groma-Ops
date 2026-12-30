# Servers and backups

Creates the production servers on DigitalOcean and sets up nightly database backups. Preparing an app for delivery is in the [rollout guide](../docs/rollout.md).

Both workflows start only by hand, only on main, and refuse to change anything unless the `infrastructure-production` environment has a required reviewer. That environment, its secrets and its variables belong to this repository.

This repository is public, and so are its run logs. Keep every host name, address and bucket name in a secret, never in a variable. A plan can still print other details of a server, such as its size, and addresses that DigitalOcean assigned, so read the first plan with that in mind. Once servers exist, run plans from a private copy if their addresses must stay private.

## Provision DigitalOcean

These workflows are manual and restricted to main. Protect infrastructure-production with reviewers. Use a separate private Spaces state bucket, restricted credentials and a single state writer. Set the variable DO_REGION. Set DO_KEY_ID, ADMIN_CIDR (fixed runner egress /32), STATE_BUCKET, BACKUP_BUCKET, DO_TOKEN, SPACES_ACCESS_KEY_ID, SPACES_SECRET_ACCESS_KEY, STATE_ACCESS_KEY and STATE_SECRET_KEY as protected secrets. Leave ENABLE_CLUSTER false until the migration and then supply a supported K8S_VERSION.

Run the infrastructure plan, inspect resources and pass its fingerprint to apply. The plan refuses destruction. The module creates networking, app and database hosts, a backup bucket and optionally a cluster. A fixed egress runner or trusted gateway must reach SSH. For private repositories use LAMASSAU_RUNNER_MODE=local with a configured trusted runner if hosted runners lack access. Set GROMA_ADMIN_RUNNER for bootstrap. Because the repository is public, register that runner only for the run and remove it afterwards, so that no pull request can reach it. Configure the app host using Groma host setup, registry access, private DNS and TLS. Supply private Valkey and SMTP endpoints separately. Use a dedicated isolated cache for clients without authentication. The SQL firewall opens only to app hosts and cluster nodes.

## Initialize data and verify recovery

Set the secret PRODUCTION_HOSTS to a JSON map with data and apps hostnames. Pin PRODUCTION_KNOWN_HOSTS and PROVISION_SSH_KEY. Preinitialize an encrypted restic repository and escrow its recovery password separately. RESTIC_ENV is a systemd EnvironmentFile with RESTIC_REPOSITORY, RESTIC_PASSWORD and scoped storage credentials. Supply DATABASE_CONFIG as a secret using the following shape. Replace the placeholder with a unique 32–128 character base64url password matching the app secret. Use the actual private interface and client network. Include all existing databases on each run.

```json
{"address":"10.25.0.5","clients":["10.25.0.6/32"],"databases":{"shop_api":{"engine":"postgres","password":"REPLACE"}}}
```

Use postgres or mariadb. Database and login names match. Run Configure database backups for data during a maintenance window. This restarts SQL, creates missing roles and databases and leaves existing credentials unchanged. Import any existing data separately and confirm schemas and grants before cutover. For apps set the secret SQLITE_FILES to a map of snapshot names to absolute live database files and run the apps option once those files exist. Neither path copies user uploads.

Check the initial backup and monitor groma-backup.timer and groma-backup.service. Nightly backups use logical SQL dumps and SQLite online snapshots. Retention keeps 30 daily and eight weekly snapshots. Schedule restic prune separately. Before launch and regularly afterward, restore a snapshot into an isolated directory, load each dump into an empty test database using pg_restore or mariadb, verify SQLite integrity and run app smoke tests. Record recovery duration and row counts. Never test recovery against the live database.
