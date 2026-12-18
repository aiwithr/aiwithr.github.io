---
layout: article
title: "এডিটর ছাড়াই ভিডিও এডিটিং: নিজের পিসিতে এআই এজেন্ট দিয়ে পুরো কাজ, কম টোকেনে"
date: 2026-12-04T12:00:00+06:00
modified: 2026-12-19T00:25:00+06:00
categories: articles
alternate_en: /articles/local-video-editing-guide/
excerpt: "এডিটর ছাড়াই নিজের পিসিতে এআই এজেন্ট দিয়ে ভিডিও এডিটিং গাইড।"
tags: ["ভিডিও এডিটিং", "এআই এজেন্ট", "FFmpeg", "Whisper", "HyperFrames", "GSAP", "Google Antigravity", "Python", "লোকাল এআই"]
image:
  feature:
  teaser: local-video-editing-bn-teaser.jpg
  thumb: local-video-editing-bn-teaser.jpg
---

{% include toc.html %}

*Read in English: [Video Editing Without a Video Editor: Do It All on Your Own PC with an AI Agent →]({{ site.url }}/articles/local-video-editing-guide/)*

*যেকোনো এজেন্ট হার্নেসে চলবে: `Claude Code`, `Google Antigravity`, `OpenCode`, `Command Code`, কিংবা `OpenRouter` টোকেন দিয়ে চালানো যেকোনো এজেন্ট, যেটা ফাইল পড়তে আর কমান্ড চালাতে পারে।*

**টুল:** `FFmpeg` · `HyperFrames` · `Whisper` · `Python` · আপনার এজেন্ট

---

## শুরুর গল্প: টাইমলাইনটা গেল কোথায়?

অনেক বছর আমার ভিডিও এডিটিং মানেই ছিল `DaVinci Resolve`। মনিটরের নিচ বরাবর লম্বা টাইমলাইন, তার ওপর অডিওর ওয়েভফর্ম, আর মাউস দিয়ে প্লেহেড টেনে টেনে খোঁজা - ঠিক কোন শব্দে কার্ডটা ঢুকবে। সাত মিনিটের একটা ভিডিওতে আট-দশটা কার্ড বসাতে গিয়েই সন্ধ্যা পার হয়ে যেত। কাজ চলত, কিন্তু প্রতিটা সিদ্ধান্ত নিতে হতো চোখ আর হাত দিয়ে।

তারপর এল `DaVinci Resolve`-এর এমসিপি সার্ভার। এজেন্ট এবার নিজেই Resolve চালাচ্ছে, ক্লিপ কাটছে, টাইটেল বসাচ্ছে। শুনতে দারুণ। কিন্তু পেছনে তখনো ওই ভারী সফটওয়্যারটা খোলা, র‍্যাম হাওয়া হয়ে যাচ্ছে, আর এজেন্ট আসলে মানুষের জন্য বানানো একটা ইন্টারফেসের সাথে ধস্তাধস্তি করছে।

ফাস্ট-ফরওয়ার্ড আজকের দিনে। আমার সর্বশেষ বই রিভিউটা বানালাম কোনো ভিডিও এডিটর না খুলেই। হাতে ছিল ক্যামেরার ফুটেজ, আলাদা করে প্রসেস করা একটা WAV ফাইল, আর একটা টার্মিনাল। স্ক্রিনে টাইমলাইন নেই, প্লেহেড নেই। আছে শুধু একটা টেক্সট ফাইল, যেখানে সেকেন্ডের হিসাবে আমার নিজের বলা কথাগুলো সাজানো।

প্রথম ঝামেলাটা এল ওখান থেকেই। `Whisper` দিয়ে প্রথমবার ট্রান্সক্রাইব করার পর দেখি, আমার বলা অনেক বাক্য স্রেফ উধাও। ৩০ সেকেন্ডের উইন্ডোতে বাংলা অডিও দিলে মডেলটা চুপচাপ অনেক কথা ফেলে দিচ্ছে। এডিটরে থাকলে সাথে সাথে চোখে পড়ত, ওয়েভফর্মে তো কথা আছে। কিন্তু এজেন্টের সামনে কোনো ওয়েভফর্ম নেই। যে কথা ট্রান্সক্রিপ্টে নেই, এজেন্টের দুনিয়ায় সেটা কখনো বলাই হয়নি। সেখানে কার্ডও বসবে না, সাবটাইটেলও না।

সেদিনই বুঝলাম, টাইমলাইনটা হারায়নি। শুধু জায়গা বদলেছে। আগে সেটা ছিল চোখে দেখার জিনিস, এখন সেটা পড়ার জিনিস। আর এই নতুন টাইমলাইনের মেরুদণ্ড মানে ব্যাকবোন হলো দুটো জিনিস: `Whisper`-এর ট্রান্সক্রিপ্ট আর তার টাইমিং।

এই গাইডে পুরো ওয়ার্কফ্লোটা দিলাম, যাতে আপনিও নিজের পিসিতে, নিজের হাতে কাজটা করতে পারেন আর প্রতিটা ধাপের পেছনের কারণটা বুঝতে পারেন।

লোকাল এআই দিয়ে ভিডিও এডিটিংয়ের মূল ধারণা ও হাতে-কলমে ডেমোটি ভিডিওতে দেখতে পারেন নিচে:

<iframe width="560" height="315" src="//www.youtube.com/embed/ZLtDlC7Ab2w" title="Local AI for Video Editing | বাংলা" frameborder="0" allowfullscreen> </iframe>

---

## ১. মূল কথা: সবকিছু আপনার পিসিতেই

আগে `DaVinci Resolve`-এ যেভাবে লোকালি এডিট করতাম, এখানেও দর্শনটা একই। ফুটেজ, অডিও, রেন্ডার - সবকিছু থাকবে আপনার নিজের পিসিতে। কোনো ক্লাউড রেন্ডার নেই, কোনো ফুটেজ আপলোড নেই। মডেলের কাছে যাবে শুধু ছোট ছোট টেক্সট, আর মাঝে মাঝে একটা ছোট ছবি।

তফাত একটাই: এডিটরটাই নেই। তার জায়গায় কয়েকটা ছোট টুল, যাদের প্রত্যেকে একটা করে কাজ খুব ভালো পারে। `FFmpeg` কাটবে, কালার গ্রেড করবে, কার্ড আর সাবটাইটেল বসাবে, এনকোড করবে। `Whisper` আপনার অডিও শুনে টাইমস্ট্যাম্পসহ লেখা বানাবে। `HyperFrames` এইচটিএমএল দিয়ে অ্যানিমেটেড কার্ড বানিয়ে ট্রান্সপারেন্ট ভিডিও হিসেবে রেন্ডার করবে। `Python` স্ক্রিপ্টগুলো সিঙ্ক আর সাবটাইটেলের হিসাব করবে। আর এজেন্ট করবে চিন্তার কাজটা।

এজেন্ট খরুচে হয়ে ওঠে তখন, যখন সে কিছু 'দেখে': লম্বা লগ, বড় ফাইল, চলমান রেন্ডার। আর সস্তা থাকে, যখন সে একবার একটা ছোট স্ক্রিপ্ট লিখে দেয় আর পরে শুধু ছোট সামারি পড়ে। তাই এই ওয়ার্কফ্লোতে কাজ ভাগ হচ্ছে এভাবে:

- **আপনি** চালাবেন ভারী আর লম্বা কাজগুলো: ট্রান্সক্রিপশন, কার্ড রেন্ডার, ফাইনাল এনকোড।
- **এজেন্ট** করবে সেই কাজগুলো, যেগুলো সহজে অটোমেট করা যায় না: ট্রান্সক্রিপ্ট পরিষ্কার করা, আপনার বলা কথার সাথে মিলিয়ে কার্ডের টাইমিং ঠিক করা, আর কন্ট্যাক্ট শিট দেখে সমস্যা ধরা।

> **নামের ব্যাপারে একটা কথা:** স্পিচ-টু-টেক্সট মডেলটার নাম `Whisper` (OpenAI-এর, ওপেন সোর্স)। অনেকে মুখে 'উইসপার' বা 'Wispr' বলেন, কিন্তু `Wispr Flow` আসলে আলাদা একটা ডিক্টেশন অ্যাপ। সার্চ করার সময় তফাতটা মাথায় রাখবেন। আর `Whisper` আপনার অডিওতে হাত দেবে না, শুধু লেখা বানাবে।

<figure>
  <a href="{{ site.url }}/images/local-video-editing-pipeline-bn.png"><img src="{{ site.url }}/images/local-video-editing-pipeline-bn.png" alt="এডিটর ছাড়াই লোকাল ভিডিও এডিটিং পাইপলাইন ডায়াগ্রাম"></a>
  <figcaption>চিত্র: আপনার পিসি (০ টোকেন) বনাম এআই এজেন্ট (কম টোকেন) — লোকাল ভিডিও এডিটিং পাইপলাইন।</figcaption>
</figure>

---

## ২. এআইয়ের চোখে টাইমলাইন মানে ট্রান্সক্রিপ্ট

এই গাইডের সবচেয়ে জরুরি অংশ এটাই। বাকি সব ধাপ এর ওপর দাঁড়িয়ে আছে।

এডিটরে কাজ করার সময় টাইমলাইনটা আপনার চোখের সামনে থাকে। ওয়েভফর্মে দেখছেন কোথায় কথা শুরু, কোথায় থামল। প্লেহেড টেনে কানে শুনে নিচ্ছেন। এজেন্ট এর কিছুই পাবে না। সে ভিডিও দেখে না, অডিও শোনে না। তার কাছে আমার পুরো ভিডিওটা আসলে এরকম কয়েকশো লাইনের একটা টেক্সট:

```text
 45.06 – 49.90   বইটা হচ্ছে 'বেতালপঞ্চবিংশতি'।
113.72 – 119.76  যদিও এই বইটার foreword লিখেছেন সেলিনা হোসেন।
```

