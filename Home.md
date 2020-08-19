Getting Started
===============

X\_ITE is a new 3D JavaScript library entirely written in JavaScript and uses WebGL for 3D rendering. Authors can publish X3D and VRML source online within an HTML5 page with X\_ITE that works with Web browsers **without** prior plugin installation. This gives X3D authors the ability to displays content in 3D, using WebGL 3D graphics technology to display X3D content in several different browsers across several different operating systems. Since X3D is backwardly compatible, X\_ITE can also be used as a VRML viewer.

\[mwm-aal-display\]

X3D is an ISO-ratified, royalty-free open standards file format and run-time architecture to represent and communicate 3D scenes and objects specified by the Web 3D Consortium. X3D has evolved from its beginnings as the Virtual Reality Modeling Language (VRML) to the considerably more mature and refined ISO X3D standard. X3D provides a system for the storage, retrieval and playback of real time 3D scene in multiple applications, all within an open architecture to support a wide array of domains and user scenarios.

X\_ITE supports custom shaders, clip planes, reflection mapping, script nodes, prototyping capabilities and event driven programming to provide you with an improved quality level of virtual effects and tools ready for the Internet.

**Developer note:** Now, X\_ITE runs in fresh installs of Google Chrome, Chromium, Firefox, Microsoft Edge, Opera, and Safari. X\_ITE uses functions from the new JavaScript 6 standard, this standard becomes more and more popular and is either now available on your desktop computer or on your modern smart-phone.

