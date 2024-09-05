# dlim modules:
% dlim ... <mod>:key=val:key=val...

## datalist (-1)
 representing a datalist parser
    
    A datalist is an extended MB-System style datalist.
    
    Each datalist consists of datalist-entries, where a datalist entry has the following columns:
    path format weight uncertainty title source date data_type resolution hdatum vdatum url

    the datalist can contain datalist-entries to other datalist files, distributed across a
    file-system.

    see `cudem.dlim.datasets` for superclass ElevationDataset
    
## zip (-2)
 Zip file parser.

    Parse supported datasets from a zipfile.
    
## scratch (-3)
 Scratch Dataset

    Process a python list of valid dataset entries
    
## yxz (167)
 yxz file shortcut (167 mbdatalist)
    
## xyz (168)
 representing an ASCII xyz dataset stream.

    Parse data from an xyz file/stdin

    generate_inf - generate an inf file for the xyz data
    yield_xyz - yield the xyz data as xyz
    yield_array - yield the xyz data as an array
                  must set the x_inc/y_inc in the
                  super class
    
    -----------
    Parameters:
    
    delim: the delimiter of the xyz data (str)
    xpos: the position (int) of the x value
    ypos: the position (int) of the y value
    zpos: the position (int) of the z value
    wpos: the position (int) of the w value (weight)
    upos: the position (int) of the u value (uncertainty)
    skip: number of lines to skip
    x_scale: scale the x value
    y_scale: scale the y value
    z_scale: scale the z value
    x_offset: offset the x value
    y_offset: offset the y value    
    
## gdal (200)
 providing a GDAL raster dataset parser.

    Process/Parse GDAL supported raster files.
    See GDAL for more information regarding supported formats.
    
    generate_inf - generate an inf file for the RASTER data
    yield_xyz - yield the RASTER data as xyz
    yield_array - yield the RASTER data as an array

    -----------
    Parameters:

    mask: raster dataset to use as MASK dataset OR a band number
    weight_mask: raster dataset to use as weights (per-cell) OR a band number
    otherwise will use single value (weight) from superclass.
    uncertainty_mask: raster dataset to use as uncertainty (per-cell) OR a band number
    uncertainty_mask_to_meter: conversion value for uncertainty data to meter
    otherwise will use a single value (uncertainty) from superclass.
    open_options: GDAL open_options for raster dataset
    sample: sample method to use in resamplinig
    check_path: check to make sure path exists
    super_grid: Force processing of a supergrid (BAG files) (True/False)
    band_no: the band number of the elevation data
    remove_flat: remove flattened data from the input
    node: force node registration of either 'pixel' or 'grid'
    
## bag (201)
 providing a BAG raster dataset parser.

    Process supergrids at native resolution if they
    exist, otherwise process as normal grid.

    generate_inf - generate an inf file for the BAG data
    init_srs - discover the srs of the BAG file
    parse - parse the gdal datasets out of the BAG file

    -----------
    Parameters:

    explode (bool): Explode the BAG and process each super grid seperately.
    force_vr (bool): Force VR processing (if BAG file has bad header info)
    vr_strategy (str): VR strategy to use (MIN/MAX/AUTO)
    
## swot_pixc (202)
 NASA SWOT PIXC data file.

    Extract data from a SWOT PIXC file.

    classes: 1UB, 2UB, 3UB, 4UB, 5UB, 6UB, 7UB
    "land, land_near_water, water_near_land, open_water, dark_water, low_coh_water_near_land, open_low_coh_water"

    classes_qual: 1U, 2U, 4U, 8U, 16U, 2048U, 8192U, 16384U, 32768U, 262144U, 524288U, 134217728U, 536870912U, 1073741824U, 2147483648U
    "no_coherent_gain power_close_to_noise_floor detected_water_but_no_prior_water detected_water_but_bright_land water_false_detection_rate_suspect coherent_power_suspect tvp_suspect sc_event_suspect small_karin_gap in_air_pixel_degraded specular_ringing_degraded coherent_power_bad tvp_bad sc_event_bad large_karin_gap"

    anc_classes: 0UB, 1UB, 2UB, 3UB, 4UB, 5UB, 6UB 
    "open_ocean land continental_water aquatic_vegetation continental_ice_snow floating_ice salted_basin"
  		
    
## swot_hr_raster (203)
 NASA SWOT HR_Raster data file.

    Extract data from a SWOT HR_Raster file.
    
