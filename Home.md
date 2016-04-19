Welcome to the Rails App Starter Kit! 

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