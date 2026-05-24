# Week 7 Days 3-5: Agent State, Evaluation & Recovery

## Day 3: Agent State Management

### 📚 Core Concepts

**Agent State Persistence** is critical for production systems where agents execute long-running tasks, need to recover from failures, or coordinate across distributed environments.

**State Management Strategies:**

**1. In-Memory State (Ephemeral)**
- **Storage**: Python dictionaries, class attributes
- **Lifecycle**: Process-bound (lost on restart)
- **Best For**: Short-lived agents, single-process execution, prototypes
- **Limitations**: No durability, no sharing across processes

**2. Redis State (Session Cache)**
- **Storage**: Redis key-value store with TTL
- **Lifecycle**: Session-scoped (minutes to hours)
- **Best For**: Multi-process agents, short-term coordination, fast lookups
- **Limitations**: Not for long-term storage, requires Redis infrastructure

**3. PostgreSQL State (Persistent)**
- **Storage**: Relational database with ACID guarantees
- **Lifecycle**: Permanent (survives restarts, failures)
- **Best For**: Long-running workflows, compliance/audit, complex queries
- **Limitations**: Slower than Redis, requires schema management

**4. Hybrid Approach (Production Standard)**
- **Active state**: Redis (fast access)
- **Checkpoint state**: PostgreSQL (durability)
- **Pattern**: Write-through cache, periodic snapshots

**State Machine Concepts:**
- **States**: Discrete phases (INITIALIZED, PLANNING, EXECUTING, WAITING_APPROVAL, COMPLETED, FAILED)
- **Transitions**: Valid moves between states (PLANNING → EXECUTING)
- **Guards**: Conditions that allow/prevent transitions
- **Actions**: Side effects during transitions (logging, notifications)

### 🎯 Why It Matters

**Oracle Fusion AI State Persistence:**

**Workflow Agents:**
- State stored in **Fusion Apps database** (PostgreSQL-like)
- Each workflow execution has persistent record
- Tracks current node, completed nodes, variable values
- Enables **resumption after failure** (checkpoint-based recovery)
- Supports **long-running workflows** with human approval gates (can wait days/weeks)

**Supervisor Agents:**
- **Session state**: Redis-like cache for active reasoning
- **Conversation history**: PostgreSQL for audit/context
- **Tool execution results**: Cached in-memory, checkpointed to DB
- **Multi-turn interactions**: State survives across user messages

**Critical Requirements:**
1. **Fault Tolerance**: Agent crash doesn't lose progress
2. **Observability**: Debug what agent was thinking at step N
3. **Compliance**: Audit trail of all decisions/actions
4. **Resumability**: Pick up where left off after interruption

### 🏢 Enterprise Use Case

**Fusion AI Procurement Workflow (Multi-Day Execution):**

```
Day 1, 9:00 AM: User submits requisition REQ-12345
  State: {
    workflow_id: "wf-abc123",
    current_node: "fetch_requisition",
    status: "EXECUTING",
    variables: {requisition_id: "REQ-12345"},
    completed_nodes: []
  }

Day 1, 9:01 AM: Policy check complete, amount > $10K, needs approval
  State: {
    workflow_id: "wf-abc123",
    current_node: "request_approval",
    status: "WAITING_APPROVAL",
    variables: {
      requisition_id: "REQ-12345",
      total_amount: 15000,
      requires_approval: true,
      approval_request_id: "apr-xyz789"
    },
    completed_nodes: ["fetch_requisition", "check_policy", "amount_check"]
  }
  → State persisted to PostgreSQL
  → Approval notification sent to manager
  → Workflow enters suspended state

Day 3, 2:30 PM: Manager approves (48 hours later)
  → System loads state from PostgreSQL
  → Resumes from "request_approval" node
  → Transitions to "approval_decision" node
  
  State: {
    workflow_id: "wf-abc123",
    current_node: "approval_decision",
    status: "EXECUTING",
    variables: {
      ...previous variables,
      approval_decision: "approved",
      approved_by: "john.manager@company.com",
      approved_at: "2026-05-26T14:30:00Z"
    },
    completed_nodes: [...previous, "request_approval"]
  }

Day 3, 2:31 PM: Workflow completes
  State: {
    workflow_id: "wf-abc123",
    current_node: "notify_requester",
    status: "COMPLETED",
    variables: {...},
    completed_nodes: [...all nodes],
    completed_at: "2026-05-26T14:31:00Z"
  }
```

**Without state persistence**: 48-hour wait would require manual tracking, lose context, risk inconsistency.

