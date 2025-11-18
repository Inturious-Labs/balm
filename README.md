# Balm

A decentralized music player and podcast platform built on the Internet Computer. Balm enables censorship-resistant audio sharing for artists and podcasters, inspired by the peer-to-peer spirit of Napster.

## Vision

Balm provides a platform where:
- Artists can share music without fear of censorship or regional restrictions
- Podcasters can host RSS feeds with permanent, decentralized storage
- Users can upload and share audio files with friends without copyright concerns
- Content creators maintain control over their work through decentralized infrastructure

## Key Concepts

### Theaters (Music Vaults)
Users create personal "Theaters" - dedicated canisters that store their audio content. Like AWS S3 buckets, but on the Internet Computer. Each Theater contains thematically related content (album, podcast series, etc.) and generates its own RSS feed.

### User Roles
- **Listener**: Anonymous users who can discover and play any music
- **Member**: Registered users (via id.ai) who can like, follow, and bookmark
- **Curator**: Members who own Theaters and upload content

## Features (Planned)

### Core Playback
- **No Account Required**: Anyone can discover and stream music
- **Universal Format Support**: MP3, M4A, FLAC, OGG, WAV
- **VLC-like Player**: Simple, powerful music player interface
- **HTTP Streaming**: Range request support for seeking

### Social Features
- **Follow Curators**: Get notified of new uploads
- **Like Tracks**: Build your personal collection
- **Bookmark Theaters**: Quick access to favorites
- **Playlists**: Create custom collections (future)

### Content Creation
- **Personal Theaters**: Create your own music vault
- **Easy Upload**: Drag-and-drop audio files
- **Podcast RSS**: Auto-generated feeds for podcast apps
- **Social Sharing**: Share tracks on Twitter, Facebook, etc.
- **SEO Friendly**: Google-indexable track pages

### Censorship Resistance
- **Decentralized**: No single point of control
- **User-Funded**: Creators pay for their own storage cycles
- **Permanent URLs**: Content-addressed on Internet Computer
- **Regional Freedom**: Accessible globally

## Technology Stack

- **Backend**: Motoko on Internet Computer
- **Storage**: IC Stable Memory & Theater Canisters
- **Identity**: DFINITY id.ai (passwordless authentication)
- **Frontend**: React/Svelte/Vue (TBD) + Asset Canister
- **Landing Page**: inturious.com (Web2 entry point)

## Architecture

Balm uses a multi-canister architecture for scalability and user ownership:

- **Frontend Canister**: Player UI, discovery interface, Theater management
- **Backend Canister**: User management, Theater registry, social graph, discovery engine
- **Theater Canisters**: User-owned canisters for audio storage (dynamically created)
  - Each Curator can create multiple Theaters
  - Each Theater is a separate canister with its own cycle balance
  - Theaters serve audio via HTTP and generate RSS feeds

For detailed architecture documentation, see:
- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) - Complete system design
- [docs/CANISTER_INTERACTIONS.md](./docs/CANISTER_INTERACTIONS.md) - Canister communication patterns

## Getting Started

### Prerequisites

- [DFX SDK](https://internetcomputer.org/docs/current/developer-docs/setup/install) (v0.24.3+)
- [Node.js](https://nodejs.org/) (v18+)

### Installation

```bash
# Clone the repository
git clone https://github.com/Inturious-Labs/balm.git
cd balm

# Install dependencies (when available)
npm install
```

## Development

### Running Locally

```bash
# Start the IC replica in the background
dfx start --background

# Deploy canisters to local replica
dfx deploy

# Check canister status
dfx canister status balm_backend
```

### Testing

```bash
# Run unit tests (when available)
npm test

# Run integration tests
dfx canister call balm_backend greet '("Balm")'
```

## Project Status

This project is in early development. Current phase: Initial scaffolding and architecture design.

## Resources

- [Internet Computer Documentation](https://internetcomputer.org/docs)
- [Motoko Programming Language](https://internetcomputer.org/docs/current/motoko/main/motoko)
- [IC Asset Storage Guide](https://internetcomputer.org/docs/current/developer-docs/backend/asset-canisters)

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## License

MIT License (TBD)

## Acknowledgments

Inspired by the peer-to-peer music sharing revolution and the vision of a decentralized internet.
