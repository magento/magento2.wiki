## Contents
* [Overview](#overview)
* [Flow](#flow)
* [Base Achievements](#base-achievements)
* [Additional Achievements](#additional-achievements)
* [DevDocs Base Achievements](#devdocs-base-achievements)
* [DevDocs Additional Achievements](#devdocs-additional-achievements)

## Overview

Magento is thankful for all contribution, and we always recognize our most active members. That's why we implemented Contribution Rewards for submissions to Magento Open Source projects. The main aim is to find and recognize our top contributors according to points that were awarded during a given time period. The main source for Contribution Points earning is Pull Request.

## Flow

Community Engineering team assesses each Pull Request during processing. Contribution Points are calculated according to assessment result.

**Points will be added after pull request has been merged.** 

## Base Achievements

Every merged Pull Request receive one of the base achievements:

Achievement | Points | Description
| ------------ | --- | --- |
Improvement| 10 | For Pull Request that contains the code improvement, refactoring or bug fix.
Port | 5 | For Pull Request which ports existing solution between release lines. The author of original Pull Request receives additional **5 points** in case when ported Pull Request is contributed by another person.
Code Cleanup | 1 | For Pull Request that contains code cleanup (typos, inline documentation, coding style, removed unused code, etc).

Potentially each Pull Request can receive one or several [additional achievements](#additional-achievements). 

## Additional Achievements

Every Pull Request may receive several additional achievements according to assessment result. All additional achievements sum up with base achievements. 

Examples: 
* `Improvement(base): 10 points + Complex(additional) 20 points = 30 points`
* `Improvement(base): 10 points + Complex(additional) 20 points + Test coverage(additional) 10 points = 40 points`


Achievements applied to pull requests are displayed as labels on GitHub and also published in the section "Magento Contributors" on [magento.com](https://magento.com/magento-contributors)

Detailed information: 

Achievement | Points | Description
| ------------ | --- | --- |
Advanced| 30 | Introducing new features. For example: introducing a new CLI command, integration with the new payment or shipping methods, etc
Complex| 20 | Contributions that contain complete refactoring of legacy code, improvements to application design, updates to libraries, etc
Special achievement| 20 | Recognize efforts in a specific category. For example extensive tests coverage, improved framework design, improved APIs or API coverage, improved customizability, etc
Test coverage| 10 | Contribution containing fix or improvement and some kind of new test or test cases
MFTF test coverage| 10 | Contribution containing MFTF tests
Bug fix| 10 | Contribution that fixes one or more known issues from GitHub
Author of Ported Issue| 5 | Additional points for Pull Request that was ported across release lines by another contributors

## DevDocs Base Achievements

Every merged Pull Request to [DevDocs repository](https://github.com/magento/devdocs) one of the base achievements:

Achievement | Points | Description
| ------------ | --- | --- |
Improvement| 10 | For Pull Request that contains document improvement, adding missing features of inconsistency between code base and documentation.
Editorial | 1 | For Pull Request that contains typos, grammatical inconsistencies, or minor rewrites to correct inaccuracies.

## DevDocs Additional Achievements

Contributions to DevDocs project has different additional achievements due to project specific.

Detailed information:

Achievement | Points | Description
| ------------ | --- | --- |
New topic | 30 | New file submissions for content that has never existed on devdocs
Major update | 20 | Significant updates to existing content, such as a new section or example
Technical | 10 | Updates to the code or processes that alter the technical content of the document

