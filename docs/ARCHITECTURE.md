# Balm Architecture Design

## Overview

Balm is a decentralized music player and podcast platform on the Internet Computer. Users can discover, play, and share music without accounts, while registered users can upload their own content to personal "Theatres" (music vaults).

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    inturious.com                            │
│                  (Landing Page - Web2)                      │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  "Enter Balm" Button                                 │  │
│  │  → Links to IC Canister Frontend                     │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│              Internet Computer (ICP)                        │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         Frontend Canister (Asset)                   │   │
│  │  - Balm Player UI (VLC-like for music)              │   │
│  │  - Discovery Interface                              │   │
│  │  - Theatre Management UI                            │   │
│  │  - Social Features (follow/like/bookmark)           │   │
│  └─────────────────────────────────────────────────────┘   │
│                          ↓                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         Backend Canister (Motoko)                   │   │
│  │  - User Management (via id.ai)                      │   │
│  │  - Theatre Management                               │   │
│  │  - Track Metadata & Discovery                       │   │
│  │  - Social Graph (follows/likes/bookmarks)           │   │
│  │  - Cycle Accounting & Billing                       │   │
│  │  - RSS Feed Generation                              │   │
│  └─────────────────────────────────────────────────────┘   │
│                          ↓                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │      Theatre Canisters (Dynamic, User-Owned)        │   │
│  │  - Audio File Storage (MP3, M4A, etc.)              │   │
│  │  - HTTP Streaming with Range Requests               │   │
│  │  - Track Metadata                                   │   │
│  │  - SEO-Friendly Pages                               │   │
│  │  - Individual Song Sharing Links                    │   │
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

### 1. Theatre (Music Vault)
A "Theatre" is a user-owned canister that stores related audio content:
- Similar to AWS S3 bucket, but on ICP
- Contains thematically related songs (e.g., all songs from an artist, podcast episodes)
- User pays for cycles consumed by their Theatre
- Each Theatre has its own canister for scalability
- Provides RSS feeds for podcast distribution
- SEO-optimized pages for discoverability

**Alternative Names Considered:**
- ~~Vault~~ (too banking-focused)
- **Theatre** (performance/artistic vibe)
- Stage
- Hall
- Gallery

### 2. Roles & Terminology

- **Listener**: Anonymous user, can discover and play music
- **Member**: Registered user (via id.ai), can like/follow/bookmark
- **Curator**: Member who owns one or more Theatres and uploads content
- **Theatre**: Collection of audio content owned by a Curator

## User Flows

### Flow 1: Anonymous Discovery & Playback
```
1. Bob visits inturious.com landing page
2. Clicks "Enter Balm" → Redirects to IC canister
3. Balm player loads with discovery feed
4. Bob browses trending/featured/recent content
5. Bob clicks play on any track
6. Audio streams directly from Theatre canister
7. No account required!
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

### Flow 3: Creating a Theatre
```
1. Member Bob wants to upload music
2. Navigates to "Create Theatre"
3. Enters Theatre details:
   - Name (e.g., "Bob's Jazz Collection")
   - Description
   - Category (Music/Podcast/Other)
4. System creates dedicated Theatre canister
5. Bob becomes the Theatre's Curator
6. System prompts for initial cycle funding
```

### Flow 4: Uploading Music
```
1. Curator Bob opens his Theatre
2. Clicks "Upload Track"
3. Selects audio file (MP3, M4A, FLAC, etc.)
4. Enters metadata:
   - Title
   - Artist
   - Album
   - Genre
   - Cover art
5. File uploads in chunks to Theatre canister
6. System calculates storage cost in cycles
7. Track becomes available for playback
8. Generates shareable URL
```

### Flow 5: Cycle Management
```
1. Bob's Theatre shows cycle balance
2. System warns when cycles < threshold
3. Bob clicks "Top Up Cycles"
4. Payment options:
   - ICP tokens → converted to cycles
   - Direct cycle transfer
