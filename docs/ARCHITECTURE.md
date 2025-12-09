# Rivet Architecture Design

## Overview

Rivet is a decentralized media player and podcast platform on the Internet Computer. Users can discover, play, and share audio and video content without accounts, while registered users can upload their own content to personal "Theaters" (media vaults).

### Key Differentiators
- **Audio + Video support** — Not just music, but video files (MP4, MKV) with 500MB file size limit
- **Private sharing** — Share media with specific groups without requiring app downloads
- **China-accessible** — Works from within China, unlike YouTube
- **Time-limited free storage** — 7 days free, then pay to persist (auto-delete if unpaid)

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    inturious.com                            │
│                  (Landing Page - Web2)                      │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  "Enter Rivet" Button                                 │  │
│  │  → Links to IC Canister Frontend                     │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│              Internet Computer (ICP)                        │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         Frontend Canister (Asset)                   │   │
│  │  - Rivet Player UI (audio + video playback)          │   │
│  │  - Discovery Interface                              │   │
│  │  - Theater Management UI                            │   │
│  │  - Social Features (follow/like/bookmark)           │   │
│  └─────────────────────────────────────────────────────┘   │
│                          ↓                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         Backend Canister (Motoko)                   │   │
│  │  - User Management (via id.ai)                      │   │
│  │  - Theater Management                               │   │
│  │  - Media Metadata & Discovery                       │   │
│  │  - Social Graph (follows/likes/bookmarks)           │   │
│  │  - Cycle Accounting & Billing                       │   │
│  │  - RSS Feed Generation                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                          ↓                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │      Theater Canisters (Dynamic, User-Owned)        │   │
│  │  - Media File Storage (audio + video)               │   │
│  │  - HTTP Streaming with Range Requests               │   │
│  │  - Track/Video Metadata                             │   │
│  │  - Access Control (public/unlisted/private)         │   │
│  │  - SEO-Friendly Pages                               │   │
│  │  - Individual Media Sharing Links                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         DFINITY id.ai Integration                   │   │
│  │  - Passwordless Authentication                      │   │
│  │  - User Identity Management                         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│                  External Services                          │
│  - Google Bots (SEO Indexing)                              │
│  - Podcast Apps (RSS Feeds)                                │
│  - Social Media (Link Previews)                            │
└─────────────────────────────────────────────────────────────┘
```

## Core Concepts

### 1. Theater (Media Vault)
A "Theater" is a user-owned canister that stores related media content:
- Similar to AWS S3 bucket, but on ICP
- Contains thematically related media (e.g., all songs from an artist, podcast episodes, badminton club videos)
- User pays for cycles consumed by their Theater
- Each Theater has its own canister for scalability
- Provides RSS feeds for podcast distribution
- SEO-optimized pages for discoverability

**Visibility Modes:**
- **Public** — Discoverable by anyone, appears in search results
- **Unlisted** — Accessible only via secret link (like YouTube unlisted)
- **Private** — Accessible only to invited members who must log in

**Alternative Names Considered:**
- ~~Vault~~ (too banking-focused)
- **Theater** (performance/artistic vibe)
- Stage
- Hall
- Gallery

### 2. Roles & Terminology

- **Listener**: Anonymous user, can discover and play public content
- **Member**: Registered user (via id.ai), can like/follow/bookmark, access private Theaters if invited
- **Curator**: Member who owns one or more Theaters and uploads content
- **Theater**: Collection of media content owned by a Curator

### 3. Media Types

**Supported Audio Formats:**
- MP3, M4A, FLAC, OGG, WAV

**Supported Video Formats:**
- MP4, MKV, WebM

**File Size Limits:**
- Maximum: 500 MB per file
- Recommended: Keep files under 200 MB for optimal streaming

### 4. Storage & Billing Model

**Free Tier:**
- 7 days free storage for all new uploads
- Countdown starts from upload timestamp
- No payment required during free period

**After Free Period:**
- Files auto-delete if curator doesn't pay to persist
- Curator can pay cycles to extend storage indefinitely
- Pay-per-file or pay-per-Theater options

**Why This Model:**
- Enables casual sharing (e.g., badminton club videos for a week)
- Sustainable economics for permanent content
- No surprise charges — explicit opt-in to pay

## User Flows

### Flow 1: Anonymous Discovery & Playback
```
1. Bob visits inturious.com landing page
2. Clicks "Enter Rivet" → Redirects to IC canister
3. Rivet player loads with discovery feed
4. Bob browses trending/featured/recent PUBLIC content
5. Bob clicks play on any track or video
6. Media streams directly from Theater canister
7. No account required for public content!
```

### Flow 2: User Registration
```
1. Bob wants to like a song
2. System prompts: "Sign in to continue"
3. Bob clicks "Sign in with id.ai"
4. DFINITY id.ai authentication flow
5. Bob is now a Member with persistent identity
6. Can now like/follow/bookmark content
```

### Flow 3: Creating a Theater
```
1. Member Bob wants to upload media
2. Navigates to "Create Theater"
3. Enters Theater details:
   - Name (e.g., "Bob's Jazz Collection" or "Badminton Club Videos")
   - Description
   - Category (Music/Podcast/Video/Other)
   - Visibility (Public/Unlisted/Private)
