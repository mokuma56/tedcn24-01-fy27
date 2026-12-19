# Section 4: Integrations: Connect Any OpenAPI

An integration lets Canvas work with a system it does not know yet, for example a tool the customer's company uses.

## Step 1: Open Integrations



!!! info "Read and observe"
    This feature is shown for awareness. Your lab account cannot use it, so read through this step and look at the screenshots. You will use it with customers later.

---

Select the **link** icon on the left edge. The list shows every integration available to you:

1. **Type** — **Cisco** for the ones Cisco provides, **Custom** for the ones a customer adds.
2. **Status** — **Catalog ready** means Canvas has read the API and can use it.
3. **Your credential** — whether your own key is saved. Keys are private to each person.
4. **Enabled for me** — turn an integration on or off for your own threads.
5. A custom integration that is ready shows **Catalog ready** and **Saved**.


![](../screenshots/l2-integrations-list.png)

---

!!! warning "Your view may differ"
    This screenshot comes from a different environment. The items listed in your environment will be different, and some lists may be empty.

## Step 2: Create a Custom Integration



Select **+ Create integration** (6). The wizard has four steps:

1. **OpenAPI files** — select **Choose files** and upload the system's API description (JSON, YAML, or YML).
2. **Review API** — check the operations Canvas found.
3. **Configure** — set how Canvas connects and add the key.
4. **Review & create** — nothing is created until you select **Create integration**.

When the status shows **Catalog ready**, the new system's API specification appears in **Files → API
specifications**, and Canvas can call it from any thread.


![](../screenshots/l2-integration-wizard.png)

## Step 3: Why This Matters



Customers are no longer limited to the integrations Cisco ships. Any system with an OpenAPI description (an ITSM,
a CMDB, an in-house tool) can be connected quickly, and skills can combine it with Cisco
data in a single request.

