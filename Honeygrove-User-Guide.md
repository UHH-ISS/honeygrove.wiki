# About Honeygrove
Honeygrove is a modular honeypot written in python, consisting of multiple service interfaces. The interactions of an attacker with this services are logged and can be sent via Broker (optional).

# Requirements
## Ressources
Honeygrove originally was tested on a Raspberry Pi 3 Model B  with Quad Core CPU (1.2 GHz) and 1 GB RAM, but limitations should be expected.

## Operating System
Honeygrove was tested on the following Operating Systems:
- Ubuntu 16.4
- Debian 9.1

It could work on other distributions, too. If Broker is unavailable on your platform, you can disable the use of it, but then no communication with the monitoring stack or management-console will be possible.

## Packages
The following packages will be installed during installation process:
- Twisted 17.5.0
- Broker (pybroker /mfischer/broker-multihop)
- Python 3 or higher

For a complete list of dependencies that will be installed, you can look at `honeygrove_install`.
The dependencies will be installed via `apt` and `pip3`.

## Installing honeygrove

- clone the repository or download and unzip it
- copy the `/honeygrove` directory where you want to install honeygrove (a link to `/usr/bin` can optionally be created automatically at the end of installation process)
- run `honeygrove_install` with root privileges to install all dependencies
- during installation process, choose if you want to install broker
- remember to look at `config.py` before you start honeygrove for the first time

## Configuration
All configuration is done in `config.py`:

| configurable variable | Description |
| -------------------- | ----------- |
| `HPID`               | identifies the honeypot |
| `machine_name`       | host name that is used in the services (this has nothing to do with the real host name) |
| `hp_description`     | describe your honeypot (e.g. location) |
| `resources`          | path to the directory for various resources for the honeypot |
| `logpath`            | path of the local log file |
| `listenServicePorts` | ports on wich the "ListenService" should listen |
| `listenServiceName`  | name of the "ListenService" |
| `tcpFlagSnifferName`  | name of the "TcpFlagSniffer" |
| `httpResponseHeader` | header that will be send during a http response |
| `httpHTMLDictionary` | dictionary of the supported pages |
| `httpResources`      | path to the resources for the HTTPService |