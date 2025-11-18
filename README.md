# Balm

A decentralized music player and podcast platform built on the Internet Computer. Balm enables censorship-resistant audio sharing for artists and podcasters, inspired by the peer-to-peer spirit of Napster.

## Vision

Balm provides a platform where:
- Artists can share music without fear of censorship or regional restrictions
- Podcasters can host RSS feeds with permanent, decentralized storage
- Users can upload and share audio files with friends without copyright concerns
- Content creators maintain control over their work through decentralized infrastructure

## Features (Planned)

- **Audio Upload & Storage**: Support for MP3, M4A, and other common audio formats
- **Streaming Playback**: HTTP-based audio streaming directly from IC canisters
- **Artist Profiles**: Decentralized identity and artist pages
- **Podcast RSS**: Generate and host podcast RSS feeds on-chain
- **Playlist Management**: Create and share playlists
- **Censorship Resistance**: No single point of control or takedown
- **Permanent Links**: Content-addressed storage with stable URLs

## Technology Stack

- **Backend**: Motoko on Internet Computer
- **Storage**: IC Stable Memory & Asset Canisters
- **Identity**: Internet Identity integration
- **Frontend**: (TBD - React/Svelte/Vue)

## Architecture

Balm uses multiple canisters for scalability:
- **Metadata Canister**: User profiles, track metadata, playlists
- **Asset Canisters**: Audio file storage (chunked for large files)
- **RSS Canister**: Podcast feed generation and serving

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
