# Quick Start

Pre-requisites: You must have Node, Bower and Ruby installed.

1. Download or clone this repo
1. Run the following command in the application's root directory:

    $ bundle install

   This should set up all the gems required. Note: Installing the pg gem can be
   a pain. See http://stackoverflow.com/questions/19262312/installing-pg-gem-failure-to-build-native-extension
   for help.

1. Create two databases named as follows, or edit /config/database.yml to suit
   your needs, and then create the appropriate databases:
   * rails-app-starter-kit_development (for developing)
   * rails-app-starter-kit_test (for testing)

   Also change the production database details, either now, or before you wish
   to push your app to production. If you use Heroku, these details will be
   overridden anyway, but its still good to change them, for completeness.

1. Run the following command:

        $ rake db:migrate

   This will set up the required tables in the database. If a rake version
   mismatch throws up an error, run the command (and all future rake commands)
   in the bundler's context as follows: `bundle exec rake db:migrate`.

1. Change the session key in /config/initializers/session_store.rb to suit your
   application.