# Supported datatypes

Not all Talend datatypes are mapped to OpenEdge types and not all types are supported. Support can always be added by creating an issue and asking for it.

## OpenEdge datatypes

The following OpenEdge types are supoorted:

* LOGICAL
* DATE
* DECIMAL
* INTEGER
* INT64
* CHARACTER
* LONGCHAR
* MEMPTR
* DATETIME
* DATETIME-TZ

The more complex datastructures like temp-tables, datasets and classes are not supported for now. Also there is no support for extents. As said, a lot of things are still possible, just create an issue if you want something.

## Talend datatypes

Not all Talend datatypes are supported. Supported types are:

* Date
* String
* Long
* Integer
* Byte
* byte[]
* Short
* Double
* Float
* Bigdecimal
* Boolean
* Character

Unsupported data types are Document, Object and List. A lot of things are still possible, just create an issue if you want something, and will add it if possible. Or add it yourself and I will merge it in the next release.

## Possible mappings

| Java      | OpenEdge| Remarks  |
| ------------- |:-------------:| --------:|
| Date      | DATE | none    |
| Date      | DATETIME|  none    |
| Date      | DATETIME-TZ      |   none    |
| String| CHARACTER      |   none    |
| String| LONGCHAR|   none    |
| Long| INT64|   none    |
| Byte| INTEGER|   be careful, will not always fit|
| Integer| INTEGER|   none    |
| Short| INTEGER|    be careful, will not always fit|
| Double| DECIMAL| none  |
| Float| DECIMAL|    none  |
| Bigdecimal| DECIMAL|    none|
| Boolean| LOGICAL|    none|
| byte[]| MEMPTR|    none|
| Character| CHARACTER      |    none|