কোন কার্ড কখন আসবে, কোন সাবটাইটেল কতক্ষণ থাকবে - এজেন্টের প্রতিটা সিদ্ধান্ত আসছে এই সংখ্যাগুলো থেকে। তাই টাইমস্ট্যাম্প ভুল মানে কার্ড ভুল জায়গায়। দুই সেকেন্ড আগে এলে দর্শক কথা শোনার আগেই উত্তরটা পড়ে ফেলবেন। দুই সেকেন্ড পরে এলে কার্ডটা আসবে এমন সময়, যখন আপনি অন্য প্রসঙ্গে চলে গেছেন। আর ট্রান্সক্রিপ্ট থেকে একটা লাইন বাদ পড়লে সেখানে কিছুই বসবে না, কেউ টেরও পাবে না। ভীতিকর অবস্থা, তাই না?

এজন্যই এই ওয়ার্কফ্লোতে `Whisper` মডেল আর টাইমিং - এই দুটোকে আমি সবচেয়ে বেশি গুরুত্ব দিই। এডিটরে ভুল টাইমিং চোখে পড়ে, এখানে পড়ে না।

### তিনটা ঘড়ি

এডিটরে যে ব্যাপারটা কখনো ভাবতে হয়নি, এখানে সেটা খুব জরুরি। আপনার কাজে আসলে তিনটা আলাদা ঘড়ি চলছে:

| ঘড়ি | কোথায় ব্যবহার হচ্ছে |
| :--- | :--- |
| **ক্যামেরার সময়** | `raw footage`-এর ভিডিও ফাইল। সিঙ্কের রেফারেন্স। |
| **WAV-এর সময়** | আপনার প্রসেস করা অডিও। `Whisper`-এর সব টাইমস্ট্যাম্প এই ঘড়িতে। |
| **আউটপুটের সময়** | ফাইনাল ভিডিও। কার্ড আর সাবটাইটেল বসবে এই ঘড়িতে। |

তিনটাকে বেঁধে রাখছে দুটো সূত্র, যেগুলো ধাপ ২-এর সিঙ্ক স্ক্রিপ্ট বের করে দেবে:

```text
ক্যামেরার সময় = WAV-এর সময় + offset
আউটপুটের সময় = WAV-এর সময় - wav_start
```

আমার ভিডিওতে `offset` ছিল ২.৮৪২ সেকেন্ড আর `wav_start` ২.০৫৮ সেকেন্ড। মানে "বইটা হচ্ছে 'বেতালপঞ্চবিংশতি'" কথাটা WAV ফাইলে ৪৭.১২ সেকেন্ডে, ক্যামেরার ফাইলে ৪৯.৯৬-এ, আর ফাইনাল ভিডিওতে ৪৫.০৬-এ। বইয়ের কার্ডটা বসিয়েছি ৪৪.৭৪-এ, কথার প্রায় ০.৩ সেকেন্ড আগে। কারণ কার্ডের এন্ট্রি অ্যানিমেশনেই আধা সেকেন্ড লাগে; কথা শুরুর মুহূর্তে কার্ডটা যেন পুরো দেখা যায়।

এই সূত্র একবার `SETTINGS.md`-তে লিখে দিলে এজেন্ট আর তালগোল পাকাবে না। না লিখলে কোনো একদিন সে WAV-এর সময়েই কার্ড বসিয়ে দেবে, আর সব কার্ড দুই সেকেন্ড দেরিতে আসবে। এই ভুলটা প্রুফ না দেখলে ধরাও পড়বে না।

### টাইমিং নিখুঁত রাখার নিয়ম

- **ট্রান্সক্রাইব করবেন প্রসেস করা WAV থেকে**, ক্যামেরার অডিও থেকে নয়। পরিষ্কার অডিও মানে নিখুঁত টাইমস্ট্যাম্প।
- **বাংলা, হিন্দি, আরবির মতো ভাষায় ৫-১২ সেকেন্ডের ছোট টুকরো**, কাটা হবে কথার বিরতিতে। প্রতিটা টুকরোর শুরুর সময় যোগ করে আসল সময় বের হবে; ধাপ ৩-এর স্ক্রিপ্ট নিজেই সেটা করবে।
- **`Whisper`-এর সময় কয়েকশো মিলিসেকেন্ড এদিক-ওদিক হতে পারে।** তাই সাবটাইটেলের শুরু-শেষ WAV-এর আসল নীরবতার সাথে (−৫০ dBFS) মিলিয়ে স্ন্যাপ করুন।
- **লেখা বদলাবে, সময় বদলাবে না।** স্ক্রিপ্ট পরিষ্কার করার সময় এজেন্ট প্রতিটা লাইনের শুরুর সময় রেখে দেবে।
- **কার্ড বসবে ঠিক সেই লাইনে, যেখানে কথাটা বলছেন।** কার্ডের সময় মানে ওই লাইনের আউটপুট সময়, এন্ট্রির জন্য একটু আগে।
- **শুরুর ৬০ সেকেন্ড আগে দেখে নিন।** পুরো ফাইল ট্রান্সক্রাইব করার আগে প্রথম এক মিনিটের লেখা আর সময় মিলিয়ে নিন। ভুল থাকলে এখানেই ধরা পড়বে।

### এডিটর ছাড়া টাইমলাইন 'দেখবেন' কীভাবে

এডিটর না থাকলেও একটা জ্যান্ত টাইমলাইন আপনার হাতে আছে, শুধু সেটা কয়েকটা ফাইলে ভাগ করা:

| এডিটরে যা ছিল | এখানে যা |
| :--- | :--- |
| অডিও ট্র্যাক আর ওয়েভফর্ম | `asr_raw.txt` আর `script.md`: কে কখন কী বলেছে |
| টাইটেল ট্র্যাক | `cards.json`: কোন কার্ড কখন আসবে |
| সাবটাইটেল ট্র্যাক | `subs/cues.json` |
| প্রজেক্ট সেটিংস, কালার পেজ | `settings.json` আর `SETTINGS.md` |
| প্লেহেড আর প্রিভিউ উইন্ডো | ১৫-৩০ সেকেন্ডের প্রুফ রেন্ডার, `HyperFrames preview` |

আমার ভিডিওর টাইটেল ট্র্যাকটা টেক্সটে পড়লে এরকম দেখায়:

```text
00:01.0   ওপেনিং কার্ড    বই · বেতালপঞ্চবিংশতি      (প্রথম শব্দের সাথে)
00:44.7   বইয়ের কার্ড    বই · বেতালপঞ্চবিংশতি      ← "বইটা হচ্ছে 'বেতালপঞ্চবিংশতি'।"
01:53.3   ভূমিকা         সেলিনা হোসেন              ← "...foreword লিখেছেন সেলিনা হোসেন।"
02:04.9   পয়েন্ট কার্ড    অসাধারণ স্টোরিটেলিং
04:22.6   পয়েন্ট কার্ড    গল্পের শুরু
06:25.8   শেষ কার্ড      উইকিসোর্সে পড়ুন
07:01.5   শেষ
```

কোনো কার্ড এক সেকেন্ড সরাতে চাইলে `cards.json`-এ সংখ্যাটা বদলাবেন, তারপর ওই জায়গার ১৫ সেকেন্ডের প্রুফ রেন্ডার করে দেখবেন। একটা কার্ডের ডিজাইন চোখে দেখতে চাইলে `npx hyperframes@0.10.4 preview <card>` ক্রোমে কার্ডটা লাইভ চালাবে, সেখানে টেনে টেনে দেখতে পারবেন। সোজা কথায়, মাউস দিয়ে ক্লিপ টানার কাজটা এখন একটা সংখ্যা বদলানো। আর সংখ্যা বদলাতে এজেন্টকেও লাগে না, আপনি নিজেই পারবেন।

---

## ৩. যা যা লাগবে

| টুল | এখানে কী কাজ করবে | ইনস্টল (Windows 11) |
| :--- | :--- | :--- |
| **FFmpeg + FFprobe** | সিঙ্কের হিসাব, ডিউরেশন মাপা, কালার গ্রেড, কম্পোজিটিং, এনকোডিং | `winget install Gyan.FFmpeg`, PowerShell বন্ধ করে আবার খুলুন, তারপর `ffmpeg -version` আর `ffprobe -version` দুটোই চেক করুন |
| **Node.js (v22+) + HyperFrames** | হেডলেস ব্রাউজারে প্রতিটা ফ্রেম ধরে `GSAP` টাইমলাইন স্ক্রাব করে অ্যানিমেটেড কার্ড রেন্ডার | `winget install OpenJS.NodeJS.LTS`, PowerShell আবার খুলে `node -v` ও `npm -v` দেখে নিন, তারপর `npx hyperframes init` |
| **Python 3** + `numpy`, `Pillow` | সিঙ্কের অঙ্ক, সাবটাইটেলের ছবি | `pip install numpy pillow` |
| **Whisper** (`faster-whisper` দিয়ে) | ট্রান্সক্রিপশন (সিপিইউ বা NVIDIA জিপিইউ) | `pip install faster-whisper` |
| *(ঐচ্ছিক)* **OpenVINO** | **Intel**-এর বিল্ট-ইন জিপিইউতে (Iris Xe / Arc) `Whisper` | `pip install openvino-genai` |
| একটা **এজেন্ট হার্নেস** | স্ক্রিপ্ট লেখা আর ঠিক করা, স্ক্রিপ্ট পরিষ্কার, কার্ডের প্ল্যান | Google Antigravity, Claude Code, OpenCode, Command Code, … |

**বিনামূল্যে চালানোর সহজ রাস্তা (`Google Antigravity`):** পিসিতে `Google Antigravity` ডেস্কটপ IDE ইনস্টল করে সাধারণ পার্সোনাল গুগল অ্যাকাউন্ট দিয়ে সাইন-ইন করলেই `$0` ইন্ডিভিজুয়াল প্ল্যান চালু হয়ে যায়, সাথে সাপ্তাহিক ফ্রি কোটা। এজেন্ট প্যানেলের মডেল ড্রপডাউন থেকে **Gemini 4 Hydrogen** বেছে নিলে কোনো খরচ ছাড়াই পুরো কাজটা নামিয়ে ফেলা সম্ভব।

