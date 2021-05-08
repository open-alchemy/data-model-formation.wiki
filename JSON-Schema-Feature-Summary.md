# JSON Schema Feature Summary

DataModelFormation relies on mapping JSON Schema features to features in other
data model languages. For defining restrictions and translations for a new
language, an understanding of JSON Schema features is required. This page
provides a summary of all relevant JSON Schema features.

## Contents

1. [Types](#types)
   1. [`string`](#string)
   1. [`integer` and `number`](#integer-and-number)
   1. [`boolean`](#boolean)
   1. [`object`](#object)
   1. [`array`](#array)
   1. [`null`](#null)
1. [Generic Keywords](#generic-keywords)
1. [Media](#media)
1. [Combining Schemas](#combining-schemas)
1. [Conditional Subschemas](#conditional-subschemas)
1. [`$schema`](#schema)
1. [Structuring Complex Schemas](#structuring-complex-schemas)

## Types

JSON Schema defines 8 types:

1. `string`
1. `integer`
1. `number`
1. `boolean`
1. `object`
1. `array`
1. `null`

These can be used on their own or as combinations of types using the `type`
keyword. More information here:
<https://json-schema.org/understanding-json-schema/reference/type.html>

The below discussion concerns each of the above types.

### `string`

- `minLength` and `maxLength` constrain the number of characters of the property.
- `pattern` constrains the property value to conform to the regular expression.
- `format` constrains the property value to be a more specific kind of `string`.
  This is an _optional_ feature. Inbuilt formats include `date-time`, `date`,
  `time` and `json-pointer`.

More information here:
<https://json-schema.org/understanding-json-schema/reference/string.html#string>

### `integer` and `number`

- `multipleOf` constrains the number to be a multiple of this value.
- `minimum`, `exclusiveMinimum`, `maximum` and `exclusiveMaximum` constrain the
  number to be within a range of values.

More information here:
<https://json-schema.org/understanding-json-schema/reference/numeric.html#numeric>

### `boolean`

More information here:
<https://json-schema.org/understanding-json-schema/reference/boolean.html#boolean>

### `object`

- `properties` is a key-value map that constrains the object properties with
  names matching the key to conform to the schema defined in the value. The schema
  can be any JSON Schema compliant value.
- `additionalProperties` either is `false`, in which case no properties not
  defined in `properties` are allowed, or an object which defines the schema of
  any properties not defined under `properties`.
- `required` is an array of property names that must be present on the object.
- `propertyNames` constrains the property names to conform with the schema of
  the value.
- `minProperties` and `maxProperties` sets the range for the number of
  properties an object can have.
- `dependencies` change the schema of an object based on the presence or absence
  of certain properties.
- `patternProperties` is a key-value map that constrains the object properties
  with names matching the pattern in the key to conform to the schema defined in
  the value.

More information here:
<https://json-schema.org/understanding-json-schema/reference/object.html#object>

### `array`

- `items` constrains the values of the array to either all conform to the schema
  if the value is an object or each item at an index to conform to the schema
  defined at that index in the items array fit he value is an array. If the
  value is an array, `additionalItems` is either `false` in which case no items
  beyond those defined under `items` are allowed or a schema which all
  additional items must conform to.
- `minItems` and `maxItems` constrain the array to have a length within a
  certain range.
- `uniqueItems` constrains the array values to be unique if the value is `true`.

More information here:
<https://json-schema.org/understanding-json-schema/reference/array.html#array>

### `null`

More information here:
<https://json-schema.org/understanding-json-schema/reference/null.html#null>

## Generic Keywords

- `title` and `description` are a short and long explanation for the purpose of
  the value.
- `default` provides a value for an item if it is missing.
- `examples` provides an array of values that conform with a schema.
- `$comment` is for JSON Schema comments only.
- `enum` restricts the value to any values within the array.
- `const` restricts a value to just that value.

More information:
<https://json-schema.org/understanding-json-schema/reference/generic.html>

## Media

- `contentMediaType` defines a MIME type of a string (e.g., `text/html`).
- `contentEncoding` defines the encoding of a string (e.g., `binary`).

More information:
<https://json-schema.org/understanding-json-schema/reference/non_json_data.html>

## Combining Schemas

- `allOf` requires a value to conform to all schemas in the array.
- `anyOf` requires a value to conform to any one or more of the schemas in the
  array.
- `oneOf` requires a value to conform to exactly one of the schemas in the array.
- `not` requires a value to not conform to the schemas.

More information:
<https://json-schema.org/understanding-json-schema/reference/combining.html>

## Conditional Subschemas

- `if` defines a subschema that, if it matches, applies the subschema under
  `then` and otherwise applies the subschema under `else`.

More information:
<https://json-schema.org/understanding-json-schema/reference/conditionals.html>

## `$schema`

Defines the JSON Schema draft for the JSON fragment. More information:
<https://json-schema.org/understanding-json-schema/reference/schema.html>

## Structuring Complex Schemas

- `$ref` is logically replaced by the value that referenced by the JSON pointer
  value.
- `$id` defines a unique identifier for the schema.

More information:
<https://json-schema.org/understanding-json-schema/structuring.html>
