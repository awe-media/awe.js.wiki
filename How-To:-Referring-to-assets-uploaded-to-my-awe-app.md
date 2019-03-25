This gives you an overview of how you can link to or reference the different types of assets you have uploaded to the media library within your awe app.

# Referring to uploaded images
Once you upload an image to your media library you can click on the (i) button to get the asset id. You can then use this in your img tag src like normal. Here's a detailed explanationo on how to do this that includes a tip on cachebusting too. This is important to ensure that your user's browsers only download new images when they have really been updated.

- Open the window you are using for uploading your files to the media library
- Open the javascript console and enter document.cookie='enabled_console=1' then hit return
- Reload this page
- Enter this text into the javascript console then hit enter

```
// NOTE: This is a temporary helper function you can add via your web console
//       This is not intended to be permanently added to your awe app
function make_img_tag(asset_id) {
  var asset = application.current_app.assets[asset_id];
  if (asset) {
    var last_updated = application.current_app.assets[asset_id].last_updated.replace(/\D/g,'');
    return '<img src="/files/assets/'+asset_id+'-'+last_updated+'/texture1.png" />';
  } else {
    console.log("asset id:"+asset_id+" does not exist");
  }
}
```

Now you're ready to start uploading/editing
- Open the media library for your app and upload an image file there.
- Once it's finished transcoding click on the (i) button to get the asset id (e.g. 12345) and copy this asset id
- Enter the text below into the javascript console updating it to use the asset id you copied above, then hit enter

```
make_img_tag(12345)
```
- You will see some text like this output

```
/files/assets/12345-201903120049259536300/texture1.png
```
- Copy this URL path and us it in the img tag you enter into the text panel of your Display Hint (or similar).

```
<img src="/files/assets/12345-201903120049259536300/texture1.png" />
```
