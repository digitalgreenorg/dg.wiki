**Purpose**

If we have data for at least one vehicle for an aggregator-market combination, then this function predicts transport cost for other vehicles for that aggregator-market combination.

**Assumption:** Ratio of transport cost for vehicles (v1/v2) would be similar for similar aggregator-market combinations. If transport cost for two aggregator-market combinations are close to each other, then they are 'similar'. 

**How it works?**
If transport cost is known for some vehicles (v1, v2) for an aggregator-market (a1, m1) combination but not for say v3, then it finds all aggregator-market combinations which are similar to (a1, m1) and for which we know costs for ((v1 OR v2) AND v3). 

We then compute similarity for all such aggregator-market combinations and cost of v3 for these aggregator-markets. This is used to predict transport cost for (a1, m1, v3).

**Input Parameter**

`aggregator_market_vehicle_cost`: {Aggregator, Market, State, Vehicle_ID, Predicted_TC}

**Algorithm**

`aggregator_market_vehicle_temp`: Get all possible aggregator-market-vehicle combinations

`aggregator_market_vehicle_costNA`: Get all those a-m-v combinations for which cost is unknown and to be predicted

`aggregator_market_vehicle_costNA`: {Aggregator, Market, State, Vehicle_ID_NA, Vehicle_ID}
Each unknown a-m-v is joined to all vehicles of that a-m combination for which cost is known. 

`a_m_v_with_similar_cost`: All combinations of A-M-V1-V2 where A-M is similar and V1 = Vehicle_ID_NA and V2 = Vehicle_ID and costs are known for V1, V2

`a_m_v_c_na_merged_with_crossed`: 