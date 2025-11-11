# **City of Toronto Parks & Recreation Analysis**

This project performs a spatial analysis of parks and recreation data from the City of Toronto to uncover insights into service equity. It uses neighborhood-level demographic data to build a **Composite Equity Index** and identifies clusters of high-need areas.

The primary analysis is contained in the City\_of\_Toronto\_Parks\_recrational\_analysis.ipynb Jupyter Notebook.

## **Project Goal**

The main objective of this analysis is to assess the equity of recreational facility distribution in Toronto. It aims to:

1. Create a "Composite Equity Index" to quantify neighborhood-level need.  
2. Analyze the spatial distribution of this equity index.  
3. Identify if neighborhoods with similar equity scores (high-need or low-need) tend to cluster together using spatial autocorrelation (Moran's I).  
4. Visualize these findings on a choropleth map and identify priority neighborhoods.

## **Data Source**

The data used in this analysis is from the **City of Toronto's Open Data Portal**, loaded via the portal's DataStore API.

* **Recreational Facilities**: Locations and types of facilities.  
* **Neighbourhoods**: Geographic boundaries for Toronto's 158 neighborhoods.  
* **Neighbourhood Profiles**: Demographic data (e.g., income, population) used to build the equity index.

*(Note: An attempt to load program data was unsuccessful as the source URL provided HTML, not a CSV.)*

## **Libraries Used**

This project uses the following core Python libraries:

* **Pandas**: For data loading, manipulation, and cleaning.  
* **GeoPandas**: For spatial data operations, merging, and analysis.  
* **Matplotlib / Seaborn**: For data visualization (bar charts, choropleth maps).  
* **pysal / esda**: For spatial statistical analysis, specifically calculating Global Moran's I for spatial autocorrelation.

## **Analysis Highlights**

This analysis answers several key questions:

1. **How is equity distributed?** A Composite Equity Index was created and mapped, showing the spatial layout of need.  
2. **Are high-need areas clustered?** Yes. A statistically significant positive spatial autocorrelation was found (Global Moran's I \= 0.1454, p-value \= 0.0009), indicating that neighborhoods with similar equity scores tend to cluster together.  
3. **Where are the priority areas?** A choropleth map visualizes the equity index, and a bar chart identifies the top 10 priority neighborhoods based on their high-need score.

## **File Structure**

.  
├── City\_of\_Toronto\_Parks\_recrational\_analysis.ipynb   \# Main Jupyter Notebook for analysis  
└── README.md                                        \# This readme file

## **How to Run**

1. **Clone the repository:**  
   git clone \[https://github.com/ajaykumar8/CITY\_OF\_TORONTO\_RECREATIONAL\_ANALYSIS.git\](https://github.com/ajaykumar8/CITY\_OF\_TORONTO\_RECREATIONAL\_ANALYSIS.git)  
   cd CITY\_OF\_TORONTO\_RECREATIONAL\_ANALYSIS

2. **Install the required libraries:**  
   pip install pandas geopandas matplotlib seaborn pysal

3. **Run the analysis:**  
   * Launch Jupyter Notebook:  
     jupyter notebook

   * Open City\_of\_Toronto\_Parks\_recrational\_analysis.ipynb in your browser and run the cells.