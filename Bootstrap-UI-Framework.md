We include [Bootstrap](http://getbootstrap.com) as the UI framework of choice.

There are several other great libraries to choose from, but we had to choose one, and this is it. Bootstrap is mature, widely used and looks good. A lot of the built in components we provide are styled to match, and rely on Bootstrap being available, so switching to another framework, or removing it altogether, will be a task!

That being said, we use the SASS version of Bootstrap and not the plain CSS one, so changing the look and feel to suit your needs is easy.

_Note: Unlike other front-end assets, we include this as a [gem](https://github.com/twbs/bootstrap-sass), rather than through Bower, since in this case it affords us much easier integration and customization._

To reduce the application size, comment out the Bootstrap modules you don't require in
these two files:
* [assets/stylesheets/bootstrap-custom.scss](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/stylesheets/bootstrap-custom.scss)
* [assets/javascripts/bootstrap-custom.js](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/bootstrap-custom.js)

To understand how we break-up and organize [S]CSS files, see:
* [/app/assets/stylesheets/client/application.scss](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/stylesheets/client/application.scss)
* [/app/assets/stylesheets/admin/application.scss](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/stylesheets/admin/application.scss)