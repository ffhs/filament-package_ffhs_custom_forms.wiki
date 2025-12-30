In some scenarios, you may not need the default form type, or you may require several different ones.  
In this section, we’ll take a look at how to create and customize a new form type.

## Create a new `CustomFormConfiguration`

- Create a new class that extends from `CustomFormConfiguration`.  
- Add an `identifier` and a `displayName`.  
	- The **identifier** should not be changed afterward, as it will be stored in the database.  
	- The **displayName** will be shown to the user in the selection dropdown within the panel.
```php
class MyFormConfiguration extends CustomFormConfiguration  
{  
    protected static string $identifier = 'my_form';  
    protected static string $displayname = 'My Form';  
}
```

- Add your custom `FormConfiguration` class to the `form_configurations` section in `config/ffhs_custom_forms.php`:
```php
return [  
    'form_configurations' => [  
        DefaultFormConnfiguration::class => [],  
        MyFormConfiguration::class => [],  
    ],
    ...
];
```

- If you don’t want to use the default `FormConfiguration`, you can simply remove that line.



## `CustomFormConfiguration`  Class Settings

### Overwrite field view modes
With the `overwriteViewModes` function, you can define **custom view modes** for specific field types within this form configuration.  
For example, if you have two view modes `default` and `frontend` and you want your `TextField` to use a different input component for each, you can add the following configuration:
```php
public static function overwriteViewModes(): array
{
    return [
        TextType::class => [
            'default' => MyDefaultTextTypeView::class,
            'frontend' => MyTextTypeView::class,
        ],
    ];
}
```
-  This way, the `TextType` field will use `MyDefaultTextTypeView` in the `default` view mode and `MyTextTypeView` in the `frontend` mode.


### Overwrite the Default View Modes
By default, the `default` view mode is used for all form states.  
However, if you want to use a different view mode when **viewing**, **editing**, or **creating** a form entry, you can override the default behavior using the following functions:
```php
public function displayViewMode(): string // Used when viewing a form
public function displayEditMode(): string // Used when editing a form
public function displayCreateMode(): string // Used when creating a new form
public function defaultViewMode(): string // Global default for all modes
```