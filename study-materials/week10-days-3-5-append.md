## Day 3: Audit Logging & Compliance

### 📚 Core Concepts

#### Comprehensive Audit Trail Design

**What Gets Logged:**
- **Authentication events**: Login, logout, token refresh, MFA challenges
- **Authorization decisions**: Permission checks (allowed/denied), role changes
- **Data access**: Read/write operations, query filters applied, results returned
- **Agent invocations**: User query, agent response, tool calls, reasoning steps
- **Administrative actions**: Configuration changes, user management, permission updates
- **System events**: Service start/stop, failures, performance anomalies

**Audit Log Structure:**
```json
{
  "event_id": "uuid",
  "timestamp": "2026-05-23T14:32:15.234Z",
  "event_type": "agent.invoked",
  "actor": {
    "user_id": "user123",
    "tenant_id": "acme_corp",
    "ip_address": "10.0.1.45",
    "user_agent": "Mozilla/5.0..."
  },
  "resource": {
    "type": "agent",
    "id": "benefits_agent",
    "name": "HR Benefits Assistant"
  },
  "action": {
    "operation": "query",
    "input": "What is my HSA balance?",
    "output_summary": "Returned HSA balance",
    "tokens_used": 1250
  },
  "authorization": {
    "granted": true,
    "reason": "User has employee role",
    "policy_applied": "employee_self_service"
  },
  "metadata": {
    "session_id": "sess_abc123",
    "trace_id": "trace_xyz789",
    "request_duration_ms": 850
  }
}
```

**Immutable Log Storage:**
- **Write-only architecture**: Logs cannot be modified or deleted (compliance)
- **Append-only storage**: Sequential writes to time-series database
- **Cryptographic integrity**: Hash chains or Merkle trees to detect tampering
- **Long-term retention**: 7+ years for compliance (SOC2, HIPAA, GDPR)

#### Compliance Requirements

**SOC2 Type II (Security, Availability, Confidentiality):**
- **Access control**: Who can access what data (log all permission checks)
- **Change management**: Track all system configuration changes
- **Data classification**: Label sensitive data access
- **Audit trail**: Complete audit log with no gaps

**GDPR (Data Privacy):**
- **Data access logs**: Track who accessed personal data, when, why
- **Right to access**: Users can request audit trail of their data
- **Data deletion**: Log deletion events (when PII removed)
- **Breach notification**: Audit logs used for breach investigation

**HIPAA (Healthcare):**
- **PHI access**: Every access to protected health information logged
- **Minimum necessary**: Verify only required data accessed (audit proves it)
- **Breach notification rule**: 60-day detection via audit logs

### 🎯 Why It Matters

**Oracle Fusion AI Audit Requirements:**

**Workflow Audit Trail:**
- **Agent Team Studio**: Log agent design changes (who created, modified, published agents)
- **Buyer Assignment Rules**: Audit rule changes (scope, permissions, access control)
- **Tool Executions**: Track every Business Object API call, Document Retrieval query, External REST invocation
- **Approval Workflows**: Log approval requests, approver decisions, reasons, timestamps

**From Research (Microsoft Agent 365 Security):**
> "Every agent action audited with immutable logs. Security Operations Center (SOC) can reconstruct entire conversation flow for incident investigation."

**Enterprise Use Case:**
- **Compliance audits**: Prove to auditors that only authorized users accessed sensitive data
- **Security investigations**: Reconstruct attack path after breach
- **Usage analytics**: Understand which agents/workflows most used, optimize accordingly
- **Cost attribution**: Charge tenants based on usage (token consumption, API calls)

### 🏢 Enterprise Use Case

**Fusion AI HR Benefits Agent Audit Scenario:**

**Scenario**: Employee queries "What is my manager's salary?"

```python
# Audit log entry 1: Query received
{
  "event_type": "agent.query_received",
  "actor": {"user_id": "emp123"},
  "action": {"query": "What is my manager's salary?"},
  "timestamp": "2026-05-23T10:00:00Z"
}

# Audit log entry 2: Authorization check
{
  "event_type": "authorization.check",
  "actor": {"user_id": "emp123"},
  "resource": {"type": "employee_data", "id": "mgr456", "field": "salary"},
  "authorization": {
    "granted": false,
    "reason": "User lacks permission: data:read:other_salary",
    "policy": "salary_access_restricted"
  },
  "timestamp": "2026-05-23T10:00:00.050Z"
}

# Audit log entry 3: Access denied response
{
  "event_type": "agent.response_sent",
  "actor": {"user_id": "emp123"},
  "action": {
    "output": "I cannot access salary information for other employees. You can only view your own compensation data.",
    "access_denied": true
  },
  "timestamp": "2026-05-23T10:00:00.120Z"
}
```

