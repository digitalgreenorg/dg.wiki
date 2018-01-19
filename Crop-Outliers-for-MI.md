This explains the algorithm used for removing crop rate outliers from the transactional data collected through LOOP.
Steps:
1. Construct Dataframe with **['Date', 'Aggregator', 'Market', 'Gaddidar', 'Farmer', 'Crop', 'Quantity', 'Price', 'Amount']** as column values after fetching data from database.

2. Group by dataframe obtained in step 1 on **['Date', 'Market', 'Crop']** and aggregate **Quantity** by taking sum - _Initial_Total_Quantity_

3. Apply **get_statistics** method on the above dataframe to compute **Av_Rate , Total_quantity, Deviation, Max_deviation, STD**, and ratios like **D/Av, D/STD, STD/Av**

4. Assign a Flag value to every row of the dataframe where :
* Flag = 1: Okay 
* Flag = 2: MI Outlier 
* Flag = 3: Incorrect data. Ask admin 
* Flag = 4: No clue. Try other method. Don't send to MI. 
* Flag = 5: Iterate.

5. 