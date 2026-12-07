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
```
This reads the CSV file and stores the table in a pandas DataFrame called `df`.

### 2. Calculate a mean
```python
df['Duration (days)'].mean()
```
This selects the `Duration (days)` column and calculates its average.

### 3. Make a scatter plot
```python
plt.scatter(df['Traveler age'], df['days'])
```
This plots Traveler age on the x-axis and days on the y-axis.

## How I Used GenAI


## What I Learned


## Notebook
[Open the Jupyter notebook](notebook/traveler age project.ipynb)

## My Colab Notebook
The submitted notebook is available here:

[Open My Jupyter Notebook](https://drive.google.com/file/d/1VOxt15QOg2-UCkL-bt2u8nG-z-0tpAGs/view?usp=sharing)

> Make sure the Google Drive sharing setting is **Anyone with the link → Viewer** so the notebook can be opened by your instructor.


## Project Demonstration Video
The submitted student repository should also contain an MP4 laptop screen recording demonstrating the project. In the video, briefly show the GitHub README, open/run the notebook, explain the two figures, and explain at least one code block.

Example filename: `video/project_demo.mp4`