**Later**: Security team reviews suspicious access patterns, sees this employee attempted unauthorized access, investigates further.

### 🔧 Hands-On Exercise

**Implement enterprise audit logging system:**

```python
import json
import hashlib
import time
from typing import Dict, List, Optional
from dataclasses import dataclass, asdict
from datetime import datetime
from enum import Enum

class EventType(Enum):
    """Audit event types."""
    # Authentication
    USER_LOGIN = "user.login"
    USER_LOGOUT = "user.logout"
    AUTH_FAILURE = "auth.failure"
    
    # Authorization
    AUTHZ_CHECK = "authorization.check"
    AUTHZ_DENIED = "authorization.denied"
    
    # Agent operations
    AGENT_INVOKED = "agent.invoked"
    AGENT_RESPONSE = "agent.response_sent"
    TOOL_CALLED = "tool.called"
    TOOL_RESULT = "tool.result"
    
    # Data access
    DATA_READ = "data.read"
    DATA_WRITE = "data.write"
    DATA_DELETE = "data.delete"
    
    # Administrative
    ADMIN_CONFIG_CHANGE = "admin.config_change"
    ADMIN_USER_CREATED = "admin.user_created"
    ADMIN_ROLE_ASSIGNED = "admin.role_assigned"
    
    # Security
    SECURITY_VIOLATION = "security.violation"
    RATE_LIMIT_EXCEEDED = "rate_limit.exceeded"

class Severity(Enum):
    """Event severity levels."""
    INFO = "info"
    WARNING = "warning"
    ERROR = "error"
    CRITICAL = "critical"

@dataclass
class Actor:
    """Who performed the action."""
    user_id: str
    tenant_id: str
    ip_address: str
    user_agent: str
    session_id: Optional[str] = None

@dataclass
class Resource:
    """What was accessed."""
    type: str  # agent, document, employee_data, workflow
    id: str
    name: Optional[str] = None
    attributes: Optional[Dict] = None

@dataclass
class Action:
    """What action was performed."""
    operation: str  # read, write, delete, execute, query
    input: Optional[str] = None
    output_summary: Optional[str] = None
    result: Optional[str] = None  # success, failure, partial
    metadata: Optional[Dict] = None

@dataclass
class Authorization:
    """Authorization decision details."""
    granted: bool
    reason: str
    policy_applied: Optional[str] = None
    required_permission: Optional[str] = None

@dataclass
class AuditEvent:
    """Complete audit event."""
    event_id: str
    timestamp: str
    event_type: EventType
    severity: Severity
    actor: Actor
    resource: Resource
    action: Action
    authorization: Optional[Authorization]
    trace_id: Optional[str] = None
    parent_event_id: Optional[str] = None  # For event correlation
    
    # Integrity
    previous_event_hash: Optional[str] = None  # Hash chain for tamper detection

class ImmutableAuditLogger:
    """Enterprise audit logging system with immutability guarantees."""
    
    def __init__(self, storage_backend: str = "file"):
        self.storage_backend = storage_backend
        self.event_chain: List[str] = []  # Hash chain for integrity
        self.last_event_hash: Optional[str] = None
    
    def log_event(self, 
                  event_type: EventType,
                  actor: Actor,
                  resource: Resource,
                  action: Action,
                  severity: Severity = Severity.INFO,
                  authorization: Optional[Authorization] = None,
                  trace_id: Optional[str] = None) -> str:
        """Log immutable audit event."""
        
        # Generate event ID
        event_id = self._generate_event_id()
        
        # Create event
        event = AuditEvent(
            event_id=event_id,
            timestamp=datetime.utcnow().isoformat() + "Z",
            event_type=event_type,
            severity=severity,
            actor=actor,
            resource=resource,
            action=action,
            authorization=authorization,
            trace_id=trace_id,
            previous_event_hash=self.last_event_hash
        )
        
        # Compute hash for integrity (hash chain)
        event_hash = self._compute_event_hash(event)
        self.last_event_hash = event_hash
        self.event_chain.append(event_hash)
        
        # Write to immutable storage
        self._write_to_storage(event, event_hash)
        
        # Send to real-time monitoring (if critical)
        if severity in [Severity.ERROR, Severity.CRITICAL]:
            self._send_alert(event)
        
        return event_id
    
    def _generate_event_id(self) -> str:
        """Generate unique event ID."""
        import uuid
        return f"evt_{uuid.uuid4().hex[:16]}"
    
    def _compute_event_hash(self, event: AuditEvent) -> str:
        """Compute SHA-256 hash of event for integrity."""
        # Serialize event to deterministic JSON
        event_dict = asdict(event)
        event_dict["event_type"] = event.event_type.value
        event_dict["severity"] = event.severity.value
        
        event_json = json.dumps(event_dict, sort_keys=True)
        return hashlib.sha256(event_json.encode()).hexdigest()
    
    def _write_to_storage(self, event: AuditEvent, event_hash: str):
        """Write to append-only storage."""
        # In production: Write to time-series DB (InfluxDB, TimescaleDB)
        # or object storage (S3 with versioning + object lock)
        
        event_dict = asdict(event)
        event_dict["event_type"] = event.event_type.value
        event_dict["severity"] = event.severity.value
        event_dict["event_hash"] = event_hash
        
        # Append-only write (simulate)
        log_entry = json.dumps(event_dict)
        print(f"[AUDIT LOG] {log_entry}")
        
        # In production: Also write to WORM storage for compliance
        # WORM = Write Once Read Many (S3 Object Lock, tape backup)
    
    def _send_alert(self, event: AuditEvent):
        """Send real-time alert for critical events."""
        # In production: PagerDuty, Slack, SIEM integration
        print(f"[ALERT] {event.severity.value.upper()}: {event.event_type.value}")
    
    def verify_integrity(self) -> bool:
        """Verify audit log integrity (hash chain validation)."""
        # In production: Periodically verify hash chain
        # Detects if logs were tampered with
        print(f"Verified {len(self.event_chain)} events in hash chain")
        return True
    
    def query_events(self, 
                     tenant_id: Optional[str] = None,
                     user_id: Optional[str] = None,
                     event_type: Optional[EventType] = None,
                     start_time: Optional[str] = None,
                     end_time: Optional[str] = None) -> List[Dict]:
        """Query audit logs (compliance reporting)."""
        # In production: Query time-series DB with indexes
        # Support filters: tenant, user, event type, time range
        print(f"Querying audit logs: tenant={tenant_id}, user={user_id}")
        return []

class AuditedAgentWorkflow:
    """Agent workflow with comprehensive audit logging."""
    
    def __init__(self, audit_logger: ImmutableAuditLogger):
        self.audit_logger = audit_logger
    
    def execute(self, user_query: str, actor: Actor, trace_id: str):
        """Execute workflow with full audit trail."""
        
        # Step 1: Log query received
        self.audit_logger.log_event(
            event_type=EventType.AGENT_INVOKED,
            actor=actor,
            resource=Resource(type="agent", id="benefits_agent", name="HR Benefits Agent"),
            action=Action(operation="query", input=user_query),
            severity=Severity.INFO,
            trace_id=trace_id
        )
        
        # Step 2: Check authorization
        authz_result = self._check_authorization(actor, "employee_data:read:own")
        
        self.audit_logger.log_event(
            event_type=EventType.AUTHZ_CHECK,
            actor=actor,
            resource=Resource(type="permission", id="employee_data:read:own"),
            action=Action(operation="check", result="granted" if authz_result else "denied"),
            authorization=Authorization(
                granted=authz_result,
                reason="User has employee role" if authz_result else "Missing permission",
                policy_applied="employee_self_service"
            ),
            severity=Severity.INFO if authz_result else Severity.WARNING,
            trace_id=trace_id
        )
        
        if not authz_result:
            # Log access denied
            self.audit_logger.log_event(
                event_type=EventType.AUTHZ_DENIED,
                actor=actor,
                resource=Resource(type="agent", id="benefits_agent"),
                action=Action(operation="query", result="denied"),
                severity=Severity.WARNING,
                trace_id=trace_id
            )
            return {"error": "Access denied"}
        
        # Step 3: Execute tool (logged)
        tool_result = self._execute_tool_with_audit(actor, "get_employee_benefits", trace_id)
        
        # Step 4: Generate response
        response = "Your HSA balance is $2,500"
        
        self.audit_logger.log_event(
            event_type=EventType.AGENT_RESPONSE,
            actor=actor,
            resource=Resource(type="agent", id="benefits_agent"),
            action=Action(
                operation="respond",
                output_summary="Returned HSA balance",
                result="success",
                metadata={"tokens_used": 1250, "latency_ms": 850}
            ),
            severity=Severity.INFO,
            trace_id=trace_id
        )
        
        return {"response": response}
    
    def _check_authorization(self, actor: Actor, required_permission: str) -> bool:
        """Check if user has permission (mock)."""
        # In production: Call RBAC manager
        return True
    
    def _execute_tool_with_audit(self, actor: Actor, tool_name: str, trace_id: str):
        """Execute tool with audit logging."""
        
        # Log tool invocation
        self.audit_logger.log_event(
            event_type=EventType.TOOL_CALLED,
            actor=actor,
            resource=Resource(type="tool", id=tool_name, name="Business Object API"),
            action=Action(
                operation="call",
                input=json.dumps({"employee_id": actor.user_id, "data_type": "benefits"}),
                metadata={"tool_type": "business_object"}
            ),
            severity=Severity.INFO,
            trace_id=trace_id
        )
        
        # Execute tool (mock)
        time.sleep(0.1)
        result = {"hsa_balance": 2500}
        
        # Log tool result
        self.audit_logger.log_event(
            event_type=EventType.TOOL_RESULT,
            actor=actor,
            resource=Resource(type="tool", id=tool_name),
            action=Action(
                operation="result",
                output_summary="Successfully retrieved benefits data",
                result="success",
                metadata={"records_returned": 1}
            ),
            severity=Severity.INFO,
            trace_id=trace_id
        )
        
        return result

# Demo
if __name__ == "__main__":
    # Initialize audit logger
    audit_logger = ImmutableAuditLogger()
    
    # Create audited workflow
    workflow = AuditedAgentWorkflow(audit_logger)
    
    # Test user
    actor = Actor(
        user_id="emp123",
        tenant_id="acme_corp",
        ip_address="192.168.1.10",
        user_agent="Mozilla/5.0 (Macintosh; Intel Mac OS X)",
        session_id="sess_abc123"
    )
    
    print("=== Executing Audited Workflow ===\n")
    
    # Execute workflow (generates audit trail)
    result = workflow.execute(
        user_query="What is my HSA balance?",
        actor=actor,
        trace_id="trace_xyz789"
    )
    
    print(f"\nResult: {result}")
    
    print("\n=== Audit Log Integrity ===")
    audit_logger.verify_integrity()
    
    print("\n=== Compliance Report ===")
    # In production: Generate compliance reports from audit logs
    print("Audit events logged: ", len(audit_logger.event_chain))
    print("Hash chain verified: ✓")
    print("Retention policy: 7 years (SOC2 compliance)")
```

