# Section 5: Scheduled Tasks

A scheduled task runs a request for you at set times, for example a health check every morning.

## Step 1: Open Scheduled Tasks



!!! info "Read and observe"
    This feature is shown for awareness. Your lab account cannot use it, so read through this step and look at the screenshots. You will use it with customers later.

---

Select the **clock** icon. The page shows **My scheduled tasks** and a **Templates** tab with ready-made tasks.
The **Routines enabled** badge means this tenant is set up to run tasks on its own.


![](../screenshots/l2-scheduled-list.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

## Step 2: Create a Scheduled Task



Select **+ New scheduled task**:

1. Enter a **Task name** and the **Instructions** (the request Canvas runs each time).
2. Under **Schedule and preferences**, set **Repeat**, **Time**, and the time zone.
3. Leave **Run every time in the same thread** ticked to keep every run in one thread. Each run refreshes the
   results, and earlier copies are kept for 30 days.


![](../screenshots/l2-scheduled-form.png)

4. Optionally choose **Agents**, **Skills**, and **Connected APIs** for the task, for example the access-point
   health skill from Section 2. Skills can be filtered by **My workspace**, **Tenant workspace**, or **Cisco**.
5. Select **Create task**.


![](../screenshots/l2-scheduled-skills.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

## Step 3: Why This Matters



The access-point check from Section 2 can run every morning before the team arrives, with the results waiting
in the same thread. Routine checks move from people to Canvas.

