![image info](https://bundui-images.netlify.app/templates/waitly/02.png)

## Download

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Build for Production

To build the static site for GitHub Pages:

```bash
npm run build
# or
yarn build
# or
pnpm build
```

This will generate a static export in the `out/` directory.

## Deploy to GitHub Pages

This project is configured to automatically deploy to GitHub Pages via GitHub Actions.

### Automatic Deployment (Recommended)

1. Go to your repository settings on GitHub
2. Navigate to **Pages** under **Settings**
3. Under **Source**, select **GitHub Actions**
4. Push your changes to the `main` branch
5. GitHub Actions will automatically build and deploy your site

Your site will be available at `https://[your-username].github.io/[repository-name]/`

### Manual Deployment

If you prefer to deploy manually:

```bash
# Build the static site
npm run build

# The static files will be in the ./out directory
# Commit and push the out directory to the gh-pages branch
```

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!
