# Graph  
  
- The Graph function provides a button for showing graphs according to the ParametricValues ​​data in temporalProperties of MF-JSON.  
  
    + Click the “GRAPH” button to display a list of ​​whose type is “Mesaure” and “Text” ParametricValues  
  
        + If type is “Measure”, all values ​​of interpolation described in the MF-JSON standard can be used. e.g., “Discrete”, “Step”, “Linear” and “Regression”
        + If type is “Text,” only “Discrete” and “Step” values ​​of interpolation can be used.
        + If type is “Image”, it can be supported by the Image function.

![Graph1](https://github.com/aistairc/geograsp/blob/cesium-web2/Stinuum%20Web/js/mf-cesium/documentation/image/Graph1.png)
  
- If users have selected more than one ParametricValues, users can choose one of them ​at the top of the graph window.  
- If users select a specific region in the graph window, it creates a new time boundary based on the value of the corresponding x-axis (time). It then shows only a MovingFeature data corresponding to the new time boundary.  
  
![Graph2](https://github.com/aistairc/geograsp/blob/cesium-web2/Stinuum%20Web/js/mf-cesium/documentation/image/Graph2.png)
  
  
![Graph3](https://github.com/aistairc/geograsp/blob/cesium-web2/Stinuum%20Web/js/mf-cesium/documentation/image/Graph3.png)