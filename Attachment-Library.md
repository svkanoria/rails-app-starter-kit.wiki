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
* AWS [S3](https://aws.amazon.com/s3) storage support out of the box, with chunked and resumable uploading, and protected access via AWS's [CloudFront](https://aws.amazon.com/cloudfront) CDN (can be easily extended to support different/additional backing stores and CDNs)

_Note: We use [FineUploader](http://fineuploader.com) to carry out the actual uploads. If you're not developing an open-source application, a license must be purchased. The same goes for [JWPlayer](https://www.jwplayer.com), an HTML5 and Flash based video player we use for playing back video attachments. Neither is very costly. However, if you wish, you can easily replace these with your own._

## Setup and Usage

Lets say you want to be able to attach files to posts.

_Note: Lets assume that you already have a Rails [`Post`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/post.rb) model, and an Angular [view](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/client/controllers/posts/edit.html) for editing posts (where you will let users attach files to the post being edited), and of course a [controller](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/angular/controllers/posts_ctrl.js) powering this view._

We'll tackle the code required, by showing exactly how such a setup is already built into the starter kit.

### Configuring the `Post` Model

We would like a post to accept a single image (*only* from the creator of the post), and also to accept zero or more files (images or anything else) contributed by users at large.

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

## Extending the Functionality

We provide plenty out of the box to get you started, but of course, your app will likely outgrow the provided functionality, or will need to work with your choice of 3rd party services and libraries. For example:
* You may decide to use a different/additional backing store (Azure or Google) or CDN (CloudFlare or Akamai) instead-of/together-with AWS S3 and CloudFront (that are supported out of the box)
* You may decide to use your own uploader instead of our choice of FineUploader
* You may require additional file types to be viewed directly from the browser, using a specialized JavaScript library for this purpose

All of this is easily possible.

### Switching/Adding Backing Stores and/or CDNs

Instructions for doing so are documented in the Rails [Attachment](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/attachment.rb) model.

Of course, you may also need to write sone code to interface with your chosen backing store and/or CDN (for example, for deleting a file on the backing store, for getting an access URL from the CDN etc.).

### Using Your Own Uploader

We provide FineUploader via the [`fine-uploader`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/fine_uploader.js) directive. This directive is used in the HTML [template](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/templates/shared/directives/attachment_library.html) of the [`attachment-library`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_library_directive.js) directive, which is responsible for managing uploaded files on screen, and assembles together various parts (the attachment browser, the uploader etc.) for display.

To use your own uploader, you first need to create a directive for it. Then, you need to substitute the `fine-uploader` tag with your own directive in the template mentioned above. See the [`attachment-library`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_library_directive.js) documentation for more detailed instructions.

On the server side, FineUploader communicates with the Rails [`FineUploaderController`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/controllers/fine_uploader_controller.rb). You will likely have to create a similar controller to interact with your uploader, in the way that it requires.

Also on the server side, FineUploader requies a special template to be rendered, that you will not need when using your own uploader. This template is located in [/app/views/layouts/_fine_uploader_tmpl.html](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/views/layouts/_fine_uploader_tmpl.html), and is rendered in the Rails application layout, i.e. [/app/views/layouts/application.html.erb](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/views/layouts/application.html.erb). You can safely remove the line rendering it therein.

### Adding Browser Viewers for Additional File Types

The [`attachment-viewer`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_viewer.js) directive is responsible for viewing attachments in the browser. By itself, it does nothing. Rather, it relies on the [AttachmentViewerProvider](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/services/attachment_viewer_provider.js) to give it a concrete implementation of a view (as a string of HTML) depending on the type of file to be viewed. See the documentation therein for detailed instructions on how to provide your own viewers.

To see some examples, look in the `app.config` section within [/app/assets/javascripts/client/angular/app.js](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/angular/app.js), the Angular entry point to the app. In particular, look for instances of `AttachmentViewerProvider.addViewerFactory`. You'll see for example that we provide a video viewer using the [`jw-player`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/directives/jw_player.js) directive.
