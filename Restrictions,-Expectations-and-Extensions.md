# Restrictions, Expectations and Extensions

DataModelFormation translations from JSON Schema to another language (such as
SQLAlchemy) try to find the closest possible mapping. However, there are certain
JSON Schema features that may not be supported by the output language, some
optional JSON Schema elements may be required in the output language and JSON
Schema may not be descriptive enough for all features in the output language.
DataModelFormation addresses this by defining rules that impose restrictions
(JSON Schema features that cannot be used) and expectations (optional JSON
Schema features that must be used) and adding extensions (additions to JSON
Schema) depending on the requested output language(s).

These restrictions, expectations and extensions are defined as configuration.
The focus for rules is to detect violations as early as possible and to teach
how to comply with them. Whenever a violation is detected the user must be
informed:

1. where in the schema did the violation occur,
1. why is the rule imposed and
1. how to resolve the violation.

## Contents

1. [Rules](#rules)
   1. [Rule Assumptions](#rule-assumptions)
   1. [Rule Definition](#rule-definition)
1. [Extensions](#extensions)
1. [Languages](#languages)
   1. [Global](#global)
   1. [SQLAlchemy](#sqlalchemy)
   1. [Data Classes](#data-classes)
   1. [PynamoDB](#pynamodb)

## Rules

A rule expresses a restriction to or an expectation on top of JSON Schema.

## Rule Assumptions

1. Each data model is considered to have its own JSON Schema.
1. A data model is defined by (a) a name and (b) the root value.
1. Each value within a data model is addressable using a JSON Pointer
   (<https://tools.ietf.org/html/rfc6901>).

### Rule Definition

- A rule must define the reason it is imposed.
- A rule must define the language it is applicable to.
- The applicability of a rule to a value is initially defined as a regular
  expressions that matches one or more JSON Pointer to a value.
- The applicability of a rule to a value is optionally further refined by a
  function that receives (a) all data models by name, (b) the name of the data
  model, (c) the root value of the data model, (d) the JSON pointer to the value
  and (e) the value if the JSON Pointer regular expression matches and returns
  whether the rule is still applicable.
- The function that checks for applicability should dismiss a value as not
  applicable as quickly as possible.
- Whether a value violates the rule is determined by a function that receives
  (a) all data models by name, (b) the name of the data model, (c) the root
  value of the data model, (d) the JSON pointer to the value and (e) the value
  if the applicability of the rule has been established.
- The function checking for violation returns whether a violation has occurred
  and, if it has, how to resolve the violation.

## Extensions

A extension adds additional features to JSON Schema that are not supported by
default. This is done using extension properties that start with
`x-dmf-<language>-`. An extension property is made up of

1. the language it is applicable to,
1. a description that establishes why the extension exists and where it should
   be used,
1. the property name and
1. the schema of the property defined using JSON Schema.

## Languages

The following sections discuss each supported language and defines the rules and
extensions for that language.

### Global

The following rules apply to all languages.

1. If defined, the value of `$schema` must be
   `http://json-schema.org/draft/2020-12/schema#`. _If not defined, it is
   assumed to take that value_.
1. `allOf`, `anyOf`, `oneOf` and `not` are not supported. This is for
   implementation simplicity, which may be relaxed in the future.
1. `if`, `then` and `else` are not supported. This is for implementation
   simplicity, which may be relaxed in the future.
1. `$ref` is not supported. This is for implementation simplicity, which may be
   relaxed in the future.
1. `contentMediaType` is not supported. This is for implementation simplicity,
   which may be relaxed in the future.
1. `contentEncoding` is not supported. This is for implementation simplicity,
   which may be relaxed in the future.

#### Root Value

1. The data model root value cannot use `default`. This is because a default
   value for a data model has no meaning.
1. The data model root value cannot use `const`. This is because a constant
   value for a data model has no meaning.
1. The data model root value cannot use `enum` . This is for implementation
   simplicity, which may be relaxed in the future.
1. The data model root value cannot use `dependencies`. This is for
   implementation simplicity, which may be relaxed in the future.

### SQLAlchemy

SQLAlchemy is a Python ORM. You can find out more here:
<https://www.sqlalchemy.org>

#### SQLAlchemy Root Value

1. The data model root value must be of type `object` or `[object]`. This is
   because a data model is mapped to a database table which is most closely
   related to the `object` type.
1. The data model root value must define at least 1 property under
   `properties`. This is because properties are mapped to database columns and
   a database table must have at least 1 column.
1. The property names must be valid identifiers and not be a keyword as defined
   here:
   <https://docs.python.org/3/reference/lexical_analysis.html#identifiers>. This
   is because properties are mapped to class attributes which must satisfy this
   constraint.
1. The data model root value must have properties that are of the types
   `string`, `integer`, `number` or `boolean` or a combination of these with
   `null` in an array. This is for implementation simplicity, which may be
   relaxed in the future.
1. The data model root value either cannot use `additionalProperties` or it must
   set it to `false`. This is because SQL databases cannot have an arbitrary
   number of additional columns.
1. The data model root value cannot use `patternProperties`. This is because SQL
   databases cannot have an arbitrary number of additional columns.

### SQLAlchemy Property Value

1. If a property is of type `string`, it cannot define `maxLength`. This is for
   implementation simplicity, which may be relaxed in the future.
1. A property cannot define `default`. This is for implementation simplicity,
   which may be relaxed in the future.
1. A property cannot define `enum`. This is for implementation simplicity, which
   may be relaxed in the future.
1. A property cannot define `const`. This is for implementation simplicity,
   which may be relaxed in the future.

#### SQLAlchemy Extensions

1. Each data model root value must have the `x-dmf-sqlalchemy-tablename`
   extension property as a string which defines the table name the data model is
   mapped to in the database. This is because every table in the database must
   have a name.
1. A data model property may include the `x-dmf-sqlalchemy-primary-key`
   extension property as a boolean which sets the column for the property to be
   a primary key of the table in the database.

### Data Classes

Data Classes are a way of creating classes with special methods in Python. You
can find out more here: <https://docs.python.org/3/library/dataclasses.html>

#### Data Classes Root Value

1. The data model root value must be of type `object` or `[object]`. This is
   because a data model is mapped to a class which is most closely related to
   the `object` type.
1. The property names must be valid identifiers and not be a keyword as defined
   here:
   <https://docs.python.org/3/reference/lexical_analysis.html#identifiers>. This
   is because properties are mapped to class attributes which must satisfy this
   constraint.
1. The data model root value must have properties that are of the types
   `string`, `integer`, `number` or `boolean` or a combination of these with
   `null` in an array. This is for implementation simplicity, which may be
   relaxed in the future.
1. The data model root value either cannot use `additionalProperties` or it must
   set it to `false`. This is because classes cannot have an arbitrary number of
   additional attributes.
1. The data model root value cannot use `patternProperties`. This is because
   classes cannot have an arbitrary number of additional attributes.

#### Data Classes Property Value

1. A property cannot define `default`. This is for implementation simplicity,
   which may be relaxed in the future.
1. A property cannot define `enum`. This is for implementation simplicity, which
   may be relaxed in the future.
1. A property cannot define `const`. This is for implementation simplicity,
   which may be relaxed in the future.

### PynamoDB

PynamoDB is a Pythonic interface for Amazon's DynamoDB. You can find out more
here: <https://pynamodb.readthedocs.io/en/latest/index.html>

#### PynamoDB Root Value

1. The data model root value must be of type `object` or `[object]`. This is
   because a data model is mapped to a table which is most closely related to
   the `object` type.
1. The data model root value must define at least 1 property under
   `properties`. This is because properties are mapped to table properties and
   there must be at least a hash key defined for a table.
1. The property names must be valid identifiers and not be a keyword as defined
   here:
   <https://docs.python.org/3/reference/lexical_analysis.html#identifiers>. This
   is because properties are mapped to class attributes which must satisfy this
   constraint.
1. The data model root value must have properties that are of the types
   `string`, `integer`, `number` or `boolean` or a combination of these with
   `null` in an array. This is for implementation simplicity, which may be
   relaxed in the future.
1. The data model root value either cannot use `additionalProperties` or it must
   set it to `false`. This is because PynamoDB does not support arbitrary
   additional attributes.
1. The data model root value cannot use `patternProperties`. This is because
   PynamoDB does not support arbitrary additional attributes.

### PynamoDB Property Value

1. A property cannot define `default`. This is for implementation simplicity,
   which may be relaxed in the future.
1. A property cannot define `enum`. This is for implementation simplicity, which
   may be relaxed in the future.
1. A property cannot define `const`. This is for implementation simplicity,
   which may be relaxed in the future.

#### PynamoDB Extensions

1. Each data model root value must have the `x-dmf-pynamodb-table-name`
   extension property as a string which defines the table name the data model is
   mapped to in DynamoDB. This is because every table must have a name.
1. A data model property may include the `x-dmf-pynamodb-hash-key` extension
   property as a boolean which determines whether the property is the hash key.
1. Exactly one data model property must include the `x-dmf-pynamodb-hash-key`
   extension property with a value of `true` which sets that property to be the
   hash key.
1. A data model property may include the `x-dmf-pynamodb-range-key` extension
   property as a boolean which determines whether the property is the range
   key.
1. At most one data model property may include the `x-dmf-pynamodb-range-key`
   extension property with a value of `true` which sets that property to be the
   range key.
