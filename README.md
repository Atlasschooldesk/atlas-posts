# ATLAS posts

The videos and pictures that are about to go out on ATLAS's Instagram and TikTok, and the small
step that books them on Buffer. ATLAS is a free school desk for students: https://atlasschooldesk.com

- `pub/` holds each file until its post has gone out, at
  `https://atlasschooldesk.github.io/atlas-posts/pub/<name>`. Buffer fetches it from there.
- `.github/workflows/relay.yml` books a post on Buffer, reads what's booked and the comments,
  answers a comment on ATLAS's own posts, or takes down a booked post that hasn't gone out. Only people who can write to this repository can start it,
  and its key stays in the repository's secrets.

Everything here is about to be public on Instagram and TikTok anyway. Nothing else lives here.
