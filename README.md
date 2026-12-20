<h1 align="center">Ali Hassan · Developer Portfolio</h1>

<p align="center">A scroll-driven portfolio for full-stack engineering, document intelligence, and AI agents.</p>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;React 19 &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;TypeScript &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/threejs/threejs-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;Three.js &nbsp;·&nbsp; <img src="https://cdn.simpleicons.org/gsap/62BB12" alt="" width="19" height="19" align="absmiddle">&nbsp;GSAP &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vite/vite-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;Vite 6
</p>

<p align="center"><a href="https://alihassan96.vercel.app/">View website</a> &nbsp;·&nbsp; <a href="#local-setup">Local setup</a> &nbsp;·&nbsp; <a href="#source-guide">Source guide</a></p>

<p align="center">
  <img src="ali-hassan-_-portfolio/src/assets/ai/knowledge-hub.jpg" width="31%" alt="Enterprise Knowledge Hub">
  <img src="ali-hassan-_-portfolio/src/assets/ai/filinglens.jpg" width="31%" alt="FilingLens">
  <img src="ali-hassan-_-portfolio/src/assets/ai/mapleads.jpg" width="31%" alt="MapLeads">
</p>

## One page, shareable sections

Visitors can open [AI demos](https://alihassan96.vercel.app/ai), [client work](https://alihassan96.vercel.app/work), or the [technology stack](https://alihassan96.vercel.app/stack) directly. The page keeps its URL in step with the visible section and handles back and forward navigation.

- **3D avatar.** A lazy-loaded React Three Fiber scene follows scroll progress through the layout. The stage checks WebGL support before rendering.
- **AI demonstrations.** The project data pairs document search and automation examples with video walkthroughs or still images.
- **Skills.** The stack section observes when it enters the viewport and passes that state to the 3D scene.
- **Contact.** Visitors can use the email and social links in the profile data.

## Local setup

From the repository root, use Node.js 22 and npm.

```bash
cd ali-hassan-_-portfolio
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000) or the address printed by Vite. Run `npm run lint` for TypeScript checks and `npm run build` for a production build.

**Try it locally.** Load `/ai` directly, scroll to Work, select another section from the navigation, and use the browser’s Back button. Check the media on a narrow screen as well.

## Source guide

| File | What to look for |
| --- | --- |
| [`src/data/portfolio.ts`](ali-hassan-_-portfolio/src/data/portfolio.ts) | Profile, navigation, featured projects, stack, and external links. |
| [`src/lib/useSectionRoutes.ts`](ali-hassan-_-portfolio/src/lib/useSectionRoutes.ts) | Path handling, scroll restoration, and browser history. |
| [`src/components/AvatarStage.tsx`](ali-hassan-_-portfolio/src/components/AvatarStage.tsx) | WebGL checks, scene loading, and GSAP timelines. |
| [`src/components/three/Avatar.tsx`](ali-hassan-_-portfolio/src/components/three/Avatar.tsx) | Avatar geometry, materials, and frame updates. |
| [`src/components/AiWork.tsx`](ali-hassan-_-portfolio/src/components/AiWork.tsx) | AI project cards and media playback. |
| [`src/components/TechStack.tsx`](ali-hassan-_-portfolio/src/components/TechStack.tsx) | Visibility tracking and the skills display. |

## Updating the portfolio

Work inside [`ali-hassan-_-portfolio/`](ali-hassan-_-portfolio/). Add posters to [the AI asset folder](ali-hassan-_-portfolio/src/assets/ai/) and walkthroughs to [the video folder](ali-hassan-_-portfolio/public/videos/). Reference a public video as `/videos/filename.mp4` in the project data. Keep the hosting fallback for section URLs so a refresh on `/work` still reaches the app.
