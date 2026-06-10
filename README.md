# Grounding Chat Application (byot-capApp-01)

A simplified CAP application featuring an AI chatbot powered by the Grounding Service, which queries a Python API backend to retrieve knowledge-base grounded answers.

## Architecture

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐         ┌──────────────┐
│   UI5 Chat  │ ──────> │  CAP Grounding   │ ──────> │ Destination │ ──────> │  Python API  │
│   Frontend  │ OData   │     Service      │  Cloud  │  python-api │  POST   │  /api/ask    │
└─────────────┘         └──────────────────┘   SDK   └─────────────┘         └──────────────┘
```

## Project Structure

```
byot-capApp-01/
├── app/
│   ├── grounding_chat_ui/          # UI5 frontend application
│   │   ├── webapp/
│   │   │   ├── controller/         # ChatView controller (grounding only)
│   │   │   ├── view/               # XML views
│   │   │   ├── css/                # Styles
│   │   │   ├── i18n/               # Internationalization
│   │   │   ├── model/              # Models
│   │   │   ├── manifest.json       # App descriptor
│   │   │   └── index.html
│   │   ├── annotations.cds         # UI annotations
│   │   ├── package.json
│   │   └── ui5.yaml
│   └── services.cds                # Service exports
├── srv/
│   ├── grounding-service.cds       # Service definition
│   └── grounding-service.js        # Service implementation
├── package.json
├── .gitignore
├── default-env.json.example        # Destination config template
└── README.md
```

## Features

- **Grounding Service**: OData V4 action `ask(question, max_chunks)` that queries the Python API
- **Knowledge Base Sources**: Displays source citations and chunk information
- **Grounded Badge**: Visual indicator showing whether the answer is grounded in the knowledge base
- **Modern Chat UI**: Clean, responsive SAP UI5 interface with typing indicators
- **Real-time Interaction**: Enter key support for quick message sending

## Prerequisites

- Node.js (v18 or later)
- npm
- A running Python API backend (typically on `http://localhost:8000`)

## Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure the Python API Destination

Create a `default-env.json` file in the project root (copy from `default-env.json.example`):

```json
{
  "destinations": [
    {
      "name": "python-api",
      "url": "http://localhost:8000",
      "forwardAuthToken": false
    }
  ]
}
```

**For local development**: Update the URL to point to your local Python API.

**For BTP production**: Configure the `python-api` destination in the SAP BTP Cockpit instead.

## Running the Application

### Development Mode

Start the application with live reload:

```bash
npm run watch
```

Or use the standard CDS watch:

```bash
cds watch
```

The application will open automatically at `http://localhost:4004/groundingchat/index.html`.

### Accessing the Services

- **UI5 Application**: `http://localhost:4004/groundingchat/index.html`
- **OData Service Metadata**: `http://localhost:4004/grounding/$metadata`
- **Test Action** (in browser console or API tool):
  ```
  POST http://localhost:4004/grounding/ask
  Content-Type: application/json
  
  {
    "question": "What is SAP CAP?",
    "max_chunks": 6
  }
  ```

## API Reference

### Grounding Service

**Path**: `/grounding/`

**Action**: `ask`

**Parameters**:
- `question` (String, required): The user's question
- `max_chunks` (Integer, optional, default: 6): Maximum number of knowledge chunks to retrieve

**Response** (`AskResponse`):
```typescript
{
  question: string;      // Original question
  answer: string;        // Generated answer
  sources: string[];     // List of source citations
  chunk_count: number;   // Number of chunks used
  grounded: boolean;     // Whether answer is grounded
}
```

## Development

### Authentication

For **development**, the app uses mocked authentication with a test user:
- Username: `test`
- Password: `test`

For **production**, configure XSUAA in BTP and the app will use proper authentication.

### Customization

- **Change UI texts**: Edit `app/grounding_chat_ui/webapp/i18n/i18n.properties`
- **Modify styles**: Edit `app/grounding_chat_ui/webapp/css/style.css`
- **Adjust max chunks**: Update the default in `app/grounding_chat_ui/webapp/controller/ChatView.controller.js` (line with `setParameter("max_chunks", 6)`)

## Deployment to BTP

1. Configure the `python-api` destination in BTP Cockpit
2. Build the MTA archive (if using MTA deployment):
   ```bash
   mbt build
   ```
3. Deploy to Cloud Foundry:
   ```bash
   cf deploy mta_archives/byot-capApp-01_<version>.mtar
   ```

## Troubleshooting

### Destination Not Found Error

**Error**: `Failed to reach Python API` or `Destination 'python-api' not found`

**Solution**: 
- Ensure `default-env.json` exists and contains the correct destination configuration
- Verify your Python API is running and accessible at the configured URL

### UI Not Loading

**Error**: Blank screen or 404 errors

**Solution**:
- Run `npm install` in both the root and `app/grounding_chat_ui/` directories
- Clear browser cache and reload
- Check that `cds watch` is running without errors

### OData Action Fails

**Error**: Action `ask` returns 400 or 500 errors

**Solution**:
- Verify the question is at least 3 characters long
- Check that the Python API is responding at `/api/ask`
- Inspect the Python API logs for errors

## Related Resources

- [SAP Cloud Application Programming Model](https://cap.cloud.sap/docs/)
- [SAPUI5 Documentation](https://sapui5.hana.ondemand.com/)
- [SAP Cloud SDK for JavaScript](https://sap.github.io/cloud-sdk/)

## License

This project is provided as-is for demonstration purposes.
# byot-capApp-01
