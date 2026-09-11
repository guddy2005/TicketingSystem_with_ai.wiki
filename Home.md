<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AI-Powered Customer Support Ticketing System</h1><h2>Overview</h2><p>The <strong>AI-Powered Customer Support Ticketing System</strong> is a backend system built with <strong>Python, FastAPI, MySQL, SQLAlchemy, and AI-based retrieval</strong>.</p><p>The main purpose of the system is to help support teams find solutions to new customer problems by searching through previously resolved or closed support tickets.</p><p>Instead of creating a completely new solution every time a customer raises an issue, the system uses historical support tickets as a knowledge base.</p><p>Each historical ticket is treated as a knowledge unit:</p><pre><code class="language-text">Problem + Solution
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

<hr><h1>Running the Application</h1><p>Install dependencies:</p><pre><code class="language-bash">pip install -r requirements.txt
</code></pre><p>Run database migrations:</p><pre><code class="language-bash">alembic upgrade head
</code></pre><p>Start the FastAPI server:</p><pre><code class="language-bash">uvicorn app.main:app --reload
</code></pre><p>The API documentation is available through:</p><pre><code class="language-text">/docs
</code></pre><p>For example:</p><pre><code class="language-text">http://127.0.0.1:8000/docs
</code></pre><hr><h1>Example End-to-End Scenario</h1><h3>New ticket</h3><pre><code class="language-text">Subject:
Payment failed

Problem:
Customer cannot complete payment because the transaction keeps failing.
</code></pre><h3>Retrieval</h3><p>The system searches historical tickets and may find:</p><pre><code class="language-text">Historical Ticket #101

Problem:
Customer payment transaction is failing.

Solution:
Reset payment gateway session and retry transaction.
</code></pre><h3>Contextual evaluation</h3><p>Ollama evaluates:</p><pre><code class="language-text">Problem similarity: 95%
Solution applicability: 93%
Confidence: 94%
Decision: APPLICABLE
</code></pre><h3>Final result</h3><p>The historical solution is returned:</p><pre><code class="language-text">Reset payment gateway session and retry transaction.
</code></pre><p>The system does <strong>not</strong> generate a new payment solution.</p><hr><h1>Design Principle</h1><p>The system follows a simple principle:</p><pre><code class="language-text">Retrieve broadly
      ↓
Evaluate carefully
      ↓
Return only applicable solutions
      ↓
Otherwise return no solution
</code></pre><p>The retrieval system is responsible for finding possible historical knowledge.</p><p>The contextual AI is responsible for determining whether that knowledge is actually applicable.</p><p>The historical database remains the source of truth for the final solution.</p><hr><h1>Future Improvements</h1><p>Potential future improvements include:</p><ul><li><p>Better semantic retrieval</p></li><li><p>Better embedding models</p></li><li><p>Retrieval evaluation datasets</p></li><li><p>Precision/recall measurement</p></li><li><p>Human feedback on AI decisions</p></li><li><p>Solution approval workflow</p></li><li><p>Direct Send / Modify &amp; Send workflow</p></li><li><p>Monitoring and logging</p></li><li><p>Search quality evaluation</p></li><li><p>Continuous knowledge-base updates from newly resolved tickets</p></li><li><p>Automated evaluation of retrieval accuracy</p></li></ul><hr><h1>Project Goal</h1><p>The long-term goal is to build an intelligent customer-support assistant that can:</p><pre><code class="language-text">Receive Ticket
      ↓
Understand the Problem
      ↓
Find Similar Historical Cases
      ↓
Retrieve Their Solutions
      ↓
Check Whether the Solution Applies
      ↓
Return the Best Verified Historical Solution
</code></pre><p>If no trustworthy historical solution exists:</p><pre><code class="language-text">NO APPLICABLE SOLUTION FOUND
</code></pre><p>The system therefore focuses on <strong>grounded, reusable customer-support knowledge rather than hallucinated answers</strong>.</p></body></html><!--EndFragment-->
</body>
</html>