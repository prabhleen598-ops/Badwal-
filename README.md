# Badwal-
Ps
# Instagram-like Starter (Next.js + NestJS + Prisma) — Full Scaffold

This document contains the full scaffold (README + all project files) for the Instagram-like starter app described previously. Save this file as `Instagram-starter.md` and convert to PDF using one of the methods below.

---

## README.md

# Instagram-like Starter (Next.js + NestJS + Prisma)

Minimal starter scaffold for an Instagram-like web app:
- Frontend: Next.js (TypeScript)
- Backend: NestJS-style (TypeScript) using Prisma
- DB: PostgreSQL
- Cache & queue: Redis (BullMQ ready)
- Local S3: MinIO
- Media upload: presigned S3 PUT URLs

Quick start (Docker)
1. Copy `.env.example` → `.env` and adjust values.
2. Run: `docker-compose up --build`
3. In a new terminal:
   - Backend migrate:
     - docker exec -it instagram-backend npm run prisma:migrate
   - Or run locally with Node after installing deps.

What’s included:
- /frontend — Next.js app (pages: /, /auth/register, /auth/login, /upload)
- /backend — NestJS-like Express app skeleton (auth, posts)
- docker-compose.yml — Postgres, Redis, MinIO, backend, frontend
- prisma/schema.prisma — DB models

Notes:
- For production use AWS S3: set AWS_* env vars and remove MinIO settings.
- This is a scaffold: authentication uses JWT, not cookies; improve for production (refresh tokens, secure cookies).
- Add tests, input validation, filetype checking, moderation, rate-limits before public release.

If you want, I can:
- Push this scaffold to a GitHub repo you provide.
- Extend with likes/comments, profile pages, and admin moderation UI.
- Add OAuth (Google/Facebook) and refresh tokens.

---

## docker-compose.yml

```yaml
version: "3.8"
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-postgres}
      POSTGRES_DB: ${POSTGRES_DB:-instagram}
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  minio:
    image: minio/minio:RELEASE.2023-08-24T00-06-16Z
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${MINIO_ROOT_USER:-minioadmin}
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD:-minioadmin}
    volumes:
      - miniodata:/data
    ports:
      - "9000:9000" # S3 API
      - "9001:9001" # console

  backend:
    build:
      context: ./backend
    env_file:
      - .env
    depends_on:
      - postgres
      - redis
      - minio
    ports:
      - "4000:4000"
    volumes:
      - ./backend:/usr/src/app
    command: npm run start:dev

  frontend:
    build:
      context: ./frontend
    env_file:
      - .env
    depends_on:
      - backend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/usr/src/app
    command: npm run dev

volumes:
  pgdata:
  miniodata:
```

---

## .env.example

```env
# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=instagram
DATABASE_URL="postgresql://postgres:postgres@postgres:5432/instagram?schema=public"

# JWT
JWT_SECRET=changeme_jwt_secret
JWT_EXPIRES_IN=3600s

# MinIO (local S3)
MINIO_ENDPOINT=minio:9000
MINIO_REGION=us-east-1
MINIO_BUCKET=instagram
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin
S3_FORCE_PATH_STYLE=true

# AWS (if using AWS S3 in production, set these instead)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
S3_BUCKET=

# Redis
REDIS_URL=redis://redis:6379

# App
FRONTEND_URL=http://localhost:3000
BACKEND_URL=http://localhost:4000
```

---

## prisma/schema.prisma

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id         Int      @id @default(autoincrement())
  username   String   @unique
  email      String   @unique
  password   String
  displayName String?
  bio        String?
  avatarUrl  String?
  createdAt  DateTime @default(now())

  posts      Post[]
  likes      Like[]
  followers  Follow[] @relation("followee")
  following  Follow[] @relation("follower")
}

model Post {
  id        Int      @id @default(autoincrement())
  user      User     @relation(fields: [userId], references: [id])
  userId    Int
  caption   String?
  createdAt DateTime @default(now())
  media     Media[]
  likes     Like[]
}

