Esses aqui são os passos para instalar Bagisto:

1. PHP & extra modules Instalation (30 min)

Extra modules: `sudo apt install openssl php-common php-curl php-json php-mbstring php-mysql php-xml php-zip php7.1-intl php7.1-gd`

2. Composer create-project bagisto/bagisto (1 min)
2.1 Grant read/write permissions over storage folder
3. Create database bagisto: CREATE DATABASE bagisto CHARACTER SET utf8 COLLATE utf8_unicode_ci; (10 min)
4. Configure database connection on .env file (1 min)
5. Set APP_URL (:8000) (1 min)
6. php artisan migrate (10 min)
7. php artisan db:seed (1 min)
8. php artisan vendor:publish -> 0 (1 min)
9. php artisan storage:link (1 min)
10. composer dump-autoload (1 min)