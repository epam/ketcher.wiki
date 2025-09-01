# 📝 Complete Guide to Bug Reporting and Testing in ChatGPT Agent Mode

## Introduction

**ChatGPT Agent Mode** is a powerful tool for automated bug verification in real environments, reducing manual testing effort. However, for the system to run tests consistently and accurately, bug reports must be well-structured, and requests to the agent must follow strict rules.

This guide provides best practices for:

* Writing bug reports.
* Attaching the right evidence (screenshots, environment details).
* Formulating effective requests for Agent Mode.
* Avoiding common pitfalls.

<img width="1400" height="785" alt="483631717-1eedad3b-4dfe-4954-bb26-81d3e8f8a497" src="https://github.com/user-attachments/assets/66ce72ad-368e-4216-ac9a-8afb200f8117" />

---

## 1. How to Write Effective Bug Reports

A well-written bug report is critical for reproducibility, especially when executed by an automated agent.

### 🔹 Essential Sections

1. **Title**

   * Short and descriptive.
   * Focus on *what is wrong*, not how to reproduce it.
   * Example: *“IDT alias missing in tooltip after pasting IDT string via Paste from Clipboard”*.

2. **Environment**

   * URL of the test environment.
   * Browser and version.
   * OS.
   * App version (if available).

3. **Preconditions**

   * Always start with a **new browser tab**.
   * Specify which **layout (Sequence or Flex)** is required → attach a screenshot.
   * Specify which **file format (HELM/IDT/Ket)** is selected → attach a screenshot.

4. **Steps to Reproduce**

   * Simple, atomic steps (one action = one step).
   * Include every switch, mode change, or format selection explicitly.

5. **Actual Result**

   * What happens in reality.

6. **Expected Result**

   * What should happen in the correct scenario.

7. **Attachments**

   * Screenshot of layout selection.
   * Screenshot of file format selection.
   * Optional video or logs.

---

## 2. Bug Report Example (Based on GitHub Issue #5225)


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
- Format dropdown closes unexpectedly when selecting **IDT**.
- Monomer cannot be added in IDT format.
- Tooltip does not display the IDT alias.

![Image](https://github.com/user-attachments/assets/f69d099b-d58c-4363-9dfd-4a65f5ca2ef3)

**Expected Result:**
- Dropdown remains open and allows selecting **IDT**.
- Tooltip should display alias `/5ThyMe-dC/`.

![Image](https://github.com/user-attachments/assets/df891244-c25e-4616-8aad-da6a655841d2)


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

### Example Request

```
Check that the bugs: 
https://github.com/epam/ketcher/issues/7697 
https://github.com/epam/ketcher/issues/7574 
https://github.com/epam/ketcher/issues/5225 
on the environment https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html 
on Google Chrome browser. 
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

---
Example
Check that the bugs:
https://github.com/epam/ketcher/issues/7697
https://github.com/epam/ketcher/issues/7574
https://github.com/epam/ketcher/issues/7514
on the environment https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html on Google Chrome browser. Before each test, open a new browser tab with Ketcher.



Check that the bugs:
https://github.com/epam/ketcher/issues/5367
https://github.com/epam/ketcher/issues/5519
https://github.com/epam/ketcher/issues/4739
on the environment https://rc.test.lifescience.opensource.epam.com/KetcherDemoSA/index.html on Google Chrome browser. Before each test, open a new browser tab with Ketcher.
