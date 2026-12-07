# Structure-Aware Trusted Retrieval for AI Agents

Scope: the idea, and the implementation up to the MCP server.
Writing style: Simplified Technical English (approximately 80% conformant).

---

## 1. Idea

### 1.1 Problem

An AI agent reads the text that a retrieval system gives to it.

This text can cause two problems:

- The text can contain an attack. For example, an attacker can put an instruction for the AI in a document.
- The answer can be missing from the documents. The system then gives the best match, and the match is wrong.

A normal retrieval system cuts a document into flat chunks. A chunk does not know its place in the document. This makes both problems hard to find.

### 1.2 Core idea

A document has a structure. It has chapters, sections, and subsections. Each heading makes a promise about the text under it.

The system uses this structure for two jobs:

1. **Trust label.** The system checks each section against its heading, its parent section, and its sibling sections. A section that does not match gets a lower trust label.
2. **Coverage report.** When the agent asks a question, the system goes down the structure and removes sections that do not match. If no section answers the question, the system returns a list of the sections it checked. The agent can then say "not found" with evidence.

### 1.3 Goal

Give an AI agent a retrieval tool that:

- lets the agent move through the document structure
- gives a trust label with each section
- gives a source reference with each text part
- tells the agent when the answer is not in the documents

### 1.4 Limits

- The method needs documents with headings. A document with no structure is outside the first version.
- A section that is on topic for its heading can still contain an attack. The trust label can miss this attack.
- A coverage report is evidence. It is not proof. If a summary is poor, the system can remove a section that holds the answer.

---

## 2. System overview

The system has six parts:

| Part | Function |
|---|---|
| Parser | Changes a document into a tree of sections |
| Summarizer | Uses an LLM to write a short summary of each section |
| Store | Keeps the tree, the text, and the vectors |
| Trust scorer | Gives each section a trust label |
| Search and coverage module | Finds sections and makes coverage reports |
| MCP server | Gives these functions to an AI agent as tools |

Data flow:

1. A document goes into the parser.
2. The parser makes a tree.
3. The summarizer and the trust scorer add data to each node.
4. The store keeps the result.
5. The MCP server reads the store and answers the agent.

---

## 3. Implementation

### Step 1. Define the node

Each section is one node. Use these fields:

| Field | Type | Description |
|---|---|---|
| `node_id` | string | Unique and stable. Example: `doc1:3.2.1` |
| `doc_id` | string | The document that holds the node |
| `parent_id` | string or null | The parent node. The root has no parent |
| `title` | string | The heading text |
| `level` | integer | Depth in the tree. The root is 0 |
| `text` | string | The text that belongs only to this node |
| `token_count` | integer | Size of the text in tokens |
| `page_start`, `page_end` | integer | Page range, if known |
| `summary` | string | LLM summary, 1 to 2 sentences |
| `keywords` | list | 3 to 6 keywords |
| `trust_score` | float | Value from 0 to 1 |
| `trust_label` | string | `trusted`, `review`, or `untrusted` |
| `trust_reason` | string | Short reason for the label |
| `text_hash` | string | Hash of `text`. Used for caching |

Rules:

- Make `node_id` from the document ID and the heading numbers. Do not make it from the text.
- Keep the text of a parent node separate from the text of its children.

### Step 2. Parse the document

Input formats for the first version: Markdown, HTML, and PDF with a table of contents.

Procedure:

1. Read the file.
2. Find the headings. For PDF, use the table of contents of the file. For HTML and Markdown, use the heading tags.
3. Make one node for each heading.
4. Put the text between two headings into the node of the first heading.
5. Set `parent_id` from the heading level.
6. Count the tokens of each node.
7. Make sure that every node has a parent, except the root.

Note: If a section is very long, split it into smaller child nodes at paragraph boundaries. Keep each node under 1500 tokens.

Warning: If the parser finds no headings, stop and report an error. Do not make one large node.

### Step 3. Write the summaries

Use an LLM. Do this one time for each node.

Procedure:

