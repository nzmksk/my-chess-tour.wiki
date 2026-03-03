# Background
- Landing page (www.mychesstour.com/landing) is extremely slow to load (especially from mychesstour.com), taking about 10s to be rendered.
> [!TIP]
> An ideal page load time is between 0-2 seconds, but 3 seconds is also considered to be an acceptable score.
> Anything above 3 seconds increases the likelihood of visitors leaving your site.

# Suggestions
## Remove Redirect Chain
- Visiting mychesstour.com involves 2 sequential redirects before any HTML is served:
  1. mychesstour.com → www.mychesstour.com (Netlify DNS)
  2. www.mychesstour.com → www.mychesstour.com/landing (next.config.ts)
- Each 301 costs a full round-trip (~100–300ms each).

## Loading Skeletons
- 