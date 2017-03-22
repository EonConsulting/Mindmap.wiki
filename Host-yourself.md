All you need is a web server for static files. Copy all files from /bin into your web directory and launch the app with index.html. Make sure your web server serves .appcache files with the mime type `text/cache-manifest` for the application to be accessible offline.

In Apache add the following line to your .htaccess:

`AddType text/cache-manifest .appcache`

In nginx add this to conf/mime.types:

`text/cache-manifest appcache;` 