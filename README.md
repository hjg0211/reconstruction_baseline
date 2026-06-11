# LLM Traffic Pair Browser

A web-based tool for inspecting and analyzing HTTP traffic data captured from Claude API interactions. This tool is designed for research analysis of LLM behavior through traffic patterns.

## Overview

This project provides:
- **Traffic Pairing**: Automatically pairs request/response files by serial number
- **SSE Parsing**: Parses streaming responses from Anthropic API (Server-Sent Events)
- **Content Reconstruction**: Rebuilds fragmented streaming content into readable output
- **Interactive Visualization**: Browse and analyze traffic with an intuitive UI

## Project Structure

```
Baseline/
├── traffic_viewer.html      # Main viewer application
├── README.md
└── CCB-*/                   # Traffic capture folders (CCB-1 to CCB-18)
    ├── [serial] Request - api.anthropic.com_v1_messages.txt
    └── [serial] Response - api.anthropic.com_v1_messages.txt
```

## How to Use the Viewer

### Step 1: Open the Viewer

Open `traffic_viewer.html` in any modern web browser (Chrome, Firefox, Safari, Edge).

### Step 2: Upload Traffic Files

1. Click the upload box or drag-and-drop files into it
2. Select multiple `.txt` files containing request and response data from any `CCB-*` folder
3. The tool automatically parses and pairs files by serial number (e.g., `[43459]`)

### Step 3: Browse Traffic Pairs

The left panel displays all loaded traffic pairs with:
- **Serial number** and **timestamp**
- **Status badge**: Green (valid) or Red (invalid)
- **Metadata badges**: Request/Response presence, model name
- **Preview snippet**: First 220 characters of content

### Step 4: Inspect Details

Click on any traffic pair to view full details:

- **Request Tab**: Shows HTTP headers, request line, and request body (JSON expandable)
- **Response Tab**: Shows parsed LLM response including:
  - Text output
  - Extended thinking (Claude's reasoning)
  - Tool calls with parameters

### Step 5: Analyze Statistics

The top panel shows statistics for the selected traffic:
- Number of events and content blocks
- Text content and tool calls count
- Thinking chunks (if extended thinking is enabled)
- Token usage (input/output)

## Supported File Formats

The viewer supports multiple response formats:

| Format | Description |
|--------|-------------|
| **SSE** | Server-Sent Events (primary Anthropic API format) |
| **NDJSON** | Newline-delimited JSON |
| **JSON** | Single or array of JSON objects |

## Data Validation

A traffic pair is marked as **valid** if:
- Both request and response files are present
- Response can be successfully parsed
- At least one event was parsed
- At least one content block was finalized

## Use Cases

- **Research Analysis**: Study LLM behavior through traffic patterns
- **Debugging**: Inspect prompts/requests that led to specific responses
- **Cost Analysis**: Examine token usage patterns
- **Tool Use Study**: Analyze when and how Claude uses tools
- **Thinking Analysis**: Examine extended thinking patterns

## Dataset

This baseline contains 18 captured traffic datasets (CCB-1 through CCB-18) from various Claude API interactions, including:
- `/v1/messages` - Main Claude API calls
- `/v1/messages/count_tokens` - Token counting requests

## Requirements

- Modern web browser with JavaScript enabled
- No server or installation required - runs entirely in the browser

## License

This project is part of a Master Thesis research baseline.