macOS আর Linux-এও একইভাবে চলবে। Homebrew বা apt দিয়ে ইনস্টল করবেন। Apple Silicon-এ চাইলে `whisper.cpp` (Metal) ব্যবহার করতে পারেন।

**ডিস্কের ব্যাপারে টিপ:** মডেলগুলো বেশ বড় (`Whisper large-v3` প্রায় ৩ জিবি)। সি ড্রাইভ ভরিয়ে না ফেলে ক্যাশগুলো ডেটা ড্রাইভে রাখুন:

```powershell
$env:HF_HOME = "D:\AI-models\hf_cache"
$env:PIP_CACHE_DIR = "D:\AI-models\pip_cache"
```

### `HyperFrames` প্রজেক্ট শুরু করা আর হাতেকলমে কাজ করতে গিয়ে শেখা ৫টি সতর্কতা

Antigravity-তে কোনো প্যারেন্ট ফোল্ডার (যেমন `D:\Projects`) খুলে বিল্ট-ইন টার্মিনালে (`Ctrl + ~`) চালান `npx hyperframes init`। প্রজেক্টের একটা নাম দিন, আর টেমপ্লেট হিসেবে বেছে নিন **Blank**। এতে একদম পরিষ্কার একটা `index.html` ক্যানভাস পাবেন - বাড়তি ডেমো গ্রাফিক্স মোছার পেছনে এজেন্টের টোকেন নষ্ট হবে না।

কাজ করতে গিয়ে শুরুতেই যে পাঁচটা জায়গায় মানুষ হোঁচট খায়, সেগুলো আগেভাগে বলে রাখি:

- **নতুন সাবফোল্ডারটা আলাদা করে খুলুন (`File > Open Folder`):** `npx hyperframes init` আপনার দেয়া নামে নতুন একটা সাবফোল্ডার বানায় আর সাথে সাথে লোকাল প্রিভিউ সার্ভার (`http://localhost:3002`) চালু করে দেয়। কাজ শুরু করার আগেই মেনু থেকে **File > Open Folder** ক্লিক করে সরাসরি ওই নতুন সাবফোল্ডারটা খুলুন। নইলে এজেন্ট বাইরে বসে থাকবে - `index.html`, `AGENTS.md` বা `hyperframes.json` তার চোখেই পড়বে না।
- **নতুন কমান্ড চালাতে গিয়ে ভুলেও `Ctrl + C` চাপবেন না:** যেহেতু ওই টার্মিনাল ট্যাবে লাইভ প্রিভিউ সার্ভার চলছে, `Ctrl + C` চাপলেই প্রিভিউ বন্ধ হয়ে যাবে। বরং টার্মিনাল প্যানেলের ডান কোণায় **`+` (New Terminal)** আইকনে ক্লিক করুন (`Ctrl + Shift + ~`), আর দ্বিতীয় টার্মিনাল ট্যাবে `lint`, `check` বা `render` চালান। প্রিভিউও জ্যান্ত থাকবে, কমান্ডও চলবে।
- **ওয়েবসাইট থেকে ভিডিও বানানোর স্কিল (`style-sampling`, অন্য কিছু নয়):** কাজ করতে গিয়ে দেখা গেল `website-to-hyperframes` নামে আলাদা কোনো স্কিল আসলে নেই। `npx hyperframes init` চালালেই কোর স্কিলগুলো (`hyperframes`, `hyperframes-cli` আর `style-sampling`) বসে যায়। কোনো ওয়েবসাইট থেকে ভিডিও বানাতে হলে এজেন্টকে সরাসরি বলুন **`style-sampling`** আর **`hyperframes`** স্কিল ব্যবহার করতে, সাথে `npx hyperframes capture <url>`।
- **PowerShell-এ গিটহাব লিংকের ঝামেলা:** Windows PowerShell-এ কখনো বাড়তি স্কিল ইনস্টল করতে হলে পুরো `https://github.com/...` লিংক দেবেন না; PowerShell সেটা কেটে বা ভুলভাবে পার্স করে ফেলে। সব সময় ছোট `owner/repo` ফরম্যাট ব্যবহার করুন: `npx skills add heygen-com/hyperframes`।
- **প্রম্পটে মূল ভিডিওকে কখনো `'B-roll'` বলবেন না:** নিজের মূল ভিডিও ক্লিপের ওপর টাইটেল কার্ড বা লোয়ার থার্ড বসাতে বলার সময় ফাইলটাকে পরিষ্কার **"video"** বা **"main video clip"** বলুন - কখনোই **"B-roll"** বলবেন না। ভিডিও এডিটিংয়ের ভাষায় B-roll মানে মূল ট্র্যাকের ওপর বসানো বাড়তি কাটঅ্যাওয়ে ফুটেজ। এই শব্দটা লিখলেই এজেন্ট আপনার আসল ভিডিওটাকে ছোট পিকচার-ইন-পিকচার বক্স বানিয়ে ফেলবে কিংবা অপাসিটি কমিয়ে দেবে!

---

## ৪. প্রজেক্ট ফোল্ডার

```
D:\MyVideo\
├── raw footage\       camera or screen recording (.mp4)
├── processed audio\   your final, mastered voice track (.wav)
├── cards\             one HyperFrames project per card + renders\
├── assets\            fonts, grade stills
├── scripts\           the small Python helpers below
├── final video\       deliverables
└── SETTINGS.md        every decision for this video (offsets, grade, sizes)
```

প্রজেক্টটা রাখবেন **লোকাল ড্রাইভে**, Google Drive বা OneDrive-এর মতো সিঙ্ক হওয়া ফোল্ডারে নয়।

**`SETTINGS.md` হলো আপনার টোকেন বাঁচানোর আসল টুল।** একটা সেশন শেষ হলে পরের সেশন (কিংবা অন্য কোনো হার্নেস) পুরো অ্যানালাইসিস আবার না করে শুধু এই ফাইলটা পড়ে নেবে।

---

## ৫. গ্রাউন্ড রুলস: এজেন্টের রুলস ফাইলে লিখে দিন

প্রতিটা হার্নেসের একটা প্রজেক্ট ইনস্ট্রাকশন ফাইল থাকে: `CLAUDE.md` (Claude Code), `AGENTS.md` (OpenCode সহ অনেক হার্নেস), কিংবা Antigravity আর Command Code-এর রুলস ফাইল। নিচের নিয়মগুলো একবার সেখানে পেস্ট করে দিন। ইংরেজিতেই রাখলাম, কারণ সব মডেল এটা একইভাবে বুঝবে:

```markdown
- The WAV is final. Never normalise, EQ, compress or resample it. Only trim it and encode it to AAC.
- Remove the camera audio; use it only as the sync reference.
- A/V sync within ~1 ms; speech starts at 1.0 s; the tail ends 1.5 s after the last word.
- Show before rendering: stills → 15–30 s proof → full render, each approved.
- Card and subtitle text comes only from what the speaker said. Never invent quotes.
- Print summaries, not logs. Never read whole videos or long outputs into the chat.
- Record every decision in SETTINGS.md.
```

প্রথম নিয়মটা আমার কাছে সবচেয়ে জরুরি। অডিওটা আমি আলাদা করে মিক্স আর মাস্টার করি। এজেন্ট 'ভালো করার' জন্য সেটায় নরমালাইজ চালিয়ে দিলে পুরো পরিশ্রম পানিতে যাবে।

---

## ৬. ধাপে ধাপে কাজ

প্রতিটা ধাপে লিখে দিলাম **কে করবে** আর **মোটামুটি কত টোকেন খরচ হবে**।

### ধাপ ১: ইনপুট ফাইলগুলো চেক করুন *(আপনি, ০ টোকেন)*

```powershell
ffprobe -v error -show_entries format=duration:stream=codec_type,codec_name,width,height,r_frame_rate,pix_fmt,sample_rate,channels -of compact "raw footage\clip.mp4"
ffprobe -v error -show_entries stream=codec_name,sample_rate,channels,duration -of compact "processed audio\voice.wav"
ffmpeg -i "raw footage\clip.mp4" -vf "fps=1/15,scale=320:-1,tile=6x5" -frames:v 1 assets\contact.jpg
```

ফ্রেম রেট খেয়াল করুন (এটাই রাখবেন), পিক্সেল ফরম্যাট (`yuvj420p` মানে ফুল রেঞ্জ, `yuv420p` মানে টিভি রেঞ্জ), আর দুটো ফাইলের দৈর্ঘ্য। কন্ট্যাক্ট শিটে পুরো শটটা আর ভিডিওতে আগে থেকে বসানো কোনো গ্রাফিক্স থাকলে সেটা দেখা যাবে।

### ধাপ ২: WAV-কে ক্যামেরার সাথে সিঙ্ক করুন *(আপনি চালাবেন, ০ টোকেন)*

প্রসেস করা WAV প্রায় কখনোই ক্যামেরার সাথে একই মুহূর্তে শুরু হয় না। এডিটরে আপনি দুটো ওয়েভফর্ম চোখে মিলিয়ে নিতেন। এখানে কাজটা করবে নিচের স্ক্রিপ্টটা, দুই ধাপে: প্রথমে লাউডনেস এনভেলপ মিলিয়ে মোটামুটি অফসেট, তারপর ৪৮ kHz-এ স্যাম্পল লেভেলে নিখুঁত ক্রস-কোরিলেশন। শুরুর আর শেষের ফাঁকাটাও এটাই হিসাব করবে।

**`scripts\sync.py`**

