## Document syntax 
These formatting functions are U() for URLs, I() for option names, C() for files and option values and M() for module names. Module names should be specified as M(module) to create a link to the online documentation for that module.

[reference](http://docs.ansible.com/ansible/latest/dev_guide/developing_modules_documenting.html#formatting-options)

## Return value of module/fact module
The module should have an `_instance_to_dict` function, to flatten the instance to dict. It should keep the simplest information. The fact-module return value should show details, using `as_dict()` from SDK.

Find the reason from [this link](https://github.com/ansible/ansible/pull/32589#discussion_r156561302)

## Send PR to change log after new module merged
Raise a PR to add new merged module to the changelog for new version: https://github.com/ansible/ansible/blob/devel/CHANGELOG.md.