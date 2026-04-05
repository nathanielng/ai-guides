# Google Workspace CLI (gws) Guide

A comprehensive guide to using the Google Workspace CLI (`gws`) to manage your Google Workspace services from the command line.

## What is gws?

The **Google Workspace CLI** (`gws`) is a command-line tool that lets you interact with Google Workspace services including Gmail, Drive, Sheets, Docs, Calendar, Forms, Chat, and more. It provides direct access to Google Workspace APIs without needing to write code.

**GitHub**: https://github.com/googleworkspace/cli

## Installation

### Prerequisites
- Google account with Workspace access
- OAuth 2.0 credentials set up

### Install via Homebrew (macOS)
```bash
brew install google-workspace-cli
```

### Install from Source
```bash
git clone https://github.com/googleworkspace/cli.git
cd cli
go build -o gws ./cmd
```

## Authentication

If not already authenticated, set up OAuth:

```bash
gws auth login
```

The tool supports multiple authentication backends:
- **Keyring** (default, secure) - stores credentials in system keyring
- **File** (for automation/CI/CD)
- **Environment variables** - for pre-obtained tokens

## Basic Command Structure

```bash
gws <service> <resource> [sub-resource] <method> [flags]
```

### Example
```bash
gws gmail users messages list
gws drive files get --params '{"fileId": "abc123"}'
gws sheets spreadsheets values append --params '{"spreadsheetId": "..."}' --json '{"values": [[...]]}'
```

## Available Services

| Service | Purpose |
|---------|---------|
| **drive** | Manage files, folders, shared drives |
| **gmail** | Send, read, manage email |
| **sheets** | Read and write spreadsheets |
| **docs** | Read and write Google Docs |
| **slides** | Create and edit presentations |
| **calendar** | Manage calendars and events |
| **tasks** | Manage task lists |
| **forms** | Read and write Google Forms |
| **keep** | Manage Google Keep notes |
| **chat** | Manage Chat spaces and messages |
| **people** | Manage contacts and profiles |
| **classroom** | Manage classes and coursework |
| **meet** | Manage Google Meet conferences |
| **admin-reports** | Access audit logs and usage reports |
| **events** | Subscribe to Google Workspace events |

## Common Flags

```bash
--params <JSON>           URL/query parameters as JSON
--json <JSON>             Request body as JSON (POST/PATCH/PUT)
--upload <PATH>           Upload a local file
--output <PATH>           Save binary response to file
--format <FMT>            Output format: json (default), table, yaml, csv
--page-all                Auto-paginate through all results
--page-limit <N>          Max pages to fetch (default: 10)
--page-delay <MS>         Delay between pages in ms (default: 100)
--api-version <VER>       Override API version (e.g., v2, v3)
```

## Examples

### Gmail

**List recent emails**
```bash
gws gmail users messages list --params '{"userId": "me", "maxResults": 10}'
```

**Get email details**
```bash
gws gmail users messages get --params '{"userId": "me", "id": "MESSAGE_ID", "format": "full"}'
```

**Get email metadata only**
```bash
gws gmail users messages get --params '{"userId": "me", "id": "MESSAGE_ID", "format": "metadata", "metadataHeaders": ["From", "Subject"]}'
```

**Send email**
```bash
gws gmail users messages send --params '{"userId": "me"}' --json '{
  "raw": "Base64EncodedMessage"
}'
```

### Drive

**List files**
```bash
gws drive files list --params '{"pageSize": 20, "q": "trashed=false"}'
```

**Get file metadata**
```bash
gws drive files get --params '{"fileId": "FILE_ID", "fields": "name, mimeType, webViewLink"}'
```

**Upload file**
```bash
gws drive files create --upload /path/to/file.txt --json '{"name": "My File"}'
```

### Sheets

**Get spreadsheet data**
```bash
gws sheets spreadsheets get --params '{"spreadsheetId": "SHEET_ID"}'
```

**Read values from a range**
```bash
gws sheets spreadsheets values get --params '{"spreadsheetId": "SHEET_ID", "range": "Sheet1!A1:B10"}'
```

**Append values**
```bash
gws sheets spreadsheets values append \
  --params '{"spreadsheetId": "SHEET_ID", "range": "Sheet1!A1"}' \
  --json '{"values": [["Name", "Age"], ["Alice", 30]]}'
```

### Calendar

**List events**
```bash
gws calendar events list --params '{"calendarId": "primary", "maxResults": 10}'
```

