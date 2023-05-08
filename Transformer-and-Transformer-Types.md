These are classes that can step through in order a bunch of transformations to the Document model.

The runner, like Source is in the Model `run` this knows how to run the request.


## Transformer Model

The model will reference the classes, like Source, through the `app/Transformers/TransformerTypeEnum.php` Enum

### Type Field 

This will get the relate class from `app/Tranformers/Types` that the app/Transformers/TransformerTypeEnum.php points to

### Order
This will reference the order it happens in it's relationship to the Project model.

For example Project 1 might have 2 Transformers
  * PdfTransformer to get all the content out of the PDF into DocumentChunks
  * EmbedTransformer to the embed all the chunk data

### Prompt Token Field

This will be compatible with with [https://github.com/alnutile/larachain-prompt-templates](https://github.com/alnutile/larachain-prompt-templates)

This will be used in Tranformers that communicate with LLMs like OpenAI see the Type above called "CompletionTranformer"


## Types
In the existing example see 

### PdfTransformer 

`app/Transformers/Types/PdfTransformer.php` which will break the PDF in to DocumentChunks based on pages

### Embed Transformer 

`app/Transformers/Types/EmbedTransformer.php`

This will turn the chunks into embeddings
  
### CompletionTranformer 

Coming soon, loosly based on `app/Transformers/HtmlToTextTransformer.php`


## TODO
  * `app/Models/Transformer.php:39` Get this into the queue system
