
- FaceJS object -> multiple FaceContainers
- FaceContainer -> multiple FaceObjects
- FaceObjects -> color or a texture or text (FaceText)

## FaceJS
- Your main entry
- Can hold multiple FaceContainers: extend HTML Canvas Elements. 

## FaceContainers 
- Created by FaceJS.getContainer(canvas)
- Can load scenes from XPO.
- Holds one or more FaceObjects

## FaceObject
- Part of one FaceContainer
- Texture : from different sources: XPO, element, local file
- Color
- Text : FaceTexture. Created by FaceJS.setText(text);

## FaceText
- font, text, style, color

