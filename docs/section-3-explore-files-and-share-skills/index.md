# Section 3: Explore Files and Share Skills

Files is the workspace behind every thread. In this section you will learn what each part of it does, then see how a skill is shared with the whole organization.

## Step 1: What Is in Files



Open **Files** and look at each part of the workspace:

- **Skills** — reusable, step-by-step methods. Each skill is a folder with a **SKILL.md** file. Canvas reads a
  skill before it follows it. A skill can live on a board (one thread), in your personal workspace (**User**
  badge), or, with permission, in the tenant workspace (**Tenant** badge) for everyone.
- **Agents** — saved role definitions, each an **AGENT.md** file, for example "branch troubleshooter". An agent
  adds instructions for a role or task. It cannot change Canvas's tools, model, or permissions.
- **API specifications** — a read-only catalog of the products you are entitled to, one folder per product
  (for example Meraki, Catalyst Center, Intersight, Firewall Manager). Canvas manages these files and refreshes
  them each session. This is how Canvas knows which API operations exist before it writes any code.
- **Shared files** — files you keep for reuse. **User** files are private to you. **Tenant** files are shared
  across the organization, and saving there needs permission. Shared files are copied into a thread only when
  Canvas loads them.
- **My instructions** — your personal preferences in a file called **USER_INSTRUCTIONS.md**, for example
  "keep answers short", "always show results in a table", or "use Central time". Canvas reads them in every
  thread, so they shape its style and defaults. They apply only to you, cannot be shared with the tenant, and
  change only through an update you approve.
- **Canvas instructions** — platform guidance set by Cisco. You cannot change it, and your own files and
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



Expand **API specifications** and open a product folder. Each one holds:

- **<product>.openapi.yaml** — the product's API description.
- **catalog.json** and **indexes/** — a searchable catalog of the operations.
- **INDEX.md** — a readable index of the API operations.

These files are marked **Managed · Read only**: Canvas keeps them current for you.


![](../screenshots/l2-api-specs.png)

![](../screenshots/l2-api-index.png)

## Step 3: Look at My Instructions



Open **My instructions**. **USER_INSTRUCTIONS.md** starts empty. Select the **pencil** icon to add your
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

- **Sync update** — pull in a newer version of the skill (shown as **Update available**).
- **Download** — save a copy of the skill folder.
- **Promote…** — move or copy the skill to another workspace. Each promotion needs its own approval.
- **Promote to tenant** — share the skill with the whole organization. Only a **tenant publisher** (a person
  allowed to share with everyone) can use it, and it needs its own approval. For your lab account it is greyed out.
- **Delete** — remove the skill.

Once promoted, the skill shows a **Tenant** badge and everyone in the organization can use it.


![](../screenshots/l2-promote-menu.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

## Step 5: Why This Matters



A senior engineer's troubleshooting method becomes a tenant skill once, and every operator gets the same
result from the same request. New team members start with the team's best practice on day one.

