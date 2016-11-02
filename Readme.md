This repository includes R scripts for a Shiny app that compares analysis objects created by two analysts for the purpose of replication. The three scripts in this repository can be used to launch the Shiny R app within RStudio.

**Description of scripts**
* **simulate.R**: This script creates an example dataset that could be analyzed by two hypothetical analysts (A and B). It saves two sets of objects and intentionally includes an "error" in Analyst B's data cleaning process so that the analyses are not fully replicated. 
* **global.R**: This script is read into the Shiny app every time it is run, so all preamble code can be included here. In this example, it the script reads in the objects created by both analysts, creates variables that describe features of the objects (e.g., variables denoting outcome and whether the analysis was adjusted or not), takes the difference of the objects, and saves a data frame with a row for each object and columns for each object's features in a format ready to read into the Shiny app. 

**Required object features**
* Objects replicated must have the same root name (e.g., "prop.y") with a suffix for each analyst (e.g., "prop.y_A" for Analyst A and "prop.y_B" for Analyst B)
