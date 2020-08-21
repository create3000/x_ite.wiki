Motivation
==========

The primitive shapes have a default emissive (glowing) white appearance

You can control a shape's

- Shading color
- Glow color
- Transparency
- Shininess
- Ambient intensity

Syntax: Shape
=============

Recall that [Shape](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html#Shape) nodes describe:

- *appearance* - color and texture
- *geometry* - form, or structure

XML Encoding
------------

```xml
<Shape>
  <!-- appearance ... -->
  <!-- geometry ... -->
</Shape>
```

Classic Encoding
----------------

```js
Shape {
  appearance ...
  geometry ...
}
```

Syntax: Appearance
==================

An [Appearance](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html#Appearance) node describes overall shape appearance

- *material* properties - color, transparency, etc.

XML Encoding
------------

```xml
<Shape>
  <Appearance>
    <!-- material ... -->
  </Appearance>
  <!-- geometry ... -->
</Shape>
```

Classic Encoding
----------------

```js
Shape {
  appearance Appearance {
    material ...
  }
  geometry ...
}
```

Syntax: Material
================

A [Material](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html#Material) node controls shape material attributes

- *diffuseColor* - main shading color
- *emissiveColor* - glowing color
- *transparency* - opaque or not

XML Encoding
------------

```xml
<Shape>
  <Appearance>
    <Material
        diffuseColor='0.8 0.8 0.8'
        emissiveColor='0.0 0.0 0.0'
        transparency='0.0'/>
  </Appearance>
  <!-- geometry ... -->
</Shape>
```

Classic Encoding
----------------

```js
Shape {
  appearance Appearance {
    material Material {
      diffuseColor  0.8 0.8 0.8
      emissiveColor 0.0 0.0 0.0
      transparency  0.0
    }
  }
  geometry ...
}
```

Specifying colors
=================

Colors specify:

- A mixture of red, green, and blue light
- Values between 0.0 (none) and 1.0 (lots)

<table class=" table">
   <thead>
      <tr>
         <th>Color</th>
         <th>Red</th>
         <th>Green</th>
         <th>Blue</th>
         <th>Result</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>White</td>
         <td>1.0</td>
         <td>1.0</td>
         <td>1.0</td>
         <td style="background-color: #ffffff;"><img src="https://via.placeholder.com/15/ffffff/000000?text=+" alt="white"/></td>
      </tr>
      <tr>
         <td>Red</td>
         <td>1.0</td>
         <td>0.0</td>
         <td>0.0</td>
         <td style="background-color: #ff0000;"><img src="https://via.placeholder.com/15/ff0000/000000?text=+" alt="red"/></td>
      </tr>
      <tr>
         <td>Yellow</td>
         <td>1.0</td>
         <td>1.0</td>
         <td>0.0</td>
         <td style="background-color: #fff000;"><img src="https://via.placeholder.com/15/fff000/000000?text=+" alt="yellow"/></td>
      </tr>
      <tr>
         <td>Cyan</td>
         <td>0.0</td>
         <td>1.0</td>
         <td>1.0</td>
         <td style="background-color: #00ffff;"><img src="https://via.placeholder.com/15/00ffff/000000?text=+" alt="cyan"/></td>
      </tr>
      <tr>
         <td>Brown</td>
         <td>0.5</td>
         <td>0.2</td>
         <td>0</td>
         <td style="background-color: #692929;"><img src="https://via.placeholder.com/15/692929/000000?text=+" alt="brown"/></td>
      </tr>
   </tbody>
</table>

Syntax: Material
================

A [Material](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html#Material) node also controls shape shininess

- *specularColor* - highlightcolor
- *shininess* - highlightsize
- *ambientIntensity* - ambient lighting effects

A sample world using appearance
===============================

XML Encoding
------------

```xml
<Shape>
  <Appearance>
    <Material
        diffuseColor='0.2 0.2 0.2'
        emissiveColor='0.0 0.0 0.8'
        transparency='0.25'/>
  </Appearance>
  <Box
      size='2.0 4.0 0.3'/>
</Shape>
<!-- ... -->
```

Classic Encoding
----------------

```js
Shape {
  appearance Appearance {
    material Material {
      diffuseColor  0.2 0.2 0.2
      emissiveColor 0.0 0.0 0.8
      transparency  0.25
    }
  }
  geometry Box {
    size 2.0 4.0 0.3
  }
}
...
```

\[X3DCanvas src="http://media.create3000.de/tutorials/box1.x3dv" class="example"\]\[/X3DCanvas\]

Summary
=======

The [Appearance](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html#Appearance) node controls overall shape appearance

The [Material](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html#Material) node controls overall material properties including:

- Shading color
- Glow color
- Transparency
- Shininess
- Ambient intensity
