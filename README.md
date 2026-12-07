# Do Older Travelers Take Longer Trips?

## About Me
I am a freshman learning how Python can be used to explore a simple dataset.

## My Question
- **Project Title**: Do Older Travelers Take Longer Trips?
- **Research Question**:Is traveler age related to the duration of the trip in days?

## My Dataset
This project uses the **Traveler Trip Dataset** from Kaggle. The dataset contains 139 traveler trip records, with the main fields including:
- `Traveler age`
- `Duration (days)`
- `Accommodation type`（Hotel, Airbnb, Resort...）
- `Traveler gender`

## Python Tools
- **Python 3**
- **pandas**: Used to load and process CSV table data
- **matplotlib**: Used for drawing and exporting visual charts
  
## Results

### Figure 1. Scatter plot of age and travel days
![Figure 1](images/figure1.png)

**Results explainedResults explained**：
In this small practice dataset,Most travelers are aged between 20 and 60, with trips mainly lasting 5 to 14 days.
From the scatter plot, it can be seen that older travelers do not necessarily have significantly longer travel days, and there is no strong linear correlation between age and travel days.

### Figure 2. Average travel days for different types of accommodation
![Figure 2](images/figure2.png)

**Results explainedResults explained**：
Compare the average travel days for different types of accommodation (Hotel, Airbnb, Resort, Hostel...) to find out the difference, staying at resorts and villas typically lasts slightly longer, while hostels tend to have shorter trips.

## Code I Can Explain

### 1. Read a CSV file
```python
df = pd.read_csv('data/Travel_details_dataset.csv')
