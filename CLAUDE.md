# CLAUDE.md - AI Assistant Guide

## Project Overview

**Device Activity Tracker** is a proof-of-concept security research tool demonstrating privacy vulnerabilities in messaging applications (WhatsApp & Signal) through Round-Trip Time (RTT) based activity analysis.

**Purpose**: Educational and security research demonstration showing how messaging apps can leak user activity information through network timing analysis.

**Based on**: Research paper "Careless Whisper: Exploiting Silent Delivery Receipts to Monitor Users on Mobile Instant Messengers" by Gegenhuber et al., University of Vienna & SBA Research.

**CRITICAL**: This is a security research tool for EDUCATIONAL PURPOSES ONLY. Never suggest improvements that would make tracking more invasive or harder to detect. The goal is to demonstrate vulnerabilities, not to create surveillance tools.

---

## Architecture Overview

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Client (React SPA)                       │
│  Port 3000 - Visualization, QR scanning, tracking controls  │
└────────────────────────┬────────────────────────────────────┘
                         │ Socket.IO + REST
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Backend Server (Express + Socket.IO)           │
│  Port 3001 - WebSocket server, API endpoints, coordination  │
└─────────────┬──────────────────────────┬────────────────────┘
              │                          │
              ▼                          ▼
┌──────────────────────────┐  ┌────────────────────────────┐
│   WhatsApp (Baileys)     │  │  Signal (signal-cli API)   │
│  RTT tracking via probe  │  │  RTT tracking via probe    │
│  messages (delete/react) │  │  messages (reaction)       │
└──────────────────────────┘  └────────────────────────────┘
```

### Technology Stack

**Backend**:
- Node.js 20+ with ES Modules (`"type": "module"`)
- TypeScript 5.7+ (strict mode enabled)
- Express 5.0.1 (HTTP server)
- Socket.IO 4.8.1 (real-time bidirectional communication)
- @whiskeysockets/baileys 7.0 (WhatsApp Web API)
- ws 8.18 (WebSocket for Signal)
- Pino (logging)

**Frontend**:
- React 19.2 with TypeScript
- Socket.IO client
- Recharts (data visualization)
- Tailwind CSS 3.4 (styling)
- Lucide React (icons)
- qrcode.react (QR code rendering)

**Build Tools**:
- TypeScript compiler (tsc)
- tsx (TypeScript execution)
- React Scripts 5.0

---

## Directory Structure

```
device-activity-tracker/
├── src/                           # Backend source code
│   ├── index.ts                   # CLI interface (WhatsApp only)
│   ├── server.ts                  # Web server (Express + Socket.IO)
│   ├── tracker.ts                 # WhatsApp RTT tracking logic
│   ├── signal-tracker.ts          # Signal RTT tracking logic
│   └── scripts/
│       └── init-signal.ts         # Signal API initialization
│
├── client/                        # React frontend
│   ├── src/
│   │   ├── index.tsx              # React entry point
│   │   ├── App.tsx                # Main app component
│   │   └── components/
│   │       ├── Login.tsx          # QR code scanning & connection
│   │       ├── Dashboard.tsx      # Main tracking interface
│   │       └── ContactCard.tsx    # Individual contact tracking card
│   ├── public/                    # Static assets
│   └── package.json               # Frontend dependencies
│
├── dist/                          # Compiled JavaScript (gitignored)
├── auth_info_baileys/             # WhatsApp session data (gitignored, NEVER commit!)
├── package.json                   # Root package configuration
├── tsconfig.json                  # TypeScript configuration
├── README.md                      # User-facing documentation
├── CONTRIBUTING.md                # Contribution guidelines
└── CLAUDE.md                      # This file
```

---

## Key Files Deep Dive

### Backend Core Files

#### `src/tracker.ts` - WhatsApp RTT Tracker (622 lines)
**Purpose**: Core WhatsApp tracking implementation using Baileys library.

**Key Classes**:
- `WhatsAppTracker`: Main tracker class with RTT analysis
  - Constructor: `(sock: WASocket, targetJid: string, debugMode: boolean)`
  - Methods: `startTracking()`, `stopTracking()`, `setProbeMethod()`, `getProfilePicture()`

**Probe Methods**:
- `delete` (default): Sends delete request for non-existent message (silent/covert)
- `reaction`: Sends reaction emoji to non-existent message (original method)

**State Detection Algorithm**:
1. Send probe message every ~2000ms (randomized)
2. Measure time until CLIENT ACK (Status 3) received
3. Maintain rolling history of last 2000 RTT measurements
4. Calculate median RTT as baseline
5. Threshold = 90% of median RTT
6. RTT < threshold → "Online" (active device usage)
7. RTT ≥ threshold → "Standby" (device idle/locked)
8. No response within 10s → "OFFLINE"

**Important Patterns**:
- Multi-device support: Tracks multiple JIDs (including LID devices)
- Dynamic threshold calibration based on network conditions
- Timeout handling with 10-second grace period
- Event-driven architecture using Baileys event emitters

**Critical Lines**:
- Line 106: `private probeMethod: ProbeMethod = 'delete'` - Default probe method
- Line 217-266: `sendDeleteProbe()` - Silent delete probe implementation
- Line 532: `threshold = median * 0.9` - State detection threshold

#### `src/signal-tracker.ts` - Signal RTT Tracker (554 lines)
**Purpose**: Signal tracking via signal-cli-rest-api WebSocket.

**Key Differences from WhatsApp**:
- Uses WebSocket for receiving delivery receipts (JSON-RPC format)
- Serialized probe approach: Only ONE probe in flight at a time
- Correlation by order, not timestamp (no message IDs in Signal API)
- 15-second timeout (vs 10s for WhatsApp)
- Only supports reaction probe method

**Important Functions**:
- `getSignalAccounts()`: Check available linked Signal accounts
- `checkSignalNumber()`: Verify if number is registered on Signal
- `connectWebSocket()`: Establish WebSocket connection for receipts

**Configuration**:
- Default API URL: `http://localhost:8080` (signal-cli-rest-api)
- WebSocket endpoint: `/v1/receive/{senderNumber}`

