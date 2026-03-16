# ADF-to-Databricks Plugin

A Claude Code plugin marketplace for migrating Azure Data Factory (ADF) components to Databricks equivalents. Complete end-to-end migration toolkit with 7 skills.

## Skills Included

| Skill | Description |
|---|---|
| `adf-arm-parser` | Parse ADF ARM template JSON into a structured component inventory with Databricks mapping recommendations and complexity scores |
| `adf-pipeline-converter` | Convert ADF pipeline orchestration and control flow activities to Databricks Workflow job YAML (DABs format) |
| `adf-copy-converter` | Convert ADF Copy Activities with their source/sink connectors, datasets, and linked services to Databricks ingestion notebooks |
| `adf-dataflow-converter` | Convert ADF Mapping Data Flows to Databricks Lakeflow Declarative Pipelines (DLT) or PySpark notebooks |
| `adf-expression-translator` | Translate ADF Expression Language functions and system variables to Python or Spark SQL equivalents |
| `adf-trigger-converter` | Convert ADF triggers and Integration Runtime configs to Databricks Workflow schedules and cluster configurations |
| `adf-bundle-assembler` | Assemble all converted Databricks artifacts into a complete Databricks Asset Bundle (DABs) project ready for deployment |

## Installation

### Step 1: Check existing marketplaces

Run the following to see currently installed marketplaces:

```
/plugins marketplace list
```

### Step 2: Add the marketplace

```
/plugin marketplace add birbalin25/adf-to-databricks-plugin
```

Once done, run `/plugins marketplace list` again to verify the new marketplace was added. You should see `adf-to-databricks-marketplace` in the list.

**If error — "marketplace is already installed":**
```
/plugin marketplace remove adf-to-databricks-marketplace
/plugin marketplace add birbalin25/adf-to-databricks-plugin
```

### Step 3: Install the plugin

Run the following to list all available plugins:

```
/plugins list
```

The `adf-to-databricks` plugin should appear under the **Discover** tab since it is not installed yet. Select `adf-to-databricks`, hit Enter, and you will see installation scope options (user scope, project scope, etc.). Choose your preferred option to proceed with installation.

Once done, run `/plugins list` again. The `adf-to-databricks` plugin should now disappear from the **Discover** tab and appear under the **Installed** tab.

### Step 4: Restart Claude Code session

Exit the current session and start a new one for the plugin to load:

```
/exit
```

Then start a new session:

```
claude
```

### Step 5: Verify skills are available

Run the following to list all available skills:

```
/skills
```

You should see all 7 skills listed under the `adf-to-databricks` plugin:

- `adf-to-databricks:adf-arm-parser`
- `adf-to-databricks:adf-pipeline-converter`
- `adf-to-databricks:adf-copy-converter`
- `adf-to-databricks:adf-dataflow-converter`
- `adf-to-databricks:adf-expression-translator`
- `adf-to-databricks:adf-trigger-converter`
- `adf-to-databricks:adf-bundle-assembler`

## Usage

Invoke skills with the plugin namespace prefix:

```
/adf-to-databricks:adf-arm-parser /path/to/ARMTemplateForFactory.json
/adf-to-databricks:adf-pipeline-converter
/adf-to-databricks:adf-copy-converter
/adf-to-databricks:adf-dataflow-converter
/adf-to-databricks:adf-expression-translator @pipeline().parameters.run_date
/adf-to-databricks:adf-trigger-converter
/adf-to-databricks:adf-bundle-assembler
```

### Typical Migration Workflow

1. **Parse** the ARM template to get a component inventory:
   ```
   /adf-to-databricks:adf-arm-parser /path/to/ARMTemplateForFactory.json
   ```

2. **Convert pipelines** to Databricks Workflow YAML:
   ```
   /adf-to-databricks:adf-pipeline-converter
   ```

3. **Convert Copy activities** to ingestion notebooks:
   ```
   /adf-to-databricks:adf-copy-converter
   ```

4. **Convert Data Flows** to DLT notebooks:
   ```
   /adf-to-databricks:adf-dataflow-converter
   ```

5. **Translate expressions** embedded in components:
   ```
   /adf-to-databricks:adf-expression-translator
   ```

6. **Convert triggers** to schedules:
   ```
   /adf-to-databricks:adf-trigger-converter
   ```

7. **Assemble** the complete DABs bundle:
   ```
   /adf-to-databricks:adf-bundle-assembler
   ```

## Managing the Plugin

```bash
# Update marketplace to latest version
/plugin marketplace update

# List installed plugins
/plugins list

# Remove the plugin
/plugin remove adf-to-databricks
```

## Repository Structure

```
adf-to-databricks-plugin/
├── .claude-plugin/
│   └── marketplace.json                              # Marketplace catalog
├── plugins/
│   └── adf-to-databricks/
│       ├── .claude-plugin/
│       │   └── plugin.json                           # Plugin manifest
│       └── skills/
│           ├── adf-arm-parser/
│           │   ├── SKILL.md
│           │   └── references/
│           ├── adf-bundle-assembler/
│           │   ├── SKILL.md
│           │   ├── assets/
│           │   └── references/
│           ├── adf-copy-converter/
│           │   ├── SKILL.md
│           │   └── references/
│           ├── adf-dataflow-converter/
│           │   ├── SKILL.md
│           │   └── references/
│           ├── adf-expression-translator/
│           │   ├── SKILL.md
│           │   └── references/
│           ├── adf-pipeline-converter/
│           │   ├── SKILL.md
│           │   └── references/
│           └── adf-trigger-converter/
│               ├── SKILL.md
│               └── references/
└── README.md
```

## License

MIT