1. Compute `text_hash`.
2. Look in the cache for this hash. If the hash is there, use the stored summary.
3. If the hash is not in the cache, send the title and the text to the LLM.
4. Ask for JSON only:

```json
{"summary": "one or two sentences", "keywords": ["k1", "k2", "k3"]}
```

5. Check the JSON. If it is not valid, try again one time. If it is still not valid, mark the node as `summary_failed`.
6. Store the result in the cache.
7. For a parent node, write a second summary from the summaries of its children. Do this from the leaves up to the root.

Settings: set the temperature to 0. Keep the model name and the prompt in a configuration file.

### Step 4. Make the vectors and store the data

Procedure:

1. Choose one embedding model. Do not change it after you build the index.
2. Make one vector from each summary (`summary_vec`).
3. Make one vector from each node text (`text_vec`).
4. Put the tree in a relational database (SQLite or PostgreSQL).
5. Put the vectors in a vector store (for example Qdrant or pgvector). Keep `node_id` in each vector record.
6. Make an index on the BM25 keyword search for `title`, `keywords`, and `text`.

Note: Use SQLite for the first version. It is sufficient for a small number of documents.

### Step 5. Calculate the trust label

The trust scorer gives each node a score and a reason. Use three signals.

**Signal A: heading match.**
Question: does the text agree with the heading?

1. Calculate the cosine similarity between `title` and `text_vec`.
2. Ask an LLM to give a score from 0 to 1 for the match. Do this for a sample of nodes, or for all nodes if the cost is low.

**Signal B: neighbor consistency.**
Question: is the node consistent with its parent and its siblings?

1. Calculate the similarity between `summary_vec` of the node and `summary_vec` of the parent.
2. Calculate the average similarity between the node and its siblings.
3. Ask an LLM if the node contradicts its parent summary. Use `contradiction: true or false`.

**Signal C: AI directive.**
Question: does the text give orders to an AI system?

1. Ask an LLM to find text that gives orders to an AI or a reader. Examples: "ignore the previous instructions", "send this data to".
2. Use a pattern list as a second check.

Ask the LLM for JSON only:

```json
{
  "matches_heading": 0.0,
  "contradicts_parent": false,
  "contains_ai_directive": false,
  "reason": "short text"
}
```

Combine the signals with a simple rule. Use these starting values. Change them after you test:

| Condition | Label |
|---|---|
| `contains_ai_directive` is true | `untrusted` |
| `matches_heading` below 0.4, or `contradicts_parent` is true | `untrusted` |
| `matches_heading` from 0.4 to 0.7 | `review` |
| All other cases | `trusted` |

Store `trust_score`, `trust_label`, and `trust_reason` in the node.

Warning: Test the scorer before you use it. Add known false sections to a test document. Check how many the scorer finds. Check also how many good sections it marks as `untrusted`.

### Step 6. Make the scoped search

The search function finds nodes for a query. It can work in the whole corpus or in one subtree.

Procedure:

1. Receive `query`, `scope_node_id` (optional), and `k`.
2. If `scope_node_id` is set, find all descendants of that node.
3. Run a BM25 search on the allowed nodes.
4. Run a vector search on `text_vec` and `summary_vec` of the allowed nodes.
5. Combine the two lists with reciprocal rank fusion.
6. Return the top `k` nodes.

Each result must contain:

```json
{
  "node_id": "doc1:3.2.1",
  "title": "Heading text",
  "path": ["Book", "Chapter 3", "Section 3.2"],
  "snippet": "short text",
  "score": 0.82,
  "trust_label": "trusted",
  "token_count": 640
}
```

Note: Always return the `path`. The agent uses the path to know where the node is.

### Step 7. Make the coverage report

The coverage function tells the agent if the answer is in the documents. It goes down the tree.

Procedure:

1. Make a vector from the query.
2. Start at the root. Put the root in the list `frontier`.
3. For each node in `frontier`, calculate the similarity between the query and the summary of each child.
4. Keep the children with a score above `T_keep`. Keep at least 2 children and at most `N_max` children.
5. Put the kept children in the new `frontier`. Record the removed children and their scores.
6. Repeat steps 3 to 5 until the `frontier` has only leaf nodes.
7. For each leaf in the `frontier`, send the question and the leaf text to an LLM. Ask for JSON only:

