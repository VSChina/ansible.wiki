It now uses Travis-CI to run a auto sync job every day to sync changes from Ansible/ansible repos' devel branch to this devel branch.

## Auto sync
**If you cannot wait for the next auto-sync**, go to the [Travis CI's VSChina/ansible travis branch](https://travis-ci.org/VSChina/ansible/builds/309258692), click the **`restart build`**.

## Need force update(sync) the VSChina/Ansible repo
If there is something unexpected happen, make **our devel branch is conflict with Ansible/ansible devel branch**, and cannot sync from it.

1. Click our repo's `Settings`, temporarily close the `protected` of devel branch
2. Go to the [Travis CI's VSChina/ansible for-push branch](https://travis-ci.org/VSChina/ansible/builds/302352699), click the **`restart build`**
3. Don't forget to open the `protect` for devel branch again