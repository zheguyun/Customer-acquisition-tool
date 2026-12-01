# 系统简介
这款工具主要面向工厂业主打造，由居间人、投资方等光伏从业者部署在自有官网、宣传页面等渠道，作为轻量化引流入口。业主访问页面后，可自助完成光伏方案快速设计、屋面装机容量预估、收益概算、方案预览，直观看到自家厂房装光伏后的节电、降本效果。

# 功能展示
![展示1](docs/images/0.webp)
![展示1](docs/images/1.webp)
![展示1](docs/images/3.webp)





# 部署说明

环境：Nginx / PHP 7.4（php7.4-fpm）/ MySQL 8.0 / Redis 6 / ThinkPHP 6。

## 1. 目录

```text
/www/wwwroot/
├── a.com/dist/        # Vue 打包产物
└── api/public/        # TP6 入口目录
```

后端站点根目录必须指到 `public`。

## 2. 前端站点 a.com

```nginx
server {
    listen 80;
    server_name a.com;
    root /www/wwwroot/a.com/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;   # SPA 路由回退
    }

    location /api/ {
        proxy_pass http://api.com/;         # 末尾斜杠 = 剥掉 /api 前缀
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
}
```

## 3. 后端站点 api.com（伪静态）

```nginx
server {
    listen 80;
    server_name api.com;
    root /www/wwwroot/api/public;
    index index.php;

    # TP6 伪静态
    location / {
        if (!-e $request_filename) {
            rewrite ^(.*)$ /index.php?s=$1 last;
        }
    }

    location ~ \.php$ {
        fastcgi_pass   unix:/run/php/php7.4-fpm.sock;
        fastcgi_index  index.php;
        include        fastcgi_params;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_read_timeout 120s;
    }

    location ~ /\.(env|git|sql|log) { deny all; }
}
```

> 用宝塔的话：a.com 站点「反向代理」指向 `http://api.com` 并勾选“发送域名 Host”，再在「配置文件」里确认 `proxy_pass` 末尾斜杠；api.com 站点「伪静态」直接粘上面的 rewrite 块。

`nginx -t && nginx -s reload`。

## 4. 导入 SQL

```bash
# 建库建号
mysql -uroot -p -e "CREATE DATABASE app_prod DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'app_user'@'127.0.0.1' IDENTIFIED BY '密码';
GRANT ALL PRIVILEGES ON app_prod.* TO 'app_user'@'127.0.0.1'; FLUSH PRIVILEGES;"

# 清 DEFINER（否则报 ERROR 1449）
sed -i 's/DEFINER=`[^`]*`@`[^`]*`//g' dump.sql

# 导入
mysql -uapp_user -p --default-character-set=utf8mb4 app_prod < app_prod.sql

# 校验
mysql -uapp_user -p -e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='app_prod';" app_prod
```

大文件先 `SET GLOBAL max_allowed_packet=256M;`，否则报 2006。MySQL 8 遇到 `utf8mb4_0900_ai_ci` 冲突时整体替换为 `utf8mb4_general_ci`。

## 5. TP6 `.env`

```ini
APP_DEBUG = false

[APP]
DEFAULT_TIMEZONE = Asia/Shanghai

[DATABASE]
TYPE     = mysql
HOSTNAME = 127.0.0.1
DATABASE = app_prod
USERNAME = app_user
PASSWORD = 密码
HOSTPORT = 3306
CHARSET  = utf8mb4
DEBUG    = false

[CACHE]
TYPE     = redis
HOST     = 127.0.0.1
PORT     = 6379
PASSWORD =
SELECT   = 0

[SESSION]
TYPE     = redis
```

`config/cache.php` 里 `type` 需取 `env('cache.type', 'file')`，否则 .env 的 `[CACHE]` 不生效；同理 `config/session.php`。Redis 扩展没装直接 `apt install php7.4-redis`（或宝塔装扩展），装完 `systemctl reload php7.4-fpm`。

## 6. 收尾

```bash
composer install
chown -R www:www /www/wwwroot/api
chmod -R 755 /www/wwwroot/api
chmod -R 775 /www/wwwroot/api/runtime

cd /www/wwwroot/api && php think clear
```

## 7. 地图配置

登录后台后填写地图参数。

账号：admin ，密码：123456

![地图配置](docs/images/地图配置.png)


# 联系我们
![客服](docs/images/kefu.png)