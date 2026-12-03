# HydroSentry Web Wrapper

A lightweight, responsive web wrapper for the hosted HydroSentry application:

**https://hydrosentry-web.vercel.app/**

## Features

- Responsive desktop and mobile layout
- Embedded application view
- Direct-launch link if the hosted site blocks iframe embedding
- Refresh and full-screen controls
- PWA manifest and install prompt
- Small service worker that caches only the wrapper shell

## Deploy with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for GitHub Pages to publish the site.

The published URL will be:

`https://jassijayanith.github.io/HydroSentry-Web-Wrapper/`

## Important notes

- The wrapper does not copy or host the HydroSentry backend.
- The embedded website must allow framing by external origins. If it sends restrictive `X-Frame-Options` or Content Security Policy `frame-ancestors` headers, the browser will block the embedded view. Use **Open site** to launch it directly.
- The service worker caches the wrapper files only. Flood reports, authentication, AI analysis, maps, and photo uploads still require the hosted HydroSentry services and an internet connection.
- Camera and location permissions depend on the browser, HTTPS, and the embedded site's permissions.

## Local preview

Open `index.html` in a browser for a basic preview. For service-worker/PWA testing, serve the folder through a local HTTP server or use GitHub Pages.
