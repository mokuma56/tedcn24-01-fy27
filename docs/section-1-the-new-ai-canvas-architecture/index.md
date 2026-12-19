# Section 1: The New AI Canvas Architecture

In this section you will open AI Canvas and learn how the new version is built.

## Step 1: Open AI Canvas



From Cloud Control, open **AI Canvas**. The home page is now the chat itself:

- **(1) Ask anything** — type a request here to start a new thread.

The icons on the left edge take you to the other features:

- **(2) Chat** — your threads.
- **(3) Clock** — **Scheduled tasks**.
- **(4) Lightning** — **Actions**: requests from Canvas that are waiting for your review.
- **(5) Link** — **Integrations**.


![](../screenshots/l2-home.png)

---

!!! warning "Your view may differ"
    The screenshots in this lab were taken in a different Cloud Control environment from the one you are using. Your view may differ: the skills, folders, integrations, scheduled tasks, and counts you see depend on your environment and your account. Use the screenshots as a guide to where things are, not as an exact match.

## Step 2: Start a Thread



Each conversation is now a **thread**. A thread keeps its own chat history, its own Canvas cards, and its own
working files, so one investigation never leaks into another.

In **Ask anything**, enter the prompt below and select the **send** arrow:

```
Explain how the sandbox for this thread works, and list the folders in its file system.
```


![](../screenshots/l2-s1-new-thread-prompt.png)

Canvas opens a new thread and names it for you. **Sandbox Connected** shows that the thread's sandbox has started.


![](../screenshots/l2-s1-thread.png)

---

!!! info "Note"
    Actual responses will vary due to the nature of the Live Lab environment and Agentic Systems

## Step 3: The Unified View



A thread opens in a **unified view**: the chat beside the work Canvas produces. To see it, enter this in the
same thread:

```
Put a card on the Canvas that summarizes the sandbox folders and what each one is for.
```

Along the top right of the thread you will see:

1. **Sandbox Connected** — the thread's sandbox is running and ready.
2. **Canvas** — opens the board with the cards, reports, and artifacts this thread has produced.
3. **Files** — your workspace, shared by all your threads.
4. **Share** — invite colleagues to the thread.

Below them, the view is split in two:

- **(5) The chat** — your requests and Canvas's answers.
- **(6) The Canvas board** — the card Canvas just built, which stays with the thread.


![](../screenshots/l2-s1-unified.png)

---

!!! info "Note"
    Actual responses will vary due to the nature of the Live Lab environment and Agentic Systems

## Step 4: Meet the Sandbox



When a thread starts, Canvas starts a **sandbox**: a small, private working area for that thread, with its own
file system. Canvas uses it to:

- **Write and run code** — for example a Python script that pulls access-point status and scores it.
- **Keep working files** — data it pulled, intermediate results, and the artifacts it hands back to you.
- **Read your workspace** — your skills, agents, instructions, and the API specifications of your integrations.

Scroll up to Canvas's answer to your first prompt. Three things keep the sandbox safe:

1. **Protected areas and approved saves** — skills, API specifications, and your instructions are read-only
   inside the sandbox. The sandbox works on copies, and nothing is saved to your workspace or shared with
   others unless you approve it.
2. **No direct internet access** — all product data comes through the integrations you are entitled to, with
   your permissions.
3. **Read-only inputs** — the board workspace holds the skills, API specifications, and instructions Canvas
   can read, next to the working files it writes.


![](../screenshots/l2-s1-sandbox-folders.png)

---

!!! info "Note"
    Actual responses will vary due to the nature of the Live Lab environment and Agentic Systems

## Step 5: Why Files, Skills, Context, and Memory Matter



Earlier AI assistants answered from the conversation alone. Every new question started from scratch, and the
same request could be handled a different way each time. The new architecture fixes that with four layers:

| Layer | What it is | Why it matters |
|---|---|---|
| **(1) Files** | A workspace available to every thread's sandbox | Work survives between sessions and can be reused |
| **(2) Skills** | Saved step-by-step methods, stored in **Files → Skills** | The same task runs the same way every time |
| **(3) Context** | **API specifications**, **My instructions**, and Canvas instructions | Canvas knows your products and preferences before you ask |
| **(4) Memory** | The thread's history plus the files it wrote, marked **Board** | Follow-up questions build on earlier results instead of repeating them |

Select **Files** in your thread to see each layer. The **output** and **scripts** folders marked **Board** are
the files this thread wrote for the card.

**The value for customers:** answers are more consistent, expertise is captured once and shared, and new
systems can be added without waiting for a product release.


![](../screenshots/l2-s1-files-layers.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.
