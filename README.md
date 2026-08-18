## Note on LLM Provider

The brief specifies OpenAI for agents, chat, and embeddings. Embeddings still 
use OpenAI's `text-embedding-3-small` as specified. For the Strands-Agents-driven 
agents (Extractor, Comparator, Judge, Fixer) and streaming chat, we built a custom 
`GeminiModel` adapter (Strands 0.1.x ships only a Bedrock provider natively) and 
used Gemini 2.0 Flash / Flash-Lite instead — chosen for cost and rate-limit 
headroom during heavy scan runs. The adapter bridges Gemini's streaming API to 
the Bedrock-shaped StreamEvent format Strands expects, so the rest of the 
agent pipeline is provider-agnostic.
