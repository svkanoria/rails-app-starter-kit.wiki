Most applications need some way of:

1. Storing and viewing files uploaded by users
1. Associating these uploaded files with models (i.e. attaching them to models). For example, attaching an image or document to a post, setting a user profile picture etc.

We provide a full featured, flexible solution right out of the box!

## Features We Provide

* [`ActsAsAttachmentOwner`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/models/concerns/acts_as_attachment_owner.rb) Server-side DSL for declaratively configuring models to accept attachments
* [`attachment-library`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_library_directive.js) Angular directive for managing uploaded files on screen. This itself is made up of the following directives:
  * [`attachment-browser`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_browser.js) For browsing, editing and deleting uploaded files
  * [`fine-uploader`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/fine_uploader.js) For uploading files to a backing store (such as Amazon AWS S3)
  * [`url-referrer`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/url_referrer.js) For adding files to the library by directly supplying a URL
* [`attachment-drop`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_drop.js) Directive for dropping dragged files from the attachment browser, to attach to a model; or deleting to detach from a model
* [`attachment-viewer`](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/shared/angular/modules/attachment_library/directives/attachment_viewer.js) Directive for viewing individual attachments. Depending on the type of attachment (video, image, document) an appropriate player or viewer is used.

_Note: We use [FineUploader](http://fineuploader.com) to carry out the actual uploads. If you're not developing an open-source application, a license must be purchased. The same goes for [JWPlayer](https://www.jwplayer.com), an HTML5 and Flash based video player we use for playing back video attachments. Neither is very costly. However, if you wish, you can easily replace these with your own._