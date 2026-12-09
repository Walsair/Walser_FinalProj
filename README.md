# Walser_FinalProj
Final project for RNR 537
Added csv and xlsx data files from my raw data
They include tree, densiomter, forest floor comp., log data from 40 plots
I have data (raw and clean), a plots folder, will probably add new ones as i progress with
the final project.

I am tidying the data from the raw csv files and combining them into one data frame.
Making sure that all the tree species are capitalized and all have consistent codes (Example: A. Juniper now becomes A.JUN for all)
I will be doing calculations for canopy cover percent, live basal area (lba), log volume, etc.
I have a couple figures that compare lba vs canopy cover % and mean tree height to total basal area

REVIEW- MTV
I had to download the "vegan" package, so having that written in the code is helpful when that is needed (I added in your package chunk).

I would add project background and more commentary in the file since it's a .qmd. 

You have a lot of data sheets, maybe explain what each one was collecting/sampling and what you are getting from them in each step.

I explained my selections as I moved through my code in order to justify certain decisions and keep track of what lessons are cited. Can make code easier to follow.
Coming in as an outsider of your project, more detail would be helpful in the decision making for your code choices.
Ex: First, I used "pivot_longer" from Week 6- Tidy Data to turn my acoustic data from a pivot table into one data frame with columns having titles and rows having unique observations.

"ground" datasheet: remove last 3 columns

#4. you had new plot codes that we didn't go over in class, explain what they are, why you chose them, and what they are intended to show or how to read them.

#5 Be careful with file naming... having two plots with very similar names may cause confusion or mis-uploading wrong figure to wrong place.

#6 Still not sure what's being done or why, more detail/background is needed.

#7. Relationships Between Covariates
Rename: "Plotting Relationships Between Covariates"- consider more descriptions in titles to show what you are doing or what your result will be