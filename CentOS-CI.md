With the help of community space provided for Samba by CentOS project we have our own [Jenkins](https://jenkins-samba.apps.ocp.cloud.ci.centos.org/) based test setup to validate the integration of various backend file systems. Helper scripts and necessary configuration files are maintained within [samba-centosci](https://github.com/samba-in-kubernetes/samba-centosci) repository.

#### Automatic test runs for pull requests
Every new pull request against [sit-test-cases](https://github.com/samba-in-kubernetes/sit-test-cases/pulls) repository is configured to automatically trigger the following tests on CentOS CI:
* [centos-ci/cephfs](https://jenkins-samba.apps.ocp.cloud.ci.centos.org/job/samba_cephfs-integration-test-cases/)
* [centos-ci/cephfs.vfs](https://jenkins-samba.apps.ocp.cloud.ci.centos.org/job/samba_cephfs.vfs-integration-test-cases/)
* [centos-ci/xfs](https://jenkins-samba.apps.ocp.cloud.ci.centos.org/job/samba_xfs-integration-test-cases/)

Updates to pull request in the form of modified commits are also entitled to trigger the mentioned test runs. Further each test run is integrated to report their status in the list of GitHub checks.

> Automatic test runs can only happen for those added to the list of approved contributors.

> There is an exception to [centos-ci/glusterfs](https://jenkins-samba.apps.ocp.cloud.ci.centos.org/job/samba_glusterfs-integration-test-cases/) where it is only triggered on demand. Refer [Test on demand](#test-on-demand) for more details.

#### How and when are tests triggered?
Required test runs are configured as Jenkins jobs where polling mechanism is used to look at pull requests against a repository. Here in this case polling interval is set for 5 minutes. Therefore a maximum delay of 5 minutes can be expected but not beyond it. Or in other words tests are expected to start anywhere between the update to pull request and 5 minutes thereafter.

#### Watching the progress of test runs
General status of each run is displayed with _yellow filled circle_, _green tick_ or _red X_ indicating in progress, successful or failed job. In addition to that status is also provided in text format like _Pending_, _Started_, _Finished_ etc. From the list of GitHub checks you can click on the _Details_ hyperlink towards right hand side of any test and watch or analyze in detail from Jenkins.

#### Analyzing test failures
While you are at a specific Jenkins job details page you could look through what really happened by following the 2-step procedure:

1. _**Console output**_
   
   Towards the left hand side you will find a _Console Output_ link which should give you a glance at how the installation and commands worked along with the results of ansible playbooks execution.
2. _**Build artifacts**_
   
   Whatever specific details we prefer to include are normally made available as artifacts. In this case we should see a tarball with statedump of various nodes and the actual test run output.
   > Please note that these are kept only for a week due to other storage constraints.

#### Handling spurious failures
There are situations where we may encounter network issues and other unexpected glitches resulting in an early exit and corresponding test run failure. In order to circumvent such problems we have introduced mechanisms to re-trigger tests manually with required permissions. Please refer the next section [How to re-trigger tests?](#how-to-re-trigger-tests).

#### How to re-trigger tests?
We make use of GitHub comments on pull request to retry failed test runs. It is as simple as putting a comment in the following format:

`/retest centos-ci/cephfs`

OR

`/test centos-ci/xfs`

In case you wish to re-trigger every tests that are supposed to run against it use the following format:

`/retest all`

OR

`/test all`

> Please keep in mind the expected delay as explained in section [How and when are tests triggered?](#how-and-when-are-tests-triggered)

#### Test on demand
We do have a special case for test runs on top of GlusterFS backend. [centos-ci/glusterfs](https://jenkins-samba.apps.ocp.cloud.ci.centos.org/job/samba_glusterfs-integration-test-cases/) job has been configured to trigger a test run only when explicitly requested by contributors from the approved list. As a result following steps are required to initiate test runs for GlusterFS backend:

1. Add a GitHub label `centos-ci/glusterfs` for any pull request for which test needs to be executed.
2. In addition to that make a comment as usual(see [How to re-trigger tests?](#how-to-re-trigger-tests)) in either of the following format:
   * `/test centos-ci/glusterfs`
   * `/retest centos-ci/glusterfs`