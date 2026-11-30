# DYCAST plugin for QGIS

* This is a plugin for running the [DYCAST](https://github.com/CarneyLab/DYCAST) application in QGIS
* For additional information see www.DYCAST.org


## Installation steps

1). Install **PostgreSQL** and **PostGIS**

* **Mac**, you can download the **Postgres.app** bundled with **PostgreSQL / PostGIS** : https://postgresapp.com/downloads.html
* **Windows**, you can download the **Postgres** installer: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads (see also https://www.postgresql.org/download/)
  During installation, include **pgAdmin** and **Stack Builder**. When the latter opens: expand **Spatial Extensions** > check the **PostGIS** bundle > install it using the default selections.
* For archived versions, plugin supports at least PostgreSQL 9.6 and PostGIS 2.3-3.01 (http://postgis.net/install/, http://download.osgeo.org/postgis/windows/pg96/archive/)

   * **Mac:** Download **Postgres.app** bundled with **PostgreSQL / PostGIS**: https://postgresapp.com/downloads.html
   * **Windows:** Download the **PostgreSQL** installer: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads (see also https://www.postgresql.org/download/)
     * During installation, set the `postgres` superuser password to `postgres` to match DYCAST's defaults (or enter your custom password later under **DYCAST > Settings**), and keep **pgAdmin** and **Stack Builder** checked.
     * When **Stack Builder** opens: expand **Spatial Extensions** > check the **PostGIS** bundle > install using the default selections (leave **Create spatial database** unchecked).
   * **Legacy compatibility:** For archived versions, the plugin supports at least PostgreSQL 9.6 and PostGIS 2.3–3.0.1 (https://postgis.net, https://osgeo.org).

<br>

2). Install **QGIS**, the open-source cross-platform GIS software. Note that this must be no later than **version 3.22 (Mac) or 3.34 (Windows)**; versions 3.44 and 4+ are not compatible (_3.16 was used during development, 3.22.0 was most recently tested_): https://qgis.org/downloads-list

<br>

3). Install the **DYCAST plugin**. From the main screen of QGIS, click Plugins > Manage and Install Plugins... > Install from ZIP > select the plugin .zip file. For troubleshooting, here are the plugins folders of QGIS (this is where the above zip will be automatically unzipped):  
* Mac: /home/<your username> /.local/share/QGIS/QGIS3/profiles/default/python/plugins
* Windows: C:\Users\<your username>\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins
https://docs.qgis.org/3.16/en/docs/user_manual/plugins/plugins.html  

<br>

4). Run the plugin: from the QGIS menu bar, click on Plugins > Dycast > Open DYCAST  

<br>

5). Setup: from the DYCAST plugin window, click Settings > enter your PostgreSQL credentials (the defaults are already filled in) > Create database.

<br>

6). **Import cases**: enter the SRID of your geocoded cases, select the .tsv file, click **Import** and wait until operation successfully completes.

* **Geocoding prerequisite**: street addresses must first be **geocoded** in QGIS or a geocoding service before importing.

* SRID: Spatial Reference System Identifier (defines the coordinate system and map projection). Use **4326** (WGS 84) for standard GPS latitude/longitude geocoded data.

* **Case data format requirements:**

  1. File extension: must end in **.tsv** (tab-separated values). If your spreadsheet is in another format (.xlsx, .csv, Google Sheets), export via **Save As > Tab-delimited Text (.txt)**, then manually rename the file extension from .txt to **.tsv**.

  2. **Delimiter**: columns must be separated by single tabs (\t), not commas or spaces.

  3. **No header row**: do not include column names in row 1 (the column labels shown below are for reference only).

  4. **Column layout**: use one of these two formats:

  **Option A.** 4-column latitude/longitude or X/Y format (most common):

  | 1. Case ID | 2. Onset date | 3. Latitude or Y | 4. Longitude or X |
  | :--- | :--- | :--- | :--- |
  | #### | YYYY-MM-DD | ##.###### | -##.###### |

  **Option B.** 3-column EWKB geometry format (Extended Well-Known Binary):

  | 1. Case ID | 2. Onset date | 3. EWKB geometry hex |
  | :--- | :--- | :--- |
  | #### | YYYY-MM-DD | ###############... |


<br>
<br>

7). **Parameters**: enter the model parameters and spatial extents, then click **Generate** and wait until risk generation successfully completes.

<br>

* For **dengue**, first run Set 1 (min; per Carney 2010; in review). If no risk is detected, run Set 2 (max). (for other parameters, publications, and test data: https://github.com/CarneyLab/DYCAST)

  | Parameter | Set 1 (min) | Set 2 (max) |
  | :--- | :--- | :--- |
  | **Spatial domain** | 600 meters | 800 meters |
  | **Temporal domain** | 28 days | 28 days |
  | **Close in space** | 100 meters | 200 meters |
  | **Close in time** | 4 days | 4 days |
  | **Case threshold** | 10 | 5 |

<br>

* **Spatial extents**: *example: Tampa, FL (Hillsborough County):*

  | Parameter | Value |
  | :--- | :--- |
  | **SRID of extent** | 3857 (differs from above; aligns with OpenStreetMap in QGIS) |
  | **Extent West** | -9200556 |
  | **Extent North** | 3271687 |
  | **Extent East** | -9133764 |
  | **Extent South** | 3203661 |



<br>

8). View results in QGIS. Reorder layers and modify marker symbologies as necessary (e.g., risk as abutting red squares).


<br>

## Beta version 
This DYCAST QGIS plugin is a work-in-progress and not a finished product. Future development efforts:
  - GUI updates
  - Updating for more recent versions of QGIS; several packages are outdated and require security updates (in particular SQL Alchemy)
  - This plugin contains a copy of the [DYCAST app](https://github.com/CarneyLab/DYCAST) itself and is therefore not automatically updated when a new release of DYCAST arrives. 
  
