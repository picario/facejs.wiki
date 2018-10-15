# Snippets

FaceContainer has some built-in GUI event handlers for common use cases, like drag n drop of images as textures, or save as png option.

If you want to implement these options on your own, here are some snippets to get you started.

## drag and drop image 

```javascript
    //after FaceJS.Init(..,
    container.canvas.addEventListener("drop", dropHandler);
    container.canvas.addEventListener("dragover", dragOverHandler);

    function dropHandler(ev) {
        // Prevent default behavior (Prevent file from being opened)
        ev.preventDefault();
        var file;
        if (ev.dataTransfer.items) {
                if (ev.dataTransfer.items[0].kind === 'file') {
                    file = ev.dataTransfer.items[0].getAsFile();
                }
            } else {
                // Use DataTransfer interface to access the file(s)
                file = ev.dataTransfer.files[0];
            }
            //check if a file was provided.
            if (file) {
                //convert coordinates of mouse to an object
                let dropObject = container.getObjectFromEvent(ev);
                if (dropObject) {
                    dropObject.loadTextureFromElem(file);
                }
            }
        }

        function dragOverHandler(ev) {
			ev.preventDefault();
		} 
    

```