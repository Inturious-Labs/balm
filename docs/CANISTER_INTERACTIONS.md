# Rivet Canister Interaction Diagram

## Canister Overview

```
┌────────────────────────────────────────────────────────────────┐
│                          User Layer                            │
│  - Anonymous listeners (public content only)                   │
│  - Link-holders (unlisted content via secret URL)              │
│  - Members (private content if invited)                        │
└────────────────────────────────────────────────────────────────┘
                              │
                              ↓
┌────────────────────────────────────────────────────────────────┐
│                     Frontend Canister                          │
│                       (Asset Canister)                         │
│  - Audio + Video Player UI                                     │
│  - Discovery Interface (public content)                        │
│  - Theater Management                                          │
│  - Access Control UI (login prompt for private)                │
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
│  │ - Profiles       │  │ - Visibility mode│                  │
│  │ - Invite lists   │  │ - Curator mapping│                  │
│  └──────────────────┘  └──────────────────┘                  │
│                                                                │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │ Social Graph     │  │ Cycle Accounting │                  │
│  │ - Likes/Follows  │  │ - Free tier mgmt │                  │
│  │ - Bookmarks      │  │ - Persistence    │                  │
│  └──────────────────┘  └──────────────────┘                  │
│                                                                │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │ Discovery Engine │  │ Expiration Mgmt  │                  │
│  │ - Search (public)│  │ - 7-day timer    │                  │
│  │ - Trending       │  │ - Cleanup jobs   │                  │
│  └──────────────────┘  └──────────────────┘                  │
└────────────────────────────────────────────────────────────────┘
                              │
                              ↓
        ┌─────────────────────┴─────────────────────┐
        │                     │                     │
        ↓                     ↓                     ↓
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Theater 1   │      │  Theater 2   │ ...  │  Theater N   │
│  (Public)    │      │  (Unlisted)  │      │  (Private)   │
│              │      │              │      │              │
│ - Media      │      │ - Media      │      │ - Media      │
│ - Audio/Video│      │ - Secret URL │      │ - Invite list│
│ - RSS Feed   │      │ - No index   │      │ - Auth check │
│ - SEO Pages  │      │ - 7-day exp  │      │ - 7-day exp  │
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

### 3. Upload Media Flow

```
User → Frontend → Theater Canister:uploadChunk()
  (chunks, max 500MB)  ↓
                 Validate file size (≤500MB)
                      ↓
                 Store in stable memory
                      ↓
                 Set expiresAt = now + 7 days
                      ↓
                 Notify Backend:registerMedia()
                      ↓
                 Add to global search index (if public)
                      ↓
                 Return: "Free for 7 days, then pay to keep"
```

### 4. Play Media Flow

```
User → Frontend → Theater Canister:http_request()
                      ↓
                 Check access control:
                   - Public: Allow
                   - Unlisted: Verify secret token in URL
                   - Private: Verify caller Principal
                      ↓
                 Stream audio/video chunks (HTTP Range)
                      ↓
                 (Optional) Backend:incrementPlayCount()
```

### 5. Discovery Flow

```
User → Frontend → Backend:searchMedia()
                     ↓
              Query global index (PUBLIC content only)
                     ↓
              Return media metadata
                     ↓
    Frontend displays results
                     ↓
    User clicks → Theater Canister streams audio/video
```

### 6. Social Action Flow

```
User → Frontend → Backend:likeMedia(mediaId)
                     ↓
              Update social graph
                     ↓
              Notify Theater:incrementLikeCount()
                     ↓
              Update user's liked media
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
Social Platform → Theater Canister:http_request("/media/123")
                     ↓
              Generate HTML with Open Graph tags
                     ↓
              Return server-rendered page
                     ↓
     Platform shows rich preview
```

### 10. Private Theater Access Flow

```
User → Frontend → Theater Canister:http_request("/media/123")
                     ↓
              Theater checks: visibility == #Private?
                     ↓
              Get caller Principal from request
                     ↓
              Check: Is Principal in invitedMembers[]?
                     ↓
              YES → Stream media
              NO  → Return 403 + "Request Access" page
