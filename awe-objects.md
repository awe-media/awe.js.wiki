# awe_v8_item

```get_data()```  - returns all data stored in the datastore  
```update()```  - utility method

$object.update({ $data }) is the equivalent of $datastore.update({ data:{ $data }, where: {id: this.id}}) 
```
awe.settings.update({ data: { view_mode: 'ar' }, where: {id: 'setting_id'} });
// the same result can be achieved by calling:
var s = awe.settings.view('setting_id');
s.update({ view_mode: 'ar' });
// the latter can be useful if you will be making multiple updates to the same object throughout your code.
```

# awe_object
*inherits from [awe_v8_item](#awe_v8_item)*

```value()```  - utility method to return $object.value


### awe_setting
*inherits from [awe_object](#awe_object)*


### awe_capability
*inherits from [awe_object](#awe_object)*


### awe_renderer

*inherits from [awe_object](#awe_object)*

`get_canvas()` - returns the &lt;canvas&gt; DOM element  
`get_three_renderer()` - returns the THREE.WebGLRenderer instance  
`set_size()` - sets the size of the &lt;canvas&gt; element  
```set_clear_color()``` - sets the renderer clear color.   
```set_shadow_map_type()``` - sets the shadow map type  
```render()``` - renders the awe.scene() using the awe.pov()   
 
### awe_scene
*inherits from [awe_object](#awe_object)*

```three_children()``` - returns the THREE.Scene.children array 
```get_three_scene()``` - returns the THREE.Scene instance  
```get_mesh()``` - alias for get_three_scene()  
```add($child)``` - adds an item to the scene. $child can be an awe_poi, awe_projection, awe_light, awe_pov or a THREE.Mesh  
```remove($child)``` - the opposite of add()  

### awe_event
*inherits from [awe_object](#awe_object)*

```register()``` - runs the register function (adds event listeners etc)  
```unregister()``` - the opposite of the above  


### awe_plugin
*inherits from [awe_object](#awe_object)*

```register()``` - runs the register function (adds event listeners etc)  
```unregister()``` - the opposite of the above  
```enable()``` - runs the enable function, plugins should be built to allow enabling / disabling it's functionality during runtime without removing event listeners  
```disable()``` - opposite of the above  

### awe_view
*inherits from [awe_object](#awe_object)*

```get_config()``` - returns the view config (read only)  
```load()``` - runs the load_handler (if defined). the load_handler should return a Promise object to allow smooth view.unload() -> load() chaining  
```unload()``` - runs the unload_handler (if defined). the unload_handler should return a Promise object to allow smooth view.unload() -> load() chaining  
```get_handler_data()``` - returns metadata available for the load and unload handlers  
```get_title()``` - returns the views title  

### awe_video_stream
*inherits from [awe_object](#awe_object)*

```attach_target($video_element, $identifier)``` - attaches a &lt;video&gt; element to the media stream, the $identifier is used to make debugging easier, this should a developer-friendly string.
```is_stream_ready()``` - returns boolean: stream exists and is playing  
```get_video_element()``` - returns the &lt;video&gt; element the stream is feeding data into  
```get_stream()``` - returns the MediaStream object  
```stop()``` - stops the MediaStream object  


### awe_texture
*inherits from [awe_object](#awe_object)*
```value()``` - returns the THREE.Texture instance
```is_video_texture()``` - returns boolean  
```autoplay()``` - returns boolean  
```play()``` - plays video texture (if texture is a video)  
```pause()``` - pauses video texture (if texture is a video)  
```stop()``` - stops (pause+rewind to start) video texture (if texture is a video)  
```update_video_texture()``` - gets called in the render() loop, draws the video frame to the canvas that the texture is using to get image data.  

### awe_material
*inherits from [awe_object](#awe_object)*

```value()``` - returns the THREE.Material instance

### awe_sound
*inherits from [awe_object](#awe_object)*

# awe_mesh_object
*inherits from [awe_object](#awe_object)*

```move_to($position[, $animation])``` - updates object position to the new coordinates  
```get_mesh()``` - returns the object mesh  
```material_data()``` - returns input data for the mesh material  
```texture_data()``` - returns input data for the material texture  
```texture()``` - returns the linked awe_texture instance  
```material()``` - returns the linked awe_material instance  
```three_texture()``` - returns THREE.Texture instance  
```three_material()``` - returns THREE.Material instance  
```autoplay_texture()``` - returns boolean if texture is a video and if it is set to autoplay  
```play_video_texture()``` - plays the video texture (if it is a video texture)  
```pause_video_texture()``` - pauses the video texture (if it is a video texture)  
```stop_video_texture()``` - stops (pause + rewind to start) the video texture (if it is a video texture)  
```get_screen_coordinates()``` - returns the viewport x,y position where the mesh is visible in the scene  
```parent()``` - returns the parent awe_mesh_object instance. if not set, returns the awe_scene  

### awe_pov
*inherits from [awe_mesh_object](#awe_mesh_object)*

```look_at_poi($poi_id)``` - updates pov() rotation so it faces the POI origin mesh  
```look_at_projection($projection_id)``` - updates pov() rotation so it faces the projection mesh  
```look_at($xyz)``` - updates pov() rotation so it faces the specified position. $xyz can be a THREE.Vector3, but can also be a plain object with x, y and z keys  
```set_aspect()``` - sets the pov() aspect  
```update_projection_matrix()``` - updates the pov() projection matrix  
```get_projection_matrix()``` - returns the pov() projection matrix  
```set_projection_matrix()``` - sets the pov() projection matrix    

### awe_projection
*inherits from [awe_mesh_object](#awe_mesh_object)*

```is_origin()``` - returns a boolean, whether the projection is a POI origin or not  
```is_clickable()``` - returns a boolean if projection is clickable or not  

### awe_poi
*inherits from [awe_mesh_object](#awe_mesh_object)*

```get_origin()``` - returns the origin mesh
```get_mesh()``` - alias for the above method

### awe_light
*inherits from [awe_mesh_object](#awe_mesh_object)*
