---
title: Stolon
summary: A description of the Hig Availability tool Stolon, and how to use it
authors:
  - Sebas Mannem
  - Snehal Kapure
date: 2025-11-11
---

# Stolon

**Stolon** is a PostgreSQL High Availability (HA) tool that uses **etcd** (or another key/value store) for consensus.

This means etcd ensures the entire cluster shares the same configuration, and Stolon uses that configuration to create and manage an HA PostgreSQL cluster.

Stolon provides, among other things:

- One-time initialization of the cluster
- Cloning the master to the standbys
- Management of replication
- Management of High Availability
- Routing 25432 to 5432 on the master (stolon-proxy)
- Configuration management (pg_hba.conf and postgresql.conf)

Stolon is an open-source project maintained by the community.

- [rpmbuilder Releases on GitHub](https://github.com/pgvillage-build/rpmbuilder)
- [pgvillage Repository](https://github.com/pgvillage/pgvillage/releases)

> **Intent:**  
> The goal is to get these two pull requests merged upstream so separate builds are no longer required.

## Requirements

For a stolon, the following components are needed:

- **Stolon binaries**  
  Installed in `/usr/bin/` by the stolon package (`stolon_bin_path`; deployments from before PgVillage v2.0.1 may still
  have them in `/usr/local/bin/`):

- `stolonctl` – CLI management tool
- `stolon-keeper` – PostgreSQL manager
- `stolon-proxy` – TCP proxy for forwarding traffic to the master
- `stolon-sentinel` – Cluster manager

- **Systemd files**  
  Deployed by Ansible to `/etc/systemd/system/`:

- `stolon-keeper.service`
- `stolon-proxy.service`
- `stolon-sentinel.service`

- **The stolon config files**
  Deployed by Ansible to `/etc/sysconfig/`:

- `stolon-stkeeper`
- `stolon-stproxy`
- `stolon-stsentinel`

- a working etcd and configuration to access it
  - We use the standard ports, but if not, then the custom port must be configured
  - We don't yet use etcd with tls / client certificate, but if so, then the certificates need to be available and configured
- stolon takes care of all postgres matters, including initialization, cloning, and starting Postgres
  - stolon needs the paths to the correct postgres binaries, datadir, and waldir
  - is located in `/etc/sysconfig/stolon-stkeeper`

## Usage

Configuration and management of Stolon are fully implemented in PgVillage.

Furthermore, it is important to be able to use `stolonctl` in particular to query information and (if necessary) make adjustments.

`stolonctl` requires a few configuration parameters so that it knows how to connect to etcd and which cluster it operates on (we use only one, but the configuration is still necessary).

With these parameters set, stolonctl can be used under any user (connect to etcd via the API).

A few examples:

## Check Status

### Setting up Environment Variables

```bash
export STOLONCTL_CLUSTER_NAME=stolon-cluster
export STOLON_CTL_STORE_BACKEND=etcdv3
```

### Check Cluster Status

```bash
[root@gurus-pgsdb-server1 sysconfig]#/usr/bin/stolonctl status
```

=== Active Sentinels ===
ID LEADER
3b05c06e true
6b467314 false
7ae581ff false
902f6b4d false

=== Active Proxies ===
ID
09605cac
308fcad1
4a1634ea
534074d4

=== Keepers ===

UID HEALTHY PG_LISTEN_ADDRESS PG_HEALTHY PG_WANTED_GEN PG_CURRENT_GEN
gurus-pgsdb-server1 true 10.0.4.42:5432 true 33 33
gurus-pgsdb-server2 true 10.0.4.43:5432 true 55 55
gurus-pgsdb-server3 true 10.0.4.44:5432 true 33 33
gurus-pgsdb-server4 true 10.0.4.45:5432 true 33 33

===Cluster Info===
MasterKeeper: gurus-pgsdb-server2

== Keepers/DB Tree ==
gurus-pgsdb-server2 (master)
├─ gurus-pgsdb-server4
├─ gurus-pgsdb-server3
└─ gurus-pgsdb-server1

---

## Query the current configuration

```bash
#set up config required for stolonctl

export STOLONCTL_CLUSTER_NAME=stolen-cluster

export STOLONCTL_STORE_BACKEND=etcdv3

# Request cluster spec

[root@gurus-pgsdb-server1 sysconfig]# /usr/bin/stolonctl spec

Outcome:

{

"initMode": "new",
"defaultSUReplAccessMode": "strict",
"pgParameters": {
"archive_command": "/opt/wal-g/scripts/archive.sh %p",
"archive_mode": "on",
"datestyle": "ISO, MDY",
"default_text_search_config": "pg_catalog.english",
"dynamic_shared_memory_type": "posix",
"effective_cache_size": "5822MB",
"idle_in_transaction_session_timeout": "60 minutes",
"lc\_messages": "en\_US.UTF-8",
"LC_MONETARY": "en_US.UTF-8"
"lc_numeric": "C.UTF-8",
"lc_time": "en_US.UTF-8",
"listen_addresses": "['*']",
"log_connections": "on",
"log_destination": "csvlog",
"log_directory": "/var/log/postgresql",
"log_disconnections": "on",
"log_error_verbosity": "verbose",
"log_file_mode": "0600",
"log_filename": "postgresql-%Y%m%d.log",
"log_line_prefix": "%m [%p%: [%l-1] db=%d,user=%u,app=%a,client=%h ",
"log_min_duration_statement": "5000",
"log_min_error_statement": "error",
"log_min_messages": "warning",
"log_rotation_age": "1d",
"log_rotation_size": "1GB",
"log_statement": "ddl",
"log_timezone": "Europe/Amsterdam",
"log_truncate_on_rotation": "on",
"logging_collector": "on",
"max_connections": "100",
"max_parallel_workers": "8",
"max_parallel_workers_per_gather": "2",
"max_wal_senders": "3",
"max_wal_size": "76762MB",
"max_worker_processes": "8",
"min_wal_size": "25587MB",
"restore_command": "/opt/wal-g/scripts/archive_restore.sh cluster1 %f %p",
"shared_buffers": "1940MB",
"ssl": "true",
"ssl_ca_file": "/data/postgres/data/certs/root.crt",
"ssl_cert_file": "/data/postgres/data/certs/server.crt",
"ssl_key_file": "/data/postgres/data/certs/server.key",
"statement_timeout": "60min",
"timezone": "Europe/Amsterdam",
"wal_level": "archive",
"work_mem": "29813kB"

},

"pgHBA": [

[local] all all ident

"hostssl postgres avchecker samenet cert",

hostssl vcbe_db cims_rw sanet scram-sha-256,

"hostssl all all samenet cert"

\]
```

## Update cluster config

```bash
set up configuration required for stolonctl

export STOLONCTL_CLUSTER_NAME=stolon-cluster

export STOLONCTL_STORE_BACKEND=etcdv3

# adjust cluster spec

/usr/bin/stolonctl update -f /data/postgres/data/stolon\_custom\_config.yml --patch

The command should give no output (if it works correctly).

# Patch

Incidentally, the patch offers options to adjust configurations, but this configuration "comes alongside."

Settings that do not receive a value from the custom_config file retain their current configuration.

The entire configuration can also be completely adjusted by first setting it with the `spec` option in a file, then making adjustments, and finally reloading without the `--patch` option using `stolonctl update`.

set up configuration required for stolonctl

export STOLONCTL_CLUSTER_NAME=stolon-cluster

export STOLONCTL_STORE_BACKEND=etcdv3


# dumping
/usr/bin/stolonctl spec > /tmp/stolon_custom_config.yml

# adjust
edit /tmp/stolon_custom_config.yml


# Check if it's still JSON.
cat /tmp/stolon\_custom\_config.yml \| python -m json.tool

#read cluster specification
/usr/bin/stolonctl update -f /data/postgres/data/stolon_custom_config.yml
```

## Help

To list all options of `stolonctl`, you can run the command with the `-h` option:

```bash
stolonctl -h
Or use the `--help` option:
stolonctl --help

[root@gurus-pgsdb-server1 sysconfig]# /usr/bin/stolonctl

stolon command line client

Usage:

stolonctl [Flags]
stolonctl [command]
```

Available Commands:
manage cluster data  
Manage current cluster data

Failkeeper - Force keeper as "temporarily" failed. The sentinel will compute new cluster data, considering it as failed, and then restore its state to the actual one.

help  
&nbsp;&nbsp;Help about any command

```bash
| Command | Description |
|----------|-------------|
| `initialize` | Initialize a new cluster |
| `promote` | Promote a standby to primary |
| `register` | Register stolon keepers for service discovery |
| `removekeeper` | Removes keeper from cluster data |
| `spec` | Retrieve current cluster specification |
| `status` | Display the current cluster status |
| `update` | Update cluster configuration |
| `version` | Show stolonctl version |

# Flags:

--cluster-name string            cluster name
-h, --help                       help for stolonctl
--kube-context string             name of the kubeconfig context to use
--kube-namespace string           name of the Kubernetes namespace to use

--kube-resource-kind string       the Kubernetes resource kind to be used to store Stolon cluster data
                                  and perform sentinel leader election (currently, only "configmap" is supported).

--kubeconfig string               path to kubeconfig file. Overrides $KUBECONFIG
--log-level string                debug, info (default), warn or error (default "info")
--metrics-listen-address string   metrics listen address, e.g., "0.0.0.0:8080" (disabled by default)
--store-backend string            store backend type (etcdv2/etcd, etcdv3, consul, or kubernetes)
--store-ca-file string            verify certificates of HTTPS-enabled store servers using this CA bundle
--store-cert-file string          certificate file for client identification to the store
--store-endpoints string          a comma-delimited list of store endpoints
                                  (use https scheme for TLS communication)
                                  (defaults: http://127.0.0.1:2379 for etcd, http://127.0.0.1:8500 for consul)
--store-key string                private key file for client identification to the store
--store-prefix string             the store base prefix (default "stolon/cluster")
--store-skip-tls-verify           skip store certificate verification (insecure!!!)
--store-timeout duration          store request timeout (default 5s)
--version                         version for stolonctl
```

Use `stolonctl [command] --help` for more information about a specific command.

---

## When Nothing Else Works

In some cases, Stolon may fail to recover automatically.

The situation was as follows:

- The 3rd node was (according to Stolon) the master.
- The 3rd node had issues with the datadir and refused to start again.
- The other nodes were also not okay anymore.

This has been resolved by reinitializing the cluster:

---

```bash
# Set up configuration required for `stolonctl`.

export STOLONCTL_CLUSTER_NAME=stolon-cluster
export STOLONCTL_STORE_BACKEND=etcdv3

# reinitialize
/usr/bin/stolonctl init
```

!!! Note

    Preferably perform a point-in-time restore!!!

There is a "are you sure" prompt and then the cluster information is cleared afterwards.

Once confirmed, the existing cluster metadata will be cleared.

---

After that, the backup was discarded and restored.

This approach is **not recommended** for production use.

It is better to use the [Point in time restore](../operate/backup-and-restore/point_in_time_restore.md) playbook (`restore.yml`). It also executes an init, but with `initMode: pitr`, so a keeper restores the backup with `restore.sh` and replays the WAL with `archive_restore.sh <cluster> %f %p`. Don't restore with `wal-g backup-fetch` directly.

## Multi-instance

How to configure this for several clusters on the same hosts. See [Multi-instance](../deploy/multi-instance.md)
for the feature, and the [defaults](https://github.com/pgvillage/ansible-role-stolon/blob/main/defaults/main.yml) of the role for all its variables.

PostgreSQL can be deployed multi-instance, which means that multiple PostgreSQL processes are running separately next to each other.
To separate resources, one can run them as multiple systemd services and manage them with cgroups.
To separate disk space, one can specify data directories and WAL directories on separate filesystems.
There are other options, but this is the way the stolon role deploys multiple clusters on (virtual or physical) servers.

To configure stolon to deploy and maintain multiple clusters, edit the stolon config (e.g. `inventories/standard/group_vars/all/stolon.yml`) and configure separate `stolon_clusters`.
There are 3 main chapters, and for all three the configuration can set defaults (used for all clusters),
which can be overridden by cluster specific values (in `stolon_clusters`):

- Defaults in `stolon_default_sysconfig` can be overridden in `stolon_clusters[clustername].sysconfig`
- Defaults in `stolon_default_custom_config` can be overridden in `stolon_clusters[clustername].custom_config`
- Defaults in `stolon_default_cgroups` can be overridden in `stolon_clusters[clustername].cgroups`

### `stolon_clusters`

Dictionary with one entry per stolon cluster (Postgres instance) running on the hosts in `stolon_host_group`.
The key is the cluster name. For every entry separate sentinel, keeper and proxy services are deployed.

### SYSCONFIG

Stolon primarily works with environment variables set by systemd when starting the services.
Defaults can be set in `stolon_default_sysconfig`, per cluster they can be overridden in `stolon_clusters[clustername].sysconfig`
The settings can be set for all 3 components of stolon (`keeper`, `proxy`, and `sentinel`).
You can set the following options:

#### Keeper
Settings written to the sysconfig (environment) files of the stolon services of that instance.

| Key                           | Description                                                                     |
|-------------------------------|---------------------------------------------------------------------------------|
| `stkeeper.cluster_name`       | Stolon cluster name used by the keeper.                                         |
| `stkeeper.pg_port`            | Port Postgres listens on. Must be unique per host.                               |
| `stkeeper.data_dir`           | Keeper data directory for this instance.                                        |
| `stkeeper.pgdata_dir`         | PGDATA of the instance (usually `<data_dir>/postgres`).                          |
| `stkeeper.wal_dir`            | Keeper WAL directory for this instance.                                         |
| `stkeeper.pgwal_dir`          | Postgres WAL directory (pg_wal) for this instance.                              |

#### Proxy
Settings written to the sysconfig (environment) files of the stolon services of that instance.

| Key                           | Description                                                                     |
|-------------------------------|---------------------------------------------------------------------------------|
| `stproxy.cluster_name`        | Stolon cluster name used by the proxy.                                          |
| `stproxy.port`                | Port the stolon proxy listens on. Must be unique per host.                       |

#### Sentinel
Settings written to the sysconfig (environment) files of the stolon services of that instance.

| Key                           | Description                                                                     |
|-------------------------------|---------------------------------------------------------------------------------|
| `stsentinel.cluster_name`     | Stolon cluster name used by the sentinel.                                       |

### Stolon config

Stolon allows for setting cluster config in etcd, managed by stolon on a cluster wide level.

#### PostgreSQL settings

PostgreSQL settings (`postgresql.conf`) can be defaulted in `stolon_default_custom_config.pgParameters`
and overruled per cluster in `stolon_clusters[clustername].custom_config.pgParameters`.

All PostgreSQL settings can be configured, but some are crucial to be properly set to a specific value for proper working of replication and other cluster options.
Stolon overrules them when required. Please see [postgresqlco.nf](https://postgresqlco.nf/) for all available settings

In our examples, we have set the following options:

| Key                                  | Description                                                        |
|--------------------------------------|--------------------------------------------------------------------|
| `pgParameters.log_directory`         | Postgres log directory, typically `{{ stolon_pg_log_directory }}/<name>`. |
| `pgParameters.archive_command`       | Instance aware wal-g archive command, e.g. `/opt/wal-g/scripts/archive.sh <name> %p`. |

#### pgHBA

Stolon manages HBA rules, and allows administrators to set certain HBA rules.
The HBA rules can be added to `stolon_clusters[clustername].custom_config.pgHBA`.

#### Example

!!! example
    ```yaml
    stolon_clusters:
      cluster1:
        custom_config:
          pgParameters:
            log_directory: "{{ stolon_pg_log_directory }}/cluster1"
    ```


### CGROUPS

systemd resource control settings applied to every stolon instance (keeper) by default.
Keys are systemd resource control directives (see `man systemd.resource-control`).

#### Example

!!! example
    ```yaml
    stolon_default_cgroups:
      CPUQuota: 100%
      MemoryHigh: 8G
    ```

Use this to prevent one instance from starving the other instances on the same host.
You can set specific settings in `stolon_clusters[clustername].cgroups`.

### Example

!!! example
    ```yaml
    stolon_multicluster: true
    stolon_clusters:
      cluster1:
        cgroups:
          CPUQuota: 200%
        sysconfig:
          stsentinel:
            cluster_name: cluster1
          stkeeper:
            cluster_name: cluster1
            pg_port: 5433
            data_dir: "{{ postgresql_data_mountpoint }}/cluster1"
            pgdata_dir: "{{ postgresql_data_mountpoint }}/cluster1/postgres"
            wal_dir: "{{ stolon_wal_dir }}/cluster1/wal"
            pgwal_dir: "{{ stolon_wal_dir }}/cluster1/wal"
          stproxy:
            cluster_name: cluster1
            port: 25433
        custom_config:
          pgParameters:
            log_directory: "{{ stolon_pg_log_directory }}/cluster1"
          pgHBA:
            - "hostssl db1 user1 1.2.3.4/32 scram-sha-256"
      cluster2:
        sysconfig:
          stsentinel:
            cluster_name: cluster2
          stkeeper:
            cluster_name: cluster2
            pg_port: 5434
            data_dir: "{{ postgresql_data_mountpoint }}/cluster2"
            pgdata_dir: "{{ postgresql_data_mountpoint }}/cluster2/postgres"
            wal_dir: "{{ stolon_wal_dir }}/cluster2/wal"
            pgwal_dir: "{{ stolon_wal_dir }}/cluster2/wal"
          stproxy:
            cluster_name: cluster2
            port: 25434
        custom_config:
          pgParameters:
            log_directory: "{{ stolon_pg_log_directory }}/cluster2"
          pgHBA:
            - "hostssl db2 user2 5.6.7.8/32 scram-sha-256"
    ```

### Comments

- `pg_port` and `stproxy.port` must be unique per host and opened in [`firewall_ports`](firewalld.md#multi-instance).
- `pgdata_dir` and `pg_port` must match the corresponding entry in [`walg_clusters`](wal-g.md#multi-instance).
- `wal_dir` and `pgwal_dir` must be a subfolder of the wal disk of the cluster (mounted on
  `{{ stolon_wal_dir }}/<cluster>`), not the mount point itself: the keeper removes and recreates it. min_wal_size and
  max_wal_size are sized from the size of that disk. Deployments that have the wal in `{{ stolon_wal_dir }}/<cluster>` itself are moved by
  `tasks/stolon_wal_subfolder.yml` (in the stolon plays of `functional-all.yml`, `minimal.yml` and
  `rollout_new_certs.yml`); the keepers are stopped while it moves.
- The cluster name should match a bucket in [`rustfs_buckets`](rustfs.md#multi-instance).
