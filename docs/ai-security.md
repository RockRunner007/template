# AI Security Checklist

For any feature that sends data to an AI model or acts on its output. Review it with the spec and again before release. See also the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).

## Keys and spend

- [ ] API keys live in a secret manager, never in code, prompts or client-side apps
- [ ] No env files are committed, including examples
- [ ] Each environment has its own key
- [ ] A spend limit and usage alerts are set with the provider
- [ ] Requests have timeouts, output token limits and per-user rate limits

## Data

- [ ] The spec lists what data is sent to the provider, and it is the minimum needed
- [ ] The provider's retention and training terms are acceptable for that data
- [ ] Logs and eval cases contain no secrets or personal data
- [ ] Retrieval returns only what the current user is allowed to see

## Input

- [ ] User text, files, web pages and tool results are treated as untrusted, since any of them can carry prompt injection
- [ ] Security doesn't depend on the system prompt being obeyed or staying secret

## Output

- [ ] Output is validated before use, and escaped before it is rendered as HTML
- [ ] Output is never passed directly to a shell, SQL query or `eval`
- [ ] Users can tell that content is AI-generated where it matters

## Tools and agents

- [ ] Each tool has the least access it needs, and permissions are enforced in code
- [ ] A person approves actions that are destructive, public or cost money
- [ ] No agent combines private data, untrusted content and a way to send data out without a safeguard
- [ ] Agent loops have a step limit, and tool calls are logged
