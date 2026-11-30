# Susceptibility
# Flood Susceptibility Mapping Tool

This tool was developed as part of my thesis. It uses geospatial data and machine learning to map areas that are more likely to flood. The same workflow was applied to the Evros and Pineios river basins using a separate dataset for each study area.


## Repository files

- `main.ipynb` contains the settings and runs the analysis.
- `functions/` contains the Python functions used by the notebook.
- `input/` is where the input files go.
- `output/` is where the results are saved.


## Installation

Run the following commands in a terminal from the folder that contains `main.ipynb`.

```bash
python -m pip install -r requirements.txt
python -m pip install "dask[dataframe]"
jupyter notebook
```

Dask is used to turn the raster values into a table. If `dask[dataframe]` is already listed in `requirements.txt`, the separate install command can be skipped.


## Input data

The datasets used in the thesis are not included. Place the study area boundary, recorded flood points and factor files in `input/`.

- `area_shp` is the path to the study area boundary.
- `disaster_shp` is the path to the recorded flood points. The example uses `floods.shp`.
- `factors` lists each factor's input file, name, resampling method, optional method for filling missing values, and output path. The example uses GeoTIFF (`.tif`) and NetCDF (`.nc`) files.
- `reference_grid_tif` sets the grid for the other rasters. List the reference raster first in `factors`, using the filename without its extension as the factor name. The example uses `Landuse` for `Landuse.tif`.

All geospatial inputs need a defined coordinate reference system (CRS). The current workflow expects the reference raster to use `EPSG:4326`. Keep the `.shp`, `.shx`, `.dbf` and `.prj` files for each shapefile together.


### Optional shapefile conversion

A factor supplied as a shapefile can be converted to a GeoTIFF. The shapefile must have the same CRS as the reference raster. Each entry in `factors_shp` contains the source file, the output file and the attribute field to use as the raster value. The example below uses the `code` field for lithology.

```python
factors_shp = [(input / "lithology.shp", input / "lithology.tif", "code")]
```

The conversion cell creates `input/lithology.tif`, which is then read from the `factors` list. If all factor rasters are already available, skip the conversion cell.


## Running the notebook

Open `main.ipynb`, set the paths and options in the first cell, and run the cells from top to bottom.
### Flood and non-flood samples

The notebook matches each recorded flood point to the nearest raster cell with valid data. It uses the factor values from that cell and gives the sample a label of `1`.

For the non-flood class, the notebook selects cells outside the buffer zones around the flood points and labels them `0`. The `buffer_number` setting controls how far these zones extend, and `distance_min` sets the minimum distance between the selected non-flood samples. The notebook tries to select one non-flood sample for each flood sample. It may select fewer if there are not enough cells that meet the distance rules.

The notebook measures distances in metres using the coordinate system set in `crs_code_meters`. The example uses `EPSG:2100`. Keep `disaster_name` set to `"floods"` because the training split uses this column name.

The `use_dbscan` option is for grouping nearby flood points before creating the buffer zones. The `number_merge` setting controls how close the points need to be to be considered neighbours. The `random_state` setting helps reproduce the same sample selection and model tuning.


### Optional encoding

Depending on the model, some categorical factors may need one-hot encoding. Add the names of those factors to `columns_encoding`. The example includes `Landuse`, `Aspect` and `Lithology`.

One-hot encoding creates a separate column for each category, with `1` when the category is present and `0` otherwise. If one-hot encoding is not needed, leave the list empty (`columns_encoding = []`). The notebook uses the training columns for testing and map prediction as well.


### Model settings

The classifier is selected in the first cell. The `model_library` setting gives the Python module, and `model_type` gives the classifier name. The example uses `RandomForestClassifier` from `sklearn.ensemble`.

The `range_parametres` setting lists the values that Optuna can try for each hyperparameter. If a different classifier is selected, update this list to match its parameters. Set `scaling = True` if the model needs the input values to be standardized. In the Random Forest example, `scaling` is set to `False`.

The notebook uses 70% of the samples for training and 30% for testing. The proportion of flood and non-flood samples stays similar in both sets. Optuna compares the hyperparameter settings using ROC AUC and five-fold stratified cross-validation on the training set.


### Map settings and results

The `output/` folder contains the sample tables, the trained model, evaluation plots and metrics, and the Permutation Importance and SHAP results.

- `susceptibility_map.tif` is the continuous susceptibility map.
- `susceptibility_map_classified.tif` shows the susceptibility classes. The example uses `method = "Natural_Breaks"` and `number_classes = 5`. For manual classes, use `method = "manual"` and set the class limits in `classes_boundaries`.
