# CLAUDE.md - LlamaFS Developer Guide for AI Assistants

## Project Overview

**LlamaFS** is a self-organizing file manager that automatically renames and organizes files based on their content using AI/LLM technology. It uses Llama 3 models (via Groq or Ollama) to analyze file contents and suggest optimal directory structures following best practices and conventions.

### Core Features
- **Batch Mode**: Analyze a directory and suggest complete reorganization
- **Watch Mode**: Daemon that monitors filesystem events and learns from user behavior
- **Privacy-First**: Optional "incognito mode" using local Ollama instead of cloud APIs
- **Multi-Format Support**: Handles images (via Moondream), audio (via Whisper), PDFs, text files
- **Fast Processing**: <500ms file operations in watch mode with smart caching
- **Electron UI**: Desktop application built with React and TypeScript

## Repository Structure

```
llama-fs/
├── src/                          # Python backend core modules
│   ├── loader.py                 # Document loading and summarization
│   ├── tree_generator.py         # File tree structure generation
│   └── watch_utils.py            # Filesystem watcher event handlers
├── electron-react-app/           # Electron desktop application
│   ├── src/
│   │   ├── main/                 # Electron main process
│   │   │   ├── main.ts           # Main Electron entry point
│   │   │   ├── preload.ts        # Preload scripts
│   │   │   ├── menu.ts           # Application menu
│   │   │   └── util.ts           # Utilities
│   │   └── renderer/             # React frontend
│   │       ├── components/       # React components
│   │       │   ├── MainScreen.tsx
│   │       │   ├── FileLine.tsx
│   │       │   ├── FileDetails.tsx
│   │       │   └── Icons/        # Icon components
│   │       ├── App.tsx           # Main React app
│   │       └── index.tsx         # React entry point
│   ├── assets/                   # Icons and resources
│   └── package.json              # Electron app dependencies
├── notebooks/                    # Jupyter notebooks for development
├── sample_data/                  # Test data for development
├── server.py                     # FastAPI server (batch & watch endpoints)
├── main.py                       # CLI entry point
├── requirements.txt              # Python dependencies
├── .env.example                  # Environment variable template
└── README.md                     # User documentation
```

## Technology Stack

### Backend (Python)
- **FastAPI**: Web framework for REST API endpoints
- **Groq**: Fast cloud LLM inference (llama-3.1-70b-versatile)
- **Ollama**: Local LLM inference for privacy mode (moondream for images)
- **LlamaIndex**: Document loading and processing
- **Watchdog**: Filesystem event monitoring
- **AgentOps**: Logging and monitoring
- **ChromaDB**: Vector database support
- **LiteLLM**: Unified LLM interface

### Frontend (Electron + React)
- **Electron**: Cross-platform desktop framework
- **React 18**: UI framework
- **TypeScript**: Type-safe JavaScript
- **TailwindCSS**: Utility-first CSS framework
- **NextUI**: Component library (@nextui-org)
- **Webpack**: Module bundler
- **Jest**: Testing framework

## Key Components

### 1. Document Loader (`src/loader.py`)

**Purpose**: Load and summarize documents from filesystem

**Key Functions**:
- `get_dir_summaries(path)`: Main async function to get summaries for all files in directory
- `load_documents(path)`: Load documents using LlamaIndex SimpleDirectoryReader
- `summarize_document(doc, client)`: Summarize text documents using Groq
- `summarize_image_document(doc, client)`: Summarize images using Ollama Moondream
- `get_file_summary(path)`: Synchronous version for single file (used in watch mode)

**Supported File Types**:
- PDF documents (`.pdf`)
- Text files (`.txt`)
- Images (`.png`, `.jpg`, `.jpeg`)
- Can be extended to support `.docx`, `.py`, `.md`, `.ts` (currently commented out)

**Model Used**: `llama-3.1-70b-versatile` via Groq API

### 2. Tree Generator (`src/tree_generator.py`)

**Purpose**: Generate optimal file organization structure

**Key Function**:
- `create_file_tree(summaries, session)`: Takes file summaries and returns proposed src/dst paths

