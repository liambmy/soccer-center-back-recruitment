MLS Center Back Recruitment Model

Author: Liam Myers | Bowdoin College

Project Overview

This project uses Python and statistical analysis to develop a data-driven recruitment model for evaluating central defenders in Major League Soccer (MLS).

As a collegiate center back, I wanted to combine my understanding of the position with quantitative analysis to explore how professional soccer organizations can use data to support player evaluation and recruitment decisions.

Project Objectives

Evaluate central defenders using professional soccer event data.

Normalize performance statistics based on playing time.

Identify players who combine defensive effectiveness with strong ball distribution.

Develop a customizable recruitment scoring algorithm.

Examine how different tactical priorities influence player rankings.

Create visual scouting profiles to support further player evaluation.

Dataset

The project uses publicly available StatsBomb event data from the 2023 MLS season.

Dataset Characteristic

Value

Matches analyzed

6

Match events

21,786

Initial center backs identified

19

Players included in final rankings

15

Performance metrics

8

Data source: StatsBomb Open Data

Tools and Technologies

Python

Pandas

NumPy

Matplotlib

StatsBombPy

Google Colab

GitHub

Methodology

1. Data Collection and Cleaning

Match event and lineup data were collected using StatsBombPy. Events were filtered to isolate players operating in central defensive positions.

Identified retired players were manually excluded from the recruitment rankings.

2. Performance Normalization

Event counts were normalized per 90 minutes to account for differences in playing time.

Performance metrics were subsequently converted into percentile rankings to allow comparisons across different statistical measures.

3. Weighted Recruitment Algorithm

A weighted scoring model was developed to evaluate central defenders, emphasizing both defensive performance and the ability to progress the ball.

Performance Metric

Weight

Progressive passes

25%

Passing accuracy

15%

Interceptions

15%

Successful tackles

15%

Ball recoveries

10%

Clearances

10%

Blocks

5%

Discipline

5%

Total

100%

Each player's recruitment score is calculated by multiplying their percentile rankings by the corresponding metric weights and summing the results.

Recruitment Results

The following players achieved the highest scores under the original recruitment model.

Rank

Player

Historical Team

Score

1

Kamal Miller

Inter Miami

80.00

2

Serhiy Kryvtsov

Inter Miami

73.33

3

Tomás Avilés

Inter Miami

67.33

4

Adilson Malanda

Charlotte

60.50

5

Andrés Felipe Reyes

New York Red Bulls

55.67

These rankings reflect performance within the available historical match sample rather than definitive evaluations of current player quality.

Data Visualizations

The notebook includes:

Defensive performance bar charts

Passing accuracy and ball progression scatterplots

Overall recruitment rankings

Individual player radar charts

Recruitment model sensitivity analysis

Sensitivity Analysis

Three tactical recruitment models were developed:

Original Model: Combines defensive performance with ball progression.

Defensive Model: Prioritizes defensive actions.

Possession Model: Prioritizes passing accuracy and ball progression.

This analysis demonstrates how recruitment criteria can be adjusted to reflect different tactical systems.

Limitations

The dataset contains only six MLS matches.

Inter Miami is disproportionately represented.

Several players have limited recorded playing time.

Recruitment weights are subjectively selected.

Progressive passing uses a simplified definition.

Playing time is estimated from positional data.

Aerial ability is not included in the scoring model.

Current player availability and retirement status require independent verification.

The model does not account for transfer fees, contracts, opposition quality or team tactics.

Future Improvements

Expand the dataset across multiple seasons and leagues.

Incorporate aerial duel statistics.

Adjust defensive statistics for team possession.

Incorporate player age, market value and contract information.

Explore statistically optimized recruitment models.

Combine quantitative player evaluation with traditional film analysis.

Repository Contents

recruitment_model.ipynb — Python analysis, methodology and visualizations.

center_back_rankings.csv — Exported player rankings and performance statistics.

README.md — Project documentation.

How to Run the Project

Open recruitment_model.ipynb.

Select Open in Colab.

Select Runtime → Run all.

Explore the statistical analysis, player rankings and visualizations.

Conclusion

This project demonstrates how programming, statistical analysis and soccer-specific knowledge can be combined to support professional player recruitment.

The model is designed as an exploratory screening tool that identifies players for further statistical evaluation and film review, rather than a replacement for traditional scouting.

Acknowledgments

Thank you to StatsBomb for making professional soccer event data publicly available.
