By default, chlorine-finder supports detection of elements, listed in the table below.
The default elements are defined in [finders_default.xml](https://github.com/dataApps/chlorine-finder/blob/master/src/main/resources/finders_default.xml)

| # | Element |  type | Enabled | Comments|
| --- | --- |--- | --- |---|
| 1 | Email | regex | yes |
| 2 | CreditCard | Java Class | yes | Luhn check enabled. Detects he following cards : Mastercard, Visa, AMEX, Diners Club, Discover, JCB
| 3 | US Phone | regex | yes |
| 4 | IP v4 | regex | yes |
| 5 | US Street Address | regex | yes |
| 6 | US SSN | regex | yes | spaces and dashes detected.
| 7 | US ZipCode| regex | no |
| 8 | URL | regex | no |
| 9 | IP V6 | regex | no |


