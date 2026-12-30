# @privacyscrubber/sdk

[![NPM Version](https://img.shields.io/npm/v/@privacyscrubber/sdk?color=10b981&label=version)](https://www.npmjs.com/package/@privacyscrubber/sdk)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-success.svg)](https://www.npmjs.com/package/@privacyscrubber/sdk)
[![Latency](https://img.shields.io/badge/latency-%3C1ms-brightgreen.svg)](https://privacyscrubber.com/dlp-speed-test/)
[![Air-Gapped](https://img.shields.io/badge/network_calls-0-blueviolet.svg)](https://privacyscrubber.com)
[![TypeScript Typings](https://img.shields.io/badge/types-TypeScript-blue.svg)](https://www.npmjs.com/package/@privacyscrubber/sdk)
[![License: Dual Community & Commercial](https://img.shields.io/badge/License-Dual%20Community%20%26%20Commercial-blue.svg)](./LICENSE.md)
[![Patent Pending](https://img.shields.io/badge/Patent-Pending%20(US%20%26%20Intl)-06b6d4.svg)](https://privacyscrubber.com/patents/)
[![IETF Specification](https://img.shields.io/badge/IETF-ZTDS--Protocol-0284c7.svg)](https://datatracker.ietf.org/doc/draft-sibiryakov-ztds-protocol/)
[![ZTDS Verified](https://ztds.ai/badge/privacyscrubber-sdk.svg)](https://ztds.ai/registry/#privacyscrubber-sdk)
[![GitHub Stars](https://img.shields.io/github/stars/moxno/privacyscrubber-sdk?style=social)](https://github.com/moxno/privacyscrubber-sdk)

> **Local PII & Secrets Firewall for Node.js, Next.js & AI Pipelines**  
> Hide customer info and API keys before LLM calls, and restore real values in <1ms — 100% in memory, zero third parties.

> **Open Source Tooling:** If `@privacyscrubber/sdk` keeps keys and personal data out of your prompts and logs, **[Star privacyscrubber-sdk](https://github.com/moxno/privacyscrubber-sdk)** or run `gh repo star moxno/privacyscrubber-sdk`.

The official Node.js / TypeScript programmatic SDK for [PrivacyScrubber.com](https://privacyscrubber.com). Acting as an in-memory firewall at your application boundary, `@privacyscrubber/sdk` hides personal data, customer IDs, and API secrets *before* prompts reach external LLMs or vector stores — supporting technical risk minimization under GDPR Art. 32, CCPA/CPRA, and HIPAA § 164.514 without external proxies or lost AI reasoning quality.

---

## Why Engineering Teams Deploy `@privacyscrubber/sdk`

1. **Zero Data Leaves Your Process:** Runs 100% inside your Node.js / V8 memory. Replaces Cloud DLP proxies (Skyflow, Nightfall, Lakera, AWS Comprehend) and avoids adding a third-party scrubbing subprocessor.
2. **Stop Leaks Before Model Egress:** Intercepts API keys, database URLs, personal names, emails, phones, SSNs, IBANs, and MRNs *before* LLM inference, vector embedding, or log ingestion.
3. **100% Reversible With Full Context:** Replaces sensitive fields with clean placeholder tags (`[NAME_1]`, `[EMAIL_1]`, `[FINANCIAL_1]`) so AI keeps full context, then restores real values locally in memory with `restore()`.
4. **Sub-Millisecond Latency (<1ms on 2 KB prompts):** No required Docker sidecars (optional loopback HTTP or Unix-socket `--socket` sidecar included for Python & Go), zero Python runtime overhead, zero cold starts.

---

## Why @privacyscrubber/sdk vs Cloud DLP / Presidio?

| Dimension | `@privacyscrubber/sdk` | MS Presidio | Google Cloud DLP | AWS Comprehend |
| :--- | :--- | :--- | :--- | :--- |
| **Execution Model** | **Local In-Memory (<1ms)** | Self-hosted Python (~35ms) | Cloud API Proxy (180–400ms) | Cloud API Proxy (200–500ms) |
| **Network Egress** | **0 Bytes (Air-gapped)** | 0 Bytes (Internal hop) | Full unencrypted payload | Full unencrypted payload |
| **Third-Party Subprocessors** | **0 (No external scrubbing subprocessor)** | 0 (Self-managed compute) | +1 Subprocessor (Google) | +1 Subprocessor (AWS) |
| **Context & Data Loss** | **0 Loss (Reversible in memory)** | High (Manual vault needed) | High (Lossy masking / hash) | High (Lossy masking) |
| **Runtime Footprint** | **~40 KB gzip browser / ~340 KB gzip Node (0 dependencies)** | ~500MB (Python + spaCy) | Cloud SDK | Cloud SDK |
| **OpenAI 1-Line Drop-in** | **Yes (`wrapOpenAI`)** | Custom wrapper required | Custom pipeline | Custom pipeline |
| **DevOps Secrets Scanning** | **Built-in (AWS, JWT, DBs)** | Custom regex rules | Custom detectors | Custom classifiers |
| **Cost Predictability** | **Free Tier / Flat $299/mo** | DevOps server maintenance | Pay-per-GB cloud fees | Pay-per-unit API fees |

> **Full Technical Benchmark**: Run the built-in latency benchmark locally via `npx @privacyscrubber/sdk bench --payload 4096 --iters 50` or view architecture comparisons at [privacyscrubber.com/alternatives/privacyscrubber-vs-microsoft-presidio/](https://privacyscrubber.com/alternatives/privacyscrubber-vs-microsoft-presidio/).

### Architecture & Security Deep-Dive (CISO & DevSecOps Verification)

Backend engineering and InfoSec teams consistently verify four invariants before approving an SDK:

1. **100% Local In-Memory Isolation (Zero Network Calls)**:
   All string hiding, tag mapping, and session state execute strictly in the host Node.js process V8 heap memory. The SDK initiates **zero outbound network requests**, writes zero files to disk, and works out-of-the-box in air-gapped VPCs, AWS Lambda, and Cloud Run.
2. **Deterministic Rules vs Stochastic NER (Presidio/BERT)**:
   Cloud/microservice NER proxies require sending unencrypted payloads across networks and consume 500MB+ RAM with cold starts. `@privacyscrubber/sdk` runs deterministic ZTDS™ rule packs across 30 industry profiles (General + 29 specialized: HIPAA EHR IDs, legal privilege codes, SWIFT/IBAN structures, and cloud API tokens) with 100% reproducible output in <1ms.
3. **LLM Tag Drift Recovery (Fuzzy Restore)**:
   When LLMs reformat placeholder tags in replies (changing `[NAME_1]` to `[Name 1]` or `**[NAME_1]**`), `restore()` recovers the real value cleanly without corrupting output.
4. **Local SHA-256 Audit Receipts**:
   Generate tamper-evident SHA-256 session integrity receipts (PSR-2) for SIEM systems (Splunk, Datadog, Elastic) directly inside your service, documenting GDPR Art. 25/32, HIPAA § 164.514, and SOC 2 CC6.6 technical safeguards with zero payload telemetry leaving your VPC.

> **Academic & Standards Track SSOT**:
> - **IETF Specification**: [draft-sibiryakov-ztds-protocol-02](https://datatracker.ietf.org/doc/draft-sibiryakov-ztds-protocol/) — Revision 02 · Standards Track Individual Submission
> - **CERN / Zenodo Foundation**: [DOI 10.5281/zenodo.22058770](https://doi.org/10.5281/zenodo.22058770)
> - **Center for Open Science (OSF) Benchmark**: [DOI 10.17605/OSF.IO/5BYJF](https://doi.org/10.17605/OSF.IO/5BYJF)
> - **Law Archive Treatise**: [osf.io/preprints/lawarchive/4wc86/](https://osf.io/preprints/lawarchive/4wc86/)
> - **Patent Pending**: U.S. & International Patents Pending (Paris Convention / PCT Priority)

---

## Installation

```bash
npm install @privacyscrubber/sdk
```

---

## Quickstart

### 1. Transparent OpenAI Client Wrapper (1 Line of Code)

Zero changes to your prompt logic. Wrapping your OpenAI client intercepts outbound prompts in memory, replaces PII with tokens like `[NAME_1]`, and rehydrates the original data into the assistant's response:

```javascript
import OpenAI from 'openai';
import { wrapOpenAI } from '@privacyscrubber/sdk';

// Wrap your existing OpenAI client instance
const openai = wrapOpenAI(new OpenAI({ apiKey: process.env.OPENAI_API_KEY }));

// Outbound prompt is sanitized in local process memory before leaving your machine:
// "Contact [NAME_1] at [EMAIL_1] regarding invoice #99281."
const completion = await openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [
        { role: 'user', content: 'Contact Alice Smith at alice@acme.com regarding invoice #99281.' }
    ]
});

// Incoming LLM answer is automatically rehydrated with "Alice Smith (alice@acme.com)":
console.log(completion.choices[0].message.content);
```

#### 1b. Google Gemini SDK Wrapper (`wrapGemini` / `wrapGoogleGenAI`)

Supports both the official `@google/genai` SDK (`ai.models.generateContent`, `ai.models.generateContentStream`) and `@google/generative-ai` (`model.generateContent`, `getGenerativeModel`):

```javascript
import { GoogleGenAI } from '@google/genai';
import { wrapGemini } from '@privacyscrubber/sdk';

const ai = wrapGemini(new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY }), {
    profile: 'General'
});

const response = await ai.models.generateContent({
    model: 'gemini-2.5-flash',
    contents: 'Summarize onboarding notes for Sarah Connor (sarah.connor@cyberdyne.io).'
});

// Response .text and candidates[].content.parts[].text are automatically restored in local process memory:
console.log(response.text);
```

#### 1c. Universal HTTP & SSE `fetch` Interceptor (`createPrivacyFetch`)

Drop-in `fetch` wrapper for **OpenAI, Anthropic, OpenRouter, Groq, DeepSeek, Mistral, Together, Ollama**, or Cloudflare AI Gateway. Scrubs outbound JSON request payloads (`messages`, `prompt`, `input`, `system`, `contents`) in local process memory and transparently detokenizes both standard JSON responses and `text/event-stream` Server-Sent Events (SSE) streams:

```javascript
import OpenAI from 'openai';
import { createPrivacyFetch } from '@privacyscrubber/sdk';

const client = new OpenAI({
    baseURL: 'https://openrouter.ai/api/v1',
    apiKey: process.env.OPENROUTER_API_KEY,
    fetch: createPrivacyFetch({ profile: 'Dev', detectSecrets: true })
});
```

#### 1d. OpenAI Agents SDK Guardrails (`createOpenAIAgentGuardrails`)

Plug-and-play `inputGuardrail` and `outputGuardrail` descriptors compatible with `@openai/agents`, complete with optional `tripwireTriggered` enforcement for critical secrets or strict zero-PII boundaries:

```javascript
import { createOpenAIAgentGuardrails } from '@privacyscrubber/sdk';

const { inputGuardrail, outputGuardrail } = createOpenAIAgentGuardrails({
    profile: 'Dev',
    tripwireOnCritical: true // Triggers agent tripwire if raw keys/SSN are detected
});
```

---

### 2. Direct In-Memory Sanitization & Restoration

```javascript
import { sanitize, restore } from '@privacyscrubber/sdk';

const rawPrompt = "Hello, my name is John Doe and my phone is 555-0199.";

// 1. Sanitize text before sending to LLM
const { scrubbedText, tokenMap, telemetry, auditReceipt } = sanitize(rawPrompt);

console.log(scrubbedText);
// "Hello, my name is [NAME_1] and my phone is [PHONE_1]."

console.log(auditReceipt);
// > **PrivacyScrubber Audit Receipt**
// > * **Risk Level:** MODERATE EXPOSURE
// > * **Framework References (informational):** ZTDS Standard, GDPR (Art. 4), CCPA/CPRA, EU AI Act (Art. 50)
// > * **Items Hidden:** 2 (1 NAME, 1 PHONE)
// > * Star on GitHub: [moxno/privacyscrubber-mcp](https://github.com/moxno/privacyscrubber-mcp) | **7-Day B2B Trial:** `npx @privacyscrubber/sdk trial` | **SDK & Enterprise:** [privacyscrubber.com/pricing](https://privacyscrubber.com/pricing/?tier=sdk&utm_source=npm_sdk&utm_medium=audit_receipt)

// 2. Deterministically restore LLM response
const aiResponse = "I have queued an SMS notification for [NAME_1] at [PHONE_1].";
const { restoredText } = restore(aiResponse, tokenMap);

console.log(restoredText);
// "I have queued an SMS notification for John Doe at 555-0199."
```

#### Custom Rules (`customRules`), Domain Exclusions (`ignoreList`) & Profile Selection
You can pass `customRules` (for internal ERP/project formats) and `ignoreList` (to preserve domain-specific nouns or allowlisted identifiers in cleartext) into `sanitize()` across any profile (`'General'`, `'Manufacturing'`, `'Sales'`, `'Support'`, etc.):

```javascript
import { sanitize } from '@privacyscrubber/sdk';

const { scrubbedText, tokenMap } = sanitize(rawCrmPayload, {
    // Profile guidance:
    // - 'Manufacturing' (or 'Engineering'): masks shopfloor/plant IDs (e.g., "Linie 3", "Station 4", SAP order numbers) alongside general PII.
    // - 'Sales' / 'Support' / 'General': preserves production line numbers in cleartext while masking personal names, emails, phones, meeting links, and CRM identifiers.
    profile: 'Manufacturing',

    // Add custom regex or exact literal rules (works on all profiles):
    customRules: [
        { name: 'Internal Project Code', pattern: 'PRJ-\\d{4,6}', label: 'PROJECT' },
        { name: 'Custom Drawing ID', regex: /\bDRW-[A-Z0-9-]{5,12}\b/g, label: 'DRAWING' }
    ],

    // Exclude specific domain terms or false-positive nouns (case-insensitive; also prevents multi-word NAME matches containing these terms):
    ignoreList: ['Materialmangel', 'Störgrund', 'Prüfstand', 'Linie 3'],

    // Optional: Entity-type allowlist filter (e.g., ['NAME'] or ['PERSON'] to mask ONLY person names while keeping batch numbers, order IDs, and phone/date fields readable):
    // entities: ['NAME'],

    // Optional: Enable higher-recall person-name detection in free text:
    // highRecallNames: true
});
```

---

### 3. Vercel AI SDK Integration (`@privacyscrubber/sdk/vercel-ai`)

Dedicated zero-dependency submodule for Next.js App Router and Node.js applications built with the Vercel AI SDK (`ai` v4, v5, and v6 — compatible with `LanguageModelV1` `textDelta` as well as `LanguageModelV2`/`LanguageModelV3` `delta` and `reasoning-delta` streams, `result.content` arrays, and `tool-result` output sanitization):

```bash
npm install @privacyscrubber/sdk
```

#### 3a. Universal 1-Liner Model Wrapper (`streamText` & `generateText`)
```typescript
// app/api/chat/route.ts
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';
import { withPrivacyScrubber } from '@privacyscrubber/sdk/vercel-ai';

// Prompts are sanitized in local process memory (<1ms, 0 byte egress); stream deltas are de-tokenized on-the-fly
const safeModel = withPrivacyScrubber(openai('gpt-4o'), {
    profile: 'General', // or 'Financial', 'Medical', 'Dev'
    detectSecrets: true
});

export async function POST(req: Request) {
    const { messages } = await req.json();

    const result = streamText({
        model: safeModel,
        messages,
    });

    return result.toDataStreamResponse();
}
```

#### 3b. Native Vercel AI SDK Middleware (`wrapLanguageModel`)
```typescript
import { wrapLanguageModel } from 'ai';
import { openai } from '@ai-sdk/openai';
import { createPrivacyMiddleware } from '@privacyscrubber/sdk/vercel-ai';

const safeModel = wrapLanguageModel({
    model: openai('gpt-4o'),
    middleware: createPrivacyMiddleware({
        profile: 'Financial',
        detectSecrets: true,
        onSanitized: ({ type, tokenCount }) => {
            console.log(`[ZTDS] Inbound ${type} call sanitized: ${tokenCount} tokens masked in local process memory`);
        }
    })
});
```

#### 3c. Direct Web Stream Detokenization (`TransformStream`)
```typescript
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';
import { sanitizePrompt, createDetokenizerTransformStream } from '@privacyscrubber/sdk/vercel-ai';

export async function POST(req: Request) {
    const { prompt } = await req.json();

    // 1. Sanitize prompt in local process memory
    const { sanitizedPrompt, tokenMap } = sanitizePrompt(prompt);

    // 2. Call LLM with Zero Network Leakage (ZTDS™) sanitized prompt
    const result = streamText({
        model: openai('gpt-4o'),
        prompt: sanitizedPrompt,
    });

    // 3. Pipe textStream through the sliding-window detokenizer
    const detokenizedStream = result.textStream.pipeThrough(
        createDetokenizerTransformStream(tokenMap)
    );

    return new Response(detokenizedStream, {
        headers: { 'Content-Type': 'text/plain; charset=utf-8' }
    });
}
```

---

### 3b. Real-Time LLM Streaming De-tokenization (`wrapAiStream`, `createStreamTokenRestorer`, `createNodeStreamTokenRestorer`)

When LLMs stream responses via Server-Sent Events (SSE) or WebSockets, tokens can be split across arbitrary chunk boundaries (e.g. Chunk 1: `"Contact [EM"`, Chunk 2: `"AIL_1] at once"`). `StreamingDetokenizer` uses a sub-millisecond sliding window buffer to stitch and restore tokens on the fly without delaying stream output:

```typescript
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';
import { sanitize, wrapAiStream } from '@privacyscrubber/sdk';

export async function POST(req: Request) {
    const { prompt } = await req.json();

    // 1. Sanitize prompt in local process memory
    const { scrubbedText, tokenMap } = sanitize(prompt, { profile: 'General' });

    // 2. Stream from LLM
    const { textStream } = streamText({
        model: openai('gpt-4o'),
        prompt: scrubbedText,
    });

    // 3. Wrap stream — split tokens ([EM + AIL_1]) are rehydrated in real-time!
    const restoredStream = wrapAiStream(textStream, tokenMap);

    // 4. Return SSE stream to client with authentic values restored
    return new Response(restoredStream);
}
```

#### Transparent OpenAI Streaming (`wrapOpenAI` with `stream: true`):
```typescript
import OpenAI from 'openai';
import { wrapOpenAI } from '@privacyscrubber/sdk';

const client = wrapOpenAI(new OpenAI(), { profile: 'Dev' });

const stream = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [{ role: 'user', content: 'Debug AWS_KEY=AKIAIOSFODNN7EXAMPLE for user alice@acme.com' }],
    stream: true, // Transparent real-time chunk de-tokenization!
});

for await (const chunk of stream) {
    process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

#### Node.js Pipeline Streaming (`createNodeStreamTokenRestorer`):
```javascript
import { pipeline } from 'node:stream/promises';
import { createNodeStreamTokenRestorer } from '@privacyscrubber/sdk';

const restorer = createNodeStreamTokenRestorer(tokenMap);
await pipeline(readableLlmStream, restorer, clientResponseStream);
```

---

### 4. LangChain (LCEL Chains & `createDocumentTransformer`)

PrivacyScrubber provides dedicated higher-order components for both LCEL generation chains and RAG pre-ingestion document transformation:

#### 4a. RAG Document Ingestion Transformer (`createDocumentTransformer` / `createLangChainDocumentTransformer`)
Sanitizes `pageContent` and sensitive metadata keys across LangChain `Document` arrays prior to vector embedding. Automatically tracks session token mappings for downstream answer re-hydration. Zero network egress (`~0.62ms` p50 on 2 KB prompts / `~2.98ms` on 10 KB docs):

```typescript
import { createDocumentTransformer } from '@privacyscrubber/sdk';

const transformer = createDocumentTransformer({
    profile: 'General',
    sensitiveMetadataKeys: ['account_owner', 'submitter_email'],
    attachTelemetry: true,
    attachTokenMap: false // Avoid persisting token maps into vector storage
});

// Compatible with LangChain document pipelines
const rawDocs = [
    {
        pageContent: "Account Executive John Doe (john.doe@enterprise.com) closed deal for Acme Corp.",
        metadata: { docId: 'doc_101', account_owner: 'john.doe@enterprise.com' }
    }
];

// Transform documents before vector store ingestion
const sanitizedDocs = await transformer.transformDocuments(rawDocs);
// or: const sanitizedDocs = await transformer.invoke(rawDocs);

// After LLM generates an answer from retrieved sanitized documents, re-hydrate in memory:
const { restoredText } = transformer.restore(rawLlmAnswer);
```
> Complete runnable recipe: [`npm-sdk/examples/langchain-rag.js`](./examples/langchain-rag.js).

#### 4b. Composable LCEL Generation Chains & Middleware
```typescript
import { ChatOpenAI } from '@langchain/openai';
import { createLangChainTransform, PrivacyScrubberEngine } from '@privacyscrubber/sdk';

// Option A: 1-line middleware helper
const transform = createLangChainTransform({ profile: 'Medical' });
const { scrubbedText, tokenMap } = transform.preprocess("Patient John Doe MRN-99120 prescribed Lipitor.");
// ... invoke LLM with scrubbedText ...
const { restoredText: restoredOutput } = transform.postprocess(llmOutput, tokenMap);

// Option B: Composable LCEL Runnable chain
const engine = new PrivacyScrubberEngine({ defaultProfile: 'Dev' });
const model = new ChatOpenAI({ model: 'gpt-4o', temperature: 0 });

const secureChain = async (rawQuestion: string) => {
    const { scrubbedText, tokenMap } = engine.sanitize(rawQuestion);
    const response = await model.invoke(scrubbedText);
    return engine.restore(response.content as string, tokenMap);
};

const result = await secureChain("Debug AWS_KEY=AKIAIOSFODNN7EXAMPLE for user alice@acme.com");
```

---

### 5. LlamaIndex.TS (RAG Node Transform & `createLlamaIndexTransform`)

Prevent irreversible PII poisoning in vector stores and comply with GDPR Article 17 (Right to be Forgotten) by transforming documents and nodes prior to indexing:

#### 5a. Native Node Transform (`createLlamaIndexTransform`)
Transforms `TextNode` and `Document` objects with seamless support for `.text`, getter/setter patterns (`getContent()` / `setContent()`), and metadata tagging:

```typescript
import { createLlamaIndexTransform } from '@privacyscrubber/sdk';

const transform = createLlamaIndexTransform({
    profile: 'General'
});

// Transform single node or array of nodes/documents
const sanitizedNodes = transform.transform([
    {
        text: "Patient Alice Brown (555-839-2001, alice.brown@health-secure.org) visited Cardiology.",
        metadata: { doc_id: 'ehr_84920' }
    }
]);

// After LlamaIndex synthesizer returns an answer, re-hydrate in memory:
const { restoredText } = transform.restore(synthesizedAnswer);
```
> Complete runnable recipe: [`npm-sdk/examples/llamaindex-rag.js`](./examples/llamaindex-rag.js).

#### 5b. Functional Document Pre-Ingestion Mapping
```typescript
import { Document } from 'llamaindex';
import { sanitize } from '@privacyscrubber/sdk';

export function sanitizeDocumentsForIndex(docs: Document[]): Document[] {
    return docs.map(doc => {
        const { scrubbedText, telemetry } = sanitize(doc.text, {
            profile: 'Medical', // Masks 18 HIPAA identifiers
            detectSecrets: true
        });
        
        return new Document({
            text: scrubbedText,
            metadata: {
                ...doc.metadata,
                psRiskLevel: telemetry.riskLevel,
                psCompliant: telemetry.frameworksList.join(',')
            }
        });
    });
}
```

---

### 6. Universal Vector Database Ingestion Guard (`createVectorIngestionGuard`)

Storing raw PII inside vector embeddings (Chroma, Pinecone, Qdrant, Weaviate, Milvus, pgvector) is irreversible and creates severe compliance liability. `createVectorIngestionGuard` provides columnar batch sanitization, query token alignment, and transparent vector store proxy wrapping:

```typescript
import { createVectorIngestionGuard } from '@privacyscrubber/sdk';

const guard = createVectorIngestionGuard({
    profile: 'General',
    sensitiveMetadataKeys: ['contractor_email', 'billing_contact']
});

// 1. Chroma Columnar Ingestion ({ ids, documents, metadatas })
const cleanChromaBatch = guard.sanitizeRecords({
    ids: ['doc-1', 'doc-2'],
    documents: [
        "Audit for Michael Scott (mscott@dundermifflin.com), SSN 000-44-5555.",
        "Branch notes for Jim Halpert (jhalpert@dundermifflin.com)."
    ],
    metadatas: [
        { branch: "Scranton", contractor_email: "temp@auditor.com" },
        { branch: "Scranton" }
    ]
});

// 2. Pinecone / Qdrant Record Array Ingestion
const cleanRecords = guard.sanitizeRecords([
    {
        id: 'vec-1',
        text: "Employee Pam Beesly: pamb@office.com, phone 555-432-1098",
        metadata: { role: "Office Admin" }
    },
    {
        id: 'vec-2',
        payload: {
            text: "Escalation for Dwight Schrute (dschrute@schrutefarms.com)",
            region: "PA"
        }
    }
]);

// 3. Search Query Token Alignment
// Aligns user search query terms to identical ZTDS tokens in the vector space
const { query: alignedQuery } = guard.sanitizeQuery("Find agreements for mscott@dundermifflin.com");

// 4. Transparent Vector Store Proxy Wrapping
// Intercepts addDocuments/upsert and similaritySearch/query automatically
const guardedStore = guard.wrapVectorStore(nativeVectorStore);
await guardedStore.addDocuments(rawDocs); // writes sanitized tokens only
const results = await guardedStore.similaritySearch("mscott@dundermifflin.com"); // re-hydrates in local process memory
```
> Complete runnable recipe: [`npm-sdk/examples/vector-guard-rag.js`](./examples/vector-guard-rag.js).

---

### 7. Stateful Multi-Turn Agent Engine (`PrivacyScrubberEngine`)

Maintain token bindings across multi-step autonomous agent loops (LangChain, AutoGen, CrewAI):

```javascript
import { PrivacyScrubberEngine } from '@privacyscrubber/sdk';

const engine = new PrivacyScrubberEngine({ defaultProfile: 'Dev' });

// Turn 1: Assigns [NAME_1] to John Doe
const turn1 = engine.sanitize("John Doe initiated deployment on prod.");

// Turn 2: Engine remembers [NAME_1] is John Doe across the entire thread
const turn2 = engine.sanitize("Review logs for John Doe.");
// Result: "Review logs for [NAME_1]." (Token numbering is consistently preserved!)

// Restore full thread context
const restored = engine.restore(agentOutputText);
```

---

### 8. High-Throughput Stream Sanitization (`createSanitizeStream`)

Sanitize massive log files, database dumps, and SSE payloads on-the-fly with <1MB heap memory. Automatically handles split chunk boundaries:

```javascript
import fs from 'node:fs';
import { createSanitizeStream } from '@privacyscrubber/sdk';

const sanitizeStream = createSanitizeStream({
    profile: 'Dev',
    detectSecrets: true
});

fs.createReadStream('prod-debug.log')
    .pipe(sanitizeStream)
    .pipe(fs.createWriteStream('sanitized-debug.log'));

sanitizeStream.on('finish', () => {
    console.log(`Masked ${sanitizeStream.getTokenCount()} sensitive tokens in stream.`);
});
```

---

### 9. AI Agent Guard & Function Calling (`createGuardedTools`, `applyPatch`)

Equip autonomous agents (Cursor, Vercel AI SDK, OpenAI, LangChain) with safe tools that intercept secrets and restore authentic data on disk:

```javascript
import { PrivacyScrubberEngine, createGuardedTools, applyPatch } from '@privacyscrubber/sdk';

const engine = new PrivacyScrubberEngine({ defaultProfile: 'Dev' });
const { guardExec, guardReadFile, guardApplyPatch, guardGitDiff } = createGuardedTools(engine, {
    cwd: process.cwd()
});

// 1. Agent runs commands safely: stdout PII is masked in local process memory before LLM sees it
const execResult = await guardExec.execute({ command: 'npm test', timeoutMs: 15000 });

// 2. Agent reads config safely: live secrets masked as [API_KEY_1]
const readResult = await guardReadFile.execute({ filePath: '.env' });

// 3. Agent modifies code: authentic secrets are restored to disk automatically
const patchResult = await guardApplyPatch.execute({
    filePath: '.env',
    content: readResult.content.replace('PORT=3000', 'PORT=8080')
});
// Automatically creates .env.bak before patching!
```

---

### 10. Automated PR Security Verification Stamp (CI/CD)

Enforce zero plaintext PII and credential leaks in your CI/CD pipeline (GitHub Actions, GitLab CI, Jenkins) before pull requests are merged into production.

```bash
# Verify prompt templates or log exports in CI
npx @privacyscrubber/sdk --verify-ci prompts/user-context.txt

# Or pipe output directly from your test suite / build stream
cat test-output.log | npx @privacyscrubber/sdk --verify-ci
```

When verified, the SDK generates a deterministic Zero-Trust Audit Receipt for PR comments:

```markdown
> **Verified by PrivacyScrubber (ZTDS Standard)**
> * **Status:** PASSED · 0 PII / 0 Secrets detected in prompt pipeline
> * **Execution:** Local Process Memory (<1ms) · 0 Network Egress Bytes
> * **Audit Hash:** `8f4b1e...c902` (Zero-Trust Verified)
```

Programmatic CI assertion in Node.js test suites (Jest, Vitest, Node Test Runner):

```javascript
import { sanitize } from '@privacyscrubber/sdk';
import assert from 'node:assert';

test('pipeline prompt does not leak PII to third-party LLM', () => {
    const prompt = buildUserPrompt(mockUserData);
    const { scrubbedText, telemetry } = sanitize(prompt, { detectSecrets: true });
    
    // Assert zero unmasked secrets and zero unmasked PII
    assert.strictEqual(telemetry.riskLevel, 'CLEAN (ZERO PII)');
    assert.ok(!scrubbedText.includes(mockUserData.email));
    assert.ok(!scrubbedText.includes(mockUserData.apiKey));
});
```

---

### 11. Git Pre-Commit Leak Shield (Prevent Secret & PII Commits)

Prevent developers and automated scripts from accidentally committing credentials, API keys, database URIs, or PII into git repositories with a single command:

```bash
# 1-Click install Zero-Trust pre-commit hook into .git/hooks/pre-commit:
npx @privacyscrubber/sdk hook install
# or using binary alias:
npx ps-git-guard install

# Standalone scan of staged changes anytime without committing:
npx ps-git-guard
# or:
npx @privacyscrubber/sdk ps-git-guard

# Remove hook when no longer needed:
npx ps-git-guard uninstall
```

When installed, `git commit` automatically scans staged changes in <5ms. If secrets or PII are found, the commit is blocked with an actionable remediation banner:

```text
╔══════════════════════════════════════════════════════════════════════════════╗
║  [BLOCKED] PrivacyScrubber Git Shield — Unmasked Secrets / PII Found         ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  Commit stopped: found 2 exposed item(s) in staged changes.                  ║
║  Types found : AWS_KEY, OPENAI_KEY                                           ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

### 12. Python, CrewAI & AutoGen Interop (Zero-Dependency HTTP Sidecar)

Running a Python agent fleet (CrewAI, LangGraph, AutoGen)? You can run `@privacyscrubber/sdk` as an air-gapped local sidecar daemon with sub-millisecond in-memory execution and zero cloud hops:

```bash
# Start local sidecar daemon (in local process memory, Zero Network & Cloud Leakage):
npx @privacyscrubber/sdk sidecar --port 3100
```

```python
# In your Python CrewAI / LangGraph Agent tool:
import requests

class PrivacyScrubberTool:
    def sanitize(self, raw_prompt: str) -> tuple[str, dict]:
        res = requests.post("http://127.0.0.1:3100/sanitize", json={
            "text": raw_prompt,
            "profile": "Dev"
        }).json()
        return res["scrubbedText"], res["tokenMap"]

    def restore(self, agent_response: str, token_map: dict) -> str:
        res = requests.post("http://127.0.0.1:3100/v1/unscrub", json={
            "text": agent_response,
            "tokenMap": token_map
        }).json()
        return res["restoredText"]
```

---

### 13. Client-Side Website Form Interceptor (`@privacyscrubber/sdk/browser`)

Intercept customer support forms, loan applications, and lead generation inputs inside the browser DOM before network transmission. Dispatches safe surrogate tokens to public CRMs (Zendesk, HubSpot) or LLMs while isolating the encrypted `tokenMap` in your private database:

```html
<script type="module">
  import { sanitize } from '@privacyscrubber/sdk/browser';

  document.querySelector('#support-form').addEventListener('submit', async (e) => {
    e.preventDefault();
    const textarea = e.target.querySelector('textarea');

    // 1. Sanitize in local browser memory (<1ms)
    const { scrubbedText, tokenMap } = sanitize(textarea.value, { profile: 'Support' });

    // 2. Transmit sanitized prompt to public CRM / AI (Zero Network & Cloud Leakage)
    await fetch('/api/tickets', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ message: scrubbedText, tokenMap })
    });
  });
</script>
```

---

## DevOps Secrets & Credentials Detection

Auto-detect and hide infrastructure keys alongside personal details:

```javascript
import { sanitize } from '@privacyscrubber/sdk';

const devLog = `
AWS_KEY=AKIAIOSFODNN7EXAMPLE
JWT=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.e30.t-IDcSemACt8x4iTMCda8Yhe3iZaWbvV5XKSTbuAn0M
DB_URI=postgres://admin:secret123@db.internal:5432/prod
`;

const result = sanitize(devLog, { profile: 'Dev', detectSecrets: true });
console.log(result.scrubbedText);
// AWS_KEY=[AWS_KEY_1]
// JWT=[JWT_TOKEN_1]
// DB_URI=[DB_URI_1]
```

---

## Enterprise Audit Pack & Operations (v2.5.12)

All runtime auditing, telemetry, and verification stay 100% local (0 bytes external egress, mode `0600`):

### CLI Diagnostics, Local ROI Stats & Offline Key Store
```bash
npx @privacyscrubber/sdk doctor                  # 6 zero-network checks (--json supported)
npx @privacyscrubber/sdk status                  # Active tier, quota & local ROI stats (--json supported)
npx @privacyscrubber/sdk activate <YOUR_KEY>     # Save to ~/.privacyscrubber/license (0600, hot-reloads)
npx @privacyscrubber/sdk bench --payload 4096 --iters 50
npx @privacyscrubber/sdk sidecar --port 3100 --auth-token "$TOK" --audit-log ./audit.jsonl --audit-format jsonl
```
Sidecar exposes `POST /v1/scrub`, `POST /v1/unscrub`, `POST /v1/reset`, `GET /v1/health` (with `stats`), and Prometheus `GET /v1/metrics` (`ztds_requests_total`, `ztds_tokens_masked_total`, `ztds_entities_masked_total`, `ztds_scrub_duration_ms_bucket`, `ztds_quota_rejections_total`, Free-quota gauges).

### Tamper-Evident Hash-Chain Audit Logger & OTel Metrics Hook
```javascript
import { createAuditLogger, verifyAuditChain, wrapOpenAI, generateAuditReport } from '@privacyscrubber/sdk';

const auditLogger = createAuditLogger({
  format: 'jsonl',                  // 'jsonl' | 'json' | 'cef' | 'syslog'
  destination: './ztds-audit.jsonl',
  hashChain: true,                  // SHA-256 chain_seq / prev_hash / entry_hash
  maxFileBytes: 5 * 1024 * 1024     // Auto-rotates to .1 (new file starts cleanly from genesis)
});

const openai = wrapOpenAI(client, {
  profile: 'Dev',
  auditLogger,
  onMetrics: (evt) => span.setAttributes(evt.otelAttributes) // zero-PII OTel attributes
});

const check = auditLogger.verifyChain();          // { valid: true, checked: N, brokenAt: null }
const report = generateAuditReport(tokenMap, { format: 'json', outputText: scrubbedText }); // real output_sha256
```
Programmatic local telemetry helpers: `readSdkLocalTelemetry()`, `flushSdkLocalTelemetry()`, `resetSdkLocalTelemetry()`.

---

## Micro-Benchmarks & Performance SLA Verification

Run the built-in synthetic benchmark directly from the installed CLI:

```bash
npx @privacyscrubber/sdk bench --payload 4096 --iters 50
```

### Empirical SLA Verification Matrix (Apple Silicon / Node.js)

| Workload | Payload | Entities | Sanitize (p50) | Sanitize (p99) | Restore (p50) | Throughput | Target SLA | ZTDS SLA Status | Fidelity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Interactive LLM Prompt** | 2 KB | 11 | **0.62 ms** | 1.38 ms | **0.06 ms** | **3.0 MB/s** | < 1.0 ms | **PASSED** | 100% exact match |
| **Enterprise Support Ticket** | 10 KB | 34 | **2.98 ms** | 4.88 ms | **0.30 ms** | **3.2 MB/s** | < 5.0 ms | **PASSED** | 100% exact match |
| **RAG Knowledge Retrieval Chunk** | 50 KB | 142 | **13.66 ms** | 18.59 ms | **1.47 ms** | **3.5 MB/s** | < 25.0 ms | **PASSED** | 100% exact match |
| **Batch Multi-Page Document** | 250 KB | 650 | **86.78 ms** | 92.46 ms | **8.13 ms** | **2.8 MB/s** | < 150.0 ms | **PASSED** | 100% exact match |

*Note: Benchmarks reflect deterministic in-memory execution in local V8 process memory with zero outbound network calls, zero file I/O, and zero third-party dependencies.*

---

## Licensing & Commercial Tiers

PrivacyScrubber works free out-of-the-box with standard developer limits:
- **Free Tier ($0)**: Up to 25 masking calls/day (15,000 characters per request for General profile; 2,000 characters free quota for 29 specialized industry profiles). Built-in quota for local dev and CI testing without credit card or sign-up.
- **7-Day Evaluation Trial (`EVAL`)**: 250 masking calls/day across all 30 industry profiles via `npx @privacyscrubber/sdk trial`.
- **PRO ($15/mo or $110 Lifetime)** & **TEAMS ($99/mo flat)**: Unlimited Web App, Chrome Extension, and personal IDE **MCP Server** human seats across all 30 industry profiles (General + 29 specialized). Backend `@privacyscrubber/sdk` calls deterministically reject `PRO`/`TEAMS` seat keys with `LICENSE_TIER_MISMATCH`.
- **Developer SDK License ($299/mo or $2,990/yr)**: Unlimited character throughput across all 30 industry profiles (General + 29 specialized), unrestricted RAG & microservice batch pipelines, zero quota limits.

### Developer SDK vs. PII MCP Server

| Workload | Package | Docs & Licensing |
| :--- | :--- | :--- |
| Server-side Node.js/TypeScript, Next.js APIs, RAG pipelines, OpenAI Agents SDK, Vercel AI SDK (`ai` v5–v7), CI/CD, Python/Go Unix-socket sidecar (`--socket`, `--auth-token`) | **`@privacyscrubber/sdk`** | [privacyscrubber.com/sdk/](https://privacyscrubber.com/sdk/) · `$299/mo` or `$2,990/yr` (unlimited nodes) |
| AI IDEs & Coding Agents (Claude Code, Cursor, Claude Desktop, Google Antigravity, Windsurf, Codex CLI, Gemini CLI, OpenCode) | **`@privacyscrubber/mcp-server`** | [privacyscrubber.com/pii-mcp/](https://privacyscrubber.com/pii-mcp/) · Free (`25/day`), `PRO` (`$15/mo`), `TEAMS` (`$99/mo` flat) |

### Automatic Profile Detection (`profile: 'auto'`) & Hardened Unix-Socket Sidecar

```typescript
import { sanitize, detectProfile } from '@privacyscrubber/sdk';
const detected = detectProfile(incomingText); // picks best match across 30 industry profiles
const { scrubbedText, tokenMap } = sanitize(incomingText, { profile: 'auto' });
```

```bash
# Hardened Unix-socket sidecar (0600 permissions) for Python / Go workers:
npx @privacyscrubber/sdk sidecar --socket /tmp/ps-ztds.sock --auth-token "$PS_LOCAL_TOKEN"
```

### 7-Day Instant Evaluation Trial
Evaluating in enterprise staging, ETL test environments, or PoC benchmarks? Activate an instant 7-day cryptographic Developer SDK evaluation trial:
```bash
npx @privacyscrubber/sdk trial
```

### Activating Your Commercial License

Save your key locally (mode `0600`, hot-reloads without restart) or set `PRIVACYSCRUBBER_KEY`:

```bash
npx -y @privacyscrubber/sdk activate "ZTDS-LIC-v2.<payload>.<signature>"
# Or via env: export PRIVACYSCRUBBER_KEY="ZTDS-LIC-v2.<payload>.<signature>"
```

```javascript
import { sanitize, validateLicense } from '@privacyscrubber/sdk';

// Check license status programmatically
const license = validateLicense(process.env.PRIVACYSCRUBBER_KEY);
console.log(`Active Tier: ${license.tier}, Valid: ${license.valid}`);

// Unlimited throughput is automatically enabled across all profiles
const result = sanitize(largeTextPayload, {
    profile: 'Medical'
});
```

To acquire a commercial Developer SDK license:  
[PrivacyScrubber Developer Licensing](https://privacyscrubber.com/pricing/?utm_source=npm_sdk&utm_medium=readme&utm_campaign=dev_upsell)

---

## Compliance & Regulatory Alignment (Technical Safe Harbor)

- **GDPR (Art. 4, 25 & 32)**: Technical risk minimization for direct and indirect personal identifiers in local memory.
- **HIPAA (§ 164.514 Safe Harbor)**: Targets 18 Protected Health Information (PHI) identifiers locally before AI processing.
- **PCI-DSS v4.0**: Cardholder numbers (PAN), CVVs, and financial routing identifiers.
- **SOC 2 Type II / ISO 27001 (A.8.11)**: In-memory data masking and credential isolation.
- **NIST SP 800-53**: Automated secrets and cryptographic key protection.

---

## PrivacyScrubber Ecosystem

- **Web App**: [https://privacyscrubber.com](https://privacyscrubber.com)
- **MCP Server**: [@privacyscrubber/mcp-server](https://www.npmjs.com/package/@privacyscrubber/mcp-server)
- **Chrome Extension**: [Chrome Web Store](https://chromewebstore.google.com/detail/privacyscrubber-%E2%80%94-zero-tr/pimoejgefeilajmmbpghifdmhdlkgjol)
- **Developer SDK Specs**: [https://privacyscrubber.com/sdk/](https://privacyscrubber.com/sdk/)
- **Integration Cookbooks**: [https://privacyscrubber.com/solutions/dev/](https://privacyscrubber.com/solutions/dev/)
- **GitHub Repository**: [moxno/privacyscrubber-sdk](https://github.com/moxno/privacyscrubber-sdk)
- **DLP Latency Benchmark**: [https://privacyscrubber.com/dlp-speed-test/](https://privacyscrubber.com/dlp-speed-test/)

---

## License & Intellectual Property

Dual Community & Commercial License © 2026 Ilya Sibiryakov (BrandMeWeb). Free tier includes local-memory General baseline (15,000 chars) and 2,000-char vertical evaluation (25 masking calls/day); commercial production usage without quota limits requires an active Developer SDK (`$299/mo` or `$2,990/yr`) or Enterprise license (see [LICENSE.md](./LICENSE.md)).

ZTDS™ protocol is **Patent Pending** (U.S. & International, Paris Convention priority) — see [privacyscrubber.com/patents/](https://privacyscrubber.com/patents/) and IETF [`draft-sibiryakov-ztds-protocol-02`](https://datatracker.ietf.org/doc/draft-sibiryakov-ztds-protocol/).

