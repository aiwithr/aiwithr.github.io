---
layout: article
title: "লোকাল এআই দিয়ে ভিডিও বানানোর সহজ গাইড: Whisper + Gemma 4 E2B + HyperFrames (৩০ সেকেন্ডের ডেমো)"
date: 2026-12-17T08:00:00+06:00
modified: 2026-12-19T00:25:00+06:00
categories: articles
excerpt: "অফলাইনে ২ বিলিয়নের Gemma 4, Whisper ও HyperFrames দিয়ে ভিডিও বানানোর গাইড।"
tags:
  - "লোকাল এআই ভিডিও এডিটিং"
  - "অফলাইন এআই দিয়ে ভিডিও বানানো"
  - "২ বিলিয়ন প্যারামিটার লোকাল মডেল"
  - "১৬ জিবি র‍্যামে লোকাল এলএলএম"
  - "বাংলা এআই টিউটোরিয়াল"
  - "ফার্স্ট প্রিন্সিপলস থিংকিং"
  - "রকিবুল হাসান"
  - "Gemma 4 E2B"
  - "Gemma 4 2B Local Model"
  - "Offline AI Video Editing"
  - "Local Whisper SRT"
  - "faster-whisper offline cache"
  - "OpenVINO Whisper Intel Iris GPU"
  - "LM Studio System Prompt Skill"
  - "HyperFrames Studio"
  - "GSAP HTML5 Video Animation"
  - "FFmpeg Local Video Pipeline"
  - "16GB RAM Local AI Workflow"
  - "Audiophile Chord Mojo Walkman Demo"
  - "Rakibul Hassan"
image:
  feature:
  teaser: local-ai-audiophile-video-bn-teaser.jpg
  thumb: local-ai-audiophile-video-bn-teaser.jpg
---

{% include toc.html %}

এলন মাস্ক মাঝে মাঝেই অ্যারিস্টটলের **ফার্স্ট প্রিন্সিপলস থিংকিং (First Principles Thinking)** নিয়ে কথা বলেন। এর মূল কথা হলো, কোনো কাজের হাইপ বা ওপরের চাকচিক্য দেখে ভয় না পেয়ে একদম গোড়া থেকে বুঝতে হবে কাজটা আসলে কীভাবে হয় এবং এর বেসিক কম্পোনেন্ট বা কাঠামো কী। এখন চারদিকে এআই বা ক্লড দিয়ে ভিডিও বানানোর যে হাইপ চলছে, তার ভিড়ে আমাদের আসল কাজ হলো একদম বেসিক স্টাইলে ভিডিও এডিটিংয়ের মূল মেকানিজমটা ধরে ফেলা।

সেটা বোঝার সবচেয়ে সহজ উপায় হলো একটি সাধারণ, ছোট ল্যাপটপে (যেমন আমার এই ১৬ জিবি র‍্যামের ল্যাপটপ) ইন্টারনেট পুরোপুরি বন্ধ রেখে, একদম অফলাইন লোকাল মডেল দিয়ে ছোট ভিডিও এডিট করে দেখা। যদি এই সাধারণ ল্যাপটপ আর ছোট ২ বিলিয়নের একটি লোকাল মডেল দিয়েই পুরো ভিডিও এডিটিংয়ের কাজটা করে ফেলা যায়, তাহলে বড় ফ্রন্টিয়ার মডেল দিয়ে কেন করা যাবে না? আমরা এখানে ঠিক এই মূল ধারণাটাই হাতে-কলমে প্রমাণ করে দেখাব।

কোনো ক্লাউড এপিআই বা ভারী ভিডিও এডিটর ছাড়াই নিজের ল্যাপটপে কীভাবে ৩০ সেকেন্ডের একটি প্রফেশনাল ভিডিও বানানো যায়, এই গাইডে তার পুরো প্রক্রিয়াটি সহজভাবে দেওয়া হলো। আমরা এখানে একটি অডিওফাইল (Audiophile) গিয়ার শোকেস ভিডিও বানাব, যেখানে ওয়াকম্যান ও ক্যাসেট, কর্ড মোজো (Chord Mojo) ড্যাক এবং অপটিক্যাল টসলিঙ্ক কানেক্টরের গল্পটি কার্ড ও সাবটাইটেলসহ দেখানো হবে।

![Local AI Video Pipeline Workflow]({{ site.url }}/images/audiophile-video-tutorial/workflow-pipeline.jpg)

