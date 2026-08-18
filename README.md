## Note on LLM Provider

The brief specifies OpenAI for agents, chat, and embeddings. Embeddings still 
use OpenAI's `text-embedding-3-small` as specified. For the agent pipeline 
(Extractor, Comparator, Judge, Fixer) and streaming chat, we call Gemini 
2.0 Flash / Flash-Lite directly rather than through the Strands Agents SDK — 
chosen for cost and rate-limit headroom during heavy scan runs. Strands-based 
tool/agent definitions exist in `apps/agents/definitions.py` as reference 
code following the brief's Extractor/Comparator/Judge/Fixer structure, but 
are not wired into the live pipeline (see Known Limitations above); this 
was a scope trade-off made to hit the submission deadline.
