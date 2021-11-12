This section covers the various drawing functions that are available in Libvita2d.

# Drawing Images on Screen

This section covers drawing textures (ex. PNG, JPEG, or BMP) to the screen using images. These images will need to be loaded into memory before these functions can be used.

### vita2d_draw_texture(vita2d_texture *, float, float)
***
Draws the full unaltered version of the loaded texture to the screen.
  
_Code_  
`vita2d_draw_texture(vita2d_texture *texture, float x, float y);`   
  
_Parameters_  
|Type|Name|Description|
|----|----|-----------|
|vita2d_texture *|texture|The pointer to your loaded texture|  
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  


### vita2d_draw_texture_rotate (vita2d_texture *, float, float, float)
***
Draws the full texture to the screen, and allows for rotation with the anchor point set to the center of the texture.  
  
_Code_  
`vita2d_draw_texture_rotate(const vita2d_texture *texture, float x, float y, float rad);`  
  
_Parameters_  
|Type|Name|Description|
|----|----|-----------|
|vita2d_texture *|texture|The pointer to your loaded texture|  
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.| 
|float|rad|The radians set for the rotation. The image will be rotated from the upper left corner.|

### vita2d_draw_texture_rotate_hotspot(vita2d_texture *, float, float, float, float, float)
***
Draws the full texture to the screen, and allows for rotation with the anchor point set in a user defined position.  
  
_Code_  
`vita2d_draw_texture_rotate_hotspot(const vita2d_texture *texture, float x, float y, float rad, float center_x, float center_y);`  
  
_Parameters_  
|Type|Name|Description|
|----|----|-----------|
|vita2d_texture *|texture|The pointer to your loaded texture|  
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.| 
|float|rad|The radians set for the rotation. The image will be rotated from the upper left corner.|
|float|center_x|The X position relative to the image that will be used as the anchor point for the rotation.| 
|float|center_y|The Y position relative to the image that will be used as the anchor point for the rotation.|  
  
### vita2d_draw_texture_scale(vita2d_texture *, float, float, float, float)
***
Draws the full texture to the screen, and provides image scaling options.
  
_Code_  
`vita2d_draw_texture_scale(const vita2d_texture *texture, float x, float y, float x_scale, float y_scale);`  
  
_Parameters_  
|Type|Name|Description|
|----------------|-------|----------------------------------| 
|vita2d_texture *|texture|The pointer to your loaded texture| 
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|x_scale|The X scale amount. Negative numbers can be used to flip the image on its X axis.|  
|float|y_scale|The Y scale amount. Negative numbers can be used to flip the image on its Y axis.| 
  
### vita2d_draw_texture_part(vita2d_texture *, float, float, float, float, float, float)
***
Draws a user defined portion of the loaded image to the screen.  

_Code_  
`vita2d_draw_texture_part(const vita2d_texture *texture, float x, float y, float tex_x, float tex_y, float tex_w, float tex_h);`  
  
_Parameters_  
|Type|Name|Description|
|----------------|-------|----------------------------------| 
|vita2d_texture *|texture|The pointer to your loaded texture| 
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|tex_x|The X position of the portion of the image that will be drawn on screen.|  
|float|tex_y|The Y position of the portion of the image that will be drawn on screen.|  
|float|tex_w|The width of the portion of the image that will be drawn on screen.|  
|float|tex_h|The height of the portion of the image that will be drawn on screen.|

### vita2d_draw_texture_part_scale (vita2d_texture, float, float, float, float, float, float, float, float)
***
Draws a user defined portion of the textures to the screen, and features the ability to scale the image.  

_Code_  
`vita2d_draw_texture_part_scale(const vita2d_texture *texture, float x, float y, float tex_x, float tex_y, float tex_w, float tex_h, float x_scale, float y_scale);
`  
  
_Parameters_  
|Type|Name|Description|
|----------------|-------|----------------------------------| 
|vita2d_texture *|texture|The pointer to your loaded texture| 
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|tex_x|The X position of the portion of the image that will be drawn on screen.|  
|float|tex_y|The Y position of the portion of the image that will be drawn on screen.|  
|float|tex_w|The width of the portion of the image that will be drawn on screen.|  
|float|tex_h|The height of the portion of the image that will be drawn on screen.|  
|float|x_scale|The X scale amount. Negative numbers can be used to flip the image on its X axis.|  
|float|y_scale|The Y scale amount. Negative numbers can be used to flip the image on its Y axis.|  


### vita2d_draw_texture_scale_rotate_hotspot(vita2d_texture *, float, float, float, float, float, float, float)
***
Draws the full texture to the screen, and allows for rotation using a user defined anchor point, and features the ability to scale the image. 

_Code_  
`vita2d_draw_texture_scale_rotate_hotspot(const vita2d_texture *texture, float x, float y, float x_scale, float y_scale, float rad, float center_x, float center_y);`  
  
