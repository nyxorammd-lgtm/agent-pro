# PROMPT_ENGINEERING

## Prompt Engineering Guide

---

## Purpose

Define prompt engineering techniques including chain-of-thought, few-shot, system prompts, prompt optimization, and evaluation. Good prompts produce good outputs.

## Scope

All prompt engineering for LLM integration.

## Core Principles

1. **Be specific** — Vague prompts produce vague outputs
2. **Provide context** — Give the LLM what it needs
3. **Use examples** — Show, don't just tell
4. **Iterate** — Refine prompts based on outputs
5. **Evaluate** — Measure prompt effectiveness

## Prompt Techniques

### Zero-Shot

```
Classify the following text as positive, negative, or neutral:

Text: "The product is amazing and works perfectly!"
Classification:
```

### Few-Shot

```
Classify texts as positive, negative, or neutral.

Text: "I love this product!" → Positive
Text: "Terrible experience." → Negative
Text: "It's okay, nothing special." → Neutral

Text: "The service was excellent!" →
```

### Chain-of-Thought

```
Solve this step by step:

Question: A store sells shirts for $25 each. If you buy 3 or more, you get a 20% discount. How much do 5 shirts cost?

Let me think through this:
1. Price per shirt: $25
2. Number of shirts: 5
3. Discount applies (5 ≥ 3): Yes
4. Discount amount: 20% of $25 = $5
5. Discounted price: $25 - $5 = $20
6. Total cost: 5 × $20 = $100

Answer: $100
```

### System Prompts

```
System: You are a senior software engineer. When reviewing code:
1. Focus on correctness, security, and maintainability
2. Provide specific, actionable feedback
3. Explain WHY something is an issue, not just WHAT
4. Suggest concrete improvements
5. Be constructive, not critical

User: Review this code: [code]
```

### Structured Output

```
Analyze this code and return a JSON object with:
{
  "issues": [
    {
      "severity": "high|medium|low",
      "line": number,
      "description": "string",
      "suggestion": "string"
    }
  ],
  "score": number (0-100)
}

Code to analyze:
[code]
```

## Prompt Templates

### Code Review

```
You are a senior code reviewer. Review the following code for:
1. Bugs and logic errors
2. Security vulnerabilities
3. Performance issues
4. Code style and readability
5. Best practices

Code:
{code}

Provide specific, actionable feedback.
```

### Bug Investigation

```
You are a debugging expert. Given this error:
{error}

And this context:
{context}

Help me:
1. Identify the root cause
2. Suggest debugging steps
3. Propose a fix
4. Prevent similar issues
```

### Documentation

```
You are a technical writer. Write documentation for:
{code/function}

Include:
1. Purpose and description
2. Parameters and return values
3. Usage examples
4. Common pitfalls
5. Related functions
```

## Prompt Optimization

### Iterative Refinement

```
1. Start with a basic prompt
2. Test with multiple inputs
3. Identify failure cases
4. Refine the prompt
5. Re-test
6. Repeat until quality is consistent
```

### Prompt Versioning

```
v1: "Review this code"
v2: "Review this code for bugs and security issues"
v3: "You are a senior security engineer. Review this code for security vulnerabilities, focusing on OWASP Top 10. Provide specific line numbers and fix suggestions."
```

## Evaluation

### Metrics

```
Relevance: Does the output address the prompt?
Accuracy: Is the output correct?
Completeness: Does the output cover all aspects?
Consistency: Is the output consistent across runs?
Safety: Is the output appropriate?
```

### Testing

```typescript
// Test prompts
const testCases = [
  { input: 'Simple code', expected: 'No issues' },
  { input: 'SQL injection', expected: 'Security vulnerability' },
  { input: 'Missing error handling', expected: 'Error handling issue' },
];

for (const { input, expected } of testCases) {
  const output = await generate(prompt + input);
  console.log(`Input: ${input}`);
  console.log(`Expected: ${expected}`);
  console.log(`Output: ${output}`);
}
```

## Common Mistakes

1. **Vague prompts** — "Make it better"
2. **No examples** — LLM guesses what you want
3. **No constraints** — Output too long or short
4. **No evaluation** — Unknown quality
5. **No iteration** — First prompt is final
6. **Ignoring safety** — Harmful outputs
7. **No context** — LLM lacks necessary information
8. **Hardcoded prompts** — Not tunable

## Anti-Patterns

1. **Prompt injection** — Untrusted input in prompts
2. **No guardrails** — Harmful outputs possible
3. **Overly complex prompts** — Hard to maintain
4. **No versioning** — Can't reproduce results
5. **No monitoring** — Can't track performance
6. **Ignoring latency** — Slow responses
7. **No fallback** — AI down breaks app
8. **No documentation** — No one knows how it works

## References

- OpenAI Prompt Engineering Guide
- Anthropic Prompt Engineering
- LangChain Prompt Templates
- Prompt Engineering Guide
