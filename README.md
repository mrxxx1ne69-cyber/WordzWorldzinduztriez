# WordzWorldzinduztriez

A Next.js application with Vercel Web Analytics integrated.

## Features

- **Next.js 16** with App Router
- **TypeScript** for type safety
- **Tailwind CSS v4** for styling
- **Vercel Web Analytics** for tracking visitor metrics
- **ESLint** for code quality

## Getting Started

First, install dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Vercel Analytics

This project includes Vercel Web Analytics, which tracks visitor metrics on your deployed site. The Analytics component is integrated in the root layout (`app/layout.tsx`) following the official Vercel documentation.

To enable analytics on your deployed site:
1. Deploy this project to Vercel
2. Navigate to Analytics in your Vercel dashboard
3. Select your project and click "Enable"

Learn more about [Vercel Analytics](https://vercel.com/docs/analytics).

## Build

To create a production build:

```bash
npm run build
```

## Deploy on Vercel

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new).

Check out the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.