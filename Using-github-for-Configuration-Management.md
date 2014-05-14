# Concept Overview

The purpose of this document to define some principles in connection with updating particular environment configurations in Github.

## Benefits from using GitHub

There are several benefits of using GitHub as a storage for configuration files.

1. Version control. Git is a version control system. That is by using its facilities to store the files one can check the changes, quickly switch to a previous versions and similar. No need to manually maintain the backups etc.
1. Fast and Easy way to share the configuration. Whenever the user encounters a problem operating the application on a particular environment, the configuration can be committed to a particular Git source repository, and thus will become available for all relevant stakeholdes. No need to compress files and send them over email. The GitHub Web UI allows easy navigation, search and compare features online.
1. Secure storage. GitHub provides a flexible way to set permissions for repositories. Customer Configurations are held in private repositories and only those who have access can read them.

> Sample: Consider the following case. After a few configurational changes, the system stops functioning properly. The operators do not recall the exact changes performed, but the support may finds out the problem. Using Git, every change by operators will be committed to Github with a comment explaining the changes. The changes will immediately appear on the Github website, and is available for the Support staff. It is also possible to clone repositories for testing and investigating purposes. When the problem has been detected, the Support staff can commit the fix to the repository. The environment operators then have to pull the changes and restart some components in order for the changes to take effect.

> Tip: In a future Configuration Server release, the remote Git repositories will be integrated into the Configuration Server core functions.

## Requirements for the Environment

In order to effectively use the advantages of Github with a Configuration Server, we would recommend to ensure several preconditions.

1. A **git** client has to be available on the Config_Server
1. Secure authentication keys have to be configured between the Config_Server host and your chosen Git server source
1. Your configuration repository (in your chosen Git server source) has to be cloned into the CONFIG_REPOSITORY directory of the Config_Server

# Git Repository Layout

Baxter hosts (by meaning of GitHub) multiple git repositories for configuration files. Each repository is dedicated to a particular customer. In order to use the service from Baxter the customer has to:

1. Register an account(s) GitHub
1. Tell the accounts to Baxter for getting the access to git repository
1. Define the available environments customer wants to configure using the github

Every git repository for configuration files contains multiple branches. Each branch has a similar directory/file structure. But each branch corresponds to a particular environment.

By other words, if the customer runs multiple environments, like "production", "preprod", "integration", "acceptance" then github repository will have corresponding branches with the same or similar names. That is as long the environment exists, the corresponding branch will keep the configuration files for such an environment.

When new environment is created for the product, then a new branch has to be prepared. If some environment is destroyed, then the corresponding branch can be deleted from a github.

As described earlier in this documentation, the github repository must be cloned into the CONFIG_REPOSITORY directory on Configuration Server filesystem.

```
 - CFG_SERVER_ROOT/
   +- bin/
   +- etc/
   +- processors/
   +- repository/
      +- com
         +- baxter
            +- pe
               +- constants.license
               ....
```

That is, the github repository must be cloned into the CFG_SERVER_ROOT/repository. If for some reasons the Configuration Server has been set up with different (not default) location of configuration repository then clone to that location.

According the the definition above, the structure of the files on github must correspond to the Configuration Server repository layout. (e.g. com directory in the root, com contains baxter and so on).

# Practical Use

This section explain real-life use cases related to configuration management and the ways to reach the desired goals.

Next few subsections describe the practical commands to be executed for a necessary cases. Here are the conventions used in those explanations:

* CFG_REPO_ROOT - is an absolute path to the configuration repository location on Config Server host. It is typically the directory /opt/baxter/config-server/repository or /var/local/baxter/configuration-server/repository or similar.
* ENVT - the branch name that correspond to the environment you are operatin on (something like, "preprod", "devel", "live" etc)

## Bare installation

This use case is applicable to a freshly installed config server on new environment. It is assumed that configuration repository on github already contains a branch for newly created installation (environment), otherwise please see #Add new Environment case. Let us assume the environment name is ENVT.

Configuration Server installer creates an empty directory CFG_REPO_ROOT, the actual path may differ depending on the distribution you use for installation.

```
cd /opt/baxter/config-server/repository
 
# You have to replace <Conf-Repo> with real repository name on github
git clone -b ENVT git@github.com:BAXTER-IT/<Conf-Repo>.git .
```

Your cloned workspace will be associated with branch "ENVT" on github.

## Switching Environments

If you want to reproduce the behavior from another environment you want to switch your config server to some different configuration environment. You typicaly do it by replacing all configuration files to the revision that corresponds to that other environment. Let's assume we need to switch to configuration for Preprod.

```
cd CFG_REPO_ROOT
git checkout Preprod
# if you previously did any kond of switching in this workspace it would be safer to ensure you have the most recent files here
git pull origin Preprod
```

> Warning: If you are going to change some files here, then the first push command may specify the options to associate the workspace with that particular branch: `git push --set-upstream origin Preprod`

## Getting Updates

Typical case to get the recent updates to the config server. Let's assume the config server is already bound to a proper repository branch on github . To get the recent updates to config files do:

```
cd CFG_REPO_ROOT
git pull
```

## Changing Configurations

You use this scenario if you want to change some configuration and persist it within a github.

```
cd CFG_REPO_ROOT
 
# Now do your changes in ay way you like
vi jvm.xml
mcedit log.xml
cp jms.xml jms\(other\).xml
 
# When you are done with your changes to files
git commit -a -m "The reason why I changed the files"
 
# Check if somebody else has made any updates
git pull
 
# You may get some conflicts here as well. Every file after resolving the conflicts has to be "re-added"
git add my_conflicting_file.xml
git commit -a -m "Resolving conflicts"
 
# Finally you push your changes to github
git push
```

## Merge Environments

This case covers several scenarios:

1. You may need to create a new configuration source and add it to all environments
1. You may want to change the format of some config sources and apply the change to all environments

You typicaly do the necessary changes in one branch (preferrably master) and then merge the changes to all necessary branches.

> Hint: Of course, you can repeat the same sequence of changes for each branch/environment directly, but if you have many environments you will most likely give up after repeating it just second time :)

Let's assume you applied your changes to master branch and pushed to github. Now you want those changes to be merged on each environment. On every related environment you have to run git merge, like following:

```
cd CFG_REPO_ROOT
 
# The easiest way to merge all files is to pull master into your workspace
git pull origin master
 
# However this may be not what you wanted.
# TODO complete example for single file merge
```

## Add new Environment

According to the conventions, every environment has its own branch in git config repository. The branch name typically corresponds to the environment name/alias as specified on topology diagram.

This use case covers a scenario where we want to allocate completely new environment and prepare the configuration for this environment.

First of all you decide which of existing environments is most close to your new environment. Using the existing environment as template may save effort on initial preparation. Let us assume the most similar environment is **MyEnv**.

```
cd CFG_REPO_ROOT
 
# A. If you have still empty repository directory, otherwise skip this command
# You have to replace <Conf-Repo> with real repository name on github
git clone -b MyEnv git@github.com:BAXTER-IT/<Conf-Repo>.git .
 
git checkout -b ENVT MyEnv
```

> Hint: Alternatively you can always use master branch as a source for every new environment.

At this stage your local workspace is targeted to a new branch named **ENVT** but not yet pushed to the github. You can manage all configuration files in a workspace (add/delete/edit etc), and then commit your changes.

Finally you push your branch to a github.
```
git push --set-upstream origin ENVT
```

> Hint: The --set-upstream tells git to associate current workspace with origin/ENVT, so that later you can call pull/push without specifying the upstream and branch.