Time Series Assessment 
About the datasets:
	This is a public transport usage dataset. Each row appears to represent the number of passenger journeys taken on a specific day, broken down by different types of transport services.
Insights :
1. Seasonal and trend Insights
  From the insights,
    In the seasonal Graph, We found that every December the month has low local route transport used among the peoples.
    In the trend section, The trend keeps on increasing after 2022, so people prefer to use local routes.
    The sudden spike down in January mid and increase in that before show people travel to their locals.
    Sudden drop in 2020 shows the pandemic effects.
2. Rolling mean Insights for a day, month and year:
    The 7-day rolling mean jumps up and down a lot. 
    Monthly patterns are smoother and show cycles.
    The 365-day rolling mean is almost flat with a gentle rise in recent years.
    The sudden drop of 2020 is due to a pandemic.
3. Monthly Distribution of total passengers Journey:
    From insights, Months like March, May, September, October, and November show the highest median and upper quartiles, since it is to be a school and working days most.
4. Top and Bottom 5 Days in the datasets:
    From the insights, we can find The busiest day and quietest day of the total datasets.
    Top 5 Busiest Days
          Date   Total
    2020-02-27 69752.0
    2020-02-25 69690.0
    2020-02-26 69343.0
    2020-02-21 68895.0
    2020-02-28 68765.0
    
    Bottom 5 Quiestest Days
          Date  Total
    2024-09-29    4.0
    2024-09-28    5.0
    2024-09-26   11.0
    2024-09-27   19.0
    2024-09-25   40.0
5. Drop off rates of week days to weekends:
    Average Week Days Peak:  41504.46593673966
    Average Weekend Days Peak:  12891.459854014598
    Week dropoffs:  68.9395838181281
Forecasting:
    Goal is to forecast the next steps in Light rail to maintain proactive maintenance of rail ways stationeries,
    We moved to SARIMAX because the data clearly contains strong, repeating patterns (seasonality) that simple ARIMA models cannot handle effectively in prediction in our dataset, it failed to  predict proactively and just provide us a mean straight line.
    ARIMA is good if it is Long-term increases or decreases,
    SARIMAX in this case it well for seasonality condition like ours so SARIMAX performed well
    The recent fall down in datasets is reason to reduce the averaging in predictions. Here I used 7 seasonality value in SARIMAX for gpu constraints.

