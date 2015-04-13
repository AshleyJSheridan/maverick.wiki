#<a name="installing"></a>Installing

Installation of MaVeriCk is simple, and requires nothing more than to clone the repository and point your virtual host configuration to the <code>httpdocs</code> directory:

```Apache
#Listen 80
#NameVirtualHost *:80

<VirtualHost *:80>
    DocumentRoot /var/www/html/maverick/httpdocs
    ServerName maverick.local

    <Directory "/var/www/html/maverick/httpdocs">
        AllowOverride All
        Order allow,deny
        Allow from all
    </Directory>
</VirtualHost>
```

The <code>maverick</code> directory is kept out of the web root for security reasons, as this prevents certain attacks from viewing your configuration settings, for example.