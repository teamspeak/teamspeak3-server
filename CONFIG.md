# Configuration of the TeamSpeak 3 Server

This page lists the options of the TeamSpeak 3 Server 3.15 (currently 3.15.0-beta1). If you come from 3.13 or older, read [UPGRADE.md](UPGRADE.md) first: the options have a new form.

## Three ways to set an option

Every option can be given in three ways. When the same option is set more than once, the command line wins over the file, and the file wins over the environment. An environment variable therefore has no effect for an option that is set in `tsserver.yaml`.

1. **Command line:** `./ts3server --default-voice-port 9987 --query-ssh-enable=1`
2. **Environment variable:** `TSSERVER_DEFAULT_PORT=9987`. The name of the variable is listed with each option below and in `ts3server --help`.
3. **Configuration file:** the server reads `tsserver.yaml` from the working directory, or the file given with `--config-file`.

Rules that are easy to get wrong:

- Switches are turned on with `--name` or `--name=1` and turned off with `--name=0`. Do not write `--name 1` with a space, the server refuses the stray `1`.
- Options that take several addresses take them as a comma separated list (`--voice-ip 0.0.0.0,::`), on the command line, in the file and in an environment variable. On the command line they may also be separate values (`--voice-ip 0.0.0.0 ::`), in the file also a YAML list.
- Parameters in the form of 3.13 (`default_voice_port=9987`) are refused.

## Creating the configuration file

Start the server once with the options you want and add `--write-config-file`. The server writes all options with their current values to `tsserver.yaml` and then keeps running. The file is created readable for its owner only, because it can hold the database password. `--clear-database` and `--query-admin-password` are never written to it: they are meant for a single start.

```sh
./ts3server --accept-license --query-ssh-enable=1 --write-config-file
```

The written file has a comment for each entry. It also contains the groups `metrics:` and `s3ft:` and the entry `administrative-domain`. Leave them unchanged: they have no function in the TeamSpeak 3 Server. Metrics and S3 file transfer are ignored with a warning when they are enabled.

Example `tsserver.yaml` with the default values:

```yaml
server:
  license-path: .
  default-voice-port: 9987
  voice-ip:
    - 0.0.0.0
    - "::"
  machine-id: ""
  threads-voice-udp: 0
  log-path: logs
  log-append: 0
  log-timezone: utc
  no-default-virtual-server: 0
  filetransfer-port: 30033
  filetransfer-ip:
    - 0.0.0.0
    - "::"
  clear-database: 0
  no-permission-update: 0
  http-proxy: ""
  accept-license: accept
  crashdump-path: crashdumps
  daemon: 0
  pid-file: ""
  hints-enabled: 0
  maxmind-db-path: ""
  database:
    plugin: sqlite3
    sql-path: sql
    sql-create-path: ""
    client-keep-days: 30
    config:
      skip-integrity-check: 0
      host: 127.0.0.1
      port: 3306
      socket: ""
      timeout: 10
      name: teamspeak
      username: ""
      password: ""
      connections: 10
      log-queries: 0
  query:
    pool-size: 0
    log-timing: 0
    ip-allow-list: query_ip_allowlist.txt
    ip-block-list: query_ip_denylist.txt
    admin-password: ""
    admin-api-key: ""
    log-commands: 0
    skip-brute-force-check: 0
    buffer-mb: 20
    documentation-path: serverquerydocs
    timeout: 300
    raw:
      enable: 0
      port: 10011
      ip:
        - 0.0.0.0
        - "::"
    ssh:
      enable: 0
      port: 10022
      ip:
        - 0.0.0.0
        - "::"
      rsa-key: ssh_host_rsa_key
      allow-guest: 0
    http:
      enable: 0
      port: 10080
      ip:
        - 0.0.0.0
        - "::"
      allow-guest: 0
    https:
      enable: 0
      port: 10443
      ip:
        - 0.0.0.0
        - "::"
      certificate: ""
      private-key: ""
net:
  socket-receive-buffer: 4194304
  socket-send-buffer: 4194304
threads:
  command: 0
  voice: 0
  ack: 0
  ping: 0
  init: 0
  pool-command: 0
  pool-voice: 0
  pool-ack: 0
  pool-ping: 0
  pool-init: 0
  socket-read-depth: 4
```

