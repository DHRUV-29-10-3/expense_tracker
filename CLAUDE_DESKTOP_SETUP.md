# Claude Desktop Setup for Expense Tracker MCP Server

This guide explains how to configure your Expense Tracker MCP server to work with Claude Desktop.

## Configuration Steps

### 1. Locate Claude Desktop Configuration File

The configuration file is located at:
```
%APPDATA%\Claude\claude_desktop_config.json
```

Or typically:
```
C:\Users\<YourUsername>\AppData\Roaming\Claude\claude_desktop_config.json
```

### 2. Add MCP Server Configuration

Open the `claude_desktop_config.json` file and add your expense tracker server to the `mcpServers` section:

```json
{
  "mcpServers": {
    "expense-tracker": {
      "command": "uv",
      "args": [
        "--directory",
        "e:\\mcp\\expense_tracker",
        "run",
        "main.py"
      ],
      "env": {}
    }
  }
}
```

### 3. Complete Configuration Example

If your config file is empty or you want to see a complete example:

```json
{
  "mcpServers": {
    "expense-tracker": {
      "command": "uv",
      "args": [
        "--directory",
        "e:\\mcp\\expense_tracker",
        "run",
        "main.py"
      ],
      "env": {}
    }
  }
}
```

### 4. Restart Claude Desktop

After saving the configuration file, **restart Claude Desktop** completely for the changes to take effect.

## Verifying the Installation

Once Claude Desktop restarts:

1. Look for the 🔌 (plug) icon in the bottom-right corner of the chat interface
2. Click it to see available MCP servers
3. You should see "expense-tracker" listed with its available tools:
   - `add_expense` - Add a new expense
   - `edit_expense` - Edit an existing expense
   - `delete_expense` - Delete an expense by ID
   - `list_expenses` - List expenses within a date range
   - `summarize` - Summarize expenses by category

## Available Tools

### add_expense
Add a new expense entry to the database.
```
Parameters:
- date: Date of the expense (e.g., "2026-01-19")
- amount: Amount spent (e.g., 50.00)
- category: Category of expense (e.g., "Food")
- subcategory: (optional) Subcategory
- note: (optional) Additional notes
```

### edit_expense
Edit an existing expense entry.
```
Parameters:
- id: Expense ID to edit (required)
- date: New date (optional)
- amount: New amount (optional)
- category: New category (optional)
- subcategory: New subcategory (optional)
- note: New note (optional)
```

### delete_expense
Delete an expense by ID.
```
Parameters:
- id: Expense ID to delete
```

### list_expenses
List expenses within a date range.
```
Parameters:
- start_date: Start date (inclusive)
- end_date: End date (inclusive)
```

### summarize
Get expense summaries grouped by category.
```
Parameters:
- start_date: Start date (inclusive)
- end_date: End date (inclusive)
- category: (optional) Filter by specific category
```

## Troubleshooting

### Server doesn't appear in Claude Desktop
1. Verify the config file path is correct
2. Check that the JSON syntax is valid (no trailing commas, proper quotes)
3. Ensure `uv` is installed and available in your system PATH
4. Completely quit and restart Claude Desktop (not just minimize)

### Tool calls fail
1. Check that the `expenses.db` database exists in the expense_tracker directory
2. Verify file permissions for the database
3. Check Claude Desktop logs for error messages

### How to view Claude Desktop logs
Logs are typically located at:
```
%APPDATA%\Claude\logs\
```

## Example Usage in Claude Desktop

Once configured, you can ask Claude things like:

- "Add an expense for $25.50 for groceries on 2026-01-19"
- "Show me all expenses from January 1st to January 15th"
- "Edit expense ID 5 to change the amount to $30.00"
- "Delete expense ID 10"
- "Summarize my expenses by category for this month"

Claude will automatically use the appropriate MCP tools to manage your expenses!
