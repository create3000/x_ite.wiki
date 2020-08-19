Supported Nodes
===============

X\_ITE supports a certain number of X3D nodes. Objects in a X3D scene are also called nodes. These nodes are grouped into components and the components are grouped in profiles.

The following lists outlines the profiles and nodes that are supported in X\_ITE.

Supported Statements
====================

- component
- connect
- EXPORT
- ExternProtoDeclare
- field
- fieldValue
- head
- IMPORT
- IS
- meta
- ProtoBody
- ProtoDeclare
- ProtoInstance
- ProtoInterface
- ROUTE
- Scene
- UNIT
- X3D

Supported Profiles
==================

X\_ITE has achieved the [X3D Immersive Profile](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/immersive.html) support (which matches the VRML97 palette) verified by the X3D consortium at [web3d.org](http:/.html).

Supported Components
====================

This section documents all of supported nodes by X\_ITE.

X\_ITE supports a limited set of nodes defined by the X3D specification. There are currently 223 of 236 nodes (94 %) implemented. The implementation of these nodes is complete in that that the nodes will support all the required fields and features for that implementation unless otherwise stated.

CADGeometry
-----------

- [CADAssembly](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry.html)
- [CADFace](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry.html)
- [CADLayer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry.html)
- [CADPart](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry.html)
- [IndexedQuadSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry.html)
- [QuadSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry.html)

Core
----

- [MetadataBoolean](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html)
- [MetadataDouble](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html)
- [MetadataFloat](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html)
- [MetadataInteger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html)
- [MetadataSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html)
- [MetadataString](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html)
- [WorldInfo](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core.html)

CubeMapTexturing
----------------

- [ComposedCubeMapTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cubemaptexturing.html)
- [GeneratedCubeMapTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cubemaptexturing.html)
- [ImageCubeMapTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cubemaptexturing.html)

EnvironmentalEffects
--------------------

- [Background](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects.html)
- [Fog](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects.html)
- [FogCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects.html)
- [LocalFog](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects.html)
- [TextureBackground](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects.html)

EnvironmentalSensor
-------------------

- [ProximitySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentalsensor.html)
- [TransformSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentalsensor.html)
- [VisibilitySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentalsensor.html)

EventUtilities
--------------

- [BooleanFilter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities.html)
- [BooleanSequencer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities.html)
- [BooleanToggle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities.html)
- [BooleanTrigger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities.html)
- [IntegerSequencer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities.html)
- [IntegerTrigger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities.html)
- [TimeTrigger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities.html)

Followers
---------

