## Texture Compression

You can use *glraw* to compress your textures and save memory on your graphics card. If you haven't heard of texture compression yet, this [Wikipedia article](http://en.wikipedia.org/wiki/Texture_compression) should be a good starting point. Basically you lose some visual quality in favor of less used bandwidth and memory.

#### Example

Command for creating an uncompressed raw file:
`>glraw-cmd -f GL_RGB -t GL_UNSIGNED_BYTE image.png`

Command for creating a compressed raw file: 
`>glraw-cmd --compressed-format GL_COMPRESSED_RGB_S3TC_DXT1_EXT image.png`  

|     | uncompressed | compressed |
| ------------ | ------------ | ------------- |
| Result | [[images/uncompressed_cat.png|alt=uncompressed cat]] [show full size capture](images/uncompressed_cat.png) | [[images/compressed_cat.png|alt=compressed cat]] [show full size capture](images/compressed_cat.png) |
| Detail | [[images/uncompressed_cat_detail.png|alt=uncompressed cat detail]] | [[images/compressed_cat_detail.png|alt=compressed cat detail]] |
| Size | 882px x 586px, **1559.38 KiB** | 882px x 586px, **259.90 KiB** (ratio: 6:1) | 
| Format | `GL_RGB` | `GL_COMPRESSED_RGB_S3TC_DXT1_EXT` |
| Type | `GL_UNSIGNED_BYTE` | - |

#### Notes
When you want to load a compressed image, use `glCompressedTexImage2D` instead of `glTexImage2D`.

## Image Processing

You can pass *glraw* a fragment shader, which is applied just before the image is written into its target file.

#### Example

__Blurring__  
_Command:_ `glraw-cmd --shader data/blur.frag dog_on_pillows.jpg`  
_Fragment Shader:_ [Source](https://github.com/hpicgs/glraw/blob/version-0.4/data/blur.frag)

[Input](images/dog_on_pillow.png) | [Output](images/dog_on_pillow_blurred.png)




