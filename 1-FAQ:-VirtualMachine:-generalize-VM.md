If user wants to create an image from a VM, the VM should be generalized before the image created. The task should like

```yml
  - name: Stop and generalize VMs
    azure_rm_virtualmachine:
      resource_group: "{{ resource_group }}"
      name: "{{ vm_name }}"
      generalized: yes
```