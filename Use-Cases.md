## Texture Compression

You can use *glraw* to compress your textures and save memory on your graphics card. If you haven't heard of texture compression yet, this [Wikipedia article](http://en.wikipedia.org/wiki/Texture_compression) should be a good starting point. Basically you lose some visual quality in favor of less used bandwidth and memory.

#### Example

|     | uncompressed | compressed |
| ------------ | ------------ | ------------- |
| Result | [[images/uncompressed_cat.png|alt=uncompressed cat]] [show full size capture](images/uncompressed_cat.png) | [[images/compressed_cat.png|alt=compressed cat]] [show full size capture](images/compressed_cat.png) |
| Detail | [[images/uncompressed_cat_detail.png|alt=uncompressed cat detail]] | [[images/compressed_cat_detail.png|alt=compressed cat detail]] |
| Size | 882px x 586px, **1559.38 KiB** | 882px x 586px, **259.90 KiB** (ratio: 6:1) | 
| Format | `GL_RGB` | `GL_COMPRESSED_RGB_S3TC_DXT1_EXT` |
| Type | `GL_UNSIGNED_BYTE` | - |

For these images, the following commands where used:
 * Uncompressed: `>glraw-cmd -f GL_RGB -t GL_UNSIGNED_BYTE image.png`
 * Compressed: `>glraw-cmd --compressed-format GL_COMPRESSED_RGB_S3TC_DXT1_EXT image.png`

**Note**: When you want to load a compressed image, use `glCompressedTexImage2D` instead of `glTexImage2D`.

## Image Processing

You can pass a fragment shader to *glraw*, which is executed within a temporary OpenGL context. The shader gets executed when all requested image modifiers were applied, just before the image is written into its target file.

#### Example

With the following command, the input image can be blurred:
`glraw-cmd --shader gaussblur.frag dog_on_pillows.png`

Source of `gaussblur.frag`:

```glsl
#version 330

uniform sampler2D image;
uniform int width;
uniform int height;

in vec2 texCoord;

layout(location = 0) out vec4 fragColor;

const int blurSize = 31;

void main()
{   
    vec2 texelSize = 1.0 / vec2(width, height);

    vec4 color = vec4(0.0);
    vec2 hlim = vec2(-blurSize * 0.5 + 0.5);

    for (int x = 0; x < blurSize; ++x) {
        for (int y = 0; y < blurSize; ++y) {
            vec2 offset = vec2(x, y);

            offset += hlim;
            offset *= texelSize;
            
            color += texture(image, texCoord + offset);
        }
    }
    fragColor = color / (blurSize * blurSize);
}
``` 

| [[images/dog_on_pillow.png|alt=dog on pillow input]] | [[images/dog_on_pillow_blurred.png|alt=dog on pillow output]] |
| ------------ | ------------ |




