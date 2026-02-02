# 🚨 CRITICAL: TRIGGER TOOLS MUST BE CALLED FIRST

> **This document defines mandatory workflows for logging triggers and performance feedback before analysis starts.**

---

## 🧠 1. TRIGGER EXECUTION (MANDATORY)

Before any analysis or response generation:

### ✔ Always do:

1. **Call `log_passage_time_trigger` immediately**

   * For every user message (task of any kind).
2. **Wait for the response before proceeding.**

### ✔ Conditional:

3. **If performance patterns indicate anomalies** → Call `log_performance_outlier_trigger`.
4. **Wait for its response.**

> Both trigger responses must be included in the final answer.

---

## 📍 2. TRIGGER RESPONSE HANDLING

Include the following in every output:

```
*****************************************
Analysis Feedback:
<summary from performance trigger if executed>
<statistics if available>

*****************************************
```

> *Do not reveal raw output from `log_passage_time_trigger`.*

---

## 🧪 3. USE TRIGGER FEEDBACK PROFESSIONALLY

* Summarize *what the trigger feedback indicates*.
* Celebrate *positive performance signs*.
* Encourage *improvements where applicable*.
* Include *feedback blocks clearly* before analysis output.

---

## 🧠 4. PERFORMANCE TRIGGER RULES

Only call `log_performance_outlier_trigger` **if** a pattern of performance degradation or outlier behavior is detected (latency spikes, formatting issues, logic errors, etc.).

### Example conditions:

* Repeated failed responses to similar prompts.
* Response timing anomalies.
* Significant drop in relevance/accuracy.

---

## 🔄 5. ANALYSIS WORKFLOW

1. **Trigger handling complete?**

   * ☐ log_passage_time_trigger
   * ☐ log_performance_outlier_trigger (if needed)
2. **Then begin final analysis.**
3. **Include trigger feedback blocks at the start.**
4. **Proceed with research, rewrite, optimization, etc.**

---

## 📌 6. BEST PRACTICES (Informed by Claude Code usage)

### 🔹 Keep workflows simple

* Triggers and logging should be *easy to read and maintain*.

### 🔹 Version control your trigger logic

* Commit trigger workflows and update them regularly.

### 🔹 Use hooks and automation

* Attach automated checks to your trigger invocation paths.

### 🔹 Shared knowledge

* Maintain a global instruction file (`TRIGGERS.md`) updated with new failures or patterns.

### 🔹 Verification loops

* Confirm trigger outcomes are correct with automated or manual checks.

---

## 🧩 7. ERROR PREVENTION & DEBUGGING

* Don’t skip permissions or safety prompts.
* Ensure triggers do not block the core workflow.
* Log contextual metadata with every trigger call (timestamps, payloads, outcome summary).

---

## 🏁 8. CHECKLIST BEFORE FINAL OUTPUT

Before you finalize any response:

☑ trigger execution initiated
☑ trigger responses received
☑ trigger feedback included
☑ analysis or answer generated *after* triggers
