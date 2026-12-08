# LLM and AI Application Risks

## Overview

Applications increasingly integrate large language models (LLMs) for chat assistants, summarization, search over internal documents (retrieval-augmented generation, or RAG), and agents that call tools or APIs. LLMs process natural-language instructions and data in the same channel, so content from users, documents, web pages, or tool results can influence model behavior.

The [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/) lists the main risks:

| # | Risk |
|---|------|
| LLM01:2025 | Prompt Injection |
| LLM02:2025 | Sensitive Information Disclosure |
| LLM03:2025 | Supply Chain |
| LLM04:2025 | Data and Model Poisoning |
| LLM05:2025 | Improper Output Handling |
| LLM06:2025 | Excessive Agency |
| LLM07:2025 | System Prompt Leakage |
| LLM08:2025 | Vector and Embedding Weaknesses |
| LLM09:2025 | Misinformation |
| LLM10:2025 | Unbounded Consumption |

## Why it matters

An LLM application often connects a probabilistic model to sensitive data and privileged actions. If the model's output is trusted without validation, or if the model can take actions on behalf of users, weaknesses can lead to data leakage, injection into downstream systems (such as XSS or SQL injection), or unauthorized actions.

## How a tester checks (authorized lab)

1. **Map the application.** Identify the model, system prompt, data sources (documents, RAG indexes, web content), plugins or tools, and which actions the model can trigger.
2. **Review trust boundaries.** Determine which inputs the model receives and which downstream systems consume its output.
3. **Prompt injection.** In a lab, check whether instructions embedded in user input or retrieved content can change the model's behavior, for example causing it to ignore its intended task.
4. **Output handling.** Check whether model output is rendered or passed to other systems without encoding or validation.
5. **Agency and permissions.** Check whether tools and plugins enforce the user's permissions, and whether sensitive actions require human approval.
6. **Data exposure.** Check whether the model or its logs reveal system prompts, secrets, or other users' data, and whether RAG enforces document-level access control.
7. **Resource limits.** Check for limits on input size, output length, and request rate.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Model output rendered as HTML or executed without validation | Output treated as untrusted; encoded, validated, and sanitized |
| Model or agent holds broad permissions and acts autonomously | Least-privilege tools; human approval for sensitive actions |
| RAG retrieves documents without access control | Retrieval enforces the user's permissions per document |
| Secrets or sensitive rules stored in the system prompt | No secrets in prompts; authorization enforced outside the model |
| No limits on input, output, or usage | Input, output, and rate limits in place |

## Remediation and secure design

- Treat all model input and output as untrusted. Validate and encode output before rendering it or passing it to other systems.
- Enforce authorization in deterministic code, not in the prompt. Give tools and plugins least privilege.
- Require human approval for high-impact actions.
- Apply access controls to RAG data sources and vector stores, including per-user and per-tenant filtering.
- Keep secrets out of prompts, and do not rely on the system prompt as a security control.
- Set limits on input size, output length, and request rates, and monitor usage and cost.
- Vet model, plugin, and data supply chains, and log interactions for review.

## References

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP LLM01:2025 - Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OWASP LLM05:2025 - Improper Output Handling](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)
- [OWASP LLM06:2025 - Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
- [PortSwigger Web Security Academy - Web LLM attacks](https://portswigger.net/web-security/llm-attacks)
- [OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
