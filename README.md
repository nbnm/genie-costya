# Databricks Notebooks

This folder contains notebooks intended to run inside a Databricks workspace.

## Costya Agent Metric View And Genie Space

Notebook:

- `create_costya_agent_metric_view_and_genie_space.ipynb`

Costya Agent is a Databricks Genie Space for answering questions about Databricks
usage, DBU/license cost, spend trends, allocation, and related identities.

Purpose:

- Create or replace a Unity Catalog metric view for Costya Agent.
- Validate the metric view with a bounded `MEASURE(...)` smoke query.
- Create a new Databricks Genie space that points at the metric view.

### Required Parameters

Update the first notebook cell before running:

```python
target_catalog = "your_catalog"
target_schema = "your_schema"
metric_view_name = "your_metric_view_name"
warehouse_id = "your_warehouse_id"
```

Optional flags:

```python
overwrite_metric_view = True
create_genie_space = True
```

### Authentication

The notebook is designed to run in Databricks without manually generating a token.

It uses:

- `WorkspaceClient()` to resolve workspace auth, workspace URL, and current user.
- `workspace_client.config.authenticate()["Authorization"]` as the bearer auth header.
- A direct REST call to `POST /api/2.0/genie/spaces` to create the Genie space.

### Parent Path

The Genie space parent path is derived automatically from the current Databricks user:

```text
/Workspace/Users/{current_user}
```

### Execution Notes

- The notebook mutates Databricks state when `overwrite_metric_view` or `create_genie_space` is true.
- The metric view definition reads from Databricks system tables and does not mutate source system tables.
- Run on a cluster or SQL-capable Databricks environment that has permission to create the target schema objects and create Genie spaces.