_Parameters_  
|Type|Name|Description|
|----------------|-------|----------------------------------| 
|vita2d_texture *|texture|The pointer to your loaded texture| 
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|x_scale|The X scale amount. Negative numbers can be used to flip the image on its X axis.|  
|float|y_scale|The Y scale amount. Negative numbers can be used to flip the image on its Y axis.|  
|float|rad|The radians set for the rotation. The image will be rotated from the upper left corner.|
|float|center_x|The X position relative to the image that will be used as the anchor point for the rotation.| 
|float|center_y|The Y position relative to the image that will be used as the anchor point for the rotation.|  

### vita2d_draw_texture_scale_rotate (vita2d_texture, float, float, float, float, float)
***
Draws the full texture to the screen, features the ability to scale the image, and allows for rotation with the anchor point set to the center of the texture . 

_Code_  
`vita2d_draw_texture_scale_rotate(const vita2d_texture *texture, float x, float y, float x_scale, float y_scale, float rad);`  
  
_Parameters_  
|Type|Name|Description|
|----------------|-------|----------------------------------| 
|vita2d_texture *|texture|The pointer to your loaded texture| 
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|x_scale|The X scale amount. Negative numbers can be used to flip the image on its X axis.|  
|float|y_scale|The Y scale amount. Negative numbers can be used to flip the image on its Y axis.|  
|float|rad|The radians set for the rotation. The image will be rotated from the upper left corner.|

### vita2d_draw_texture_part_scale_rotate (vita2d_texture *, float, float, float, float, float, float, float, float, float)
***
Draws a user defined portion of the texture to the screen, features the ability to scale the image, and allows for rotation with the anchor point set to the center of the user defined portion of the texture. 


_Code_  
`vita2d_draw_texture_part_scale_rotate(const vita2d_texture *texture, float x, float y, float tex_x, float tex_y, float tex_w, float tex_h, float x_scale, float y_scale, float rad);
`  
  
_Parameters_  
|Type|Name|Description|
|----------------|-------|----------------------------------| 
|vita2d_texture *|texture|The pointer to your loaded texture| 
|float|x|The X position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|y|The Y position of the texture relative to the screen. The upper left corner of the image will be placed at this position.|  
|float|tex_x|The X position of the portion of the image that will be drawn on screen.|  
|float|tex_y|The Y position of the portion of the image that will be drawn on screen.|  
|float|tex_w|The width of the portion of the image that will be drawn on screen.|  
|float|tex_h|The height of the portion of the image that will be drawn on screen.|  
|float|x_scale|The X scale amount. Negative numbers can be used to flip the image on its X axis.|  
|float|y_scale|The Y scale amount. Negative numbers can be used to flip the image on its Y axis.|  
|float|rad|The radians set for the rotation. The image will be rotated from the upper left corner.|


# Other Drawing Functions
This section covers the additional drawing functions which do not utilize textures. (Ex. Shapes, Lines, and Pixels).

### vita2d_draw_pixel(float x, float y, unsigned int color);
***
Draws a single pixel on the user defined section of the screen using a user defined color.

_Code_

`vita2d_draw_pixel(float x, float y, unsigned int color);`

|Type|Name|Description|
|----------------|-------|----------------------------------| 
|float|x|The X position of the pixel.|
|float|y|The Y position of the pixel.|
|unsigned int|color|The color of the pixel. `RGBA8(r,g,b,a)`|


### vita2d_draw_line(float x0, float y0, float x1, float y1, unsigned int color);
***
Draws a line using a user defined starting point and ending point, while using a user defined color.

_Code_

'vita2d_draw_line(float x0, float y0, float x1, float y1, unsigned int color);'

|Type|Name|Description|
|----------------|-------|----------------------------------|
|float|x0|The starting X position of the line.|
|float|y0|The starting Y position of the line.|
|float|x1|The ending X position of the line.|
|float|y1|The ending Y position of the line.|
|unsigned int|color|The color of the line. `RGBA8(r,g,b,a)`|


### vita2d_draw_rectangle(float x, float y, float w, float h, unsigned int color);
***
Draws a rectangle placing the upper left corner at a user defined position, using a user defined width and height, while using a user defined color.

_Code_

`vita2d_draw_rectangle(float x, float y, float w, float h, unsigned int color);`
|Type|Name|Description|
|----------------|-------|----------------------------------|
|float|x|The X position of the upper left corner of the rectangle.|
|float|y|The Y position of the upper left corner of the rectangle.|
|float|w|The width of the rectangle.|
|float|h|The height of the rectangle.|
|unsigned int|color|The color of the rectangle. `RGBA8(r,g,b,a)`|


### vita2d_draw_fill_circle(float x, float y, float radius, unsigned int color);
***
Draws a circle placing the origin point at the center of the circle.

_code_

`vita2d_draw_fill_circle(float x, float y, float radius, unsigned int color);`

|Type|Name|Description|
|----------------|-------|----------------------------------|
|float|x|The x position of the center of the circle.|
|float|y|The y position of the center of the circle.|
|float|radius|The radius of the circle.|
|unsigned int|color|The color of the circle. `RGBA8(r,g,b,a)`|