Limits for single virtual servers can only be set in the file. Each entry names a virtual server by its ID and may set `voice`, `command`, `ack`, `ping` and `init` (1 to 64, `command` up to 255):

```yaml
threads:
  virtual-servers:
    - id: 1
      command: 4
      voice: 6
```

## ServerQuery

All ServerQuery interfaces are **disabled by default**. Enable the ones you use:

| Interface | Enable with | Default port |
|---|---|---|
| SSH | `--query-ssh-enable=1` | 10022 |
| Web Query (HTTP) | `--query-http-enable=1` | 10080 |
| Web Query (HTTPS) | `--query-https-enable=1`, needs `--query-https-certificate` and `--query-https-private-key` | 10443 |
| Raw (telnet) | `--query-raw-enable=1` | 10011 |

The raw interface is not encrypted. Use SSH or HTTPS when the connection leaves the machine.

**Guest access** is off by default. With `--query-ssh-allow-guest=1` the SSH interface accepts the user `guest` without a password. With `--query-http-allow-guest=1` Web Query accepts requests without an API key for a small set of read-only commands. In both cases the permissions of the Guest Server Query group still apply. Anyone who can reach the port can open a guest session, so enable this only when you want that.

## Databases

The server uses SQLite by default and needs no settings for it. MariaDB and PostgreSQL are selected with `--db-plugin mariadb` or `--db-plugin postgresql`. Both client libraries are part of the plugins, nothing has to be installed.

```sh
./ts3server --db-plugin mariadb --db-host 127.0.0.1 --db-username teamspeak --db-password secret --db-name teamspeak
./ts3server --db-plugin postgresql --db-port 5432 --db-username teamspeak --db-password secret --db-name teamspeak
```

The default of `--db-port` is 3306. Set it for PostgreSQL, which usually listens on 5432. The database must exist before the server starts.

A password on the command line is visible to other users of the machine in the process list. Prefer `TSSERVER_DATABASE_PASSWORD` or the configuration file.

## Option reference

Generated from `ts3server --help` of version 3.15.0-beta1. On Windows the server also accepts `--open-console` and `--no-password-dialog`.

