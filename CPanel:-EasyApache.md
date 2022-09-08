## EasyApache

#### Using EA4?
```
stat /etc/cpanel/ea4/is_ea4
```
#### EA4
_Install All Regular PHP modules_

```
yum -y install ea-php{5{4,5,6},7{0,1,2,3}} ea-php{5{4,5,6},7{0,1,2,3}}-php-{bcmath,bz2,calendar,cli,common,curl,devel,exif,fpm,ftp,gd,gettext,iconv,mbstring,mcrypt,mysqlnd,opcache,pdo,posix,soap,sockets,xml,xmlrpc,zip} ea-php{5{4,5,6},7{0,1,2,3}}-runtime ea-profiles-cpanel
```