**Prompt Strategy**: Uses specific guidelines for file naming:
- Consider related files
- Identify metadata (date, sample, experiment)
- Abbreviate or encode metadata
- Use versioning when needed
- Avoid spaces and special characters
- Follow known conventions

**Output Format**: JSON array of `{src_path, dst_path}` pairs

### 3. Watch Utilities (`src/watch_utils.py`)

**Purpose**: Handle filesystem events in watch mode

**Key Components**:
- `Handler` class: Extends `FileSystemEventHandler` from watchdog
  - `set_summaries()`: Initialize summaries for watched directory
  - `update_summary(file_path)`: Update summary when file changes
  - `on_created/on_deleted/on_modified/on_moved`: Event handlers
- `create_file_tree(summaries, fs_events)`: Enhanced version that learns from user actions

**Learning Mechanism**: When users manually organize files, the system captures these patterns and uses them as examples in future suggestions.

### 4. FastAPI Server (`server.py`)

**Endpoints**:

1. **POST /batch** - Batch reorganization
   - Input: `{path, instruction?, incognito?}`
   - Process: Get summaries → Generate tree → Return suggestions
   - Returns: Array of file objects with `src_path`, `dst_path`, `summary`

2. **POST /watch** - Start watch mode
   - Input: `{path, instruction?, incognito?}`
   - Creates Observer and Handler
   - Returns: Streaming response with file suggestions as events occur

3. **POST /commit** - Execute file move
   - Input: `{base_path, src_path, dst_path}`
   - Validates paths and executes move operation
   - Creates destination directories as needed

**CORS**: Configured to allow all origins for Electron app communication

### 5. CLI Interface (`main.py`)

**Usage**: `python main.py <src_path> <dst_path> [--auto-yes]`

**Flow**:
1. Get directory summaries
2. Create file tree
3. Display tree using asciitree
4. Prompt for confirmation (unless --auto-yes)
5. Create new directory structure

## Development Workflows

### Backend Development

#### Setup
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your API keys:
# GROQ_API_KEY=your_key_here
# AGENTOPS_API_KEY=your_key_here

# (Optional) Install Ollama for incognito mode
ollama pull moondream
```

#### Running the Server
```bash
# Development mode with auto-reload
fastapi dev server.py

# Production mode
uvicorn server:app --host 0.0.0.0 --port 8000
```

#### Testing with CLI
```bash
# Run on a directory
python main.py /path/to/source /path/to/destination

# Skip confirmation
python main.py /path/to/source /path/to/destination --auto-yes
```

#### Testing with curl
```bash
# Batch mode
curl -X POST http://127.0.0.1:8000/batch \
  -H "Content-Type: application/json" \
  -d '{
    "path": "/Users/username/Downloads",
    "instruction": "Organize by date and type",
    "incognito": false
  }'

# Commit a file move
curl -X POST http://127.0.0.1:8000/commit \
  -H "Content-Type: application/json" \
  -d '{
    "base_path": "/Users/username/Downloads",
    "src_path": "file.pdf",
    "dst_path": "documents/2024/file.pdf"
  }'
```

### Frontend Development (Electron App)

#### Setup
```bash
cd electron-react-app

# Install dependencies
npm install

# Build DLL for development
npm run build:dll
```

#### Running the App
```bash
# Start development server (renderer + main)
npm start

# Or start components separately:
npm run start:renderer  # Webpack dev server
npm run start:main      # Electron main process
```

#### Building for Production
```bash
# Build all
npm run build

# Package for distribution
npm run package
```

#### Testing
```bash
# Run Jest tests
npm test

