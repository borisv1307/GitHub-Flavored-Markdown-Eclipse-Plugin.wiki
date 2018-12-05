# Deploying an Update Site

Once the update site project has been built, we need to deploy it.

Requirements: Linux server, nginx (apache config welcome to be contributed), ssl cert (if needed)

- Login to the linux server
- Switch to root using `su -` or `sudo -i`
- Add new user `gfm`, put it in the webserver's group, and create the update site location
```
# adduser gfm
# usermod -aG www-data gfm
# mkdir -p /home/gfm/gfm-update
# chown -R gfm:www-data /home/gfm/gfm-update
```
- Switch to user home
```
# su - gfm
```
- Unpack the update site created by eclipse and change permissions
```
$ unzip GFM* -d gfm-update
$ chmod -R 765 gfm-update
```
- (SSL) Add a new nginx config as root. Change location of conf appropriately
```
# cat << EOF > /etc/nginx/conf/gfm-update-site.conf
server {
        listen 80;
        server_tokens        off;
        server_name subdomain.domain.com;
        return 301 https://$host$request_uri\;
}                                             

server {
        listen 443 ssl http2;
        server_tokens        off; 

        server_name subdomain.domain.com;

        root /home/gfm/gfm-update;        
        index index.html;  

        # SSL config needs to be changed appropriately
        include snippets/ssl.......conf;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;        
        ssl_prefer_server_ciphers on;       
        ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
        ssl_dhparam /etc/ssl/certs/dhparam.pem;                       

        access_log /var/log/nginx/gfm.success.log;
        error_log /var/log/nginx/gfm.error.log;   
}
EOF
```
- (NON-SSL) Add a new nginx config as root. Change location of conf appropriately
```
# cat << EOF > /etc/nginx/conf/gfm-update-site.conf
server {
        listen 80;
        server_tokens        off;
        server_name subdomain.domain.com;

        root /home/gfm/gfm-update;        
        index index.html;  

        access_log /var/log/nginx/gfm.success.log;
        error_log /var/log/nginx/gfm.error.log;   
}
EOF
```
- Fix any issues nginx tells you about
```
# nginx -t
```
- Restart nginx
```
# systemctl restart nginx
```

Point eclipse to the domain that you just configured.