```

### 11. Unlisted Theater Access Flow

```
User → Frontend → Theater Canister:http_request("/t/{secret}/media/123")
                     ↓
              Theater checks: visibility == #Unlisted?
                     ↓
              Extract secret token from URL
                     ↓
              Check: Does token match Theater's secretToken?
                     ↓
              YES → Stream media (no login needed)
              NO  → Return 404 (don't reveal Theater exists)
```

### 12. Invite Member Flow (Private Theaters)

```
Curator → Frontend → Theater Canister:inviteMember(principal)
                     ↓
              Verify caller is Theater owner
                     ↓
              Add Principal to invitedMembers[]
                     ↓
              (Optional) Backend:notifyUser(principal, invite)
                     ↓
              Return success
```

### 13. Media Expiration Flow

```
Daily Timer (Backend) → All Theater Canisters:cleanupExpired()
                     ↓
              Theater checks each MediaItem:
                - If expiresAt < now AND isPersisted == false
                     ↓
              Delete media from stable memory
                     ↓
              Remove from global index
                     ↓
              Return count of deleted items
```

### 14. Persist Media Flow (Pay to Keep)

```
Curator → Frontend → Backend:persistMedia(theaterId, mediaId)
                     ↓
              Calculate cycle cost based on file size
                     ↓
              Deduct cycles from Curator's balance
                     ↓
              Theater Canister:persistMedia(mediaId)
                     ↓
              Set isPersisted = true
              Set expiresAt = null (never expires)
                     ↓
              Return success
```

### 15. Expiration Warning Flow

```
Daily Timer (Backend) → Check all Theaters for expiring content
                     ↓
              For each MediaItem where:
                expiresAt - now < 24 hours AND isPersisted == false
                     ↓
              Backend:notifyCurator(curatorId, mediaId, hoursLeft)
                     ↓
              Frontend shows notification banner
```

## Canister Communication Patterns

### Backend → Theater Canister

**Methods called:**
- `registerInGlobalIndex()` - Add media to search (public only)
- `getMetadata()` - Fetch Theater/media info
- `notifyCycleWarning()` - Alert low balance
- `freezeTheater()` - Disable on 0 cycles
- `cleanupExpired()` - Delete expired unpaid content
- `persistMedia(mediaId)` - Mark media as paid/permanent

### Theater → Backend Canister

**Methods called:**
- `reportUpload(mediaId)` - New media uploaded
- `requestCycles(amount)` - Ask for top-up
- `reportPlayback(mediaId)` - Increment play count
- `reportExpiration(mediaId)` - Notify media will expire soon

### Frontend → Backend

**Methods called:**
- `authenticate(idToken)` - id.ai login
- `createTheater(params)` - Spawn new Theater (with visibility mode)
- `searchMedia(query)` - Discovery (public content only)
- `likeMedia(mediaId)` - Social action
- `followCurator(curatorId)` - Social action
- `getUserProfile(userId)` - Fetch profile
- `persistMedia(theaterId, mediaId)` - Pay to keep media
- `getExpiringMedia(curatorId)` - List media expiring soon
- `inviteMemberToTheater(theaterId, principal)` - Add member to private Theater

### Frontend → Theater Canister

**Methods called:**
- `http_request(request)` - Stream audio/video / Get pages
- `uploadChunk(mediaId, chunk)` - Upload media (max 500MB total)
- `getMediaList()` - Fetch Theater media
- `inviteMember(principal)` - Add to private Theater invite list
- `removeMember(principal)` - Remove from invite list
- `verifyAccess(caller)` - Check if caller can access private Theater

## Data Flow Example: Bob Uploads a Song

```
Step 1: Bob clicks "Upload" in his Public Theater
  Frontend → Validates file (MP3, ≤500MB)

Step 2: Frontend chunks file into 2MB pieces
  Frontend → Theater:uploadChunk(songId, 0, chunk0)
  Frontend → Theater:uploadChunk(songId, 1, chunk1)
  Frontend → Theater:uploadChunk(songId, 2, chunk2)
  ...

Step 3: Theater stores chunks in stable memory
  Theater → Stable memory write
  Theater → Calculate total size
  Theater → Set expiresAt = now + 7 days
  Theater → Set isPersisted = false

Step 4: Theater notifies Backend
  Theater → Backend:registerMedia({
    id: "song-123",
    title: "Blue Monday",
    creator: "Bob",
    theaterId: "Theater-456",
    size: 5242880,
    mediaType: #Audio,
    expiresAt: <7 days from now>
  })

Step 5: Backend updates global index (public content)
  Backend → Add to search index
  Backend → Add to Bob's Theater media list

Step 6: Backend returns success
  Backend → Frontend: {
    success: true,
    mediaId: "song-123",
    message: "Free for 7 days. Pay X cycles to keep permanently."
  }

Step 7: Frontend shows confirmation
  Frontend → User: "Upload complete! Free for 7 days. [Pay to Keep] [View]"
```

## Data Flow Example: Carol Shares Badminton Videos (Private)

```
Step 1: Carol creates Private Theater "Badminton Club"
  Frontend → Backend:createTheater({
    name: "Badminton Club",
    category: #Video,
    visibility: #Private
  })
  Backend → Creates Theater canister
  Backend → Returns theaterId + canisterId

Step 2: Carol invites 30 club members
  Frontend → Theater:inviteMember(member1Principal)
  Frontend → Theater:inviteMember(member2Principal)
  ... (30 times)
  Theater → Stores Principals in invitedMembers[]

Step 3: Carol uploads match video (400MB)
  Frontend → Validates file (MP4, ≤500MB) ✓
  Frontend → Theater:uploadChunk() (200 chunks of 2MB)
  Theater → Stores in stable memory
  Theater → Sets expiresAt = now + 7 days

Step 4: Members access video
  Member → Frontend → Theater:http_request("/media/video-123")
  Theater → Checks: visibility == #Private
  Theater → Gets caller Principal
  Theater → Checks: Principal in invitedMembers[]? YES
  Theater → Streams video

Step 5: Non-member tries to access
  Stranger → Frontend → Theater:http_request("/media/video-123")
  Theater → Checks: Principal in invitedMembers[]? NO
  Theater → Returns 403 + "Request Access" page

Step 6: Day 6 - Expiration warning
  Backend → Checks expiring content
  Backend → Finds Carol's video expires in 24h
  Backend → notifyCurator(carol, "video-123", 24)
  Frontend → Shows: "Your video expires tomorrow! [Pay to Keep]"

Step 7: Carol decides to let it expire
  Day 7: Backend → Theater:cleanupExpired()
  Theater → Deletes video-123 from stable memory
  Theater → Returns: { deleted: 1 }
```

## Data Flow Example: Alice Shares Demo via Unlisted Link

```
Step 1: Alice creates Unlisted Theater
  Frontend → Backend:createTheater({
    name: "Demo Recordings",
    visibility: #Unlisted
  })
  Backend → Creates Theater with secretToken = "abc123xyz..."

Step 2: Alice uploads demo (MP3)
  Frontend → Theater:uploadChunk()
  Theater → Stores file, sets 7-day expiration

Step 3: Alice gets secret link
  Frontend shows: https://{canister}.ic0.app/t/abc123xyz.../media/demo-1

Step 4: Alice shares link with producer (no login needed)
  Producer → Browser → Theater:http_request("/t/abc123xyz.../media/demo-1")
  Theater → Extracts "abc123xyz..." from URL
  Theater → Checks: matches secretToken? YES
  Theater → Streams audio

Step 5: Someone guesses wrong token
  Hacker → Theater:http_request("/t/wrongtoken/media/demo-1")
  Theater → Checks: matches secretToken? NO
  Theater → Returns 404 (doesn't reveal Theater exists)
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
- Required for private Theaters, optional for public/unlisted

### Authorization

**Public Theaters:**
- Anyone can read (no authentication)
- Only owner can upload/delete/manage

**Unlisted Theaters:**
- Secret token in URL acts as "password"
- Cryptographically random, unguessable
- Anyone with link can read (no login)
- Only owner can upload/delete/manage

**Private Theaters:**
- Caller Principal checked against invitedMembers[]
- Requires id.ai login to access
- Owner manages invite list
- Can revoke access by removing from list

### Cycle Protection
- 7-day free tier limits abuse (auto-delete unpaid content)
- Max 500MB per file limits storage abuse
- Auto-freeze on 0 cycles (no surprise charges)
- Rate limiting on uploads

### Content Security
- Curators liable for their content
- Report/DMCA system via Backend (public content only)
- Backend can blacklist public Theaters
- Private/unlisted content not subject to public moderation
- No platform-wide content scanning (censorship-resistant)

## Cycle Economics

### Free Tier (7 Days)
- All uploads free for 7 days
- No cycle payment required during free period
- Content auto-deleted after 7 days if not paid
- Encourages casual/temporary sharing (e.g., badminton videos)

### Persistence Costs
- ~$5 per GB/year in cycles
- 5MB song ≈ $0.025/year
- 200MB video ≈ $1.00/year
- 500MB video ≈ $2.50/year
- One-time annual payment to persist

### Creation Costs
- Theater canister creation: ~1T cycles (one-time)
- Paid by platform initially, recouped when curator persists content

### Compute Costs
- Uploads: Minimal (one-time)
- Streaming: Negligible (HTTP cheap)
- Video streaming: Slightly higher but still minimal
- RSS generation: Negligible

### Top-Up Threshold (for persisted content)
- Warn at 30% remaining
- Critical at 10%
- Freeze at 0%