5. Cycles added to Theatre canister
6. Theatre continues operating
```

### Flow 6: Social Features
```
Member actions:
- Like a track → Saved to "Liked Songs"
- Follow a Curator → See their new uploads
- Bookmark a Theatre → Quick access
- Create playlists → Custom collections
- Share on social media → Open Graph previews
```

### Flow 7: Podcast RSS Feed
```
1. Curator creates Theatre for podcast
2. Uploads episodes as tracks
3. Theatre automatically generates RSS feed
4. RSS URL: https://{theatre-canister-id}.ic0.app/rss.xml
5. Curator submits to podcast directories
6. Listeners subscribe via any podcast app
7. New episodes auto-appear in feed
```

## Canister Architecture

### Frontend Canister (Asset Canister)
**Purpose**: Serve static assets and UI

**Responsibilities:**
- Host Balm player interface
- Serve JavaScript/CSS/HTML
- Handle routing
- Display discovery feed
- Theatre management UI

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

2. **Theatre Registry**
   - Track all Theatre canisters
   - Curator → Theatre mappings
   - Theatre metadata

3. **Discovery & Search**
   - Global track index
   - Search functionality
   - Trending/featured algorithms
   - Category browsing

4. **Social Graph**
   - Follows (Curator → Members)
   - Likes (Track → Members)
   - Bookmarks (Theatre → Members)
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

type Theatre = {
  id: TheatreId;
  canisterId: Principal;
  owner: Principal;
  name: Text;
  description: Text;
  category: Category;
  createdAt: Time.Time;
  cycleBalance: Nat;
  trackCount: Nat;
  followerCount: Nat;
};

type Category = {
  #Music;
  #Podcast;
  #Audiobook;
  #Other;
};

type Track = {
  id: TrackId;
  theatreId: TheatreId;
  title: Text;
  artist: Text;
  album: ?Text;
  genre: ?Text;
  duration: Nat; // seconds
  fileSize: Nat; // bytes
  format: AudioFormat;
  uploadedAt: Time.Time;
  playCount: Nat;
  likeCount: Nat;
};

type AudioFormat = {
  #MP3;
  #M4A;
  #FLAC;
  #OGG;
  #WAV;
};

type SocialAction = {
  #Like: { userId: Principal; trackId: TrackId };
  #Follow: { userId: Principal; curatorId: Principal };
  #Bookmark: { userId: Principal; theatreId: TheatreId };
};
```

### Theatre Canister (Motoko - Dynamically Created)
**Purpose**: Store and serve audio files for a specific Theatre

**Responsibilities:**
1. **Audio Storage**
   - Store audio file chunks in stable memory
   - Manage track metadata
   - Handle file uploads

2. **HTTP Streaming**
   - Serve audio via HTTP
   - Support Range requests (for seeking)
   - Optimize bandwidth usage

3. **RSS Feed**
   - Generate podcast RSS XML
   - Include episode metadata
   - Provide enclosure URLs

4. **SEO Pages**
   - Server-rendered HTML for tracks
   - Open Graph metadata for social sharing
   - Schema.org markup for Google

5. **Cycle Management**
   - Monitor own cycle balance
   - Request top-ups from owner
   - Calculate storage costs

**Key APIs:**
```motoko
// Upload audio file (chunked)
uploadChunk(trackId: TrackId, chunkIndex: Nat, data: Blob) : async Result<(), Error>

// Stream audio via HTTP
http_request(request: HttpRequest) : HttpResponse

// Get RSS feed
getRssFeed() : async Text

// Get track for sharing
getTrackMetadata(trackId: TrackId) : async ?Track

// Top up cycles
topUpCycles(amount: Nat) : async ()
```

## Cycle Economics

### Cost Structure

**Storage Costs:**
- Average song: ~5 MB = 5,000,000 bytes
- IC storage: ~$5 per GB/year in cycles
- Cost per song: ~$0.025/year

**Compute Costs:**
- Streaming: Minimal (HTTP requests are cheap)
- Upload: One-time cost per file

