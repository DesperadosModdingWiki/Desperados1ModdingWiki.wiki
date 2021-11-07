# List of Files

<details>
  <summary>*.txt</summary>

  * shaders\blit_fragment.txt
  * shaders\blit_vertex.txt
  * shaders\desperados_fragment.txt
  * shaders\fill_fragment.txt
  * shaders\video_fragment.txt

</details>

# General

* The game originally used DDraw (DirectDraw) for rendering, but DDraw is now deprecated and the game uses OpenGL instead. As such, the shaders are written in [GLSL](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)). The game also uses SDL2, but only for event handling, not rendering.
* The shader code below has been slightly modified to make ite more readable

# blit_fragment

<details>
  <summary>blit_fragment.txt</summary>

  ```glsl
  in      vec2      var_uv;
  out     vec4      var_out;
  uniform sampler2D TEXTURE_RGB;
  uniform vec4      constant_color;
  
  void main()
  {
      var_out = texture(TEXTURE_RGB, var_uv) * constant_color;
  }
```

</details>

* `blit` is most likely referring to [bit blitting](https://en.wikipedia.org/wiki/Bit_blit).
* This is probably somehow connected to [aqrit.cfg]((https://github.com/DesperadosModdingWiki/Desperados1ModdingWiki/wiki/aqrit.cfg)) because that file contains configuration variables that start with `Blt`.

# blit_vertex

<details>
  <summary>blit_vertex.txt</summary>

  ```glsl
  out     vec2 var_uv;
  in      vec4 sg3d_position0;
  uniform vec4 sg3d_transform;
  uniform vec4 sg3d_uv;
  
  void main()
  {
      gl_Position = sg3d_position0;
  
      gl_Position.xy =
          gl_Position.xy
          * sg3d_transform.xy
          + sg3d_transform.zw;
      
      var_uv =
          sg3d_position0.xy
          * sg3d_uv.xy
          + sg3d_uv.zw;
  }
  ```

</details>

* `sg3d` could be referring to:
  * The [SolidGraph library](https://www.codeproject.com/articles/15554/solidgraph-cad-system).
  * [SG3d](http://fatra.cnr.ncsu.edu/~hmitaso/gmslab/appdoc/sg3d42_tut.html), a tool that can produce pseudo-3D images out of 2D images by using masks and elevation layers - this sounds pretty similar to what Desperados is doing under the hood.
* SG3d and SolidGraph could be related. It's hard to find information about either.
* Investigating the Linux build of the Desperados binary could shed light on the matter.

# desperados_fragment

<details>
  <summary>desperados_fragment.txt</summary>

  ```glsl
  in      vec2      var_uv;
  out     vec4      var_out;
  uniform sampler2D TEXTURE_RGB;
  uniform sampler2D TEXTURE_ALPHA;
  uniform vec4      colorkey_rgb;
  uniform vec4      alphakey_rgb;
  uniform vec4      constant_color;
  uniform vec4      alpha_constants;
  
  void main()
  {
      var_out = texture(TEXTURE_RGB, var_uv);
  
  #ifdef COLORKEY
      // color keying (cutout if color)
      {
          vec3 diff = var_out.rgb - colorkey_rgb.rgb;
          if (dot(diff, diff) < 0.00005)
          {
              var_out.a = 0;
          }
      }
  #endif
  
      // alpha keying (multiply background if color)
      {
          vec3 diff = var_out.rgb - alphakey_rgb.rgb;
          if (dot(diff, diff) < 0.00005)
          {
              var_out = vec4(0, 0, 0, alphakey_rgb.a);
          }
      }
  
  #ifdef ALPHA
  #ifdef ALPHARED
      float alpha = texture(TEXTURE_ALPHA, var_uv).r;
  #else
      float alpha = texture(TEXTURE_ALPHA, var_uv).b;
  #endif
      var_out.a *=
          min(alpha, alpha_constants.z)
          * alpha_constants.x
          + alpha_constants.y;
  #endif
  
      var_out *= constant_color;
  }
  ```

</details>

* This shader seems to basically sample textures and mask out RGB(0, 255, 0) (color keying?) as well as RGB(0, 0, 255) (alpha keying?).

# fill_fragment

<details>
  <summary>fill_fragment.txt</summary>

  ```glsl
  out     vec4 var_out;
  uniform vec4 fillcolor;
  
  void main()
  {
      var_out = fillcolor;
  }
  ```
</details>

* The purpose of this shader seems to be simply to fill an area with a certain color.

# video_fragment

<details>
  <summary>video_fragment.txt</summary>

  ```glsl
  in      vec2      var_uv;
  out     vec4      var_out;
  uniform sampler2D TEXTURE_VIDEO_Y;
  uniform sampler2D TEXTURE_VIDEO_U;
  uniform sampler2D TEXTURE_VIDEO_V;
  
  const mat3 yuv2rgb = mat3(
      1.000,  0.000,  1.596,
      1.000, -0.391, -0.813,
      1.000,  2.018,  0.000
  );
  
  void main()
  {
      float y = texture(TEXTURE_VIDEO_Y, var_uv).x;
      float u = texture(TEXTURE_VIDEO_U, var_uv).x;
      float v = texture(TEXTURE_VIDEO_V, var_uv).x;
  
      vec3 rgb = vec3(
          1.1643 * (y - 0.0625),
          u - 0.5,
          v - 0.5
      ) * yuv2rgb;
  
      var_out = vec4(rgb, 1.0);
  }
  ```

</details>

* This shader seems to convert YUV pixels contained by the .bik(?) videos to RGBA pixels.
