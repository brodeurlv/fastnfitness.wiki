# **WORK IN PROGRESS**
# FROM version 0.20.5

# Changes in 0.20.5
* Exercise type are now exported in text
* Units are now exported in text
* Changes column name "poids" by "weight" in Record csv
* Changes column name "mesure" by "measure" in Body measure csv
* Programs and Program templates are now exported


# Location
On Database export, files are exported to the Download folder:
/sdcard/Download/FastnFitness/export/2022_01_15_21_5_13/export_\<type\>_\<profil\>.csv

# Exported files

* export_Records_\<profile\>.csv : Contains all the records from free workout or from program workout for a specific \<profile\>
* export_BodyMeasures_\<profile\>.csv : Contains all the body measures for a specific \<profile\>

* export_BodyParts.csv : Contains all the custom body parts of the app.
* export_Exercises.csv : Contains all the exercises and machines of the app.
* export_Programs.csv : Contains all the programs of the app.
* export_ProgramTemplates.csv : Contains all the templates of the programs of the app.

# CSV columns

## export_Records_\<profile\>.csv

## export_BodyParts.csv

| Field  | Mandatory | Type | Description |
| -------|------ | -------|------ |
| table  | mandatory  | string | Has to be "EFmachines" |
| custom_name| mandatory  | string | Name of the body part |
| custom_picture | optional | string | NOT SUPPORTED YET |

Note:a body part and a muscle is different even is both could be linked. 
A body part is something that you can **measure **in cm or in (size of the right biceps for example or size of hips).
A muscle is something that you can **use **like quadriceps. The muscle list cannot be edited in the app.

```
table,custom_name,custom_picture
EFbodyparts,Left small finger,
```
## export_BodyMeasures_\<profile\>.csv

| Field  | Mandatory | Type | Description |
| -------|------ | -------|------ |
| table  | mandatory  | string | Has to be "EFbodymeasures" |
| date | mandatory  | string | Name of the exercise |
| bodypart_label| optional | string | Description of the exercise |
| type| optional | enum: "strengh", "cardio", "isometric" | Type of exercise |
| bodyparts| optional | interger list | List of muscles separated by ";". See table below.  |
| favorites| optional | boolean: "true" or "false" | Is this exercise part of favorite exercises |

```
table,date,bodypart_label,mesure,profil_id,unit
EFbodymeasures,2022-01-16,Petit doigt,9.0,1,cm
EFbodymeasures,2022-01-10,Petit doigt,5.0,1,cm
EFbodymeasures,2021-12-08,Poids,24.0,1,kg
EFbodymeasures,2021-12-08,Graisse,77.0,1,%
EFbodymeasures,2021-12-08,Muscles,41.666664,1,%
EFbodymeasures,2021-12-08,Eau,8.333334,1,%
EFbodymeasures,2021-12-07,Muscles,173.75,1,%
EFbodymeasures,2021-12-07,Eau,8.3,1,%
```

## export_Exercises.csv

| Field  | Mandatory | Type | Description |
| -------|------ | -------|------ |
| table  | mandatory  | string | Has to be "EFmachines" |
| name   | mandatory  | string | Name of the exercise |
| description | optional | string | Description of the exercise |
| type| optional | enum: "strengh", "cardio", "isometric" | Type of exercise |
| bodyparts| optional | interger list | List of muscles separated by ";". See table below.  |
| favorites| optional | boolean: "true" or "false" | Is this exercise part of favorite exercises |

|Muscles | Number|
|----|----|
|ABDOMINAUX | 0|
|ADDUCTEURS | 1|
|BICEPS | 2|
|TRICEPS | 3|
|DELTOIDS | 4|
|MOLLETS | 5|
|PECTORAUX | 6|
|DORSEAUX | 7|
|QUADRICEPS | 8|
|ISCHIOJAMBIERS | 9|
|LEFTBICEPS | 10|
|RIGHTBICEPS | 11|
|LEFTTHIGH | 12|
|RIGHTTHIGH | 13|
|LEFTCALVES | 14|
|RIGHTCALVES | 15|
|WAIST | 16|
|NECK | 17|
|BEHIND | 18|
|WEIGHT | 19|
|FAT | 20|
|BONES | 21|
|WATER | 22|
|MUSCLES | 23|
|TRAPEZIUS | 24|
|OBLIQUES | 25|
|SHOULDERS | 26|
|SIZE | 27|
|GLUTES | 28|
```
table,name,description,type,bodyparts,favorites
EFmachines,Example 1,,strength,9;10;12;13,false
EFmachines,Example 2,,strength,2;5;6;7;11,false
EFmachines,Iso Machine,,isometric,,true
EFmachines,NewRecord,,cardio,,false
```

## export_Programs.csv

| Field  | Mandatory | Type | Description |
| -------|------ | -------|------ |
| table  | mandatory  |string|Has to be "EFworkout" |
| name   | mandatory  |string| Name of the program |
| description | optional |string| Description of the program |

Example: 
```
table,name,description
EFworkout,Program 1,Description 1
EFworkout,Program 2,Description 2
```

## export_ProgramTemplates.csv

Similar to _export\_Records\_\<profile\>.csv_