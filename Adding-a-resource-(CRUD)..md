We are going to add **Categories** to the project. You will be able to create, read, update and delete records if you follow the steps below:

* Model (**generate model and migration**)
  - php artisan make:model Category --migration
* Policy (**generate a policy to authorize user actions**). [See documentation](https://laravel.com/docs/5.6/authorization#creating-policies)
  - php artisan make:policy CategoryPolicy --model=Category
* Controller
  - php artisan make:controller Admin/CategoryController
* Routes
  - asd
* Views
  - asd