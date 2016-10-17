# Setup for dpn-dev.stanford.edu

## Synchronization

This [`dpn-sync`](https://github.com/dpn-admin/dpn-sync) project will synchronize registry records across the DPN nodes.  The registry data is the responsibility of the [`dpn-server`](https://github.com/dpn-admin/dpn-server) project.

## Deployment
```sh
git clone git@github.com:dpn-admin/dpn-sync.git
git checkout master
bundle install
bundle exec cap dev deploy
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

The `dpn-dev` system is deployed using the `production` environment, see
- [private] https://github.com/sul-dlss/shared_configs/tree/dpn-dev-sync
  - config/environments/production.rb

#### Initial Setup

```sh
git clone git@github.com:dpn-admin/dpn-sync.git
cd dpn-sync
bundle install
bundle exec cap dev deploy:check # accept 'master' branch
# ssh for admin access and then:
cd ~/dpn-sync/shared
git clone git@github.com:sul-dlss/shared_configs.git repo_configs
cd repo_configs
git checkout dpn-dev-sync
cp -rlf * ../
```

#### Updates

Push any changes to git@github.com:sul-dlss/shared_configs.git and then:
```sh
# 1. modify, commit and push changes to
#    https://github.com/sul-dlss/shared_configs/tree/dpn-dev-sync
# 2. ssh for admin access and then:
cd ~/dpn-sync/shared/repo_configs
git fetch --all
git reset --hard origin/dpn-dev-sync
cp -rlf * ../
```

#### Restart

Do a config update, as above, and then use capistrano tasks to restart services:
```sh
# 1. restart the sidekiq background jobs
cap dev sidekiq:rolling_restart
# 2. restart the web app
cap dev deploy:restart
```

## Service Dashboards

- View the Sidekiq dashboard at
  - https://dpn-dev.stanford.edu/sync/sidekiq

- View the system status at
  - https://dpn-dev.stanford.edu/sync/status

## Node Configuration for DPN-DEV

The dpn-dev nodes are described in a shared google-doc (request access to read and edit that document from the DPN project administrators).  Using the google-doc information, update the data in the `production` environment, see
- [private] https://github.com/sul-dlss/shared_configs/tree/dpn-dev-sync
  - config/environments/production.rb
