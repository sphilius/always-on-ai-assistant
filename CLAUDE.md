# Claude.md - Always-On AI Assistant Development Guide

## Project Overview

**Always-On Deepseek AI Assistant** is a voice-controlled AI command execution system that allows users to interact with Typer-based CLI applications through natural speech. The system combines advanced speech-to-text, LLM reasoning, and text-to-speech technologies to create a seamless conversational interface for running CLI commands.

**Demo:** https://youtu.be/zoBwIi4ZiTA

---

## Repository Purpose

This repository demonstrates a complete pattern for building always-on voice-controlled AI assistants. It serves as both a **working implementation** and a **template** for others to extend with their own commands and business logic.

### Core Value Proposition

- **Voice-First Interface**: Hands-free interaction through natural speech
- **Command Generation**: AI converts natural language to executable CLI commands
- **Flexible Backend**: Supports Deepseek V3, Ollama, Claude, or Gemini
- **Real-time I/O**: Local STT (RealtimeSTT) + cloud TTS (ElevenLabs) with fallbacks
- **Session Memory**: Markdown-based scratchpad for conversation history and context
- **Production Ready**: Error handling, logging, configuration management

---

## Project Structure

```
always-on-ai-assistant/
├── modules/                          # Core Python modules
│   ├── typer_agent.py               # Main agent for Typer command generation
│   ├── base_assistant.py            # Base conversational assistant
│   ├── deepseek.py                  # DeepSeek API integration
│   ├── ollama.py                    # Ollama local model integration
│   ├── assistant_config.py          # Configuration loader & manager
│   ├── execute_python.py            # Python command execution utils
│   ├── utils.py                     # Logging, file I/O utilities
│   └── data_types.py                # Pydantic data models
│
├── commands/                         # Typer CLI command templates
│   ├── template.py                  # Full template with sample DB commands
│   │   ├── list-users               # List users by role
│   │   ├── create-user              # Add new user
│   │   ├── delete-user              # Remove user
│   │   └── ping-server              # Example server check
│   └── template_empty.py            # Minimal template for custom projects
│
├── prompts/                          # XML-based prompt templates
│   ├── typer-commands.xml           # Instruction set for command generation
│   │   └── Supports: context files, scratchpad history, natural language
│   └── concise-assistant-response.xml # Prompt for conversational responses
│
├── main_typer_assistant.py          # Entry point: Voice → Command → Execute
├── main_base_assistant.py           # Entry point: Voice → Chat → Response
│
├── assistant_config.yml             # Configuration file for assistants
│   ├── typer_assistant config       # Deepseek V3 + RealtimeSTT + ElevenLabs
│   └── base_assistant config        # Ollama phi4 + RealtimeSTT + pyttsx3
│
├── .env.sample                      # Environment variable template
├── assistant_config.yml             # Assistant personality & backend config
├── scratchpad.md                    # Active session memory (markdown-based)
├── pyproject.toml                   # Python project metadata
├── README.md                        # User-facing setup & usage guide
│
├── tests/                           # Unit test suite
│   ├── test_data_types.py          # Data structure validation
│   ├── test_deepseek.py            # DeepSeek API integration tests
│   └── test_execute_python.py       # Command execution tests
│
├── ai_docs/                         # AI documentation
│   └── ai_docs.md                   # Placeholder for AI-specific docs
│
├── images/                          # Demo screenshots
│   └── ada-deepseek-v3.png         # UI screenshot
│
└── output/                          # Runtime logs (gitignored)
    └── *.log                        # Session-specific log files
```

---

## Current Implementation Status

### ✅ Fully Implemented Features

#### 1. **Typer Assistant (Voice → Command → Execute)**
   - **Activation**: `uv run python main_typer_assistant.py awaken`
   - **Flow**:
     1. Listen for activation phrase (e.g., "Ada")
     2. Capture user speech with RealtimeSTT
     3. Send speech + context to Deepseek V3
     4. Parse generated Typer command
     5. Execute with mode control: `default` | `execute` | `execute-no-scratch`
     6. Respond via ElevenLabs TTS
   - **Evidence**: scratchpad.md shows successful execution of user commands
     - "list users that are viewers" → correct --role filter applied
     - Multi-command chains with && operators
     - Error recovery (user ID format correction)
     - Server ping with --wait flag interpretation

