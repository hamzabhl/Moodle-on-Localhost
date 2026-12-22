# Moodle 5.3.1+ on XAMPP (Localhost & MariaDB)

Companion setup guide and router configuration for the **@break-and-fix** tutorial on installing **Moodle 5.3.1+** locally on Windows using **XAMPP**, **MariaDB (HeidiSQL)**, and **Apache**.

## Which Method Should You Use?

- **Method 1 (`http://localhost`) — Recommended for most users:** Best if you only run Moodle locally and want the simplest `DocumentRoot` update.
- **Method 2 (`http://moodle.local`) — For developers:** Best if you already use `localhost` for other projects and want to keep Moodle isolated on its own local domain.

## Step 1: Prepare `htdocs`

1. Navigate to `C:\xampp\htdocs`.
2. Delete all existing files and folders inside `C:\xampp\htdocs`.
3. Extract `moodle-latest-5.3.1.zip` directly into `C:\xampp\htdocs`.

## Step 2: Configure Apache

### Method 1: Direct `DocumentRoot` (`http://localhost`)

Edit `C:\xampp\apache\conf\httpd.conf` and update the root directives to point to Moodle's public folder:

```apache
DocumentRoot "C:/xampp/htdocs/moodle/public"
<Directory "C:/xampp/htdocs/moodle/public">
```

### Method 2: Virtual Hosts (`http://moodle.local`)

1. Open `C:\xampp\apache\conf\httpd.conf` and uncomment:

```apache
Include conf/extra/httpd-vhosts.conf
```

2. Open `C:\xampp\apache\conf\extra\httpd-vhosts.conf` and add:

```apache
<VirtualHost *:80>
    DocumentRoot "C:/xampp/htdocs"
    ServerName localhost
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot "C:/xampp/htdocs/moodle/public"
    ServerName moodle.local
    <Directory "C:/xampp/htdocs/moodle/public">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

3. Run **Notepad as Administrator**, open `C:\Windows\System32\drivers\etc\hosts`, and add:

```text
127.0.0.1       moodle.local
```

## Step 3: Create the Database (MariaDB via HeidiSQL)

When creating the `moodle_db` database instance on MariaDB in HeidiSQL, choose the appropriate character set and collation (such as `utf8mb4` and `utf8mb4_unicode_ci`) to avoid Unicode issues.

## Step 4: Configure the Moodle Router & `.htaccess`

1. Open `C:\xampp\htdocs\moodle` in **Visual Studio Code**.
2. Open `config.php` in the root of the `moodle` folder and add:

```php
$CFG->routerconfigured = true;
```

3. Open `C:\xampp\htdocs\moodle\public` and create a file named `.htaccess` (make sure Windows does not save it as `.htaccess.txt`).
4. Paste the following router script into `.htaccess`:

```apache
RewriteEngine On

# If we have a request which:
# - is not a file;
# - but is a directory;
# - and the directory contains an index.php;
# then redirect to the index.php in that directory.
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} -d
RewriteCond %{REQUEST_FILENAME}/index.php -f
RewriteRule ^(.*)$ $1/index.php [L]

# Rewrite / to /index.php
RewriteRule ^$ ./index.php [L]

# Anything else should be redirected to the Moodle Router.
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ r.php [L,QSA]
```

## Step 5: Restart Apache & Access Moodle

Restart **Apache** in the XAMPP Control Panel, then open:

- **Method 1:** `http://localhost`
- **Method 2:** `http://moodle.local`

## Links

- Moodle Downloads: https://download.moodle.org/
- XAMPP Downloads: https://www.apachefriends.org/
- YouTube Channel: https://youtube.com/@break-and-fix