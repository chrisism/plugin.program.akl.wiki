The AKL database is stored in a SQLite file and is the base for how the AKL data schema for Kodi list items is generated. On this page we describe what we store and collect about categories, collections and roms. If you want to know more about the data scheme for the library list items in Kodi, then you need to read up the documentation under the [skins page](https://github.com/chrisism/plugin.program.akl/wiki/Skins-for-AKL) of this wiki.

We describe each table and view:

## Metadata
This table contains all generic metadata for each entity in the application. Categories, collections and ROMs all inherit from this table.
| Column | Type | Description |
| --- | --- | --- |
| id | text | unique identifier |
| year | text | Release year (e.g. 1991) |
| genre | text | Genre name |
| developer | text | The developer/studio/company of the entity |
| rating | integer | Number from 0-10 indicating the rating of the entity |
| plot | text | Description of the entity |

## Categories
This table contains all category specific data. Inherits metadata
| Column | Type | Description |
| --- | --- | --- |
| id | text | unique identifier |
| name| text | Name of the category |
| parent_id  | text | Foreign key to the parent containing this category, NULL if root |
| metadata_id | text | Foreign key to the metadata to inherit |
| default_icon  | text | default asset to use as icon |
| default_fanart | text | default asset to use as fanart|
| default_banner | text | default asset to use as banner|
| default_poster | text | default asset to use as poster |
| default_clearlogo | text | default asset to use as clearlogo |


