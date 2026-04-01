# Database Configuration

## Database Properties File

**/data/georeports-data/db\_config.properties**

Defines the database connection settings for each database connection name (e.g. gis, assets, erp)

```ini
#######################
# db_config.properties
#######################

#### JDBC Connections ####

# Example GIS Database (PostgreSQL)
jdbc.gis.url=jdbc:postgresql://gis-server:5432/gis
jdbc.gis.user=gis_user
jdbc.gis.pass=gis_pass
jdbc.gis.pool=20
jdbc.gis.driver=org.postgresql.Driver

# Example Asset Management (PostgreSQL on different server)
jdbc.assets.url=jdbc:postgresql://assets-server:5432/assets
jdbc.assets.user=assets_user
jdbc.assets.pass=assets_pass
jdbc.assets.pool=20
jdbc.assets.driver=org.postgresql.Driver

# Example ERP System (MSSQL)
jdbc.erp.url=jdbc:sqlserver://erp-server:1433;databaseName=erp;encrypt=true;trustServerCertificate=true
jdbc.erp.user=erp_user
jdbc.erp.pass=erp_pass
jdbc.erp.pool=20
jdbc.erp.driver=com.microsoft.sqlserver.jdbc.SQLServerDriver


#### OGR Connections ####

# Example OGR Connections (PostgreSQL)
ogr.gis.ogr=PG:host=gis-server port=5432 dbname=gis user=gis_user password=gis_pass
ogr.assets.ogr=PG:host=assets-server port=5432 dbname=assets user=assets_user password=assets_pass

# Example OGR Connections (MSSQLSpatial)
ogr.erp.ogr=MSSQL:driver={ODBC Driver 17 for SQL Server};server=erp-server;database=erp;uid=erp_user;pwd=erp_pass


```

##### Docker Compose

Use the docker compose **CONFIGURATION\_PATH** environment variable to set the correct path to the **db\_config.properties** file:

```yaml
  - CONFIGURATION_PATH=/data/georeports-data/
```

## Database Connections from Config Files

The following describes where you might find references to the connection names defined in **db\_config.properties** in your GeoReports Configuration files (.config).

The Config Files section describes these configuration settings in more detail.


##### Settings

The Settings section of each config file contains settings that relate to connecting to SQL Databases for producing labels and images from QGIS Layout Templates

```xml
<Settings>
    <QGIS>
      <QPTLayout>
        <SQLConnections>
          <Labels>gis</Labels>
          <Images>gis</Images>
        </SQLConnections>
      </QPTLayout>
    </QGIS>
    <Output>
      <PDF>
        <Metadata>
          <Title>Sample Report</Title>
          <Author>GeoReports</Author>
          <Subject>Sample Report PDF Document</Subject>
          <Keywords>Map, Property, @featurekey, @databasekey, @referencekey</Keywords>
        </Metadata>
      </PDF>
    </Output>
  </Settings>

```

##### Foreign Pages

Foreign SQL Pages use a connection name

```xml
    <Page type="Foreign">
      <PageGeneration include="true" />
      <ForeignSQLPages>
        <ForeignSQLPage>
          <SQL connection="gis">
<![CDATA[
SELECT
'https://domainname/path/application' || CHR(63) || 'paramname1=paramvalue1&featkey=' || @featurekey as doc,
'*' as docimportpages,
'web' AS doctype
]]>
          </SQL>
        </ForeignSQLPage>
      </ForeignSQLPages>
  </Page>

```

##### Map Scale Feature

<div id="bkmrk-using-a-sql-statemen">Map Scale determination can use a SQL Statement to retrieve the feature geometry to use to calculate the scale</div><div id="bkmrk--4">  
</div>```xml
<ScaleFeature type="SQL" multiplier="1.1">
  <SQL connection="gis" ogrDriver="PG:" table="tables=property.property" dialect=""><![CDATA[SELECT prop_no,ST_Envelope(geom) as geom from property.property WHERE prop_no = '@featurekey'
]]></SQL>
</ScaleFeature>
```

##### Map Features

Map Features can use a connection name

```xml
        <MapFeatures>
            <MapFeature type="SQL">

                <SQL connection="gis" ogrDriver="PG:" table="tables=property.property" dialect=""><![CDATA[SELECT geom from property.property WHERE prop_no = '@featurekey']]></SQL>

                <Brush alpha="1" red="100" green="100" blue="0"/>
                <Pen alpha="255" red="255" green="0" blue="0" width="2"/>

            </MapFeature>
        </MapFeatures>
```

##### Data Tables

Data tables can also use a SQL Statement to return data for a table

```xml
      <DataTables>
        <SQLDataTable caption="Land Information" nodata="No Information available" description="Data sourced from LINZ">
            <SQL connection="gis" colwidths="15,55,15,15">
<![CDATA[SELECT l.par_id as "Parcel ID", l.appellation AS "Appellation", l.area_m2 As "Area", l.land_no AS "Land No"
FROM property.land as l,
(SELECT geom FROM property.property WHERE prop_no = '@featurekey') as p
WHERE ST_Intersects(ST_Buffer(p.geom,-1),l.geom)
ORDER BY l.par_id]]>
            </SQL>
        </SQLDataTable>
      </DataTables>
```

> [Home](../README.md)
