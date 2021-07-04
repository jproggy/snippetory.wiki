![Logo](http://www.jproggy.org/img/snippetorytx60.png)
# A code generation platform for java

While template engines, that are based on scripting languages, often lead to templates, overwhelmingly filled with all types of logic, Snippetory rather acts as a next generation token replacer. 
* By [regions](http://www.jproggy.org/snippetory/Syntax.html#Region) it supports loops and conditional inclusion
* metadata describes how data is bound to the template. 
* [intact templates](http://www.jproggy.org/snippetory/IntactTemplates.html) makes code generation more efficent. By using the right [Syntax](http://www.jproggy.org/snippetory/Syntax.html) it's possible to create have re-factoring support and other goodies on your templates.
* [Encodings](http://www.jproggy.org/snippetory/Encodings.html) make sure the output is sane.
* [Formats](http://www.jproggy.org/snippetory/Formats.html) ease the binding of different datatypes and formatting according to the locale.
* [TemplateWrapper](https://github.com/jproggy/snippetory/blob/master/snippetory-core/src/main/java/org/jproggy/snippetory/spi/TemplateWrapper.java) allow implementation of [crosscutting concerns](https://oncodedesign.com/crosscutting-concerns/)
* The [sql](http://www.jproggy.org/snippetory/snippetorySql.html) module provides named parameters to [JDBC](https://www.oracle.com/database/technologies/appdev/jdbc.html) no matter it's for
  * [Mysql](https://www.mysql.com)
  * [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-2019)
  * [Oracle](https://www.oracle.com/database/)
  * or any other JDBC database
* The Groovy module provides 
  * a [TemplateBuilder](https://github.com/jproggy/snippetory/blob/master/snippetory-groovy/src/main/groovy/org/jproggy/snippetory/groovy/TemplateBuilder.groovy)
  * and a [TemplateDynamizer](https://github.com/jproggy/snippetory/blob/master/snippetory-groovy/src/main/groovy/org/jproggy/snippetory/groovy/TemplateDynamizer.groovy) to make the usage of Snippetory in pretty transparent