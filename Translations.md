DataModelFormation translates data models defines in JSON Schema to their equivalent representation in other languages. This page discusses how the translation is performed for each supported language.

# SQLAlchemy

- Each data model is translated to a SQLAlchemy mapping: https://docs.sqlalchemy.org/en/14/orm/tutorial.html#declare-a-mapping.
- `__tablename__` is set based on `x-dmf-sqlalchemy-tablename`.
- Each data model property is translated to a `Column`: https://docs.sqlalchemy.org/en/14/core/metadata.html#sqlalchemy.schema.Column. The following table defines the property type mapping:

| JSON Schema                      | SQLAlchemy                                                                                    |
| -------------------------------- | --------------------------------------------------------------------------------------------- |
| `integer`                        | `Integer`: https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Integer   |
| `number`                         | `Float`: https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Float       |
| `string` with `date-time` format | `DateTime`: https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.DateTime |
| `string` with `date` format      | `Date`: https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Date         |
| `string` with `time` format      | `Time`: https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Time         |
| `string`                         | `String`: https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.String     |
| `boolean`                        | `Boolean`: https://docs.sqlalchemy.org/en/14/core/type_basics.html#sqlalchemy.types.Boolean   |

- The `primary_key` argument to a `Column` is set based on `x-dmf-sqlalchemy-primary-key`.
- The `nullable` argument is set based on whether `null` is in the `type` array.