If you ever get in trouble, please [file a bug](https://github.com/create3000/x_ite/issues).

X3D Examples
============

\[c3-x3d-examples description="X\_ITE"\]

Download X\_ITE v\[X\_ITE\_VERSION\]
====================================

There is a ZIP archive available to locally install X\_ITE on your server. Compressed and uncompressed copies of X\_ITE files are available. The uncompressed file (x\_ite.js) is best used during development or debugging; the compressed file (x\_ite.min.js) saves bandwidth and improves performance in production.

[Download X\_ITE v\[X\_ITE\_VERSION\] ZIP archive](https://code.create3000.de/x_ite/%5BX_ITE_VERSION%5D/dist/x_ite.zip)

Using X\_ITE with a CDN
-----------------------

CDNs can offer a performance benefit by hosting X\_ITE on servers spread across the globe. This also offers an advantage that if the visitor to your webpage has already downloaded a copy of X\_ITE from the same CDN, it won't have to be re-downloaded. To use the X\_ITE CDN, just reference the CSS and JavaScript file in the script tag directly from the GitHub CDN or jsDelivr CDN domain.

GitHub CDN
----------

GitCDN serves raw files directly from GitHub with proper Content-Type headers and a super fast CDN!

**Snipped:**

```
<pre class="lang:xhtml decode:true EnlighterJSRAW"><link rel="stylesheet" type="text/css" href="https://rawcdn.githack.com/create3000/x_ite/[X_ITE_VERSION]/dist/x_ite.css"/>
<script type="text/javascript" src="https://rawcdn.githack.com/create3000/x_ite/[X_ITE_VERSION]/dist/x_ite.min.js"></script>
```

### Latest Stable Version

If you are a developer and you always wanna be up to date:

```
<pre class="lang:xhtml decode:true "><link rel="stylesheet" type="text/css" href="https://rawcdn.githack.com/create3000/x_ite/latest/dist/x_ite.css"/>
<script type="text/javascript" src="https://rawcdn.githack.com/create3000/x_ite/latest/dist/x_ite.min.js"></script>
```

jsDelivr CDN
------------

Open Source CDN, free, fast, and reliable.

**Snipped:**

```
<pre class="lang:xhtml decode:true"><link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/gh/create3000/x_ite@[X_ITE_VERSION]/dist/x_ite.css"/>
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/create3000/x_ite@[X_ITE_VERSION]/dist/x_ite.min.js"></script>
```

WordPress Plug-In
=================

WordPress user can use our plug-in to embed X\_ITE into their web page.

[Download WordPress plug-in](http://media.create3000.de/create3000/wordpress/x_ite.zip)

Installation
------------

1. Unzip package and put it into the *plugins* folder of your WordPress installation.
2. Install and activate the plugin on the Plugins page.
3. Add shortcode `\[ X3DCanvas src="https://cdn.rawgit.com/create3000/Library/master/Examples/X\_ITE/info.x3d" class="x\_ite-browser"\]` to page or post content.

[![x_ite-plugin ](../../uploads/2017/08/x_ite-plugin.png "[Tags]")](http://create3000.de/wp-content/uploads/2017/08/x_ite-plugin.png)

Embedding X\_ITE within a Web Page
==================================

To display your X3D scene in a HTML5 page first save your scene as X3D XML Encoded file, X3D JSON Encoded file, or as X3D Classic Encoded file, i.e. create a file with the extension .x3d, .x3dj, .x3dv, or .wrl.

The HTML5 page is quite easy to create, the HTML5 code below shows you the minimum requirements. The path to the X3D scene is specified in the src attribute of the &lt;X3DCanvas&gt; tag.

```
<pre class="lang:xhtml decode:true EnlighterJSRAW ">
<html>
  <head>
    <meta charset="utf-8"/>
    <link rel="stylesheet" type="text/css" href="https://code.create3000.de/x_ite/[X_ITE_VERSION]/dist/x_ite.css"/>
    <script type="text/javascript" src="https://code.create3000.de/x_ite/[X_ITE_VERSION]/dist/x_ite.min.js"></script>
    <style type="text/css">
X3DCanvas {
  width: 768px;
  height: 432px;
}
    </style>
  </head>
  <body>
    <X3DCanvas src="path/to/your/X3D/world.x3d">
      <p>Your browser may not support all features required by X_ITE.
         For a better experience, keep your browser up to date.
         <a href="http://outdatedbrowser.com">Check here for latest versions.</a></p>
    </X3DCanvas>
  </body>
</html>
```

To get X\_ITE working you must include the CSS file »x\_ite.css« and the JavaScript file »x\_ite.min.js«. After x\_ite is successfully loaded a new HTML tag &lt;X3DCanvas&gt; is available on your page.

You can style the &lt;X3DCanvas&gt; tag as every HTML tag with CSS as well as you can place it everywhere within the DOM tree.

**Note:** also have a look at [Using Firefox, Chrome and Opera with Local Files](http://create3000.de/x_ite/getting-started/#using-firefox-chrome-and-opera-with-local-files).

Supported File Formats
----------------------

As of version 1.19, X\_ITE can now parse either X3D XML Encoding or X3D Classic Encoding. This gives authors the capability to use X\_ITE also as VRML viewer.

Additionally files can be compressed using GZip compression.

<table class=" table"><thead><tr><th>X3D Encoding</th><th>File Extension</th><th>MIME Type</th></tr></thead><tbody><tr><td rowspan="1">XML</td><td rowspan="1">.x3d, .x3dz</td><td rowspan="1">model/x3d+xml</td></tr><tr><td>JSON</td><td>.x3dj</td><td>model/x3d+json</td></tr><tr><td>Classic VRML</td><td>.x3dv, .x3dvz</td><td>model/x3d+vrml</td></tr><tr><td>VRML</td><td>.wrl, .wrz</td><td>model/vrml</td></tr></tbody></table>

For more information see [How to Configure Your Web Server](http://create3000.de/tutorials/how-to-configure-your-web-server/).

Fallback Content
----------------

The &lt;X3DCanvas&gt; element is equal to the &lt;canvas&gt; element in that, it is easy to define some fallback content, to be displayed in older browsers not supporting it. You should always provide fallback content to be displayed by those browsers.

Providing fallback content is very straightforward: just insert the alternate content inside the &lt;X3DCanvas&gt; element. Browsers that don't support &lt;X3DCanvas&gt; will ignore the container and render the fallback content inside it. Browsers that do support &lt;X3DCanvas&gt; will ignore the content inside the container, and just render the canvas normally.

For example, we could provide a text description of the X3D element or provide a static image of the dynamically rendered content. This can look something like this:

```
<pre class="lang:xhtml decode:true EnlighterJSRAW"><X3DCanvas src="world.x3d">
  <p>Current stock price: $3.15 +0.15</p>
</X3DCanvas>

```

```
<pre class="lang:xhtml decode:true EnlighterJSRAW"><X3DCanvas src="world.x3dv">
  <img src="images/clock.png"/>
</X3DCanvas></span>
```

Attributes of the X3DCanvas Tag
===============================

The HTML **&lt;X3D****Canvas&gt; tag** defines the main content of the X3D document. The &lt;X3DCanvas&gt; tag has three attributes that define different behaviours. All of these attributes are optional.

**cache**

A Boolean value (true or false) to indicate whether files transferred over the internet should be cached on the local computer. The default value for the cache attribute is true. It works by appending "\_={timestamp}" to the GET parameters of every request.

**contextMenu**

A Boolean value (true or false) to indicate whether a context menu should be displayed on right click. The default value for the contextMenu attribute is true.

**notifications**

A Boolean value (true or false) to indicate whether the notification bubble should be displayed. The default value for the notifications attribute is true.

**onerror**

Type: script code. This event is sent to an X3DCanvas element when an error occurs loading a scene.

**onload**

Type: script code. This event handler will be called on the X3DCanvas element when a scene has finished loading. This applies whether the scene is applied via the src attribute or when a scene is loaded or replaced by another world. If you change the scene, the event will fire again when the new scene loads. This event will not bubble up the element tree.

**onshutdown**

Type: script code. This event handler will be called on the X3DCanvas element when a scene is unloaded or replaced by another world.

 **preserveDrawingBuffer**

A Boolean value (true or false). If the value is true the drawing buffers will not be cleared and will preserve their values. The default value for preserveDrawingBuffer is false. Set preserveDrawingBuffer to true if you want to save the image from the canvas. Keep in mind setting preserveDrawingBuffer to true can have performance implications.

**splashScreen**

A Boolean value (true or false) to indicate whether the splash screen should be displayed. The default value for the splashScreen attribute is true. The display of Learn more about how HTML and X3D can operate together.the splash screen can also be toggled via the browser option »SplashScreen« in JavaScript. Call Browser.setBrowserOption("SplashScreen", booleanValue) to toggle the display of the splash screen.

**src**

A String value with the URL that should be loaded on page load. If no src attribute is specified or the src attribute is empty an empty scene is displayed.

**timings**

A Boolean value (true or false) to indicate whether the browser timings bubble should be displayed if the context menu option is enabled. The default value for the timings attribute is true. This attribute changes the facility whether browsers timings can be displayed, if browser timings are really displayed is in the hand of the user if he toggles the context menu option to true.

**url**

A MFString value with urls that should be loaded on page load. If no url attribute is specified or the attribute is empty an empty scene is displayed. If both src and url attribute are specified the src attribute takes precedence.

Example
-------

```
<pre class="lang:xhtml decode:true EnlighterJSRAW"><X3DCanvas cache="true" src="path/to/your/X3D/world.x3d"></X3DCanvas>
```

More Options
------------

More options can be adjusted using [the Browser object](http://create3000.de/users-guide/ecmascript-object-and-function-definitions/browser-services/#browser-object) and Browser Options for scene specific adjustments.

Accessing the External Browser
==============================

X\_ITE is designed to provide access to a browser and its contained scene graph via JavaScript, either within an internal X3D Script node or an external HTML script.

[Learn more how to access the external browser.](http://create3000.de/x_ite/accessing-the-external-browser/)

XHTML DOM Integration
=====================

![x_ite-plugin ](http://www.create3000.de/wp-content/uploads/2017/08/i-have-seen-the-future-is-in-my-browser.png "[Tags]")

XHTML DOM integration allows you to integrate 3D content seamlessly into your webpage, with just a JavaScript file included the scene can be written directly into the XHTML markup. There are no further plug-ins needed anymore.

[Learn more about how XHTML and X3D can operate together.](http://create3000.de/x_ite/xhtml-dom-integration/)

We show you a simple example how you can manipulate the X3D DOM in JavaScript like you would do it with any HTML.

Using Firefox, Chrome and Opera with Local Files
================================================

X\_ITE makes use of the XMLHttpRequest object to load files and there's no way round that. But that means files loading using the file:// scheme protocol are subject to the same origin policy and are handled as cross origin requests (CORS) and cross origin requests are only supported for protocol schemes: http, data and https. That means X\_ITE cannot have access to this files.

To work around this problem you must set up a localhost server, than you can access your local files under the web address http://**localhost**/... This can be done using XAMPP from the <https://www.apachefriends.org> website. XAMPP is a completely free, easy to install Apache distribution containing MariaDB, PHP, and Perl. The XAMPP open source package has been set up to be incredibly easy to install and to use.

Report a Bug
============

If you run into any bugs or encounter any other abnormal issues with X\_ITE, let us know!

Here's an example of a helpful bug report:

*I fell through a hole on the Resistance map. I was running along the wall near the pool of water and fell through a black hole in the wall. I got stuck and had to leave the match. This happened while playing Search and Destroy.*

[X\_ITE Feedback Survey and Bug Report](https://github.com/create3000/x_ite/issues)

</div></section></body></html>