## las (300)
 representing an LAS/LAZ dataset.

    Process LAS/LAZ lidar files using pylas.
    
    get_epsg - attempt to parse the EPSG from the LAS file header
    generate_inf - generate an inf file for the LAS data
    yield_xyz - yield the LAS data as xyz
    yield_array - yield the LAS data as an array
                  must set the x_inc/y_inc in the
                  super class
    
    -----------
    Parameters:

    classes (str): a list of classes to parse, being a string with `/` seperator 
    
## mbs (301)
 providing an mbsystem parser

    Process MB-System supported multibeam data files.
    See MB-System for more information regarding supported
    file formats, etc.
    
    generate_inf - generate an inf file for the MBS data
    yield_xyz - yield the MBS data as xyz
    yield_array - yield the MBS data as an array
 
    -----------
    Parameters:

    mb_fmt=[]
    mb_exclude=[]
    
## ogr (302)
 providing an OGR 3D point dataset parser.

    Useful for data such as S-57, ENC, E-Hydro, Etc.

    -----------
    Parameters:

    ogr_layer (str/int): the OGR layer containing elevation data
    elev_field (str): the field containing the z values
    weight_field (str): the field containing weight values
    uncertainty_field (str): the field containing uncertainty_values
    
## icesat_atl (303)
 IceSat data from NASA

    Classes:
    -1 : uncoded
     0 : noise
     1 : ground
     2 : canopy
     3 : top of canopy

    Confidence Levels:
     0, 1, 2, 3, 4

    
## https (-100)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## gmrt (-101)
 GMRT Gridded data.

    -----------
    Parameters:
    
    swath_only: onlt return MB swath data
    
    
    -----------
    Fetches Module: <gmrt> - The Global Multi-Resolution Topography synthesis.
    
The Global Multi-Resolution Topography (GMRT) synthesis is a multi-resolutional 
compilation of edited multibeam sonar data collected by scientists and institutions worldwide, that is 
reviewed, processed and gridded by the GMRT Team and merged into a single continuously updated compilation 
of global elevation data. The synthesis began in 1992 as the Ridge Multibeam Synthesis (RMBS), was expanded 
to include multibeam bathymetry data from the Southern Ocean, and now includes bathymetry from throughout 
the global and coastal oceans.

Data Formats
    GMT v3 Compatible NetCDF (GMT id=cf)
    COARDS/CF1.6 Compliant NetCDF (GMT id=nd)
    ESRI ArcASCII
    GeoTIFF
Metadata Formats
    XML (metadata)
    JSON (metadata)
    Plain text (metadata)
    
layers: 'topo' or 'topo-mask'
fmt: 'geotiff', 'netcdf'
    
Data is assumed instantaneous MSL (5773?)

https://www.gmrt.org

< gmrt:res=max:fmt=geotiff:layer=topo >
    
## gebco (-102)
 GEBCO Gridded data

Note: Fetches entire zip file.
    
    
    -----------
    Fetches Module: <gebco> - GEneral Bathymetric Chart of the Oceans (GEBCO)
    
GEBCO’s current gridded bathymetric data set, the GEBCO_2022 Grid, is a global terrain model for ocean and land, 
providing elevation data, in meters, on a 15 arc-second interval grid. It is accompanied by a Type Identifier 
(TID) Grid that gives information on the types of source data that the GEBCO_2022 Grid is based. 

https://www.gebco.net

Currently only fetches entire grid. Subset in dlim, or elsewhere.

< gebco:want_ice=geotiff:want_sub_ice=False:want_tid=False:exclude_tid=None:upper_limit=None:lower_limit=None >

## copernicus (-103)
 Gridded Copernicus sattelite data.
    
    
    -----------
    Fetches Module: <copernicus> - COPERNICUS sattelite elevation data
    
The Copernicus DEM is a Digital Surface Model (DSM) which represents the surface of the Earth including buildings, 
infrastructure and vegetation.

datatype of 1 is 10 m and datatype of 3 is 30 m
    
https://ec.europa.eu/eurostat/web/gisco/geodata/reference-data/elevation/copernicus-dem/elevation

< copernicus:datatype=None >
## fabdem (-104)
 FABDEM Gridded data
    
    
    -----------
    Fetches Module: <fabdem> - FABDEM elevation data
    
FABDEM (Forest And Buildings removed Copernicus DEM) is a global elevation map that removes building and tree height
biases from the Copernicus GLO 30 Digital Elevation Model (DEM). The data is available at 1 arc second
grid spacing (approximately 30m at the equator) for the globe.

https://data.bris.ac.uk/data/dataset/s5hqmjcdj8yo2ibzi9b4ew3sn

