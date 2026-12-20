# IMDB-Top-1000-Movies-Analysis

## Project Overview
This project focuses on analyzing the IMDB Top 1000 Movies dataset using Python. The main objective is to explore movie trends, ratings, genres, directors, runtime, and box office collections through data analysis and visualization.

## Objectives
- Analyze the IMDB ratings of the top 1000 movies.
- Identify the most frequently appearing directors.
- Explore the highest-grossing movies.
- Analyze average movie ratings across different decades.
- Study the relationship between movie runtime and IMDB ratings.
- Identify highly rated genre combinations.

## Dataset
- **Dataset:** IMDB Top 1000 Movies and TV Shows
- **Records:** 1,000 movies
- **Features:** 16 columns
- **Important columns:** Series_Title, Released_Year, Runtime, Genre, IMDB_Rating, Director, No_of_Votes, Gross and Meta_score.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- Matplotlib

## Project Workflow
1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Exploration:** Examined dataset columns, data types and missing values.
3. **Data Cleaning:** Converted Released_Year, Runtime and Gross into numeric formats.
4. **Data Analysis:** Analyzed ratings, genres, directors, runtime and movie earnings.
5. **Data Visualization:** Created charts using Matplotlib.

## Key Analysis and Findings
- **Highest-grossing movie:** Star Wars: Episode VII - The Force Awakens.
- **Most frequent director:** Alfred Hitchcock, with 14 movies.
- **Runtime and rating correlation:** Approximately 0.243, indicating a weak positive relationship.
- **Highest average genre-combination rating:** Animation, Drama, War with an average rating of 8.50.
- Analyzed average IMDB ratings across different decades.

## Visualizations
The project includes:
- Top 10 Most Frequent Directors.
- Top 10 Highest-Grossing Movies.
- Average IMDB Rating by Decade.

## How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/hemasri-711/IMDB-Top-1000-Movies-Analysis.git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas matplotlib jupyter
   ```
3. Download the IMDB Top 1000 Movies dataset and update the dataset file path in the notebook.
4. Open the notebook:

   ```bash
   jupyter notebook imdb-top-1000-movies-analysis.ipynb
   ```
5. Run the cells to explore the analysis and visualizations.

## Conclusion

This project provided practical experience in data cleaning, exploratory data analysis, numerical data conversion, statistical analysis and data visualization using Python. It helped explore different patterns and trends in the IMDB Top 1000 Movies dataset.

## Author
**Hemasri**
GitHub: https://github.com/hemasri-711
