Request lifecycle
* The frontend sends a chat request to the backend API.
* The server decides whether the request belongs to the guest or authenticated flow.
* Authenticated requests are scoped to the current user.
* The backend calls an OpenAI-compatible AI service.
* The response streams back to the client incrementally.
* The frontend renders incoming chunks in real time.

.
├── .agents/
├── .env.example
├── .gitignore
├── .npmrc
├── .replit
├── .replitignore
├── README.md
├── artifacts/
│   ├── api-server/
│   ├── hotel-chatbot/
│   └── mockup-sandbox/
├── lib/
│   ├── api-spec/
│   ├── api-client-react/
│   ├── api-zod/
│   ├── db/
│   ├── integrations/
│   ├── integrations-openai-ai-react/
│   ├── integrations-openai-ai-server/
│   └── replit-auth-web/
├── scripts/
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
├── replit.md
├── seed-resort-netlify-package.zip
├── seed-resort-netlify-site.zip
├── pnpm-lock.yaml
└── .package-lock.json

