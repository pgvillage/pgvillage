---
title: Custom group names
summary: Running PgVillage with custom inventory group names
authors:
  - Sebas Mannem
date: 2026-10-08
---

# Custom group names

The default inventory group names chosen for PgVillage are:

- `hacluster`: This group should hold all PostgreSQL database nodes and will receive PostgreSQL, Stolon, WAL-G and other database server tooling.
- `backup`: This group can have one backup server. PgVillage will deploy RustFS on it, to be used as an S3 endpoint.
- `router`: All servers in this group will receive HAProxy, Keepalived and PgRoute66.
- `chainsmith_controller` (optional): the one host that generates the certificate chain; default the first host in
  `localhosts`.
- `chainsmith_nodes` (optional): the hosts that receive certificates; default the hosts in `hacluster` and `backup`.
  See [Chainsmith](../tools/chainsmith.md).

!!! note
    The servers in the `router` group can be the same servers as in the `hacluster` group.

Should you want to use custom group names, you can do so with a few inventory and playbook changes.

## Running with custom group names

In this example, we change to the following group names:

- `hacluster` > `pgnodes`
- `backup` > `minio`
- `router` > `pgroute66`

### Step 1: Override role group names

Some roles have a parameter to set the inventory group of the database nodes.
The reference inventories set these to `hacluster`.
Set them in your inventory to the new group name instead:

!!! example
    ```yaml
    etcd_master_group_name: pgnodes
    pgroute66_pgnodes_group: pgnodes
    stolon_host_group: pgnodes
    ```

### Step 2: Update values with group names as keys

Some values are dictionaries with group names as keys.
One example is `linux_packages`, which sets the specific packages to be installed on `hacluster` nodes, `backup` nodes, etc.
If you have already overridden them in your inventory, update the keys.
If not, copy them from the roles, update them and add them to your inventory.

List of values containing group names as keys:

- `chainsmith_users`
- `linux_groups`
- `linux_packages`
- `linux_rhsm_poolids` (only when using RHSM)
- `linux_users`

!!! warning
    The linux role builds `linux_packages` from its package lists for the package manager of the host, plus the
    PostgreSQL packages of every version in `linux_pg_versions`. When overriding it, start from the value the role
    computes for your hosts (e.g. `ansible <host> -m ansible.builtin.debug -a var=linux_packages`) and rename the group
    keys, so the result keeps all packages, including the PostgreSQL packages.

### Step 3: Move group specific inventory config

The reference inventories also contain config specific for servers in certain groups.
As the group names have changed, these folders need to be renamed as well.

!!! example
    ```bash
    mv environments/{ENV}/group_vars/{hacluster,pgnodes}
    mv environments/{ENV}/group_vars/{backup,minio}
    mv environments/{ENV}/group_vars/{router,pgroute66}
    ```

### Step 4: Update the hosts file

The new groups should be known to Ansible.
Update the hosts file (`environments/{ENV}/hosts`) as required. The certificate recipients default to `hacluster`
and `backup`: make your renamed groups children of `chainsmith_nodes` (instead of setting the variable
`chainsmith_nodes`):

```yaml
all:
  children:
    chainsmith_nodes:
      children:
        pgnodes:
        minio:
```

### Step 5: Update the playbooks

The new groups should be properly referred to in the playbooks.
Update the following as required:

- `functional-all.yml`: the `groups` of its steps; set them in the inventory with `pgvillage_roles` (see
  [Roles in functional-all.yml](steps.md)) instead of changing the playbook
- `rollout_new_certs.yml`: the `hosts:` lists of all plays
- `uninstall.yml`: the `when:` condition referring to `groups['hacluster']` and `groups['router']`

!!! example
    ```bash
    for PB in rollout_new_certs.yml uninstall.yml; do
      sed -i.bak \
        -e 's/hacluster/pgnodes/g' \
        -e 's/backup/minio/g' \
        -e 's/router/pgroute66/g' \
        "${PB}"
    done
    ```

!!! warning
    The above example is a crude instrument, and also changes tags and task names (e.g. `backup`).
    It is better to update the playbooks manually, and review the changes (e.g. with `git diff`) either way.
