# Zed Editor + Claude Code Integration Plan

## Overview
Create a Zed editor extension that acts as an MCP server, allowing Claude Code to automatically see what file is currently opened in Zed and what line/selection is active.

## User Requirements
- **Use case**: Auto-share context with Claude Code (seamless integration)
- **Approach**: Zed extension (native Rust + WebAssembly)
- **User skill level**: Comfortable with Rust

## Architecture

### Two-Component Design

The solution consists of **two Rust projects**:

1. **Zed Extension** (WebAssembly): Thin wrapper that spawns the MCP server
2. **Standalone MCP Server** (Native binary): Reads Zed environment variables and exposes them as MCP resources

**Key Insight**: Zed extensions cannot directly access editor state, BUT Zed automatically provides environment variables (`ZED_FILE`, `ZED_ROW`, `ZED_COLUMN`, `ZED_SELECTED_TEXT`, etc.) to spawned processes.

### Project Structure

```
zed-context-mcp/
├── extension/                    # Zed extension (compiles to WASM)
│   ├── Cargo.toml
│   ├── extension.toml
│   └── src/
│       └── lib.rs
│
├── server/                       # Standalone MCP server (native binary)
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
│
└── README.md
```

## Implementation Plan

### Phase 1: MCP Server Implementation

**File**: `server/src/main.rs`

1. Create Rust project with dependencies:
   - `rmcp` (v0.3) for MCP protocol
   - `tokio` for async runtime
   - `serde` for JSON serialization

2. Implement MCP resources:
   - `zed://active-file` - Current file path
   - `zed://cursor-position` - Line and column numbers
   - `zed://selection` - Selected text
   - `zed://context` - Full JSON context object

3. Read Zed environment variables on startup:
   - `ZED_FILE` - Absolute path to current file
   - `ZED_ROW` - Current line number
   - `ZED_COLUMN` - Current column number
   - `ZED_SELECTED_TEXT` - Highlighted text
   - `ZED_WORKTREE_ROOT` - Project root

4. Use stdio transport for communication with Claude Code

### Phase 2: Zed Extension Implementation

**File**: `extension/src/lib.rs`

1. Create Zed extension with `zed_extension_api` (v0.7.0)

2. Implement `Extension` trait with `context_server_command()`:
   - Returns command to spawn MCP server binary
   - Zed automatically passes environment variables to spawned process

3. Handle binary distribution:
   - Download from GitHub releases (platform-specific)
   - Cache in `~/.zed/extensions/zed-context-mcp/`
   - Support macOS, Linux, Windows

**File**: `extension/extension.toml`

4. Configure extension manifest:
   - Declare context server: `[context_servers.zed-context]`
   - Specify capabilities (if `download_file` needed)

### Phase 3: Build & Distribution

1. Set up cross-compilation for MCP server:
   - Create GitHub Actions workflow
   - Build for macOS, Linux, Windows
   - Publish as GitHub releases

2. Build Zed extension:
   - Compile to WASM: `cargo build --target wasm32-wasip1 --release`
   - Test in Zed dev mode

### Phase 4: Configuration & Testing

1. Install extension in Zed:
   - Via extension marketplace (when published)
   - Or dev installation: `zed: install dev extension`

2. Configure Claude Code to connect:
   ```json
   {
     "mcpServers": {
       "zed-context": {
         "command": "zed",
         "args": ["--mcp-server", "zed-context"]
       }
     }
   }
   ```

3. Test end-to-end:
   - Open file in Zed at specific line
   - Open Claude Code
   - Verify resources are available
   - Ask Claude Code about current file/position

## State Synchronization Strategy

### MVP Approach: Restart-Based

- MCP server is **short-lived** and restarts on each connection
- Each restart gets fresh environment variables from Zed
- Simple, reliable, no polling needed

**Limitation**: Environment variables are set once at process start. For real-time updates when cursor moves, would need:
- File-based IPC (Zed task writes state to file, MCP watches it)
- OR tool-based approach (Claude Code calls tools on-demand)
- OR resource subscriptions with notifications

**Recommendation**: Start with restart-based MVP, add real-time updates in Phase 2 if needed.

## Critical Files

1. **server/src/main.rs** (~200-300 lines)
   - MCP server implementation
   - Resource reading from env vars
   - Stdio transport communication

2. **extension/src/lib.rs** (~100-150 lines)
   - Zed extension entry point
   - Binary download/location logic
   - `context_server_command()` implementation

3. **server/Cargo.toml**
   - Dependencies: rmcp, tokio, serde
   - Must match MCP protocol version

4. **extension/extension.toml**
   - Extension manifest
   - Context server declaration

5. **.github/workflows/release.yml**
   - Cross-compilation CI/CD
   - Binary distribution automation

## Key Technical Challenges & Solutions

### Challenge 1: Accessing Editor State
- **Problem**: Zed extensions can't directly access cursor/file state
- **Solution**: ✅ Use Zed's environment variables (ZED_FILE, ZED_ROW, etc.)

### Challenge 2: Real-time Updates
- **Problem**: Env vars are static after process start
- **Solution**: ⚠️ MVP uses restart-based (fresh vars each connection). Production may need file watching or tool-based approach.

### Challenge 3: Multiple Windows
- **Problem**: User has multiple Zed windows open
- **Solution**: ⚠️ Zed env vars reflect focused window only (Zed limitation, not fixable in MCP server)

### Challenge 4: Binary Distribution
- **Problem**: Need to distribute MCP server for macOS/Linux/Windows
- **Solution**: 🔧 GitHub Actions for cross-compilation + extension auto-downloads

## Privacy & Security

**What data is shared**:
- File paths (may contain sensitive directory names)
- Cursor position and selected text
- Project root path

**Mitigations**:
- Opt-in (user must install extension)
- Local-only (no network access)
- No persistence or logging
- Clear permissions in extension manifest

## Verification

After implementation, test:

1. **Basic functionality**:
   - [ ] Extension installs in Zed
   - [ ] MCP server binary downloads
   - [ ] Server spawns when extension loads
   - [ ] Resources appear in Claude Code

2. **Context accuracy**:
   - [ ] Correct file path displayed
   - [ ] Correct line/column numbers
   - [ ] Selection text captured
   - [ ] Works across file switches

3. **Edge cases**:
   - [ ] Multiple Zed windows (only focused tracked)
   - [ ] Empty selection (handles gracefully)
   - [ ] No file open (returns appropriate message)

## Future Enhancements (Post-MVP)

1. **Real-time state sync**: File-based IPC for cursor position updates
2. **Bidirectional control**: Tools to navigate Zed from Claude Code
3. **Workspace awareness**: Expose project structure, git status
4. **Language-aware context**: Parse code and expose symbols