সহজ কথায় পুরো কাজটি ৫টি ছোট ধাপে হয়: প্রথমে আপনার ফোনে রেকর্ড করা ৩০ সেকেন্ডের ভিডিও (`MP4`) থেকে **FFmpeg** দিয়ে অডিও (`WAV`) আলাদা করা হয়। এরপর অফলাইন **Whisper** সেই অডিও শুনে সময়সহ ইংরেজি লেখা (`SRT`) বানায়। সেই `SRT` ফাইলটি **LM Studio**-তে থাকা ছোট **Gemma 4 E2B** মডেলকে দিলে সে অ্যানিমেটেড কার্ড ও সাবটাইটেলের **HTML** কোড লিখে দেয়, আর সবশেষে **HyperFrames** সেই কোডটিকে ভিডিওর ওপর বসিয়ে ফাইনাল **MP4** বানিয়ে দেয়।

পুরো প্রক্রিয়াটি হাতে-কলমে ভিডিওতে দেখতে পারেন নিচে:

<iframe width="560" height="315" src="//www.youtube.com/embed/ZLtDlC7Ab2w" title="Local AI for Video Editing | বাংলা" frameborder="0" allowfullscreen> </iframe>

## কেন ১৬ জিবি শেয়ার্ড র‍্যামে Gemma 4 E2B সেরা পছন্দ

আপনার ল্যাপটপে Qwen 3.5 (9B) এবং Gemma 4 E2B দুটি মডেলই থাকলে লাইভ ক্লাস ডেমো বা জুম মিটিংয়ের পাশাপাশি কাজ করার জন্য **Gemma 4 E2B** ব্যবহার করাই সবচেয়ে বুদ্ধিমানের কাজ।

| বিষয় | Gemma 4 E2B | Qwen 3.5 (9B) |
|---|---|---|
| মেমোরি খরচ (Q4) | প্রায় ১.৮ থেকে ২.৫ জিবি | প্রায় ৬.০ থেকে ৬.৫ জিবি |
| ১৬ জিবি শেয়ার্ড র‍্যামে সুবিধা | জুম, ব্রাউজার ও FFmpeg-এর জন্য পর্যাপ্ত র‍্যাম থাকে | ব্রাউজার ও রেন্ডারিং চললে র‍্যাম ৯৭% পর্যন্ত ভরে যায় |
| লাইভ ডেমো স্পিড | খুব দ্রুত কোড জেনারেট করে | শেয়ার্ড র‍্যামে তুলনামূলক ধীর |
| ৩০ সেকেন্ডের প্রজেক্টে মান | ৩টি কার্ড ও সাবটাইটেল সহজেই হ্যান্ডেল করতে পারে | ছোট ল্যাপটপে অপ্রয়োজনীয় ভারী |

ছোট ২ বিলিয়ন প্যারামিটারের একটি মডেল দিয়েই যে কোনো ক্লাউড সাবস্ক্রিপশন ছাড়া চমৎকার অ্যানিমেটেড ভিডিও বানানো সম্ভব, শিক্ষার্থীদের সামনে সেটিই প্রমাণ করার জন্য ৩০ সেকেন্ডের ফরম্যাটে Gemma 4 E2B একদম পারফেক্ট।

## মূল দর্শন: এআইয়ের চোখে টাইমলাইন মানেই ট্রান্সক্রিপ্ট

সাধারণ ভিডিও এডিটরে আমরা চোখে অডিও ওয়েভফর্ম দেখে কার্ড বসাই। কিন্তু লোকাল এআই মডেল ভিডিও দেখে না বা শোনে না; সে পড়ে। তাই আমাদের ৩০ সেকেন্ডের ইংরেজি ভিডিওর কথাগুলো আগে Whisper দিয়ে টেক্সট এবং টাইমস্ট্যাম্পে (`audio.srt`) রূপান্তর করব। এরপর LM Studio-তে চলা Gemma 4 E2B সেই সময় অনুযায়ী HyperFrames-এর অ্যানিমেটেড কার্ড ও সাবটাইটেল তৈরি করে দেবে।

