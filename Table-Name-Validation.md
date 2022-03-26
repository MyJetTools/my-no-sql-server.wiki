The table name can have 3-63 symbols

Allowed symbos are:
 * latin letter lowercase ['a'..'z'];
 * digits ['0'..'9']
 * dash symbol ['-']

Additional restrictions:

* table name can not have two and more dash '-' symbol
```diff
-  * Not Allowed Example: 'my--table-name';
```
* table name can be started from digit symbol or dash symbol only
```diff
-  * Not Allowed Example: '-my-table-name';
```
  
* table name can be ended with digit symbol or dash symbol only
```diff
-  * Not Allowed Example: 'my-table-name-';
```
