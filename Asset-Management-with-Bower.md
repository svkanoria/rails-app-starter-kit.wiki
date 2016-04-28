Normally, Rails does asset management from within the (/app|lib|vendor)/assets folders. However, because we are supporting very 'front-end heavy' applications, we use [Bower](http://bower.io), a very widely used tool for this purpose, via the [bower-rails](https://github.com/rharriso/bower-rails) gem.

To add/remove front-end libraries, add-to/remove-from the [/bower.json](https://github.com/svkanoria/rails-app-starter-kit/blob/master/bower.json) file the required library or libraries. Then run:

    $ rake bower:install

Also remember to reference/de-reference the relevant files in '/app/assets/javascripts/([client](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/client/application.js)|[admin](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/javascripts/admin/application.js))/application.js', and/or '/app/assets/stylesheets/([client](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/stylesheets/client/application.scss)|[admin](https://github.com/svkanoria/rails-app-starter-kit/blob/master/app/assets/stylesheets/admin/application.scss))/application.css'.