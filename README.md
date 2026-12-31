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
### Figure 2. Average travel days for different types of accommodation
![Figure](image.png)

**Figure 1. results explainedResults explained**：
In this small practice dataset,Most travelers are aged between 20 and 60, with trips mainly lasting 5 to 14 days.
From the scatter plot, it can be seen that older travelers do not necessarily have significantly longer travel days, and there is no strong linear correlation between age and travel days.

**Figure 2. Results explainedResults explained**：
Compare the average travel days for different types of accommodation (Hotel, Airbnb, Resort, Hostel...) to find out the difference, staying at resorts and villas typically lasts slightly longer, while hostels tend to have shorter trips.

## Code I Can Explain

### 1. Loading the CSV Data File
```python
df = pd.read_csv('data/Travel_details_dataset.csv')
Code Explanation: Uses the pandas read_csv function to load the CSV dataset stored in the data/ directory and saves the tabular data into a DataFrame object named df.

### 2. Calculating Average Trip Duration
```python
df['Duration (days)'].mean()
```
Selects the Duration (days) column from the DataFrame and calls .mean() to calculate the average trip duration across all travelers.

### 3. Plotting the Scatter Plot of Age vs. Trip Duration
```python
plt.scatter(df['Traveler age'], df['Duration (days)'])
```
Uses matplotlib's plt.scatter() to create a scatter plot, setting the X-axis to traveler age (Traveler age) and the Y-axis to trip duration (Duration (days)).

## How I Used GenAI
While working on this project, I asked Generative AI to help explain the parameter mapping of plt.scatter() and how to adjust axis labels (xlabel and ylabel) to enhance chart readability. I made sure I fully understood every line of code before applying it to my Colab notebook.

## What I Learned
Through this project, I learned how to use pandas to load CSV datasets, compute basic summary statistics, generate and export visual charts using matplotlib, and write a Markdown README.md file to showcase my first data analysis project on GitHub.

## Notebook
[Open the Jupyter notebook](notebook/traveler age project.ipynb)

## My Colab Notebook
The submitted notebook is available here:

[Open My Jupyter Notebook](https://drive.google.com/file/d/1VOxt15QOg2-UCkL-bt2u8nG-z-0tpAGs/view?usp=sharing)

> Make sure the Google Drive sharing setting is **Anyone with the link → Viewer** so the notebook can be opened by your instructor.


## Project Demonstration Video
The submitted student repository should also contain an MP4 laptop screen recording demonstrating the project. In the video, briefly show the GitHub README, open/run the notebook, explain the two figures, and explain at least one code block.

Example filename: `video/project_demo.mp4`