#### `src/server.ts` - Web Server (430 lines)
**Purpose**: Express + Socket.IO server coordinating frontend and trackers.

**Key Responsibilities**:
1. WhatsApp connection management (QR code generation, reconnection)
2. Signal API connection monitoring (5-second polling interval)
3. Multi-platform tracker coordination
4. Real-time updates via Socket.IO

**Socket.IO Events**:

*Emitted by Server*:
- `qr`: WhatsApp QR code for scanning
- `connection-open`: WhatsApp connected successfully
- `signal-qr-image`: Signal QR code URL
- `signal-connection-open`: Signal linked successfully
- `signal-api-status`: Signal API availability
- `tracker-update`: Real-time RTT data
- `contact-added`: Contact tracking started
- `contact-removed`: Contact tracking stopped
- `profile-pic`: Profile picture URL
- `contact-name`: Contact display name
- `error`: Error messages

*Received from Client*:
- `add-contact`: Start tracking a contact (platform-specific)
- `remove-contact`: Stop tracking a contact
- `set-probe-method`: Change probe method (WhatsApp only)
- `get-tracked-contacts`: Request list of tracked contacts

**State Management**:
- `trackers: Map<string, TrackerEntry>`: Active tracker instances
- `globalProbeMethod: ProbeMethod`: Default probe method
- `isWhatsAppConnected`, `isSignalConnected`: Connection states

#### `src/index.ts` - CLI Interface (182 lines)
**Purpose**: Command-line interface for WhatsApp tracking (legacy/simple mode).

**Features**:
- QR code terminal rendering
- Debug mode: `--debug` or `-d` flag
- Output suppression (prevents Baileys spam)
- Interactive phone number input
- Auto-reconnection

**Usage**: `npm start` or `npx tsx src/index.ts [--debug]`

### Frontend Core Files

#### `client/src/App.tsx`
**Purpose**: Root component managing connection state and routing.

**States**:
- Login view: QR scanning, connection establishment
- Dashboard view: Tracking interface, contact management

#### `client/src/components/Login.tsx`
**Purpose**: Connection interface for WhatsApp and Signal.

**Features**:
- Dual QR code display (WhatsApp + Signal)
- Connection status indicators
- Platform selection

#### `client/src/components/Dashboard.tsx`
**Purpose**: Main tracking interface with real-time visualization.

**Features**:
- Add/remove contacts (with platform selection)
- Probe method selector (WhatsApp only)
- RTT charts (Recharts line charts)
- Device state cards
- Real-time updates via Socket.IO

