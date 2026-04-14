### presented at the June 2020 Open Planetary Virtual Conference (OPvCON)
-Trent Hare, USGS

**Presentation, Jupyter notebooks, and data bundle (~200Mb):**

https://1drv.ms/u/s!AvjktWYZfSNqgs4c5x6ZhRlOjBN0Lw?e=vDa2oj

Just the presentation ([PDF](https://1drv.ms/b/s!AvjktWYZfSNqgs4bcS3SMEr0AsYOdQ?e=BDHg4S)): 

Notebooks (posted as gists):
* [01_format_conversion.ipynp](https://gist.github.com/thareUSGS/fdcccac4e78c52c64d611973663a34ad)
* [02_projection_tips.ipynb](https://gist.github.com/thareUSGS/8f29b897847a58ba2a0060cfd17adf83) 
* [03_match_projection.ipynb](https://gist.github.com/thareUSGS/8f5503e49adf508163faa8ec50aca1d0)
* [04_rasterio.ipynb](https://gist.github.com/thareUSGS/c1cb066a88d984911d16335e388102d0)


***

### Installation environment for Notebooks (all OSes)

(1) install GDAL environment on any OS install using [miniforge](https://github.com/conda-forge/miniforge?tab=readme-ov-file#requirements-and-installers) (64bit if available)

(2) Start a mini-conda/conda terminal and install GDAL:

_creates a stand alone environment_
> conda create -n gdal3

_activates the environment_
> conda activate gdal3

_for this workshop use this line:_
> conda install gdal=3 jupyter basemap matplotlib xerces-c rasterio tuiview

_note: you can add "qgis" to the line above to install the Desktop QGIS GIS application_

***

_to get latest version (PDS4/VICAR updates), you will need gdal=3.1+:_

> conda create -n gdal3.1 

> conda activate gdal3.1

> conda install -c conda-forge gdal=3.1

Note: every time you start up a new terminal remember to type:
> conda activate gdal3    _(or gdal3.1)_
