DataModelFormation translations from JSON Schema to another language (such as SQLAlchemy) try to find the closest possible mapping. However, there are certain JSON Schema features that may not be supported by the output language, some optional JSON Schema elements may be required in the output language and JSON Schema may not be descriptive enough for all features in the output language. DataModelFormation addresses this by imposing restrictions (JSON Schema features that cannot be used), expectations (optional JSON Schema features that must be used) and extensions (additions to JSON Schema) depending on the requested output language(s).

These restrictions, expectations and extensions are defined as configuration. The focus for restrictions and expectations is to detect violations as early as possible and to teach how to comply with them. Whenever a violation is detected the user must be informed:

1. where in the schema did the violation occur,
1. why is the restriction or expectation imposed and
1. how to resolve the violation.

The following sections discuss each supported language and define the restrictions, expectations and extensions for that language.