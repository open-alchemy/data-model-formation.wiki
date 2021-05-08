# DataModelFormation

Create and manage data models with JSON Schema as the source and translated data
models, such as SQLAlchemy, as the output. Avoid duplicating data model
definitions in OpenAPI specifications, SQLAlchemy and in code and instead define
the data models in JSON Schema once and re-use the definitions wherever you
need. For example, the following JSON Schema defines an employee:

```YAML
definitions:
  Employee:
    description: Person that works for a company
    type: object
    x-dmf-sqlalchemy-tablename: employee
    properties:
      id:
        description: Unique identifier for the employee
        type: integer
        x-dmf-sqlalchemy-primary-key: true
      name:
        description: A word or set of words by which a person is known
        type: string
```

which DataModelFormation translates to the following SQLAlchemy models:

```Python
import sqlalchemy as sa
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()


class Employee(Base):
    """
    Person that works for a company

    Attrs:
      id: Unique identifier for the employee
      name: A word or set of words by which a person is known

    """

    __tablename__ = "employee"
    id = sa.Column(sa.Integer, primary_key=True)
    name = sa.Column(sa.String)
```

and/ or to the following dataclasses:

```Python
from dataclasses import dataclass


@dataclass
class Employee:
    """
    Person that works for a company

    Attrs:
      id: Unique identifier for the employee
      name: A word or set of words by which a person is known

    """

    id: int
    name: str
```
