To add your own field types, you need to create at least two custom classes: a **CustomFieldType** and a **CustomFieldTypeView**.  
The _CustomFieldTypeView_ is responsible for defining how the field is rendered and presented in the user interface.

## Create `CustomFieldType` Class

The simplest way to create a custom **FieldType** looks like this:


```php
use Ffhs\FilamentPackageFfhsCustomForms\CustomFieldType\GenericType\CustomFieldType;

class MyFieldType extends CustomFieldType{

	protected static string $identifier = 'my_field_type';  
	
	protected static string $icon = 'bi-input-cursor-text';
	
	protected static array $viewModes = [  
	    'default' => MyFieldTypeView::class,  
	];
}
```

#### Parameter & Property Explanations

- **`$identifier`**  
    A unique string that identifies your field type within the system.  
    It must not clash with any existing field type identifiers. 
	They also will be saved in the database.
    
- **`$icon`**  
    Defines the icon (use the blade icons) that represents your field type in the interface.
    
- **`$viewModes`**  
    An array that maps view-mode names to their corresponding view classes.  
    The key (`'default'`) defines the mode name, while the value (`MyFieldTypeView::class`) points to the class responsible for rendering the field


##  Create `CustomFieldTypeView` Class
he simplest way to create a custom **CustomFieldTypeView** looks like this:

```php
use Ffhs\FilamentPackageFfhsCustomForms\Contracts\FieldTypeView;  
use Ffhs\FilamentPackageFfhsCustomForms\Traits\HasDefaultViewComponent;

class TextTypeView implements FieldTypeView  
{  
    use HasDefaultViewComponent;  
  
    public function getFormComponent(EmbedCustomField $customField, array $parameter = []): Component  
    {  
        return $this->makeComponent(TextInput::class, $customField, false);  

    }  
    
    public function getEntryComponent(EmbedCustomFieldAnswer $customFieldAnswer, array $parameter = []): Component  
    {  
        return $this->makeComponent(TextEntry::class, $customFieldAnswer, true);  
    }
}
```


#### Method & Parameter Explanations

- **`getFormComponent(EmbedCustomField $customField, array $parameter = [])`**  
    Returns the component used to render the field **inside a form**.
    
    - **`$customField`**: Contains all metadata and configuration for the custom field.
        
    - **`$parameter`**: Optional parameters passed to the renderer. These are explained later in the documentation.
        
    - The third argument (`false`) tells the `makeComponent` method that the component should be generated as a **Form Component**, not as an **Infolist Entry**.
        
- **`getEntryComponent(EmbedCustomFieldAnswer $customFieldAnswer, array $parameter = [])`**  
    Returns the component used to render the field **when displaying stored entries** (read-only or output mode).
    
    - **`$customFieldAnswer`**: Holds the stored answer value and additional related information.
        
    - **`$parameter`**: Optional parameters for customizing the output component.
        
    - The third argument (`true`) tells the `makeComponent` method to generate the component as an **Entry (output) Component**.
        
- **Trait: `HasDefaultViewComponent`**  
    Provides helper utilities such as `makeComponent()` that handle the creation and configuration of both form and entry components, reducing boilerplate code.

## Register the New Field in the Configuration

To make your custom field type available in the system, you must register it in the configuration file:

`config/ffhs_custom_forms.php`

Add your `MyFieldType::class` to the `default_form_configuration.selectable_field_types` array:

```php
return [
    ...

    'default_form_configuration' => [
        ...
        'selectable_field_types' => [
            ...
            MyFieldType::class,
            ...
        ],
    ],

];

```

After adding the class, **reload the configuration** (e.g., by clearing the cache):
```sh
php artisan config:clear
```

Your new field type is now available, enjoy!