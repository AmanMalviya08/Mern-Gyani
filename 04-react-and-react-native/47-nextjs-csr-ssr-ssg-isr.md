# 47. How do CSR, SSR, SSG, and ISR differ in Next.js?

## Overview

| Strategy | Where HTML Is Built | When It's Built | Best For |
| :--- | :--- | :--- | :--- |
| **CSR (Client-Side Rendering)** | Browser (JS fetches data & renders) | On client visit | Authenticated dashboards, internal tools (SEO not needed) |
| **SSR (Server-Side Rendering)** | Node/Edge Server | **On every request** | Personalized, real-time pages needing SEO (feeds, search results) |
| **SSG (Static Site Generation)** | Build server | **Once at `next build` time** | Blogs, docs, marketing pages (cached on CDN, fastest TTFB) |
| **ISR (Incremental Static Regeneration)** | Build server + background server | At build time, then **revalidated in background** after `revalidate` seconds (or on-demand) | E-commerce product pages, news sites (static speed + fresh data) |

---

## Code Examples (Next.js App Router)

```tsx
// 1. SSG (Static at build time) - default for fetch without no-store
export default async function BlogPage() {
  const res = await fetch("https://api.example.com/posts", {
    cache: "force-cache",
  });
  const posts = await res.json();
  return <PostList posts={posts} />;
}

// 2. SSR (Fresh on every request)
export async function LivePricesPage() {
  const res = await fetch("https://api.example.com/prices", {
    cache: "no-store",
  });
  const prices = await res.json();
  return <Prices data={prices} />;
}

// 3. ISR (Static + revalidated every 60 seconds)
export async function ProductPage({ params }: { params: { id: string } }) {
  const res = await fetch(`https://api.example.com/products/${params.id}`, {
    next: { revalidate: 60 },
  });
  const product = await res.json();
  return <ProductDetails product={product} />;
}

// 4. CSR (Client Component)
"use client";
import { useEffect, useState } from "react";
export function UserDashboard() {
  const [data, setData] = useState(null);
  useEffect(() => {
    fetch("/api/me").then((r) => r.json()).then(setData);
  }, []);
  return <div>{data ? data.name : "Loading..."}</div>;
}
```
