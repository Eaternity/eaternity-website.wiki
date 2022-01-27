### 1. What's needed as a minimum to get the eaternity data (CO2, water usage, animal welfare, rainforest) in our application? There were some kitchen, product & supply endpoints in the API but I'm not sure if they are mandatory or how they should be used. Can we just post to the Recipe endpoint & get the values to then process in our application? 

You would need to query our respective end-points for recipes and supplies. That means: send us information about those parts you want the calculations for.

Indeed, you can just use our recipe endpoint, and process the results in your application.
For the usage of our recipe endpoint, you would need to consider the following:
* • Amounts for the ingredients need to be send in g/l - we cannot work with „piece“, etc.
* • You might want to production / sales quantities with the recipes, because this allows us to also compile a monthly report
* • You need to send those recipes towards a "kitchen", which is basically a location. 
* • You should send us the whole package, that in the end will be displayed to the guests. You can receive for each sub-recipe and ingredient the individual values and evaluation if you send the request while preserving the hierarchies.
* • You can provide additional details for every ingredient, as you might already have those fields in your database. In general, I would advice to set everything up, such that if the client starts managing the data it is also sent. We recommend to prepare to send the following additional properties for SKU/food articles, as they are the most important ones for CO2, water, animal welfare and rainforest evaluations.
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
* * • In case of convenience products:
* * * 	• A list of ingredients, in order of decreasing quantity
* * * 	• nutrient profile (kcal, fats, proteins, salt, etc.)




### 2. What happens if some ingredients are unknown on Eaternity's side after we try to post the recipe & ingredient data to your API? What kind of response would we get & how should we try to refetch the correct end-result after the ingredients were linked on your end? Is there any best practice to follow here?  

Our server will respond with the status code 601, and a message like this "`"Linking Product with id "FoodService7376890" is not yet matched. Retry next day."`. That indicates that there was an ingredient that we could not automatically match. In that case, a human will be notified, and will process the item. Within 2-4 days there will be a full response available, which means that you can just retry on another day. 

What we usually do is setup the supply endpoint, so that all of a client's purchases for the last 3 months are sent over, once a connection has been established with our API, using our client specific API-key. Hence we will have received around 80% of all articles, which we can then match within a couple of weeks. So after 2-3 months it will occur only infrequently that the client will have to retry a couple of days later.

We currently do not have any push notification to notify you, that the ingredient is now matched. 


### 3. How does the algorithm work at a high level? Does it first check the GTIN for ingredients, and then check for names in different languages? 

First, we look for a product with that same ID that you've already sent us. If we cannot find this, we look for a match on the exact name of the ingredient. If we cannot find this either, we run a more complicated routine taking into account the GTIN and other available information, in order to either split the ingredients into sub-products, or to manually match it with a tech-enabled process to a large database of intermediate "base products".

Once matched, all future requests will be automatically processed, even if the parameters change.


### 4. What does the workflow look like, when a customer is already a client with Eaternity and wants to have the Eaternity data in her/his own library? In other words, (s)he has an account with a few hundred recipes in Eaternity, but also a few hundred recipes in her/his other library. Can (s)he just push those recipes to his Eaternity account, to get the appropriate values or is any linking required?

The answer depends somewhat on whether the client is (indirectly) a user of our API, or if (s)he uses Eaternity's Gastro-App interface.

In most cases, it's just as you say. We will provide you with the API key for that client and you can send those recipes. If you do not use a different naming-convention for the ingredients, we will not need to rematch things. But even if you do change the naming conventions, we won’t have a lot of effort for rematching those. 

So don’t worry

### 5. If a customer doesn't have recipes in Eaternity but has a few hundred in her/his own recipe-management software, can we just push all those recipes to Eaternity in only a few API calls? Would this then require a more manual workflow, namely: we post recipe data to Eaternity; you update all unknown ingredients; then we fetch the correct values after you approved that the recipe data is ok?

Yes of course. We encourage a bulk transmission at project kick-off (over the batch API). That way, we can be more efficient when matching all of those ingredients.
That said, we prefer to minimize any manual efforts. As such, we'd recommend to: 
1) Implement the recipe API. 
2) Setup a button or routine that can send all the recipes from roughly one week's menuplan. 
3) And then you can trigger the last 10 weeks manually to get as many recipes over to us.