### 🔧 Hands-On Exercise

**Implement production-grade state management with Redis + PostgreSQL:**

```python
from typing import Dict, List, Optional, Any
from dataclasses import dataclass, field, asdict
from enum import Enum
from datetime import datetime
import json
import redis
import psycopg2
from psycopg2.extras import Json
import uuid
import time

class AgentStatus(Enum):
    """Agent execution states."""
    INITIALIZED = "initialized"
    PLANNING = "planning"
    EXECUTING = "executing"
    WAITING_TOOL = "waiting_tool"
    WAITING_APPROVAL = "waiting_approval"
    PAUSED = "paused"
    COMPLETED = "completed"
    FAILED = "failed"
    TIMEOUT = "timeout"

@dataclass
class AgentState:
    """Complete agent state snapshot."""
    agent_id: str
    session_id: str
    status: AgentStatus
    current_step: int
    max_steps: int
    user_query: str
    thought_history: List[str] = field(default_factory=list)
    action_history: List[Dict] = field(default_factory=list)
    variables: Dict[str, Any] = field(default_factory=dict)
    created_at: str = field(default_factory=lambda: datetime.utcnow().isoformat())
    updated_at: str = field(default_factory=lambda: datetime.utcnow().isoformat())
    error_message: Optional[str] = None
    
    def to_dict(self) -> Dict:
        """Convert to dictionary for serialization."""
        data = asdict(self)
        data['status'] = self.status.value
        return data
    
    @classmethod
    def from_dict(cls, data: Dict) -> 'AgentState':
        """Reconstruct from dictionary."""
        data['status'] = AgentStatus(data['status'])
        return cls(**data)

class StateStore:
    """Abstract state storage interface."""
    
    def save_state(self, state: AgentState):
        raise NotImplementedError
    
    def load_state(self, agent_id: str, session_id: str) -> Optional[AgentState]:
        raise NotImplementedError
    
    def delete_state(self, agent_id: str, session_id: str):
        raise NotImplementedError

class RedisStateStore(StateStore):
    """Redis-based state storage for fast session access."""
    
    def __init__(self, host: str = "localhost", port: int = 6379, ttl: int = 3600):
        self.redis_client = redis.Redis(host=host, port=port, decode_responses=True)
        self.ttl = ttl  # Time-to-live in seconds
    
    def _key(self, agent_id: str, session_id: str) -> str:
        return f"agent_state:{agent_id}:{session_id}"
    
    def save_state(self, state: AgentState):
        """Save state to Redis with TTL."""
        key = self._key(state.agent_id, state.session_id)
        state.updated_at = datetime.utcnow().isoformat()
        
        # Serialize to JSON
        data = json.dumps(state.to_dict())
        
        # Save with expiration
        self.redis_client.setex(key, self.ttl, data)
        print(f"✓ Saved state to Redis: {key} (TTL: {self.ttl}s)")
    
    def load_state(self, agent_id: str, session_id: str) -> Optional[AgentState]:
        """Load state from Redis."""
        key = self._key(agent_id, session_id)
        data = self.redis_client.get(key)
        
        if not data:
            print(f"✗ State not found in Redis: {key}")
            return None
        
        # Deserialize
        state_dict = json.loads(data)
        state = AgentState.from_dict(state_dict)
        print(f"✓ Loaded state from Redis: {key}")
        return state
    
    def delete_state(self, agent_id: str, session_id: str):
        """Delete state from Redis."""
        key = self._key(agent_id, session_id)
        self.redis_client.delete(key)
        print(f"✓ Deleted state from Redis: {key}")

class PostgreSQLStateStore(StateStore):
    """PostgreSQL-based state storage for durable persistence."""
    
    def __init__(self, connection_string: str):
        self.conn = psycopg2.connect(connection_string)
        self._init_schema()
    
    def _init_schema(self):
        """Create state table if not exists."""
        with self.conn.cursor() as cur:
            cur.execute("""
                CREATE TABLE IF NOT EXISTS agent_states (
                    agent_id VARCHAR(255),
                    session_id VARCHAR(255),
                    status VARCHAR(50),
                    current_step INTEGER,
                    max_steps INTEGER,
                    user_query TEXT,
                    thought_history JSONB,
                    action_history JSONB,
                    variables JSONB,
                    created_at TIMESTAMP,
                    updated_at TIMESTAMP,
                    error_message TEXT,
                    PRIMARY KEY (agent_id, session_id)
                )
            """)
            
            # Index for queries
            cur.execute("""
                CREATE INDEX IF NOT EXISTS idx_agent_states_status 
                ON agent_states(status)
            """)
            
            cur.execute("""
                CREATE INDEX IF NOT EXISTS idx_agent_states_updated 
                ON agent_states(updated_at DESC)
            """)
            
            self.conn.commit()
        print("✓ PostgreSQL schema initialized")
    
    def save_state(self, state: AgentState):
        """Save state to PostgreSQL."""
        state.updated_at = datetime.utcnow().isoformat()
        
        with self.conn.cursor() as cur:
            cur.execute("""
                INSERT INTO agent_states 
                (agent_id, session_id, status, current_step, max_steps, 
                 user_query, thought_history, action_history, variables, 
                 created_at, updated_at, error_message)
                VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
                ON CONFLICT (agent_id, session_id) 
                DO UPDATE SET
                    status = EXCLUDED.status,
                    current_step = EXCLUDED.current_step,
                    thought_history = EXCLUDED.thought_history,
                    action_history = EXCLUDED.action_history,
                    variables = EXCLUDED.variables,
                    updated_at = EXCLUDED.updated_at,
                    error_message = EXCLUDED.error_message
            """, (
                state.agent_id,
                state.session_id,
                state.status.value,
                state.current_step,
                state.max_steps,
                state.user_query,
                Json(state.thought_history),
                Json(state.action_history),
                Json(state.variables),
                state.created_at,
                state.updated_at,
                state.error_message
            ))
            self.conn.commit()
        
        print(f"✓ Saved state to PostgreSQL: {state.agent_id}/{state.session_id}")
    
    def load_state(self, agent_id: str, session_id: str) -> Optional[AgentState]:
        """Load state from PostgreSQL."""
        with self.conn.cursor() as cur:
            cur.execute("""
                SELECT agent_id, session_id, status, current_step, max_steps,
                       user_query, thought_history, action_history, variables,
                       created_at, updated_at, error_message
                FROM agent_states
                WHERE agent_id = %s AND session_id = %s
            """, (agent_id, session_id))
            
            row = cur.fetchone()
            if not row:
                print(f"✗ State not found in PostgreSQL: {agent_id}/{session_id}")
                return None
            
            state = AgentState(
                agent_id=row[0],
                session_id=row[1],
                status=AgentStatus(row[2]),
                current_step=row[3],
                max_steps=row[4],
                user_query=row[5],
                thought_history=row[6],
                action_history=row[7],
                variables=row[8],
                created_at=row[9].isoformat() if row[9] else None,
                updated_at=row[10].isoformat() if row[10] else None,
                error_message=row[11]
            )
            
            print(f"✓ Loaded state from PostgreSQL: {agent_id}/{session_id}")
            return state
    
    def delete_state(self, agent_id: str, session_id: str):
        """Delete state from PostgreSQL."""
        with self.conn.cursor() as cur:
            cur.execute("""
                DELETE FROM agent_states
                WHERE agent_id = %s AND session_id = %s
            """, (agent_id, session_id))
            self.conn.commit()
        print(f"✓ Deleted state from PostgreSQL: {agent_id}/{session_id}")
    
    def get_active_sessions(self, limit: int = 100) -> List[AgentState]:
        """Get all active agent sessions."""
        with self.conn.cursor() as cur:
            cur.execute("""
                SELECT agent_id, session_id, status, current_step, max_steps,
                       user_query, thought_history, action_history, variables,
                       created_at, updated_at, error_message
                FROM agent_states
                WHERE status IN ('executing', 'waiting_tool', 'waiting_approval', 'paused')
                ORDER BY updated_at DESC
                LIMIT %s
            """, (limit,))
            
            results = []
            for row in cur.fetchall():
                state = AgentState(
                    agent_id=row[0],
                    session_id=row[1],
                    status=AgentStatus(row[2]),
                    current_step=row[3],
                    max_steps=row[4],
                    user_query=row[5],
                    thought_history=row[6],
                    action_history=row[7],
                    variables=row[8],
                    created_at=row[9].isoformat() if row[9] else None,
                    updated_at=row[10].isoformat() if row[10] else None,
                    error_message=row[11]
                )
                results.append(state)
            
            return results

class HybridStateManager:
    """Production state manager: Redis (hot) + PostgreSQL (durable)."""
    
    def __init__(self, redis_store: RedisStateStore, postgres_store: PostgreSQLStateStore):
        self.redis = redis_store
        self.postgres = postgres_store
        self.checkpoint_interval = 5  # Checkpoint to PostgreSQL every N state updates
        self.update_counter = {}
    
    def save_state(self, state: AgentState):
        """Save to Redis immediately, checkpoint to PostgreSQL periodically."""
        # Always save to Redis (fast)
        self.redis.save_state(state)
        
        # Checkpoint to PostgreSQL based on interval or critical states
        session_key = f"{state.agent_id}:{state.session_id}"
        self.update_counter[session_key] = self.update_counter.get(session_key, 0) + 1
        
        should_checkpoint = (
            self.update_counter[session_key] % self.checkpoint_interval == 0 or
            state.status in [AgentStatus.WAITING_APPROVAL, AgentStatus.COMPLETED, AgentStatus.FAILED]
        )
        
        if should_checkpoint:
            self.postgres.save_state(state)
            print(f"📸 Checkpoint created in PostgreSQL")
    
    def load_state(self, agent_id: str, session_id: str) -> Optional[AgentState]:
        """Load from Redis first (fast), fallback to PostgreSQL."""
        # Try Redis first
        state = self.redis.load_state(agent_id, session_id)
        
        if state:
            return state
        
        # Fallback to PostgreSQL
        print("⚠️ Redis miss, loading from PostgreSQL...")
        state = self.postgres.load_state(agent_id, session_id)
        
        # Warm Redis cache
        if state:
            self.redis.save_state(state)
        
        return state
    
    def complete_session(self, agent_id: str, session_id: str):
        """Mark session complete and persist final state."""
        state = self.load_state(agent_id, session_id)
        if state:
            state.status = AgentStatus.COMPLETED
            state.updated_at = datetime.utcnow().isoformat()
            
            # Final checkpoint to PostgreSQL
            self.postgres.save_state(state)
            
            # Can optionally delete from Redis to save memory
            # self.redis.delete_state(agent_id, session_id)


# Mock Redis and PostgreSQL for demo
class MockRedisClient:
    """In-memory mock of Redis."""
    def __init__(self):
        self.store = {}
    
    def setex(self, key: str, ttl: int, value: str):
        self.store[key] = value
    
    def get(self, key: str):
        return self.store.get(key)
    
    def delete(self, key: str):
        if key in self.store:
            del self.store[key]

class MockPostgreSQLStore(StateStore):
    """In-memory mock of PostgreSQL."""
    def __init__(self):
        self.store = {}
    
    def save_state(self, state: AgentState):
        key = f"{state.agent_id}:{state.session_id}"
        self.store[key] = state.to_dict()
        print(f"✓ Saved state to Mock PostgreSQL: {key}")
    
    def load_state(self, agent_id: str, session_id: str) -> Optional[AgentState]:
        key = f"{agent_id}:{session_id}"
        data = self.store.get(key)
        if data:
            print(f"✓ Loaded state from Mock PostgreSQL: {key}")
            return AgentState.from_dict(data)
        return None
    
    def delete_state(self, agent_id: str, session_id: str):
        key = f"{agent_id}:{session_id}"
        if key in self.store:
            del self.store[key]
            print(f"✓ Deleted state from Mock PostgreSQL: {key}")


# Demo: Agent with state persistence
class StatefulAgent:
    """Agent that persists state across steps."""
    
    def __init__(self, agent_id: str, state_manager: HybridStateManager):
        self.agent_id = agent_id
        self.state_manager = state_manager
        self.session_id = None
        self.state = None
    
    def start_session(self, user_query: str, max_steps: int = 10):
        """Initialize new agent session."""
        self.session_id = str(uuid.uuid4())
        
        self.state = AgentState(
            agent_id=self.agent_id,
            session_id=self.session_id,
            status=AgentStatus.INITIALIZED,
            current_step=0,
            max_steps=max_steps,
            user_query=user_query
        )
        
        self.state_manager.save_state(self.state)
        print(f"\n🤖 Agent session started: {self.session_id}")
        print(f"   Query: {user_query}")
    
    def resume_session(self, session_id: str):
        """Resume existing session from state."""
        self.session_id = session_id
        self.state = self.state_manager.load_state(self.agent_id, session_id)
        
        if not self.state:
            raise ValueError(f"Session {session_id} not found")
        
        print(f"\n🔄 Agent session resumed: {session_id}")
        print(f"   Status: {self.state.status.value}")
        print(f"   Step: {self.state.current_step}/{self.state.max_steps}")
    
    def execute_step(self, thought: str, action: Dict):
        """Execute one reasoning step with state persistence."""
        if not self.state:
            raise ValueError("No active session")
        
        self.state.current_step += 1
        self.state.status = AgentStatus.EXECUTING
        self.state.thought_history.append(thought)
        self.state.action_history.append(action)
        
        # Save state after each step
        self.state_manager.save_state(self.state)
        
        print(f"\n--- Step {self.state.current_step} ---")
        print(f"💭 Thought: {thought}")
        print(f"🔧 Action: {action.get('tool', 'none')}")
        
        # Simulate work
        time.sleep(0.1)
    
    def wait_for_approval(self, approval_request: Dict):
        """Enter waiting state (simulates human approval gate)."""
        self.state.status = AgentStatus.WAITING_APPROVAL
        self.state.variables['approval_request'] = approval_request
        
        # Critical: checkpoint to PostgreSQL
        self.state_manager.save_state(self.state)
        
        print(f"\n⏸️ Waiting for approval: {approval_request.get('message')}")
        print("   State persisted. Agent can be resumed later.")
    
    def complete_session(self, result: str):
        """Mark session complete."""
        self.state.status = AgentStatus.COMPLETED
        self.state.variables['final_result'] = result
        
        self.state_manager.complete_session(self.agent_id, self.session_id)
        
        print(f"\n✅ Session complete: {self.session_id}")
        print(f"   Result: {result}")


# Demo
if __name__ == "__main__":
    # Setup state stores (mocked for demo)
    mock_redis = MockRedisClient()
    redis_store = RedisStateStore()
    redis_store.redis_client = mock_redis
    
    postgres_store = MockPostgreSQLStore()
    
    state_manager = HybridStateManager(redis_store, postgres_store)
    
    # Create agent
    agent = StatefulAgent("procurement_agent", state_manager)
    
    # Start new session
    agent.start_session("Process requisition REQ-12345", max_steps=10)
    session_id = agent.session_id
    
    # Execute some steps
    agent.execute_step(
        thought="Need to fetch requisition details",
        action={"tool": "get_requisition", "params": {"id": "REQ-12345"}}
    )
    
    agent.execute_step(
        thought="Check if amount requires approval",
        action={"tool": "check_policy", "params": {"amount": 15000}}
    )
    
    # Wait for approval (simulates multi-day workflow)
    agent.wait_for_approval({
        "message": "Requisition $15K requires manager approval",
        "approver": "john.manager@company.com"
    })
    
    print("\n" + "="*60)
    print("⏰ 48 hours pass... manager approves...")
    print("="*60)
    
    # Resume session (simulates restart after approval)
    agent2 = StatefulAgent("procurement_agent", state_manager)
    agent2.resume_session(session_id)
    
    # Continue execution
    agent2.execute_step(
        thought="Approval received, create purchase order",
        action={"tool": "create_po", "params": {"requisition_id": "REQ-12345"}}
    )
    
    agent2.complete_session("Purchase order PO-12345 created successfully")
    
    print("\n" + "="*60)
    print(f"📊 Session Summary:")
    print(f"   Total steps: {agent2.state.current_step}")
    print(f"   Thoughts: {len(agent2.state.thought_history)}")
    print(f"   Actions: {len(agent2.state.action_history)}")
    print(f"   Status: {agent2.state.status.value}")
```

