# Anqa

Anqa is a data standard for machine learning datasets with time-frequency annotated wildlife sound files. An example can be found [here](https://www.kaggle.com/datasets/ollypowell/nz-wild-sound).  

The goal for this project is to encourage regional institutions to produce and share strongly labelled regional datasets, to a common intermediate form, enabling better regional models, time-frequency box use throughout the training code-base, and local capacity building.

The long-term data storage can still be according to the needs of individual annotation tools/projects/IT infrastructure, (for example in a database, or in a `.json` like format) but then converted to Anqa as part of an extraction pipeline.

## Principles

* **Tabular** annotation format
* **Metadata first** - One row per audio file, including lat, long in WGS84 coordinates and a date-time stamp in ISO 8601.  The metadata should follow any files subsequently derived from the source files.
* **Labels stored in a separate file**, with one row per label, with a many to one relationship with the metadata file, matching by relative file name.
* **e-bird** labels for birds, defaulting to **inaturalist** codes where no e-bird label is available
* **Every animal** sound (plus any other class that may be useful) must get a time-frequency box.  Where the species can not be identified, fall back to a higher taxonomic order.  For example insects should use 47158.  Where no inaturalist code exists fall back to lower case in English.  eg 'chainsaw', 'helicopter', 'boat', 'vehicle'.
* **A single naming schema** for every region, matching the above codes to what ever local scheme is to be used, plus the scientific name
* **An 'unknown' label** for any wildlife sound that can not be identified.
* **Original source filename**, start-stop time within, and sampling rate are tracked through subsequent chunking or resampling
* **Modularity** - It should be possible to merge any two datasets programatically, whilst keeping the above properties
* **Open Source** Either CC-BY-4.0 or CDLA-Permissive-2.0 licence, where no licence already exists for a given row-item in the metadata

Whilst open-sourcing the training data, regional institutions should also be encouraged to make careful use of their date-time-location metadata to create and hold back independent test sets for model selection and calibration.

<img src=".//images/regional_datasets_models.svg" width="900">

## Motivation

This work has come out of development of the [*Kaytoo*](https://github.com/Wologman/Kaytoo) model for the Department of Conservation (New Zealand).  The source data for that project came in multiple formats, from various groups over 16 years.  Most most of the data could not be used at all, whilst the rest was initially converted to the format used for BirdCLEF.  The BirdCLEF format labels presence/absence of species for arbitrary length sound crops.  The model predictions for BirdCLEF models are segment level (5-second) multi-label presence-absence.

Without annotations the Xeno-Canto and Inaturalist arbitrary length formats have a number of shortcomings: 

* It is inefficient trying to deliver any continuous improvement to the training dataset by reviewing the short crops.  It is much faster the reviewer to look at a fixed length (1-minute) soundscape with a suitable visualisation tool, and confirm or edit multiple annotations.  If short crops are needed for model training they can easily be extracted programatically.

* It is hard to build strong models from training on the inherently weak-labelling in the Xeno-Canto data.  A large proportion of this data contains false negatives, whilst the training routine has no way to ensure sub-sampling contains sound the expected classes, leading to false positives during training.

On the model output side, uncalibrated segment-level predictions also have some major challenges:

* They are hard to interpret, or compare to annotated data without first applying a binary threshold in some form. 

* Any choice of that threshold strongly effects any metrics of abundance of interest to monitoring studies.

* Whilst the model quality (as measured by metrics like average precision, or ROC-AUC) for a given location may be consistent, the scale may not be.  For example a recorder in a windy location could produce a very different distribution to one placed in a sheltered position.  If the two were compared directly with the same threshold and no scaling for background noise, the result could be meaningless.

With a suitable workflow a small portion of the monitoring data can be sub-sampled & manually labelled.  Then we can fairly scale either the prediction scores themselves (for example with [temperature scaling](https://scikit-learn.org/stable/modules/calibration.html#temperature-scaling) or [Platt scaling](https://en.wikipedia.org/wiki/Platt_scaling)), or adjust the binary thresholds on a per-class basis. Potentially better, we could use the sub-sampled data to train small regression models on top of our original generalising deep learning model, with cross-validation to estimate uncertainty.

The value-proposition here is for all training and calibration datasets to be made in a single unified form: Fully labelled 1-minute time-frequency boxes.  The metadata is used to create two independent splits:

* Training data added to the existing pool and is shared openly to enable open efforts to build strong models.
* The callibration & test datasets are kept private so those instiutions retain the ability to fairly compare and calibrate future models.

As models get better at generalising over time, and the size and coverage of the calibration datasets grow, as does the strength of the training data. Eventually the need for sub-sampling & manually labelling diminishes.

## Proposed Columns

This is still work-in progress, but for now the columns in use are derived from those used in the Raven .selections.txt tables, as well as the BirdCLEF metadata files.  Additional columns have been added, for example to identify what reviewing (if any) has taken place, or if detection models were used to assist the labelling.

For the `metadata.parquet` file the meaning of the fields is described in more detail below:

| Field | Value | Data Type | Discription
|---|---|---|---|
| filename | 20190831_074504_from_0.flac | string | Filepath relative to the top level `audio` folder |
| collection | NPCP | string | Short name identifying a project or source the data came from |
| primary_label | riflem1 | string |(Optional) As with Xeno-canto format, the most prominent bird in the sample |
| secondary_labels | [nezbel1] | [list-string] | As with Xeno-canto format, less prominent birds |
| url |https://example.com | string | Any public repository that can link to this exact sample |
| latitude | -41.32 | float  |  Latitude of the recording in WGS84 (EPSG:4326)
| longitude | 173.29 | float |  Longitude of the recording in WGS84 (EPSG:4326)
| author | Mr Bigglesworth |  string |  Name of the original annotator |
| licence | CC-BY-4.0 | string |  Licence, ideally CC BY 4.0  |
| recorded_on | 2022-10-22 07:45:04 |  string  |  Recording date-time in ISO 8601
| reviewed_on | 2023-10-22 |  string  |  Last time the file was reviewed (or originally labelled). Date-time in ISO 8601
| source_filename | 20190831_074504.wav | string  |  Relative filepath of the original recording
| source_sr_khz | 32 | float | Original source sampling rate
| source_start_s | 0 | float | Start time for this sample relative to source recording start
| source_end_s | 60 | float | End time for this sample relative to source recording start
| source_device | AR4 | string  |  Individual device unique ID if avaliable, otherwise model name
| models_used | BirdNet v3.0 |  string | List any ML models used to label or assist with labelling this sample  
| guano |   |  string | (Optional) metadata coming from sources that use the GUANO format 

<br>

For the `annotations.parquet`:


| Field | Value | Data Type | Discription
|---|---|---|---|
| Filename | 20190831_074504_from_0.flac  | string | Filepath relative to the top level `audio` folder |
|Start Time (s) |  4.3 | float |  Start of bounding box relative to start of sample
| End Time (s) | 8.2 |  float |  End of bounding box relative to start of sample
| Low Freq (Hz) | 9728  |  float |  Bottom of bounding box in Hz
| High Freq (Hz) | 11184 | float |  Top of bounding box in Hz
| Label | riflem1 | string | eBird, with fallbacks as described above
| Type | song  | string |  Any of: {call, song, alarm, duet, begging, flight call, echolocation, other} or leave empty
| Sex | m  |  string  |  Any of: {m, f} or leave empty
| Score |  0.7  | float |  Confidence of the annotation label between 0 and 1
| Life Stage |  juvenile | string |  Any of: {juvenile, adault} or leave empty
| Indv ID |  some_uid  | string  |  A unique identfier for an individual animal
| Delta Time (s) | float |  3.9  |  Derived from End Time (s) - Start Time (s)
| Delta Freq (Hz) | float | 1456  |  Derived from High Freq (Hz) - End Time (Hz)
| Avg Power Density (dB FS/Hz) |  float |  -60.4 |  Calculated from STFT for values within the bounding box