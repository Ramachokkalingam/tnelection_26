# TN Election Experiments

This project is a small, human-made election data sandbox for Tamil Nadu. It started as an honest attempt to collect past election data, draw a few charts, and try some prediction ideas. Some parts worked, some parts were messy, and that is exactly why this repo exists.

In short: this is a failure project in the best possible way. It is not a polished production app. It is a learning notebook collection with rough edges, experimental code, and a few “let’s see what happens” moments.

## What Is Inside

- Historical Tamil Nadu election CSV files from 1971 to 2021
- Notebook-based analysis of election results
- Visualizations for party wins, winning margins, and trends over time
- A prediction experiment that tries to guess future outcomes from past data
- IndiaVotes scraping and charting work for party-wise vote share

## Main Files

- [tnelection.ipynb](tnelection.ipynb) - combines multiple yearly datasets, cleans the data, and runs a machine learning experiment
- [tnelection21.ipynb](tnelection21.ipynb) - focuses on the 2021 Tamil Nadu Assembly election and simple result visualizations
- [tnelection26predict.ipynb](tnelection26predict.ipynb) - explores IndiaVotes-based vote-share visuals and prediction-style analysis
- [dataset/](dataset) - CSV files used by the notebooks

## Data Source

Most of the project uses CSV files stored in the `dataset` folder. Some notebooks also pull live or cached data from IndiaVotes, especially for the 2024 party-wise vote share charts.

## Requirements

The notebooks use common Python data tools:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- plotly
- requests

## How To Run

1. Open the project in VS Code or Jupyter.
2. Install the Python packages listed above.
3. Run the notebooks from top to bottom.
4. If a chart or prediction looks odd, that is part of the experiment, not a bug report waiting to happen.

## Notes

- The machine learning section is exploratory, not a serious election forecasting system.
- Some notebooks are more polished than others.
- The project is best treated like a scratchpad for election analysis, not a finished product.

## Project Mood

If this repo had a personality, it would be: curious, slightly chaotic, and trying its best.
