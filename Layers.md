# Collection Layer

- All moving features in Stinuum is managed by Layers.  
  
  + Collection Layer and Feature Layer.  
  
- When uploading a file, the MF-JSON's _**"name”**_ property value is added to the Collection Layer.  
  
  + If the _**“name”**_ property does not exist, it is displayed as the file name  
  
- When users click on an item (MovingFeatureCollection) in the Collection Layer, it adds a list of MovingFeatures in the Feature Layer.  
  
  + In this case, if MovingFeature’s _**“name”**_ property does not exist, Stinuum temporary make a name by add number to the item name in the Collection Layer.  
  + ex) Item name in Collection Layer: **example_data** / Item name in Feature Layer: **example_data_1**
  
![Layer1](https://github.com/aistairc/geograsp/blob/cesium-web2/Stinuum%20Web/js/mf-cesium/documentation/image/Layer1.png)  

# Feature Layer   
  
- When users click on an item (MovingFeature) in the Feature Layer  
  
    + The temporalGeometry of selected MovingFeature visualized on the map.
    + The temporalProperties of selected MovingFeature can view via clicking the _**“GRAPH”**_ and _**“IMAGE”**_ button.
  
![Layer2](https://github.com/aistairc/geograsp/blob/cesium-web2/Stinuum%20Web/js/mf-cesium/documentation/image/Layer2.png)
