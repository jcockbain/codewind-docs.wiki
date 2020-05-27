We can use Github Pages to deploy a branch on a fork of the Codewind docs website. The can be useful for code reviews, as it means reviewers can visually test changes without having to run the developer's branch. 

## Deploying to Github Pages 

It's simple to setup your fork to deploy to Github pages:

- Go to the `Settings` tab of your fork of the docs page.

- Scroll down to the `Github Pages` section.

- Under the `Source` dropdown, you should see a list of options. Without a `gh-pages` branch on your fork, this should include `master branch` and `master branch /docs folder`.

- Jekyll builds the website inside the `/docs` folder, so selecting this option will cause whatever is on your fork's `master` branch to be deployed whenever it is pushed to. 

- However, to deploy a feature branch like this you must merge it into master branch, this is a bit clumsy, awkward and requires much Github dexterity. 

- A more manageable method of deploying a feature branch is to add a `gh-pages` branch to your fork. 

## Deploying off `gh-pages` branch

When a `gh-pages` branch exists on your fork, Github Pages will add the option to deploy that instead. This will be seen in the `Source` dropdown described in the previous section.

The problem is, Github does not offer the option to deploy the contents of `/docs` from the `gh-pages` branch.

A method to resolve this is to always push only the contents of the `/docs` folder to the `gh-pages` branch. 

> Note: If the whole contents of `codewind-docs` is pushed to the branch, the repo's README is deployed.

The thread at https://gist.github.com/cobyism/4730490 details different commands to do this. The way that I've found simplest is:

First, make sure you are on the branch you would like to deploy, otherwise `git checkout <feature-branch>`.

```bash
git subtree split --prefix docs -b gh-pages # creates a local branch with contents of /docs
git push -f origin gh-pages:gh-pages # force push local branch to remote
git branch -D gh-pages # delete the local branch, ready for redeploy
```

Each time these commands are run, the page should be redeployed with the contents of the feature branch at that point.

> Note: You can check the status of your deployment by checking the `environment` section under the `Code` tab on the repo.

