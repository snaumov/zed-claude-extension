# Zed Editor + Claude Code Integration Plan

## Overview
Create a Zed editor extension that provides seamless `/ide` command integration with Claude Code CLI, allowing Claude to see your current file and selection context automatically.

## User Requirements
- **Use case**: Auto-share context with Claude Code (seamless `/ide` command experience)
- **Approach**: WebSocket-based integration (like VSCode extension)
- **User skill level**: Comfortable with Rust

## Architecture Overview

### WebSocket-Based Integration (No Manual MCP Configuration!)

Unlike the original MCP server approach, this uses **WebSocket discovery via lock files** - the same pattern as VSCode's Claude Code integration. This gives users the seamless `/ide` command experience.

```
Zed Extension (WASM)
  ↓ tracks selections, writes to context file
  ↓ spawns on startup
Native Server Binary (Rust)
  ├─ Watches context file (~/.zed/claude-context.json)
  ├─ WebSocket Server (localhost)
  │   └─ Creates ~/.claude/ide/[port].lock
  └─ Sends selection_changed notifications over WebSocket
       ↓ discovered via /ide command
Claude Code CLI
```

### User Experience

1. ✅ Open Zed → extension auto-starts server
2. ✅ Run `claude-code` in terminal
3. ✅ Type `/ide` → auto-discovers Zed connection
4. ✅ Select "zed-claude" from list
5. ✅ Connected! No manual configuration needed

### Project Structure

```
zed-claude-extension/
├── extension/                    # Zed extension (compiles to WASM)
│   ├── Cargo.toml
│   ├── extension.toml           # Extension manifest
│   └── src/
│       └── lib.rs               # Context tracking + server spawning
│
├── server/                       # WebSocket server (native binary)
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs              # Entry point + lock file
│       ├── websocket.rs         # WebSocket server
│       └── context.rs           # Context file watching
│
└── README.md
```

## Implementation Plan

### Phase 1: Native Server (WebSocket + Lock File)

**File**: `server/src/main.rs` (~50 lines)

1. Create Rust project with dependencies:
   - `tokio` - Async runtime
   - `tokio-tungstenite` - WebSocket server
   - `serde` / `serde_json` - JSON serialization
   - `uuid` - Auth token generation
   - `notify` - File watching (for context updates)

2. On startup:
   - Choose random port (10000-65535)
   - Create lock file at `~/.claude/ide/[port].lock`:
     ```json
     {
       "pid": 12345,
       "workspaceFolders": ["/path/to/workspace"],
       "ideName": "Zed Editor",
       "transport": "ws",
       "authToken": "uuid-v4-token"
     }
     ```
   - Start WebSocket server on `127.0.0.1:[port]`
   - Watch `~/.zed/claude-context.json` for changes

**File**: `server/src/websocket.rs` (~100 lines)

3. Implement WebSocket server:
   - Accept connections with MCP protocol handshake:
     ```
     Sec-WebSocket-Protocol: mcp
     ```
   - Validate auth token from lock file
   - Keep connection alive (persistent WebSocket)

4. Send selection notifications when context file changes:
   ```json
   {
     "jsonrpc": "2.0",
     "method": "selection_changed",
     "params": {
       "text": "selected text",
       "filePath": "/path/to/file.rs",
       "fileUrl": "file:///path/to/file.rs",
       "selection": {
         "start": {"line": 10, "character": 5},
         "end": {"line": 10, "character": 20},
         "isEmpty": false
       }
     }
   }
   ```

**File**: `server/src/context.rs` (~50 lines)

5. Watch context file for changes:
   - Use `notify` crate to watch `~/.zed/claude-context.json`
   - Read context and send WebSocket notification
   - Handle file creation/modification/deletion

### Phase 2: Zed Extension (Context Tracking)

**File**: `extension/extension.toml` (~30 lines)

1. Configure extension manifest:
   ```toml
   id = "zed-claude"
   name = "Claude Code Integration"
   version = "0.1.0"
   schema_version = 1
   authors = ["Your Name"]
   description = "Seamless Claude Code CLI integration for Zed"

   # No language server or context server declarations needed!
   # We spawn the binary directly as a background process
   ```

**File**: `extension/src/lib.rs` (~150 lines)

2. Implement Zed extension:
   - On initialization: spawn server binary as background process
   - Track editor selections using Zed's slash command or selection hooks
   - Write context to `~/.zed/claude-context.json`:
     ```json
     {
       "file": "/path/to/file.rs",
       "selection": {
         "text": "selected text",
         "start": {"line": 10, "character": 5},
         "end": {"line": 10, "character": 20}
       },
       "worktree": "/path/to/project"
     }
     ```

3. Handle binary distribution:
   - Download platform-specific binary from GitHub releases
   - Cache in `~/.zed/extensions/work/zed-claude/`
   - Support macOS (Intel/ARM), Linux (x86_64)
   - Platform-specific binary names:
     - `zed-claude-server-macos-aarch64`
     - `zed-claude-server-macos-x86_64`
     - `zed-claude-server-linux-x86_64`

