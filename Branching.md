### Quick Legend
<table>
<th>Instance<th>Branch<th>Description, Instructions, Notes
<tr><td>Stable<td>stable<td>Accepts merges from Working and Hotfixes
<tr><td>Working<td>master<td>Accepts merges from Features/Issues and Hotfixes
<tr><td>Features<td>feature-*<td>Always branch off HEAD of Working
<tr><td>Issues<td>issue-*<td>Always branch off HEAD of Working
<tr><td>Hotfix<td>hotfix-*<td>Always branch off Stable
</table>

The main repository will always hold two evergreen branches:
* `stable`
* `master`

## Branch Naming Convention

When creating new branches, please follow the syntax: name/tag/title
* `cyrus/feature/login-page`

Name:
* Your first name or nickname

Tags:
* feature
* issue
* hotfix

Title:
* Very short summary of the branch. Preferably less than 50 characters

## Types of Tags

### Stable
* This is a stable release of the software. A 'stable' update would be created every sprint or deliverable.

### Master
* This is the branch where all the features and issued get merged in. Checking for other issues goes here before moving up to `stable`.

### Feature
* When adding a new feature such as a new page, create a new `feature` branch to make your changes in.

### Issue
* When fixing an issue that would take time, create a new `issue` branch for you to fix the issue on.

### Hotfix
* Whenever there's an issue or bug that needs to be fixed as soon as possible, create a `hotfix` branch.
* This can also be for minor issues that can be fixed in less than an hour or so.