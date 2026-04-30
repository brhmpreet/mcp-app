# mcp-app

Spring Boot application that connects OpenAI chat with MCP tools using the Spring AI MCP client.

## What this project does

- Exposes an HTTP endpoint to send a prompt to an AI model.
- Registers MCP tools from a local stdio server (`filesystem` in `servers.json`).
- Lets the model call those tools during chat generation.

## Tech stack

- Java 25
- Spring Boot 4.0.6
- Spring AI 2.0.0-M5
- Maven
- Node.js / `npx` (to run MCP filesystem server)

## Project structure

- `src/main/java/com/mcp/app/McpAppApplication.java` - Spring Boot entry point
- `src/main/java/com/mcp/app/controller/AiController.java` - REST API controller
- `src/main/resources/application.properties` - app, OpenAI, and MCP client config
- `src/main/resources/servers.json` - MCP stdio server definition

## Prerequisites

1. Install Java 25.
2. Install Maven.
3. Install Node.js (includes `npx`).
4. Have an OpenAI API key.

## Configuration

### 1) OpenAI key

Set environment variable:

- `OPEN_AI_KEY`

PowerShell example:

```powershell
$env:OPEN_AI_KEY="your_openai_api_key"
```

### 2) MCP filesystem server paths

Update folder paths in `src/main/resources/servers.json` if needed:

- `E:\java\mcp-files-folder`
- `E:\java\mcp-files-folder-2`

These directories are exposed to the MCP filesystem server and can be used by model tool calls.

## Run the application

```bash
mvn spring-boot:run
```

The app starts on port `8081`.

## API

### Chat endpoint

- **Method:** `POST`
- **URL:** `http://localhost:8081/ai/chat`
- **Query param:** `query` (string)

Example:

```bash
curl -X POST "http://localhost:8081/ai/chat?query=List files in my MCP folder"
```

PowerShell example:

```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:8081/ai/chat?query=List files in my MCP folder"
```

## Notes

- The MCP server command uses `npx.cmd` in `servers.json`, which is appropriate for Windows.
- Logging for Spring AI chat advisors is set to `DEBUG` in `application.properties`.
- If MCP server startup is slow on first run, you can enable the commented timeout setting in `application.properties`.
