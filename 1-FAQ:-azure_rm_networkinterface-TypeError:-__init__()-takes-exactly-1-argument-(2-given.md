The root cause is because the `azure-mgmt-network`'s version is too old for Ansible v2.7.X. It uses 1.7.1 while some other tools like Azure CLI upgrades it to 2.4.0. With the incorrect version, networkinterface  module will fail with error message like you reported.

To make the version < v2.8.0 works, user may need to force install the lower version of `azure-mgmt-network`.

Currently, we updated the `azure-mgmt-network` library version to 2.3.0 in Ansible and make the networkinterface works with this version in PR [#47639](https://github.com/ansible/ansible/pull/47639). Ansible v2.8 should work properly.