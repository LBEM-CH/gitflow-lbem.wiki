# Reference: git flow config

### git flow config - List the git-flow configuration

#### Description
 List the git-flow configuration

#### Synopsis
git flow config [-h]

#### Options
-h,--[no]help
show this help

--showcommands
Show git commands while executing them

---

### git flow config set - Update the git-flow configuration

#### Description
Update the git-flow configuration.

#### Synopsis
git flow config set [options] \<config-option\> \<config-value\> 

#### Options
-h,--[no]help
show this help

--showcommands
Show git commands while executing them

*Use config file location*  
--local  
use repository config file - Default  

--global  
use global config file  

--system  
use system config file  

--file ...  
use given config file  


*Config Options*  
The following are the options you can set  
master			 - string  - Branch name for production releases  
develop			 - string  - Branch name for "next release" development  
feature			 - string  - Feature branch prefix  
hotfix			 - string  - Hotfix branch prefix  
release			 - string  - Release branch prefix  
support			 - string  - Support branch prefix  
versiontagprefix - string  - Version tag prefix  
allowmultihotfix - boolean - Allow multiple hotfix branches

*LBEM Edition Options*  
finishmode       - string  - Finish behavior: classic, propose, or ask (default: classic)  
syncstrategy     - string  - Sync behavior: rebase or merge (default: rebase)  
proposeopen      - boolean - Auto-open browser on propose (default: true)

---

### git flow config base - Update the git-flow base settings.

#### Description
Update the git-flow base configuration used when finishing a branch.

#### Synopsis
git flow config base [options] \<branch\> [\<base\>] 

#### Options
-h,--[no]help
show this help

--get  
Get the base for the given branch (default behavior).

--set   
Set the given base for the given branch.

---

### git flow config export - Export config to .gitflow file (LBEM Edition)

#### Description
Export the current git-flow configuration to a `.gitflow` file in the repository root. This file can be committed to share settings with your team.

#### Synopsis
git flow config export [-h]

#### Options
-h,--[no]help
show this help

--showcommands
Show git commands while executing them

#### Output
Creates a `.gitflow` file with the following format:
```ini
[branch]
    master = main
    develop = develop

[prefix]
    feature = feature/
    bugfix = bugfix/
    release = release/
    hotfix = hotfix/
    support = support/
    versiontag = 

[finish]
    mode = classic

[sync]
    strategy = rebase

[propose]
    open = true
```

#### Usage
```shell
# Export current settings
git flow config export

# Commit the file to share with team
git add .gitflow
git commit -m "Add git-flow team configuration"
```
