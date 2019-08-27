# Annotations

## @Barnacle

* **Parameters**: none
* **Location**: class, field
* **Function**: Marks fields and classes to be mapped by Barnacle. Fields and classes without that annotation will be ignored by Barnacle.

## @Tablename

* **Parameters**: value
* **Location**: class
* **Function**: Specifies table name for given VOF-class. Usage is mandatory. If not set, class name is used as                       table name.

## @Columnname

* **Parameters**: value
* **Location**:	field
* **Function**: Specifies column name for given field. Usage is mandatory. If not set, column name is set as field name.

## @PrimaryKey
* **Parameters**: none
* **Localisation**: field
* **Function**: Marks field as primary key field. Can be used to annotate multiple fields in order to define surrogate /composed primary key.


