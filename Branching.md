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

When creating new branches, please follow the syntax: name/tag/title
> cyrus/feature/login-page

Name:
* Your first name only

Tags:
* feature
* issue
* hotfix

Title:
* Very short summary of the branch

### Stable
* This is a stable release of the software.

### Master
* This is the branch where all the features and issued get merged in. Checking for other issues goes here before moving up to `stable`.

### Feature

### Issue

### Hotfix