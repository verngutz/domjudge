# Increase Upload Limits for Large Tests
/opt/domjudge/domserver/etc/domjudge-fpm.conf
```
php_admin_value[memory_limit] = 1G
php_admin_value[upload_max_filesize] = 1G
php_admin_value[post_max_size] = 1G
```

# Install Newer Compilers
https://github.com/DOMjudge/domjudge-packaging/issues/38