< fabdem >
## nasadem (-105)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## mar_grav (-106)
 Marine Gravity Bathymetry
    
    
    -----------
    Fetches Module: <mar_grav> - MARine GRAVity Satellite Altimetry Topography from Scripps.

Fetch mar_grav sattelite altimetry topography

https://topex.ucsd.edu/WWW_html/mar_grav.html
ftp://topex.ucsd.edu/pub/global_grav_1min/
https://topex.ucsd.edu/marine_grav/explore_grav.html
https://topex.ucsd.edu/marine_grav/white_paper.pdf
    
< mar_grav:upper_limit=None:lower_limit=None:raster=False:mag=1 >
## srtm_plus (-107)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## charts (-200)
 NOAA ENC Charts Fetcher

Digital Soundings
    
    
    -----------
    Fetches Module: <charts> - NOAA Nautical CHARTS

Here we can fetch either ENC or RNC
    
Use the NauticalCharts module instead of this one. The arcgis rest server doesn't always
work as expected.

https://www.charts.noaa.gov/
    
< charts:want_rnc=False >
## multibeam (-201)
 NOAA Multibeam Fetcher
    
    
    -----------
    Fetches Module: <multibeam> - NOAA MULTIBEAM bathymetric data.

Fetch multibeam data from NOAA NCEI
        
NCEI is the U.S. national archive for multibeam bathymetric data and holds more than 9 million 
nautical miles of ship trackline data recorded from over 2400 cruises and received from sources 
worldwide.

https://data.ngdc.noaa.gov/platforms/

<exclude_>survey_id and <exclude_>ship_id can be lists of surveys or ships, repsectively, using a '/' as a seperator.

< multibeam:processed=True:min_year=None:max_year=None:survey_id=None:ship_id=None:exclude_survey_id=None:exclude_ship_id=None >
## hydronos (-202)
 NOAA HydroNOS Data Fetcher
    
    
    -----------
    Fetches Module: <hydronos> - NOS Soundings (bag/hydro)
    
NCEI maintains the National Ocean Service Hydrographic Data Base (NOSHDB) and Hydrographic 
Survey Meta Data Base (HSMDB). Both are populated by the Office of Coast Survey and National 
Geodetic Service, and provide coverage of coastal waters and the U.S. exclusive economic zone 
and its territories. 

Fields:

SURVEY_ID ( type: esriFieldTypeString, alias: Survey ID, length: 10 )
DATE_SURVEY_BEGIN ( type: esriFieldTypeDate, alias: Begin Date, length: 8 )
DATE_SURVEY_END ( type: esriFieldTypeDate, alias: End Date, length: 8 )
DATE_MODIFY_DATA ( type: esriFieldTypeDate, alias: Modify Data Date, length: 8 )
DATE_SURVEY_APPROVAL ( type: esriFieldTypeDate, alias: Survey Approval Date, length: 8 )
DATE_ADDED ( type: esriFieldTypeDate, alias: Date Added, length: 8 )
SURVEY_YEAR ( type: esriFieldTypeDouble, alias: Survey Year )
DIGITAL_DATA ( type: esriFieldTypeString, alias: Digital Data?, length: 15 )
LOCALITY ( type: esriFieldTypeString, alias: Locality, length: 150 )
SUBLOCALITY ( type: esriFieldTypeString, alias: Sublocality, length: 150 )
PLATFORM ( type: esriFieldTypeString, alias: Platform Name, length: 150 )
PRODUCT_ID ( type: esriFieldTypeString, alias: Product ID, length: 24 )
BAGS_EXIST ( type: esriFieldTypeString, alias: BAGS_EXIST, length: 4 )
DOWNLOAD_URL ( type: esriFieldTypeString, alias: Download URL, length: 256 )
DECADE ( type: esriFieldTypeDouble, alias: Decade )
PUBLISH ( type: esriFieldTypeString, alias: PUBLISH, length: 1 )
OBJECTID ( type: esriFieldTypeOID, alias: OBJECTID )
SHAPE ( type: esriFieldTypeGeometry, alias: SHAPE )
    
Layer 0: Surveys with BAGs available (Bathymetric Attributed Grids).
Layer 1: Surveys with digital sounding data available for download (including those with BAGs).

https://www.ngdc.noaa.gov/mgg/bathymetry/hydro.html

< nos:where=None:layer=0:datatype=None:index=False:tables=False >
## ehydro (-203)
 USACE eHydro soundings
    
    
    -----------
    Fetches Module: <ehydro> - USACE eHydro bathymetric data.
    
