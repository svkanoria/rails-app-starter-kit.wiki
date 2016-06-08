Most applications need some way of:

1. Storing and viewing files uploaded by users
1. Associating these uploaded files with models (i.e. attaching them to models). For example, attaching an image or document to a post, setting a user profile picture etc.

We provide a full featured, flexible solution right out of the box!

## Features We Provide

* [`ActsAsAttachmentOwner`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/concerns/acts_as_attachment_owner.rb) Server-side DSL for declaratively configuring models to accept attachments
* [`attachment-library`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_library_directive.js) Angular directive for managing uploaded files on screen. This itself is made up of the following directives:
  * [`attachment-browser`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_browser.js) For browsing, editing and deleting uploaded files
  * [`fine-uploader`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/fine_uploader.js) For uploading files to a backing store (such as Amazon AWS S3. Chunking and resumable uploads supported out of the box!)
  * [`url-referrer`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/url_referrer.js) For adding files to the library by directly supplying a URL
* [`attachment-drop`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_drop.js) Directive to attach file(s) to a model, by dragging and dropping from the attachment library; or to detach file(s) from a model
* [`attachment-viewer`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_viewer.js) Directive for viewing individual attachments. Depending on the type of attachment (video, image, document) an appropriate player or viewer is used.
* The user can continue to use and navigate through the application while files are uploading

_Note: We use [FineUploader](http://fineuploader.com) to carry out the actual uploads. If you're not developing an open-source application, a license must be purchased. The same goes for [JWPlayer](https://www.jwplayer.com), an HTML5 and Flash based video player we use for playing back video attachments. Neither is very costly. However, if you wish, you can easily replace these with your own._

## Setup and Usage

Lets say you want to be able to attach files to posts.

_Note: Lets assume that you already have a Rails [`Post`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/post.rb) model, and an Angular [view](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/client/controllers/posts/edit.html) for editing posts (where you will let users attach files to the post being edited), and of course a [controller](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/angular/controllers/posts_ctrl.js) powering this view._

We'll tackle the code required, by showing exactly how such a setup is already built into the starter kit.

### Configuring the `Post` Model

We would like a post to accept a single image (uploadable *only* by the creator of the post), and also to accept zero or more files (images or anything else) contributed by users at large.

We provide a convenient DSL for declaratively specifying just these types of scenarios and constraints, which is flexible enough to handle pretty much any scenario/constraint you can come up with. The DSL is defined in [`ActsAsAttachmentOwner`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/concerns/acts_as_attachment_owner.rb), and the code is well documented.

`ActsAsAttachmentOwner` is written as an `ActiveSupport::Concern`, and any model that needs to be able to accept attachments must `include` this concern. 

The [`Post`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/post.rb) model uses this DSL to specify the attachments it accepts, and with what constraints. Read together with the DSL documentation, is self-explanatory.

### Setting Up the Angular View To Accept Attachments

Now posts have been configured to accept attachments on the server side. Next, we need to construct the UI that let users attach files.

This is done simply by sprinkling some [`attachment-drop`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_drop.js) tags on the Angular [view](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/client/controllers/posts/edit.html) for editing posts. The `attachment-drop` directive enables users to attach file(s) to a model, by dragging and dropping from the attachment library; or to detach file(s) from a model.

`attachment-drop` needs to display the list of files currently attached, which means it needs this information to come from the server. Since the controller powering the Angular 'edit post' view gets the details of the post to be edited from the 'edit' action of the Rails `PostsController`, the corresponding Rails [view](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/views/posts/edit.json.jbuilder) that renders the post's JSON to the client is where this needs to happen. The details of the currently attached files need to be in a particular format, and we provide an easy way of ensuring this:

In this view, there are two fragments of code that are of note:
* The ['layouts/attachments_by_role'](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/views/layouts/_attachments_by_role.json.jbuilder) partial renders the attachments related JSON correctly
* The `all_attachment_joins_by_role` method (defined in [`ActsAsAttachmentOwner`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/concerns/acts_as_attachment_owner.rb)) generates the JSON to be rendered by the above partial