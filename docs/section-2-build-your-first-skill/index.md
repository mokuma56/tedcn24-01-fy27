# Section 2: Build Your First Skill

A skill is a saved, step-by-step method. It makes Canvas do a task the same way every time, so you do not have to explain it again. In this section you will build one and save it to your workspace.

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

Canvas confirms that the skill is saved **on this board** (this thread). It is not in your personal workspace
yet, so other threads cannot use it.


![](../screenshots/l2-saved-board.png)

## Step 4: Review the Skill Artifacts



Select the **Artifacts** tab (1). Open **SKILL.md** (2) and read it: it says when to use the skill and the
steps to follow.

The skill lives in the board's file system at `.canvas/skills/<skill-name>/SKILL.md` (3). This is the expertise
Canvas will reuse every time the skill runs.


![](../screenshots/l2-artifacts.png)

## Step 5: Save the Skill to Your Workspace



To use the skill in every thread, save it to your personal workspace. In the same thread, enter:

```
Save this skill to my personal workspace.
```

Canvas shows what it will change (1): the item, the change (**create**), where it comes from (**sandbox**), and
where it goes (**user**). Reply **confirm** (2) within 5 minutes.


![](../screenshots/l2-save-personal-approval.png)

Canvas confirms the skill is saved to your personal workspace. It is **not** shared with the rest of the
organization: that is a separate step with its own approval (see Section 3).


![](../screenshots/l2-saved-personal.png)

## Step 6: Find Your Skill in Files



Select **Files** (1) at the top right of the thread. Expand **Skills** (2): your new skill is listed with a **User**
badge, which means only you can use it.


![](../screenshots/l2-files-pane.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

## Step 7: Run the Skill in a New Thread



Start a **new thread** and ask:

```
Use my access point health skill to check my organization.
```

Canvas does not need the task explained again: it reads the saved skill and follows it.


---

!!! info "Note"
    Actual responses will vary due to the nature of the Live Lab environment and Agentic Systems

!!! abstract "Congratulations"
    You built, approved, saved, and reused your first AI Canvas skill. This concludes the section.
