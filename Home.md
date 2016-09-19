Welcome to the Rails App Starter Kit! 

## Demo

http://rails-app-starter-kit.herokuapp.com

Please treat any data (posts, users etc.) as transient, since these may be cleaned up from time to time.

The app's admin console can be accessed at:

http://rails-app-starter-kit.herokuapp.com/admin

To access the admin console, sign in with the following credentials:
* Email: admin@test.com
* Password: password

To see i18n and l10n (to Hindi) at work, append '/hi' to the above URLs.

For accessing via native apps, the app access token is z23498f58959thf85. See the [[Access From Native Apps|Access From Native Apps]] page for details. To simulate sending requests from a native app, you can use something like [Postman](https://www.getpostman.com) on your PC or browser.

_Everything in the demo is standard functionality!_

[[Quick Start|Quick Start]]

## Introduction

This is a starter project for creating applications using the Postgres, Rails and Angular stack.

Or rather, **its a starter project on steroids.**

Whereas most such projects restrict themselves to wiring together the various pieces of the stack (including any supporting libraries) to play nicely so that you don't have to, we've gone a step or two further.

###### Feature Packed ... 

After all, the wiring is just *one* of the bits of boilerplate code that developers need to replicate for each application. There could be several others - for instance
* authentication (via email and third party providers) 
* authorization, user management
* file uploading and attachment management
* an admin console for app admins
* secure API access via native apps
* I18n
 
...and so on.

Additionally, there could be bits of useful functionality such as searchable and sortable AJAX based data tables, DSLs for DRYing up boiler plate code, to name a few. 

We've built in *all* of the above and much more into the starter kit! Our mission is to give you *as much boiler plate code as possible*, so that you can focus on just your business logic.

###### ... Yet Completely Customizable

Of course, its all very well for us to provide so much out of the box. But what if you don't want to use a particular feature we provide? Or if you want to implement your own solution for it? 

Happily, almost every feature we've built in follows a "decorator" pattern of sorts, so you can take it or leave it, as you wish. Even within a feature itself, if it involves several moving parts, we've tried to separate the parts' interfaces and implementations, so that you can replace each part separately. 

If all this sounds a bit abstract, it'll become evident as you read through the rest of the wiki.

## Complete Wiring and Feature List

* Stack
  * [Postgres](http://www.postgresql.org)
  * [Ruby](https://www.ruby-lang.org/en) 2.2.4, [Rails](http://rubyonrails.org) 4.2, [Angular](https://angularjs.org) 1.5
  * [Puma](http://puma.io) web server
* Client side "low level" features
  * Integration with the [Bootstrap](http://getbootstrap.com) UI framework {[[Read more|Bootstrap UI Framework]]}
  * Angular based routing with [ui-router](https://angular-ui.github.io/ui-router), with helpers for authentication, role based authorization and navigation confirmation when there are unsaved form fields (works for Angular route changes, *and* when navigating to external URLs)
  * Angular based flash messages, similar to the Rails `flash`
  * Decorators providing useful additional functionality for Angular resources
  * A bunch of useful directives for UI elements and for extending Angular's own functionality
  * Angular and JS code testing using [Teaspoon](https://github.com/modeset/teaspoon) {[[Read more|Testing]]}
* Server side "low level" features
  * Asset management using [Bower](http://bower.io) {[[Read more|Asset Management with Bower]]}
  * Global key value store, for keeping track of random bits of persistent information without having to create ActiveRecord models {[[Read more|[Strong]KeyValueStore]]}
  * Secure API-based access for native apps {[[Read more|Access From Native Apps]]}
  * Background tasks using [DelayedJob](https://github.com/collectiveidea/delayed_job) (but easily swappable with any other library) {[[Read more|Background Tasks]]}
  * Miscellaneous useful dev tools {[[Read more|Server Side Dev Tools]]}
  * Rails code testing using [RSpec](http://rspec.info) and other best practices {[[Read more|Testing]]}
* Higher level features
  * Rails and Angular "mini libraries" for searchable and sortable AJAX based data tables using [jQuery DataTables](https://datatables.net) {[[Read more|jQuery DataTables]]}
  * Rails and Angular code for user account management (including authentication via Facebook, Google and other providers) using [Devise](https://github.com/plataformatec/devise), and role based authorization using [Pundit](https://github.com/elabs/pundit) {[[Read more|User Account Management]]}
  * Angular "mini library" for DRYing up HTML forms, and integrating with CSRF protection and with server side form validation {[[Read more|HTML Forms]]}
* Very high level features
  * Complete file upload management (using [FineUploader](http://fineuploader.com)), attaching uploads to models, and viewing them, via a central attachment library {[[Read more|Attachment Library]]}
  * Full featured admin console for administrators {[[Read more|Admin Console]]}
  * Angular code, and a Rails "mini library" for admin controlled application settings, with multi-layered fallback on Rails secrets and environment variables
  * Admin configurable outgoing email settings, built using the above application settings {[[Read more|Outgoing Email]]}
  * Complete i18n (across the Rails and Angular code, including all Angular directives), and sample Hindi l10n {[[Read More|I18n]]}
* Other features
  * **Multi-tenancy!!** Check out the [multi-tenant branch](https://github.com/svkanoria/rails-app-starter-kit/tree/multi-tenant) for building multi-tenant applications. Provides *all* the features the master branch provides!
  * Ready to deploy on Heroku

## What Next?

Interested in using the starter kit to build your own application? Then head over to the [[Quick Start|Quick Start]] page, and get set up and running in minutes.