model Media {
  id        Int    @id @default(autoincrement())
  post      Post   @relation(fields: [postId], references: [id])
  postId    Int
  url       String
  mime      String
  width     Int?
  height    Int?
  duration  Int?
  createdAt DateTime @default(now())
}

model Like {
  id      Int   @id @default(autoincrement())
  user    User  @relation(fields: [userId], references: [id])
  userId  Int
  post    Post  @relation(fields: [postId], references: [id])
  postId  Int
  createdAt DateTime @default(now())

  @@unique([userId, postId])
}

model Follow {
  id         Int   @id @default(autoincrement())
  follower   User  @relation("follower", fields: [followerId], references: [id])
  followerId Int
  followee   User  @relation("followee", fields: [followeeId], references: [id])
  followeeId Int
  createdAt  DateTime @default(now())

  @@unique([followerId, followeeId])
}
```

---

## backend/Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

EXPOSE 4000
CMD ["node", "dist/main.js"]
```

---

## backend/package.json

```json
{
  "name": "instagram-backend-stub",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "start": "node dist/main.js",
    "start:dev": "ts-node-dev --respawn --transpile-only src/main.ts",
    "build": "tsc -p tsconfig.build.json",
    "prisma:migrate": "prisma migrate dev --name init --preview-feature",
    "prisma:generate": "prisma generate"
  },
  "dependencies": {
    "@aws-sdk/client-s3": "^3.0.0",
    "@aws-sdk/s3-request-presigner": "^3.0.0",
    "@prisma/client": "^4.0.0",
    "bcrypt": "^5.0.1",
    "body-parser": "^1.19.0",
    "dotenv": "^16.0.0",
    "express": "^4.17.1",
    "jsonwebtoken": "^8.5.1",
    "prisma": "^4.0.0"
  },
  "devDependencies": {
    "ts-node-dev": "^2.0.0",
    "typescript": "^4.9.0"
  }
}
```

---

## backend/tsconfig.build.json

```json
{
  "compilerOptions": {
    "module": "CommonJS",
    "declaration": false,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "target": "ES2020",
    "sourceMap": true,
    "outDir": "dist",
    "skipLibCheck": true
  },
  "include": ["src/**/*"]
}
```

---

## backend/src/main.ts

```ts
import express from "express";
import bodyParser from "body-parser";
import dotenv from "dotenv";
import { authRouter } from "./auth/auth.controller";
import { postsRouter } from "./posts/posts.controller";
import { PrismaClient } from "@prisma/client";

dotenv.config();

const app = express();
app.use(bodyParser.json());

export const prisma = new PrismaClient();

app.use("/auth", authRouter);
app.use("/posts", postsRouter);

// health
app.get("/health", (_req, res) => res.json({ ok: true }));

const port = process.env.PORT || 4000;
app.listen(+port, () => {
  console.log(`Backend listening on ${port}`);
});
```

---

## backend/src/utils/jwt.ts

```ts
import jwt from "jsonwebtoken";
const SECRET = process.env.JWT_SECRET || "changeme_jwt_secret";

export function signToken(payload: object, expiresIn = process.env.JWT_EXPIRES_IN || "1h") {
  return jwt.sign(payload, SECRET, { expiresIn });
}

export function verifyToken(token: string) {
  try {
    return jwt.verify(token, SECRET) as any;
  } catch (err) {
    return null;
  }
}
```

---

## backend/src/auth/auth.controller.ts

