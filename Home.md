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

## Terminology

### Model 

For the most part this will refer to Eloquent models.

### Team

Using Laravel JetStream at the foundation LaraChain can allow applications builders to segment users if needed, or turn it off if not. It also means there are numerous features in place to quickly build out an interface.

### Project

This is a Model that will be the top level to all data imported. For example you can have a Project named “Historical Collection” then using Sources you can import all the data and make it searchable under that project. When your user is on a different Project searching they will not see that data.

### Source

This will be what gets attached to a Project. A Project can have one or more Sources. A Source is a pluggable pattern. For example, and with all of the top level features, LaraChain will come with some and then install them as needed with composer. Or you can add your own custom ones. I will go into each on in it’s own section but here is one example:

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

### Outbound

### ResponseType

### Scheduler

### Source Events

## The Tech Stack

## Links

  * https://docs.langchain.com/docs/
  * https://youtu.be/qQXXI5QFUfw
  * Laravel JetStream