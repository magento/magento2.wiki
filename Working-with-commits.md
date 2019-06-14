## Formatting commit messages

While providing your contribution to the Magento code base it is important to accompany it with a meaningful commit message. A meaningful commit message is important to:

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