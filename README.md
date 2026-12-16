> [!IMPORTANT]
> **Vue 播放器组件已迁移到 [guoxk-me/gmedia](https://github.com/guoxk-me/gmedia/tree/main/packages/gplayer-vue)。** 在新工作区中，组件从 `@guoxk/gplayer-vue` 导入，样式从 `@guoxk/gplayer-vue/style.css` 导入。`GVideo` 和 `GPlayer` 仍可使用。旧版安装说明仅供查阅，请到 [GMedia](https://github.com/guoxk-me/gmedia/issues) 提交问题。
>
> The Vue player now lives in [GMedia](https://github.com/guoxk-me/gmedia/tree/main/packages/gplayer-vue). Use the workspace package `@guoxk/gplayer-vue` for the component and its `/style.css` entry. See the [migration guide](https://github.com/guoxk-me/gmedia#迁移现有应用).

# @guoxk/gplayer

A Vue 3 video player component supporting DASH/MPD, HLS/M3U8, FLV and MP4.

## Features

- Multiple formats: MP4 (native), M3U8/HLS (via hls.js), MPD/DASH (via dashjs), FLV (via flv.js)
- Dual subtitles with auto font-size
- Quality switching (HLS & DASH)
- Fullscreen & Picture-in-Picture
- Draggable progress bar
- Volume control
- Playlist support
- Package CSS with no Tailwind or Nuxt Icon runtime requirement
- TypeScript ready

## Install

```bash
npm install @guoxk/gplayer
# optional peer deps based on your formats
npm install hls.js      # for M3U8/HLS
npm install dashjs      # for MPD/DASH
npm install flv.js      # for FLV
```

## Usage

```ts
// main.ts
import GVideoPlugin from '@guoxk/gplayer'
import '@guoxk/gplayer/style.css'

app.use(GVideoPlugin)
```

```vue
<template>
  <GVideo :video-list="videoList" :subtitle-loader="subtitleLoader" />
</template>
```

## Repository Structure

```text
gplayer/
├── packages/
│   └── gplayer/          # @guoxk/gplayer — npm library
├── apps/
│   ├── demo/             # Nuxt demo application
│   └── docs/             # VitePress documentation
└── .github/workflows/    # CI & release
```

## Documentation

→ [https://guoxk-me.github.io/gplayer](https://guoxk-me.github.io/gplayer)

## License

MIT