Maintenance responsibility for more than 25,000 miles of navigation channels and 400 ports and 
harbors throughout the United States requires extensive surveying and mapping services, including 
boundary, topographic, hydrographic, terrestrial lidar, and multispectral and hyperspectral aerial 
imagery collection as well as airborne topographic and bathymetric lidar acquisition, project-level 
GIS implementation, development of file-based geodatabases, and GIS tool development.

Three representative survey and mapping datasets include the National Channel Framework (NCF)—an enterprise 
geodatabase of information on all 61 USACE-maintained high-tonnage channels —hydrographic surveys, which 
provide assistance in locating navigable channels, determining dredging requirements, verifying dredging 
accuracy, and maintaining harbors and rivers —and Inland Electronic Navigational Charts(IENC), accurate 
navigational charts provided in a highly structured data format for use in navigation systems and to increase 
overall navigational safety.. 

https://navigation.usace.army.mil/Survey/Hydro

Fields:

    objectid (type: esriFieldTypeOID, alias: objectid, SQL Type: sqlTypeOther, length: 0, nullable: false, editable: false)
    surveyjobidpk (type: esriFieldTypeString, alias: SURVEYJOBIDPK, SQL Type: sqlTypeOther, length: 100, nullable: true, editable: true)
    sdsid (type: esriFieldTypeString, alias: SDSID, SQL Type: sqlTypeOther, length: 40, nullable: true, editable: true)
    sdsfeaturename (type: esriFieldTypeString, alias: SDSFEATURENAME, SQL Type: sqlTypeOther, length: 80, nullable: true, editable: true)
    sdsmetadataid (type: esriFieldTypeString, alias: SDSMETADATAID, SQL Type: sqlTypeOther, length: 80, nullable: true, editable: true)
    surveytype (type: esriFieldTypeString, alias: SURVEYTYPE, SQL Type: sqlTypeOther, length: 26, nullable: true, editable: true)
    channelareaidfk (type: esriFieldTypeString, alias: CHANNELAREAIDFK, SQL Type: sqlTypeOther, length: 50, nullable: true, editable: true)
    dateuploaded (type: esriFieldTypeDate, alias: dateUploaded, SQL Type: sqlTypeOther, length: 8, nullable: true, editable: true)
    usacedistrictcode (type: esriFieldTypeString, alias: usaceDistrictCode, SQL Type: sqlTypeOther, length: 20, nullable: true, editable: true)
    surveydatestart (type: esriFieldTypeDate, alias: SURVEYDATESTART, SQL Type: sqlTypeOther, length: 8, nullable: true, editable: true)
    surveydateend (type: esriFieldTypeDate, alias: SURVEYDATEEND, SQL Type: sqlTypeOther, length: 8, nullable: true, editable: true)
    sourcedatalocation (type: esriFieldTypeString, alias: SOURCEDATALOCATION, SQL Type: sqlTypeOther, length: 255, nullable: true, editable: true)
    sourceprojection (type: esriFieldTypeString, alias: SOURCEPROJECTION, SQL Type: sqlTypeOther, length: 75, nullable: true, editable: true)
    mediaidfk (type: esriFieldTypeString, alias: MEDIAIDFK, SQL Type: sqlTypeOther, length: 100, nullable: true, editable: true)
    projectedarea (type: esriFieldTypeDouble, alias: PROJECTEDAREA, SQL Type: sqlTypeOther, nullable: true, editable: true)
    sdsfeaturedescription (type: esriFieldTypeString, alias: SDSFEATUREDESCRIPTION, SQL Type: sqlTypeOther, length: 255, nullable: true, editable: true)
    dateloadedenterprise (type: esriFieldTypeDate, alias: dateLoadedEnterprise, SQL Type: sqlTypeOther, length: 8, nullable: true, editable: true)
    datenotified (type: esriFieldTypeDate, alias: dateNotified, SQL Type: sqlTypeOther, length: 8, nullable: true, editable: true)
    sourcedatacontent (type: esriFieldTypeString, alias: sourceDataContent, SQL Type: sqlTypeOther, length: 1000, nullable: true, editable: true)
    plotsheetlocation (type: esriFieldTypeString, alias: PLOTSHEETLOCATION, SQL Type: sqlTypeOther, length: 255, nullable: true, editable: true)
    sourceagency (type: esriFieldTypeString, alias: SOURCEAGENCY, SQL Type: sqlTypeOther, length: 20, nullable: true, editable: true)
    globalid (type: esriFieldTypeGlobalID, alias: GlobalID, SQL Type: sqlTypeOther, length: 38, nullable: false, editable: false)
    Shape__Area (type: esriFieldTypeDouble, alias: Shape__Area, SQL Type: sqlTypeDouble, nullable: true, editable: false)
    Shape__Length (type: esriFieldTypeDouble, alias: Shape__Length, SQL Type: sqlTypeDouble, nullable: true, editable: false)
        
