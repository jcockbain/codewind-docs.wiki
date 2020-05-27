We can use Github Pages to deploy a branch on a fork of the Codewind docs website. The can be useful for code reviews, as it means reviewers don't have to be set up to run the developers branch. 

## Deploying to Github Pages 

It's simple to setup your fork to deploy to Github pages:

- Go to the `settings` tab of your fork of the docs page.

- Scroll down to the `Github Pages` section.

- Under the `Source` dropdown, you should see a list of options. Without a `gh-pages` branch on your fork, this should include `master branch` and `master branch /docs folder`.

- Jekyll builds the website inside the `/docs` folder, so selecting this option will cause whatever is on your fork's `master` branch to be deployed whenever it is pushed to. 

- However, this means to deploy a feature branch you must merge it into master branch, this is a bit clumsy and can awkward. A more manageable method of deploying a feature branch is to add a `gh-pages` branch to your fork. 

## Adding a `gh-pages` branch to your fork

When a `gh-pages` branch exists on your fork, Github Pages will add the option to deploy that instead. Instructions are below, if you already have a branch this can be skipped!

- Start on your fork's master branch. Run `git branch gh-pages` to create the new branch on your local clone. 

- 

