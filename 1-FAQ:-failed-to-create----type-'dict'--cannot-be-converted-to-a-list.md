In some modules, an option may required list instead of dict. If user pass it as a dict, it will show this error message. To resolve this, add a single dash `-` before the first line of the dict.

Example issue:
[ansible/ansible#36697](https://github.com/ansible/ansible/issues/36697)