# FaceJS object 

Your entry point is the `FaceJS` object which has the following properties and methods:

- `isSupported` 
- `init`
- `getContainer` 


## `FaceJS.isSupported : boolean`

Return: *boolean*

Supported browsers are latest versions of: Edge, Chrome and Firefox. IE is unsupported.

Sample usage:

```javascript
        if (FaceJS.isSupported) {
            //your initialization code here
        }
```

## `FaceJS.init( url , settings) : Promise`

Async. Initaliazes and loads the library for realtime rendering. The url is your xpo environment. Resolves when everything is loaded. Do not use any other API functions before init! 

Return: *Promise< void >*

`url` : *string*
- Should start with `https://` and ends with a `/`, or else an exception is thrown.

`settings` : *object* (optional)

- Object with settings as descripted in [Initaliazation settings](InitSettings.md)  

### Samples 

Using with await
```javascript
    async function start() {
        //Initialize FaceJS
        await FaceJS.init("https://demo.picarioxpo.com/",
        {
            someSetting : true;
        });
        //Continue using the FaceJS api
    };
    start();
    
```
Using .then() 

```javascript
    
    //Initialize FaceJS
    FaceJS.init("https://demo.picarioxpo.com/",
        {
            someSetting : true;
        }
    ).then( function() {
         //Continue using the FaceJS api
    });
```   
    
## `FaceJS.getContainer( elem ) : FaceContainer`

If called the first time, it will initialize a canvas for FaceJS rendering. The canvas element is extended with a `container` property holding a `FaceContainer` object to interact with the canvas. The same container is also returned as a result of `getContainer` , giving you two options to interact further. See [FaceContainer](FaceContainer.md) for more info. 

return : *an new or existing instance of a `FaceContainer`* 

`elem` : *string* or *CanvasElement* 

Elem can be either a string of the DOM id property of a CanvasElement or the actual CanvasElement itself. During initialization (the first call), the width and/or height property of the canvas is read. After binding, you should **not** set the width and height property of the canvas directly anymore. See [Sizing](sizing.md) for more info. 


### Samples

Using the string. 

HTML

```html
    <canvas id="mycanvas"></canvas>
```

Javascript

```javascript
    let container = FaceJS.getContainer("mycanvas");
    await container.loadSceneFromXpo("somescene.pfs");

    //Or.. Other, but similar result  
    let cvs = document.getElementById("mycanvas");
    FaceJS.getContainer(cvs);
    await cvs.container.loadSceneFromXpo("somescene.pfs");
```
