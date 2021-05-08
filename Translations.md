# Translations

DataModelFormation translates data models defines in JSON Schema to their
equivalent representation in other languages. This page discusses how the
translation is performed for each supported language.

## Contents

1. [SQLAlchemy](#sqlalchemy)
1. [Data Classes](#data-classes)
1. [PynamoDB](#pynamodb)

## SQLAlchemy

- Each data model is translated to a SQLAlchemy mapping:
  <https://docs.sqlalchemy.org/en/14/orm/tutorial.html#declare-a-mapping>.
- The name of the class is set based on the name of the data model.
- `__tablename__` is set based on `x-dmf-sqlalchemy-tablename`.
- Each data model property is translated to a `Column`:
  <https://docs.sqlalchemy.org/en/14/core/metadata.html#sqlalchemy.schema.Column>.
  The following table defines the property type mapping:

| JSON Schema                      | SQLAlchemy                                                                                      |
| -------------------------------- | ----------------------------------------------------------------------------------------------- |
| `integer`                        | `Integer`: <https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Integer>   |
| `number`                         | `Float`: <https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Float>       |
| `string` with `date-time` format | `DateTime`: <https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.DateTime> |
| `string` with `date` format      | `Date`: <https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Date>         |
| `string` with `time` format      | `Time`: <https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Time>         |
| `string`                         | `String`: <https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.String>     |
| `boolean`                        | `Boolean`: <https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Boolean>   |

- The `primary_key` argument to a `Column` is set based on
  `x-dmf-sqlalchemy-primary-key`.
- The `nullable` argument is set based on whether `null` is in the `type`
  array.

## Data Classes

- Each data model is translated to a data class:
  <https://docs.python.org/3/library/dataclasses.html>.
- The name of the class is set based on the name of the data model.
- Each data model property is translated to a class attribute. The following
  table defines the property type mapping:

| JSON Schema                      | Data Class                                                                               |
| -------------------------------- | ---------------------------------------------------------------------------------------- |
| `integer`                        | `int`: <https://docs.python.org/3/library/functions.html#int>                            |
| `number`                         | `float`: <https://docs.python.org/3/library/functions.html#float>                        |
| `string` with `date-time` format | `datetime.datetime`: <https://docs.python.org/3/library/datetime.html#datetime.datetime> |
| `string` with `date` format      | `datetime.date`: <https://docs.python.org/3/library/datetime.html#datetime.date>         |
| `string` with `time` format      | `datetime.time`: <https://docs.python.org/3/library/datetime.html#datetime.time>         |
| `string`                         | `str`: <https://docs.python.org/3/library/stdtypes.html#str>                             |
| `boolean`                        | `bool`: <https://docs.python.org/3/library/functions.html#bool>                          |

- The attribute type is wrapped in `typing.Optional` based on whether `null` is
  in the `type` array.

## PynamoDB

- Each data model is translated to a PynamoDB model:
  <https://pynamodb.readthedocs.io/en/latest>.
- The name of the model is set based on the name of the data model.
- `table_name` in the meta class is set based on `x-dmf-pynamodb-table-name`.
- Each data model property is translated to a class attribute. The following
  table defines the property type mapping:

| JSON Schema | PynamoDB                                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| `integer`   | `NumberAttribute`: <https://pynamodb.readthedocs.io/en/latest/api.html#pynamodb.attributes.NumberAttribute>   |
| `number`    | `NumberAttribute`: <https://pynamodb.readthedocs.io/en/latest/api.html#pynamodb.attributes.NumberAttribute>   |
| `string`    | `UnicodeAttribute`: <https://pynamodb.readthedocs.io/en/latest/api.html#pynamodb.attributes.UnicodeAttribute> |
| `boolean`   | `BooleanAttribute`: <https://pynamodb.readthedocs.io/en/latest/api.html#pynamodb.attributes.BooleanAttribute> |

- The `null` parameter for an attribute is set based on whether `null` is in the
  `type` array.
- The `hash_key` parameter for an attribute is set based on
  `x-dmf-pynamodb-hash-key`
- The `range_key` parameter for an attribute is set based on
  `x-dmf-pynamodb-range-key`
