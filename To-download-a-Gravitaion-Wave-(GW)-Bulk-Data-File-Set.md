To download a Gravitational Wave (GW) Bulk Data file set:
1. Visit [https://www.gw-openscience.org/tutorial01/](https://www.gw-openscience.org/tutorial01/) for more background information on GWOSC Timelines and when data is available to the public.
1. Using the example of downloading S5 Data Release (5th science run)
1. Visit https://www.gw-openscience.org/data/ 
1. You will see a list of options:
1. Data for Events and Catalogs – This is where you can browse and search for data sets
1. Large Data Sets for High Performance Computing – This is where you can download large data sets to analyze using computer clusters 
1. Note: This is not for use on personal computers
1. O1, O2, S5, and S6 Data Release – This is where you will download Data and its corresponding Documents and Timeline
1.  Science Mode Times for LIGO/Virgo/GEO Network – This only has Timeline information 
1. Note: This link currently doesn’t work
1. LSC Publications – Corresponding publications on data sets
1. Find S5 Data Release. There are two ways to download data:
1. Select the Data icon
1.  At “Next choose your gravitational wave detector:” select “H1”
1. H1 refers to Hanford One detector
1. Then enter dates 2005-11-01 and 2005-12-01 into “Start Time” and “End Time” respectively
1. Note where it says “OK”. This is telling you that the data is available for the specified time frame. As an experiment, enter 1970-11-01 and notice the change. “OK” should change to “GPS time must be positive”. Now let’s change 1970 back to 2005.
1. At “Choose your output format:”, “Time series data in HDF5 and Frame files” has already been selected. Click Continue on the next line.
1. A new page will open and will list general information about your dataset and a list of datasets that look like what’s shown below:

1. General information that’s written under Archive the sample list shares:
1.  The corresponding science (S) run
1. Chosen GPS time frame
1. The detector (H1) in this case
1. The total time period in seconds (4096 seconds in this case) and the frequency the strain data was taken (16kHz or downsampled to 4 kHz)
1. The file size unit
1. And a brief explanation of each column
1. The sample list above shares the information below:
1.  Timeline – the GPS of each dataset
1. UTC – the converted date and time from GPS to UTC
1.  Mbytes – file size of each sample dataset
1. Frame – 
1. Percent – the percent of the 4096 that each file that has science mode data
1. To download, find 81511200, and click “HDF5” to download. Store in a place that is easily accessible on your computer
