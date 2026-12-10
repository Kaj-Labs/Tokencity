# KAJ Labs

## AI-Powered Web3 Social & Discovery Platform

> **Connect with people. Discover blockchain. Explore what's possible.**

KAJ Labs is developing a global social platform that aims to help people discover, understand, and participate in blockchain and cryptocurrency through communities, creators, educational content, and interactive experiences.

Our mission is to make Web3 accessible to everyone, regardless of technical knowledge. Rather than requiring users to understand blockchain before joining, the platform aims to introduce the technology through their existing interests, from art and gaming to entrepreneurship and technology.

## Project Status

This KAJ Labs platform is a development-stage project. The features below describe the intended product direction, not a verified list of live capabilities. The technical setup is retained from the supplied repository documentation and should be validated against the actual codebase.

## Core Product Features (Planned)

- **Personalized Discovery** — A social feed featuring blockchain projects, creator stories, educational content, and discussions tailored to user interests and experience levels.
- **Communities & Connections** — Interest-based communities where users can ask questions, exchange ideas, follow creators, and collaborate.
- **Interactive Exploration** — Guided simulations and practical learning experiences covering wallets, digital collectibles, blockchain transactions, and community governance.
- **AI Discovery Companion** — Context-aware explanations, personalized recommendations, and guided learning paths that help users navigate Web3 concepts.
- **Growing Digital Identity** — User profiles reflecting interests, learning progress, community participation, and optional digital achievements.
- **Multi-Chain Integration** — Explore support for Ethereum-compatible networks, Solana, and other ecosystems through carefully scoped integrations.
- **Responsive Experience** — A web experience designed for desktop and mobile devices.

## Development Roadmap

| Phase | Proposed scope |
| --- | --- |
| 1 — Foundation | Authentication, user profiles, discovery feed, responsive interface |
| 2 — Social ecosystem | Communities, creator publishing, following, messaging, moderation |
| 3 — AI & education | AI companion, personalized discovery, guided lessons and simulations |
| 4 — Web3 integrations | Optional wallet connections, digital achievements, multi-chain exploration |
| 5 — Ecosystem growth | Creator tools, community events, project partnerships and internationalization |

## Security & Privacy Goals

- Make wallet connections optional for core social and educational features.
- Clearly distinguish simulated activities from real blockchain transactions.
- Require explicit user approval for any transaction or signature.
- Never request or store wallet recovery phrases or private keys.
- Protect personal data, provide moderation controls, and review integrations before production release.

## Technology Stack

The following stack is documented in the supplied README; versions and compatibility have not been independently verified.

[![React](https://img.shields.io/badge/React-16.13.1-61dafb?logo=react)](#)
[![Node.js](https://img.shields.io/badge/Node.js-Express-43853d?logo=node.js)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9-blue?logo=typescript)](#)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb)](#)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8.1-black?logo=socket.io)](#)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.1.3-purple?logo=bootstrap)](#)
[![Styled Components](https://img.shields.io/badge/Styled_Components-5.1.1-DB7093?logo=styled-components)](#)
[![Axios](https://img.shields.io/badge/Axios-1.4.0-5A29E4?logo=axios)](#)


## Quick Start

```bash
git clone <git-repository-url>
cd <repository-directory>

# Install root dependencies
npm install

# Install client dependencies from the project root
npm install --prefix client

# Start
npm start
```

Run these commands from the project root. `npm start` launches the API and client together; `npm run build` builds the client for production. Dependency installation does not start the server.

On Windows PowerShell, use `npm.cmd` in place of `npm` if execution policy blocks `npm.ps1` (for example, `npm.cmd start`). You do not need to change PowerShell's execution policy.

If npm reports `UNABLE_TO_VERIFY_LEAF_SIGNATURE` on Windows, Node 24.6 or newer can use the Windows certificate trust store. In the same PowerShell session, run `$env:NODE_USE_SYSTEM_CA = '1'` before installing dependencies. Keep certificate verification enabled.

---

## Config

- **JWT issuance** – `POST /api/auth` in `controllers/auth.js` signs a JWT with `config.JWT_SECRET_KEY` (see `SESSION_EXPIRES_IN`). The documented payload contains `user.id`. Avoid including sensitive information in JWT claims.
- **Client storage** – Tokens are pushed into Axios’ default headers via `client/src/helpers/setAuthToken.js`. The existing authentication flow can restore a token and call `setAuthToken(token)` on boot. Review token storage and XSS risks before production deployment.
- **Protected routes** – `middleware/auth.js` expects the token in the `x-auth-token` header and injects `req.user`. Use the middleware on any route that needs authenticated identity.

## Contributing Guidelines

### Pre-PR Checklist

- [ ] Branch is updated with `main`  
- [ ] No linting errors
- [ ] No stray console logs or unused variables  
- [ ] UI changes tested on desktop and mobile  
- [ ] Added documentation or comments where needed  
- [ ] Any new `.env` variables are documented  

### Pull Request Rules
- Use clear PR titles:
  - `feat: add community discovery feed`
- PR description must include:
  - What changed  
  - Why it changed  
  - How to test  
  - Screenshots for UI updates  
- Tag related issues/tasks.

## Confidentiality & Licensing

The supplied repository documentation identifies the original repository as proprietary to **0G AI**. This README adaptation does not transfer ownership or grant permission to reuse or redistribute the underlying code. Confirm the applicable rights and licensing terms before publishing or distributing the adapted repository.