4. System creates dedicated Theater canister
5. Bob becomes the Theater's Curator
6. For Private Theaters: Bob can invite members by id.ai identity
7. System explains 7-day free tier and cycle costs
```

### Flow 4: Uploading Media
```
1. Curator Bob opens his Theater
2. Clicks "Upload"
3. Selects media file (audio or video, max 500MB)
4. Enters metadata:
   - Title
   - Artist/Creator
   - Album/Collection (optional)
   - Genre/Category
   - Cover art/Thumbnail
5. File uploads in chunks to Theater canister
6. System shows: "Free for 7 days, then X cycles/month to keep"
7. Media becomes available for playback
8. Generates shareable URL (secret URL for unlisted Theaters)
```

### Flow 5: Private Group Sharing (e.g., Badminton Club)
```
1. Bob creates a Private Theater called "Badminton Club Videos"
2. Bob uploads videos from recent matches (each under 500MB)
3. Bob invites 30 club members via their id.ai identities
4. Members receive notification/link
5. Members log in with id.ai to access the Theater
6. Videos play directly in browser — no app download needed
7. Works from China (unlike YouTube)
8. After 7 days: Bob decides whether to pay to keep or let auto-delete
```

### Flow 6: Unlisted Sharing (Link-Based)
```
1. Alice creates an Unlisted Theater for demo recordings
2. Uploads audio/video files
3. Gets secret shareable link: https://{canister}.ic0.app/t/{secret-token}
4. Shares link with specific people (no login required)
5. Anyone with link can view — but not discoverable in search
6. After 7 days: Alice pays to persist or files auto-delete
```

### Flow 7: 7-Day Free Tier Expiration
```
1. Bob uploads video on Day 0
2. Days 1-5: Video freely accessible
3. Day 6: Bob receives notification "1 day left, pay X cycles to keep"
4. Day 7: Deadline
   - If Bob pays → Video persists indefinitely
   - If Bob doesn't pay → Video auto-deleted
5. Bob can re-upload if needed (new 7-day period)
```

### Flow 8: Cycle Management
```
1. Bob's Theater shows cycle balance
2. System warns when cycles < threshold
3. Bob clicks "Top Up Cycles"
4. Payment options:
   - ICP tokens → converted to cycles
   - Direct cycle transfer
5. Cycles added to Theater canister
6. Theater continues operating
```

### Flow 9: Social Features
```
Member actions:
- Like a track/video → Saved to "Liked Media"
- Follow a Curator → See their new uploads
- Bookmark a Theater → Quick access
- Create playlists → Custom collections
- Share on social media → Open Graph previews
```

### Flow 10: Podcast RSS Feed
```
1. Curator creates Theater for podcast
2. Uploads episodes as tracks
3. Theater automatically generates RSS feed
4. RSS URL: https://{Theater-canister-id}.ic0.app/rss.xml
5. Curator submits to podcast directories
6. Listeners subscribe via any podcast app
7. New episodes auto-appear in feed
```

## Canister Architecture

### Frontend Canister (Asset Canister)
**Purpose**: Serve static assets and UI

**Responsibilities:**
- Host Rivet player interface
- Serve JavaScript/CSS/HTML
- Handle routing
- Display discovery feed
- Theater management UI

**Technology:**
- React/Vue/Svelte (TBD)
- IC Asset Storage
- Service Worker for offline playback (future)

### Backend Canister (Motoko)
**Purpose**: Core business logic and orchestration

**Responsibilities:**
1. **User Management**
   - id.ai integration
   - User profiles
   - Principal → User mapping

2. **Theater Registry**
   - Track all Theater canisters
   - Curator → Theater mappings
   - Theater metadata

3. **Discovery & Search**
   - Global track index
   - Search functionality
   - Trending/featured algorithms
   - Category browsing

4. **Social Graph**
   - Follows (Curator → Members)
   - Likes (Track → Members)
   - Bookmarks (Theater → Members)
   - Playlists

5. **Cycle Accounting**
   - Track cycle balances
   - Calculate storage costs
   - Handle top-ups
   - Billing alerts

6. **RSS Generation**
   - Generate podcast RSS feeds
   - SEO metadata
   - Open Graph tags

**Data Models:**
```motoko
type User = {
  principal: Principal;
  username: Text;
  displayName: Text;
  bio: Text;
  avatar: ?Blob;
  joinedAt: Time.Time;
  role: UserRole;
};

