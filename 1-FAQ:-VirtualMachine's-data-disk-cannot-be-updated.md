Till to version v2.8.x, [`azure_rm_virtualmachine`](https://docs.ansible.com/ansible/latest/modules/azure_rm_virtualmachine_module.html) doesn't support data_disk update at all. If user want to modify the data_disk item, use [`azure_rm_manageddisk`](https://docs.ansible.com/ansible/2.8/modules/azure_rm_manageddisk_module.html) to manage it (Named as `azure_rm_managed_disk` if version less than 2.8.0).

In `azure_rm_manageddisk` module, the `managed_by` option can attach/detach the disk to a VM with cache option as `attach_caching`.
* If both of this option are not defined, nothing will be changed.
* If user wants to detach the disk to a VM, explicitly set the `managed_by` to empty string `''`.

Example can be found at: [Sample playbook](https://github.com/ansible/ansible/blob/69ca89858c9a36cdde9d262ca5361dfec8c89b7d/test/integration/targets/azure_rm_manageddisk/tasks/main.yml#L366-L410)