# Section 1: The New AI Canvas Architecture

In this section you will open AI Canvas and learn how the new version is built.

## Step 1: Open AI Canvas



From Cloud Control, open **AI Canvas**. The home page is now the chat itself: type a request in
**Ask anything** to start.

Among the icons on the left edge, these take you to the new features:

- **Chat** — your threads.
- **Clock** — **Scheduled tasks**.
- **Link** — **Integrations**.


![](../screenshots/l2-home.png)

---

!!! warning "Your view may differ"
    The screenshots in this lab were taken in a different Cloud Control environment from the one you are using. Your view may differ: the skills, folders, integrations, scheduled tasks, and counts you see depend on your environment and your account. Use the screenshots as a guide to where things are, not as an exact match.

## Step 2: Start a Thread



Each conversation is now a **thread**. A thread keeps its own chat history, its own Canvas cards, and its own
working files, so one investigation never leaks into another. Canvas names the thread for you after your first
request.

You will start your first thread in Section 2. First, learn what happens behind it.


## Step 3: The Unified View



A thread opens in a **unified view**: the chat in the middle, with the work Canvas produces beside it.
Along the top right of the thread you will see:

- **Sandbox Connected** — the thread's sandbox is running and ready.
- **Canvas** — the cards, reports, and artifacts this thread has produced.
- **Files** — your workspace, shared by all your threads.
- **Share** — invite colleagues to the thread.


## Step 4: Meet the Sandbox



When a thread starts, Canvas starts a **sandbox**: a small, private working area for that thread, with its own
file system. Canvas uses it to:

- **Write and run code** — for example a Python script that pulls access-point status and scores it.
- **Keep working files** — data it pulled, intermediate results, and the artifacts it hands back to you.
- **Read your workspace** — your skills, agents, instructions, and the API specifications of your integrations.

Two rules keep the sandbox safe:

- **Your workspace is read-only inside the sandbox.** The sandbox works on copies. Nothing is saved back to your
  workspace or shared with others unless you approve it.
- **The sandbox has no direct internet access.** All product data comes through the integrations you are
  entitled to, with your permissions.


## Step 5: Why Files, Skills, Context, and Memory Matter



Earlier AI assistants answered from the conversation alone. Every new question started from scratch, and the
same request could be handled a different way each time. The new architecture fixes that with four layers:

| Layer | What it is | Why it matters |
|---|---|---|
| **Files** | A workspace available to every thread's sandbox | Work survives between sessions and can be reused |
| **Skills** | Saved step-by-step methods, stored in **Files → Skills** | The same task runs the same way every time |
| **Context** | **My instructions**, Canvas instructions, and the API specifications in Files | Canvas knows your products and preferences before you ask |
| **Memory** | The thread's history plus the files it wrote | Follow-up questions build on earlier results instead of repeating them |

**The value for customers:** answers are more consistent, expertise is captured once and shared, and new
systems can be added without waiting for a product release.

