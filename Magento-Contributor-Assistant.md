In order to simplify the contribution process to the Magento 2 project, we have introduced an automated Magento Contributor Assistant. To send a command just add a comment to the pull request or issue.

# Commands
The Magento Contributor Assistant supports the following commands via **comments**:

| Command  | Description |
| :------------- | :------------- |
| `@magento-engcom-team give me {$version} instance`  | [deploy vanilla Magento instance](#deploy-vanilla-magento-instance)  |
| `@magento-engcom-team give me test instance` | [deploy instance based on PR changes](#deploy-test-instance)  |
| `@magento-engcom-team combine {xxx} {yyy}` | [combine several pull requests](#combine-pull-request) |
<br/>

***

Magento Contributor Assistant is a bot that currently runs on the `magento/magento2` repository. Its job is to help automate different issue and pull request workflows.

Currently, the Magento Contributor Assistant is used to automatically deploy test instances on Magento's hosting based on a contributor's pull request or provide vanilla Magento instance. This gives a Github user a place to test their pull request or reported issues easily. If the Magento Contributor Assistant does its job well (i.e. if it's useful), more features may be added in the future.

### Deploy Vanilla Magento Instance
The issue verification instance is a clean Magento installation of a specified version tag or the develop branch of a specified release line.

**Command** <br/> 
Add comment to the Pull Request or Issue: `@magento-engcom-team give me {$version} instance`<br/>
Currently supported values for version are [version tags](https://github.com/magento/magento2/tags) and develop branches starting with `2.2.0` and `2.2-develop`. 

**Action**
* If the instance does not exist – it will be deployed. Usually, it takes ~2 minutes to deploy the instance.
* If instance exists it will be redeployed from scratch. 
* By default, instances have a lifetime of 3 hours. All deployments are terminated after that.

Admin access: http://i-xxx.engcom.dev.magento.com/admin admin:123123q

**Permissions**
* All granted
***
### Deploy Test Instance

**Command**<br/>
Comment from [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members), [Magento EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members) or contributor under the existing Pull Reuqest: `@magento-engcom-team give me test instance`

**Action**<br/>
New Magento instance will be deployed based on Pull Request changes. Usually, it takes ~2 minutes to deploy the instance. 

Admin access: http://pr-xxx.engcom.dev.magento.com/admin admin:123123q

**Permissions**
* [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
* [Magento EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members)
* Contributor

***
### Combine Pull Request

**Command**<br/>
Comment from [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members) or [Magento EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members) under the existing Pull Reuqest `@magento-engcom-team combine {xxx} {yyy} {zzz}` will merge related pull requests into current pull request. `xxx`, `yyy`, `zzz` - is a number of related pull request. For example: `@magento-engcom-team combine 1234 1238 1239`

**Action**<br/>
Related pull request will be merged to current if all conditions are met:
 - current pull request allows changes from maintainers
 - all mentioned pull requests are open
 - all mentioned pull requests have been created by the same contributor (author)
 - all mentioned pull requests have same target (base) branch
 - all mentioned pull requests are mergeable with each other

Once all conditions are passed, all related pull requests will be closed and merged to the current PR to optimize pull request queue.


**Permissions**
* [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
* [Magento EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members)