< ehydro:where=None:inc=None:index=False:tables=False >
## bluetopo (-204)
 BlueTopo Gridded bathymetric data Fetcher

    -----------
    Parameters:
    
    want_interpolation: True/False to include interpolated cells
    unc_weights: use the uncertainty mask as weights
    
    
    -----------
    Fetches Module: <bluetopo> - BlueTOPO DEM
    
BlueTopo is a compilation of the nation's best available bathymetric data. 
In the same way that topographic map details the height of land, BlueTopo details the depth of 
lake beds and seafloor beneath navigationally significant U.S. waters. Created as part of the 
Office of Coast Survey nautical charting mission and its National Bathymetric Source project, 
BlueTopo is curated bathymetric source data to provide a definitive nationwide model of the seafloor 
and the Great Lakes.

Output 'tiff' files are 3 bands
1 - Elevation
2 - Uncertainty
3 - Data Source Table

yield_xyz outputs elevation (band 1)
elevation data is in NAVD88


https://nauticalcharts.noaa.gov/data/bluetopo_specs.html
https://noaa-ocs-nationalbathymetry-pds.s3.amazonaws.com/index.html#
https://www.nauticalcharts.noaa.gov/data/bluetopo.html
https://noaa-ocs-nationalbathymetry-pds.s3.amazonaws.com/index.html#BlueTopo/
    
https://www.nauticalcharts.noaa.gov/data/bluetopo.html

< bluetopo:want_interpolation=False:unc_weights=False:keep_index=False >
## ngs (-205)
 NGS Monument data
    
    
    -----------
    Fetches Module: <ngs> - NGS Monuments
    
NGS provides Information about survey marks (including bench marks) in text datasheets or in GIS shapefiles. 
Note some survey markers installed by other organizations may not be available through NGS.

Fetch NGS monuments from NOAA
    
http://geodesy.noaa.gov/

< ngs:datum=geoidHt >
## tides (-206)
 NOS Tide Station data
    
        
    -----------
    Fetches Module: <tides> - TIDE station information from NOAA/NOS

Fetch NOS Tide Stations

Fields:
    objectid ( type: esriFieldTypeOID , alias: objectid , editable: false , nullable: false )
    id ( type: esriFieldTypeString , alias: id , editable: true , nullable: true , length: 50 )
    name ( type: esriFieldTypeString , alias: name , editable: true , nullable: true , length: 50 )
    affil ( type: esriFieldTypeString , alias: affil , editable: true , nullable: true , length: 50 )
    latitude ( type: esriFieldTypeDouble , alias: latitude , editable: true , nullable: true )
    longitude ( type: esriFieldTypeDouble , alias: longitude , editable: true , nullable: true )
    data ( type: esriFieldTypeString , alias: data , editable: true , nullable: true , length: 200 )
    dataapi ( type: esriFieldTypeString , alias: dataapi , editable: true , nullable: true , length: 200 )
    accepted ( type: esriFieldTypeString , alias: accepted , editable: true , nullable: true , length: 50 )
    epoch ( type: esriFieldTypeString , alias: epoch , editable: true , nullable: true , length: 50 )
    units ( type: esriFieldTypeString , alias: units , editable: true , nullable: true , length: 50 )
    orthodatum ( type: esriFieldTypeString , alias: orthodatum , editable: true , nullable: true , length: 50 )
    mhhw ( type: esriFieldTypeDouble , alias: mhhw , editable: true , nullable: true )
    mhw ( type: esriFieldTypeDouble , alias: mhw , editable: true , nullable: true )
    mtl ( type: esriFieldTypeDouble , alias: mtl , editable: true , nullable: true )
    msl ( type: esriFieldTypeDouble , alias: msl , editable: true , nullable: true )
    dtl ( type: esriFieldTypeDouble , alias: dtl , editable: true , nullable: true )
    mlw ( type: esriFieldTypeDouble , alias: mlw , editable: true , nullable: true )
    mllw ( type: esriFieldTypeDouble , alias: mllw , editable: true , nullable: true )
    stnd ( type: esriFieldTypeDouble , alias: stnd , editable: true , nullable: true )
    mn ( type: esriFieldTypeDouble , alias: mn , editable: true , nullable: true )
    dhq ( type: esriFieldTypeDouble , alias: dhq , editable: true , nullable: true )
    dlq ( type: esriFieldTypeDouble , alias: dlq , editable: true , nullable: true )
    hwi ( type: esriFieldTypeDouble , alias: hwi , editable: true , nullable: true )
    lwi ( type: esriFieldTypeDouble , alias: lwi , editable: true , nullable: true )
    gt ( type: esriFieldTypeDouble , alias: gt , editable: true , nullable: true )
    navd88 ( type: esriFieldTypeDouble , alias: navd88 , editable: true , nullable: true )
    wl_max ( type: esriFieldTypeDouble , alias: wl_max , editable: true , nullable: true )
    max_date ( type: esriFieldTypeString , alias: max_date , editable: true , nullable: true , length: 50 )
    wl_min ( type: esriFieldTypeDouble , alias: wl_min , editable: true , nullable: true )
    min_date ( type: esriFieldTypeString , alias: min_date , editable: true , nullable: true , length: 50 )
    
