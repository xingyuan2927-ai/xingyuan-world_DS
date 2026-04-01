# XINGYUAN WORLD — Data Science Projects

This repository contains full notebooks and analysis processes for my data science portfolio.

## Projects
- DS01: Face Position in Films
- DS02: Emoji & Engagement
- DS03: Game Recommendation

## Note
Selected results are presented visually in my portfolio website.

# Projects Overview

This repository contains three data science projects developed for the **Data Science for the Creative Industries (DS4CI)** course.  
Each project explores different analytical methods and applications.

### Project 1 — The Evolution of Vertical Face Placement in Film Frames
Analyzes the spatial composition of faces in film frames using the CineFace dataset, examining how vertical face placement changes over time and across aspect ratios through regression.

### Project 2 — Emoji Usage and Engagement in Weibo Promotional Posts
Investigates how emoji density, emoji categories, and posting context influence social media engagement on Weibo posts using regression/clustering and classification models.

### Project 3 — Exploring Game Similarity and Recommendation in Steam Player Data
Builds a game recommendation system based on user playtime data from Steam, applying similarity-based recommendation methods and evaluating recommendation quality.

# Dataset Notes

### Project 1

The CineFace dataset used in this project is very large and cannot be uploaded to this repository.

To run the notebook, please download the dataset from: **[CineFaceDB](https://huggingface.co/datasets/astaileyyoung/CineFaceDB)**

Then download the following files from the dataset page:

- faces.tar.gz
- film_list.csv

Extract **faces.tar.gz** and place the files inside:

project1/data/

The folder structure should look like this:

```
project1/
└── data/
    ├── faces/
    └── film_list.csv
```

After placing these files in the correct location, the notebook can be run normally from the beginning.

### Project 2

The dataset used in this project is included in the repository as:

**data/weibo_dataset.csv**

The original data was collected using a web crawler and stored across several folders ("raw", "raw_2024", "raw_2024_extra", "raw_2025_extra").  
During preprocessing these files are merged and cleaned to create the final dataset used for the analysis.

Because the raw crawling results and text matching steps may change slightly when re-running the pipeline, the number of posts can vary. To ensure the notebook produces consistent results, the final processed dataset is included directly in this repository.

#### How to run the notebook

Before jumping to this section, make sure the initial setup cells (library imports and display settings) at the beginning of the notebook have been executed.

You can skip the dataset merging steps and start directly from the cell marked:

**"# Start here"**

which loads the final dataset:

```python
df = pd.read_csv("data/weibo_dataset.csv")
```

### Project 3

The dataset used in this project is included directly in the repository:

**data/steam_game.csv**  
**data/steam_user.csv**

Since these files are relatively small, the full dataset is provided and the notebook can be executed from the beginning without skipping any steps.

# How to Run

### Python Version
Python 3.10 or later is recommended.

### Required Packages

Install the following Python packages before running the notebooks:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn emoji
```