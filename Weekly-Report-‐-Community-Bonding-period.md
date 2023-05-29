# Tasks completed

1. This wiki was set up to track the project's progress over the summer.



2. Discussions were held with the project mentor (Dr Patrick Peplowski), and other community members.
> 2.1. These discussions involved:



>> 2.1.1.  A review of the test completed during the application period.

>> 2.1.2.  An overview of the scope and objectives of the project.

>> 2.1.3.  Introduction to the Mineralogy of the Moon and the Lunar Missions.

>> 2.1.4.  Introduction to the Lunar Prospector (LP) and an overview of its instruments.

>> 2.1.5.  Introduction to the LP's Gamma Ray Spectrometer (GRS) and the pre-processing steps.


> 2.2. Based on the aforementioned discussions, errors in the pre-processing during the test were identified and corrected.

>> 2.2.1. This involved correcting the data using the dead time of the sensor.

>> 2.2.2. Time-based normalizations and interpretation of the summed spectra on a logarithmic scale were identified.


>> 2.2.3. Three notebooks were created to generate the corrected dataset:

>>> 2.2.3.1. [Retrieving the GRS spectra from PDS](https://github.com/sdhoundiyal/Ml4Sci_GRS_abundance_estimation/blob/main/Notebooks/Data_retrieval_and_Dataset_creation/SaveRegionWiseSpectra.ipynb).

>>> 2.2.3.2. [Generate the dataset (as a dataframe) using the retrieved spectra and elemental abundances](https://github.com/sdhoundiyal/Ml4Sci_GRS_abundance_estimation/blob/main/Notebooks/Data_retrieval_and_Dataset_creation/GenerateElementalDataset.ipynb)

>>> 2.2.3.3. [Plotting sample spectra from the dataset.](https://github.com/sdhoundiyal/Ml4Sci_GRS_abundance_estimation/blob/main/Notebooks/Data_retrieval_and_Dataset_creation/plotting%20examples.ipynb)



3. [This dataset](https://github.com/sdhoundiyal/Ml4Sci_GRS_abundance_estimation/blob/main/Dataset/GRSFiveDegreeSectionDataset.pkl) was created based using the above code, based on the above discussion.


# Goals for the upcoming week

1. Initial experiments with single-task CNNs are to be conducted.

2. The results from the above experiments are to be analysed and discussed with the mentors.

3. Experiments with spectra collected at ~30km altitude, and analysis of wether it can be used to supplement the data.


# Issues, if any:-

Currently, there are no issues.