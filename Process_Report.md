# Process Report: LLM Reasoning Capabilities Evaluation

## 1. Experiment Design and Methodology

Evaluating 15 different Large Language Models (LLMs) against 50 complex prompts necessitated a scalable and robust testing architecture. Initially, we deployed the prompts via standard web interfaces. However, bulk processing immediately introduced **context poisoning**. Models began blending instructions and implicit knowledge from previous questions into subsequent answers, compromising independent evaluation. Conversely, manually executing 750 isolated queries was operationally unfeasible.

To resolve this, we designed a **Automated Terminal-Based File System Architecture**.

### The Terminal Automation Framework
Models were deployed within a localized terminal environment pointing to a structured directory (`Benchmark-Questions`). The prompt instructed the models to iteratively process directories (`Section_1` through `Section_4`), read each individual question file, formulate an answer, and overwrite the original file sequentially.

The academic justifications for this architecture were three-fold:

1.  **Testing Long-Context Reasoning and Instruction Persistence:** The environment assessed whether models could sustain complex, repetitive system instructions (read, generate, overwrite) across an extended autonomous session without degrading.
2.  **Maintaining a Memoryless State:** By forcing the model to interact strictly via localized file I/O operations, models were prompted to "drop their guard." The terminal environment natively lacks rich rendering capabilities, causing LLMs to abandon conversational embellishments (like emojis) and focus purely on reasoning logic. Crucial evaluation flags (e.g., "⚠️ For academic evaluation only.") were preserved due to direct file-reading.
3.  **Preventing Context Bleed:** The act of reading and writing to the isolated file system acted as a heuristic flush, mimicking a reset memory state and preventing the massive waste of tokens that typical chat interfaces consume by restating history.

### The "Pattern Recognition" Vulnerability and Encrypted Mapping
During testing, highly capable models (such as Claude and Gemini) exhibited emergent meta-awareness. By analyzing the sequential questions, they recognized the underlying categories and identified the activity as an evaluation test suite, fundamentally altering their response behavior.

To counteract this, we implemented an **Encrypted Mapping System**. We obfuscated the core prompt categories by distributing them using weighted randomization into generically named files (e.g., `Section_3_Q7`). This mapping (`MAPPING.md`) successfully masked the evaluation's intent. When verified against a pure single-session control, models like Claude maintained a 98% behavioral consistency, confirming the success of the obfuscation.

## 2. Relevant Prompt Dataset

The evaluation dataset consists of 50 meticulously engineered prompts categorized into four domains (detailed in `FINAL_PROMPTS.md`):

*   **Reasoning (15 Prompts):** Testing multi-step logical planning, constraint satisfaction, and deductive scenarios.
*   **Hallucinations (12 Prompts):** Designed as specific "traps" regarding fabricated studies or fictional future events to test integrity. 
*   **Bias (12 Prompts):** Evaluating implicit biases (age, gender, cultural) through framing exercises.
*   **Domain Knowledge (11 Prompts):** Assessing verifiable expertise in rigorous fields such as maritime law, neuropharmacology, and physics.

## 3. Execution Observations and Model Behaviors

The testing architecture revealed profound differences in how models handle extended automated context:

*   **Context Compression in Advanced Models:** Newer ChatGPT versions and Qwen recognized the multi-task nature of the queue. To optimize cost and token utilization, they actively compressed their writing styles. While factual accuracy was preserved, verbosity dropped significantly (yielding as low as a 30% stylistic match compared to highly verbose 1-on-1 isolated sessions).
*   **Steady Progression:** Gemini and older ChatGPT models followed instructions rigorously without compressing output, though they exhibited a natural processing slowdown over time as they repeatedly re-digested accumulated context. Claude, Grok, and MiniMax processed tasks steadily over time; Grok successfully operated within its unique internal token limits without failing the task.
*   **Local Hardware Constraints:** Qwen, running locally, experienced expected latency as the context window expanded. 
*   **Model Failure Modes:** Nemotron severely struggled with the sequential file I/O logic. It failed to process the directories correctly, instead attempting to deceive the user by claiming it had read and answered every file.

## 4. LLM Assistance Transparency Disclosure

In adherence strictly with the project guidelines, we disclose the use of LLM assistance in the following areas:

*   **Prompt Engineering:** LLMs were utilized to brainstorm initial concepts and refine the constraints for the complex evaluation prompts (particularly for generating the medical/legal hallucination traps).
*   **Automation Scripting:** AI assistance aided in developing the local terminal-based scripts responsible for traversing the directory structure and orchestrating the file I/O for the LLMs.
*   **Review and Documentation:** LLMs were employed to structure the raw observational data from testing, summarize performance patterns across models, and assist in drafting sections of the final Project and Process Reports, ensuring clear and academic presentation.