### General

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `-h`, `--help` |  |  | Print this help message and exit |
| `--write-config-file` |  |  | Writes the current configuration to the config file |
| `--config-file` | `TSSERVER_CONFIG_FILE` | `tsserver.yaml` | Configuration file to load |
| `-v`, `--version` |  |  | Display program version information and exit |
| `--license-path` | `TSSERVER_LICENSE_PATH` | `.` | The path to where the server will look for the server license |
| `--default-voice-port` | `TSSERVER_DEFAULT_PORT` | `9987` | Sets the default voice port for the first virtual server. Subsequent virtual servers will use incrementing ports starting from the one specified here (1 to 65535). Also accepted as `--protocols-tsudp-port` |
| `--voice-ip` | `TSSERVER_VOICE_IP` | `0.0.0.0,::` | IP address for the server to bind the voice port to. Also accepted as `--protocols-tsudp-ip` |
| `--machine-id` | `TSSERVER_MACHINE_ID` |  | A string to distinguish this instance from other instances using the same database |
| `--threads-voice-udp` | `TSSERVER_VOICE_UDP_THREADS` | `0` | Threads for UDP socket send/receive, shared by all packet types and virtual servers, 0 derives it from the cpu cores (0 to 32) |
| `--log-path` | `TSSERVER_LOG_PATH` | `logs` | Path to the directory where log files are stored |
| `--log-append` | `TSSERVER_APPEND_LOGS` | off | Write one ever growing log file per virtual server, rather than rotating the server logs every time the instance is started |
| `--log-timezone` | `TSSERVER_LOG_TIMEZONE` | `utc` | Time zone used for log timestamps. Valid values are utc, local. On Windows, local requires Windows 10 1903 / Windows Server 2022 or later |
| `--no-default-virtual-server` | `TSSERVER_NO_DEFAULT_SERVER` | off | If specified no default server is created even if no server exists in the database |
| `--filetransfer-port` | `TSSERVER_FILE_TRANSFER_PORT` | `30033` | The port on which to listen for file transfer connections (1 to 65535) |
| `--filetransfer-ip` | `TSSERVER_FILE_TRANSFER_IP` | `0.0.0.0,::` | The address on which to listen for file transfer connections |
| `--clear-database` |  | off | WARNING: If present, the database is reset to default and all servers, clients etc are lost! |
| `--no-permission-update` | `TSSERVER_SKIP_PERMISSION_UPDATE` | off | Do not apply permission changes with a server update |
| `--http-proxy` | `TSSERVER_HTTP_PROXY` |  | The proxy server to use for connecting to external services such as accounting |
| `--accept-license` | `TSSERVER_LICENSE_ACCEPTED` | not accepted | Confirms that you have read and accepted the server license agreement, the server asks otherwise. The environment variable takes the value `accept` |
| `--crashdump-path` | `TSSERVER_CRASHDUMP_PATH` | `crashdumps` | Path to store crashdumps in |
| `--daemon` | `TSSERVER_DAEMON` | off | Run the server in the background |
| `--pid-file` | `TSSERVER_PID_FILE` |  | File in which to store the process id of the server |
| `--hints-enabled` | `TSSERVER_HINTS_ENABLED` | off | Whether to enable permission hints. This may negatively affect performance on larger servers |
| `--maxmind-db-path` | `TSSERVER_MAXMIND_DB_PATH` |  | Path to the MaxMind IP database |

### Database

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--db-plugin` | `TSSERVER_DATABASE_PLUGIN` | `sqlite3` | Specifies which database plugin to use |
| `--db-sql-path` | `TSSERVER_DATABASE_SQL_PATH` | `sql` | Path to the sql folder containing the SQL queries executed by the server |
| `--db-sql-create-path` | `TSSERVER_DATABASE_SQL_CREATE_PATH` |  | Folder below `--db-sql-path` with the database creation scripts. Empty: the server takes the folder that belongs to the selected plugin |
| `--db-client-keep-days` | `TSSERVER_DATABASE_CLIENT_KEEP_DAYS` | `30` | Number of days to keep clients in the database. Clients that have no permanent group and have not connected to the server for this many days are removed from the database |

### Database connection

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--db-skip-integrity-check` | `TSSERVER_DATABASE_SKIP_INTEGRITY_CHECK` | off | SQLite only: Skip the database integrity check when opening the database |
| `--db-host` | `TSSERVER_DATABASE_HOST` | `127.0.0.1` | Hostname / IP address to use when connecting to the database server |
| `--db-port` | `TSSERVER_DATABASE_PORT` | `3306` | Port to use when connecting to the database server (1 to 65535) |
| `--db-socket` | `TSSERVER_DATABASE_SOCKET` |  | The socket to use for the database connection |
| `--db-timeout` | `TSSERVER_DATABASE_TIMEOUT` | `10` | Timeout in seconds for the database connection (1 to 432000) |
| `--db-name` | `TSSERVER_DATABASE_NAME` | `teamspeak` | The database name to use |
| `--db-username` | `TSSERVER_DATABASE_USERNAME` |  | The username to use for database authentication |
| `--db-password` | `TSSERVER_DATABASE_PASSWORD` |  | The password to use for database authentication |
| `--db-connections` | `TSSERVER_DATABASE_CONNECTIONS` | `10` | The number of connections to establish to the database (2 to 100) |
| `--db-log-queries` | `TSSERVER_DATABASE_LOG_QUERIES` | off | Whether to log database queries |

