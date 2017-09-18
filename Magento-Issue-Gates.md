Magento issues that are reported on the public [GitHub](https://github.com/magento/magento2/issues) must pass through a series of gates, or stages of quality assessment,  to ensure that their quality meets our standards. There are three gates, and an issue must pass through all three of these assessments before we will transfer it to either Magento Core developers or Community Developers.
The purpose of these gates is to identify core technical issues common to all reported tickets, and to show the progress on each individual reported issue. 

### Gate 1 - Automatic Verification	
**Goal**: Automatically verify that reported issue follows [Issue Reporting Guidelines](https://github.com/magento/magento2/wiki/Issue-reporting-guidelines). The reported issue must contain **all** the following keywords in the description section:
* _Preconditions_
* _Steps to Reproduce_
* _Actual Result_
* _Expected Result_

**Results**:
* Label `G1 Passed` will be added if the issue passed automatic verification
* Label `G1 Failed` will be added if the issue failed automatic format verification
* Maintainer can fix the issue description and add missing information. Label `needs update` will be added. Reporter has 14 days to update the issue description; otherwise, we will close the issue.
* Maintainer can update the issue description format if sufficient information is provided.

### Gate 2 - Manual Verification
**Goal**: Manual verification of the description. The reported issue must meet **all** the following requirements:
* **must** contain _Preconditions_ (Magento version). PHP Version, MySQL version, Web Server, is Sample Data installed are optional at this stage and can be requested later. A reporter can add this information to speed up the bug fix process.
* **must** have _Steps to Reproduce_. This should be a clear description of how we can reproduce the issue using a clean Magento installation (without third-party extensions and customizations) and without migration from Magento 1. Migration issue should be reported in the repository [magento/data-migration-tool](https://github.com/magento/data-migration-tool/issues)
* **must** have _Actual Result_. This should be a clear description of the actual result. Screenshots and video recordings are optional at this stage, but highly recommended.
* **must** have _Expected Result_. This should be a clear description how Magento should behave in the provided scenario.

**Results**:
* The Magento Team will review the issue to confirm that it has a meaningful description.
* Once all requirements met, we’ll add the  `G2 Passed` label.
* If the issue does not have a meaningful description, the maintainer will request additional information from the reporter. Label `needs update` will be added. The reporter has 14 days to update the issue description, otherwise, the issue will be closed.

### Gate 3 - Reproducing the Issue
**Goal**: Reproduce the issue following `Steps to Reproduce` from the issue description.

What do we test? We test each issue against:
* `reported version` to make sure the issue exists
* latest version from the same release line
* latest version from the next release line
* latest version of the latest release line
* latest commit from `develop` branch

**Results**:
We can add the following labels:
* `Reproduced on 2.0.x` - the issue was reproduced on latest releases from 2.0 release line
* `Reproduced on 2.1.x` - the issue was reproduced on latest releases from 2.1 release line
* `Reproduced on 2.2.x` - the issue was reproduced on latest releases from 2.2 release line
* `Reproduced on develop` - the issue was reproduced on latest commit from `develop` branch
* `Fixed in 2.0.x` - the issue already fixed in latest 2.0.x release
* `Fixed in 2.1.x` - the issue already fixed in latest 2.1.x release
* `Fixed in 2.2.x` - the issue already fixed in latest 2.2.x release
* `Fixed in develop` - the issue already fixed in `develop` branch
* `Can not Reproduce` - the issue is not reproducible on reported version

### Bug Fix
If the issue was reproduced on `Gate 3`, we’ll create an internal `MAGETWO` ticket to track the progress of the issue. We’ll then add this issue to the corresponding project(s): 
* [Issues in 2.0](https://github.com/magento/magento2/projects/16)
* [Issues in 2.1](https://github.com/magento/magento2/projects/15)
* [Issues in 2.2](https://github.com/magento/magento2/projects/17)
* [Issues in develop](https://github.com/magento/magento2/projects/14)

Project columns will reflect the internal ticket status on the public GitHub.

Once an issue has been added to a project(s), either Magento Core Developers or Magento Community Developers can fix it. We encourage everyone to join the Magento Community Contribution Team and submit Pull Request with the bug fix to the [magento/magento2](https://github.com/magento/magento2/pulls) repository. 