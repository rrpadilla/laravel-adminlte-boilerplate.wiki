We are going to add **Categories** to the project. You will be able to create, read, update and delete records if you follow the steps below:

* Model (**generate model and migration**)
  - 
```bash
php artisan make:model Models/Category --migration
```
```php
<?php

namespace App\Models;

use App\Traits\Eloquent\SearchLikeTrait;
use App\Traits\Models\FillableFields;
use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    use FillableFields, SearchLikeTrait;

    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'name', 'url',
    ];

    /**
     * @return mixed
     */
    public function getRecordTitle()
    {
        return $this->name;
    }
}
```
```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateCategoriesTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->text('url');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('categories');
    }
}
```
* Policy (**generate a policy to authorize user actions**). [See documentation](https://laravel.com/docs/5.6/authorization#creating-policies)
  - 
```bash
php artisan make:policy CategoryPolicy --model=Category
```
```php
<?php

namespace App\Policies;

use App\Models\User;
use App\Models\Category;
use Illuminate\Auth\Access\HandlesAuthorization;

class CategoryPolicy
{
    use HandlesAuthorization;

    /**
     * @param User $user
     * @param $ability
     * @return bool
     */
    public function before(User $user, $ability)
    {
        if ($user->isAdmin()) {
            return true;
        }
    }

    /**
     * Determine whether the user can manage records.
     *
     * @param  \App\Models\User $user
     * @return mixed
     */
    public function manage(User $user)
    {
        return $user->isAdmin();
    }

    /**
     * Determine whether the user can list models.
     *
     * @param  User $user
     * @return mixed
     */
    public function viewList(User $user)
    {
        return $user->isAdmin();
    }

    /**
     * Determine whether the user can view the record.
     *
     * @param  \App\Models\User  $user
     * @param  \App\Models\Category  $record
     * @return mixed
     */
    public function view(User $user, Category $record)
    {
        return $user->isAdmin();
    }

    /**
     * Determine whether the user can create records.
     *
     * @param  \App\Models\User  $user
     * @return mixed
     */
    public function create(User $user)
    {
        return $user->isAdmin();
    }

    /**
     * Determine whether the user can update the record.
     *
     * @param  \App\Models\User  $user
     * @param  \App\Models\Category  $record
     * @return mixed
     */
    public function update(User $user, Category $record)
    {
        return $user->isAdmin();
    }

    /**
     * Determine whether the user can delete the record.
     *
     * @param  \App\Models\User  $user
     * @param  \App\Models\Category  $record
     * @return mixed
     */
    public function delete(User $user, Category $record)
    {
        return $user->isAdmin();
    }
}
```
* Controller
  - 
```bash
php artisan make:controller Admin/CategoriesController
```
This boilerplate provides a **[ResourceController trait](https://github.com/rrpadilla/laravel-adminlte-boilerplate/blob/master/app/Traits/Controllers/ResourceController.php)** that will handle authorization and the typical "CRUD" routes. You just have to focus on the unique settings for every controller like:
- $resourceAlias => **resource views path.**
- $resourceRoutesAlias => **route prefix.**
- $resourceModel => **what model to use to interact with the database.**
- $resourceTitle => **title to show when listing, editing and creating.**
- resourceStoreValidationData => **function to validate values when creating the record**
- resourceUpdateValidationData($record) => **function to validate values when updating the record.**
- getSearchRecords(Request $request, $perPage = 15, $search = null) => **function to filter and list records.**

```php
<?php

namespace App\Http\Controllers\Admin;

use App\Models\Category;
use App\Models\Publication;
use App\Traits\Controllers\ResourceController;
use Illuminate\Http\Request;
use App\Http\Controllers\Controller;

class CategoriesController extends Controller
{
    use ResourceController;

    /**
     * @var string
     */
    protected $resourceAlias = 'admin.categories';

    /**
     * @var string
     */
    protected $resourceRoutesAlias = 'admin::categories';

    /**
     * Fully qualified class name
     *
     * @var string
     */
    protected $resourceModel = Category::class;

    /**
     * @var string
     */
    protected $resourceTitle = 'Categories';

     /**
     * Used to validate store.
     *
     * @return array
     */
    private function resourceStoreValidationData()
    {
        return [
            'rules' => [
                'name' => 'required|min:3|max:255'
                'url' => 'required|url'
            ],
            'messages' => [],
            'attributes' => [],
        ];
    }

    /**
     * Used to validate update.
     *
     * @param $record
     * @return array
     */
    private function resourceUpdateValidationData($record)
    {
        return $this->resourceStoreValidationData();
    }

    /**
     * @param \Illuminate\Http\Request $request
     * @param null $record
     * @return array
     */
    private function getValuesToSave(Request $request, $record = null)
    {
        $values = $request->only([
            'name', 'url',
        ]);

        return $values;
    }

    /**
     * Retrieve the list of the resource.
     *
     * @param \Illuminate\Http\Request $request
     * @param int $perPage
     * @param string|null $search
     * @return \Illuminate\Support\Collection
     */
    private function getSearchRecords(Request $request, $perPage = 15, $search = null)
    {
        $query = $this->getResourceModel()::when(! empty($search), function ($query) use ($search) {
            $query->like('name', $search);
        });

        return $query->paginate($perPage);
    }
}
```
* Routes
  - 
```php
    /**
     * // Matches The "/admin/*" URLs
     */
    Route::group(['prefix' => 'admin', 'namespace' => 'Admin', 'as' => 'admin::'], function () {
        /**
         * Admin Access
         */
        Route::group(['middleware' => 'admin'], function () {
            /**
             * Admin Index
             * // Route named "admin::index"
             */
            Route::get('/', ['as' => 'index', 'uses' => 'IndexController@index']);

            /**
             * Manage Users.
             * // Routes name "admin.users.*"
             */
            Route::resource('users', 'UsersController');

            /**
             * Manage Categories.
             * // Routes name "admin.categories.*"
             */
            Route::resource('categories', 'CategoriesController');
        });
    });
```
* Views
  - Because the powerfull **[ResourceController trait](https://github.com/rrpadilla/laravel-adminlte-boilerplate/blob/master/app/Traits/Controllers/ResourceController.php)** is reusing the [resources views](https://github.com/rrpadilla/laravel-adminlte-boilerplate/tree/master/resources/views/_resources) you only have to create the form and the table sub-views. Optionally you can create a sub-view "**_search**" when you want to filter by multiple fields. Create directory "**categories**" under "admin" directory and the following views:
   -- form.blade.php 
   -- table.blade.php
   -- _search.blade.php (optional.)