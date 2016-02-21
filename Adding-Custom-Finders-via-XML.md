Chlorine-finder internally uses a set of _Finders_ to perform detection. 

The Finders can be specified as a regular expression or a Java Class.

Chlorine allows adding new Finders by declaring the Finders in an XML file. 

New finders can also be added programmatically. See [Add Finders programmatically](https://github.com/dataApps/chlorine-finder/wiki/Adding-Finders-via-code)

##Adding new Finders via XML file
  
One can easily extend Chlorine by adding regular expressions to an XML file and specifying that XML file during initialization.
For Complex detection logic, one define a new Finder by implementing the Finder class. This can be plugged via the XML file.

### Adding new Pattern based Finders.

Let's say, you want to add a new Finder which finds elements matching hostnames. Follow the 3 simple steps to add the new Finder. 

* **Step 1** - Identify the regular expression. One good site to test regular expressions is http://regexpal.com.
A sample regular expression to detect hostnames is
```
 (\D|^)([a-zA-Z0-9](?:(?:[a-zA-Z0-9-]*|(?<!-)\.(?![-.]))*[a-zA-Z0-9]+)?)(\D|$)
```
* **Step 2** - Create an XML file - say finders.xml and add the finder definition
```xml
	<finder>
		<name>HostNames</name>
		<pattern>
                (\D|^)([a-zA-Z0-9](?:(?:[a-zA-Z0-9-]*|(?<!-)\.(?![-.]))*[a-zA-Z0-9]+)?)(\D|$)
		</pattern>
		<enabled>true</enabled>
	</finder>
```
Multiple finder definitions can be defined in one XML file.
For a complete XML file, see [finders_default.xml](https://github.com/dataApps/chlorine-finder/blob/master/src/main/resources/finders_default.xml)

* **Step 3** - Include the finder.xml to the FinderEngine as follows:

```java
FinderEngine engine = new FinderEngine("/path/to/finders.xml")
//By default, all default finders (specified in finders_default.xml) is also added.

//Find different sensitive elements
List<String> matches = engine.find("some text");
```

### Adding Java Class based Finders

It is possible to define a new Finder as a Java class. The steps are as below.

* **Step 1** - Create a java class containing the Finder logic by implementing the interface - [io.dataapps.chlorine.finder.Finder](inder/javadoc/io/dataapps/chlorine/finder/Finder.html)

* **Step 2** - Create an XML file - say finders.xml and add the finder definition

```xml
	<finder>
		<name>Password</name>
		<class>com.example.PasswordFinder
		</class>
		<enabled>true</enabled>
	</finder>
```
Multiple finder definitions can be defined in one XML file.
For a complete XML file, see [finders_default.xml](https://github.com/dataApps/chlorine-finder/blob/master/src/main/resources/finders_default.xml)

* **Step 3** -Make sure that the Finder class (com.example.PasswordFinder in the example) is in the classpath)

* **Step 4** -  Include the finder.xml to the FinderEngine as follows:

```java
FinderEngine engine = new FinderEngine("/path/to/finders.xml")
//By default, all default finders (specified in finders_default.xml) is also added.

//Find different sensitive elements
List<String> matches = engine.find("some text");
```