### Socket buffers

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--socket-receive-buffer` | `TSSERVER_SOCKET_RECEIVE_BUFFER` | `4194304` | UDP socket receive buffer in bytes, limited by the kernel (Linux: net.core.rmem_max, FreeBSD: kern.ipc.maxsockbuf) (65536 to 67108864). Also accepted as `--net-socket-receive-buffer` |
| `--socket-send-buffer` | `TSSERVER_SOCKET_SEND_BUFFER` | `4194304` | UDP socket send buffer in bytes, limited by the kernel (Linux: net.core.wmem_max, FreeBSD: kern.ipc.maxsockbuf) (65536 to 67108864). Also accepted as `--net-socket-send-buffer` |

### Threads

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--threads-command` | `TSSERVER_COMMAND_THREADS` | `0` | Most command tasks of one virtual server that run at once, 0 shares the pool out over the running virtual servers (0 to 255) |
| `--threads-voice` | `TSSERVER_VOICE_THREADS` | `0` | Most voice tasks of one virtual server that run at once, 0 shares the pool out over the running virtual servers (0 to 64) |
| `--threads-ack` | `TSSERVER_ACK_THREADS` | `0` | Most ack tasks of one virtual server that run at once, 0 shares the pool out over the running virtual servers (0 to 64) |
| `--threads-ping` | `TSSERVER_PING_THREADS` | `0` | Most ping tasks of one virtual server that run at once, 0 shares the pool out over the running virtual servers (0 to 64) |
| `--threads-init` | `TSSERVER_INIT_THREADS` | `0` | Most init tasks of one virtual server that run at once, 0 shares the pool out over the running virtual servers (0 to 64) |
| `--threads-pool-command` | `TSSERVER_COMMAND_POOL_THREADS` | `0` | Threads for command packet processing, shared by all virtual servers, 0 grows it with the virtual servers up to twice --db-connections (0 to 255) |
| `--threads-pool-voice` | `TSSERVER_VOICE_POOL_THREADS` | `0` | Threads for voice packet processing, shared by all virtual servers, 0 derives it from the cpu cores (0 to 64) |
| `--threads-pool-ack` | `TSSERVER_ACK_POOL_THREADS` | `0` | Threads for acknowledge packet processing, shared by all virtual servers, 0 derives it from the cpu cores (0 to 64) |
| `--threads-pool-ping` | `TSSERVER_PING_POOL_THREADS` | `0` | Threads for ping and pong packet processing, shared by all virtual servers, 0 derives it from the cpu cores (0 to 64) |
| `--threads-pool-init` | `TSSERVER_INIT_POOL_THREADS` | `0` | Threads for connection initialization packets, shared by all virtual servers, 0 derives it from the cpu cores (0 to 64) |
| `--socket-read-depth` | `TSSERVER_SOCKET_READ_DEPTH` | `4` | Concurrent receives per UDP socket, only worthwhile at high packet rates (1 to 32). Also accepted as `--threads-socket-read-depth` |