# Linting
npm run lint
```

## Configuration

### Environment Variables

**Required**:
- `GROQ_API_KEY`: API key from https://console.groq.com/keys
- `AGENTOPS_API_KEY`: API key from https://app.agentops.ai/settings/projects

**Optional**:
- Can configure Ollama endpoint if not using default localhost:11434

### File Type Extensions

To add support for new file types, modify `src/loader.py`:

```python
reader = SimpleDirectoryReader(
    input_dir=path,
    recursive=True,
    required_exts=[
        ".pdf",
        ".txt",
        ".png",
        ".jpg",
        ".jpeg",
        # Add new extensions here:
        # ".docx",
        # ".py",
        # ".md",
    ],
)
```

### Model Configuration

To change the LLM model, update the model parameter in:
- `src/loader.py`: `summarize_document()` function
- `src/tree_generator.py`: `create_file_tree()` function
- `src/watch_utils.py`: `create_file_tree()` function

Available Groq models:
- `llama-3.1-70b-versatile` (current)
- `llama-3.1-8b-instant` (faster, less accurate)
- `mixtral-8x7b-32768` (alternative)

## Code Conventions

### Python Code Style

1. **Async/Await**: Use async functions for I/O operations
   ```python
   async def get_dir_summaries(path: str):
       summaries = await get_summaries(doc_dicts)
   ```

2. **Type Hints**: Include type hints for function parameters
   ```python
   def create_file_tree(summaries: list, session) -> list:
   ```

3. **Error Handling**: Use try-except with retries for LLM API calls
   ```python
   max_retries = 5
   attempt = 0
   while attempt < max_retries:
       try:
           # API call
           break
       except Exception as e:
           attempt += 1
   ```

4. **AgentOps Decorators**: Use for monitoring important functions
   ```python
   @agentops.record_function("function description")
   async def my_function():
       pass
   ```

5. **Relative Paths**: Always convert to relative paths for portability
   ```python
   summary["file_path"] = os.path.relpath(summary["file_path"], path)
   ```

### TypeScript/React Code Style

1. **Functional Components**: Use function declarations, not arrow functions for components
   ```typescript
   export default function MainScreen() {
     // Component code
   }
   ```

2. **Type Safety**: Define interfaces for props and state
   ```typescript
   interface FileLineProps {
     file: FileData;
     onCommit: (file: FileData) => void;
   }
   ```

3. **Component Organization**:
   - One component per file
   - Co-locate related components in subdirectories
   - Separate icon components in `Icons/` directory

### Naming Conventions

- **Python files**: `snake_case.py`
- **TypeScript files**: `PascalCase.tsx` for components, `camelCase.ts` for utilities
- **Functions**: `snake_case` (Python), `camelCase` (TypeScript)
- **Classes**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE`

## Important Patterns

### 1. Smart Caching in Watch Mode

The watch mode uses intelligent caching to avoid reprocessing unchanged files:

```python
class Handler:
    async def set_summaries(self):
        self.summaries = await get_dir_summaries(self.base_path)
        self.summaries_cache = {s["file_path"]: s for s in self.summaries}

    def update_summary(self, file_path):
        # Only update changed file
        if not os.path.exists(path):
            self.summaries_cache.pop(file_path)
        else:
            self.summaries_cache[file_path] = get_file_summary(path)
```

### 2. Streaming Responses

Watch mode uses Server-Sent Events (SSE) for real-time updates:

```python
def stream():
    while True:
        response = response_queue.get()
        yield json.dumps(response) + "\n"

return StreamingResponse(stream())
```

### 3. JSON Mode Responses

All LLM interactions use structured JSON output:

```python
chat_completion = client.chat.completions.create(
    messages=[...],
    model="llama-3.1-70b-versatile",
    response_format={"type": "json_object"},
    temperature=0,  # Deterministic for consistency
)
```

### 4. Learning from User Actions

Watch mode captures user file organization patterns:

```python
def on_moved(self, event):
    self.events.append({"src_path": src_path, "dst_path": dest_path})
    # Use events as examples in next prediction
    files = self.callback(
        summaries=self.summaries,
        fs_events=json.dumps({"files": self.events})
    )
```

## Testing

### Backend Testing

Test files are in Jupyter notebooks:
- `scratch.ipynb`: General development and testing
- `watch-api.ipynb`: Watch mode testing
- `ollama-moondream.ipynb`: Image processing testing

### Frontend Testing

Tests are in `electron-react-app/src/__tests__/`:
```bash
cd electron-react-app
npm test
```

### Sample Data

Use `sample_data/` directory for testing:
```bash
python main.py sample_data/ test_output/ --auto-yes
```

## Common Tasks for AI Assistants

### Adding Support for New File Types

