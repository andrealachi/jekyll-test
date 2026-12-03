# QGIS SoilWise GeoPackage Toolkit

## QGIS Tools for Working with the SoilWise GeoPackage

A collection of **ready-to-use** QGIS models and Python-based processing **tools** for managing, analysing, and transferring GeoPackage data with just a few clicks.

The toolkit includes compact and reproducible workflows for data transformation, joins, statistical summaries, and the selective transfer of missing records between source and target GeoPackages.

In addition to the processing models, the toolkit provides a set of custom Python tools that can be installed directly in the QGIS Processing Toolbox. These tools support the creation, management, and transfer of complex SoilWise entities, such as Soil Bodies and Soil Derived Objects, including their related geometries and relationships.

Some tools also support the creation and transfer of additional geometry layers associated with Soil Bodies and Soil Derived Objects. Although these layers are not part of the standard GeoPackage structure, they can extend its functionality while complying with the SoilWise data model and its implementation guidelines.

Together, these tools enable the rapid creation, extension, and migration of SoilWise-compliant datasets across GeoPackages.


> [!WARNING]
> Controllare i link di questo gruppo e rimuovere le pagine dalla cartella Qgis

### QGIS Model
[How to Use Processing Models in QGIS](./how_to_use_models.md)  
[Incremental GeoPackage Data Transfer](./Incremental_Data_Transfer_Tool.md)  
[Mean Profile pH](./ph.md)  
[Soil Organic Carbon (SOC) 0–30 cm](./soc.md)  

### Python Tools
[Create Soil Body Layer](./Tool_Create_Soil_Body_Geometry.md) <br>
[Copy Soil Body Between GeoPackages](./Tool_Copy_Soil_Body_Geometry.md)  <br>
[Create Soil Derived Object Layer](./Tool_Create_Soil_Deriver_ObjectGeometry.md)  <br>
[Copy Soil Derived Object Between GeoPackages](./Tool_Copy_Soil_Deriver_Object_Geometry.md)  