```python
# usage: python sync.py "raw footage\clip.mp4" "processed audio\voice.wav" 30
import subprocess, sys, numpy as np
from numpy.lib.stride_tricks import sliding_window_view as win

cam, wav, fps = sys.argv[1], sys.argv[2], float(eval(sys.argv[3]))
def load(p, sr):
    raw = subprocess.run(["ffmpeg", "-v", "error", "-i", p, "-vn", "-ac", "1", "-ar", str(sr), "-f", "f32le", "-"],
                         capture_output=True, check=True).stdout
    return np.frombuffer(raw, np.float32)

# Stage A: coarse offset from 10 ms loudness envelopes
def env(x, sr):
    h = sr // 100; n = len(x) // h
    return np.log10(np.sqrt((x[:n*h].reshape(n, h) ** 2).mean(1)) + 1e-4)
v8, a8 = load(cam, 8000), load(wav, 8000)
ev, ea = env(v8, 8000), env(a8, 8000)
W = win(ev, 400); Wz = (W - W.mean(1, keepdims=True)) / (W.std(1, keepdims=True) + 1e-9)
offs = []
for t in range(10, len(ea) // 100 - 10, 20):              # a 4 s window every 20 s
    s = ea[t*100:t*100+400]; s = (s - s.mean()) / (s.std() + 1e-9)
    c = Wz @ s / 400; o = int(c.argmax())
    if c[o] > 0.7: offs.append((o - t*100) / 100)
coarse = float(np.median(offs))
print(f"coarse offset {coarse:+.2f} s from {len(offs)} windows; spread {min(offs):+.2f}..{max(offs):+.2f}")
print("  (a spread above ~0.05 s means the WAV was edited: sync each section separately)")

# Stage B: sample-accurate offset at 48 kHz, checked at 5 points
sr = 48000; v, a = load(cam, sr), load(wav, sr)
def fine(t):
    sa = np.diff(a[int(t*sr):int((t+10)*sr)]); c0 = int((t + coarse - 0.3) * sr)
    sv = np.diff(v[c0:c0 + int(10.6*sr)]); n = 1 << int(np.ceil(np.log2(len(sv) + len(sa))))
    c = np.fft.irfft(np.fft.rfft(sv, n) * np.conj(np.fft.rfft(sa, n)), n)[:len(sv) - len(sa)]
    return (c0 + np.argmax(np.abs(c))) / sr - t
dur = min(len(a) / sr, len(v) / sr - coarse) - 15
pts = [5 + dur * k / 4 for k in range(5)]
fo = [fine(t) for t in pts]
off = float(np.median(fo))
print("fine offsets (ms):", ", ".join(f"{x*1000:.2f}" for x in fo), f"-> drift {1000*(max(fo)-min(fo)):.1f} ms")

# Head and tail: speech starts at 1.0 s, tail 1.5 s after the last word
h = sr // 200; n = len(a) // h
db = 20 * np.log10(np.sqrt((a[:n*h].reshape(n, h) ** 2).mean(1)) + 1e-9)
sp = np.where(db > -50)[0]; first, last = sp[0] / 200, (sp[-1] + 1) / 200
src_frame0 = round((first - 1.0 + off) * fps)
wav_start = src_frame0 / fps - off
frames = round((last + 1.5 - wav_start) * fps)
print(f"\nvideo_time = wav_time + {off:.4f}")
print(f"src_frame0 = {src_frame0}   wav_start = {wav_start:.3f}   output_frames = {frames} ({frames/fps:.2f} s)")
print(f"output time = WAV time - {wav_start:.3f}   (use this to re-time subtitles)")
```

শেষের তিনটা লাইন `SETTINGS.md`-তে কপি করে রাখুন। **এজেন্টের এটুকুই দেখা দরকার।** আগের অংশের তিনটা ঘড়ির সূত্র এখান থেকেই আসছে।

### ধাপ ৩: `Whisper` দিয়ে ট্রান্সক্রাইব *(আপনি চালাবেন; এজেন্ট শুধু লেখাটা পড়বে)*

ট্রান্সক্রাইব করবেন **প্রসেস করা WAV**, মানে পরিষ্কার ভয়েস। ক্যামেরার অডিও কখনোই নয়।

> **বাংলা, হিন্দি, আরবি আর অন্যান্য নন-ল্যাটিন ভাষার জন্য জরুরি:** অডিওটা **কথার বিরতিতে কেটে ৫-১২ সেকেন্ডের টুকরো** করে দিতে হবে। `Whisper`-এর স্বাভাবিক ৩০ সেকেন্ডের উইন্ডোতে এসব ভাষার প্রতিটা শব্দে এত বেশি টোকেন লাগে যে মডেলটা চুপচাপ **অনেক কথা ফেলে দেবে**। গল্পের শুরুতে ঠিক এটাই আমার সাথে হয়েছিল।

**`scripts\transcribe.py`**

```python
# usage: python transcribe.py "processed audio\voice.wav" bn [cpu|cuda]
import subprocess, sys, json, numpy as np
from faster_whisper import WhisperModel
wav, lang = sys.argv[1], sys.argv[2]; dev = sys.argv[3] if len(sys.argv) > 3 else "cpu"
sys.stdout.reconfigure(encoding="utf-8")
sr = 16000
a = np.frombuffer(subprocess.run(["ffmpeg", "-v", "error", "-i", wav, "-ac", "1", "-ar", str(sr), "-f", "f32le", "-"],
                                 capture_output=True, check=True).stdout, np.float32)
h = 320; n = len(a) // h                                    # 20 ms frames
quiet = 20 * np.log10(np.sqrt((a[:n*h].reshape(n, h) ** 2).mean(1)) + 1e-9) < -45
cuts = [i for i in range(10, n - 10) if quiet[i-5:i+5].all()]  # middle of a 200 ms pause
chunks, s = [], 0
while s < n:
    ok = [c for c in cuts if 5 / 0.02 <= c - s <= 12 / 0.02]
    e = ok[-1] if ok else min(s + 600, n); chunks.append((s, e)); s = e
m = WhisperModel("large-v3", device=dev, compute_type="int8" if dev == "cpu" else "float16")
out = []
for s, e in chunks:
    segs, _ = m.transcribe(a[s*h:e*h], language=lang, beam_size=5, vad_filter=False,
                           condition_on_previous_text=False,
                           temperature=[0.0, 0.2, 0.4, 0.6], compression_ratio_threshold=2.0)
    for g in segs:
        o = {"start": round(s*0.02 + g.start, 2), "end": round(s*0.02 + g.end, 2), "text": g.text.strip()}
        out.append(o); print(f"{o['start']:7.2f} {o['end']:7.2f}  {o['text']}", flush=True)
json.dump(out, open("asr_raw.json", "w", encoding="utf-8"), ensure_ascii=False, indent=1)
open("asr_raw.txt", "w", encoding="utf-8").write("\n".join(f"{o['start']:.1f}\t{o['text']}" for o in out))
```

**স্পিড আর হার্ডওয়্যার:**

| আপনার পিসি | কমান্ড / নোট | মোটামুটি স্পিড |
| :--- | :--- | :--- |
| শুধু সিপিইউ | `python transcribe.py voice.wav bn cpu` | ছোট টুকরোয় ধীর (৮ কোরে রিয়েল টাইমের কয়েক গুণ সময়) |
| NVIDIA জিপিইউ | `python transcribe.py voice.wav bn cuda` | রিয়েল টাইমের চেয়ে অনেক দ্রুত |
| Intel বিল্ট-ইন জিপিইউ (Iris Xe / Arc) | OpenVINO: মডেল `OpenVINO/whisper-large-v3-int8-ov`, `openvino_genai.WhisperPipeline(path, device="GPU")` | রিয়েল টাইমের ১-১.৫ গুণ। দ্রুত কথায় **লুপে** পড়তে পারে; ওই টুকরোগুলো সিপিইউতে আবার চালান |
| Apple Silicon | Metal সহ `whisper.cpp` | দ্রুত |

আমার ল্যাপটপে Intel Iris Xe। প্রথমে সব সিপিইউতে চালাচ্ছিলাম, টাস্ক ম্যানেজারে সিপিইউ ১০০%-এ আটকে, অথচ জিপিইউ বসে বসে ঝিমাচ্ছে। OpenVINO দিয়ে জিপিইউতে নেয়ার পর স্পিড কয়েক গুণ বাড়ল। তবে কয়েকটা টুকরোয় মডেলটা একই শব্দ বারবার লিখতে থাকল; সেগুলো সিপিইউতে আবার চালিয়ে ঠিক করেছি।

**কয়েকটা টিপ:**
- আগে **৬০ সেকেন্ডের একটা টেস্ট** চালান (WAV ট্রিম করে), পড়ে দেখুন, তারপর পুরো ফাইল।
- খেয়াল রাখুন **লুপিং**-এর দিকে ("এবং এবং এবং…") আর **প্রম্পট লিকেজ**-এর দিকে: `Whisper`-কে `initial_prompt` দিলে অস্পষ্ট অডিওতে মাঝে মাঝে সে হুবহু ওই প্রম্পটটাই লিখে দেয়। শুধু ওই টুকরোগুলো আবার চালান।
- Windows-এ Python 3.14-এ `faster-whisper`-এর নিজের ফাইল লোডার মাঝে মাঝে ফেইল করে। ওপরের মতো numpy অ্যারে দিলে সেই ঝামেলা থাকবে না।

### ধাপ ৪: স্ক্রিপ্ট পরিষ্কার *(এজেন্ট; মূল টোকেন খরচ এখানেই, আর সেটা কাজের খরচ)*

এজেন্টকে দেবেন **শুধু `asr_raw.txt`**, মানে সময়সহ সাধারণ টেক্সট। JSON নয়, অডিও তো নয়ই। সাত মিনিটের একটা আলাপ মাত্র কয়েক হাজার টোকেন।

**প্রম্পট (যেকোনো হার্নেসে চলবে):**

