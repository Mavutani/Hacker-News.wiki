How to Install Hackers News Clone
Clone or download the repository to a new web directory.

Run "composer install" in web directory

create a NEW Hackers database.

Copy .env.example to .env

edit .env and change:

DB_HOST=

DB_DATABASE=

DB_USERNAME=

DB_PASSWORD=

to your **NEW** database settings.

save .env file.
Run "php artisan key:generate"
This copies the app key into the .env file, attached to the APP_KEY= line.
Set permissions for your site.