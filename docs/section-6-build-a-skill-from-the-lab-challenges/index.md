# Section 6: Build a Skill from the Lab Challenges

Appendix B has two branch troubleshooting challenges. In this section you will turn the investigation method into a reusable skill, then run it against a scenario.

## Step 1: Review the Challenge Method



Open [Appendix B: Scenarios](../appendix-b-scenarios/){ target=_blank } in a new tab and read one scenario brief.
Note what a strong answer contains:

- **Problem statement** — what is happening and where
- **Contributing factors** — conditions that led to or worsened the issue
- **Root cause(s)** — the underlying reason the issue occurred
- **Impact assessment** — what is affected and how severely
- **Recommended remediation steps** — clear, actionable next steps

A good investigation starts broad (site health and alerts), then narrows one domain at a time: WAN and SD-WAN,
switching, wireless, security policy, DNS, and application paths.


## Step 2: Ask Canvas to Build the Skill



Return to the AI Canvas home page and enter:

```
Build a skill called branch-rca that investigates a problem at a branch site I name.
Start broad: site health, active alerts, and recent configuration changes.
Then check each domain in turn: WAN and SD-WAN, switching, wireless, security policy,
DNS, and application paths with ThousandEyes.
List every fault condition you find with the evidence for each.
Finish with a Root Cause Analysis with these headings: Problem statement,
Contributing factors, Root cause(s), Impact assessment, Recommended remediation steps.
Read-only: never change configuration.
```

Approve saving it on the board, then open **SKILL.md** in **Artifacts**. Make sure it describes the method, not
the answer to any one scenario.


---

!!! tip "Tip"
    Keep the skill generic. A skill that names a specific fault only works once; a skill that encodes the **method** works on every branch.

## Step 3: Save the Skill to Your Workspace



In the same thread, enter:

```
Save this skill to my personal workspace.
```

Reply **confirm** within 5 minutes. Then open **Files → Skills** and check that **branch-rca** is listed with a
**User** badge.


## Step 4: Run the Skill Against a Scenario



Start a **new thread** and enter:

```
Use my branch-rca skill to investigate the Buenos Aires site.
```

Count the fault conditions the skill finds. The scenario brief says how many there are.


---

!!! info "Note"
    Actual responses will vary due to the nature of the Live Lab environment and Agentic Systems

## Step 5: Compare and Improve



Compare the result with [Appendix C: Investigation Guide](../appendix-c-investigation-guide/){ target=_blank }.

If the skill missed a fault, ask Canvas to improve the method (for example, "also check spanning tree and MTU
on the access layer"), save the skill again, and run it against **Mexico City** in a new thread.


---

!!! abstract "Congratulations"
    You captured a troubleshooting method as a reusable skill. With **Promote to tenant** and a **scheduled task**, the same skill could serve the whole team and run on its own. This concludes Lab 2.
