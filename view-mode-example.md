The below functionality requires including the awe.rendering_effects.js plugin and it's dependencies (THREE StereoEffect.js and VREffect.js) on your page.

Two view modes are available: 'ar' and 'vr'.  
AR automatically adds a projection to the pov() in the far back of the scene (on the far clipping plane) and scales it to fill the pov() frustum entirely maintaining the camera video stream aspect ratio. This mode will add an awe.video_stream() if one was not started already.  
VR hides the above projection (if one exists). VR is the default view mode. This mode will NOT pause / stop / remove the video stream. 

To switch the view mode either specify it in settings in awe.init() or use:
```javascript
awe.settings.update({
  data: {
    value: 'ar'
  },
  where: {
    id: 'view_mode'
  }
});
```
To render in stereo mode either specify it in settings in awe.init() or use:
```javascript
awe.settings.update({
  data: {
    value: 'stereo'
  },
  where: {
    id: 'view_count'
  }
});
```
