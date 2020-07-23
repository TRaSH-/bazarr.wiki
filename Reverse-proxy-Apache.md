

## Using Apache 2.3.12 or greater and /bazarr/ base url:

*Apache 2.3.12 or greater is required to support `AllowEncodedSlashes NoDecode` which is required for Sonarr/Radarr config testing.*

```php
<IfModule mod_ssl.c>
<VirtualHost *:443>
        ServerAdmin webmaster@localhost
        ServerName localhost
        AllowEncodedSlashes NoDecode

        <Proxy *>
                Order deny,allow
                Allow from all
                Satisfy Any
        </Proxy>

    ProxyPass "/bazarr/ "http://127.0.0.1:6767/bazarr/"
    ProxyPassReverse "/bazarr/" "http://127.0.0.1:6767/bazarr/"

</VirtualHost>
```

