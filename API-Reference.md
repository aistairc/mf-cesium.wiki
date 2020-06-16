# STINUUM

```js
var viewer = new Cesium.Viewer;
var stinuum = new Stinuum(viewer)
```
| Name | Type | Default | Description |
| ---------- | :--------- | :---------- | :---------- |
|   viewer  |  Cesium.Viewer   |        |  Cesium.Viewer of a Cesium Application.     |

## Members

* __viewer__ : [Cesium.Viewer](https://cesiumjs.org/Cesium/Build/Documentation/Viewer.html)

> The reference of a base widget of Cesium.Viewer.


* __mode__ : String

> To Get the stinuum mode of the current viewer.

> There are three modes: '__STATICMAP__', '__SPACETIME__', and '__ANIMATEDMAP__'.

> Default Value :`"STATICMAP"`


* __geometryViewer__ : [Stinuum.GeometryViewer](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/GeometryViewer.md)

> To Get the GeometryViewer. It used to visualize MovingFeatures.


* __mfCollection__ : [Stinuum.MFCollection](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/MFCollection.md)

> To Get the mfCollection. It stores MovingFeatures data and manages.


* __directionRadar__ : [Stinuum.DirectionRadar](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/DirectionRadar.md)

> To Get the DirectionRadar. It used to determine Whether radar turns on or not.

> If you want to see direction radar, make `<div>` tag for radar visualization, then access this member.


* __temporalMap__ : [Stinuum.TemporalMap](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/TemporalMap.md)

> To Get the TemporalMap. It can draw a temporal thematic map.


* __propertyGraph__ : [Stinuum.PropertyGraph](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/PropertyGraph.md)

> To Get the PropertyGraph.

> If you want to see a graph about the property, make `<div>` tag for graph visualization, then access this member.


* __imageMarking__ : [Stinuum.Imagemarking](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/Imagemarking.md)

> To Get the Imagemarking.

> If you want to see an image about the property, make `<div>` tag for image visualization, then access this member.


* __pathDrawing__ : [Stinuum.PathDrawing](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/PathDrawing.md)

> To Get the path of MovingFeatures. 

> It is made using the temporalGeometry and [czml](https://github.com/AnalyticalGraphicsInc/czml-writer) format.


* __movementDrawing__ : [Stinuum.MovementDrawing](https://github.com/aistairc/mf-cesium/blob/master/Stinuum%20Web/js/mf-cesium/documentation/MovementDrawing.md)

> To Get the movement data from the MovingFeature. 

> It is made using the temporalGeometry and [czml](https://github.com/AnalyticalGraphicsInc/czml-writer) format.

---

## Methods

* __changeMode(mode)__

| Name | Type | Default | Description |
| ---------- | :--------- | :---------- | :---------- |
|   mode  |  String   |        |  (optional) It SHOULD be one of 'STATICMAP', 'SPACETIME', and 'ANIMATEDMAP'.  |