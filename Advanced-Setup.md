# Advanced Setup

Once you have the starter kit up and running (see the [[Quick Start|Quick Start]] guide if you still need to do so), you can set up some of its more advanced features.

## Authentication Via Third Party Providers

By default, the app is configured to support authentication via third party providers. If you don't need this functionality, do the following:

* Comment out the `:omniauthable ...` line in [/app/models/user.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/user.rb)
* Comment out the `controllers: ...` line with the `devise_for` directive in [/config/routes.rb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/config/routes.rb)

To allow authentication via Facebook, create a Facebook app if you haven't already, and set the following environment variables:

    FACEBOOK_APP_ID=<Your Facebook App ID>
    FACEBOOK_APP_SECRET=<Your Facebook App Secret>

To allow authentication via Google, create some Google OAuth2 credentials if you haven't already, and set the following environment variables:

    GOOGLE_CLIENT_ID=<Your Google OAuth2 client ID>
    GOOGLE_CLIENT_DECRET=<Your Google OAuth2 client secret>

To disable authentication via either one of Facebook or Google, modify the `:omniauthable ...` line in [/app/models/user.rb](/app/models/user.rb) appropriately (it is self-explanatory).