```text
Read asr_raw.txt (raw Whisper output, <language>, times in WAV seconds).
1. Rewrite it as a clean script, one line per thought, keeping each line's start time.
   Fix misheard names and terms from context; smooth slips; never add ideas or quotes.
   Keep English words I said in English (Latin script).
2. Give me a review list: time · raw text · your text · why. Mark every guess.
3. Propose cards (time · type · label · text) using only my own words, ≥ 1 s apart.
Write the result to script.md. Don't print it back in full.
```

তারপর `script.md` **আপনি নিজে** পড়বেন। রিভিউ লিস্টের ভুলগুলো হাতে ঠিক করে নিন; এজেন্টের সাথে বারবার আলাপের চেয়ে এটা দ্রুত আর সস্তা। শেষে এজেন্টকে একবার বলবেন "approved"।

খেয়াল করুন, প্রম্পটে "keeping each line's start time" কথাটা আছে। লেখা যত সুন্দরই হোক, সময় হারালে টাইমলাইনটাই হারাল।

### ধাপ ৫: লুক বেছে নিন *(আপনি চালাবেন, ০ টোকেন; এজেন্ট বড়জোর একটা ছোট ছবি দেখবে)*

একটা ফ্রেম নিয়ে ৪-৬টা লুক পাশাপাশি রেন্ডার করুন। কম আলোর ফুটেজে মিড-টোন একটা কার্ভ দিয়ে উজ্জ্বল করবেন, হাইলাইট বাঁচিয়ে রাখবেন। আমার ফুটেজ কম আলোয় তোলা; এই কার্ভটাই সেটাকে স্টুডিওর মতো দেখিয়েছে:

```powershell
ffmpeg -ss 30 -i "raw footage\clip.mp4" -frames:v 1 assets\src.png
ffmpeg -i assets\src.png -vf "hqdn3d=1.5:1.5:3:3,curves=all='0/0.03 0.25/0.31 0.5/0.60 0.75/0.84 1/0.98',colorbalance=rm=0.06:gm=0.01:bm=-0.06:rh=0.03:bh=-0.04,vibrance=intensity=0.30,eq=contrast=1.10:saturation=1.18" assets\look_vivid.png
ffmpeg -i assets\src.png -vf "hqdn3d=1.5:1.5:3:3,curves=all='0/0.03 0.25/0.31 0.5/0.60 0.75/0.84 1/0.98',vibrance=intensity=0.20,eq=contrast=1.04:saturation=1.08" assets\look_natural.png
```

ছবিগুলো নিজে খুলে একটা বেছে নিন, আর তার ফিল্টার স্ট্রিংটা `SETTINGS.md`-তে `GRADE` হিসেবে লিখে রাখুন। এডিটরের কালার পেজের কাজটা এখানে একটা লাইন।

### ধাপ ৬: `HyperFrames` দিয়ে কার্ড *(এজেন্ট একবার লিখবে, আপনি ব্রাউজারে দেখে রেন্ডার করবেন)*

`HyperFrames`-এর একটা কার্ড মানে আসলে ছোট একটা ওয়েব পেজ: এইচটিএমএল, সিএসএস আর একটা পজ করা `GSAP` টাইমলাইন, যার ব্যাকগ্রাউন্ড **ট্রান্সপারেন্ট**। `HyperFrames` সেটাকে হেডলেস ব্রাউজারে খুলে প্রতিটা ফ্রেম ধরে স্ক্রাব করে **আলফা সহ WebM** (কিংবা ট্রান্সপারেন্ট ProRes MOV) ভিডিওতে রেন্ডার করবে, তারপর `FFmpeg` সেটা আপনার ভিডিওর ওপর বসাবে।

#### গ্লিচ ছাড়া রেন্ডারের জন্য `GSAP`-এর ৫টি কড়া নিয়ম

এখানে একটা জরুরি ব্যাপার বুঝে রাখা দরকার। `HyperFrames` কিন্তু রিয়েল টাইমে অ্যানিমেশন প্লে করে রেকর্ড করে না - সে সরাসরি একেকটা টাইমস্ট্যাম্পে (`0.000s`, `0.033s`, `0.066s`) লাফিয়ে লাফিয়ে ফ্রেম তোলে। তাই রেন্ডারে ফ্রেম আটকে যাওয়া বা লাফানো ঠেকাতে `GSAP` কোডে এই পাঁচটা নিয়ম মানতেই হবে:

১. **টাইমলাইন সব সময় পজ করা থাকবে:** শুরুতেই `gsap.timeline({ paused: true })` লিখবেন। প্লেহেড নাড়ানোর মালিক `HyperFrames` নিজে।
২. **`window.__timelines`-এ রেজিস্টার করুন:** `window.__timelines = window.__timelines || {};` লিখে `window.__timelines.<compositionId> = tl;` জুড়ে দিন, নইলে রেন্ডারার টাইমলাইন খুঁজে পাবে না।
৩. **`.from()` নয়, স্পষ্ট করে `.fromTo()` লিখুন:** প্রিভিউ আর রেন্ডারার ফ্রেমের সামনে-পেছনে লাফায় বলে শুধু `.from()` দিলে অনেক সময় এলিমেন্ট মাঝপথে আটকে থাকে। `.fromTo()` প্রতিবার শুরু আর শেষের অবস্থা একদম পাকা রাখে।
৪. **শুধু জিপিইউ-বান্ধব প্রপার্টি অ্যানিমেট করুন:** `x`, `y`, `scale`, `scaleY`, `rotation` আর `opacity` ব্যবহার করুন। `top`, `left`, `width` বা `height` অ্যানিমেট করবেন না।
৫. **সবকিছু ডিটারমিনিস্টিক রাখুন:** কোডে কখনো `Math.random()`, `Date.now()` কিংবা সিএসএস `@keyframes` দেবেন না। একই সেকেন্ডে যতবারই যাওয়া হোক, প্রতিবার হুবহু একই পিক্সেল আসতে হবে।

এজেন্টকে **একবার** বলুন একটা জেনারেটর স্ক্রিপ্ট (যেমন `make_cards.py`) লিখে দিতে, যেটা কার্ড প্ল্যানের প্রতিটা সারি থেকে একটা করে `HyperFrames` প্রজেক্ট বানাবে। এরপর নতুন কার্ড বানাতে আর টোকেন লাগবে না: `cards.json` এডিট করবেন, জেনারেটর আবার চালাবেন।

ছোট একটা পয়েন্ট কার্ডের উদাহরণ (`cards\my-card\index.html`):

```html
<!doctype html>
<html><head><meta charset="UTF-8">
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
<style>
  @font-face { font-family: "Body"; src: url("fonts/YourFont-Bold.ttf"); }
  html, body { width:1920px; height:1080px; margin:0; background:transparent; overflow:hidden; }
  #card { position:absolute; left:1110px; top:250px; color:#fff; font:700 84px/1.3 "Body";
          text-shadow:0 3px 14px rgba(10,40,110,.75); }
  #chip { display:inline-block; background:#2D7BEA; font-size:32px; padding:6px 20px; }
</style></head>
<body>
<div id="root" data-composition-id="main" data-start="0" data-duration="6" data-width="1920" data-height="1080">
  <div id="card" class="clip" data-start="0" data-duration="6" data-track-index="0">
    <div id="chip">KEY POINT</div><div class="ln">Your words here</div>
  </div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  tl.fromTo("#chip", { x: -40, opacity: 0 }, { x: 0, opacity: 1, duration: 0.55, ease: "expo.out" }, 0.1)
    .fromTo(".ln",   { y: 34, opacity: 0 },  { y: 0, opacity: 1, duration: 0.70, ease: "power3.out" }, 0.22)
    .to("#card",     { x: 60, opacity: 0, duration: 0.55, ease: "power2.in" }, 5.4);
  window.__timelines = window.__timelines || {};
  window.__timelines["main"] = tl;
</script>
</body></html>
```

একই `.fromTo()` ধাঁচে খুব চমৎকার **ট্রান্সপারেন্ট লোয়ার-থার্ড** বা **স্ট্যাগারড ডেটা কার্ডও** বানানো যায়। যেমন নাম বা বিষয়ের জন্য একটা পরিচ্ছন্ন লোয়ার-থার্ড (`index.html`):

```html
<div id="stage" data-composition-id="lowerThird" data-start="0" data-duration="5" data-width="1920" data-height="1080">
  <div class="lower-third" style="position:absolute; bottom:120px; left:100px; display:flex; overflow:hidden;">
    <div id="bar" style="width:12px; background:#00d2ff; transform-origin:bottom;"></div>
    <div id="box" style="background:rgba(15,23,42,0.92); padding:20px 36px; color:#fff;">
      <h1 id="title" style="font-size:42px; margin:0;">Bangladesh GovTech</h1>
      <p id="subtitle" style="font-size:24px; color:#94a3b8; margin:6px 0 0;">Digital Public Infrastructure</p>
    </div>
  </div>
</div>
<script>
  const tl = gsap.timeline({ paused: true });
  tl.fromTo("#bar", { scaleY: 0 }, { scaleY: 1, duration: 0.35, ease: "power3.out" }, 0)
    .fromTo("#box", { x: -40, opacity: 0 }, { x: 0, opacity: 1, duration: 0.45, ease: "power3.out" }, 0.2)
    .fromTo(["#title", "#subtitle"], { y: 15, opacity: 0 }, { y: 0, opacity: 1, duration: 0.4, stagger: 0.1, ease: "power2.out" }, 0.35)
    .to(".lower-third", { y: 30, opacity: 0, duration: 0.5, ease: "power2.in" }, 4.2);
  window.__timelines = window.__timelines || {};
  window.__timelines.lowerThird = tl;
</script>
```

#### এজেন্টকে কাজ দেয়ার দুটো পরীক্ষিত প্রম্পট

