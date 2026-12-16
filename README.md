# Mount Graham Red Squirrel Habitat: Final Project (RNR 537)

August Walser, Data Wrangling in R, Fall 2026

# Project description

This project wrangles and analyzes forest structure data I collected in 2026 for 
the endangered Mount Graham red squirrel in the Pinaleño Mountains, Arizona. 
The data come from 40 plots (30 × 30 m):

MG: 10 occupied midden plots on Turkey Flat (used)
MGC: 10 paired control plots, one per midden (available)
WP: 20 random plots on West Peak, a possible release site

The Quarto file tidies the five raw field sheets, summarizes them to one row per 
plot, joins them into one table, pairs each midden with its control, and uses 
conditional logistic regression to test which of 30 forest covariates differ 
between used and available plots. Covariates with p < 0.08 are retained and plotted.

# Data

All raw data are in data/raw/:

Plot.csv	One row per plot: plot ID, date, personnel, slope, aspect, NDVI, elevation, UTM coordinates

Tree_Data.csv	One row per tree ≥ 10 cm DBH: species, decay class (0 = live), DBH (cm), height (m)

Ground_Comp_Data.csv	Five 1 × 1 m quadrats per plot: litter and duff depth (cm), percent cover by category

Densiometer_Data.csv	Densiometer counts at nine points per plot, four directions each

Log_Data.csv	One row per downed log (≥ 2 m long, ≥ 20 cm large-end diameter): decay class, length, end diameters

# How to run

1. Clone the repository and open Walser_FinalProj.Rproj in RStudio.
2. Install the packages if needed: tidyverse, vegan and survival.
3. Open code/Walser_Final_Proj_Script_FIN.qmd and click Render. There is only one Quarto file, 
and it runs from top to bottom. All file paths are relative, so no changes are needed.


# Weeks Covered

Week 2:	Intro to R	Vectors, data frames and indexing throughout; e.g. lines 62–73, 191–206, 258–271

Week 3:	Data Tables	read_csv(), mutate(), filter(), arrange(), select(): lines 37–43, 51–79, 285–290, 326–333

Week 4:	Groups and Joins	group_by() + summarize() (lines 83–162), left_join() (lines 168–184), merge() (lines 197–208)

Week 5:	Data Visualization	Boxplots and scatterplots with ggplot(): lines 208–216, 222–244, 335–345

Week 6:	Tidy Data	pivot_longer() (lines 123–130, 326–333), pivot_wider() (lines 150–158)

Week 7:	Dates and Strings	str_trim(), str_remove(), str_remove_all(), toupper(): lines 51–70

Week 8:	Problem Decomposition	Introduction (lines 7–23) breaks the project into tasks; text before each chunk describes it

Week 9:	Reproducibility in RStudio	RStudio Project with data/, code/ and figures/ folders; relative file paths only

Week 10: Version Control	Project tracked with Git and hosted in this GitHub repository

Week 11: Functions	aicc_clogit(), written to calculate AICc: lines 257–259

Week 12: Making Choices	if/else statement labeling covariates retained or dropped: lines 305–311

Week 13: Iteration	for loop fitting 30 models (lines 278–288); for loop for screening (lines 305–311)