4. **Key Implementation Detail**: How to track selections in Zed?

   **Option A: Slash Command (Simplest for MVP)**
   ```rust
   // Register /claude-sync command
   impl Extension for ZedClaudeExtension {
       fn run_slash_command(&mut self, command: SlashCommand, ...) -> Result<...> {
           // User runs /claude-sync
           // Get current selection from editor
           // Write to context file
           // Return success message
       }
   }
   ```

   **Option B: Auto-tracking (Future Enhancement)**
   - Use Zed's language server hooks (if available)
   - Or poll for selection changes (less efficient)

### Phase 3: Build & Distribution

**File**: `.github/workflows/release.yml`

1. Set up cross-compilation workflow:
   ```yaml
   - Build for macOS (Intel + ARM)
   - Build for Linux (x86_64)
   - Attach binaries to GitHub release
   - Extension auto-downloads on first use
   ```

2. Build commands:
   ```bash
   # Server (native binaries)
   cd server
   cargo build --release --target x86_64-apple-darwin
   cargo build --release --target aarch64-apple-darwin
   cargo build --release --target x86_64-unknown-linux-gnu

   # Extension (WASM)
   cd extension
   cargo build --target wasm32-wasip1 --release
   ```

### Phase 4: Testing & Installation

1. **Development Installation**:
   ```bash
   # Install extension in Zed
   # Open Zed → Command Palette → "zed: install dev extension"
   # Select the extension/ folder

   # Extension will auto-download server binary
   # Or manually copy for development:
   cp server/target/release/zed-claude-server \
      ~/.zed/extensions/work/zed-claude/zed-claude-server-$(platform)
   ```

2. **End-to-end test**:
   ```bash
   # 1. Open a file in Zed
   # 2. Select some text
   # 3. Run /claude-sync command (or wait for auto-sync)
   # 4. Start Claude Code CLI
   $ claude-code
   > /ide
   # 5. Select "Zed Editor"
   # 6. Verify connection:
   > What file am I looking at?
   # Claude should see your current file and selection!
   ```

## State Synchronization Strategy

### File-Based IPC (Simple & Reliable)

**Why file-based?**
- ✅ No need for complex LSP protocol (800+ lines → 150 lines)
- ✅ WASM extensions can write files easily
- ✅ Native server can watch files easily
- ✅ Simple to debug (just `cat ~/.zed/claude-context.json`)
- ✅ Atomic updates (no race conditions)

**Update flow:**
```
1. User selects text in Zed
2. Extension writes ~/.zed/claude-context.json
3. Server's file watcher triggers
4. Server reads new context
5. Server sends WebSocket notification to Claude Code
```

**Latency**: ~10-50ms (file write + notify + WebSocket send) - imperceptible to user

## Lock File Format

The lock file is what makes `/ide` command work. It must be at:
```
~/.claude/ide/[port].lock
```

With format:
```json
{
  "pid": 12345,
  "workspaceFolders": ["/path/to/workspace"],
  "ideName": "Zed Editor",
  "transport": "ws",
  "authToken": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Discovery flow:**
1. User runs `/ide` in Claude Code CLI
2. Claude scans `~/.claude/ide/` for `*.lock` files
3. Shows menu: "Select IDE: ○ Zed Editor (59792)"
4. Reads lock file to get port + auth token
5. Connects to `ws://127.0.0.1:59792`
6. Sends auth header: `X-Claude-Code-Ide-Authorization: [token]`

## WebSocket Protocol

### Handshake (Required for MCP)

**Client request:**
```
GET / HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Protocol: mcp
X-Claude-Code-Ide-Authorization: [auth-token]
```

**Server response:**
```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Protocol: mcp
```

**Critical:** Must include `Sec-WebSocket-Protocol: mcp` in response!

### Messages (JSON-RPC 2.0)

**IDE → Claude (Notification):**
```json
{
  "jsonrpc": "2.0",
  "method": "selection_changed",
  "params": {
    "text": "fn main() {}",
    "filePath": "/path/to/file.rs",
    "fileUrl": "file:///path/to/file.rs",
    "selection": {
      "start": {"line": 0, "character": 0},
      "end": {"line": 0, "character": 13},
      "isEmpty": false
    }
  }
}
```

Note: No `"id"` field - this is a notification, not a request!

## Code Complexity Comparison

| Approach | Total Lines | Real-time Updates | User Experience |
|----------|-------------|-------------------|-----------------|
| **Full LSP** (claude-code-zed) | ~800 | ✅ Yes | ⭐⭐⭐⭐⭐ `/ide` |
| **File-based IPC** (this plan) | ~200 | ✅ Yes | ⭐⭐⭐⭐⭐ `/ide` |
| **MCP server config** (original plan) | ~150 | ⚠️ Restart | ⭐⭐ Manual config |

