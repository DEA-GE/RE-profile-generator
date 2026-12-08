# Renewable energy profile generator

This tool creates hourly wind and solar generation profiles from weather
data using [atlite](https://atlite.readthedocs.io/) and [Renewables.ninja API](https://www.renewables.ninja/). The tool is inspired by and partly based on the tool [res-profiles](https://github.com/GreenDealUkraina/res-profiles).

## Setup
If you have no python setup yet, follow the instructions under "Prerequisites" [here](https://lava-tool.readthedocs.io/en/latest/home/getting_started/) in order to install conda, VSCode and Git. You can also follow this [video tutorial](https://vimeo.com/1246293170/0f5bd74308?share=copy).

If you have a working Python Setup, create and activate the Conda environment from the repository root:

```terminal
conda env create -f env.yaml
```

```terminal
conda activate re-profiles
```

To access the weather data you need have access to the data providers via APIs:
- via atlite from Earth Data Hub or Copernicus, follow the instructions [here](https://atlite.readthedocs.io/en/master/installation.html#:~:text=Earth%20Data%20Hub%20(recommended)) to obtain your API key.
- [Renewables.ninja](https://www.renewables.ninja/): create an account on renewables.ninja, go to your profile and copy the API Token. Create `REninjaAPI.yaml` in
the repository root and paste your API token in the structure: `token: YOUR_RENEWABLES_NINJA_TOKEN`

Copy `config_template.yaml` and rename the copy to **`config.yaml`**. You can now immediately run an example for 2 hypothetical windfarms in Denmark using the default settings.


## Run
### Configuration
The tool reads a .geojson file with polygons for renewable energy areas from the input folder (see example `windfarmsDNK.geojson`). Every area should have a name. If wind profiles are generated, it is handy to also have the hub height and turbines model in the attribute table of the polygon file. All turbine models available in atlite and REninja can be selected. For REninja turbines see `input/ninja_turbines_power.csv`.

Edit `config.yaml` for the study region, weather-data period, input shapes,
and technologies to process. Set `timeseries.start` and `timeseries.end` as
`YYYY-MM-DD` dates; both dates are included, and the same period is used for the
weather data download (cutout). The cutout file name contains the year if the
period is a full calendar year (Jan 1 to Dec 31), otherwise the start and end
dates. The polygons file must be available at the configured
`shapes_filepath`, and `shapes_name_column` must name its area identifier
column. Configure any credentials required by the selected atlite weather-data
modules before downloading a cutout.

Select the technologies to be processed (onwind, offwind, windspeeds, solar) in `technologies.enable` in the config file. If the list is empty, `python timeseries.py` only downloads the configured cutout and exits without generating profiles.


### Weather data sources and workflow overview

| Workflow | Wind weather data | Solar weather data | Wind power curves |
|---|---|---|---|
| **atlite** | ERA5 or corrected ERA5 | ERA5, corrected ERA5, or SARAH (globally) | [atlite](https://github.com/PyPSA/atlite/tree/master/atlite/resources/windturbine) and [Renewables.ninja](https://github.com/DEA-GE/RE-profile-generator/blob/main/input_data/ninja_turbines_power.csv) |
| **REninja** | MERRA-2 (corrected for Europe) | MERRA-2 or SARAH (Europe only) | [Renewables.ninja](https://github.com/DEA-GE/RE-profile-generator/blob/main/input_data/ninja_turbines_power.csv) only |


### Data via atlite

Run from the repository root:

```terminal
python timeseries.py
```

If the weather cutout for the configured region and period does not exist yet
under `cutouts/`, it is downloaded first. Profiles are then computed from that
cutout and the configured shape file. An existing cutout is reused as is, so
delete it if you change the study area or `cutout_features`.

For solar, `technologies.solar.resource.dc_ac_ratio` can be a positive number
applied to every region, or the name of a shapes-file column containing a
positive numeric ratio for each region. Missing or invalid column values are
errors. Set it to `null` or omit it to retain atlite's default DC-normalized
output. With a ratio, atlite clips each grid cell at its inverter capacity
before aggregation and returns profiles per unit of AC capacity. This setting
applies only to the atlite workflow, not Renewables.ninja.

For per-region solar settings in atlite, set `tracking: tracking` to read the
`tracking` column. A fixed mode (`horizontal`, `tilted_horizontal`, `vertical`,
or `dual`) applies to all regions; `null` or `fixed` means no tracking. In the
column, `null` also means fixed. For fixed panel orientation, for example:

```yaml
orientation:
    slope: slope
    azimuth: 180
```

Here `slope` reads the `slope` shapes column while the numeric azimuth applies
to all regions; use `azimuth: azimuth` to read the `azimuth` column. Both
angles are in degrees and azimuth is clockwise from north. Alternatively,
keep `orientation: latitude_optimal`. Missing columns or invalid values are
errors. These per-region settings apply only to atlite.


### Data via REninja

```terminal
python reninja.py
```

### Accessible data
<img width="3063" height="1556" alt="REprofileGenerator_dataOverview" src="https://github.com/user-attachments/assets/6a901e8b-49e0-4af9-9f22-86f2c1922f96" />


## Results

Results are written to `output/`. The atlite workflow writes one CSV per enabled
technology (`<technology>_<period>_<region>.csv`, period as in the cutout name) and a text file recording the
technology configuration and source files. Wind technology CSVs include
`uncorrected` or `corrected` after the technology name, according to
`technologies.wind_speed_variable`. Atlite solar CSVs have a third header row
with tracking mode and DC/AC ratio for each region, for example `fixed (1.2)`.
The ratio is `null` when not configured. The fourth row gives the configured
orientation, for example `slope 35.0 azim 180.0` or `latitude_optimal`. For
trackers, these are the orientation inputs, not time-varying panel angles.
Renewables.ninja solar filenames continue to include the tracking mode.

## Notes

- [Cutout Web Viewer](https://jome1.github.io/ERA5_webapp/) for inspecting cutouts from atlite
- [Time Series Explorer](https://www.unditas.com/) for inspecting RE profiles (.csv files)
- [Pan-European Climate Database (PECD)](https://cds.climate.copernicus.eu/datasets/sis-energy-pecd?tab=download) for Europe + MA, DZ, TN, LY, EG, JO, IL, PS, LE, SY, CY, TR
