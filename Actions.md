Application actions

# Actions on the application model
## Action at the application level
| Action | Description | Arguments |
|:------ |:----------- |:--------- |
| addImage | | |
| addAnalysis | | |
| removeImage | | |
| clear | | |
| save | | |

## Action for the analysis
| Action | Description | Arguments |
|:------ |:----------- |:--------- |
| setInputImage | | |
| addInputImage | | |
| setParameter | | |
| run | | |
| clear | | |

# User actions from GUI
## GUI panels
* Image list
* Control panel
* Details panel
* Message panel

## Basic application actions
| Action | Description | Arguments |
|:------ |:----------- |:--------- |
| openImage | Open image by showing a file dialog | - |
| addControl | Add a new control panel | Name of the control |
| selectImage | Select image for analyses | Image name |

## Actions for ImageControl
| Action | Description | Arguments |
|:------ |:----------- |:--------- |
| selectImage | Select image for the analysis | Image name|
| setParameter | Set parameter value | Parameter name and value |
| run | Run the analysis | - |

# Actions on the view
Update the view to reflect the state of the model.
| Action | Description | Arguments |
|:------ |:----------- |:--------- |
| updateImageList | | |
| updateControlPanel | | part (all\|image\|parameters)|
| updateGallery | | |

