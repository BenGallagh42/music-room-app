# Music Room

[![CI](https://github.com/BenGallagh42/music-room-app/actions/workflows/ci.yml/badge.svg)](https://github.com/BenGallagh42/music-room-app/actions/workflows/ci.yml)

A mobile app to share music live with the people around you, backed by an API that holds all the data. Built by a team of four (see Team).

Two services:

- **Music Track Vote**: people at a party or an event suggest tracks and vote. The most voted track goes up the list and plays first
- **Music Playlist Editor**: a playlist several people edit at the same time, in real time

<p align="center">
  <img src="docs/screenshots/rooms.png" alt="Room list: Track Vote rooms and shared playlists" width="250">
  <img src="docs/screenshots/track-vote.png" alt="Track Vote room: the most voted track plays next" width="250">
  <img src="docs/screenshots/playlist.png" alt="Playlist Editor: tracks anyone in the room can add, remove and reorder" width="250">
</p>

## Team

- **Tony** ([42Monkey](https://github.com/42Monkey)): backend base, security, tests, load tests
- **Fega** ([prvdnx](https://github.com/prvdnx)): backend features (Google sign-in, user search, friend requests, Deezer tracks)
- **Oleg** ([olegpreed](https://github.com/olegpreed)): app account, profile, friends, Google sign-in
- **Ben** ([BenGallagh42](https://github.com/BenGallagh42)): app base, rooms, Track Vote, Playlist Editor, player

## Architecture

```mermaid
graph LR
    Phone["Phone<br/>React Native app (Expo Go)"]
    Tunnel["Cloudflare tunnel<br/>public https address"]
    Nginx["nginx :8080<br/>load balancer"]
    API["NestJS API x3<br/>REST + Socket.io"]
    PG[("PostgreSQL")]
    Redis[("Redis")]
    Mail["Mailhog<br/>dev emails"]
    Deezer["Deezer API"]

    Phone -- "REST / JSON + WebSocket" --> Tunnel --> Nginx --> API
    API --> PG
    API --> Redis
    API --> Mail
    API -- "search, track details" --> Deezer
    Phone -- "fresh 30 s previews" --> Deezer
```

- the backend is the source of truth: rooms, tracks, votes, users live in PostgreSQL. The app keeps only the login and the backend address
- 3 copies of the API behind nginx; Redis keeps their live connections in sync
- the Cloudflare tunnel gives the backend a public https address, so any phone reaches it, on any Wi-Fi or on mobile data. The app's code reaches Expo Go through an ngrok tunnel

## Stack

| Part | Tech | Why |
| --- | --- | --- |
| App | React Native + Expo (TypeScript) | One codebase for iOS and Android, tested on any phone with Expo Go |
| API | NestJS (TypeScript, Node 22) | Modules, guards, interceptors and Swagger built in, same language as the app |
| Database | PostgreSQL + Prisma | Relational data (users, rooms, tracks, votes), transactions and unique constraints for concurrent votes and moves |
| Real time | Socket.io + Redis adapter | The server pushes changes; Redis shares them between the 3 API copies |
| Auth | JWT, Argon2, Google id tokens | Short sessions with renewal, hashed passwords, social login |
| Infra | Docker Compose, nginx, Cloudflare tunnel | One command to start everything, load balancing, public https address |
| Load test | k6 | Simultaneous users scripted in JavaScript |

## API

- **REST**: each resource has a URL (`/rooms/:id/tracks`), the HTTP verb says the action (GET reads, POST creates, PATCH changes, DELETE removes), and every request carries its own token. Nothing is kept between requests, so any of the 3 API copies can answer, and any client understands it
- **JSON**: light, readable, native to JavaScript on both sides (NestJS and React Native), no extra parser
- **Reference**: Swagger, generated from the code, at `http://localhost:8080/docs`
- **Live events** (Socket.io): `joinRoom` / `leaveRoom` from the app, `tracks:updated` and `playback:next` from the server

## Run

Needs Docker running, `backend/.env` (copy `backend/.env.example` and fill it in) and Expo Go on the phone. Node 22.13+ is downloaded by `make` if the machine's is older.

```bash
make
```

Builds and starts the backend, creates the database and the test accounts, opens the public link, installs the app and shows the Expo QR code. Scan it with Expo Go (or press `i` for the iOS Simulator).

- test accounts: `user1@test.com` ... `user50@test.com`, password `password123` (user1 to user11 are already friends in a chain)
- iPhone: Expo Go and the Expo CLI must be signed in to the same Expo account, once per Mac: `cd mobile && npx expo login`
- backend address: printed by `make`, can be changed in the app (Server settings)
- API reference: `http://localhost:8080/docs`, emails (codes): `http://localhost:8025`

| Command | |
| --- | --- |
| `make` | start everything |
| `make down` | stop (keeps the database) |
| `make clean` / `make fclean` | stop and delete the database and installed packages |
| `make re` | full reset |
| `make test` | backend tests |
| `make k6` / `make throttle` | load test / rate limit test |
| `make help` | all commands |

## Features

| | |
| --- | --- |
| **Accounts** | Sign up with email + password or Google, email code, forgot password, link Google later. Profile: public info, friends-only info, private info, music genres |
| **Track Vote** | Public by default, private rooms only found by invited people. Everyone votes by default, or invited people only, or people at a place during set hours (GPS radius + opening hours). One vote per person and track, counted in a transaction, new order pushed to everyone |
| **Playlist Editor** | Public by default, private for invited people. Everyone edits by default, or invited people only. Each move only changes the moved track's position, the server retries on conflict and its order always wins |
| **Server** | All data in PostgreSQL, the API is the reference |
| **API** | REST + JSON, Swagger reference |
| **App** | Remote control only, backend address configurable in the app, Google sign-in |
| **Security** | See below. Every action logged with platform, device and app version (headers sent by the app on every call) |
| **Load** | k6, 400 simultaneous users, machine specs in [`docs/BACKEND.md`](docs/BACKEND.md) |
| **Quality** | Tests for each layer (below), credentials only in git-ignored `.env` files |
| **Dependencies** | Nothing third-party committed, everything installed by `make` |

## Security

| Threat | Protection |
| --- | --- |
| Brute force (login, codes) | Rate limit (100 requests per minute per client on each API copy, stricter on auth routes), 6-digit codes dead after 5 wrong tries |
| Stolen database | Passwords hashed with Argon2, never stored in clear |
| Session theft | Access token 15 min, refresh token 7 days (separate types), a password reset logs out every device. On the phone: tokens encrypted, only sent to the server that issued them, `http://` refused outside the local network |
| Reading other people's data | Token required on every route except sign-up, login and password reset. Private rooms answer "Room not found" to people not invited, room rules checked on every action, friends-only and private profile fields hidden, user search returns no emails |
| Bad or extra input | Every body validated, unknown fields refused, Prisma queries (no SQL injection) |
| Fake Google sign-in | Id token checked with Google (signature, our client id), refused if the Google email isn't verified. The redirect page only forwards to the app |
| Leaked secrets | `.env` files git-ignored, only the public Google ids are copied into the app |
| Abuse after the fact | Every action logged with user, platform, device, app version |

## Tests

- backend: `make test` (unit, integration, WebSocket)
- app: `cd mobile && npm test` (330 tests, one file per layer)

## Docs

- [`docs/BACKEND.md`](docs/BACKEND.md): API, database, auth, real time, concurrency, logs, load test
- [`docs/FRONTEND.md`](docs/FRONTEND.md): the app, how each feature works (with links to the code), working in the code
- Swagger: `http://localhost:8080/docs`

## License

MIT, see [LICENSE](LICENSE).