### 📊 Architecture Flow

**Hybrid State Persistence Pattern:**

```
Agent executes step
    ↓
Update in-memory state
    ↓
Save to Redis (immediate)
    TTL: 1 hour
    Purpose: Fast session access
    ↓
Checkpoint to PostgreSQL (periodic or critical states)
    - Every 5 steps
    - Before waiting for approval
    - On completion/failure
    Purpose: Durable recovery point
    ↓
Continue execution or pause

On Resume:
    Load from Redis (fast path)
    ↓ If Redis miss
    Load from PostgreSQL (recovery path)
    ↓
    Warm Redis cache
    ↓
    Continue execution
```

### ⚖️ Tradeoffs

**State Storage Options:**

| Aspect | Redis | PostgreSQL | Hybrid | In-Memory |
|--------|-------|------------|--------|-----------|
| **Speed** | 10-100x faster | Baseline | Fast reads | Fastest |
| **Durability** | Low (lost on crash) | High (ACID) | High | None |
| **Query Capability** | Limited | Rich (SQL) | Best | None |
| **Cost** | Medium | Medium | Higher | Free |
| **Scalability** | Excellent | Good | Good | Poor |
| **Use Case** | Session cache | Checkpoints | Production | Prototypes |

**Oracle Fusion AI Choice**: Hybrid (inferred)
- Active workflows: In-memory + DB checkpoints
- Long-running: PostgreSQL primary
- Multi-instance coordination: Shared DB state

