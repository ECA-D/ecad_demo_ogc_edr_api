# ECA&D OGC EDR API MyBinder tutorial

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/ECA-D/ecad_rodeo_demo/main?urlpath=%2Fdoc%2Ftree%2F0_getting_started.ipynb)
[![Test notebooks](https://github.com/ECA-D/ecad_rodeo_demo/actions/workflows/notebooks.yml/badge.svg)](https://github.com/ECA-D/ecad_rodeo_demo/actions/workflows/notebooks.yml)

## Start here

Work in [`0_getting_started.ipynb`](0_getting_started.ipynb) for the hands-on tutorial. Run it from top to bottom, then change `collection` in **Setup** from `ecad-nonblended` to `ecad-blended` and run the same station, bounding-box, and NetCDF examples again. The final example compares both collections for the same station.

[Open the hands-on tutorial on MyBinder](https://mybinder.org/v2/gh/ECA-D/ecad_rodeo_demo/main?urlpath=%2Fdoc%2Ftree%2F0_getting_started.ipynb)

## Follow-up notebooks

After the hands-on tutorial, explore how to discover and query non-blended data, then see how blended series are built and compare the collections across a region. Each notebook also runs independently.

| What you want to do | Notebook | What you will work through |
| --- | --- | --- |
| Discover API parameters and interpret non-blended data | [`1_nonblended_api_discovery.ipynb`](1_nonblended_api_discovery.ipynb) | Use the collection metadata and OpenAPI to build a small query, read CoverageJSON and quality flags, and inspect API errors. [Open on MyBinder](https://mybinder.org/v2/gh/ECA-D/ecad_rodeo_demo/main?urlpath=%2Fdoc%2Ftree%2F1_nonblended_api_discovery.ipynb) |
| Trace how a blended series is built | [`2_blended_series_and_lineage.ipynb`](2_blended_series_and_lineage.ipynb) | Find a station with verbose metadata, match contributing sources to the De Kooy precipitation series, and inspect a synoptic extension at Lauwersoog. [Open on MyBinder](https://mybinder.org/v2/gh/ECA-D/ecad_rodeo_demo/main?urlpath=%2Fdoc%2Ftree%2F2_blended_series_and_lineage.ipynb) |
| Query and map a region | [`3_regional_queries.ipynb`](3_regional_queries.ipynb) | Find stations, query an illustrative Rhine-area polygon, and compare station coverage and provider lineage across both collections. [Open on MyBinder](https://mybinder.org/v2/gh/ECA-D/ecad_rodeo_demo/main?urlpath=%2Fdoc%2Ftree%2F3_regional_queries.ipynb) |

## What Is MyBinder?

MyBinder is a free service that turns a GitHub repository into a temporary interactive computing environment in the browser. You do not need to install Python, Jupyter, or any packages on your own computer.

When you click the MyBinder badge, MyBinder will:

1. Read this repository.
2. Install the Python packages listed in `requirements.txt`.
3. Start a Jupyter notebook session in your browser.
4. Open the tutorial notebook so you can run the examples cell by cell.

A notebook is an interactive document that mixes explanation text, Python code, and output such as tables or plots. To run a code cell, select it and press `Shift + Enter`, or use the run button in the notebook toolbar.

The examples print request URLs in the cell output so you can inspect the endpoint and query parameters or try the request in a browser. Repeated requests in the historical polygon comparison share the same pattern and print one example URL.

The MyBinder session is temporary. Any files created during the session, such as downloaded NetCDF files, may disappear when the session stops. If you want to keep results, download them from the notebook session before closing it.

## Project Context

The examples use the ECA&D non-blended and blended collections exposed through the EUMETNET Climate Observations API:

https://api.meteogate.eu/eu-eumetnet-climate-observations/v1

ECA&D contains European meteorological observations. The non-blended collection contains station series as provided by the data participants. The blended collection fills gaps with observations from nearby stations and can extend recent series with synoptic data. More information about ECA&D is available at:

https://www.ecad.eu

Technical API documentation, examples, and settings are available from the API documentation page:

https://api.meteogate.eu/eu-eumetnet-climate-observations/v1/docs

## Observation end times

Both ECA&D collections on MeteoGate label observations by the **end of the observation interval in UTC**. A midnight-to-midnight daily total stamped `2026-01-02T00:00:00Z` covers January 1. The archive at ecad.eu dates observations by the start of the interval. MeteoGate’s collection metadata attributes its end-time convention to the MetOcean EDR profile. OGC API – EDR defines how to filter observations with `datetime`. [ECA&D collection metadata](https://api.meteogate.eu/eu-eumetnet-climate-observations/v1/collections/ecad-nonblended) · [OGC API – EDR](https://docs.ogc.org/is/19-086r9/19-086r9.html)

Daily observations can use different measurement windows. Check the parameter `description` for non-blended data. For blended data such as `rr`, check the contributing source’s parameter `description` in the verbose provider lineage for the date you are using. The [non-blended notebook](1_nonblended_api_discovery.ipynb#Read-daily-aggregation-windows) and [blended lineage notebook](2_blended_series_and_lineage.ipynb#Read-aggregation-windows-in-the-lineage) show where to find these descriptions.

## Station provider details

Add `verbose=true` to `/collections/{collection_id}/locations` for either `ecad-nonblended` or `ecad-blended` to include `properties.provider` in each station feature. The default response contains station metadata such as name, coordinates, and elevation. The verbose response adds the providers, variables, and time ranges for each station. For blended series, it also identifies the source stations and synoptic messages that contribute to the series.

Use `bbox` or `country_code` to keep verbose responses small. For example, `/collections/ecad-nonblended/locations?country_code=NL&verbose=true` requests provider details for stations in the Netherlands.

## Keeping the Tutorial Working

The Python package versions in `requirements.txt` are pinned. This helps MyBinder and GitHub Actions build the same environment each time, instead of silently picking newer package versions that may behave differently.

The repository also includes a GitHub Actions workflow that runs the notebooks:

- on pull requests
- on pushes to `main`
- every Monday at 06:00 UTC
- manually, through the GitHub Actions tab

The workflow installs the packages from `requirements.txt` and executes all four notebooks with `jupyter nbconvert`.

Because these notebooks call a live API, a failing scheduled run can mean either the notebook broke or the remote service was temporarily unavailable. If a scheduled run fails, first re-run the workflow once from GitHub Actions before changing the notebooks.
