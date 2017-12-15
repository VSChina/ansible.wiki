## Use Travis CI to run integration test
It uses Travis CI to run all the ansible azure module's integration test in [one build](https://travis-ci.org/VSChina/ansible/builds/308897747) every week. The purpose is to see whether there is a breaking change from the Azure Rest API. To run the integration test, it uses "Java Tooling Tests with TTL = 2 Days" subscription.

## Scale the test on Travis CI
Because of the time limit of CI platform, it runs integration tests in several jobs in the one build. Each job has an `id` to identify which sequence of test in the test list should run. At the very beginning, it contains 3 jobs, and each job runs 8 integration test.
**If the number of integration test is increase out of range, add another [`id in matrix`](https://github.com/VSChina/ansible/blob/integration/.travis.yml#L11)**