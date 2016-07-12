# Setup for dpn-dev.stanford.edu

## Synchronization

This [`dpn-sync`](https://github.com/sul-dlss/dpn-sync) project will synchronize registry records across the DPN nodes.  The registry data is the responsibility of the [`dpn-server`](https://github.com/sul-dlss/dpn-server) project.

## Deployment
```sh
git clone git@github.com:sul-dlss/dpn-sync.git
git checkout master
bundle install
bundle exec cap development deploy
# accept the 'master' branch
```

Notes on `bundle-audit`:
  - If a deployment fails, it can be run manually to check and resolve the problem:

      ```sh
      gem install bundler-audit
      bundle-audit check --update
      ```
      - use `bundle update {gem}` to resolve vulnerabilities
      - re-run bundle-audit and commit/push the gem updates
      - redeploy the application
      - create a PR on the upstream project to fix these vulnerabilities
        - create a new branch and cherry-pick the commit with the gem updates
        - push the branch up and use github to create a PR on the upstream project
        - when the PR is merged, sync it and rebase in this fork of the project

## SSH for Admin Access

    $ kinit # get Kerberos tickets
    $ ssh dpn@dpn-dev # when Kerberos credentials allow it
    [dpn@dpn-dev ~]$ cd dpn-sync/current/

## Configuration

The `dpn-dev` system is deployed using the `development` environment, see
- https://github.com/sul-dlss/dpn-sync/blob/sdr/config/environments/development.rb

Some shared configuration files are kept in our private repositories at
- [private] https://github.com/sul-dlss/shared_configs/tree/dpn-dev-sync

#### Initial Setup

```sh
git clone git@github.com:sul-dlss/dpn-sync.git
cd dpn-sync
bundle install
bundle exec cap development deploy:check # accept 'master' branch
# ssh for admin access and then:
cd ~/dpn-sync/shared
git clone git@github.com:sul-dlss/shared_configs.git repo_configs
cd repo_configs
git checkout dpn-dev-sync
cp -rlf * ../
```

#### Update Configs

Push any changes to git@github.com:sul-dlss/shared_configs.git and then:
```sh
# ssh for admin access and then:
cd ~/dpn-sync/shared/repo_configs
git fetch --all
git reset --hard origin/dpn-dev-sync
cp -rlf * ../
```




- After this setup, check the Sidekiq dashboard on dpn-dev at
  - https://dpn-dev.stanford.edu/sidekiq

#### Configuration Updates

```sh
# 1. modify, commit and push changes to
#    https://github.com/sul-dlss/shared_configs/tree/dpn-dev-sync
# 2. ssh onto the server as the application user
cd ~/dpn-sync/shared/repo_configs
git fetch --all
git reset --hard origin/dpn-dev-sync
cp -rlf * ../
```

## Node Configuration for DPN-DEV

The dpn-dev nodes are described in a shared google-doc (request access to read and edit that document from the DPN project administrators).  Using the google-doc information, ... TODO ...

