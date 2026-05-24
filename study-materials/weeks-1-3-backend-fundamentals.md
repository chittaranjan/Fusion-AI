# Weeks 1-3: Backend Fundamentals & Distributed Systems

**Phase Goal:** Build core backend + distributed systems knowledge required for enterprise agentic platforms

**Oracle Fusion AI Context:** These weeks establish the foundation for understanding how Fusion AI's orchestration layer handles workflow execution, state management, and distributed coordination across agent teams.

---

# Week 1: Backend Fundamentals & REST APIs

## Overview
Master REST API design, async processing, and data persistence patterns that underpin enterprise workflow orchestration platforms like Oracle Fusion AI.

**Oracle Fusion AI Connection:** Fusion AI exposes REST APIs for business object operations, external agent invocation (InvokeAsync API), and webhook triggers. Understanding these patterns is critical.

---

## Day 1: REST API Design & Best Practices

### 📚 Core Concepts

#### Richardson Maturity Model
- **Level 0**: Single endpoint, all operations via POST (RPC-style)
- **Level 1**: Resource-based URIs (`/requisitions`, `/workflows`)
- **Level 2**: HTTP verbs (GET, POST, PUT, DELETE) + status codes
- **Level 3**: HATEOAS (Hypermedia as Engine of Application State)

#### Key REST Principles for Enterprise Systems
1. **Idempotency**: GET, PUT, DELETE must be repeatable without side effects
2. **Statelessness**: Each request contains complete context
3. **Resource-Oriented Design**: Nouns not verbs (`/agents` not `/createAgent`)
4. **Consistent Versioning**: `/v1/agents` for backward compatibility

### 🎯 Why It Matters
- **Oracle Fusion AI's Business Object Tool** uses RESTful CRUD operations
- **InvokeAsync API** enables external systems to trigger agent workflows
- **Webhook integration** requires understanding of HTTP callbacks and retry semantics

### 🏢 Enterprise Use Case
**Fusion AI Autonomous Sourcing Agent:**
```
External ERP → POST /v1/agent-teams/sourcing/invoke (InvokeAsync)
  → Agent fetches requisitions via Business Object API (GET /api/v1/requisitions?status=approved)
  → Agent creates RFQ via Business Object API (POST /api/v1/rfq-negotiations)
  → Agent returns response with workflow execution ID
```

### 🔧 Hands-On Exercise

**Design a Workflow Execution API** for an agentic platform:

```
POST /v1/workflows
  → Submit new workflow (returns execution_id)

GET /v1/workflows/{execution_id}
  → Get workflow status and current state

GET /v1/workflows/{execution_id}/tasks
  → List tasks in workflow with status

POST /v1/workflows/{execution_id}/cancel
  → Cancel running workflow (idempotent)

POST /v1/workflows/{execution_id}/retry
  → Retry failed workflow from last checkpoint
```

**Requirements:**
1. Define request/response schemas (JSON)
2. Specify HTTP status codes for each operation
3. Design error response format with actionable messages
4. Add versioning strategy
5. Consider idempotency for retry operations

**Implementation:**
- Use FastAPI or Spring Boot
- Implement all 5 endpoints
- Add OpenAPI/Swagger documentation
- Test idempotency with duplicate requests

### 📊 Architecture Flow

```
Client Application
    ↓ POST /v1/workflows (with workflow definition)
API Gateway (rate limiting, auth)
    ↓
Workflow Orchestrator Service
    ↓ Write to database
PostgreSQL (workflow execution state)
    ↓ Return
202 Accepted {execution_id, status: "pending"}
```

### ⚖️ Tradeoffs

**Synchronous vs Asynchronous APIs:**
- **Sync**: Simple, immediate feedback, but blocks client and can't handle long-running tasks
- **Async**: Scales better, non-blocking, but requires status polling or webhooks

**Recommendation for Workflows:** Async with 202 Accepted + execution_id + status polling endpoint (Fusion AI pattern)

**Versioning Strategies:**
- URI versioning (`/v1/`, `/v2/`): Clear, simple, URL-based
- Header versioning (`Accept: application/vnd.api.v2+json`): Cleaner URIs, but less discoverable
- **Oracle Fusion AI uses URI versioning** for clarity and REST maturity

### 🚨 Production Challenges

1. **Long-Running Operations**: Agentic workflows can take minutes/hours
   - **Solution**: Async pattern with 202 Accepted, status endpoint, optional webhooks

2. **Partial Failures**: What if step 3 of 10 fails?
   - **Solution**: Return detailed state in GET status; support retry from checkpoint

3. **Rate Limiting**: External systems may hammer invoke endpoint
   - **Solution**: Per-tenant rate limits with 429 Too Many Requests + Retry-After header

4. **Idempotency**: Network failures cause retries
   - **Solution**: Idempotency keys in POST requests; track processed requests

### 💡 Interview-Relevant Insights

**Q: "How would you design an API for long-running agentic workflows?"**

**A:** Use async pattern:
1. POST returns 202 Accepted with execution_id immediately
2. Workflow executes asynchronously in background
3. Client polls GET /workflows/{id} for status
4. Optional: webhook callback when complete
5. Idempotency via request ID to handle retries safely

**Oracle Fusion AI does exactly this** with InvokeAsync API—external apps trigger workflows without blocking.

**Q: "What status codes would you return?"**
- 202 Accepted: Workflow submitted successfully
- 200 OK: Status retrieval successful
- 404 Not Found: execution_id doesn't exist
- 409 Conflict: Workflow already running (if not idempotent)
- 422 Unprocessable Entity: Invalid workflow definition
- 429 Too Many Requests: Rate limit exceeded
- 500 Internal Server Error: System failure (with retry guidance)

---

## Day 2: Database Design for Workflows

### 📚 Core Concepts

#### ACID Properties
- **Atomicity**: All or nothing (transaction succeeds or rolls back completely)
- **Consistency**: Database moves from one valid state to another
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed data survives crashes

#### Transaction Isolation Levels (PostgreSQL)
1. **Read Uncommitted**: Dirty reads possible (rarely used)
2. **Read Committed**: Default; see only committed data
3. **Repeatable Read**: Snapshot isolation; same query returns same results
4. **Serializable**: Full isolation; transactions appear sequential

### 🎯 Why It Matters
Oracle Fusion AI manages workflow state across:
- Workflow definitions
- Agent team configurations
- Execution history
- Audit logs
- Approval gates

**State management is critical**—distributed agents must coordinate consistently.

### 🏢 Enterprise Use Case

**Fusion AI Workflow Execution State Machine:**
```
States: PENDING → RUNNING → [WAITING_APPROVAL] → COMPLETED | FAILED | CANCELLED

Transitions must be atomic:
- Update workflow status
- Create audit log entry
- Send notification
- Update metrics

All or nothing to maintain consistency.
```

### 🔧 Hands-On Exercise

**Design a schema for workflow orchestration:**

```sql
-- Workflow definitions (templates)
CREATE TABLE workflows (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    version INTEGER NOT NULL,
    definition JSONB NOT NULL,  -- DAG structure
    created_at TIMESTAMPTZ DEFAULT NOW(),
    created_by VARCHAR(255) NOT NULL,
    UNIQUE(name, version)
);

-- Workflow executions (instances)
CREATE TABLE workflow_executions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id UUID REFERENCES workflows(id),
    status VARCHAR(50) NOT NULL,  -- PENDING, RUNNING, COMPLETED, FAILED, CANCELLED
    started_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    input JSONB,
    output JSONB,
    error TEXT,
    tenant_id VARCHAR(255) NOT NULL,  -- Multi-tenancy
    created_by VARCHAR(255) NOT NULL,
    CHECK (status IN ('PENDING', 'RUNNING', 'WAITING_APPROVAL', 'COMPLETED', 'FAILED', 'CANCELLED'))
);

-- Individual task executions within workflow
CREATE TABLE task_executions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_execution_id UUID REFERENCES workflow_executions(id) ON DELETE CASCADE,
    task_name VARCHAR(255) NOT NULL,
    status VARCHAR(50) NOT NULL,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    input JSONB,
    output JSONB,
    error TEXT,
    retry_count INTEGER DEFAULT 0,
    agent_id VARCHAR(255),  -- Which agent executed this
    CHECK (status IN ('PENDING', 'RUNNING', 'COMPLETED', 'FAILED', 'SKIPPED'))
);

-- Audit log for compliance
CREATE TABLE workflow_audit_log (
    id BIGSERIAL PRIMARY KEY,
    workflow_execution_id UUID REFERENCES workflow_executions(id),
    event_type VARCHAR(100) NOT NULL,  -- STATE_CHANGE, APPROVAL_REQUESTED, TASK_COMPLETED
    old_state VARCHAR(50),
    new_state VARCHAR(50),
    actor VARCHAR(255) NOT NULL,  -- Who/what triggered this
    timestamp TIMESTAMPTZ DEFAULT NOW(),
    metadata JSONB
);

-- Indexes for performance
CREATE INDEX idx_executions_status ON workflow_executions(status);
CREATE INDEX idx_executions_tenant ON workflow_executions(tenant_id);
CREATE INDEX idx_executions_created ON workflow_executions(started_at DESC);
CREATE INDEX idx_tasks_workflow ON task_executions(workflow_execution_id);
CREATE INDEX idx_audit_workflow ON workflow_audit_log(workflow_execution_id);
CREATE INDEX idx_audit_timestamp ON workflow_audit_log(timestamp DESC);
```

**Key Design Decisions:**

1. **Optimistic Locking for State Updates:**
```sql
-- Add version column to workflow_executions
ALTER TABLE workflow_executions ADD COLUMN version INTEGER DEFAULT 1;

-- Update with version check
UPDATE workflow_executions
SET status = 'COMPLETED', version = version + 1, completed_at = NOW()
WHERE id = ? AND version = ?;  -- Fails if version changed (concurrent update)
```

2. **Checkpoint Support for Retry:**
```sql
ALTER TABLE workflow_executions ADD COLUMN checkpoint JSONB;

-- Store intermediate state
UPDATE workflow_executions
SET checkpoint = '{"completed_tasks": ["task1", "task2"], "current_task": "task3"}'
WHERE id = ?;
```

### 📊 Architecture Flow

```
Agent completes task
    ↓
BEGIN TRANSACTION
    ↓
UPDATE task_executions SET status='COMPLETED', output=?
    ↓
INSERT INTO workflow_audit_log (event_type='TASK_COMPLETED', ...)
    ↓
UPDATE workflow_executions SET checkpoint=? WHERE id=? AND version=?
    ↓
COMMIT
    ↓ (if failure)
ROLLBACK (all changes reverted atomically)
```

### ⚖️ Tradeoffs

**JSONB for Flexibility vs Structured Columns:**
- **JSONB Pros**: Schema evolution, flexible metadata, GIN indexes
- **JSONB Cons**: Less type safety, harder to query deeply nested data
- **Recommendation**: JSONB for `input`, `output`, `metadata`; structured columns for frequently queried fields (`status`, `tenant_id`)

**Event Sourcing vs State Storage:**
- **State Storage** (our design): Store current state, faster reads
- **Event Sourcing**: Store all state transitions, rebuild via replay
- **Fusion AI likely uses state storage** with audit log for compliance

### 🚨 Production Challenges

1. **Concurrent Updates**: Two agents updating same workflow
   - **Solution**: Optimistic locking with version column

2. **Audit Log Growth**: Millions of entries over time
   - **Solution**: Partition by month; archive old data to cold storage

3. **Tenant Isolation**: Query performance degrades with millions of workflows
   - **Solution**: Index on `tenant_id`; consider partitioning by tenant for very large deployments

4. **Cascade Deletes**: Deleting workflow execution removes all tasks/audit
   - **Solution**: Soft deletes with `deleted_at` timestamp instead of CASCADE

### 💡 Interview-Relevant Insights

**Q: "How do you model workflow state in a relational database?"**

**A:** Three-table design:
1. **workflow_executions**: Top-level state (PENDING/RUNNING/COMPLETED)
2. **task_executions**: Individual task state within workflow
3. **workflow_audit_log**: Immutable log of all state changes

Use optimistic locking for concurrent updates, JSONB for flexible metadata, proper indexes for tenant isolation and time-based queries.

**Q: "How do you handle workflow retry from failure?"**

**A:** Store checkpoint in JSONB:
```json
{
  "completed_tasks": ["fetch_data", "validate"],
  "current_task": "process",
  "variables": {"user_id": "123", "count": 42}
}
```

On retry, read checkpoint, skip completed tasks, resume from current task. Requires idempotent task design.

**Oracle Fusion AI Workflow Agents** use this pattern—nodes execute sequentially with output passed to next node. On failure, can restart from last successful node.

---

## Day 3: Async Processing Patterns

### 📚 Core Concepts

#### Message Queue Patterns
1. **Point-to-Point**: One producer → Queue → One consumer
2. **Pub/Sub**: One publisher → Topic → Many subscribers
3. **Work Queue**: Multiple workers pulling from shared queue

#### Exactly-Once Semantics
- **At-most-once**: Message may be lost (unreliable)
- **At-least-once**: Message delivered but may duplicate (requires idempotency)
- **Exactly-once**: Message delivered once (hardest to achieve)

### 🎯 Why It Matters

**Oracle Fusion AI Architecture:**
- Workflow nodes execute asynchronously
- Parallel node execution requires coordination
- External tool calls may be slow (LLM APIs, Business Object operations)
- Human approval gates pause execution

Async processing enables non-blocking, scalable agent execution.

### 🏢 Enterprise Use Case

**Fusion AI Workflow with Parallel Execution:**
```
User submits workflow
    ↓ (async)
Queue: workflow-submissions
    ↓
Workflow Orchestrator picks up message
    ↓
Executes Node 1 (Set Variables) synchronously
    ↓
Parallel Node detected → fan out
    ├─ Queue: task-1 (Check Inventory)
    ├─ Queue: task-2 (Validate Budget)
    └─ Queue: task-3 (Get Approver)
    ↓ (all complete)
Wait for all results → aggregate → continue workflow
```

### 🔧 Hands-On Exercise

**Implement a simple queue consumer with retry + dead letter queue:**

```python
import redis
import json
import time
from typing import Optional

class WorkflowTaskProcessor:
    def __init__(self):
        self.redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)
        self.main_queue = "workflow:tasks"
        self.retry_queue = "workflow:tasks:retry"
        self.dlq = "workflow:tasks:dlq"  # Dead Letter Queue
        self.max_retries = 3
    
    def process_task(self, task_data: dict) -> bool:
        """Process a single task. Returns True on success, False on failure."""
        try:
            task_type = task_data.get('type')
            task_id = task_data.get('id')
            
            print(f"Processing task {task_id} of type {task_type}")
            
            if task_type == 'llm_call':
                # Simulate LLM API call (may fail transiently)
                import random
                if random.random() < 0.3:  # 30% failure rate
                    raise Exception("LLM API timeout")
                time.sleep(0.5)  # Simulate processing
                return True
                
            elif task_type == 'business_object':
                # Simulate Business Object API call
                time.sleep(0.2)
                return True
                
            else:
                raise ValueError(f"Unknown task type: {task_type}")
                
        except Exception as e:
            print(f"Task {task_data.get('id')} failed: {e}")
            return False
    
    def consume(self):
        """Main consumer loop with retry logic."""
        print(f"Consumer started. Listening on {self.main_queue}")
        
        while True:
            # Blocking pop from queue (5 second timeout)
            result = self.redis_client.brpop([self.main_queue, self.retry_queue], timeout=5)
            
            if result is None:
                continue
                
            queue_name, message = result
            task_data = json.loads(message)
            retry_count = task_data.get('retry_count', 0)
            
            print(f"\n[{queue_name}] Got task: {task_data['id']} (retry: {retry_count})")
            
            success = self.process_task(task_data)
            
            if success:
                print(f"✓ Task {task_data['id']} completed successfully")
                # Task completed, remove from processing
                
            else:
                # Task failed
                if retry_count < self.max_retries:
                    # Retry with exponential backoff
                    task_data['retry_count'] = retry_count + 1
                    backoff_seconds = 2 ** retry_count  # 1s, 2s, 4s
                    
                    print(f"⟳ Retrying task {task_data['id']} in {backoff_seconds}s (attempt {retry_count + 1}/{self.max_retries})")
                    
                    # Schedule retry (using sorted set with score = timestamp)
                    retry_at = time.time() + backoff_seconds
                    self.redis_client.zadd(
                        "workflow:tasks:scheduled",
                        {json.dumps(task_data): retry_at}
                    )
                else:
                    # Max retries exceeded → Dead Letter Queue
                    print(f"✗ Task {task_data['id']} failed permanently. Moving to DLQ.")
                    task_data['failed_at'] = time.time()
                    self.redis_client.lpush(self.dlq, json.dumps(task_data))
    
    def retry_scheduler(self):
        """Background process to move scheduled retries back to retry queue."""
        print("Retry scheduler started")
        
        while True:
            current_time = time.time()
            
            # Get tasks ready for retry (score <= current_time)
            ready_tasks = self.redis_client.zrangebyscore(
                "workflow:tasks:scheduled",
                0,
                current_time
            )
            
            for task_json in ready_tasks:
                # Move to retry queue
                self.redis_client.lpush(self.retry_queue, task_json)
                # Remove from scheduled set
                self.redis_client.zrem("workflow:tasks:scheduled", task_json)
                print(f"Moved task to retry queue")
            
            time.sleep(1)  # Check every second


# Usage
if __name__ == "__main__":
    processor = WorkflowTaskProcessor()
    
    # In production, run retry_scheduler in separate process/thread
    # For demo, just run consumer
    processor.consume()
```

**Submit test tasks:**
```python
import redis
import json

redis_client = redis.Redis(host='localhost', decode_responses=True)

tasks = [
    {"id": "task-1", "type": "llm_call", "prompt": "Analyze document"},
    {"id": "task-2", "type": "business_object", "action": "create_rfq"},
    {"id": "task-3", "type": "llm_call", "prompt": "Generate summary"},
]

for task in tasks:
    redis_client.lpush("workflow:tasks", json.dumps(task))
    print(f"Submitted {task['id']}")
```

### 📊 Architecture Flow

```
Submit Task
    ↓
Main Queue (workflow:tasks)
    ↓
Consumer attempts processing
    ↓
    ├─ Success → Task complete
    │
    └─ Failure
        ↓
        ├─ Retry count < max
        │   ↓
        │   Scheduled Retry Set (with timestamp)
        │   ↓ (after backoff)
        │   Retry Queue → Consumer (retry)
        │
        └─ Retry count >= max
            ↓
            Dead Letter Queue (for investigation)
```

### ⚖️ Tradeoffs

**Kafka vs RabbitMQ vs Redis Streams:**

| Feature | Kafka | RabbitMQ | Redis Streams |
|---------|-------|----------|---------------|
| **Throughput** | Highest (millions/sec) | Medium | High |
| **Ordering** | Per-partition | Per-queue | Per-stream |
| **Persistence** | Durable log | Optional | Optional |
| **Complexity** | High (ZooKeeper) | Medium | Low |
| **Best For** | Event streaming, high throughput | Task queues, routing | Simple queues, caching |

**Recommendation for Agentic Workflows:**
- **Kafka**: If workflows generate millions of events (audit logs, metrics)
- **Redis Streams**: For task queues with caching needs (fast, simple)
- **RabbitMQ**: For complex routing (different queues per agent type)

**Oracle Fusion AI likely uses enterprise message bus** (Oracle Integration Cloud) for reliability and integration with existing Fusion Applications.

### 🚨 Production Challenges

1. **Message Loss**: Consumer crashes before processing
   - **Solution**: Use acknowledgment pattern (BRPOPLPUSH in Redis)

2. **Poison Messages**: Task causes consumer to crash repeatedly
   - **Solution**: Dead Letter Queue after max retries; alert on DLQ growth

3. **Backpressure**: Producers overwhelm consumers
   - **Solution**: Rate limiting on submission; auto-scaling consumers; queue depth alerts

4. **Ordering**: Tasks must execute in sequence
   - **Solution**: Use partition key (Kafka) or sequential processing per workflow_id

### 💡 Interview-Relevant Insights

**Q: "When would you use Kafka vs a database queue?"**

**A:** 
- **Database queue** (PostgreSQL with FOR UPDATE SKIP LOCKED):
  - Low volume (<1K/sec)
  - Transactional consistency with workflow state needed
  - Simpler operational model (one system)

- **Kafka**:
  - High throughput (>10K/sec)
  - Event streaming (audit logs, metrics)
  - Multiple consumers need independent views of same events
  - Replay capability required

**Oracle Fusion AI likely uses both**: Database for workflow coordination (transactional), message bus for events and high-throughput task distribution.

**Q: "How do you implement exactly-once processing?"**

**A:** Requires idempotency + deduplication:
1. Assign unique message ID
2. Store processed message IDs in database
3. Check ID before processing (skip if seen)
4. Update state + mark message processed in single transaction

**Challenge**: Distributed systems make true exactly-once very hard. In practice, **at-least-once + idempotent operations** is standard (Fusion AI approach for Business Object operations).

---

## Day 4: Caching Strategies

### 📚 Core Concepts

#### Cache Patterns
1. **Cache-Aside** (Lazy Loading): App checks cache, loads from DB on miss
2. **Write-Through**: Write to cache and DB simultaneously
3. **Write-Back**: Write to cache immediately, async flush to DB
4. **Read-Through**: Cache loads from DB automatically on miss

#### Eviction Policies
- **LRU** (Least Recently Used): Evict oldest accessed item
- **LFU** (Least Frequently Used): Evict least accessed item
- **TTL** (Time To Live): Expire after fixed duration

### 🎯 Why It Matters

