# Quill Subtitles

[English](#english) | [中文](#中文) | [Español](#español)

## English

Bilingual subtitles for YouTube, Netflix, HBO Max, Apple TV, Paramount+, Prime Video, Peacock, Hulu, Disney+ (including Hulu content on Disney+), Tubi, The Roku Channel and Pluto TV, and for Chinese videos on Bilibili and iQIYI (both off until you turn them on in **Settings → Sites**). The original subtitles (English, or Chinese on those two) appear alongside your chosen translation.

[Chrome Web Store](https://chromewebstore.google.com/detail/bpfhbkkdmommobklkndkfagejfpbnjno) · [Issues](https://github.com/jinzhou5042x/quill-subtitles-public/issues) · [Terms & Privacy](https://jinzhou5042x.github.io/quill-subtitles-public/)

### Start watching

1. [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/bpfhbkkdmommobklkndkfagejfpbnjno) in desktop Chrome.
2. Open a video with English subtitles. Choose your language in the extension.
3. Leave **Chrome** selected as the translator. If a blue **Start … subtitles** button appears on the video, click it and wait for Chrome to download the language once.

The extension runs on desktop Chrome on Windows, macOS and Linux. There is no companion app to download or run. Browser translation needs no account or key; Chrome prepares the language pack on the video page on first use, without a separate installer. Availability depends on your browser, language and organization settings. If unavailable, choose a cloud translator.

Move the subtitles by dragging them up or down (**Settings → Subtitles → Position** does the same with buttons; you can also drag the preview there). **Size** in the popup sets both lines, with the slider or its − and + buttons, and follows the size of the picture, so it looks the same in a small window and in full screen. **Settings → Subtitles → Show** picks the translation and the original, the translation only, or the original only (which translates nothing). **Hide the translation** blurs it until you point at the subtitles (on a touch screen, tap them; on the video, **H** shows or blurs it), to test your listening, and **Translation color**, **Original color**, **Font**, **Weight**, **Text edge** (a soft shadow or an outline) and **Background** change how the lines look (the last, many-colored dot opens a palette with more colors, or any color you like). **Speed** plays the video from 0.5× to 2× in steps of 0.05, with the slider or its − and + buttons (ads always play at normal speed). For shadowing, in **Settings → More → Line by line**, **Pause after each line** stops the video at the end of every line, **Play each line** plays each one once, 2, 3 or 5 times or until you move on, and on the video **A**, **S** and **D** go to the previous line, play this one again, and go to the next one; **P** turns the pause after each line on or off. With the pause on you go one line at a time: after a line, **Space** or **Enter** plays the next one, and **Backspace** plays the previous one at any time. The keys are listed there too. Translation starts at the line on screen and works forward, one batch at a time, then fills in what came before, including while the video is paused or an ad plays. With a paid translator (an API key or ChatGPT) it stays up to 3 minutes ahead of where you are, and behind you it fills in only the last 3 minutes, so leaving an episode early or jumping ahead does not pay for the parts you skip; Chrome's own translator does the whole video. A paid translator gets up to 4 requests at once (**Settings → More → Requests at once**, 1 to 8). If you jump to a part that is not translated yet, translation moves there with you; the first lines may take a moment, especially with an LLM; meanwhile they show Chrome's own translation when Chrome already has your language, replaced as soon as yours arrives. The popup shows how many lines are done. Completed lines are saved in this browser, up to 100,000 lines; past that, the videos least likely to be watched again are removed first: Shorts, then videos you watched to the end, then videos you left midway (anything watched in the last 7 days only if nothing else is left). Reloading reuses saved translations. To translate a video again (after changing model, or if a translation went wrong), click **Translate again** at the bottom of the popup and confirm: it deletes that video's saved translations for the translator in use and starts again from where you are. A dropped connection, timeout or server error is retried by itself a few times (after 3, 15 and 60 seconds); after that, translation pauses with **Retry** instead of repeatedly spending quota. What only you can fix, such as a missing key, a sign-in or a used-up quota, pauses at once and the popup offers the way to fix it.

Chrome's [built-in Translator API](https://developer.chrome.com/docs/ai/translator-api) is a local translation model, separate from Google Cloud Translation. Translation quality varies; cloud LLMs can use nearby dialogue to handle context and slang. LLMs may take longer, and short windows can lose some long-range context. Mobile browsers are not supported. For live streams, see [Translate a live stream](#translate-a-live-stream). On Netflix, including plans with ads, subtitles are hidden during ads and continue at the right line after them. Except on Hulu and Disney+, the player's own subtitles are hidden while Quill Subtitles shows its own (the player's setting is left as it is, and they come back when you turn Quill Subtitles off); on Hulu and Disney+, turn the player's subtitles off yourself. Each line takes up to three rows at your size; only a longer one makes both lines smaller. Two speakers or two lines on screen share the row, with a thin bar between them. A line can be as wide as the video, and lines move up while the player's controls show.

On the video, **−** slows down and **+** (or **=**) speeds up by 0.05×, within 0.5–2×. **R** resets to 1× (**0** stays the player's own key). The numeric keypad works too, and letter keys work with any keyboard layout. The new speed appears on the video and is saved in the popup. Shortcuts leave text inputs, ads and browser zoom shortcuts alone.

### Choose a translator

YouTube supports recorded videos, playlists, Shorts and directly opened embedded players with English manual or automatic captions. The extension reads declared caption files and native player responses, and can recover an already-loaded English caption request. If direct retrieval fails, it briefly loads English captions through the native player, then restores the original caption switch and any active language. This does not require clicking Subtitles. The attempt is bounded, and explicit caption changes by the viewer take priority. If a caption response is empty or unreadable, the popup reports a capture failure with Retry; the diagnostics (popup → **Report an issue**) include the response reason without signed request URLs. Videos without English captions are not supported; ongoing live streams work through **Transcribe** only.

On Peacock and HBO Max, plans with ads work too: the subtitles disappear during each ad break and continue at the right line after it. On Peacock, seeking past an ad lets Peacock play that ad as usual. On HBO Max, the preview of the next episode and featurettes after an episode show no subtitles. Their own subtitles can stay off.

On Apple TV, the subtitles follow the episode or film itself: nothing shows during the Apple TV logo, the promo before it or the end cards. Apple TV's own subtitles can stay off.

On Paramount+, episodes and movies work, including plans with ads: the subtitles disappear during each ad break and the promo before a title, and continue at the right line after it. Paramount+'s own subtitles can stay off.

On Prime Video (primevideo.com, and the video pages of amazon.com under amazon.com/gp/video), episodes, movies and trailers work, including Prime with ads: the subtitles disappear during each ad break and continue at the right line after it, also when the next episode starts by itself. Prime Video's own subtitles can stay off. If the extension was installed or updated while a title was already playing, close the player and press Play again.

On Bilibili (www.bilibili.com/video/…), turned on in **Settings → Sites** (it is off until you turn it on; while off, the popup's download button still saves a video's Chinese subtitles as text), Chinese videos get a translation of their Chinese subtitles into your language, English included: an uploader's own subtitles, or Bilibili's automatic ones, which most videos have. Every part of a multi-part video works. Bilibili shows subtitles only to signed-in viewers, so sign in to Bilibili first (a free account). Bilibili's own 字幕 switch decides the Chinese line: with it off, only the translation shows (useful when the Chinese is burned into the picture). With Chinese (Simplified) as your language, Bilibili's subtitles are shown as they are.

**Settings → More → Saved translations → Choose folder…** keeps originals and translations in a `quill-subtitles-db` subfolder. SHA-256 identifies the subtitle content, target language, translator, model and server; refreshing or changing signed download URLs does not create a new translation. Saved tracks load in one step; only missing lines are translated. Browser storage keeps up to 100,000 lines, removing whole videos as above; the folder is never cleaned automatically. Folder files contain readable subtitles and translation settings, never account tokens or API keys. If access is lost, reconnect the folder in Settings. Disconnecting or uninstalling keeps these files; **Clear…** removes translations from the browser and connected folder, retaining the originals.

The download icon at the top of the popup exports the current video's subtitles as UTF-8 TXT, in subtitle order. **By default, it contains only the original text, without timestamps.** Caption fragments are joined into paragraphs: after 100 words, the next sentence ending starts a new paragraph, separated by a blank line. This runs locally without rewriting the original or calling a model. In **Settings → Subtitles → Download**, independently enable **Start and end time of each line** and **Translation under each original line**; either option retains the subtitle-by-subtitle layout. These choices are saved for future downloads. When translation is included, it uses the selected language and translator; unfinished translations are marked **[Not translated yet]**.

Click the gear icon at the top of the popup. Its views are across the top: **Translate**, **Read aloud**, **Transcribe**, **Subtitles**, **Sites**, **Model scores** and **More** (saved translations, requests and accounts, line by line, keys). Translators stand in three tabs: **AI models** (your own key from OpenAI, Claude, Gemini, DeepSeek, Qwen, Kimi, OpenRouter or another server: they read the scene and keep its tone), **Translation services** (your own key from DeepL, Azure Translator, Google Cloud, Qwen-MT or Hy-MT3: made only to translate, mostly line by line) and **Free or your plan** (Chrome's own translator, built in and free; your ChatGPT plan; or an open model on your own computer). Click a provider to see its setup beside the list. **In use** with a check mark is the translator subtitles use now; **Off** is the same one while the translator is switched off; **Ready** is set up; **Sign in again** means the ChatGPT sign-in ended when Chrome closed; **Key needed** means the saved key can no longer be read: paste it again. **Use** switches to a provider that is ready, and finishing a setup switches to it automatically. A setup says at its end what it is doing, then what happened. Switching to a paid provider is always your choice; the extension does not silently fall back to one.

| Translator | Setup |
| --- | --- |
| Chrome | No account; Chrome prepares the language pack |
| DeepL | Your DeepL API key and plan (Paid or Free) |
| Azure Translator | Your key and the region of your resource (empty for a Global one) |
| Google Cloud | Your Cloud Translation Basic v2 API key |
| Qwen-MT | Your Model Studio API key and region |
| Hy-MT3 | Your Tencent Cloud TokenHub API key and its region (International or China: each has keys of its own) |
| Ollama, TranslateGemma | No key, free: an open model on your own computer, see [Open models on your computer](#open-models-on-your-computer) |
| OpenAI | Your API key and model; API billing is separate from ChatGPT |
| DeepSeek | Your API key and model |
| Claude | Your API key and model |
| Gemini | Your API key from Google AI Studio and model. On the free tier, Google may use what you send to improve its products; some countries and regions are not served |
| OpenRouter | One API key for models from many companies; **Other model…** takes any model name from its list |
| Qwen | Your API key and region (Singapore, US, Beijing, Hong Kong; **Other** for a workspace URL) |
| Kimi | Your API key and region (International or China: a key works only on the platform it was made on) |
| Other or local server | An OpenAI-compatible Chat Completions base URL and model; key optional for your local server |
| ChatGPT | **Continue with ChatGPT** with a **personal** ChatGPT account (Go, Plus or Pro); uses the plan allowance you authorize. Business, Enterprise and Edu accounts cannot be used |

In Settings, click your provider under **AI models** or **Translation services**, paste your key and click **Connect**. **Model** lists that provider's current models (**Other model…** takes any name), and **Thinking** the levels the chosen model accepts: the one marked recommended suits subtitles on that model (the lowest is enough for strong models; most small ones translate better with more, which is slower and costs a little more). Once connected, a new model or thinking level is tested and saved as soon as you pick it. Connect sends one short test line (which may use paid quota); only a key that answers is saved, and subtitles then switch to that service. A key that fails is reported and never replaces one that works. The key is saved encrypted in this browser profile, so it stays after Chrome restarts; settings show only its last four characters. It is sent only to that provider's server, never to the video website or anyone else. Changing the API server requires entering the key again. **Remove** deletes it. The encryption protects a copied profile folder; it cannot protect against malware already running on your computer, so set a spending limit with your provider.

Google Cloud is fast and handled common idioms well in our small test. It does not receive the nearby context sent to LLMs. LLM requests include the video title and nearby dialogue; only the requested subtitle window is translated. Custom HTTPS servers and HTTP servers on localhost are supported. The extension asks for access to the server you select. Your own model server must already be running.

### Open models on your computer

Free, private and without internet once downloaded. In **Settings → Free or your plan → Ollama**:

1. Install [Ollama](https://ollama.com/download), the free program that runs the model.
2. Click **Copy the line** and paste it once in PowerShell (Windows) or Terminal (Mac, Linux). Ollama refuses browser extensions until told otherwise; the line lets in this extension only and starts Ollama again.
3. Choose a model and click **Download and use**. The page shows how far the download is and can stop it; a stopped download goes on where it was.

The list says how much each model downloads. A model should fit in the memory of your graphics card (on a Mac, in its memory), or it is slow. In our blind test Gemma 4 12B (8 GB) did best by far: clearly better than Google Cloud, not as good as the paid language models. Hy-MT3, made only to translate, is quicker and comes smaller. **Other model…** takes any name from ollama.com or Hugging Face.

### Hear the translation

In **Settings → Read aloud**, choose a speech service, paste your own key and click **Connect**. The translated lines are then read aloud in time with the subtitles, and the video's own sound is off (or low, or left as it is: **The video's own sound**). The services are ElevenLabs, Qwen, MiniMax, Google Cloud, Fish Audio and Gemini; the list shows those that speak your language, the recommended one first, each with what an episode costs. Choose a voice of your language and listen to it there; turn it on or off, or change the service and the voice, there or in the popup. There **Translate**, **Read aloud** and **Transcribe** each have a switch: off, everything belonging to it says **Off** and nothing is spent on it (without Translate the original is shown alone). Read aloud reads the translation, so it needs Translate.

One voice reads every character. A line too long for its moment is read a little faster, and a few in dense dialogue are left out. The service charges your account: an episode is about 9,000 characters in Chinese and up to 25,000 in other languages. Like a paid translation, the voice is prepared up to 3 minutes ahead of you and goes on when a minute and a half is left, so an episode you leave early is not paid for to its end. Lines already read are kept in your browser and not charged again. Music and effects are part of the video's own sound, so they go off with it.

### Translate a live stream

Matches, news and other live streams have no subtitles. Quill Subtitles can listen to the tab instead: a speech recognition service writes down what is said, as it is said, and the translator you already use translates it. It works on any web page with sound, not only on the sites above.

1. In **Settings → Transcribe**, choose a service, paste your own key and click **Connect**. ElevenLabs is recommended and takes the same key as Read aloud (a restricted key needs access to Speech to Text). Chrome then asks once whether the extension may “read and change all your data on all websites”: its words for hearing a tab. The extension uses it only in tabs you have transcribed.
2. Open the stream in a new tab, click Quill Subtitles in the toolbar and turn on **Transcribe**; or press **Alt+Shift+L** (Mac: Control+Shift+L), which works in full screen too and can be changed in Settings → Transcribe. Its switch ends it; so does closing the tab. Translated or not is up to **Translate**, as everywhere; **Read aloud** is off meanwhile.

The words run along the picture as they are said and roll up, the newest always at the bottom: in our test about half a second behind the voice. They never wait for the translation, which runs beside them: first by Chrome's own translator, where it has your language, then, sentence by sentence, by the translator you chose, with the least thinking its model has. What would come too late is left out. **Rows** in Settings → Transcribe sets how much stays on the picture. Speech in more than 50 languages can be written down, and translated into any language of the list: choose **Language spoken** first, in Settings → Transcribe or in the popup. The recommended service for it is marked, and those that do not know it are dimmed; which languages they know comes from their own documents; the languages added in 1.51.0 were not tried with real speech yet.

Pause, and the words stay where they are; jump back or ahead, and the old ones go and it begins anew there. This needs the extension to see the player: one embedded from another website may be closed to it (YouTube's is not), and then the words go about 10 seconds after a pause. Up to 1.5× speed costs little accuracy; at 2×, Chinese falls behind.

**Free, on your own computer:** choose **Ollama** in the same list. It runs an open speech recognition model on your graphics card: no key, no cost, and the sound never leaves your computer. Install [Ollama](https://ollama.com/download), copy the one line that lets this extension in, then click **Download and use**. We recommend Qwen3-ASR 1.7B (2.5 GB, about 3 GB of graphics memory); LFM3-Audio 2B is smaller (1.7 GB) and makes a few more mistakes. On our graphics card (16 GB) the words came 0.3 to 0.6 seconds behind the voice. In our short test with synthetic commentary, Qwen3-ASR got 1 to 3% of the English words wrong and about 14% of the Chinese characters. A computer that cannot keep up leaves words out rather than showing them late, and the popup says when it is too slow.

You pay the service by the hour (about $0.12 to $0.30, see the list) and your translator as usual. One tab is transcribed at a time: starting it in another tab stops it in the first. Nothing is sent while a tab is silent (AssemblyAI charges for that time too), and it stops by itself after 5 hours. These lines are not saved; **Download original subtitles (.txt)** saves them as text while the page is open.

### How much is left in my account?

The extension shows what the service itself says, and estimates nothing. With an ordinary key, DeepSeek, Kimi, Fish Audio and Deepgram tell your balance; DeepL and ElevenLabs the characters left; OpenRouter and Soniox what was used this month. It stands at the foot of the popup, beside the service in Settings, and for all of them in **Settings → More**.

OpenAI, Claude, Gemini, Google Cloud, Azure, Qwen, MiniMax and AssemblyAI do not tell it to an ordinary key: see your account on their own pages (**Manage keys** in Settings leads there).

### Is my API key safe?

Yes, for this use. The key is encrypted (AES-256-GCM) before it is saved on your computer, with an encryption key Chrome keeps non-extractable. It is sent over HTTPS only to the provider you chose, never to us (there is no server of ours) and never to the video site; video pages and other extensions cannot read it. Settings show only its last four characters, and **Remove** deletes it. Like any app that keeps a key, it cannot be protected from malware already running on your computer, so set a spending limit with your provider. Details: [How your API key is protected](https://jinzhou5042x.github.io/quill-subtitles-public/#api-keys).

### Translation comparison

We tested the same 36 English cues in Simplified Chinese, three times, without cache. Median time per window of 6–10 cues: **browser 0.098 s**, **Google 0.156 s**, **ChatGPT 3.765 s**. Browser translation made several literal idiom errors. Google handled the selected idioms well. ChatGPT sounded more natural but moved or repeated content between cues. Passing earlier translations as context kept the tested names consistent in the final runs. These are provider timings from one Windows machine, not general accuracy scores or full-player latency.

The ChatGPT timing came from an earlier way of connecting and does **not** measure the current one.

### Get a Google API key

Follow Google's [Cloud Translation setup guide](https://docs.cloud.google.com/translate/docs/setup) and [API key documentation](https://docs.cloud.google.com/docs/authentication/api-keys):

1. Create or select a project in [Google Cloud Console](https://console.cloud.google.com/).
2. Enable billing for that project and enable **Cloud Translation API**.
3. In **APIs & Services → Credentials**, choose **Create credentials → API key**.
4. Restrict the key to **Cloud Translation API** and review the project's quotas. Application restrictions must permit requests from the extension.
5. In **Settings → Translation services**, choose **Google Cloud**, paste the key and click **Connect**.

We use Basic v2, which [supports API keys](https://docs.cloud.google.com/translate/docs/authentication). No credential file or local program is needed. Check [Google's pricing](https://cloud.google.com/translate/pricing) before use.

### Use your ChatGPT subscription

> **Personal accounts only.** Quill Subtitles can use the plan of a personal ChatGPT account (Go, Plus or Pro). A ChatGPT **Business, Enterprise or Edu** workspace cannot share its plan with apps, and its admin has no setting to allow it. See [Work accounts](#work-accounts-chatgpt-business-enterprise-edu).

1. Open **Settings** and click **ChatGPT** under **Free or your plan**.
2. Click **Continue with ChatGPT** and allow the connection when Chrome asks.
3. Sign in on OpenAI's page and authorize Quill Subtitles to use your ChatGPT plan. You return to settings automatically, and subtitles switch to ChatGPT.
4. The default model is **gpt-6-luna / low**. To change it, pick another in **Model**; it is saved right away.

While sign-in is open, **Return to sign-in** takes you back to that tab. **Cancel** closes the attempt. If the tab closes or sign-in times out, the settings page explains what happened and lets you try again.

There is no API key or local program to set up. Account eligibility, available models and limits come from OpenAI. [Manage usage](https://chatgpt.com/settings/usage) shows the allowance you share with this extension. If you run out, translation pauses; it does not switch to a separately billed API. See [how ChatGPT plan sharing works](https://developers.openai.com/siwc/token-sharing-open-source).

#### Work accounts (ChatGPT Business, Enterprise, Edu)

**Short answer: not supported. Use a personal account or another translator.**

If OpenAI's page says **“Your organization hasn't enabled access for this app”** (error `3p_delegated_access_policy_denied`), your work workspace does not let outside apps use its ChatGPT plan. Signing in again or retrying will not change this.

**An admin cannot switch it on.** We checked the OpenAI Admin Console on 2026-10-17. Under **External access**, a global admin can allow three kinds of access for apps: **Identity**, **Connected apps** and **ChatGPT Ads**. None of them covers ChatGPT plan usage. Individual apps can be allowed only if they appear in that list. Quill Subtitles registers its own connection the first time each person signs in, so it never appears there in advance. Setting the organization defaults to **Allowed** does not help either.

What works:

1. **Use your personal ChatGPT account.** In Settings under **Free or your plan → ChatGPT**, click **Cancel**, then **Continue with ChatGPT** again. When OpenAI asks which account or workspace to use, choose your personal one, not the work one. OpenAI offers plan usage in other apps on Go, Plus and Pro. It also says supported open-source tools are available to all ChatGPT users. ([OpenAI: Using your ChatGPT plan in other apps](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites))
2. **Use another translator:** **Chrome** (free, no account) or **Ollama** (an open model on your computer) under **Free or your plan**, or a provider under **AI models** (OpenAI API, Claude, Gemini, DeepSeek, Qwen, Kimi, OpenRouter or a local model) or **Translation services** (DeepL, Azure Translator, Google Cloud, Qwen-MT, Hy-MT3).
3. **Ask OpenAI to allow it for your workspace.** Only OpenAI can do this today. Contact [OpenAI Support](https://help.openai.com/) with the app name (Quill Subtitles), your workspace name, the error code and the request ID OpenAI shows on its error page, if any.

Sign-in credentials stay in memory while Chrome runs. After fully quitting Chrome or reloading the extension, sign in again using the saved account entry. Closing a settings tab does not sign you out. **Sign out** disconnects this extension and asks OpenAI to revoke its token; other apps' logins are separate. Account labels are saved locally so you can reconnect later.

### Troubleshooting

If subtitles are missing, enable English captions in the video player and reload. If browser translation is unavailable, check that desktop Chrome is updated or choose a cloud provider. When translation pauses, the popup shows why and what helps: **Retry**, **Open settings** or **Manage ChatGPT usage**. The same reason appears on the video for a few seconds. Clear saved translations from **Settings → More → Saved translations → Clear…**.

For other problems, [open an issue](https://github.com/jinzhou5042x/quill-subtitles-public/issues) with **Report an issue** in the popup: it copies diagnostics for you to paste. Add your browser/OS versions and reproduction steps. Review diagnostics before posting; issues are public.

## 中文

为 YouTube、Netflix、HBO Max、Apple TV、Paramount+、Prime Video、Peacock、Hulu、Disney+（包括 Disney+ 内的 Hulu 内容）、Tubi、The Roku Channel 和 Pluto TV 显示双语字幕，视频需要有英文字幕；B 站（Bilibili）和爱奇艺（iQIYI）的中文视频也支持，把中文字幕翻译成你的语言（这两个网站默认关闭，在 **Settings → Sites** 打开）。

[Chrome 应用商店](https://chromewebstore.google.com/detail/bpfhbkkdmommobklkndkfagejfpbnjno) · [反馈问题](https://github.com/jinzhou5042x/quill-subtitles-public/issues) · [条款与隐私](https://jinzhou5042x.github.io/quill-subtitles-public/)

### 开始使用

1. 用桌面版 Chrome [从应用商店安装扩展](https://chromewebstore.google.com/detail/bpfhbkkdmommobklkndkfagejfpbnjno)。
2. 打开有英文字幕的视频，在扩展中选择目标语言。
3. 翻译器保持 **Chrome**。如果视频上出现蓝色的 **Start … subtitles** 按钮，点击后等待 Chrome 下载这门语言（只需一次）。

Windows、macOS、Linux 都只需要桌面版 Chrome 扩展，不用另下 ZIP 或运行配套程序。浏览器翻译不需要账号或 key；首次由 Chrome 在视频页面内准备语言包，会占用本地磁盘，不用去别处下载或安装。是否可用取决于浏览器、语言和组织策略。不支持时，可以自行选择云端翻译器，不会自动切换到收费服务。

上下拖动字幕可以调整位置（也可以用 **Settings → Subtitles → Position** 调；也可以拖动那里的预览）。**Size** 同时调整译文和原文的字号，可以拖滑块，也可以点 − 和 +；字号随画面大小缩放，小窗口和全屏看起来一样。**Settings → Subtitles → Show** 可以选择显示译文和原文、只显示译文或只显示原文（只显示原文时不翻译）。**Hide the translation** 把译文模糊掉，鼠标移到字幕上才显示（触屏上点一下字幕；在视频页面按 **H** 显示或重新模糊），方便练听力；**Translation color**、**Original color**、**Font**、**Weight**、**Text edge**（柔和阴影或描边）和 **Background** 调整译文、原文的颜色、字体、粗细、文字边缘和背景（最后那个彩色圆点会打开调色盘，也可以选任意颜色）。**Speed** 调整播放速度（0.5× 到 2×，每档 0.05，可以拖动滑块，也可以点 − 和 +；广告始终按正常速度播放）。练跟读（shadowing）的选项在 **Settings → More → Line by line**：**Pause after each line** 让视频在每句字幕结束时暂停，**Play each line** 让每句播放 1、2、3、5 遍或一直重复到你切走；在视频页面按 **A** 回到上一句，**S** 重播这一句，**D** 跳到下一句，**P** 开关句末暂停。打开句末暂停后可以一句一句练：一句播完，按 **Space** 或 **Enter** 播下一句，按 **Backspace** 随时回到上一句。所有按键也列在那里。翻译从屏幕上当前这一句开始，一批接一批往后翻，再补上前面的部分；暂停视频或播广告时也会继续。用付费翻译（API key 或 ChatGPT）时，最多只翻到你当前位置之后 3 分钟，往回只补你当前位置之前 3 分钟，中途不看了或者往后跳，都不会为跳过的部分付费；Chrome 自带翻译会翻完整个视频。付费翻译最多同时发 4 个请求（**Settings → More → Requests at once**，可选 1 到 8）。跳到还没翻译的位置时，翻译会跟着跳过去，最初几句可能要稍等，用 LLM 时更明显，这期间如果 Chrome 已装好你的语言，先显示 Chrome 的翻译，你选的翻译器翻好后立刻替换；弹窗会显示已经完成的条数。缓存保存在浏览器中，最多 100,000 行，刷新后可以复用；超过时按整个视频清理，最不可能重看的先清：先是 Shorts，再是看完的视频，最后才是看到一半的视频（7 天内看过的，除非别的都清完了，否则不动）。想重新翻译当前视频（换了模型，或翻译出了问题），点弹窗底部的 **Translate again** 并确认：删除这个视频在当前翻译器下已保存的翻译，从你当前的位置重新开始。断网、超时、服务器出错会自动重试几次（分别等 3、15、60 秒），之后才暂停并显示 **Retry**，不会无限重试扣额度。缺 key、需要重新登录、额度用完这类只有你能处理的问题会立刻暂停，弹窗直接给出处理按钮。

[Chrome 内置翻译](https://developer.chrome.com/docs/ai/translator-api)使用本地模型，与 Google Cloud 是不同服务，效果需要按实际影片判断。Google Cloud 很快，在这次小样本测试中也正确处理了常见俚语；它没有收到 LLM 那样的附近上下文。LLM 的表达通常更自然，但更慢，也可能出现跨行重复或译名不统一。目前不支持手机浏览器；直播见[翻译直播](#翻译直播)。Netflix（包括含广告的套餐）播放广告时不显示字幕，广告结束后自动接上正确的那一句。除 Hulu 和 Disney+ 外，Quill Subtitles 显示字幕时会自动隐藏播放器自带的字幕（播放器的字幕设置不变，关掉 Quill Subtitles 就会重新出现）；在 Hulu 和 Disney+ 上请自己关掉播放器字幕。译文和原文各自最多排三行，保持你设定的字号，只有更长时两行才一起缩小；两个人的对白或同时出现的两句会放在同一行，中间用一条细竖线隔开。字幕最宽可以和视频一样宽；播放器的控制栏出现时，字幕会自动上移。

在视频页面按 **−** 减速，**+**（或 **=**）加速，每次调整 0.05×，范围为 0.5–2×；**R** 恢复 1×（**0** 留给播放器自己）。小键盘也可使用，字母键在任何键盘布局下都有效。新速度会在视频上短暂显示，并同步保存到弹窗。输入文字、播放广告时不会触发，也不会占用浏览器缩放快捷键。

### 设置页

YouTube 支持带英文手动字幕或自动字幕的录播视频、播放列表、Shorts，以及直接打开的嵌入播放器页面。扩展读取声明的字幕文件和播放器响应，也会尝试恢复播放器此前已加载的英文字幕请求，直接读取失败时，会短暂调用原生播放器加载英文字幕，然后恢复原字幕开关及原先开启的语言，不需要手动点击 Subtitles。每个视频最多自动尝试四次；用户主动切换字幕时优先保留用户的选择。字幕响应为空或格式无法解析时，会显示读取失败并提供 Retry；诊断信息（弹窗 → **Report an issue**）包含具体响应原因，不包含带签名的请求链接。没有英文字幕的视频暂不支持；正在进行的直播请用 **Transcribe**。

Peacock 和 HBO Max 有广告的套餐也能用：广告期间字幕自动隐藏，广告结束后从正确的那一句继续。Peacock 上跳过广告位置时会照常播放那段广告；HBO Max 正片后面的下集预告和花絮不显示字幕。两者自带字幕都可以保持关闭。

Apple TV 上字幕只跟随正片：开头的 Apple TV 标志、正片前的宣传片和片尾卡片期间不显示字幕。Apple TV 自带字幕可以保持关闭。

Paramount+ 的剧集和电影都支持，有广告的套餐也能用：广告和正片前的宣传片期间字幕自动隐藏，结束后从正确的那一句继续。Paramount+ 自带字幕可以保持关闭。

Prime Video（primevideo.com，以及 amazon.com/gp/video 下的视频页面）的剧集、电影和预告片都支持，有广告的 Prime 也能用：广告期间字幕自动隐藏，结束后从正确的那一句继续，自动播放下一集也一样。Prime Video 自带字幕可以保持关闭。如果安装或更新扩展时片子已经在播放，关闭播放器再按一次播放即可。

B 站（www.bilibili.com/video/…）默认关闭（关闭时弹窗里的下载按钮仍可把视频的中文字幕存成文本），在 **Settings → Sites** 里打开后，中文视频会把中文字幕翻译成你选的语言（包括英文）：优先用 UP 主上传的字幕，没有就用 B 站自动生成的字幕，大多数视频都有。分 P 视频的每一 P 都支持。B 站只给登录用户显示字幕，所以要先登录 B 站（免费账号即可）。中文那一行跟着 B 站自己的「字幕」开关：关掉字幕就只显示译文（画面里已经压着中文硬字幕时很有用）。如果你选的语言是简体中文，B 站字幕会原样显示，不做翻译。

**Settings → More → Saved translations → Choose folder…** 可以选择字幕数据库目录，文件保存在其下的 `quill-subtitles-db` 文件夹。SHA-256 根据字幕内容、目标语言、翻译器、模型和服务器生成索引，刷新或字幕下载地址变化不会触发重译。整条轨道一次恢复，只补译缺失部分。浏览器缓存最多 100,000 行，超过时按上面的顺序整个视频清理；目录中的文件永远不会自动清理。文件包含可读的原文、译文和翻译配置，不包含登录令牌或 API key；权限失效时在设置里重连。断开目录或卸载扩展不会删除这些文件；**Clear…** 清除浏览器及已连接目录中的译文，保留原文文件。

弹窗顶部的下载图标可以一键将当前视频字幕导出为 UTF-8 TXT。**默认只导出原文，不带时间戳。** 字幕碎片会拼接为连续文本，每段累计到 100 个单词后，遇到下一个句末标点再换段，段落之间空一行；算法在本地运行，不改写原文，也不调用模型。在 **Settings → Subtitles → Download** 中，可分别勾选 **Start and end time of each line**（每行的起止时间）和 **Translation under each original line**（原文下附译文），设置会自动保存。开启任一选项时保留逐条字幕格式；包含译文时，使用当前所选语言和翻译器的结果，尚未完成的译文会标为 **[Not translated yet]**。

点弹窗右上角的齿轮图标。顶部导航分七页：**Translate**、**Read aloud**、**Transcribe**、**Subtitles**、**Sites**、**Model scores** 和 **More**（已保存的译文、请求数与账户、逐句练习、快捷键）。翻译器分三个标签页：**AI models**（大模型，用你自己的 OpenAI、Claude、Gemini、DeepSeek、Qwen、Kimi、OpenRouter 或其他服务器的 key；会看上下文，译文更自然）、**Translation services**（专门做翻译的服务，用你自己的 DeepL、Azure Translator、Google Cloud、Qwen-MT、Hy-MT3 的 key；大多逐句翻译）、**Free or your plan**（不用 key：Chrome 内置翻译，免费；或登录你的 ChatGPT 套餐；或在自己电脑上运行开源模型）。点一个服务商，旁边就显示它的设置。带勾的 **In use** 是正在使用的翻译器；**Off** 表示选的是它，但翻译器已关闭；**Ready** 表示已设置好；**Sign in again** 表示 Chrome 关闭后 ChatGPT 登录已结束；**Key needed** 表示已保存的 key 读不出来了，请重新粘贴。已经可用的服务商点 **Use** 就切换，完成登录或连接后也会自动切换。设置的末尾会先显示正在做什么，再显示结果。

### 云端翻译和本地模型

在 **Settings** 的 **AI models** 或 **Translation services** 组里点要用的服务商。翻译 API 支持 DeepL、Azure Translator、Google Cloud、Qwen-MT、Hy-MT3；Hy-MT3 要选 key 所属的站点（International 或 China，两边的 key 不通用）；DeepL 要选套餐（Paid 或 Free），Azure 要填资源所在的区域（Global 资源留空）。大模型支持 OpenAI API、Claude API、Gemini、DeepSeek、Qwen、Kimi、OpenRouter（一个 key 用多家模型），以及提供 OpenAI Chat Completions 兼容接口的其他服务或本地模型。使用 Gemini 免费额度时，Google 可能会用你发送的内容改进产品，部分国家和地区不提供服务。

填写自己的 key，在 **Model** 里选模型（列出该服务商当前的模型，**Other model…** 可填任意名称），在 **Thinking** 里选思考强度（只列出该模型支持的档位；标为 recommended 的一档是按模型定的：强模型用最低档就够，多数小模型需要高一些的档位才翻得好，会慢一点、贵一点），点击 **Connect**。连接后再换模型或强度，选中即测试并保存。Qwen 选择 key 所在的区域即可（新加坡、美国、北京、香港；东京、法兰克福等工作区地址选 **Other** 填写）；Kimi 选择 key 所在的平台（International 或 China），两边的 key 不通用；本地模型填写 `http://localhost:端口/v1`，并先启动自己的模型服务。云端连接使用 HTTPS，选定服务后才请求对应权限。API 费用由服务商收取，与聊天产品订阅通常分开。

**Connect** 会发送一句简短的测试请求（可能使用付费额度），测试通过才保存 key 并让字幕改用这个服务；测试失败会提示原因，不会覆盖原来能用的 key。key 加密保存在当前浏览器配置里，重启 Chrome 后仍然有效；设置页只显示最后四位。key 只发给对应服务商的服务器，不会发给视频网站或其他任何地方。更换服务器需要重新填 key，**Remove** 删除 key。加密能防止配置文件夹被拷走后泄露 key，但挡不住已经在你电脑上运行的恶意软件，建议在服务商那里设置消费上限。

### 在自己电脑上用开源模型

免费、私密，下载完之后不用联网。在 **Settings → Free or your plan → Ollama** 里：

1. 安装 [Ollama](https://ollama.com/download)（运行模型的免费软件）。
2. 点 **Copy the line**，在 PowerShell（Windows）或终端（Mac、Linux）里粘贴运行一次。Ollama 默认拒绝浏览器扩展，这一行只放行本扩展，并重新启动 Ollama。
3. 选模型，点 **Download and use**。页面会显示下载进度，可以随时停下，下次接着下载。

列表里写着每个模型要下载多大。模型最好能整个放进显存（Mac 是内存），否则会很慢。我们盲评下来，Gemma 4 12B（8 GB）明显最好：比 Google Cloud 强不少，但不如付费的大模型。Hy-MT3 专做翻译，更快，也有更小的版本。 **Other model…** 可以填 ollama.com 或 Hugging Face 上的任意模型名。

### 听译文（语音朗读）

在 **Settings → Read aloud** 选一个语音服务，填入自己的 key，点 **Connect**。之后译文会跟着字幕念出来，视频自己的声音默认关掉（也可以调低或保持不变，见 **The video's own sound**）。可选 ElevenLabs、Qwen、MiniMax、Google Cloud、Fish Audio 和 Gemini；列表只显示会说你的语言的服务，推荐的排在最前，并写明一集大约多少钱。声线可以在这里挑选和试听；开关、切换服务和声线在这里和弹窗里都可以。弹窗里 **Translate**、**Read aloud** 和 **Transcribe** 各有一个开关：关掉后，它的选项都显示 **Off**，也不再产生费用（关掉 Translate 时只显示原文）。Read aloud 念的是译文，所以要先打开 Translate。

所有角色由同一个声音念。太长的句子会稍微加快，对白很密时会漏掉少数几句。语音服务向你的账号收费：一集中文约 9,000 个字符，其他语言最多约 25,000 个。和付费翻译一样，语音最多提前准备 3 分钟，剩 1.5 分钟时再补，中途不看了也不会为整集付费。念过的句子存在浏览器里，再看不重复收费。音乐和音效与原声在同一条音轨里，会一起关掉。

### 翻译直播

球赛、新闻这类直播没有字幕。这时 Quill Subtitles 可以直接听标签页的声音：语音识别服务边说边写成文字，再由你正在用的翻译器翻译。任何有声音的网页都能用，不限于上面列出的网站。

1. 在 **Settings → Transcribe** 选一个服务，填入自己的 key，点 **Connect**。推荐 ElevenLabs，和 Read aloud 用同一个 key（如果 key 限制了权限，要允许 Speech to Text）。Chrome 会问一次是否允许扩展“读取和更改您在所有网站上的所有数据”：这是 Chrome 对“听标签页声音”的说法，扩展只在你打开 Transcribe 的标签页里使用它。
2. 在新标签页打开直播，点工具栏里的 Quill Subtitles，再打开 **Transcribe**；也可以直接按 **Alt+Shift+L**（Mac 为 Control+Shift+L），全屏时也能用，可在 Settings → Transcribe 更改。关掉开关就停止，关掉标签页也会停止。要不要翻译由 **Translate** 决定，和平时一样；这时 **Read aloud** 是关着的。

原文跟着声音一个词一个词出现，写满一行就往上滚，最新的永远在最下面：我们实测大约比声音晚半秒。原文从不等翻译。译文在旁边跟着走：先用 Chrome 自带的翻译即时垫上（如果它支持你的语言），再逐句换成你选的翻译器的译文，并且用该模型最少的思考量。来不及的句子直接略过，不会补放。**Settings → Transcribe → Rows** 决定画面上保留几行。能识别 50 多种语言的语音，并翻译成列表里的任意语言：先在 Settings → Transcribe 或弹窗里选 **Language spoken**（直播说的语言）。推荐的服务会标出来，不支持这种语言的会变淡。各服务支持哪些语言以它们自己的文档为准；1.51.0 新增的语言还没有用真实语音试过。

暂停时，字幕停在画面上不动；快进或回退时，旧字幕立刻清掉，从新位置重新开始。这需要扩展能看到播放器：从别的网站嵌入的播放器可能看不到（YouTube 的可以），那时暂停约 10 秒后字幕会消失。1.5 倍速以内准确率下降不多；2 倍速时中文会跟不上。

**免费，在自己电脑上运行：** 在同一个列表里选 **Ollama**。它用你的显卡运行开源语音识别模型：不用 key，不花钱，声音不离开你的电脑。先安装 [Ollama](https://ollama.com/download)，复制那一行命令让它允许本扩展访问，再点 **Download and use**。推荐 Qwen3-ASR 1.7B（2.5 GB，约占 3 GB 显存）；LFM3-Audio 2B 更小（1.7 GB），错误稍多。在我们的显卡（16 GB）上，文字比声音晚 0.3 到 0.6 秒。用合成的解说做的小测试里，Qwen3-ASR 英文错词 1% 到 3%，中文错字约 14%。电脑跟不上时会跳过一些话，而不是很晚才显示；实在太慢时，弹窗会直接说明。

识别服务按小时收费（约 $0.12 到 $0.30，见列表），翻译照常计费。同一时间只转写一个标签页：在另一个标签页开始，之前那个就停止。标签页没有声音时不发送任何内容（AssemblyAI 这段时间也收费），连续 5 小时后自动停止。直播字幕不会保存；页面还开着时可以用 **Download original subtitles (.txt)** 存成文本。

### 账户里还剩多少？

这里只显示服务商自己返回的数字，不做任何估算。用普通 key 就能查到的有：DeepSeek、Kimi、Fish Audio、Deepgram 的余额，DeepL 和 ElevenLabs 的剩余字符数，OpenRouter 和 Soniox 的本月用量。数字显示在弹窗底部和设置里该服务的旁边，**Settings → More** 列出全部。

OpenAI、Claude、Gemini、Google Cloud、Azure、Qwen、MiniMax 和 AssemblyAI 不向普通 key 提供这些数据，请到它们自己的网站查看（设置里的 **Manage keys** 会带你过去）。

### API key 安全吗？

安全。key 保存前先用 AES-256-GCM 加密，加密用的钥匙由 Chrome 生成且不可导出。key 只通过 HTTPS 发给你选的服务商，不会发给我们（我们没有服务器），也不会发给视频网站；视频网页和其他扩展都读不到它。设置页只显示最后四位，**Remove** 可随时删除。和所有保存 key 的软件一样，它挡不住已经在你电脑上运行的恶意软件，所以建议在服务商那里设置消费上限。详见 [API key 如何保护](https://jinzhou5042x.github.io/quill-subtitles-public/#api-keys)。

### 实测对比

同一组 36 条英文字幕翻成简体中文，重复 3 次、不用缓存。每窗口 6–10 条字幕的中位耗时：**内置 0.098 秒、Google 0.156 秒、ChatGPT 3.765 秒**。内置有多处俚语直译；Google 在这组样本里表现稳定；ChatGPT 更自然，但有跨行重复或调序；补上已译上下文后，本次人名保持一致。这是单台 Windows 机器的翻译引擎耗时，不是完整播放器延迟或通用准确率。

ChatGPT 的计时来自早先的连接方式，**不代表现在的速度**。

### Google API key 怎么申请

参考 Google 的[官方设置教程](https://docs.cloud.google.com/translate/docs/setup)和[API key 文档](https://docs.cloud.google.com/docs/authentication/api-keys)：

1. 在 [Google Cloud Console](https://console.cloud.google.com/) 新建或选择项目。
2. 为项目启用结算，启用 **Cloud Translation API**。
3. 进入 **APIs & Services → Credentials → Create credentials → API key**。
4. 将 key 的 API 权限限制为 **Cloud Translation API**，检查项目配额；应用限制需要允许扩展发出的请求。
5. 在 **Settings → Translation services** 选 **Google Cloud**，粘贴 key，点击 **Connect**。

使用的是[支持 API key 的 Basic v2](https://docs.cloud.google.com/translate/docs/authentication)，不需要密钥文件或本地程序。使用前查看[官方价格](https://cloud.google.com/translate/pricing)。

### 使用 ChatGPT 订阅

> **只支持个人账号。** Quill Subtitles 只能使用**个人** ChatGPT 账号（Go、Plus、Pro）的额度。ChatGPT **Business、Enterprise、Edu** 工作区不能把额度分享给应用，管理员也没有可以打开的设置。详见下面的[工作账号](#工作账号chatgpt-businessenterpriseedu)。

1. 打开 **Settings**，点 **Free or your plan** 里的 **ChatGPT**。
2. 点击 **Continue with ChatGPT**，允许 Chrome 提示的连接权限。
3. 在 OpenAI 页面登录，授权 Quill Subtitles 使用自己的 ChatGPT 额度。完成后会自动回到设置页，字幕随即改用 ChatGPT。
4. 默认使用 **gpt-6-luna / low**。要换模型，在 **Model** 里直接选，立即生效。

登录途中切回了设置页，可以点 **Return to sign-in** 回到登录标签页，或点 **Cancel** 取消。关掉登录页或等待超时后，设置页会显示原因，可以重新登录。

不需要 API key，也不需要安装本地程序。账号是否支持、模型和额度以 OpenAI 实际返回为准。[Manage usage](https://chatgpt.com/settings/usage) 可以查看分配给扩展的额度。额度用完会暂停，不会偷偷改用单独收费的 API。参见[官方订阅共享说明](https://developers.openai.com/siwc/token-sharing-open-source)。

#### 工作账号（ChatGPT Business、Enterprise、Edu）

**结论：不支持。请用个人账号，或换其他翻译器。**

如果 OpenAI 页面显示 **“Your organization hasn't enabled access for this app”**（错误代码 `3p_delegated_access_policy_denied`），说明你所在的工作区不允许外部应用使用它的 ChatGPT 额度。重新登录或反复重试都不会改变。

**管理员目前打不开这个权限。** 我们在 2026-10-17 检查过 OpenAI 管理后台（Admin Console）：**External access** 页面里，全局管理员只能给应用开放三类权限：**Identity**（身份登录）、**Connected apps**、**ChatGPT Ads**，没有任何一项对应“使用 ChatGPT 额度”。单个应用只有出现在那个列表里才能单独放行；Quill Subtitles 是每个人第一次登录时才各自注册连接，所以不会事先出现在列表里。把组织默认值（Organization defaults）全部设成 **Allowed** 也没用。

可行的办法：

1. **改用个人 ChatGPT 账号。** 在 Settings 的 **Free or your plan → ChatGPT** 里点 **Cancel**，再点 **Continue with ChatGPT**；OpenAI 让你选账号或工作区时，选个人账号，不要选工作区。OpenAI 说明 Go、Plus、Pro 可以在其他应用中使用额度，并且受支持的开源工具对所有 ChatGPT 用户开放（[OpenAI 官方说明](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites)）。
2. **换用其他翻译器：** **Free or your plan** 里的 **Chrome**（免费，无需账号）或 **Ollama**（自己电脑上的开源模型），或 **AI models**（OpenAI API、Claude、Gemini、DeepSeek、Qwen、Kimi、OpenRouter 或本地模型）、**Translation services**（DeepL、Azure Translator、Google Cloud、Qwen-MT、Hy-MT3）组里的服务商。
3. **请 OpenAI 为你的工作区开放。** 目前只有 OpenAI 能处理。联系 [OpenAI Support](https://help.openai.com/)，附上应用名称（Quill Subtitles）、工作区名称、错误代码，以及 OpenAI 错误页上显示的请求 ID（如有）。

登录凭据只留在内存里。彻底退出 Chrome 或重新加载扩展后，需要选择保存的账号重新登录；关掉设置标签页不影响使用。**Sign out** 会退出当前扩展并请求 OpenAI 撤销令牌，其他应用的登录独立。扩展会保存账号名称等信息，方便下次连接。

### 遇到问题

如果要清除已保存的译文：**Settings → More → Saved translations → Clear…**。没有字幕时，先打开播放器的英文字幕并刷新。语言包不可用时，更新桌面版 Chrome 或选择云端服务。翻译暂停时，弹窗会说明原因，并给出对应的按钮：**Retry**、**Open settings** 或 **Manage ChatGPT usage**；视频上也会显示几秒原因。在设置里清除翻译缓存不会删除 key。

[提交 issue](https://github.com/jinzhou5042x/quill-subtitles-public/issues)可以点弹窗里的 **Report an issue**：它会先复制诊断信息，粘贴进去即可。请写上系统与浏览器版本以及复现步骤；发布前检查内容，issue 是公开的。

## Español

Subtítulos bilingües para YouTube, Netflix, HBO Max, Apple TV, Paramount+, Prime Video, Peacock, Hulu, Disney+ (incluido el contenido de Hulu en Disney+), Tubi, The Roku Channel y Pluto TV. El video debe tener subtítulos en inglés; en Bilibili e iQIYI (desactivados hasta que los actives en **Settings → Sites**), los videos chinos con subtítulos en chino.

[Chrome Web Store](https://chromewebstore.google.com/detail/bpfhbkkdmommobklkndkfagejfpbnjno) · [Reportar un problema](https://github.com/jinzhou5042x/quill-subtitles-public/issues) · [Términos y privacidad](https://jinzhou5042x.github.io/quill-subtitles-public/)

### Empezar

1. [Instala la extensión desde Chrome Web Store](https://chromewebstore.google.com/detail/bpfhbkkdmommobklkndkfagejfpbnjno) en Chrome para escritorio.
2. Abre un video con subtítulos en inglés y elige tu idioma en la extensión.
3. Deja **Chrome** como traductor. Si aparece el botón azul **Start … subtitles** sobre el video, púlsalo y espera a que Chrome descargue el idioma (solo una vez).

En Windows, macOS y Linux solo necesitas la extensión de Chrome para escritorio. No hay un programa adicional que descargar o ejecutar. La traducción del navegador no necesita cuenta ni clave; Chrome prepara el paquete de idioma en la página del video la primera vez. Ocupa espacio local, pero no requiere un instalador aparte. La disponibilidad depende del navegador, el idioma y las políticas de tu organización. Si no está disponible, puedes elegir un proveedor en la nube; nunca se cambia automáticamente a uno de pago.

Arrastra los subtítulos hacia arriba o abajo para moverlos (**Settings → Subtitles → Position** hace lo mismo con botones; también puedes arrastrar la vista previa allí). **Size** ajusta el tamaño de las dos líneas, con el control deslizante o sus botones − y +, y sigue el tamaño de la imagen, así que se ve igual en una ventana pequeña y en pantalla completa. **Settings → Subtitles → Show** elige la traducción y el original, solo la traducción o solo el original (que no traduce nada). **Hide the translation** la difumina hasta que pasas el puntero por los subtítulos (en pantalla táctil, tócalos; en el video, **H** la muestra o la difumina), para practicar la escucha, y **Translation color**, **Original color**, **Font**, **Weight**, **Text edge** (sombra suave o contorno) y **Background** cambian el aspecto de las líneas (el último punto, multicolor, abre una paleta con más colores o cualquier color que quieras). **Speed** reproduce el video de 0,5× a 2× en pasos de 0,05, con el control deslizante o sus botones − y + (los anuncios siempre van a velocidad normal). Para practicar shadowing, en **Settings → More → Line by line**, **Pause after each line** detiene el video al final de cada línea, **Play each line** reproduce cada una 1, 2, 3 o 5 veces o hasta que pases a otra, y en el video **A**, **S** y **D** van a la línea anterior, repiten la actual y pasan a la siguiente; **P** activa o desactiva la pausa tras cada línea. Con la pausa activada vas línea a línea: tras una línea, **Space** o **Enter** reproduce la siguiente, y **Backspace** la anterior en cualquier momento. Ahí también están todas las teclas. La traducción empieza en la línea que está en pantalla y avanza, un lote cada vez; después completa lo anterior, incluso con el video en pausa o durante un anuncio. Con un traductor de pago (una clave de API o ChatGPT) va como mucho 3 minutos por delante de donde estás, y por detrás solo completa los 3 últimos minutos, así que dejar un episodio a medias o saltar hacia delante no paga lo que te saltas; el traductor de Chrome traduce todo el vídeo. Un traductor de pago envía hasta 4 solicitudes a la vez (**Settings → More → Requests at once**, de 1 a 8). Si saltas a una parte aún sin traducir, la traducción va contigo; las primeras líneas pueden tardar un momento, sobre todo con un LLM; mientras tanto muestran la traducción de Chrome si ya tiene tu idioma, que se reemplaza en cuanto llega la tuya. La ventana de la extensión muestra cuántas líneas están listas. Se guardan hasta 100.000 líneas en el navegador y se reutilizan al recargar. Una conexión caída, un tiempo de espera agotado o un error del servidor se reintentan solos unas pocas veces (a los 3, 15 y 60 segundos); después la traducción se pausa con **Retry** para evitar reintentos de pago continuos. Lo que solo tú puedes resolver (una clave, un inicio de sesión, la cuota) pausa al momento y la ventana de la extensión ofrece cómo resolverlo.

La [traducción integrada de Chrome](https://developer.chrome.com/docs/ai/translator-api) usa un modelo local distinto de Google Cloud. Google Cloud fue rápido y resolvió bien los modismos de nuestra pequeña prueba. Los LLM reciben diálogo cercano y suelen sonar más naturales, pero tardan más y pueden repetir contenido entre subtítulos o variar los nombres. No se admiten navegadores móviles; para emisiones en directo, usa [Transcribe](#traducir-una-emisión-en-directo). En Netflix, también con anuncios, los subtítulos se ocultan durante los anuncios y siguen en la línea correcta después. Salvo en Hulu y Disney+, los subtítulos propios del reproductor se ocultan mientras Quill Subtitles muestra los suyos (su ajuste no cambia y vuelven al desactivar Quill Subtitles); en Hulu y Disney+, desactívalos tú. Cada línea ocupa hasta tres filas a tu tamaño; solo una más larga hace más pequeñas las dos líneas. Dos personajes o dos líneas a la vez comparten la fila, separados por una barra fina. Una línea puede ser tan ancha como el video, y las líneas suben mientras se ven los controles del reproductor.

En el video, **−** reduce la velocidad y **+** (o **=**) la aumenta en 0,05×, entre 0,5 y 2×. **R** vuelve a 1× (**0** sigue siendo la tecla del reproductor). También funciona el teclado numérico, y las letras funcionan con cualquier distribución de teclado. La velocidad aparece en el video y se guarda en la ventana de la extensión. Los atajos no interfieren con la escritura, los anuncios ni el zoom del navegador.

### Ajustes

YouTube admite videos grabados, listas, Shorts y reproductores insertados abiertos directamente, con subtítulos en inglés manuales o automáticos. La extensión lee los archivos declarados y las respuestas del reproductor y puede recuperar una solicitud de subtítulos ya cargada. Si falla la lectura directa, carga brevemente los subtítulos en inglés mediante el reproductor y restaura el interruptor y el idioma activo anteriores, sin necesidad de pulsar Subtitles. Se intenta automáticamente hasta cuatro veces por video y los cambios explícitos del usuario tienen prioridad. Si la respuesta está vacía o no se puede interpretar, muestra un error de lectura y Retry; los diagnósticos (**Report an issue** en la ventana) incluyen el motivo sin enlaces firmados. Los videos sin subtítulos en inglés no se admiten; las emisiones en directo funcionan solo con **Transcribe**.

En Peacock y HBO Max también funcionan los planes con anuncios: los subtítulos desaparecen durante cada pausa publicitaria y siguen en la línea correcta después. En Peacock, al saltar más allá de un anuncio, Peacock lo reproduce como siempre. En HBO Max, el avance del siguiente episodio y los extras tras el episodio no muestran subtítulos. Los subtítulos propios de ambos pueden quedarse desactivados.

En Apple TV, los subtítulos siguen al episodio o la película: no se muestran durante el logotipo de Apple TV, la promoción previa ni los créditos finales. Los subtítulos propios de Apple TV pueden quedarse desactivados.

En Paramount+ funcionan episodios y películas, también con planes con anuncios: los subtítulos desaparecen durante cada pausa publicitaria y la promoción previa, y siguen en la línea correcta después. Los subtítulos propios de Paramount+ pueden quedarse desactivados.

En Prime Video (primevideo.com y las páginas de video de amazon.com, en amazon.com/gp/video) funcionan episodios, películas y avances, también Prime con anuncios: los subtítulos desaparecen durante cada pausa publicitaria y siguen en la línea correcta después, también cuando el siguiente episodio empieza solo. Los subtítulos propios de Prime Video pueden quedarse desactivados. Si la extensión se instaló o actualizó mientras ya se reproducía un título, cierra el reproductor y pulsa Reproducir de nuevo.

En Bilibili (www.bilibili.com/video/…), que se activa en **Settings → Sites** (está desactivado hasta que lo actives; mientras tanto, el botón de descarga del popup sigue guardando los subtítulos en chino como texto), los videos chinos reciben la traducción de sus subtítulos en chino a tu idioma, inglés incluido: los del autor del video o los automáticos de Bilibili, que tiene la mayoría. Funcionan todas las partes de un video de varias partes. Bilibili muestra subtítulos solo a usuarios con sesión iniciada: inicia sesión en Bilibili primero (una cuenta gratuita). El interruptor 字幕 del propio Bilibili decide la línea en chino: apagado, solo se muestra la traducción (útil cuando el chino ya está incrustado en la imagen).

En **Settings → More → Saved translations → Choose folder…** puedes guardar originales y traducciones en una subcarpeta `quill-subtitles-db`. El índice SHA-256 depende del contenido, idioma, traductor, modelo y servidor. Al recargar se restaura toda la pista y solo se traduce lo que falta. Para traducir un video de nuevo (tras cambiar de modelo o si la traducción salió mal), pulsa **Translate again** en la parte inferior de la ventana y confirma: borra las traducciones guardadas de ese video con el traductor en uso y empieza de nuevo desde donde estás. El navegador guarda hasta 100.000 líneas; al pasar de ahí borra videos enteros, primero los que menos probablemente volverás a ver: Shorts, luego videos vistos hasta el final y por último los que dejaste a medias (lo visto en los últimos 7 días solo si no queda nada más). La carpeta nunca se limpia sola, conserva los archivos aunque desinstales la extensión y no guarda claves ni tokens. **Clear…** borra las traducciones del navegador y la carpeta conectada; conserva los originales.

El icono de descarga exporta los subtítulos del video como TXT UTF-8, en orden. **Por defecto, solo contiene el original, sin marcas de tiempo.** Los fragmentos se unen en párrafos: después de 100 palabras, se separa en el siguiente final de frase, con una línea en blanco. El proceso es local y no reescribe el original ni llama a un modelo. En **Settings → Subtitles → Download**, activa por separado **Start and end time of each line** e **Translation under each original line**; cualquiera de estas opciones conserva el formato por subtítulo. Las opciones se guardan para futuras descargas. Al incluir traducción, se usan el idioma y traductor seleccionados; las traducciones pendientes se marcan **[Not translated yet]**.

Pulsa el icono del engranaje arriba en la ventana de la extensión. Sus vistas están arriba: **Translate**, **Read aloud**, **Transcribe**, **Subtitles**, **Sites**, **Model scores** y **More** (traducciones guardadas, solicitudes y cuentas, línea por línea, teclas). Los traductores están en tres pestañas: **AI models** (tu propia clave de OpenAI, Claude, Gemini, DeepSeek, Qwen, Kimi, OpenRouter u otro servidor: leen la escena y mantienen el tono), **Translation services** (tu propia clave de DeepL, Azure Translator, Google Cloud, Qwen-MT o Hy-MT3: hechos solo para traducir, casi siempre línea por línea) y **Free or your plan** (el traductor de Chrome, integrado y gratis; tu plan de ChatGPT; o un modelo abierto en tu equipo). Pulsa un proveedor para ver su configuración junto a la lista. **In use** con una marca indica el traductor en uso; **Off**, ese mismo mientras el traductor está apagado; **Ready**, uno configurado; **Sign in again**, que la sesión de ChatGPT terminó al cerrar Chrome; **Key needed**, que la clave guardada ya no se puede leer: pégala de nuevo. **Use** cambia a un proveedor que ya está listo, y al terminar una configuración se cambia automáticamente. Al final de cada configuración se indica qué está haciendo y qué pasó.

### Proveedores

En **Settings** puedes configurar servicios de traducción (DeepL, con su plan; Azure Translator, con la región de tu recurso; Google Cloud, Qwen-MT y Hy-MT3) o modelos de lenguaje: OpenAI API, Claude API, Gemini, DeepSeek, Qwen, Kimi, OpenRouter (una clave para modelos de muchas empresas) o un servidor compatible con OpenAI Chat Completions. En el nivel gratuito de Gemini, Google puede usar lo que envías para mejorar sus productos, y no está disponible en todos los países. Pulsa tu proveedor en **AI models** o **Translation services**, introduce tu clave, elige el modelo en **Model** (los modelos actuales del proveedor; **Other model…** admite cualquier nombre) y el nivel en **Thinking** (solo los que acepta ese modelo; el marcado como recommended es el adecuado para subtítulos con ese modelo: a los modelos potentes les basta el más bajo; la mayoría de los pequeños traduce mejor con más, algo más lento y caro) y pulsa **Connect**. Una vez conectado, un nuevo modelo o nivel se prueba y se guarda al elegirlo. En Qwen elige la región de tu clave (Singapur, EE. UU., Pekín, Hong Kong; **Other** para la URL de un espacio de trabajo) y en Kimi, su plataforma (International o China); para un modelo local, usa `http://localhost:PUERTO/v1` y arranca tu propio servidor. Las conexiones remotas requieren HTTPS.

La clave se guarda cifrada en este perfil del navegador y se conserva al reiniciar Chrome; los ajustes muestran solo sus cuatro últimos caracteres. Solo se envía al servidor del proveedor, nunca al sitio del video. **Remove** la elimina. Cambiar de servidor requiere introducirla de nuevo. El cifrado protege una copia de la carpeta del perfil, no frente a malware que ya se ejecute en tu equipo: fija un límite de gasto con tu proveedor. **Connect** envía una petición de prueba pequeña que puede consumir cuota de pago; solo se guarda una clave que responde, y entonces los subtítulos pasan a usar ese servicio. Una clave que falla nunca sustituye a una que funciona. La facturación API es independiente de las suscripciones de chat.

### Modelos abiertos en tu equipo

Gratis, privado y sin internet una vez descargado. En **Settings → Free or your plan → Ollama**:

1. Instala [Ollama](https://ollama.com/download), el programa gratuito que ejecuta el modelo.
2. Pulsa **Copy the line** y pega la línea una vez en PowerShell (Windows) o Terminal (Mac, Linux). Ollama rechaza las extensiones del navegador hasta que se le indica; la línea solo permite esta extensión y reinicia Ollama.
3. Elige un modelo y pulsa **Download and use**. La página muestra el progreso y permite parar la descarga, que luego continúa donde quedó.

La lista indica cuánto descarga cada modelo. Conviene que quepa en la memoria de la tarjeta gráfica (en un Mac, en su memoria); si no, es lento. En nuestra prueba a ciegas, Gemma 4 12B (8 GB) fue con diferencia el mejor: claramente por encima de Google Cloud, sin llegar a los modelos de pago. Hy-MT3, hecho solo para traducir, es más rápido y tiene versiones más pequeñas. **Other model…** admite cualquier nombre de ollama.com o Hugging Face.

### Escuchar la traducción

En **Settings → Read aloud**, elige un servicio de voz, pega tu propia clave y pulsa **Connect**. Las líneas traducidas se leen en voz alta al ritmo de los subtítulos y el sonido del video se apaga (o queda bajo, o sin cambios: **The video's own sound**). Los servicios son ElevenLabs, Qwen, MiniMax, Google Cloud, Fish Audio y Gemini; la lista muestra los que hablan tu idioma, primero el recomendado, con lo que cuesta un episodio. Ahí mismo puedes elegir una voz de tu idioma y probarla; se activa, se desactiva o se cambia de servicio y de voz ahí o en la ventana de la extensión. En ella **Translate**, **Read aloud** y **Transcribe** tienen cada uno su interruptor: apagado, todo lo suyo dice **Off** y no gasta nada (sin Translate se muestra solo el original). Read aloud lee la traducción, así que necesita Translate.

Una sola voz lee a todos los personajes. Una línea demasiado larga se lee algo más rápido y, en diálogos muy densos, alguna se omite. El servicio cobra a tu cuenta: un episodio son unos 9.000 caracteres en chino y hasta 25.000 en otros idiomas. Como una traducción de pago, la voz se prepara hasta 3 minutos por delante y sigue cuando queda minuto y medio, así que no pagas entero un episodio que dejas a medias. Las líneas ya leídas se guardan en el navegador y no se cobran otra vez. La música y los efectos forman parte del sonido del video y se apagan con él.

### Traducir una emisión en directo

Los partidos, las noticias y otras emisiones en directo no tienen subtítulos. Quill Subtitles puede escuchar la pestaña: un servicio de reconocimiento de voz escribe lo que se dice, según se dice, y el traductor que ya usas lo traduce. Funciona en cualquier página con sonido, no solo en los sitios de arriba.

1. En **Settings → Transcribe**, elige un servicio, pega tu propia clave y pulsa **Connect**. Se recomienda ElevenLabs, con la misma clave que Read aloud (una clave restringida necesita acceso a Speech to Text). Chrome pregunta una vez si la extensión puede «leer y modificar todos tus datos en todos los sitios web»: así llama a escuchar una pestaña. La extensión solo lo usa en las pestañas donde activas Transcribe.
2. Abre la emisión en una pestaña nueva, pulsa Quill Subtitles en la barra de herramientas y activa **Transcribe**; o pulsa **Alt+Shift+L** (Mac: Control+Shift+L), también en pantalla completa; se puede cambiar en Settings → Transcribe. El mismo interruptor lo termina; cerrar la pestaña, también. Si se traduce o no lo decide **Translate**, como siempre; **Read aloud** queda apagado mientras tanto.

Las palabras corren por la imagen según se dicen y suben fila a fila, siempre con lo último abajo: en nuestra prueba, medio segundo por detrás de la voz. Nunca esperan a la traducción, que corre a su lado: primero la del propio Chrome, si tiene tu idioma, y después, frase a frase, la del traductor que elegiste, con el mínimo razonamiento de su modelo. Lo que llegaría tarde se omite. **Rows** en Settings → Transcribe decide cuánto queda en la imagen. Reconoce el habla en más de 50 idiomas y la traduce a cualquiera de la lista: elige primero **Language spoken** en Settings → Transcribe o en la ventana. El servicio recomendado para ese idioma queda marcado y los que no lo conocen, atenuados. Los idiomas de cada servicio salen de su propia documentación; los añadidos en la 1.51.0 aún no se han probado con voz real.

Al pausar, las palabras se quedan donde están; al saltar atrás o adelante, las viejas desaparecen y se empieza de nuevo allí. Para eso la extensión tiene que ver el reproductor: uno insertado desde otro sitio web puede estar cerrado para ella (el de YouTube no), y entonces las palabras desaparecen unos 10 segundos después de la pausa. Hasta 1,5× se pierde poca precisión; a 2×, el chino se queda atrás.

**Gratis, en tu propio equipo:** elige **Ollama** en la misma lista. Ejecuta un modelo abierto de reconocimiento de voz en tu tarjeta gráfica: sin clave, sin coste, y el sonido no sale de tu equipo. Instala [Ollama](https://ollama.com/download), copia la línea que deja entrar a esta extensión y pulsa **Download and use**. Recomendamos Qwen3-ASR 1.7B (2,5 GB, unos 3 GB de memoria gráfica); LFM3-Audio 2B es más pequeño (1,7 GB) y se equivoca algo más. En nuestra tarjeta (16 GB) las palabras llegaron entre 0,3 y 0,6 segundos por detrás de la voz. En nuestra breve prueba con comentarios sintéticos, Qwen3-ASR falló entre el 1 y el 3 % de las palabras en inglés y cerca del 14 % de los caracteres chinos. Un equipo que no da abasto omite palabras en vez de mostrarlas tarde, y la ventana avisa si es demasiado lento.

El servicio cobra por hora (entre unos $0.12 y $0.30, según la lista) y tu traductor, como siempre. Se transcribe una sola pestaña a la vez: al empezar en otra, la primera se detiene. No se envía nada mientras la pestaña está en silencio (AssemblyAI cobra también ese tiempo), y se detiene sola a las 5 horas. Las líneas en directo no se guardan; **Download original subtitles (.txt)** las guarda como texto mientras la página siga abierta.

### ¿Cuánto me queda en la cuenta?

La extensión muestra lo que dice el propio servicio y no estima nada. Con una clave normal, DeepSeek, Kimi, Fish Audio y Deepgram indican tu saldo; DeepL y ElevenLabs, los caracteres que quedan; OpenRouter y Soniox, lo usado este mes. Aparece al pie de la ventana de la extensión, junto al servicio en Settings y, para todos, en **Settings → More**.

OpenAI, Claude, Gemini, Google Cloud, Azure, Qwen, MiniMax y AssemblyAI no lo dicen a una clave normal: consulta tu cuenta en sus páginas (**Manage keys** en Settings te lleva allí).

### ¿Está segura mi clave API?

Sí, para este uso. La clave se cifra (AES-256-GCM) antes de guardarse en tu equipo, con una clave de cifrado que Chrome mantiene no exportable. Solo se envía por HTTPS al proveedor que elegiste, nunca a nosotros (no tenemos servidor) ni al sitio del video; ni las páginas de video ni otras extensiones pueden leerla. Los ajustes muestran solo sus cuatro últimos caracteres y **Remove** la elimina. Como cualquier aplicación que guarda una clave, no puede protegerla de malware que ya se ejecute en tu equipo: fija un límite de gasto con tu proveedor. Detalles: [Cómo se protege tu clave API](https://jinzhou5042x.github.io/quill-subtitles-public/#api-keys).

### Comparación medida

Tradujimos las mismas 36 líneas del inglés al chino simplificado, tres veces y sin caché. Mediana por ventana de 6–10 líneas: **navegador 0,098 s**, **Google 0,156 s**, **ChatGPT 3,765 s**. El navegador cometió errores literales con modismos; Google funcionó bien en esta muestra; ChatGPT sonó más natural, pero repitió o desplazó contenido entre líneas. El contexto con traducciones anteriores mantuvo los nombres de la prueba consistentes en la versión final. Son tiempos del motor en un solo equipo Windows, no una puntuación general de precisión ni la latencia completa del reproductor.

El tiempo de ChatGPT viene de una forma anterior de conexión: **no mide la actual**.

### Conseguir una clave de Google

Sigue la [guía oficial de configuración](https://docs.cloud.google.com/translate/docs/setup) y la [documentación de claves API](https://docs.cloud.google.com/docs/authentication/api-keys):

1. Crea o selecciona un proyecto en [Google Cloud Console](https://console.cloud.google.com/).
2. Activa la facturación y **Cloud Translation API**.
3. Ve a **APIs & Services → Credentials → Create credentials → API key**.
4. Limita la clave a **Cloud Translation API** y revisa las cuotas. Las restricciones de aplicación deben permitir peticiones de la extensión.
5. En **Settings → Translation services**, elige **Google Cloud**, pega la clave y pulsa **Connect**.

Usamos [Basic v2, compatible con claves API](https://docs.cloud.google.com/translate/docs/authentication). No hace falta un archivo de credenciales ni un programa local. Consulta los [precios de Google](https://cloud.google.com/translate/pricing).

### Usar tu suscripción de ChatGPT

> **Solo cuentas personales.** Quill Subtitles puede usar el plan de una cuenta **personal** de ChatGPT (Go, Plus o Pro). Un espacio de trabajo **Business, Enterprise o Edu** no puede compartir su plan con apps y su administrador no tiene ningún ajuste para permitirlo. Consulta [Cuentas de trabajo](#cuentas-de-trabajo-chatgpt-business-enterprise-edu).

1. Abre **Settings** y pulsa **ChatGPT** en la pestaña **Free or your plan**.
2. Pulsa **Continue with ChatGPT** y concede el permiso de conexión que pide Chrome.
3. Inicia sesión en la página de OpenAI y autoriza a Quill Subtitles a usar tu plan. Volverás a la configuración automáticamente y los subtítulos pasarán a usar ChatGPT.
4. El modelo predeterminado es **gpt-6-luna / low**. Para cambiarlo, elige otro en **Model**; se guarda al instante.

Mientras inicias sesión, **Return to sign-in** te lleva de vuelta a esa pestaña y **Cancel** cancela el intento. Si cierras la pestaña o se agota el tiempo, verás el motivo y podrás volver a intentarlo.

No necesitas clave API ni programa local. OpenAI determina qué cuentas, modelos y límites están disponibles. Consulta la cuota compartida con la extensión en [Manage usage](https://chatgpt.com/settings/usage). Al agotarse, la traducción se pausa; no cambia a una API de pago. Más información en la [documentación oficial](https://developers.openai.com/siwc/token-sharing-open-source).

#### Cuentas de trabajo (ChatGPT Business, Enterprise, Edu)

**En resumen: no es compatible. Usa una cuenta personal u otro traductor.**

Si la página de OpenAI dice **“Your organization hasn't enabled access for this app”** (error `3p_delegated_access_policy_denied`), tu espacio de trabajo no permite que apps externas usen su plan de ChatGPT. Volver a iniciar sesión o reintentar no lo cambia.

**Un administrador no puede activarlo.** Lo comprobamos en la consola de administración de OpenAI el 2026-10-17. En **External access**, un administrador global solo puede permitir tres tipos de acceso: **Identity**, **Connected apps** y **ChatGPT Ads**. Ninguno cubre el uso del plan de ChatGPT. Solo se pueden permitir apps concretas si aparecen en esa lista. Quill Subtitles registra su propia conexión la primera vez que cada persona inicia sesión, así que nunca aparece ahí de antemano. Poner los valores predeterminados de la organización en **Allowed** tampoco sirve.

Qué funciona:

1. **Usa tu cuenta personal de ChatGPT.** En Settings, en **Free or your plan → ChatGPT**, pulsa **Cancel** y después **Continue with ChatGPT**. Cuando OpenAI pregunte qué cuenta o espacio de trabajo usar, elige la personal, no la de trabajo. OpenAI ofrece el uso del plan en otras apps con Go, Plus y Pro, y dice que las herramientas de código abierto compatibles están disponibles para todos los usuarios de ChatGPT ([documentación de OpenAI](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites)).
2. **Usa otro traductor:** **Chrome** (gratis, sin cuenta) u **Ollama** (un modelo abierto en tu equipo) en la pestaña **Free or your plan**, o un proveedor de **AI models** (OpenAI API, Claude, Gemini, DeepSeek, Qwen, Kimi, OpenRouter o un modelo local) o de **Translation services** (DeepL, Azure Translator, Google Cloud, Qwen-MT, Hy-MT3).
3. **Pide a OpenAI que lo permita para tu espacio de trabajo.** Por ahora solo OpenAI puede hacerlo. Contacta con [OpenAI Support](https://help.openai.com/) indicando la app (Quill Subtitles), el espacio de trabajo, el código de error y el ID de solicitud que muestre la página de error de OpenAI, si lo hay.

Las credenciales permanecen en memoria mientras Chrome está abierto. Tras cerrar Chrome por completo o recargar la extensión, vuelve a iniciar sesión con la cuenta guardada. Cerrar la pestaña de ajustes no cierra la sesión. **Sign out** cierra la sesión de esta extensión y solicita a OpenAI que revoque su token; las sesiones de otras aplicaciones son independientes. Se guardan las etiquetas de las cuentas para facilitar el próximo acceso.

### Problemas

Si faltan subtítulos, activa los subtítulos en inglés del reproductor y recarga. Actualiza Chrome o elige un proveedor en la nube si la traducción local no está disponible. Cuando la traducción se pausa, la ventana de la extensión muestra el motivo y el botón que ayuda: **Retry**, **Open settings** o **Manage ChatGPT usage**. **Settings → More → Saved translations → Clear…** borra las traducciones guardadas, sin borrar tus claves.

Para [reportar un fallo](https://github.com/jinzhou5042x/quill-subtitles-public/issues), usa **Report an issue** en la ventana de la extensión: copia los diagnósticos para que los pegues. Añade las versiones del sistema y navegador y los pasos para reproducirlo. Revisa el contenido antes de publicarlo: los issues son públicos.
