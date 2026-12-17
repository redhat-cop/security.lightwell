security.lightwell.nexus_get_repo
=================================

An Ansible role for retrieving repository information from Sonatype Nexus.

Role Variables
--------------

The following variables are required for this role.

| Variable Name                                | Required | Default Value | Description                                                                                   |
|----------------------------------------------|:--------:|---------------|----------------------------------------------------------------------------------------------|
| nexus_get_repo_format                        | Yes      | None          | The repository format to be retrieved. Refer to the [Sonatype Nexus API Docs](https://help.sonatype.com/en/api-reference.html) for a list of valid values
| nexus_get_repo_type                          | Yes       | None         | The repository type to be retrieved. Valid values are `group`, `hosted` or `proxy` |
| nexus_get_repo_name                          | Yes       | None         | The name of the repository to retrieve.

The following variables are used to configure the connection to the Sonatype Nexus API.

| Variable Name                                | Required | Default Value        | Description                                                                                   |
|----------------------------------------------|:--------:|----------------------|----------------------------------------------------------------------------------------------|
| nexus_api_scheme                             | No       | https                | The HTTP scheme used to connect to the Nexus API. Valid values are `http` and `https`.
| nexus_api_hostname                           | No       | `inventory_hostname` | The hostname of the Nexus API server.
| nexus_api_port                               | No       | 8082                 | The port number used to connect to the Nexus API.
| nexus_api_admin_username                     | No       | `ansible_user`       | The username of a user with admin rights against the Nexus API.
| nexus_api_admin_password                     | No       | `ansible_password`   | The password of a user with admin rights against the Nexus API.

The resultant repository data is returned in the nexus_get_repo_result var.


Example Playbook
----------------

The following playbook shows how to get Nexus repository information.

```yaml
---
- name: Get the details of the test_repo Maven Group repository.
  hosts: nexus_servers
  gather_facts: false
  vars:
    __check_repo_name: test_repo

  tasks:
    - name: Get Repo details
      ansible.builtin.include_role:
        name: security.lightwell.nexus_get_repo
        apply:
          vars:
            nexus_get_repo_format: maven
            nexus_get_repo_type: group
            nexus_get_repo_name: "{{ __check_repo_name }}"

    - name: Show details
      ansible.builtin.debug:
        var: nexus_get_repo_result
```

License
-------

GPL-2.0-or-later

Author Information
------------------

Derek Waters (dwaters@redhat.com)