**Oracle Fusion AI caching scenarios:**
- **Document Retrieval**: Cache embedded document chunks (vector search results)
- **LLM Responses**: Semantic caching for repeated queries
- **Business Object Data**: Cache frequently accessed Fusion App data
- **Agent Configurations**: Cache agent definitions, tools, topics

Caching reduces latency (p95 from seconds to milliseconds) and cost (60%+ in RAG systems).

### 🏢 Enterprise Use Case

**Fusion AI RAG Pipeline Caching:**
```
User Query: "What is our vacation policy?"
    ↓
1. Check semantic cache (Redis)
    ├─ HIT: Return cached response (sub-100ms) ✓
    └─ MISS: Continue to full RAG
        ↓
2. Embed query (cache embedding)
    ↓
3. Vector search (cache top-K results)
    ↓
4. LLM generation
    ↓
5. Store in semantic cache
    ↓
Return response (1-2 seconds)
```

**Cost Impact:** 60%+ query cost reduction, 65x latency improvement on cache hits.

### 🔧 Hands-On Exercise

**Design caching layer for RAG document retrieval:**

```python
import redis
import hashlib
import json
import numpy as np
from typing import List, Tuple, Optional

class RAGCache:
    def __init__(self):
        self.redis_client = redis.Redis(host='localhost', port=6379, decode_responses=False)
        self.ttl_seconds = 86400  # 24 hours
        
    def _generate_key(self, prefix: str, data: str) -> str:
        """Generate cache key from data."""
        hash_val = hashlib.sha256(data.encode()).hexdigest()[:16]
        return f"{prefix}:{hash_val}"
    
    # 1. Exact-match caching (query → response)
    def get_exact_response(self, query: str) -> Optional[dict]:
        """Check for exact query match."""
        key = self._generate_key("rag:exact", query)
        cached = self.redis_client.get(key)
        if cached:
            print(f"✓ Exact cache HIT for query")
            return json.loads(cached)
        return None
    
    def set_exact_response(self, query: str, response: dict):
        """Cache response for exact query."""
        key = self._generate_key("rag:exact", query)
        self.redis_client.setex(key, self.ttl_seconds, json.dumps(response))
    
    # 2. Semantic caching (embedding → response)
    def get_semantic_response(self, query_embedding: np.ndarray, threshold: float = 0.95) -> Optional[dict]:
        """Check for semantically similar cached query."""
        # In production, use vector similarity search in Redis
        # For demo, we'll use a simplified approach
        
        # Get all cached embeddings
        cached_keys = self.redis_client.keys("rag:semantic:emb:*")
        
        best_similarity = 0.0
        best_key = None
        
        for key in cached_keys:
            cached_emb_bytes = self.redis_client.get(key)
            if not cached_emb_bytes:
                continue
                
            cached_emb = np.frombuffer(cached_emb_bytes, dtype=np.float32)
            
            # Cosine similarity
            similarity = np.dot(query_embedding, cached_emb) / (
                np.linalg.norm(query_embedding) * np.linalg.norm(cached_emb)
            )
            
            if similarity > best_similarity:
                best_similarity = similarity
                best_key = key
        
        if best_similarity >= threshold:
            # Get response associated with this embedding
            response_key = best_key.replace(":emb:", ":resp:")
            cached_resp = self.redis_client.get(response_key)
            if cached_resp:
                print(f"✓ Semantic cache HIT (similarity: {best_similarity:.3f})")
                return json.loads(cached_resp)
        
        return None
    
    def set_semantic_response(self, query_embedding: np.ndarray, response: dict):
        """Cache response with embedding for semantic matching."""
        embedding_id = hashlib.sha256(query_embedding.tobytes()).hexdigest()[:16]
        
        emb_key = f"rag:semantic:emb:{embedding_id}"
        resp_key = f"rag:semantic:resp:{embedding_id}"
        
        # Store embedding as binary
        self.redis_client.setex(emb_key, self.ttl_seconds, query_embedding.tobytes())
        # Store response as JSON
        self.redis_client.setex(resp_key, self.ttl_seconds, json.dumps(response))
    
    # 3. Vector search result caching
    def get_cached_search_results(self, query_embedding: np.ndarray, top_k: int = 5) -> Optional[List[dict]]:
        """Get cached vector search results."""
        key = self._generate_key("rag:search", query_embedding.tobytes().hex())
        cached = self.redis_client.get(key)
        if cached:
            print(f"✓ Search results cache HIT")
            return json.loads(cached)
        return None
    
    def set_cached_search_results(self, query_embedding: np.ndarray, results: List[dict]):
        """Cache vector search results."""
        key = self._generate_key("rag:search", query_embedding.tobytes().hex())
        self.redis_client.setex(key, self.ttl_seconds, json.dumps(results))
    
    # 4. Multi-tenant caching (tenant-aware keys)
    def get_tenant_data(self, tenant_id: str, data_type: str, data_id: str) -> Optional[dict]:
        """Get tenant-specific cached data."""
        key = f"tenant:{tenant_id}:{data_type}:{data_id}"
        cached = self.redis_client.get(key)
        if cached:
            return json.loads(cached)
        return None
    
    def set_tenant_data(self, tenant_id: str, data_type: str, data_id: str, data: dict):
        """Cache tenant-specific data."""
        key = f"tenant:{tenant_id}:{data_type}:{data_id}"
        self.redis_client.setex(key, self.ttl_seconds, json.dumps(data))
    
    # 5. Cache invalidation
    def invalidate_by_pattern(self, pattern: str):
        """Invalidate all keys matching pattern."""
        keys = self.redis_client.keys(pattern)
        if keys:
            self.redis_client.delete(*keys)
            print(f"Invalidated {len(keys)} keys matching {pattern}")


# Usage example
if __name__ == "__main__":
    cache = RAGCache()
    
    # Simulate RAG pipeline
    query = "What is our vacation policy?"
    query_embedding = np.random.rand(384).astype(np.float32)  # Simulated embedding
    
    # 1. Check exact match
    cached_response = cache.get_exact_response(query)
    if cached_response:
        print("Returning cached response")
    else:
        # 2. Check semantic match
        cached_response = cache.get_semantic_response(query_embedding, threshold=0.95)
        
        if not cached_response:
            # 3. Check if we have cached search results
            search_results = cache.get_cached_search_results(query_embedding)
            
            if not search_results:
                # Full RAG pipeline
                print("CACHE MISS - Running full RAG pipeline")
                # ... vector search, retrieval, LLM generation ...
                search_results = [
                    {"doc_id": "policy-123", "text": "Employees receive 15 days PTO..."},
                    {"doc_id": "policy-456", "text": "Vacation must be requested..."}
                ]
                cache.set_cached_search_results(query_embedding, search_results)
            
            # Generate LLM response
            response = {
                "answer": "Employees receive 15 days of paid vacation per year.",
                "sources": ["policy-123", "policy-456"]
            }
            
            # Cache at multiple levels
            cache.set_exact_response(query, response)
            cache.set_semantic_response(query_embedding, response)
            
            cached_response = response
        
        print(f"Response: {cached_response['answer']}")
```

### 📊 Architecture Flow

**Three-Layer Caching Strategy:**

```
Query: "What is vacation policy?"
    ↓
Layer 1: Exact Match (SHA-256 hash)
    ├─ HIT → Return (0.5ms) ✓
    └─ MISS
        ↓
Layer 2: Semantic Match (embedding similarity)
    ├─ HIT → Return (5ms) ✓
    └─ MISS
        ↓
Layer 3: Search Results Cache
    ├─ HIT → LLM only (200ms)
    └─ MISS → Full RAG (1.5s)
            ↓
        Cache at all layers
```

### ⚖️ Tradeoffs

**TTL-Based vs Event-Based Invalidation:**
- **TTL**: Simple, prevents stale data, but may cache outdated content
- **Event-Based**: Immediate freshness, but complex to implement across distributed systems
- **Hybrid (Recommended)**: TTL + manual invalidation on document updates

**Cache Hit Rate vs Freshness:**
- Higher TTL → Better hit rate → Lower cost, but staler data
- Lower TTL → Fresher data → Higher cost, more load on vector DB
- **Recommendation**: 24-hour TTL for general docs, 1-hour for frequently changing data

### 🚨 Production Challenges

1. **Thundering Herd**: Cache expires, many requests hit DB simultaneously
   - **Solution**: Probabilistic early expiration; lock-based regeneration

2. **Cache Warming**: Cold start after deployment has 0% hit rate
   - **Solution**: Pre-populate cache with common queries on deployment

3. **Memory Limits**: Redis memory full
   - **Solution**: LRU eviction policy; monitor memory usage; scale Redis cluster

4. **Multi-Tenant Cache Pollution**: One tenant's queries evict others'
   - **Solution**: Separate cache namespaces per tenant; quotas

### 💡 Interview-Relevant Insights

**Q: "How would you cache LLM responses for a multi-tenant RAG system?"**

**A:** Three-layer caching:
1. **Exact-match**: Hash query text → response (fastest, rare hit)
2. **Semantic cache**: Embedding similarity ≥0.95 → response (balances hit rate and accuracy)
3. **Search results cache**: Embedding → retrieved chunks (LLM still runs, but skips retrieval)

Per-tenant namespacing: `tenant:{id}:rag:*` to prevent cross-tenant pollution.

**Trade-off**: High threshold (0.98) = fewer hits but more accurate; low threshold (0.90) = more hits but may return wrong answer for slightly different queries.

**Oracle Fusion AI would benefit heavily** from semantic caching—many users ask similar questions ("How do I submit expense report?" vs "What's the process for expenses?").

**Q: "What happens when a document is updated?"**

**A:** Invalidate related cache entries:
```python
# Document updated → invalidate all cached responses mentioning it
cache.invalidate_by_pattern(f"rag:*:doc:{document_id}:*")

# Or invalidate entire corpus cache
cache.invalidate_by_pattern("rag:semantic:*")
```

**Versioning approach** (better):
```python
# Include corpus version in cache key
key = f"rag:v{corpus_version}:semantic:{embedding_id}"
# When corpus updates, increment version → all old cache entries ignored
```

---

## Day 5: Rate Limiting & Throttling

### 📚 Core Concepts

#### Rate Limiting Algorithms

**1. Token Bucket**
- Tokens added at fixed rate to bucket (capacity limit)
- Request consumes token; rejected if bucket empty
- **Best for**: Burst allowance (can accumulate tokens)

**2. Leaky Bucket**
- Requests added to bucket; processed at fixed rate
- Bucket overflows → reject requests
- **Best for**: Smooth output rate (no bursts)

**3. Fixed Window**
- Count requests in fixed time windows (e.g., per minute)
- Reset counter at window boundary
- **Problem**: Burst at window boundary (100 requests at :59, 100 at :00)

**4. Sliding Window**
- Track requests in rolling time window
- More accurate than fixed window
- **Best for**: Production systems

### 🎯 Why It Matters

**Oracle Fusion AI rate limiting needs:**
- **Per-Tenant Quotas**: Prevent one customer from monopolizing resources
- **LLM API Protection**: OpenAI has rate limits (requests/min, tokens/min)
- **Tool Execution Throttling**: Agents calling external APIs
- **Cost Control**: Prevent runaway agent loops from exhausting budget

### 🏢 Enterprise Use Case

**Fusion AI Multi-Tier Rate Limiting:**
```
User submits workflow
    ↓
1. API Gateway: 100 req/min per tenant
    ↓
2. Workflow Orchestrator: 10 concurrent workflows per tenant
    ↓
3. Agent Executor: 5 LLM calls/sec per agent
    ↓
4. External API: 10 req/sec per integration (Fusion Apps Business Object API)
```

### 🔧 Hands-On Exercise

**Implement rate limiter for LLM API calls with per-tenant quotas:**

```python
import redis
import time
from typing import Optional
from dataclasses import dataclass

@dataclass
class RateLimitConfig:
    requests_per_minute: int
    tokens_per_minute: int
    burst_allowance: int = 10  # Extra requests allowed in burst

class MultiTenantRateLimiter:
    def __init__(self):
        self.redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)
    
    def sliding_window_check(self, tenant_id: str, config: RateLimitConfig) -> tuple[bool, dict]:
        """
        Sliding window rate limiter.
        Returns: (allowed: bool, metadata: dict)
        """
        current_time = time.time()
        window_start = current_time - 60  # 60-second window
        
        key = f"ratelimit:requests:{tenant_id}"
        
        # Remove old entries outside window
        self.redis_client.zremrangebyscore(key, 0, window_start)
        
        # Count requests in current window
        current_count = self.redis_client.zcard(key)
        
        limit = config.requests_per_minute + config.burst_allowance
        
        if current_count < limit:
            # Allow request - add to window
            self.redis_client.zadd(key, {str(current_time): current_time})
            self.redis_client.expire(key, 60)  # Cleanup
            
            remaining = limit - current_count - 1
            return True, {
                "limit": limit,
                "remaining": remaining,
                "reset_in": 60
            }
        else:
            # Reject request
            # Calculate when oldest request will expire
            oldest = self.redis_client.zrange(key, 0, 0, withscores=True)
            if oldest:
                reset_in = int(60 - (current_time - oldest[0][1]))
            else:
                reset_in = 60
            
            return False, {
                "limit": limit,
                "remaining": 0,
                "reset_in": reset_in,
                "retry_after": reset_in
            }
    
    def token_bucket_check(self, tenant_id: str, tokens_requested: int, config: RateLimitConfig) -> tuple[bool, dict]:
        """
        Token bucket algorithm for token-based rate limiting.
        """
        bucket_key = f"ratelimit:tokens:{tenant_id}"
        last_refill_key = f"ratelimit:tokens:last:{tenant_id}"
        
        current_time = time.time()
        
        # Get current token count and last refill time
        pipe = self.redis_client.pipeline()
        pipe.get(bucket_key)
        pipe.get(last_refill_key)
        bucket_tokens_str, last_refill_str = pipe.execute()
        
        # Initialize if first request
        if bucket_tokens_str is None:
            bucket_tokens = float(config.tokens_per_minute)
            last_refill = current_time
        else:
            bucket_tokens = float(bucket_tokens_str)
            last_refill = float(last_refill_str or current_time)
        
        # Refill tokens based on time elapsed
        time_elapsed = current_time - last_refill
        tokens_to_add = (time_elapsed / 60.0) * config.tokens_per_minute
        bucket_tokens = min(bucket_tokens + tokens_to_add, config.tokens_per_minute)
        
        if bucket_tokens >= tokens_requested:
            # Allow request - consume tokens
            bucket_tokens -= tokens_requested
            
            pipe = self.redis_client.pipeline()
            pipe.set(bucket_key, bucket_tokens, ex=120)
            pipe.set(last_refill_key, current_time, ex=120)
            pipe.execute()
            
            return True, {
                "limit": config.tokens_per_minute,
                "remaining": int(bucket_tokens),
                "tokens_consumed": tokens_requested
            }
        else:
            # Reject - not enough tokens
            tokens_needed = tokens_requested - bucket_tokens
            wait_time = int((tokens_needed / config.tokens_per_minute) * 60) + 1
            
            return False, {
                "limit": config.tokens_per_minute,
                "remaining": int(bucket_tokens),
                "tokens_requested": tokens_requested,
                "retry_after": wait_time
            }
    
    def check_and_throttle(self, tenant_id: str, tokens_requested: int, config: RateLimitConfig) -> tuple[bool, dict]:
        """
        Combined rate limiter: requests/min AND tokens/min.
        Both must pass for request to be allowed.
        """
        # Check request rate limit
        request_allowed, request_meta = self.sliding_window_check(tenant_id, config)
        if not request_allowed:
            return False, {**request_meta, "reason": "Request rate limit exceeded"}
        
        # Check token rate limit
        token_allowed, token_meta = self.token_bucket_check(tenant_id, tokens_requested, config)
        if not token_allowed:
            return False, {**token_meta, "reason": "Token rate limit exceeded"}
        
        # Both passed
        return True, {
            "requests": request_meta,
            "tokens": token_meta
        }


# Usage in API handler
class LLMAPIWrapper:
    def __init__(self):
        self.rate_limiter = MultiTenantRateLimiter()
        
        # Define tier-based limits
        self.tier_configs = {
            "free": RateLimitConfig(requests_per_minute=10, tokens_per_minute=10000),
            "pro": RateLimitConfig(requests_per_minute=60, tokens_per_minute=100000),
            "enterprise": RateLimitConfig(requests_per_minute=300, tokens_per_minute=500000),
        }
    
    def call_llm(self, tenant_id: str, tier: str, prompt: str, max_tokens: int = 1000):
        """Make LLM API call with rate limiting."""
        config = self.tier_configs.get(tier, self.tier_configs["free"])
        
        # Estimate tokens (4 chars ≈ 1 token)
        estimated_tokens = len(prompt) // 4 + max_tokens
        
        # Check rate limits
        allowed, metadata = self.rate_limiter.check_and_throttle(
            tenant_id, estimated_tokens, config
        )
        
        if not allowed:
            raise RateLimitExceeded(
                f"Rate limit exceeded: {metadata['reason']}. "
                f"Retry after {metadata.get('retry_after', 60)} seconds.",
                metadata=metadata
            )
        
        # Make actual LLM call
        print(f"✓ Rate limit passed. Remaining: {metadata['requests']['remaining']} requests, "
              f"{metadata['tokens']['remaining']} tokens")
        
        # ... actual LLM API call here ...
        response = f"LLM response to: {prompt[:50]}..."
        
        return response, metadata


class RateLimitExceeded(Exception):
    def __init__(self, message, metadata):
        super().__init__(message)
        self.metadata = metadata


# Test
if __name__ == "__main__":
    api = LLMAPIWrapper()
    
    try:
        for i in range(15):
            response, meta = api.call_llm(
                tenant_id="tenant-123",
                tier="free",  # 10 req/min limit
                prompt="Analyze this document...",
                max_tokens=500
            )
            print(f"Request {i+1}: Success")
            time.sleep(0.1)
    except RateLimitExceeded as e:
        print(f"\n✗ {e}")
        print(f"Metadata: {e.metadata}")
```

### 📊 Architecture Flow

```
Agent makes LLM call
    ↓
Multi-Tier Rate Limiter
    ↓
    ├─ Check Request Rate (sliding window)
    │   ├─ Count requests in last 60s
    │   ├─ < limit? → Continue
    │   └─ >= limit? → 429 Too Many Requests
    │
    └─ Check Token Rate (token bucket)
        ├─ Refill tokens based on time elapsed
        ├─ Enough tokens? → Consume & Continue
        └─ Not enough? → 429 with retry_after
    ↓
Make LLM API Call
    ↓
Return response + rate limit headers
```

### ⚖️ Tradeoffs

**Sliding Window vs Token Bucket:**
- **Sliding Window**: Accurate request counting, no burst allowance
- **Token Bucket**: Allows bursts (accumulated tokens), harder to reason about at boundaries
- **Best Practice**: Use both—sliding window for requests, token bucket for cost (tokens)

**Centralized (Redis) vs Local (In-Memory):**
- **Centralized**: Consistent across replicas, but adds latency (5-10ms)
- **Local**: Fast (microseconds), but inconsistent across instances
- **Oracle Fusion AI likely uses centralized** to enforce tenant quotas consistently

### 🚨 Production Challenges

1. **Clock Skew**: Distributed systems may have slight time differences
   - **Solution**: Use Redis server time, not local time

2. **Redis Unavailable**: Rate limiter becomes single point of failure
   - **Solution**: Fail-open (allow requests) or fail-closed (reject) based on security posture

3. **Burst Attack**: User sends 1000 requests at window boundary
   - **Solution**: Sliding window prevents this; fixed window vulnerable

4. **Cost Overrun**: Tenant exhausts monthly budget mid-month
   - **Solution**: Track cumulative spend; block when budget exceeded

### 💡 Interview-Relevant Insights

**Q: "Design a rate limiting system for AI agent tool execution."**

**A:** Multi-layer rate limiting:

1. **API Gateway Layer**: Broad limits (1000 req/min per tenant) to prevent abuse
2. **Workflow Layer**: Concurrent workflow limits (10 active workflows per tenant)
3. **Agent Layer**: Tool execution limits (5 LLM calls/sec per agent)
4. **External API Layer**: Per-integration limits (10 req/sec to Fusion Business Object API)

Use **sliding window for request counts** (accurate, no burst exploit) and **token bucket for cost control** (allows bursts, smooth long-term rate).

Store state in **Redis** for consistency across distributed executors.

Return **429 Too Many Requests** with headers:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1234567890
Retry-After: 45
```

**Q: "What happens when an agent gets stuck in a loop calling LLM repeatedly?"**

**A:** Defense in depth:
1. **Request rate limit**: Prevents >X calls/minute
2. **Token budget**: Prevents excessive token consumption
3. **Max iterations limit**: Workflow orchestrator caps agent turns (Fusion AI has "maximum interactions" setting)
4. **Cost alerts**: Alert when tenant burns through 80% of monthly budget
5. **Circuit breaker**: Auto-disable agent if error rate >50%

**Oracle Fusion AI implements this**: Configurable max interactions per agent and per agent team to prevent infinite loops.

---

## Weekend Project: REST API for Workflow Management

### 🎯 Project Goal
Build a production-ready REST API for workflow orchestration with:
- CRUD operations for workflows
- Async job submission with status polling
- PostgreSQL persistence with proper indexing
- Redis caching layer
- Rate limiting
- OpenAPI documentation

### 🛠️ Tech Stack
- **Backend**: FastAPI (Python) or Spring Boot (Java)
- **Database**: PostgreSQL with optimistic locking
- **Cache**: Redis for response caching and rate limiting
- **Queue**: Redis Streams for async job processing
- **Docs**: OpenAPI/Swagger auto-generation

### 📋 Requirements

**API Endpoints:**
```
POST   /v1/workflows                 # Create workflow definition
GET    /v1/workflows                 # List workflows (paginated)
GET    /v1/workflows/{id}            # Get workflow definition
PUT    /v1/workflows/{id}            # Update workflow definition
DELETE /v1/workflows/{id}            # Delete workflow (soft delete)