- [ColorChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [ColorDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [CoordinateChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [CoordinateDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [OrientationChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [OrientationDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [PositionChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [PositionChaser2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [PositionDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [PositionDamper2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [ScalarChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [ScalarDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [TexCoordChaser2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)
- [TexCoordDamper2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers.html)

Geometry2D
----------

- [Arc2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)
- [ArcClose2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)
- [Circle2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)
- [Disk2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)
- [Polyline2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)
- [Polypoint2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)
- [Rectangle2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)
- [TriangleSet2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d.html)

Geometry3D
----------

- [Box](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d.html)
- [Cone](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d.html)
- [Cylinder](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d.html)
- [ElevationGrid](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d.html)
- [Extrusion](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d.html)
- [IndexedFaceSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d.html)
- [Sphere](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d.html)

Geospatial
----------

- [GeoCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoElevationGrid](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoLOD](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoLocation](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoMetadata](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoOrigin](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoPositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoProximitySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoTouchSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoTransform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)
- [GeoViewpoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial.html)

Grouping
--------

- [Group](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping.html)
- [StaticGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping.html)
- [Switch](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping.html)
- [Transform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping.html)

H-Anim
------

- [HAnimDisplacer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim.html)
- [HAnimHumanoid](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim.html)
- [HAnimJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim.html)
- [HAnimSegment](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim.html)
- [HAnimSite](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim.html)

Interpolation
-------------

- [ColorInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [CoordinateInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [CoordinateInterpolator2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [EaseInEaseOut](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [NormalInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [OrientationInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [PositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [PositionInterpolator2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [ScalarInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [SplinePositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [SplinePositionInterpolator2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [SplineScalarInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)
- [SquadOrientationInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation.html)

KeyDeviceSensor
---------------

- [KeySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/keydevicesensor.html)
- [StringSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/keydevicesensor.html)

Layering
--------

- [Layer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layering.html)
- [LayerSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layering.html)
- [Viewport](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layering.html)

Layout
------

- [Layout](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout.html)
- [LayoutGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout.html)
- [LayoutLayer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout.html)
- [ScreenFontStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout.html)
- [ScreenGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout.html)

Lighting
--------

- [DirectionalLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html)
- [PointLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html)
- [SpotLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting.html)

Navigation
----------

- [Billboard](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation.html)
- [Collision](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation.html)
- [LOD](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation.html)
- [NavigationInfo](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation.html)
- [OrthoViewpoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation.html)
- [Viewpoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation.html)
- [ViewpointGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation.html)

Networking
----------

- [Anchor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/networking.html)
- [Inline](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/networking.html)
- [LoadSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/networking.html)

NURBS
-----

- [ContourPolyline2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [CoordinateDouble](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsCurve](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsCurve2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsOrientationInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsPatchSurface](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsPositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsSurfaceInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsSweptSurface](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsSwungSurface](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)
- [NurbsTextureCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs.html)

ParticleSystems
---------------

- [BoundedPhysicsModel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [ConeEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [ExplosionEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [ForcePhysicsModel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [ParticleSystem](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [PointEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [PolylineEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [SurfaceEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [VolumeEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)
- [WindPhysicsModel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems.html)

Picking
-------

- [LinePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html)
- [PickableGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html)
- [PointPickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html)
- [PrimitivePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html)
- [VolumePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking.html)

PointingDeviceSensor
--------------------

- [CylinderSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor.html)
- [PlaneSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor.html)
- [SphereSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor.html)
- [TouchSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor.html)

ProjectiveTextureMapping
------------------------

- [TextureProjectorParallel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/projectivetexturemapping.html)
- [TextureProjectorPerspective](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/projectivetexturemapping.html)

Rendering
---------

- [ClipPlane](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [Color](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [ColorRGBA](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [Coordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [IndexedLineSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [IndexedTriangleFanSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [IndexedTriangleSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [IndexedTriangleStripSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [LineSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [Normal](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [PointSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [TriangleFanSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [TriangleSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)
- [TriangleStripSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering.html)

RigidBodyCollection
-------------------

- [BallJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [CollidableOffset](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [CollidableShape](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [CollisionCollection](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [CollisionSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [CollisionSpace](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [Contact](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [DoubleAxisHingeJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [RigidBody](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [RigidBodyCollection](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [SingleAxisHingeJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)
- [SliderJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics.html)

Scripting
---------

- [Script](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/scripting.html)

Shaders
-------

- [ComposedShader](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders.html)
- [FloatVertexAttribute](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders.html)
- [Matrix3VertexAttribute](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders.html)
- [Matrix4VertexAttribute](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders.html)
- [ShaderPart](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders.html)

Shape
-----

- [Appearance](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html)
- [FillProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html)
- [LineProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html)
- [Material](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html)
- [PointProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html)
- [Shape](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html)
- [TwoSidedMaterial](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape.html)

Sound
-----

- [AudioClip](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/sound.html)
- [Sound](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/sound.html)

Text
----

- [FontStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/text.html)
- [Text](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/text.html)

Texturing
---------

- [ImageTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [MovieTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [MultiTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [MultiTextureCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [MultiTextureTransform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [PixelTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [TextureCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [TextureCoordinateGenerator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [TextureProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)
- [TextureTransform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing.html)

Texturing3D
-----------

- [ComposedTexture3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d.html)
- [ImageTexture3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d.html)
- [PixelTexture3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d.html)
- [TextureCoordinate3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d.html)
- [TextureCoordinate4D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d.html)
- [TextureTransform3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d.html)
- [TextureTransformMatrix3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d.html)

Time
----

- [TimeSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/time.html)

VolumeRendering
---------------

- [BlendedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [BoundaryEnhancementVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [CartoonVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [ComposedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [EdgeEnhancementVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [IsoSurfaceVolumeData](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [OpacityMapVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [ProjectionVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [SegmentedVolumeData](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [ShadedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [SilhouetteEnhancementVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [ToneMappedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)
- [VolumeData](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering.html)

X\_ITE
------

- [BlendMode](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/x_ite.html)