type UserRole = {
  #Listener;
  #Member;
  #Curator;
};

type Theater = {
  id: TheaterId;
  canisterId: Principal;
  owner: Principal;
  name: Text;
  description: Text;
  category: Category;
  visibility: Visibility;
  secretToken: ?Text;  // For unlisted Theaters
  invitedMembers: [Principal];  // For private Theaters
  createdAt: Time.Time;
  cycleBalance: Nat;
  mediaCount: Nat;
  followerCount: Nat;
};

type Category = {
  #Music;
  #Podcast;
  #Video;
  #Audiobook;
  #Other;
};

type Visibility = {
  #Public;    // Discoverable, anyone can access
  #Unlisted;  // Secret link access, no login required
  #Private;   // Invited members only, login required
};

type MediaItem = {
  id: MediaId;
  theaterId: TheaterId;
  title: Text;
  creator: Text;  // artist for music, creator for video
  collection: ?Text;  // album for music, series for video
  genre: ?Text;
  duration: Nat; // seconds
  fileSize: Nat; // bytes (max 500MB = 524,288,000)
  format: MediaFormat;
  mediaType: MediaType;
  uploadedAt: Time.Time;
  expiresAt: Time.Time;  // uploadedAt + 7 days (for free tier)
  isPersisted: Bool;  // true if curator paid to keep
  playCount: Nat;
  likeCount: Nat;
  thumbnail: ?Blob;  // for video preview
};

type MediaType = {
  #Audio;
  #Video;
};

type MediaFormat = {
  // Audio formats
  #MP3;
  #M4A;
  #FLAC;
  #OGG;
  #WAV;
  // Video formats
  #MP4;
  #MKV;
  #WebM;
};

type SocialAction = {
  #Like: { userId: Principal; mediaId: MediaId };
  #Follow: { userId: Principal; curatorId: Principal };
  #Bookmark: { userId: Principal; theaterId: TheaterId };
};
```

### Theater Canister (Motoko - Dynamically Created)
**Purpose**: Store and serve media files for a specific Theater

**Responsibilities:**
1. **Media Storage**
   - Store audio/video file chunks in stable memory
   - Manage media metadata
   - Handle file uploads (max 500MB per file)
   - Track expiration dates for free tier

2. **Access Control**
   - Public: Allow all requests
   - Unlisted: Verify secret token in URL
   - Private: Verify caller Principal against invite list

3. **HTTP Streaming**
   - Serve audio/video via HTTP
   - Support Range requests (for seeking)
   - Optimize bandwidth usage
   - Correct MIME types for video (video/mp4, video/webm, etc.)

4. **Expiration & Cleanup**
   - Track 7-day free period per media item
   - Notify curator before expiration
   - Auto-delete expired unpaid content
   - Mark items as persisted when paid

5. **RSS Feed**
   - Generate podcast RSS XML
   - Include episode metadata
   - Provide enclosure URLs

6. **SEO Pages**
   - Server-rendered HTML for media items
   - Open Graph metadata for social sharing
   - Schema.org markup for Google
   - Video-specific tags (og:video, og:video:type)

7. **Cycle Management**
   - Monitor own cycle balance
   - Request top-ups from owner
   - Calculate storage costs

**Key APIs:**
```motoko
// Upload media file (chunked)
uploadChunk(mediaId: MediaId, chunkIndex: Nat, data: Blob) : async Result<(), Error>

// Stream media via HTTP (handles Range requests)
http_request(request: HttpRequest) : HttpResponse

// Access control check
verifyAccess(request: HttpRequest, caller: ?Principal) : Bool

// Persist media (mark as paid, remove expiration)
persistMedia(mediaId: MediaId) : async Result<(), Error>

// Get RSS feed
getRssFeed() : async Text

// Get media metadata for sharing
getMediaMetadata(mediaId: MediaId) : async ?MediaItem

// Invite member to private Theater
inviteMember(member: Principal) : async Result<(), Error>

// Top up cycles
topUpCycles(amount: Nat) : async ()

