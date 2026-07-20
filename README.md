# \<yet to be published\> WRR
### \<title\>
\<author information>

## Citation
To cite this paper, please use the following citation
```
<citation>
```

## Folders
This GitHub repository contains all code used to process the raw electromyography (EMG) and kinematics data we collected, as well as all code used to analyze the processed data. The repository also includes example EMG and kinematics data from our experiment, which you can use to test the processing and analysis code.

* `figures` contains all figures published in the manuscript.
* `processing-script` contains the Python scripts used to sync EMG and kinematics data, separate them into strides, and pull out relevant metrics for each stride. By default, the processing scripts look for data in the `sample-data` folder to process.
* `sample-data` contains sample EMG and kinematics data. The `trial-information.csv` file lists trials in the folder to be processed and provides relevant processing information.
* `stats-analysis` contains the R scripts used to analyze statistical trends in the relevant metrics from each stride.

## Contributing Software
All processing of EMG and kinematics data was done in Python 3.14.6. Required packages include NumPy, SciPy, Matplotlib, and Pandas. Refer to `processing-script/requirements.txt` for full dependency and version information.

All statistical analysis of the stride metrics was done in R. Required packages include tidyverse. Refer to `stats-analysis/renv.lock` for full dependency and version information.