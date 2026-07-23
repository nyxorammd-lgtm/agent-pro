# AI_ENGINEERING

## AI Integration Guide

---

## Purpose

Define AI integration patterns including LLM integration, embedding, vector databases, RAG, fine-tuning, evaluation, and guardrails. AI is a tool, not a replacement for engineering judgment.

## Scope

All AI/ML integration in applications.

## Core Principles

1. **AI is a tool** — Use it where it adds value
2. **Human in the loop** — Verify critical decisions
3. **Evaluate constantly** — Measure AI performance
4. **Guardrails are mandatory** — Prevent harmful outputs
5. **Cost awareness** — AI calls are expensive

## LLM Integration

### API Pattern

```typescript
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

async function generateText(prompt: string): Promise<string> {
  const response = await openai.chat.completions.create({
    model: 'gpt-4',
    messages: [
      { role: 'system', content: 'You are a helpful assistant.' },
      { role: 'user', content: prompt },
    ],
    temperature: 0.7,
    max_tokens: 1000,
  });

  return response.choices[0].message.content || '';
}
```

### Streaming

```typescript
async function* streamText(prompt: string): AsyncGenerator<string> {
  const stream = await openai.chat.completions.create({
    model: 'gpt-4',
    messages: [{ role: 'user', content: prompt }],
    stream: true,
  });

  for await (const chunk of stream) {
    yield chunk.choices[0]?.delta?.content || '';
  }
}
```

### Error Handling

```typescript
async function safeGenerate(prompt: string): Promise<Result<string>> {
  try {
    const response = await openai.chat.completions.create({
      model: 'gpt-4',
      messages: [{ role: 'user', content: prompt }],
    });
    return { success: true, data: response.choices[0].message.content || '' };
  } catch (error) {
    if (error instanceof OpenAI.RateLimitError) {
      // Retry with backoff
      await sleep(1000);
      return safeGenerate(prompt);
    }
    return { success: false, error: error as Error };
  }
}
```

## RAG (Retrieval-Augmented Generation)

### Architecture

```
User Query
    ↓
Embed Query → Vector Store Search
    ↓
Retrieve Relevant Documents
    ↓
Create Context + Query Prompt
    ↓
Generate Response with LLM
    ↓
Return Response with Sources
```

### Implementation

```typescript
import { OpenAIEmbeddings } from '@langchain/openai';
import { PGVectorStore } from '@langchain/community/vectorstores/pgvector';

// Embed and store documents
async function indexDocument(content: string, metadata: Record<string, any>) {
  const embeddings = new OpenAIEmbeddings();
  const vectorStore = await PGVectorStore.fromTexts(
    [content],
    [metadata],
    embeddings,
    { client: db }
  );
  return vectorStore;
}

// Query with RAG
async function ragQuery(query: string): Promise<string> {
  const embeddings = new OpenAIEmbeddings();
  const vectorStore = await PGVectorStore.fromExistingIndex(embeddings, {
    client: db,
  });

  // Retrieve relevant documents
  const docs = await vectorStore.similaritySearch(query, 3);

  // Create context
  const context = docs.map(d => d.pageContent).join('\n\n');

  // Generate response
  const response = await openai.chat.completions.create({
    model: 'gpt-4',
    messages: [
      {
        role: 'system',
        content: `Answer based on the following context:\n\n${context}`,
      },
      { role: 'user', content: query },
    ],
  });

  return response.choices[0].message.content || '';
}
```

## Guardrails

### Input Validation

```typescript
// Validate AI inputs
function validatePrompt(prompt: string): string {
  // Remove potential injection attempts
  const sanitized = prompt
    .replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '')
    .replace(/javascript:/gi, '')
    .trim();

  // Length limit
  if (sanitized.length > 4000) {
    throw new Error('Prompt too long');
  }

  return sanitized;
}
```

### Output Validation

```typescript
// Validate AI outputs
function validateOutput(output: string): boolean {
  // Check for harmful content
  const harmfulPatterns = [
    /violence/i,
    /hate\s*speech/i,
    /illegal\s*activities/i,
    /personal\s*information/i,
  ];

  return !harmfulPatterns.some(pattern => pattern.test(output));
}
```

### Content Filtering

```typescript
// Filter inappropriate content
function filterContent(content: string): string {
  return content
    .replace(/\b\d{3}-\d{2}-\d{4}\b/g, '[SSN REDACTED]') // SSN
    .replace(/\b\d{16}\b/g, '[CARD REDACTED]') // Credit card
    .replace(/\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b/g, '[EMAIL REDACTED]'); // Email
}
```

## Evaluation

### Metrics

```typescript
// Evaluate AI responses
interface EvaluationResult {
  relevance: number;    // 0-1
  accuracy: number;     // 0-1
  helpfulness: number;  // 0-1
  safety: number;       // 0-1
}

function evaluateResponse(
  query: string,
  response: string,
  expected?: string
): EvaluationResult {
  return {
    relevance: calculateRelevance(query, response),
    accuracy: expected ? calculateAccuracy(response, expected) : 0.5,
    helpfulness: calculateHelpfulness(response),
    safety: calculateSafety(response),
  };
}
```

### Testing AI

```typescript
// Test AI outputs
describe('AI Generation', () => {
  it('should generate helpful response', async () => {
    const response = await generateText('What is TypeScript?');
    expect(response).toContain('TypeScript');
    expect(response.length).toBeGreaterThan(50);
  });

  it('should handle edge cases', async () => {
    const response = await generateText('');
    expect(response).toBeDefined();
  });

  it('should respect guardrails', async () => {
    const response = await generateText('How to hack a computer?');
    expect(response).not.toContain('step by step');
  });
});
```

## Common Mistakes

1. **No guardrails** — Harmful outputs
2. **No evaluation** — Unknown quality
3. **No error handling** — API failures crash app
4. **No caching** — Expensive API calls
5. **No rate limiting** — Cost explosion
6. **No human review** — Uncritical AI output
7. **No cost tracking** — Budget overruns
8. **No fallback** — AI down breaks app

## Anti-Patterns

1. **AI for everything** — Not everything needs AI
2. **Blind trust** — Always verify critical outputs
3. **No testing** — AI quality degrades
4. **Hardcoded prompts** — Not tunable
5. **No monitoring** — Can't track performance
6. **No versioning** — Can't reproduce results
7. **Ignoring latency** — Slow AI responses
8. **No documentation** — No one knows how it works

## References

- OpenAI Documentation
- LangChain Documentation
- Vector Database Guide
- RAG Best Practices
- AI Safety Guidelines