#### `client/src/components/ContactCard.tsx`
**Purpose**: Individual contact tracking visualization.

**Displays**:
- Profile picture (WhatsApp only)
- Device state (Online/Standby/Offline/Calibrating)
- Current RTT and moving average
- Platform indicator
- Remove button

---

## Development Workflows

### Setup and Installation

```bash
# Clone and install
git clone <repository-url>
cd device-activity-tracker
npm install                    # Installs root + client dependencies
```

### Running the Application

**Web Interface (Recommended)**:
```bash
# Terminal 1: Backend server
npm run start:server           # Starts Signal API + backend

# Terminal 2: Frontend (separate terminal)
npm run start:client           # React dev server on port 3000
```

Access at: `http://localhost:3000`

**CLI Interface (WhatsApp only)**:
```bash
npm start                      # Interactive CLI
npm start -- --debug           # CLI with debug logging
```

### Development Scripts

```bash
npm run build                  # Compile TypeScript to dist/
npm run start                  # Run CLI interface
npm run start:server           # Run web server + Signal API init
npm run start:client           # Run React frontend
npm run dev                    # Alias for start:server
npm run start:signal-api       # Initialize Signal API only
```

### Build Process

**Backend**:
- TypeScript compilation: `tsc` → `dist/`
- Target: ES2022, Module: NodeNext
- Strict mode enabled

**Frontend**:
- React Scripts handles bundling
- Tailwind CSS processing
- Output: `client/build/`

### Adding New Features

**When adding a new tracker feature**:
1. Update `DeviceMetrics` interface if new metrics needed
2. Modify probe methods in respective tracker class
3. Update `sendUpdate()` to include new data
4. Emit data via `onUpdate` callback
5. Update Socket.IO event handlers in `server.ts`
6. Update React components to display new data

**When adding a new platform**:
1. Create new tracker class (e.g., `telegram-tracker.ts`)
2. Implement `Tracker` interface pattern
3. Add platform to `Platform` type in `server.ts`
4. Update `add-contact` Socket.IO handler
5. Add UI controls in Dashboard component

---

## Coding Conventions

### TypeScript Patterns

**Strict Mode**: All files use strict TypeScript settings:
```json
{
  "strict": true,
  "forceConsistentCasingInFileNames": true,
  "skipLibCheck": true
}
```

**Module System**: ES Modules only
- Use `.js` extensions in imports (TypeScript quirk for NodeNext)
- Example: `import { WhatsAppTracker } from './tracker.js'`

**Type Definitions**:
- Interfaces for data structures: `DeviceMetrics`, `TrackerEntry`
- Type unions for enums: `type ProbeMethod = 'delete' | 'reaction'`
- Type literals for platforms: `type Platform = 'whatsapp' | 'signal'`

### Naming Conventions

**Classes**: PascalCase
- `WhatsAppTracker`, `SignalTracker`, `TrackerLogger`

**Functions/Methods**: camelCase
- `startTracking()`, `sendProbe()`, `determineDeviceState()`

**Private Members**: camelCase with `private` modifier
- `private deviceMetrics: Map<...>`
- `private probeStartTimes: Map<...>`

**Constants**: UPPER_SNAKE_CASE
- `SIGNAL_API_URL`, `PORT`

**Socket.IO Events**: kebab-case
- `'connection-open'`, `'tracker-update'`, `'add-contact'`

### Code Organization Patterns

**Tracker Classes Follow Common Pattern**:
1. Properties/state
2. Constructor
3. Public methods (startTracking, stopTracking, setProbeMethod)
4. Private helper methods
5. Event handlers
6. Update/callback methods

**Logging Strategy**:
- Production: `pino({ level: 'silent' })` - Suppress Baileys spam
- Debug: `trackerLogger.debug()` - Conditional logging
- Important: `trackerLogger.info()` or `console.log()` - Always shown

