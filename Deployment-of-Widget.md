# Create/refer to widget catalog in RM
To present the widgets to the users, add a reference to the widget catalog (if not already exists) in RM application:
* go to **https://\<jazz-server\>/rm/admin** \> **Advanced Properties**
* search the entry **com.ibm.rdm.widgetcatalog.internal.WidgetCatalog**
* and enter for "User Extension Catalog URL" the path to the **WidgetCatalog.xml**

![Jazz Server Settings](https://github.com/jazz-community/dng-client-extensions/blob/master/Documents/extension-server-settings.png)<br/>
**Note**: the catalog and the extensions must reside on a web server accessible without login!

# Add a widget to the catalog
The catalog is a xml file. Each widget has a catalog entry. Paths in catalog file are relative to catalog.<br/>
![Catalog entry](https://github.com/jazz-community/dng-client-extensions/blob/master/Documents/extension-catalogentry.png)

When you click "Add Widget" in DNG, the catalog is presented to the user for selection.<br/>
![Widget catalog entry](https://github.com/jazz-community/dng-client-extensions/blob/master/Documents/extension-widgetcatalog.png)

You can load also load a widget, which is not part of the catalog, as long you know the path to the wigget definition (xml file).<br/>
![Add social gadget](https://github.com/jazz-community/dng-client-extensions/blob/master/Documents/extension-add-socialgadget.png)
