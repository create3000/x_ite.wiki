Custom Shaders
==============

When you display your 3D models with X\_ITE, by default it will use the Gouraud shader. This is a versatile shader that can cover a lot of your rendering needs. If this is not enough there is also a Phong shader available, adjustable with the browser shading option per scripting.

However, you will often want to perform special effects or special cases for your materials. To do this you will need to write a custom shader.

Example
=======

\[X3DCanvas src="http://media.create3000.de/components/X3D/WaterQuality/WaterQuality.x3d"\][![shader ](../../uploads/2017/08/shader.png "[Tags]")](http://create3000.de/wp-content/uploads/2017/08/shader.png)\[/X3DCanvas\]

Shaders and Shader Definition
=============================

WebGL uses the GLSL language to write shaders that can be run across all browsers. With X\_ITE you create your own shader using ComposedShader and ShaderPart nodes and than attach the ComposedShader to the *shader* field of an Appearance node and that is a child''s play with Titania.

X3D
---

```
#X3D V3.3 utf8

DEF Timer TimeSensor {
  loop TRUE
}

Transform {
  children Shape {
    appearance Appearance {
      material ImageTexture {
        url "image.png"
      }
      shaders DEF Shader ComposedShader {
        inputOnly  SFTime set_time
        language "GLSL"
        parts [
          ShaderPart {
            url "data:x-shader/x-vertex,#version 300 es
// Vertex Shader
...
uniform float set_time
...
"
          }
          ShaderPart {
            type "FRAGMENT"
            url "data:x-shader/x-fragment,#version 300 es
// Fragment Shader
...
"
          }
        ]
      }
    }
    geometry ElevationGrid { }
  }
}

ROUTE Timer.time TO Shader.set_time
```

Once the X3D is defined we can now write the vertex and the fragment shader source. This is a simple example where a texture is applied to the geometry.

Vertex Shader
-------------

```
#version 300 es

precision mediump float;

uniform mat4 x3d_TextureMatrix [x3d_MaxTextures];
uniform mat4 x3d_ModelViewMatrix;
uniform mat4 x3d_ProjectionMatrix;
 
in vec4 x3d_TexCoord;
in vec4 x3d_Vertex;

out vec4 texCoord;

void
main ()
{
  texCoord = x3d_TextureMatrix [0] * x3d_TexCoord;

  gl_Position = x3d_ProjectionMatrix * x3d_ModelViewMatrix * x3d_Vertex;
}
```

Fragment Shader
---------------

```
#version 300 es

precision mediump float;

uniform sampler2D x3d_Texture2D [x3d_MaxTextures];

in vec4 texCoord;

out vec4 x3d_FragColor;

void
main ()
{
  x3d_FragColor = texture (x3d_Texture2D [0], vec2 (texCoord));
}
```

Lighting and Transparency
=========================

Lighting is enabled if a Material node is available. If a transparent Material node is attached to the Appearance of the Shape node, the Shape is treated as transparent and thus the shader.

Data Type Mapping
=================

A ComposedShader node provides the capability to define custom fields like the Script node it does, these fields are then mapped to GLSL uniform variables. They are automatically updated and can be of any access type (initializeOnly, inputOnly, outputOnly or inputOutput).

Node fields
-----------

<table class=" table"><thead><tr><th scope="col">X3D texture type</th><th scope="col">GLSL variable type</th></tr></thead><tbody><tr><td>X3DTexture2DNode</td><td>sampler2D</td></tr><tr><td>X3DEnvironmentTextureNode</td><td>samplerCube</td></tr></tbody></table>

X3D field types to GLSL data types
----------------------------------

<table class=" table"><thead><tr><th scope="col">X3D field type</th><th scope="col">GLSL variable type</th><th scope="col"></th></tr></thead><tbody><tr><td>SFBool</td><td>bool</td><td></td></tr><tr><td>SFColor</td><td>vec3</td><td></td></tr><tr><td>SFColorRGBA</td><td>vec4</td><td></td></tr><tr><td>SFDouble</td><td>float</td><td></td></tr><tr><td>SFFloat</td><td>float</td><td></td></tr><tr><td>SFImage</td><td>int \[ \]</td><td>(width, height, comp, array)</td></tr><tr><td>SFInt32</td><td>int</td><td></td></tr><tr><td>SFMatrix3d</td><td>mat3</td><td></td></tr><tr><td>SFMatrix3f</td><td>mat3</td><td></td></tr><tr><td>SFMatrix4d</td><td>mat4</td><td></td></tr><tr><td>SFMatrix4f</td><td>mat4</td><td></td></tr><tr><td>SFNode</td><td>see node fields table</td><td></td></tr><tr><td>SFRotation</td><td>mat3</td><td>3×3 matrix representation</td></tr><tr><td>SFString</td><td>not supported</td><td></td></tr><tr><td>SFTime</td><td>float</td><td></td></tr><tr><td>SFVec2d</td><td>vec2</td><td></td></tr><tr><td>SFVec2f</td><td>vec2</td><td></td></tr><tr><td>SFVec3d</td><td>vec3</td><td></td></tr><tr><td>SFVec3f</td><td>vec3</td><td></td></tr><tr><td>SFVec4d</td><td>vec4</td><td></td></tr><tr><td>SFVec4f</td><td>vec4</td><td></td></tr><tr><td colspan="4">- - - - - -

</td></tr><tr><td>MFBool</td><td>bool \[ \]</td><td></td></tr><tr><td>MFColor</td><td>vec3 \[ \]</td><td></td></tr><tr><td>MFColorRGBA</td><td>vec4 \[ \]</td><td></td></tr><tr><td>MFDouble</td><td>float \[ \]</td><td></td></tr><tr><td>MFFloat</td><td>float \[ \]</td><td></td></tr><tr><td>MFImage</td><td>int \[ \]</td><td>(width, height, comp, array, width ...)</td></tr><tr><td>MFInt32</td><td>int \[ \]</td><td></td></tr><tr><td>MFMatrix3d</td><td>mat3 \[ \]</td><td></td></tr><tr><td>MFMatrix3f</td><td>mat3 \[ \]</td><td></td></tr><tr><td>MFMatrix4d</td><td>mat4 \[ \]</td><td></td></tr><tr><td>MFMatrix4f</td><td>mat4 \[ \]</td><td></td></tr><tr><td>MFNode</td><td>see node fields table</td><td></td></tr><tr><td>MFRotation</td><td>mat3 \[ \]</td><td>3×3 matrix representation</td></tr><tr><td>MFString</td><td>not supported</td><td></td></tr><tr><td>MFTime</td><td>float \[ \]</td><td></td></tr><tr><td>MFVec2d</td><td>vec2 \[ \]</td><td></td></tr><tr><td>MFVec2f</td><td>vec2 \[ \]</td><td></td></tr><tr><td>MFVec3d</td><td>vec3 \[ \]</td><td></td></tr><tr><td>MFVec3f</td><td>vec3 \[ \]</td><td></td></tr><tr><td>MFVec4d</td><td>vec4 \[ \]</td><td></td></tr><tr><td>MFVec4f</td><td>vec4 \[ \]</td><td></td></tr></tbody></table>

Built-in Variables
==================

A ComposedShader defines a number of special variables for the various shader stages. These built-in variables have special properties. They are usually for communicating with certain fixed-functionality. By convention, all predefined variables start with »x3d\_«; no user-defined variables may start with this.

<table class=" table"><thead><tr><th scope="col">Type</th><th scope="col">Name</th><th scope="col">Comment</th></tr></thead><tbody><tr><td>uniform float</td><td>x3d\_LogarithmicFarFactor1\_2</td><td>this is a uniform value for logarithmic depth buffer computed as 1.0 / log2 (farplane + 1.0).</td></tr><tr><td>uniform int</td><td>x3d\_GeometryType</td><td>x3d\_Points, x3d\_Lines, x3d\_Geometry2D, x3d\_Geometry3D</td></tr><tr><td colspan="3">- - - - - -

</td></tr><tr><td>uniform int</td><td>x3d\_NumClipPlanes</td><td>number of clip planes in x3d\_ClipPlane</td></tr><tr><td>uniform vec4</td><td>x3d\_ClipPlane \[x3d\_MaxClipPlanes\]</td><td>clip plane array</td></tr><tr><td>uniform x3d\_FogParameters</td><td>x3d\_Fog</td><td>see table »Uniform Struct x3d\_FogParameters«</td></tr><tr><td>uniform x3d\_PointPropertiesParameters</td><td>x3d\_PointProperties</td><td>see table »Uniform Struct x3d\_PointPropertiesParameters«</td></tr><tr><td>uniform x3d\_LinePropertiesParameters</td><td>x3d\_LineProperties</td><td>see table »Uniform Struct x3d\_LinePropertiesParameters«</td></tr><tr><td>uniform x3d\_FillPropertiesParameters</td><td>x3d\_FillProperties</td><td>see table »Uniform Struct x3d\_FillPropertiesParameters«</td></tr><tr><td></td><td></td><td></td></tr><tr><td>uniform bool</td><td>x3d\_ColorMaterial</td><td>true if X3DColorNode attached</td></tr><tr><td>uniform bool</td><td>x3d\_Lighting</td><td>true if X3DMaterialNode attached</td></tr><tr><td>uniform int</td><td>x3d\_NumLights</td><td>Number of lights in x3d\_LightSource</td></tr><tr><td>uniform x3d\_LightSourceParameters</td><td>x3d\_LightSource \[x3d\_MaxLights\]</td><td>see table »Uniform Struct x3d\_LightSourceParameters«</td></tr><tr><td colspan="3">- - - - - -

</td></tr><tr><td>uniform bool</td><td>x3d\_SeparateBackColor</td><td>if true back colors are available</td></tr><tr><td>uniform x3d\_MaterialParameters</td><td>x3d\_FrontMaterial</td><td>see table »Uniform Struct x3d\_MaterialParameters«</td></tr><tr><td>uniform x3d\_MaterialParameters</td><td>x3d\_BackMaterial</td><td>set if x3d\_SeparateBackColor is true</td></tr><tr><td colspan="3">- - - - - -

</td></tr><tr><td>uniform int</td><td>x3d\_NumTextures</td><td>number of textures in texture arrays.</td></tr><tr><td>uniform int</td><td>x3d\_TextureType \[x3d\_MaxTextures\]</td><td>x3d\_TextureType2D, x3d\_TextureType3D, x3d\_TextureTypeCubeMapTexture</td></tr><tr><td>uniform sampler2D</td><td>x3d\_Texture2D \[x3d\_MaxTextures\]</td><td>texture from Appearance texture field</td></tr><tr><td>uniform samplerCube</td><td>x3d\_CubeMapTexture \[x3d\_MaxTextures\]</td><td>texture from Appearance texture field</td></tr><tr><td>uniform x3d\_TextureCoordinateGeneratorParameters</td><td>x3d\_TextureCoordinateGenerator \[x3d\_MaxTextures\]</td><td>see table »Uniform Struct x3d\_TextureCoordinateGeneratorParameters«</td></tr><tr><td colspan="3">- - - - - -

</td></tr><tr><td>uniform ivec4</td><td>x3d\_Viewport</td><td>viewport position and size</td></tr><tr><td>uniform mat4</td><td>x3d\_ProjectionMatrix</td><td>projection matrix of the camera</td></tr><tr><td>uniform mat4</td><td>x3d\_ModelViewMatrix</td><td>this is the product of object's transformation matrix and the inverse x3d\_CameraSpaceMatrix</td></tr><tr><td>uniform mat3</td><td>x3d\_NormalMatrix</td><td>object's normal matrix; this is the inverse transpose of the 3×3 submatrix of x3d\_ModelViewMatrix</td></tr><tr><td>uniform mat4</td><td>x3d\_TextureMatrix \[x3d\_MaxTextures\]</td><td>object's texture matrix defined by nodes derived from X3DTextureTransformNode</td></tr><tr><td>uniform mat4</td><td>x3d\_CameraSpaceMatrix</td><td>transformation matrix of the camera</td></tr><tr><td colspan="3">- - - - - -

</td></tr><tr><td>attribute float</td><td>x3d\_FogDepth</td><td>fog depth of the vertex overriding Fog.visibilityRange; available if FogCoordinate is attached</td></tr><tr><td>attribute vec4</td><td>x3d\_Color</td><td>color of the vertex; available if X3DColorNode is attached</td></tr><tr><td>attribute vec4</td><td>x3d\_TexCoord0</td><td>texture coordinate of the vertex from channel 0</td></tr><tr><td>attribute vec4</td><td>x3d\_TexCoord1</td><td>texture coordinate of the vertex from channel 1</td></tr><tr><td>attribute vec3</td><td>x3d\_Normal</td><td>normal of the vertex</td></tr><tr><td>attribute vec4</td><td>x3d\_Vertex</td><td>vertex coordinate, **required**</td></tr></tbody></table>

Uniform Struct x3d\_FogParameters
---------------------------------

<table class=" table"><thead><tr><th>Type</th><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>int</td><td>type</td><td>x3d\_LinearFog, x3d\_ExponentialFog</td></tr><tr><td>vec3</td><td>color</td><td></td></tr><tr><td>float</td><td>visibilityRange</td><td></td></tr><tr><td>mat3</td><td>matrix</td><td>inverse fog space matrix, rotation and scale components</td></tr><tr><td>bool</td><td>fogCoord</td><td>true if FogCoordinate is attached, otherwise false</td></tr></tbody></table>

Uniform Struct x3d\_LightSourceParameters
-----------------------------------------

<table class=" table"><thead><tr><th>Type</th><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>int</td><td>type</td><td>x3d\_DirectionalLight, x3d\_PointLight, x3d\_SpotLight</td></tr><tr><td>vec3</td><td>color</td><td></td></tr><tr><td>float</td><td>ambientIntensity</td><td></td></tr><tr><td>float</td><td>intensity</td><td></td></tr><tr><td>vec3</td><td>attenuation</td><td></td></tr><tr><td>vec3</td><td>location</td><td>location of light in view space coordinates</td></tr><tr><td>vec3</td><td>direction</td><td></td></tr><tr><td>float</td><td>beamWidth</td><td></td></tr><tr><td>float</td><td>cutOffAngle</td><td></td></tr><tr><td>float</td><td>radius</td><td></td></tr><tr><td>mat3</td><td>matrix</td><td>inverse light space matrix, rotation and scale components</td></tr></tbody></table>

Uniform Struct x3d\_MaterialParameters
--------------------------------------

<table class=" table"><thead><tr><th>Type</th><th>Name</th></tr></thead><tbody><tr><td>float</td><td>ambientIntensity</td></tr><tr><td>vec3</td><td>diffuseColor</td></tr><tr><td>vec3</td><td>specularColor</td></tr><tr><td>vec3</td><td>emissiveColor</td></tr><tr><td>float</td><td>shininess</td></tr><tr><td>float</td><td>transparency</td></tr></tbody></table>

Uniform Struct x3d\_PointPropertiesParameters
---------------------------------------------

<table class=" table"><tbody><tr><th style="width: 40px;">Type</th><th style="width: 153px;">Name</th><th style="width: 0px;">Comment</th></tr><tr><td style="width: 40px;">float</td><td style="width: 153px;">pointSizeScaleFactor</td><td style="width: 0px;"></td></tr><tr><td style="width: 40px;">float</td><td style="width: 153px;">pointSizeMinValue</td><td style="width: 0px;"></td></tr><tr><td style="width: 40px;">float</td><td style="width: 153px;">pointSizeMaxValue</td><td style="width: 0px;"></td></tr><tr><td style="width: 40px;">vec3</td><td style="width: 153px;">pointSizeAttenuation</td><td style="width: 0px;"></td></tr><tr><td style="width: 40px;">int</td><td style="width: 153px;">colorMode</td><td style="width: 0px;">x3d\_PointColor, x3d\_TextureColor, x3d\_TextureAndPointColor</td></tr></tbody></table>

Uniform Struct x3d\_LinePropertiesParameters
--------------------------------------------

<table class=" table"><tbody><tr><th>Type</th><th>Name</th></tr><tr><td>bool</td><td>applied</td></tr><tr><td>float</td><td>linewidthScaleFactor</td></tr><tr><td>sampler2D</td><td>linetype</td></tr></tbody></table>

Uniform Struct x3d\_FillPropertiesParameters
--------------------------------------------

<table class=" table"><tbody><tr><th>Type</th><th>Name</th></tr><tr><td>bool</td><td>filled</td></tr><tr><td>bool</td><td>hatched</td></tr><tr><td>vec3</td><td>hatchColor</td></tr><tr><td>sampler2D</td><td>hatchStyle</td></tr></tbody></table>

Uniform Struct x3d\_TextureCoordinateGeneratorParameters
--------------------------------------------------------

<table class=" table" style="width: 148px;"><tbody><tr><th style="width: 44px;">Type</th><th style="width: 104px;">Name</th></tr><tr><td style="width: 44px;">int</td><td style="width: 104px;">mode</td></tr><tr><td style="width: 44px;">float</td><td style="width: 104px;">parameter \[6\]</td></tr></tbody></table>

ParticleSystem
--------------

If the shader node is part of a ParticleSystem node the following attributes are available if ParticleSystem.*geometryType* is POINT, LINE, TRIANGLE, QUAD, or SPRITE.

<table class=" table"><thead><tr><th>Type</th><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>attribute float</td><td>x3d\_ParticleId</td><td>integer id of the particle</td></tr><tr><td>attribute float</td><td>x3d\_ParticleLife</td><td>integer number of current life</td></tr><tr><td>attribute float</td><td>x3d\_ParticleElapsedTime</td><td>elapsed time normalized in the range \[0, 1\]</td></tr><tr><td>attribute vec4</td><td>x3d\_ParticlePosition</td><td>center coordinate of particle, in relation to x3d\_Vertex</td></tr></tbody></table>

If the ParticleSystem.*geometryType* is GEOMETRY the following uniforms are available.

<table class=" table"><thead><tr><th>Type</th><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>uniform x3d\_ParticleParameters</td><td>x3d\_Particle</td><td>See table »Uniform Struct x3d\_ParticleParameters«</td></tr></tbody></table>

### Uniform Struct x3d\_ParticleParameters

<table class=" table"><thead><tr><th>Type</th><th>Name</th><th>Comment</th></tr></thead><tbody><tr><td>int</td><td>id</td><td>integer id of the particle</td></tr><tr><td>int</td><td>life</td><td>integer number of current life</td></tr><tr><td>float</td><td>elapsedTime</td><td>elapsed time normalized in the range \[0, 1\]</td></tr></tbody></table>

Built-in Constants
==================

Some built-in variables are enumerated and have special values and meanings. The following table list all of them and their corresponding values. Note: as of version 1.27 these constant are buit-in.

<table class=" table" style="width: 1046px;"><thead><tr><th style="width: 297.767px;">Variable</th><th style="width: 41.7667px;">Type</th><th scope="col" style="width: 252.767px;">Name</th><th scope="col" style="width: 49.7667px;">Value</th><th style="width: 369.933px;">Comment</th></tr></thead><tbody><tr><td style="width: 297.767px;">X\_ITE</td><td style="width: 41.7667px;"></td><td style="width: 252.767px;"></td><td style="width: 49.7667px;"></td><td style="width: 369.933px;">defined</td></tr><tr><td colspan="5" style="width: 1036px;">- - - - - -

</td></tr><tr><td style="width: 297.767px;">X3D\_LOGARITHMIC\_DEPTH\_BUFFER</td><td style="width: 41.7667px;"></td><td style="width: 252.767px;"></td><td style="width: 49.7667px;"></td><td style="width: 369.933px;">defined if logarithmic depth buffer is enabled in [browser options](http://create3000.de/users-guide/ecmascript-object-and-function-definitions/browser-services/#browser-object).</td></tr><tr><td colspan="5" style="width: 1036px;">- - - - - -

</td></tr><tr><td style="width: 297.767px;">x3d\_GeometryType</td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_Points</td><td style="width: 49.7667px;">0</td><td style="width: 369.933px;">appears on PointSet and Polypoint2D</td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_Lines</td><td style="width: 49.7667px;">1</td><td style="width: 369.933px;">appears on IndexedLineSet, LineSet and Polyline2D</td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_Geometry2D</td><td style="width: 49.7667px;">2</td><td style="width: 369.933px;">appears on Geometry2D nodes</td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_Geometry3D</td><td style="width: 49.7667px;">3</td><td style="width: 369.933px;">appears on Geometry3D nodes and other 3D nodes</td></tr><tr><td colspan="5" style="width: 1036px;">- - - - - -

</td></tr><tr><td style="width: 297.767px;">x3d\_ClipPlane</td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_MaxClipPlanes</td><td style="width: 49.7667px;">6</td><td style="width: 369.933px;"></td></tr><tr><td colspan="5" style="width: 1036px;">- - - - - -

</td></tr><tr><td style="width: 297.767px;">x3d\_FogType</td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_None</td><td style="width: 49.7667px;">0</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_LinearFog</td><td style="width: 49.7667px;">1</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_ExponentialFog</td><td style="width: 49.7667px;">2</td><td style="width: 369.933px;"></td></tr><tr><td colspan="5" style="width: 1036px;">- - - - - -

</td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_MaxLights</td><td style="width: 49.7667px;">8</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;">x3d\_LightType</td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_DirectionalLight</td><td style="width: 49.7667px;">1</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_PointLight</td><td style="width: 49.7667px;">2</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_SpotLight</td><td style="width: 49.7667px;">3</td><td style="width: 369.933px;"></td></tr><tr><td colspan="5" style="width: 1036px;">- - - - - -

</td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_MaxTextures</td><td style="width: 49.7667px;">2</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;">x3d\_TextureType</td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_TextureType2D</td><td style="width: 49.7667px;">2</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_TextureType3D</td><td style="width: 49.7667px;">3</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_TextureTypeCubeMapTexture</td><td style="width: 49.7667px;">4</td><td style="width: 369.933px;"></td></tr><tr><td colspan="5" style="width: 1036px;">- - - - - -

</td></tr><tr><td style="width: 297.767px;">x3d\_ColorMode</td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_PointColor</td><td style="width: 49.7667px;">0</td><td style="width: 369.933px;">PointProperties colorMode constants</td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_TextureColor</td><td style="width: 49.7667px;">1</td><td style="width: 369.933px;"></td></tr><tr><td style="width: 297.767px;"></td><td style="width: 41.7667px;">int</td><td style="width: 252.767px;">x3d\_TextureAndPointColor</td><td style="width: 49.7667px;">2</td><td style="width: 369.933px;"></td></tr></tbody></table>

Logarithmic Depth Buffer
========================

I assume pretty much every 3D programmer runs into Z-buffer issues sooner or later. Especially when doing planetary rendering; the distant stuff can be a thousand kilometers away but you still would like to see fine details right in front of the camera. First enable the logarithmic depth buffer:

```
Script {
  url "ecmascript:

function initialize ()
{
  Browser .setBrowserOption ('LogarithmicDepthBuffer', true);
}
"
}
```

To address the issue of the depth not being interpolated in perspectively-correct way, output the following interpolant to the vertex shader:

```
<pre class="lang:c decode:true ">#ifdef X3D_LOGARITHMIC_DEPTH_BUFFER
varying float depth;
#endif

void
main ()
{
   ...
   #ifdef X3D_LOGARITHMIC_DEPTH_BUFFER
   // Assuming gl_Position was already computed
   depth = 1.0 + gl_Position .w;
   #endif
}
```

and then in the fragment shader add:

```
#ifdef X3D_LOGARITHMIC_DEPTH_BUFFER
#extension GL_EXT_frag_depth : enable
#endif

#ifdef X3D_LOGARITHMIC_DEPTH_BUFFER
uniform float x3d_LogarithmicFarValue1_2;
varying float depth;
#endif

void
main ()
{
   ...
   #ifdef X3D_LOGARITHMIC_DEPTH_BUFFER
   //http://outerra.blogspot.com/2013/07/logarithmic-depth-buffer-optimizations.html
   if (x3d_LogarithmicFarFactor1_2 > 0.0)
      gl_FragDepthEXT = log2 (depth) * x3d_LogarithmicFarFactor1_2;
   else
      gl_FragDepthEXT = gl_FragCoord .z;
   #endif
}
```

See Also
========

- [ComposedShader](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders.html#ComposedShader)
- [ShaderPart](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders.html#ShaderPart)
