Role Name
=========

osv_get

A brief description of the role goes here.

Downloads a Lightwell Open Source Vulnerability (OSV) catalog,
compares it with a local reference, and prints the vulnerabilities that are new or whose file content has changed.

Requirements
------------

Ansible (the `ansible.builtin` modules used here ship with ansible-core).
The `community.general` collection, which provides `community.general.read_csv`.

```bash
ansible-galaxy collection install community.general
```

Role Variables
--------------

The osv_get role uses the following variables, which can be overridden in the playbook or via command line:

| Variable                 | Default                                                                   | Description                                                                                 |
|--------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| `lightwell_user`         | `{{ lookup('ansible.builtin.env', 'LIGHTWELL_USER') }}`                 | HTTP username for Lightwell API (read from environment)                                   |
| `lightwell_token`        | `{{ lookup('ansible.builtin.env', 'LIGHTWELL_TOKEN') }}`                | HTTP token/password for Lightwell API (read from environment)                             |
| `lightwell_tier_osv`     | `lightwell`                                                               | Lightwell tier (`lightwell` or `public-lightwell-demo`)                                   |
| `lightwell_tech_osv`     | `java`                                                                    | Technology to track (`java`, `python`, or `javascript`)                                   |
| `lightwell_stage_osv`    | `remediated`                                                              | Type of fix (`remediated` or `predisclosure`)                                             |
| `lightwell_manifest_force`| `false`                                                                   | When `true`, download manifest even if server would return 304                            |
| `osv_get_reference_method`| `local`                                                                   | How to get and save the reference manifest (`local` only currently supported)             |
| `osv_get_local_basedir`  | `{{ lookup('ansible.builtin.env', 'PWD') | default(lookup('ansible.builtin.env', 'CD'), true) }}` | Base directory for storing OSV files                                                      |
| `osv_get_local_dir`      | `{{ osv_get_local_basedir }}/{{ lightwell_tier_osv }}/{{ lightwell_tech_osv }}/{{ lightwell_stage_osv }}` | Directory where reference manifest is saved                                               |
| `osv_get_local_manifest_ref` | `{{ osv_get_local_dir }}/PULP_MANIFEST.ref`                           | Path to the reference manifest file                                                       |
| `osv_get_inform_method`  | `debug`                                                                   | How to inform about new/modified OSV files (`debug` only currently supported)             |
| `osv_get_no_log`         | `true`                                                                    | Whether to no_log sensitive tasks (credentials)                                           |

Override variables with `-e` when running the playbook:
```bash
ansible-playbook security.lightwell.osv_get -e lightwell_tech_osv=python -e lightwell_stage_osv=predisclosure
```

Dependencies
------------

None.

Example Playbook
----------------

    - hosts: localhost
      roles:
         - { role: osv_get }

License
-------

MIT-0

Author Information
------------------

Eric Lavarde <elavarde@redhat.com>
