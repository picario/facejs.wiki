# FaceJS - clientside rendering 

FaceJS library let you render, texturize, colorize Picario Scene files directly in the browser, without roundtrips to the server. This is especially usefull in situations where you need interaction and direct response. 

## Quick start

1. Add the current facelib.js from your Picario XPO environment to your html page.

```html
<script type="text/javascript" src="https://demo.picarioxpo.com/facejs/facelib-0-9-1.js"> </script>
```
2. Add a canvas with an id
```html
<canvas id="mycanvas"> 
```
3. Add some javascript to your page.
```javascript
    async function start() {
        await FaceJS.init("https://demo.picarioxpo.com/", {
            canvas: "mycanvas"
            scene : "samplescene.pfs"
            autorender : true;
        });
        // continue using FaceJS calls here.
        
    }
    start();
```

And you have just rendered your first picario scene in the browser!

## Features

- Realtime performance to build interactive visual applications.
- Use anything as a texture: Ofcourse you can use all your Picario XPO textures, but also drag/drop local images, most image-like HTML elements: `<image>`, a `<canvas>` or even `<video>` on your webpage. Or use another rendered scene as new texture. 



## Read more..

A good starting point is the [FaceJS](FaceJS.md) page, this will guide you to all the options and possibilities. Another option is to look at our samples. They are plain html files, with all the javascript inside. Take a look at: <TODO SAMPLE URL>. 


## Comparison XPO Render API vs FaceJS 

Both Picario's library give high quality renders, but they differ in purpose. To help you choose the best solution, we gathered some use cases. 


- Many different scenes needs to be displayed at the same time
    - Use XPO Render API. Although FaceJS supports mulitple scenes at the same time, in practice (due to memory and browser limitations) this is limitted to a couple (4) of scenes at the same time. 

- Library usage
    - XPO Render API just requests images, no client side libraries are needed.
    - FaceJS requires a download of a library.
- Load time
    - FaceJS will have an initialization time. 
    - XPO Render API will respond immediatly on requests.
- Data tranfers
    - FaceJS needs around 1.3 Mb to download it's engine. 
    - XPO Render API needs to download an image on every render.
    - Rule of thumb: whenever you need more then 5-10 renders of a scene, FaceJS will be more efficient in terms of DataTransfer size. 
- Interactive
    - XPO Render API needs to transfer it's render every single time. This makes it impractical for interactive applications. 
    - FaceJS is designed to be used interactive!
- Compatability
    - XPO Render API just returns an image. Which is acceptible by almost every system.
    - FaceJS requires a modern browser (Chrome, Firefox, Edge, Safari)
- Mobile/Offline
    - XPO Render API is an online service
    - FaceJS makes it possible to build offline and mobile. Please contact us when you require a offline version.
 - Custom and dynamic textures
    - XPO Render API hardly supports texturing. 
    - FaceJS can use almost anything as a texture: a canvas with customer drawing; Images from XPO, but also local images, even video or webcam captures and other scenes can be used as texture. All without roundtrips to the server.


## Remarks and limitations

To get the best experience for your customer, use scene files which are optimized for the size you need! A lot of 'useless' rendering power is spilled when you try to use, for example 5000px based scene, when you only display at a size of 1000px. Keep in mind that FaceJS is limitted to (internal) 2048px in maximum output. Just don't use scenes above this size, although loading them is supported. 

In some situations, file sizes itself (scenes, textures) are limitted to 8 Mb in size. You will get errors when trying to use bigger files. 


