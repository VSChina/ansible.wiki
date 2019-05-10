## Problem description

When running ansible or ansible-playbook with azure modules, youm may meet error message *"Do you have azure>=2.0.0 installed? No module named XXXX"*.

## Root cause
The cause may be one of the following:
1. Your installation dependency doesn't match the Ansible requirement.

1. The libraries is installed by pip3 and under python 3.XXXX folder, but ansible uses python 2 to load libraries.

1. You install azure libraries into different pip library path. Some may be in the system path like `/usr/lib/...`, some may be under your profile folder like `~/.username/lib/...`.
   One of the library path is not in your PYTHONPATH, the python interpreter failed to find the library.

1. There are many libraries named `azure.mgmt....`, they maybe installed in different folders.
   E.G. `azure.mgmt.web` is under `/usr/lib/...`, while `azure.mgmt.compute` is under `~/.username/lib...`.
   When python try to import `azure.mgmt.compute`, it first imports the azure package. Unfortunately, your python find azure under `/usr/lib` for `azure.mgmt.web`,
   it searches `mgmt.compute` under  this folder, failed and throw such exception.
   Here we need to move them into one directory.

## Solve solution

1. Check your packages is already installed, check whether the missing package is in the returned list.

   ```bash
   pip freeze
   ```

1. Check whether the package path is in the `PYTHONPATH`:

    1. check your python sys path:

        ```bash
        python -c "import sys; print(sys.path)"
        ```

    2. find your target package path

        ```bash
        sudo find / | grep '<your missing package name>'
        ```

    3. check the step2's path is in the setp1's sys path. If not, add the `PYTHONPATH` by 
        
        ```bash
        export PYTHONPATH=PYTHONPATH:<path found in previous step>
        ```

1. Your `azure.mgmt.XXX` is installed in different path from other azure mgmt packages. Here use `azure.mgmt.web` as an example, replace `web` to your library.
    1. find the `azure/mgmt/web` path by `sudo find / | grep "azure/mgmt/web"`, and note it as `web_path` 
    
    1. enter python bash by typing `python`

    2. find azure path by the following python script and not the `azure.__file__` path as `azure_path`.
        ```python
        import azure;
        azure.__file__;
        exit()
        ```
    3. copy the `azure-mgmt-web` package to the azure directory by 
        ```bash
        sudo cp -rf <web-path>/azure/* <azure-path>/
        ```
