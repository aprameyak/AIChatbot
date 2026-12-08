# AIChatbot

A Next.js chatbot component that wraps the OpenAI API in a ChatGPT-style interface.

## Overview

AIChatbot is a modular chat component built with Next.js, React and TypeScript. It talks to the OpenAI API and can use the Google Gemini API as an alternative backend. Clerk handles authentication, and the component can be dropped into other web applications with minimal configuration.

## Features

- Conversational chat interface backed by OpenAI GPT-4
- Google Gemini integration as an alternative backend
- Clerk authentication with email and social login
- Stateless API route at `/api/chat`, with no server-side session storage
- Material UI components for a responsive layout
- Vercel Analytics for usage tracking

## Tech Stack

- **Language:** TypeScript
- **Framework:** Next.js, React, Material UI
- **Tools:** OpenAI API, Google Gemini API, Clerk, Vercel Analytics, OpenNext for Cloudflare, Wrangler

## Architecture

A Next.js app. `app/page.tsx` renders the chat interface from the components in `app/components`. A stateless route handler at `app/api/chat/route.ts` forwards messages to the model APIs, and `app/middleware.ts` applies Clerk authentication.

## Getting Started

### Prerequisites

- Node.js and npm
- API credentials for OpenAI or Gemini, and a Clerk application

### Installation

```sh
git clone https://github.com/aprameyak/AIChatbot.git
cd AIChatbot
npm install
```

### Usage

Create a `.env.local` file with your model and Clerk credentials. The chat route reads `GEMINI_API_KEY`, and the OpenAI and Clerk SDKs read their keys from the environment.

```sh
npm run dev
```

Open http://localhost:3000. Use `npm run build` for a production build and `npm run lint` to lint.

Live site: https://chatbot.aprameyakannan.com

## License

MIT. See [LICENSE](LICENSE).
