Are 311 Requests Resolved Equally Fast Across Chicago Neighborhoods?

Website: https://a-med24.github.io/PA446-Final/ 

Research question

Are 311 requests resolved equally fast across Chicago's 77 community areas?

Data sources
Chicago 311 Service Requests, Chicago Data Portal (v6vf-nfxy)	Pothole, street light, and abandoned vehicle requests created June–August 2025	API: httr::GET() + jsonlite::fromJSON()
American Community Survey 2019–2023 (5-year) Population, households without internet, and limited-English households by ZIP code	Census API: tidycensus::get_acs()

The analysis covers June–August 2025

Setup
Install R, RStudio, and the packages:
r
install.packages(c("tidyverse", "janitor", "httr", "jsonlite", "tidycensus",
                   "rpart", "rpart.plot", "knitr", "rmarkdown"))
                   
Get a free Census API key at https://api.census.gov/data/key_signup.html and register it in the R console.

r
tidycensus::census_api_key("YOUR_KEY", install = TRUE)
Quarto is needed to build the website.

Run order
1	Knit report.Rmd in RStudio	
2	Run quarto render in RStudio Terminal

The 311 data used in this project is saved in data/raw/data311.csv.

Repository structure
├── report.Rmd                     # full report
├── report.html                    # knitted report
├── index.qmd                      # website version of the report
├── _quarto.yml                    # website settings
├── docs/                          # rendered website
├── data/
│   ├── raw/data311.csv            # 311 data
│   └── processed/data311_clean.csv  # cleaned data
└── README.md

# AI Usage
I utilized Claude to fix errors and correct any grammar issues. I had difficulty accessing the 311 data and it helped find the correct link. I initially thought my code was incorrect. I also double checked whether or not my decision trees seemed to make sense as I wasn't confident with the short-turnaround ones. I also used Claude to aid in a template for the code, mostly to help me section things with the names as at that time I needed something to help me get started and to continue as a guide. 