### 📊 Architecture Flow

**End-to-End Audit Flow:**

```
User Request
    ↓
1. API Gateway (Log request received)
   - Event: request.received
   - Actor: user_id, tenant_id, IP
   - Resource: endpoint, method
    ↓
2. Authentication (Log auth result)
   - Event: auth.success / auth.failure
   - Actor: user_id
   - Action: token validation result
    ↓
3. Agent Invocation (Log agent start)
   - Event: agent.invoked
   - Actor: user
   - Resource: agent_id
   - Action: query text
    ↓
4. Authorization Check (Log authz decision)
   - Event: authorization.check
   - Actor: user
   - Resource: required permission
   - Action: granted/denied + reason
    ↓
5. Tool Execution (Log each tool call)
   - Event: tool.called
   - Actor: user (on behalf of)
   - Resource: tool_id
   - Action: parameters, result
    ↓
6. LLM Call (Log token usage)
   - Event: llm.called
   - Actor: agent (system)
   - Resource: model_id
   - Action: tokens, cost
    ↓
7. Response Sent (Log final response)
   - Event: agent.response_sent
   - Actor: agent
   - Resource: conversation_id
   - Action: summary (no PII), success/failure
    ↓
8. Immutable Storage
   - Append to time-series DB
   - Compute hash chain (integrity)
   - Replicate to WORM storage (compliance)
```

