# Locale Setting
As I can't maintain all the locale files by myself, so the latest locales(except `en` and `zh-cn`) may not be released with the latest version of CopyTranslator. For now, you can download the latest `{{locale}}.json` file under the `dist_locales` directory of the repo, and place it under `{{userDir}}/copytranslator/locales`，CopyTranslator will detect them on startup, then you can choose them on settings panel.

# Stylization

You can custom the style of the focus mode and the contrast mode through modifying the `{{userDir}}/copytranslator/styles.css` file. Follow the comments in the file, you can change part of the appearance of the CopyTranslator.

# Global Shortcuts
For most of the actions, you can bind a global shortcut through modifying the `{{userDir}}/copytranslator/shortcut.json`.

**Note: when the accelerator is already taken by other applications, the binding will fail.**

Each entry as the form of `action:accelerator`.

For example
```json
{
"listenClipboard": "CommandOrControl+J"
}
```
It binds the action of switching listen to clipboard to accelerator `CommandOrControl+J`.

Here is the list of all available actions for now.
```
copySource
copyResult
clear
autoCopy
autoPaste
autoPurify
detectLanguage
incrementalCopy
autoHide
autoShow
stayTop
listenClipboard
focusMode
contrastMode
settings
helpAndUpdate
exit
```
For all the accelerators available, check [Electron Accelerator](https://electronjs.org/docs/api/accelerator).


