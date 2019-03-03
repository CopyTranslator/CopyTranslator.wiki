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
"listenClipboard": "CommandOrControl+J",
"translatorType|0":"CommandOrControl+T"
}
```
It binds the action of switching listen to clipboard to accelerator `CommandOrControl+J`.
and binds the action of changing the translator to Google to accelerator `CommandOrControl+T`.

Here is the list of all available actions for now.
```
//down below are status switching action

autoCopy
autoPaste
autoPurify
tapCopy
detectLanguage
incrementalCopy
autoHide
autoShow
stayTop
listenClipboard
translatorType|{{0|1|2}} //change translator，0 means Google,1 means Youdao,2 means Baidu
hideDirect|{{0|1|2|3|4}} //set the hide direction when double click on status bar. 0-4 means Up,Right,Left,None,Minify.

//down below are actions that do a specific thing.

copySource
copyResult
clear
focusMode
contrastMode
settings
helpAndUpdate
exit
retryTranslate
```
For all the accelerators available, check [Electron Accelerator](https://electronjs.org/docs/api/accelerator).


