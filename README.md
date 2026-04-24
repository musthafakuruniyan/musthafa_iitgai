1\. Data Preparation and Anomaly Resolution



​My approach to handling the provided datasets focused on maintaining temporal continuity and isolating the most impactful variables.  

​Demand and Weather Data: Both the PGCB\_date\_power\_demand.xlsx and weather\_data.xlsx files were first sorted strictly by timeline. I removed any timestamps lacking values to clean the time axis. To handle the severe anomalies in the demand data, I implemented an algorithmic detection method. Following anomaly removal, I utilized data interpolation to bridge the gaps, ensuring absolute continuity in the time-series data.  

​Economic Data Integration: Instead of using the raw economic\_full\_1.csv file, I manually pre-processed the data externally to filter out noise. Using AI analysis to identify the most relevant macro-indicators, I isolated the following features into a new file:  

​GDP (constant 2015 US$) \& GDP growth (annual %)

​Population (total) \& Urban population (% of total)

​Industry \& Manufacturing value added (% of GDP)

​Gross capital formation (% of GDP)

​Domestic credit to private sector (% of GDP)

​Exports of goods and services (% of GDP)

​CO₂ emissions (total) excluding LULUCF (Mt CO2e)

​This refined dataset was then successfully merged with the hourly demand dataframe. 

&#x20;

​2. Feature Engineering \& Temporal Representation



​Because the pipeline is restricted to classical, non-sequential models, I engineered specific temporal features to allow the algorithm to recognize recent historical trends and consumption patterns.  

​Lags: I created explicit look-back features including lag\_1h, lag\_2h, lag\_24h (daily cycle), and lag\_168h (weekly cycle) so the model could "see" recent historical behavior.  

​Rolling Aggregates: To capture recent variability and averages, I added columns for a 24-hour rolling mean and a 24-hour rolling standard deviation.  

​Target Variable: The supervised learning target was explicitly defined by shifting the demand\_mw series by -1, allowing the model to accurately predict the next hour's demand (t+1).  



​3. Validation Rigor \& Train/Test Split

​

Chronological Separation: To guarantee zero data leakage from future timestamps, the dataset was split strictly chronologically. All records prior to 2023 were designated as the training set, while data from 2023 onwards was used exclusively as the hold-out test set.



​4. Model Evaluation \& Conclusion



​The final phase of the pipeline involved training the classical machine learning model and evaluating its performance on the chronological hold-out test set (data from 2023 onwards).

​Primary Evaluation Metric: The model was evaluated using the Mean Absolute Percentage Error (MAPE) to measure the average magnitude of the prediction errors.  

​Final Test Score: The model achieved a final test MAPE of 4.2%.  

​Interpretation \& Impact: A MAPE of 4.2% indicates excellent predictive accuracy. It means that, on average, the model's hour-ahead forecasts deviate from the actual national grid demand by only 4.2%. In a real-world context, this high level of precision is extremely reliable for short-term grid management. It provides actionable foresight that can successfully help grid operators prevent the financial losses associated with overestimating demand, while simultaneously avoiding the grid instability and load shedding caused by underestimating it.

