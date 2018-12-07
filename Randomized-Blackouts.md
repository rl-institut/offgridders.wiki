For many countries, The World Bank provides the average monthly blackout frequency and duration in it's online data source (1). It has to be mentioned, that the enterprises surveyed may, due to their here assumed aggregated location in cities, have a better grid reliability than the average off-grid consumer. Still, the global data availability encourages to use both values as input parameters characterizing blackout behaviour of unreliable in subsequent simulations and optimizations.

Grid availability plays a role when analyzing the performance of an off-grid micro interconnecting to a national grid as well as during optimization of a grid-tied micro grid intended to increase local supply reliability.

# Randomizing blackout events

To enable the recalculation of a set of experiments, all grid availability time series are saved to an csv-file. Enabeling the option _restore_blackouts_if_existant_ will load previously generated series. 

**Currently this is performed lazily**, meaning that if the number of column heads of the data frame that reloaded the csv values equals the number of blackout events due to the sensitivity bounds defined in the current simulation, the tool assumes that the loaded grid availabilities fit the simulation. If, however, a blackout experiment can not be red from the data frame through its name (column header), the tool will abort the simulation.

=> Analyze performance of grid extension WITHOUT local generation/storage, but keep in mind that allowed shortage has to be >0 to allow blackouts

=> If allowing blackouts, its variable costs have to be substracted from the annuity calculated in the optimization to allow calculation!!

(1) The World Bank (2018): http://www.enterprisesurveys.org/data/exploretopics/infrastructure