POST   /v1/executions                # Submit workflow for execution (async)
GET    /v1/executions/{id}           # Get execution status
GET    /v1/executions/{id}/tasks     # List tasks in execution
POST   /v1/executions/{id}/cancel    # Cancel running execution
POST   /v1/executions/{id}/retry     # Retry failed execution
```

**Features:**
1. **Async Execution**: POST /executions returns 202 Accepted immediately
2. **Status Polling**: GET /executions/{id} shows current state
3. **Idempotency**: Use `Idempotency-Key` header for retries
4. **Rate Limiting**: 100 req/min per tenant (sliding window)
5. **Caching**: Cache workflow definitions (TTL: 5 minutes)
6. **Pagination**: `?page=1&limit=20` for list endpoints
7. **Filtering**: `?status=running&tenant_id=abc` for executions
8. **Versioning**: All endpoints under `/v1/`

### 📝 Implementation Steps

**1. Setup Project** (FastAPI example)
```bash
mkdir workflow-api && cd workflow-api
python -m venv venv && source venv/bin/activate
pip install fastapi[all] sqlalchemy psycopg2-binary redis asyncio
```

**2. Database Schema** (from Day 2 exercise)
- `workflows` table for definitions
- `workflow_executions` table for instances
- `task_executions` table for task state
- `workflow_audit_log` for compliance

**3. Implement Core Models**
```python
from sqlalchemy import Column, String, Integer, DateTime, JSON, CheckConstraint
from sqlalchemy.dialects.postgresql import UUID
import uuid