https://tidesandcurrents.noaa.gov/

< tides:station_id=None:s_datum=mllw:t_datum=msl:units=m >
## digital_coast (-207)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## ncei_thredds (-208)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## tnm (-209)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## CUDEM (-210)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## CoNED (-211)
 CoNED from the digital coast 

    This is a wrapper shortcut for fetching CoNED DEMs from the Digital Coast,
    mainly so we can pull the vertical datum info from the DAV metadata since the
    CoNED doesn't assign one to their DEMs.
    
    
    -----------
    Fetches Module: <CoNED> - Coastal NED (CoNED) DEMs via Digital Coast

< CoNED >
    
## SLR (-212)
 SLR DEM from the digital coast 

    This is a wrapper shortcut for fetching SLR DEMs from the Digital Coast,
    mainly so we can pull the remove the flattened ring around the actual data.
    
    
    -----------
    Fetches Module: <SLR> - Sea Level Rise DEMs via Digital Coast.

< SLR >
    
## waterservies (-213)
 USGS Water Services

    -----------
    Parameters:
    
    site_code: the site code to fetch
    units: 'm' for meters

site_codes:
    00065 - Gate Height
    00060 - StreamFlow
    63160 - Stream water level elevation above NAVD 1988
    62611 - Groundwater level above NAVD 1988
    72019 - Depth to water level, units below land surface
    
    
    -----------
    Fetches Module: <waterservices> - WaterServices station information from USGS

https://waterservices.usgs.gov/

< waterservices:printout=False >
## icesat (-214)
 IceSat data from NASA

    See `fetches --modules icesat` for fetching parameters

    -----------
    Parameters:
    
    water_surface (str): 'mean_tide', 'geoid' or 'ellipsoid' water surface
    
    
    -----------
    Fetches Module: <icesat> - Access IceSat2 data.

By default access ATL03 data, specify 'short_name' to fetch specific ATL data.

If you wish, you may store your Earthdata username/password in a .netrc
file in your $HOME directory and the script will automatically attempt to
read this file. The .netrc file should have the following format:
   machine urs.earthdata.nasa.gov login myusername password mypassword
where 'myusername' and 'mypassword' are your Earthdata credentials.

you might need to `chmod 0600 ~/.netrc`
   
< icesat:short_name=ATL03:time_start='':time_end='':filename_filter='' >
## ned (-215)
 National Elevation Dataset from USGS

    This is a wrapper shortcut for fetching NED DEMs from USGS' The National Map (TNM)
    
## swot (-216)
 SWOT L2_HR_Raster data from NASA

