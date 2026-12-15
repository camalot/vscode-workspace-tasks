
## [v1.14.8](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.14.8) - 2026-12-15

### 🐛 BUG FIXES

#### _GENERAL_

- Ensure taskfile supported no matter the case of the file ()[#317](https://github.com/camalot/vscode-workspace-tasks/issues/317)  [#317](https://github.com/camalot/vscode-workspace-tasks/pull/317) -[@camalot](https://github.com/camalot)

- Ensure taskfile supported no matter the case of the file [#317](https://github.com/camalot/vscode-workspace-tasks/pull/317) -[@camalot](https://github.com/camalot)

- Initial task-file scan calls findFiles() without excludes, exhausting extension host memory in pnpm workspaces [#324](https://github.com/camalot/vscode-workspace-tasks/issues/324)  [#317](https://github.com/camalot/vscode-workspace-tasks/pull/317) -[@camalot](https://github.com/camalot)

- GitHub Action workflows are now discovered in .github|.gitea|.forgejo directories [#317](https://github.com/camalot/vscode-workspace-tasks/pull/317) -[@camalot](https://github.com/camalot)

- Update the @types/vscode to match the expected engine version [#317](https://github.com/camalot/vscode-workspace-tasks/pull/317) -[@camalot](https://github.com/camalot)

- Use correct @types/vscode tied to the base version for extension -[@camalot](https://github.com/camalot)


### 🧪 TESTING

#### _GENERAL_

- Added tests around the search-exclusion [#317](https://github.com/camalot/vscode-workspace-tasks/pull/317) -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS

#### _GENERAL_

- Update package manager settings [#317](https://github.com/camalot/vscode-workspace-tasks/pull/317) -[@camalot](https://github.com/camalot)

- Add taskrc.yml to vscodeignore -[@camalot](https://github.com/camalot)


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot)
## 📈 Commit Statistics


- `9` commits contributed to the release.
- `0` days have passed between the first and last commit.
- `9` commits parsed as conventional.
- `2` linked issues detected in commits.
  - [#317](https://github.com/camalot/vscode-workspace-tasks/issues/317) (referenced 1 time)
  - [#324](https://github.com/camalot/vscode-workspace-tasks/issues/324) (referenced 1 time)
- `57` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[9,1,0,9,2,57]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.14.7...v1.14.8

## [v1.14.7](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.14.7) - 2026-10-19

### 🐛 BUG FIXES


#### _LINT_
- Resolve lint issues [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)

- Resolve lint issues [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)

- Resolve lint issues [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)


#### _SETTINGS_
- Some scope adjustments and ground work for settings scope correctness [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)


#### _TASKS_
- Folder setting not taking priority over workspace setting [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)

#### _GENERAL_

- When TaskFile includes remote taskfile that is not trusted, loading silently fails [#314](https://github.com/camalot/vscode-workspace-tasks/issues/314)  [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)

- Queue taskfile discovery calls to prevent clobber [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- V1.14.7 ()[#316](https://github.com/camalot/vscode-workspace-tasks/issues/316)  [#316](https://github.com/camalot/vscode-workspace-tasks/pull/316) -[@camalot](https://github.com/camalot)


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot) in
[#316](https://github.com/camalot/vscode-workspace-tasks/pull/316)

## 📈 Commit Statistics


- `8` commits contributed to the release.
- `0` days have passed between the first and last commit.
- `7` commits parsed as conventional.
- `2` linked issues detected in commits.
  - [#314](https://github.com/camalot/vscode-workspace-tasks/issues/314) (referenced 1 time)
  - [#316](https://github.com/camalot/vscode-workspace-tasks/issues/316) (referenced 1 time)


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[8,1,0,7,2,0]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.14.6...v1.14.7

## [v1.14.6](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.14.6) - 2026-10-19

### 🐛 BUG FIXES


#### _LINT_
- Resolve lint issues [#315](https://github.com/camalot/vscode-workspace-tasks/pull/315) -[@camalot](https://github.com/camalot)


#### _SETTINGS_
- Some scope adjustments and ground work for settings scope correctness [#315](https://github.com/camalot/vscode-workspace-tasks/pull/315) -[@camalot](https://github.com/camalot)


#### _TASKS_
- Folder setting not taking priority over workspace setting [#315](https://github.com/camalot/vscode-workspace-tasks/pull/315) -[@camalot](https://github.com/camalot)

#### _GENERAL_

- When TaskFile includes remote taskfile that is not trusted, loading silently fails [#314](https://github.com/camalot/vscode-workspace-tasks/issues/314)  [#315](https://github.com/camalot/vscode-workspace-tasks/pull/315) -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- V1.14.6 ()[#315](https://github.com/camalot/vscode-workspace-tasks/issues/315)  [#315](https://github.com/camalot/vscode-workspace-tasks/pull/315) -[@camalot](https://github.com/camalot)


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot) in
[#315](https://github.com/camalot/vscode-workspace-tasks/pull/315)

## 📈 Commit Statistics


- `5` commits contributed to the release.
- `0` days have passed between the first and last commit.
- `4` commits parsed as conventional.
- `2` linked issues detected in commits.
  - [#314](https://github.com/camalot/vscode-workspace-tasks/issues/314) (referenced 1 time)
  - [#315](https://github.com/camalot/vscode-workspace-tasks/issues/315) (referenced 1 time)
- `4` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[5,1,0,4,2,4]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.14.5...v1.14.6

## [v1.14.5](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.14.5) - 2026-10-15

### 🐛 BUG FIXES


#### _LINT_
- Unset configs for license file [#307](https://github.com/camalot/vscode-workspace-tasks/pull/307) -[@camalot](https://github.com/camalot)

#### _GENERAL_

- Executing batch file with cmd does not work [#306](https://github.com/camalot/vscode-workspace-tasks/issues/306)  [#307](https://github.com/camalot/vscode-workspace-tasks/pull/307) -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- Replace short license with full Apache License 2.0 -[@camalot](https://github.com/camalot)

- Updated the LICENSE file to include the full Apache License 2.0 text. -[@camalot](https://github.com/camalot)

- Ryan Conrad <camalot@gmail.com> -[@camalot](https://github.com/camalot)

- V1.14.5 ()[#307](https://github.com/camalot/vscode-workspace-tasks/issues/307)  [#307](https://github.com/camalot/vscode-workspace-tasks/pull/307) -[@camalot](https://github.com/camalot)


### 🧪 TESTING

#### _GENERAL_

- Ensure tests run correctly on windows as well as linux. [#307](https://github.com/camalot/vscode-workspace-tasks/pull/307) -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS


#### _REPO_
- Added sbom / provenance to release [#307](https://github.com/camalot/vscode-workspace-tasks/pull/307) -[@camalot](https://github.com/camalot)

#### _GENERAL_


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot)
## 📈 Commit Statistics


- `8` commits contributed to the release.
- `25` days have passed between the first and last commit.
- `5` commits parsed as conventional.
- `2` linked issues detected in commits.
  - [#306](https://github.com/camalot/vscode-workspace-tasks/issues/306) (referenced 1 time)
  - [#307](https://github.com/camalot/vscode-workspace-tasks/issues/307) (referenced 1 time)
- `37` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[8,1,25,5,2,37]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.14.4...v1.14.5

## [v1.14.4](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.14.4) - 2026-09-08

### 💼 OTHER

#### _GENERAL_

- Merge branch 'develop' of github.com:camalot/vscode-workspace-tasks into develop -[@camalot](https://github.com/camalot)

- Develop' of github.com:camalot/vscode-workspace-tasks: -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS

#### _GENERAL_

- Added files to the .vscodeignore -[@camalot](https://github.com/camalot)

- Added files to the .vscodeignore -[@camalot](https://github.com/camalot)

- chore(release): update changelog for v1.14.3 -[@camalot](https://github.com/camalot)

- Lock file updated -[@camalot](https://github.com/camalot)

- Move openvsx publish after vsmarket publish -[@camalot](https://github.com/camalot)

- Reset package.json to expected version for release -[@camalot](https://github.com/camalot)


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot)
## 📈 Commit Statistics


- `8` commits contributed to the release.
- `0` days have passed between the first and last commit.
- `5` commits parsed as conventional.
- `0` linked issues detected in commits.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[8,1,0,5,0,0]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.14...v1.14.4

## [v1.14.3](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.14.3) - 2026-09-08

### 🐛 BUG FIXES

#### _GENERAL_

- Better support for makefile includes [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)

- Lint issues. ignore sample directory. [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)

- Update to not require new line at end of package.json [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- V1.14.1 ()[#296](https://github.com/camalot/vscode-workspace-tasks/issues/296)  [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS


#### _RELEASE_
- Update changelog for v1.14.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.14.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.14.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.14.2 -[@github-actions[bot]](https://github.com/github-actions[bot])

#### _GENERAL_

- WorkspaceTasks.additionalFilePatterns moved to task discovery group [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)

- WorkspaceTasks.taskfile.additionalFilePatterns moved to task discovery group [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)

- WorkspaceTasks.gitlabCiLocal.additionalFilePatterns moved to task discovery group [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)

- WorkspaceTasks.circleci.additionalFilePatterns moved to task discovery group [#296](https://github.com/camalot/vscode-workspace-tasks/pull/296) -[@camalot](https://github.com/camalot)

- Use dependencies false during publish -[@camalot](https://github.com/camalot)


### ◀️ REVERT

#### _GENERAL_

- Revert "chore(release): update changelog for v1.14.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit d209c22d7735c439c654caab8b0323e3a190916a. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.14.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit cd77a5a4001b308641e5c8318c90399fff7a2ddd. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.14.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit 094c8c80b25183cba21868fee3abb103ba2d958b. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.14.2 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit 628c26619407e3fc6b8b28e65e8a3e7c03d4a8cb. -[@github-actions[bot]](https://github.com/github-actions[bot])


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot)
- [@github-actions[bot]](https://github.com/github-actions[bot])
## 📈 Commit Statistics


- `21` commits contributed to the release.
- `1` day has passed between the first and last commit.
- `12` commits parsed as conventional.
- `1` linked issue detected in commits.
  - [#296](https://github.com/camalot/vscode-workspace-tasks/issues/296) (referenced 1 time)
- `9` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[21,2,1,12,1,9]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.14.0...v1.14.3

## [v1.14.0](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.14.0) - 2026-08-30

### 🚀 FEATURES

#### _GENERAL_

- User-Configurable File Discovery Patterns Per Task Provider - Phase 1 [#286](https://github.com/camalot/vscode-workspace-tasks/issues/286)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- User-Configurable File Discovery Patterns Per Task Provider - Phase 2 [#286](https://github.com/camalot/vscode-workspace-tasks/issues/286)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- User-Configurable File Discovery Patterns Per Task Provider - Phase 3 [#286](https://github.com/camalot/vscode-workspace-tasks/issues/286)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- User-Configurable File Discovery Patterns Per Task Provider - Phase 4 [#286](https://github.com/camalot/vscode-workspace-tasks/issues/286)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- User-Configurable File Discovery Patterns Per Task Provider - Phase 5 [#286](https://github.com/camalot/vscode-workspace-tasks/issues/286)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- User-Configurable File Discovery Patterns Per Task Provider - Phase 6 [#286](https://github.com/camalot/vscode-workspace-tasks/issues/286)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)


### 🐛 BUG FIXES

#### _GENERAL_

- Linter issues for sample files [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- Still having issues with makefile lint [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- Wrong glob for editorconfig makefile rules [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- V1.14.0 ()[#288](https://github.com/camalot/vscode-workspace-tasks/issues/288)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- Updated dependencies     [#285](https://github.com/camalot/vscode-workspace-tasks/issues/285) [#284](https://github.com/camalot/vscode-workspace-tasks/issues/284) [#283](https://github.com/camalot/vscode-workspace-tasks/issues/283) [#280](https://github.com/camalot/vscode-workspace-tasks/issues/280) [#279](https://github.com/camalot/vscode-workspace-tasks/issues/279)  [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)


### 📚 DOCUMENTATION

#### _GENERAL_

- Update readme and docs with version info -[@camalot](https://github.com/camalot)

- Update readme and docs with version info -[@camalot](https://github.com/camalot)

- Adjust plan for recipes [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)

- Plan for provider specific user defined file globs [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS

#### _GENERAL_

- Devcontainer to support gitconfig-oss/work file [#288](https://github.com/camalot/vscode-workspace-tasks/pull/288) -[@camalot](https://github.com/camalot)


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot) in
[#288](https://github.com/camalot/vscode-workspace-tasks/pull/288)

## 📈 Commit Statistics


- `16` commits contributed to the release.
- `30` days have passed between the first and last commit.
- `15` commits parsed as conventional.
- `7` linked issues detected in commits.
  - [#286](https://github.com/camalot/vscode-workspace-tasks/issues/286) (referenced 6 times)
  - [#279](https://github.com/camalot/vscode-workspace-tasks/issues/279) (referenced 1 time)
  - [#280](https://github.com/camalot/vscode-workspace-tasks/issues/280) (referenced 1 time)
  - [#283](https://github.com/camalot/vscode-workspace-tasks/issues/283) (referenced 1 time)
  - [#284](https://github.com/camalot/vscode-workspace-tasks/issues/284) (referenced 1 time)
  - [#285](https://github.com/camalot/vscode-workspace-tasks/issues/285) (referenced 1 time)
  - [#288](https://github.com/camalot/vscode-workspace-tasks/issues/288) (referenced 1 time)
- `32` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[16,1,30,15,7,32]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.13.0...v1.14.0

## [v1.13.0](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.13.0) - 2026-07-29

### 🚀 FEATURES

#### _GENERAL_

- Update to vscode engine 1.125.0 [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)


### 🐛 BUG FIXES

#### _GENERAL_

- Resolve zsh plugin loading issue in devcontainer [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Consistent stopping of a task [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- First stop SIGINT. always use force after first click [#267](https://github.com/camalot/vscode-workspace-tasks/issues/267)  [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Terminal now found by task pid instead of name [#266](https://github.com/camalot/vscode-workspace-tasks/issues/266)  [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Update reference versions [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Clicking the "Collapse All" button for the second time will navigate to the Explorer view. [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Resolve lint and test errors [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Resolve multiple pnpm versions defined [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Resolve issue with output of packaged vsix tree [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- Action if logic [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- V1.13.0 ()[#276](https://github.com/camalot/vscode-workspace-tasks/issues/276)  [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

- [#274](https://github.com/camalot/vscode-workspace-tasks/issues/274)  [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)


### 📚 DOCUMENTATION

#### _GENERAL_

- Added some possible future features [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS


#### _REPO_
- Updates to devcontainer [#276](https://github.com/camalot/vscode-workspace-tasks/pull/276) -[@camalot](https://github.com/camalot)

#### _GENERAL_


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot) in
[#276](https://github.com/camalot/vscode-workspace-tasks/pull/276)

## 📈 Commit Statistics


- `15` commits contributed to the release.
- `0` days have passed between the first and last commit.
- `13` commits parsed as conventional.
- `4` linked issues detected in commits.
  - [#266](https://github.com/camalot/vscode-workspace-tasks/issues/266) (referenced 1 time)
  - [#267](https://github.com/camalot/vscode-workspace-tasks/issues/267) (referenced 1 time)
  - [#274](https://github.com/camalot/vscode-workspace-tasks/issues/274) (referenced 1 time)
  - [#276](https://github.com/camalot/vscode-workspace-tasks/issues/276) (referenced 1 time)
- `15` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[15,1,0,13,4,15]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.12.4...v1.13.0

## [v1.12.4](https://github.com/camalot/vscode-workspace-tasks/releases/tag/vv1.12.4) - 2026-07-14

### 🐛 BUG FIXES


#### _TASK-HISTORY_
- Adjust position of value on pie chart [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

#### _GENERAL_

- Fix issues in cliff.toml -[@camalot](https://github.com/camalot)

- Fix devcontainer issue -[@camalot](https://github.com/camalot)

- Updated reference to help docs for graceful delay [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Working on stopTask to not kill terminal [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Better handling of stop/cancel a running task [#260](https://github.com/camalot/vscode-workspace-tasks/issues/260)  [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Handle dependencies when in group [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Set version of vscode engine to 1.105.1 for now [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Set version of vscode engine to 1.105.1 for now [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Resolve errors returned from: tsc --noEmit --erasableSyntaxOnly [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Pin pnpm to 11.10.0 due to bug https://github.com/pnpm/action-setup/issues/276 [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Improve release workflow [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Remove queue from concurrency section [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- V1.12.x ()[#251](https://github.com/camalot/vscode-workspace-tasks/issues/251)  [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)


### 🚜 REFACTOR


#### _TASK-HISTORY_
- Move javascript to separate file [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Move css to separate file [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

#### _GENERAL_


### 📚 DOCUMENTATION

#### _GENERAL_

- Update docs to mention engine upgrade [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Update the docs and badges [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Provide minimum version info in docs [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)


### 🧪 TESTING

#### _GENERAL_

- Resolve failing tests after fixing tsc --noEmit --erasableSyntaxOnly [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS


#### _ACTIONS_
- Give id-token permission [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

- Do not fail build if publish-docs fails. [#251](https://github.com/camalot/vscode-workspace-tasks/pull/251) -[@camalot](https://github.com/camalot)

#### _GENERAL_


## GitHub

### 💛 Contributors


- [@camalot](https://github.com/camalot) in
[#251](https://github.com/camalot/vscode-workspace-tasks/pull/251)

## 📈 Commit Statistics


- `22` commits contributed to the release.
- `38` days have passed between the first and last commit.
- `21` commits parsed as conventional.
- `2` linked issues detected in commits.
  - [#251](https://github.com/camalot/vscode-workspace-tasks/issues/251) (referenced 1 time)
  - [#260](https://github.com/camalot/vscode-workspace-tasks/issues/260) (referenced 1 time)
- `43` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[22,1,38,21,2,43]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.12.3...v1.12.4

## [v1.12.3](https://github.com/camalot/vscode-workspace-tasks/releases/tag/v1.12.3) - 2026-06-01

### 🐛 BUG FIXES


#### _ACTIONS_
- Pass values to shared actions [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Fix calls to shared actions [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Fix release verification check -[@camalot](https://github.com/camalot)

- Checkout before verification steps -[@camalot](https://github.com/camalot)

- Fix reference to release action -[@camalot](https://github.com/camalot)

- Change from calling pnpm run to call vsce direct -[@camalot](https://github.com/camalot)

- Fix package.json with new version before vsix package -[@camalot](https://github.com/camalot)

- Revert failed attempt -[@camalot](https://github.com/camalot)

- Resolve shellcheck SC2129 -[@camalot](https://github.com/camalot)

- Try to fix issue with publish -[@camalot](https://github.com/camalot)


#### _TESTS_
- Removed the coverage reporter junit [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

#### _GENERAL_

- Rename icon to be logo for drjekyll. -[@camalot](https://github.com/camalot)

- Fix tabs versus spaces [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Update the cliff.toml [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Fixes to devcontainer [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Devcontainer fixes. [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Workflow file fixes [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Fix npm tasks removed until manual refresh  [#212](https://github.com/camalot/vscode-workspace-tasks/issues/212)  [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Try specific token for release -[@camalot](https://github.com/camalot)

- Allow force_next_version input on release -[@camalot](https://github.com/camalot)

- Fix yaml lint line too long error -[@camalot](https://github.com/camalot)

- Set pnpm minimum release age -[@camalot](https://github.com/camalot)

- Fix readme badge for docs status -[@camalot](https://github.com/camalot)

- Remove the minimumReleaseAge override -[@camalot](https://github.com/camalot)


### 💼 OTHER

#### _GENERAL_

- Playwright initial tests and setup () [#219](https://github.com/camalot/vscode-workspace-tasks/issues/219)  [#219](https://github.com/camalot/vscode-workspace-tasks/issues/219)  -[@camalot](https://github.com/camalot)

- Dependencies and Documentation () [#226](https://github.com/camalot/vscode-workspace-tasks/issues/226)  [#226](https://github.com/camalot/vscode-workspace-tasks/issues/226)  -[@camalot](https://github.com/camalot)

- V1.12.1 () [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Update devcontainer [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Merge branch 'develop' of github.com:camalot/vscode-workspace-tasks into develop -[@camalot](https://github.com/camalot)

- Develop' of github.com:camalot/vscode-workspace-tasks: -[@camalot](https://github.com/camalot)

- Merge branch 'develop' of github.com:camalot/vscode-workspace-tasks into develop -[@camalot](https://github.com/camalot)

- Develop' of github.com:camalot/vscode-workspace-tasks: -[@camalot](https://github.com/camalot)

- Merge branch 'develop' of github.com:camalot/vscode-workspace-tasks into develop -[@camalot](https://github.com/camalot)

- Develop' of github.com:camalot/vscode-workspace-tasks: -[@camalot](https://github.com/camalot)


### 🚜 REFACTOR

#### _GENERAL_

- Move from npm to pnpm [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)


### 📚 DOCUMENTATION

#### _GENERAL_

- Moved some implemented plans [#219](https://github.com/camalot/vscode-workspace-tasks/issues/219)  -[@camalot](https://github.com/camalot)

- Add screenshot to running-tasks -[@camalot](https://github.com/camalot)

- Correct images on docs home -[@camalot](https://github.com/camalot)

- Setup for drjekyll [#226](https://github.com/camalot/vscode-workspace-tasks/issues/226)  -[@camalot](https://github.com/camalot)

- Update paths to follow liquid syntax [#226](https://github.com/camalot/vscode-workspace-tasks/issues/226)  -[@camalot](https://github.com/camalot)

- Correct images on docs home -[@camalot](https://github.com/camalot)

- Update reference for docs build badge -[@camalot](https://github.com/camalot)


### 🧪 TESTING

#### _GENERAL_

- Start adding some playwright tests for docs/ [#219](https://github.com/camalot/vscode-workspace-tasks/issues/219)  -[@camalot](https://github.com/camalot)

- Fix when testing npm and npm disabled that it still correctly tests [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)


### ⚙️ MISCELLANEOUS TASKS


#### _ACTIONS_
- More corrections to the actions [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- More corrections to the actions [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Resolve shellcheck SC2129 [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Release check set verify branch to develop -[@camalot](https://github.com/camalot)

- Adjust checks in release -[@camalot](https://github.com/camalot)

- Adjust checks in release for better layout -[@camalot](https://github.com/camalot)

- Remove the tests call as we already test -[@camalot](https://github.com/camalot)

- Remove -- from call -[@camalot](https://github.com/camalot)

- Setup rollback steps if creating release fails or other steps fail -[@camalot](https://github.com/camalot)

- Allow create release without publish -[@camalot](https://github.com/camalot)


#### _RELEASE_
- Update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update package version to 1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.12.2 -[@github-actions[bot]](https://github.com/github-actions[bot])

- Update changelog for v1.12.2 -[@github-actions[bot]](https://github.com/github-actions[bot])


#### _REPO_
- Update devcontainer -[@camalot](https://github.com/camalot)

- Setup workflows to allow deployment [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Setup workflows to allow deployment [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Fix calls to shared actions [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Fix calls to shared actions [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

- Fix calls to shared actions [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237)  -[@camalot](https://github.com/camalot)

#### _GENERAL_

- Update devcontainer extensions -[@camalot](https://github.com/camalot)

- Update devcontainer shell configuration -[@camalot](https://github.com/camalot)

- Update devcontainer shell configuration -[@camalot](https://github.com/camalot)

- Merge in changes -[@camalot](https://github.com/camalot)

- chore(release): update changelog for v1.12.1 -[@camalot](https://github.com/camalot)

- chore(release): update changelog for v1.12.1 -[@camalot](https://github.com/camalot)

- chore(release): update changelog for v1.12.2 -[@camalot](https://github.com/camalot)


### ◀️ REVERT

#### _GENERAL_

- Revert "chore(release): update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit b75717242ddcef7c63194551eb38a0dae1c240e9. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit fb2dfa1e7d41069f1fa8a757e482eafcb90bcd7f. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.12.1 -[@camalot](https://github.com/camalot)

- Revert "chore(release): update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit f0209ba95d059c3c3162cfdfe8014cf76f01919a. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.12.1 -[@camalot](https://github.com/camalot)

- Revert "chore(release): update changelog for v1.12.1 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit c6f07e97dd50084eb03410d5ff83e1dc0105a87f. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.12.2 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit 47cd57755f91b9d7fe69dcbb9a23ebb8274670c6. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.12.2 -[@github-actions[bot]](https://github.com/github-actions[bot])

- This reverts commit f978a8a1ff4b4646aea2587b1100bea8526ec2ae. -[@github-actions[bot]](https://github.com/github-actions[bot])

- Revert "chore(release): update changelog for v1.12.2 -[@camalot](https://github.com/camalot)


## GitHub

### ❤️ New Contributors

- [@github-actions[bot]](https://github.com/github-actions[bot])
### 💛 Contributors


- [@camalot](https://github.com/camalot)
## 📈 Commit Statistics


- `91` commits contributed to the release.
- `29` days have passed between the first and last commit.
- `64` commits parsed as conventional.
- `4` linked issues detected in commits.
  - [#212](https://github.com/camalot/vscode-workspace-tasks/issues/212) (referenced 1 time)
  - [#219](https://github.com/camalot/vscode-workspace-tasks/issues/219) (referenced 1 time)
  - [#226](https://github.com/camalot/vscode-workspace-tasks/issues/226) (referenced 1 time)
  - [#237](https://github.com/camalot/vscode-workspace-tasks/issues/237) (referenced 1 time)
- `30` days  have passed between releases.


![Statistics](https://quickchart.io/chart?c={type:'bar',data:{labels:['Commits','Contributors','Days%20Between%20Commits','Conventional%20Commits','Referenced%20Links','Days%20Since%20Last%20Release'],datasets:[{label:'Release',data:[91,2,29,64,4,30]}]}})



---


**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.12.0...v1.12.3

## [1.12.0] - 2026-05-02

### 🚀 Features

- Support for Taskfile wildcard task names #214

- Guided arguments for taskfile that have required variables

- Guided arguments for taskfile config setting


### 🐛 Bug Fixes

- CodeLens items not consistently showing for all npm scripts #213

- Npm do not show up until manual refresh #212

- Npm failing test for loading fix


### 🧪 Testing

- 100% coverage on pwshGetHelpResolver

- 100% coverage on pwshGetHelpResolver

- 100% coverage on nodeParseArgsResolver

- Coverage for nodeArgparseResolver

- Add coverage for stopTaskCommand

- Coverage for runTaskTool

- Coverage for stopTask command

- Coverage for runTaskWithArgs



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.11.0...v1.12.0

## [1.11.0] - 2026-04-28

### 🚀 Features

- Run and run with args for runnable files when in editor

- LM tool for getting and executing tasks

- Refactor ShellExecution calls #194

- Universal File-Level Run Action

- Codelens actions in task files at task line

- Python Script Enhancement to Identify Inputs #209

- PowerShell Script Enhancement to Parse Script Inputs #208

- Guided argument input helper for run with args on scripts

### 🐛 Bug Fixes

- Fix secrets tree item collision with github actions extension which caused 2 + action buttons

- Define untrustedWorkspaces capability

- Jupyter .ipynb File Tasks Are Not Discovered #195

- Dockerfile Editor Action Bar Run Button Shows Input Field / Triggers Twice #196

- Script Files (With or Without Shebang) Have No CodeLens Items #197

- Maven CodeLens Items Not Showing #200

- Poe Task CodeLens Items Appear After the Task Definition Line #199

- Poe Task Codelens Items Added at Line 0 #198

- Cargo-Make Makefile.toml CodeLens Items All on Line 0 #202

- Cargo-make custom.toml Has No CodeLens or Editor Action Bar Items #201

- Bitbucket Pipelines File Has No CodeLens or Editor Action Bar Items #203

- Rakefile Tasks Not Being Discovered #205

- Task File Changes Do Not Refresh CodeLens #206

- Pnpm package.yaml Tasks Are Not Discovered #207

- Resolve failing tests due to fixture path

- Fix codelens issues with poe/poetry/ant

- Resolved some tasks not being discovered by poe

- Resolved some tasks not discovered by poetry

- Resolve filewatcher leak causing test failure in github actions run

### 📚 Documentation

- Added info badges

- Queue name reference removed from UX and docs

- Some documentation layout cleanup

- Added screenshot example for codelens

- Fixed documentation about guidedArgInput default

### 🧪 Testing

- Improved test coverage

**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.10.0...v1.11.0

## [1.10.0] - 2026-04-22

### 🚀 Features

- Enhance justfile provider. #186

- Enhance mise to use cli task discovery


### 🐛 Bug Fixes

- Bitbucket-pipelines.yml item shows action bar items #184

- Bitbucket-pipelines.yml item shows action bar items #184

- Just parsing tasks incorrectly #185

- Restrict all task discovery if workspace is untrusted

- Ensure taskfile updates if Taskfile.yml is changed

- Yarn/bun/pnpm task execution ignores cwd resolved by ExecutableService #191

- Venv task provider strips .py extension from Python scripts whose name contains activate or deactivate #190

- Shell task falls through to workspace root path when no file URI is set #189

- GitHub Actions workflow_dispatch input collection logic is duplicated — fixes in one branch do not propagate #188

- Update glob for cargo-make

- Add shebang to node script

- fix: add shebang to node script

### 🚜 Refactor

- Refactor taskFactory — Provider-Owned Task Creation

- Phase 1: Simple Provider Migration taskFactory complete

- Phase 2: Complex Provider Migration

- Phase 3: Cleanup

- Venv scripts support removed as they did not actually function correctly



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.9.0...v1.10.0

## [1.9.0] - 2026-04-19

### 🚀 Features

- Support for Task (go-task) #176

- Gitlab-ci support #177

- CircleCI local execution #179

- Local bitbucket pipelines task support


### 🐛 Bug Fixes

- Toggle Compound Task (Queue) Execution Type menu item appears twice. #175

- Remove sudo call in dockerfile

- Resolve failing test

- Fixes for circleci bugs

- Resolve linter issues

- Change how python3 -> python link and pip3 -> pip link is created


### 📚 Documentation

- Update documentation home with new features by @camalot

- Update comparison matrix info by @camalot

- Move some docs around a little.

- Add glob pattern table generation

- Move cake / cmkae under build tools

- Updated info on new features

- Tree highlighting and other docs cleanup


### 🧪 Testing

- Add tests for glob patterns


### ⚙️ Miscellaneous Tasks

- Install codecov to container



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.8.0...v1.9.0

## [1.8.0] - 2026-04-16

### 🚀 Features

- Nodejs script support

- Warn if dotenv or .secrets file is git tracked

- Option to show secrets tree item, even when empty

- Support for extensionless scripts that are executable and have shebang

- Calculate estimated task duration

- Run Guard - Enable run confirmation on tasks


### 🐛 Bug Fixes

- Workspace-tasks not updating when saving

- Resolve run guard refresh on workspace-tasks defined confirm property


### 📚 Documentation

- Update documentation and readme by @camalot

- Documentation for feature comparison of task explorer and new features

- Update documentation to support katex


### ⚙️ Miscellaneous Tasks

- Workspace settings changes



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.7.0...v1.8.0

## [1.7.0] - 2026-04-14

### 🚀 Features

- Task metrics phase 1 implementation #157

- Task metrics phase 2 implementation #157

- Task metrics phase 3 implementation #157

- Task metrics phase 4 implementation #157

- Task metrics dashboard implementation phase 1

- Task metrics dashboard implement phase 2

- Task metrics dashboard implement phase 4

- Implement task history metrics clear

- Group configuration settings items #160

- Task type blacklist and whitelist #159

- Initial phases (1 & 2) of ask Environment Variable Management #158

- Task environment variables - phase 3 - 6

- Task Environment Variable Management #158

- Option to NOT order items #162


### 🐛 Bug Fixes

- Taskignore matching using 'micromatch' matching for task name

- Ensure that a task that is stopped is tracked as terminated

- Issue resolved with workspaceTasks.tasks.sortingEnabled not being respected

- Set the coffee icon to a softer white


### 💼 Other

- Remove unused tsc option and create typescript


### 📚 Documentation

- Update documentation with realtime loading gif by @camalot

- Removed unavailable shields.io badges by @camalot

- Plan for some future enhancements.

- Task metrics documentation implementation #157

- Task metrics dashboard implementation plan

- Implementation plan for better task filtering

- Add documentation for blacklist/whitelist settings feature #159

- Update documentation with new callout

- Update documentation for task environment variables

- Update documentation for task environment variables



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.6.0...v1.7.0

## [1.6.0] - 2026-04-11

### 🚀 Features

- Improvements in shell task loading [Phase 1]


### 🐛 Bug Fixes

- Some task type enable/disable settings are missing #154

- Added better support for scripts with and without shebang #152

- Update tests to mock the getConfiguration so the workspace can have defined settings for the project

- Resolve failure in test when running in github action

- Ensure the shell shebang lookup closes the file handle


### 📚 Documentation

- Added links to documentation for settings descriptions.

- Documented how the shebang processing works for interpreters

- Update documentation around the performance improvements

- Correct workspace-tasks-loading fix 5 documentation

- Correct shell-task-loading Phase 3 documentation


### ⚡ Performance

- Improvements on overall loading of tasks

- Additional improvements to loading performance of tasks

- Final steps of planned task loading improvements


### 🧪 Testing

- Defined mocking of vscode.workspace.getConfiguration


### ⚙️ Miscellaneous Tasks

- Add missing mapping for typescript



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.5.0...v1.6.0

## [1.5.0] - 2026-04-09

### 🚀 Features

- Added support for parallel and sequential queues

- Queues refactored as 'Compound Tasks' #149

- When setting enabled, group compound tasks at root of tree #149

- Enable vscode compound tasks to be grouped with compound tasks


### 🐛 Bug Fixes

- Compound tasks not remaining favorited after renamed #149

- Vscode compound tasks not updating state

- Correct position of run compound task action bar button

- Ensure queue setting is deprecated and backwards compatible with the new compoundTasks expanded setting #149

- CompoundTasksVscode id prefix normalized #149

- Ensure the correct filter ID is stored for hide/unhide when compound task are grouped at the root #149

- Provide command palette to purge invalid compound tasks


### 📚 Documentation

- Document the new features for Workspace Tasks Compound Tasks

- Documentation around troubleshooting and clearing bad compound tasks



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.4.0...v1.5.0

## [1.4.0] - 2026-04-07

### 🚀 Features

- Support for cmake and cake tasks

- Stop a compound task #144

- Stop a compound task #144


### 🐛 Bug Fixes

- Superlinter workflow permission fix

- Zizmor codecov token rule

- Zizmor token access from environment

- Correct failing tests

- Corrected failing tests looking for specific path


### 💼 Other

- Send Interrupt Signal on Stop Instead of Killing the Terminal #140


### ⚙️ Miscellaneous Tasks

- Docs ignore syntax lexer by @camalot

- Adding testing for some providers by @camalot

- Fix test suite for new tests by @camalot

- Added cmake provider.

- Fix test suite for new tests

- Fix lint errors

- Tsconfig changes for errors

- Documentation about new stop functionality

- Remove unused code block

- Bump version v1.4.0

- Update documentation for compound tasks

- Merge tag v1.3.0 in



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.3.0...v1.4.0

## [1.3.0] - 2026-03-22

### 🚀 Features

- Ability to hide individual tasks from .tasksignore #45

- Support for Gemfile bundle install/update


### 🐛 Bug Fixes

- Typo in the site name copied from other project

- Cargo tasks dont actually execute their task #129

- User level tasks from multiple profiles are not handled properly #134


### ⚙️ Miscellaneous Tasks

- Update the issue template link for documentation by @camalot

- Update documentation link in SUPPORT document. by @camalot

- Remove 'test' files

- Working on tests for new functionality

- Remove unused file

- Tests for .taskignore and fix failure cases

- Updates to the docs to support themes

- Update to themes for docs

- Update dependabot

- Dependency package updates

- Remove test files

- Ignore docs/ for superlinter

- Added more test coverage

- Editorconfig lint error fix



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.2.1...v1.3.0

## [1.2.1] - 2026-03-14

### 💼 Other

- V1.2.1 (#127) by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: implement some copilot suggestions by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: implement more robust iconUri for custom tasks by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: plan for .taskignore improvements by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: setup jekyll docs by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: remove timer script. not used by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: resolve markdownlint by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: resolve zizmor failure by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: resolve markdownlint error by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: implement improvements suggested by copilot by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: allow pushing to v* branches to ensure it is running correctly by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: try ruby version of jekyll by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: use rouge for highlighting doc code blocks by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: update a block to preview highlight by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: use tick syntax by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: remove code block from TOC items by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: get custom styles working by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: custom color theme by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: more documentation site configuration by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: style changes for documents by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: start setup of dev container by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: docs pages styling changes by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: implemented a devcontainer for being able to have all necessary tools for development by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: lint errors fixed by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: added pwsh and oh-my-posh to devcontainer by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: added documentation around the devcontainer and development scripts by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: more documentation refactoring by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: more design changes for documentation. by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: more documentation by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: linters resolutions by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: editorconfig update for linter errors by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: some dev container tweaks by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: updates to dev container by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: update documentation layout by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: update to devcontainer built-in tools by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: improve and update for documentation callouts by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: changes to npm/bun to exclude tasks when they are ignored by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: some tweaks to launch tests by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: update failing tests to mock to be enabled by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)

- * chore: update changelog by @camalot in [#127](https://github.com/camalot/vscode-workspace-tasks/pull/127)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.2.0...v1.2.1

## [1.2.0] - 2026-03-08

### 🚀 Features

- Enhanced performance via single find call for tasks by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)


### 🐛 Bug Fixes

- User level tasks are not handled properly #116 by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Element with id group:<group_name>:<file>.json is already registered #120 by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Add file indexing wait in taskFilesService integration tests by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Updated how the icons are rendered when it is a workspace-task iconUri by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- When a user task from a user's profile is loaded, it now shows correctly in the tree by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)


### 💼 Other

- V1.1.15 (#124) by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- V1.2.0 (#126) by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- The findFiles cache and invalidateCache tests were creating files and by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Immediately querying via vscode.workspace.findFiles without waiting for by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- VS Code's file indexer to pick up the new files. On Linux CI this caused by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Flaky failures ('1 test failed') because the indexer is slower than on by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Windows. by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Added a waitForFilesIndexed helper that polls vscode.workspace.findFiles by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Until the expected number of files is visible, matching the pattern used by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- By the existing Integration - findFiles test. by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)


### ⚙️ Miscellaneous Tasks

- Setup for some codecov by @camalot

- Test coverage info sent to codecov by @camalot

- Added test coverage for low coverage files by @camalot

- Test coverage for taskRunner by @camalot

- Remove test output files by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Documentation of plan for task loading performance by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Fix markdown lint errors by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Fix markdown lint errors by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Add codecov files to vscodeignore by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Update changelog by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Implement suggestions from copilot. by @camalot in [#124](https://github.com/camalot/vscode-workspace-tasks/pull/124)

- Update version info by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Update changelog by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Markdown-lint fix by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Revert eslint version by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Added ant tests by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)

- Update changelog by @camalot in [#126](https://github.com/camalot/vscode-workspace-tasks/pull/126)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.14...v1.2.0

## [1.1.14] - 2026-02-19

### 🐛 Bug Fixes

- Use workspaceState instead of globalState to save favorites/queues/recentTasks by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)

- Fixed removeFromFavorites being displayed on incorrect tree item by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)


### 💼 Other

- V1.1.14 (#114) by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)


### ⚙️ Miscellaneous Tasks

- Copilot suggestions and test fixing by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)

- Fix tests and restore file that was updated based on copilot suggestions by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)

- Resolve bad fast-xml-parser by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)

- Fix failing linter by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)

- Update changelog by @camalot in [#114](https://github.com/camalot/vscode-workspace-tasks/pull/114)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.13...v1.1.14

## [1.1.13] - 2026-02-17

### 🚀 Features

- Open all favorites by default or setting to do so #107 by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Too many context actions missing while script is executing #105 by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)


### 🐛 Bug Fixes

- Recent Tasks not showing #106 by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Recent Tasks not showing #106 by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Regression vscode task failure by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)


### 💼 Other

- V1.1.13 (#110) by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)


### ⚙️ Miscellaneous Tasks

- Adding tests by @camalot

- Commit the png for cargo by @camalot

- Commit the png for cargo by @camalot

- Improve test coverage by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Test suite changes by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Bump dev dependencies by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Ensure all tasks use the state manager to get a task id. by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Fix some tests that were configured incorrectly by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)

- Update changelog by @camalot in [#110](https://github.com/camalot/vscode-workspace-tasks/pull/110)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.12...v1.1.13

## [1.1.12] - 2026-02-14

### 💼 Other

- V1.1.12 (#102) by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat: Ability to sync favorites and queues. #91 by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore(repo): update links and some info in readme by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat: package.yaml support for pnpm #98 by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat: golang support by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat: golang support simplified by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * fix: ask History Panel is 'Forced Focus' on extension activation #101 by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat(tasks): Poetry initial task provider by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore: changes to poetry tasks glob by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore: added poetry icon by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat: add support for poe/poetry #95 by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat: added rake tasks support #97 by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * feat: added cargo and cargo-make support #94 by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore: update changelog by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore: disable javascript pritter by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore: fix tests by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore: fixed failing tests by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)

- * chore: remove unused constant by @camalot in [#102](https://github.com/camalot/vscode-workspace-tasks/pull/102)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.11...v1.1.12

## [1.1.11] - 2026-02-11

### 💼 Other

- Readme Cleanup (#89) by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- * chore(repo): README claims the Task History table view is "Persistent" across VS Code sessions #87 by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- * chore(repo): The Task History Tree View description doesn’t match the implementation #86 by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- * Update README.md by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- Copilot <175728472+Copilot@users.noreply.github.com> by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- Ryan Conrad <camalot@gmail.com> by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- * Update README.md by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- Copilot <175728472+Copilot@users.noreply.github.com> by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- Ryan Conrad <camalot@gmail.com> by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- --------- by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- Ryan Conrad <camalot@gmail.com> by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- Copilot <175728472+Copilot@users.noreply.github.com> by @camalot in [#89](https://github.com/camalot/vscode-workspace-tasks/pull/89)

- V1.1.11 (#90) by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(repo): Unused variable task. #88 by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(repo): logger is defined but never used in TaskHistoryService #83 by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * fix: The view mode context key uses 'tree' | 'webview' #85 by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * fix: The webview enables scripts but the HTML is injected without a Content Security Policy (CSP) / nonce setup.  #84 by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * feat: enable task history view persistence by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * feat(tasks): Support for Bun and Bun for NPM Script Runner #77 by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore: remove bun dependency by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * feat: Support for Bun and Bun for NPM Script Runner #77 by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(ux): ux changes to the task history table and actions by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * fix: update steps for the release action by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(changelog): update changelog by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(repo): lint error resolution. by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(repo): update editorconfig expectations for ps1 files by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(repo): resolve copilot review suggestions by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)

- * chore(repo): fix broken test by @camalot in [#90](https://github.com/camalot/vscode-workspace-tasks/pull/90)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.10...v1.1.11

## [1.1.10] - 2026-02-10

### 💼 Other

- V1.1.10 (#81) by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * chore(lint): path is imported but not used #76 by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * fix: terminatedTasks is tracked by task id, but that flag is never cleared. #75 by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * chore(tests): findMatchingTask introduces non-trivial matching behavior  #73 by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * feat: Task Run History View #80 by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * feat(tasks): initial ground work for 'bun' support. WIP by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * feat(ux): Task Run History View #80 by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * chore(changelog): update changelog by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)

- * chore(lint): fix linter errors by @camalot in [#81](https://github.com/camalot/vscode-workspace-tasks/pull/81)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.9...v1.1.10

## [1.1.9] - 2026-02-09

### 💼 Other

- V1.1.9 (#72) by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * fix: The status-reset logic is duplicated in both onDidEndTaskProcess and onDidEndTask. #66 by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * fix: onDidEndTask unconditionally marks any still-running task as success #69 by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * fix(tasks): When the tree is refreshed, npm tasks are not being added back. #70 by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * fix(tasks): Any task that seems to be a "system task" does not ever show up in the Recent Tasks. #71 by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * fix(tasks): VSCode Tasks executed by a compound task do not update state when running #67 by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * fix(tasks): npm type in .vscode/tasks.json not added to recent tasks when executed by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * chore(changelog): generate changelog by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)

- * fix(repo): EditorConfig lint error by @camalot in [#72](https://github.com/camalot/vscode-workspace-tasks/pull/72)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.8...v1.1.9

## [1.1.8] - 2026-02-09

### 💼 Other

- V1.1.8 (#65) by @camalot in [#65](https://github.com/camalot/vscode-workspace-tasks/pull/65)

- * fix: Composite-only tasks finish immediately #64 by @camalot in [#65](https://github.com/camalot/vscode-workspace-tasks/pull/65)

- * chore(repo): update readme and ignore test task files by @camalot in [#65](https://github.com/camalot/vscode-workspace-tasks/pull/65)

- * chore(changelog): update changelog by @camalot in [#65](https://github.com/camalot/vscode-workspace-tasks/pull/65)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.7...v1.1.8

## [1.1.7] - 2026-02-08

### 💼 Other

- V1.1.7 (#63) by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * fix: No tasks visible how best to debug? #61 by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * chore(debug): added logging channel and debug option by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * chore(tasks): changed how vscode tasks and npm tasks are initially loaded by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * chore(tasks): if system tasks defined for supported task type, those are used by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * chore(changelog): update changelog by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * feat(cursor): Support for Cursor (VS Code Version 1.105.1) #62 by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * chore(core): downgrade the minimum required vscode engine version by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * chore(changelog): update changelog by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * fix: Some types not displaying proper icon for the group #59 by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)

- * chore(task): add docker icon for #59 by @camalot in [#63](https://github.com/camalot/vscode-workspace-tasks/pull/63)


### ⚙️ Miscellaneous Tasks

- *(repo)* Update svg -> png to not overwrite existing png by default by @camalot



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.6...v1.1.7

## [1.1.6] - 2026-02-04

### 💼 Other

- V1.1.6 (#57) by @camalot in [#57](https://github.com/camalot/vscode-workspace-tasks/pull/57)

- * feat(tasks): universal task interfaces initial by @camalot in [#57](https://github.com/camalot/vscode-workspace-tasks/pull/57)

- * fix: treat vscode tasks as they are natively defined by vscode. #50 #49 #56 by @camalot in [#57](https://github.com/camalot/vscode-workspace-tasks/pull/57)

- * chore(changelog): update changelog by @camalot in [#57](https://github.com/camalot/vscode-workspace-tasks/pull/57)

- * chore(repo): fix failing test by @camalot in [#57](https://github.com/camalot/vscode-workspace-tasks/pull/57)

- * chore: checking for the file uri by @camalot in [#57](https://github.com/camalot/vscode-workspace-tasks/pull/57)

- * chore: resolve copilot suggestions by @camalot in [#57](https://github.com/camalot/vscode-workspace-tasks/pull/57)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.5...v1.1.6

## [1.1.5] - 2026-02-03

### 💼 Other

- V1.1.5 (#55) by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * fix(ux): incorrect icons for gradle/makefile/shell by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * fix: exclude png files from package as not used in package by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(deps-dev): bump @typescript-eslint/eslint-plugin from 8.53.1 to 8.54.0 #53 by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(deps-dev): bump @typescript-eslint/parser from 8.53.1 to 8.54.0 #52 by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(deps-dev): bump typescript-eslint from 8.53.1 to 8.54.0 #51 by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(repo): version bump by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(changelog): update changelog by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(repo): exclude gif from package by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * ensure that res/icon.png is included in package by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(changelog): fix changelog compare link and regenerate by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(repo): update npm package.lock by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)

- * chore(repo): set remote urls for images by @camalot in [#55](https://github.com/camalot/vscode-workspace-tasks/pull/55)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.4...v1.1.5

## [1.1.4] - 2026-02-02

### 💼 Other

- V1.1.4 (#48) by @camalot in [#48](https://github.com/camalot/vscode-workspace-tasks/pull/48)

- * fix(ux): Notification message on show/hide tasks and other locations should not have been enabled. #47 by @camalot in [#48](https://github.com/camalot/vscode-workspace-tasks/pull/48)

- * generate changelog by @camalot in [#48](https://github.com/camalot/vscode-workspace-tasks/pull/48)

- * chore(repo): remove some unused variables defined by @camalot in [#48](https://github.com/camalot/vscode-workspace-tasks/pull/48)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.3...v1.1.4

## [1.1.3] - 2026-02-01

### 🐛 Bug Fixes

- Bump @vscode/test-cli from 0.0.11 to 0.0.12 #42 by @camalot

- Bump mocha from 11.3.0 to 11.7.5 #41 by @camalot


### 💼 Other

- V1.1.3 (#46) by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * chore(repo): update layout of readme by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * chore(repo): some readme and docs updates by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * feat: ability to hide individual or groups of tasks by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * feat(ux): Ability to hide individual or groups of tasks #43 by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * feat(ux): Ability to hide individual or groups of tasks #43 by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * feat: Ensure vscode tasks respect the 'hide' property by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * feat(tasks): Added eslint tasks by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * feat(tasks): Added action context menu items #44 by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * chore(repo): super-linter fixes by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * chore(repo): generate changelog by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * fix(repo): Super-Linter log output directory by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * fix(repo): copilot PR suggestions to remove unused references. by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * fix(repo): fix permission to write comment on PR from super-linter by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * fix(repo): super-linter disable javascript_es due to not working correctly by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * fix(repo): editorconfig: extra space at end of line. by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)

- * fix(shell): fixed the execution of shell tasks which broke due to recent changes by @camalot in [#46](https://github.com/camalot/vscode-workspace-tasks/pull/46)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.2...v1.1.3

## [1.1.2] - 2026-01-31

### 🚀 Features

- Different icons for type/folder/task #31 by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)


### 🐛 Bug Fixes

- Cant run powershell tasks if inside of subdirectory with spaces in name #36 by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- Fixed JSON.parse(transferItem.value as string) can throw #40 by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)


### 💼 Other

- V1.1.2 (#39) by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * chore(repo): some workflow setup by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * chore(repo): run prettier --fix by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * chore(repo): run ci.yml action to get everything passing by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * fix: Bump fast-xml-parser from 5.3.3 to 5.3.4 #38 by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * chore(repo): generate changelog by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * fix: fix issue after updating fast-xml-parser by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * chore(repo): fix fast-xml-parser version. got reverted by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- * fix: missing icon for gradle and makefile in recent tasks group by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)


### ⚙️ Miscellaneous Tasks

- *(repo)* Added configuration documentation by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)

- *(repo)* Bump version by @camalot in [#39](https://github.com/camalot/vscode-workspace-tasks/pull/39)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.1...v1.1.2

## [1.1.1] - 2026-01-30

### 🚀 Features

- *(ux)* Add settings to show or hide different task hover icons #32 by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- Improved Task Grouping for visibility in mono repo or workspace with a lot of the same task type. #30 by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)


### 💼 Other

- V1.1.1 (#34) by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * feat: Deno task support by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(changelog): update cliff config by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(changelog): generate changelog by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * feat(ux): Add task hover button for showing the task location #33 by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(repo): modified the CONTRIBUTING document by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(repo): fix linter errors in markdown by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(repo): fix linter errors in markdown by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(changelog): update changelog by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(repo): fix PR review comments by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)

- * chore(repo): update version to v1.1.1 by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)


### ⚙️ Miscellaneous Tasks

- Added CONTRIBUTING and CODE_OF_CONDUCT by @camalot in [#34](https://github.com/camalot/vscode-workspace-tasks/pull/34)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.1.0...v1.1.1

## [1.1.0] - 2026-01-29

### 🐛 Bug Fixes

- Add colors to the action buttons for tasks (#21) (#26) by @jonatino in [#26](https://github.com/camalot/vscode-workspace-tasks/pull/26)


### 💼 Other

- V1.1.0 (#27) by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * feat(ux): Add an Explorer view for tasks #15 by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * chore(tests): work on the test coverage by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * chore(commands): code cleanup of some commands by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * chore(repo): remove runQueue command from extension.activate by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * chore(repo): completed commands refactor by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * feat(ux): Configurable click behavior of tasks #25 by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * feat(ux): Allow to disable checkmark after first execution of task #24 by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * chore(sample): update a sample file by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * fix: Add colors to the action buttons for tasks - favorites #21 by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)

- * feat(tasks): Add setting to control task terminal panel behavior #20 by @camalot in [#27](https://github.com/camalot/vscode-workspace-tasks/pull/27)


### ⚙️ Miscellaneous Tasks

- *(repo)* SUPPORT document and assets for it by @camalot



### New Contributors
* @jonatino made their first contribution in [#26](https://github.com/camalot/vscode-workspace-tasks/pull/26)

**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.0.3...v1.1.0

## [1.0.3] - 2026-01-27

### 💼 Other

- V1.0.3 (#17) by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(deps): update dependency version for @types/node by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * feat(tasks): added support for jupyter notebooks via the ms-toolsai.jupyter extensionn by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(task): ensure that the Tasks root has the proper icon by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(repo): fix typo and lint issues by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * feat(tasks): add abilitity to double click task item to run it #10 by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore: Fix readme markdown error. by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * feat: jupyter notebook support added in recent commit #11 by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * feat: update tasks to support double click to execute #10 by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * tests: add Configuration tests for settings get/update and event handling by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(repo): setup some actions and scripts for helping with testing -> publish by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * fix: preserve taskFileUri and taskSource when cloning items for Favorites/Recent so workspace tasks remain runnable by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * fix(tree): propagate original task ID to split tasks to prevent ID collisions in grouped trees by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(repo): moved the samples to a separate repo to get better real world testing out of it by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * fix: fixed an issue with unable to run multiple tasks at the same time. by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(repo): added readme for info on sample repository location by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * fix: grouped tasks by task separator may have wrong icon #13 by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(repo): clean up some npm scripts by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(commands): moving commands out of extension.activate by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(commands): moving commands out of extension.activate by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * fix: A few configuration options don't seem to be considered #14 by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(changelog): update changelog by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore(config): remove unused function to check status of shell type by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * feat(tasks): Restrict task search depth. #16 by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)

- * chore: cleanup unused changelog tool configuration by @camalot in [#17](https://github.com/camalot/vscode-workspace-tasks/pull/17)


### ⚙️ Miscellaneous Tasks

- *(repo)* Tooling config cleanup by @camalot



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.0.2...v1.0.3

## [1.0.2] - 2026-01-25

### 💼 Other

- V1.0.2 Release (#9) by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * mise implementation by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * mise implementation by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * some code cleanup that copilot identified by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * fix readme lint errors by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * start implementation of maven support by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * fix: github actions not respecting the ignore definitions. #7 by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * feat: add inline restart for running tasts. #6 by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * chore(docs): Updated readme on running tasks by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * feat(maven): maven task provider implemented by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * feat: work on the recent tasks feature by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * feat(recent): recent task tree items #4 by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * feat(tasks): some pre-work and samples for supporting jupyter notebooks by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * fix: Adding / Removing favorites is very slow #3 by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * chore(sample): updated the sample workspace to disable powershell profile by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * fix: Additional performance improvements when loading the task tree. #3 by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * fix: Task types not removed from tree after disabled in the settings #8 by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * chore(repo): setup some changelog generation by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * chore(settings): fixed missing settings translation by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * chore(settings): fixed configuration settings reference by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)

- * chore(repo): added .tasksignore to ignore list for vsix package by @camalot in [#9](https://github.com/camalot/vscode-workspace-tasks/pull/9)



**Full Changelog**: https://github.com/camalot/vscode-workspace-tasks/compare/v1.0.1...v1.0.2

## [1.0.1] - 2026-01-24

### 🐛 Bug Fixes

- Fix readme error and dependabot config by @camalot

- Fix readme error by @camalot


### 💼 Other

- Initial commit by @camalot

- Initial commit by @camalot

- Removed the context menu for now by @camalot

- Added some scaffolding for settings by @camalot

- More task providers by @camalot

- Update icons. add more task providers by @camalot

- Set up eslint and update packages by @camalot

- Revert dynamic TOML import and fallback parsing; remove helper and fallback tests by @camalot

- Added settings for github-actions and path config for act. by @camalot

- Update the readme to fix some lint errors by @camalot

- Added github actions support by @camalot

- Some refactoring of configuration by @camalot

- More cleanup of settings by @camalot

- Improve provider file-watching, venv handling, and Ant/ansicon execution by @camalot

- Updated and added some npm built-in tasks by @camalot

- Prepare for 'public' repository by @camalot

- Prepare for 'public' repository by @camalot

- Version bump for first public publish - 1.0.1 by @camalot


### 🚜 Refactor

- Refactoring and implementation by @camalot

- Refactor the shell task provider to be flexible for just about any type of 'shell executed script' by @camalot


### 📚 Documentation

- Documentation cleanup. yarn/pnpm support. png images for docs by @camalot


### ◀️ Revert

- Reverted some changes and update the target by @camalot



### New Contributors
* @camalot made their first contribution