<figure style="margin: 1.5em 0;">
  <svg viewBox="0 0 1120 184" width="100%" role="img" aria-label="Local AI Video Pipeline: 30s Video to FFmpeg, Local Whisper, Gemma 4 E2B 2B Local Model, and HyperFrames Tracks" style="display:block; max-width:100%; height:auto; border-radius:12px; background:#0F172A; box-shadow:0 6px 18px rgba(15,23,42,0.16); font-family:'SiyamRupali','Hind Siliguri','Segoe UI',system-ui,sans-serif;">
    <defs>
      <marker id="arr-cyan" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#38BDF8"/>
      </marker>
      <marker id="arr-gold" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#FBBF24"/>
      </marker>
    </defs>

    <!-- Node 1: 30s Video -->
    <rect x="20" y="34" width="184" height="116" rx="12" fill="#1E293B" stroke="#38BDF8" stroke-width="2"/>
    <text x="112" y="66" text-anchor="middle" fill="#7DD3FC" font-size="13" font-weight="700">১. ইনপুট ভিডিও</text>
    <text x="112" y="95" text-anchor="middle" fill="#F8FAFC" font-size="17" font-weight="700">30s Video</text>
    <text x="112" y="122" text-anchor="middle" fill="#94A3B8" font-size="13" font-family="Consolas,monospace">audiophile-chain.mp4</text>

    <line x1="206" y1="92" x2="234" y2="92" stroke="#38BDF8" stroke-width="2.5" marker-end="url(#arr-cyan)"/>

    <!-- Node 2: FFmpeg -->
    <rect x="238" y="34" width="176" height="116" rx="12" fill="#1E293B" stroke="#38BDF8" stroke-width="2"/>
    <text x="326" y="66" text-anchor="middle" fill="#7DD3FC" font-size="13" font-weight="700">২. অডিও এক্সট্র্যাক্ট</text>
    <text x="326" y="95" text-anchor="middle" fill="#F8FAFC" font-size="17" font-weight="700">FFmpeg</text>
    <text x="326" y="122" text-anchor="middle" fill="#94A3B8" font-size="13" font-family="Consolas,monospace">audio.wav (16kHz)</text>

    <line x1="416" y1="92" x2="444" y2="92" stroke="#38BDF8" stroke-width="2.5" marker-end="url(#arr-cyan)"/>

    <!-- Node 3: Local Whisper -->
    <rect x="448" y="34" width="184" height="116" rx="12" fill="#1E293B" stroke="#34D399" stroke-width="2"/>
    <text x="540" y="66" text-anchor="middle" fill="#6EE7B7" font-size="13" font-weight="700">৩. অফলাইন ট্রান্সক্রিপ্ট</text>
    <text x="540" y="95" text-anchor="middle" fill="#F8FAFC" font-size="17" font-weight="700">Local Whisper</text>
    <text x="540" y="122" text-anchor="middle" fill="#94A3B8" font-size="13" font-family="Consolas,monospace">audio.srt</text>

    <line x1="634" y1="92" x2="662" y2="92" stroke="#FBBF24" stroke-width="2.5" marker-end="url(#arr-gold)"/>

    <!-- Node 4: Gemma 4 E2B (2B Local Model highlighted!) -->
    <rect x="666" y="24" width="212" height="136" rx="12" fill="#1E2433" stroke="#FBBF24" stroke-width="2.5"/>
    <rect x="702" y="13" width="140" height="22" rx="11" fill="#FBBF24"/>
    <text x="772" y="29" text-anchor="middle" fill="#0F172A" font-size="12.5" font-weight="800">2B লোকাল মডেল</text>
    <text x="772" y="66" text-anchor="middle" fill="#FDE68A" font-size="13" font-weight="700">৪. LM Studio (অফলাইন)</text>
    <text x="772" y="95" text-anchor="middle" fill="#FFFFFF" font-size="18" font-weight="700">Gemma 4 E2B</text>
    <text x="772" y="118" text-anchor="middle" fill="#FBBF24" font-size="12.5" font-weight="700">(২ বিলিয়ন প্যারামিটার)</text>
    <text x="772" y="140" text-anchor="middle" fill="#CBD5E1" font-size="13" font-family="Consolas,monospace">index.html + GSAP</text>

    <line x1="880" y1="92" x2="908" y2="92" stroke="#FBBF24" stroke-width="2.5" marker-end="url(#arr-gold)"/>

    <!-- Node 5: HyperFrames Tracks -->
    <rect x="912" y="34" width="188" height="116" rx="12" fill="#1E293B" stroke="#38BDF8" stroke-width="2"/>
    <text x="1006" y="64" text-anchor="middle" fill="#7DD3FC" font-size="13" font-weight="700">৫. HyperFrames আউটপুট</text>
    <text x="1006" y="92" text-anchor="middle" fill="#F8FAFC" font-size="15.5" font-weight="700">Track 1: 3 Gear Cards</text>
    <text x="1006" y="116" text-anchor="middle" fill="#F8FAFC" font-size="15.5" font-weight="700">Track 2: Subtitles</text>
    <text x="1006" y="138" text-anchor="middle" fill="#6EE7B7" font-size="12.5" font-family="Consolas,monospace">audiophile-final.mp4</text>
  </svg>