set `data_set` to one of (for L2_HR_Raster):
    1 - longitude (64-bit floating-point)
    2 - latitude (64-bit floating-point)
    3 - wse (32-bit floating-point)
    4 - status_flag (8-bit unsigned integer)
    5 - status_flag (32-bit unsigned integer)
    6 - wse_uncert (32-bit floating-point)
    7 - water_area (32-bit floating-point)
    8 - status_flag (8-bit unsigned integer)
    9 - status_flag (32-bit unsigned integer)
    10 - water_area_uncert (32-bit floating-point)
    11 - water_frac (32-bit floating-point)
    12 - water_frac_uncert (32-bit floating-point)
    13 - sig0 (32-bit floating-point)
    14 - status_flag (8-bit unsigned integer)
    15 - status_flag (32-bit unsigned integer)
    16 - sig0_uncert (32-bit floating-point)
    17 - inc (32-bit floating-point)
    18 - cross_track (32-bit floating-point)
    19 - time (64-bit floating-point)
    20 - time (64-bit floating-point)
    21 - n_wse_pix (32-bit unsigned integer)
    22 - n_water_area_pix (32-bit unsigned integer)
    23 - n_sig0_pix (32-bit unsigned integer)
    24 - n_other_pix (32-bit unsigned integer)
    25 - dark_frac (32-bit floating-point)
    26 - status_flag (8-bit unsigned integer)
    27 - status_flag (8-bit unsigned integer)
    28 - layover_impact (32-bit floating-point)
    29 - sig0_cor_atmos_model (32-bit floating-point)
    30 - height_cor_xover (32-bit floating-point)
    31 - geoid_height_above_reference_ellipsoid (32-bit floating-point)
    32 - solid_earth_tide (32-bit floating-point)
    33 - load_tide_fes (32-bit floating-point)
    34 - load_tide_got (32-bit floating-point)
    35 - pole_tide (32-bit floating-point)
    36 - model_dry_tropo_cor (32-bit floating-point)
    37 - model_wet_tropo_cor (32-bit floating-point)
    38 - iono_cor_gim_ka (32-bit floating-point)

    currently supported SWOT products and product options:
    - L2_HR_Raster
      apply_geoid
      data_set

    - L2_HR_PIXC
      apply_geoid
      
    
    
    -----------
    Fetches Module: <swot> - Access SWOT data.

https://podaac.jpl.nasa.gov/SWOT?tab=datasets-information

set `product` to one of:

Land-based KaRIn (HR mode)
L2_HR_PIXC	netCDF
L2_HR_PIXC_2	netCDF
L2_HR_PIXC_1	netCDF
L2_HR_PIXCVec	netCDF
L2_HR_Raster	netCDF
L2_HR_Raster_2	netCDF
L2_HR_Raster_1	netCDF
L2_HR_Raster_100m	netCDF
L2_HR_Raster_250m	netCDF
L2_HR_RiverSP	shapefile
L2_HR_RiverSP_node	shapefile
L2_HR_RiverSP_reach	shapefile
L2_HR_LakeSP	shapefile
L2_HR_LakeSP_obs	shapefile
L2_HR_LakeSP_prior	shapefile
L2_HR_LakeSP_unassigned	shapefile
L2_HR_RiverAvg	shapefile
L2_HR_LakeAvg	shapefile

Ocean-based KaRIn (LR mode)
L2_LR_SSH (2 km grid)	netCDF
L2_LR_SSH_BASIC	netCDF
L2_LR_SSH_WINDWAVE	netCDF
L2_LR_SSH_EXPERT	netCDF
L2_LR_SSH_UNSMOOTHED (250m)	netCDF

Continuation of nadir altimetry
L2_NALT_OGDR	netCDF
L2_NALT_OGDR_SSHA	netCDF
L2_NALT_OGDR_GDR	netCDF
L2_NALT_IGDR	netCDF
L2_NALT_IGDR_SSHA	netCDF
L2_NALT_IGDR_GDR	netCDF
L2_NALT_IGDR_SGDR	netCDF
L2_NALT_GDR	netCDF
L2_NALT_GDR_SSHA	netCDF
L2_NALT_GDR_GDR	netCDF
L2_NALT_GDR_SGDR	netCDF

< swot:time_start='':time_end='':filename_filter='':product='' >
## csb (-217)
 Crowd Sourced Bathymetry data fetcher
    
    
    -----------
    Fetches Module: <hydronos> - crowd sourced bathymetry from NOAA

< csv:where=None:layer=0:index=False >
## emodnet (-300)
 EMODNet Data Fetcher
    
    
    -----------
    Fetches Module: <emodnet> - EU elevation data extracts from EMOD DTM.

Fetch raster data from the EMODNET DTM
    
https://portal.emodnet-bathymetry.eu/
https://erddap.emodnet.eu

erddap formats (default is csv):
https://erddap.emodnet.eu/erddap/griddap/documentation.html#fileType

