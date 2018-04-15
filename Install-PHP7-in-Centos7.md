### Download and Install latest Repository for Epel 

> yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

### Download and Install latest Repository for Repi
> yum install https://rpms.remirepo.net/enterprise/remi-release-7.rpm

### Install yum-util to enable/disable repository
> yum install yum-utils

### To Enable php7.2 Type bellow
> yum-config-manager --enable remi-php72

### Check if repository has been enabled
>  yum repolist enabled | grep remi-php72

### Install basic  php
> yum install php  php-pecl-mcrypt  php-cli php-gd php-curl php-mysqlnd  php-zip php-fileinfo
