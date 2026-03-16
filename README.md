# ADF-to-Databricks Plugin

A Claude Code plugin marketplace for migrating Azure Data Factory (ADF) components to Databricks equivalents.

## Skills Included

| Skill | Description |
|---|---|
| `adf-expression-translator` | Translate ADF Expression Language functions and system variables to Python or Spark SQL equivalents |
| `adf-trigger-converter` | Convert ADF triggers (Schedule, TumblingWindow, BlobEvents) to Databricks Workflow schedules and cluster configurations |

## Installation

### Step 1: Add the marketplace

```
/plugin marketplace add birbalin25/adf-to-databricks-plugin
```

### Step 2: Install the plugin

```
/plugin install adf-to-databricks@adf-to-databricks-marketplace
```

## Usage

Once installed, invoke skills with the plugin namespace prefix:

```
/adf-to-databricks:adf-expression-translator
```

```
/adf-to-databricks:adf-trigger-converter
```

### Example: Translate ADF Expressions

```
/adf-to-databricks:adf-expression-translator @pipeline().parameters.run_date, @concat('output_', utcNow()), @formatDateTime(utcNow(), 'yyyy-MM-dd')
```

### Example: Convert ADF Triggers

```
/adf-to-databricks:adf-trigger-converter Convert the ScheduleTrigger in my ARM template to a Databricks quartz cron expression
```

## Managing the Plugin

```bash
# Update marketplace to latest version
/plugin marketplace update

# List installed plugins
/plugin list

# Remove the plugin
/plugin remove adf-to-databricks
```

## Repository Structure

```
adf-to-databricks-plugin/
├── .claude-plugin/
│   └── marketplace.json                         # Marketplace catalog
├── plugins/
│   └── adf-to-databricks/
│       ├── .claude-plugin/
│       │   └── plugin.json                      # Plugin manifest
│       └── skills/
│           ├── adf-expression-translator/
│           │   ├── SKILL.md
│           │   └── references/
│           │       └── expression_catalog.md
│           └── adf-trigger-converter/
│               ├── SKILL.md
│               └── references/
│                   └── schedule_reference.md
└── README.md
```

## License

MIT
