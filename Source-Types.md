You can see the types in `app/Source/SourceTypeEnum.php`

Any thing in the `app/Source/Types` folder can then be used as a type.

There is a `meta_data` field that it is encrypted. Depending on the type will be expected fields.



## Types

### WebFile

This is ready to use, point it to a url with a web file and it will download it.

You can see in `database/factories/SourceFactory.php:40`

```php
[
    'type' => SourceTypeEnum::WebFile,
    'meta_data' => [
      'url' => 'https://wikipedia.com/foo.pdf',
      'username' => 'foo',
      'password' => 'bar',
      'auth' => 'basic',
  ],
];
```

### Web [COMING SOON]
Simple example of getting a web page for later trasformation

### S3Dir [COMING SOON]
Simple example of getting a web page for later trasformation

## TODO

  * Get Basic Auth Setup
  * Get Bearer Auth Setup