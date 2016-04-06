Chlorine-finder allows one to mask sensitive elements.

## Sample code
```
String input = "text to mask";
MaskFactory maskFactory = new MaskFactory();
Masker masker = maskFactory.getMasker();
String result = masker.mask(input);
```
## Design

[Masker](https://github.com/dataApps/chlorine-finder/blob/master/src/main/java/io/dataapps/chlorine/mask/Masker.java) is an interface to express the masking functionality and [Redactor](https://github.com/dataApps/chlorine-finder/blob/master/src/main/java/io/dataapps/chlorine/mask/Redactor.java) implements Masker. Redactor accepts a FinderEngine and a configuration file. The configuration file contains the replacement strings. The configuration file should be a properties file of the following format:
finder-name=replacementString
Redactor looks up the configuration file in its class path, reads the replacements.

When mask function is invoked, Redactor find the sensitive elements using FinderEngine and subsitute the sensitive elements with the replacement strings.

## Configuration

The [MaskFactory](https://github.com/dataApps/chlorine-finder/blob/master/src/main/java/io/dataapps/chlorine/mask/MaskFactory.java) looks for [mask_default.xml](https://github.com/dataApps/chlorine-finder/src/main/resources/mask_default.xml) file in its classpath.
Based on this file, MaskFactory instantiates the Maskers.

For Redactor, the replacements needs to be specified via a properties in the classpath.
