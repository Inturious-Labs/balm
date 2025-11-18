# Balm Canister Interaction Diagram

## Canister Overview

```
┌────────────────────────────────────────────────────────────────┐
│                          User Layer                            │
└────────────────────────────────────────────────────────────────┘
                              │
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                     Frontend Canister                          │
│                       (Asset Canister)                         │
│  - Player UI                                                   │
│  - Discovery Interface                                         │
│  - Theater Management                                          │
└────────────────────────────────────────────────────────────────┘
                              │
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                     Backend Canister                           │
│                        (Orchestrator)                          │
│                                                                │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │ User Management  │  │ Theater Registry │                  │
│  │ - id.ai auth     │  │ - All Theaters   │                  │
│  │ - Profiles       │  │ - Curator mapping│                  │
│  └──────────────────┘  └──────────────────┘                  │
│                                                                │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │ Social Graph     │  │ Cycle Accounting │                  │
│  │ - Likes/Follows  │  │ - Balances       │                  │
│  │ - Bookmarks      │  │ - Billing        │                  │
│  └──────────────────┘  └──────────────────┘                  │
│                                                                │
│  ┌──────────────────┐                                         │
│  │ Discovery Engine │                                         │
│  │ - Search         │                                         │
│  │ - Trending       │                                         │
│  └──────────────────┘                                         │
└────────────────────────────────────────────────────────────────┘
                              │
                              ↓
        ┌─────────────────────┴─────────────────────┐
        │                     │                     │
        ↓                     ↓                     ↓
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Theater 1   │      │  Theater 2   │ ...  │  Theater N   │
│  (Bob's)     │      │  (Alice's)   │      │  (Carol's)   │
│              │      │              │      │              │
│ - Tracks     │      │ - Tracks     │      │ - Tracks     │
│ - Audio Data │      │ - Audio Data │      │ - Audio Data │
│ - RSS Feed   │      │ - RSS Feed   │      │ - RSS Feed   │
│ - SEO Pages  │      │ - SEO Pages  │      │ - SEO Pages  │
└──────────────┘      └──────────────┘      └──────────────┘
```

## Key Interactions

### 1. User Authentication Flow

```
User → Frontend → Backend → id.ai
                     ↓
              Create/Update User
                     ↓
              Return Session
```

### 2. Theater Creation Flow

```
User → Frontend → Backend:createTheater()
                     ↓
              Spawn new Theater Canister
                     ↓
              Register in Theater Registry
                     ↓
              Deduct cycle fee from user
                     ↓
              Return Theater ID + Canister ID
```

### 3. Upload Track Flow

```
User → Frontend → Theater Canister:uploadChunk()
  (chunks)            ↓
                 Store in stable memory
                      ↓
                 Notify Backend:registerTrack()
                      ↓
                 Add to global search index
                      ↓
                 Calculate cycle cost
```

### 4. Play Track Flow

```
User → Frontend → Theater Canister:http_request()
                      ↓
                 Stream audio chunks (HTTP Range)
                      ↓
                 (Optional) Backend:incrementPlayCount()
```

### 5. Discovery Flow

```
User → Frontend → Backend:searchTracks()
                     ↓
              Query global index
                     ↓
              Return track metadata
                     ↓
    Frontend displays results
                     ↓
    User clicks → Theater Canister streams audio
```

### 6. Social Action Flow

```
User → Frontend → Backend:likeTrack(trackId)
                     ↓
              Update social graph
                     ↓
              Notify Theater:incrementLikeCount()
                     ↓
              Update user's liked tracks
```

### 7. Cycle Top-Up Flow

```
User → Frontend → Backend:topUpTheater(TheaterId, amount)
                     ↓
              Convert ICP → Cycles (via CMC)
                     ↓
              Transfer cycles to Theater Canister
                     ↓
              Theater:receiveCycles()
                     ↓
              Update cycle balance
```

### 8. RSS Feed Request

```
Podcast App → Theater Canister:http_request("/rss.xml")
                     ↓
              Generate RSS XML
                     ↓
              Include all tracks as episodes
                     ↓
              Return XML
```