**Error Handling**:
- Try-catch around network operations
- Graceful degradation (e.g., profile picture failure doesn't break tracking)
- Error emission via Socket.IO for client notification

### React Component Patterns

**State Management**:
- `useState` for local state
- Socket.IO listeners in `useEffect` hooks
- Cleanup: return function to remove listeners

**Styling**:
- Tailwind utility classes
- `clsx` or `tailwind-merge` for conditional classes
- Inline styles avoided

**Props**:
- TypeScript interfaces for component props
- Destructure in function signature

---

## Important Context for AI Assistants

### Security and Ethics

**CRITICAL REMINDERS**:
1. This is a PROOF-OF-CONCEPT for demonstrating vulnerabilities
2. NEVER suggest features that make tracking harder to detect
3. NEVER suggest features that increase tracking invasiveness
4. Authentication data in `auth_info_baileys/` MUST NEVER be committed
5. All improvements should focus on:
   - Educational value
   - Research clarity
   - User awareness of privacy risks
   - Defensive security insights

**Ethical Guardrails**:
- Include prominent disclaimers in user-facing features
- Emphasize "educational and research purposes only"
- Suggest privacy protection measures (e.g., "Block unknown messages" in WhatsApp)
- Never remove or weaken existing warnings

### Known Issues and Gotchas

**WhatsApp (Baileys)**:
- Session spam: Baileys logs verbose session data → suppressed in CLI mode
- Multi-device: Users may have multiple device JIDs (phone + linked devices)
- Rate limiting: Unknown threshold for probe messages
- QR code persistence: Must be stored for new client connections

**Signal (signal-cli-rest-api)**:
- Requires external Docker container running
- No message IDs: Must use serialized probe approach (one at a time)
- Device linking: QR code is PNG image, not text
- Registration check: Numbers with privacy settings may appear unregistered
- API availability: Must poll to detect API status

**Cross-Platform**:
- Different timeout values: WhatsApp 10s, Signal 15s
- Different probe methods: WhatsApp supports delete + reaction, Signal only reaction
- Different state formats: WhatsApp uses JID (`1234@s.whatsapp.net`), Signal uses prefixed ID (`signal:+1234`)

### Common Development Tasks

**Debugging RTT Issues**:
1. Enable debug mode: `--debug` flag or `debugMode: true`
2. Check `[TRACKING]` logs for message updates
3. Verify CLIENT ACK (Status 3) is received
4. Check `probeStartTimes` Map for orphaned entries
5. Review timeout handling logic

**Changing Probe Algorithms**:
- Modify in tracker class: `sendProbe()` method
- Update `ProbeMethod` type if adding new method
- Test timeout handling (simulate no response)
- Update frontend controls if user-selectable

**Adding Metrics**:
1. Add field to `DeviceMetrics` interface
2. Calculate in `determineDeviceState()`
3. Include in `sendUpdate()` data object
4. Emit via Socket.IO
5. Display in ContactCard component

**Fixing Connection Issues**:
- Delete `auth_info_baileys/` folder to reset WhatsApp auth
- Check Signal API is running: `curl http://localhost:8080/v1/about`
- Verify network connectivity and firewall rules
- Check Baileys version compatibility

### File Modification Guidelines

**NEVER Modify**:
- `.gitignore` entries for auth data
- Ethical disclaimers in README
- Research paper citations

**Modify with Caution**:
- RTT threshold calculation (line 532 in tracker.ts)
- Timeout values (10000ms, 15000ms)
- Probe frequency (2000ms delay)
- Median calculation algorithm

**Safe to Modify**:
- UI components and styling
- Log formatting
- Error messages
- Chart visualization
- Debug output

---

## Testing and Debugging

### Manual Testing Checklist

**WhatsApp Flow**:
1. ✓ QR code displays in web interface
2. ✓ Scan QR with WhatsApp → Connection opens
3. ✓ Add contact by phone number → Verification succeeds
4. ✓ Tracker starts → RTT measurements appear
5. ✓ State transitions: Calibrating → Online/Standby
6. ✓ Profile picture loads
7. ✓ Remove contact → Tracking stops
8. ✓ Change probe method → New method applied
9. ✓ Reconnection after disconnect

**Signal Flow**:
1. ✓ Signal API status detected
2. ✓ QR code image displays
3. ✓ Scan QR with Signal → Account linked
4. ✓ Add Signal contact → Registration check succeeds
5. ✓ WebSocket connection established
6. ✓ Delivery receipts received
7. ✓ RTT measurements calculated
8. ✓ State detection works

**Edge Cases**:
- Invalid phone number format
- Number not on WhatsApp/Signal
- Duplicate contact addition
- Network interruption
- API unavailability
- Multiple devices (WhatsApp)

### Debug Logging Locations

**Backend**:
- `[TRACKING]` - Message updates and RTT calculations
- `[PROBE-DELETE]` / `[PROBE-REACTION]` - Probe sending
- `[MULTI-DEVICE]` - Device JID tracking
- `[PRESENCE]` - Presence updates
- `[SIGNAL]` - Signal-specific operations

**Frontend**:
- Browser console: Socket.IO events
- Network tab: API requests, WebSocket frames
- React DevTools: Component state

### Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| "Number not on WhatsApp" | Invalid number or not registered | Verify number format with country code |
| "Already tracking this contact" | Duplicate add-contact | Remove first, then re-add |
| "Signal is not connected" | Signal API unavailable | Start Signal API: `npm run start:signal-api` |
| "Number is not registered on Signal" | Not on Signal or privacy settings | Check Signal registration, privacy settings |
| "Failed to get message ID from send result" | Baileys API issue | Check Baileys version, network connectivity |
| "No CLIENT ACK for X after 10000ms" | Device offline or probe blocked | Normal if device is truly offline |

---

## Configuration and Environment

### Environment Variables

**Backend** (optional):
```bash
SIGNAL_API_URL=http://localhost:8080  # Signal API endpoint
```

### Port Configuration

| Service | Port | Configurable? |
|---------|------|---------------|
| Backend (Express + Socket.IO) | 3001 | Yes (edit server.ts:426) |
| Frontend (React dev server) | 3000 | Yes (React Scripts default) |
| Signal API | 8080 | Yes (via SIGNAL_API_URL env var) |

### Authentication and Session Data

**WhatsApp Session**:
- Location: `auth_info_baileys/` directory
- Format: Baileys multi-file auth state (JSON files)
- Persistence: Across restarts (unless deleted)
- Reset: Delete directory to force re-authentication

**Signal Session**:
- Managed by signal-cli-rest-api
- Not stored in this repository
- Persists in signal-cli Docker container volume

---

## Dependencies and Version Constraints

### Critical Dependencies

**Backend**:
- `@whiskeysockets/baileys: ^7.0.0-rc.9` - WhatsApp Web API
  - Breaking changes likely in major versions
  - Watch for protocol updates
- `socket.io: ^4.8.1` - Must match client version
- `express: ^5.0.1` - Latest major version
- `ws: ^8.18.3` - WebSocket for Signal

**Frontend**:
- `react: ^19.2.1` - Latest stable
- `socket.io-client: ^4.8.1` - Must match server
- `recharts: ^3.5.1` - Chart library
- `tailwindcss: ^3.4.17` - Styling

### Version Compatibility Notes

- Node.js 20+ required (ES2022 features)
- TypeScript 5.0+ for `NodeNext` module resolution
- React 18+ for concurrent features
- All versions specified in package.json should be maintained unless testing compatibility

---

## Architecture Decisions and Rationale

### Why Baileys for WhatsApp?
- Open-source, well-maintained WhatsApp Web API
- No Puppeteer/browser overhead
- Multi-device support
- Active community

### Why Signal CLI REST API?
- Only available Signal API for external clients
- Docker-based, easy deployment
- JSON-RPC WebSocket for real-time receipts
- Supports device linking

### Why Socket.IO?
- Bidirectional communication (client ↔ server)
- Automatic reconnection
- Event-based architecture
- Fallback to HTTP long-polling

### Why Separate Client/Server?
- Security: Backend handles authentication
- Scalability: Multiple clients can connect
- Development: Independent frontend/backend development
- Deployment: Can deploy to separate servers

### Why TypeScript?
- Type safety for complex data structures
- Better IDE support
- Catches errors at compile time
- Self-documenting code

---

## Future Considerations (Documented Limitations)

### Known Limitations

1. **Probe Detection**: Advanced users can detect probe messages in message history
2. **Rate Limiting**: Unknown thresholds for message frequency
3. **Multi-Device Complexity**: WhatsApp multi-device support adds JID complexity
4. **Signal Privacy**: Users with strict privacy settings may be untrackable
5. **Network Variability**: Cellular vs WiFi creates different RTT baselines
6. **Time Zones**: All timestamps in local time (no UTC normalization)

### Potential Research Extensions

**DO NOT implement without careful ethical review**:
- Pattern analysis (sleep schedules, activity patterns)
- Location inference (RTT variance, network type)
- Cross-platform correlation
- Long-term tracking databases
- Automated alerting

**Safe Research Directions**:
- Defense mechanisms analysis
- Detection rate measurements
- Privacy setting effectiveness
- Network condition impact studies

---

## Quick Reference

### File Modification Frequency

| File | Modify Frequency | Reason |
|------|------------------|--------|
| `src/tracker.ts` | Medium | Core tracking logic, new features |
| `src/signal-tracker.ts` | Medium | Signal tracking improvements |
| `src/server.ts` | High | New endpoints, event handlers |
| `src/index.ts` | Low | CLI mostly stable |
| `client/src/components/Dashboard.tsx` | High | UI features, visualizations |
| `client/src/components/ContactCard.tsx` | Medium | Display improvements |
| `client/src/components/Login.tsx` | Low | Connection flow stable |
| `README.md` | Medium | User documentation updates |
| `package.json` | Low | Dependency updates |

### Common Code Snippets

**Adding a new Socket.IO event**:
```typescript
// server.ts
socket.on('new-event', (data) => {
  console.log('New event received:', data);
  io.emit('response-event', { result: 'success' });
});

// Dashboard.tsx (client)
useEffect(() => {
  socket.on('response-event', (data) => {
    console.log('Response:', data);
  });
  return () => {
    socket.off('response-event');
  };
}, []);
```

**Adding a new metric to tracking**:
```typescript
// tracker.ts - DeviceMetrics interface
interface DeviceMetrics {
  // ... existing fields
  newMetric: number;  // Add here
}

// tracker.ts - determineDeviceState()
private determineDeviceState(jid: string) {
  const metrics = this.deviceMetrics.get(jid)!;
  metrics.newMetric = calculateNewMetric();  // Calculate
  // ...
}

// tracker.ts - sendUpdate()
private sendUpdate() {
  const devices = Array.from(this.deviceMetrics.entries()).map(([jid, metrics]) => ({
    jid,
    state: metrics.state,
    rtt: metrics.lastRtt,
    avg: /* ... */,
    newMetric: metrics.newMetric  // Include in update
  }));
  // ...
}
```

---

## Glossary

| Term | Definition |
|------|------------|
| **RTT** | Round-Trip Time - Time from sending probe to receiving acknowledgment |
| **CLIENT ACK** | Delivery receipt from target device (WhatsApp Status 3) |
| **SERVER ACK** | Receipt from server only, not device (WhatsApp Status 2) |
| **JID** | Jabber ID - WhatsApp's user identifier format (e.g., `1234@s.whatsapp.net`) |
| **LID** | Linked Device ID - Additional device identifiers for multi-device |
| **Probe Message** | Non-intrusive message sent to measure RTT |
| **Threshold** | 90% of median RTT - Boundary between Online/Standby states |
| **Median RTT** | Middle value of RTT history (robust to outliers) |
| **Moving Average** | Average of last 3 RTT measurements |
| **Baileys** | WhatsApp Web API library (@whiskeysockets/baileys) |
| **signal-cli** | Command-line Signal client (used via REST API) |
| **Socket.IO** | Real-time bidirectional event-based communication library |

---

## Version History

- **v1.0.0**: Initial implementation with WhatsApp support
- **Current**: Multi-platform support (WhatsApp + Signal), web interface, dual probe methods

**Last Updated**: 2025-12-28

---

## Contact and Resources

- **GitHub Issues**: https://github.com/gommzystudio/device-activity-tracker/issues
- **Research Paper**: "Careless Whisper: Exploiting Silent Delivery Receipts to Monitor Users on Mobile Instant Messengers"
- **Baileys Documentation**: https://github.com/WhiskeySockets/Baileys
- **signal-cli-rest-api**: https://github.com/bbernhard/signal-cli-rest-api

---

**For AI Assistants**: When working with this codebase, always prioritize:
1. ✅ Educational value and transparency
2. ✅ Security research integrity
3. ✅ User privacy awareness
4. ✅ Code maintainability
5. ✅ Ethical guidelines compliance

**Never**:
1. ❌ Make tracking harder to detect
2. ❌ Increase invasiveness
3. ❌ Remove warnings or disclaimers
4. ❌ Suggest unethical use cases
5. ❌ Commit authentication data
