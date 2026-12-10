# Upgrading from TeamSpeak 3 Server 3.13 or older

Version 3.15 is currently a beta release (3.15.0-beta1). It is a larger step than earlier updates. Three things change for an existing installation:

1. The database is updated on the first start and cannot go back.
2. Options are passed to the server in a new form. The old parameters, INI files and `TS3SERVER_...` variables are no longer read by the server itself.
3. Some defaults are different, most notably ServerQuery is off unless you enable it.

A script in the archive converts your old configuration, so you do not have to rewrite it by hand.

## Steps

1. Stop the running server.
2. **Back up the complete installation directory including the database.** With MariaDB or PostgreSQL also make a dump of the database. During the beta, prefer testing on a copy of your installation.
3. Unpack the new archive and copy its files over the existing installation. Your database (`ts3server.sqlitedb`), the `files` folder, the license file, the allow and deny lists and the SSH host key stay as they are.
4. Convert your configuration, see [Converting the old configuration](#converting-the-old-configuration).
5. Start the server and check the log.

## The database cannot go back

The first start updates the database from version 34 to version 35. This applies to SQLite, MariaDB and PostgreSQL. The log then contains the line

```
database updated successfully to revision: 35
```

Virtual servers, channels, groups, permissions, clients, bans, privilege keys, ServerQuery logins and API keys are kept.

A 3.13 server no longer starts on the updated database. To return to 3.13, restore the backup you made before the upgrade.

A TeamSpeak 3 database cannot be used by a TeamSpeak 6 Server.

## Converting the old configuration

The archive contains `ts3server_migrate.sh` (Windows: `ts3server_migrate.bat`). It needs Python 3.6 or newer. Run it once in the server directory, after copying the new files and before the first start, and pass the parameters your old server was started with:

```sh
./ts3server_migrate.sh inifile=ts3server.ini query_protocols=raw,ssh,http
```

```powershell
ts3server_migrate.bat inifile=ts3server.ini query_protocols=raw,ssh,http
```

The script reads

- the parameters you pass and the INI file named by `inifile`
- the database plugin INI file named by `dbpluginparameter`, or `ts3db_mariadb.ini` / `ts3db_postgresql.ini` in the server directory
- the variable `TS3SERVER_LICENSE` and the file `.ts3server_license_accepted`

and writes `tsserver.yaml`, which the server reads on every start. It also prints the same settings as options in the new form and lists everything it could not convert. The script does not start the server and does not touch the database.

Things to know:

- The 3.13 defaults that have changed are written to the file, so the server behaves as before: ServerQuery over raw, SSH and HTTP (Web Query) is enabled, permission hints are enabled.
- `tsserver.yaml` may contain the database password. The script creates it readable for its owner only. On Windows SYSTEM and the Administrators group keep access as well, so a server that runs as a service can read the file; a service under another account needs read access to it.
- `serveradmin_password`, `daemon`, `pid_file` and `clear_database` are not written to the file. The script prints them as options for a single start.
- `--print-only` shows the result without writing, `--output FILE` writes to another file, `--force` overwrites an existing file.
- No Python on the server machine? Copy `ts3server_migrate.py` and the old INI files to another machine, run `python3 ts3server_migrate.py ...` there and copy the written `tsserver.yaml` back. Copy the file `.ts3server_license_accepted` as well or add `license_accepted=1`, otherwise the written file does not accept the license and the server does not start.
- When the INI file named by `inifile` cannot be read, the script stops and writes nothing.

### Keeping an old start command

The script can also convert on every start and start the server itself:

```sh
./ts3server_migrate.sh --run inifile=ts3server.ini query_protocols=raw,ssh,http
```

`--run` has to be the first argument. Parameters in the old form are converted, everything else is passed on to the server unchanged. An option in the new form replaces the converted option of the same name. Passwords are handed to the server in its environment and do not appear in its entry of the process list. On Windows the Python process stays visible with the parameters it was started with: set the variable `TSSERVER_QUERY_ADMIN_PASSWORD` there instead of passing `serveradmin_password`.

`ts3server_startscript.sh` and `ts3server_minimal_runscript.sh` do this on their own when they are called with parameters in the old form. A service unit or start script from 3.13 therefore keeps working as long as Python is installed. `ts3server_startscript.sh` always uses its own pid file (`ts3server.pid`), an old `pid_file` parameter given to it is replaced. Writing `tsserver.yaml` once is still the better choice: the start then needs neither Python nor parameters.

## The new form of the options

Up to 3.13, parameters were written as `name=value`:

```sh
./ts3server default_voice_port=9987 query_protocols=raw,ssh
```

Since 3.15 they are options with two leading dashes:

```sh
./ts3server --default-voice-port 9987 --query-raw-enable=1 --query-ssh-enable=1
```

The server refuses the old form with `The following argument was not expected`.

No longer read by the server:

| Old | New |
|---|---|
| `ts3server.ini`, `inifile`, `createinifile` | `tsserver.yaml`, `--config-file`, `--write-config-file` |
| Environment variables `TS3SERVER_...` | Environment variables `TSSERVER_...`, see [CONFIG.md](CONFIG.md) |
| `.ts3server_license_accepted`, `TS3SERVER_LICENSE=accept` | `.tsserver_license_accepted`, `--accept-license`, `TSSERVER_LICENSE_ACCEPTED=accept` |
| `ts3db_mariadb.ini`, `ts3db_postgresql.ini` | `--db-host`, `--db-port`, `--db-username`, `--db-password`, `--db-name`, `--db-socket`, `--db-timeout` |

Old parameters and their new options:

| Old parameter | New option |
|---|---|
| `license_accepted=1` | `--accept-license` |
| `daemon=1` | `--daemon` |
| `pid_file` | `--pid-file` |
| `default_voice_port` | `--default-voice-port` |
| `voice_ip` | `--voice-ip` |
| `create_default_virtualserver=0` | `--no-default-virtual-server` |
| `machine_id` | `--machine-id` |
| `filetransfer_port` | `--filetransfer-port` |
| `filetransfer_ip` | `--filetransfer-ip` |
| `query_protocols=raw,ssh,http` | `--query-raw-enable=1 --query-ssh-enable=1 --query-http-enable=1` |
| `query_port` | `--query-raw-port` |
| `query_ip` | `--query-raw-ip` |
| `query_ssh_port` | `--query-ssh-port` |
| `query_ssh_ip` | `--query-ssh-ip` |
| `query_ssh_rsa_host_key` | `--query-ssh-rsa-key` |
| `query_http_port` | `--query-http-port` |
| `query_http_ip` | `--query-http-ip` |
| `query_https_port` | `--query-https-port` |
| `query_https_ip` | `--query-https-ip` |
| `query_https_certificate` | `--query-https-certificate` |
| `query_https_private_key` | `--query-https-private-key` |
| `query_timeout` | `--query-timeout` |
| `query_ip_allowlist` | `--query-ip-allow-list` |
| `query_ip_denylist` | `--query-ip-block-list` |
| `query_skipbruteforcecheck` | `--query-skip-brute-force-check` |
| `query_pool_size` | `--query-pool-size` |
| `query_buffer_mb` | `--query-buffer-mb` |
| `logquerycommands` | `--query-log-commands` |
| `logquerytiminginterval` | `--query-log-timing` |
| `serverquerydocs_path` | `--query-documentation-path` |
| `serveradmin_password` | `--query-admin-password` |
| `logpath` | `--log-path` |
| `logappend` | `--log-append` |
| `licensepath` | `--license-path` |
| `crashdumps_path` | `--crashdump-path` |
| `clear_database` | `--clear-database` |
| `no_permission_update` | `--no-permission-update` |
| `hints_enabled` | `--hints-enabled` |
| `http_proxy` | `--http-proxy` |
| `mmdbpath` | `--maxmind-db-path` |
| `open_win_console` | `--open-console` (Windows, not converted: pass it yourself) |
| `no_password_dialog` | `--no-password-dialog` (Windows, not converted: pass it yourself) |
| `dbplugin` | `--db-plugin` (`sqlite3`, `mariadb` or `postgresql`) |
| `dbsqlpath` | `--db-sql-path` |
| `dbsqlcreatepath` | `--db-sql-create-path`, normally not needed any more |
| `dbconnections` | `--db-connections` |
| `dbclientkeepdays` | `--db-client-keep-days` |
| `dbpluginparameter` | removed, see [MariaDB and PostgreSQL](#mariadb-and-postgresql) |
| `dblogkeepdays` | removed |

## Defaults that have changed

- **ServerQuery:** all interfaces are disabled by default. In 3.13 raw (telnet), SSH and HTTP (Web Query) were enabled. Scripts and tools that connect to port 10011 need `--query-raw-enable=1`, tools that use the Web Query on port 10080 need `--query-http-enable=1`.
- **Permission hints** are disabled by default. Use `--hints-enabled=1` for the behaviour of 3.13.
- **Log files** are named `tsserver_...`. The file ending in `_0.log` is the instance log.
- **File transfer:** replacing, appending to or renaming onto an existing file now needs the delete permission. A client may still resume its own unfinished upload without it.

The `CHANGELOG` in the archive has the complete list.

## MariaDB and PostgreSQL

The database plugins are selected with `--db-plugin mariadb` or `--db-plugin postgresql`. The client libraries are part of the plugins: `libmariadb` and `libpq` no longer have to be installed or copied from a `redist` folder. Files of 3.13 that are no longer used and can be deleted: the old database plugins (files with `ts3db_` in their name), the old SSH library (`ts3_ssh` in its name) and the `redist` folder. The archive no longer contains a `tsdns` folder; an existing one is left untouched.

The settings from `ts3db_mariadb.ini` or `ts3db_postgresql.ini` are now options of the server:

| INI entry | Option | Environment variable |
|---|---|---|
| `host` | `--db-host` | `TSSERVER_DATABASE_HOST` |
| `port` | `--db-port` | `TSSERVER_DATABASE_PORT` |
| `username` | `--db-username` | `TSSERVER_DATABASE_USERNAME` |
| `password` | `--db-password` | `TSSERVER_DATABASE_PASSWORD` |
| `database` | `--db-name` | `TSSERVER_DATABASE_NAME` |
| `socket` | `--db-socket` | `TSSERVER_DATABASE_SOCKET` |
| `timeout` | `--db-timeout` | `TSSERVER_DATABASE_TIMEOUT` |

Keep the host, database name and credentials of your installation. The default of `--db-port` is 3306, so set it when you use PostgreSQL (usually 5432). `ts3server_migrate` does this for you.

Remove an old `dbsqlcreatepath` setting unless you use your own scripts. The server chooses the creation scripts that belong to the selected plugin.

## Docker

The image keeps the data layout of the previous `teamspeak` image: data in `/var/ts3server`, user ID 9987. An existing volume can be mounted unchanged. Back it up first, the database update cannot be undone.

The image converts the settings of the previous image on every start:

- the variables `TS3SERVER_LICENSE`, `TS3SERVER_QUERY_PROTOCOLS`, `TS3SERVER_DB_PLUGIN`, `TS3SERVER_DB_HOST`, `TS3SERVER_DB_PORT`, `TS3SERVER_DB_USER`, `TS3SERVER_DB_PASSWORD`, `TS3SERVER_DB_NAME` (the five `TS3SERVER_DB_HOST` to `TS3SERVER_DB_NAME` also with the suffix `_FILE`), `TS3SERVER_SERVERADMIN_PASSWORD` and the other `TS3SERVER_...` variables of that image
- parameters in the old form given as command, for example `ts3server default_voice_port=9988`

It prints the resulting options to the container log and starts the server with them. As in the previous image, only the raw ServerQuery is enabled in that case, unless `TS3SERVER_QUERY_PROTOCOLS` says otherwise.

Things to know:

- `TS3SERVER_DB_WAITUNTILREADY` has no counterpart and is ignored. Let your orchestration wait for the database, for example with `depends_on` and a health check as in the [compose examples](compose/).
- A converted old variable wins over a `TSSERVER_...` variable for the same setting. Remove the old variable when you set the new one.
- Without any old setting nothing is converted. `TS3SERVER_LICENSE=accept` alone does not count as one: it is accepted and the `TSSERVER_...` variables apply as usual.
- As soon as one other old variable or old parameter is present, the query interfaces and permission hints are set as in the previous image (raw on, SSH and Web Query off, hints on). `TSSERVER_QUERY_SSH_ENABLED` and similar new variables then have no effect: use `TS3SERVER_QUERY_PROTOCOLS`, or remove the old variables.

For a new setup use the `TSSERVER_...` variables from [CONFIG.md](CONFIG.md).
