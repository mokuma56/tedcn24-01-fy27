# Section 3: Explore Files and Share Skills

Files is the workspace behind every thread. In this section you will learn what each part of it does, then see how a skill is promoted from a board to the whole organization.

## Step 1: What Is in Files



Open **Files** and look at each part of the workspace:

1. **Skills** — reusable, step-by-step methods. Each skill is a folder with a **SKILL.md** file. Canvas reads a
  skill before it follows it. A skill can live on a board (one thread), in your personal workspace (**User**
  badge), or, with permission, in the tenant workspace (**Tenant** badge) for everyone.
2. **Agents** — saved role definitions, each an **AGENT.md** file, for example "branch troubleshooter". An agent
  adds instructions for a role or task. It cannot change Canvas's tools, model, or permissions.
3. **API specifications** — a read-only catalog of the products you are entitled to, one folder per product
  (for example Meraki, Catalyst Center, Intersight, Firewall Manager). Canvas manages these files and refreshes
  them each session. This is how Canvas knows which API operations exist before it writes any code.
4. **Shared files** — files you keep for reuse. **User** files are private to you. **Tenant** files are shared
  across the organization, and saving there needs permission. Shared files are copied into a thread only when
  Canvas loads them.
5. **My instructions** — your personal preferences in a file called **USER_INSTRUCTIONS.md**, for example
  "keep answers short", "always show results in a table", or "use Central time". Canvas reads them in every
  thread, so they shape its style and defaults. They apply only to you, cannot be shared with the tenant, and
  change only through an update you approve.
6. **Canvas instructions** — platform guidance set by Cisco. You cannot change it, and your own files and
  instructions cannot give Canvas extra access. It may not appear in every environment.


![](../screenshots/l2-files-explained-1.png)

![](../screenshots/l2-files-explained-2.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

You can ask Canvas the same question yourself:

```
Explain each part of my Files workspace and how the sandbox uses it.
```


## Step 2: Look Inside API Specifications



Expand **API specifications** (1) and open a product folder (2). Each one holds (3):

- **<product>.openapi.yaml** — the product's API description.
- **catalog.json** and **indexes/** — a searchable catalog of the operations.
- **INDEX.md** — a readable index of the API operations.


![](../screenshots/l2-api-specs.png)

Open **INDEX.md** (1). The file is marked **Managed · Read only** (2): Canvas keeps it current for you. The
**Integration ID** (3) links the index to the integration Canvas calls.


![](../screenshots/l2-api-index.png)

## Step 3: Look at My Instructions



Open **My instructions** (1). **USER_INSTRUCTIONS.md** starts empty. Select the **pencil** icon (2) to add your
preferences, or ask Canvas to update them for you and approve the change.


![](../screenshots/l2-my-instructions.png)

---

!!! tip "Tip"
    Try adding one line such as *Always end with a short summary table.* and watch how the next answer changes.

## Step 4: Promote a Skill to the Tenant



!!! info "Read and observe"
    This feature is shown for awareness. Your lab account cannot use it, so read through this step and look at the screenshots. You will use it with customers later.

---

In **Files → Skills**, select **⋮** next to a skill. The menu offers:

1. **Sync update** — pull in a newer version of the skill (shown as **Update available**).
2. **Download** — save a copy of the skill folder.
3. **Promote…** — move or copy the skill up a level, for example from a board to your personal workspace. Each
  promotion needs its own approval.
4. **Promote to tenant** — share the skill with the whole organization. Only a **tenant publisher** (a person
  allowed to share with everyone) can use it, and it needs its own approval.
5. **Delete** — remove the skill.

Once promoted, the skill shows a **Tenant** badge and everyone in the organization can use it.

A skill is promoted one level at a time:


| Level | Marked | Who can use it | Where it works | In this dCloud lab |
|---|---|---|---|---|
| **Board** | **Board** | You, in this thread | Only the thread that created it | **Yes** |
| **Personal workspace** | **User** | Only you | Every thread you start | No |
| **Tenant** | **Tenant** | Everyone in the organization | Every thread, for every user | No (tenant publishers only) |

Each move up a level needs its own approval: board to personal workspace, then personal workspace to tenant.


![](../screenshots/l2-promote-menu.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

!!! warning "dCloud lab limit"
    In this dCloud lab, you can save a skill only **on the board** (the thread you are in). Saving to your personal workspace or to the tenant is turned off by the **dCloud environment's controls**. It is not an AI Canvas limit. In a customer's own organization, users can save skills to their personal workspace, and tenant publishers can share them with everyone.

## Step 5: Why This Matters



A senior engineer's troubleshooting method becomes a tenant skill once, and every operator gets the same
result from the same request. New team members start with the team's best practice on day one.

