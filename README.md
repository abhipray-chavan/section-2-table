# Data sources for street-scale urban microclimate

Representative urban data sources discussed in the Perspective "The Advent of Multimodal AI for Street-Scale Urban Microclimate". Links were checked on 4 December 2026.


## Satellite imagery

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [Sentinel-2 MultiSpectral Instrument](https://sentiwiki.copernicus.eu/web/s2-mission) | European Space Agency for the EU Copernicus programme | 10 m (4 bands), 20 m (6 bands), 60 m (3 bands) | Land from 56°S to 82.8°N, since 2015, every 5 days at the Equator | Free and open (Copernicus Sentinel data policy) |
| [Landsat 9 Operational Land Imager 2](https://science.nasa.gov/mission/landsat-9/) | NASA and US Geological Survey | 30 m multispectral, 15 m panchromatic | Global, since September 2021, every 16 days (8 days with Landsat 8) | Free of charge |
| [PlanetScope](https://docs.planet.com/data/imagery/planetscope/) | Planet Labs (commercial) | About 3 m | Nearly all land daily, since July 2014 | Paid licence |

## Satellite land surface temperature

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [Landsat 9 Thermal Infrared Sensor 2](https://science.nasa.gov/mission/landsat-9/) | NASA and US Geological Survey | 100 m, delivered on a 30 m grid | Global, since September 2021, every 16 days (8 days with Landsat 8) | Free of charge |
| [ECOSTRESS land surface temperature (ECO_L2T_LSTE v002)](https://doi.org/10.5067/ECOSTRESS/ECO_L2T_LSTE.002) | NASA Jet Propulsion Laboratory, LP DAAC | 70 m | About 52°N to 52°S, since July 2018, varying overpass times | Free, openly shared without restriction |
| [MODIS Terra land surface temperature (MOD11A1 v061)](https://doi.org/10.5067/MODIS/MOD11A1.061) | NASA, LP DAAC | 1 km, daily | Global, February 2000 to 1 December 2026 (Terra acquisitions ended) | Free, openly shared without restriction |
| [HotSat thermal imagery](https://www.satellitevu.com/) | Satellite Vu (commercial) | Up to 3.5 m, day and night | Tasked worldwide, since 2026 | Paid licence |

## Laser scans (LiDAR)

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [National LIDAR Programme](https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme) | Environment Agency, England | 1 m elevation grids and point cloud | All of England, first full survey 2017 to 2023 | Open Government Licence v3.0 |
| [Actueel Hoogtebestand Nederland (AHN)](https://www.ahn.nl/) | AHN programme, Netherlands | About 10 to 14 points per m² (AHN4) | Netherlands, AHN6 released in parts since October 2025 | Open data |
| [PNOA-LiDAR](https://pnoa.ign.es/pnoa-lidar) | Instituto Geográfico Nacional, Spain | 0.5 to 5 points per m², depending on survey | All of Spain, three national surveys from 2009 to 2025 | Free, compatible with CC BY 4.0 |

## Drone surveys

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [Thermal Bridges on Building Rooftops raw images](https://doi.org/10.5281/zenodo.7360996) | Karlsruhe Institute of Technology | 2,848 thermal and 2,848 colour drone images | Karlsruhe city centre, Germany | CC BY 4.0 |
| [Thermal images of multi-family buildings](https://doi.org/10.5281/zenodo.7195616) | Karlsruhe Institute of Technology | 275 drone and 693 handheld thermal images | Four buildings in Karlsruhe, Germany | CC BY 4.0 |
| [OpenAerialMap](https://openaerialmap.org/legal/) | Open Imagery Network contributors | Varies by upload | Worldwide, where images are contributed | CC BY 4.0 |

## Weather stations

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [Global Historical Climatology Network hourly (GHCNh) v1](https://doi.org/10.25921/jp3d-3v19) | NOAA National Centers for Environmental Information | Hourly, at each station | Fixed land stations worldwide, records from 1750 | Free |
| [MIDAS Open, UK land surface stations](https://catalogue.ceda.ac.uk/uuid/dbd451271eb04662beade68da43546e1) | Met Office, via the Centre for Environmental Data Analysis | Hourly and daily | United Kingdom, since 1853 | Open Government Licence |
| [Climate Data Center station observations](https://opendata.dwd.de/climate_environment/CDC/) | Deutscher Wetterdienst | 10 minutes | Germany | CC BY 4.0 |

## City sensor networks

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [FAIRUrbTemp](https://doi.org/10.1038/s41597-026-06804-4) | Amini and colleagues, from 12 European city networks | 811 sensors, sub-hourly to daily | 12 European cities, periods vary by network | CC BY |
| [Hourly air temperature, Novi Sad urban network](https://doi.org/10.5281/zenodo.7738094) | University of Novi Sad | Hourly, 12 urban sites | Novi Sad, Serbia, 2016 and 2017 | CC BY 4.0 |
| [Array of Things (archive)](https://arrayofthings.github.io/) | University of Chicago and Argonne National Laboratory | About 130 sensor nodes | Chicago, 2016 to 2021 | Open archive |

## Street-level imagery

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [Mapillary](https://www.mapillary.com/terms) | Mapillary | Single photos along contributor routes | Worldwide, crowdsourced | CC BY-SA, automated extraction needs approval |
| [Global Streetscapes](https://doi.org/10.1016/j.isprsjprs.2024.06.023) | Urban Analytics Lab, National University of Singapore | 10 million labelled images | 688 cities worldwide | CC BY-SA 4.0 |
| [Street View Static API](https://developers.google.com/maps/documentation/streetview/policies) | Google | Single panoramas | Worldwide, where imagery exists | Paid API, storing or bulk downloading images not allowed |

## Mobile and wearable sensors

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [Citizen science dataset on urban heat perception](https://doi.org/10.34810/DATA2717) | Universitat de Barcelona | 296,286 portable sensor readings and 5,169 comfort votes | Five neighbourhoods, Barcelona metropolitan area | CC0 1.0 |
| [Heat Watch campaigns](https://toolkit.climate.gov/tool/heat-watch-campaigns) | CAPA Strategies | Traverse temperature maps, morning, afternoon and evening | Cities across the United States | Free download per city |

## Mobile-phone data

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [Movement Distribution Maps](https://data.humdata.org/dataset/movement-distribution) | Meta Data for Good | Daily, by administrative region | More than 140 countries, since December 2022 | CC BY |
| [Mobile Spatial Statistics](https://mobaku.jp/) | NTT DOCOMO | 250 m and 500 m grid cells, hourly | Japan, since October 2013 | Paid subscription |

## Physics-based simulations

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [PALM model system (PALM-4U)](https://palm.muk.uni-hannover.de/trac) | Leibniz University Hannover | Grid spacing down to 1 m | Set by the user | GPL v3 |
| [ENVI-met](https://www.envi-met.com/pricing/) | ENVI-met GmbH (commercial) | Set by the user | Set by the user | Paid licence |
| [SOLWEIG in the Urban Multi-scale Environmental Predictor (UMEP)](https://umep-docs.readthedocs.io/en/latest/OtherManuals/SOLWEIG.html) | UMEP developers | Pixel size of the input surface model | Set by the user | GPL v3 |
| [OpenFOAM](https://www.openfoam.com/documentation/licencing) | OpenCFD Ltd | Set by the user mesh | Set by the user | GPL v3 |

## Planning documents and technical reports

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [CDP Open Data Portal, cities](https://data.cdp.net/) | CDP Worldwide | Annual questionnaire answers per city | Cities that report to CDP | Non-commercial use only, no text or data mining |
| [Planning Data, local plans](https://www.planning.data.gov.uk/dataset/local-plan) | Ministry of Housing, Communities and Local Government, England | One record per local plan | England | Open Government Licence v3.0 |

## Surveys

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [ASHRAE Global Thermal Comfort Database II v2.1](https://doi.org/10.6078/D1F671) | ASHRAE Global Thermal Comfort Database II team | 109,033 comfort votes with paired measurements | Field studies worldwide | Public domain |

## Social media posts

| Source | Provider | Finest resolution | Coverage | Access and licence |
|---|---|---|---|---|
| [X API](https://docs.x.com/x-api/introduction) | X Corp. | Single posts, archive since 2006 | Worldwide | Paid, pay-per-use |
| [Bluesky firehose (AT Protocol)](https://bsky.network/) | Bluesky | Single posts, streamed live | Worldwide | Free open endpoints |

## Licence

This table is shared under CC BY 4.0. Each data source keeps its own licence, listed above.
