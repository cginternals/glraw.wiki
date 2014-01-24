## Texture Compression

You can use *glraw* to compress your textures and save memory on your graphics card. If you haven't heard of texture compression yet, this [Wikipedia article](http://en.wikipedia.org/wiki/Texture_compression) should be a good starting point. Basically you lose some visual quality in favor of less used bandwidth and memory.

### Example
![Uncompressed Small Cat][[/images/uncompressed_cat.png|width=100px]]

_Size:_ 884x558

__Uncompressed__  
[Image](images/uncompressed_cat.png)|[Detail](images/uncompressed_hair.png)

_Command:_ `glraw-cmd -f GL_RGB -t GL_UNSIGNED_BYTE image.png`  
_Format:_ `GL_RGB`  
_Type:_ `GL_UNSIGNED_BYTE`  
_Raw Size:_ 1559.376 kB  


__Compressed__  
[Image](images/compressed_cat.png) |
[Detail](images/compressed_hair.png)

_Command:_ `glraw-cmd --compressed-format GL_COMPRESSED_RGB_S3TC_DXT1_EXT image.png`  
_Compressed Format:_ `GL_COMPRESSED_RGB_S3TC_DXT1_EXT`  
_Raw Size:_ 259.896 kB  

### Notes
When you want to load a compressed image, use `glCompressedTexImage2D` instead of `glTexImage2D`.

## Image Processing

You can pass GLraw a fragment shader, which is applied just before the image is written into a file.

### Example

__Blurring__  
_Command:_ `glraw-cmd --shader data/blur.frag dog_on_pillows.jpg`  
_Fragment Shader:_ [Source](https://github.com/hpicgs/glraw/blob/version-0.4/data/blur.frag)

[Input](images/dog_on_pillow.png) | [Output](images/dog_on_pillow_blurred.png)




