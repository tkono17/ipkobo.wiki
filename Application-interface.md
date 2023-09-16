## Application commands

| Method | Arguments | Description |
|:-------|:----------|:------------|
| list/addImage <name> <path> <width> <height> <xoffset> <yoffset>| | |
| list/addImagesFromJson <jsonFileName> | | |
| analysis/setInputImages <name1> [, <name2>] | | |
| analysis/select <analysisName> | | |
| analysis/setParameter <name> <value> | | |
| analysis/run | | |

## Methods of the application model
The public methods of the application model.

| Method | Arguments | Description |
|:-------|:----------|:------------|
| addAnalysis(name, analysis) | | |
| addImage(imageData) | | |
| addImagesFromJson(jsonFileName) | | |
| selectImages(images) | | |
| selectAnalysis(name) | | |
| currentAnalysis() | | |

Methods of the analysis class
| Method | Arguments | Description |
|:-------|:----------|:------------|
| setInputImages | | |
| setParameter | | |
| run() | | |
| imageToAnalyze() | | |
| outputImages() | | |
| outputData() | | |
| clear() | | |


