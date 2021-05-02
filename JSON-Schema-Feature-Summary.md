DataModelFormation relies on mapping JSON Schema features to features in other data model languages. For defining restrictions and translations for a new language, an understanding of JSON Schema features is required. This page provides a summary of all relevant JSON Schema features.

# Contents

1. [Types](#types)
1. [`string`](#string)
1. [`integer` and `number`](#integer-and-number)
1. [`boolean`](#boolean)
1. [`object`](#object)

# Types

JSON Schema defines 8 types:

1. `string`
1. `integer`
1. `number`
1. `boolean`
1. `object`
1. `array`
1. `null`

These can be used on their own or as combinations of types using the `type` keyword. More information here: https://json-schema.org/understanding-json-schema/reference/type.html

The below discussion concerns each of the above types.

# `string`

* `minLength` and `maxLength` constrain the number of characters of the property.
* `pattern` constrains the property value to conform to the regular expression.
* `format` constrains the property value to be a more specific kind of `string`. This is an *optional* feature. Inbuilt formats include:
    * `date-time`,
    * `date`,
    * `time` and
    * `json-pointer`.

More information here: https://json-schema.org/understanding-json-schema/reference/string.html#string

# `integer` and `number`

* `multipleOf` constrains the number to be a multiple of this value.
* `minimum`, `exclusiveMinimum`, `maximum` and `exclusiveMaximum` constrain the number to be within a range of values.

More information here: https://json-schema.org/understanding-json-schema/reference/numeric.html#numeric

# `boolean`

https://json-schema.org/understanding-json-schema/reference/boolean.html#boolean

# `object`

* `properties` is a key-value map that constrains the object properties with names matching the key to conform to the schema defined in the value. The schema can be any JSON Schema compliant value.
* `additionalProperties` either is `false`, in which case no properties not defined in `properties` are allowed, or an object which defines the schema of any properties not defined under `properties`.
* `required` is an array of property names that must be present on the object.
* `propertyNames` constrains the property names to conform with the schema of the value.
* `minProperties` and `maxProperties` sets the range for the number of properties an object can have.
* `dependencies` change the schema of an object based on the presence or absence of certain properties.
* `patternProperties` is a key-value map that constrains the object properties with names matching the pattern in the key to conform to the schema defined in the value.

https://json-schema.org/understanding-json-schema/reference/object.html#object

