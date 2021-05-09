# DataModelFormation

Create and manage data models in JSON Schema and translated data models into
other formats, such as SQLAlchemy, from the command line. Avoid duplicating
data model definitions in OpenAPI specifications, SQLAlchemy and in code and
instead define the data models in JSON Schema once and re-use the definitions
wherever you need. For example, the following JSON Schema defines an employee
(assume it is stored in `data-models.yaml`):

```YAML
# data-models.yaml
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

Install DataModelFormation using:

```bash
pip install data_model_formation
```

To translate the above JSON Schema to SQLAlchemy models:

```bash
data_model_formation data-models.yaml SQLAlchemy > models.py
```

> **_NOTE:_** The JSON Schema is assumed to be valid. Passing invalid JSON
> Schema results in undefined behavior.

Which writes the following SQLAlchemy models to `models.py`:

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

To translate the above JSON Schema to Dataclasses:

```bash
data_model_formation data-models.yaml dataclasses > models.py
```

Which writes the following Dataclasses to `models.py`:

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
