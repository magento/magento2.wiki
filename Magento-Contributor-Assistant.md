In order to simplify contribution process to Magento 2 project, we introduced automated Magento Contributor Assistant. 

Magento Contributor Assistant is a bot that currently runs on the magento/magento2 repository. His job is to help automate different issue and pull request workflows.

Currently, Magento Contributor Assistant is used to automatically deploy test instances on Magento hosting based on contributors pull request. This gives involved Github users to test pull request easily. If Magento Contributor Assistant does his job well (i.e. if it's useful), more features may be added in the future.

Currently, Magento Contributor Assistant supports the following commands via **comments**:

# Get Test Instance

### Command
Comment from [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
or [EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members):<br/> 
`@magento-engcom-team give me test instance`

### Action
If the instance does not exist – instance will be deployed. If the instance exists on outdated commit from the PR – instance will be redeployed. Usually, it takes ~2 minutes to deploy the instance. 

Admin access: http://pr-xxx.engcom.dev.magento.com/admin admin:123123q

### Permissions
* [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
* [EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members)
* Contributor

# Deploy New Test Instance

### Command
Comment from [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
or [EngCom Team](https://github.com/orgs/magento/teams/core-maintaine): <br/>`@magento-engcom-team give me new test instance`

### Action
Deletes the instance if exit and deploy new test instance. Usually, it takes ~2 minutes to deploy the instance.

Admin access: http://pr-xxx.engcom.dev.magento.com/admin admin:123123q

### Permissions
* [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
* [EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members)
* Contributor

# Get Vanilla Magento Instance
Issue verification instance is a clean Magento installation of specified version tag or develop branch of specified release line.

### Command
Comment from [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
or [EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members):<br/> 
`@magento-engcom-team give me {$VERSION} instance`
Currently supported values for version are [version tags](https://github.com/magento/magento2/tags) and develop branches starting with `2.2.0` and `2.2-develop`. 

### Action
* If the instance does not exist – it will be deployed. Usually, it takes ~2 minutes to deploy the instance.
* If instance exists it will be redeployed from scratch. 
* By default instances have lifetime of 3 hours. All deployments are terminated after that.

Admin access: http://i-xxx.engcom.dev.magento.com/admin admin:123123q

### Permissions
* User must be issue author or assignee to deploy and access the instance
* [Community Maintainers](https://github.com/orgs/magento/teams/open-source-maintainers/members)
* [EngCom Team](https://github.com/orgs/magento/teams/core-maintainers/members)
* Contributor