- **ভিডিওর ওপর টাইটেল কার্ড আর লোয়ার-থার্ড বসানোর প্রম্পট** (খেয়াল রাখবেন - ফাইলটাকে `"video"` বলছি, `"B-roll"` নয়):
  > *"I have a 1920x1080 video file at `assets/main-video.mp4`. Using HyperFrames and GSAP, place this video full-screen as the base layer and add two animated graphics on top: (1) Title Card (`0.0s` to `3.5s`) centered with a subtle dark backdrop blur, animating in at `0.3s` and fading out by `3.5s`; (2) Lower-Third Card (`4.0s` to `9.0s`) bottom-left with a dark navy bar and teal accent line. Follow all HyperFrames GSAP rules (paused timelines on `window.__timelines`, explicit `fromTo`, and HyperFrames data attributes for video playback). Run `npx hyperframes check` when finished."*
- **যেকোনো লাইভ ওয়েবসাইট থেকে প্রমো বা এক্সপ্লেইনার ভিডিও বানানোর প্রম্পট:**
  > *"Use the `style-sampling` and `hyperframes` skills to turn `https://your-website-url.com` into a 25-second, 1920x1080 video inside this project. First run `npx hyperframes capture https://your-website-url.com` to extract real screenshots, brand colors, fonts, and logos. Show me the text storyboard and script first so I can approve the shots before you write any HTML/GSAP code."*

#### রেন্ডারের আগে ব্রাউজার প্রিভিউতেই নিজের হাতে ঘষামাজা (`০ টোকেন`)

অনেকে ভাবেন `npx hyperframes preview` চালিয়ে `http://localhost:3002` খুললে বুঝি শুধু ভিডিও দেখা যায়। আসলে ওটা পুরোদস্তুর একটা ইন্টারেক্টিভ **ব্রাউজার এডিটর** (`HyperFrames Studio`)। সেখানে মাউস দিয়ে যা বদলাবেন, সেটা সরাসরি আপনার লোকাল HTML/CSS/JS ফাইলে সেভ হয়ে সাথে সাথে হট-রিলোড হবে - এজেন্টের একটা টোকেনও খরচ হবে না:

১. **ক্যানভাসে সরাসরি নড়াচড়া (`V`):** মাঝখানের ভিউফাইন্ডারে যেকোনো লেখা, কার্ড বা মিডিয়াতে ক্লিক করে টেনে জায়গা বদলান বা সাইজ ছোট-বড় করুন।
২. **ডান পাশের ইন্সপেক্টর প্যানেল:** **Design** প্যানেলে ফন্টের সাইজ, রঙ, স্পেসিং ও অপাসিটি; **Layers** প্যানেলে কোনটা ওপরে-নিচে থাকবে (`z-index`) বা পেছনের ভিডিও লক করা; **Variables** প্যানেলে থিম কালার বা টেক্সট; আর **Blur & Effects** প্যানেলে ব্যাকড্রপ ব্লার ঠিক করুন।
৩. **নিচের টাইমলাইন:** ক্লিপের মাথা টেনে ট্রিম করুন, প্লেহেডে স্প্লিট করুন, কিংবা ডানে-বাঁয়ে সরিয়ে কার্ড কখন আসবে আর কখন যাবে সেটা ঠিক করে নিন। অডিওর ভলিউম ও ফেডও এখানেই পাবেন।
৪. **বাঁ পাশের Code / Files ট্যাব:** সরাসরি ব্রাউজারে বসেই `GSAP`-এর ডিউরেশন, ইজিং কার্ভ বা লেখা বদলে সেভ করুন - ক্যানভাস সঙ্গে সঙ্গে আপডেট হবে।
৫. **Renders প্যানেল:** টার্মিনালের বদলে ব্রাউজার থেকে এক্সপোর্ট করতে চাইলে ডান দিকের **Renders** প্যানেল থেকে ফরম্যাট (`WebM`, `MP4` বা ট্রান্সপারেন্ট `MOV`), রেজোলিউশন আর ফ্রেম রেট বেছে নিতে পারেন।

#### দ্বিতীয় টার্মিনাল ট্যাব থেকে চেক ও রেন্ডার

ডিজাইন মনে ধরলে দ্বিতীয় টার্মিনাল ট্যাব থেকে `lint` আর `check` চালিয়ে দেখে নিন কোনো টাইমলাইন রেজিস্ট্রেশন বাদ পড়ল কিনা বা লেআউট/কনট্রাস্ট ওয়ার্নিং আছে কিনা, তারপর রেন্ডার করুন:

```powershell
cd D:\MyVideo\cards
npx hyperframes lint my-card
npx hyperframes check my-card
npx hyperframes snapshot my-card --at 2.5 --no-end     # ডিজাইন দেখার জন্য একটা স্টিল PNG
npx hyperframes render my-card --format webm --fps 30 --quality delivery --workers 2 -o renders\my-card.webm
```

*(আমাদের `render.py` পাইপলাইনের বদলে আপনি যদি আলাদা কোনো পুরো সিন রেন্ডার করতে চান বা এক্সটার্নাল এডিটরে কার্ড বসাতে চান, তাহলে স্ট্যান্ডার্ড MP4-এর জন্য `npx hyperframes render --quality high --output final-video.mp4`, নির্দিষ্ট ফাইলের জন্য `npx hyperframes render cards.html --quality high --output cards.mp4`, কিংবা আলফা চ্যানেলসহ Apple ProRes 4444 ফাইলের জন্য `npx hyperframes render --transparent --output overlay.mov` চালাতে পারেন।)*

**১৬:৯ ইউটিউব আর ফেসবুকে ভালো দেখায় এমন ডিজাইন ডিফল্ট:**
- পয়েন্ট কার্ডের হেডলাইন মোটামুটি ৮৪ পিক্সেল, লেবেল ৩২ পিক্সেল, ফ্রেমের যে পাশে আপনার মুখ নেই সেই পাশে।
- টাইটেল বার **ওপরের এক-তৃতীয়াংশে**, ডান দিকে, যাতে সাবটাইটেলের সাথে কখনো ধাক্কা না লাগে।
- এন্ট্রি ০.৪৫-০.৮ সেকেন্ড ease-out, এক্সিট আধা সেকেন্ডের মতো স্লাইড আর ফেড। হার্ড কাট নয়, নিয়ন নয়।
- রেন্ডারের আগে প্রতিটা কার্ডের পজিশন পুরো ভিডিওর ৬-৮টা ফ্রেমে মিলিয়ে নিন। কথা বলার সময় মাথা নড়ে, ঠিক না?

### ধাপ ৭: সাবটাইটেল *(আপনি চালাবেন, ০ টোকেন)*

এজেন্টকে একবার বলুন `script.md` থেকে একটা SRT বানাতে: প্রতি কিউতে সর্বোচ্চ ২ লাইন, লাইনে মোটামুটি ৪২ অক্ষর, প্রতিটা কিউ ১.২-৭ সেকেন্ড, সময় আসবে `Whisper`-এর সেগমেন্ট থেকে। তারপর সেটা এডিট করা ভিডিওর সময়ে নিয়ে আসুন (**আউটপুটের সময় = WAV-এর সময় − `wav_start`**)। তিনটা ঘড়ির সেই সূত্রটাই।

- **ল্যাটিন হরফের ভাষা (ইংরেজি ইত্যাদি):** `FFmpeg` সরাসরি SRT বার্ন করতে পারবে: `subtitles=subs.srt:force_style='FontName=Lato,FontSize=26,…'`।
- **বাংলা, হিন্দি, আরবি আর অন্যান্য জটিল হরফ:** `FFmpeg`-এর `subtitles` ফিল্টার **ব্যবহার করবেন না**; যুক্তাক্ষর ভেঙে যাবে। বরং প্রতিটা কিউ Pillow-এর RAQM লেআউট ইঞ্জিন দিয়ে আলাদা একটা ট্রান্সপারেন্ট PNG হিসেবে আঁকুন:

**`scripts\subs_to_png.py`**

```python
# usage: python subs_to_png.py subs_video_time.srt "assets\YourFont.ttf"  → subs\NNN.png + subs\cues.json
import re, sys, json, os
from PIL import Image, ImageDraw, ImageFont
srt, font = sys.argv[1], sys.argv[2]
F = ImageFont.truetype(font, 50, layout_engine=ImageFont.Layout.RAQM)
def t(s): h, m, x = s.replace(",", ".").split(":"); return int(h)*3600 + int(m)*60 + float(x)
os.makedirs("subs", exist_ok=True); cues = []
for i, blk in enumerate(re.split(r"\n\s*\n", open(srt, encoding="utf-8").read().strip())):
    L = blk.splitlines(); a, b = [t(x.strip()) for x in L[1].split("-->")]; lines = L[2:]
    img = Image.new("RGBA", (1920, 1080), (0, 0, 0, 0)); d = ImageDraw.Draw(img)
    asc, desc = F.getmetrics(); bh = asc + desc + 20; y = 1080 - 44
    for ln in reversed(lines):                               # bottom line first
        l, _, r, _ = d.textbbox((0, 0), ln, font=F); w = r - l; x0 = 860 - w // 2 - 26
        d.rounded_rectangle((x0, y - bh, x0 + w + 52, y), 14, fill=(15, 23, 42, 205))
        d.text((x0 + 26 - l, y - bh + 10), ln, font=F, fill="white"); y -= bh + 10
    p = f"subs/{i:03d}.png"; img.save(p); cues.append({"png": p, "start": a, "end": b})
json.dump(cues, open("subs/cues.json", "w"), indent=1)
print(len(cues), "cues")
```

আমার ভিডিওতে সাবটাইটেল ভিডিওর ভেতরেই বার্ন করা। ইউটিউব, ফেসবুক বা লিংকডইনের জন্য আলাদা SRT ফাইল আর দিইনি। SRT তবু বানাতে হবে, কারণ সাবটাইটেলের ছবিগুলোর সময় সেখান থেকেই আসছে।

### ধাপ ৮: রেন্ডার *(আপনি চালাবেন; এজেন্ট স্ক্রিপ্টটা একবার লিখবে)*

