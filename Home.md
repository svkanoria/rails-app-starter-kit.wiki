Welcome to the Rails App Starter Kit! 

* [Introduction](.#Introduction)
* [Complete Wiring and Feature List](.#Complete-Wiring-and-Feature-List)

# Introduction

This is a starter project for creating applications using the Postgres, Rails and Angular stack.

Or rather, **its a starter project on steroids.**

Whereas most such projects restrict themselves to wiring together the various pieces of the stack (including any supporting libraries) to play nicely so that you don't have to, we've gone a step or two further.

### Feature Packed ... 

After all, the wiring is just *one* of the bits of boilerplate code that developers need to replicate for each application. There could be several others - for instance
* authentication (via email and third party providers) 
* authorization, user management
* file uploading and attachment management
* an admin console for app admins
* secure API access via native apps
 
...and so on.

Additionally, there could be bits of useful functionality such as cancelable AJAX requests, searchable and sortable AJAX based data tables, DSLs for DRYing up the code, to name a few. 

We've built in *all* of the above and much more into the starter kit! Our mission is to give you *as much boiler plate code as possible*, so that you can focus on just your business logic.

### ... Yet Completely Customizable

Of course, its all very well for us to provide so much out of the box. But what if you don't want to use a particular feature we provide? Or if you want to implement your own solution for it? 

Happily, almost every feature we've built in follows the "decorator" pattern, so you can take it or leave it, as you wish. Even within a feature itself, if it involves several moving parts, we've tried to separate the parts' interfaces and implementations, so that you can replace each part separately. 

If all this sounds a bit abstract, it'll become evident as you read through the rest of the wiki.

# Complete Wiring and Feature List

* Stack
  * Postgres
  * Ruby 2.2.2, Rails 4.2.2, Angular ~1.3
  * Puma web server
* Client side "low level" features
  * Asset management using Bower
  * Integration with the Bootstrap CSS framework
  * Angular based routing with ui-router
  * User confirmation before navigating away, such as from unsaved form fields (works for Angular route changes, *and* when navigating to external URLs)
  * Angular based flash messages, similar to the Rails flash
  * Decorators providing essential additional functionality for Angular resources
  * A bunch of useful directives
  * Angular and JS code testing using Teaspoon
* Server side "low level" features
  * Global key value store for keeping track of random bits of information
  * Secure API-based access for native apps
  * Rails code testing using RSpec and other best practices
* Higher level features
  * Rails and Angular "mini libraries" for searchable and sortable AJAX based data tables using jQuery DataTables
  * Rails and Angular code for user account management (including authentication via Facebook, Google and other providers) using Devise, and role based authorization using Pundit
  * Angular "mini library" for DRYing up HTML forms, and integrating with CSRF protection and with server side form 
validation
* Very high level features
  * Complete user upload management (using FineUploader), attaching uploads to models, and viewing them, via a central attachment library
  * Full featured admin console for administrators
  * Angular code, and a Rails "mini library" for admin controlled application settings, with multi-layered fallback on Rails secrets and environment variables
* Other features
  * **Multi-tenancy!!** Check out the `multi-tenant` branch for building multi-tenant applications. Provides *all* the features the master branch provides!
  * Ready to deploy on Heroku