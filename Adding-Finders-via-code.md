Chlorine-finder internally uses a set of Finders to perform detection.

The Finders can be specified as a regular expression or a Java Class.

Chlorine allows adding new Finders programmatically.

New finders can also be added via XML. See [Adding custom finders via XML](https://github.com/dataApps/chlorine-finder/wiki/Adding-Custom-Finders-via-XML).

## To add a regular expression based Finder

Let's say, you want to add a new Finder which finds elements matching hostnames.
The steps to add a new Finder are below:

* **Step 1** - Identify the regular expression. One good site to test regular expressions is http://regexpal.com.
A sample regular expression to detect hostnames is
```
 (\D|^)([a-zA-Z0-9](?:(?:[a-zA-Z0-9-]*|(?<!-)\.(?![-.]))*[a-zA-Z0-9]+)?)(\D|$)
```


* **Step 2** - Add the following code snippet to incorporate and use the regular expression as a Finder.

```java
		List<Finder> lstFinders = new ArrayList<>();
                
		Finder hostNameFinder = new RegexFinder("Host Name Finder" ,
				" (\D|^)([a-zA-Z0-9](?:(?:[a-zA-Z0-9-]*|(?<!-)\.(?![-.]))*[a-zA-Z0-9]+)?)(\D|$)");

		lstFinders.add(hostNameFinder);
		
                // add the list of finders to the set of default finders
		FinderEngine engine = new FinderEngine(lstFinders);
 
                List<String> matches = engine.find ("text to be scanned");

```
Note that we are using a [RegexFinder](https://dataapps.io/files/chlorine-finder/javadoc/io/dataapps/chlorine/pattern/RegexFinder.html) to incorporate the regular expression into the finder framework.

## Adding Java Class based Finders

It is possible to define a new Finder as a Java class. The steps are as below.

* **Step 1** - Create a java class containing the Finder logic by implementing the interface - [io.dataapps.chlorine.finder.Finder](https://dataapps.io/files/chlorine-finder/javadoc/io/dataapps/chlorine/finder/Finder.html)
A sample implementation is below :

```java
       static class SantaClaraZipCodeFinder implements Finder {

		@Override
		public String getName() {
			return "Santa Clara ZipCode";
		}

		@Override
		public List<String> find(Collection<String> inputs) {
			List<String> zipsFound = new ArrayList<>();
			for (String input:inputs) {
				zipsFound.addAll(find(input));
			}
			return zipsFound;
		}

		@Override
		public List<String> find(String input) {
			List<String> zipsFound = new ArrayList<>();
			if (input.contains("95050")) {
				zipsFound.add ("95050");
			}
			if (input.contains("95051")) {
				zipsFound.add ("95051");
			}
			if (input.contains("95054")) {
				zipsFound.add ("95054");
			}
			return zipsFound;
		}
	}
```

* **Step 2** - Incorporate the new Finder implementation into chlorine-finder framework.
Sample code snippet is below:
```java
                List<Finder> lstFinders = new ArrayList<>();
		Finder scFinder = new SantaClaraZipCodeFinder();
		lstFinders.add(scFinder);
		
		FinderEngine engine = new FinderEngine(lstFinders, false);

                List<String> matches = engine.find ("text to be scanned");
```