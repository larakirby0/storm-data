## Analysis of NOAA Extreme Weather Data

This repo contains an analysis of NOAA extreme weather data. The readable entrypoint is `main.ipynb`.

To run it yourself, you can access the StormEvent_details files from the [NOAA data source](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/). Clone this repository, create a `.env` file modeled after `.env_example`, and paste the local location of the csv after the variable `STORM_DATA_CSV`.

In this analysis, there are 4 main goals:
- [ ] Create visualizations of the data to help us notice interesting behaviors
- [ ] Train a model to predict the property damage based off of features of a given weather event
- [ ] Use an LLM  to interpret the descriptive "Event Narrative" data and implement a model that uses this interpretation as a feature
- [ ] Compare models to see if using an LLM to interpret "Event Narrative" improves our predictions