</figure>

## ১. যা যা লাগবে (প্রাথমিক সেটআপ)

এই প্রজেক্টটি সম্পূর্ণ নিজের ল্যাপটপে চালানোর জন্য নিচের টুলগুলো প্রয়োজন হবে:

- **FFmpeg:** যেমন `D:\ffmpeg\bin\ffmpeg.exe` (ভিডিও থেকে অডিও আলাদা করার জন্য)।
- **Node.js এবং HyperFrames:** ব্রাউজারে এইচটিএমএল অ্যানিমেশন প্রিভিউ এবং MP4 রেন্ডার করার জন্য।
- **Python ও Whisper (`faster-whisper` অথবা `openvino-genai`):** অডিও থেকে সময়সহ ইংরেজি ট্রান্সক্রিপ্ট (`audio.srt`) বানানোর জন্য (নিচের ধাপ ২-এ এর ইনস্টল ও ক্যাশ করার পদ্ধতি দেওয়া আছে)।
- **LM Studio + Gemma 4 E2B:** ১৬ জিবি শেয়ার্ড র‍্যামের ল্যাপটপে স্মুথলি কোড জেনারেট করার জন্য কম মেমোরি নেয়।

(নোট: স্পিচ-টু-টেক্সট মডেলটির নাম OpenAI-এর ওপেন-সোর্স Whisper। এটি আপনার অডিও এডিট করবে না, শুধু সময়সহ ইংরেজি লেখা তৈরি করবে।)

## ২. ৩০ সেকেন্ডের ভিডিওর ৩টি ধাপ (`audiophile-chain.mp4`)

![Audiophile Gear Signal Chain]({{ site.url }}/images/audiophile-video-tutorial/audiophile-gear-chain.jpg)

ইংরেজিতে কথা বলে একটানা ৩০ সেকেন্ডের একটি ভার্টিক্যাল (1080x1920) ভিডিও রেকর্ড করুন, যেখানে নিচের ৩টি বিষয় দেখানো হবে:

১. **আইওয়া ওয়াকম্যান ও ক্যাসেট (Aiwa Walkman & Cassette):** পুরোনো ওয়াকম্যান এবং অ্যানালগ ক্যাসেট প্লেব্যাক।
২. **কর্ড মোজো ড্যাক (Chord Mojo DAC):** ডিজিটাল থেকে অ্যানালগ কনভার্সনের জন্য পোর্টেবল রেফারেন্স ড্যাক।
৩. **অপটিক্যাল টসলিঙ্ক কানেক্টর (Optical Toslink Connector):** সিগন্যাল পাঠানোর অপটিক্যাল কেবল সংযোগ।

## ৩. ধাপে ধাপে কাজ

### ধাপ ১: প্রজেক্ট ফোল্ডার তৈরি করা

PowerShell খুলে নিচের কমান্ডগুলো চালিয়ে আপনার প্রজেক্ট ফোল্ডার তৈরি করুন:

```powershell
mkdir D:\audiophile-demo
cd D:\audiophile-demo
npx hyperframes init . --skip-skills
```

ইন্টারঅ্যাক্টিভ প্রম্পটে **Blank** সিলেক্ট করে Enter চাপুন। এটি প্রজেক্ট তৈরি করে সরাসরি ব্রাউজারে HyperFrames Studio (`localhost:3002`) চালু করবে। তাই ওই টার্মিনালটি বন্ধ না করে `Ctrl + Shift + ~` চেপে নতুন একটি টার্মিনাল ট্যাব খুলুন।

