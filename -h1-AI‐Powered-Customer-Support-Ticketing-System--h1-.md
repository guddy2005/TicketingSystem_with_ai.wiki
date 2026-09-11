
<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Overview</h2><p>The <strong>AI-Powered Customer Support Ticketing System</strong> is a backend system built with <strong>Python, FastAPI, MySQL, SQLAlchemy, and AI-based retrieval</strong>.</p><p>The main purpose of the system is to help support teams find solutions to new customer problems by searching through previously resolved or closed support tickets.</p><p>Instead of creating a completely new solution every time a customer raises an issue, the system uses historical support tickets as a knowledge base.</p><p>Each historical ticket is treated as a knowledge unit:</p><pre><code class="language-text">Problem + Solution
</code></pre><p>When a new ticket arrives, the system searches historical tickets and identifies solutions that may be applicable to the new problem.</p><hr><h1>Main Objective</h1><p>The system should answer:</p><blockquote><p><strong>"Has this customer problem already been solved before, and can that previous solution be safely applied to this new ticket?"</strong></p></blockquote><p>The system should prefer:</p><pre><code class="language-text">Correct historical solution
        ↓
No applicable solution
</code></pre><p>rather than:</p><pre><code class="language-text">Wrong historical solution
</code></pre><p>The AI must <strong>not invent a solution</strong> when no applicable historical solution exists.</p><hr><h1>High-Level Architecture</h1><pre><code class="language-text">                    New Customer Ticket
                           │
                           ▼
                    ┌──────────────┐
                    │   FastAPI    │
                    │   Backend    │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │    MySQL     │
                    │   Tickets    │
                    └──────┬───────┘
                           │
                           ▼
              Historical Ticket Retrieval
                           │
                 ┌─────────┴─────────┐
                 ▼                   ▼
          Lexical / BM25       Semantic Search
                 │                   │
                 └─────────┬─────────┘
                           ▼
                    Candidate Tickets
                           │
                           ▼
                          RAG
                           │
                           ▼
                    Ollama / Local LLM
                           │
                           ▼
              Contextual Applicability Check
                           │
                  ┌────────┴────────┐
                  ▼                 ▼
             APPLICABLE        NOT_APPLICABLE
                  │
                  ▼
             Rank Results
                  │
                  ▼
              Top 5 Solutions
</code></pre><hr><h1>Core Workflow</h1><h2>1. New Ticket Arrives</h2><p>A customer submits a support ticket.</p><p>Example:</p><pre><code class="language-json">{
  "customer_name": "Rahul",
  "customer_email": "rahul@example.com",
  "subject": "Payment failed",
  "problem": "My payment is failing every time I try to complete the transaction."
}
</code></pre><p>The backend receives and stores the ticket.</p><hr><h2>2. Ticket Becomes the Search Input</h2><p>The production workflow is <strong>ticket-based</strong>, not manual-query-based.</p><p>The backend internally uses:</p><pre><code class="language-python">ticket.subject
ticket.problem
</code></pre><p>as the input for historical retrieval.</p><p>The customer/support agent does not need to manually provide a search query.</p><p>A separate search endpoint can still exist for development and debugging.</p><hr><h1>3. Historical Ticket Retrieval</h1><p>The system searches historical tickets that have already been resolved or closed.</p><p>Eligible historical tickets:</p><pre><code class="language-text">resolved
closed
</code></pre><p>Each historical ticket contains:</p><pre><code class="language-text">Subject
Problem
Solution
</code></pre><p>These three fields are considered together when determining relevance.</p><hr><h1>4. Lexical Search</h1><p>The first retrieval layer uses traditional text relevance techniques.</p><p>The current scoring system considers multiple fields:</p>
Field | Importance
-- | --
Problem | High
Subject | Medium
Solution | Medium

<p>The scorer also considers:</p><ul><li><p>BM25-style relevance</p></li><li><p>Term frequency</p></li><li><p>Phrase matching</p></li><li><p>Technical terms</p></li><li><p>Fuzzy matching</p></li><li><p>Field-specific weighting</p></li><li><p>Relevance normalization</p></li></ul><p>The purpose of lexical retrieval is to find historical tickets containing useful textual evidence.</p><hr><h1>5. Semantic Search</h1><p>Lexical search alone may fail when the new ticket uses different wording from the historical ticket.</p><p>For example:</p><pre><code class="language-text">New ticket:
"Unable to complete transaction"

Historical ticket:
"Payment keeps getting rejected"
</code></pre><p>The words are different, but the underlying issue may be similar.</p><p>Semantic retrieval helps identify this type of relationship by comparing the meaning of the ticket content rather than only matching exact words.</p><p>The semantic layer is intended to work alongside lexical retrieval rather than replacing it.</p><hr><h1>6. Candidate Pool</h1><p>The retrieval stage should prioritize <strong>recall</strong>.</p><p>Instead of immediately selecting only a few tickets, multiple retrieval methods can produce candidates.</p><pre><code class="language-text">BM25 candidates
       +
Semantic candidates
       +
Phrase / exact matches
       ↓
Merge
       ↓
Remove duplicates
       ↓
Candidate pool
</code></pre><p>This reduces the chance that the correct historical ticket is missed because of different wording.</p><hr><h1>7. RAG</h1><p>RAG stands for:</p><p><strong>Retrieval-Augmented Generation</strong></p><p>In this system, RAG is used to provide the AI model with relevant historical knowledge retrieved from the ticket database.</p><p>The important knowledge unit is:</p><pre><code class="language-text">Historical Problem
+
Historical Solution
</code></pre><p>The LLM should reason only over the retrieved historical information.</p><p>The purpose of RAG here is <strong>grounding</strong>, not free-form solution generation.</p><hr><h1>8. Ollama / Contextual AI</h1><p>After retrieval, the candidates are evaluated by the local Ollama model.</p><p>The model receives:</p><pre><code class="language-text">New Ticket Problem

+

Historical Ticket Problem

+

Historical Ticket Solution
</code></pre><p>It determines whether the historical solution is actually applicable.</p><p>Example:</p><pre><code class="language-json">{
  "ticket_id": 101,
  "problem_similarity": 95,
  "solution_applicability": 93,
  "confidence": 94,
  "decision": "AP
</code></pre></body></html><!--EndFragment-->
</body>
</html>