### 🚨 Production Challenges

1. **State Size Explosion**: Agent state grows unbounded with long conversations
   - **Solution**: Sliding window (keep last N steps), summarize old history, compress with LLM
   - **Pattern**: Full state in PostgreSQL, compressed view in Redis

2. **Concurrent State Updates**: Multiple processes updating same agent state
   - **Solution**: Optimistic locking (version field), last-write-wins with conflict detection
   - **Pattern**: Single writer per session, distribute sessions across workers

3. **Zombie Sessions**: Agents that never complete (crash, timeout, infinite loop)
   - **Solution**: 
     - TTL-based cleanup (sessions older than 24h marked stale)
     - Heartbeat mechanism (update timestamp every minute)
     - Dead session garbage collector (background job)
   - **PostgreSQL query**: `UPDATE agent_states SET status='timeout' WHERE status IN ('executing', 'waiting_tool') AND updated_at < NOW() - INTERVAL '1 hour'`

### 💡 Interview-Relevant Insights

**Q: "How does Oracle Fusion AI handle workflow state for long-running processes?"**

**A:** **Checkpoint-based persistence strategy**:

1. **Workflow Execution Record**:
   - Persisted to Fusion Apps database (PostgreSQL)
   - Tracks: workflow_id, current_node, status, variables, node_history
   - Updated after each node execution