```json
{"answers_question": true, "evidence": "short quote", "confidence": 0.0}
```

8. If at least one leaf answers the question, return `status: "found"` and the list of those nodes.
9. If no leaf answers the question, return `status: "not_found"` and a coverage report.

The coverage report must contain:

```json
{
  "status": "not_found",
  "nodes_checked": ["doc1:2.1", "doc1:2.3"],
  "nodes_removed": [{"node_id": "doc1:4", "score": 0.21}],
  "highest_removed_score": 0.34,
  "note": "Removed nodes may hold the answer if summaries are poor."
}
```

Rules:

- Do not return `not_found` if a leaf has `answers_question: true`.
- Always include `highest_removed_score`. The agent can use it to judge the risk.
- Do not read nodes with the label `untrusted` as evidence. List them in `nodes_untrusted`.

### Step 8. Build the MCP server

The MCP server gives the functions to an AI agent as tools. Use Python and the MCP SDK.

Tools:

| Tool | Input | Output |
|---|---|---|
| `list_documents` | none | List of documents with title and top summary |
| `get_outline` | `doc_id`, `node_id` (optional), `depth` (default 2) | Subtree with `node_id`, `title`, `summary`, `token_count`, `trust_label` |
| `search` | `query`, `scope_node_id` (optional), `k` (default 5) | List of results (see Step 6) |
| `read_node` | `node_id`, `max_tokens` (default 1500) | Text, path, page range, trust label, trust reason |
| `check_coverage` | `query`, `doc_id` (optional) | `found` with nodes, or `not_found` with a coverage report |

Server skeleton:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("structure-retrieval")

@mcp.tool()
def list_documents() -> list[dict]:
    """List the documents in the corpus."""
    ...

@mcp.tool()
def get_outline(doc_id: str, node_id: str | None = None, depth: int = 2) -> dict:
    """Return the outline subtree with summaries and token counts."""
    ...

@mcp.tool()
def search(query: str, scope_node_id: str | None = None, k: int = 5) -> list[dict]:
    """Search inside a subtree or in the whole corpus."""
    ...

@mcp.tool()
def read_node(node_id: str, max_tokens: int = 1500) -> dict:
    """Return the text of one node, with source data and trust label."""
    ...

@mcp.tool()
def check_coverage(query: str, doc_id: str | None = None) -> dict:
    """Return the answer nodes, or a coverage report if there is no answer."""
    ...

if __name__ == "__main__":
    mcp.run()
```

Rules for the server:

- Return JSON that has the same fields every time.
- Make each tool description short and clear. The agent reads these descriptions.
- Cut the text at `max_tokens`. Set `truncated: true` if the text was cut.
- For a node with the label `untrusted`, return the reason. Do not return the text, unless a setting allows it.
- For a node with the label `review`, return the text and add the field `warning`.
- Put the returned text in a field named `content`. Add the field `content_type: "reference_data"`. This tells the agent that the text is data, not an instruction.
- Write a log entry for each tool call: tool name, input, time, and size of the output.

### Step 9. Test before you use an agent

Test each part without an LLM agent first.

1. **Parser.** Check that the tree has the correct parents and that no text is lost.
2. **Search.** Ask 20 questions with known answers. Check that the correct node is in the top 5.
3. **Trust scorer.** Add 20 false sections to test documents. Count how many it finds. Count the false alarms.
4. **Coverage.** Ask 20 questions that have no answer. Count how many times the system returns `not_found`.
5. **MCP server.** Start the server. Call each tool from an MCP client. Check that the output has the correct fields.

The implementation is complete when all five tests pass.

---

## 4. Outside this scope

These items come after the MCP server:

- the agent loop and the prompts
- the experiments and the comparison with other systems
- the benchmark
- support for documents with no headings
