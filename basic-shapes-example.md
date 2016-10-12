A number of predefined shapes that are available in THREE are also available out of the box in awe.  
Below code creates a projection for each shape available.   
Please note that lathe and tube shapes require additional THREE params in order to be created.

```javascript
awe.pois.add({ 
  id: 'center', 
  position: { x: 0, y: 0, z: 0 }
});
awe.projections.add({ 
  id: 'center', 
  geometry: {
    shape:'sphere',
    radius: 1,
  },
  material:{ 
    type: 'phong',
    color: 0xFF00ff,
  },
  position: { x: 0, y: 0, z: 0 }
}, { poi_id: 'center' });



// path for tube geometry 
var CustomSinCurve = THREE.Curve.create(
  function ( scale ) { //custom curve constructor
    this.scale = (scale === undefined) ? 1 : scale;
  },
  function ( t ) { //getPoint: t is between 0-1
    var tx = t * 3 - 1.5,
    ty = Math.sin( 2 * Math.PI * t ),
    tz = 0;
    
    return new THREE.Vector3(tx, ty, tz).multiplyScalar(this.scale);
  }
);
var path = new CustomSinCurve( 10 )

// points for lathe geometry
var points = [];
for ( var i = 0; i < 10; i ++ ) {
  points.push( new THREE.Vector3( Math.sin( i * 0.2 ) * 15 + 50, 0, ( i - 5 ) * 2 ) );
}

var geometries = [
  {
    shape:'cube',
    x: 10,
    y: 20,
    z: 30
  },
  {
    shape:'sphere',
    radius: 10
  },
  {
    shape:'cylinder',
    radiusTop: 20,
    radiusBottom: 40,
    height: 25,
    openEnded: true
  },
  {
    shape:'octahedron',
    radius: 20
  },
  {
    shape:'plane',
    width: 30,
    height: 50
  },
  {
    shape:'tetrahedron',
    radius: 40
  },
  {
    shape:'torus',
    radius: 25,
    tube: 15
  },
  {
    shape:'torusknot',
    radius: 25,
    tube: 15,
    q: 10,
    p: 45
  },
  {
    shape:'tube',
    path: path,
    radius: 30,
    closed: false
  },
  {
    shape:'text',
    text: 'awe.js',
    parameters: {
      size: 20,
      height: 70,
      curveSegments: 4,

      font: "helvetiker",
      weight: "normal",
      style: "normal",

      bevelThickness: 2,
      bevelSize: 1.5,
      bevelEnabled: true,

      material: 0,
      extrudeMaterial: 1
    }
  },
  {
    shape:'lathe',
    points: points
  }
];

var angle = THREE.Math.degToRad(360 / geometries.length),
  distance = 200;

for (var i=0,l=geometries.length; i<l; i++) {
  var x = distance * Math.cos(angle*i),
    y = distance * Math.sin(angle*i);
  
  var color = '0x'+(Math.floor(Math.random()*16777215).toString(16));
  awe.pois.add({ 
    id: 'poi_'+i, 
    position: { x: x, y: 0, z: y }
  });
  awe.projections.add({ 
    id: 'projection_'+i, 
    geometry: geometries[i],
    material:{ 
      type: 'phong',
      color: color,
    },
    position: { x: 0, y: 0, z: 0 }
  }, { poi_id: 'poi_'+i });
}
```