2. **Node-level Checkpointing**:
   - Every node completion → checkpoint
   - Stores: node output, execution time, status
   - Enables restart from last successful node

3. **Human-in-the-Loop States**:
   - Approval nodes → workflow enters SUSPENDED state
   - Can wait days/weeks for human action
   - State fully persisted, no timeout
   - On approval → workflow resumes from checkpoint

4. **Idempotency Design**:
   - Nodes designed to be re-executable
   - Same inputs → same outputs (no side effects on retry)
   - Critical for fault tolerance

**Real example**: Requisition approval workflow waits 48 hours for manager approval. System can restart, deploy new version, scale down—workflow resumes correctly when approval received.

**Q: "What's the difference between session state and checkpoint state?"**

**A:**

**Session State (Redis/In-Memory)**:
- **Purpose**: Fast access to active execution context
- **Scope**: Current conversation, temporary variables
- **Lifetime**: Minutes to hours (TTL-based)
- **Examples**: Current agent thoughts, tool results, conversation buffer
- **Optimization**: Stored in Redis for multi-instance coordination

**Checkpoint State (PostgreSQL)**:
- **Purpose**: Durable recovery points
- **Scope**: Critical execution milestones
- **Lifetime**: Permanent (until workflow completes)
- **Examples**: Completed nodes, approval decisions, business object updates
- **Guarantee**: ACID transactions, audit trail