(কেন `--skip-skills` ব্যবহার করছি: HyperFrames-এর বিল্ট-ইন স্কিল ফাইলগুলো বড় কোডিং এজেন্টদের জন্য তৈরি, যেগুলো বেশ বড় হয়। Gemma 4 E2B-এর মতো ছোট লোকাল মডেল LM Studio-তে সেই স্কিল ফাইল সরাসরি পড়তে বা ৪,০৯৬ কনটেক্সটে ধরে রাখতে পারে না। তাই ফোল্ডার পরিষ্কার রাখতে আমরা `--skip-skills` দিয়ে শুরু করেছি এবং মূল নিয়মগুলো সংক্ষেপে ধাপ ৩-এর System Prompt-এ রেখে দিয়েছি।)

এবার `D:\audiophile-demo` ফোল্ডারের ভেতরে `assets` নামে একটি ফোল্ডার বানিয়ে আপনার ৩০ সেকেন্ডের ভিডিওটি `audiophile-chain.mp4` নামে সেখানে রাখুন:

```text
D:\audiophile-demo\
├── assets\
│   └── audiophile-chain.mp4
└── index.html
```

### ধাপ ২: ৩০ সেকেন্ডের অডিও আলাদা করা এবং অফলাইন Whisper চালানো

১. প্রথমে FFmpeg দিয়ে ৩০ সেকেন্ডের ভিডিও থেকে ১৬ কিলোহার্টজের পরিষ্কার মনো WAV অডিও বের করে নিন। ইনপুট ফাইলের আগে `-i` ফ্ল্যাগটি অবশ্যই রাখতে হবে:

```powershell
D:\ffmpeg\bin\ffmpeg.exe -y -i ./assets/audiophile-chain.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 ./assets/audio.wav
```

২. এবার অডিও থেকে ইংরেজি ট্রান্সক্রিপ্ট (`./assets/audio.srt`) তৈরি করার পালা। প্রথমবার শিক্ষার্থীদের পিসিতে `faster-whisper` (অথবা `OpenVINO`) ইনস্টল করে মডেলগুলো `D:\AI-models`-এ ক্যাশ করে নিতে হবে; এরপর থেকে ইন্টারনেট ছাড়াই অফলাইনে কাজ করা যাবে।

![Offline Whisper Model Caching]({{ site.url }}/images/audiophile-video-tutorial/whisper-offline-cache.jpg)

**কেন মডেলগুলো `D:\AI-models`-এ ক্যাশ করা হয় (শিক্ষার্থীদের জন্য সহজ ব্যাখ্যা):**
- **সময় ও ইন্টারনেট বাঁচায়:** Whisper `large-v3`-এর মতো মডেলগুলো প্রায় ১.৫ থেকে ৩ জিবি সাইজের হয়। একবার ক্যাশ করে রাখলে পরের বার আর ডাউনলোড করতে হয় না, এমনকি `local_files_only=True` দিয়ে একদম ইন্টারনেট ছাড়াই চালানো যায়।
- **C: ড্রাইভ নিরাপদ রাখে:** ডিফল্টভাবে Hugging Face এবং `pip` সবকিছু Windows-এর `C:` ড্রাইভে ডাউনলোড করে। `$env:HF_HOME` এবং `$env:PIP_CACHE_DIR` `D:` ড্রাইভে সেট করলে `C:` ড্রাইভের জায়গা নষ্ট হয় না।
- **সহজে অন্য পিসিতে শেয়ার করা যায়:** একবার ডাউনলোড হয়ে গেলে পুরো `D:\AI-models` ফোল্ডারটি পেনড্রাইভে কপি করে অন্য শিক্ষার্থীর পিসিতে দিলেও সরাসরি অফলাইনে কাজ করবে।

**নতুন পিসিতে শিক্ষার্থীদের জন্য ইনস্টল ও ক্যাশ করার ধাপ (একবার করলেই যথেষ্ট):**

১. প্রথমে `D:` ড্রাইভে ক্যাশ ফোল্ডার তৈরি করে এনভায়রনমেন্ট ভেরিয়েবল সেট করুন:

```powershell
mkdir D:\AI-models\hf_cache, D:\AI-models\pip_cache, D:\AI-models\openvino
$env:HF_HOME = "D:\AI-models\hf_cache"
$env:PIP_CACHE_DIR = "D:\AI-models\pip_cache"
```

২. `faster-whisper` ইনস্টল করুন এবং প্রথমবার অনলাইনে মডেলটি ক্যাশ করুন:

```powershell
pip install faster-whisper
python -c "from faster_whisper import WhisperModel; WhisperModel('large-v3', device='cpu', compute_type='int8', download_root=r'D:\AI-models\hf_cache\hub')"
```

