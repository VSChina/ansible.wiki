# TOC
- [Owership for Ansible work](#owership-for-ansible-work)
- [Search items from Ansible](#search-items-from-ansible)
- [Sync from the Ansible ansible repo](#sync-from-the-ansible-ansible-repo)
    + [Auto sync](#auto-sync)
    + [Need force update(sync) the VSChina/Ansible repo](#need-force-update-sync--the-vschina-ansible-repo)
- [Auto run integration test for all azure modules](#auto-run-integration-test-for-all-azure-modules)
    + [Use Travis CI to run integration test](#use-travis-ci-to-run-integration-test)
    + [Scale the test on Travis CI](#scale-the-test-on-travis-ci)

# Owership for Ansible work
* [Ansible Cloud Modules for Azure](https://github.com/ansible/ansible/tree/devel/lib/ansible/modules/cloud/azure) - Owner: @[yuwzho](https://github.com/yuwzho) @[zikalino](https://github.com/zikalino)
* [Ansible CI](https://travis-ci.org/VSChina/ansible) - Owner: @[yuwzho](https://github.com/yuwzho)
* [Ansible Playbook Role to release latest Azure Module](https://galaxy.ansible.com/Azure/azure_preview_modules) - Owner:
* [Ansible Playbook Sample](https://github.com/Azure-Samples/ansible-playbooks) - Owner: @[zikalino](https://github.com/zikalino)
* [Ansible Extension](https://marketplace.visualstudio.com/items?itemName=vscoss.vscode-ansible)  - Owner: @[yungezz](https://github.com/yungezz)
* [Ansible on CloudShell](https://shell.azure.com) - Owner: @[yuwzho](https://github.com/yuwzho)
* [Ansible Landing Page](https://docs.microsoft.com/en-us/azure/ansible/) - Owner: @[kyliel](https://github.com/kyliel)
* [Ansible Community Working group](https://github.com/ansible/community/tree/master/group-azure) - Owner: @[kyliel](https://github.com/kyliel)

# Search items from Ansible
* [Module bug report](https://github.com/ansible/ansible/issues?q=is%3Aopen+is%3Aissue+label%3Aazure+label%3Abug_report+label%3Amodule)
* [Inventory bug report](https://github.com/ansible/ansible/issues?q=is%3Aopen+is%3Aissue+label%3Aazure+label%3Abug_report+label%3Ainventory)
* [Feature request](https://github.com/ansible/ansible/issues?q=is%3Aopen+is%3Aissue+label%3Aazure+label%3Amodule+label%3Afeature_idea)
* [Module bug fix pull request](https://github.com/ansible/ansible/pulls?q=is%3Aopen+is%3Apr+label%3Aazure+label%3Abugfix_pull_request+label%3Amodule)
* [Inventory bug fix pull request](https://github.com/ansible/ansible/pulls?q=is%3Aopen+is%3Apr+label%3Aazure+label%3Abugfix_pull_request+label%3Ainventory)

# Sync from the Ansible ansible repo
It now uses Travis-CI to run a auto sync job every day to sync changes from Ansible/ansible repos' devel branch to this devel branch.

### Auto sync
**If you cannot wait for the next auto-sync**, go to the [Travis CI's VSChina/ansible travis branch](https://travis-ci.org/VSChina/ansible/builds/400696973), click the **`restart build`**.

### Need force update(sync) the VSChina/Ansible repo
If there is something unexpected happen, make **our devel branch is conflict with Ansible/ansible devel branch**, and cannot sync from it.

1. Click our repo's `Settings`, temporarily close the `protected` of devel branch
2. Go to the [Travis CI's VSChina/ansible for-push branch](https://travis-ci.org/VSChina/ansible/builds/302352699), click the **`restart build`**
3. Don't forget to re-open the `protect` for devel branch again

# Auto run integration test for all azure modules
### Use Travis CI to run integration test
It uses Travis CI to run all the ansible azure module's integration test in [one build](https://travis-ci.org/VSChina/ansible/builds/308897747) every week. The purpose is to see whether there is a breaking change from the Azure Rest API. To run the integration test, it uses "Java Tooling Tests with TTL = 2 Days" subscription.

### Scale the test on Travis CI
Because of the time limit of CI platform, it runs integration tests in several jobs in the one build. Each job has an `id` to identify which sequence of test in the test list should run. At the very beginning, it contains 3 jobs, and each job runs 8 integration test.
**If the number of integration test is increase out of range, add another [`id in matrix`](https://github.com/VSChina/ansible/blob/integration/.travis.yml#L11)**