# 📝 Complete Guide to Bug Reporting and Testing in ChatGPT Agent Mode

## Table of Content
- [Introduction](#introduction)
- [1. How to Write Bug Reports for Reproduction by ChatGPT Agent](#1-how-to-write-bug-reports-for-reproduction-by-chatgpt-agent)
- [2. Agent-Compliant Bug Report Examples](#2-agent-compliant-bug-report-examples)
- [3. Script for Bug Reproduction with ChatGPT Agent Mode](#3-script-for-bug-reproduction-with-chatgpt-agent-mode)
- [4. Report Template for Agent Run](#4-report-template-for-agent-run)
- [5. How to Write Effective Agent Mode Requests](#5-how-to-write-effective-agent-mode-requests)
- [6. Agent Mode Limitations and Specific Behavior](#6-agent-mode-limitations-and-specific-behavior)
- [Conclusion](#conclusion)

## Introduction
**ChatGPT Agent Mode** is a powerful tool for automated bug reproduction and verification in real environments. It reduces manual effort, but requires well-prepared bug reports, structured prompts, and awareness of technical limitations.

This guide provides end-to-end best practices for working with Agent Mode, including:

* Writing effective bug reports and rules for making them agent-compliant.
* Examples of bug reports, both archived and up-to-date.
* A step-by-step script for running bug reproduction with the agent.
* A reusable report template for documenting agent runs.
* Guidelines for writing effective prompts (for single and multiple bugs).
* Known limitations of Agent Mode and its specific behavior patterns.

The content is based on multiple phases of research, including the study documented in [#7758](https://github.com/epam/ketcher/issues/7758), where around 20 bugs were analyzed and reproduced. Insights from that research shaped the recommendations, examples, and templates in this guide. Future improvements and next steps can also be found in the discussion of #7758.

---

## 1. How to Write Bug Reports for Reproduction by ChatGPT Agent

A well-written bug report is critical for reproducibility, especially when executed by an automated agent.

💡 **Tip:** Make sure that bug covers only one clearly defined issue.

💡 **Tip:** Iterate with ChatGPT in usual chat mode to refine bug descriptions into agent-friendly wording in case of any doubts.

### 🔹 Essential Sections 

1. **Title**
   * Short and descriptive.
   * Focus on *what is wrong*, not how to reproduce it.
   * Example: *“Line between Paste option and Create RNA antisense strand option is missing in the context menu”*.

2. **Environment (not required as URL defined in prompt)**

   * URL of the test environment.
   * Browser and version.
   * OS.
   * App version (if available).

3. **Preconditions (not required as URL and information about browser new tab defined in prompt)**

   * Always start with a **new browser tab**.
   * Specify which **layout (Sequence or Flex)** is required → attach a screenshot.
   * Specify which **file format (HELM/IDT/Ket)** is selected → attach a screenshot.

4. **Steps to Reproduce**

   * Simple, atomic steps (one action = one step).
   * Simplify wording, explicitly document any implicit/hidden steps (every switch, mode change, format selection...).
   * For each step, include focused screenshots of relevant UI elements with highlighted controls (not entire screens).
   * Use green highlights — they are easier for the agent to detect and less likely to be confused with error states
   * Highlight tool and button locations explicitly (toolbar, popup, hotkey, top/left panel). Where possible, specify relative placement, e.g., “top toolbar, first button from the left,” or “left panel, second button right after X”. 
   * Use Open → Paste from Clipboard → Select format → Add to Canvas instead of Ctrl+V for pasting structures.
   * Simplify chemical structures as much as possible — use the minimal chemical structure that still reproduces the defect.
   * When selecting bonds and atoms, use zooming beforehand to make the selection more accurate. Clearly describe which exact atoms and bonds should be selected.
   * Prefer right-click menus to left panel tools where possible (e.g.: S-Group, Delete).

5. **Actual Result**
   * What happens in reality.
   * If applicable, prefer red highlights, since red naturally indicates errors or incorrect behavior.

6. **Expected Result**

   * What should happen in the correct scenario.
   * If applicable, use green highlights, as green clearly communicates the correct outcome and contrasts with the red “actual” state.
   * Clarify the expected result and ensure that each bug covers only one clearly defined issue.

---

## 2. Agent-Compliant Bug Report Examples 

<details>
<summary><strong>Bug Report Example based on GutHub issue #5225 (outdated — kept for reference) — click to expand</strong></summary>

**Title:** IDT alias missing in tooltip after pasting IDT string via "Paste from Clipboard"

**Environment:**
- URL: https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html
- Browser: Chrome (latest)
- OS: macOS Sonoma
- App version: Ketcher v3.x

**Preconditions:**
- Launch Ketcher in a new tab.

**Steps to Reproduce:**
1. Go to Macromolecules mode.
2. Click on the “A” (layout switch) button in the top panel.  → screenshot required.

<img width="1095" height="315" alt="Image" src="https://github.com/user-attachments/assets/961c2e74-1797-4c88-973a-5bb328054ee1" />

3. Switch to **Flex layout** → screenshot required.

<img width="1091" height="281" alt="Image" src="https://github.com/user-attachments/assets/ecf0f057-36d9-437c-a822-c3e862ea19c1" />

4. Clear the canvas.
5. Click the **"Open Structure"** icon (📂).  → screenshot required.

<img width="1094" height="325" alt="Image" src="https://github.com/user-attachments/assets/87be2871-a7de-4149-a7ee-059e32bebca2" />

6. Choose **"Paste from Clipboard"**.
7. Click on "Ket"  → screenshot required.

<img width="1084" height="777" alt="Image" src="https://github.com/user-attachments/assets/6111b201-7bb9-403b-9d4d-bccc6496cc6b" />

8. Select format = IDT.

<img width="1088" height="765" alt="Image" src="https://github.com/user-attachments/assets/47e91d7e-b678-4963-a740-13b53940cc50" />

9. Paste `/5ThyMe-dC/`.
10. Click **"Add to Canvas"**.
11. Hover over the monomer.

**Actual Result:**
- Tooltip does not display the IDT alias.

![Image](https://github.com/user-attachments/assets/f69d099b-d58c-4363-9dfd-4a65f5ca2ef3)

**Expected Result:**
- Tooltip should display alias `/5ThyMe-dC/`.

![Image](https://github.com/user-attachments/assets/df891244-c25e-4616-8aad-da6a655841d2)

</details>

<details>
<summary><strong>Bug Report for Molecules mode, example based on #7746 — click to expand</strong></summary>

**Title:** System replace few spaces in monomer name to one space on monomer preview

**Steps to Reproduce**
1. Switch to Molecules mode using the switcher in the top right corner of the top panel:
<img width="453" height="115" alt="Image" src="https://github.com/user-attachments/assets/8d0cfed9-945a-42d3-86e6-95cce91c5fa2" />

2. Click on "100%" zoom control in the top right corner.
<img width="272" height="68" alt="Image" src="https://github.com/user-attachments/assets/9a3df203-1bc5-424c-88b4-9d45f9e2f74d" />

3. Change the zoom value in the input field to "350%" to better interact with the structure.
<img width="186" height="176" alt="Image" src="https://github.com/user-attachments/assets/3fbcf585-d0cc-4a7b-9223-2cf36eb99605" />

4. Click the folder icon "Open..." in the top left corner of the top panel:
<img width="268" height="71" alt="Image" src="https://github.com/user-attachments/assets/7b68d6b5-fa31-4ed3-95aa-d6edca0ef07a" />

5. Click on Paste from Clipboard:
<img width="438" height="212" alt="Image" src="https://github.com/user-attachments/assets/f30637e9-2ef3-4570-b640-b0f1ab938a55" />

6. Copy this SMILES string: 
`BrBr`

7. Paste it into Open Structure pop-up
8. Click on "Add to Canvas" button:
<img width="563" height="418" alt="Image" src="https://github.com/user-attachments/assets/2dc99b47-4602-4d2c-9b3b-8e9018a0da42" />

9. Click on the Canvas to place the chemical structure:
<img width="260" height="110" alt="Image" src="https://github.com/user-attachments/assets/6ea53e8a-acfa-44f3-b5b5-d53eb4f6f547" />

10. Click the Rectangle Selection tool (second icon in the left panel): 
<img width="62" height="181" alt="Image" src="https://github.com/user-attachments/assets/e23ba506-d313-4732-8766-a8334117d254" />

11. With the Rectangle Selection tool, place the cursor above and to the left of the Br atom. Hold the left mouse button and drag to select the Br atom and the bond. Leave the second Br atom unselected:
<img width="285" height="144" alt="Image" src="https://github.com/user-attachments/assets/86c42cb0-e449-450c-bf90-3c5f759f1333" />

12. Click the "Create a monomer" button in the middle of the left panel.  
Note: This button becomes available only after a bond and an atom are selected. This button is located right after the "R-Group Label" tool.
<img width="49" height="137" alt="Image" src="https://github.com/user-attachments/assets/33202f40-d5fb-49a9-a6f9-9a6a7e4fded3" />

13. In the Attributes pop-up, select "CHEM" in the Type dropdown.
14. In the Symbol field, enter: LongName.
15. In the Name field, copy and paste the following text exactly as shown:
`1 2  3   4    5     6       End`
16. Click the "Submit" button:
<img width="335" height="896" alt="Image" src="https://github.com/user-attachments/assets/41e79446-09ea-414c-a889-d37288febced" />

17. Switch to Macromolecules mode using the switcher in the top right corner of the top panel: 
<img width="446" height="104" alt="Image" src="https://github.com/user-attachments/assets/9e8253a0-c525-4bc0-b332-ccd4664458b8" />

18. Hover the mouse over the monomer on the canvas.

**Actual behavior**
- Preview tooltip title is without spacing: `1 2 3 4 5 6 End`
<img width="408" height="416" alt="Image" src="https://github.com/user-attachments/assets/6d2ed2ef-521a-4197-a5ca-563a84dcad8e" />

**Expected behavior**
- Preview tooltip title is with spacing: `1 2  3   4    5     6       End`

</details>

<details>
<summary><strong>Bug Report for Macromolecules mode, example based on #7395 — click to expand</strong></summary>

**Title:** Line between Paste option and Create RNA antisense strand option is missing in the context menu 

1. Switch to Macromolecules mode using the switcher in the top right corner of the top panel: 
<img width="349" height="106" alt="Image" src="https://github.com/user-attachments/assets/2b22b457-4315-4e19-9ee2-f5a5f7d00c1a" />

2. Click on the “A” button in the top panel:
<img width="901" height="47" alt="Image" src="https://github.com/user-attachments/assets/0c14bf77-d6e1-44b8-8606-6c2b7e8cba1c" />

3. Select the third option "Switch to flex layout mode":
<img width="395" height="154" alt="Image" src="https://github.com/user-attachments/assets/dd1ed9e7-01f1-4f88-ae63-8d275d9cf270" />

4. Click on Folder icon "Open...":
<img width="280" height="55" alt="Image" src="https://github.com/user-attachments/assets/b1d356cc-5a2a-4738-8614-e80b92a90d00" />

5. Click on the first option "PASTE FROM CLIPBOARD":
<img width="450" height="221" alt="Image" src="https://github.com/user-attachments/assets/cccf5567-e81d-4174-85e9-61e130827291" />

6. Click on "Ket" at the left bottom area of "Open Structure" modal window:
<img width="633" height="420" alt="Image" src="https://github.com/user-attachments/assets/9ee5bba7-a190-41cc-b0f3-4aeea91f651c" />

7. Select "HELM" option in dropdown:
<img width="629" height="582" alt="Image" src="https://github.com/user-attachments/assets/7b27f236-ef46-448e-9367-ff3309c7aaa1" />

8. Copy this exact HELM string: 
`RNA1{r(A)p}$$$$V2.0`

9. Paste the copied text into the "Open Structure" modal window
10. Click the "Add to Canvas" button:
<img width="629" height="422" alt="Image" src="https://github.com/user-attachments/assets/5943bc9a-db1c-4706-a26b-22551c8361da" />

11. Click the Rectangle Selection tool (second icon in the left panel): 
<img width="62" height="181" alt="Image" src="https://github.com/user-attachments/assets/e23ba506-d313-4732-8766-a8334117d254" />

12. Left-click and drag to select the entire chemical structure placed on the Canvas in Step 10:
<img width="230" height="236" alt="Image" src="https://github.com/user-attachments/assets/8099663b-a2d5-4383-97ad-462f3767a579" />

13. Right-click on any monomer on the Canvas to open context menu

**Actual behavior**
- Line between `Paste` option and `Create RNA antisense strand` option is missing
<img width="240" height="276" alt="Image" src="https://github.com/user-attachments/assets/5fe5ba0e-e4a4-41ba-8d8d-a8b30605d829" />

**Expected behavior**
- Line between `Paste` option and `Create RNA antisense strand` option is in place
<img width="238" height="267" alt="Image" src="https://github.com/user-attachments/assets/e05b22f1-dc3e-4423-96da-b7cd27f416c9" />

</details>

---

## 3. Script for Bug Reproduction with ChatGPT Agent Mode

1. Reproduce the bug manually

2. Make the bug report **agent-compliant** according to this guide (see sections 1 and 2).  
3. Start new GPT chat and select **Agent mode**:
<img width="904" height="498" alt="image" src="https://github.com/user-attachments/assets/f2c41f33-5e68-46e1-9dc5-78742d1aa211" />

⚠️ **Note:** To avoid previous results affecting new agent runs, use the following memory settings:
<img width="605" height="531" alt="image" src="https://github.com/user-attachments/assets/ff6baa90-9458-467c-8d1a-fddc493c941c" />

💡 **Tip:** Here you can see the number of available requests. The limit is **40 requests per month**, and it refreshes monthly.  
Because requests are limited, make sure to use them effectively — one prompt in chat equals **1 agent request**.   

⚠️ **Note:** You can also take over control manually during the session. Pay attention, that connecting directly to the agent’s desktop also consumes requests and reduces the number of runs available for testing:

<img width="860" height="354" alt="image" src="https://github.com/user-attachments/assets/4c1a29dd-83c6-448a-84b7-91051e75c829" />

4. Add a prompt (e.g.: to reproduce 1 bug, for more examples check !!!section!!! below):
`Check the bug: https://github.com/epam/ketcher/issues/7746
Use the environment: https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html 
Browser: Google Chrome.  
Before the test, open a new browser tab with Ketcher.`

5. Run the agent and wait until it completes.  
Do **not** stop the agent or send other requests in the same chat during execution.  
Click on **“Share”** and copy the link to get a shared execution URL.  
Full execution details will also be available in the shared session:
<img width="866" height="352" alt="image" src="https://github.com/user-attachments/assets/290f2815-2ada-4c88-9ca9-5bc1baeddfd7" />

6. Review the shared agent execution and verify whether the defect is reproducible.  
Make sure it is not a **false positive** (the agent reported reproducible, but review did not confirm) or **false negative** (the agent reported not reproducible, but that’s incorrect).
During the review of the agent’s session, it is useful to check the playback mode (video-style rewind) to follow the flow of actions:
<img width="703" height="534" alt="image" src="https://github.com/user-attachments/assets/9705a566-4207-4f72-8efb-09b4b11b79cc" />

⚠️ **Note:** Sometimes the display may freeze: the agent’s “thoughts” are shown, but screenshots are missing or outdated — just refresh the page.
It is also helpful to use the “activity mode”, where the entire session is split into a sequence of screenshots for easier step-by-step analysis:
<img width="733" height="173" alt="image" src="https://github.com/user-attachments/assets/6b9d8b5f-5156-4897-a6e9-a6b070b5fa8c" />

<img width="691" height="322" alt="image" src="https://github.com/user-attachments/assets/8b638153-9965-49f2-a6a9-671faa21b339" />

7. Add a GitHub label based on the reproduction result:  
 • **GPT Ready** — if the issue is successfully reproduced by the agent.  
 • **GPT not Ready** — if the reproduction is unsuccessful or results in a false positive/negative.  
In both cases, include the link to the agent’s execution.  

8. Fill in agent-run report (check the template in the !!!section!!! below):
- Use the following heading format (Heading 2 in Word) so you can quickly navigate through reports: Bug [number]: Agent-Run [number] – [Status] – [Duration] – [Initials] – [Date]:
<img width="507" height="250" alt="image" src="https://github.com/user-attachments/assets/c28aeb60-3d67-45b7-a96a-982b21d8e14d" />

- When filling in the report, include the **Reproduction Result** (GPT Ready or GPT not Ready).
- Also, include the **Agent’s Result** (What agent decided).  
- Then provide Reproduction Details — whether the bug was reproduced or not by agent, note if the result was a false positive, or if the execution was stopped manually, or execution error occurs, analyze the total execution time (and changes if it’s not the first run). Finally, describe any difficulties the agent encountered, and mention any other relevant observations.
- If you have nothing to add in some fields, write n/a — don’t duplicate existing information.
- Save it locally in **.docx format**
- After completing a batch of defects, share the consolidated .docx report in the team chat.
⚠️ **Note:** Do not delete the chat. Once a chat is deleted, the share link becomes unavailable. 

---

## 4. Report Template for Agent Run
### Blank Template (copy & fill in)

```
Heading: Bug [number]: Agent-Run-[number] – [Status] – [Duration] – [Initials] – [Date]

Date: [dd.mm.yy]

Bug link: [URL to GitHub issue]

Bug steps number: [total number of steps in bug report]

Prompt Version: [version number or paste your prompt]

Changes made to the bug steps before reproducing: [describe modifications, if any]

Link to the agent’s execution: [URL to shared agent run]

Agent’s problems: [list steps & exact issues (e.g., Rectangle Selection, Bond Tool...)]

Execution time: [total time]

Reproduction Result: [GPT Ready / GPT not Ready]

Agent's Result: [what agent concluded]

Details of reproduction: [short description whether bug was reproduced]

What can be improved in the bug: [hypotheses for next run]

What can be improved in the prompt: [notes for next iteration]

What can be improved in the report: [meta-notes on reporting]
```

### Example filled in

Heading: Bug 7746: Agent-Run-1 – GPT Ready – 25m – IM – 02.09.25

Date: 02.09.25

Bug link: https://github.com/epam/ketcher/issues/7126

Bug steps number: 13

Prompt Version: 1 (common version)

Changes made to the bug steps before reproducing: adjusted step 5 (selection method), simplified structure

Link to the agent’s execution: https://chatgpt.com/share/68bf03f0-15e0-8008-af78-b00456e3bf07

Agent’s problems: step 7 (Rectangle Selection), step 9 (Bond Tool)

Execution time: 25m

Details of reproduction: bug fully reproduced, agent behavior consistent with manual repro

What can be improved in the bug: clarify step 9 description

What can be improved in the prompt: n/a

What can be improved in the report: n/a

💡 **Tip:** You can find more examples in previous research doc (see comments of [#7758](https://github.com/epam/ketcher/issues/7758))

---
## 5. How to Write Effective Agent Mode Requests
### Key Rules to Reproduce 1 Bug
- Initially, use a simple prompt version below for the initial two successful runs.
- Don't forget to include correct links to bug and environment in a=the prompt for agent;
- After stable reproducibility is confirmed, it makes sense to switch to complicated prompt version below, which include all critical elements: strict step order, explicit link usage, comparison with expected behavior, clear result categories (Reproducible / Not reproducible / Not reproduced, but not sure), and a mandatory final screenshot.

⚠️ **Note:** As for current analysis prompt improvements mainly help with structure, clarity of result, and avoiding false positives/negatives, but they cannot fully fix weaknesses in selection/unclear bug steps or reduce the time of execution.

### Examples of Request to Reproduce Only One Bug
- Simple Prompt Version:
```
Check the bug: https://github.com/epam/ketcher/issues/7746

Use the environment: https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html 

Browser: Google Chrome.  

Before the test, open a new browser tab with Ketcher.
```
- Complicated Prompt version:
```
1. Open a new tab in Chrome and go to: https://github.com/epam/ketcher/issues/7395
2. Read the bug report and note the Steps to Reproduce and the Expected behavior.
3. Open another new tab in Chrome and go to: https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html
4. Follow the bug’s Steps to Reproduce exactly in this environment.
5. Describe what you observed in the environment.
6. Compare your observation with the Expected behavior from the bug report, and clearly state the result as one of:
   - Reproducible — if the bug is visible,
   - Not reproducible — if the bug does not appear and you are completely sure,
   - Not reproduced, but not sure — if the result is uncertain.
7. Always take one final screenshot of the browser showing the outcome before giving your answer. 
```

### Key Rules to Reproduce Several Bugs

1. **List bugs with direct GitHub links**
   → Ensures the agent retrieves reproduction steps and details directly.

2. **Always specify the environment**
   → Exact URL of the testing stand.

3. **Fix the browser explicitly**
   → Example: *“on Google Chrome browser”*.

4. **Force clean runs with new tabs**
   → Add *“Before each test, open a new browser tab with Ketcher”*.

5. **Limit bug count per request**
   → Maximum 2–3 bugs for stability.

⚠️ **Note:** After **more than three bugs in a single run**, the agent may:
  * Lose track of steps.
  * Stop mid-execution with an error.
  * Get stuck in *thinking* state without finishing.

### Examples of Requests to Reproduce Several Bugs

```
Check that the bugs: 
https://github.com/epam/ketcher/issues/7697 
https://github.com/epam/ketcher/issues/7574 
https://github.com/epam/ketcher/issues/5225 
on the environment https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html 
on Google Chrome browser. 
Before each test, open a new browser tab with Ketcher.
```
```
Check that the bugs:
https://github.com/epam/ketcher/issues/5367
https://github.com/epam/ketcher/issues/5519
https://github.com/epam/ketcher/issues/4739
on the environment https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html on Google Chrome browser. 
Before each test, open a new browser tab with Ketcher.
```

---

## 6. Agent Mode Limitations and Specific Behavior

Please pay attention on this dueting testing agent mode for bug reproduction: 

* ❌ **DevTools are unavailable** → console errors and network requests cannot be inspected.

* ❌ **Zip files are not supported** → uploading and extracting is not possible. Use text formats (HELM, IDT strings) instead.

* ❌ **Context loss across multiple bugs** → when testing several defects in sequence, the agent may lose context and fail.

* ❌ **Agent screenshot verification limitations** → issues that depend on cursor position or subtle rendering details on the Canvas cannot be reliably verified through screenshots. For example, ghost images under the cursor are not visible [#7421](https://github.com/epam/ketcher/issues/7421), and slight changes in bond thickness cannot be captured [#7726](https://github.com/epam/ketcher/issues/7726)). Such cases should not be tested with the agent.

* ✅ **Reliable interactions** → the agent consistently handles clicks that open dropdowns, pop-ups, or context menus. When the bug report includes clear screenshots of where to click, the agent executes these interactions correctly.  

* ⚠️ **Tool-related struggles** → the agent has difficulties with tools such as *Erase*, *Selection*, and *Create Monomer*, which require selecting the tool first and then applying it to the structure. Frequent issues include mis-selecting atoms or bonds, choosing the wrong tool (e.g., *Hand* or *Erase* instead of *Selection*), drawing rectangles incorrectly, or dragging atoms instead of selecting them. 

* ⚠️ **Execution freezes** → sometimes the agent “thinks” but screenshots are missing or outdated; refreshing the page (F5) is required.  

* ⚠️ **Unpredictable execution times** → even stable bugs may vary significantly in run time (for example one run - 5m, next run - 15m for the same bug).  

* ⚠️ **Direct desktop takeover consumes requests** → connecting directly to the agent’s desktop also reduces the number of available runs for testing.  

---

## Conclusion

ChatGPT Agent Mode has proven to be a useful assistant for QA testing when applied correctly. Reliable results depend on:

* Well-structured bug reports with clear steps, screenshots, and environment details.
* Following a disciplined script for reproductions and documenting outcomes.
* Using consistent templates for agent-run reports.
* Writing precise, reproducible prompts that limit ambiguity.
* Respecting environment limitations (no DevTools, no zip files, issues with complex selection tools).
* Avoiding overloading a single run — keep to 2–3 bugs per request.

The practices in this guide are grounded in real research ([#7758](https://github.com/epam/ketcher/issues/7758)) and reflect lessons learned from multiple reproduction sessions. They are not static: new limitations, prompt improvements, and testing strategies will emerge with further experiments. Testers are encouraged to contribute findings back to the shared research thread so the methodology continues to evolve.

By following these practices, QA teams can ensure more accurate, repeatable results and reduce the cost of manual verification with the help of AI.