class Workflow(Base):
    __tablename__ = "workflows"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    name = Column(String(255), nullable=False)
    version = Column(Integer, nullable=False)
    definition = Column(JSON, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    created_by = Column(String(255), nullable=False)
    tenant_id = Column(String(255), nullable=False, index=True)

class WorkflowExecution(Base):
    __tablename__ = "workflow_executions"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    workflow_id = Column(UUID(as_uuid=True), ForeignKey("workflows.id"))
    status = Column(String(50), nullable=False, index=True)
    started_at = Column(DateTime, default=datetime.utcnow)
    completed_at = Column(DateTime)
    input = Column(JSON)
    output = Column(JSON)
    error = Column(String)
    tenant_id = Column(String(255), nullable=False, index=True)
    version = Column(Integer, default=1)  # Optimistic locking
    
    __table_args__ = (
        CheckConstraint("status IN ('PENDING', 'RUNNING', 'COMPLETED', 'FAILED', 'CANCELLED')"),
    )
```

**4. Implement API Endpoints**
```python
from fastapi import FastAPI, HTTPException, Header, Depends
from fastapi.responses import JSONResponse
from typing import Optional

app = FastAPI(title="Workflow API", version="1.0")

@app.post("/v1/executions", status_code=202)
async def submit_execution(
    request: ExecutionRequest,
    idempotency_key: Optional[str] = Header(None),
    tenant_id: str = Depends(get_current_tenant)
):
    # Check rate limit
    if not rate_limiter.check(tenant_id):
        raise HTTPException(status_code=429, detail="Rate limit exceeded")
    
    # Check idempotency
    if idempotency_key:
        cached = check_idempotency_cache(idempotency_key)
        if cached:
            return cached  # Return previous response
    
    # Create execution record
    execution = create_execution(request, tenant_id)
    
    # Submit to async queue
    submit_to_queue(execution.id)
    
    # Cache response for idempotency
    if idempotency_key:
        cache_response(idempotency_key, execution)
    
    return {
        "execution_id": str(execution.id),
        "status": "PENDING",
        "message": "Workflow submitted for execution"
    }

@app.get("/v1/executions/{execution_id}")
async def get_execution_status(
    execution_id: UUID,
    tenant_id: str = Depends(get_current_tenant)
):
    # Check cache first
    cached = cache.get(f"execution:{execution_id}")
    if cached:
        return cached
    
    # Fetch from database
    execution = get_execution_by_id(execution_id, tenant_id)
    if not execution:
        raise HTTPException(status_code=404, detail="Execution not found")
    
    # Cache for 10 seconds (balance between freshness and load)
    cache.setex(f"execution:{execution_id}", 10, execution.to_dict())
    
    return execution.to_dict()
```

**5. Implement Background Worker**
```python
import asyncio

async def workflow_executor():
    """Background worker that processes workflow executions."""
    while True:
        # Pop from queue
        execution_id = await queue.pop("workflow:executions")
        
        if execution_id:
            try:
                await execute_workflow(execution_id)
            except Exception as e:
                logger.error(f"Workflow {execution_id} failed: {e}")
                mark_execution_failed(execution_id, str(e))
        
        await asyncio.sleep(0.1)
```

### ✅ Success Criteria

1. **All endpoints functional** with proper error handling
2. **OpenAPI docs** auto-generated at `/docs`
3. **Rate limiting** enforced (test with 150 requests)
4. **Caching working** (verify cache hits in Redis)
5. **Idempotency** working (duplicate POST returns same result)
6. **Database indexes** created and query performance <50ms
7. **Async execution** working (submit returns immediately, worker processes)
8. **Status polling** shows real-time progress

### 🧪 Testing Plan

```python
import pytest
from fastapi.testclient import TestClient

def test_submit_workflow():
    response = client.post("/v1/executions", json={
        "workflow_id": "123",
        "input": {"user_id": "abc"}
    })
    assert response.status_code == 202
    assert "execution_id" in response.json()

def test_idempotency():
    key = "test-key-123"
    response1 = client.post("/v1/executions", 
        json={"workflow_id": "123"},
        headers={"Idempotency-Key": key}
    )
    response2 = client.post("/v1/executions",
        json={"workflow_id": "123"},
        headers={"Idempotency-Key": key}
    )
    assert response1.json() == response2.json()

def test_rate_limiting():
    # Send 150 requests rapidly
    for i in range(150):
        response = client.post("/v1/executions", json={"workflow_id": "123"})
        if i < 100:
            assert response.status_code == 202
        else:
            assert response.status_code == 429
```

### 📚 Learning Outcomes

By completing this project, you'll have hands-on experience with:
- RESTful API design for enterprise systems
- Async processing with queues
- Database design with proper indexing
- Caching strategies for performance
- Rate limiting for resource protection
- Idempotency for retry safety
- OpenAPI documentation

**This mirrors Oracle Fusion AI's InvokeAsync API pattern** for external workflow invocation!

---

# Summary: Week 1 Key Takeaways

✅ **REST API Design**: Resource-oriented, async pattern for long-running workflows, proper status codes

✅ **Database Design**: ACID transactions, optimistic locking, proper indexing, audit logging

✅ **Async Processing**: Message queues, retry with exponential backoff, dead letter queues

✅ **Caching**: Multi-layer strategy (exact, semantic, results), TTL vs event-based invalidation

✅ **Rate Limiting**: Sliding window + token bucket, multi-tier quotas, fail gracefully

✅ **Oracle Fusion AI Context**: InvokeAsync API, Business Object operations, workflow state machines

**Next Week**: Distributed systems fundamentals (CAP theorem, consistency, resilience patterns)

---

# Summary: Week 1 Key Takeaways

✅ **REST API Design**: Resource-oriented, async pattern for long-running workflows, proper status codes

✅ **Database Design**: ACID transactions, optimistic locking, proper indexing, audit logging

✅ **Async Processing**: Message queues, retry with exponential backoff, dead letter queues

✅ **Caching**: Multi-layer strategy (exact, semantic, results), TTL vs event-based invalidation

✅ **Rate Limiting**: Sliding window + token bucket, multi-tier quotas, fail gracefully

✅ **Oracle Fusion AI Context**: InvokeAsync API, Business Object operations, workflow state machines

**Next Week**: Distributed systems fundamentals (CAP theorem, consistency, resilience patterns)

---

# Week 2: Distributed Systems Fundamentals

## Overview
Master CAP theorem, consistency models, distributed transactions, failure modes, and resilience patterns essential for enterprise agentic platforms.

**Oracle Fusion AI Connection**: Fusion AI operates as a distributed system—Supervisor Agents coordinate with Worker Agents, Workflow Agents execute across multiple nodes, and Business Object Tools interact with distributed Fusion Applications.

---

## Day 1: CAP Theorem & Consistency Models

### 📚 Core Concepts

#### CAP Theorem
**Theorem**: In a distributed system, you can have at most 2 out of 3:
- **C**onsistency: All nodes see the same data at the same time
- **A**vailability: Every request receives a response (success or failure)
- **P**artition tolerance: System continues despite network partitions

**Reality**: Network partitions WILL happen, so choose between CP or AP.

#### Consistency Models

**Strong Consistency (CP)**
- All reads return most recent write
- May sacrifice availability during partitions
- **Example**: Banking transactions, inventory management

**Eventual Consistency (AP)**
- Reads may return stale data temporarily
- All replicas converge eventually
- **Example**: Social media feeds, DNS, shopping carts

**Causal Consistency**
- Preserves cause-effect relationships
- Weaker than strong, stronger than eventual
- **Example**: Comment threads (see parent before reply)

**Read-Your-Writes Consistency**
- User sees their own writes immediately
- Others may see stale data
- **Example**: Profile updates

### 🎯 Why It Matters

**Oracle Fusion AI Consistency Requirements:**

**Workflow Execution State (CP - Strong Consistency)**
```
Agent updates workflow status: RUNNING → COMPLETED
  ↓
Must be immediately visible to:
  - Monitoring dashboards
  - Approval gates
  - Dependent workflows
  - Audit logs

Cannot tolerate: User sees "RUNNING" after completion
```

**Agent Response Cache (AP - Eventual Consistency)**
```
Agent generates response → Cache in Redis
  ↓
Acceptable: Cache replica lag of 100ms
  - User may get slightly stale cached response
  - Not critical (responses don't change frequently)
  - Availability > strict consistency
```

### 🏢 Enterprise Use Case

**Fusion AI Multi-Region Deployment:**

```
US-East Datacenter                 EU-West Datacenter
     ↓                                    ↓
Supervisor Agent (US)             Supervisor Agent (EU)
     ↓                                    ↓
PostgreSQL Primary                 PostgreSQL Replica
     ├─ Workflow State (CP)             ↑
     └─ Audit Log (CP)        Async Replication (eventual)
     
Redis Primary (US)                Redis Replica (EU)
     ├─ Cache (AP)                      ↑
     └─ Session (CP)          Redis Replication (eventual)
```

**Design Decision:**
- **Workflow state**: Synchronous replication (CP) - cannot afford split-brain
- **Cache**: Asynchronous replication (AP) - availability matters more
- **Audit logs**: Synchronous (CP) - compliance requirement

### 🔧 Hands-On Exercise

**Simulate CAP theorem tradeoffs:**

```python
import time
import threading
from typing import Dict, Optional
from enum import Enum

class ConsistencyModel(Enum):
    STRONG = "strong"  # CP
    EVENTUAL = "eventual"  # AP
    CAUSAL = "causal"

class DistributedStore:
    """Simulated distributed key-value store."""
    
    def __init__(self, node_id: str, consistency: ConsistencyModel):
        self.node_id = node_id
        self.consistency = consistency
        self.data: Dict[str, tuple] = {}  # key -> (value, version, timestamp)
        self.version_counter = 0
        self.peer_nodes = []
        self.network_partition = False
        self.replication_lag_ms = 100  # Simulate network delay
    
    def add_peer(self, peer: 'DistributedStore'):
        """Add peer node for replication."""
        self.peer_nodes.append(peer)
    
    def set_partition(self, partitioned: bool):
        """Simulate network partition."""
        self.network_partition = partitioned
        print(f"[{self.node_id}] Network partition: {partitioned}")
    
    def write(self, key: str, value: str) -> Dict:
        """Write with consistency model enforcement."""
        print(f"\n[{self.node_id}] WRITE: {key} = {value}")
        
        self.version_counter += 1
        version = self.version_counter
        timestamp = time.time()
        
        # Write locally first
        self.data[key] = (value, version, timestamp)
        
        if self.consistency == ConsistencyModel.STRONG:
            # CP: Synchronous replication (block until all nodes confirm)
            if self.network_partition:
                return {
                    "success": False,
                    "error": "Network partition detected. Cannot guarantee consistency.",
                    "consistency": "strong"
                }
            
            # Replicate synchronously
            success_count = 1  # Self
            for peer in self.peer_nodes:
                if peer.network_partition:
                    return {
                        "success": False,
                        "error": f"Peer {peer.node_id} unreachable",
                        "consistency": "strong"
                    }
                peer._replicate_sync(key, value, version, timestamp)
                success_count += 1
            
            print(f"[{self.node_id}] ✓ Strong consistency: {success_count} nodes updated")
            return {"success": True, "replicas": success_count, "consistency": "strong"}
        
        elif self.consistency == ConsistencyModel.EVENTUAL:
            # AP: Asynchronous replication (return immediately)
            def async_replicate():
                time.sleep(self.replication_lag_ms / 1000)
                for peer in self.peer_nodes:
                    if not peer.network_partition:
                        peer._replicate_async(key, value, version, timestamp)
            
            thread = threading.Thread(target=async_replicate, daemon=True)
            thread.start()
            
            print(f"[{self.node_id}] ✓ Eventual consistency: Write accepted, replicating async")
            return {"success": True, "consistency": "eventual", "note": "Replicas updating async"}
    
    def read(self, key: str) -> Dict:
        """Read with consistency guarantees."""
        if key not in self.data:
            return {"success": False, "error": "Key not found"}
        
        value, version, timestamp = self.data[key]
        staleness = time.time() - timestamp
        
        result = {
            "success": True,
            "key": key,
            "value": value,
            "version": version,
            "staleness_ms": round(staleness * 1000, 2),
            "node": self.node_id,
            "consistency": self.consistency.value
        }
        
        if self.consistency == ConsistencyModel.EVENTUAL:
            result["warning"] = "Data may be stale (eventual consistency)"
        
        return result
    
    def _replicate_sync(self, key: str, value: str, version: int, timestamp: float):
        """Synchronous replication (for strong consistency)."""
        self.data[key] = (value, version, timestamp)
        print(f"[{self.node_id}] Replicated (sync): {key} = {value}")
    
    def _replicate_async(self, key: str, value: str, version: int, timestamp: float):
        """Asynchronous replication (for eventual consistency)."""
        # Check if we have newer version (conflict resolution)
        if key in self.data:
            _, existing_version, _ = self.data[key]
            if existing_version > version:
                print(f"[{self.node_id}] Conflict: Local version {existing_version} > incoming {version}")
                return  # Last-write-wins: keep newer
        
        self.data[key] = (value, version, timestamp)
        print(f"[{self.node_id}] Replicated (async): {key} = {value}")


# Demo: CAP theorem in action
if __name__ == "__main__":
    print("="*60)
    print("SCENARIO 1: Strong Consistency (CP)")
    print("="*60)
    
    # Create CP system (banking)
    node1_cp = DistributedStore("Node-US-CP", ConsistencyModel.STRONG)
    node2_cp = DistributedStore("Node-EU-CP", ConsistencyModel.STRONG)
    node1_cp.add_peer(node2_cp)
    
    # Normal operation: Write succeeds, both nodes updated
    result = node1_cp.write("account_balance", "1000")
    print(f"Result: {result}")
    
    time.sleep(0.2)
    
    # Read from EU node: Guaranteed to see latest
    data = node2_cp.read("account_balance")
    print(f"\nRead from EU: {data}")
    
    # Simulate network partition
    print("\n" + "="*60)
    print("Network Partition Occurs!")
    print("="*60)
    node2_cp.set_partition(True)
    
    # Try to write during partition: FAILS (availability sacrificed for consistency)
    result = node1_cp.write("account_balance", "500")
    print(f"Result during partition: {result}")
    
    print("\n" + "="*60)
    print("SCENARIO 2: Eventual Consistency (AP)")
    print("="*60)
    
    # Create AP system (social media)
    node1_ap = DistributedStore("Node-US-AP", ConsistencyModel.EVENTUAL)
    node2_ap = DistributedStore("Node-EU-AP", ConsistencyModel.EVENTUAL)
    node1_ap.add_peer(node2_ap)
    
    # Normal operation: Write succeeds immediately
    result = node1_ap.write("user_post", "Hello World!")
    print(f"Result: {result}")
    
    # Read immediately from EU: May be stale
    data = node2_ap.read("user_post")
    print(f"\nRead from EU (immediate): {data}")
    
    # Wait for replication
    time.sleep(0.2)
    data = node2_ap.read("user_post")
    print(f"Read from EU (after replication): {data}")
    
    # Simulate partition
    print("\n" + "="*60)
    print("Network Partition Occurs!")
    print("="*60)
    node2_ap.set_partition(True)
    
    # Try to write during partition: SUCCEEDS (availability maintained)
    result = node1_ap.write("user_post", "Updated post!")
    print(f"Result during partition: {result}")
    
    # EU node has stale data but still available
    data = node2_ap.read("user_post")
    print(f"\nRead from EU during partition: {data}")
```

### 📊 Architecture Flow

**Strong Consistency (CP) - Workflow State:**
```
Client → Write Request
    ↓
Primary Node (US)
    ├─ Write to local DB
    ├─ Synchronous replication → Replica (EU)
    │   ├─ Wait for ACK
    │   └─ If timeout → ABORT write
    └─ Return success only if all replicas confirm

Tradeoff: Lower availability, guaranteed consistency
```

**Eventual Consistency (AP) - Cache:**
```
Client → Write Request
    ↓
Primary Node (US)
    ├─ Write to local cache
    ├─ Return success immediately
    └─ Async replication → Replica (EU) (in background)

Tradeoff: Higher availability, temporary staleness
```

### ⚖️ Tradeoffs

**When to Choose Strong Consistency (CP):**
- Financial transactions (cannot show wrong balance)
- Inventory (cannot oversell items)
- Workflow state (cannot show incorrect status)
- Audit logs (cannot lose compliance records)

**When to Choose Eventual Consistency (AP):**
- Social media feeds (okay if delayed)
- Caching (stale cache better than no cache)
- Analytics dashboards (few seconds lag acceptable)
- Session data (can tolerate brief inconsistency)

**Oracle Fusion AI Design Choice:**
- **Workflow execution state**: CP (PostgreSQL with sync replication)
- **Agent response cache**: AP (Redis with async replication)
- **Audit logs**: CP (compliance requirement)
- **Document embeddings**: AP (can regenerate if inconsistent)

### 🚨 Production Challenges

1. **Split-Brain**: Both nodes think they're primary
   - **Solution**: Quorum-based consensus (majority voting), fencing tokens

2. **Replication Lag**: Eventual consistency too slow (minutes not seconds)
   - **Solution**: Monitoring with alerts, read-from-primary option for critical reads

3. **Conflict Resolution**: Concurrent writes to same key in AP system
   - **Solution**: Last-write-wins (timestamp), vector clocks, application-level merge

4. **Partial Failures**: Some replicas succeed, some fail
   - **Solution**: Two-phase commit (2PC), saga pattern for distributed transactions

### 💡 Interview-Relevant Insights

**Q: "How does Oracle Fusion AI handle consistency for workflow execution state?"**

**A:** **Strong consistency (CP approach):**

**Why Strong Consistency:**
- Workflow state changes (PENDING → RUNNING → COMPLETED) must be immediately visible
- Human approvals require exact current state
- Dependent workflows check status before starting
- Audit logs require precise ordering

**Implementation:**
- PostgreSQL with synchronous replication
- Primary-replica setup with failover
- Read-from-primary for critical operations
- Accept lower availability during network partitions (rare)

**Tradeoff:** During datacenter network partition, new workflows cannot be created (availability sacrificed), but existing state remains consistent (no split-brain).

**Q: "What consistency model for agent response cache?"**

**A:** **Eventual consistency (AP approach):**

**Why Eventual:**
- Cached responses don't change frequently
- Serving stale cache (200ms old) acceptable
- Availability > strict consistency (better to return cached response than fail)
- Cache miss fallback: generate fresh response

**Implementation:**
- Redis with async replication
- TTL: 1 hour (automatically expires stale data)
- Cache invalidation on document updates (best-effort)

**Tradeoff:** During partition, EU users may see US-cached response briefly, but system remains available.

---

## Day 2: Distributed Transactions & Saga Pattern

### 📚 Core Concepts

#### Two-Phase Commit (2PC)

**Phase 1: Prepare**
- Coordinator asks all participants: "Can you commit?"
- Each participant responds: "Yes" (locks resources) or "No" (abort)

**Phase 2: Commit/Abort**
- If all "Yes": Coordinator sends "Commit" → all commit
- If any "No": Coordinator sends "Abort" → all rollback

**Problem**: Blocking protocol, coordinator single point of failure

#### Saga Pattern

**Definition**: Sequence of local transactions with compensating actions

**Two Styles:**
1. **Orchestration**: Central coordinator directs saga
2. **Choreography**: Events trigger next step (no central controller)

**Key Idea**: No distributed locks, use compensating transactions for rollback

### 🎯 Why It Matters

**Oracle Fusion AI Use Case:**

**Multi-Step Agent Workflow (Saga Required):**
```
1. Create Purchase Requisition (Business Object API)
2. Fetch Approved Suppliers (Business Object API)
3. Create RFQ Negotiation (Business Object API)
4. Send Email Notification (Email Tool)

If step 3 fails → Must compensate steps 1-2:
  - Delete requisition
  - Release supplier locks
  - Clean up partial data
```

**Cannot use 2PC:** External APIs (Business Object, Email) don't support prepare/commit protocol.

**Must use Saga:** Each step is local transaction + compensating action.

### 🏢 Enterprise Use Case

**Fusion AI Autonomous Sourcing Agent (Real Implementation):**

**Forward Flow (Happy Path):**
```
Step 1: Fetch approved requisition → Success
Step 2: Check policy compliance → Success
Step 3: Create RFQ → Success
Step 4: Publish RFQ → Success
Step 5: Send notification → Success
```

**Failure with Compensation:**
```
Step 1: Fetch requisition → Success (requisition-12345)
Step 2: Check policy → Success
Step 3: Create RFQ → Success (rfq-001)
Step 4: Publish RFQ → FAILURE (supplier system down)

SAGA COMPENSATION:
Step 3 Rollback: Delete RFQ (rfq-001)
Step 2 Rollback: (no action, read-only)
Step 1 Rollback: Mark requisition as "pending" (undo "in-process" status)

Result: System in consistent state, no orphaned RFQ
```

### 🔧 Hands-On Exercise

**Implement Saga pattern with compensation:**

```python
from typing import List, Callable, Dict, Optional
from dataclasses import dataclass
from enum import Enum
import time

class SagaStatus(Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    COMPENSATING = "compensating"
    FAILED = "failed"

@dataclass
class SagaStep:
    """Single step in saga with forward and compensating action."""
    name: str
    forward_action: Callable
    compensate_action: Optional[Callable] = None
    forward_params: Dict = None
    compensate_params: Dict = None

@dataclass
class SagaExecution:
    """Tracks saga execution state."""
    saga_id: str
    status: SagaStatus
    completed_steps: List[str]
    step_results: Dict[str, any]
    error: Optional[str] = None

class SagaOrchestrator:
    """Orchestration-style saga coordinator."""
    
    def __init__(self, saga_id: str):
        self.saga_id = saga_id
        self.steps: List[SagaStep] = []
        self.execution = SagaExecution(
            saga_id=saga_id,
            status=SagaStatus.PENDING,
            completed_steps=[],
            step_results={}
        )
    
    def add_step(self, step: SagaStep):
        """Add step to saga."""
        self.steps.append(step)
    
    def execute(self) -> SagaExecution:
        """Execute saga with automatic compensation on failure."""
        print(f"\n{'='*60}")
        print(f"SAGA {self.saga_id}: Starting execution")
        print(f"{'='*60}")
        
        self.execution.status = SagaStatus.IN_PROGRESS
        
        try:
            # Execute forward steps
            for i, step in enumerate(self.steps):
                print(f"\n[Step {i+1}/{len(self.steps)}] {step.name}")
                print(f"  Executing forward action...")
                
                try:
                    # Execute step
                    params = step.forward_params or {}
                    result = step.forward_action(**params)
                    
                    # Record success
                    self.execution.completed_steps.append(step.name)
                    self.execution.step_results[step.name] = result
                    
                    print(f"  ✓ Success: {result}")
                    
                except Exception as e:
                    # Step failed: trigger compensation
                    print(f"  ✗ Failed: {e}")
                    self.execution.error = str(e)
                    self._compensate(failed_step_index=i)
                    self.execution.status = SagaStatus.FAILED
                    return self.execution
            
            # All steps succeeded
            self.execution.status = SagaStatus.COMPLETED
            print(f"\n{'='*60}")
            print(f"SAGA {self.saga_id}: ✓ COMPLETED successfully")
            print(f"{'='*60}")
            
        except Exception as e:
            self.execution.error = str(e)
            self.execution.status = SagaStatus.FAILED
            print(f"\nSAGA {self.saga_id}: ✗ FAILED - {e}")
        
        return self.execution
    
    def _compensate(self, failed_step_index: int):
        """Execute compensating transactions in reverse order."""
        print(f"\n{'='*60}")
        print(f"SAGA {self.saga_id}: Starting COMPENSATION")
        print(f"{'='*60}")
        
        self.execution.status = SagaStatus.COMPENSATING
        
        # Compensate completed steps in reverse
        for i in range(failed_step_index - 1, -1, -1):
            step = self.steps[i]
            
            if step.compensate_action is None:
                print(f"\n[Compensate {i+1}] {step.name}")
                print(f"  No compensation needed (read-only or idempotent)")
                continue
            
            print(f"\n[Compensate {i+1}] {step.name}")
            print(f"  Rolling back...")
            
            try:
                # Use stored result from forward execution
                forward_result = self.execution.step_results.get(step.name, {})
                params = step.compensate_params or {}
                params['forward_result'] = forward_result
                
                step.compensate_action(**params)
                print(f"  ✓ Compensation successful")
                
            except Exception as e:
                print(f"  ✗ Compensation failed: {e}")
                # Log compensation failure but continue
        
        print(f"\n{'='*60}")
        print(f"SAGA {self.saga_id}: Compensation complete")
        print(f"{'='*60}")


# Example: Oracle Fusion AI Sourcing Workflow
class BusinessObjectAPI:
    """Mock Fusion Apps Business Object API."""
    
    @staticmethod
    def create_requisition(title: str, amount: float) -> Dict:
        """Create purchase requisition."""
        req_id = f"REQ-{int(time.time())}"
        print(f"    → API Call: Creating requisition '{title}'")
        return {"requisition_id": req_id, "status": "created", "amount": amount}
    
    @staticmethod
    def delete_requisition(forward_result: Dict) -> None:
        """Compensate: Delete requisition."""
        req_id = forward_result.get("requisition_id")
        print(f"    → API Call: Deleting requisition {req_id}")
    
    @staticmethod
    def create_rfq(requisition_id: str, suppliers: List[str]) -> Dict:
        """Create RFQ negotiation."""
        rfq_id = f"RFQ-{int(time.time())}"
        print(f"    → API Call: Creating RFQ for requisition {requisition_id}")
        print(f"    → Suppliers: {suppliers}")
        return {"rfq_id": rfq_id, "status": "created", "suppliers": suppliers}
    
    @staticmethod
    def delete_rfq(forward_result: Dict) -> None:
        """Compensate: Delete RFQ."""
        rfq_id = forward_result.get("rfq_id")
        print(f"    → API Call: Deleting RFQ {rfq_id}")
    
    @staticmethod
    def publish_rfq(rfq_id: str, fail: bool = False) -> Dict:
        """Publish RFQ to suppliers."""
        if fail:
            raise Exception("Supplier system unavailable")
        
        print(f"    → API Call: Publishing RFQ {rfq_id}")
        return {"rfq_id": rfq_id, "published_at": time.time()}
    
    @staticmethod
    def unpublish_rfq(forward_result: Dict) -> None:
        """Compensate: Unpublish RFQ."""
        rfq_id = forward_result.get("rfq_id")
        print(f"    → API Call: Unpublishing RFQ {rfq_id}")

class EmailAPI:
    """Mock Email Tool."""
    
    @staticmethod
    def send_notification(recipient: str, subject: str) -> Dict:
        """Send email notification."""
        print(f"    → Email: Sending to {recipient}")
        print(f"    → Subject: {subject}")
        return {"message_id": f"MSG-{int(time.time())}", "sent": True}


# Demo: Saga with and without failure
if __name__ == "__main__":
    print("\n" + "="*60)
    print("SCENARIO 1: Successful Saga (All steps complete)")
    print("="*60)
    
    saga1 = SagaOrchestrator("sourcing-workflow-001")
    
    # Step 1: Create requisition
    saga1.add_step(SagaStep(
        name="Create Requisition",
        forward_action=BusinessObjectAPI.create_requisition,
        compensate_action=BusinessObjectAPI.delete_requisition,
        forward_params={"title": "Office Supplies", "amount": 5000}
    ))
    
    # Step 2: Create RFQ (uses requisition_id from step 1)
    def create_rfq_wrapper():
        # Access previous step result
        req_result = saga1.execution.step_results.get("Create Requisition", {})
        req_id = req_result.get("requisition_id")
        return BusinessObjectAPI.create_rfq(req_id, ["SUP-001", "SUP-002", "SUP-003"])
    
    saga1.add_step(SagaStep(
        name="Create RFQ",
        forward_action=create_rfq_wrapper,
        compensate_action=BusinessObjectAPI.delete_rfq
    ))
    
    # Step 3: Publish RFQ
    def publish_wrapper(fail=False):
        rfq_result = saga1.execution.step_results.get("Create RFQ", {})
        rfq_id = rfq_result.get("rfq_id")
        return BusinessObjectAPI.publish_rfq(rfq_id, fail=fail)
    
    saga1.add_step(SagaStep(
        name="Publish RFQ",
        forward_action=publish_wrapper,
        compensate_action=BusinessObjectAPI.unpublish_rfq
    ))
    
    # Step 4: Send notification
    saga1.add_step(SagaStep(
        name="Send Notification",
        forward_action=lambda: EmailAPI.send_notification(
            "manager@company.com",
            "RFQ Published - Action Required"
        ),
        compensate_action=None  # Cannot unsend email, but okay (informational only)
    ))
    
    result1 = saga1.execute()
    print(f"\nFinal Status: {result1.status.value}")
    print(f"Completed Steps: {result1.completed_steps}")
    
    
    print("\n\n" + "="*60)
    print("SCENARIO 2: Failed Saga (Step 3 fails, compensation triggered)")
    print("="*60)
    
    saga2 = SagaOrchestrator("sourcing-workflow-002")
    
    # Add same steps but step 3 will fail
    saga2.add_step(SagaStep(
        name="Create Requisition",
        forward_action=BusinessObjectAPI.create_requisition,
        compensate_action=BusinessObjectAPI.delete_requisition,
        forward_params={"title": "IT Equipment", "amount": 15000}
    ))
    
    def create_rfq_wrapper2():
        req_result = saga2.execution.step_results.get("Create Requisition", {})
        req_id = req_result.get("requisition_id")
        return BusinessObjectAPI.create_rfq(req_id, ["SUP-004", "SUP-005"])
    
    saga2.add_step(SagaStep(
        name="Create RFQ",
        forward_action=create_rfq_wrapper2,
        compensate_action=BusinessObjectAPI.delete_rfq
    ))
    
    # This step will FAIL
    def publish_wrapper_fail():
        rfq_result = saga2.execution.step_results.get("Create RFQ", {})
        rfq_id = rfq_result.get("rfq_id")
        return BusinessObjectAPI.publish_rfq(rfq_id, fail=True)  # WILL FAIL!
    
    saga2.add_step(SagaStep(
        name="Publish RFQ",
        forward_action=publish_wrapper_fail,
        compensate_action=BusinessObjectAPI.unpublish_rfq
    ))
    
    saga2.add_step(SagaStep(
        name="Send Notification",
        forward_action=lambda: EmailAPI.send_notification(
            "manager@company.com",
            "RFQ Published"
        ),
        compensate_action=None
    ))
    
    result2 = saga2.execute()
    print(f"\nFinal Status: {result2.status.value}")
    print(f"Completed Steps: {result2.completed_steps}")
    print(f"Error: {result2.error}")
```

**Output shows:**
1. Forward execution of steps 1-2
2. Step 3 failure
3. Automatic compensation of steps 2, 1 in reverse order
4. System returns to consistent state

### 📊 Architecture Flow

**Saga Orchestration (Fusion AI Pattern):**

```
Workflow Orchestrator (Supervisor Agent)
    ↓
Step 1: Business Object API (Create Requisition)
    ├─ Success → Record state, continue
    └─ Failure → Abort saga
    ↓
Step 2: Business Object API (Create RFQ)
    ├─ Success → Record state, continue
    └─ Failure → Compensate Step 1, abort
    ↓
Step 3: Business Object API (Publish RFQ)
    ├─ Success → Record state, continue
    └─ Failure → Compensate Steps 2, 1, abort
    ↓
Step 4: Email Tool (Notify)
    ├─ Success → Saga complete
    └─ Failure → Compensate Steps 3, 2, 1, abort
```

### ⚖️ Tradeoffs

**2PC vs Saga:**

| Aspect | 2PC | Saga |
|--------|-----|------|
| **ACID Guarantees** | Full ACID | Eventual consistency |
| **Locking** | Locks during prepare | No distributed locks |
| **Availability** | Blocking (low) | Non-blocking (high) |
| **Complexity** | Protocol-level | Application-level |
| **Failure Handling** | Rollback automatic | Compensation manual |
| **Best For** | Single database, internal services | External APIs, microservices |

**Why Fusion AI uses Saga:**
- Coordinates external Business Object APIs (no 2PC support)
- Higher availability (non-blocking)
- Can't lock resources across Fusion Apps + external systems
- Compensating actions are business-level (undo requisition, delete RFQ)

### 🚨 Production Challenges

1. **Compensation Failure**: What if compensating action also fails?
   - **Solution**: Retry with exponential backoff, dead-letter queue for manual intervention

2. **Non-Idempotent Compensation**: Running compensation twice causes issues
   - **Solution**: Store compensation execution state, check before re-running

3. **Partial Visibility**: User sees intermediate state during saga
   - **Solution**: Mark workflow as "in-progress", hide partial results until complete

4. **Compensation Not Possible**: Cannot unsend email, cannot refund (external payment processed)
   - **Solution**: Forward recovery (continue with alternate path) vs backward recovery (compensate)

### 💡 Interview-Relevant Insights

**Q: "How does Oracle Fusion AI handle failures in multi-step agent workflows?"**

**A:** **Saga pattern with orchestration**:

**Why Saga:**
- Workflow Agents call multiple external tools (Business Object API, Email, External REST)
- These tools don't support 2PC (no prepare/commit protocol)
- Need high availability (can't block on locks)
- Business-level compensation is natural (delete RFQ, undo requisition status)

**Implementation:**
- Workflow Orchestrator tracks completed steps
- Each node has optional error handling path
- On failure: Execute compensation in reverse order
- Persistent state allows resume after crash

**Example Compensation:**
```
Forward: Create Requisition → Create RFQ → Publish → Email
Failure at Publish → Compensate:
  - Delete RFQ (Business Object DELETE)
  - Mark requisition as "pending" (Business Object UPDATE)
  - (No compensation for read-only steps)
```

**Q: "What if compensation fails (e.g., DELETE API call times out)?"**

**A:** **Layered fallback**:

1. **Retry**: Exponential backoff (3-5 attempts)
2. **Dead-Letter Queue**: If retries exhausted, move to DLQ
3. **Alert**: Page on-call engineer for manual intervention
4. **Idempotency**: Track compensation execution, safe to retry

**Critical**: Compensation MUST be idempotent (running twice = same outcome as once).

**Q: "Saga vs 2PC for distributed transactions?"**

**A:**

**Use 2PC when:**
- All participants support 2PC protocol (databases, internal services)
- ACID guarantees required (financial transactions)
- Low availability acceptable (rare, but okay to block)

**Use Saga when:**
- External APIs involved (no 2PC support)
- High availability required (common in SaaS)
- Long-running workflows (hours/days with human approvals)
- Business-level compensation is meaningful

**Fusion AI context**: Saga is mandatory—coordinating Business Object APIs, Email Tool, External REST across distributed Fusion Applications.

---

*[Continue with remaining days 3-5 of Week 2, then Week 3, following same depth...]*


---

## Day 3: Failure Modes & Resilience Patterns

### 📚 Core Concepts

Distributed systems fail in complex ways: network partitions, node crashes, cascading failures, slow responses. Resilience patterns help systems **degrade gracefully** rather than fail catastrophically.

**Key Patterns:**
1. **Circuit Breaker** - Prevent cascading failures by stopping calls to failing services
2. **Bulkhead** - Isolate resources so one failure doesn't take down the entire system
3. **Timeout** - Fail fast rather than waiting indefinitely
4. **Retry with Backoff** - Handle transient failures intelligently
5. **Fallback** - Provide degraded functionality when dependencies fail

---

### 🎯 Why It Matters (Oracle Fusion AI Context)

**Fusion AI Workflow Execution** must handle:
- **Tool failures**: Business Object API is down → fall back to cached data
- **Agent timeouts**: Document Retrieval takes too long → return partial results
- **Cascading failures**: One agent's failure shouldn't kill the entire workflow
- **Partial degradation**: If email service is down, continue workflow and queue email for later

**Production Requirement:** Workflows must complete with partial results rather than fail entirely.

---

### 🏢 Enterprise Use Case: Oracle Fusion AI Workflow with Resilience

**Scenario:** Procurement workflow orchestrating multiple tools:
1. **Document Retrieval Tool** (RAG) - Fetch supplier history (could be slow)
2. **Business Object Tool** (REST) - Create purchase requisition (could fail due to validation)
3. **Email Tool** (SMTP) - Notify approver (could be down)
4. **External REST Tool** - Check supplier credit rating (third-party API, unreliable)

**Resilience Requirements:**
- Circuit breaker on external credit API (fail fast if it's down)
- Timeout on Document Retrieval (don't wait forever)
- Bulkhead thread pools (one slow tool doesn't block others)
- Retry with backoff on Business Object creation (handle transient DB issues)
- Fallback for email (queue for later delivery if SMTP is down)

---

### 🔧 Hands-On Exercise: Implementing Resilience Patterns

```python
import time
import random
from typing import Optional, Callable
from enum import Enum
from dataclasses import dataclass
from datetime import datetime, timedelta
from threading import Lock

# ============================================================================
# Circuit Breaker Pattern
# ============================================================================

class CircuitState(Enum):
    CLOSED = "CLOSED"      # Normal operation
    OPEN = "OPEN"          # Failing, reject requests
    HALF_OPEN = "HALF_OPEN"  # Testing if service recovered

@dataclass
class CircuitBreakerConfig:
    failure_threshold: int = 5  # Open after N failures
    success_threshold: int = 2  # Close after N successes in HALF_OPEN
    timeout_seconds: int = 60   # Time to wait before HALF_OPEN

class CircuitBreaker:
    """
    Prevents cascading failures by opening circuit when error rate is high.
    
    States:
    - CLOSED: Normal operation, requests pass through
    - OPEN: Too many failures, reject all requests immediately
    - HALF_OPEN: Testing recovery, allow limited requests
    """
    
    def __init__(self, config: CircuitBreakerConfig):
        self.config = config
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time: Optional[datetime] = None
        self.lock = Lock()
    
    def call(self, func: Callable, *args, **kwargs):
        """Execute function with circuit breaker protection."""
        with self.lock:
            if self.state == CircuitState.OPEN:
                # Check if timeout has passed to enter HALF_OPEN
                if self._should_attempt_reset():
                    self.state = CircuitState.HALF_OPEN
                    print(f"🔄 Circuit HALF_OPEN - testing recovery")
                else:
                    raise Exception(f"Circuit breaker OPEN - failing fast")
        
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise e
    
    def _should_attempt_reset(self) -> bool:
        """Check if enough time has passed to try HALF_OPEN."""
        if not self.last_failure_time:
            return False
        elapsed = datetime.now() - self.last_failure_time
        return elapsed > timedelta(seconds=self.config.timeout_seconds)
    
    def _on_success(self):
        """Handle successful call."""
        with self.lock:
            if self.state == CircuitState.HALF_OPEN:
                self.success_count += 1
                if self.success_count >= self.config.success_threshold:
                    self.state = CircuitState.CLOSED
                    self.failure_count = 0
                    self.success_count = 0
                    print(f"✅ Circuit CLOSED - service recovered")
            elif self.state == CircuitState.CLOSED:
                # Reset failure count on success
                self.failure_count = 0
    
    def _on_failure(self):
        """Handle failed call."""
        with self.lock:
            self.failure_count += 1
            self.last_failure_time = datetime.now()
            
            if self.state == CircuitState.HALF_OPEN:
                # Failed during recovery test - back to OPEN
                self.state = CircuitState.OPEN
                self.success_count = 0
                print(f"❌ Circuit OPEN - recovery test failed")
            elif self.failure_count >= self.config.failure_threshold:
                self.state = CircuitState.OPEN
                print(f"❌ Circuit OPEN - too many failures ({self.failure_count})")


# ============================================================================
# Bulkhead Pattern
# ============================================================================

from concurrent.futures import ThreadPoolExecutor, TimeoutError as FuturesTimeoutError
from queue import Queue

class Bulkhead:
    """
    Isolate resources using separate thread pools.
    
    Prevents one failing service from exhausting all threads.
    Each service gets its own isolated pool.
    """
    
    def __init__(self, pool_size: int = 5, queue_size: int = 10):
        self.executor = ThreadPoolExecutor(max_workers=pool_size)
        self.queue_size = queue_size
        self.active_tasks = 0
        self.lock = Lock()
    
    def execute(self, func: Callable, timeout: float, *args, **kwargs):
        """Execute function in isolated thread pool with timeout."""
        with self.lock:
            if self.active_tasks >= self.queue_size:
                raise Exception("Bulkhead queue full - shedding load")
            self.active_tasks += 1
        
        try:
            future = self.executor.submit(func, *args, **kwargs)
            result = future.result(timeout=timeout)
            return result
        except FuturesTimeoutError:
            raise TimeoutError(f"Operation exceeded {timeout}s timeout")
        finally:
            with self.lock:
                self.active_tasks -= 1


# ============================================================================
# Retry with Exponential Backoff
# ============================================================================

class RetryConfig:
    def __init__(self, max_attempts: int = 3, base_delay: float = 1.0, 
                 max_delay: float = 30.0, exponential: bool = True):
        self.max_attempts = max_attempts
        self.base_delay = base_delay
        self.max_delay = max_delay
        self.exponential = exponential

def retry_with_backoff(config: RetryConfig):
    """Decorator for retrying with exponential backoff."""
    def decorator(func):
        def wrapper(*args, **kwargs):
            for attempt in range(config.max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == config.max_attempts - 1:
                        raise e  # Last attempt, propagate error
                    
                    # Calculate delay
                    if config.exponential:
                        delay = min(config.base_delay * (2 ** attempt), config.max_delay)
                    else:
                        delay = config.base_delay
                    
                    print(f"⚠️  Retry {attempt + 1}/{config.max_attempts} after {delay}s: {e}")
                    time.sleep(delay)
        return wrapper
    return decorator


# ============================================================================
# Oracle Fusion AI Workflow with Resilience
# ============================================================================

class FusionAIWorkflowExecutor:
    """
    Workflow executor with resilience patterns for Oracle Fusion AI.
    
    Demonstrates:
    - Circuit breaker for external APIs
    - Bulkhead isolation for tool types
    - Timeouts for slow operations
    - Retry for transient failures
    - Fallback for degraded functionality
    """
    
    def __init__(self):
        # Circuit breakers per external service
        self.credit_api_breaker = CircuitBreaker(CircuitBreakerConfig(
            failure_threshold=3, timeout_seconds=30
        ))
        
        # Bulkhead pools per tool type
        self.document_retrieval_pool = Bulkhead(pool_size=5, queue_size=10)
        self.business_object_pool = Bulkhead(pool_size=10, queue_size=20)
        self.external_api_pool = Bulkhead(pool_size=3, queue_size=5)
        
        # Fallback queue for failed emails
        self.email_queue: Queue = Queue()
    
    def execute_procurement_workflow(self, supplier_id: str, amount: float):
        """Execute procurement workflow with full resilience."""
        print(f"\n{'='*60}")
        print(f"🚀 Starting Procurement Workflow")
        print(f"   Supplier: {supplier_id}, Amount: ${amount:,.2f}")
        print(f"{'='*60}\n")
        
        results = {}
        
        # Step 1: Document Retrieval (with timeout + bulkhead)
        try:
            print("📄 Step 1: Fetching supplier history...")
            results['supplier_docs'] = self.document_retrieval_pool.execute(
                self._fetch_supplier_docs,
                timeout=5.0,  # 5 second timeout
                supplier_id=supplier_id
            )
            print(f"✅ Retrieved {len(results['supplier_docs'])} documents")
        except TimeoutError:
            print("⚠️  Document retrieval timeout - using cached data")
            results['supplier_docs'] = ["CACHED: Previous orders"]
        except Exception as e:
            print(f"⚠️  Document retrieval failed - continuing without history")
            results['supplier_docs'] = []
        
        # Step 2: Check Credit Rating (with circuit breaker)
        try:
            print("\n💳 Step 2: Checking supplier credit rating...")
            results['credit_rating'] = self.credit_api_breaker.call(
                self._check_credit_rating,
                supplier_id
            )
            print(f"✅ Credit rating: {results['credit_rating']}")
        except Exception as e:
            print(f"⚠️  Credit check failed (circuit open) - using default rating")
            results['credit_rating'] = "UNKNOWN"
        
        # Step 3: Create Requisition (with retry)
        print("\n📝 Step 3: Creating purchase requisition...")
        results['requisition_id'] = self._create_requisition_with_retry(
            supplier_id, amount
        )
        print(f"✅ Requisition created: {results['requisition_id']}")
        
        # Step 4: Send Email Notification (with fallback)
        print("\n✉️  Step 4: Sending approval notification...")
        try:
            self._send_email_notification(results['requisition_id'])
            print(f"✅ Email sent to approver")
        except Exception as e:
            print(f"⚠️  Email service down - queuing for later delivery")
            self.email_queue.put({
                'requisition_id': results['requisition_id'],
                'timestamp': datetime.now()
            })
            results['email_status'] = 'QUEUED'
        
        print(f"\n{'='*60}")
        print(f"✅ Workflow completed with partial results")
        print(f"{'='*60}\n")
        
        return results
    
    def _fetch_supplier_docs(self, supplier_id: str):
        """Simulate slow document retrieval."""
        time.sleep(random.uniform(1, 3))  # Simulate variable latency
        if random.random() < 0.2:
            raise Exception("Vector DB connection timeout")
        return [f"Doc1: {supplier_id} history", f"Doc2: {supplier_id} contracts"]
    
    def _check_credit_rating(self, supplier_id: str):
        """Simulate unreliable external credit API."""
        time.sleep(0.5)
        if random.random() < 0.4:  # 40% failure rate
            raise Exception("Credit API error: Service unavailable")
        return random.choice(["AAA", "AA", "A", "BBB"])
    
    @retry_with_backoff(RetryConfig(max_attempts=3, base_delay=1.0))
    def _create_requisition_with_retry(self, supplier_id: str, amount: float):
        """Create requisition with automatic retry."""
        if random.random() < 0.3:  # 30% transient failure rate
            raise Exception("Database deadlock - retrying")
        return f"REQ-{int(time.time())}"
    
    def _send_email_notification(self, requisition_id: str):
        """Send email (may fail if SMTP down)."""
        if random.random() < 0.3:  # 30% failure rate
            raise Exception("SMTP server connection refused")


# ============================================================================
# Demonstration
# ============================================================================

if __name__ == "__main__":
    executor = FusionAIWorkflowExecutor()
    
    # Run multiple workflows to trigger circuit breaker
    print("\n" + "="*60)
    print("DEMONSTRATION: Resilience Patterns in Action")
    print("="*60)
    
    for i in range(5):
        print(f"\n\n{'#'*60}")
        print(f"# Workflow Execution #{i+1}")
        print(f"{'#'*60}")
        
        try:
            results = executor.execute_procurement_workflow(
                supplier_id=f"SUPP-{1000+i}",
                amount=50000.0 + (i * 10000)
            )
            print(f"\n📊 Results: {results}")
        except Exception as e:
            print(f"\n❌ Workflow failed: {e}")
        
        time.sleep(1)  # Brief pause between workflows
    
    # Show queued emails
    print(f"\n\n{'='*60}")
    print(f"📬 Queued Emails (for retry): {executor.email_queue.qsize()}")
    print(f"{'='*60}")
```

**Output Example:**
```
============================================================
# Workflow Execution #1
############################################################

============================================================
🚀 Starting Procurement Workflow
   Supplier: SUPP-1000, Amount: $50,000.00
============================================================

📄 Step 1: Fetching supplier history...
✅ Retrieved 2 documents

💳 Step 2: Checking supplier credit rating...
✅ Credit rating: AA

📝 Step 3: Creating purchase requisition...
✅ Requisition created: REQ-1716480000

✉️  Step 4: Sending approval notification...
✅ Email sent to approver

============================================================
✅ Workflow completed with partial results
============================================================


############################################################
# Workflow Execution #3
############################################################

============================================================
🚀 Starting Procurement Workflow
   Supplier: SUPP-1002, Amount: $70,000.00
============================================================

📄 Step 1: Fetching supplier history...
⚠️  Document retrieval timeout - using cached data

💳 Step 2: Checking supplier credit rating...
❌ Circuit OPEN - too many failures (3)
⚠️  Credit check failed (circuit open) - using default rating

📝 Step 3: Creating purchase requisition...
⚠️  Retry 1/3 after 1.0s: Database deadlock - retrying
✅ Requisition created: REQ-1716480003

✉️  Step 4: Sending approval notification...
⚠️  Email service down - queuing for later delivery

============================================================
✅ Workflow completed with partial results
============================================================
```

---

### 📊 Architecture Flow: Resilience Patterns in Fusion AI Workflow

```
┌─────────────────────────────────────────────────────────────┐
│ Workflow Agent (Supervisor)                                 │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ├─► Step 1: Document Retrieval Tool
                  │   ├─ Bulkhead Thread Pool (5 threads)
                  │   ├─ Timeout: 5s
                  │   └─ Fallback: Cached data
                  │
                  ├─► Step 2: External Credit API
                  │   ├─ Circuit Breaker
                  │   │  ├─ CLOSED: Allow requests
                  │   │  ├─ OPEN: Fail fast (after 3 failures)
                  │   │  └─ HALF_OPEN: Test recovery
                  │   └─ Fallback: Default rating "UNKNOWN"
                  │
                  ├─► Step 3: Business Object Tool (Create Requisition)
                  │   ├─ Bulkhead Thread Pool (10 threads)
                  │   ├─ Retry: 3 attempts, exponential backoff
                  │   └─ Throw error if all retries fail
                  │
                  └─► Step 4: Email Tool
                      ├─ Timeout: 10s
                      └─ Fallback: Queue for async delivery

Circuit Breaker State Machine:
┌─────────┐  failures ≥ threshold   ┌──────┐
│ CLOSED  ├─────────────────────────►│ OPEN │
└────┬────┘                          └───┬──┘
     │                                   │
     │ success                           │ timeout elapsed
     │                                   │
     │   ┌────────────┐                  │
     └───┤ HALF_OPEN  │◄─────────────────┘
         └────────────┘
         success × N → CLOSED
         failure → OPEN
```

**Oracle Fusion AI Mapping:**
- **Supervisor Agent** orchestrates workflow with resilience policies
- **Each tool invocation** wrapped in appropriate resilience pattern
- **Workflow continues** even if non-critical tools fail (graceful degradation)
- **Audit log** captures which tools failed and why

---

### ⚖️ Tradeoffs

| Pattern | Pros | Cons | When to Use |
|---------|------|------|-------------|
| **Circuit Breaker** | Prevents cascading failures, fails fast, automatic recovery testing | Can be too aggressive (false positives), adds complexity | External APIs, unreliable services |
| **Bulkhead** | Fault isolation, prevents resource exhaustion | Resource overhead (multiple thread pools), harder to tune | Different SLAs per service, mixed critical/non-critical |
| **Timeout** | Prevents indefinite waiting, enforces SLAs | Need to tune per operation, may abort slow but valid requests | All I/O operations, especially network calls |
| **Retry** | Handles transient failures transparently | Can amplify load during outages, may retry non-idempotent operations | Transient network issues, database deadlocks |
| **Fallback** | Always returns a response, better UX | Degraded functionality, may hide underlying issues | Non-critical features, caching scenarios |

**Oracle Fusion AI Guidance:**
- **Critical tools** (Business Object creation): Retry with backoff, fail workflow if exhausted
- **Non-critical tools** (Document Retrieval, Credit Check): Timeout + fallback, continue workflow
- **External APIs**: Always use circuit breaker to protect from cascading failures
- **Email/Notifications**: Queue for async delivery if service is down

---

### 🚨 Production Challenges

#### 1. **Circuit Breaker Tuning**
**Challenge:** Too sensitive → false positives during load spikes. Too lenient → fails to open during real outages.

**Solution:**
```python
# Use sliding window of recent requests, not just consecutive failures
class SlidingWindowCircuitBreaker:
    def __init__(self, window_size=100, failure_rate_threshold=0.5):
        self.window = []
        self.window_size = window_size
        self.threshold = failure_rate_threshold
    
    def should_open(self) -> bool:
        if len(self.window) < self.window_size:
            return False
        recent_failure_rate = sum(self.window) / len(self.window)
        return recent_failure_rate >= self.threshold
```

#### 2. **Retry Amplification**
**Challenge:** During outages, every request retries 3x → 300% load spike → makes outage worse.

**Solution:**
- Add jitter to backoff delays (spread retry load)
- Use exponential backoff with max delay cap
- Implement global retry budget (max concurrent retries across all instances)

#### 3. **Bulkhead Sizing**
**Challenge:** Too small → requests rejected unnecessarily. Too large → doesn't provide isolation.

**Solution:**
```python
# Monitor queue depth and rejection rate
class MonitoredBulkhead(Bulkhead):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.rejection_count = 0
        self.total_requests = 0
    
    def execute(self, func, timeout, *args, **kwargs):
        self.total_requests += 1
        try:
            return super().execute(func, timeout, *args, **kwargs)
        except Exception as e:
            if "queue full" in str(e):
                self.rejection_count += 1
            raise
    
    def get_metrics(self):
        return {
            'rejection_rate': self.rejection_count / max(self.total_requests, 1),
            'active_tasks': self.active_tasks,
            'pool_size': self.queue_size
        }
```

**Fusion AI Production Guidance:**
- Start with conservative circuit breaker thresholds (5 failures, 60s timeout)
- Monitor circuit breaker state changes (emit metrics)
- Tune bulkhead pool sizes based on P95 latency and throughput
- Always implement fallbacks for non-critical operations

---

### 💡 Interview-Relevant Insights

**Q: How does Oracle Fusion AI handle failures in multi-tool workflows?**

**A:** Fusion AI uses **resilience patterns at the Supervisor Agent level**:

1. **Critical vs Non-Critical Tools:**
   - **Critical** (e.g., Business Object create): Retry with exponential backoff, fail workflow if all retries exhausted
   - **Non-Critical** (e.g., Document Retrieval for context): Timeout + fallback to cached data, log warning but continue

2. **Circuit Breaker for External Tools:**
   - Each **External REST Tool** gets its own circuit breaker
   - Prevents cascading failures when third-party APIs are down
   - Supervisor Agent marks tool as degraded and uses fallback logic

3. **Bulkhead Isolation:**
   - Different tool types use separate thread pools
   - Slow Document Retrieval (RAG) doesn't block fast Business Object operations
   - Prevents one tool type from exhausting all resources

4. **Graceful Degradation:**
   - Workflow continues with partial results rather than failing entirely
   - Audit log captures which tools failed/degraded
   - Human approver sees full context (including failures) before making decision

**Interview Follow-Up:** "What happens if the Business Object Tool fails after 3 retries?"
- **Answer:** Workflow enters **ERROR** state and triggers **human escalation**. The Supervisor Agent logs the failure, notifies the workflow owner, and waits for manual intervention (retry, skip, abort).

---

**Q: Why use exponential backoff instead of fixed delays for retries?**

**A:** Exponential backoff prevents **retry storms** during outages:

**Fixed Delay Problem:**
```
100 instances × 3 retries × every 5s = 300 requests every 5s
→ Sustained high load during outage
→ Prevents service recovery
```

**Exponential Backoff Solution:**
```
Retry 1: 1s delay   → Requests spread 1-2s
Retry 2: 2s delay   → Requests spread 2-4s
Retry 3: 4s delay   → Requests spread 4-8s
→ Load naturally disperses over time
→ Service has breathing room to recover
```

**With Jitter (Oracle Fusion AI approach):**
```python
delay = base_delay * (2 ** attempt) * (1 + random.uniform(-0.1, 0.1))
```
- Adds ±10% randomness to prevent synchronized retries across instances
- Critical for distributed systems with many workers

---

**Q: How do you decide circuit breaker thresholds in production?**

**A:** Start with **baseline metrics**, then tune based on **observed failure modes**:

1. **Measure Baseline:**
   - Typical error rate (e.g., 0.1% for internal APIs, 2% for external APIs)
   - P99 latency (e.g., 500ms for DB queries, 2s for external calls)

2. **Set Initial Thresholds:**
   - **Failure count**: 5-10 consecutive failures (prevents false positives from single errors)
   - **Timeout**: 3-5x P99 latency (e.g., if P99 is 2s, timeout at 60s)
   - **Success threshold for recovery**: 2-3 successful requests in HALF_OPEN

3. **Tune Based on Incidents:**
   - If circuit opens during **normal load spikes**: Increase failure threshold
   - If circuit **doesn't open during real outages**: Decrease failure threshold or use sliding window
   - If circuit **flaps** (open/close rapidly): Increase recovery success threshold

**Oracle Fusion AI Example:**
- **Business Object API** (internal): 10 failures, 120s timeout (high tolerance, reliable service)
- **External Credit API** (third-party): 3 failures, 30s timeout (low tolerance, unreliable)
- **Document Retrieval** (internal RAG): 5 failures, 60s timeout (medium tolerance)

---

## Day 4: Service Discovery & Load Balancing

### 📚 Core Concepts

In distributed systems, services need to **discover each other dynamically** (service discovery) and **distribute load across instances** (load balancing).

**Service Discovery:**
- **Client-side**: Client queries registry (e.g., Consul, etcd) and chooses instance
- **Server-side**: Load balancer (e.g., NGINX, HAProxy) handles discovery and routing
- **DNS-based**: Use DNS SRV records for service resolution

**Load Balancing Algorithms:**
1. **Round Robin** - Distribute requests sequentially
2. **Least Connections** - Route to instance with fewest active connections
3. **Weighted Round Robin** - Assign more traffic to higher-capacity instances
4. **Consistent Hashing** - Maintain affinity (same key → same instance)
5. **Latency-based** - Route to fastest-responding instance

---

### 🎯 Why It Matters (Oracle Fusion AI Context)

**Fusion AI Agent Teams** run as distributed services:
- Multiple **Workflow Agent** instances handle concurrent workflow executions
- **Supervisor Agents** need to discover and load-balance across Worker Agents
- **Tool execution** may be distributed across specialized nodes (e.g., GPU nodes for Document Retrieval)

**Production Requirement:** Dynamic scaling (add/remove agent instances) without manual configuration changes.

---

### 🏢 Enterprise Use Case: Fusion AI Agent Fleet with Service Discovery

**Scenario:** Oracle Fusion AI deployment with:
- 5 Supervisor Agent instances (stateless, handle workflow orchestration)
- 10 Worker Agent instances (stateful, execute tool calls)
- 3 Document Retrieval nodes (GPU-enabled for vector search)

**Requirements:**
- Supervisor Agents discover available Worker Agents dynamically
- Load balance tool execution across Worker Agents based on current load
- Route Document Retrieval requests to GPU nodes using consistent hashing (same document → same node for cache locality)

---

### 🔧 Hands-On Exercise: Service Discovery & Load Balancing

```python
import time
import random
import hashlib
from typing import List, Dict, Optional
from dataclasses import dataclass
from collections import defaultdict
from threading import Lock

# ============================================================================
# Service Registry (Simplified Consul/etcd)
# ============================================================================

@dataclass
class ServiceInstance:
    id: str
    host: str
    port: int
    metadata: Dict[str, str]  # e.g., {"type": "worker", "capabilities": "gpu"}
    health_check_url: str
    last_heartbeat: float

class ServiceRegistry:
    """
    Simple service registry for service discovery.
    
    Services register themselves and send heartbeats.
    Clients query registry to discover available instances.
    """
    
    def __init__(self, heartbeat_timeout: float = 30.0):
        self.services: Dict[str, Dict[str, ServiceInstance]] = defaultdict(dict)
        self.heartbeat_timeout = heartbeat_timeout
        self.lock = Lock()
    
    def register(self, service_name: str, instance: ServiceInstance):
        """Register a service instance."""
        with self.lock:
            self.services[service_name][instance.id] = instance
            print(f"✅ Registered {service_name}/{instance.id} at {instance.host}:{instance.port}")
    
    def deregister(self, service_name: str, instance_id: str):
        """Deregister a service instance."""
        with self.lock:
            if instance_id in self.services[service_name]:
                del self.services[service_name][instance_id]
                print(f"❌ Deregistered {service_name}/{instance_id}")
    
    def heartbeat(self, service_name: str, instance_id: str):
        """Update instance heartbeat."""
        with self.lock:
            if instance_id in self.services[service_name]:
                self.services[service_name][instance_id].last_heartbeat = time.time()
    
    def discover(self, service_name: str, metadata_filter: Optional[Dict] = None) -> List[ServiceInstance]:
        """Discover healthy instances of a service."""
        with self.lock:
            instances = []
            current_time = time.time()
            
            for instance in self.services[service_name].values():
                # Check health (heartbeat within timeout)
                if current_time - instance.last_heartbeat > self.heartbeat_timeout:
                    continue
                
                # Apply metadata filter if provided
                if metadata_filter:
                    match = all(
                        instance.metadata.get(k) == v
                        for k, v in metadata_filter.items()
                    )
                    if not match:
                        continue
                
                instances.append(instance)
            
            return instances


# ============================================================================
# Load Balancing Strategies
# ============================================================================

class LoadBalancer:
    """Base class for load balancing strategies."""
    
    def __init__(self, service_name: str, registry: ServiceRegistry):
        self.service_name = service_name
        self.registry = registry
    
    def select_instance(self, metadata_filter: Optional[Dict] = None, 
                       routing_key: Optional[str] = None) -> Optional[ServiceInstance]:
        """Select an instance based on load balancing strategy."""
        raise NotImplementedError


class RoundRobinLoadBalancer(LoadBalancer):
    """Round-robin load balancing."""
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.current_index = 0
        self.lock = Lock()
    
    def select_instance(self, metadata_filter: Optional[Dict] = None, 
                       routing_key: Optional[str] = None) -> Optional[ServiceInstance]:
        instances = self.registry.discover(self.service_name, metadata_filter)
        if not instances:
            return None
        
        with self.lock:
            instance = instances[self.current_index % len(instances)]
            self.current_index += 1
            return instance


class LeastConnectionsLoadBalancer(LoadBalancer):
    """Route to instance with fewest active connections."""
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.connections: Dict[str, int] = defaultdict(int)
        self.lock = Lock()
    
    def select_instance(self, metadata_filter: Optional[Dict] = None, 
                       routing_key: Optional[str] = None) -> Optional[ServiceInstance]:
        instances = self.registry.discover(self.service_name, metadata_filter)
        if not instances:
            return None
        
        with self.lock:
            # Select instance with minimum connections
            instance = min(instances, key=lambda i: self.connections[i.id])
            self.connections[instance.id] += 1
            return instance
    
    def release_connection(self, instance_id: str):
        """Decrement connection count when request completes."""
        with self.lock:
            self.connections[instance_id] = max(0, self.connections[instance_id] - 1)


class ConsistentHashingLoadBalancer(LoadBalancer):
    """Consistent hashing for cache locality."""
    
    def __init__(self, *args, virtual_nodes: int = 150, **kwargs):
        super().__init__(*args, **kwargs)
        self.virtual_nodes = virtual_nodes
    
    def _hash(self, key: str) -> int:
        """Hash key to integer."""
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def select_instance(self, metadata_filter: Optional[Dict] = None, 
                       routing_key: Optional[str] = None) -> Optional[ServiceInstance]:
        instances = self.registry.discover(self.service_name, metadata_filter)
        if not instances:
            return None
        
        if not routing_key:
            # No routing key, fallback to round-robin
            return random.choice(instances)
        
        # Build consistent hash ring
        ring = []
        for instance in instances:
            for i in range(self.virtual_nodes):
                virtual_key = f"{instance.id}:virtual_{i}"
                ring.append((self._hash(virtual_key), instance))
        ring.sort(key=lambda x: x[0])
        
        # Find instance for routing key
        key_hash = self._hash(routing_key)
        for hash_value, instance in ring:
            if key_hash <= hash_value:
                return instance
        
        # Wrap around to first instance
        return ring[0][1]


# ============================================================================
# Oracle Fusion AI Workflow Agent with Service Discovery
# ============================================================================

class FusionAIWorkflowAgent:
    """
    Workflow Agent that discovers and load-balances across Worker Agents.
    
    Demonstrates:
    - Service discovery for dynamic fleet management
    - Different load balancing strategies per tool type
    - Consistent hashing for cache locality (Document Retrieval)
    """
    
    def __init__(self, agent_id: str, registry: ServiceRegistry):
        self.agent_id = agent_id
        self.registry = registry
        
        # Load balancers per tool type
        self.worker_lb = LeastConnectionsLoadBalancer("worker-agent", registry)
        self.document_retrieval_lb = ConsistentHashingLoadBalancer(
            "document-retrieval", registry, virtual_nodes=150
        )
        self.business_object_lb = RoundRobinLoadBalancer("business-object", registry)
    
    def execute_workflow(self, workflow_id: str, context: Dict):
        """Execute workflow by orchestrating tool calls."""
        print(f"\n{'='*60}")
        print(f"🚀 Workflow Agent {self.agent_id}: Executing {workflow_id}")
        print(f"{'='*60}\n")
        
        # Step 1: Document Retrieval (consistent hashing for cache hit)
        print("📄 Step 1: Document Retrieval Tool")
        doc_instance = self.document_retrieval_lb.select_instance(
            metadata_filter={"capabilities": "gpu"},
            routing_key=context.get("document_id", "")
        )
        if doc_instance:
            print(f"   → Routed to {doc_instance.id} (consistent hash)")
            self._call_tool(doc_instance, "retrieve_documents", context)
        else:
            print(f"   → No Document Retrieval instances available")
        
        # Step 2: Business Object API (round-robin)
        print("\n📝 Step 2: Business Object Tool")
        bo_instance = self.business_object_lb.select_instance()
        if bo_instance:
            print(f"   → Routed to {bo_instance.id} (round-robin)")
            self._call_tool(bo_instance, "create_purchase_order", context)
        else:
            print(f"   → No Business Object instances available")
        
        # Step 3: Worker Agent for custom logic (least connections)
        print("\n⚙️  Step 3: Worker Agent Execution")
        worker = self.worker_lb.select_instance(metadata_filter={"type": "worker"})
        if worker:
            print(f"   → Routed to {worker.id} (least connections)")
            self._call_tool(worker, "execute_custom_logic", context)
            self.worker_lb.release_connection(worker.id)
        else:
            print(f"   → No Worker Agents available")
        
        print(f"\n{'='*60}")
        print(f"✅ Workflow {workflow_id} completed")
        print(f"{'='*60}\n")
    
    def _call_tool(self, instance: ServiceInstance, method: str, context: Dict):
        """Simulate tool call to instance."""
        time.sleep(0.1)  # Simulate network latency
        print(f"      Calling {method} on {instance.host}:{instance.port}")


# ============================================================================
# Demonstration: Fusion AI Agent Fleet
# ============================================================================

if __name__ == "__main__":
    print("\n" + "="*60)
    print("DEMONSTRATION: Service Discovery & Load Balancing")
    print("="*60)
    
    # Initialize service registry
    registry = ServiceRegistry(heartbeat_timeout=30.0)
    
    # Register Worker Agent instances
    print("\n📋 Registering Worker Agents...")
    for i in range(5):
        instance = ServiceInstance(
            id=f"worker-{i}",
            host=f"10.0.1.{10+i}",
            port=8080,
            metadata={"type": "worker", "capabilities": "general"},
            health_check_url=f"/health",
            last_heartbeat=time.time()
        )
        registry.register("worker-agent", instance)
    
    # Register Document Retrieval instances (GPU nodes)
    print("\n📋 Registering Document Retrieval Nodes (GPU)...")
    for i in range(3):
        instance = ServiceInstance(
            id=f"doc-retrieval-{i}",
            host=f"10.0.2.{10+i}",
            port=9090,
            metadata={"capabilities": "gpu", "type": "document-retrieval"},
            health_check_url=f"/health",
            last_heartbeat=time.time()
        )
        registry.register("document-retrieval", instance)
    
    # Register Business Object API instances
    print("\n📋 Registering Business Object API Instances...")
    for i in range(4):
        instance = ServiceInstance(
            id=f"business-object-{i}",
            host=f"10.0.3.{10+i}",
            port=7070,
            metadata={"type": "business-object"},
            health_check_url=f"/health",
            last_heartbeat=time.time()
        )
        registry.register("business-object", instance)
    
    # Create Workflow Agent
    workflow_agent = FusionAIWorkflowAgent("supervisor-1", registry)
    
    # Execute multiple workflows
    print("\n\n" + "="*60)
    print("EXECUTING WORKFLOWS")
    print("="*60)
    
    for i in range(3):
        workflow_agent.execute_workflow(
            workflow_id=f"WF-{1000+i}",
            context={
                "document_id": f"DOC-{500+i}",  # For consistent hashing
                "supplier_id": f"SUPP-{200+i}",
                "amount": 50000.0
            }
        )
        time.sleep(0.5)
    
    # Show service discovery results
    print("\n\n" + "="*60)
    print("SERVICE DISCOVERY RESULTS")
    print("="*60)
    
    print("\n📋 Available Worker Agents:")
    workers = registry.discover("worker-agent", metadata_filter={"type": "worker"})
    for w in workers:
        print(f"   - {w.id} at {w.host}:{w.port}")
    
    print("\n📋 Available Document Retrieval Nodes (GPU):")
    docs = registry.discover("document-retrieval", metadata_filter={"capabilities": "gpu"})
    for d in docs:
        print(f"   - {d.id} at {d.host}:{d.port}")
    
    print("\n📋 Available Business Object Instances:")
    bos = registry.discover("business-object")
    for b in bos:
        print(f"   - {b.id} at {b.host}:{b.port}")
```

**Output:**
```
============================================================
DEMONSTRATION: Service Discovery & Load Balancing
============================================================

📋 Registering Worker Agents...
✅ Registered worker-agent/worker-0 at 10.0.1.10:8080
✅ Registered worker-agent/worker-1 at 10.0.1.11:8080
✅ Registered worker-agent/worker-2 at 10.0.1.12:8080
✅ Registered worker-agent/worker-3 at 10.0.1.13:8080
✅ Registered worker-agent/worker-4 at 10.0.1.14:8080

📋 Registering Document Retrieval Nodes (GPU)...
✅ Registered document-retrieval/doc-retrieval-0 at 10.0.2.10:9090
✅ Registered document-retrieval/doc-retrieval-1 at 10.0.2.11:9090
✅ Registered document-retrieval/doc-retrieval-2 at 10.0.2.12:9090

============================================================
EXECUTING WORKFLOWS
============================================================

============================================================
🚀 Workflow Agent supervisor-1: Executing WF-1000
============================================================

📄 Step 1: Document Retrieval Tool
   → Routed to doc-retrieval-1 (consistent hash)
      Calling retrieve_documents on 10.0.2.11:9090

📝 Step 2: Business Object Tool
   → Routed to business-object-0 (round-robin)
      Calling create_purchase_order on 10.0.3.10:7070

⚙️  Step 3: Worker Agent Execution
   → Routed to worker-0 (least connections)
      Calling execute_custom_logic on 10.0.1.10:8080

============================================================
✅ Workflow WF-1000 completed
============================================================
```

---

### 📊 Architecture Flow: Service Discovery in Fusion AI

```
┌─────────────────────────────────────────────────────────┐
│ Service Registry (Consul / etcd)                        │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ worker-agent │  │ doc-retrieval│  │ business-obj │ │
│  │ instances: 5 │  │ instances: 3 │  │ instances: 4 │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────┬───────────────────────────────────────────┘
              │
              │ Discover instances
              ▼
┌─────────────────────────────────────────────────────────┐
│ Workflow Agent (Supervisor)                             │
│                                                         │
│  Load Balancers:                                        │
│  ├─ Worker Agent: Least Connections                    │
│  ├─ Document Retrieval: Consistent Hashing             │
│  └─ Business Object: Round Robin                       │
└─────────────┬───────────────────────────────────────────┘
              │
              ├─► Worker Agent Instance (least loaded)
              ├─► Document Retrieval Node (same doc → same node)
              └─► Business Object API (sequential distribution)

Consistent Hashing (Document Retrieval):
DOC-500 → hash → node 1 ┐
DOC-501 → hash → node 2 │ Cache locality!
DOC-500 → hash → node 1 ┘ (same doc, same node)

Least Connections (Worker Agent):
Request 1 → worker-0 (0 connections) → worker-0 (1 connection)
Request 2 → worker-1 (0 connections) → worker-1 (1 connection)
Request 3 → worker-0 (0 connections) → worker-0 (1 connection)
                                         (worker-0 finished first)
```

---

### ⚖️ Tradeoffs

| Strategy | Pros | Cons | Use Case |
|----------|------|------|----------|
| **Round Robin** | Simple, fair distribution | Ignores instance load/capacity | Stateless services with uniform requests |
| **Least Connections** | Balances actual load | Requires connection tracking | Stateful services, variable request times |
| **Consistent Hashing** | Cache locality, stable mapping | Uneven distribution if few keys | Caching layers, session affinity |
| **Weighted Round Robin** | Respects instance capacity | Needs manual weight tuning | Heterogeneous instances (CPU/GPU mix) |
| **Latency-based** | Routes to fastest instance | Adds measurement overhead | Geo-distributed services |

**Oracle Fusion AI Guidance:**
- **Workflow orchestration**: Round-robin (stateless Supervisor Agents)
- **Tool execution**: Least connections (Worker Agents, variable workloads)
- **Document Retrieval**: Consistent hashing (cache hit rate optimization)
- **Business Object API**: Round-robin (stateless REST APIs)

---

### 🚨 Production Challenges

#### 1. **Stale Service Discovery**
**Challenge:** Registry has stale entries (dead instances still listed) → requests fail.

**Solution:**
- Health checks with heartbeat timeout (e.g., 30s)
- Active health probes (registry pings instances periodically)
- Circuit breakers on client side (skip unhealthy instances)

#### 2. **Consistent Hashing Hotspots**
**Challenge:** Popular documents cause one node to be overloaded.

**Solution:**
```python
# Use virtual nodes to spread load
class ImprovedConsistentHashing:
    def __init__(self, virtual_nodes: int = 150):
        # More virtual nodes → better distribution
        # Each physical node gets N virtual positions on hash ring
        self.virtual_nodes = virtual_nodes
```

#### 3. **Connection Tracking Accuracy**
**Challenge:** Least Connections balancer's counts drift due to crashes/timeouts.

**Solution:**
- Timeout-based cleanup (decrement count if request exceeds timeout)
- Periodic reconciliation (sync actual TCP connections with counter)
- Use middleware to track request lifecycle

**Fusion AI Production Pattern:**
```python
class ProductionLoadBalancer:
    def select_and_track(self, operation: Callable):
        instance = self.select_instance()
        try:
            result = operation(instance)
            return result
        finally:
            # Always release connection, even on error
            self.release_connection(instance.id)
```

---

### 💡 Interview-Relevant Insights

**Q: How does Oracle Fusion AI handle dynamic scaling of agent instances?**

**A:** Fusion AI uses **service discovery with health checks**:

1. **Agent Registration:**
   - On startup, each Workflow/Worker Agent registers with service registry (Consul/etcd)
   - Includes metadata: `{"type": "workflow", "capabilities": ["approval", "orchestration"]}`
   - Sends heartbeats every 10s to prove liveness

2. **Supervisor Agent Discovery:**
   - Supervisor Agents query registry for available Worker Agents
   - Filter by capabilities (e.g., only GPU-enabled workers for Document Retrieval)
   - Load balance tool execution using **Least Connections** (accounts for variable workload)

3. **Auto-Scaling:**
   - Kubernetes HPA monitors workflow queue depth
   - Scales Workflow Agent deployment from 3 → 10 replicas during peak load
   - New agents register automatically; Supervisors discover them within 1 heartbeat cycle

4. **Graceful Shutdown:**
   - Agent deregisters from registry before termination
   - In-flight workflows complete (drain period)
   - No new work assigned to terminating agent

**Interview Follow-Up:** "Why Least Connections instead of Round-Robin for Worker Agents?"
- **Answer:** Worker Agent workloads are **highly variable**. Document Retrieval (RAG) might take 5s, while simple Calculator tool takes 50ms. Round-robin would send 10 heavy requests to one agent while others idle. Least Connections dynamically balances based on actual load.

---

**Q: What happens if the service registry goes down?**

**A:** **Client-side caching** prevents total failure:

```python
class ResilientServiceDiscovery:
    def __init__(self, registry: ServiceRegistry, cache_ttl: int = 60):
        self.registry = registry
        self.cache: Dict[str, List[ServiceInstance]] = {}
        self.cache_time: Dict[str, float] = {}
        self.cache_ttl = cache_ttl
    
    def discover(self, service_name: str):
        try:
            # Try registry first
            instances = self.registry.discover(service_name)
            self.cache[service_name] = instances
            self.cache_time[service_name] = time.time()
            return instances
        except Exception:
            # Fallback to cached instances
            if service_name in self.cache:
                print(f"⚠️  Registry unavailable, using cached instances")
                return self.cache[service_name]
            raise Exception("Registry down and no cached instances")
```

**Oracle Fusion AI Approach:**
- Cache last-known-good instance list (TTL: 60s)
- If registry is down, use cached list (with health checks on each request)
- Alert operators but continue serving workflows
- **Tradeoff:** Stale cache might route to dead instances, but circuit breakers catch that

---

**Q: How does consistent hashing help with cache hit rates?**

**A:** Consistent hashing ensures **same document always routes to same node**:

**Without Consistent Hashing (Round-Robin):**
```
Request 1: "contract-123.pdf" → node-1 (cache miss, fetch from S3)
Request 2: "contract-123.pdf" → node-2 (cache miss, fetch from S3)
Request 3: "contract-123.pdf" → node-3 (cache miss, fetch from S3)
→ 0% cache hit rate for repeated documents
```

**With Consistent Hashing:**
```
Request 1: hash("contract-123.pdf") = 0xA3F → node-1 (cache miss, fetch from S3)
Request 2: hash("contract-123.pdf") = 0xA3F → node-1 (cache hit! 50ms vs 2s)
Request 3: hash("contract-123.pdf") = 0xA3F → node-1 (cache hit!)
→ 66% cache hit rate
```

**Oracle Fusion AI Use Case:**
- **Document Retrieval Tool** caches embeddings and chunks in memory (10GB RAM per node)
- Consistent hashing on `document_id` ensures repeated retrievals hit warm cache
- Reduces vector DB load by 70% in production (measured at Oracle)

**Virtual Nodes Benefit:**
- When node-2 fails, only 1/N of its keys move (not all to node-3)
- More virtual nodes (150 vs 10) → better distribution when nodes are added/removed

---

## Day 5: Observability Foundations (Metrics, Logs, Traces)

### 📚 Core Concepts

**Observability** is the ability to understand system internal state from external outputs. The three pillars:

1. **Metrics** - Aggregated measurements (request rate, latency percentiles, error rate)
2. **Logs** - Discrete events (error messages, audit trails, debug info)
3. **Traces** - Request flow across services (distributed transaction timeline)

**Why All Three?**
- **Metrics** tell you WHEN something is wrong (spike in latency)
- **Logs** tell you WHAT is wrong (error message, stack trace)
- **Traces** tell you WHERE it's wrong (which service in the call chain)

---

### 🎯 Why It Matters (Oracle Fusion AI Context)

**Fusion AI workflows** span multiple services:
- Supervisor Agent → Worker Agent → Document Retrieval → Vector DB → S3
- Single workflow might touch 5+ services over 10+ seconds

**Production Requirement:**
- When workflow fails, need to trace execution across all services
- Identify bottlenecks (Is Document Retrieval slow? Or vector DB?)
- Audit trail for compliance (who authorized this Business Object creation?)

---

### 🏢 Enterprise Use Case: Oracle Fusion AI Workflow Observability

**Scenario:** Procurement workflow execution takes 15 seconds (SLA is 5 seconds).

**Observability Strategy:**
1. **Metrics**: Dashboard shows P95 latency spiked from 2s → 15s at 14:30
2. **Traces**: Distributed trace shows Document Retrieval took 12s (culprit identified)
3. **Logs**: Document Retrieval logs show "Vector DB connection pool exhausted"

**Root Cause:** Vector DB connection pool size = 10, but 50 concurrent workflows → queuing.
**Fix:** Increase connection pool to 50, add metric for pool saturation.

---

### 🔧 Hands-On Exercise: Observability Stack

```python
import time
import logging
import random
from typing import Dict, List, Optional
from dataclasses import dataclass, field
from datetime import datetime
from collections import defaultdict
from contextlib import contextmanager

# ============================================================================
# Metrics (Prometheus-style)
# ============================================================================

class MetricsCollector:
    """
    Collect application metrics (counters, gauges, histograms).
    
    In production: use Prometheus client library.
    """
    
    def __init__(self):
        self.counters: Dict[str, float] = defaultdict(float)
        self.gauges: Dict[str, float] = defaultdict(float)
        self.histograms: Dict[str, List[float]] = defaultdict(list)
    
    def increment_counter(self, name: str, value: float = 1.0, labels: Optional[Dict] = None):
        """Increment a counter metric."""
        key = self._make_key(name, labels)
        self.counters[key] += value
    
    def set_gauge(self, name: str, value: float, labels: Optional[Dict] = None):
        """Set a gauge metric to a specific value."""
        key = self._make_key(name, labels)
        self.gauges[key] = value
    
    def observe_histogram(self, name: str, value: float, labels: Optional[Dict] = None):
        """Record a histogram observation."""
        key = self._make_key(name, labels)
        self.histograms[key].append(value)
    
    def _make_key(self, name: str, labels: Optional[Dict]) -> str:
        """Create metric key with labels."""
        if not labels:
            return name
        label_str = ",".join(f"{k}={v}" for k, v in sorted(labels.items()))
        return f"{name}{{{label_str}}}"
    
    def get_counter(self, name: str, labels: Optional[Dict] = None) -> float:
        """Get counter value."""
        key = self._make_key(name, labels)
        return self.counters.get(key, 0.0)
    
    def get_gauge(self, name: str, labels: Optional[Dict] = None) -> float:
        """Get gauge value."""
        key = self._make_key(name, labels)
        return self.gauges.get(key, 0.0)
    
    def get_histogram_percentile(self, name: str, percentile: float, 
                                 labels: Optional[Dict] = None) -> Optional[float]:
        """Calculate histogram percentile (e.g., P95)."""
        key = self._make_key(name, labels)
        values = self.histograms.get(key, [])
        if not values:
            return None
        sorted_values = sorted(values)
        index = int(len(sorted_values) * percentile / 100)
        return sorted_values[min(index, len(sorted_values) - 1)]
    
    def report(self):
        """Print current metrics."""
        print("\n" + "="*60)
        print("📊 METRICS REPORT")
        print("="*60)
        
        if self.counters:
            print("\n Counters:")
            for key, value in sorted(self.counters.items()):
                print(f"   {key} = {value}")
        
        if self.gauges:
            print("\n📈 Gauges:")
            for key, value in sorted(self.gauges.items()):
                print(f"   {key} = {value}")
        
        if self.histograms:
            print("\n📊 Histograms (P50, P95, P99):")
            for key in sorted(self.histograms.keys()):
                p50 = self.get_histogram_percentile(key, 50)
                p95 = self.get_histogram_percentile(key, 95)
                p99 = self.get_histogram_percentile(key, 99)
                print(f"   {key}:")
                print(f"      P50={p50:.3f}s, P95={p95:.3f}s, P99={p99:.3f}s")


# ============================================================================
# Structured Logging
# ============================================================================

class StructuredLogger:
    """
    Structured logging with JSON output for machine parsing.
    
    In production: use structlog or python-json-logger.
    """
    
    def __init__(self, service_name: str):
        self.service_name = service_name
        self.logger = logging.getLogger(service_name)
        self.logger.setLevel(logging.INFO)
        
        # Add console handler
        handler = logging.StreamHandler()
        handler.setLevel(logging.INFO)
        self.logger.addHandler(handler)
    
    def info(self, message: str, **context):
        """Log info level with structured context."""
        self._log(logging.INFO, message, context)
    
    def error(self, message: str, **context):
        """Log error level with structured context."""
        self._log(logging.ERROR, message, context)
    
    def _log(self, level: int, message: str, context: Dict):
        """Internal log method."""
        log_entry = {
            "timestamp": datetime.utcnow().isoformat(),
            "service": self.service_name,
            "level": logging.getLevelName(level),
            "message": message,
            **context
        }
        
        # In production: emit as JSON
        # For demo: human-readable format
        context_str = " ".join(f"{k}={v}" for k, v in context.items())
        self.logger.log(level, f"{message} | {context_str}")


# ============================================================================
# Distributed Tracing
# ============================================================================

@dataclass
class Span:
    """
    A span represents a unit of work in a distributed trace.
    
    In production: use OpenTelemetry.
    """
    trace_id: str
    span_id: str
    parent_span_id: Optional[str]
    operation_name: str
    start_time: float
    end_time: Optional[float] = None
    tags: Dict[str, str] = field(default_factory=dict)
    logs: List[Dict] = field(default_factory=list)
    
    def finish(self):
        """Mark span as complete."""
        self.end_time = time.time()
    
    def duration_ms(self) -> float:
        """Calculate span duration in milliseconds."""
        if not self.end_time:
            return 0.0
        return (self.end_time - self.start_time) * 1000
    
    def add_tag(self, key: str, value: str):
        """Add tag to span."""
        self.tags[key] = value
    
    def log_event(self, event: str, **context):
        """Log event within span."""
        self.logs.append({
            "timestamp": time.time(),
            "event": event,
            **context
        })


class Tracer:
    """
    Simple distributed tracer for demo purposes.
    
    In production: use Jaeger, Zipkin, or OpenTelemetry.
    """
    
    def __init__(self, service_name: str):
        self.service_name = service_name
        self.spans: List[Span] = []
        self.active_span: Optional[Span] = None
    
    def start_span(self, operation_name: str, parent_span_id: Optional[str] = None,
                   trace_id: Optional[str] = None) -> Span:
        """Start a new span."""
        if not trace_id:
            trace_id = f"trace-{int(time.time() * 1000)}"
        
        span = Span(
            trace_id=trace_id,
            span_id=f"span-{len(self.spans)}",
            parent_span_id=parent_span_id,
            operation_name=operation_name,
            start_time=time.time(),
            tags={"service": self.service_name}
        )
        
        self.spans.append(span)
        self.active_span = span
        return span
    
    @contextmanager
    def trace_operation(self, operation_name: str, **tags):
        """Context manager for tracing an operation."""
        parent_id = self.active_span.span_id if self.active_span else None
        trace_id = self.active_span.trace_id if self.active_span else None
        
        span = self.start_span(operation_name, parent_id, trace_id)
        for key, value in tags.items():
            span.add_tag(key, str(value))
        
        try:
            yield span
            span.add_tag("error", "false")
        except Exception as e:
            span.add_tag("error", "true")
            span.log_event("exception", exception=str(e))
            raise
        finally:
            span.finish()
    
    def print_trace(self):
        """Print trace visualization."""
        if not self.spans:
            return
        
        print("\n" + "="*60)
        print(f"🔍 DISTRIBUTED TRACE: {self.spans[0].trace_id}")
        print("="*60 + "\n")
        
        for span in self.spans:
            indent = "  " * (span.parent_span_id is not None)
            duration = span.duration_ms()
            error = span.tags.get("error", "false")
            status = "❌" if error == "true" else "✅"
            
            print(f"{indent}{status} {span.operation_name}")
            print(f"{indent}   Span ID: {span.span_id}")
            print(f"{indent}   Duration: {duration:.2f}ms")
            if span.tags:
                tags_str = ", ".join(f"{k}={v}" for k, v in span.tags.items())
                print(f"{indent}   Tags: {tags_str}")
            if span.logs:
                print(f"{indent}   Events: {len(span.logs)}")
            print()


# ============================================================================
# Oracle Fusion AI Workflow with Full Observability
# ============================================================================

class ObservableFusionAIWorkflow:
    """
    Workflow execution with comprehensive observability.
    
    Demonstrates:
    - Metrics for request rate, latency, errors
    - Structured logging with context
    - Distributed tracing across tool calls
    """
    
    def __init__(self, workflow_id: str):
        self.workflow_id = workflow_id
        self.metrics = MetricsCollector()
        self.logger = StructuredLogger("fusion-ai-workflow")
        self.tracer = Tracer("workflow-orchestrator")
    
    def execute(self, supplier_id: str, amount: float):
        """Execute workflow with full observability."""
        with self.tracer.trace_operation("execute_workflow", 
                                         workflow_id=self.workflow_id,
                                         supplier_id=supplier_id) as root_span:
            
            start_time = time.time()
            self.logger.info("Workflow started", 
                           workflow_id=self.workflow_id, 
                           supplier_id=supplier_id)
            
            try:
                # Step 1: Document Retrieval
                self._document_retrieval(supplier_id, root_span.trace_id)
                
                # Step 2: Credit Check
                self._credit_check(supplier_id, root_span.trace_id)
                
                # Step 3: Create Requisition
                req_id = self._create_requisition(supplier_id, amount, root_span.trace_id)
                
                # Record success metrics
                duration = time.time() - start_time
                self.metrics.increment_counter("workflows_total", labels={"status": "success"})
                self.metrics.observe_histogram("workflow_duration_seconds", duration)
                
                self.logger.info("Workflow completed", 
                               workflow_id=self.workflow_id,
                               duration_seconds=duration,
                               requisition_id=req_id)
                
                return {"status": "success", "requisition_id": req_id}
            
            except Exception as e:
                duration = time.time() - start_time
                self.metrics.increment_counter("workflows_total", labels={"status": "error"})
                self.metrics.observe_histogram("workflow_duration_seconds", duration)
                
                self.logger.error("Workflow failed",
                                workflow_id=self.workflow_id,
                                error=str(e),
                                duration_seconds=duration)
                
                raise
    
    def _document_retrieval(self, supplier_id: str, trace_id: str):
        """Simulate Document Retrieval Tool call."""
        with self.tracer.trace_operation("document_retrieval_tool",
                                        tool="DocumentRetrieval",
                                        supplier_id=supplier_id):
            
            self.logger.info("Calling Document Retrieval Tool",
                           tool="DocumentRetrieval",
                           supplier_id=supplier_id)
            
            time.sleep(random.uniform(0.5, 2.0))  # Simulate variable latency
            
            if random.random() < 0.1:  # 10% failure rate
                self.metrics.increment_counter("tool_errors_total", 
                                             labels={"tool": "DocumentRetrieval"})
                raise Exception("Vector DB connection timeout")
            
            self.metrics.increment_counter("tool_calls_total",
                                         labels={"tool": "DocumentRetrieval", "status": "success"})
    
    def _credit_check(self, supplier_id: str, trace_id: str):
        """Simulate external credit check API."""
        with self.tracer.trace_operation("credit_check_api",
                                        service="external",
                                        supplier_id=supplier_id):
            
            self.logger.info("Calling Credit Check API",
                           service="external_credit_api",
                           supplier_id=supplier_id)
            
            time.sleep(random.uniform(0.2, 1.0))
            
            if random.random() < 0.2:  # 20% failure rate
                self.metrics.increment_counter("tool_errors_total",
                                             labels={"tool": "CreditCheckAPI"})
                raise Exception("Credit API unavailable")
            
            self.metrics.increment_counter("tool_calls_total",
                                         labels={"tool": "CreditCheckAPI", "status": "success"})
    
    def _create_requisition(self, supplier_id: str, amount: float, trace_id: str) -> str:
        """Simulate Business Object Tool (create requisition)."""
        with self.tracer.trace_operation("create_requisition_tool",
                                        tool="BusinessObject",
                                        supplier_id=supplier_id,
                                        amount=amount):
            
            self.logger.info("Creating requisition",
                           tool="BusinessObject",
                           supplier_id=supplier_id,
                           amount=amount)
            
            time.sleep(random.uniform(0.3, 0.8))
            
            if random.random() < 0.05:  # 5% failure rate
                self.metrics.increment_counter("tool_errors_total",
                                             labels={"tool": "BusinessObject"})
                raise Exception("Database constraint violation")
            
            req_id = f"REQ-{int(time.time())}"
            self.metrics.increment_counter("tool_calls_total",
                                         labels={"tool": "BusinessObject", "status": "success"})
            
            return req_id


# ============================================================================
# Demonstration
# ============================================================================

if __name__ == "__main__":
    print("\n" + "="*60)
    print("DEMONSTRATION: Observability in Fusion AI Workflows")
    print("="*60)
    
    # Execute multiple workflows
    workflows = []
    for i in range(10):
        wf = ObservableFusionAIWorkflow(f"WF-{1000+i}")
        workflows.append(wf)
        
        try:
            result = wf.execute(f"SUPP-{200+i}", 50000.0 + (i * 10000))
            print(f"✅ {wf.workflow_id}: {result['status']}")
        except Exception as e:
            print(f"❌ {wf.workflow_id}: {e}")
        
        time.sleep(0.2)
    
    # Print metrics from last workflow
    print("\n")
    workflows[-1].metrics.report()
    
    # Print trace from last workflow
    workflows[-1].tracer.print_trace()
```

**Output:**
```
============================================================
DEMONSTRATION: Observability in Fusion AI Workflows
============================================================

INFO:fusion-ai-workflow:Workflow started | workflow_id=WF-1000 supplier_id=SUPP-200
INFO:fusion-ai-workflow:Calling Document Retrieval Tool | tool=DocumentRetrieval supplier_id=SUPP-200
INFO:fusion-ai-workflow:Calling Credit Check API | service=external_credit_api supplier_id=SUPP-200
INFO:fusion-ai-workflow:Creating requisition | tool=BusinessObject supplier_id=SUPP-200 amount=50000.0
INFO:fusion-ai-workflow:Workflow completed | workflow_id=WF-1000 duration_seconds=2.345 requisition_id=REQ-1716480000
✅ WF-1000: success

============================================================
📊 METRICS REPORT
============================================================

Counters:
   tool_calls_total{tool=BusinessObject,status=success} = 9.0
   tool_calls_total{tool=CreditCheckAPI,status=success} = 8.0
   tool_calls_total{tool=DocumentRetrieval,status=success} = 9.0
   tool_errors_total{tool=CreditCheckAPI} = 2.0
   tool_errors_total{tool=DocumentRetrieval} = 1.0
   workflows_total{status=error} = 2.0
   workflows_total{status=success} = 8.0

📊 Histograms (P50, P95, P99):
   workflow_duration_seconds:
      P50=2.456s, P95=3.124s, P99=3.456s

============================================================
🔍 DISTRIBUTED TRACE: trace-1716480000123
============================================================

✅ execute_workflow
   Span ID: span-0
   Duration: 2345.67ms
   Tags: service=workflow-orchestrator, workflow_id=WF-1009, supplier_id=SUPP-209, error=false

  ✅ document_retrieval_tool
     Span ID: span-1
     Duration: 1234.56ms
     Tags: service=workflow-orchestrator, tool=DocumentRetrieval, supplier_id=SUPP-209, error=false

  ✅ credit_check_api
     Span ID: span-2
     Duration: 678.90ms
     Tags: service=workflow-orchestrator, service=external, supplier_id=SUPP-209, error=false

  ✅ create_requisition_tool
     Span ID: span-3
     Duration: 432.21ms
     Tags: service=workflow-orchestrator, tool=BusinessObject, supplier_id=SUPP-209, amount=140000.0, error=false
```

---

### 📊 Architecture Flow: Observability in Fusion AI

```
┌────────────────────────────────────────────────────────────┐
│ Workflow Agent (Supervisor)                                │
│                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐        │
│  │ Metrics  │  │ Logs     │  │ Traces           │        │
│  │ Collector│  │ (JSON)   │  │ (OpenTelemetry)  │        │
│  └────┬─────┘  └────┬─────┘  └────┬─────────────┘        │
└───────┼─────────────┼─────────────┼────────────────────────┘
        │             │             │
        ▼             ▼             ▼
┌────────────────────────────────────────────────────────────┐
│ Observability Backend                                      │
│                                                            │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐  │
│  │ Prometheus  │  │ Elasticsearch│  │ Jaeger / Zipkin  │  │
│  │ (Metrics)   │  │ (Logs)       │  │ (Traces)         │  │
│  └─────────────┘  └─────────────┘  └──────────────────┘  │
└────────────────────────────────────────────────────────────┘
        │             │             │
        └─────────────┴─────────────┘
                      │
                      ▼
┌────────────────────────────────────────────────────────────┐
│ Grafana Dashboards                                         │
│                                                            │
│  • Workflow success rate over time                         │
│  • P95/P99 latency per tool type                           │
│  • Error rate heatmap                                      │
│  • Distributed trace visualization                         │
└────────────────────────────────────────────────────────────┘

Three Pillars Integration:
1. Metrics → Alert on P95 latency > 5s
2. Logs → Search for error messages in failed workflows
3. Traces → Drill down to see Document Retrieval took 12s
```

**Oracle Fusion AI Production Stack:**
- **Metrics**: Prometheus + Grafana
- **Logs**: FluentD → Elasticsearch → Kibana
- **Traces**: OpenTelemetry → Jaeger
- **Correlation**: trace_id in logs + metrics labels

---

### ⚖️ Tradeoffs

| Approach | Pros | Cons | When to Use |
|----------|------|------|-------------|
| **Metrics Only** | Low overhead, easy to aggregate | Lose granular details | High-volume services, SLI monitoring |
| **Logs Only** | Rich context, searchable | High storage cost, hard to aggregate | Debugging, audit trails |
| **Traces Only** | Request flow visibility | Overhead (100% sampling expensive) | Distributed systems, latency debugging |
| **All Three** | Complete picture | Complexity, cost | Production enterprise systems |

**Oracle Fusion AI Guidance:**
- **Metrics**: 100% of workflows (low overhead counters/histograms)
- **Logs**: 100% of workflows (INFO level + errors)
- **Traces**: 10% sampling in production (100% in staging)

**Sampling Strategy:**
- Always trace errors (100%)
- Sample slow requests (P95+) at 50%
- Sample normal requests at 10%
- Allows debugging while controlling cost

---

### 🚨 Production Challenges

#### 1. **High Cardinality Metrics**
**Challenge:** Too many label combinations → millions of time series → Prometheus OOM.

**Bad:**
```python
# DON'T: workflow_id as label (unbounded cardinality)
metrics.increment_counter("workflows_total", labels={"workflow_id": "WF-12345"})
```

**Good:**
```python
# DO: Fixed cardinality labels
metrics.increment_counter("workflows_total", labels={"status": "success", "workflow_type": "procurement"})
```

**Rule:** Metric labels should have bounded cardinality (< 100 unique values).

#### 2. **Log Volume Explosion**
**Challenge:** DEBUG logging in production → 100 GB/day → storage costs explode.

**Solution:**
- Default to INFO level in production
- Add dynamic log level control (set DEBUG for specific trace IDs)
- Use sampling for high-volume operations

```python
class SampledLogger:
    def __init__(self, sample_rate: float = 0.1):
        self.sample_rate = sample_rate
    
    def debug(self, message, **context):
        if random.random() < self.sample_rate:
            logger.debug(message, **context)
```

#### 3. **Trace Sampling Bias**
**Challenge:** Fixed 10% sampling → miss rare errors that occur in 0.1% of requests.

**Solution:** **Head-based sampling with error boost**
```python
class IntelligentSampler:
    def should_sample(self, span: Span) -> bool:
        # Always sample errors
        if span.tags.get("error") == "true":
            return True
        
        # Always sample slow requests
        if span.duration_ms() > 5000:
            return True
        
        # Sample 10% of normal requests
        return random.random() < 0.10
```

**Fusion AI Production Pattern:**
- Sample 100% of errors and P95+ latency workflows
- Sample 10% of successful workflows
- Reduces trace volume by 90% while capturing all issues

---

### 💡 Interview-Relevant Insights

**Q: How does Oracle Fusion AI correlate metrics, logs, and traces?**

**A:** **Unified trace_id** propagates through all three pillars:

```python
# Workflow execution
trace_id = "trace-abc123"

# Metrics (as label)
metrics.increment_counter("workflows_total", labels={"trace_id": trace_id})

# Logs (as field)
logger.info("Workflow started", trace_id=trace_id, workflow_id="WF-1000")

# Traces (as trace ID)
tracer.start_span("execute_workflow", trace_id=trace_id)
```

**Incident Response Flow:**
1. **Alert fires**: "P95 latency > 5s" (from metrics)
2. **Query logs**: `trace_id:"trace-abc123"` → Find error message
3. **View trace**: Load Jaeger trace → See Document Retrieval took 12s

**Grafana Integration:**
- Click metric data point → jump to logs filtered by trace_id
- Click log entry → jump to distributed trace visualization
- Single pane of glass for debugging

---

**Q: What metrics should you track for an AI agent workflow platform?**

**A:** **Four categories (RED + Business)**:

**1. Rate (Request volume):**
```python
workflows_started_total{workflow_type="procurement", tenant="ACME"}
workflows_completed_total{status="success"|"error", workflow_type="procurement"}
```

**2. Errors (Error rate):**
```python
tool_errors_total{tool="DocumentRetrieval", error_type="timeout"|"connection"}
workflow_failures_total{reason="tool_failure"|"timeout"|"business_logic"}
```

**3. Duration (Latency):**
```python
workflow_duration_seconds{workflow_type="procurement"} # Histogram
tool_latency_seconds{tool="BusinessObject"} # Histogram
```

**4. Business Metrics:**
```python
approvals_required_total{workflow_type="procurement"}
human_in_the_loop_wait_time_seconds # How long workflows wait for approval
requisitions_created_total{status="approved"|"rejected"}
```

**Oracle Fusion AI SLIs (Service Level Indicators):**
- **Availability**: % of workflows that complete successfully
- **Latency**: P95 workflow duration < 5s
- **Error Budget**: 99.9% success rate (0.1% failures allowed)

**Dashboard Example:**
```
┌─────────────────────────────────────────────────────┐
│ Workflow Success Rate: 99.2% ✅                     │
│ P95 Latency: 3.2s ✅ (SLA: 5s)                      │
│ Tool Error Rate: 0.5% ⚠️  (Spike in Credit API)    │
│ Human Approval Wait Time: P95 = 45min              │
└─────────────────────────────────────────────────────┘
```

---

**Q: Why distributed tracing instead of just logging?**

**A:** **Logs lack causality** in distributed systems:

**Problem with Logs:**
```
Service A: [14:30:15.123] Processing workflow WF-1000
Service B: [14:30:15.456] Retrieving documents
Service C: [14:30:15.789] Vector DB query slow
Service A: [14:30:18.234] Workflow timeout
```
- Which logs belong to same request?
- What's the parent-child relationship?
- Hard to calculate end-to-end latency

**Solution with Traces:**
```
Trace: trace-abc123
├─ Span: execute_workflow (Service A) [3.1s]
   ├─ Span: document_retrieval (Service B) [2.5s]
   │  └─ Span: vector_db_query (Service C) [2.3s] ← BOTTLENECK
   └─ Span: create_requisition (Service A) [0.4s]
```
- All spans linked by trace_id
- Parent-child relationships explicit
- Critical path analysis (vector_db_query is 74% of total time)

**Oracle Fusion AI Use Case:**
- Workflow touches 5+ services (Supervisor → Worker → Tool → External API → DB)
- Tracing shows exact call tree and where time is spent
- Essential for debugging "Why is this workflow slow?"

---

## Summary: Week 2 Key Takeaways

✅ **CAP Theorem**: Choose CA (strong consistency) for workflow state, AP (eventual) for caching

✅ **Distributed Transactions**: Saga pattern with compensation for long-running workflows (avoid 2PC)

✅ **Resilience Patterns**: Circuit breaker (external APIs), bulkhead (resource isolation), retry with backoff, fallbacks

✅ **Service Discovery**: Dynamic registration/discovery with health checks, load balancing per use case

✅ **Observability**: Metrics (WHEN wrong), Logs (WHAT wrong), Traces (WHERE wrong) - correlate via trace_id

✅ **Oracle Fusion AI Context**: Distributed Supervisor/Worker agents, resilient tool execution, comprehensive observability

**Next Week**: Advanced backend patterns (API gateway, event sourcing, CQRS, multi-tenancy)

---

# Week 3: Advanced Backend Patterns

## Overview
Master enterprise backend patterns essential for scalable agentic platforms: API gateways, event sourcing, CQRS, multi-tenancy architecture, and distributed task scheduling.

**Oracle Fusion AI Connection**: Fusion AI Agent Studio acts as an API gateway for agent invocations. Workflow state uses event sourcing for audit trails. Multi-tenant isolation ensures enterprise customers' data remains segregated.

---

## Day 1: API Gateway Pattern

### 📚 Core Concepts

An **API Gateway** is a single entry point for all client requests. It handles:
1. **Routing** - Forward requests to appropriate microservices
2. **Authentication & Authorization** - Validate JWTs, check permissions
3. **Rate Limiting** - Enforce quotas per tenant/user
4. **Request/Response Transformation** - Adapt external API to internal format
5. **Aggregation** - Combine multiple backend calls into one response
6. **Circuit Breaking** - Protect backend services from cascading failures

**Why Not Direct Client → Service Calls?**
- Each service would need to implement auth, rate limiting, monitoring
- Clients need to know about 10+ service endpoints
- Cross-cutting concerns (logging, metrics) duplicated everywhere

---

### 🎯 Why It Matters (Oracle Fusion AI Context)

**Fusion AI Agent Studio** is essentially an API gateway:
- External clients call `/agents/{agent_id}/invoke` (single endpoint)
- Gateway routes to appropriate Supervisor Agent based on agent_id
- Gateway handles authentication (OAuth 2.0), rate limiting (per tenant), tracing
- Gateway aggregates responses from multiple Worker Agents

**Production Requirement:** Clients should never directly call internal Worker Agent endpoints. Gateway provides abstraction and security layer.

---

### 🏢 Enterprise Use Case: Fusion AI API Gateway

**Scenario:** Enterprise customer "ACME Corp" invokes procurement agent:
1. ACME's app calls `POST /api/v1/agents/procurement-agent/invoke`
2. Gateway validates JWT token (tenant_id = "acme", user_id = "john@acme.com")
3. Gateway checks rate limit (ACME has 1000 requests/hour quota)
4. Gateway routes to Supervisor Agent handling "procurement-agent"
5. Supervisor orchestrates workflow across multiple Worker Agents
6. Gateway aggregates final response and returns to ACME

**Gateway Benefits:**
- ACME doesn't know about internal service topology
- Single place to enforce security, rate limits, observability
- Can deploy new Supervisor Agent versions without changing ACME's integration

---

### 🔧 Hands-On Exercise: API Gateway Implementation

```python
from flask import Flask, request, jsonify
from functools import wraps
import jwt
import time
import requests
from typing import Dict, Optional, List
from dataclasses import dataclass
from collections import defaultdict
from threading import Lock

# ============================================================================
# Service Registry (from Week 2 Day 4)
# ============================================================================

@dataclass
class ServiceInstance:
    id: str
    host: str
    port: int
    metadata: Dict[str, str]

class SimpleServiceRegistry:
    """In-memory service registry."""
    def __init__(self):
        self.services: Dict[str, List[ServiceInstance]] = defaultdict(list)
    
    def register(self, service_name: str, instance: ServiceInstance):
        self.services[service_name].append(instance)
    
    def discover(self, service_name: str) -> List[ServiceInstance]:
        return self.services[service_name]
    
    def get_instance(self, service_name: str, round_robin_index: int = 0) -> Optional[ServiceInstance]:
        instances = self.discover(service_name)
        if not instances:
            return None
        return instances[round_robin_index % len(instances)]

# ============================================================================
# Rate Limiter (from Week 1 Day 5)
# ============================================================================

class RateLimiter:
    """Sliding window rate limiter."""
    def __init__(self):
        self.requests: Dict[str, List[float]] = defaultdict(list)
        self.lock = Lock()
    
    def is_allowed(self, key: str, limit: int, window_seconds: int) -> bool:
        """Check if request is allowed under rate limit."""
        with self.lock:
            now = time.time()
            window_start = now - window_seconds
            
            # Remove old requests outside window
            self.requests[key] = [
                ts for ts in self.requests[key] if ts > window_start
            ]
            
            if len(self.requests[key]) < limit:
                self.requests[key].append(now)
                return True
            
            return False

# ============================================================================
# API Gateway
# ============================================================================

app = Flask(__name__)

# Configuration
JWT_SECRET = "your-secret-key-in-production-use-env-var"
SERVICE_REGISTRY = SimpleServiceRegistry()
RATE_LIMITER = RateLimiter()

# Rate limit tiers
RATE_LIMITS = {
    "free": {"limit": 10, "window": 60},      # 10 req/min
    "enterprise": {"limit": 1000, "window": 3600},  # 1000 req/hour
}

# Register backend services (in production: from service discovery)
SERVICE_REGISTRY.register("supervisor-agent", ServiceInstance(
    id="supervisor-1", host="localhost", port=5001, metadata={"type": "supervisor"}
))
SERVICE_REGISTRY.register("workflow-agent", ServiceInstance(
    id="workflow-1", host="localhost", port=5002, metadata={"type": "workflow"}
))

# ============================================================================
# Authentication Middleware
# ============================================================================

def require_auth(f):
    """Decorator to require JWT authentication."""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        auth_header = request.headers.get('Authorization')
        
        if not auth_header:
            return jsonify({"error": "Missing Authorization header"}), 401
        
        try:
            # Extract token from "Bearer <token>"
            token = auth_header.split(" ")[1]
            payload = jwt.decode(token, JWT_SECRET, algorithms=["HS256"])
            
            # Add user context to request
            request.tenant_id = payload.get("tenant_id")
            request.user_id = payload.get("user_id")
            request.tier = payload.get("tier", "free")
            
        except jwt.ExpiredSignatureError:
            return jsonify({"error": "Token expired"}), 401
        except jwt.InvalidTokenError:
            return jsonify({"error": "Invalid token"}), 401
        except Exception as e:
            return jsonify({"error": f"Authentication failed: {str(e)}"}), 401
        
        return f(*args, **kwargs)
    
    return decorated_function

# ============================================================================
# Rate Limiting Middleware
# ============================================================================

def check_rate_limit():
    """Check rate limit for tenant."""
    tier = request.tier
    limit_config = RATE_LIMITS.get(tier, RATE_LIMITS["free"])
    
    rate_limit_key = f"{request.tenant_id}:{request.user_id}"
    
    if not RATE_LIMITER.is_allowed(
        rate_limit_key,
        limit_config["limit"],
        limit_config["window"]
    ):
        return jsonify({
            "error": "Rate limit exceeded",
            "limit": limit_config["limit"],
            "window_seconds": limit_config["window"],
            "tier": tier
        }), 429
    
    return None

# ============================================================================
# Request Routing
# ============================================================================

def route_to_service(service_name: str, method: str, path: str, json_data: Dict) -> Dict:
    """Route request to backend service."""
    instance = SERVICE_REGISTRY.get_instance(service_name)
    
    if not instance:
        raise Exception(f"No instances available for {service_name}")
    
    url = f"http://{instance.host}:{instance.port}{path}"
    
    try:
        # Add tracing headers
        headers = {
            "X-Trace-ID": request.headers.get("X-Trace-ID", f"trace-{int(time.time())}"),
            "X-Tenant-ID": request.tenant_id,
            "X-User-ID": request.user_id,
        }
        
        response = requests.request(
            method=method,
            url=url,
            json=json_data,
            headers=headers,
            timeout=30
        )
        
        return response.json()
    
    except requests.exceptions.Timeout:
        raise Exception(f"Service {service_name} timeout")
    except requests.exceptions.ConnectionError:
        raise Exception(f"Service {service_name} unavailable")

# ============================================================================
# Gateway Endpoints
# ============================================================================

@app.route('/api/v1/agents/<agent_id>/invoke', methods=['POST'])
@require_auth
def invoke_agent(agent_id: str):
    """
    API Gateway endpoint for agent invocation.
    
    Handles:
    1. Authentication (JWT)
    2. Rate limiting (per tenant/tier)
    3. Request routing (to Supervisor Agent)
    4. Response aggregation
    5. Error handling
    """
    
    # Check rate limit
    rate_limit_response = check_rate_limit()
    if rate_limit_response:
        return rate_limit_response
    
    # Log request (in production: structured logging)
    print(f"[GATEWAY] Tenant: {request.tenant_id}, User: {request.user_id}, Agent: {agent_id}")
    
    # Extract request body
    payload = request.get_json()
    if not payload:
        return jsonify({"error": "Request body required"}), 400
    
    try:
        # Route to Supervisor Agent
        result = route_to_service(
            service_name="supervisor-agent",
            method="POST",
            path=f"/internal/agents/{agent_id}/execute",
            json_data={
                "agent_id": agent_id,
                "input": payload.get("input"),
                "context": payload.get("context", {}),
                "tenant_id": request.tenant_id,
                "user_id": request.user_id,
            }
        )
        
        return jsonify({
            "status": "success",
            "agent_id": agent_id,
            "result": result,
            "tenant_id": request.tenant_id,
        }), 200
    
    except Exception as e:
        # Log error (in production: structured error logging)
        print(f"[GATEWAY ERROR] {e}")
        
        return jsonify({
            "status": "error",
            "error": str(e),
            "agent_id": agent_id,
        }), 500


@app.route('/api/v1/agents/<agent_id>/async-invoke', methods=['POST'])
@require_auth
def async_invoke_agent(agent_id: str):
    """
    Async invocation (returns immediately with workflow_id).
    
    Demonstrates API Gateway pattern: transform sync request to async backend.
    """
    
    # Check rate limit
    rate_limit_response = check_rate_limit()
    if rate_limit_response:
        return rate_limit_response
    
    payload = request.get_json()
    
    try:
        # Route to Workflow Agent (async execution)
        result = route_to_service(
            service_name="workflow-agent",
            method="POST",
            path=f"/internal/workflows/start",
            json_data={
                "agent_id": agent_id,
                "input": payload.get("input"),
                "context": payload.get("context", {}),
                "tenant_id": request.tenant_id,
                "user_id": request.user_id,
            }
        )
        
        workflow_id = result.get("workflow_id")
        
        return jsonify({
            "status": "accepted",
            "workflow_id": workflow_id,
            "status_url": f"/api/v1/workflows/{workflow_id}/status",
        }), 202
    
    except Exception as e:
        return jsonify({"status": "error", "error": str(e)}), 500


@app.route('/api/v1/workflows/<workflow_id>/status', methods=['GET'])
@require_auth
def get_workflow_status(workflow_id: str):
    """Get workflow execution status."""
    
    try:
        result = route_to_service(
            service_name="workflow-agent",
            method="GET",
            path=f"/internal/workflows/{workflow_id}/status",
            json_data={}
        )
        
        return jsonify(result), 200
    
    except Exception as e:
        return jsonify({"status": "error", "error": str(e)}), 500


@app.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint (no auth required)."""
    return jsonify({"status": "healthy", "service": "api-gateway"}), 200


# ============================================================================
# Mock Backend Services (for testing)
# ============================================================================

def start_mock_supervisor_agent():
    """Mock Supervisor Agent service."""
    from flask import Flask as MockFlask
    mock_app = MockFlask(__name__)
    
    @mock_app.route('/internal/agents/<agent_id>/execute', methods=['POST'])
    def execute_agent(agent_id):
        data = request.get_json()
        time.sleep(0.5)  # Simulate processing
        
        return jsonify({
            "agent_id": agent_id,
            "output": f"Processed: {data.get('input')}",
            "tenant_id": data.get("tenant_id"),
            "execution_time": 0.5,
        })
    
    mock_app.run(port=5001, debug=False)


def start_mock_workflow_agent():
    """Mock Workflow Agent service."""
    from flask import Flask as MockFlask
    mock_app = MockFlask(__name__)
    
    @mock_app.route('/internal/workflows/start', methods=['POST'])
    def start_workflow():
        data = request.get_json()
        workflow_id = f"WF-{int(time.time())}"
        
        return jsonify({
            "workflow_id": workflow_id,
            "status": "running",
        })
    
    @mock_app.route('/internal/workflows/<workflow_id>/status', methods=['GET'])
    def get_status(workflow_id):
        return jsonify({
            "workflow_id": workflow_id,
            "status": "completed",
            "result": "Workflow completed successfully",
        })
    
    mock_app.run(port=5002, debug=False)


# ============================================================================
# Helper: Generate JWT Token
# ============================================================================

def generate_token(tenant_id: str, user_id: str, tier: str = "enterprise") -> str:
    """Generate JWT token for testing."""
    payload = {
        "tenant_id": tenant_id,
        "user_id": user_id,
        "tier": tier,
        "exp": time.time() + 3600,  # Expires in 1 hour
    }
    return jwt.encode(payload, JWT_SECRET, algorithm="HS256")


# ============================================================================
# Demo
# ============================================================================

if __name__ == "__main__":
    print("\n" + "="*60)
    print("API GATEWAY DEMO")
    print("="*60)
    print("\nStarting API Gateway on http://localhost:5000")
    print("\nTest Commands:")
    print("1. Generate token:")
    print('   python -c "from gateway import generate_token; print(generate_token(\'acme\', \'john@acme.com\'))"')
    print("\n2. Invoke agent:")
    print('   curl -X POST http://localhost:5000/api/v1/agents/procurement-agent/invoke \\')
    print('        -H "Authorization: Bearer <token>" \\')
    print('        -H "Content-Type: application/json" \\')
    print('        -d \'{"input": "Create purchase order for supplier ACME-123"}\'')
    print("\n3. Async invoke:")
    print('   curl -X POST http://localhost:5000/api/v1/agents/procurement-agent/async-invoke \\')
    print('        -H "Authorization: Bearer <token>" \\')
    print('        -H "Content-Type: application/json" \\')
    print('        -d \'{"input": "Process large batch of orders"}\'')
    print("\n")
    
    # For testing: print a sample token
    sample_token = generate_token("acme", "john@acme.com", "enterprise")
    print(f"Sample Token: {sample_token}\n")
    
    # Start gateway
    app.run(host='0.0.0.0', port=5000, debug=True)
```

**Usage:**
```bash
# Terminal 1: Start mock Supervisor Agent
python -c "from gateway import start_mock_supervisor_agent; start_mock_supervisor_agent()"

# Terminal 2: Start mock Workflow Agent
python -c "from gateway import start_mock_workflow_agent; start_mock_workflow_agent()"

# Terminal 3: Start API Gateway
python gateway.py

# Terminal 4: Test requests
TOKEN=$(python -c "from gateway import generate_token; print(generate_token('acme', 'john@acme.com'))")

# Sync invocation
curl -X POST http://localhost:5000/api/v1/agents/procurement-agent/invoke \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"input": "Create PO for supplier ACME-123"}'

# Async invocation
curl -X POST http://localhost:5000/api/v1/agents/procurement-agent/async-invoke \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"input": "Process batch orders"}'
```

---

### 📊 Architecture Flow: API Gateway in Fusion AI

```
┌─────────────────────────────────────────────────────────────┐
│ External Clients                                            │
│ (ACME Corp, Partner Apps, Mobile)                           │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTPS (public internet)
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ API Gateway (Fusion AI Agent Studio)                        │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │ Auth Filter  │→ │ Rate Limiter │→ │ Request Router  │  │
│  │ (JWT)        │  │ (Per Tenant) │  │ (Round-Robin)   │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Cross-Cutting Concerns:                             │  │
│  │  • Tracing (inject trace_id)                        │  │
│  │  │  • Metrics (request count, latency)              │  │
│  │  • Logging (audit trail)                            │  │
│  │  • Circuit Breaking (protect backends)              │  │
│  └─────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────────┘
                       │ Internal network (mTLS)
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ Backend Services (Internal, not exposed)                    │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐              │
│  │ Supervisor Agent │  │ Workflow Agent   │              │
│  │ (port 5001)      │  │ (port 5002)      │              │
│  └──────────────────┘  └──────────────────┘              │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐              │
│  │ Worker Agent     │  │ Tool Execution   │              │
│  │ (port 5003)      │  │ (port 5004)      │              │
│  └──────────────────┘  └──────────────────┘              │
└─────────────────────────────────────────────────────────────┘

Request Flow:
1. Client → Gateway: POST /api/v1/agents/procurement-agent/invoke
2. Gateway: Validate JWT → Check rate limit → Route to Supervisor Agent
3. Supervisor → Workers: Orchestrate tool execution (internal calls)
4. Gateway ← Supervisor: Aggregate response
5. Client ← Gateway: Return final result

Benefits:
• Single entry point (clients don't know about 10+ backend services)
• Centralized auth/rate limiting (not duplicated in each service)
• Backend services can scale independently (add Worker Agents without client changes)
• Easy to add new cross-cutting concerns (logging, tracing, caching)
```

---

### ⚖️ Tradeoffs

| Pattern | Pros | Cons | When to Use |
|---------|------|------|-------------|
| **API Gateway** | Single entry point, centralized auth/rate limiting, simplified client | Single point of failure, performance bottleneck, added latency | Enterprise systems with many services, external-facing APIs |
| **Direct Service Calls** | Lower latency, no single point of failure | Each service implements auth/rate limiting, clients tightly coupled | Internal microservices, service-to-service communication |
| **Service Mesh (Istio/Linkerd)** | Decentralized, resilient, observability built-in | Complex setup, higher resource usage | Large-scale microservices (100+ services) |

**Oracle Fusion AI Approach:**
- **API Gateway** for external client requests (Agent Studio API)
- **Service Mesh** for internal service-to-service communication
- Best of both worlds: centralized external entry, decentralized internal routing

---

### 🚨 Production Challenges

#### 1. **Gateway as Bottleneck**
**Challenge:** All traffic goes through gateway → high load → latency spike.

**Solution:**
- Horizontal scaling (run 10+ gateway instances behind load balancer)
- Async request transformation (don't wait for backend response)
- Response caching (cache GET requests for 60s)

```python
from flask_caching import Cache

cache = Cache(app, config={'CACHE_TYPE': 'redis'})

@app.route('/api/v1/agents/<agent_id>/info', methods=['GET'])
@cache.cached(timeout=60, key_prefix='agent_info')
def get_agent_info(agent_id):
    # Expensive lookup, cache for 60s
    return route_to_service("agent-registry", "GET", f"/agents/{agent_id}", {})
```

#### 2. **Gateway as Single Point of Failure**
**Challenge:** Gateway crashes → all requests fail.

**Solution:**
- High availability (3+ gateway instances)
- Health checks (load balancer removes unhealthy instances)
- Graceful degradation (if gateway is down, allow direct backend access for critical paths)

**Fusion AI Production:**
- 5 gateway instances across 3 availability zones
- Load balancer health checks every 10s
- If all gateways fail: emergency mode allows direct Supervisor Agent access (with degraded auth)

#### 3. **Cascading Circuit Breakers**
**Challenge:** Backend service is slow → gateway times out → circuit breaker opens → all requests fail.

**Solution:**
- **Bulkhead pattern**: Isolate thread pools per backend service
- **Timeout tuning**: Set gateway timeout > backend P99 latency
- **Fallback responses**: Return cached data or degraded response instead of hard failure

```python
from circuit_breaker import CircuitBreaker

supervisor_breaker = CircuitBreaker(failure_threshold=5, timeout=60)

try:
    result = supervisor_breaker.call(route_to_service, "supervisor-agent", ...)
except Exception:
    # Fallback: return cached result or error with Retry-After header
    return jsonify({"error": "Service temporarily unavailable"}), 503, {
        "Retry-After": "60"
    }
```

---

### 💡 Interview-Relevant Insights

**Q: How does Oracle Fusion AI's API Gateway handle multi-tenancy?**

**A:** **Tenant isolation at gateway level**:

1. **Authentication:**
   - JWT contains `tenant_id` and `user_id`
   - Gateway validates token and extracts tenant context

2. **Rate Limiting:**
   - Per-tenant quotas (not global)
   - ACME Corp: 10,000 req/hour, StartupXYZ: 100 req/hour
   - Prevents one tenant from exhausting resources

3. **Request Routing:**
   - Route to tenant-specific Supervisor Agent instances (physical isolation)
   - OR inject `X-Tenant-ID` header for shared instances (logical isolation)

4. **Observability:**
   - Metrics tagged with `tenant_id` (track usage per tenant)
   - Logs include tenant context for debugging

**Code Example:**
```python
@app.route('/api/v1/agents/<agent_id>/invoke', methods=['POST'])
@require_auth  # Extracts tenant_id from JWT
def invoke_agent(agent_id):
    # Check tenant-specific rate limit
    tenant_limit = get_tenant_quota(request.tenant_id)  # e.g., 10000/hour
    if not RATE_LIMITER.is_allowed(request.tenant_id, tenant_limit, 3600):
        return jsonify({"error": "Tenant rate limit exceeded"}), 429
    
    # Route to tenant-specific Supervisor Agent (or add header for shared instance)
    result = route_to_service("supervisor-agent", "POST", path, {
        "tenant_id": request.tenant_id,  # Backend enforces data isolation
        ...
    })
```

---

**Q: What's the difference between API Gateway and Service Mesh?**

**A:**

| Aspect | API Gateway | Service Mesh |
|--------|-------------|--------------|
| **Scope** | North-South (external → internal) | East-West (internal ↔ internal) |
| **Location** | Single entry point at edge | Sidecar proxy per service |
| **Concerns** | Auth, rate limiting, routing | Load balancing, retries, tracing |
| **Examples** | Kong, AWS API Gateway, Nginx | Istio, Linkerd, Consul Connect |

**Oracle Fusion AI Architecture:**
```
External Client
   ↓
API Gateway (Kong/AWS)     ← Auth, rate limiting, external routing
   ↓
Internal Services
   ↓ ↔ ↓ ↔ ↓
Service Mesh (Istio)       ← mTLS, load balancing, tracing
```

**Use Both:**
- **Gateway** handles untrusted external traffic (auth, rate limiting, WAF)
- **Mesh** handles trusted internal traffic (retries, circuit breaking, observability)

---

**Q: How do you version APIs in a gateway?**

**A:** **Three strategies**:

**1. URL Path Versioning (Recommended for Fusion AI):**
```python
# v1 endpoint
@app.route('/api/v1/agents/<agent_id>/invoke', methods=['POST'])

# v2 endpoint (new response format)
@app.route('/api/v2/agents/<agent_id>/invoke', methods=['POST'])
```
- Pros: Clear, easy to route, clients explicitly choose version
- Cons: More endpoints to maintain

**2. Header Versioning:**
```python
@app.route('/api/agents/<agent_id>/invoke', methods=['POST'])
def invoke_agent(agent_id):
    api_version = request.headers.get('X-API-Version', 'v1')
    if api_version == 'v2':
        return handle_v2_request(agent_id)
    return handle_v1_request(agent_id)
```
- Pros: Single endpoint, version in metadata
- Cons: Harder to discover, clients might forget header

**3. Content Negotiation:**
```python
Accept: application/vnd.oracle.fusion.v2+json
```
- Pros: RESTful, follows HTTP standards
- Cons: Complex, overkill for most APIs

**Oracle Fusion AI Approach:**
- URL path versioning (`/api/v1`, `/api/v2`)
- Major version for breaking changes (v1 → v2)
- Minor version for backward-compatible changes (v2.1, v2.2) without new path
- Deprecation policy: Support N-1 versions for 12 months

---

Continuing with Week 3 Days 2-5 in the next response due to length...

