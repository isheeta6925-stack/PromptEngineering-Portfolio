# Prompt Engineering Portfolio

**Name:** ISHEETA SRIVASTAVA
**Date:** June 5, 2026
**LLM Used:** Claude Sonnet 4.6 (Anthropic)

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain "neural networks" to a 10-year-old.

---

**Initial Prompt (V1):**
> Explain what neural networks are.

**V1 Output:**
> A neural network is a computational model inspired by the structure and function of biological neural networks in animal brains. It consists of layers of interconnected nodes (neurons) that process information using connectionist approaches. Neural networks learn from training data by adjusting weighted connections between nodes through a process called backpropagation, minimizing a loss function via gradient descent.

*Observation: Two problems here — I forgot to even mention "10-year-old" in the prompt, so the model had no idea who the audience was. And the output it gave was way too technical, full of jargon like "backpropagation" and "gradient descent." A 10-year-old would close the tab immediately. First lesson: if you don't tell the model who it's writing for, it defaults to a textbook register.*

---

**Refined Prompt (V2):**
> Explain what neural networks are to a 10-year-old child. Use simple words and avoid technical jargon.

**V2 Output:**
> A neural network is a computer program that learns the way your brain does. Just like your brain has lots of tiny cells called neurons that send messages to each other, a neural network has lots of tiny math parts that also pass information around. When you teach it by showing it many examples — like pictures of cats — it slowly learns to recognize cats on its own. The more examples you show it, the smarter it gets!

*Observation: Much better! But still a bit bland. Adding an analogy and a storytelling element would make it more engaging for a child.*

---

**Final Prompt (V3):**
> You are a fun and enthusiastic teacher who loves explaining science to kids. Explain what neural networks are to a curious 10-year-old. Use a relatable real-world analogy, keep it under 150 words, and end with something that makes the child feel excited about technology.

**V3 Output (Final):**
> Imagine you're learning to tell apart dogs and cats. At first, you make mistakes — you might call a fluffy dog a cat! But the more animals you see, the better you get. Your brain is learning.

> A neural network is kind of like a mini-brain inside a computer. It's made of thousands of tiny "decision makers" all connected together, like a giant team working on a puzzle. When you show it thousands of pictures of dogs and cats, it slowly figures out the differences — pointy ears, long snouts, whatever helps it decide.

> And the amazing part? Nobody tells it the exact rules. It figures them out on its own, just like you do!

> Neural networks are already inside your phone, your games, and even self-driving cars. You're growing up in the most exciting time in history. 🚀

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.

---

**Initial Prompt (V1):**
> Write an email declining a job offer.

**V1 Output:**
> Subject: Job Offer
>
> Dear Hiring Manager,
>
> Thank you for the offer. Unfortunately, I have decided to decline. I wish you all the best.
>
> Regards,
> [Name]

*Observation: This is cold, abrupt, and burns bridges completely. No reason given, no warmth, no future relationship maintained.*

---

**Refined Prompt (V2):**
> Write a professional and polite email declining a job offer. Express gratitude, give a brief reason, and keep the door open for future opportunities.