### ServerQuery, all interfaces

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--query-pool-size` | `TSSERVER_QUERY_POOL_SIZE` | `0` | How many threads to use for query command processing, 0 uses one (0 to 32) |
| `--query-log-timing` | `TSSERVER_QUERY_LOG_TIMING` | `0` | Interval in seconds after which to log query statistics, 0 disables them (0 to 31556952) |
| `--query-ip-allow-list` | `TSSERVER_QUERY_ALLOW_LIST` | `query_ip_allowlist.txt` | File path to a file which lists the addresses that are exempt from query flood protection |
| `--query-ip-block-list` | `TSSERVER_QUERY_DENY_LIST` | `query_ip_denylist.txt` | File path to a file which lists the addresses that are blocked from the query interface |
| `--query-admin-password` | `TSSERVER_QUERY_ADMIN_PASSWORD` |  | Override the query password for the built-in serveradmin account to the specified value |
| `--query-admin-api-key` | `TSSERVER_QUERY_ADMIN_API_KEY` |  | Set the serveradmin query API key to this value (first run creates it; later starts replace the manage-scope key) |
| `--query-log-commands` | `TSSERVER_QUERY_LOG_COMMANDS` | off | If specified every command received on the query interface will be logged |
| `--query-skip-brute-force-check` | `TSSERVER_QUERY_SKIP_BRUTE_FORCE_CHECK` | off | Skips brute force checking when clients connect to the query interface |
| `--query-buffer-mb` | `TSSERVER_QUERY_BUFFER_MB` | `20` | How much memory to allocate for query connection buffering (20 to 100) |
| `--query-documentation-path` | `TSSERVER_QUERY_DOCUMENTATION_PATH` | `serverquerydocs` | Path to the query documentation files |
| `--query-timeout` | `TSSERVER_QUERY_TIMEOUT` | `300` | Specifies after how many seconds query connections time out |

### Raw (telnet) ServerQuery

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--query-raw-enable` | `TSSERVER_QUERY_RAW_ENABLED` | off | Enable the raw (telnet) query interface |
| `--query-raw-port` | `TSSERVER_QUERY_RAW_PORT` | `10011` | The port on which to listen for raw (telnet) query connections (1 to 65535) |
| `--query-raw-ip` | `TSSERVER_QUERY_RAW_IP` | `0.0.0.0,::` | The address on which to listen for raw (telnet) query connections |

### SSH ServerQuery

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--query-ssh-enable` | `TSSERVER_QUERY_SSH_ENABLED` | off | Enable the SSH query interface |
| `--query-ssh-port` | `TSSERVER_QUERY_SSH_PORT` | `10022` | The port on which to listen for SSH query connections (1 to 65535) |
| `--query-ssh-ip` | `TSSERVER_QUERY_SSH_IP` | `0.0.0.0,::` | The address on which to listen for SSH query connections |
| `--query-ssh-rsa-key` | `TSSERVER_QUERY_SSH_RSA_KEY` | `ssh_host_rsa_key` | The SSH RSA host key to use |
| `--query-ssh-allow-guest` | `TSSERVER_QUERY_SSH_ALLOW_GUEST` | off | Allow unauthenticated guest sessions on the SSH query interface (user 'guest') |

### Web Query over HTTP

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--query-http-enable` | `TSSERVER_QUERY_HTTP_ENABLED` | off | Enable the http query interface |
| `--query-http-port` | `TSSERVER_QUERY_HTTP_PORT` | `10080` | Port on which to listen for Web Query connections (1 to 65535) |
| `--query-http-ip` | `TSSERVER_QUERY_HTTP_IP` | `0.0.0.0,::` | Address on which to listen for Web Query connections |
| `--query-http-allow-guest` | `TSSERVER_QUERY_HTTP_ALLOW_GUEST` | off | Allow unauthenticated guest requests (no api key, guest scope) on the http and https query interfaces |

### Web Query over HTTPS

| Option | Environment variable | Default | Description |
|---|---|---|---|
| `--query-https-enable` | `TSSERVER_QUERY_HTTPS_ENABLED` | off | Enable the https query interface |
| `--query-https-port` | `TSSERVER_QUERY_HTTPS_PORT` | `10443` | Port on which to listen for secure Web Query connections (1 to 65535) |
| `--query-https-ip` | `TSSERVER_QUERY_HTTPS_IP` | `0.0.0.0,::` | Address on which to listen for secure web query connections |
| `--query-https-certificate` | `TSSERVER_QUERY_HTTPS_CERT` |  | File containing the certificate to serve for secure web query connections |
| `--query-https-private-key` | `TSSERVER_QUERY_HTTPS_PRIVATE_KEY` |  | File containing the private key for the certificate |
