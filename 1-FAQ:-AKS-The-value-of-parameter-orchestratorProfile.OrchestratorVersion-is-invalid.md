Error message: The value of parameter orchestratorProfile.OrchestratorVersion is invalid.

The `kubernetes_version` for `azure_rm_aks` module is not supported by AKS service currently.

From Ansible v2.8, the [`azure_rm_aksversion_facts` module](https://docs.ansible.com/ansible/2.8/modules/azure_rm_aksversion_facts_module.html) can get the list of supported version of AKS service.
