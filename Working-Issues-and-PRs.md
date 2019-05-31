With a fork cloned, a branch created, you just need some issues and start working!

* [Finding issues to work](#finding-issues-to-work)
* [Formatting commit messages](#formatting-commit-messages)
* [Testing your code](#testing-your-code)
* [Submitting PRs](#submitting-prs)

## Finding issues to work

As you find issues to work on, don't forget to check the wikis and DevDocs that may be available per project to get you started.

### Magento 2 Core

If looking for issues to work on, we have a verified set of issues available on the [Community Backlog](https://github.com/orgs/magento/projects/6). These are all issues you can work for the [Magento 2 Open Source repo](https://github.com/magento/magento2).

[[/images/info.png]] Make sure the ticket does not have currently assigned contributors or links to PRs. These issues may be in-progress.

[[/images/contributor-sm.png]] **For first time contributors**: You may not be able to assign yourself to an issue until you join the Magento organization. When you submit a PR the first time, you will get an invite to join the Magento organization!

Claim issues from the following columns:

- **Ready for Dev**: Issues that were Confirmed (label `Issue: Confirmed`) and ready for development and Pull Request creation. All issues in this column are available and free to claim and work.
- **Good First Issue**: Issues that are great for beginners new to Magento or contributing.

Need a bit of help understanding the backlog? See the [backlog guide](https://github.com/magento/magento2/wiki/Magento-Community-Backlog). If you have any questions understanding the issues, join us in [#beginners](https://magentocommeng.slack.com/messages/CH8BGFX9D) Slack chat (or [self join](http://tinyurl.com/engcom-slack)).

### Special projects

Interested in a special project? Heard about PWA, MSI, GraphQL, Asynchronous API, B2B, Adobe integrations, etc and want to join?

We have a great list! The following is a short list, see the [full list here](https://github.com/magento/magento2/wiki/Slack-Channels#special-project-channels).

- Multi-Source Inventory - [Wiki](https://github.com/magento-engcom/msi/wiki) | [Repo](https://github.com/magento-engcom/msi) | [#msi](https://magentocommeng.slack.com/messages/C5FU5E2HY)

- GraphQL - [Wiki](https://github.com/magento/graphql-ce/wiki) | [Repo](https://github.com/magento/graphql-ce) | [ZenHub](https://app.zenhub.com/workspaces/graphql-ce-5ac50492bdeaaf56b9c80e00/boards?milestones=Release%3A%202.3.2%232019-05-31&filterLogic=any&repos=128075669) | [#graphql](https://magentocommeng.slack.com/messages/C8076E0KS)

- Asynchronous API, Bulk API - [Wiki](https://github.com/magento/async-import/wiki) | [Repo](https://github.com/magento/async-import) | [#bulk-api](https://magentocommeng.slack.com/messages/C7Q7YQ1C3)

- Progressive Web Apps - [Wiki](https://github.com/magento-research/pwa-studio/wiki) | [Repo](https://github.com/magento-research/pwa-studio) | [ZenHub](https://app.zenhub.com/workspaces/pwa-studio-5b23bf79d195c635a1a218ce/boards?repos=137249745) | [#pwa](https://magentocommeng.slack.com/messages/C71HNKYS2)

- Japanese Localization - [Wiki](https://github.com/magento/magento2-jp/wiki) | [Repo](https://github.com/magento/magento2-jp) | [#japanese-localization](https://magentocommeng.slack.com/messages/CB3DG6HFH)

- All localizations project - [Repo](https://github.com/magento-l10n/i18n) | [ZenHub](https://app.zenhub.com/workspaces/magento-translations-5c99555ca4ea8800015b6cfe/boards?repos=177026072,177652299,176778542,177020998,177020111,176780359&showPipelineDescriptions=false) | [CrowdIn](https://crowdin.com/project/magento-2) | [#translations](https://magentocommeng.slack.com/messages/CD97DKBHS)

- DevDocs - [Repo](https://github.com/magento/devdocs) | [Contributing](https://github.com/magento/devdocs/blob/master/.github/CONTRIBUTING.md) | [#devdocs](https://magentocommeng.slack.com/messages/CAN932A3H)

- Magento Architecture - [Wiki](https://github.com/magento/architecture/wiki) | [Repo](https://github.com/magento/architecture) | [#appdesign](https://magentocommeng.slack.com/messages/CBSL1DF8B) | Architecture Services Isolation [#service-isolation](https://magentocommeng.slack.com/messages/CDJQFCLCQ)

- Coding Standards - [Wiki](https://github.com/magento/magento-coding-standard/wiki) | [Repo](https://github.com/magento/magento-coding-standard) | [#coding-standard](https://magentocommeng.slack.com/messages/CFC88F1C6)

- Magento Functional Testing Framework - [Wiki](https://github.com/magento/magento2-functional-testing-framework/wiki) | [Repo](https://github.com/magento/magento2-functional-testing-framework) | [Test Conversions](https://github.com/magento/magento-functional-tests-migration/projects/1) | [#mftf](https://magentocommeng.slack.com/messages/C82DDUSNP)

## Formatting commit messages

Create your branch and start coding. While providing your contribution to the Magento code base it is important to accompany it with a meaningful commit message. A meaningful commit message is important to:

- Help speed up the reviewing process
- Help us write a good release note
- Help future developers understand why a particular change was made

We recommend including the GitHub issue number and title, as well as some additional comments that you feel are relevant. Adding the GitHub issue, your commit is automatically linked to this issue. Everyone can quickly see your committed work and the issue associated to it in GitHub.

```
magento/magento2#<issue-number>: <issue-title>
- <additional comment>
```

For example:

```
magento/magento2#8618: Apply coupon code button issue on checkout
- fixed issue with assigning coupon_code value from totals
```

### Tips on commits

- If it feels hard to summarize what your commit is, then try splitting it into multiple commits.
- If there is no GitHub issue, you can skip adding `magento/magento2#<issue-number>:` and just add a meaningful title.
- If you are working on a community project, please update the issue part as appropriate. For example, Import Export work should be `magento-engcom/import-export-improvements#<issue-number>:`.

More information: https://github.com/magento/magento2/wiki/Commit-Message-Formatting

## Testing your code

Don't forget about testing your code. The best way to test your code, is to consider how you write your code. We recommend reading the following:

- [Writing testable code](https://devdocs.magento.com/guides/v2.3/test/unit/writing_testable_code.html)
- [Architecture Guide](https://devdocs.magento.com/guides/v2.3/architecture/bk-architecture.html)
- [Extension Best Practices](https://devdocs.magento.com/guides/v2.3/ext-best-practices/bk-ext-best-practices.html)

You can search and find info in the [Magento DevDocs](https://devdocs.magento.com) to help you write and test your code!

### Running unit tests

To run all the unit tests via the command line you can use the following snippet from the Magento root directory:

`./vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist`

Though you can also run specific directories or even specific test files by appending the information to the end of the command:

```
./vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Example/Module/Test/Unit
./vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Example/Module/Test/Unit/SampleTest.php
```

More information: https://devdocs.magento.com/guides/v2.3/test/unit/unit_test_execution.html

### Running integrations tests

Before you can use the Magento integration test framework, you must prepare the test environment. Prerequisites for the test environment include the following:

* A dedicated integration test database
* The test framework database configuration
* The PHPUnit configuration matches the purpose of the integration test execution

#### Testing database

Using the following MySQL you can create a database for your integration tests. Please replace the example database, username, and password with something that matches your requirements and conventions.

```
CREATE DATABASE magento_integration_tests;
GRANT ALL ON magento_integration_tests.* TO 'magento2_test_user'@'localhost' IDENTIFIED BY 'ftYx4pm6^x9.&^hB';
```

Once you have the database setup you will need to create your configuration file. This lives under the folder `dev/tests/integration/etc`. Here you can find a template configuration file `install-config-mysql.php.dist`. Create a copy of this file without the `.dist` suffix with the appropriate configuration options. For example:

```
<?php

return [
    'db-host' => 'localhost',
    'db-user' => 'magento2_test_user',
    'db-password' => 'ftYx4pm6^x9.&^hB',
    'db-name' => 'magento_integration_tests',
    'db-prefix' => '',
    'backend-frontname' => 'backend',
    'admin-user' => \Magento\TestFramework\Bootstrap::ADMIN_NAME,
    'admin-password' => \Magento\TestFramework\Bootstrap::ADMIN_PASSWORD,
    'admin-email' => \Magento\TestFramework\Bootstrap::ADMIN_EMAIL,
    'admin-firstname' => \Magento\TestFramework\Bootstrap::ADMIN_FIRSTNAME,
    'admin-lastname' => \Magento\TestFramework\Bootstrap::ADMIN_LASTNAME,
    'amqp-host' => 'localhost',
    'amqp-port' => '5672',
    'amqp-user' => 'guest',
    'amqp-password' => 'guest',
];
```

#### Command line

To run the integration tests via the command line you will first need to be inside the integration test folder.

`cd dev/tests/integration`

You can then run all the integration test by calling the phpunit bin file that is in the vendor folder.

`../../../vendor/bin/phpunit`

Again like the unit tests your can run a folder of tests or even single test file with the following

```
../../../vendor/bin/phpunit ../../../app/code/Acme/Example/Test/Integration
../../../vendor/bin/phpunit ../../../app/code/Acme/Example/Test/Integration/ExampleTest.php
```

More information: https://devdocs.magento.com/guides/v2.3/test/integration/integration_test_execution.html

### Writing and running MFTF tests

Great thanks to Tom Erskine, Community Testing Guru, for his incredible help and info for this section. For his complete guide, see [MFTF Process](https://github.com/magento-engcom/msi/wiki/MFTF-Process-and-Increase-of-Automated-Test-Coverage) in the MSI repo.

We also strongly recommend the incredible DevDocs: [Magento Functional Test Framework](https://devdocs.magento.com/mftf/docs/introduction.html) (MFTF). These tests use Selenium and require a few extra steps to prepare.

#### Get Started

To get started, complete all steps here to prepare your Magento install and set up MFTF: [DevDocs Getting Started](https://devdocs.magento.com/mftf/docs/getting-started.html).

Run the Selenium Server:
1. Download the latest Selenium Server Standalone JAR: https://www.seleniumhq.org/download/
2. Download a Selenium web driver for your web browser into the same directory that contains the Selenium server.
3. Add the directory with the web driver to PATH.
4. Run the Selenium server in terminal (or other command line interface):

      ```
      java -jar <path_to_selenium_directory>/selenium-server-standalone-<version>.jar
      ```
#### Prepare your repo

This is a rough list of steps to get ready.

1. CD to the **acceptance** test directory of your Magento install:

    ```
    cd [PATH_TO_MAGENTO]/dev/tests/acceptance
    ```

2. Install the dependencies:

    ```
    composer install
    ```

3. Build the project:

    ```
    ./vendor/bin/robo build:project
    ```

4. Locate and open the **.env** file.
5. Fill in the minimal necessary details:

   ```sh
   #Magento Base url. It should include `index.php/` if rewrites rules are not enabled.
   MAGENTO_BASE_URL=http://mageto.url/

   #Magento backend route name
   MAGENTO_BACKEND_NAME=admin

   #admin username
   MAGENTO_ADMIN_USERNAME=admin

   #admin password
   MAGENTO_ADMIN_PASSWORD=admin123
   ```

6. Generate the tests:

    ```
    ./vendor/bin/robo generate:tests
    ```

#### Run MFTF Tests

To run a group of tests:

    ```
    cd [PATH_TO_MAGENTO]/dev/tests/acceptance
    ./vendor/bin/robo group
    ```

## Submitting PRs

1. Open your forked repository in GitHub.
2. Click Pull requests on the right, and then click **New pull request**.

     [[/images/pr.png]]

3. Ensure that you are creating a PR to the one of following branches: magento:2.3-develop or magento:2.2-develop. We accept PRs to these branches only.
4. Review the changes, then click **Create pull request**.
5. Fill out the PR form. Include the number for any GitHub Issue(s) for the PR. We recommend completely filling out the PR form to help code reviewers and Maintainers!
6. Click **Create pull request** again to submit the PR. That’s it!

[[/images/contributor-sm.png]] **For first time contributors only:** After the PR is created, you should see two comments to complete:

* Fill out and digitally sign the CLA license. This is required for merging PRs to Magento.
* Accept the invite to the Magento organization. After accepting the invitation, you can assign claim issues (including the one associated to your PR)!

After submitting your PR, you can find it in the [Magento 2 Pull Requests](https://github.com/magento/magento2/pulls?q=is%3Aopen+is%3Apr) or the PRs for your special project.

### PR Process
Your PR undergoes reviews and testing by Maintainers and the Community Engineering Team before merging.

[[/images/info.png]] Please keep watching for feedback on your PR! Reviewers may respond asking for code changes. Or tests may fail requiring additional changes.

What happens to your PR:

1. A series of checks run against your PR checking semantic versions, database, integration and functional tests, webAPI tests, and more. In your PR, click the **Checks** tab. 
1. Review the checks to ensure they have successfully passed. These checks should show [[/images/succeeded.png]].

    [[/images/pr-checks.png]]

1. If you have issues, review the failed tests and update your code. Push commits with comments best describing updates.
1. A Maintainer reviews the PR and either requests additional changes or approves the PR. If additional changes are needed, finish those for an additional review.
1. After the PR is approved it is tested, stabilized, and delivered to the mainline by the Magento Community Engineering team. 

You can track your PR status in the [Pull Request Dashboard](https://github.com/orgs/magento/projects/5).