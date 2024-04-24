# it can render the registration page ✔️

# it can render the password reset page ✔️

# it can render the login page ✔️

# [it can render the create page](https://filamentphp.com/docs/3.x/panels/testing#routing--render) ✔️
> 💡This test will only be generated if a `Create` page is registered.

**Generated**
```php
it('can render the create page', function () {
  livewire(CreateBlog::class)
    ->assertSuccessful();
})->group('resource', 'page', 'create');
```

**Stub**
```php
it({{ DESCRIPTION }}, function () {
    livewire({{ RESOURCE_CREATE_CLASS }})
        ->assertSuccessful();
}){{ RESOLVED_GROUP_METHOD }};
```
**Variables**

| Variable| Description |
| --- | --- |
| `DESCRIPTION ` | The name of the test |
| `RESOURCE_CREATE_CLASS` | The resource class |
| `RESOLVED_GROUP_METHOD ` | The resolved group names |

# [it has create form](https://filamentphp.com/docs/3.x/forms/testing#form-existence) ✔️

# [has a disabled field on create form](https://filamentphp.com/docs/3.x/forms/testing#disabled-fields) ✔️

# [it has a field on create form](https://filamentphp.com/docs/3.x/forms/testing#fields) ✔️

# [it has a hidden field on create form](https://filamentphp.com/docs/3.x/forms/testing#hidden-fields) ✔️

# [it can render the edit page](https://filamentphp.com/docs/3.x/panels/testing#routing--render) ✔️

# [it has a field on edit form](https://filamentphp.com/docs/3.x/forms/testing#fields) ✔️

# [it has a hidden field on edit form](https://filamentphp.com/docs/3.x/forms/testing#hidden-fields) ✔️

# [it has edit form](https://filamentphp.com/docs/3.x/forms/testing#form-existence) ✔️

# it has header actions on the index page ✔️

# it cannot render header actions on the index page ✔️

# it can render header actions on the index page ✔️

# [it can list records on the index page](https://filamentphp.com/docs/3.x/tables/testing#render) ✔️

# [it can list records on the index page with pagination](https://filamentphp.com/docs/3.x/tables/testing#render) ✔️

# [it can render the index page](https://filamentphp.com/docs/3.x/tables/testing#render) ✔️

# [it cannot display trashed records by default](https://filamentphp.com/docs/3.x/tables/testing#render) ✔️

# it has the correct table description ✔️

# it has the correct table heading ✔️

# [it can delete records](https://filamentphp.com/docs/3.x/tables/testing#calling-actions) ✔️

# [it can force delete records](https://filamentphp.com/docs/3.x/tables/testing#calling-actions) ✔️

# [it can soft delete records](https://filamentphp.com/docs/3.x/tables/testing#calling-actions) ✔️

# [it has table action](https://filamentphp.com/docs/3.x/tables/testing#calling-actions) ✔️

# [it can replicate records](https://filamentphp.com/docs/3.x/tables/testing#calling-actions) ✔️

# [it can restore records](https://filamentphp.com/docs/3.x/tables/testing#calling-actions) ✔️

# [it has the correct URL for table action](https://filamentphp.com/docs/3.x/infolists/testing#url) ✔️

# [it has the correct URL and opens in a new tab for table action](https://filamentphp.com/docs/3.x/infolists/testing#url) ✔️

# it can bulk delete records ✔️

# it can bulk force delete records ✔️

# it can bulk delete records ✔️

# it has table bulk action ✔️

# it can bulk restore records ✔️

# it can bulk soft delete records ✔️

# [it cannot render column](https://filamentphp.com/docs/3.x/tables/testing#columns) ✔️

# [it has the correct descriptions above](https://filamentphp.com/docs/3.x/tables/testing#descriptions) ✔️

# [it has the correct descriptions below](https://filamentphp.com/docs/3.x/tables/testing#descriptions) ✔️

# [it has column](https://filamentphp.com/docs/3.x/tables/testing#existence) ✔️

# [it has extra attributes](https://filamentphp.com/docs/3.x/tables/testing#extra-attributes) ✔️

# [it can render column](https://filamentphp.com/docs/3.x/tables/testing#columns) ✔️

# [it can search column](https://filamentphp.com/docs/3.x/tables/testing#searching) ✔️

# [it can individually search by column](https://filamentphp.com/docs/3.x/tables/testing#searching) ✔️

# [it has the correct options](https://filamentphp.com/docs/3.x/tables/testing#select-columns) ✔️

# [it can sort column](https://filamentphp.com/docs/3.x/tables/testing#sorting) ✔️

# [it can reset table filters](https://filamentphp.com/docs/3.x/tables/testing#resetting-filters) ✔️

# [it can render the view page](https://filamentphp.com/docs/3.x/tables/testing#render) ✔️

