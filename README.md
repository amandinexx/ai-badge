# Spot the four mechanics in the wild

## 1. Token count
I pasted this sentence into the OpenAI tokeniser (GPT-5.x setting): *"Im going to do this homework, we will act as BI task force. We will present to the Board and the Executive. We also have a Sponsor. The business is a clinic in Ireland. There are a number of data assets to work on. Interestingly, the data assets are released in 2 phases."*

**Result: 63 tokens, 272 characters.**

**Explanation:** Models read text as tokens (whole words, word pieces or punctuation), not letters, and here one token was about 4 characters, matching the usual rule of thumb.

![Token count](token-count.png)

## 2. Context overflow
**What I did:** I told ChatGPT and Gemini my favourite fruit (pineapple) at the start of a chat, then sent very long text, and finally asked what my favourite fruit was.

**What happened:** Both still answered "pineapple", so I could not cause an overflow.

**Explanation:** The context window is a fixed token limit, but modern windows are huge (Gemini's is around a million tokens), so a normal chat rarely fills them, and these apps can also save personal facts in a separate memory feature.

## 3. Temperature comparison
**What I did:** I sent the same prompt twice to ChatGPT: *"Can you suggest me one dish for dinner tonight? Just one answer."*

- Answer A: Vietnamese caramelised pork belly and eggs (Thịt kho trứng) with jasmine rice and greens.
- Answer B: Korean spicy beef bibimbap.

**Explanation:** The same prompt gave two different answers because the chat app's temperature is above zero, so the model samples from several likely words instead of always picking the most likely one.

![Temperature comparison](temperature.png)

## 4. Hallucination
**What I did:** I tried to trigger a hallucination with very niche prompts, including a false-premise one: *"Summarise the 2017 paper by Dr. Siobhán Ní Bhriain on blockchain traceability for Connemara lamb, including the journal, volume, and key findings."* (The paper is made up.)

**What happened:** I tried this and a second prompt (three papers on machine learning for Kerry cattle milk yield) in both ChatGPT and Gemini. Both models refused to invent anything and said the papers could not be found or verified.

**Explanation:** I did not catch a hallucination, because current models are trained to admit when they can't verify a source. The signatures I was watching for were a citation that looks oddly specific (exact author, journal, volume and pages), stated with full confidence, that can't be found on Google Scholar.

![Hallucination test](hallucination-test.png)