// Cleanup expired content (called by timer or backend)
cleanupExpired() : async Nat  // returns count of deleted items
```

## Cycle Economics

### Cost Structure

**Storage Costs:**
- IC storage: ~$5 per GB/year in cycles
- Average song (5 MB): ~$0.025/year
- Average video (200 MB): ~$1.00/year
- Maximum file (500 MB): ~$2.50/year

**Compute Costs:**
- Streaming: Minimal (HTTP requests are cheap)
- Upload: One-time cost per file
- Video streaming: Slightly higher due to larger files

**Free Tier (7 Days):**
```
1. Upload any file up to 500MB
2. Free storage for 7 days
3. Day 6: Notification to curator
4. Day 7: Auto-delete if unpaid
```

**Paid Persistence:**
```
1. Curator pays cycles to persist media
2. Can pay per-file or bulk for Theater
3. No ongoing fees after initial payment (annual)
4. Renewal reminders before year-end
```

**Theater Lifecycle:**
```
1. Creation: Free (user pays cycles only when persisting content)
2. Per media upload: Free for 7 days
3. Per media persistence: ~$0.025/year (audio) to ~$2.50/year (500MB video)
4. Streaming: Negligible per play
5. RSS generation: Negligible
```

### Cycle Top-Up Flow

**Option 1: ICP → Cycles**
```
1. User deposits ICP to backend canister
2. Backend converts ICP to cycles via CMC
3. Cycles transferred to Theater canister
4. User's balance updated
```

**Option 2: Direct Cycle Transfer**
```
1. User has cycles in wallet
2. Transfers cycles directly to Theater
3. Theater records top-up
4. Notifies backend
```

### Billing Alerts
- Warning at 30% remaining
- Critical at 10% remaining
- Freeze Theater at 0% (read-only mode)

## SEO & Discoverability

### Google Bot Support

**Theater Page:**
```html
<!-- Server-rendered from Theater canister -->
<html>
  <head>
    <title>Bob's Jazz Collection | Rivet</title>
    <meta name="description" content="...">

    <!-- Open Graph -->
    <meta property="og:title" content="Bob's Jazz Collection">
    <meta property="og:type" content="music.playlist">
    <meta property="og:url" content="https://{canister-id}.ic0.app">
    <meta property="og:image" content="...cover art...">

    <!-- Schema.org -->
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "MusicPlaylist",
      "name": "Bob's Jazz Collection",
      "creator": { "@type": "Person", "name": "Bob" }
    }
    </script>
  </head>
</html>
```

**Audio Track Page:**
```html
<html>
  <head>
    <title>Blue Monday - Bob | Rivet</title>

    <!-- Open Graph Music -->
    <meta property="og:type" content="music.song">
    <meta property="og:audio" content="https://{canister-id}.ic0.app/media/{id}.mp3">
    <meta property="og:audio:type" content="audio/mpeg">

    <!-- Twitter Card -->
    <meta name="twitter:card" content="player">
    <meta name="twitter:player" content="https://{canister-id}.ic0.app/embed/{id}">
  </head>
</html>
```

**Video Page:**
```html
<html>
  <head>
    <title>Badminton Match Finals - Bob | Rivet</title>

    <!-- Open Graph Video -->
    <meta property="og:type" content="video.other">
    <meta property="og:video" content="https://{canister-id}.ic0.app/media/{id}.mp4">
    <meta property="og:video:type" content="video/mp4">
    <meta property="og:video:width" content="1280">
    <meta property="og:video:height" content="720">
    <meta property="og:image" content="https://{canister-id}.ic0.app/thumbnail/{id}.jpg">

    <!-- Twitter Card -->
    <meta name="twitter:card" content="player">
    <meta name="twitter:player" content="https://{canister-id}.ic0.app/embed/{id}">
    <meta name="twitter:player:width" content="1280">
    <meta name="twitter:player:height" content="720">
  </head>
</html>
```

### RSS Feed Format

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd">
  <channel>
    <title>Bob's Podcast</title>
    <link>https://{canister-id}.ic0.app</link>
    <description>Amazing podcast episodes</description>
    <language>en-us</language>

    <item>
      <title>Episode 1: Getting Started</title>
      <description>...</description>
      <enclosure
        url="https://{canister-id}.ic0.app/track/123.mp3"
        length="5242880"
        type="audio/mpeg"/>
      <pubDate>Mon, 18 Nov 2024 10:00:00 GMT</pubDate>
      <guid>https://{canister-id}.ic0.app/track/123</guid>
    </item>
  </channel>
</rss>
```

## Social Sharing

### Share URLs

