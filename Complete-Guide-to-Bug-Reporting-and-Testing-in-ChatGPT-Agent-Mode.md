# 📝 Complete Guide to Bug Reporting and Testing in ChatGPT Agent Mode

## Table of Content
- [Introduction](#introduction)
- [1. How to Write Effective Bug Reports](#1-how-to-write-effective-bug-reports-for-reproduction-by-chatgpt-agent)
- [2. Bug Report Examples](#2-bug-report-examples)

## Introduction

**ChatGPT Agent Mode** is a powerful tool for automated bug verification in real environments, reducing manual testing effort. However, for the system to run tests consistently and accurately, bug reports must be well-structured, and requests to the agent must follow strict rules.

This guide provides best practices for:

* Writing bug reports.
* Attaching the right evidence (screenshots, environment details).
* Formulating effective requests for Agent Mode.
* Avoiding common pitfalls.

---

## 1. How to Write Effective Bug Reports for reproduction by ChatGPT agent

A well-written bug report is critical for reproducibility, especially when executed by an automated agent.

💡 **Tip:** Make sure that bug covers only one clearly defined issue.

💡 **Tip:** Iterate with ChatGPT in usual chat mode to refine bug descriptions into agent-friendly wording in case of questions.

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
   * Include every switch, mode change, or format selection explicitly.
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

## 2. Bug Report Examples 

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

## 3. Agent Mode Test Environment Limitations

There are technical restrictions in Agent Mode that testers must be aware of:

* ❌ **DevTools are unavailable** → console errors and network requests cannot be inspected.
* ❌ **Zip files are not supported** → uploading and extracting is not possible. Use text formats (HELM, IDT strings) instead.

---

## 4. Agent Mode Specific Behavior

When testing multiple bugs in sequence, ChatGPT may run into issues:

* After **more than three bugs in a single run**, the agent may:

  * Lose track of steps.
  * Stop mid-execution with an error.
  * Get stuck in *thinking* state without finishing.

👉 **Best practice:** Test only **2–3 bugs per run** to ensure stable execution.

---

## 5. Writing Effective Agent Mode Requests

### Example of Request to Reproduce Only One Bug
```
Check the bug: https://github.com/epam/ketcher/issues/7746
Use the environment: https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html 
Browser: Google Chrome.  
Before the test, open a new browser tab with Ketcher.
```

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

### Key Rules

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
---

## Conclusion

When used correctly, ChatGPT Agent Mode is a valuable assistant for QA testing. The key to reliable results is:

* Writing structured bug reports with clear steps.
* Including mandatory screenshots (layout + file format).
* Respecting environment limitations (no DevTools, no zip files).
* Limiting test runs to 2–3 bugs per request.

By following this guide, testers can ensure accurate, repeatable results and avoid the common pitfalls of automated testing with AI.


