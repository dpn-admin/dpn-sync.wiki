# DLSS Best Practices

Notes on how this project meets recommended best-practices, documented at
  - https://github.com/sul-dlss/DeveloperPlaybook

### Version control
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/version_control.md
  - [x] git and github support

### Licensing
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/licensing.md
  - [x] this is covered by an open source license

### Rails/Sinatra projects
- This project is focused on `Sidekiq` background jobs that run on a `Redis` persistence layer, without any Rails components.  However, the `Sidekiq` framework provides a web dashboard powered by `Sinatra`, so some of the DLSS best-practices for a web-app may apply here.
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/setting_up_rails_projects.md
  - [x] open source (as noted above)
  - [x] use the config gem for configuration management
  - [x] implemented continuous integration
    - [x] travis
    - [x] code coverage
    - [x] code style checking
  - [-] default rails database
    - not required, the `Sidekiq` framework is based on a `Redis` backend
  - [-] use rspec-rails
    - not required, this `Sinatra` app uses `rack/test` and `rspec`

### Documentation
- https://github.com/sul-dlss/DeveloperPlaybook/tree/master/best-practices/documentation
  - [x] uses Yard

### README
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/howto_readme.md
  - [x] provides README.md

### Deployment
- https://github.com/sul-dlss/DeveloperPlaybook/blob/master/best-practices/deployment.md
  - [x] uses Capistrano
