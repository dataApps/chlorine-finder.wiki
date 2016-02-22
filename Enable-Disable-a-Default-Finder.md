The default finders are defined in [finders_default.xml](https://github.com/dataApps/chlorine-finder/blob/master/src/main/resources/finders_default.xml).
To see the current set of default finders, please visit [List of Finders](https://github.com/dataApps/chlorine-finder/wiki/List-of-Finders).

To add new finders, please visit [Adding Custom Finders via XML](https://github.com/dataApps/chlorine-finder/wiki/Adding-Custom-Finders-via-XML) or [Adding Finders via code](https://github.com/dataApps/chlorine-finder/wiki/Adding-Finders-via-code).

## Enable/Disable a default Finder

If you want to enable or disable a default finder, hee is what you do.
* copy [finders_default.xml](https://github.com/dataApps/chlorine-finder/blob/master/src/main/resources/finders_default.xml) to finders.xml
* Make the required changes in finders.xml
* Initialize the FinderEngine as follows:
```java
//the third parameter specifies whether to include default finders or not.
//Do not include them as we have the required default finders in /path/to/finders.xml
FinderEngine engine = new FinderEngine("/path/to/finders.xml", false, false);

List<String> matches = engine.find("sometext");
```
