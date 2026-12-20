# Project Title:
# Social Media Engagement Analytics using Python

## Project Overview:
This project explores a social media dataset using Python to understand patterns in post engagement. The analysis includes data preparation, exploratory data analysis (EDA), grouping and summarizing records, and visualizing trends.

## Objectives:
- Import and inspect the dataset.
- Check data types, missing values, and duplicate records.
- Convert date columns to datetime format where applicable.
- Explore engagement across post types, countries, and sentiment categories.
- Create charts to communicate relevant patterns.

## Tools and Libraries:
- **Python**: Data analysis
- **Pandas**: Data cleaning, grouping, and aggregation
- **NumPy**: Numerical operations
- **Matplotlib and Seaborn**: Data visualization
- **Google Colab / Jupyter Notebook**: Running the analysis

## Dataset Description:
The assignment uses a social media dataset. The analysis focuses on fields such as:
- **Post type**: Category of social media post
- **Country**: Geographic grouping
- **Sentiment**: Sentiment category associated with a post
- **Engagement score**: Numeric measure used for engagement analysis

Other columns, including Post dates and age, may be inspected or cleaned if present in the dataset.

## Project Workflow

### 1. Data Import and Inspection
- Load the dataset using Pandas.
- Check the first few rows, shape, column names, and data types.
- Review summary statistics.
- <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/5ed2f069-58d5-4aa7-abb8-ce3f257e8714" />

<img width="929" height="523" alt="image" src="https://github.com/user-attachments/assets/b8a48025-3125-4f55-bf1e-8de8232bcdd2" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/0ad40ebc-8ee8-4323-b2c6-6bbebc6f9d59" />


### 2. Data Cleaning and Preprocessing
- Identify missing values and duplicate records.
- Correct data types where necessary.
- Convert date fields to datetime format where applicable.
- Check numeric columns for unexpected values.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/0e8c9d5a-3a76-4d1f-932b-031701e7878f" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/7b71937e-22c6-4257-82de-42fe6b476808" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/7538378a-4745-44ca-b986-16fb2f5eb87f" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/64fa155f-748e-4128-9bb1-6420cc7abca2" />


### 3. Exploratory Data Analysis (EDA)
- Examine the distribution of social media posts.
- Calculate engagement summaries using Pandas `groupby()`.
- Compare average engagement by post type, country, and sentiment.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/e44724a9-6fbd-4673-8543-3ec4c21333e6" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/2b9501a9-1ec5-4133-9625-75d468fb8786" />


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/84521f63-7320-44c3-9d62-94febb137211" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/4339fd2c-f036-4456-9a0b-524c5e9ba729" />


### 4. Data Visualization
Use Matplotlib and Seaborn to visualize the data set.
* Scatter Plot: likes vs impressions
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/e2458896-a932-4e1c-b9ff-7a6cad8183f6" />


* Line chart: daily engagement trend
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/17106238-f479-438a-bd3e-c0852d98f4e6" />

* Bar Plot: posts by category
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/bfc8dc08-6ee8-4f3b-abeb-f799e16f499a" />

* Pie chart: gender distribution
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/9c8261cd-a82d-4c92-a2ab-5c36713995df" />

* Histogram: age
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/7ffaae70-c2e3-46d7-8a3a-5c568a07d45a" />

* Box Plot : engagement rate

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/2cd94a3d-dbb3-46ac-bcf2-8c5543ce44f7" />

Using Seaborn:
Count Plot: post type
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/8a120508-75cf-4136-af89-4c808fea3172" />

Bar plot: average likes by category
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/35f148f3-b6f4-4309-aa90-5ca241fbe616" />

Violin: followers vs sentiment
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/10e894a3-04aa-4cd9-8c6c-20b3f2ca47f7" />

#### Plotly (Interactive)
#### Interactive line chart/bar chart/bubble/scatter chart
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/79326561-d97e-4517-9044-be274647fe16" />

* Interactive scatter plot:
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/75c6b456-993c-46a7-81b5-b80435e09712" />

* Interactive Bar plot:
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/74095505-4c2b-4ed4-890c-4ed28f641176" />


* Interactive Line Chart:
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/b4ec796e-f7dc-488b-b7f9-4ae5bdc266be" />


**Final Insights should include the following analysis**
* Content Performance

#### 1. Which post types have the highest engagement?
* **Image posts** lead marginally with an average engagement score of **16,213.21**.
* This is followed closely by **text posts** (**16,140.33**) and **video posts** (**16,137.42**).
* **Reels** follow slightly behind with an average score of **15,992.30**.
* *Takeaway:* Overall engagement across formats is extremely balanced, suggesting that no single post type dominates and a multi-format content strategy remains highly viable.

#### 2. What is the best-performing content category?
* When evaluating overall interactions (weighted as `likes * 1 + comments * 2 + shares * 3`), **Music** is the top-performing category with an average engagement score of **16,395.44**.
* **Food** is the second best with **16,255.68**, which also leads the dataset in pure average likes (**10,225.52**).
* **Tech** ranks third with **16,210.78**.
* *Takeaway:* Music, Food, and Tech content generate the strongest audience participation, whereas **Fashion** trails slightly with the lowest average engagement (**15,852.01**).

#### 3. Which countries have the highest average engagement rate?
* **Brazil** leads with the highest average engagement rate of **1.54%**.
* **Australia** follows in second place with an average engagement rate of **1.32%**.
* **France** ranks third with an average engagement rate of **1.15%**.
* *Takeaway:* South American, Oceanian, and European audiences in our dataset tend to interact more heavily relative to their reach, while North American audiences (USA at **0.58%**) have a lower relative engagement rate.

**Behavioral Insights**
* Best time of day for impressions
* Device type impact on watch time


#### 1. Best Time of Day for Impressions
Dataset Observation: The timestamp records in the posted_at column are date-only formats (defaulting to midnight 00:00:00). As a result, the hours are clustered at index 0 (midnight) with an average of 50,013.73 impressions. Granular, hour-by-hour posting trends cannot be determined from this dataset.

#### 2. Device Type Impact on Watch Time
Mobile Dominance: Users on mobile devices spend the most time watching content, leading with an average of 4,087.83 seconds (~68.1 minutes).
Tablets vs. Desktops: Tablet users watch an average of 3,979.74 seconds, while desktop users average 3,974.79 seconds.


**Sentiment Insights**
#### 1. Which sentiment category performs the best overall?
Negative sentiment posts actually perform the best overall, yielding the highest average engagement score of 16,262.21, followed closely by positive sentiment posts (16,156.62).
Neutral sentiment posts perform the lowest on average, with an engagement score of 15,969.70.
Takeaway: Strong emotional triggers (both negative and positive) drive higher general interaction scores compared to neutral, objective content.

#### 2. What is the audience's behavior toward negative and neutral sentiment posts?
Likes & Shares: Audience members like and share negative posts at a higher rate. Negative posts average 10,208.10 likes and 1,007.31 shares, whereas neutral posts get fewer likes (9,923.19) and shares (996.57).
Comments: Neutral posts generate slightly higher commentary on average, with 1,528.40 comments compared to 1,516.09 for negative posts.
Watch Time: Audiences hold their attention longer on negative posts (4,054.64 seconds) compared to neutral posts (4,031.82 seconds).


## Conclusion
This assignment demonstrates a practical workflow for loading, cleaning, exploring, and visualizing social media data with Python. Grouped summaries and charts help compare engagement patterns across post types, countries, and sentiment categories. The final conclusions should be based on the observed dataset results.