(এই কমান্ডটি `Systran/faster-whisper-large-v3` মডেলটি `D:\AI-models\hf_cache\hub`-এ সেভ করে ফেলবে। এরপর থেকে নিচের অফলাইন কমান্ডে `local_files_only=True` ব্যবহার করা যাবে।)

৩. *(ঐচ্ছিক — Intel Iris GPU-তে চালানোর জন্য)* `openvino-genai` ইনস্টল করে OpenVINO মডেল ডাউনলোড করুন:

```powershell
pip install openvino-genai huggingface_hub
huggingface-cli download OpenVINO/whisper-large-v3-int8-ov --local-dir D:\AI-models\openvino\whisper-large-v3-int8-ov
```

**এবার অফলাইনে `./assets/audio.srt` তৈরি করুন (যেকোনো একটি অপশন ব্যবহার করুন):**

**অপশন ক: CPU-তে `faster-whisper` (`large-v3`) চালানো (সবচেয়ে নির্ভুল, কোনো শব্দ লুপ হয় না)**

Python 3.14-এ `faster-whisper`-এর বিল্ট-ইন PyAV ডিকোডারে (`av.open`) `metadata_errors` এরর আসতে পারে। তাই `wave` এবং `numpy` দিয়ে সরাসরি PCM অডিও পাঠালে কোনো এরর ছাড়াই অফলাইনে ট্রান্সক্রিপ্ট হয়ে যাবে:

```powershell
python -c "import wave, numpy as np; from faster_whisper import WhisperModel; w = wave.open(r'./assets/audio.wav', 'rb'); pcm = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float32) / 32768.0; model = WhisperModel('large-v3', device='cpu', compute_type='int8', download_root=r'D:\AI-models\hf_cache\hub', local_files_only=True); segments, _ = model.transcribe(pcm, language='en'); f = open(r'./assets/audio.srt', 'w', encoding='utf-8'); [f.write(f'{i}\n{int(s.start//3600):02}:{int((s.start%3600)//60):02}:{s.start%60:06.3f}'.replace('.', ',') + f' --> {int(s.end//3600):02}:{int((s.end%3600)//60):02}:{s.end%60:06.3f}'.replace('.', ',') + f'\n{s.text.strip()}\n\n') for i, s in enumerate(segments, 1)]; f.close(); print('Saved audio.srt')"
```

**অপশন খ: Intel Iris GPU-তে OpenVINO (`whisper-large-v3-int8-ov`) চালানো (দ্রুততর গতির জন্য)**

```powershell
python -c "import openvino_genai as ov, wave, numpy as np; w = wave.open(r'./assets/audio.wav', 'rb'); pcm = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float32) / 32768.0; pipe = ov.WhisperPipeline(r'D:\AI-models\openvino\whisper-large-v3-int8-ov', device='GPU'); res = pipe.generate(pcm, language='<|en|>', task='transcribe', return_timestamps=True); f = open(r'./assets/audio.srt', 'w', encoding='utf-8'); [f.write(f'{i}\n{int(c.start_ts//3600):02}:{int((c.start_ts%3600)//60):02}:{c.start_ts%60:06.3f}'.replace('.', ',') + f' --> {int(c.end_ts//3600):02}:{int((c.end_ts%3600)//60):02}:{c.end_ts%60:06.3f}'.replace('.', ',') + f'\n{c.text.strip()}\n\n') for i, c in enumerate(res.chunks, 1)]; f.close(); print('Saved audio.srt via OpenVINO GPU')"
```

(টিপ: `local_files_only=True` থাকার কারণে `faster-whisper` সরাসরি `D:\AI-models\hf_cache\hub` ফোল্ডার থেকে মডেল নেবে, অনলাইনে কিছু খুঁজবে না। আর OpenVINO GPU মোডে কোনো দ্রুত কথায় শব্দ রিপিট হলে অপশন ক ব্যবহার করবেন।)

### ধাপ ৩: LM Studio-তে Gemma 4 E2B সেট করা

![LM Studio System Prompt as a Lightweight Skill]({{ site.url }}/images/audiophile-video-tutorial/lmstudio-system-prompt-skill.jpg)

১. LM Studio খুলে Gemma 4 E2B মডেলটি লোড করুন।
২. মডেল সেটিংস ও ডান পাশের Inference প্যানেলে নিচের মানগুলো দিন:
   - **Context Length:** `4096`
   - **Temperature:** `0.2` (কোড একদম পরিষ্কার ও প্রেডিক্টেবল রাখে)।
   - **Thinking / Reasoning:** `Off` (লাইভ ক্লাসে মডেল যেন অহেতুক `<thought>` লিখে সময় নষ্ট না করে)।
