In order to keep consistency between Magento release lines (2.1, 2.2, 2.3, etc), there are two techniques of code delivery: **backports** and **forwardports**. 

## What is forwardport?
If you have fixed an issue in a non-latest release line, it is best practice to create a pull request to the latest branch, in order to address that issue in an upcoming minor release.

For example, if you have a pull request that has been merged to the **2.2-develop** branch (which is the 2.2.x release line), then in order to create a forwardport you need to create another pull request to **2.3-develop** (which is the 2.3.x release line). In many cases this solution will be the same or very similar and so a cherry-pick of your original commits will be all that is required.

## When should I create a forwardport?
If the issue exists in a higher release line, the maintainer might ask the contributor to do a forwardport of the solution, or the contributor might decide to do this based on his or her own judgment. In this case, it is highly recommended for the contributor to create a forwardport for every pull request delivered to a lower release line. It is not a requirement for the contributor to create a forwardport for every pull request.
 
## What is backport?
If you fixed some issue in a release line and there is a supported lower version release line it would be good if you could submit a pull request to that lower release line to address the issue.

For example, if your pull request has been merged to a **2.3-develop** branch (which is a 2.3.x release line), then in order to create a backport, you need to create another pull request to **2.2-develop** (which is a 2.2.x release line). The fix/solution might be the same or very similar. 

## When should I create a backport?
If the issue exists in a lower release line, the maintainer might ask the contributor to do a backport of the solution, or the contributor might decide to do this based on his or her own judgment. It is not a requirement for the contributor to create a backport for every pull request.

## Who can create a backport/forwardport?
Anyone can create a backport or forwardport for an already merged pull request. It is not a requirement that only the author of the original pull request can create a backport or forwardport, but it is good practice to add the original author of the pull request to the commits. This is not a requirement, only a recommendation, and depends on your skills working with git.

## How to create a backport/forwardport using GitHub?
Following is an example Forwardport pull request for https://github.com/magento/magento2/pull/13528 from the `2.2-develop` to `2.3-develop` branch:
1. Checkout the 2.3-develop branch. Make sure that you have the latest changes from the magento/magento2 repository.
2. Create a new branch for your fix: `git checkout -b forwardport-pull-13528`.
3. Apply changes from the existing pull request: `curl -L https://github.com/magento/magento2/pull/13528.patch | git am`.
4. Push changes to your repository: `git push origin forwardport-pull-13528:forwardport-pull-13528`.
5. Create a pull request from `<your-fork>:forwardport-pull-13528` to `magento:2.3-develop`.
6. In the forwardport pull request description, add the full path to the original pull request (ex: https://github.com/magento/magento2/pull/13528), so the Magento team can easily link these pull requests. 

## Instructions:
Forwardport to `2.3-develop` branch from `2.2-develop` branch
```
git checkout 2.3-develop
git checkout -b forwardport-pull-<PR_NUMBER>
curl -L https://github.com/magento/magento2/pull/<PR_NUMBER>.patch | git am
git push origin forwardport-pull-<PR_NUMBER>:forwardport-pull-<PR_NUMBER>
```

Backport to `2.2-develop` branch from `2.3-develop` branch
```
git checkout 2.2-develop
git checkout -b backport-pull-<PR_NUMBER>
curl -L https://github.com/magento/magento2/pull/<PR_NUMBER>.patch | git am
git push origin backport-pull-<PR_NUMBER>:backport-pull-<PR_NUMBER>
```