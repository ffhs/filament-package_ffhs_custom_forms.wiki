
This plugin allows you to create and fill out forms directly within your **Filament panel**.  
Forms can be made interactive using rules, and larger components can easily be added through **templates**.  
If you need to access specific information from the forms, you can retrieve it via the **general fields**.

You can define multiple **form types**, each with its own set of conditions.  
If you need more fields, you can simply add new ones.  
Additionally, you can configure different **field layouts** for different views.


## Installation
  
- Install the package via composer:  
  
```bash  
composer require ffhs/filament-package_ffhs_custom_forms^2.0
```  
  
- Publish and run the migrations:  
  
```bash  
php artisan vendor:publish --tag="filament-package_ffhs_custom_forms-migrations"  
php artisan migrate  
```  
  
- Publish the config file with:  
  
```bash  
php artisan vendor:publish --tag="filament-package_ffhs_custom_forms-config"  
```  
 
- Optionally, you can publish the views using  
  
```bash  
php artisan vendor:publish --tag="filament-package_ffhs_custom_forms-views"  
```


## Simple Usage

- **Register the Plugin** Add the plugin to your panel provider:  
  
```php  
// App/Providers/Filament/xxPanelProvider   
  
->plugins([CustomFormPlugin::make()])  
```

Now you can try the Plugin in the Panel with the DefaultFormConfiguration.