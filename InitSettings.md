# Initilization settings for `FaceJS.init` 

When you call FaceJS.init, you can specify some initilization parameters for your convenience, all options are able to set later on as well.

## `canvas` : string

Initialize the canvas with this ID for further use. Alternative would be to call `FaceJS.getContainer(canvas)` after initialization. 

## `autorender` : boolean

default : `true`

Your default setting of the autorender property when binding a FaceContainer. This property on the container performs rendering as soon anything renderable changes. Alternative would be to call the `container.render()` yourselves everytime you change a setting.

## `highlightColor` : number

The color, provide as number, used to highlight objects. See [FaceObject](FaceObject.md) for more information about highlighting.

Provide colors as hex notation. For example: `0xFF203040` which is in the 0xAARRGGBB layout, where AA, RR, GG and BB are the color components in hex. During highlighting, you probably wish for a semi-transparant color using the AA somewhere around 0xA0. 

## `canvasColor` : number

The color used during initialization and scene loading. 

## `scene` : string

The referenceID in XPO of the scene you wish to load immediatly after initialization. Manually would be `FaceJS.loadSceneFromXPO(...)`. 

### Sample usage

```javascript
    FaceJS.init("someurl", {
        canvas: "mycanvas",
        autorender: true,
        highlightColor: 0xFF304050 
        ...
    });
```