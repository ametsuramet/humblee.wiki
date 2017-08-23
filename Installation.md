# Server Requirements
* PHP >= 5.6.4
* OpenSSL PHP Extension
* PDO PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension

# Installing Humblee
run command in your terminal:
```bash
composer create-project --prefer-dist ametsuramet/humblee:dev-master project_name
```
enter your project directory:
```bash
cd project_name
```
## Local Development Server
If you have PHP installed locally and you would like to use PHP's built-in development server to serve your application. This command will start a development server at ```http://localhost:8000```:
```bash
php -S localhost:8000 -t public
```

## Web Server Configuration


### Pretty URLs
#### Apache

**Humblee** includes a ```public/.htaccess``` file that is used to provide URLs without the index.php front controller in the path. Before serving with Apache, be sure to enable the mod_rewrite module so the ```.htaccess``` file will be honored by the server.

If the ```.htaccess``` file that ships with **Humblee** does not work with your Apache installation, try this alternative:
```bash
Options +FollowSymLinks
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
```
#### Nginx

If you are using Nginx, the following directive in your site configuration will direct all requests to the  index.php front controller:
```bash
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```