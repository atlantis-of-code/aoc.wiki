```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "$id": "AocServerAppConfig",
  "title": "Aoc Server App Configuration Schema",
  "type": "object",
  "description": "Defines the configuration for a aoc server application",
  "additionalProperties": true,
  "required": ["base"],
  "patternProperties": {
    "^[^$]": { "allOf": [{"$ref": "#/$defs/aocServerAppConfigEnvironment"}]}
  },
  "$defs": {
    "aocServerAppConfigEnvironment":  {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "appId": { "default": "aoc_app", "description": "App identifier name. Use only lowercase letters, numbers, and _. Must mach with app_id in client.", "type": "string", "pattern": "[a-z0-9_]+" },
        "programName": { "default": "Program Name", "description": "Program name, i.e. the commercial name of your product. Must match with program_name in client.", "type": "string" },
        "locale": { "default": "en", "description": "Default is en. Language.", "type": "string" },
        "multiTenancy": { "default": false, "description": "Use false if there is only one app (database). Use true if there are more than one app (database).", "type": "boolean" },
        "node": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "port": { "default": 3000, "description": "HTTP server port.", "type": "number" },
            "logLevel": { "default": "debug", "description": "Pino logger level: fatal, error, warn, info, debug, trace, silent.", "enum": ["fatal", "error", "warn", "info", "debug", "trace", "silent"] },
            "requestLimit": { "default": "100kb", "description": "HTTP request size limit.", "type": "string", "pattern": "[0-9]+[kmgtp]?b$" },
            "useAuthHelper": { "default": true, "description": "Use false if you want to bypass the security checks.", "type": "boolean" },
            "sessionSecret": { "default": "", "description": "Any string for cookie secret salting, you can leave it blank but it is not recommended.", "type": "string" },
            "corsOrigin": { "default": "http://localhost:4200", "description": "CORS origin used in the server. Default is default angular ng serve url and port.", "type": ["string", "array"], "items": { "type": "string" }},
            "socketIo": {
              "type": "object",
              "additionalProperties": false,
              "description": "Socket.io configuration",
              "properties": {
                "postgresAdapter": {
                  "type": "object",
                  "additionalProperties": false,
                  "description": "Postgresql connection settings for the socket.io adapter. If you omit this property, no adapter will be used.",
                  "properties": {
                    "host": { "default": "The value in postgres.host.", "description": "DB host for socket.io adapter",  "type": "string" },
                    "port": { "default": "The value in postgres.port.", "description": "DB port for socket.io adapter", "type": "number" },
                    "username": { "default": "The value in postgres.username", "description": "DB username for socket.io adapter", "type": "string" },
                    "password": { "default": "The value in postgres.password", "description": "DB password for socket.io adapter", "type": "string" },
                    "db": { "default": "The value in postgres.db, you can use 'postgres' in case of multi tenancy.", "description": "DB name for socket.io adapter (socket_io_attachments table)", "type": "string" }
                  }
                }
              }
            },
            "skipVersion": { "default": false, "description": "Skip check of client and server version mismatch if true", "type": "boolean" }
          }
        },
        "postgres": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "host": { "default": "localhost", "description": "DB host",  "type": "string" },
            "port": { "default": 5432, "description": "DB port", "type": "number" },
            "username": { "default": "postgres", "description": "DB username", "type": "string" },
            "password": { "default": "", "description": "DB password", "type": "string" },
            "db": { "default": "aoc_db", "description": "DB name, necessary when multi_tenancy is false", "type": "string" },
            "debug": { "default": false, "description": "MikroORM debug mode activated", "type": "boolean" }
          }
        },
        "mail": {
          "type": "object",
          "description": "This section configures nodemailer to send emails. Omit it if you cannot send emails.",
          "additionalProperties": false,
          "properties": {
            "options": {
              "type": "object",
              "description": "Read https://nodemailer.com/smtp/",
              "properties": {
                "host": { "description": "SMTP host", "type": "string" },
                "port": { "default": 465, "description": "SMTP port", "type": "number" },
                "secure": { "default": true, "description": "SMTP is secure", "type": "boolean" },
                "auth": {
                  "type": "object",
                  "properties": {
                    "user": { "description": "SMTP user", "type": "string" },
                    "pass": { "description": "SMTP password", "type": "string" }
                  }
                }
              }
            },
            "defaults": {
              "type": "object",
              "description": "Read https://nodemailer.com/message/",
              "properties": {
                "from": { "description": "Default From in emails", "type": "string" }
              }
            }
          }
        },
        "reports": {
          "type": "object",
          "description": "This section configures report rendering in html and PDF (PDFs with wkhtmltopdf). Omit it if you do not want to render reports",
          "additionalProperties": false,
          "properties": {
            "wkhtmltopdfAbsolutePath": { "description": "Path to wkhtmltopdf binary. In Windows, use \\, eg: C:\\folder1\\wkhtmltopdf.exe" },
            "wkhtmltopdfDefaultArgs": { "default": ["--enable-local-file-access"], "description": "Arguments passed to wkhtmltopdf.", "type": "array" },
            "htmlBaseHref": { "default": "", "description": "Base href for HTML reports.", "type": "string" },
            "pdfCache": { "default": false, "description": "Cache generated PDF or not.", "type": "boolean" },
            "pdfCacheDirectory": { "default": "", "description": "Directory used for cached PDF files", "type": "string" },
            "workflows": {
              "type": "object",
              "description": "Add any custom properties you want to use in your workflows. Workflows are used, for instance, to postprocess pdfs, concatenate, etc.",
              "additionalProperties": true,
              "propertyNames": {
                "pattern": "^[^_]+"
              }
            }
          }
        },
        "custom": {
          "type": "object",
          "description": "Add your own custom properties that you need in your app.",
          "additionalProperties": true,
          "propertyNames": {
            "pattern": "^[^_]+"
          }
        },
        "license": { "description": "License number. See https://aoc-dev.io/pricing", "type": "string" }
      }
    }
  }
}
```