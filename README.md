# Lee Young Min

I'm a frontend engineer building mobile apps with **React Native and Expo**, with a focus on custom graphics and interactions. I work at Kurly and previously worked at HYBE.

[LinkedIn](https://www.linkedin.com/in/youngmin-lee-06055aab/)

## Doodle Brawl: Ink Hero

**Most Creative winner, [2026 Expo App Awards](https://expo.dev/blog/expo-app-awards-2026-winners).**

I built this notebook-style action game solo with Expo and React Native Skia. The game draws its backgrounds, characters, and effects live on a single Skia canvas instead of using sprites.

[![Doodle Brawl gameplay with the English interface](./doodle-brawl-gameplay-en.gif)](https://apps.apple.com/us/app/doodle-brawl-ink-hero/id6815540477)

[App Store](https://apps.apple.com/us/app/doodle-brawl/id6815540477) · [Google Play](https://play.google.com/store/apps/details?id=kr.doodlebrawl.game&hl=en) · [Devlog](https://beonn.itch.io/doodle-brawl/devlog/1825578/doodle-brawl-ink-hero-how-did-the-first-5-minutes-feel)

## Upstream contributions

- [Expo Image Manipulator #50218](https://github.com/expo/expo/pull/50218): Fixed an Android race that cancelled an in-flight `renderAsync()` when the image context was released. Added regression coverage for releasing the context mid-render.
- [Margelo Nitro UI #1061](https://github.com/margelo/nitro-ui/pull/1061): Fixed an Android mount crash by preventing the renderer from applying unsupported background drawables to `TextureView`.

## Open source projects

- [react-native-safearea-height](https://github.com/dev-eyoungmin/react-native-safearea-height): A small React Native package for reading the status bar height, with support for newer iPhone models.
- [dead-code-detector](https://github.com/dev-eyoungmin/dead-code-detector): A VS Code extension that flags unused files, exports, and local symbols.

## React Native UI experiments

On [Native Bloom](https://nativebloom.dev/catalog/authors/lee-young-min), I share interactive UI experiments, including a jelly keyboard, a honey-drip pull-to-refresh, and a wet-ink brush.
