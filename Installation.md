### Learn how to install
***

Voyager is super easy to install. After creating your new Laravel application you can include the Voyager package with the following command:

```
$ composer require tcg/voyager
```

Next make sure to create a new database and add your database credentials to your .env file, you will also want to add your application URL in the APP_URL variable:

```
APP_URL=http://localhost
DB_HOST=localhost
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
```
If you are installing with Laravel 5.4 you will need to add the Service Provider manually. Otherwise, if you are on 5.5 this happens automatically thanks to package auto-discovery.

Finally, we can install Voyager. You can choose to install Voyager with dummy data or without the dummy data. The dummy data will include 1 admin account (if no users already exist), 1 demo page, 4 demo posts, 2 categories and 7 settings.

To install Voyager without dummy data simply run

```
php artisan voyager:install
```
If you prefer installing it with the dummy data run

```
php artisan voyager:install --with-dummy
```
And we're all good to go!

Start up a local development server with php artisan serve And, visit http://localhost:8000/admin.

If you installed with the dummy data, a user has been created for you with the following login credentials:
```
email: admin@admin.com
password: password
```
If you did not go with the dummy user, you may wish to assign admin priveleges to an existing user.
This can easily be done by running this command:

```
php artisan voyager:admin your@email.com
```
If you wish to create a new admin user you can pass the --create flag, like so:

```
php artisan voyager:admin your@email.com --create
```
And you will be prompted for the users name and password.