একটাই `FFmpeg` পাস: **গ্রেড → কার্ড → সাবটাইটেল → এনকোড**। অডিও **আলাদা করে** এনকোড হবে, পরে জোড়া লাগবে; এতে অডিও ট্র্যাক কেটে ছোট হয়ে যাওয়ার ঝামেলা থাকবে না।

**`scripts\render.py`**

```python
# usage: python render.py out.mp4 [start_s dur_s]      (a window = a proof; no window = the full video)
import json, subprocess, sys
S = json.load(open("settings.json"))                     # values from SETTINGS.md (see below)
fps = S["fps"]; t0 = float(sys.argv[2]) if len(sys.argv) > 2 else 0.0
f0 = round(t0 * fps); nfr = round(float(sys.argv[3]) * fps) if len(sys.argv) > 3 else S["output_frames"] - f0
t0, dur = f0 / fps, nfr / fps
cards = [c for c in S["cards"] if c["at"] < t0 + dur and c["at"] + c["dur"] > t0]
subs = [c for c in json.load(open("subs/cues.json")) if c["start"] < t0 + dur and c["end"] > t0]
cmd = ["ffmpeg", "-y", "-ss", f"{(S['src_frame0'] + f0 - 0.5) / fps:.4f}", "-i", S["video"]]
fc = [f"[0:v]setpts=PTS-STARTPTS,{S['grade']},format=yuv420p[v0]"]; last, k = "v0", 1
for c in cards:                                          # -c:v libvpx-vp9 keeps the WebM's alpha
    cmd += ["-c:v", "libvpx-vp9", "-i", c["webm"]]
    fc.append(f"[{k}:v]format=yuva420p,setpts=PTS-STARTPTS+{c['at'] - t0:.3f}/TB[c{k}]")
    fc.append(f"[{last}][c{k}]overlay=0:0:eof_action=pass[v{k}]"); last = f"v{k}"; k += 1
for c in subs:
    cmd += ["-i", c["png"]]
    fc.append(f"[{last}][{k}:v]overlay=0:0:enable='between(t,{max(c['start'] - t0, 0):.3f},{c['end'] - t0:.3f})'[v{k}]")
    last = f"v{k}"; k += 1
fc.append(f"[{last}]format={S['pix_fmt']}[out]")
cmd += ["-filter_complex", ";".join(fc), "-map", "[out]", "-frames:v", str(nfr), "-r", str(fps)] + S["encoder"] + [
        "-color_range", "tv", "-colorspace", "bt709", "-color_primaries", "bt709", "-color_trc", "bt709", "v.mp4"]
subprocess.run(cmd, check=True)
subprocess.run(["ffmpeg", "-y", "-ss", f"{S['wav_start'] + t0:.6f}", "-t", f"{dur:.6f}", "-i", S["wav"],
                "-c:a", "aac", "-b:a", "384k", "-ar", "48000", "-ac", "2", "a.m4a"], check=True)
subprocess.run(["ffmpeg", "-y", "-i", "v.mp4", "-i", "a.m4a", "-map", "0:v", "-map", "1:a",
                "-c", "copy", "-movflags", "+faststart", sys.argv[1]], check=True)
```

**`settings.json`** (ধাপ ২, ৫ আর ৬-এর মান দিয়ে ভরা):

```json
{
  "video": "raw footage/clip.mp4", "wav": "processed audio/voice.wav",
  "fps": 30, "src_frame0": 147, "wav_start": 2.058, "output_frames": 12645,
  "grade": "hqdn3d=1.5:1.5:3:3,curves=all='0/0.03 0.25/0.31 0.5/0.60 0.75/0.84 1/0.98',vibrance=intensity=0.30,eq=contrast=1.10:saturation=1.18",
  "cards": [ { "webm": "cards/renders/my-card.webm", "at": 44.7, "dur": 6 } ],
  "pix_fmt": "yuv420p",
  "encoder": ["-c:v", "libx264", "-preset", "medium", "-crf", "18"]
}
```

**আপনার হার্ডওয়্যারে যে এনকোডার আছে সেটা বেছে নিন** (চেক করতে: `ffmpeg -encoders | findstr /i "qsv nvenc videotoolbox"`):

| হার্ডওয়্যার | `"encoder"` | `"pix_fmt"` |
| :--- | :--- | :--- |
| যেকোনো সিপিইউ | `["-c:v","libx264","-preset","medium","-crf","18"]` | `yuv420p` |
| Intel (Quick Sync) | `["-c:v","h264_qsv","-preset","slower","-global_quality","18"]` | `nv12` |
| NVIDIA (NVENC) | `["-c:v","h264_nvenc","-preset","p5","-cq","19"]` | `yuv420p` |
| Apple Silicon | `["-c:v","h264_videotoolbox","-q:v","65"]` | `yuv420p` |

ফুটেজ **ফুল রেঞ্জ** (`yuvj420p`) হলে গ্রেডের পরে `scale=in_range=full:out_range=tv` যোগ করবেন।

**সবসময় আগে প্রুফ রেন্ডার করবেন:**

```powershell
python scripts\render.py "final video\proof_start.mp4" 0 15      # the opening: lead-in, first card
python scripts\render.py "final video\proof_busy.mp4" 112 30     # the busiest 30 s
python scripts\render.py "final video\final.mp4"                 # only after you approve the proofs
```

এই প্রুফগুলোই আপনার প্লেহেড। শুরুর ১৫ সেকেন্ডে দেখবেন কথা ঠিক ১ সেকেন্ডে শুরু হচ্ছে কিনা আর ওপেনিং কার্ড কথার সাথে আসছে কিনা। সবচেয়ে ব্যস্ত ৩০ সেকেন্ডে দেখবেন কার্ড আর সাবটাইটেল একসাথে কেমন দেখায়। দুটো ঠিক থাকলে তবেই পুরো ভিডিও।

**অডিও বিটরেট:** AAC-LC **৩৮৪ kbps**, ৪৮ kHz স্টেরিও। এটা ইউটিউবের সুপারিশ করা স্টেরিও স্পেক, ফেসবুক আর লিংকডইনও নেয়। প্ল্যাটফর্মগুলো এমনিতেই আবার এনকোড করবে, তাই এর বেশি দিয়ে লাভ নেই। আপনার সাউন্ড বাঁচাবে পরিষ্কার সোর্স আপলোড করা।

### ধাপ ৯: কোয়ালিটি চেক *(আপনি চালাবেন; এজেন্ট কয়েকটা সংখ্যা আর একটা ছোট ছবি পড়বে)*

```powershell
# frames and duration
ffprobe -v error -show_entries stream=codec_name,nb_frames,duration -of compact "final video\final.mp4"
# audio level must match your WAV (peak within ~0.3 dB; RMS identical)
ffmpeg -i "final video\final.mp4" -af astats=measure_perchannel=none -f null - 2>&1 | findstr /i "Peak.level RMS.level"
ffmpeg -ss <wav_start> -t <duration> -i "processed audio\voice.wav" -af astats=measure_perchannel=none -f null - 2>&1 | findstr /i "Peak.level RMS.level"
# contact sheet: one 4x4 image of the whole video
ffmpeg -i "final video\final.mp4" -vf "fps=1/27,scale=480:-1,tile=4x4" -frames:v 1 assets\final_sheet.jpg
```

চেকলিস্ট:
- ☐ কথা শুরু ১.০ সেকেন্ডে; শেষে মোটামুটি ১.৫ সেকেন্ড ফাঁকা
- ☐ অডিওর পিক WAV-এর সাথে মিলছে; ক্যামেরার অডিও নেই
- ☐ প্রতিটা কার্ড ঠিক লাইনে আসছে, মুখের ওপর পড়ছে না, ফ্রেমের বাইরে যাচ্ছে না
- ☐ সাবটাইটেলের যুক্তাক্ষর ঠিক আছে (কয়েকটা মিলিয়ে দেখুন), কার্ডের সাথে ধাক্কা লাগছে না
- ☐ ফ্রেম সংখ্যা `output_frames`-এর সাথে মিলছে

---

## ৭. কে কী করবে, আর টোকেন যাচ্ছে কোথায়

| কাজ | আপনি | এজেন্ট | টোকেন খরচ |
| :--- | :---: | :--- | :--- |
| টুল ইনস্টল, ফোল্ডার | ✔ | | ০ |
| ফাইল চেক, কন্ট্যাক্ট শিট | ✔ | একটা ছোট ছবিতে চোখ বুলাবে | খুব কম |
| সিঙ্ক (`sync.py`) | ✔ চালাবেন | আউটপুটের ৩টা লাইন পড়বে | খুব কম |
| ট্রান্সক্রিপশন (`transcribe.py`) | ✔ চালাবেন | | ০ |
| **স্ক্রিপ্ট পরিষ্কার, রিভিউ লিস্ট, কার্ড প্ল্যান** | রিভিউ | ✔ | **মূল খরচ, আর সেটা কাজের** |
| গ্রেড লুক | ✔ বেছে নেবেন | | ০ |
| কার্ড জেনারেটর | | ✔ একবার লিখবে | একবারের খরচ |
| কার্ড, প্রুফ, ফাইনাল রেন্ডার | ✔ চালাবেন | | ০ |
| কোয়ালিটি চেক | ✔ চালাবেন | সংখ্যা আর একটা শিট পড়বে | কম |

---

## ৮. টোকেন বাঁচানোর অভ্যাস (যেকোনো হার্নেসে)

১. **একবার লিখে রাখুন।** `SETTINGS.md` আর রুলস ফাইল আপডেট রাখুন। নতুন সেশন, কিংবা অন্য কোনো হার্নেস, স্ক্র্যাচ থেকে শুরু না করে এই দুটো ফাইল থেকে শুরু করবে।

২. **আলাপ নয়, স্ক্রিপ্ট।** সিঙ্ক, ট্রান্সক্রিপশন, কার্ড, রেন্ডার - প্রতিটার জন্য এজেন্টের কাছে একবার একটা রিইউজেবল স্ক্রিপ্ট চেয়ে নিন। পরের প্রতিটা ভিডিওতে সেটা ফ্রি।

