GoCareer website - static build
Upload EVERYTHING in this folder to your host main folder.
If /features without trailing slash 404s on Apache, add to .htaccess:
RewriteRule ^([a-z-]+)/?$ /$1/index.html [L]
