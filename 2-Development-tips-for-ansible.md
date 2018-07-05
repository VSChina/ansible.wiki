## Document syntax 
These formatting functions are U() for URLs, I() for option names, C() for files and option values and M() for module names. Module names should be specified as M(module) to create a link to the online documentation for that module.

[reference](http://docs.ansible.com/ansible/latest/dev_guide/developing_modules_documenting.html#formatting-options)

## Return value of module/fact module
The module should have an `instance_to_dict` function, to flatten the instance to dict. The best practice is the return value is a dict has same structure as parameter the module accept. Then this `instance_to_dict` method can be imported in the facts module and return as facts result.

## Send PR to change log after new module merged
Raise a PR to add new merged module to the changelog for new version: https://github.com/ansible/ansible/blob/devel/CHANGELOG.md.

## How does Ansible bot work?
https://github.com/ansible/ansibullbot/blob/master/ISSUE_HELP.md

Add comment "ready_for_review" when you submit a new PR or change files according to comments.

Two "ship it" from maintainers for current module can trigger code merge. But if any change against "certified" module requires the approval from Ansible core team members. 

## Community Working Group
https://github.com/ansible/community/tree/master/group-azure

Join weekly Azure working group meeting on 8am of each Thursday. Be prepared with topics you want to discuss. 


