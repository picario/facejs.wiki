# FaceContainer object 

The FaceContainer object is provided via the property `canvas.container` of a binded canvas, or as a result of `FaceJS.getContainer(elem)`. See [FaceJS](FaceJS.md) for more info.

General properties
- `autorender : boolean`
- `maxwidth : number`
- `maxheight : number`
- `objects[]  : FaceObject`
- `canvas : canvas`
- `hasScene : boolean` 

Methods

- `loadSceneFromXpo(referenceid)`
- `getObjectFromEvent(evt)`
- `getObjectFromPoint(x ,y)`
- `render()`

GUI properties

- `handleTextureMove: boolean`
- `handleTextureDrop: boolean`
- `handleTextureResize: boolean`

## `autorender : boolean`

If set to true, all changes in either the loaded scene or the underlying objects, like the colors or textures, will automatically call the render action. Default is : true.

In case you set multiple items on an object, don't worry about triggering too many render request, because they are combined automaticly.  

## `maxwidth : number` 

Set the maximum width of the destination canvas. Defaults to the width provided by the html or other to the maximum scene width. If none is provided in the html, the html specifies a default width of 300px. See [sizing](sizing.md) for more information.

## `maxheight : number`

Same as maxwidth, except default html heigt of a canvas is 150px. 

## `objects[]  : FaceObject`

Once the scene is loaded, this provides access to the FaceObject's. See [FaceObject](FaceObject.md) for more information.

## `canvas`

Returns the associated canvas of this container.

### Example

```javascript
    //once a canvas is binded with FaceJS.getContainer(..)
    let mycanvas = container.canvas;
    // or other way around, find container of a canvas.
    let container = canvas.container;

    // We recommend to always use, to make sure it is always initialized.
    let container = FaceJS.getContainer(canvas);

```

## `hasScene : boolean`

Returns true when the container has a loaded Scene.

## `loadSceneFromXpo(referenceid) : Promise`

Load the scene, by referenceid as specified in XPO. You can find this ID when you open a scene and find the `settings` tab. This functions is awaitable and returns a promise. Wait for the promise before you continue other operations!

In case the loaded scene's aspect ratio doesn't match the provided canvas, the canvas is scaled during this proces. See [sizing](sizing.md) for more information.

The `FaceJS.canvasColor` is used to color the canvas during loading.

For optimum experience and performace, both in rendering and download time, select your scenes carfeully: use scenes with size similar to what is going to be displayed. Optimize the backing image of our scene for good filesize.    

### Sample

```javascript
    
    async function load() {
        //wait for loading before using the container further.
        await container.loadSceneFromXpo("someid.pfs");
        //
    }
```

## `getObjectFromEvent ( evt ) : FaceObject`

returns : `FaceObject` or `null`

This method will give you the FaceObject in the scene, if any, based on the coordinates found in the DOM mouse event. 

evt : `MouseEvent object`

Object as provided by DOM events like `onmouseover`, `onmousemove`, etc.  

See [FaceObject](FaceObject.md) for more information.

### Sample

```javascript
    //add handler to the canvas
    container.canvas.addEventListener("mousemove", mymousemove);

    function mymousemove( evt ) {
        let om = getObjectFromEvent(evt);
        //make sure it's not null..
        if (om) {
            //highligt this object!
            om.highlight=true;
        }
    }
```

## `getObjectFromPoint(x , y) : FaceObject` 

returns : `FaceObject` or `null`

This method will give you the FaceObject in the scene, if any, based on the relative coordinates you provide. 

`x, y` : a value between 0.0 and 1.0.

Due to different scaling options, you must provide the relative x/y coordinates with respect to the current dimensions. `x=0` means most left of the image and `x=1` the right, etc. Using `getObjectFromMouseEvent` is more convenient if you want to respond on mouse events.

### Sample

```javascript

    //Get coordinates at point 50,50
    let rect = this.canvas.getBoundingClientRect();
    let x = 50 / rect.width;
    let y = 50 / rect.height;
    let om = getObjectFromPoint(x,y);
    //make sure it's not null
    if (om) {
        //Do something with the FaceObject.
    }
```

## `handleTextureMove: boolean`

When set to true, moving textures (setting the placingPoint) is automaticly handled.
If you need finer control of these events, we recommend to implement your own handlers. See [Snippets](Snippets.md) for directions.

## `handleTextureDrop: boolean`

When set to true, the container allows drag-n-drop of local images on the objects who support texture loading. You might want to pay attention to the `sizeMode` of the object. See [FaceObject](FaceObject.md).

## `handleTextureResize: boolean`

When set to true, any mousewheel usage, while hovering above a textured object, will result in re-scaling the texture.

