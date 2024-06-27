```json
{
  "$schema": "http://json-schema.org/draft/2020-12/schema",
  "$id": "AocEntitiesAppConfig",
  "title": "Aoc Entities App Configuration Schema",
  "type": "object",
  "description": "Defines the configuration for entities and models that is going to be used for automatic extraction (from database) and code generation for an aoc application",
  "additionalProperties": false,
  "properties": {
    "$schema": { "type": "string"},
    "db": {
      "type": "object",
      "additionalProperties": false,
      "description": "Postgresql connection settings where metadata will be read from.",
      "properties": {
        "host": { "default": "localhost", "description": "DB host", "type": "string" },
        "port": { "default": 5432, "description": "DB port", "type": "number" },
        "user": { "default": "", "description": "DB username", "type": "string" },
        "password": { "default": "Env USERNAME in win32, or Env USER in nix", "description": "DB password", "type": "string" },
        "database": { "default": "", "description": "DB name", "type": "string" }
      }
    },
    "modelTargetPath": { "description": "Absolute or realtive path where client models .ts files and folders will be created and written (overwriting).", "type": "string" },
    "modelConfigTargetPath": { "description": "Absolute or realtive path where client model configs .ts files and folders will be created and written (without overwriting existing files).", "type": "string" },
    "entityTargetPath": { "description": "Absolute or realtive path where server entities .ts files and folders will be created and written (overwriting).", "type": "string" },
    "schemas": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 1,
      "uniqueItems": true
    },
    "localize": { "description": "Include angular's $localize for model and field names if true, otherwise just use a plain string", "type": "boolean", "default": false },
    "jsonColumns": {
      "type": "array",
      "description": "List of JSON structures used in the database",
      "items": {
        "type": "object",
        "properties": {
          "structure": {
            "type": "object",
            "additionalProperties": true,
            "description": "JSON structure for database column"
          },
          "columns": {
            "type": "array",
            "description": "Columns using this structure",
            "items": {
              "type": "string"
            }
          }
        }
      }
    },
    "entityBaseClass": {
      "type": "object",
      "additionalProperties": false,
      "description": "The base class definition that entities will extend from.",
      "properties": {
        "name": { "description": "ClassName, e.g. AppBaseEntity", "type": "string" },
        "path": { "description": "Relative path to the file used in import from, e.g. ../app-base-entity", "type": "string" },
        "implementedProperties": {
          "type": "array",
          "description": "Properties that will implement and provide the base class (app-base-entity), e.g. [\"id\"].",
          "items": {
            "type": "string"
          },
          "uniqueItems": true
        }
      }
    },
    "modelBaseClass": {
      "type": "object",
      "additionalProperties": false,
      "description": "The base class definition that models will extend from.",
      "properties": {
        "name": { "description": "ClassName, e.g. AppBaseModel", "type": "string" },
        "path": { "description": "Relative path to the file used in import from, e.g. ../app-base-model", "type": "string" },
        "implementedProperties": {
          "type": "array",
          "description": "Properties that will implement and provide the base class (app-base-model), e.g. [\"id\"].",
          "items": {
            "type": "string"
          },
          "uniqueItems": true
        }
      }
    },
    "pivotTables": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "description": "Pivot table definition and properties. You can check mikro-orm documentation to learn more.",
        "properties": {
          "owningSideColumn": { "description": "The table column that points to the owning side.", "type": "string" },
          "keepEntity": { "description": "In case you want to keep the entity definition in the source code.", "type": "boolean" },
          "cascade": {
            "type": "array",
            "description": "Optional array to define cascade property that will be passed to mikro-orm. Values can be one or more: \"remove\", \"all\", \"persist\".",
            "items": {
              "type": "string"
            },
            "uniqueItems": true
          }
        }
      }
    },
    "constEnums": {
      "type": "object",
      "description": "Definitions for constant enum values for schema.table.column.",
      "additionalProperties": {
        "type": "object",
        "properties": {
          "name": { "description": "Const enum variable name. (Optional: Default value will be column name in PascalCase)", "type": "string" },
          "localize": { "type": "boolean", "description":  "Add Angular's $localize or not, overrides global localize property.", "default": false },
          "items": {
            "type": "array",
            "description": "TS const enum property value, name will be inferred as uppercase snake case of value.",
            "minItems": 1,
            "items": {
              "type": ["string", "object"],
              "anyOf": [
                {
                  "type": "string",
                  "description": "Both value and label"
                },
                {
                  "type": "object",
                  "properties": {
                    "value": "Value",
                    "label": "Label"
                  }
                }
              ]
            }
          }
        }
      }
    },
    "virtualProperties": {
      "type": "object",
      "description": "Virtual properties that you want to generate for your entities. Use schema.table as keys.",
      "additionalProperties": {
        "type": "object",
        "additionalProperties": {
          "type": "object",
          "description": "Key is the field name.",
          "properties": {
            "type": { "description": "TS type", "type": "string" },
            "defaultValue": { "description": "TS value written as a string", "type": "string" }
          }
        }
      }
    },
    "eager": {
      "type": "object",
      "description": "Eager property added to entity relationship decorators. Use schema.table as keys and field name as values in array.",
      "additionalProperties": {
        "type": "array",
        "minItems": 1,
        "description": "Array of field names for those eager will be set to true.",
        "items": {
          "type": "string"
        }
      }
    },
    "lazy": {
      "type": "array",
      "description": "List of lazy loading fields. Use schema.table.field to be applied",
      "minItems": 1,
      "items": {
        "type": "string"
      }
    },
    "embedTables": {
      "type": "array",
      "minItems": 1,
      "description": "Array of schema.table for embeddable classes that will be embedded in entities.",
      "items": {
        "type": "string"
      }
    },
    "embedMap": {
      "type": "object",
      "description": "An object that defines a mapping between tables and the embeddables that will have embedded. Key is schema.table.",
      "additionalProperties": {
        "type": "array",
        "description": "Array of embed objects definif the embed schema.table and if they are inline or not.",
        "items": {
          "type": "object",
          "properties": {
            "embedTable": { "description": "schema.table", "type": "string" },
            "inline": { "description": "Inline or as a reference", "type": "boolean" }
          }
        }
      }
    },
    "cascades": {
      "type": "object",
      "description": "An object that defines cascade removes for foreign keys. Key is schema.table.",
      "additionalProperties": {
        "type": "object",
        "description": "An object that defines a cascade array for mikro-orm. Key is foreign key column, value is an array of strings (e.g. [\"remove\"]).",
        "additionalProperties": {
          "type": "array",
          "description": "Cascade behavior, e.g.: [\"remove\"]"
        }
      }
    },
    "threadSafe": {
      "type": "object",
      "description": "Tables that will be thread safe for api operations. Use schema.table as keys.",
      "additionalProperties": {
        "type": "string"
      }
    },
    "inherits": {
      "type": "object",
      "description": "Tables that inherit from another table different from base. Use schema.table as keys on target tables and schema.tables on values as parent table"
    }
  }
}
```