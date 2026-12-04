# TECHLink - Social App (Angular)

A social network front end built with Angular 21 and Tailwind CSS 4, on top of the public Route Posts API. Users can register, sign in, browse a feed, create posts, comment, view profiles, and manage notifications and settings.

**Live demo:** https://social-app-five-peach.vercel.app/

## Tech
- Angular 21 (standalone components, lazy-loaded routes)
- TypeScript
- Tailwind CSS 4 + Flowbite
- RxJS, HttpClient with a token interceptor
- Vitest for unit tests
- Deployed on Vercel

## Features
- **Auth:** login and register, route guards, token attached to every request by an HTTP interceptor
- **Feed:** post list, create post, post detail page with comments
- **Profiles:** own profile and other users' profiles
- **Notifications:** dedicated notifications page
- **Settings:** account settings page
- **Routing:** lazy-loaded routes, auth and main layouts, 404 page

## Run locally
npm install
npm start
npm run build

## What I built
I built the front end: routing and layouts, the auth flow with guards and an interceptor, typed services and models, and the feature screens. The backend is a public training API, not mine.
