security.lightwell.nexus_set_repo
=================================

An Ansible role for creating and updating repositories in Sonatype Nexus.

Role Variables
--------------

The following variables are required for this role.

| Variable Name                                | Required | Default Value | Description                                                                                   |
|----------------------------------------------|:--------:|---------------|----------------------------------------------------------------------------------------------|
| nexus_set_repo_format                        | Yes      | None          | The repository format to be created or updated. Refer to the [Sonatype Nexus API Docs](https://help.sonatype.com/en/api-reference.html) for a list of valid values
| nexus_set_repo_type                          | Yes      | None          | The repository type to be created or updated. Valid values are `group`, `hosted` or `proxy` |
| nexus_set_repo_details                       | Yes      | None          | A dict containing the full definition for the repository. Refer to the [Sonatype Nexus API Docs](https://help.sonatype.com/en/api-reference.html) for the full structure for each repository format and type

The following variables are used to configure the connection to the Sonatype Nexus API.

| Variable Name                                | Required | Default Value        | Description                                                                                   |
|----------------------------------------------|:--------:|----------------------|----------------------------------------------------------------------------------------------|
| nexus_api_scheme                             | No       | https                | The HTTP scheme used to connect to the Nexus API. Valid values are `http` and `https`.
| nexus_api_hostname                           | No       | `inventory_hostname` | The hostname of the Nexus API server.
| nexus_api_port                               | No       | 8082                 | The port number used to connect to the Nexus API.
| nexus_api_admin_username                     | No       | `ansible_user`       | The username of a user with admin rights against the Nexus API.
| nexus_api_admin_password                     | No       | `ansible_password`   | The password of a user with admin rights against the Nexus API.


Example Playbook
----------------

The following playbook shows how to create a Nexus repository.

```yaml
---
- name: Create the test_repo Pypi Proxy repository
  hosts: nexus_servers
  gather_facts: false

  tasks:
    - name: Set Repo Details
      ansible.builtin.include_role:
        name: security.lightwell.nexus_set_repo
        apply:
          vars:
            nexus_set_repo_format: pypi
            nexus_set_repo_type: proxy
            nexus_set_repo_details:
              name: test_repo
              format: pypi
              type: proxy
              online: true
              storage:
                blobStoreName: default
                strictContentTypeValidation: true
                writePolicy: "ALLOW"
              proxy:
                remoteUrl: "https://pypi.org/"
                contentMaxAge: -1
                metadataMaxAge: 1440
                preserveEncodedCharacters: false
              negativeCache:
                enabled: true
                timeToLive: 1440
              httpClient:
                authentication: null
              pypi:
                suffix: "/simple"
                removeQuarantinedVersions: false
```

License
-------

GPL-2.0-or-later

Author Information
------------------

Derek Waters (dwaters@redhat.com)