```ts
import express from "express";
import bcrypt from "bcrypt";
import { prisma } from "../main";
import { signToken, verifyToken } from "../utils/jwt";

export const authRouter = express.Router();

// Register
authRouter.post("/register", async (req, res) => {
  const { username, email, password } = req.body;
  if (!username || !email || !password) return res.status(400).json({ error: "Missing fields" });
  const existing = await prisma.user.findFirst({ where: { OR: [{ email }, { username }] } });
  if (existing) return res.status(400).json({ error: "User already exists" });
  const hash = await bcrypt.hash(password, 10);
  const user = await prisma.user.create({
    data: { username, email, password: hash }
  });
  const token = signToken({ userId: user.id });
  res.json({ token, user: { id: user.id, username: user.username, email: user.email } });
});

// Login
authRouter.post("/login", async (req, res) => {
  const { emailOrUsername, password } = req.body;
  if (!emailOrUsername || !password) return res.status(400).json({ error: "Missing fields" });
  const user = await prisma.user.findFirst({
    where: { OR: [{ email: emailOrUsername }, { username: emailOrUsername }] }
  });
  if (!user) return res.status(401).json({ error: "Invalid credentials" });
  const ok = await bcrypt.compare(password, user.password);
  if (!ok) return res.status(401).json({ error: "Invalid credentials" });
  const token = signToken({ userId: user.id });
  res.json({ token, user: { id: user.id, username: user.username, email: user.email } });
});

// simple "me" endpoint
authRouter.get("/me", async (req, res) => {
  const auth = req.headers.authorization?.split(" ")[1];
  if (!auth) return res.status(401).json({ error: "missing token" });
  const payload = verifyToken(auth);
  if (!payload) return res.status(401).json({ error: "invalid token" });
  const user = await prisma.user.findUnique({ where: { id: payload.userId } });
  if (!user) return res.status(404).json({ error: "not found" });
  res.json({ user: { id: user.id, username: user.username, email: user.email } });
});
```

---

## backend/src/posts/posts.controller.ts

```ts
import express from "express";
import { prisma } from "../main";
import { verifyToken } from "../utils/jwt";
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

export const postsRouter = express.Router();

// Helper to create S3 client either for MinIO or AWS
function createS3Client() {
  const endpoint = process.env.MINIO_ENDPOINT;
  if (endpoint) {
    // using @aws-sdk/client-s3 with MinIO via endpoint override
    return new S3Client({
      region: process.env.MINIO_REGION || "us-east-1",
      endpoint: `http://${process.env.MINIO_ENDPOINT}`,
      forcePathStyle: process.env.S3_FORCE_PATH_STYLE === "true",
      credentials: {
        accessKeyId: process.env.MINIO_ROOT_USER || process.env.AWS_ACCESS_KEY_ID || "",
        secretAccessKey: process.env.MINIO_ROOT_PASSWORD || process.env.AWS_SECRET_ACCESS_KEY || ""
      }
    });
  }
  // Fallback to AWS SDK default (for production)
  return new S3Client({ region: process.env.AWS_REGION });
}

// Create post: returns presigned URLs for client upload
postsRouter.post("/", async (req, res) => {
  const token = req.headers.authorization?.split(" ")[1];
  const payload = token ? verifyToken(token) : null;
  if (!payload) return res.status(401).json({ error: "unauthorized" });

  const { caption, files } = req.body;
  // files: [{ key: "uploads/abc.jpg", mime: "image/jpeg" }, ...]
  if (!files || !Array.isArray(files) || files.length === 0) {
    return res.status(400).json({ error: "No files provided" });
  }

  // create post metadata
  const post = await prisma.post.create({
    data: { userId: payload.userId, caption }
  });

  const s3 = createS3Client();
  const bucket = process.env.S3_BUCKET || process.env.MINIO_BUCKET;
  const signedUrls = [];

  for (const f of files) {
    const key = f.key || `uploads/${Date.now()}-${Math.random().toString(36).slice(2,8)}`;
    // create a media db record with placeholder URL (update after upload)
    await prisma.media.create({
      data: { postId: post.id, url: key, mime: f.mime || "application/octet-stream" }
    });

    const command = new PutObjectCommand({
      Bucket: bucket,
      Key: key,
      ContentType: f.mime || "application/octet-stream"
    });

    const signed = await getSignedUrl(s3, command, { expiresIn: 60 * 10 }); // 10min
    signedUrls.push({ key, url: signed });
  }

  res.json({ postId: post.id, uploads: signedUrls });
});

