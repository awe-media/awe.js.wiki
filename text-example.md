To setup a text object you need to make sure you have a valid [typface.js](http://gero3.github.io/facetype.js/) font file (see the [TextGeometry docs](https://threejs.org/docs/#Reference/Geometries/TextGeometry) for more info and other text parameter options.)

Then add a geometry block similar to that outlined below.

```
"geometry" : {
   "font_url" : "optimer_bold.typeface.js",   /// REQUIRED - currently must be .js not .json
   "parameters" : {
      "height" : "10", // depth of the extruded text
      "size" : "80"
   },
   "shape" : "text", 
   "text" : "awe.media", // put your text here
},
"material" : { ... },
"texture" : { ... }
```
