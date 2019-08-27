# Annotations

## @Barnacle

* **Parameters**: none
* **Location**: class, field
* **Function**: Marks fields and classes to be mapped by Barnacle. Fields and classes without that annotation will be ignored.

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

annotation:		@VobFactory
parameters:		none
localisation:	class
semantics:		Defines related value object to contain a VOB factory
				method. Referenced VOB-object must exist, otherwise
				generated code contains compile errors.

annotation:		@NotNull
parameters:		none
localisation:	field
semantics:		Annotates field as 'not null' in database.				
				
annotation:		@Default
parameters:		value
semantics:		Defines a default value for the intended column.
				
annotation:		@Type
parameters:		type: 	Type
				para1:	parameter 1 for type, empty string means
						not defined (as default).
				para2:	dito
localisation:	field
semantics:		When not used, java field type is automatically mapped to
				SQL-Type. Alternatively @Type can be used to define the
				type, e.g. (type="decimal", para1="5", para2="2")
				Warning: custom types (typed defined by @Type) are not
				checked for syntactically correctness. Syntax errors will
				lead to generator crashes as a result of SQL-Exceptions.
	
annotation:		@Unique
parameters:		indexName
localisation:	field
semantics:		Defines annotated field as constrained by a unique key.
				If parameter indexName is not given, the index name will 
				be set as column name. Defining the same index name
				for different fields will lead to one unique index, 
				containing all fields referenced by this name. Muliple
				unique indices can be definied for one intended table.
				
annotation:		@ForeignKey
parameter:		referenceTableName:		table name of referenced entity
					(mandatory)
				referenceColumnName:	column name of referenced entity
					(mandatory)
				foreignKeyName:			name of foreign key constraint
					(optional)
				onDeleteCascade:		adds 'on delete cascade' option to
					foreign key when set to true (optional, default is false)
				onUpdateCascade:		adds 'on update cascade' option to
					foreign key when set to true (optional, default is false)
				getEntityMethod:		determines wheather to generate a
					method in value object to get referenced entity (optional,
					default is false)
				setEntityMethod:		determines wheather to generate a
					method in value object to set referenced entity (optional,
					default is false, functionality not implemented yet)
				entityMethodName:		name of getter and setter name. "get"
					respectively "set" is added from left accordingly (optional,
					default is "get|set{VoClass}By{fk-name}"
				getReferenceEntityMethod:	determines wheather to generate a
					method in referenced value object to get referencing 
					entities (optional, default is false)
				setReferenceEntityMethod: 	determines wheather to generate a
					method in referenced value object to set referencing
					entities (optional, defautl is false, not implemented yet)
				referenceEntityMethodName: see entityMethodName
localisation:	field
semantics:		Defines foreign keys (FKs). 
				* FKs can be defined based on one or multiple fields. 
				If FK is defined based on multiple fields, all
				fields must be annotated, using identical definitions for
				parameter 'foreignKeyName'. All other annotation parameters for 
				that fields, that do not contain default values must be defined 
				indentical.
				* Referenced fields must be primary key fields.
				* Each entity can contain zero, one or mulitple foreign key
				definitions.
				* A field can possibly be part of different foreign key
				definitions. If so, the field should be annotated for each
				fk definition. Multiple annotations of a given field is
				syntactically not possible though. Instead, each parameter
				of annotation element @ForeignKey is defined as an array.
				
				
					 