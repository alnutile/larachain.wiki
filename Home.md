## Intro to LaraChain


You can see an intro video [here](https://youtu.be/cz7d6d3pk4o)
This project was inspired by [https://docs.langchain.com/docs/](https://docs.langchain.com/docs/). As a long time PHP/Laravel developer I was a bit worried after thinking about the place of PHP and Laravel in this new age of ai + LLM + Python. 

After reading much of the docs for LangChain I realized Laravel as a framework already has a great foundation to make this type of system for PHP developers. 

Looking at their opening statement:

>  LangChain is a framework for developing applications powered by language models. We believe that the most powerful and differentiated applications will not only call out to a language model via an api, but will also:
>
>    * Be data-aware: connect a language model to other sources of data
>    * Be agentic: Allow a language model to interact with its environment
>
>  As such, the LangChain framework is designed with the objective in mind to enable those types of applications.

I would like LaraChain to be a framework for grow into this as well. By creating a pluggable foundation for taking in data from different Sources, passing them through different Transformers and then easily creating Outbound resources we can allow companies of any size to get the most of out their data and from the LLM / ai breakthrough.

As Laravel did with Storage, Cache, etc it really should not matter what LLM service you want to use it should just be a setting at the Project level for you to change anytime.


## Terminology

### Model 

For the most part this will refer to Eloquent models.

### Team

Using Laravel JetStream at the foundation LaraChain can allow applications builders to segment users if needed, or turn it off if not. It also means there are numerous features in place to quickly build out an interface.

### Project

This is a Model that will be the top level to all data imported. For example you can have a Project named “Historical Collection” then using Sources you can import all the data and make it searchable under that project. When your user is on a different Project searching they will not see that data.

### Source

This will be what gets attached to a Project. A Project can have one or more Sources. A Source is a pluggable pattern. For example, and with all of the top level features, LaraChain will come with some and then install them as needed with composer. Or you can add your own custom ones. I will go into each on in it’s own section but here is one example:

> Source and other models have a meta_data field to store unstructured data for settings and what not that the SourceType will know what to do with. This will be encrypted at rest.

#### Source: Web PDF

This Source when used will download a PDF file from the web. It will have some settings in the Create process like URL or Auth info. Some Sources might not have a setup step just add and go. You will see that more in Transformers area. 

A Source belongs to a Project.


### Document

This is what a Source saves the data to a Document. This will reference the Source and therefore Project. In the above example with the Source WebFile PDF downloads a PDF it saves the filename to the Document only not the content, more on that in Transformers.

### Document Chunk

This is what we do when we break up the Source into smaller chunks. If we continue the above example, when Source WebFile PDF downloads the pdf and the Transformer kicks into parse the pdf it will save the pages (or smaller chunks) into document_chunnks table which will reference the PDF page and the Document.


### Transformer

Now that we have a Source or Sources and have run them what do we want to do with the data? This is where Tranformers come in. Just like Sources you can easily add them. And some might have settings and some might just let you add them like “Embedding Transformer”

In this example we will use several of them. 

#### PDF Parser
LaraChain can have numerous parsers like JSON, CSV, etc. This one will iterate overall the PDF pages and place the content into Document Chunks.

#### Embed Transformer
This will use the LLM of your Choice. It will vectorize the data. This will be saved to the document_chunks.embedding field in the database with a token_count

> Token Count will come into play later to track cost and usage

So now we have all the pages in document_chunks how do we offer them back out to the user.

> Thanks to Horizon we can parse a lot of data in the background.

### Outbound

This is how LaraChain can offer the data out to the user or systems that would like to get the results. In this case there is a “Playground” in the Project area itself. Right now there is ONE pluggable working called ChatUI which is what the Project page uses to integrate with, in this case OpenAI Chat (but soon Google Chat etc). But the API Outbound will be available soon and more.

Let’s see how this works. The Video shows it being used btw. So once you make an Outbound you attach to it Response Types. These are how we do something with the request coming in.  Let’s list them out in this example:

#### Embed Question
We need to use the LLM to make embeddings from the question. This is saved to the Message Model, more on this shortly, and passed to the next Response Type. 

#### Vector Search
This will take the data based from above and search the database for related data. This is using the power (🦄) of vector databases, in this case a Postgres plugin. The results are then passed onto the next Response Type.

> NOTE: The question from the user might be a search related question or a context aware question. One goal will be to learn how LangChain does this and then add Response Types to help with this.

#### Trim Text
This is being worked on and copying a similar package in Python. This will reduce the response from the vector search so we can have more room for Tokens (more on this shortly). 

### Combine Text
> TODO: the ResponseDto is lacking here, it should always be a Collection

### ResponseType

### Scheduler

### Message 

### Source Events

## The Tech Stack

### Horizon
### Postgres
### Sail (just a touch of it)

## Links

  * https://docs.langchain.com/docs/
  * https://youtu.be/qQXXI5QFUfw
  * Laravel JetStream