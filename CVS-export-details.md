# **WORK IN PROGRESS**
# FROM version 0.20.5

# Location
On Database export, files are exported to the Download folder:
/sdcard/Download/FastnFitness/export/2022_01_15_21_5_13/export_\<type\>_\<profil\>.csv

# Exported files

* export_Records_\<profile\>.csv : Contains all the records from free workout or from program workout for a specific \<profile\>
* export_BodyMeasures_\<profile\>.csv : Contains all the body measures for a specific \<profile\>

* export_BodyParts.csv : Contains all the body parts of the app.
* export_Exercises.csv : Contains all the exercises and machines of the app.
* export_Programs.csv : Contains all the programs of the app.
* export_ProgramTemplates.csv : Contains all the templates of the programs of the app.

# CSV columns

## export_Records_\<profile\>.csv

## export_BodyMeasures_\<profile\>.csv

## export_BodyParts.csv

## export_Exercises.csv

## export_Programs.csv

| Field  | Mandaroty | Type | Description |
| -------|------ | -------|------ |
| table  | mandatory  |string|Has to be "EFworkout" |
| name   | mandatory  |string| Name of the program |
| description | mandatory  |string| Description of the program |

## export_ProgramTemplates.csv

Similar to _export\_Records\_\<profile\>.csv_