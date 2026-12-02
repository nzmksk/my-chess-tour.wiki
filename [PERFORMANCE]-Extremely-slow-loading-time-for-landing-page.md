# Background
- Landing page (www.mychesstour.com/landing) is extremely slow to load (especially from mychesstour.com), taking about 10s to be rendered.
- `LandingPage` is a server component that awaits `getIssueProgress()` before returning any HTML
- Two GitHub Search API calls must both resolve before the user sees anything
> [!TIP]
> An ideal page load time is between 0-2 seconds, but 3 seconds is also considered to be an acceptable score.
> Anything above 3 seconds increases the likelihood of visitors leaving your site.

# Suggestions
## Remove Redirect Chain (✅)
- Visiting mychesstour.com involves 2 sequential redirects before any HTML is served:
  1. mychesstour.com → www.mychesstour.com (Netlify DNS)
  2. www.mychesstour.com → www.mychesstour.com/landing (next.config.ts)
- Each 301 costs a full round-trip (~100–300ms each).

## Loading Skeletons (✅)
- Reduced perceived wait time
- Lower bounce rates and higher engagement
- Improve layout stability
- Contextual awareness

## In-Memory Cache (✅)
- Progress bar doesn't progress much after an issue is resolved, so it's much better to cache the response for a longer period (in this case, it's cached for 6 hours)
- Reduce the number of GitHub API calls

## Suspense Streaming (✅)
- Extract the progress bar into its own async server component and wrap it in `<Suspense>`
```ts
// app/landing/page.tsx
import { Suspense } from "react";

export default function LandingPage() {
  return (
    <main ...>
      {/* Static content renders instantly */}
      <section>...</section>

      {/* Progress bar streams in when GitHub API responds */}
      <Suspense fallback={<ProgressSkeleton />}>
        <BuildProgress />
      </Suspense>
    </main>
  );
}

// Separate async component — only this part is delayed
async function BuildProgress() {
  const percentage = await getIssueProgress();
  return <footer>...progress bar JSX...</footer>;
}
```

## `next/font` Instead of CSS `@import` (✅)
- `globals.css` was using
```css
@import url("https://fonts.googleapis.com/css2?family=Cinzel...&family=Lato...&display=swap");
```
> [!WARNING]
> This is a render-blocking external request. Switch to [next/font/google](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) in `app/layout.tsx`
```ts
import { Cinzel, Lato } from "next/font/google";

const cinzel = Cinzel({ subsets: ["latin"], variable: "--font-cinzel" });
const lato = Lato({ subsets: ["latin"], weight: ["300", "400"], variable: "--font-lato" });
```
- Next.js will self-host the font files, add preload link hints, and use font-display: swap automatically — no external DNS lookup required

## Error Fallback (✅)
- `getIssueProgress()` in `lib/github.ts` has no error handling
- If the GitHub API is rate-limited or unreachable, the entire landing page hangs or throws. Add a try/catch:
```ts
export async function getIssueProgress(): Promise<number> {
  try {
    // ...existing fetch logic
    return percentage;
  } catch {
    return 0; // show empty bar rather than blocking/crashing
  }
}
```

## GraphQL Single Query
- `getIssueProgress()` currently fires two parallel REST search queries
- GitHub's GraphQL API can return both counts in a single request:
```gql
query {
  open: search(query: "repo:nzmksk/my-chess-tour type:issue state:open", type: ISSUE) { issueCount }
  closed: search(query: "repo:nzmksk/my-chess-tour type:issue state:closed", type: ISSUE) { issueCount }
}
```
- This halves the network round-trips and is simpler to cache

# Resolution
- After implementing suggestions marked with ✅, the loading time for landing page has significantly reduced to 3-4s
- There are still some areas that can be optimized, but this can be considered as a small win

## Things to Look Out For
- Location of the servers are hosted (✅ see below)

## Server Location (✅)
- The remaining delay came from where the servers were, not from the page itself. Our users are in Malaysia, but:
  - the database was in **Sydney**
  - the app ran on Netlify's free plan, whose functions only run in **us-east-2 (Ohio)**
- So every request crossed the Pacific at least once, and every database query made the Ohio ↔ Sydney round trip again
- Two moves fixed this:
  1. Database migrated from Sydney to **Singapore** (#793)
  2. Deployment moved from Netlify (Ohio) to **Cloudflare Workers (Singapore)** (#795, ADR 0030). Smart Placement runs the Worker next to the database
- The app server and the database now sit in the same region, close to our users

# Result
- The main page now loads in **~300 ms**, down from ~10s originally and 3-4s after the first round of fixes
- This is well inside the ideal 0-2s range