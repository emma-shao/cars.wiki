### 安装资源库
` yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm `
` yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm `
` yum install yum-utils `


### 如果想安装7.0
` yum-config-manager --enable remi-php70   [Install PHP 7.0]`

### 如果想安装7.1
`yum-config-manager --enable remi-php71   [Install PHP 7.1]`

### 如果想安装7.2
`yum-config-manager --enable remi-php72   [Install PHP 7.2]`

### 安装php
`yum install php php-mcrypt php-cli php-gd php-curl php-mysql php-ldap php-zip php-fileinfo php-fpm`

### 开启php-fpm
`sudo systemctl start php-fpm`