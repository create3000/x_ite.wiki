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

X\_ITE has achieved the [X3D Immersive Profile](http://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/immersive.html) support (which matches the VRML97 palette) verified by the X3D consortium at [web3d.org](http://www.web3d.org/).

Supported Components
====================

This section documents all of supported nodes by X\_ITE.

X\_ITE supports a limited set of nodes defined by the X3D specification. There are currently 223 of 236 nodes (94 %) implemented. The implementation of these nodes is complete in that that the nodes will support all the required fields and features for that implementation unless otherwise stated.

CADGeometry
-----------

- [CADAssembly](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry/cadassembly/)
- [CADFace](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry/cadface/)
- [CADLayer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry/cadlayer/)
- [CADPart](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry/cadpart/)
- [IndexedQuadSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry/indexedquadset/)
- [QuadSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cadgeometry/quadset/)

Core
----

- [MetadataBoolean](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core/metadataboolean/)
- [MetadataDouble](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core/metadatadouble/)
- [MetadataFloat](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core/metadatafloat/)
- [MetadataInteger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core/metadatainteger/)
- [MetadataSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core/metadataset/)
- [MetadataString](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core/metadatastring/)
- [WorldInfo](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/core/worldinfo/)

CubeMapTexturing
----------------

- [ComposedCubeMapTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cubemaptexturing/composedcubemaptexture/)
- [GeneratedCubeMapTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cubemaptexturing/generatedcubemaptexture/)
- [ImageCubeMapTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/cubemaptexturing/imagecubemaptexture/)

EnvironmentalEffects
--------------------

- [Background](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects/background/)
- [Fog](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects/fog/)
- [FogCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects/fogcoordinate/)
- [LocalFog](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects/localfog/)
- [TextureBackground](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentaleffects/texturebackground/)

EnvironmentalSensor
-------------------

- [ProximitySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentalsensor/proximitysensor/)
- [TransformSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentalsensor/transformsensor/)
- [VisibilitySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/environmentalsensor/visibilitysensor/)

EventUtilities
--------------

- [BooleanFilter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities/booleanfilter/)
- [BooleanSequencer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities/booleansequencer/)
- [BooleanToggle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities/booleantoggle/)
- [BooleanTrigger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities/booleantrigger/)
- [IntegerSequencer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities/integersequencer/)
- [IntegerTrigger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities/integertrigger/)
- [TimeTrigger](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/eventutilities/timetrigger/)

Followers
---------

- [ColorChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/colorchaser/)
- [ColorDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/colordamper/)
- [CoordinateChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/coordinatechaser/)
- [CoordinateDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/coordinatedamper/)
- [OrientationChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/orientationchaser/)
- [OrientationDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/orientationdamper/)
- [PositionChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/positionchaser/)
- [PositionChaser2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/positionchaser2d/)
- [PositionDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/positiondamper/)
- [PositionDamper2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/positiondamper2d/)
- [ScalarChaser](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/scalarchaser/)
- [ScalarDamper](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/scalardamper/)
- [TexCoordChaser2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/texcoordchaser2d/)
- [TexCoordDamper2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/followers/texcoorddamper2d/)

Geometry2D
----------

- [Arc2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/arc2d/)
- [ArcClose2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/arcclose2d/)
- [Circle2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/circle2d/)
- [Disk2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/disk2d/)
- [Polyline2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/polyline2d/)
- [Polypoint2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/polypoint2d/)
- [Rectangle2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/rectangle2d/)
- [TriangleSet2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry2d/triangleset2d/)

Geometry3D
----------

- [Box](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d/box/)
- [Cone](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d/cone/)
- [Cylinder](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d/cylinder/)
- [ElevationGrid](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d/elevationgrid/)
- [Extrusion](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d/extrusion/)
- [IndexedFaceSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d/indexedfaceset/)
- [Sphere](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geometry3d/sphere/)

Geospatial
----------

- [GeoCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geocoordinate/)
- [GeoElevationGrid](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geoelevationgrid/)
- [GeoLOD](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geolod/)
- [GeoLocation](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geolocation/)
- [GeoMetadata](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geometadata/)
- [GeoOrigin](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geoorigin/)
- [GeoPositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geopositioninterpolator/)
- [GeoProximitySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geoproximitysensor/)
- [GeoTouchSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geotouchsensor/)
- [GeoTransform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geotransform/)
- [GeoViewpoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/geospatial/geoviewpoint/)

Grouping
--------

- [Group](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping/group/)
- [StaticGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping/staticgroup/)
- [Switch](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping/switch/)
- [Transform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/grouping/transform/)

H-Anim
------

- [HAnimDisplacer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim/hanimdisplacer/)
- [HAnimHumanoid](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim/hanimhumanoid/)
- [HAnimJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim/hanimjoint/)
- [HAnimSegment](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim/hanimsegment/)
- [HAnimSite](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/h-anim/hanimsite/)

Interpolation
-------------

- [ColorInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/colorinterpolator/)
- [CoordinateInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/coordinateinterpolator/)
- [CoordinateInterpolator2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/coordinateinterpolator2d/)
- [EaseInEaseOut](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/easeineaseout/)
- [NormalInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/normalinterpolator/)
- [OrientationInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/orientationinterpolator/)
- [PositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/positioninterpolator/)
- [PositionInterpolator2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/positioninterpolator2d/)
- [ScalarInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/scalarinterpolator/)
- [SplinePositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/splinepositioninterpolator/)
- [SplinePositionInterpolator2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/splinepositioninterpolator2d/)
- [SplineScalarInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/splinescalarinterpolator/)
- [SquadOrientationInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/interpolation/squadorientationinterpolator/)

KeyDeviceSensor
---------------

- [KeySensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/keydevicesensor/keysensor/)
- [StringSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/keydevicesensor/stringsensor/)

Layering
--------

- [Layer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layering/layer/)
- [LayerSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layering/layerset/)
- [Viewport](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layering/viewport/)

Layout
------

- [Layout](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout/layout/)
- [LayoutGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout/layoutgroup/)
- [LayoutLayer](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout/layoutlayer/)
- [ScreenFontStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout/screenfontstyle/)
- [ScreenGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/layout/screengroup/)

Lighting
--------

- [DirectionalLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting/directionallight/)
- [PointLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting/pointlight/)
- [SpotLight](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/lighting/spotlight/)

Navigation
----------

- [Billboard](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation/billboard/)
- [Collision](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation/collision/)
- [LOD](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation/lod/)
- [NavigationInfo](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation/navigationinfo/)
- [OrthoViewpoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation/orthoviewpoint/)
- [Viewpoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation/viewpoint/)
- [ViewpointGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/navigation/viewpointgroup/)

Networking
----------

- [Anchor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/networking/anchor/)
- [Inline](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/networking/inline/)
- [LoadSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/networking/loadsensor/)

NURBS
-----

- [ContourPolyline2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/contourpolyline2d/)
- [CoordinateDouble](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/coordinatedouble/)
- [NurbsCurve](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbscurve/)
- [NurbsCurve2D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbscurve2d/)
- [NurbsOrientationInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbsorientationinterpolator/)
- [NurbsPatchSurface](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbspatchsurface/)
- [NurbsPositionInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbspositioninterpolator/)
- [NurbsSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbsset/)
- [NurbsSurfaceInterpolator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbssurfaceinterpolator/)
- [NurbsSweptSurface](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbssweptsurface/)
- [NurbsSwungSurface](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbsswungsurface/)
- [NurbsTextureCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/nurbs/nurbstexturecoordinate/)

ParticleSystems
---------------

- [BoundedPhysicsModel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/boundedphysicsmodel/)
- [ConeEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/coneemitter/)
- [ExplosionEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/explosionemitter/)
- [ForcePhysicsModel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/forcephysicsmodel/)
- [ParticleSystem](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/particlesystem/)
- [PointEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/pointemitter/)
- [PolylineEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/polylineemitter/)
- [SurfaceEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/surfaceemitter/)
- [VolumeEmitter](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/volumeemitter/)
- [WindPhysicsModel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/particlesystems/windphysicsmodel/)

Picking
-------

- [LinePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking/linepicksensor/)
- [PickableGroup](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking/pickablegroup/)
- [PointPickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking/pointpicksensor/)
- [PrimitivePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking/primitivepicksensor/)
- [VolumePickSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/picking/volumepicksensor/)

PointingDeviceSensor
--------------------

- [CylinderSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor/cylindersensor/)
- [PlaneSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor/planesensor/)
- [SphereSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor/spheresensor/)
- [TouchSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/pointingdevicesensor/touchsensor/)

ProjectiveTextureMapping
------------------------

- [TextureProjectorParallel](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/projectivetexturemapping/textureprojectorparallel/)
- [TextureProjectorPerspective](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/projectivetexturemapping/textureprojectorperspective/)

Rendering
---------

- [ClipPlane](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/clipplane/)
- [Color](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/color/)
- [ColorRGBA](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/colorrgba/)
- [Coordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/coordinate/)
- [IndexedLineSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/indexedlineset/)
- [IndexedTriangleFanSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/indexedtrianglefanset/)
- [IndexedTriangleSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/indexedtriangleset/)
- [IndexedTriangleStripSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/indexedtrianglestripset/)
- [LineSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/lineset/)
- [Normal](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/normal/)
- [PointSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/pointset/)
- [TriangleFanSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/trianglefanset/)
- [TriangleSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/triangleset/)
- [TriangleStripSet](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rendering/trianglestripset/)

RigidBodyCollection
-------------------

- [BallJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/balljoint/)
- [CollidableOffset](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/collidableoffset/)
- [CollidableShape](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/collisioncollection/)
- [CollisionCollection](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/collisioncollection/)
- [CollisionSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/collisionsensor/)
- [CollisionSpace](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/collisionspace/)
- [Contact](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/contact/)
- [DoubleAxisHingeJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/doubleaxishingejoint/)
- [RigidBody](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/rigidbody/)
- [RigidBodyCollection](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/rigidbodycollection/)
- [SingleAxisHingeJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/singleaxishingejoint/)
- [SliderJoint](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/rigidbodyphysics/sliderjoint/)

Scripting
---------

- [Script](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/scripting/script/)

Shaders
-------

- [ComposedShader](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders/composedshader/)
- [FloatVertexAttribute](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders/floatvertexattribute/)
- [Matrix3VertexAttribute](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders/matrix3vertexattribute/)
- [Matrix4VertexAttribute](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders/matrix4vertexattribute/)
- [ShaderPart](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shaders/shaderpart/)

Shape
-----

- [Appearance](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape/appearance/)
- [FillProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape/fillproperties/)
- [LineProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape/lineproperties/)
- [Material](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape/material/)
- [PointProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape/pointproperties/)
- [Shape](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape/shape/)
- [TwoSidedMaterial](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/shape/twosidedmaterial/)

Sound
-----

- [AudioClip](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/sound/audioclip/)
- [Sound](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/sound/sound/)

Text
----

- [FontStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/text/fontstyle/)
- [Text](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/text/text/)

Texturing
---------

- [ImageTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/imagetexture/)
- [MovieTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/movietexture/)
- [MultiTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/multitexture/)
- [MultiTextureCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/multitexturecoordinate/)
- [MultiTextureTransform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/multitexturetransform/)
- [PixelTexture](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/pixeltexture/)
- [TextureCoordinate](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/texturecoordinate/)
- [TextureCoordinateGenerator](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/texturecoordinategenerator/)
- [TextureProperties](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/textureproperties/)
- [TextureTransform](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing/texturetransform/)

Texturing3D
-----------

- [ComposedTexture3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d/composedtexture3d/)
- [ImageTexture3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d/imagetexture3d/)
- [PixelTexture3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d/pixeltexture3d/)
- [TextureCoordinate3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d/texturecoordinate3d/)
- [TextureCoordinate4D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d/texturecoordinate4d/)
- [TextureTransform3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d/texturetransform3d/)
- [TextureTransformMatrix3D](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/texturing3d/texturetransformmatrix3d/)

Time
----

- [TimeSensor](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/time/timesensor/)

VolumeRendering
---------------

- [BlendedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/blendedvolumestyle/)
- [BoundaryEnhancementVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/boundaryenhancementvolumestyle/)
- [CartoonVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/cartoonvolumestyle/)
- [ComposedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/composedvolumestyle/)
- [EdgeEnhancementVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/edgeenhancementvolumestyle/)
- [IsoSurfaceVolumeData](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/isosurfacevolumedata/)
- [OpacityMapVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/opacitymapvolumestyle/)
- [ProjectionVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/projectionvolumestyle/)
- [SegmentedVolumeData](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/segmentedvolumedata/)
- [ShadedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/shadedvolumestyle/)
- [SilhouetteEnhancementVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/silhouetteenhancementvolumestyle/)
- [ToneMappedVolumeStyle](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/tonemappedvolumestyle/)
- [VolumeData](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/volumerendering/volumedata/)

X\_ITE
------

- [BlendMode](https://www.web3d.org/documents/specifications/19775-1/V3.3/Part01/components/x_ite/blendmode/)

