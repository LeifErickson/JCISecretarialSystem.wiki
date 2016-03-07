Welcome to the JCISecretarialSystem wiki!  

#Installation:  
1. composer install  
2. npm install  
3. Create .env file (.env.example included)  
4. php artisan key:generate  
5. php artisan migrate  
6. Set administrator info in UserTableSeeder.php  
7. php artisan db:seed  
8. run gulp or gulp watch (Install gulp (sudo npm install -g gulp) if needed)

##Fixing Errors
If you are encountering Fatal Error Call to undefined method Illuminate\Foundation\Application::bindShared(), change  
$this->app->bindShared('html', function($app)  
$this->app->bindShared('form', function($app)  
  
**To**  
  
$this->app->singleton('html', function($app)  
$this->app->singleton('form', function($app)  
