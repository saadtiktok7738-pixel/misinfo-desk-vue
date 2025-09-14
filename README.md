# misinfo-desk-vue

A page for checking political images that may be fake or recycled.

| | |
|---|---|
| Kind | Vue 3 component |
| Widgets | Face search widget |
| Audience | voters and volunteers |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

- `npm install`
- Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- `npm run dev`

```bash
npm run dev
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

`FaceSeekWidget.vue` uses `<script setup>`, mounts the script tag in `onMounted`, re-mounts when props change and clears the container on unmount.

## Limits

- With SSR (Nuxt) wrap the component in `<ClientOnly>`.
- Changing `kind` re-injects the script; the provider's script has to tolerate that.

## Links

- If you want to compare with a hosted search, there is https://faceecho.com.
- Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).
