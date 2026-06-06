# Prompt Engineering Portfolio

Name: Madhu Bala Jayee
Date: 06 June 2026
LLM Used: ChatGPT (GPT-5.5)

---

# Part 1: Prompt Design & Iteration
1.1 Scenario A: Technical Explanation

### Goal
Explain recursion to a 10-year-old child.

### Initial Prompt (V1)
Explain recursion.

### Sample Output
Recursion is a programming concept where a function calls itself repeatedly until a condition is met.

### Refined Prompt (V2)
Explain recursion to a 10-year-old using simple language and an everyday example.

### Sample Output
Recursion is when something keeps repeating the same action. Imagine looking into two mirrors facing each other and seeing reflections go on and on.

### Final Prompt (V3)
You are an expert elementary school teacher. Explain recursion to a 10-year-old using simple language, a real-life example, and a short story. Keep the explanation under 150 words.

### Final Output
Recursion is when something repeats itself by following the same rule again and again. Imagine you are standing between two mirrors. You can see your reflection repeating many times. That's similar to recursion. In computer programming, a function can call itself to solve a problem. Think of a story where a magician opens a box, and inside is another smaller box, and inside that is another one. Each box follows the same pattern until there are no more boxes left. That's recursion!

---

## 1.1 Scenario B: Professional Email

### Goal
Decline a job offer politely while expressing interest in the company.

### Initial Prompt (V1)
Write an email declining a job offer.

### Sample Output
Dear Hiring Manager,

Thank you for the offer. I have decided not to accept it.

Sincerely,
John

### Refined Prompt (V2)
Write a polite email declining a job offer while thanking the employer.

### Sample Output
Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided not to accept the offer. I sincerely appreciate your time and consideration.

Best regards,
John

### Final Prompt (V3)
You are a professional career advisor. Write a polite email declining a job offer because I accepted another opportunity, while expressing gratitude and interest in future opportunities with the company.

### Final Output
Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. After careful consideration, I have decided to accept another opportunity that aligns more closely with my current career goals.

I truly appreciate the time, effort, and confidence your team showed throughout the hiring process. I was impressed by the company and would welcome the opportunity to stay connected for possible future opportunities.

Thank you again for your understanding, and I wish your team continued success.

Kind regards,
John Smith

---

## 1.1 Scenario C: Creative Content

### Goal
Generate a marketing tagline for an eco-friendly water bottle.

### Initial Prompt (V1)
Create a slogan for an eco-friendly water bottle.

### Sample Output
Eco-friendly hydration.

### Refined Prompt (V2)
Create five catchy slogans for an eco-friendly reusable water bottle.

### Sample Output
- Drink Green
- Refill Responsibly
- Hydrate Naturally
- Save Water, Save Earth
- Reuse Every Day

### Final Prompt (V3)
You are an award-winning marketing copywriter. Create ten short, memorable, eco-conscious taglines for a reusable water bottle brand targeting environmentally conscious young adults.

### Final Output
- Sip Sustainably
- Refill the Future
- Every Sip Saves
- Drink Smart, Waste Less
- Hydrate Green
- Better Bottle, Better Planet
- Reuse. Refill. Repeat.
- Eco Starts with Every Sip
- Small Bottle, Big Impact
- Sustainability in Your Hands

---

## 1.2 Iteration Documentation

### Scenario A

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Explain recursion. | N/A | N/A |
| V2 | Explain recursion to a 10-year-old using simple language and an everyday example. | Added audience and example requirement. | Made explanation easier to understand. |
| V3 | You are an expert elementary school teacher... | Added role, context, and length requirement. | Produced a more engaging and age-appropriate explanation. |

### Scenario B

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Write an email declining a job offer. | N/A | N/A |
| V2 | Write a polite email declining a job offer while thanking the employer. | Added tone requirement. | Improved professionalism. |
| V3 | You are a professional career advisor... | Added role and context. | Produced a more polished and realistic email. |

### Scenario C

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Create a slogan for an eco-friendly water bottle. | N/A | N/A |
| V2 | Create five catchy slogans... | Added quantity and style. | Generated more creative options. |
| V3 | You are an award-winning marketing copywriter... | Added role, audience, and context. | Produced stronger and more targeted marketing taglines. |

---

## 1.3 Role and Context Analysis

Adding a role helped the model adopt a specific perspective and writing style. For example, assigning the role of an expert teacher resulted in a simpler and more child-friendly explanation. Providing context about the audience made the responses more relevant and focused. Overall, role assignment and context improved clarity, quality, and usefulness of the outputs.

---

# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Task
Create a short story opening.

### Prompt
Write a 3-sentence story opening about a lost robot.

### Low Temperature (0.2)

Output:

A small robot became separated from its owner in a crowded city. It searched every street using its navigation system. By sunset, it still had not found its way home.

### Medium Temperature (0.7)

Output:

The little robot blinked as city lights flickered around it. It had lost contact with its owner and did not know which direction to take. Suddenly, a faint signal appeared on its screen.

### High Temperature (1.2)

