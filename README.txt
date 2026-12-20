BUSINESS 360 - VERCEL DEPLOYMENT

This is a static site package.

Deploy:
1. Extract this ZIP.
2. In Vercel, choose Add New -> Project -> Import Third-Party Git Repository, or use the Vercel CLI from this folder.
3. For a direct static deployment, no build command is required.
4. Set the output directory to . (the project root) if Vercel asks.
5. Deploy.

The dashboard uses Chart.js from a CDN, so an internet connection is needed for charts to load. Dashboard records are stored in the visitor's browser localStorage; they are not shared between users or devices.
