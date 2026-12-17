security.lightwell.nexus_config_lightwell
=========================================

An Ansible role for creating and updating repositories in Sonatype Nexus.

Role Variables
--------------

The following variables are required for this role.

| Variable Name                                | Required | Default Value | Description                                                                                   |
|----------------------------------------------|:--------:|---------------|----------------------------------------------------------------------------------------------|
| nexus_config_lightwell_include_demo_maven    | No       | False         | Indicates whether to create the demo maven (Java) repositories in Nexus.
| nexus_config_lightwell_include_prod_maven    | No       | False         | Indicates whether to create the live maven (Java) repositories in Nexus.
| nexus_config_lightwell_include_prod_pypi     | No       | False         | Indicates whether to create the live pypi (Python) repositories in Nexus.
| nexus_config_lightwell_include_prod_npm      | No       | False         | Indicates whether to create the live npm (Javascript) repositories in Nexus.
| nexus_config_lightwell_security_username                  | No       | None          | The Lightwell service username (org-id|account). Defaults to env var LIGHTWELL_USER
| nexus_config_lightwell_security_password                  | No       | None          | The Lightwell service token. Defaults to env var LIGHTWELL_TOKEN

The following variables are used to configure the connection to the Sonatype Nexus API.

| Variable Name                                | Required | Default Value        | Description                                                                                   |
|----------------------------------------------|:--------:|----------------------|----------------------------------------------------------------------------------------------|
| nexus_api_scheme                             | No       | https                | The HTTP scheme used to connect to the Nexus API. Valid values are `http` and `https`.
| nexus_api_hostname                           | No       | `inventory_hostname` | The hostname of the Nexus API server.
| nexus_api_port                               | No       | 8082                 | The port number used to connect to the Nexus API.
| nexus_api_admin_username                     | No       | `ansible_user`       | The username of a user with admin rights against the Nexus API.
| nexus_api_admin_password                     | No       | `ansible_password`   | The password of a user with admin rights against the Nexus API.

Repositories Configured
----------------
The following table shows the list of repositories that will be configured by this role.

| Repository Name                | Format | Type  | Prod/Demo | Description                                                                           |
|--------------------------------|--------|-------|-----------|--------------------------------------------------------------------------------------|
| lightwell-validated-java-demo  | Maven  | Proxy | Demo      | A Proxy for accessing the demo Lightwell Validated Java Maven repository
| lightwell-remediated-java-demo | Maven  | Proxy | Demo      | A Proxy for accessing the demo Lightwell Remediated Java Maven repository
| lightwell-enabled-maven-demo   | Maven  | Group | Demo      | A Group aggregating the Lightwell Demo repositories and the Maven Central repository
| lightwell-validated-java       | Maven  | Proxy | Prod      | A Proxy for accessing the Lightwell Validated Java Maven repository
| lightwell-remediated-java      | Maven  | Proxy | Prod      | A Proxy for accessing the Lightwell Remediated Java Maven repository
| lightwell-enabled-maven        | Maven  | Group | Prod      | A Group aggregating the Lightwell repositories and the Maven Central repository
| npmjs-default                  | NPM    | Proxy | Prod      | A Proxy for accessing the public npmjs.org Javascript repository
| lightwell-validated-javascript | NPM    | Proxy | Prod      | A Proxy for accessing the Lightwell Validated Javascript repository
| lightwell-enabled-npm          | NPM    | Group | Prod      | A Group aggregating the Lightwell repositories and the npmjs.org repository
| pypi-default                   | PyPI   | Proxy | Prod      | A Proxy for accessing the public PyPI Python repository
| lightwell-validated-python     | PyPI   | Proxy | Prod      | A Proxy for accessing the Lightwell Validated Python repository
| lightwell-remediated-python    | PyPI   | Proxy | Prod      | A Proxy for accessing the Lightwell Remediated Python repository
| lightwell-enabled-pypi         | PyPI   | Group | Prod      | A Group aggregating the Lightwell Python repositories and the public PyPI repository

Example Playbook
----------------

The following playbook shows how to create a Nexus repository.

```yaml
---
- name: Apply Nexus Configuration
  hosts: nexus_servers
  gather_facts: false

  tasks:
    - name: Configure Lightwell in Sonatype Nexus
      ansible.builtin.include_role:
        name: security.lightwell.nexus_config_lightwell
```

License
-------

GPL-2.0-or-later

Author Information
------------------

Derek Waters (dwaters@redhat.com)
