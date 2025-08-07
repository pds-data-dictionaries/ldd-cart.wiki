Need to run GDAL to convert to PDS4 or from PDS4 to another format but GDAL is not installed? Here is an interesting project which runs GDAL commands in your browser (supports raster and vector conversions). This is not running GDAL on someone's server, but it is GDAL _running in your browser_ (compiled for your browser). For example, drop a GeoTIFF in here and make a PNG or COG:

[https://gdal3.js.org/](https://gdal3.js.org/)

Your milage may vary on this tool, but I have used it for files 1GB in size. GDAL in a Miniforge "conda" environment is still a good recommendation, but this might be useful in a pinch.

If you have a PDS3 or PDS4 image, drag and drop both files (*.IMG and LBL or XML label) into the front page. If successfully read, you can head to the convert options shown below for PDS4 conversion. Note the resulting label will be minimal and still contain some inline variables, meant to be replaced on the command line ([more](https://gdal.org/en/stable/drivers/raster/pds4.html)).

![image](https://github.com/user-attachments/assets/66d487d9-12c6-4d77-b922-2dcf660b9759)