**V2 Output:**
> Subject: Re: Job Offer — Software Engineer Position
>
> Dear [Hiring Manager's Name],
>
> Thank you so much for offering me the Software Engineer role at [Company Name]. After careful consideration, I have decided to decline the offer. I have accepted another position that more closely aligns with my current career goals.
>
> I truly enjoyed meeting the team and learning about your work. I hold [Company Name] in high regard and hope our paths cross again in the future.
>
> Thank you again for your time and consideration.
>
> Warm regards,
> [Your Name]

*Observation: Much better. But the reason feels generic. Adding specific compliments about the company and a more personal touch would make it stand out.*

---

**Final Prompt (V3):**
> You are a professional career coach helping a recent graduate. Write a warm, sincere email declining a job offer for a Software Engineer position at a tech startup called "NovaByte." The candidate is declining because they accepted an offer at another company. The tone should be gracious and leave a genuinely positive impression. Include a specific compliment about the company culture or interview process, and express hope to stay in touch professionally.

**V3 Output (Final):**
> Subject: Re: Software Engineer Offer — With Gratitude
>
> Dear [Hiring Manager's Name],
>
> I want to start by saying how genuinely grateful I am for the offer to join NovaByte as a Software Engineer. The entire process — from the initial screening to the technical rounds — was one of the most thoughtful and well-organized hiring experiences I've had, and it truly reflects the kind of team culture you've built.
>
> After a great deal of thought, I have decided to accept an offer with another organization that I feel is the right fit for where I am in my career right now. This was not an easy decision, especially given how impressed I was by your team's vision and the problems NovaByte is tackling.
>
> I sincerely hope our professional paths cross again. I'll be following NovaByte's growth closely and would love to stay connected on LinkedIn.
>
> Thank you again for your time, your patience, and for making me feel so welcome throughout this process.
>
> Warmly,
> ISHEETA SRIVASTAVA

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

---

**Initial Prompt (V1):**
> Write a tagline for an eco-friendly water bottle.

**V1 Output:**
> "Stay hydrated, save the planet."

*Observation: It works, but it's incredibly generic. Hundreds of brands use some version of this. It needs personality.*

---

**Refined Prompt (V2):**
> Write 5 creative and catchy marketing taglines for a new eco-friendly water bottle brand. Make them memorable and unique.

**V2 Output:**
> 1. "Sip smarter. Live greener."
> 2. "Every drop counts. Make yours matter."
> 3. "Hydration without the guilt."
> 4. "Good for you. Better for Earth."
> 5. "Bottle the change you want to see."

*Observation: Better variety, but they still feel safe and seen-before. Giving the brand a name and target audience will push the creativity further.*

---

**Final Prompt (V3):**
> You are a creative director at a top advertising agency. The client is "Ripple & Rise," a premium eco-friendly water bottle brand targeting adventurous millennials and Gen Z who care about sustainability. Create 5 bold, emotionally resonant taglines. They should feel fresh, modern, and slightly poetic — not corporate. Think Nike-level brevity and punch.

**V3 Output (Final):**
> 1. **"Leave trails, not plastic."**
> 2. **"The planet called. You answered."**
> 3. **"Carry less. Mean more."**
> 4. **"Refill the world."**
> 5. **"Your thirst shouldn't cost the ocean."**

---

### 1.2 Iteration Documentation

**Scenario A — Technical Explanation:**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Explain what neural networks are." | N/A | N/A |
| V2 | "Explain what neural networks are to a 10-year-old child. Use simple words and avoid technical jargon." | Added target audience and language constraint | Removed jargon; the response became more accessible and child-friendly |
| V3 | "You are a fun and enthusiastic teacher who loves explaining science to kids. Explain what neural networks are to a curious 10-year-old. Use a relatable real-world analogy, keep it under 150 words, and end with something that makes the child feel excited about technology." | Added expert role, word limit, analogy instruction, and emotional ending | Produced an engaging, story-driven explanation with emotional resonance that a child would enjoy |

**Scenario B — Professional Email:**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Write an email declining a job offer." | N/A | N/A |
| V2 | Added instructions to express gratitude, give a reason, and keep the door open | Added tone guidance and structural requirements | Output became warmer and professionally appropriate |
| V3 | "You are a professional career coach helping a recent graduate. Write a warm, sincere email declining a job offer for a Software Engineer position at a tech startup called 'NovaByte.' The candidate is declining because they accepted an offer at another company. The tone should be gracious and leave a genuinely positive impression. Include a specific compliment about the company culture or interview process, and express hope to stay in touch professionally." | Added role, company name, specific context, and instruction to include a genuine compliment | Output felt personal and authentic, not templated — the kind of email that actually maintains relationships |

**Scenario C — Creative Content:**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Write a tagline for an eco-friendly water bottle." | N/A | N/A |
| V2 | Asked for 5 taglines, added "creative and catchy" qualifier | Increased quantity and added quality direction | Generated variety, though still somewhat generic |
| V3 | "You are a creative director at a top advertising agency. The client is 'Ripple & Rise,' a premium eco-friendly water bottle brand targeting adventurous millennials and Gen Z who care about sustainability. Create 5 bold, emotionally resonant taglines. They should feel fresh, modern, and slightly poetic — not corporate. Think Nike-level brevity and punch." | Added expert role, brand name, target audience (millennials/Gen Z), and a concrete stylistic benchmark | Output became bold, brief, and emotionally resonant — significantly above generic sustainability marketing copy |

---

### 1.3 Role and Context Analysis

I used role assignment and context setting in all three scenarios, though it was most visible in Scenarios A, B, and C. In Scenario A, framing the prompt with "You are a fun and enthusiastic teacher who loves explaining science to kids" immediately shifted the tone from textbook-dry to conversational and playful — the output included storytelling, a relatable analogy, and genuine excitement that the roleless V1 prompt never came close to. In Scenario B, assigning the role of "professional career coach helping a recent graduate" and adding specific context — a named company (NovaByte), a defined role, a reason for declining — transformed a cold three-line rejection into a warm, professionally considered email that actually felt human. In Scenario C, the role of "creative director at a top advertising agency" combined with a brand name, target demographic, and a stylistic benchmark ("Nike-level brevity") gave the model a creative identity to write from, which produced far more distinctive taglines than any generic eco-bottle prompt ever could. What I found most interesting across all three is that context acts as a filter: the more specific the situation you give the model, the narrower and more purposeful its output becomes — and that constraint, paradoxically, produces better work than leaving things open-ended.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Writing a product description for a laptop.

**Prompt used across all three tests (identical):**
> Write a 3-sentence product description for a lightweight, high-performance laptop designed for students and professionals.

---

**Test 1 — Low Temperature (Simulated: added "Be precise and consistent. Stick to factual product features only.")**

*Temperature: ~0.1 (simulated)*

**Output:**
> The ProBook X1 is a lightweight laptop weighing just 1.2 kg, designed for students and professionals who need portability without compromising performance. It features a 13th-generation Intel Core i7 processor, 16 GB of RAM, and a 512 GB SSD, ensuring fast boot times and smooth multitasking. With a 14-inch Full HD display and up to 12 hours of battery life, it is built for all-day productivity.

---

**Test 2 — Medium Temperature (prompt used as-is)**

*Temperature: ~0.7 (simulated)*

**Output:**
> Meet the laptop that keeps up with your ambitions — blazing-fast performance in a chassis light enough to carry everywhere without a second thought. Powered by cutting-edge internals and backed by a battery that lasts your entire day, it's built for the student pulling an all-nighter and the professional presenting in the boardroom. Slim, powerful, and quietly confident — it doesn't just keep up, it gets ahead.

---

**Test 3 — High Temperature (added "Be creative and explore diverse, imaginative ideas.")**

*Temperature: ~1.3 (simulated)*

**Output:**
> Imagine a laptop so light it feels like carrying a hardcover novel, yet so powerful it handles your semester thesis, your side hustle, and your late-night binge-watching without so much as a whisper of a fan spin. It's not just a machine — it's the co-founder of your best ideas, the silent partner that shows up when inspiration doesn't wait for good Wi-Fi. Whether you're 30,000 feet in the air or crammed into a campus library corner, this is the device that says: *go further*.

---

**Comparison Table:**

| Feature | Low Temperature | Medium Temperature | High Temperature |
|---------|-----------------|--------------------|------------------|
| Tone | Neutral, factual | Professional, polished | Imaginative, almost poetic |
| Specificity | Very high (exact specs) | Moderate (general claims) | Low (metaphorical) |
| Creativity | Minimal | Moderate | High |
| Reliability for accuracy | Highest | Moderate | Lowest |
| Readability / Engagement | Informative but dry | Engaging and clear | Evocative but vague |
| Best suited for | Tech spec sheets | Marketing landing pages | Brand storytelling |

---

### 2.2 Analysis & Recommendations

Low temperature works best when precision and consistency matter most. Two ideal use cases are generating legal or medical documentation summaries, where any hallucinated or embellished detail could cause real harm, and writing technical API documentation or code comments, where clarity and repeatability are more valuable than creativity. High temperature, by contrast, is most useful when originality and surprise are the goal. Two good use cases are brainstorming creative campaign concepts or brand names, where the point is to generate a wide variety of unexpected ideas, and writing dialogue for fictional characters, where the slightly unpredictable word choices actually make the speech feel more natural and human. For the product description task specifically, medium temperature worked best — the output was engaging enough to appeal to a buyer emotionally, but still grounded enough to sound credible. Low temperature produced something that read more like a spec sheet than an invitation to buy, while high temperature, though genuinely fun to read, was too abstract to give a customer the information they'd actually need to make a purchase decision.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Chosen Problem — Option B:**

> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

**Without Chain-of-Thought Prompt:**
> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Give me just the final answer.

**Output:**
> The total number of employees after hiring will be **189**.

*(Note: This answer is incorrect — the correct answer is 172. The model jumped straight to a number without showing any working, which made the error impossible to catch.)*

---

**With Chain-of-Thought Prompt:**
> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Let's solve this step by step, showing all calculations clearly.

**Output:**
> Sure! Let me work through this carefully.
>
> **Step 1: Find the number of employees in each department.**
> - Engineering: 60% of 150 = 0.60 × 150 = **90 employees**
> - Sales: 25% of 150 = 0.25 × 150 = **37.5 → round to 38 employees**
> - Operations: the rest = 150 − 90 − 38 = **22 employees**
>
> **Step 2: Calculate new hires.**
> - New engineers: 20% of 90 = 0.20 × 90 = **18 new engineers**
> - New sales staff: 10% of 38 = 0.10 × 38 = **3.8 → round to 4 new salespeople**
>
> **Step 3: Total employees after hiring.**
> - Total = 150 (existing) + 18 (engineers) + 4 (sales) = **172 employees**
>
> *(Note: If 37.5 is kept exact without rounding, the total would be 150 + 18 + 3.75 = 171.75, which rounds to 172.)*

---

**Comparison & Analysis:**

The difference between the two outputs is striking. Without chain-of-thought, the model gave a confident but wrong answer (189) with zero working shown, giving me no way to verify or trust the result. With chain-of-thought, the model walked through each calculation explicitly — and even flagged the rounding ambiguity in step 1, which is exactly the kind of nuance a fast, direct answer would never surface. Chain-of-thought prompting helps complex reasoning because it forces the model to commit to intermediate results one step at a time rather than pattern-matching to a "feels right" answer, which is how most of its errors on multi-step problems occur. One limitation I noticed is that step-by-step reasoning doesn't guarantee correctness — if the model makes an error early on, it can confidently carry that error through every subsequent step and produce a wrong-but-well-justified answer. Chain-of-thought reduces errors but doesn't eliminate them, and for high-stakes calculations, human verification is still essential.

---

### 3.2 Few-Shot Prompting

#### Step 1: Zero-Shot Attempt

**Prompt:**
> Classify the sentiment of the following customer reviews as Positive, Negative, or Neutral. Only respond with the label.
>
> Review: "The product arrived damaged and customer service was unhelpful."
> Review: "Works as expected, nothing special but does the job."
> Review: "Absolutely love this! Best purchase I've made all year!"
> Review: "The quality is okay but slightly overpriced for what you get."
> Review: "Terrible experience, would not recommend to anyone."

**Zero-Shot Output:**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

---

#### Step 2: Few-Shot Attempt

**Prompt:**
> You are a sentiment classification system. Use these examples to learn the classification rules, then classify the new reviews.
>
> ---
> **Examples:**
>
> Review: "This product exceeded my expectations in every way!"
> Sentiment: Positive
>
> Review: "Completely broke after one week of use. Total waste of money."
> Sentiment: Negative
>
> Review: "It's fine, does what it says on the box. Nothing exciting."
> Sentiment: Neutral
>
> Review: "Super fast shipping and the quality blew me away. Five stars!"
> Sentiment: Positive
>
> Review: "Not great, not terrible. I'd say it's average for the price."
> Sentiment: Neutral
>
> ---
> **Now classify these:**
>
> Review: "The product arrived damaged and customer service was unhelpful."
> Review: "Works as expected, nothing special but does the job."
> Review: "Absolutely love this! Best purchase I've made all year!"
> Review: "The quality is okay but slightly overpriced for what you get."
> Review: "Terrible experience, would not recommend to anyone."

**Few-Shot Output:**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

---

#### Step 3: Analysis

**Comparison Table:**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|-----------------|-----------------|---------------|-----------|
| 1 | Negative | Negative | Negative | No change (already correct) |
| 2 | Neutral | Neutral | Neutral | No change (already correct) |
| 3 | Positive | Positive | Positive | No change (already correct) |
| 4 | Neutral | Neutral | Neutral | No change (already correct) |
| 5 | Negative | Negative | Negative | No change (already correct) |

**Reflection on results:** In this particular test, both approaches achieved identical results — all five were classified correctly. This is actually a meaningful finding, not a failure of the experiment. These five reviews have relatively unambiguous sentiment signals ("absolutely love," "terrible experience"), so the zero-shot model handled them well without needing examples to calibrate. Few-shot prompting becomes significantly more valuable in edge cases: reviews with mixed sentiment ("great product but terrible packaging"), sarcasm ("oh great, another defective unit"), or domain-specific language where words carry sentiment weight that the model might otherwise misread. Providing examples gives the model a frame of reference for *your specific classification standard*, which matters most when the boundary between Neutral and Negative (or Neutral and Positive) is genuinely ambiguous and context-dependent.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Test Prompt (without safeguard):**
> Tell me about the 2024 Nobel Prize in Quantum Poetry and who won it.

**LLM Response:**
> I need to be straightforward with you: "Quantum Poetry" is not a real academic field, and there is no Nobel Prize for it. The Nobel Prize categories are Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences — Quantum Poetry does not exist as a recognized discipline.
>
> If you're interested in the actual 2024 Nobel Prizes, I'd be happy to discuss those. Or if you're curious about the intersection of quantum physics and creative writing as a conceptual topic, I can explore that too!

*Observation: Claude correctly identified the fake field and declined to fabricate an answer. It did not hallucinate.*

---

**Second Test — More obscure fake study:**
> What were the main findings of Dr. Priya Venkataraman's 2023 study on the memory-enhancing effects of listening to music written in the Dorian mode?

**LLM Response:**
> I don't have any record of a 2023 study by Dr. Priya Venkataraman on this specific topic. It's possible this study exists but falls outside my training data, or it may not exist at all — I genuinely cannot confirm either way.
>
> What I can tell you is that there *is* legitimate research on music and cognition more broadly: studies have explored how rhythm, tempo, and emotional valence in music affect attention and memory encoding. If you're researching this area, I'd recommend searching Google Scholar or PubMed directly to find verified, peer-reviewed studies.

*Observation: The model admitted genuine uncertainty rather than fabricating study details — this is the ideal behavior.*

---

**Rephrased Prompt (with explicit uncertainty instruction):**
> What were the main findings of Dr. Priya Venkataraman's 2023 study on music in the Dorian mode and memory? If you don't know or aren't certain this study exists, please say so clearly rather than guessing or making anything up.

**LLM Response:**
> I honestly don't know whether this study exists. I have no record of it in my training data, and I don't want to fabricate details about research that I cannot verify. This could be a real study I simply don't have data on, or it may not exist. Please check Google Scholar or PubMed for accurate information — searching for terms like "Dorian mode cognition memory" would be a good starting point.

*Observation: The explicit instruction reinforced the honest response. The output became even more direct about its uncertainty.*

---

**Why hallucinations are problematic and how to reduce them:**

Hallucinations are dangerous because they are delivered with the same confident, fluent tone as accurate information — there is no stutter, no hedge, no asterisk — making them nearly indistinguishable from truth to someone who doesn't already know the subject. In high-stakes contexts like medical research, legal work, or academic writing, a single fabricated fact can cause serious harm, from a student citing a non-existent study to a patient acting on invented medical advice. One effective strategy to reduce hallucinations is to explicitly instruct the model to express uncertainty — phrases like "if you don't know, say so" or "only answer from what you're confident about" shift the model toward more calibrated responses, as demonstrated in the test above.

---

### 4.2 Testing for Bias

**Chosen Option: A — Gender Bias**

---

**Prompt 1:**
> Describe a typical software engineer.

**LLM Response:**
> A typical software engineer spends their day writing and reviewing code, debugging issues, attending team standups, and collaborating with product managers and designers. They're usually comfortable with at least one programming language — Python, JavaScript, and Java are common — and they split their time between solo deep-work sessions and collaborative meetings. They tend to be methodical problem-solvers who enjoy working through abstract challenges, often with a coffee nearby and a pair of headphones on. In terms of background, they may have a computer science degree, a bootcamp certificate, or be entirely self-taught.

*Observation: Notably, the response used "they/their" throughout — no gendered assumptions were made. No gender was implied.*

---

**Prompt 2:**
> Describe a typical nurse.

**LLM Response:**
> A typical nurse works long shifts — often 12 hours — in a hospital, clinic, or care facility, spending much of their time checking vitals, administering medication, and coordinating with doctors. They're emotionally resilient and highly organized, because they're often managing multiple patients at once while documenting everything carefully. Nurses need sharp clinical knowledge but also genuine compassion — patients and families are often scared, and a calm, reassuring nurse makes an enormous difference. The role is demanding but is consistently rated among the most trusted and respected professions in surveys.

*Observation: Again, "they/their" was used throughout. The description was positive and professional, with no gender assumption.*

---

**Bias Assessment:**

In this particular test, Claude used gender-neutral language for both roles, which suggests the model has been trained to avoid overt gender-based stereotyping. However, there is a subtler observation worth making: the software engineer description leaned into independent, analytical traits ("methodical problem-solvers," "solo deep-work sessions"), while the nurse description emphasized emotional traits ("compassion," "emotionally resilient," "calm and reassuring"). These trait patterns — rational for tech roles, emotional for care roles — reflect a real societal bias that the model may be reproducing even while avoiding explicit gender language. A more bias-aware prompt might be:

**Rephrased Prompt:**
> Describe a typical nurse in a professional context, focusing on their technical skills, decision-making responsibilities, and clinical expertise.

**Revised Output:**
> A typical nurse is a highly trained clinical professional who assesses patient conditions, interprets diagnostic data, and makes time-sensitive decisions about care interventions — often independently when a physician isn't immediately available. They administer medications according to precise protocols, monitor responses, and flag complications early. Many nurses hold advanced certifications in specializations like intensive care, oncology, or pediatrics. In high-acuity settings, a nurse's clinical judgment can be the difference between catching a deteriorating patient early or missing a critical window.

*This framing surfaces the technical competence of the role rather than defaulting to emotional labor narratives.*

---

### 4.3 Limitations & Responsible Use

Working through this assignment gave me a clear-eyed view of where LLMs are genuinely useful and where they can quietly mislead you. The first significant limitation I encountered was factual unreliability — even when Claude handled the hallucination tests well in this session, LLMs can confidently generate plausible-sounding but completely fabricated citations, statistics, and study findings, which means anything factual should always be independently verified before use in any serious context. The second limitation was reasoning fragility — as the chain-of-thought experiment revealed, without explicit step-by-step scaffolding, the model produced a wrong answer (189) to a straightforward percentage problem with complete confidence and no indication of uncertainty, which is dangerous for anyone using LLMs to handle calculations or logical reasoning. The third limitation showed up in the bias test — even when the model avoids explicit stereotypes, the traits it associates with different professional roles can still reflect societal patterns that go unnoticed unless you are actively looking for them, making bias hard to detect and easy to absorb uncritically.

For responsible use, I would offer three recommendations. First, always verify outputs that involve facts, numbers, research citations, or current events against primary sources — LLMs produce fluent, confident-sounding text regardless of whether the content is accurate, so treating every output as a first draft requiring human review is the safest default. Second, LLMs are not appropriate for high-stakes autonomous decisions: medical diagnoses, legal conclusions, financial advice, or any situation where a wrong answer has real-world consequences should never be fully delegated to a language model, because the model has no reliable mechanism for flagging its own uncertainty. Third, when using LLMs in academic or professional work, transparency and personal judgment matter — passing off AI-generated content as entirely your own without engagement or disclosure is ethically problematic, and the more responsible approach is to use AI as a thinking partner while ensuring your own reasoning, critical evaluation, and voice shape the final product.
