## Methods
Here are several ways you can contribute to the development of `CopyTranslator`:
1. Share

    Star, and share it with your friends and social networks is great support to CopyTranslator.
2. Donation

    CopyTranslator is an open source project licensed by GPL V2 protocol and is completely free to use. But its maintenance also needs a lot of energy, you can support the development of the project through donation.
    >Support me on [Afdian](https://afdian.net/@elliottzheng/plan).

3. Locale File Maintainer

    See `Locale settings` section below.

4. Advice

    If you have any brillant idea, welcome to share with me by creating an issue. Check [here](https://github.com/elliottzheng/CopyTranslator/issues). **However, before you create an issue, please make sure your idea hasn't been proposed by others yet.**

5. Test

    Welcome to join the `gitter` chat room at [here](https://gitter.im/CopyTranslator/Lobby?utm_source=share-link&utm_medium=link&utm_campaign=share-link). You will be notified before new version offically released. Report any bug directly in the chat room.

6. Maintainer

    I mainly develop in Windows and I'm not quite familiar with electron in ubuntu and mac. I find it difficult to maintain all the platform myself, as there are some differences between platforms. If you are a developer who is familiar with npm, node, and electron in mac or Ubuntu, you can help to maintain the latest CopyTranslator in these platforms. Just contact me by email:[copytranslator@hypercube.top](mailto:copytranslator@hypercube.top).

## Project structure
- src
    - core: anything about translation and string process
    - tools: anything
    - views: vue view
    - components: vue components

## Build from source
You need to install `node-gyp` and `windows-build-tools`(for windows users) globally first.
```bash
git clone https://github.com/copytranslator/CopyTranslator.git
cd CopyTranslator
npm install 
npm run rebuild
npm run electron:build 
```


## Locale settings
Using my own l10n module, for memory saving purpose. 
### For locale maintainers
If you want to add a new locale, follow the instructions below.

> view `json` files under `dist_locales` to see the format of the locale file, fork the repo and add a new `{{locale}}.json` file under the directory, and create a pull request.

Welcome to join the `gitter` chat room at [here](https://gitter.im/CopyTranslator/Lobby?utm_source=share-link&utm_medium=link&utm_campaign=share-link), so you can get notified before new version release. You can create a pull request at any time as **the out of date locale file won't cause any error**, the program will go back to English for the missing words.

### For normal users
As I can't maintain all the locales myself, so the latest locales(except `en` and `zh-cn`) may not be released with the new version of `CopyTranslator`. For now, you can download the latest `{{locale}}.json` file from `dist_locales`, and place it under `{{userDir}}/copytranslator/locales`，`CopyTranslator` will detect them on startup, then you can choose them on settings panel.

## Components
### BrowserWindow Control System
In main process
```ts
import { windowController } from "../tools/windowController";
windowController.bind();
```
In render process

```vue
<template>
    <div v-on:dblclick="minify" v-on:mousedown="bindDrag" ></div>
</template>

<script>
import WindowController from "./WindowController";
export default {
  mixins: [WindowController]
};
</script>
```



### Context menu system
For both focus mode, contrast mode, and tray, we generate menu on real time. they share the same `BaseMenu` object, but the content of the menu can be different according to the context.