### 9. Social Media Share

```
Social Platform → Theater Canister:http_request("/track/123")
                     ↓
              Generate HTML with Open Graph tags
                     ↓
              Return server-rendered page
                     ↓
     Platform shows rich preview
```

## Canister Communication Patterns

### Backend → Theater Canister

**Methods called:**
- `registerInGlobalIndex()` - Add track to search
- `getMetadata()` - Fetch Theater/track info
- `notifyCycleWarning()` - Alert low balance
- `freezeTheater()` - Disable on 0 cycles

### Theater → Backend Canister

**Methods called:**
- `reportUpload(trackId)` - New track uploaded
- `requestCycles(amount)` - Ask for top-up
- `reportPlayback(trackId)` - Increment play count

### Frontend → Backend

**Methods called:**
- `authenticate(idToken)` - id.ai login
- `createTheater(params)` - Spawn new Theater
- `searchTracks(query)` - Discovery
- `likeTrack(trackId)` - Social action
- `followCurator(curatorId)` - Social action
- `getUserProfile(userId)` - Fetch profile

### Frontend → Theater Canister

**Methods called:**
- `http_request(request)` - Stream audio / Get pages
- `uploadChunk(trackId, chunk)` - Upload audio
- `getTrackList()` - Fetch Theater tracks

## Data Flow Example: Bob Uploads a Song

```
Step 1: Bob clicks "Upload" in his Theater
  Frontend → Validates file (MP3, < 50MB)

Step 2: Frontend chunks file into 2MB pieces
  Frontend → Theater:uploadChunk(songId, 0, chunk0)
  Frontend → Theater:uploadChunk(songId, 1, chunk1)
  Frontend → Theater:uploadChunk(songId, 2, chunk2)
  ...

Step 3: Theater stores chunks in stable memory
  Theater → Stable memory write
  Theater → Calculate total size
  Theater → Calculate cycle cost

Step 4: Theater notifies Backend
  Theater → Backend:registerTrack({
    id: "song-123",
    title: "Blue Monday",
    artist: "Bob",
    TheaterId: "Theater-456",
    size: 5242880
  })

Step 5: Backend updates global index
  Backend → Add to search index
  Backend → Add to Bob's Theater track list
  Backend → Deduct cycles for storage

Step 6: Backend returns success
  Backend → Frontend: { success: true, trackId: "song-123" }

Step 7: Frontend shows confirmation
  Frontend → User: "Upload complete! View your track →"
```

## Scalability Considerations

### Horizontal Scaling: Theaters
- Each Theater = separate canister
- No single bottleneck for audio storage
- Curators pay for their own resources
- Unlimited total platform capacity

### Vertical Scaling: Backend
- Global index may need sharding at scale
- Consider splitting:
  - User Management Canister
  - Theater Registry Canister
  - Social Graph Canister
  - Discovery/Search Canister

### CDN-like Behavior
- Theaters are geographically distributed by IC
- Boundary nodes provide edge caching
- Audio streaming benefits from IC's global network

## Security Model

### Authentication
- id.ai provides cryptographic identity
- No passwords to leak
- Principal-based access control

### Authorization
- Only Theater owner can upload/delete
- Anyone can read (public by default)
- Private Theaters (future): ACL-based access

### Cycle Protection
- Users pre-pay for storage
- Auto-freeze on 0 cycles (no surprise charges)
- Rate limiting on uploads

### Content Security
- Curators liable for their content
- Report/DMCA system via Backend
- Backend can blacklist Theaters
- No platform-wide content scanning

## Cycle Economics

### Creation Costs
- Theater canister creation: ~1T cycles (one-time)
- Paid by user during Theater creation

### Storage Costs
- ~$5 per GB/year in cycles
- 5MB song ≈ 0.025 ICP/year
- Deducted from Theater balance

### Compute Costs
- Uploads: Minimal (one-time)
- Streaming: Negligible (HTTP cheap)
- RSS generation: Negligible

### Top-Up Threshold
- Warn at 30% remaining
- Critical at 10%
- Freeze at 0%