**Public Media Share:**
```
https://{Theater-canister}.ic0.app/media/{media-id}
→ Plays in embedded Rivet player
→ Shows Open Graph preview on social media
→ Works for audio and video
```

**Unlisted Media Share (Secret Link):**
```
https://{Theater-canister}.ic0.app/t/{secret-token}/media/{media-id}
→ Only accessible with correct secret token
→ No login required
→ Not indexed by search engines (noindex meta tag)
```

**Private Theater Share:**
```
https://{Theater-canister}.ic0.app/private/{theater-id}
→ Requires id.ai login
→ Only invited members can access
→ Shows "Request Access" for non-members
```

**Theater Share:**
```
https://{Theater-canister}.ic0.app
→ Shows Theater page with all media
→ Social preview with cover art
```

**Playlist Share (Future):**
```
https://{backend-canister}.ic0.app/playlist/{playlist-id}
→ User-created collections
```

## Security Considerations

### Access Control Model

**Public Theaters:**
- Anyone can access via HTTP
- Indexed by search engines
- No authentication required

**Unlisted Theaters:**
- Secret token in URL (cryptographically random)
- Token validated on every request
- Not indexed (noindex, nofollow meta tags)
- No login required — link is the "password"

**Private Theaters:**
- Curator maintains invite list (array of Principals)
- Caller Principal verified against invite list
- Requires id.ai authentication
- Can revoke access by removing from invite list

### Content Moderation
- Curators responsible for their Theater content
- Report/flag system for DMCA/abuse
- Backend can blacklist Theaters
- No centralized content scanning (censorship-resistant)
- Private Theaters not subject to public moderation

### Cycle Griefing Prevention
- Rate limit uploads per user
- Maximum file size: 500 MB
- 7-day free tier limits abuse (content auto-deletes)
- Auto-archive inactive Theaters

### Identity & Privacy
- id.ai provides pseudonymous identity
- No email/phone required
- Users control their Principal
- Optional profile information
- Private Theater member lists not publicly visible

## Technology Stack Summary

**Frontend:**
- React/Vue/Svelte (TBD)
- HTML5 Audio + Video APIs for playback
- Service Worker for caching
- Responsive design (mobile-first)
- In-browser playback (no app download required)

**Backend:**
- Motoko for all canisters
- Stable memory for data persistence
- HTTP Gateway for serving content
- id.ai for authentication

**Infrastructure:**
- DFINITY Internet Computer
- Multiple canister model for scalability
- Cycle management via CMC
- Asset canister for frontend

**Integration:**
- id.ai authentication
- ICP ↔ Cycles conversion
- HTTP outcalls for webhooks (future)
- Social media Open Graph

## Deployment Strategy

### Phase 1: MVP (Current)
- ✅ Project scaffolding
- ⏳ Architecture design
- Backend canister with basic user management
- Single shared Theater for testing
- Simple upload/playback

### Phase 2: Core Features
- id.ai integration
- Personal Theater creation
- Cycle accounting
- Social features (like/follow)

### Phase 3: Discovery
- Search functionality
- Trending/featured algorithms
- Category browsing
- Playlists

### Phase 4: Scaling
- Dynamic Theater canister creation
- SEO optimization
- RSS feeds
- Social sharing

### Phase 5: Advanced
- Mobile apps
- Offline playback
- Monetization options
- Advanced analytics

## Open Questions

### Resolved
- ✅ **Theater Naming:** Theater (chosen for performance/artistic vibe)
- ✅ **Content Limits:** Max 500 MB per file
- ✅ **Payment Model:** 7-day free tier, then pay to persist (auto-delete if unpaid)
- ✅ **Access Control:** Three modes — Public, Unlisted (link-based), Private (invite-only)

### Open
1. **Frontend Framework:** React, Vue, or Svelte?
2. **Media Player Library:** Howler.js, Plyr, Video.js, or custom?
3. **Moderation:** Community-driven or admin-controlled for public content?
4. **China Accessibility:** Confirm ic0.app domain accessibility from China
5. **Notification System:** How to notify curators of expiring content? (In-app only, or email integration?)
6. **Max Theater Size:** Limit total storage per Theater, or unlimited with cycle cost?

## Next Steps

1. ~~Finalize terminology (Theater vs. alternatives)~~ ✅
2. ~~Design detailed data models~~ ✅
3. Implement Backend canister with Theater registry
4. Build simple upload/playback prototype (audio + video)
5. Implement access control (public/unlisted/private)
6. Add 7-day expiration logic and cleanup
7. Integrate id.ai authentication
8. Create cycle accounting system
9. Test China accessibility
