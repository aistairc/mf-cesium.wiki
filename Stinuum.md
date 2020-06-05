# STINUUM (Spatio-Temporal continua on Cesium)

STINUUM is a JavaScript library to visualize and analyze moving objects on [Cesium](https://cesiumjs.org).
STINUUM imports OGC Moving Features JSON data and supports animated maps as well as static maps and a space-time cube for navigating the trajectory of moving objects over space and time. The main characteristics of STINUUM are as follows:
- Diverse geometry types to represent movements
- Multiscale data analysis in space and time
- Highly accessibility and lightweight deployment

## OGC Moving Features Encoding Extension - JSON
The current version of STINUUM allows only the OGC Moving Features JSON format. About the data format, please refer to:
https://github.com/opengeospatial/mf-json.

- - -

## Getting Started by Example

1. Clone this project.

```
$ git clone http://github.com/aistairc/mf-cesium
```

2. Install Node.js and run the following command to install the dependencies at the previous folder :

  ```
  $ cd Stinuum Web
  $ npm install
  ```
3. Start Cesium server

  ```
  $ node app.js
  ```
4. Enter http://localhost:8080 on your browser (Recommend [Chrome](https://www.google.com/intl/ko/chrome/)).
- - -