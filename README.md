# cooling-rate-ajverdugo
Demo repository MASE 6363 Fall 2026
# Thermal Analysis

This Python code processes thermal-camera CSV files and analyzes the
cooling behavior of a DED printed cube.

## What the code does

1.  Loads experiment settings from `config.json` and checks them using
    `config.schema.json`.
2.  Reads and sorts the thermal CSV files.
3.  Selects frames according to the settings in the configuration file.
4.  Detects the front face of the sample and rectifies the thermal
    images.
5.  Calculates temperature changes, cooling rates, and second
    derivatives over time.
6.  Analyzes temperature gradients and cooling rates across the sample.
7.  Compares the cooling behavior of four regions: core, top edge, base,
    and top corners.
8.  Displays the thermal images as a video or individual pictures.

## Requirements

Install the required Python packages:

``` bash
pip install numpy pandas matplotlib opencv-python scipy jsonschema ipython
```

## Project files

The project should include:

-   The Python analysis script
-   `config.json`
-   `config.schema.json`
-   A folder containing the thermal CSV files

## Input data

Each CSV file must contain a 2D temperature matrix without column
headers. The files are sorted by filename in numerical order.

The code generates timestamps based on the file order and `frame_step`.
This assumes that one CSV file corresponds to one second of acquisition.

## Configuration

Edit `config.json` to set:

-   `folder_path`: folder containing the CSV files
-   `seconds_to_load`: maximum number of files to load
-   `frame_step`: interval used to select frames
-   `delimiter`: CSV delimiter
-   `physical_height_mm`: physical height represented by the rectified
    image
-   `display_mode`: `"video"` or `"picture"`
-   `colormap`: thermal image color map
-   `temp_min` and `temp_max`: temperature display limits; use `null`
    for automatic limits

The configuration must follow the structure defined in
`config.schema.json`.

## Main analysis functions

-   `load_config()`: loads and validates the experiment settings.
-   `load_thermal_frames()`: reads the CSV files and creates the thermal
    frame array and timestamps.
-   `get_front_face_transform()`: detects the sample front face and
    calculates the perspective transformation.
-   `analyze_cooling_derivatives()`: calculates temperature derivatives
    and cooling rates over time.
-   `analyze_spatial_and_zones()`: calculates spatial temperature
    gradients and compares cooling rates across the selected regions.
-   `show_as_video()` and `show_as_pictures()`: display the processed
    thermal images.

## Running the code

1.  Install the required packages.
2.  Check the paths and settings in `config.json`.
3.  Make sure `config.schema.json` is available.
4.  Run the script:

``` bash
python Verdugo_Ana_Final_Project.ipynb
```

## Outputs

-   `derivative results.png`: plot of average temperature, cooling rate,
    second derivative, and a cooling-rate map.
-   Spatial-analysis dashboard: plots of temperature profiles, thermal
    gradients, and zone cooling behavior.
-   Thermal image sequence: displayed as a video or individual pictures.
