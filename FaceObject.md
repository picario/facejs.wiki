The FaceObject gives you access to all the render, color and texture options of one of the objects in a scene.

They are accessible via the `objects` array of a `FaceContainer`, once a scene is loaded.

Information properties
- `id : number`
- `isColorObject : boolean`
- `name : string`

Methods

- `clear()`
- `setColorByArgb(a,r,g,b)`
- `setColorByNumber(color)`
- `setText(text)`
- `loadTextureFromXpo(reference)`
- `loadTextureFromUrl(url)`
- `loadTextureFromElem(elem)`

Texture properties
- `highlight`
- `gloss`
- `contrast`
- `repeat`
- `dropX`
- `dropY`
- `placingPointX`
- `placingPointY`
- `width`
- `height`
- `transformation`
- `offsetX`
- `offsetY`
- `rotation`

Sizing

- `surfaceWidth : number (readonly)`
- `surfaceHeight : number (readonly)`
- `texturePixelWidth : number (readonly)`
- `texturePixelHeight : number (readonly)`
- `sizeMode : TextureSizeMode`



## `id : number`

Returns the id, which is the index of this FaceObject in `container.objects[]`. 

## `isColorObject : boolean`

If true, this object only supports coloring. The methods `loadTextureFromXpo`, `loadTextureFromUrl` and `loadTextureFromElem` will have no effect. 

## `name : string`

The name of the object as specified in the scene.

## `clear()`

Removes any color or texture from this object. All texture properties are set to their default values. If case you want to re-use the current texture properies, onto another texture, don't call clear.

## `setColorByArgb(a,r,g,b)`

Apply a color on this object. 
The alpha (a), red (r), green (g) and blue (b) components are expected to be between 0 and 255.

### Example

```javascript
    //Make object 0 blue.
    container.objects[0].setColorByArgb(255,0,0,200);
```

## `setColorByNumber(color)`

Apply a color on this object based a colornumber.
The format is ARGB, for example: 0xFF0000C0 results in a opaque blue color.

## `setText(text:string) : FaceText`

Set some text as a texture on this object.
Returns a FaceText object for further manipulation of the text.
See [FaceText](facetext.md) for more information.

### Example

```javascript
    container.objects[0].sizeMode=4; //set to SurfaceFit
    let ft = container.objects[0].setText("Hello world");
    ft.font = "New Courier";
```

## `loadTextureFromXpo(reference) : Promise`

Loads a texture from your xpo environment by it's reference id and uses the render settings as found in xpo.

It returns a promise. So, wait for it, before you continue.


## `loadTextureFromUrl(url) : Promise`

Load a texture from a given url. Any image which can be loaded by an `<image>`  object in the browser is good (jpeg, png, bmp, etc..)

Wait for the promise.

Beware of the browser's CORS restrictions when using 'remote' url calls! You cannot load an image from most public websites directly due to this restriction. Most used workaround is to let your webserver/host perform the requests, acting as a proxy, and give the browser the idea that the image is retrieved locally. 

Texture properties are not available, so you might which to change the default texture properties.


### Example

```javascript
    //load image from current website:
    await container.objects[0].loadTextureFromUrl("/images/someimage.jpg");

    //load image from remote url. 
    //this could fail due to CORS restrictions.
    await container.objects[0].loadTextureFromUrl("https://www.images.sample/house1.jpg");

```


## `loadTextureFromElem(elem) : Promise`

Load a texture from a given element. 
*elem* can be a `string`, `CanvasElement` , `ImageElement`, `VideoElement` but also a `File` and `Blob` .


`string` : If a string is provided, it is used as the ID of a DOM element. This element should be a Canvas, Image or Video element. 

```html
    <image id="myimageid" src="someurl.jpg"> 
```
```javascript
    container.objects[0].loadTextureFromElem("myimageid");
```

You can also provide the element directly, like, for example:

```javascript
    let img = document.getElementById("myimageid");
    container.objects[0].loadTextureFromElem(img);
```

With the Image element, make sure that the image is completly loaded. One way to change the image and respond to it is:

```javascript
    let img = document.getElementById('myimageid');
    //wait for the image to finish loading
    img.onload = () => {
        //image loaded, use it as texture!
        container.objects[0].loadTextureFromElem(img);
    }; 
    img.src = "newimageurl";
```

And yes, the Canvas element can be another Face enabled container. You can use one scene to be a texture to another scene.

You can also pass a `File` object. This is available to support texture loading from the local machine. You can create a `File` an `<input type=file>` or a `drop` event. See one of the samples.

## Texture properties

Texture properties can be set directly. For example
```javascript
    container.objects[0].placingPointX = 0.2; 
```

## `highlight`

When set to true, the object is highlighted during the next render pass. The color used is : `FaceJS.highlightColor` and can be set during initialization. 

## Other texture properties

The following properties require a value between 0.0 and 1.0.
`gloss` ,`contrast`, `dropX`, `dropY`, `placingPointX`, `placingPointY`

If you provide a value<0 , this is seen as 0 and >1 is seen as 1.

`repeat` : boolean. repeat the texture or not.

`width` and `height`
These are sizes in mm, indicating how big the texture is wrapped on the object. See sizeMode for automatic set these properties. Or use the surfaceWidth / surfaceHeight to determine these paramaters.

`transformation`
A number (enum) with the following settings
- Normal = 0,
- Rotate180 = 1,
- Rotate90L = 2,
- Rotate90R = 3,
- FlipY = 4,
- FlipX = 5,
- FlipX90L = 6,
- FlipX90R = 7


`offsetX` and `offsetY` 

Relative coordinates on the surface plane. Values between -1.0 and 1.0 are allowed. Useful when you need to place an texture without repeat (for example logo's) onto a surface. In case you use a repeatable texture, use the placingPointX and placingPointY instead.

`rotation` 

Free rotation of the texture. Values in degrees, between 0 and 360.

## Sizing properties

`surfaceWidth : number (readonly)`  
`surfaceHeight : number (readonly)` 

The underlying surface dimensions in **mm** ! These properties can be usefull to determine the width/height setting (which are also in mm) of the texture, in case you use textures outside XPO.

In case this object has multiple surfaces attached, FaceJS will use the largest surface attached.

- `texturePixelWidth : number (readonly)`
- `texturePixelHeight : number (readonly)`

If a texture is loaded, this provide you the dimension of the original texture (in pixels). Usefull to determine aspect ratio's to determine the width/height setting (in mm) 

- `sizeMode : number`


sizeMode can help you with the calculation of the width/height (in mm) with respect to the texture and surface dimension. 

The setting is used directly after a texture is applied, to calculate the width/height parameter. Also, when sizeMode is changed, the (re)calculation will take place.

NB: When you use a PFT file, the final dimensions are fixed/baked into the PFT file and this sizeMode option is ignored.

- 0 = Normal ; Calculate the width and height based on the texture pixels (assuming 72 dpi) or, in case of an texture from XPO, use the render settings from XPO.

- 1 = Leave ; Don't touch the width and height settings. Usefull when you have set the values yourselve before loading a texture.

- 2 = SurfaceMap ; Set to width and height exactly to the surface dimension. This might break the aspect ratio of the texture, but completly covers up the surface.

- 3 = SurfaceFill ; Make sure the complete surface is filled. Keeping the original aspect ratio. Some parts of the texture might not be visible.

4 = SurfaceFit ; Make sure the complete texture is visible and keep the original aspect ratio. In `repeat=false` render mode, this might result in a surface not completly filled.