৩. ডান পাশের **System Prompt** বক্সে <a href="{{ site.url }}/files/audiophile-video-tutorial/gemma-4-e2b-system-prompt.txt" download>gemma-4-e2b-system-prompt.txt</a> ফাইলটির লেখা হুবহু পেস্ট করুন (নিচের [পরিশিষ্ট](#appendix-files) থেকেও ডাউনলোড করতে পারবেন)। এই System Prompt-টিই এখানে একটি ছোট **"এআই স্কিল" (Skill)**-এর কাজ করে, যা একবার সেট করে রাখলে শিক্ষার্থীরা শুধু সহজ ভাষায় মূল প্রম্পটটি লিখলেই হবে।

### ধাপ ৪: Gemma 4 E2B দিয়ে `index.html` তৈরি করা

`./assets/audio.srt` ফাইলটি খুলে ভেতরের লেখা কপি করুন (`Get-Content .\assets\audio.srt`) এবং LM Studio-র নতুন চ্যাটে নিচের সহজ প্রম্পটটির সাথে পেস্ট করুন:

```text
Create index.html for my 30-second vertical video (./assets/audiophile-chain.mp4) using the transcript below.

Show:
1. 3 large blue geometric cards in the upper-right third next to my head, shown ONE AT A TIME (sequentially, no overlap) from 0s to 30s:
   - Aiwa Walkman & Cassette
   - Chord Mojo DAC
   - Optical Toslink Connector
2. Clean subtitles near the bottom covering EVERY spoken line from 0s to 30s, using each line's own exact SRT start and duration (no overlap).

Fade each card and subtitle in and out smoothly.

My audio.srt:
[এখানে আপনার audio.srt ফাইলটির লেখা পেস্ট করুন]
```

Gemma যে HTML কোডটি দেবে, সেটি কপি করে `D:\audiophile-demo\index.html` ফাইলে পেস্ট করে সেভ করুন। (যদি লাইভ ক্লাসে মডেল কোনো ট্যাগ মিস করে, তবে [পরিশিষ্ট](#appendix-files) থেকে পরীক্ষিত ব্যাকআপ `index.html` ডাউনলোড করে ব্যবহার করতে পারবেন।)

### ধাপ ৫: লিন্ট, প্রিভিউ এবং রেন্ডার

নতুন টার্মিনাল ট্যাবে নিচের কমান্ডগুলো চালান:

১. কোডে কোনো এরর আছে কি না তা যাচাই করতে:

```powershell
npx hyperframes lint
```

২. ব্রাউজার স্টুডিওতে (`localhost:3002`) প্রিভিউ দেখতে এবং কার্ডের পজিশন ঠিক করতে:

```powershell
npx hyperframes preview
```

![HyperFrames Studio Annotated Guide]({{ site.url }}/images/audiophile-video-tutorial/hyperframes-studio-bn.png)

স্টুডিওর ইন্টারফেসটি খুব সহজ: বাম পাশে **১. প্রজেক্ট ফাইল (`index.html`)** ও **২. কোড চেক (`Lint`)**, মাঝখানে **৩. লাইভ ভিডিও প্রিভিউ**, উপরে ডান দিকে **৪. ভিডিও এক্সপোর্ট (`Export`)** এবং নিচে টাইমলাইনে **৫. মেইন ভিডিও**, **৬. গিয়ার কার্ড (`Track 2`)** ও **৭. সাবটাইটেল (`Track 3`)** দেখা যাবে। (জরুরি টিপ: ব্রাউজার প্রিভিউ আগে থেকেই চালু থাকলে নতুন করে `preview` চালানোর দরকার নেই; `index.html` সেভ করলেই স্টুডিওতে আপডেট দেখা যাবে।)

৩. দ্রুত টেস্ট করার জন্য ড্রাফট রেন্ডার:

```powershell
npx hyperframes render --quality draft -o audiophile-draft.mp4
```

৪. সব টাইমিং ঠিক থাকলে ফাইনাল হাই-কোয়ালিটি ৩০ সেকেন্ডের MP4 এক্সপোর্ট:

```powershell
npx hyperframes render -o audiophile-final.mp4
```

## ৪. সমস্যা এড়ানোর গুরুত্বপূর্ণ গার্ডরেল (Guardrails)

লাইভ ক্লাস ডেমো বা নিজের প্রজেক্ট করার সময় যেন কোনো এরর না আসে, সেজন্য নিচের নিয়মগুলো অবশ্যই মেনে চলুন:

- **আগে `init`, পরে `assets`:** প্রজেক্ট ফোল্ডার পুরোপুরি খালি থাকা অবস্থায় `npx hyperframes init . --skip-skills` চালান। আগে থেকেই `assets` ফোল্ডার বানিয়ে রাখলে ওভাররাইট ওয়ার্নিং আসবে। আর `init` চলার সময় `Ctrl + C` চাপবেন না।
- **নতুন টার্মিনাল ট্যাব ব্যবহার:** `init` শেষে ব্রাউজারে `localhost:3002` চালু হলে সেই টার্মিনালটি বন্ধ না করে `Ctrl + Shift + ~` চেপে নতুন একটি ট্যাব খুলুন এবং বাকি কমান্ডগুলো সেখানে চালান।
- **FFmpeg-এ `-i` ফ্ল্যাগ:** ইনপুট ভিডিও ফাইলের আগে সবসময় `-i` ফ্ল্যাগ রাখবেন, নাহলে FFmpeg সেটিকে আউটপুট ফাইল ভেবে এরর দেবে।
- **LM Studio-তে সবসময় New Chat:** প্রম্পট বদলালে বা নতুন করে জেনারেট করতে চাইলে অবশ্যই নতুন চ্যাট উইন্ডো খুলুন, পুরোনো চ্যাটে চালালে মডেল কনটেক্সট ভরে গিয়ে কোড কেটে দেবে।
- **System Prompt-এ আসল CSS মান:** `"dark"` বা `"gold"`-এর মতো সাধারণ শব্দের বদলে System Prompt-এ সবসময় আসল CSS কোড (`rgba(15, 23, 42, 0.9)`, `3px solid #f59e0b`) রাখবেন। তা না হলে ছোট মডেল `background: dark;` লিখে ফেলবে যা কাজ করে না।
- **সব সময় `tl.to()`, কখনো `gsap.to()` নয়:** HyperFrames টাইমলাইনের সাথে সিঙ্ক করার জন্য অ্যানিমেশন অবশ্যই `tl.to()`-এর ভেতরে থাকতে হবে। `gsap.to()` ব্যবহার করলে কার্ডগুলো সাথে সাথেই প্লে হয়ে যাবে এবং টাইমলাইনে দেখাবে না।
- **`lint`-এ `0 error(s)` নিশ্চিত করা:** রেন্ডারের আগে `npx hyperframes lint` চালিয়ে দেখুন যেন `0 error(s)` থাকে (বিশেষ করে `<video>` ট্যাগে `id="gear-video"` এবং `data-has-audio="true"` থাকা জরুরি)। কিছু ওয়ার্নিং (`timeline_track_too_dense`) থাকলে রেন্ডারে কোনো সমস্যা হয় না।
- **১৬ জিবি র‍্যাম সুরক্ষা:** জুম মিটিং বা একাধিক ব্রাউজার ট্যাব খোলা থাকলে Qwen 9B-এর বদলে Gemma 4 E2B ব্যবহার করুন এবং `npx hyperframes render` চালানোর আগে প্রয়োজনে LM Studio থেকে মডেল **Unload** করে র‍্যাম খালি করে নিন।

## ৫. পরিশিষ্ট (ফাইল ডাউনলোড) {: #appendix-files}

মূল টিউটোরিয়ালটি ছোট ও পরিষ্কার রাখার জন্য নিচের ফাইল দুটি আলাদা রাখা হয়েছে। GitHub Pages বা যেকোনো ব্রাউজার থেকেই সরাসরি ডাউনলোড করতে পারবেন:

- **LM Studio System Prompt (একবারই সেট করতে হয়):** <a href="{{ site.url }}/files/audiophile-video-tutorial/gemma-4-e2b-system-prompt.txt" download>gemma-4-e2b-system-prompt.txt ডাউনলোড করুন</a>
- **ব্যাকআপ `index.html` (সতর্কতামূলক ফাইল):** <a href="{{ site.url }}/files/audiophile-video-tutorial/backup-index.html" download>backup-index.html ডাউনলোড করুন</a>
