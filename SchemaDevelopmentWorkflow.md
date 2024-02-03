# Overview

This page provides details on authoring and managing WNM schemas.

# JSON Schema

[JSON Schema](https://json-schema.org) provides a JSON dialect to create annotated
schema definitions in support of JSON document validation (similar to what W3C XML Schema
is to validation XML documents).  A JSON Schema document is simply JSON with a specific
grammar/dialect.

The [specification](https://json-schema.org/specification.html) provides the rules
and structure of crafting a JSON Schema document.  In addition, the [learning resources](https://json-schema.org/learn)
section provides examples and guides on becoming more familiar with JSON Schema.

## YAML

[YAML](https://yaml.org) is a superset of JSON and, when decoded, has similar
representations as JSON.  For example, in Python, parsing YAML or JSON results in
a Python native dictionary data type.

YAML is typically easier to author (less verbose/quoting/brackets), for example:

JSON example:
```json
{
    "data": {
        "foo": "bar"
    }
}
```

YAML example:
```yaml
data:
    foo: bar
```

Given that YAML is typically easier to author, there exist many JSON schema documents
authored as YAML.  This is typical in OpenAPI document definitions and associated
tooling (i.e. Swagger).  Creating JSON Schema documents as YAML provides an easier
management workflow, as well as the ability to serialize YAML to JSON for official
publications of JSON Schemas as required.  Organizations may also choose to simply
publish the JSON Schema as YAML (i.e. this is common practice in [OGC API](https://ogcapi.ogc.org) specifications).

# Schema examples
## Standards
- OGC API - Features schemas: https://github.com/opengeospatial/ogcapi-features/tree/master/core/openapi/schemas
- OGC API - Records schemas: https://github.com/opengeospatial/ogcapi-records/tree/master/core/openapi/schemas
## Software
- pygeometa schemas: https://github.com/geopython/pygeometa/blob/master/pygeometa/schemas/mcf/core.yml


# Development workflow

[Stoplight Studio](https://stoplight.io/studio) (free and open source) is a full GUI environment (web-based or desktop) for designing schemas, models and APIs (JSON/YAML/OpenAPI).  WNM schema bundles are generated using Stoplight Studio.

WNM schemas are managed in YAML, and bundled JSON Schema are generated to the main
branch of this repository in `schemas/wis2-notification-message-bundled.json`.


## WNM validation tools

There exist numerous toolkits for working with JSON Schema and YAML in a variety of
programming languages.  Contributors are free to use tools of their choice/preference,
however given the significant use of [Python](https://python.org) in
WMO projects, we will use Python tools to help demonstrate WNM validation.

The following tools are required before setting up a validation environment:

- [Python](https://python.org)
- [pip](https://pip.pypa.io)

### Installation

```bash
## install dependencies
pip3 install check-jsonschema
```

### Workflow

```bash
# validate an instance document against the schema
check-jsonschema --schemafile schemas/wis2-notification-message-bundled.json /path/to/sample/wnm-file.json
```