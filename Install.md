Welcome to the city-quest-api wiki!

## Installation

**Basic How to**
* Insert project into empty folder/ git clone https://github.com/HishamM1/city-quest-api.git
* Create an empty database
* Copy the .env.example to .env
* Configure your database config in either config/database.php or in your .env file
* Run the following commands
```
  composer install
  php artisan migrate --seed
  php artisan key:generate
  php artisan serve
```

Now you can start using the API!