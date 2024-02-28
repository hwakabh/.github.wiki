## Initial labels setup
For setting up default labels, We can use [`azu/github-label-setup`](https://github.com/azu/github-label-setup/tree/master) utilities.
This tools requires Node.js for installation and GitHub Personal Access Token for run locally.

### Installations
```shell
# global install
% npm install @azu/github-label-setup -g
npm WARN deprecated har-validator@5.1.5: this library is no longer supported
npm WARN deprecated uuid@3.4.0: Please upgrade  to version 7 or higher.  Older versions may use Math.random() in certain circumstances, which is known to be problematic.  See https://v8.dev/blog/math-random for details.
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142

added 171 packages in 6s

39 packages are looking for funding
  run `npm fund` for details

# validate path
% npm list -g
/Users/hwakabayashi/.nodebrew/node/v18.16.0/lib
├── @azu/github-label-setup@5.1.0
├── corepack@0.17.0
├── http-server@14.1.1
├── json-server@0.17.3
├── npm@9.5.1
└── yarn@1.22.21

% which github-label-setup
/Users/hwakabayashi/.nodebrew/current/bin/github-label-setup
```

Since this cli-tools expect to run within git local repository, where you would like to setup, so if we run `github-label-setup` outside the directory of git controls, we would get errors like below:
```shell
# Still you can see the usage of cli
24-02-15 12:03:27 ~  % github-label-setup       
Error: no gitconfig to be found at /Users/hwakabayashi
    at /Users/hwakabayashi/.nodebrew/node/v18.16.0/lib/node_modules/@azu/github-label-setup/node_modules/gitconfiglocal/index.js:13:27
    at /Users/hwakabayashi/.nodebrew/node/v18.16.0/lib/node_modules/@azu/github-label-setup/node_modules/gitconfiglocal/index.js:48:48
    at suppressedCallback (node:fs:273:5)
    at FSReqCallback.oncomplete (node:fs:198:23)

  GitHub label setup script.

  Usage
    $ github-label-setup --token xxx
# (...)
```

### apply label presets
Navigate to target directory and just run with PAT:
```shell
# Specify default label preset in .github/config/label-defaults.json
% export TOKEN='*****'
% github-label-setup --token $TOKEN --labels .github/config/label-defaults.json
```

In case you would not provide any args to `--labels` flag, [the default one](https://github.com/azu/github-label-setup/blob/master/labels.json) will be applied:

```shell
% github-label-setup --token $TOKEN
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