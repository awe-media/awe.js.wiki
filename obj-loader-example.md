```
awe.pois.add({ 
  id: 'duck', 
  position: { x: 0, y: -2, z: 0 },
  scale: { x: 2, y: 2, z: 2 },
});
awe.projections.add({ 
  id: 'duck', 
  geometry: {
    path: 'models/obj/duck.obj'
  },
  material: {
    path: 'models/obj/duck.mtl' // optional and only applied if this .mtl if referenced within the .obj
  },
  position: { x: 0, y: 0, z: 0 },
  rotation: { x: 0, y: 180, z: 0 },
}, { poi_id: 'duck' });
```
