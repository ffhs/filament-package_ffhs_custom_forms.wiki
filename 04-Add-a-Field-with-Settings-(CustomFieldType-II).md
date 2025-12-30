In the various fields, you can configure different settings in the form editor. These settings can be defined within the field type using **TypeOptions**.

Additionally, multiple options can be grouped together into a **TypeOption Group** for better organization and easier use.


## Use DefaultOptionGroups
You can define additional configurable options for your custom field by overriding the `extraTypeOptions()` method and using **default option groups**:

```php
use Ffhs\FilamentPackageFfhsCustomForms\CustomFieldType\GenericType\CustomFieldType;

class MyFieldType extends CustomFieldType{

	...
	public function extraTypeOptions(): array  
	{  
	    return [
			LayoutOptionGroup::make(),  
			ValidationTypeOptionGroup::make()    
		];
	}
}
```
### Default Option Groups

- **LayoutOptionGroup**  
    Provides layout-related settings such as:
    
    - `column_span` – set how many columns the field spans in the form.
        
    - `helper_text` – additional text displayed below the field.
        
    - `hidden_label` – toggle the visibility of the label.
        
    - `in_line_label` – display the label inline with the field.
        
    - `new_line` – force the field to start on a new line.
        
- **ValidationTypeOptionGroup**  
    Provides validation-related settings such as:
    
    - `'validation_attribute'` - Change the name in the Validation like the filament
        
    - `'validation_messages'` → Change the validation messages
        
    - `'required'` → the field is required
        

These option groups allow you to quickly add commonly used configurations without manually defining each option. 



> **Note:**  
> When using `$this->makeComponent(...)` in a view that inherits from the `HasDefaultViewComponent` trait, any layout or validation options defined via **TypeOptions** are automatically applied to the component.  
> 
> However, not all options have automatic handling functions. In such cases, you can still access the option values manually in the view. See the example below.


## Create a Custom TypeOption
You can create your own **TypeOption** by extending the `TypeOption` base class. Here’s an example:

```php
use Ffhs\FilamentPackageFfhsCustomForms\TypeOption\TypeOption;

class MyTypeOption extends TypeOption
{
    // Default value for this option
    protected mixed $default = false;

    /**
     * Define the component used in the editor for this option
     */
    public function getComponent(string $name): Component
    {
        return Toggle::make($name)
            ->columnSpanFull()
            ->live();
    }

    /**
     * Modify the component based on the option value.
     * This method is called automatically when rendering the field.
     */
    protected function modifyComponent(Component $component, mixed $value): Component
    {
        ...
        return $component;
    }

    // OR define separate modifications for form and entry components:

    public function modifyFormComponent(Component $component, mixed $value): Component
    {
        return $component;
    }

    public function modifyInfolistComponent(Component $component, mixed $value): Component
    {
        return $component;
    }

    // Or, if no modifications are needed, use the trait:
    // use HasOptionNoComponentModification;
}
```


### Explanation

- **`$default`**  
    Sets the default value for the option.
    
- **`getComponent()`**  
    Defines the form component displayed in the form editor for this option. In this example, a toggle switch is used.
    
- **`modifyComponent()`**  
    Allows modifying the actual field component based on the option value. Called automatically for both form and entry components unless you override the separate methods below.
    
- **`modifyFormComponent()` / `modifyInfolistComponent()`**  
    Use these methods to handle modifications separately for form (input) and entry (display) components.
    
- **Trait `HasOptionNoComponentModification`**  
    Use this if your TypeOption doesn’t need to modify the field component at all.




## Add / Remove / Modify TypeOptions

### 1. Add Directly
Add a new TypeOption directly to a group:
```php
public function extraTypeOptions(): array
{
    return [
        TypeOptionGroup::make('My Group Name', [
            'myOption' => MyTypeOption::make(),
        ]),
    ];
}
```

### 2. Add with a New Group
Create a completely new group with your TypeOption:
```php
public function extraTypeOptions(): array
{
    return [
        TypeOptionGroup::make('My Group Name', [
            'myOption' => MyTypeOption::make(),
        ]),
    ];
}

```

### 3. Add to an Existing Group
Add a TypeOption to a pre-defined group (like `ValidationTypeOptionGroup`):

```php
public function extraTypeOptions(): array
{
    return [
        LayoutOptionGroup::make(),
        ValidationTypeOptionGroup::make()
            ->addTypeOptions([
                'myOption' => MyTypeOption::make(),
            ]),
    ];
}

```

### 4. Merge into an Existing Group
Merge multiple TypeOptions into an existing group:
```php
public function extraTypeOptions(): array
{
    return [
        LayoutOptionGroup::make(),
        ValidationTypeOptionGroup::make()
            ->mergeTypeOptions([
                'myOption'  => MyTypeOption::make(),
                'myOption2' => MyTypeOption::make(),
            ]),
    ];
}
```

### 5. Remove from an Existing Group
Remove a specific TypeOption from a group:
```php
public function extraTypeOptions(): array
{
    return [
        LayoutOptionGroup::make()
            ->removeTypeOption('column_span'),
    ];
}

```

### 6. Modify an Option
Modify the default value or the option’s editor component:
```php
'myOption' => MyTypeOption::make()
    ->modifyDefault(fn($default) => false)
    ->modifyOptionComponent(fn(Field $component) => $component->columnSpan(1)),

```


### Notes:
- **`addTypeOptions()`**: Adds new TypeOptions to an existing group without affecting other options.
    
- **`mergeTypeOptions()`**: Adds or replaces TypeOptions in the group.
    
- **`removeTypeOption()`**: Removes an option from the group by its key.
    
- **`modifyDefault()`**: Changes the default value for a TypeOption.
    
- **`modifyOptionComponent()`**: Allows modifying the component used in the form editor for this option.


## FastTypeOption when creating a class is not worth it.
If you need a **TypeOption** but creating a full class feels unnecessary, you can use a **FastTypeOption.**
The `FastTypeOption` works like a Filament component and allows you to define the option inline:

```php
'myOption' => FastTypeOption::makeFast('default Value', fn($name) => TextInput::make($name))
```

### Explanation

- **`makeFast()`**  
    Creates a FastTypeOption quickly without defining a separate class.
    
- **First argument (`'default Value'`)**  
    The default value for the option.
    
- **Second argument (`fn($name) => TextInput::make($name)`)**  
    A callback that returns the form component used to edit this option in the form editor.


## Use Type Option the the View

### Getting a Fast TypeOption or an option with no modification
```php
public function getFormComponent(EmbedCustomField $customField, array $parameter = []): Component  
{  
    $myOption = $this->getOptionParameter($customField, 'myOption', true);  
    ...
}
```
- `getOptionParameter()` is used to **fetch a specific option** for this field. The last parameter declare if the field can be null, if it cant be null it get the default value
    
- “Fast TypeOption” means it retrieves the value **directly** without applying any automatic transformations or modifications.
    
- You can safely access values like `'myOption'`, `'max_length'`, etc., without worrying about side effects.
### Disabling automatic Option Modifications for specific options
you cann add an array in the makeComponent function with strings, thise options wont be automatic applyed

```php
public function getFormComponent(EmbedCustomField $customField, array $parameter = []): Component  
{  
    $minAmount = $this->getOptionParameter($customField, 'min_amount');  

    return $this->makeComponent(Repeater::class, $customField, false, ['min_amount'])  
        ->minItems($minAmount);
}

```
- The **fourth parameter** (array of strings) lists the option keys that should **not** be automatically modified.
    
    This means: _Do not automatically apply any transformations to `min_amount`_.