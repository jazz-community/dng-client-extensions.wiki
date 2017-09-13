# Anatomy of a Gadget
Each widget or gadget is a independent mini application rendered and executed in the clients browser UI.

An extension starts with an XML file that acts as an "envelope". This XML file will contain same components as a web application:
* HTML describing the structure and appearance of the visible output,
* Link to your CSS stylesheet,
* Link to the JavaScript file or set of files.

# Module Definition (XML)
```HTML
<?xml version="1.0" encoding="UTF-8" ?>
<Module specificationVersion="2.0">
<ModulePrefs title="Link by Attribute" scrolling="true">
   <Optional feature="com.ibm.rdm.rm.api"/>
   <Require feature="dynamic-height"/>
</ModulePrefs>
<Content type="html">
<![CDATA[
   <script src="//code.jquery.com/jquery-2.1.3.min.js"></script>
   <script src="js/link-by-attribute.js"></script>
   <link rel="stylesheet" type="text/css" href="css/link-by-attribute.css">
   <div id="content" class="content">
      <!-- here goes the content of the web presentation of our widget.
           you can add different div sections.
      -->
   </div>
]]>
</Content>
</Module>
```
## Notes
* Feature must be declared **Optional**, otherwise you get an error in **ccm** or **qm**, because these applications do not know/provide this rm.api
  ```HTML
  <Optional feature="com.ibm.rdm.rm.api"/>
  ```

* Web content is included as **data block**
  ```HTML
  <![CDATA[
  ... content ...
  ]]>
  ```

* **References to script libraries** (if needed) might refer external CDN (content delivery network), or you download such libraries and put it on your local web server. It is recommended
  * to refer the minified versions,
  * that all widgets use/load same version.
  ```HTML
  <script src="//code.jquery.com/jquery-2.1.3.min.js"></script>
  ```