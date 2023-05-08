## Source
These get attached to the Model

And example is the `app/Source/Types/WebFile.php` file.

This will get called here `app/Models/Source.php:40`

```php 
    /**
     * @throws SourceTypeMissingException
     */
    public function run()
    {
        $statusType = $this->type->label();
        try {
            app("App\Source\Types\\".$statusType, [
                'source' => $this,
            ])->handle();
        } catch (\Exception $e) {
            logger($e);
            throw new SourceTypeMissingException();
        }
    }
```

Then it will get the file and download it.

You can put your own types in here as long as the extend the `BaseSourceType`