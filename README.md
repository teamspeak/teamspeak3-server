# TeamSpeak 3 Server - Beta Release

<img width="24" src="/icons/teamspeak_blue.svg">&nbsp;This repository holds the beta releases, the documentation and Docker examples of the TeamSpeak 3 Server 3.15. The current release is **3.15.0-beta1**.

The TeamSpeak 3 Server 3.15 is the server for TeamSpeak 3 clients. It keeps the feature set, permissions and ServerQuery commands of 3.13, and gets the maintenance and security fixes of the current TeamSpeak server code base.

## Beta status

**This is a beta release.** Its purpose is to collect feedback and find problems before 3.15 becomes the stable version. The stable TeamSpeak 3 Server is still 3.13, available on the [TeamSpeak downloads page](https://teamspeak.com/en/downloads/).

- **Download:** during the beta the server is only available from the [Releases](https://github.com/teamspeak/teamspeak3-server/releases) of this repository. When 3.15 is stable it moves to the TeamSpeak downloads page.
- **Do not test on your only copy.** The first start updates the database and that cannot be undone, see [UPGRADE.md](UPGRADE.md). Try the beta on a copy of your installation, or make a full backup first.
- **Licensing is unchanged.** License files and limits work as in 3.13.
- **Feedback:** report problems in the [Community Forum](https://community.teamspeak.com) or in the [issues](https://github.com/teamspeak/teamspeak3-server/issues) of this repository.

> **Coming from 3.13 or older?** The way the server is started and configured has changed, and the first start updates the database in a way that cannot be undone. Read [UPGRADE.md](UPGRADE.md) before you replace a running installation.

## What is in this repository

| File | Content |
|---|---|
| [UPGRADE.md](UPGRADE.md) | Upgrading from 3.13 or older, including the script that converts an old configuration |
| [CONFIG.md](CONFIG.md) | All options, their environment variables and the configuration file |
| [compose/](compose/) | Docker Compose examples for SQLite, MariaDB and PostgreSQL |
| [LICENSE.md](LICENSE.md) | License of the server |

The server archive contains further documents in its `doc` folder: the quick start guide, the ServerQuery manual, the Web Query guide and the permission documentation.

## System requirements

All builds are 64-bit.

| Platform | Requirement |
|---|---|
| Linux | x86_64 (amd64) or ARM 64-bit (armv8) |
| Windows | 64-bit Windows |
| macOS | Apple silicon or Intel |
| FreeBSD | FreeBSD 14.4 or newer on amd64 |
| Docker | Linux image |

## Good to know before the first start

- **License:** you have to accept the [license](LICENSE.md) before the server starts, see below. As in 3.13, the server runs one virtual server with 32 slots without a license file. A license file (`licensekey.dat`) goes into the server directory, or into the directory given with `--license-path`.
- **ServerQuery is off by default.** Enable the interfaces you need, for example `--query-ssh-enable=1`. See [CONFIG.md](CONFIG.md#serverquery).
- **Administrator access:** when the first virtual server is created, the server prints a privilege key (`token=...`) to its log. Use it once in the TeamSpeak 3 client to become server administrator.
- **Data:** the SQLite database (`ts3server.sqlitedb`), the `files` folder, the logs and the SSH host key are written to the working directory.

<h2><img width="22" src="/icons/linux.svg">&nbsp;Linux, macOS and FreeBSD</h2>

Download the archive for your platform from the [Releases](https://github.com/teamspeak/teamspeak3-server/releases), unpack it, change into the directory and start the server:

```sh
./ts3server --accept-license
```

To run it in the background, use the start script that comes with the archive:

```sh
./ts3server_startscript.sh start --accept-license
./ts3server_startscript.sh status
./ts3server_startscript.sh stop
```

Options are passed after `start`. To keep them, write them to a configuration file once and start without options from then on:

```sh
./ts3server --accept-license --query-ssh-enable=1 --write-config-file
```

Do not run the server as root. Create a user for it.

<h2><img width="22" src="/icons/windows.svg">&nbsp;Windows</h2>

Download the Windows archive from the [Releases](https://github.com/teamspeak/teamspeak3-server/releases), unpack it, open Command Prompt or PowerShell in that directory and start the server:

```powershell
ts3server.exe --accept-license
```

<h2><img width="32" src="/icons/docker.svg" alt="Docker">&nbsp;Docker</h2>

The image stores all data in `/var/ts3server`. Mount a volume there.

```sh
docker run -d \
  --name teamspeak3-server \
  -p 9987:9987/udp \
  -p 30033:30033 \
  -e TSSERVER_LICENSE_ACCEPTED=accept \
  -v teamspeak3-data:/var/ts3server \
  teamspeaksystems/teamspeak3-server:latest

# The privilege key of the server administrator is in the log
docker logs -f teamspeak3-server
```

For a server you keep running, use Docker Compose. The [compose/](compose/) folder has examples for SQLite, MariaDB and PostgreSQL:

```sh
docker compose -f compose/example-compose-sqlite.yaml up -d
docker compose -f compose/example-compose-sqlite.yaml logs -f
docker compose -f compose/example-compose-sqlite.yaml down     # removes the container, the data stays in the volume
```

Inside the image the options are set with `TSSERVER_...` environment variables, listed in [CONFIG.md](CONFIG.md). The image also understands the `TS3SERVER_...` variables of the previous `teamspeak` image, see [UPGRADE.md](UPGRADE.md#docker).

## Ports

| Port | Protocol | Use | Enabled by default |
|---|---|---|---|
| 9987 | UDP | Voice | yes |
| 30033 | TCP | File transfer | yes |
| 10022 | TCP | ServerQuery over SSH | no |
| 10080 | TCP | Web Query (HTTP) | no |
| 10443 | TCP | Web Query (HTTPS) | no |
| 10011 | TCP | ServerQuery raw (telnet) | no |

## Links

- [TeamSpeak website](https://teamspeak.com/en/)
- [Releases of the beta](https://github.com/teamspeak/teamspeak3-server/releases)
- [Community Forum](https://community.teamspeak.com)
- [Issues of this repository](https://github.com/teamspeak/teamspeak3-server/issues)