#### 2. **Base Assistant (Conversational Chat)**
   - **Activation**: `uv run python main_base_assistant.py chat`
   - **Configuration**: Uses Ollama (phi4 model) or Deepseek
   - **I/O**: RealtimeSTT + local TTS (pyttsx3) or ElevenLabs
   - **Use Case**: General conversational AI without command execution

#### 3. **Flexible LLM Backend**
   - **Primary**: Deepseek V3 (via OpenAI SDK)
   - **Fallback**: Ollama (local models)
   - **Also Supported**: Claude (Anthropic), Gemini (Google)
   - **Configuration**: YAML-based, swappable at runtime

#### 4. **XML Prompt Template System**
   - **Location**: `prompts/*.xml`
   - **Features**:
     - Dynamic variable substitution (`${variable}`)
     - Context file inclusion
     - Scratchpad history integration
     - Multi-prompt support (system + user)
   - **Example**: typer-commands.xml includes:
     - Task description
     - Available Typer commands with descriptions
     - User request context
     - Error handling instructions

#### 5. **Session Memory (Scratchpad)**
   - **Format**: Markdown-based for human readability
   - **Content**: Command requests, generated commands, outputs, timestamps
   - **Use Case**: Context for follow-up commands, debugging, audit trail
   - **Automatic**: Can be referenced in subsequent prompts

#### 6. **Command Execution & Output Capture**
   - **Executor**: Python's subprocess with output capture
   - **Error Handling**: Try-catch with informative error messages
   - **Logging**: Structured logs with emoji indicators for easy scanning
   - **Flexibility**: Supports command chaining (&&), pipes (|), etc.

#### 7. **YAML Configuration System**
   - **Location**: `assistant_config.yml`
   - **Configurable**:
     - Assistant personality (name, companion name)
     - LLM backend & API keys
     - STT provider (RealtimeSTT settings)
     - TTS provider (ElevenLabs, pyttsx3, RealtimeTTS)
     - Prompt templates
     - Execution modes

#### 8. **Testing Infrastructure**
   - **Framework**: pytest
   - **Coverage**: Data types, API integration, command execution
   - **Run**: `pytest tests/`

#### 9. **Production-Quality Logging**
   - **Format**: Structured with timestamps and severity levels
   - **Storage**: Session-specific files in `output/` directory
   - **Visual**: Emoji indicators for quick status recognition

---

### ⚠️ Known Limitations & Gaps

1. **Documentation Gaps**
   - Minimal inline code comments
   - Missing architecture diagrams
   - Limited troubleshooting guide
   - No API reference documentation
   - Deployment guide missing (Docker, systemd, etc.)

2. **Feature Gaps**
   - No support for multi-user sessions or access control
   - Limited error recovery for speech recognition failures
   - No command history beyond current session
   - No undo/rollback capabilities for executed commands
   - No rate limiting or quota management

3. **Testing Gaps**
   - Integration tests (end-to-end with real APIs) are minimal
   - No mock tests for STT/TTS services
   - Limited edge case coverage
   - No performance benchmarks

4. **AI/Prompt Engineering**
   - Prompt engineering is basic; room for improvement
   - No semantic caching for common requests
   - Limited handling of ambiguous or complex requests
   - No feedback loop for prompt refinement

5. **UI/UX**
   - Terminal-only interface
   - No visual progress indicators for long-running commands
   - No interactive command confirmation before execution
   - Limited accessibility features

---

## What's Been Done

### Recent Work (Branch: `claude/add-project-documentation-01Acu2gz4z5ZFMewuhs3Lupu`)

The current development branch shows recent updates focused on **documentation and stabilization**:

1. **README.md Updates**
   - Added demo video link
   - Improved setup instructions
   - Clear command examples
   - Architecture overview

2. **Image Assets**
   - Added `ada-deepseek-v3.png` for visual reference in documentation

3. **Generic "progress" Commits**
   - Last 20 commits are labeled "progress" with minimal descriptions
   - Suggests iterative development or work-in-progress state
   - No specific feature branches or organized commits

### What's Worked Well

