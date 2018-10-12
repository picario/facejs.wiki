# Sizes

Dimension of the scene and canvas can be tricky. Please read carefully.

## Scene size and canvas size

Any scene in your XPO can be loaded, no matter the dimension, but it's highly recommended to limit the width/height of a scene to about 2000 pixels max due to memory consumption and rendering speed!

Internal rendering, coloring and texturing is always done at the size of the original scene, whatever the canvas size. Please note that memory and performance will improve significantly if you keep the scene dimension close to the actual displayed canvas size.

You won't gain much with a high scene size because the destination canvas of a render, will never exceed a size of 2048 pixels either width or height. You cán however scale up the canvas with css! In other words: the `canvas.width` and `canvas.style.width` are totally different things. `canvas.width` determines the actual `pixels` holding the canvas, `canvas.style.width` is about the display size of the canvas. See the fullscreen demo.

The original scene size as well as the intrensic size of the canvas determines the render performance. Ofcourse this is important for interactive and responsive applications. We recommend to use a canvas size of what is actually needed, skip the css scaling of the canvas, and use a scene with a size close to the actually displayed size.

## Canvas size

You can set the canvas size in HTML, like

```html
    
    <!-- use max size -->
    <canvas id="mycanvas"></canvas>
    <!-- limit width to max 600, but height don't care. -->
    <canvas id="mycanvas" width="600px"></canvas> 
    <!-- limit width to max 600, but height don't care. --> 
    <canvas id="mycanvas" height="600px"></canvas>
    <canvas id="mycanvas" width="600px"  height="600px"></canvas>
```

The html size will be used as the default setting for the final size. The sizes are limitted to 2048. If the width or height is not set in the html, the default maxvalue (2048) is implied.

The width/height of the canvas are read only once: during the first `FaceJS.getContainer` call. If you need to change it after the binding, use the `maxwidth` or `maxheight` properties of the provided `FaceContainer` for changes afterwards.

**Note** :You should **not** set the width/height of the canvas after binding!

## Canvas sizing with CSS

Todo : explain css scaling. Special usecase could be a full screen interactive background render. See sample (todo).