Data
fileTypes	Description
.asc	View OPeNDAP-style ISO-8859-1 comma-separated text.
.csv	Download a ISO-8859-1 comma-separated text table (line 1: names; line 2: units; ISO 8601 times).
.csvp	Download a ISO-8859-1 .csv file with line 1: name (units). Times are ISO 8601 strings.
.csv0	Download a ISO-8859-1 .csv file without column names or units. Times are ISO 8601 strings.
.das	View the dataset's metadata via an ISO-8859-1 OPeNDAP Dataset Attribute Structure (DAS).
.dds	View the dataset's structure via an ISO-8859-1 OPeNDAP Dataset Descriptor Structure (DDS).
.dods	OPeNDAP clients use this to download the data in the DODS binary format.
.esriAscii	Download an ISO-8859-1 ESRI ASCII file (latitude longitude data only; longitude must be all below or all above 180).
.fgdc	View the dataset's UTF-8 FGDC .xml metadata.
.graph	View a Make A Graph web page.
.help	View a web page with a description of griddap.
.html	View an OPeNDAP-style HTML Data Access Form.
.htmlTable	View a UTF-8 .html web page with the data in a table. Times are ISO 8601 strings.
.iso19115	View the dataset's ISO 19115-2/19139 UTF-8 .xml metadata.
.itx	Download an ISO-8859-1 Igor Text File. Each axis variable and each data variable becomes a wave.
.json	View a table-like UTF-8 JSON file (missing value = 'null'; times are ISO 8601 strings).
.jsonlCSV1	View a UTF-8 JSON Lines CSV file with column names on line 1 (mv = 'null'; times are ISO 8601 strings).
.jsonlCSV	View a UTF-8 JSON Lines CSV file without column names (mv = 'null'; times are ISO 8601 strings).
.jsonlKVP	View a UTF-8 JSON Lines file with Key:Value pairs (missing value = 'null'; times are ISO 8601 strings).
.mat	Download a MATLAB binary file.
.nc	Download a NetCDF-3 binary file with COARDS/CF/ACDD metadata.
.ncHeader	View the UTF-8 header (the metadata) for the NetCDF-3 .nc file.
.ncml	View the dataset's structure and metadata as a UTF-8 NCML .xml file.
.nccsv	Download a NetCDF-3-like 7-bit ASCII NCCSV .csv file with COARDS/CF/ACDD metadata.
.nccsvMetadata	View the dataset's metadata as the top half of a 7-bit ASCII NCCSV .csv file.
.ncoJson	Download a UTF-8 NCO lvl=2 JSON file with COARDS/CF/ACDD metadata.
.odvTxt	Download time,latitude,longitude,otherVariables as an ODV Generic Spreadsheet File (.txt).
.timeGaps	View a UTF-8 list of gaps in the time values which are larger than the median gap.
.tsv	Download a ISO-8859-1 tab-separated text table (line 1: names; line 2: units; ISO 8601 times).
.tsvp	Download a ISO-8859-1 .tsv file with line 1: name (units). Times are ISO 8601 strings.
.tsv0	Download a ISO-8859-1 .tsv file without column names or units. Times are ISO 8601 strings.
.wav	Download a .wav audio file. All columns must be numeric and of the same type.
.xhtml	View a UTF-8 XHTML (XML) file with the data in a table. Times are ISO 8601 strings.

< emodnet:want_erddap=True:erddap_format=nc >
## chs (-301)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## hrdem (-302)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## arcticdem (-303)
 The default fetches dataset type; dlim Fetcher dataset class

    This is used in waffles/dlim for on-the-fly remote data
    parsing and processing.
    
    See `fetches`, `cudem.fetches` for more information on usage and the
    various fetches modules supported.

    If a fetch module needs special processing define a sub-class
    of Fetcher and redefine the set_ds(self, result) function which yields a
    list of dlim dataset objects, where result is an item from the fetch result list.
    Otherwise, this Fetcher class can be used as default if the fetched data comes
    in a normal sort of way.

    Generally, though not always, if the fetched data is a raster then
    there is no need to redefine set_ds, though if the raster has insufficient
    information, such as with Copernicus, whose nodata value is not
    specified in the geotiff files, it may be best to create a simple
    sub-class for it.
    
## vdatum (-500)
 VDatum transformation grids
    
    
    -----------
    Fetches Module: <vdatum> - NOAA's VDATUM transformation grids

Fetch vertical datum conversion grids from NOAA, etc.
    
VDatum is a free software tool being developed jointly by NOAA's National Geodetic Survey (NGS), 
Office of Coast Survey (OCS), and Center for Operational Oceanographic Products and Services (CO-OPS). 

VDatum is designed to vertically transform geospatial data among a variety of tidal, orthometric and 
ellipsoidal vertical datums - allowing users to convert their data from different horizontal/vertical 
references into a common system and enabling the fusion of diverse geospatial data in desired reference 
levels.

https://vdatum.noaa.gov
https://cdn.proj.org

< vdatum:datatype=None:gtx=False >
## hydrolakes (-600)
 HydroLakes lake bathymetric data
    