**Theatre Lifecycle:**
```
1. Creation: Free (user pays cycles)
2. Per track upload: ~0.025 ICP/year in cycles
3. Streaming: Negligible per play
4. RSS generation: Negligible
```

### Cycle Top-Up Flow

**Option 1: ICP → Cycles**
```
1. User deposits ICP to backend canister
2. Backend converts ICP to cycles via CMC
3. Cycles transferred to Theatre canister
4. User's balance updated
```

**Option 2: Direct Cycle Transfer**
```
1. User has cycles in wallet
2. Transfers cycles directly to Theatre
3. Theatre records top-up
4. Notifies backend
```

### Billing Alerts
- Warning at 30% remaining
- Critical at 10% remaining
- Freeze Theatre at 0% (read-only mode)

## SEO & Discoverability

### Google Bot Support

**Theatre Page:**
```html
<!-- Server-rendered from Theatre canister -->
<html>
  <head>
    <title>Bob's Jazz Collection | Balm</title>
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

**Track Page:**
```html
<html>
  <head>
    <title>Blue Monday - Bob | Balm</title>

    <!-- Open Graph Music -->
    <meta property="og:type" content="music.song">
    <meta property="og:audio" content="https://{canister-id}.ic0.app/track/{id}.mp3">
    <meta property="og:audio:type" content="audio/mpeg">

    <!-- Twitter Card -->
    <meta name="twitter:card" content="player">
    <meta name="twitter:player" content="https://{canister-id}.ic0.app/embed/{id}">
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

**Track Share:**
```
https://{theatre-canister}.ic0.app/track/{track-id}
→ Plays in embedded Balm player
→ Shows Open Graph preview on social media
```

**Theatre Share:**
```
https://{theatre-canister}.ic0.app
→ Shows Theatre page with all tracks
→ Social preview with cover art
```

**Playlist Share (Future):**
```
https://{backend-canister}.ic0.app/playlist/{playlist-id}
→ User-created collections
```

## Security Considerations

### Content Moderation
- Curators responsible for their Theatre content
- Report/flag system for DMCA/abuse
- Backend can blacklist Theatres
- No centralized content scanning (censorship-resistant)

### Cycle Griefing Prevention
- Rate limit uploads per user
- Maximum Theatre size limits
- Cycle balance requirements before upload
- Auto-archive inactive Theatres

### Identity & Privacy
- id.ai provides pseudonymous identity
- No email/phone required
- Users control their Principal
- Optional profile information

## Technology Stack Summary

**Frontend:**
- React/Vue/Svelte (TBD)
- Web Audio API for playback
- Service Worker for caching
- Responsive design (mobile-first)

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
- Single shared Theatre for testing
- Simple upload/playback

### Phase 2: Core Features
- id.ai integration
- Personal Theatre creation
- Cycle accounting
- Social features (like/follow)

### Phase 3: Discovery
- Search functionality
- Trending/featured algorithms
- Category browsing
- Playlists

### Phase 4: Scaling
- Dynamic Theatre canister creation
- SEO optimization
- RSS feeds
- Social sharing

### Phase 5: Advanced
- Mobile apps
- Offline playback
- Monetization options
- Advanced analytics

## Open Questions

1. **Theatre Naming:** Theatre vs. Stage vs. Gallery vs. Hall?
2. **Frontend Framework:** React, Vue, or Svelte?
3. **Audio Player Library:** Howler.js, Plyr, or custom?
4. **Payment Model:** Pre-pay cycles or post-pay with auto-top-up?
5. **Content Limits:** Max file size? Max tracks per Theatre?
6. **Moderation:** Community-driven or admin-controlled?

## Next Steps

1. Finalize terminology (Theatre vs. alternatives)
2. Design detailed data models
3. Implement Backend canister with Theatre registry
4. Build simple upload/playback prototype
5. Integrate id.ai authentication
6. Create cycle accounting system