**Production Pattern**:
- Write session state to Redis on every step (cheap, fast)
- Write checkpoint to PostgreSQL every N steps or critical states (expensive, durable)
- On failure: Resume from last checkpoint, replay steps if needed

**Q: "How would you design state management for a multi-agent system?"**

**A:** **Shared state coordination patterns**:

1. **Supervisor-Worker Model** (Fusion AI uses this):
   - **Supervisor state**: Task decomposition, agent assignments, aggregation status
   - **Worker state**: Individual subtask execution, independent checkpoints
   - **Coordination**: Supervisor polls worker states, no direct worker-to-worker communication
   - **Storage**: Each agent has separate state record, linked by workflow_id

2. **State Schema**:
```sql
CREATE TABLE agent_states (
    workflow_id UUID,
    agent_id VARCHAR,
    agent_role VARCHAR,  -- 'supervisor' or 'worker'
    parent_agent_id VARCHAR,  -- NULL for supervisor
    status VARCHAR,
    current_task JSONB,
    task_result JSONB,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    PRIMARY KEY (workflow_id, agent_id)
);

-- Supervisor queries worker status
SELECT agent_id, status, task_result 
FROM agent_states 
WHERE workflow_id = ? AND parent_agent_id = 'supervisor_123';
```

3. **Conflict Resolution**:
   - Optimistic locking: Add `version` column, increment on update
   - Transaction isolation: SERIALIZABLE for critical updates
   - Retry logic: Exponential backoff on version conflict

---

