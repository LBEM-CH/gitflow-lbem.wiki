# Reference: git flow hotfix

### git flow hotfix - Lists all hotfix branches

#### Description
Lists all local hotfix branches

#### Synopsis
git flow hotfix [list] [-h] [-v]

#### Options
-h,--[no]help  
show this help

-v,--[no]verbose  
verbose (more) output

---

### git flow hotfix start - Start a hotfix branch

#### Description
Start new hotfix branch named _\<version>_, optionally base it on _\<base>_ instead of the _\<master>_ branch

#### Synopsis
git flow hotfix start [-h] [-F] \<version> [\<base>]

#### Options
-h,--[no]help  
show this help

--showcommands  
Show git commands while executing them

-F,--[no]fetch  
fetch from origin before performing finish

---

### git flow hotfix finish - Finish a hotfix branch

#### Description
Finish hotfix branch _\<version>_

#### Synopsis
git flow hotfix finish [-h] [-F] [-s] [-u] [-m | -f ] [-p] [-k] [-n] [-b] [-9] _\<version>_

#### Options
-h,--[no]help  
show this help

--showcommands  
Show git commands while executing them

-F,--[no]fetch  
fetch from origin before performing finish

-s,--[no]sign  
sign the release tag cryptographically

-u,--signingkey  
use the given GPG-key for the digital signature (implies -s)

-m,--message  
use the given tag message

**NOTE:** to enter a multi-line tag message the format needs to be "$(printf 'message text with \n as needed for formating')"

-f,--messagefile  
use the contents of the given file as tag message

-p,--[no]push  
push to origin after performing finish

-k,--[no]keep  
keep branch after performing finish

--[no]keepremote  
keep the remote branch

--[no]keeplocal  
keep the local branch

-n,--[no]notag  
don't tag this release

-T,--tagname  
Use given tag name

-b,--[no]nobackmerge  
  don't back-merge master, or tag if applicable, in develop

-9,--[no]create-release  
Create a GitHub/GitLab release after finishing (LBEM Edition)

#### GitHub/GitLab Releases (LBEM Edition)
When `--create-release` is specified, the command will:
1. Complete the standard hotfix finish (merge, tag, etc.)
2. Push the tag to origin (required for release creation)
3. Create a GitHub/GitLab release using the CLI tool:
   - GitHub: uses `gh release create`
   - GitLab: uses `glab release create`

The release notes are auto-generated from commits since the last tag.

#### Configuration
- `gitflow.hotfix.finish.create-release` - Set to `true` to create releases by default

---

### git flow hotfix publish - Publish the hotfix branch

#### Description
Start sharing hotfix _\<name>_ on $ORIGIN

#### Synopsis
git flow hotfix publish [-h] \<name>

#### Options
-h,--[no]help  
show this help

--showcommands
Show git commands while executing them

---

### git flow hotfix delete - Delete a hotfix branch

#### Description
Deletes a given hotfix branch

#### Synopsis
git flow hotfix delete [-h] [-f] [-r] _\<name>_

#### Options
-h,--[no]help  
show this help

--showcommands
Show git commands while executing them

-f,--[no]force  
force deletion

-r,--[no]remote  
delete remote branch

---

### git flow hotfix rebase - Perform a rebase

#### Description
Rebase _\<name>_ on _\<base_branch>_

#### Synopsis
git flow feature rebase [-h] [-i] [-p] [\<name|nameprefix>]

#### Options
-h,--[no]help  
show this help

--showcommands  
Show git commands while executing them

-i,--[no]interactive  
do an interactive rebase

-p, --[no]preserve-merges  
preserve merges

---

### git flow hotfix rename - Rename a hotfix branch

#### Description
Rename branch _\<name>_ to _\<new_name>_

#### Synopsis
git flow hotfix rename [-h] \<new_name> [\<name>]

#### Options
-h,--[no]help  
show this help

--showcommands  
Show git commands while executing them

---

### git flow hotfix sync - Sync hotfix branch (LBEM Edition)

#### Description
Synchronize hotfix branch _\<name>_ with the production branch. This command fetches updates from origin and updates the hotfix branch with any changes from the production branch.

#### Synopsis
git flow hotfix sync [-h] [\<name|nameprefix>]

#### Options
-h,--[no]help  
show this help

--showcommands  
Show git commands while executing them

#### Behavior
1. Stashes any uncommitted changes
2. Fetches updates from origin
3. Updates the production branch (e.g., main/master) with remote changes
4. Merges production branch into hotfix branch (if there are changes)
5. Restores stashed changes

This is useful when multiple hotfixes are in progress and one has been merged to production.
