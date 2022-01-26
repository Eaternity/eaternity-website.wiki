### 1. What's needed as a minimum to get the eaternity data (CO2, water usage, animal welfare, rainforest) in our application? There were some kitchen, product & supply endpoints in the API but I'm not sure if they are mandatory or how they should be used. Can we just post to the Recipe endpoint & get the values to then process in our application? 

You would need to query our respective end-points for recipes and supplies. That means: send us information about those parts you want the calculations for.

Indeed, you can just use our recipe endpoint, and process the results in your application.
For the usage of our recipe endpoint, you would need to consider the following:
* • Amounts for the ingredients need to be send in g/l - we cannot work with „piece“, etc.
* • You might want to production / sales quantities with the recipes, because this allows us to also compile a monthly report
* • You need to send those recipes towards a „kitchen“, which is basically a location. 
* • You should send us the whole package, that in the end will be displayed to the guests. You can receive for each sub-recipe and ingredient the individual values and evaluation if you send the request while preserving the hierachies
* • You can provide for each single ingredient additional details, as you might have those fields already in your database. In general I would advice to set everything up, so if the client starts managing the data it is also send. We do recommend to prepare to send the following additional aspects for SKU/food articles - as they are the most important ones for CO2, water, animal welfare and rainforest.
* * • Origin (of the food)
* * • Supplier (name)
* * • EAN/GTIN numbers
* * • check: no flight goods
* * • label: Organic [Which]
* * • check: TK
* * • check: Fish from aquaculture (farmed)
* * • label: Contains certified palm oil or soy [Which].
* * • label: Animal welfare award [Which]
* * • label: Other certification [Which]
* * • In case of convience products:
* * * 	• Decreasing list of ingredients
* * * 	• nutrient profile (kcal, fats, proteins, salt, etc.)




### 2. What happens if some ingredients are unknown on Eaternity's side after we try to post the recipe & ingredient data to your API? What kind of response would we get & how should we try to refetch the correct endresult after the ingredients were linked on your end? Is there any best practice to follow here?  

We will send you response code 601 with the message „matching still needs to be done“. After the first request with the unknown ingredient (which only happens, if we cannot automatically match all), a human will process the item. Within 2-4 days there will be a full response available. Which means, you just we retry on another day. 

What we usually do, is to setup the supply endpoint, so that all purchases for the last 3 month of a client are send over at the activation of the API with our client specific API-key. Hence we will have around 80% of all articles which we can match within a couple of weeks. So after 2-3 month it will occur only in a few cases that the client has to retry a couple of days later.

We currently do not have any push notification to signal you, that the ingredient is now matched. 


### 3. Out of curiosity: how does the algorithm work at a high level? Does it first check the gtin for ingredients & then check for names in different languages? 

First we look for an existing ID, if we cannot find this, we look for a match in the exact name of the ingredient. If we cannot find this we run a more complicated routine considering the GTIN and other informations available to either split the ingredients into sub-products, or manually match it with a tech-enabled process to a large database of intermediate „base products“.

Once matched, all future requests (even with changing parameters) will be automatically processed.


### 4. What does the flow look like when a customer is already a client with Eaternity & wants to have the eaternity data in his own library? So he has an account with a few hundred recipes in Eaternity but also a few hundred recipes. Can we just push those recipes to his eaternity account to get the appropriate values or is any linking required? 

This case differs a little on our side, if the client is (indirectly) a user of our API, or if he uses our own Gastro-App interface. 

Yet for, indeed, it is just as you say. We will provide you with the API key for that client and you can just send those recipes. If you do not use a different naming-convention for the ingredients, we indeed do not need to rematch things. Yet if you change the naming conventions, we won’t have a lot of effort for rematching those. 

So don’t worry

### 5. Also a question that relates to this -> if a customer doesn't have recipes in Eaternity but he has a few hundred in his own recipe-management software, can we just push all those recipes to Eaternity in a few calls? Would this then require a more manual flow as in: we post recipe data to Eaternity, you update all unknown ingredients, we fetch the correct values after you approved that the recipe data is ok? 

Yes of course. We encourage a bulk transmission at project kick-off (over the batch API) of course. So we can be more efficient matching all those ingredients.
Yet we prefer to minimize any manual efforts. That means: Implement the recipe api. Setup a button or routine that can send all recipes of a weeks menuplan (or so). And than trigger the last 10 weeks manually to get as many recipes over to us.
