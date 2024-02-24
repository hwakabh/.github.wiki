Welcome to the .github wiki!

## Usages
### as GitHub metafiles
This repository stores [Community Health Files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#about-default-community-health-files) with builtin feature of GitHub.
With this features, the following [supported files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#supported-file-types) in this repository will be implicitly applied to ALL of user repository as default.
- `README.md` (this file)
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- Issue Templates: `.github/ISSUE_TEMPLATE/*`
- PR Template: `.github/PULL_REQUEST_TEMPLATE.md`

If you would override above files in specific repository, simply creating file in the repository.
In case you need not to explicitly include above files in your code basis, all you have to do is to fork this repository as you like, which copy GitHub metafiles onto your repository.

### as Repository Templates
Since we can make this repository as public repository templates, you can also levarage with cloning initial files in your repository as well as GitHub metafiles.
So you can easily create your repository from scaffolded files with [creating repository from template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).
For this usage, firstly you have to fork this repository same as above, then create your repository from the forked repository.

If you can successfully create your repository from fork, you can confirm it the descriptions like `generated from ${YOUR_USERNAME}/.github` bottom of the your repository name in code explorer.

## Features
- Git metafiles
  - [`.gitignore`](https://git-scm.com/docs/gitignore) (minimal)
  - [`.gitattributes`](https://git-scm.com/docs/gitattributes)
- GitHub metafiles
  - [`CODEOWNERS`](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners#about-code-owners)

- declarative label presetting
  - [@azu/github-label-setup](https://github.com/azu/github-label-setup)
    - CLI tools
    - Require Node.js for installation and GitHub Personal Access Token for run locally
  - config: `.github/config/label-defaults.json`

- Issue Labeler
  - actions: [github/issue-labeler](https://github.com/github/issue-labeler)
  - config: `.github/config/issue-labels.yaml`
- PR Labeler
  - actions: [actions/labeler](https://github.com/actions/labeler)
  - config: `.github/config/pr-labels.yaml`
- Stale Issue
  - actions: [actions/stale](https://github.com/actions/stale)
- release-please
  - actions: [google-github-actions/release-please-action](https://github.com/google-github-actions/release-please-action)
  - configs:
    - `.release-please-manifest.json`
    - `.github/config/release-please-config.json`

- Semantic PRs
  - config: `.github/semantic.yaml`
  - Require installation of [Semantic PR](https://github.com/apps/semantic-prs) as GitHub Apps
- renovate
  - config: `.github/renovate.json`
  - Require installation of [Mend Renovate](https://github.com/apps/renovate) as GitHub Apps

## Workflows
- Triage Issue
- Triage PRs
- Stale Issues
- Release Please

## Caveats
- Referencing default CONTRIBUTING.md

## Good to know
TBD

## default label setup
For setting up default labels, We can use [`azu/github-label-setup`](https://github.com/azu/github-label-setup/tree/master) utilities.

### Installations
```shell
# global install
24-02-15 11:55:41 ~/git  % npm install @azu/github-label-setup -g
npm WARN deprecated har-validator@5.1.5: this library is no longer supported
npm WARN deprecated uuid@3.4.0: Please upgrade  to version 7 or higher.  Older versions may use Math.random() in certain circumstances, which is known to be problematic.  See https://v8.dev/blog/math-random for details.
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142

added 171 packages in 6s

39 packages are looking for funding
  run `npm fund` for details

# validate path
24-02-15 11:55:52 ~/git  % npm list -g
/Users/hwakabayashi/.nodebrew/node/v18.16.0/lib
├── @azu/github-label-setup@5.1.0
├── corepack@0.17.0
├── http-server@14.1.1
├── json-server@0.17.3
├── npm@9.5.1
└── yarn@1.22.21

24-02-15 11:55:57 ~/git  % which github-label-setup
/Users/hwakabayashi/.nodebrew/current/bin/github-label-setup
```

Since this cli-tools expect to run within git local repository, where you would like to setup, so if we run `github-label-setup` outside the directory of git controls, we would get errors like below:
```shell
# Still you can see the usage of cli
24-02-15 12:03:27 ~/git  % github-label-setup       
Error: no gitconfig to be found at /Users/hwakabayashi/git
    at /Users/hwakabayashi/.nodebrew/node/v18.16.0/lib/node_modules/@azu/github-label-setup/node_modules/gitconfiglocal/index.js:13:27
    at /Users/hwakabayashi/.nodebrew/node/v18.16.0/lib/node_modules/@azu/github-label-setup/node_modules/gitconfiglocal/index.js:48:48
    at suppressedCallback (node:fs:273:5)
    at FSReqCallback.oncomplete (node:fs:198:23)

  GitHub label setup script.

  Usage
    $ github-label-setup --token xxx
# (...)
```

Navigate to target directory and just run with PAT:
```shell
# Seems used default preset in labels.json
# https://github.com/azu/github-label-setup/blob/master/labels.json
24-02-15 12:07:20 git/gists [main] % export TOKEN='*****'
24-02-15 12:09:18 git/gists [main] % github-label-setup --token $TOKEN                      
Validating provided labels
Fetching labels from GitHub
Missing: the "duplicate" label is missing from the repo. It will be created.
Missing: the "help wanted" label is missing from the repo. It will be created.
Missing: the "good first issue" label is missing from the repo. It will be created.
Missing: the "Priority: Critical" label is missing from the repo. It will be created.
Missing: the "Priority: High" label is missing from the repo. It will be created.
Missing: the "Priority: Medium" label is missing from the repo. It will be created.
Missing: the "Priority: Low" label is missing from the repo. It will be created.
Missing: the "Status: Abandoned" label is missing from the repo. It will be created.
Missing: the "Status: Blocked" label is missing from the repo. It will be created.
Missing: the "Status: In Progress" label is missing from the repo. It will be created.
Missing: the "Status: Proposal" label is missing from the repo. It will be created.
Missing: the "Status: PR Welcome" label is missing from the repo. It will be created.
Missing: the "Status: Review Needed" label is missing from the repo. It will be created.
Missing: the "Status: Need More Info" label is missing from the repo. It will be created.
Missing: the "Type: Breaking Change" label is missing from the repo. It will be created.
Changed: the "bug" label in the repo is out of date. It will be updated to "Type: Bug" with color "#ee0701" and description "Bug or Bug fixes".
Missing: the "Type: Documentation" label is missing from the repo. It will be created.
Missing: the "Type: Feature" label is missing from the repo. It will be created.
Missing: the "Type: Refactoring" label is missing from the repo. It will be created.
Missing: the "Type: Testing" label is missing from the repo. It will be created.
Missing: the "Type: Maintenance" label is missing from the repo. It will be created.
Missing: the "Type: CI" label is missing from the repo. It will be created.
Missing: the "Type: Question" label is missing from the repo. It will be created.
Missing: the "Type: Security" label is missing from the repo. It will be created.
Changed: the "dependencies" label in the repo is out of date. It will be updated to "Type: Dependencies" with color "#0366d6" and description "Dependency issues or Changes to dependency files".
Missing: the "Type: Meta" label is missing from the repo. It will be created.
Missing: the "Type: Release" label is missing from the repo. It will be created.
Added: the "C" label in the repo is not expected. It will be deleted.
Added: the "documentation" label in the repo is not expected. It will be deleted.
Added: the "Generic" label in the repo is not expected. It will be deleted.
Added: the "Node.js" label in the repo is not expected. It will be deleted.
Added: the "PowerShell" label in the repo is not expected. It will be deleted.
Added: the "Python" label in the repo is not expected. It will be deleted.
Added: the "ShellScript" label in the repo is not expected. It will be deleted.
Applying label changes, please wait…
Labels updated
```