// Notify backend upload complete: update media URLs to S3 public URL
postsRouter.post("/uploads/complete", async (req, res) => {
  const token = req.headers.authorization?.split(" ")[1];
  const payload = token ? verifyToken(token) : null;
  if (!payload) return res.status(401).json({ error: "unauthorized" });

  const { postId, keys } = req.body;
  if (!postId || !keys || !Array.isArray(keys)) return res.status(400).json({ error: "bad request" });

  const bucket = process.env.S3_BUCKET || process.env.MINIO_BUCKET;
  const endpoint = process.env.MINIO_ENDPOINT ? `http://${process.env.MINIO_ENDPOINT}` : undefined;

  // update media url to full S3/MinIO URL
  for (const key of keys) {
    const fullUrl = endpoint ? `${endpoint}/${bucket}/${key}` : `https://${bucket}.s3.${process.env.AWS_REGION}.amazonaws.com/${key}`;
    await prisma.media.updateMany({ where: { postId: postId, url: key }, data: { url: fullUrl } });
  }

  res.json({ ok: true });
});

// Simple feed: latest posts
postsRouter.get("/feed", async (req, res) => {
  const { cursor, limit = 20 } = req.query;
  const posts = await prisma.post.findMany({
    take: +limit,
    orderBy: { createdAt: "desc" },
    include: { media: true, user: true }
  });
  res.json({ data: posts });
});
```

---

## backend/README.md

```md
Backend notes:
- After starting containers, run: `docker exec -it <backend-container> npm run prisma:generate && npm run prisma:migrate`
- Example create post request body:
  {
    "caption": "Hello",
    "files": [{"key":"uploads/photo1.jpg","mime":"image/jpeg"}]
  }
- The endpoint creates DB metadata and returns presigned URLs for direct PUT to S3/MinIO.
```

---

## frontend/package.json

```json
{
  "name": "instagram-frontend-stub",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start -p 3000"
  },
  "dependencies": {
    "axios": "^1.4.0",
    "next": "13.4.4",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  }
}
```

---

## frontend/next.config.js

```js
module.exports = {
  reactStrictMode: true,
};
```

---

## frontend/pages/_app.tsx

```tsx
import "../styles.css";
import type { AppProps } from "next/app";