✅ **Core Functionality**
- Voice-to-command generation is accurate and responsive
- Error recovery works (e.g., user ID format correction in scratchpad)
- Multi-command execution with command chaining
- Configuration system is flexible and YAML-based

✅ **Integration**
- Deepseek V3 API integration is stable
- RealtimeSTT + Faster Whisper provide good speech recognition
- ElevenLabs TTS produces natural-sounding responses
- Session memory (scratchpad) is practical and human-readable

✅ **User Experience**
- Demo shows clear, intuitive interaction model
- Activation phrase ("Ada") provides clear conversation flow
- Markdown output is easily readable and shareable

---

## What Hasn't Worked or Needs Improvement

❌ **Documentation**
- Inline code comments are sparse
- No troubleshooting guide for common issues
- Architecture diagrams would help new developers
- Deployment instructions are missing

❌ **Commit Quality**
- Recent commits all say "progress" with no descriptive messages
- Makes history difficult to follow
- No clear feature branches or release management

❌ **Testing**
- Very limited test coverage
- No integration tests with real services
- Edge cases likely not covered

❌ **Code Quality**
- No linting or formatting standards enforced
- Type hints could be more comprehensive
- Error messages could be more user-friendly

❌ **Scalability Concerns**
- No multi-user session support
- No rate limiting or quota management
- Session memory grows unbounded (no archive/rotation)

---

## Next Steps (Prioritized)

### Phase 1: Documentation & Knowledge Transfer (High Priority)

1. **Create Comprehensive Developer Guide**
   - Architecture diagrams (speech flow, module interactions)
   - API reference for each module
   - Configuration guide with all options
   - Troubleshooting guide (common errors & solutions)

2. **Improve Commit History**
   - Rewrite recent commit messages with descriptive content
   - Establish commit message standards (conventional commits?)
   - Create feature branches for future work

3. **Add Inline Code Comments**
   - Document complex logic in key modules
   - Add docstrings to functions/classes
   - Include examples in comments

4. **Setup Instructions**
   - Detailed step-by-step setup guide
   - Environment variable documentation
   - API key setup (Deepseek, ElevenLabs, etc.)
   - Troubleshooting section

### Phase 2: Testing & Quality (Medium Priority)

5. **Expand Test Coverage**
   - Add integration tests (with mocked APIs)
   - Test edge cases (empty input, very long text, etc.)
   - Add performance benchmarks

6. **Code Quality**
   - Run formatter (black/ruff)
   - Add type hints comprehensively
   - Create linting configuration
   - Code review checklist

### Phase 3: Features & Scalability (Medium Priority)

7. **Session Management**
   - Implement session archiving (compress old scratchpads)
   - Multi-user session support
   - Session search/retrieval

8. **Error Handling**
   - Improve speech recognition fallback
   - Command confirmation before execution (in sensitive scenarios)
   - Better error messages with recovery suggestions

9. **Performance**
   - Add request caching for duplicate commands
   - Optimize token usage for LLM calls
   - Rate limiting/quota management

### Phase 4: User Experience (Lower Priority)

10. **UI Improvements**
    - Web dashboard for session browsing
    - Visual progress indicators
    - Command history browser
    - A/B testing for prompt variations

11. **Accessibility**
    - Keyboard shortcuts
    - Screen reader support
    - Adjustable speech rate/volume controls

---

## Running the Project

### Setup

```bash
# Clone repository (already done)
# Copy environment file
cp .env.sample .env

# Edit .env with your API keys
# - DEEPSEEK_API_KEY (from api.deepseek.com)
# - ELEVEN_API_KEY (from elevenlabs.io)

# Install dependencies
uv sync

# (Optional) Install Python 3.11
uv python install 3.11
```

### Running Typer Assistant (Voice Control)

```bash
# Awaken the assistant
uv run python main_typer_assistant.py awaken \
  --typer-file commands/template.py \
  --scratchpad scratchpad.md \
  --mode execute

# Then speak: "Ada, list users that are viewers"
```

### Running Base Assistant (Chat)

```bash
# Start conversational chat
uv run python main_base_assistant.py chat
```

### Running Tests

```bash
pytest tests/
pytest tests/ -v  # Verbose
pytest tests/test_deepseek.py  # Specific file
```

