
- 1 FaceJS -> multiple FaceContainers
- 1 FaceContainer -> multiple FaceObjects
- 1 FaceObjects -> color or a texture or text (FaceText)

## FaceJS
- main entry
- can hold multiple FaceContainers -> extend HTML Canvas elements. 
- Created by FaceJS.getContainer(canvas).

## FaceContainers 
- can load scenes from XPO.
- holds one or more FaceObjects

## FaceObject
- texture : from different sources: XPO, element, local file
- color
- text : FaceTexture. Created by FaceJS.setText(text);

## FaceText
- font, text, style, color