**Create event**
```bash
gws calendar events insert --params '{"calendarId": "primary"}' --json '{
  "summary": "Team Meeting",
  "start": {"dateTime": "2026-04-10T14:00:00Z"},
  "end": {"dateTime": "2026-04-10T15:00:00Z"}
}'
```

### Docs

**Get document**
```bash
gws docs documents get --params '{"documentId": "DOCUMENT_ID"}'
```

**Batch update document**
```bash
gws docs documents batchUpdate --params '{"documentId": "DOC_ID"}' --json '{
  "requests": [{"insertText": {"text": "Hello World"}}]
}'
```

## Output Formats

By default, responses are in JSON. Use `--format` to change:

```bash
# CSV format
gws gmail users messages list --params '{"userId": "me", "maxResults": 5}' --format csv

# Table format (human-readable)
gws drive files list --params '{"pageSize": 10}' --format table

# YAML format
gws calendar events list --params '{"calendarId": "primary"}' --format yaml
```

## Pagination

For large result sets, use `--page-all` to fetch all pages:

```bash
gws gmail users messages list --params '{"userId": "me"}' --page-all --page-limit 50
```

This outputs one JSON object per line (NDJSON format).

## Environment Variables

```bash
# Pre-obtained OAuth token
export GOOGLE_WORKSPACE_CLI_TOKEN="your-token-here"

# Custom credentials file
export GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE="~/.config/gws/credentials.json"

# OAuth client credentials
export GOOGLE_WORKSPACE_CLI_CLIENT_ID="your-client-id"
export GOOGLE_WORKSPACE_CLI_CLIENT_SECRET="your-client-secret"

# Override default config directory
export GOOGLE_WORKSPACE_CLI_CONFIG_DIR="~/.config/gws"

# Set log level
export GOOGLE_WORKSPACE_CLI_LOG="gws=debug"
```

## Schema Inspection

Get API schema for any endpoint to understand required/optional parameters:

```bash
gws schema gmail.users.messages.list
gws schema drive.files.create
gws schema sheets.spreadsheets.batchUpdate
```

This is helpful when you're unsure about parameters.

## Practical Use Cases

### 1. Email Analysis

Find your largest emails:
```bash
gws gmail users messages list --params '{"userId": "me", "maxResults": 100}' --format json | \
  jq '.messages[] | {id: .id, size: .sizeEstimate}' | \
  sort -k 3 -rn | head -20
```

### 2. Backup Drive Files

```bash
gws drive files list --params '{"pageSize": 100}' --page-all | \
  jq -r '.files[] | "\(.name) (\(.id))"'
```

### 3. Create Calendar Event

```bash
gws calendar events insert --params '{"calendarId": "primary"}' --json '{
  "summary": "Backup Reminder",
  "description": "Back up important files",
  "start": {"dateTime": "2026-04-15T09:00:00+08:00"},
  "end": {"dateTime": "2026-04-15T10:00:00+08:00"}
}'
```

### 4. Append to Spreadsheet

```bash
gws sheets spreadsheets values append \
  --params '{"spreadsheetId": "YOUR_SHEET_ID", "range": "Log!A1"}' \
  --json '{
    "values": [
      ["2026-04-05", "Task Completed", "John Doe"]
    ]
  }'
```

## Tips & Tricks

1. **Chain commands with jq** - Process JSON responses using `jq`
   ```bash
   gws gmail users messages list --params '{"userId": "me"}' | jq '.messages | length'
   ```

2. **Store responses** - Save API responses for later analysis
   ```bash
   gws drive files list > files-backup.json
   ```

3. **Dry run** - Test your commands before executing destructive operations
   ```bash
   gws schema gmail.users.labels.delete  # Check what parameters are needed
   ```

4. **Batch operations** - Use pagination and looping for bulk operations
   ```bash
   gws gmail users messages list --page-all | jq -r '.messages[].id' | \
     while read id; do
       gws gmail users messages delete --params "{\"userId\": \"me\", \"id\": \"$id\"}"
     done
   ```

## Troubleshooting

**Command not found**
```bash
which gws
# If not in PATH, ensure ~/.local/bin is in your $PATH
export PATH="$HOME/.local/bin:$PATH"
```

**Authentication errors**
```bash
# Re-authenticate
gws auth login

# Check keyring backend
export GOOGLE_WORKSPACE_CLI_LOG=gws=debug
```

**API quota exceeded**
- Add `--page-delay` to slow down requests
- Check GCP project quotas

## Resources

- **Official GitHub**: https://github.com/googleworkspace/cli
- **Report Issues**: https://github.com/googleworkspace/cli/issues
- **Google Workspace APIs**: https://developers.google.com/workspace