export default function MyApp({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />;
}
```

---

## frontend/pages/index.tsx

```tsx
import React, { useEffect, useState } from "react";
import axios from "axios";
import Link from "next/link";

export default function FeedPage() {
  const [posts, setPosts] = useState<any[]>([]);

  useEffect(() => {
    async function load() {
      const res = await axios.get(`${process.env.NEXT_PUBLIC_BACKEND_URL || "http://localhost:4000"}/posts/feed`);
      setPosts(res.data.data || []);
    }
    load();
  }, []);

  return (
    <div style={{ padding: 20 }}>
      <h1>Feed</h1>
      <Link href="/upload"><a>Upload</a></Link> | <Link href="/auth/login"><a>Login</a></Link>
      <div style={{ marginTop: 20 }}>
        {posts.map(p => (
          <div key={p.id} style={{ border: "1px solid #ddd", padding: 12, marginBottom: 12 }}>
            <div><strong>{p.user.username}</strong> · {new Date(p.createdAt).toLocaleString()}</div>
            <div>{p.caption}</div>
            <div style={{ display: "flex", gap: 8, marginTop: 8 }}>
              {p.media.map((m:any) => (
                <img key={m.id} src={m.url.startsWith("http") ? m.url : `http://localhost:9000/${process.env.NEXT_PUBLIC_MINIO_BUCKET || "instagram"}/${m.url}`} style={{ width: 200, height: "auto" }} />
              ))}
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## frontend/pages/auth/register.tsx

```tsx
import React, { useState } from "react";
import axios from "axios";
import { useRouter } from "next/router";

export default function Register() {
  const [form, setForm] = useState({ username: "", email: "", password: "" });
  const router = useRouter();

  async function submit(e:any) {
    e.preventDefault();
    const res = await axios.post(`${process.env.NEXT_PUBLIC_BACKEND_URL || "http://localhost:4000"}/auth/register`, form);
    localStorage.setItem("token", res.data.token);
    router.push("/");
  }

  return (
    <div style={{ padding: 20 }}>
      <h1>Register</h1>
      <form onSubmit={submit}>
        <input placeholder="username" value={form.username} onChange={e => setForm({ ...form, username: e.target.value })} /><br/>
        <input placeholder="email" value={form.email} onChange={e => setForm({ ...form, email: e.target.value })} /><br/>
        <input placeholder="password" type="password" value={form.password} onChange={e => setForm({ ...form, password: e.target.value })} /><br/>
        <button type="submit">Register</button>
      </form>
    </div>
  );
}
```

---

## frontend/pages/auth/login.tsx

```tsx
import React, { useState } from "react";
import axios from "axios";
import { useRouter } from "next/router";

export default function Login() {
  const [form, setForm] = useState({ emailOrUsername: "", password: "" });
  const router = useRouter();

  async function submit(e:any) {
    e.preventDefault();
    const res = await axios.post(`${process.env.NEXT_PUBLIC_BACKEND_URL || "http://localhost:4000"}/auth/login`, form);
    localStorage.setItem("token", res.data.token);
    router.push("/");
  }

  return (
    <div style={{ padding: 20 }}>
      <h1>Login</h1>
      <form onSubmit={submit}>
        <input placeholder="email or username" value={form.emailOrUsername} onChange={e => setForm({ ...form, emailOrUsername: e.target.value })} /><br/>
        <input placeholder="password" type="password" value={form.password} onChange={e => setForm({ ...form, password: e.target.value })} /><br/>
        <button type="submit">Login</button>
      </form>
    </div>
  );
}
```

---

## frontend/components/UploadForm.tsx

```tsx
import React, { useState } from "react";
import axios from "axios";

export default function UploadForm() {
  const [files, setFiles] = useState<FileList | null>(null);
  const [caption, setCaption] = useState("");
  const token = typeof window !== "undefined" ? localStorage.getItem("token") : null;
  const BACKEND = process.env.NEXT_PUBLIC_BACKEND_URL || "http://localhost:4000";

  async function submit(e:any) {
    e.preventDefault();
    if (!files || files.length === 0) return alert("Select files");
    // Prepare file metadata
    const fileMetas = Array.from(files).map(f => ({
      key: `uploads/${Date.now()}-${f.name}`,
      mime: f.type
    }));
    // Create post and get presigned URLs
    const res = await axios.post(`${BACKEND}/posts`, { caption, files: fileMetas }, { headers: { Authorization: `Bearer ${token}` } });
    const uploads = res.data.uploads;

    // PUT each file
    for (let i = 0; i < uploads.length; i++) {
      const signed = uploads[i].url;
      const file = files[i];
      await fetch(signed, { method: "PUT", headers: { "Content-Type": file.type }, body: file });
    }

    // Notify backend uploads complete
    const keys = uploads.map((u:any) => u.key);
    await axios.post(`${BACKEND}/posts/uploads/complete`, { postId: res.data.postId, keys }, { headers: { Authorization: `Bearer ${token}` } });
    alert("Uploaded");
  }

  return (
    <form onSubmit={submit} style={{ padding: 20 }}>
      <input type="file" multiple onChange={e => setFiles(e.target.files)} /><br/>
      <input placeholder="Caption" value={caption} onChange={e => setCaption(e.target.value)} /><br/>
      <button type="submit">Upload</button>
    </form>
  );
}
```

---

## frontend/pages/upload.tsx

```tsx
import React from "r
