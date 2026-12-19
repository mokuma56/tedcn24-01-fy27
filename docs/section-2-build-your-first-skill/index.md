# Section 2: Build Your First Skill

A skill is a saved, step-by-step method. It makes Canvas do a task the same way every time, so you do not have to explain it again. In this section you will build one, save it on the board, and learn the three levels a skill can be saved at.

## Step 1: Ask Canvas to Build a Skill



On the AI Canvas home page, enter the prompt below:

```
Build a skill that checks the health of the access points in my organization.
```


![](../screenshots/l2-prompt-typed.png)

## Step 2: Follow the Plan



Canvas opens a new thread and shows its plan. It typically:

1. Starts the thread's **sandbox**.
2. Finds the Meraki operations for wireless and device status.
3. Drafts the skill in the sandbox.
4. Asks to save the skill on this board.

**Sandbox Connected**, **Canvas**, **Files**, and **Share** (5) appear at the top right of the thread.


![](../screenshots/l2-thread-plan.png)

---

!!! info "Note"
    Actual responses will vary due to the nature of the Live Lab environment and Agentic Systems

## Step 3: Approve Saving the Skill to the Board



Canvas asks **Save this skill on this board?** Select **Confirm** (1), then **Submit** (2).


![](../screenshots/l2-save-approval.png)

---

!!! info "Note"
    Canvas never saves outside the thread without asking. Approval requests expire after **5 minutes**. If one expires, ask Canvas to save the skill again.

![](../screenshots/l2-save-confirm.png)

Canvas confirms that the skill is saved **on this board** (this thread). In this dCloud lab, this is as far as
your skill goes: only this thread can use it.


![](../screenshots/l2-saved-board.png)

## Step 4: Review the Skill Artifacts



Select the **Artifacts** tab (1). Open **SKILL.md** (2) and read it: it says when to use the skill and the
steps to follow.

The skill lives in the board's file system at `.canvas/skills/<skill-name>/SKILL.md` (3). This is the expertise
Canvas will reuse every time the skill runs.


![](../screenshots/l2-artifacts.png)

## Step 5: Understand the Three Levels of a Skill



A skill can be saved at three levels. Each level reaches more people:


| Level | Marked | Who can use it | Where it works | In this dCloud lab |
|---|---|---|---|---|
| **Board** | **Board** | You, in this thread | Only the thread that created it | **Yes** |
| **Personal workspace** | **User** | Only you | Every thread you start | No |
| **Tenant** | **Tenant** | Everyone in the organization | Every thread, for every user | No (tenant publishers only) |

Each move up a level needs its own approval: board to personal workspace, then personal workspace to tenant.


---

!!! warning "dCloud lab limit"
    In this dCloud lab, you can save a skill only **on the board** (the thread you are in). Saving to your personal workspace or to the tenant is turned off by the **dCloud environment's controls**. It is not an AI Canvas limit. In a customer's own organization, users can save skills to their personal workspace, and tenant publishers can share them with everyone.

## Step 6: Save the Skill to Your Personal Workspace



!!! info "Read and observe"
    This feature is shown for awareness. Your lab account cannot use it, so read through this step and look at the screenshots. You will use it with customers later.

---

In a customer's organization, a user saves a board skill to their personal workspace so it works in every thread
they start. They enter:

```
Save this skill to my personal workspace.
```

Canvas shows what it will change (1): the item, the change (**create**), where it comes from (**sandbox**), and
where it goes (**user**). The user replies **confirm** (2) within 5 minutes.


![](../screenshots/l2-save-personal-approval.png)

Canvas confirms the skill is saved to the personal workspace. It is **not** shared with the rest of the
organization: that is the tenant level, a separate step with its own approval (see Section 3).


![](../screenshots/l2-saved-personal.png)

In **Files** (1), under **Skills** (2), the skill now shows a **User** badge, which means only that user can use it.


![](../screenshots/l2-files-pane.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

## Step 7: Run the Skill Again in This Thread



Your skill is saved on this board, so use it **in the same thread**. Enter:

```
Run my access point health skill again.
```

Canvas does not need the task explained again: it reads the saved skill and follows it.


---

!!! info "Note"
    A new thread cannot see a board skill. That is the difference between the board level and the personal workspace level.

!!! info "Note"
    Actual responses will vary due to the nature of the Live Lab environment and Agentic Systems

!!! abstract "Congratulations"
    You built, approved, saved, and reused your first AI Canvas skill. This concludes the section.
