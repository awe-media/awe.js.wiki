# awe.js API overview

NOTE: awe_v8 objectstores (see the awe_v8-api) support a set of standard functions including list, add, view, update and delete.

## read/write variables
```
awe.AUTO_DETECT_DEVICE_TYPE
awe.debug
awe.debug_verbose
awe.scene_needs_rendering
awe.origin.* (THREE.Vector3 e.g. awe.origin.x)
```

## general error handler
```
awe.error_handler(e, debug)
```

## action based functions
```
awe.detect_capabilities(done)
awe.setup_scene(io)
awe.setup_stream(io)
awe.init(io)
awe.ready()
awe.render()
```

## getter functions for commonly used objects
```
awe.device_type()
awe.pov()
awe.renderer()
awe.scene()
awe.video_stream()
```

## custom utility object for convenience
```
awe.util.*
```

## awe_v8 objectstores that define a scene's context
```
awe.capabilities.*
awe.events.*
awe.plugins.*
awe.povs.*
awe.renderers.*
awe.scenes.*
awe.settings.*
awe.video_streams.*
```

## custom utility object for convenience
```
awe.util.*
```

## awe_v8 objectstores that define a scene's context
```
awe.capabilities.*
awe.events.*
awe.plugins.*
awe.povs.*
awe.renderers.*
awe.scenes.*
awe.settings.*
awe.video_streams.*
```

## awe_v8 object stores that define a scene's content
```
awe.pois.*
awe.projections.*
awe.materials.*
awe.textures.*
awe.sounds.*
awe.lights.*
```
