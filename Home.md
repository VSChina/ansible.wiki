# Ansible Azure module development

## Notification from Ansible/ansible

* [Module bug report](https://github.com/ansible/ansible/issues?q=is%3Aopen+is%3Aissue+label%3Aazure+label%3Abug_report+label%3Amodule)
* [Inventory bug report](https://github.com/ansible/ansible/issues?q=is%3Aopen+is%3Aissue+label%3Aazure+label%3Abug_report+label%3Ainventory)
* [Feature request](https://github.com/ansible/ansible/issues?q=is%3Aopen+is%3Aissue+label%3Aazure+label%3Amodule+label%3Afeature_idea)
* [Module bug fix pull request](https://github.com/ansible/ansible/pulls?q=is%3Aopen+is%3Apr+label%3Aazure+label%3Abugfix_pull_request+label%3Amodule)
* [Inventory bug fix pull request](https://github.com/ansible/ansible/pulls?q=is%3Aopen+is%3Apr+label%3Aazure+label%3Abugfix_pull_request+label%3Ainventory)

## Development tips for ansible

* [Document syntax](http://docs.ansible.com/ansible/latest/dev_guide/developing_modules_documenting.html#formatting-options)
  > These formatting functions are U() for URLs, I() for option names, C() for files and option values and M() for module names. Module names should be specified as M(module) to create a link to the online documentation for that module.

* Keep the return value as simple as we can in `create`/`update` module, because the [listed reason](https://github.com/ansible/ansible/pull/32589#discussion_r156561302).
  > The module should have an `_instance_to_dict` function, to flatten the instance to dict. It should keep the simplest information. The fact-module return value should show details, using `as_dict()` from SDK.

## Sync from the Ansible/ansible repo

It now uses Travis-CI to run a auto sync job every day to sync changes from Ansible/ansible repos' devel branch to this devel branch.

**If you cannot wait for the next auto-sync**, go to the [Travis CI's VSChina/ansible travis branch](https://travis-ci.org/VSChina/ansible/builds/309258692), click the **`restart build`**.

If there is something unexpected happen, make **our devel branch is conflict with Ansible/ansible devel branch**, and cannot sync from it.

1. Click our repo's `Settings`, temporarily close the `protected` of devel branch
2. Go to the [Travis CI's VSChina/ansible for-push branch](https://travis-ci.org/VSChina/ansible/builds/302352699), click the **`restart build`**
3. Don't forget to open the `protect` for devel branch again

## Auto run integration test for all azure modules
It uses Travis CI to run all the ansible azure module's integration test in [one build](https://travis-ci.org/VSChina/ansible/builds/308897747) every week. The purpose is to see whether there is a breaking change from the Azure Rest API. To run the integration test, it uses "Java Tooling Tests with TTL = 2 Days" subscription.

Because of the time limit of CI platform, it runs integration tests in several jobs in the one build. Each job has an `id` to identify which sequence of test in the test list should run. At the very beginning, it contains 3 jobs, and each job runs 8 integration test.
**If the number of integration test is increase out of range, add another [`id in matrix`](https://github.com/VSChina/ansible/blob/integration/.travis.yml#L11)**
