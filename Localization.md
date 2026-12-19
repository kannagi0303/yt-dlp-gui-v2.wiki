[Home](Home) / Localization

<sub>歡迎分享你的 .lang 語系檔，幫助我們改善內建翻譯。</sub><br>
<sub>Share your .lang file to help us improve the built-in translations.</sub><br>
<sub>内蔵の翻訳をより自然にするため、ぜひ .lang ファイルをお寄せください。</sub><br>
<sub>.lang 파일을 공유해 주시면 기본 제공 번역을 개선하는 데 도움이 됩니다.</sub>

## Custom translation

1. Save [en-US.lang](https://raw.githubusercontent.com/kannagi0303/yt-dlp-gui-v2/master/src/i18n/en-US.lang) as `yt-dlp-gui.lang` beside `yt-dlp-gui.exe`.
2. Keep only the entries you want to change. Edit text inside quotes.
3. Save as UTF-8. Changes apply immediately, even while the app is running.

📁 Same folder · Same name · Different extensions

| Executable | Translation |
| --- | --- |
| `yt-dlp-gui.exe` | `yt-dlp-gui.lang` |
| `custom.exe` | `custom.lang` |

## Example

**Before**

<img src="./images/localization-before.png" width="518" alt="Home with Output folder and Download in English">

Keep **Home** open. Save this [example](https://raw.githubusercontent.com/wiki/kannagi0303/yt-dlp-gui-v2/examples/yt-dlp-gui.lang) as `yt-dlp-gui.lang`.

```yaml
main:
  target_folder: "輸出資料夾"
action:
  download: "下載"
```

**After saving**

<img src="./images/localization-after.png" width="518" alt="Home with 輸出資料夾 and 下載 in Traditional Chinese">

Other labels keep their built-in translations.

To restore all built-in translations, save `{}` or remove the `.lang` file.
