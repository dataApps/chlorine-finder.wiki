It is possible to scan the block of text and obtain the matches grouped by Finders.

Consider the following code snippet:

```java
 //initialize the engine with the default finders    
 FinderEngine engine = new FinderEngine();

  
 Map<String, List<String>> matchesByType = 
      engine.findWithType("My emails are a@example.com" +
  " and b@example.com, my phone number is 223-223-1234");

```
The returned map will be as follows:

```
Email  -> a@example.com , b@example.com
PhoneNumber -> 223-223-1234

``` 