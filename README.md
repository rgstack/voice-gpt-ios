# Talk to the API. Before there was an app.

## A voice-chat iOS app built approximately two weeks after OpenAI's Chat Completions API launched.

**Author:** Rajan Gupta · [rajangupta.ai](https://rajangupta.ai)

---

## The timing

- **March 1, 2023** — OpenAI opens the `gpt-3.5-turbo` Chat Completions API to the public.
- **~March 13–14, 2023** — this repo is born (~2 weeks later).

No ChatGPT iOS app existed yet. Voice-to-AI-to-voice was not a thing you could download. If you wanted to *talk* to a large language model on your phone, you had to build it.

So I did.

---

## What it does

A full voice conversation loop in native iOS:

1. 🎙️ **Tap the mic** — Apple `Speech` framework transcribes in real time.
2. 📡 **Round-trip to OpenAI** — transcript goes to Chat Completions via the `OpenAISwift` library.
3. 🧠 **Response comes back** — streamed into a SwiftUI chat log.
4. 🌍 **Detect language** — `NLLanguageRecognizer` figures out what language the reply is in.
5. 🔊 **Speak it back** — `AVSpeechSynthesizer` picks the matching voice (English, French, German, Spanish, whatever the reply uses) and reads it aloud.

The AI persona: **Julie** — terse, helpful, four-word answers.

```swift
ChatMessage(
  role: .system,
  content: "Your name is Julie and you can go to any extent to help. Just answer in 4 words."
)
```

---

## The stack (2023 edition)

- **SwiftUI** — chat log, bubbles, mic button
- **Apple `Speech`** — streaming speech-to-text
- **Apple `AVFoundation`** — audio session + speech synthesis
- **Apple `NaturalLanguage`** — `NLLanguageRecognizer` for detecting the reply language
- **`OpenAISwift`** — community Swift wrapper for the OpenAI API (before official SDKs existed)
- **OpenAI `gpt-3.5-turbo`** — the only Chat Completions model at the time

---

## Architecture

```
       Mic button
           │
           ▼
    Apple Speech
  (streaming STT)
           │
        text
           │
           ▼
    OpenAISwift
           │
        request
           │
           ▼
 OpenAI gpt-3.5-turbo
           │
        reply
           │
           ▼
 NLLanguageRecognizer
     (detect lang)
           │
           ▼
 AVSpeechSynthesizer
   (match voice +
    speak)
```

---

## Why this still matters for a portfolio

Anyone can integrate an LLM in 2026. In March 2023:

- Function calling didn't exist yet
- Streaming was new
- There were no official Swift SDKs
- Nobody had seen a voice-first LLM iOS app
- The model was `gpt-3.5-turbo` with a **4K context window**

This app proved the voice-in / LLM / voice-out loop was *possible on iOS today*. Siri was still keyword-bound. Alexa couldn't hold a conversation. This app could.

It's a credential in the same way being on Twitter in 2007 is a credential: nobody's asking you to go back and rebuild it — they're asking *"were you paying attention then?"*

---

## Code access

The code is private. Email me if you'd like to see it — happy to walk through the voice pipeline or the language-matching logic.

---

*Tagline: "Julie. Four words at a time."*