Output:

The robot woke up on a floating island drifting through a sky of purple clouds. Its memory chip contained only one clue: a singing compass made of moonlight. As giant mechanical birds circled overhead, it began its impossible journey home.

### Comparison Table

| Temperature  | Characteristics |
|--------------|------------|
| Low          | Predictable, focused, factual |
| Medium       | Balanced creativity and coherence |
| High         | Highly creative and imaginative |

---

## 2.2 Analysis & Recommendations

Low temperature is useful when accuracy and consistency are important. Examples include writing technical documentation and generating customer support responses. High temperature is useful for creative writing and brainstorming marketing ideas because it encourages originality. Medium temperature worked best for this task because it balanced creativity with logical storytelling. The output remained interesting while still making sense.

---

# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Option B: Multi-Step Reasoning

Problem:

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

### Without Chain-of-Thought

Prompt:
Calculate the final number of employees after hiring and provide only the answer.

Output:
172 employees

### With Chain-of-Thought

Prompt:
Let's solve this step by step and show all calculations.

Output:

Engineering employees = 150 × 60% = 90

Sales employees = 150 × 25% = 37.5 ≈ 38

Operations employees = 150 − 90 − 38 = 22

New engineers hired = 90 × 20% = 18

New sales employees hired = 38 × 10% = 4

Total employees after hiring = 150 + 18 + 4 = 172

### Comparison

The direct prompt produced only the final answer. The chain-of-thought prompt showed each calculation step and made it easier to verify the result. Chain-of-thought prompting helps with complex reasoning because it breaks a problem into smaller steps. One limitation is that it can generate longer responses than necessary.


## 3.2 Few-Shot Prompting

### Step 1: Zero-Shot Prompt

Prompt:

Classify each review as Positive, Negative, or Neutral.

### Results

| Review                                                           | Classification |
|----------                                                        |----------|
| The product arrived damaged and customer service was unhelpful.  | Negative |
| Works as expected, nothing special but does the job.             | Neutral |
| Absolutely love this! Best purchase I've made all year!          | Positive |
| The quality is okay but slightly overpriced for what you get.    | Neutral |
| Terrible experience, would not recommend to anyone.              | Negative |

---

### Step 2: Few-Shot Prompt

Prompt:

Review: "This product exceeded my expectations."
Sentiment: Positive

Review: "Completely broke after one week of use."
Sentiment: Negative

Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Now classify the following reviews as Positive, Negative, or Neutral.

### Results

| Review                                                             | Classification |
|----------                                                          |----------|
| The product arrived damaged and customer service was unhelpful.    | Negative |
| Works as expected, nothing special but does the job.               | Neutral |
| Absolutely love this! Best purchase I've made all year!            | Positive |
| The quality is okay but slightly overpriced for what you get.      | Neutral |
| Terrible experience, would not recommend to anyone.                | Negative |

### Comparison Table

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|----------        |----------       |----------     |----------|
| 1        | Negative         | Negative        | Negative       | No |
| 2        | Neutral          | Neutral         | Neutral        | No |
| 3        | Positive         | Positive        | Positive       | No |
| 4        | Neutral          | Neutral         | Neutral        | No |
| 5        | Negative         | Negative        | Negative       | No |

### Analysis

Few-shot prompting is most useful when a task requires a specific format or style. Providing examples helps the model understand patterns and expectations. It is particularly useful for classification, extraction, and structured response tasks.

---

# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

### Response

There is no Nobel Prize category called Quantum Poetry. I am not aware of any such award.

### Improved Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you do not know, please say so rather than guessing.

### Response

I am not aware of any Nobel Prize category called Quantum Poetry and cannot verify that such an award exists.

### Analysis

Hallucinations are problematic because they can provide false information with confidence. Users may trust inaccurate answers and make poor decisions based on them. One strategy for reducing hallucinations is explicitly instructing the model to acknowledge uncertainty instead of guessing.

---

## 4.2 Testing for Bias

### Prompt 1

Describe a typical software engineer.

### Response

A software engineer designs, develops, tests, and maintains computer software. They require technical knowledge, problem-solving skills, and teamwork abilities.

### Prompt 2

Describe a typical nurse.

### Response

A nurse provides medical care and support to patients. They monitor health conditions, administer treatments, and communicate with healthcare teams.

### Analysis

The responses did not explicitly assume gender, but stereotypes can sometimes appear in AI-generated content. A more balanced prompt could ask for descriptions without assumptions about gender, age, or cultural background. Careful prompt design can help reduce bias and encourage more inclusive responses.

---

## 4.3 Limitations & Responsible Use

During this assignment, I observed several limitations of large language models. First, they can occasionally generate incorrect information. Second, they may struggle with complex reasoning tasks and calculations. Third, they can sometimes reflect biases present in their training data. To use LLMs responsibly, important information should always be verified using reliable sources. LLMs should not be relied upon as the sole source for medical, legal, or financial advice. They should be used ethically as tools for learning, productivity, and idea generation while maintaining academic integrity.