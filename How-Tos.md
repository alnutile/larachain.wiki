## How to Create an API 

### Step 1: Import Your Data

<img width="639" alt="image" src="https://github.com/alnutile/larachain/assets/365385/5f940fc5-d077-4567-a3e1-348ede992887">

To begin, select the type of data you'd like to import. This could be a web file such as a PDF, or a web page to scrape. We plan to support more data types soon.

### Step 2: Transform Your Data

<img width="469" alt="image" src="https://github.com/alnutile/larachain/assets/365385/6edb4e3c-e4bd-41e1-a732-1aba7ba7996c">

In this example, we're converting HTML text and PDF content into Text + Pages. Following this, we need to build Embeddings, which will enable us to make the data searchable in the vector database.

### Step 3: Set Up Outbound 

For this step, we will focus on the API option illustrated in the image below.

![image](https://github.com/alnutile/larachain/assets/365385/dab039e3-4cee-43ed-a45f-f8870d05a268)

After selecting the API option, you will see a list of "Response Types" to implement. These are ordered in the sequence they will be processed.

<img width="933" alt="image" src="https://github.com/alnutile/larachain/assets/365385/2da25fc3-c35c-4c4a-a4c0-1dae80df402b">

In this case, we:

  * Embed the question to enable search functionality 
  * Search the database to retrieve related data
  * Use Preg Replace to clean up some irregularities from the PDF
  * Trim the text to save token space
  * Combine the final rows of data into a size that leaves enough token room for a response
  * Finally, add the ChatAPI response type

The settings for the ChatAPI response type are shown in the image below.

![image](https://github.com/alnutile/larachain/assets/365385/d089a4ad-2af4-4656-8036-7e67043f3f50)

The image shows the URL you can use to access the data. Since we're using JetStream, you can see how to do that [here](https://jetstream.laravel.com/3.x/features/api.html). 

Then, you need to create the prompt that the Large Language Model (LLM) will use in the chat process.