1. Update `required_exts` in `src/loader.py:load_documents()`
2. If binary format, add custom document handler in `loader.py`
3. Test with sample files in `sample_data/`

### Modifying File Organization Logic

1. Update the `FILE_PROMPT` in `src/tree_generator.py`
2. Test with various file sets to ensure quality
3. Consider adding few-shot examples for better results

### Adding New API Endpoints

1. Add endpoint to `server.py` with proper type hints
2. Use Pydantic `BaseModel` for request validation
3. Add CORS if needed for Electron app access
4. Document the endpoint in this file

### Improving UI Components

1. Components are in `electron-react-app/src/renderer/components/`
2. Follow existing patterns (functional components, TypeScript)
3. Use Tailwind for styling
4. Test in development mode with `npm start`

### Debugging Watch Mode

1. Watch mode logs events to console
2. Check `update_summary()` calls for file processing
3. Verify `summaries_cache` is updated correctly
4. Use AgentOps dashboard for performance monitoring

## Performance Considerations

1. **Token Limits**: Text splitter limits chunks to 6144 tokens
2. **Batch Processing**: Use `asyncio.gather()` for parallel LLM calls
3. **Caching**: Only reprocess changed files in watch mode
4. **Streaming**: Use streaming responses for long-running operations
5. **Model Selection**: Use faster models for less critical tasks

## Security Considerations

1. **Path Validation**: Always validate file paths to prevent directory traversal
2. **API Keys**: Never commit `.env` file (listed in `.gitignore`)
3. **File Permissions**: Check file existence before operations
4. **Incognito Mode**: Use local Ollama for sensitive documents
5. **CORS**: Restrict origins in production deployments

## Deployment

### Backend Deployment

```bash
# Production server
uvicorn server:app --host 0.0.0.0 --port 8000 --workers 4

# Or use gunicorn
gunicorn server:app -w 4 -k uvicorn.workers.UvicornWorker
```

### Electron App Distribution

```bash
cd electron-react-app
npm run package
```

Builds are output to `electron-react-app/release/build/`

Supported platforms:
- macOS (x64, arm64)
- Windows (NSIS installer)
- Linux (AppImage)

## Troubleshooting

### Common Issues

1. **Import Errors**: Ensure virtual environment is activated
2. **API Key Errors**: Check `.env` file exists and has valid keys
3. **Ollama Connection**: Verify Ollama is running (`ollama serve`)
4. **CORS Errors**: Check server CORS configuration
5. **File Processing Failures**: Check file type is in `required_exts`

### Logs and Monitoring

- AgentOps dashboard: https://app.agentops.ai/
- Check terminal output for colored progress logs
- Electron logs: Check DevTools console
- FastAPI logs: Automatic logging to stdout

## Contributing Guidelines

When contributing to this project:

1. **Maintain Compatibility**: Ensure changes work with both Groq and Ollama
2. **Update Documentation**: Update this file for significant changes
3. **Test Thoroughly**: Test batch mode, watch mode, and Electron app
4. **Follow Conventions**: Match existing code style and patterns
5. **Add Type Hints**: Use type hints for all new Python functions
6. **Error Handling**: Add proper error handling and logging
7. **Performance**: Consider impact on processing speed

## Quick Reference

### Start Development Environment
```bash
# Terminal 1: Start backend
source venv/bin/activate
fastapi dev server.py

# Terminal 2: Start Electron app
cd electron-react-app
npm start
```

### Key Files to Modify

- **File type support**: `src/loader.py`
- **Organization logic**: `src/tree_generator.py`
- **Watch behavior**: `src/watch_utils.py`
- **API endpoints**: `server.py`
- **UI components**: `electron-react-app/src/renderer/components/`
- **Main Electron**: `electron-react-app/src/main/main.ts`

### Useful Commands

```bash
# Python CLI
python main.py <src> <dst> [--auto-yes]

# Start server
fastapi dev server.py

# Electron dev mode
cd electron-react-app && npm start

# Build Electron app
cd electron-react-app && npm run package

# Test with sample data
python main.py sample_data/ test_output/
```

---

**Last Updated**: 2025-11-14
**Project Version**: Based on commit a7a1426