৩. **লম্বা কাজ নিজে চালান।** দশ মিনিটের একটা ট্রান্সক্রিপশন বা রেন্ডারের সামনে এজেন্টকে বসিয়ে রাখবেন না। নিজের টার্মিনালে চালান, শেষে শুধু শেষ কয়েকটা লাইন পেস্ট করে দিন।

৪. **লগ নয়, সামারি।** `FFmpeg` আর `Whisper` প্রচুর আউটপুট দেয়। `-v error`, `| tail -5`, কিংবা এক লাইনের সামারি চেয়ে নিন।

৫. **শুধু ছোট ছবি।** এজেন্টকে দেখাবেন ৪×৪-এর একটা কন্ট্যাক্ট শিট, পুরো ফ্রেম নয়, আর ভিডিও তো কখনোই নয়।

৬. **কমিট করার আগে প্রিভিউ।** ট্রান্সক্রিপ্টের প্রথম ৬০ সেকেন্ড, ১৫-৩০ সেকেন্ডের ভিডিও প্রুফ, প্রতিটা কার্ড ডিজাইনের একটা স্টিল। ভুল আগে ধরতে পারাটাই সবচেয়ে বড় সাশ্রয়।

৭. **কাজ বুঝে মডেল** (`OpenRouter` আর `Google Antigravity` দুটোতেই এটা খুব সহজ): HTML/GSAP কার্ড লেখা আর মেকানিক্যাল স্ক্রিপ্ট ঠিক করার জন্য ফ্রি বা সস্তা মডেল (যেমন Antigravity-র ফ্রি টিয়ারে **Gemini 4 Hydrogen**); আর জটিল বাংলা ট্রান্সক্রিপ্ট পরিষ্কারের জন্য শক্তিশালী মডেল।

৮. **ছোট জিনিস হাতে বা `localhost:3002` ব্রাউজার প্রিভিউতে ঠিক করুন।** কার্ডের পজিশন বিশ পিক্সেল সরানো, রঙ বদলানো বা স্ক্রিপ্টের একটা বানান ঠিক করা - এজেন্টকে চ্যাটে বুঝিয়ে বলার চেয়ে ব্রাউজার এডিটরে টেনে দেয়া বা ফাইলে নিজে বদলে নেয়া অনেক দ্রুত, আর টোকেনও বাঁচে।

৯. **কোড লেখানোর আগে স্টোরিবোর্ড পাস করিয়ে নিন, আর সিন ধরে ভাগ করে কাজ করুন।** মাল্টি-সিন বা ওয়েবসাইট-টু-ভিডিও প্রজেক্টে এজেন্টকে আগে শুধু টেক্সটে স্টোরিবোর্ড দেখাতে বলুন; পছন্দ না হওয়া শটের অ্যানিমেশন কোড লিখিয়ে ফ্রি কোটা পুড়িয়ে লাভ নেই। আর বিশাল এক ফাইলে সব না রেখে ৫-৮ সেকেন্ডের একেকটা গ্রাফিক আলাদা ছোট ফাইলে (`scene1.html`, `scene2.html`) বানান।

---

## ৯. ট্রাবলশুটিং (আসল কাজ থেকে শেখা)

| সমস্যা | কারণ | সমাধান |
| :--- | :--- | :--- |
| ট্রান্সক্রিপ্টে অনেক বাক্য নেই | নন-ল্যাটিন ভাষায় `Whisper`-এর ৩০ সেকেন্ডের উইন্ডো | বিরতিতে কাটা ৫-১২ সেকেন্ডের টুকরো (ধাপ ৩) |
| "এবং এবং এবং…" বা একই শব্দ বারবার | `Whisper` লুপে পড়েছে (জিপিইউর int8 মডেলে বেশি হয়) | ওই টুকরোটা সিপিইউতে temperature fallback দিয়ে আবার চালান |
| একটা লাইন হুবহু আপনার প্রম্পটের লেখা | অস্পষ্ট অডিওতে `initial_prompt` লিকেজ | লাইনটা মুছে দিন; ওই জায়গাটা কানে শুনে নিন |
| কার্ড ঠিক লাইনে আসছে না, সব একই পরিমাণ দেরিতে | WAV-এর সময়ে কার্ড বসানো হয়েছে, আউটপুটের সময়ে নয় | সব সময় থেকে `wav_start` বাদ দিন (অংশ ২) |
| সাবটাইটেলে বাংলা/হিন্দি অক্ষর ভাঙা | `FFmpeg`-এর `subtitles` ফিল্টার (libass) | Pillow + RAQM দিয়ে PNG (ধাপ ৭) |
| কার্ডের জায়গায় কালো বক্স | কার্ড MP4 হিসেবে রেন্ডার হয়েছে, বা আলফা ছাড়া ডিকোড হয়েছে | WebM, আর ওই ইনপুটের আগে `-c:v libvpx-vp9` |
| অডিও ভিডিওর চেয়ে ছোট | অডিও আর ভিডিও একই ভারী পাসে মাক্স করা | অডিও আলাদা এনকোড করে `-c copy` দিয়ে মাক্স |
| ভিডিওজুড়ে সিঙ্ক কয়েক মিলিসেকেন্ড সরে যাচ্ছে | ক্যামেরা আর রেকর্ডারের ঘড়িতে সামান্য তফাত | ~২ মিলিসেকেন্ডের কম চোখে পড়বে না; "ঠিক করতে" মাস্টার করা WAV কখনো রিস্যাম্পল করবেন না |
| সিপিইউ ১০০%, জিপিইউ বসে আছে | আপনার `Whisper` বিল্ড জিপিইউ ব্যবহার করছে না | NVIDIA: `device="cuda"`; Intel: OpenVINO; Mac: `whisper.cpp` |
| কাজ জিপিইউতে, তবু সিপিইউ ব্যস্ত | নতুন ডাউনলোড করা মডেল অ্যান্টিভাইরাস স্ক্যান করছে | স্ক্যান শেষ হওয়া পর্যন্ত অপেক্ষা করুন |
| `init`-এর পর এজেন্ট `index.html` বা `hyperframes.json` খুঁজে পাচ্ছে না | `npx hyperframes init` প্রজেক্টের নামে নতুন সাবফোল্ডার বানিয়েছে | **File > Open Folder** দিয়ে সরাসরি ওই নতুন সাবফোল্ডারটা খুলুন |
| কমান্ড চালাতে গিয়ে `localhost:3002`-এর লাইভ প্রিভিউ বন্ধ হয়ে গেছে | প্রিভিউ চলা টার্মিনালেই `Ctrl + C` চাপা হয়েছে | প্রিভিউ ট্যাব খোলা রেখে `+` (`Ctrl + Shift + ~`) দিয়ে দ্বিতীয় টার্মিনাল ট্যাব খুলুন |
| আসল ভিডিও ছোট বক্স হয়ে গেছে বা হালকা/স্বচ্ছ দেখাচ্ছে | প্রম্পটে মূল ভিডিওকে ভুল করে `"B-roll"` বলা হয়েছে | মূল ফুটেজকে সব সময় `"video"` বা `"main video clip"` বলুন |
| রেন্ডারে কার্ডের লেখা আটকে যাচ্ছে বা ফ্রেম লাফাচ্ছে | `GSAP`-এ `.from()`, সিএসএস `@keyframes` বা `Math.random()` দেয়া হয়েছে | `{ paused: true }` টাইমলাইনে স্পষ্ট করে `.fromTo()` ব্যবহার করুন |
| `website-to-hyperframes` স্কিল নেই, বা PowerShell-এ গিটহাব লিংক কাজ করছে না | স্কিলটার নাম `style-sampling`; আর PowerShell বড় URL ভেঙে ফেলে | `style-sampling` + `npx hyperframes capture <url>` চালান; স্কিল যোগ করুন `npx skills add heygen-com/hyperframes` দিয়ে |

---

## ১০. পুরো কাজের সামারি

```text
১. ffprobe + কন্ট্যাক্ট শিট                           (আপনি)
২. python sync.py clip.mp4 voice.wav 30              (আপনি)  → অফসেট SETTINGS.md-তে
৩. python transcribe.py voice.wav <ভাষা> <ডিভাইস>      (আপনি)  → asr_raw.txt, এটাই টাইমলাইন
৪. এজেন্ট: স্ক্রিপ্ট পরিষ্কার + রিভিউ লিস্ট + কার্ড প্ল্যান   (এজেন্ট, মূল টোকেন খরচ)
৫. গ্রেড স্টিল → একটা বেছে নিন                        (আপনি)
৬. এজেন্ট একবার কার্ড জেনারেটর লিখবে; আপনি HyperFrames দিয়ে রেন্ডার করবেন
৭. SRT → (জটিল হরফ হলে) PNG সাবটাইটেল                 (আপনি)
৮. render.py: ১৫ সেকেন্ডের প্রুফ → ৩০ সেকেন্ডের প্রুফ → পুরো ভিডিও   (আপনি)
৯. কোয়ালিটি চেকের সংখ্যা + কন্ট্যাক্ট শিট              (আপনি; এজেন্ট চোখ বুলাবে)
```

লুকিং ব্যাক, `DaVinci Resolve` থেকে এমসিপি সার্ভার হয়ে এডিটর ছাড়া এই জায়গায় আসতে আমার সবচেয়ে বড় লেসন একটাই: এআই আপনার ভিডিও দেখে না, পড়ে। তাই ট্রান্সক্রিপ্ট যত নিখুঁত, টাইমিং যত পরিষ্কার, ভিডিও তত ভালো। সবকিছু থাকবে আপনার পিসিতে; এজেন্ট দেখবে শুধু ছোট টেক্সট আর ছোট ছবি, আর করবে সেই কাজটা, যেখানে বিচারবুদ্ধি লাগে।
