security.lightwell.nexus_api
============================

An Ansible role for making a call to the Sonatype Nexus API.

Role Variables
--------------

The following variables are required for this role.

| Variable Name                                | Required | Default Value | Description                                                                                   |
|----------------------------------------------|:--------:|---------------|----------------------------------------------------------------------------------------------|
| nexus_api_method                             | Yes      | None          | The HTTP method value to use for the API call.
| nexus_api_path                               | Yes      | None          | The server subpath to use for the API call. |
| nexus_api_body                               | No       | None          | A dict containing the body information to be sent as part of the API call. This only applies to calls that are not using the `GET` HTTP method.

The following variables are used to configure the connection to the Sonatype Nexus API.

| Variable Name                                | Required | Default Value        | Description                                                                                   |
|----------------------------------------------|:--------:|----------------------|----------------------------------------------------------------------------------------------|
| nexus_api_scheme                             | No       | https                | The HTTP scheme used to connect to the Nexus API. Valid values are `http` and `https`.
| nexus_api_hostname                           | No       | `inventory_hostname` | The hostname of the Nexus API server.
| nexus_api_port                               | No       | 8082                 | The port number used to connect to the Nexus API.
| nexus_api_admin_username                     | No       | `ansible_user`       | The username of a user with admin rights against the Nexus API.
| nexus_api_admin_password                     | No       | `ansible_password`   | The password of a user with admin rights against the Nexus API.

The result of the api call is returned in the nexus_api_result var.


Example Playbook
----------------

The following playbook shows how to create a Nexus repository.

```yaml
---
- name: Check the Nexus API Status
  hosts: nexus_servers
  gather_facts: false

  tasks:
    - name: Check the status endpoint
      ansible.builtin.include_role:
        name: security.lightwell.nexus_api
        apply:
          vars:
            nexus_api_path: "service/rest/v1/status"
            nexus_api_method: "GET"
```

License
-------

GPL-2.0-or-later

Author Information
------------------

Derek Waters (dwaters@redhat.com)