---

## Key Technologies

| Category | Technology | Purpose |
|----------|-----------|---------|
| **LLM** | Deepseek V3 | Primary AI brain for command generation |
| **STT** | RealtimeSTT + Faster Whisper | Real-time speech recognition |
| **TTS** | ElevenLabs | Natural text-to-speech synthesis |
| **CLI** | Typer | Modern Python CLI framework |
| **Config** | PyYAML | Configuration management |
| **Validation** | Pydantic | Data structure validation |
| **Testing** | pytest | Unit testing framework |
| **Package Mgr** | uv | Fast Python package manager |

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    User (Voice)                              │
└────────────────────┬────────────────────────────────────────┘
                     │
         ┌───────────▼──────────────┐
         │   RealtimeSTT            │
         │  (Faster Whisper)        │
         └───────────┬──────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │   Text Input          │
         │  + Context (Scratchpad)
         └───────────┬───────────┘
                     │
         ┌───────────▼──────────────────┐
         │   XML Prompt Builder         │
         │  + Typer Commands Doc        │
         │  + Scratchpad History        │
         └───────────┬──────────────────┘
                     │
                     ▼
         ┌───────────────────────────────┐
         │   Deepseek V3 API             │
         │  (or Ollama/Claude/Gemini)    │
         └───────────┬───────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  Command Generation   │
         │  (Typer CLI syntax)   │
         └───────────┬───────────┘
                     │
                ┌────┴────┐
                │          │
        ┌───────▼───────┐ ┌─────▼──────────┐
        │  Default Mode │ │  Execute Modes │
        │  (Log only)   │ │  (Run command) │
        └───────┬───────┘ └────────┬──────┘
                │                   │
                └───────┬───────────┘
                        │
                ┌───────▼──────────┐
                │  Command Execute  │
                │  (Subprocess)     │
                └───────┬──────────┘
                        │
            ┌───────────▼───────────┐
            │  Log to Scratchpad    │
            │  + Capture Output     │
            └───────────┬───────────┘
                        │
            ┌───────────▼──────────────┐
            │   ElevenLabs TTS         │
            │  (or pyttsx3 fallback)   │
            └───────────┬──────────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Audio Response │
               │   (User Hears)  │
               └─────────────────┘
```

---

## Common Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| "API key invalid" | Missing/wrong DEEPSEEK_API_KEY | Check .env file, regenerate key |
| STT not working | Microphone permission or Faster Whisper not installed | `uv sync` to ensure deps installed |
| TTS audio missing | Missing ELEVEN_API_KEY | Check .env, fall back to pyttsx3 in config |
| Command not generated | Ambiguous user request | Rephrase more specifically, check scratchpad for context |
| Subprocess execution fails | Command syntax issue | Check generated command in scratchpad, adjust prompt |
| Session memory growing large | Scratchpad not archived | Consider manual cleanup or implement rotation |

---

## Code Style & Standards (To Be Established)

```python
# Recommended standards for future contributions:
# - Use type hints (PEP 484)
# - Follow PEP 8 via black formatter
# - Docstring style: Google-style (4-line minimum for public methods)
# - Commit messages: Conventional Commits (feat:, fix:, docs:, etc.)
# - Test coverage: Minimum 70% for new code
# - Error handling: Always catch specific exceptions
```

---

## Related Resources

- **Demo Video**: https://youtu.be/zoBwIi4ZiTA
- **RealtimeSTT**: https://github.com/KoljaB/RealtimeSTT
- **Faster Whisper**: https://github.com/SYSTRAN/faster-whisper
- **ElevenLabs Docs**: https://elevenlabs.io/docs/
- **Typer Documentation**: https://typer.tiangolo.com/
- **Deepseek API**: https://api.deepseek.com/

---

## Contact & Support

For issues, questions, or contributions:
1. Check the troubleshooting guide above
2. Review scratchpad.md for examples
3. Examine test files for usage patterns
4. Create detailed issue with: error message, steps to reproduce, environment info

---

**Last Updated**: 2025-11-16
**Current Branch**: `claude/add-project-documentation-01Acu2gz4z5ZFMewuhs3Lupu`
**Status**: Active Development (Documentation Phase)
