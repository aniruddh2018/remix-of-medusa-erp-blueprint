# MedikaRP ERP

MedikaRP is an open-source pharmacy and ERP management application built with Vite, React, TypeScript, shadcn-ui, and Supabase.

## Local development

Requirements:

- Node.js
- npm

```sh
npm install
npm run dev
```

Create a production build with:

```sh
npm run build
```

## Environment configuration

The repository does not contain production credential values. Copy `.env.example` to `.env` locally and provide your own values. Never commit `.env` or `.env.*` files.

Deployments should use environment-specific hosting settings and Supabase secrets. Supabase Edge Functions can be configured with:

```sh
supabase secrets set \
  FIREWORKS_API_KEY=... \
  TWILIO_ACCOUNT_SID=... \
  TWILIO_AUTH_TOKEN=... \
  AWS_REGION=... \
  AWS_ACCESS_KEY_ID=... \
  AWS_SECRET_ACCESS_KEY=...
```

Each maintainer or deployer can use a separate Supabase project and separate provider credentials. Existing local `.env` values remain local and are not used by the codebase as repository defaults.

## Technologies

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS
- Supabase

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
