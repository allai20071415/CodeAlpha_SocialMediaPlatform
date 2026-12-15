# CodeAlpha_SocialMediaPlatform

**Murmur** is a mini social media app with profiles, posts, comments, likes and follows. It is Task 2 of the CodeAlpha Full Stack Development internship.

## Features

| Requirement | How it works |
|---|---|
| User profiles | Display name, bio, follower/following counts, post history. Edit your own profile. Click the counts to see who follows whom |
| Posts and comments | 500-character posts, 300-character comments, `@mentions` link to profiles. Authors can delete their posts. Comments can be deleted by their author or the post's author |
| Like system | Like/unlike toggle with live counts |
| Follow system | Follow/unfollow from profiles or the suggestions panel. Your Home feed shows you and the people you follow; Explore shows everyone |
| Extras | People search, "Who to follow" suggestions, feed pagination, hash-based routing (shareable links to profiles and posts) |
| Auth | Register/login, bcrypt-hashed passwords, JWT sessions, rate-limited login, ownership checks on every write |

## Run it

```bash
npm install
cp .env.example .env     # set JWT_SECRET
npm start
```

Open http://localhost:3000, create two accounts (the second in an incognito window), follow each other and try posting, liking and commenting.

## API summary

```
POST /api/register, /api/login          GET/PATCH /api/me
GET  /api/feed?scope=home|explore&before=<ts>
POST /api/posts                         GET/DELETE /api/posts/:id
POST /api/posts/:id/like                POST /api/posts/:id/comments
DELETE /api/comments/:id
GET  /api/users?q=                      GET /api/users/:username
GET  /api/users/:username/connections?type=followers|following
POST /api/users/:username/follow        (toggle)
```

## Data model (JSON file in `data/`)

`users`, `posts (userId)`, `comments (postId, userId)`, `likes (postId, userId)`, `follows (followerId, followeeId)`.

## Known limits (good talking points for your video)

- Data lives in a JSON file for simplicity. For production, use PostgreSQL or MongoDB with indexes on the follow and like tables.
- There are no image uploads or notifications yet. Both are natural next steps (multer for images, Socket.io for live notifications).
- The feed is chronological, with no ranking algorithm.

## Submission checklist (CodeAlpha)

1. Push this folder to GitHub as `CodeAlpha_SocialMediaPlatform`.
2. Record a short demo video (two accounts: follow, post, like, comment, profile edit).
3. Post the video on LinkedIn with the repo link, tagging @CodeAlpha.
4. Submit through the form in your WhatsApp group.