## Key Technical Challenges & Solutions

### Challenge 1: Accessing Editor State
- **Problem**: Zed WASM extensions have limited API access
- **Solution**: ✅ Use file-based IPC - extension writes, server reads

### Challenge 2: Real-time Updates
- **Problem**: Need to notify Claude when selection changes
- **Solution**: ✅ File watching with `notify` crate (~10ms latency)

### Challenge 3: Lock File Discovery
- **Problem**: Claude Code needs to find our server
- **Solution**: ✅ Create `~/.claude/ide/[port].lock` (standard protocol)

### Challenge 4: Binary Distribution
- **Problem**: Need native binary for WebSocket + file watching
- **Solution**: ✅ GitHub Actions cross-compilation + auto-download

### Challenge 5: Selection Tracking in Zed
- **Problem**: How to get selection changes from Zed WASM?
- **Solutions**:
  - **MVP**: Slash command (`/claude-sync`) - user manually triggers
  - **Future**: Auto-tracking via language server hooks (if Zed API supports)

## Privacy & Security

**What data is shared:**
- File paths (may contain sensitive directory names)
- Cursor position and selected text
- Project root path

**Mitigations:**
- ✅ Opt-in (user must install extension)
- ✅ Local-only (WebSocket on 127.0.0.1)
- ✅ Auth token validation
- ✅ No persistence or logging
- ✅ Context file only readable by user (~/.zed/ permissions)

## Verification Checklist

After implementation, test:

### Basic Functionality
- [ ] Extension installs in Zed
- [ ] Server binary downloads correctly
- [ ] Lock file created at `~/.claude/ide/[port].lock`
- [ ] WebSocket server accepts connections
- [ ] `/ide` command shows "Zed Editor" option

### Context Accuracy
- [ ] Correct file path displayed
- [ ] Selection text captured accurately
- [ ] Line/column numbers correct
- [ ] Multi-line selections work
- [ ] Empty selections handled gracefully

### Integration Testing
- [ ] Connect via `/ide` command
- [ ] Ask Claude "what file am I looking at?"
- [ ] Change selection, verify Claude sees update
- [ ] Switch files, verify context updates
- [ ] Close Zed, verify lock file removed

### Edge Cases
- [ ] Multiple Zed windows (only one server runs)
- [ ] No file open (returns appropriate message)
- [ ] Server crash recovery (auto-restart?)
- [ ] Port conflict handling (choose new port)

## Development Workflow

### Quick Start (Development Mode)

```bash
# 1. Build server
cd server
cargo build --release

# 2. Manually copy binary
cp target/release/zed-claude-server \
   ~/.zed/extensions/work/zed-claude/zed-claude-server-$(uname -m)

# 3. Install extension in Zed
# Open Zed → Cmd+Shift+P → "zed: install dev extension" → select extension/

# 4. Test
zed --foreground .  # See debug logs
```

### Debugging

```bash
# View server logs
tail -f ~/.zed/extensions/work/zed-claude/server.log

# Check lock file
cat ~/.claude/ide/*.lock | jq

# Check context file
cat ~/.zed/claude-context.json | jq

# Test WebSocket connection
wscat -c ws://127.0.0.1:59792 \
  -H "X-Claude-Code-Ide-Authorization: [token-from-lock-file]" \
  -s mcp
```

## Future Enhancements (Post-MVP)

### Phase 2: Enhanced Context
- [ ] Workspace structure awareness
- [ ] Git status integration
- [ ] Multiple file support (workspace-wide search results)
- [ ] Language-aware symbol extraction

### Phase 3: Bidirectional Control
- [ ] Claude can navigate to specific files/lines in Zed
- [ ] Apply diffs from Claude directly in Zed
- [ ] Show inline suggestions

### Phase 4: Polish
- [ ] Auto-sync without manual command
- [ ] Configurable sync behavior (manual vs auto)
- [ ] Status indicator in Zed
- [ ] Connection health monitoring

## Reference Implementation

This plan is inspired by [`claude-code-zed`](https://github.com/jiahaoxiang2000/claude-code-zed) but simplified:
- ❌ Removed: Full LSP protocol implementation (~500 lines)
- ✅ Kept: WebSocket server + lock file (~100 lines)
- ✅ Simplified: File-based IPC instead of LSP stdio (~50 lines)
- **Result**: 5x less code, same user experience

## Critical Files Summary

1. **server/src/main.rs** (~50 lines)
   - Lock file creation
   - Server lifecycle

2. **server/src/websocket.rs** (~100 lines)
   - WebSocket server
   - MCP protocol handshake
   - Notification sending

3. **server/src/context.rs** (~50 lines)
   - File watching
   - Context parsing

4. **extension/src/lib.rs** (~150 lines)
   - Binary download/spawning
   - Selection tracking
   - Context file writing

**Total: ~350 lines vs 800+ in full LSP implementation**
