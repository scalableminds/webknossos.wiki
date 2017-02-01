This will disable basic access authentication on a dev server. Keep in mind that this is only valid for one deploy. Once another commit gets pushed all config files will be overwritten.

## Change nginx config
Remove the following lines in nginx config `/etc/nginx/sites-enabled/oxalis-{branch}.vhost`.
```
    auth_basic            "Restricted";
    auth_basic_user_file  /etc/nginx/auth/oxalis.passwd;
```

## Reload nginx config
```
sudo /etc/init.d/nginx reload
```