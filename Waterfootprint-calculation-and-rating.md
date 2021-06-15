Globally, we have enough fresh water resources, but water is not evenly distributed. Today 663 million people in the world live without clean water. While food production (agriculture) triggers 70% of all our fresh water use, mainly for irrigation. Particular in regions where water is scarce this becomes problematic for humans and the environment, as we consume their water through the products we purchase. To help everyone, we need to reduce world wide dependency on scarce water by 50%. Displaying the amount of scare water on a per product and per country basis, Eaternity enables optimizations and complete transparency on the issue in a useful way.

# The Water Footprint Rating

Eaternity provides water scarcity footprint for a product or a menu and its ingredients dependent on the fresh water footprint of the product in that region and the water scarcity of the region. The stars display if the value is good compared to the average.

* 3 stars: Very low consumption of scarce water (less than the average)
* 2 stars: Lies in the goal of a water-saving diet (reduces on average consumption by 50% on average)
* 1 star: Uses more scarce water than good (30% worse than the average)

The average is calculated based on a weighted average of over 76'000 menus with their actual sales numbers collected over the years from over 50 restaurants. The value therefor corresponds to our current diet in Europe.

# Measuring the Water Footprint

The water scarcity footprint of a product depends on two elements. First, the amount of fresh water (surface- and groundwater, not including rainwater or water pollution) that is used for the product in that particular region of production. And second, the relative water scarcity of the same respective region.

Our water footprint calculations sets apart in that it explicitly includes the water stress of a region as a weighing factor for the amount of fresh water used. Water stress depends on the amount of water consumed in that region compared to the amount of water that is naturally provided by rainfall and other precipitation. Note, that the amount of consumed water is corrected for that some of the withdrawn water is returned to the water shed, e.g. after use for cooling in electricity production. Our datasets allow us to differentiate this water scarcity factor between 162 countries.

Globally, the water we consume comes from regions with an average water scarcity index of 0.51, which means that on average, we are consuming water under moderate to high water scarcity. However, the average person lives in an area with water scarcity of 0.32. This means that many products are transported from water scarce areas to areas with lower water scarcity.

For example, a tomato that is produced in Spain requires 44 times more irrigation water than in Switzerland. Because water in Spain is scarcer than in Switzerland, the scarcity footprint of an average Spanish tomato is 2400 times higher than an average Swiss tomato.

Depending on what food is consumed and where the food comes from, every country has a unique list of food products that are typically problematic and contribute most to the national water scarcity footprint. In Switzerland, the consumption of olives, nuts, chocolate, coffee, milk products, rice and beef contribute most to the Swiss national water scarcity footprint. It does not mean that we should avoid these products altogether, but that we should be more careful in their use and that it matters where these foods were produced.


# Calculation & Data references

We use the background data for water scarcity footprint data as published by Scherer and Pfister (Scherer & Pfister 2016b). The data set consists of water consumption (m3/kg product) and water scarcity footprint (m3 H2Oeq/kg) for 142 products in 162 countries where production is relevant.

The water consumption only considers water used for irrigation.

The irrigation water consumption was weighed with the water stress index (WSI). The WSI was calculated using the consumption-to-availability ratio accounting for monthly variation in precipitation and flow regulation (Pfister et al. 2009; Scherer & Pfister 2016b).
The WSI is estimated using six global models for river discharge, four for ground water recharge, six for precipitation and three for water use. Also here the spatial resolution is 10x10 km.

The WSI values ranges from 0.01 to 0.99 and are interpreted as followed (Pfister et al.2009):
* • 0.01 ≤ WSI < 0.1 indicates no water stress
* • 0.1 ≤ WSI < 0.5 moderate water stress
* • 0.5 ≤ WSI < 0.9 severe water stress
* • WSI ≥ 0.9 extreme water stress

The blue water scarcity footprint, in m3 H2Oeq, reflects the equivalent amount of water withdrawn from a waterbody at the global average level of stress.

## Manually calculate the water scarcity footprint of a region

For this, two different data are needed, here depicted as **Google Earth** and **Table**. Both can be found at https://drive.google.com/open?id=17_DmMRxCvHQka-fXjugHSFl857KFZmnn

### Google Earth:

You can also use Google Earth (ifu-esd-monthly_annual_WSI.kmz) in order to compare different countries in general regarding their water scarcity.

The different watershed regions are identified in _column A_ “Water Region BAS34S_ID”. In _column C_ you can also see on Google Earth “avg_mWSI”, where WSI = Water Stress Index


### Table:

In Table (2019-02-20-watershed_WF_crops_incl_BAS34_ID_2014.xlsx), sheet “BW_per ton” you can see how many m3 of water are used per ton of product. 

As you can see, the IDs depicted in **Google Earth** and **Table** are different. In order to match the IDs, see sheet “FID_BAS34_ID match” in the **Table**. You can match the ID coming from Google Earth (BAS34S_ID) to the ID coming from Table (FID_).

Then, the water scarcity footprint m3/ton is calculated = average mWSI * annual BW m3 use/ton.
  
### Regionalized weighted footprint

For aggregating different crops or region, it is necessary to weigh them accordingly.

Total WSF (Water Scarcity Footprint) in m3/ton is then calculated = WSF [m3/t] * Yield [t], where “Yield in tons” is taken from Table, sheet “Production_ton”.

SUM the yields of all regions; SUM all total WSF of all regions

Regionalized weighted footprint [m3/t] = SUM (total WSF) / SUM (yield)

Blue water (BW) = water used for irrigation

### Example

In order to check the water scarcity of a region, and regions in a country, the example of nutmeg produced in India is used. See Excel File https://docs.google.com/spreadsheets/d/1dChElPwpKLPNMl14mCd650TS4mvEmWml

In **Table**, select India, and in _column FE_ you can see the values for nutmeg. This corresponds to _column D_ “Annual BW m3 use / ton” in the example Excel of the nutmeg from India. The water scarcity footprint m3/ton is _column E_ in this example. 
The total WSF (Water Scarcity Footprint) in m3/ton (Column G) can then be calculated = WSF [m3/t] * Yield [t], where _Column D_ “Yield in tons” is taken from Table, sheet “Production_ton”. 