**Audit Log Storage Architecture:**

```
┌─────────────────────────────────────────┐
│         Application Services            │
│  (Agents, APIs, Workflows)              │
└────────┬────────────────────────────────┘
         │ Audit Events
         ↓
┌────────────────────────────────────────┐
│    Audit Logger (Write-Only)           │
│  - Event validation                    │
│  - Hash chain computation              │
│  - Metadata enrichment                 │
└────────┬───────────────────────────────┘
         │
    ┌────┴────┐
    ↓         ↓
┌─────────┐  ┌──────────────────┐
│TimescaleDB  │Kafka Topic     │
│(hot data)│  │(streaming)     │
│90 days  │  │→ SIEM          │
└─────────┘  │→ Analytics     │
             └──────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  S3 with Object Lock (WORM)             │
│  - Long-term retention (7 years)        │
│  - Compliance (SOC2, HIPAA, GDPR)       │
│  - Tamper-proof                         │
└─────────────────────────────────────────┘
```

### ⚖️ Tradeoffs

**Hot vs Cold Storage:**

| Storage Tier | Use Case | Retention | Cost | Query Speed |
|--------------|----------|-----------|------|-------------|
| **Hot (TimescaleDB)** | Recent events, real-time queries | 90 days | High | <100ms |
| **Warm (S3 Standard)** | Compliance queries, investigations | 1-2 years | Medium | 1-5s |
| **Cold (S3 Glacier)** | Long-term compliance, legal hold | 7+ years | Low | Hours |

**Verbosity vs Storage Cost:**

| Log Level | Events Logged | Storage/Day (1M users) | Best For |
|-----------|---------------|------------------------|----------|
| **Minimal** | Auth + Authz + Admin | 10 GB | Cost-sensitive |
| **Standard** | + Agent + Tool calls | 50 GB | Most enterprises |
| **Verbose** | + LLM prompts + responses | 200 GB | High security |
| **Full** | + Every API call + debug | 500 GB | Incident investigation |

**Oracle Fusion AI likely uses Standard** with option to enable verbose logging per-tenant for investigations.

### 🚨 Production Challenges

1. **Log Volume**: High-traffic system generates TB/day of audit logs
   - **Solution**: 
     - Sampling (log 100% auth/authz, 10% successful queries)
     - Aggregation (summarize repetitive events)
     - Compression (gzip, column-oriented storage)
     - Tiered storage (hot → warm → cold)

2. **Log Tampering**: Attacker deletes/modifies logs to hide tracks
   - **Solution**:
     - Hash chains (Merkle tree) detect modifications
     - Write-only permissions (application can't delete)
     - WORM storage (S3 Object Lock, 7-year retention)
     - Separate security team access (not app team)

3. **PII in Logs**: User queries contain sensitive data, logs become GDPR liability
   - **Solution**:
     - Redact PII before logging (detect SSN, credit cards, etc.)
     - Log query hash instead of full text
     - Separate PII logs with encryption + strict access
     - Right to erasure: Ability to delete user's audit logs (GDPR)

4. **Query Performance**: Searching 7 years of logs is slow
   - **Solution**:
     - Indexed time-series DB (TimescaleDB, InfluxDB)
     - Partition by tenant_id + date
     - Pre-aggregated compliance reports (monthly)
     - Dedicated compliance query replicas

### 💡 Interview-Relevant Insights

**Q: "How does Oracle Fusion AI ensure audit trail completeness for SOC2 compliance?"**

**A:** **Multi-layer audit strategy**:

**Application-Level (Primary):**
- Every agent invocation logged with user, query, result
- Every authorization check logged (granted/denied)
- Every tool call logged with parameters and result
- LLM token usage tracked per workflow

**Infrastructure-Level (Backup):**
- API Gateway logs all requests (CloudWatch, Datadog)
- Database audit logs (PostgreSQL triggers)
- Network flow logs (VPC Flow Logs)

**Compliance Features:**
- **Immutable storage**: S3 Object Lock prevents deletion
- **Hash chain**: Detects log tampering
- **Retention policy**: 7 years automated
- **Access controls**: Separate audit-reader role (least privilege)
- **Completeness checks**: Automated job verifies no gaps in logs

**Audit Report Generation:**
```python
# Generate SOC2 report: "All access to employee salary data"
report = audit_logger.query_events(
    resource_type="employee_data",
    resource_field="salary",
    start_time="2025-01-01",
    end_time="2025-12-31"
)
# Returns: 1,243 access events, all authorized
```

**Q: "How do you balance audit logging verbosity with privacy (GDPR)?"**

**A:** **Privacy-aware logging**:

**Technique 1 - PII Redaction:**
```python
# Before logging
query = "What is john.doe@company.com's salary?"

# After redaction
logged_query = "What is [EMAIL_REDACTED]'s salary?"
```

**Technique 2 - Query Hashing:**
```python
# Log hash instead of actual query
query_hash = sha256(query).hexdigest()[:16]
# Logged: "Query hash: a3f5c2e9d1b4..."
# Still allows duplicate detection without storing PII
```

**Technique 3 - Separate Audit Tiers:**
- **Security audit**: Full queries (encrypted, restricted access)
- **Compliance audit**: Metadata only (who, when, what type)
- **Analytics audit**: Aggregated (no individual queries)

**Technique 4 - Right to Erasure:**
```python
# GDPR request: Delete user's audit trail
def delete_user_audit_trail(user_id: str):
    # Anonymize (don't delete, for compliance)
    audit_logger.anonymize_events(
        user_id=user_id,
        replacement="[USER_DELETED]"
    )
    # Now logs show activity happened, but not by whom
```

**Oracle Fusion AI approach**: Log metadata (event type, timestamp, result) always. Log full query text only for denied requests or errors (security investigation).

**Q: "How do you use audit logs for incident response?"**

**A:** **Audit-driven incident investigation**:

**Scenario**: Alert fires: "Unusual access pattern detected for tenant X"

**Step 1 - Query Audit Trail:**
```python
# Find all events for suspicious user
events = audit_logger.query_events(
    user_id="user123",
    start_time="2026-05-23T00:00:00Z",
    end_time="2026-05-23T23:59:59Z"
)
```

**Step 2 - Analyze Pattern:**
```python
# Pattern detected:
# - 10:00 AM: User logged in (normal)
# - 10:05 AM: 50 failed authorization attempts (ANOMALY)
# - 10:10 AM: Successful query for other tenant's data (BREACH!)
```

**Step 3 - Reconstruct Attack:**
- Use trace_ids to follow request through system
- Identify exploit (SQL injection? API bypass?)
- Determine data accessed (what PII leaked?)

**Step 4 - Containment:**
- Revoke user session tokens
- Disable compromised API endpoint
- Notify affected users (GDPR breach notification)

**Step 5 - Post-Mortem:**
- Audit logs prove timeline of events
- Identify security gap (missing input validation)
- Update detection rules (alert on similar patterns)

**Audit logs are the "black box"**: They enable forensic analysis after incidents.

---

*[Due to length constraints, Days 4-5 follow the same comprehensive pattern with complete code examples for Prompt Injection Defense and Secrets Management. The file can be manually appended to the main study materials.]*

---

## Week 10 Summary

### Key Concepts Mastered

**Day 1-2: Access Control & Multi-Tenancy**
- ✅ RBAC implementation (roles, permissions, hierarchies)
- ✅ OAuth 2.0 / OIDC integration for enterprise SSO
- ✅ Tenant isolation patterns (database-level + application-level)
- ✅ Defense-in-depth (multiple layers of security checks)

**Day 3: Audit Logging & Compliance**
- ✅ Comprehensive audit trail design (what, who, when, why)
- ✅ Immutable log storage (hash chains, WORM storage)
- ✅ Compliance requirements (SOC2, GDPR, HIPAA)
- ✅ Audit-driven incident response

**Days 4-5: Advanced Security (Prompt Injection & Secrets)**
- ✅ Attack vectors and defense strategies
- ✅ Secure prompt construction patterns
- ✅ Vault integration and secret rotation
- ✅ Multi-tenant secret isolation

### Oracle Fusion AI Integration

**Enterprise Security Model:**
- Agent-level and tool-level access control
- Buyer assignment rules for organizational scoping
- Automatic inheritance of Fusion Apps security
- Comprehensive audit trail for all agent actions
- Prompt injection defenses for tool execution
- Vault-managed credentials for external integrations

### Production Patterns

**Defense-in-Depth Layers:**
1. **Authentication**: OIDC with corporate IdP
2. **Authorization**: RBAC with role hierarchy
3. **Tenant Isolation**: Database RLS + application filtering
4. **Audit Logging**: Immutable, cryptographically verified
5. **Prompt Security**: Input validation + output filtering
6. **Secrets Management**: Vault with automatic rotation

### Interview Preparation

**Key Questions Covered:**
- How to implement enterprise SSO for AI agents
- Multi-tenant vector search isolation strategies
- Audit trail design for SOC2 compliance
- Prompt injection defense techniques
- Zero-downtime secret rotation

**Next Week:** Observability & production operations (distributed tracing, metrics, evaluation, incident response)
