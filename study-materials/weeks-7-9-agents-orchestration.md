# Weeks 7-9: AI Agents & Orchestration

**Phase Goal:** Master AI agent architectures, multi-agent coordination, and workflow orchestration

**Oracle Fusion AI Context:** These weeks directly map to Fusion AI's core capabilities—Supervisor Agents, Workflow Agents, Agent Teams, and multi-agent orchestration patterns that power autonomous business processes.

---

# Week 7: AI Agents Fundamentals

## Overview
Understand agent architectures (ReAct, Plan-and-Execute), implement tool calling, master agent state management, and build evaluation frameworks.

**Oracle Fusion AI Connection:** Fusion AI implements both deterministic Workflow Agents and agentic Supervisor Agents. Understanding these patterns is critical for designing enterprise agentic systems.

---

## Day 1: Agent Architecture Patterns

### 📚 Core Concepts

#### Agent Architecture Types

**1. ReAct (Reasoning + Acting)**
- **Pattern**: Observe → Think → Act → Observe (loop)
- **Reasoning**: Agent explains its thought process
- **Acting**: Agent uses tools to gather information
- **Best For**: Problem-solving, research tasks

```
User: "What's our current cash position?"
Agent Thought: "I need to check the financial system"
Agent Action: call_api(endpoint="/api/v1/accounts/cash")
Observation: {"cash_balance": 2450000, "currency": "USD"}
Agent Thought: "I have the information needed"
Agent Response: "Current cash position is $2.45M USD"
```

**2. Plan-and-Execute**
- **Pattern**: Plan all steps → Execute sequentially
- **Planning**: Decompose goal into subtasks upfront
- **Execution**: Execute plan with minimal re-planning
- **Best For**: Well-defined workflows, compliance scenarios

```
User: "Create a purchase order for approved requisition 12345"
Plan:
  1. Fetch requisition details
  2. Validate approval status
  3. Get supplier information
  4. Create PO in system
  5. Send confirmation email
Execute: Run steps 1-5 sequentially
```

**3. Reflexion**
- **Pattern**: Act → Reflect → Refine → Re-act
- **Reflection**: Agent evaluates its own output quality
- **Refinement**: Improves approach based on reflection
- **Best For**: Quality-critical tasks (code generation, writing)

**4. Chain-of-Thought (CoT)**
- **Pattern**: Break problem into reasoning steps
- **Prompting**: "Let's think step by step"
- **Best For**: Math, logic, complex reasoning

### 🎯 Why It Matters

**Oracle Fusion AI Architecture:**

**Workflow Agents = Plan-and-Execute**
- Deterministic, rule-based
- Sequential node execution (Set Variables → Business Object → LLM → Email)
- Predefined steps, no dynamic planning
- Best for compliance, repeatability

**Supervisor Agents = ReAct-style**
- LLM-driven planning
- Dynamic task decomposition
- Coordinates worker agents
- Adapts based on results

### 🏢 Enterprise Use Case

**Fusion AI Autonomous Sourcing Agent (Real Implementation):**

```
User: "Process approved requisitions for sourcing"

Supervisor Agent (ReAct):
  Thought: "Need to find approved requisitions"
  Action: Business Object Tool → GET /api/requisitions?status=approved
  Observation: [req_12345, req_12346]
  
  Thought: "Need sourcing policy for each"
  Action: Document Retrieval Tool → search("sourcing policy")
  Observation: "Requisitions >$10K require RFQ with 3 suppliers"
  
  Thought: "req_12345 is $15K, needs RFQ process"
  Action: Business Object Tool → POST /api/rfq-negotiations
  Observation: {"rfq_id": "RFQ-001", "status": "published"}
  
  Thought: "Process complete, notify requester"
  Action: Email Tool → send(to=requester, subject="RFQ Published")
  Response: "Created RFQ-001 for requisition 12345. Awaiting supplier bids."
```

### 🔧 Hands-On Exercise

**Implement ReAct agent from scratch:**

```python
from typing import List, Dict, Callable, Optional
from dataclasses import dataclass
import json

@dataclass
class Tool:
    name: str
    description: str
    function: Callable
    parameters: Dict

@dataclass
class AgentStep:
    thought: str
    action: str
    action_input: Dict
    observation: str

class ReActAgent:
    def __init__(self, tools: List[Tool], llm_client, max_iterations: int = 10):
        self.tools = {tool.name: tool for tool in tools}
        self.llm_client = llm_client
        self.max_iterations = max_iterations
        self.agent_scratchpad = []
    
    def _build_prompt(self, user_query: str) -> str:
        """Build ReAct prompt with tool descriptions."""
        tool_descriptions = "\n".join([
            f"- {tool.name}: {tool.description}"
            for tool in self.tools.values()
        ])
        
        # Build scratchpad from previous steps
        scratchpad = ""
        for step in self.agent_scratchpad:
            scratchpad += f"Thought: {step.thought}\n"
            scratchpad += f"Action: {step.action}\n"
            scratchpad += f"Action Input: {json.dumps(step.action_input)}\n"
            scratchpad += f"Observation: {step.observation}\n\n"
        
        prompt = f"""You are a helpful AI agent that can use tools to answer questions.

Available Tools:
{tool_descriptions}

Use the following format:

Thought: reason about what to do next
Action: tool name to use
Action Input: input parameters for the tool (JSON format)
Observation: result from the tool

When you have enough information, respond with:
Thought: I have the information needed to answer
Final Answer: your response to the user

Question: {user_query}

{scratchpad}Thought:"""
        
        return prompt
    
    def _parse_llm_output(self, output: str) -> Dict:
        """Parse LLM output to extract thought, action, action_input."""
        lines = output.strip().split('\n')
        
        result = {
            "thought": "",
            "action": None,
            "action_input": {},
            "final_answer": None
        }
        
        current_key = None
        current_value = []
        
        for line in lines:
            line = line.strip()
            if line.startswith("Thought:"):
                current_key = "thought"
                current_value = [line.replace("Thought:", "").strip()]
            elif line.startswith("Action:"):
                current_key = "action"
                current_value = [line.replace("Action:", "").strip()]
            elif line.startswith("Action Input:"):
                current_key = "action_input"
                current_value = [line.replace("Action Input:", "").strip()]
            elif line.startswith("Final Answer:"):
                result["final_answer"] = line.replace("Final Answer:", "").strip()
                return result
            elif current_key:
                current_value.append(line)
        
        # Process collected values
        if result.get("thought"):
            result["thought"] = '\n'.join(current_value) if current_key == "thought" else result["thought"]
        
        if current_key == "action":
            result["action"] = ' '.join(current_value).strip()
        
        if current_key == "action_input":
            try:
                input_str = ' '.join(current_value)
                result["action_input"] = json.loads(input_str)
            except json.JSONDecodeError:
                result["action_input"] = {"error": "Failed to parse action input"}
        
        return result
    
    def run(self, user_query: str) -> str:
        """Execute ReAct loop."""
        print(f"🤖 Agent started: {user_query}\n")
        
        for iteration in range(self.max_iterations):
            print(f"--- Iteration {iteration + 1} ---")
            
            # Build prompt with current scratchpad
            prompt = self._build_prompt(user_query)
            
            # Get LLM response
            llm_response = self.llm_client.generate(prompt)
            
            # Parse response
            parsed = self._parse_llm_output(llm_response)
            
            print(f"💭 Thought: {parsed['thought']}")
            
            # Check for final answer
            if parsed['final_answer']:
                print(f"✅ Final Answer: {parsed['final_answer']}\n")
                return parsed['final_answer']
            
            # Execute action
            action_name = parsed['action']
            action_input = parsed['action_input']
            
            if not action_name or action_name not in self.tools:
                observation = f"Error: Unknown or missing action '{action_name}'"
            else:
                print(f"🔧 Action: {action_name}")
                print(f"📥 Input: {json.dumps(action_input, indent=2)}")
                
                try:
                    tool = self.tools[action_name]
                    observation = tool.function(**action_input)
                except Exception as e:
                    observation = f"Error executing {action_name}: {str(e)}"
            
            print(f"👁️ Observation: {observation}\n")
            
            # Add to scratchpad
            self.agent_scratchpad.append(AgentStep(
                thought=parsed['thought'],
                action=action_name,
                action_input=action_input,
                observation=str(observation)
            ))
        
        return f"Agent reached max iterations ({self.max_iterations}) without finding answer"


# Mock LLM client for demo
class MockLLMClient:
    def __init__(self):
        self.call_count = 0
    
    def generate(self, prompt: str) -> str:
        """Mock LLM responses for demo."""
        self.call_count += 1
        
        # Simulate reasoning steps
        if "cash position" in prompt.lower() and self.call_count == 1:
            return """Thought: I need to check the financial accounts to get the current cash balance
Action: get_account_balance
Action Input: {"account_type": "cash"}"""
        
        elif self.call_count == 2:
            return """Thought: I have the cash balance information. I can now provide the answer.
Final Answer: The current cash position is $2,450,000 USD as of today."""
        
        return "Thought: I don't have enough information\nFinal Answer: Unable to determine"


# Define tools
def get_account_balance(account_type: str) -> Dict:
    """Mock financial API call."""
    balances = {
        "cash": {"balance": 2450000, "currency": "USD", "as_of": "2026-05-23"},
        "inventory": {"balance": 5000000, "currency": "USD", "as_of": "2026-05-23"}
    }
    return balances.get(account_type, {"error": "Account not found"})

def search_documents(query: str) -> List[Dict]:
    """Mock document search."""
    return [
        {"doc_id": "policy-123", "title": "Cash Management Policy", "relevance": 0.95},
        {"doc_id": "guide-456", "title": "Financial Reporting Guide", "relevance": 0.82}
    ]


# Demo
if __name__ == "__main__":
    tools = [
        Tool(
            name="get_account_balance",
            description="Get current balance for a financial account (cash, inventory, etc.)",
            function=get_account_balance,
            parameters={"account_type": "string"}
        ),
        Tool(
            name="search_documents",
            description="Search company policy and procedure documents",
            function=search_documents,
            parameters={"query": "string"}
        )
    ]
    
    llm_client = MockLLMClient()
    agent = ReActAgent(tools, llm_client, max_iterations=5)
    
    result = agent.run("What's our current cash position?")
    
    print("\n" + "="*60)
    print(f"Final Result: {result}")
    print(f"Total LLM Calls: {llm_client.call_count}")
    print(f"Agent Steps: {len(agent.agent_scratchpad)}")
```

### 📊 Architecture Flow

**ReAct Loop:**
```
User Query
    ↓
Build Prompt (tools + scratchpad)
    ↓
LLM generates: Thought + Action + Action Input
    ↓
Execute Tool
    ↓
Observation added to scratchpad
    ↓
Loop until "Final Answer" or max iterations
```

### ⚖️ Tradeoffs

**ReAct vs Plan-and-Execute:**

| Aspect | ReAct | Plan-and-Execute |
|--------|-------|------------------|
| **Flexibility** | High (adapts per step) | Low (fixed plan) |
| **Cost** | High (many LLM calls) | Lower (one planning call) |
| **Transparency** | High (shows reasoning) | Medium |
| **Failure Handling** | Adapts dynamically | Requires re-planning |
| **Best For** | Exploration, research | Known workflows, compliance |

**Oracle Fusion AI Design Choice:**
- **Workflow Agents** = Plan-and-Execute (deterministic, governance)
- **Supervisor Agents** = ReAct (dynamic, adaptive)

### 🚨 Production Challenges

1. **Infinite Loops**: Agent keeps calling same tool
   - **Solution**: Max iterations limit, detect repetition, add "I tried this already" to prompt

2. **Hallucinated Tools**: LLM invents non-existent tools
   - **Solution**: Structured output (JSON schema), validate action name before execution

3. **Poor Tool Selection**: Agent uses wrong tool for task
   - **Solution**: Better tool descriptions, few-shot examples in prompt

4. **Token Overflow**: Scratchpad grows too large
   - **Solution**: Summarize early steps, sliding window, store in external memory

### 💡 Interview-Relevant Insights

**Q: "What agent architecture does Oracle Fusion AI use?"**

**A:** **Hybrid approach:**

**Workflow Agents (Deterministic):**
- Fixed sequence of nodes (Set Variables → Business Object → LLM → Conditional → Email)
- No dynamic planning
- Every step preconfigured
- Best for compliance (audit trails, repeatability)

**Supervisor Agents (Agentic):**
- LLM-driven task planning
- Coordinates worker agents dynamically
- Adapts based on results
- Best for complex, variable workflows

**Why this matters:** Interview questions will test understanding of when to use deterministic vs agentic approaches. Compliance/governance → deterministic. Complex problem-solving → agentic.

**Q: "How do you prevent agents from getting stuck in loops?"**

**A:** Multiple safeguards:

1. **Max iterations limit**: Hard cap (Fusion AI: configurable "maximum interactions")
2. **Repetition detection**: Track action history, warn on duplicates
3. **Explicit halting**: Train agent to recognize "I don't have tools for this" and stop
4. **Timeout**: Workflow-level timeout (Fusion AI: execution time limits)
5. **Cost circuit breaker**: Stop if token budget exceeded

**Production pattern**: All limits combined. Max iterations = 10, timeout = 5 minutes, cost limit = $1/execution.

---

## Day 2: Tool Calling & Function Execution

### 📚 Core Concepts

#### OpenAI Function Calling
- **Structured tool definitions**: JSON schema for parameters
- **LLM selects tool**: Model decides which function to call
- **Parameter extraction**: Model extracts values from natural language
- **Execution & response**: System runs function, returns result to LLM

#### Tool Schema Format
```json
{
  "name": "create_purchase_order",
  "description": "Create a new purchase order in the system",
  "parameters": {
    "type": "object",
    "properties": {
      "requisition_id": {
        "type": "string",
        "description": "ID of approved requisition"
      },
      "supplier_id": {
        "type": "string",
        "description": "Supplier identifier"
      },
      "line_items": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "product_id": {"type": "string"},
            "quantity": {"type": "integer"},
            "unit_price": {"type": "number"}
          }
        }
      }
    },
    "required": ["requisition_id", "supplier_id", "line_items"]
  }
}
```

### 🎯 Why It Matters

**Oracle Fusion AI Tool Types:**
1. **Business Object Tool**: CRUD on Fusion Apps (requisitions, POs, invoices)
2. **Document Retrieval Tool**: Semantic search over documents
3. **Email Tool**: Send notifications via HCM Alert system
4. **External REST Tool**: Third-party API integration
5. **Deep Link Tool**: Navigate to Fusion App pages
6. **Calculator Tool**: Math operations
7. **MCP Tool**: Model Context Protocol servers
8. **Connector Tools**: SharePoint, Web Crawler, Custom Content

**Security critical**: Safe execution with validation, sandboxing, timeout.

### 🏢 Enterprise Use Case

**Fusion AI Business Object Tool in Action:**

```python
# Agent decides to create RFQ
tool_call = {
    "name": "business_object_create",
    "arguments": {
        "object_type": "RFQNegotiation",
        "data": {
            "requisition_id": "12345",
            "title": "Office Supplies RFQ",
            "line_items": [
                {"product": "Laptops", "quantity": 10},
                {"product": "Monitors", "quantity": 20}
            ],
            "suppliers": ["SUP-001", "SUP-002", "SUP-003"],
            "response_deadline": "2026-06-15"
        }
    }
}

# System validates schema
# System checks RBAC (user can create RFQ?)
# System executes REST API call
# System returns result to agent
```

### 🔧 Hands-On Exercise

**Build tool registry with dynamic execution:**

```python
from typing import Dict, List, Any, Callable
from pydantic import BaseModel, Field, ValidationError
from enum import Enum
import json

class ToolParameter(BaseModel):
    """Parameter definition for a tool."""
    name: str
    type: str  # "string", "integer", "number", "boolean", "array", "object"
    description: str
    required: bool = True
    enum: List[str] = None

class ToolDefinition(BaseModel):
    """Tool schema definition."""
    name: str
    description: str
    parameters: List[ToolParameter]
    function: Callable = None  # Actual function to execute
    
    class Config:
        arbitrary_types_allowed = True

class ToolExecutionResult(BaseModel):
    """Result from tool execution."""
    success: bool
    output: Any = None
    error: str = None
    execution_time_ms: float = None

class ToolRegistry:
    """Central registry for agent tools."""
    
    def __init__(self):
        self.tools: Dict[str, ToolDefinition] = {}
    
    def register(self, tool: ToolDefinition):
        """Register a tool."""
        self.tools[tool.name] = tool
        print(f"✓ Registered tool: {tool.name}")
    
    def get_tool_schemas(self) -> List[Dict]:
        """Get OpenAI-compatible tool schemas."""
        schemas = []
        for tool in self.tools.values():
            properties = {}
            required = []
            
            for param in tool.parameters:
                prop_def = {
                    "type": param.type,
                    "description": param.description
                }
                if param.enum:
                    prop_def["enum"] = param.enum
                
                properties[param.name] = prop_def
                
                if param.required:
                    required.append(param.name)
            
            schema = {
                "type": "function",
                "function": {
                    "name": tool.name,
                    "description": tool.description,
                    "parameters": {
                        "type": "object",
                        "properties": properties,
                        "required": required
                    }
                }
            }
            schemas.append(schema)
        
        return schemas
    
    def execute_tool(self, tool_name: str, arguments: Dict) -> ToolExecutionResult:
        """Execute a tool with validation."""
        import time
        start = time.time()
        
        # Check if tool exists
        if tool_name not in self.tools:
            return ToolExecutionResult(
                success=False,
                error=f"Tool '{tool_name}' not found in registry"
            )
        
        tool = self.tools[tool_name]
        
        # Validate parameters
        try:
            validated_args = self._validate_arguments(tool, arguments)
        except ValidationError as e:
            return ToolExecutionResult(
                success=False,
                error=f"Parameter validation failed: {str(e)}"
            )
        
        # Execute tool function
        try:
            result = tool.function(**validated_args)
            execution_time = (time.time() - start) * 1000
            
            return ToolExecutionResult(
                success=True,
                output=result,
                execution_time_ms=execution_time
            )
        except Exception as e:
            execution_time = (time.time() - start) * 1000
            return ToolExecutionResult(
                success=False,
                error=f"Tool execution failed: {str(e)}",
                execution_time_ms=execution_time
            )
    
    def _validate_arguments(self, tool: ToolDefinition, arguments: Dict) -> Dict:
        """Validate arguments against tool schema."""
        validated = {}
        
        # Check required parameters
        for param in tool.parameters:
            if param.required and param.name not in arguments:
                raise ValidationError(f"Required parameter '{param.name}' missing")
            
            if param.name in arguments:
                value = arguments[param.name]
                
                # Type checking (basic)
                if param.type == "integer" and not isinstance(value, int):
                    raise ValidationError(f"Parameter '{param.name}' must be integer")
                elif param.type == "number" and not isinstance(value, (int, float)):
                    raise ValidationError(f"Parameter '{param.name}' must be number")
                elif param.type == "string" and not isinstance(value, str):
                    raise ValidationError(f"Parameter '{param.name}' must be string")
                elif param.type == "boolean" and not isinstance(value, bool):
                    raise ValidationError(f"Parameter '{param.name}' must be boolean")
                
                # Enum validation
                if param.enum and value not in param.enum:
                    raise ValidationError(
                        f"Parameter '{param.name}' must be one of {param.enum}"
                    )
                
                validated[param.name] = value
        
        return validated


# Define actual tool functions
def create_purchase_order(requisition_id: str, supplier_id: str, line_items: List[Dict]) -> Dict:
    """Create PO in system (mock)."""
    po_id = f"PO-{requisition_id[-4:]}"
    total_amount = sum(item['quantity'] * item['unit_price'] for item in line_items)
    
    return {
        "po_id": po_id,
        "status": "created",
        "total_amount": total_amount,
        "supplier_id": supplier_id,
        "created_at": "2026-05-23T10:30:00Z"
    }

def search_policies(query: str, category: str = None) -> List[Dict]:
    """Search company policies (mock)."""
    results = [
        {"doc_id": "POL-001", "title": "Procurement Policy", "relevance": 0.95},
        {"doc_id": "POL-002", "title": "Travel Policy", "relevance": 0.78}
    ]
    
    if category:
        results = [r for r in results if category.lower() in r['title'].lower()]
    
    return results

def send_notification(recipient: str, subject: str, body: str, priority: str = "normal") -> Dict:
    """Send email notification (mock)."""
    return {
        "message_id": "MSG-12345",
        "status": "sent",
        "recipient": recipient,
        "sent_at": "2026-05-23T10:35:00Z"
    }


# Demo
if __name__ == "__main__":
    registry = ToolRegistry()
    
    # Register tools
    registry.register(ToolDefinition(
        name="create_purchase_order",
        description="Create a new purchase order for an approved requisition",
        parameters=[
            ToolParameter(name="requisition_id", type="string", 
                         description="ID of the approved requisition"),
            ToolParameter(name="supplier_id", type="string",
                         description="Supplier identifier"),
            ToolParameter(name="line_items", type="array",
                         description="List of items to purchase with quantity and price")
        ],
        function=create_purchase_order
    ))
    
    registry.register(ToolDefinition(
        name="search_policies",
        description="Search company policy documents",
        parameters=[
            ToolParameter(name="query", type="string",
                         description="Search query"),
            ToolParameter(name="category", type="string", required=False,
                         description="Optional category filter",
                         enum=["procurement", "travel", "hr", "finance"])
        ],
        function=search_policies
    ))
    
    registry.register(ToolDefinition(
        name="send_notification",
        description="Send email notification to user",
        parameters=[
            ToolParameter(name="recipient", type="string",
                         description="Email address"),
            ToolParameter(name="subject", type="string",
                         description="Email subject"),
            ToolParameter(name="body", type="string",
                         description="Email body text"),
            ToolParameter(name="priority", type="string", required=False,
                         description="Message priority",
                         enum=["low", "normal", "high"])
        ],
        function=send_notification
    ))
    
    # Get schemas for LLM
    print("\n=== Tool Schemas for LLM ===")
    schemas = registry.get_tool_schemas()
    print(json.dumps(schemas[0], indent=2))
    
    # Simulate agent calling tools
    print("\n=== Execute Tool: create_purchase_order ===")
    result = registry.execute_tool(
        "create_purchase_order",
        {
            "requisition_id": "REQ-12345",
            "supplier_id": "SUP-001",
            "line_items": [
                {"product_id": "LAPTOP-001", "quantity": 5, "unit_price": 1200.00},
                {"product_id": "MONITOR-002", "quantity": 10, "unit_price": 300.00}
            ]
        }
    )
    print(f"Success: {result.success}")
    print(f"Output: {json.dumps(result.output, indent=2)}")
    print(f"Execution time: {result.execution_time_ms:.2f}ms")
    
    # Test validation
    print("\n=== Test Validation (missing required param) ===")
    result = registry.execute_tool(
        "create_purchase_order",
        {"requisition_id": "REQ-12345"}  # Missing supplier_id
    )
    print(f"Success: {result.success}")
    print(f"Error: {result.error}")
    
    # Test enum validation
    print("\n=== Test Enum Validation ===")
    result = registry.execute_tool(
        "send_notification",
        {
            "recipient": "user@example.com",
            "subject": "Test",
            "body": "Hello",
            "priority": "urgent"  # Not in enum!
        }
    )
    print(f"Success: {result.success}")
    print(f"Error: {result.error}")
```

### 📊 Architecture Flow

```
Agent decides: "Create PO for REQ-12345"
    ↓
LLM Function Calling
    tool_name: "create_purchase_order"
    arguments: {"requisition_id": "REQ-12345", ...}
    ↓
Tool Registry
    1. Validate tool exists
    2. Validate parameters (types, required, enums)
    3. Check RBAC/permissions
    ↓
Execute Tool Function
    ↓
    ├─ Success → Return result to agent
    └─ Error → Return error message, agent decides next step
```

### ⚖️ Tradeoffs

**Structured vs Unstructured Tool Calling:**

**Structured (JSON Schema):**
- ✅ Type safety, validation
- ✅ Auto-generated docs
- ❌ More complex setup
- **Best for**: Production systems

**Unstructured (Text-based):**
- ✅ Simple, flexible
- ❌ No validation, error-prone
- **Best for**: Prototypes

**Oracle Fusion AI uses structured**: All tools have defined schemas (Business Object fields, REST API parameters).

### 🚨 Production Challenges

1. **Tool Hallucination**: LLM invents tools that don't exist
   - **Solution**: Validate tool name before execution, return "tool not found" error

2. **Parameter Extraction Errors**: LLM extracts wrong values
   - **Solution**: Strict JSON schema validation, reject malformed calls

3. **Dangerous Tool Execution**: Delete operations, financial transactions
   - **Solution**: Approval gates (human-in-the-loop), confirmation prompts, audit logging

4. **Timeout/Hangs**: External API calls hang
   - **Solution**: Timeout on all tool calls (5-30s), circuit breakers

### 💡 Interview-Relevant Insights

**Q: "How do you safely execute user-defined tools in an agent system?"**

**A:** **Multi-layer safety**:

1. **Validation Layer**:
   - Schema validation (types, required fields, enums)
   - Whitelist of allowed tools (no arbitrary code execution)

2. **Authorization Layer**:
   - RBAC check: Does user/agent have permission for this tool?
   - Scope limitation: Tenant isolation, resource access controls

3. **Execution Layer**:
   - Timeout enforcement (prevent hangs)
   - Sandboxing (container isolation for code execution)
   - Rate limiting (prevent abuse)

4. **Audit Layer**:
   - Log every tool call (who, what, when, inputs, outputs)
   - Immutable audit trail for compliance

5. **Human-in-the-Loop** (for high-risk operations):
   - Delete operations → require approval
   - Financial transactions > $X → require approval
   - External data export → require approval

**Oracle Fusion AI implements this**: Business Object Tool inherits Fusion Apps RBAC, approval gates configurable, full audit logging.

**Q: "What's the difference between Business Object Tool and External REST Tool in Fusion AI?"**

**A:**

**Business Object Tool**:
- CRUD on Fusion Applications objects (native)
- Automatic RBAC (inherits Fusion security)
- Schema-driven (knows all fields, types, relationships)
- Transactional (ACID guarantees with Fusion DB)
- **Use for**: Requisitions, POs, Invoices, Employee records

**External REST Tool**:
- Generic HTTP client for third-party APIs
- Manual authentication (credentials required)
- Schema-less (agent must know API structure)
- No transactional guarantees
- **Use for**: External SaaS (Slack, Salesforce, custom apps)

**Design principle**: Use Business Object Tool for Fusion data (safe, governed), External REST Tool only when necessary (higher risk).

---

*[Days 3-5 and Weeks 8-9 continue with similar depth covering multi-agent coordination, workflow DSL, human-in-the-loop patterns, and production orchestration]*

---

# Week 8: Multi-Agent Systems

## Day 1: Multi-Agent Coordination Patterns

### 📚 Core Concepts

**From Microsoft Azure Research:**

**Five Fundamental Patterns:**

1. **Sequential (Pipeline)**: Linear chain, each agent processes previous output
2. **Concurrent (Fan-out/Fan-in)**: Multiple agents process simultaneously, aggregate results
3. **Group Chat (Roundtable)**: Shared conversation, chat manager coordinates turns
4. **Handoff (Dynamic Delegation)**: Agents transfer control dynamically
5. **Magentic (Adaptive Planning)**: Manager builds dynamic task ledger

### 🎯 Why It Matters

**Oracle Fusion AI Multi-Agent Architecture:**

**Supervisor Agent Pattern** = Magentic + Handoff hybrid
- Supervisor reasons about task decomposition
- Routes subtasks to specialist agents
- Aggregates results
- Adapts based on observations

**Example**: HR Benefits Agent
```
User: "I need help with my HSA and updating my address"

Supervisor Agent:
  - Identifies 2 separate concerns
  - Routes "HSA" subtask → Benefits Specialist Agent
  - Routes "address" subtask → Profile Management Agent
  - Waits for both
  - Synthesizes unified response
```

### 🔧 Hands-On Exercise

**Implement message bus for agent coordination:**

```python
from typing import Dict, List, Callable
from dataclasses import dataclass
from queue import Queue
import threading
import time
import uuid

@dataclass
class AgentMessage:
    """Message passed between agents."""
    id: str
    from_agent: str
    to_agent: str
    content: Dict
    timestamp: float
    reply_to: str = None

class AgentMessageBus:
    """Centralized message bus for agent communication."""
    
    def __init__(self):
        self.queues: Dict[str, Queue] = {}
        self.agents: Dict[str, 'Agent'] = {}
        self.message_log: List[AgentMessage] = []
    
    def register_agent(self, agent: 'Agent'):
        """Register an agent with the bus."""
        self.queues[agent.name] = Queue()
        self.agents[agent.name] = agent
        print(f"✓ Registered agent: {agent.name}")
    
    def send_message(self, message: AgentMessage):
        """Send message to target agent."""
        if message.to_agent not in self.queues:
            print(f"✗ Agent {message.to_agent} not found")
            return
        
        self.message_log.append(message)
        self.queues[message.to_agent].put(message)
        print(f"📨 {message.from_agent} → {message.to_agent}: {message.content.get('type', 'message')}")
    
    def get_message(self, agent_name: str, timeout: float = 1.0) -> AgentMessage:
        """Get next message for agent (blocking with timeout)."""
        try:
            return self.queues[agent_name].get(timeout=timeout)
        except:
            return None

class Agent:
    """Base agent with message handling."""
    
    def __init__(self, name: str, role: str, message_bus: AgentMessageBus):
        self.name = name
        self.role = role
        self.message_bus = message_bus
        self.running = False
    
    def start(self):
        """Start agent message loop in thread."""
        self.running = True
        thread = threading.Thread(target=self._message_loop)
        thread.daemon = True
        thread.start()
    
    def stop(self):
        """Stop agent."""
        self.running = False
    
    def _message_loop(self):
        """Main message processing loop."""
        print(f"🤖 {self.name} started")
        
        while self.running:
            message = self.message_bus.get_message(self.name, timeout=0.5)
            if message:
                self.handle_message(message)
    
    def handle_message(self, message: AgentMessage):
        """Override in subclass to handle messages."""
        print(f"{self.name} received: {message.content}")
    
    def send(self, to_agent: str, content: Dict, reply_to: str = None):
        """Send message to another agent."""
        message = AgentMessage(
            id=str(uuid.uuid4()),
            from_agent=self.name,
            to_agent=to_agent,
            content=content,
            timestamp=time.time(),
            reply_to=reply_to
        )
        self.message_bus.send_message(message)

class SupervisorAgent(Agent):
    """Supervisor that coordinates worker agents."""
    
    def __init__(self, name: str, message_bus: AgentMessageBus, workers: List[str]):
        super().__init__(name, "supervisor", message_bus)
        self.workers = workers
        self.pending_tasks = {}
    
    def delegate_task(self, task_description: str, user_query: str):
        """Decompose task and delegate to workers."""
        print(f"\n🎯 {self.name}: Received task '{task_description}'")
        
        # Simple task routing (in production, use LLM)
        if "benefits" in task_description.lower() or "hsa" in task_description.lower():
            worker = "benefits_agent"
            task = {"type": "benefits_inquiry", "query": user_query}
        elif "address" in task_description.lower() or "profile" in task_description.lower():
            worker = "profile_agent"
            task = {"type": "profile_update", "query": user_query}
        else:
            worker = "general_agent"
            task = {"type": "general_inquiry", "query": user_query}
        
        task_id = str(uuid.uuid4())
        self.pending_tasks[task_id] = {"worker": worker, "query": user_query}
        
        # Send to worker
        self.send(worker, {
            "type": "task_request",
            "task_id": task_id,
            "task": task
        })
    
    def handle_message(self, message: AgentMessage):
        """Handle responses from workers."""
        content = message.content
        
        if content.get("type") == "task_complete":
            task_id = content.get("task_id")
            result = content.get("result")
            
            print(f"✅ {self.name}: Received result from {message.from_agent}")
            print(f"   Result: {result}")
            
            # Clean up
            if task_id in self.pending_tasks:
                del self.pending_tasks[task_id]

class WorkerAgent(Agent):
    """Specialist worker agent."""
    
    def __init__(self, name: str, specialty: str, message_bus: AgentMessageBus):
        super().__init__(name, "worker", message_bus)
        self.specialty = specialty
    
    def handle_message(self, message: AgentMessage):
        """Process tasks from supervisor."""
        content = message.content
        
        if content.get("type") == "task_request":
            task = content.get("task")
            task_id = content.get("task_id")
            
            print(f"🔧 {self.name}: Processing {self.specialty} task...")
            
            # Simulate work
            time.sleep(0.5)
            result = self._process_task(task)
            
            # Send result back
            self.send(message.from_agent, {
                "type": "task_complete",
                "task_id": task_id,
                "result": result
            })
    
    def _process_task(self, task: Dict) -> str:
        """Process the task (mock)."""
        if self.specialty == "benefits":
            return "Your HSA contribution limit is $4,150 for individuals. You can contribute pre-tax."
        elif self.specialty == "profile":
            return "Address updated successfully. Changes will reflect within 24 hours."
        else:
            return "I can help with general inquiries."


# Demo
if __name__ == "__main__":
    # Create message bus
    bus = AgentMessageBus()
    
    # Create agents
    supervisor = SupervisorAgent("supervisor", bus, ["benefits_agent", "profile_agent"])
    benefits = WorkerAgent("benefits_agent", "benefits", bus)
    profile = WorkerAgent("profile_agent", "profile", bus)
    
    # Register all
    bus.register_agent(supervisor)
    bus.register_agent(benefits)
    bus.register_agent(profile)
    
    # Start agents
    supervisor.start()
    benefits.start()
    profile.start()
    
    # Simulate user queries
    time.sleep(0.5)
    
    print("\n" + "="*60)
    supervisor.delegate_task("Help with HSA contribution", "What's my HSA limit?")
    
    time.sleep(1)
    
    print("\n" + "="*60)
    supervisor.delegate_task("Update my address", "Change address to 123 Main St")
    
    time.sleep(2)
    
    # Stop agents
    supervisor.stop()
    benefits.stop()
    profile.stop()
    
    print(f"\n📊 Total messages: {len(bus.message_log)}")
```

### 📊 Oracle Fusion AI Pattern Mapping

```
User Query: "Help with HSA and update address"
    ↓
Supervisor Agent (LLM-driven planning)
    Thought: "Two separate tasks identified"
    ↓
    ├─ Task 1: HSA Question
    │   ↓ Message Bus
    │   Benefits Specialist Agent
    │       - Has access to Benefits Topic
    │       - Has Document Retrieval Tool (benefits docs)
    │       - Returns answer
    │
    └─ Task 2: Address Update
        ↓ Message Bus
        Profile Management Agent
            - Has access to Business Object Tool
            - Updates employee profile
            - Returns confirmation
    ↓
Supervisor aggregates results
    ↓
Unified response to user
```

### ⚖️ Tradeoffs

**Centralized vs Decentralized Coordination:**

**Centralized (Supervisor Pattern)**:
- ✅ Clear control flow
- ✅ Easy debugging (single orchestrator)
- ❌ Single point of failure
- ❌ Supervisor becomes bottleneck
- **Fusion AI uses this**

**Decentralized (Peer-to-Peer)**:
- ✅ No single point of failure
- ✅ Scales horizontally
- ❌ Complex coordination
- ❌ Hard to debug
- **Best for**: Swarm intelligence, distributed search

### 💡 Interview-Relevant Insights

**Q: "How does Oracle Fusion AI coordinate multiple specialized agents?"**

**A:** **Supervisor Agent pattern**:

1. **Task Decomposition**: Supervisor uses LLM to break query into subtasks
2. **Agent Selection**: Routes each subtask to appropriate specialist (based on topics/tools)
3. **Parallel Execution**: Subtasks execute concurrently
4. **Result Aggregation**: Supervisor synthesizes responses into unified answer
5. **Error Handling**: If worker fails, supervisor can retry or route to different agent

**Key architectural choice**: Supervisor is agent-team-specific (not reusable across teams) to maintain specialized orchestration logic.

**Q: "When would you use multiple agents vs a single stronger agent?"**

**A:** **Use multi-agent when**:

1. **Expertise Distribution**: Different domains require specialized knowledge (HR vs Finance vs IT)
2. **Tool Isolation**: Security/compliance requires separating tool access (one agent for read-only, another for write operations)
3. **Parallel Processing**: Independent tasks benefit from concurrent execution
4. **Consensus/Validation**: Multiple perspectives improve accuracy (maker-checker pattern)

**Use single agent when**:
1. Task is simple and linear
2. No parallelization benefit
3. No need for specialized expertise
4. Coordination overhead exceeds benefit

**Oracle Fusion AI design**: Multi-agent for complex business processes (procurement, HR workflows), single agent for simple Q&A.

---

*[Content continues with Day 2-5, Week 9 covering workflow DSL, state machines, approval gates, and production orchestration patterns]*

---

# Week 9: Workflow Orchestration

## Day 1: Workflow DSL & Representation

### 📚 Core Concepts

**Workflow Definition Languages:**
- **YAML/JSON**: Declarative, human-readable
- **Python/Code**: Programmatic, flexible
- **Visual**: Drag-and-drop (low-code)

**DAG (Directed Acyclic Graph):**
- Nodes = Tasks
- Edges = Dependencies
- No cycles (prevents infinite loops)

### 🎯 Oracle Fusion AI Workflow Agent DSL

**Node Types:**
1. Set Variables
2. Business Object Function (CRUD)
3. IF Conditional (branching)
4. Document Processor
5. LLM Node (process unstructured text)
6. Send Email
7. Vector Write/Read
8. Parallel Node (concurrent execution)
9. External REST

**Configuration Elements:**
- Triggers (events that start workflow)
- Variables (workflow-level scope)
- Output Schema (JSON validation)
- Error Handling (email notifications)
- Context Expressions (dynamic values)

### 🔧 Hands-On Exercise

**Design workflow DSL for agentic tasks:**

```python
from typing import List, Dict, Optional, Union
from dataclasses import dataclass, field
from enum import Enum

class NodeType(Enum):
    """Workflow node types."""
    SET_VARIABLES = "set_variables"
    LLM_CALL = "llm_call"
    TOOL_CALL = "tool_call"
    CONDITIONAL = "conditional"
    PARALLEL = "parallel"
    HUMAN_APPROVAL = "human_approval"
    EMAIL = "email"

@dataclass
class WorkflowNode:
    """Single node in workflow DAG."""
    id: str
    type: NodeType
    name: str
    config: Dict
    next_nodes: List[str] = field(default_factory=list)
    on_error: Optional[str] = None  # Node ID to jump to on error

@dataclass
class WorkflowDefinition:
    """Complete workflow definition."""
    name: str
    version: str
    description: str
    variables: Dict[str, any] = field(default_factory=dict)
    nodes: List[WorkflowNode] = field(default_factory=list)
    start_node: str = ""
    
    def to_yaml(self) -> str:
        """Export as YAML (simplified)."""
        import yaml
        return yaml.dump({
            "name": self.name,
            "version": self.version,
            "description": self.description,
            "variables": self.variables,
            "start_node": self.start_node,
            "nodes": [
                {
                    "id": node.id,
                    "type": node.type.value,
                    "name": node.name,
                    "config": node.config,
                    "next": node.next_nodes,
                    "on_error": node.on_error
                }
                for node in self.nodes
            ]
        })

# Example: Requisition Approval Workflow
def create_requisition_workflow() -> WorkflowDefinition:
    """Create example workflow: Process purchase requisition."""
    
    workflow = WorkflowDefinition(
        name="purchase_requisition_approval",
        version="1.0",
        description="Automated requisition approval with policy checks",
        variables={
            "max_auto_approve_amount": 5000,
            "approver_email": "manager@company.com"
        },
        start_node="fetch_requisition"
    )
    
    workflow.nodes = [
        WorkflowNode(
            id="fetch_requisition",
            type=NodeType.TOOL_CALL,
            name="Fetch Requisition",
            config={
                "tool": "business_object_get",
                "params": {
                    "object_type": "Requisition",
                    "id": "{{workflow.input.requisition_id}}"
                }
            },
            next_nodes=["check_policy"]
        ),
        
        WorkflowNode(
            id="check_policy",
            type=NodeType.LLM_CALL,
            name="Check Against Policy",
            config={
                "prompt": "Review this requisition against our procurement policy. Is it compliant?\n\nRequisition: {{nodes.fetch_requisition.output}}\n\nPolicy: {{documents.procurement_policy}}",
                "output_schema": {
                    "is_compliant": "boolean",
                    "reason": "string",
                    "risk_level": "string"  # low, medium, high
                }
            },
            next_nodes=["amount_check"]
        ),
        
        WorkflowNode(
            id="amount_check",
            type=NodeType.CONDITIONAL,
            name="Check Amount Threshold",
            config={
                "condition": "{{nodes.fetch_requisition.output.total_amount}} < {{workflow.variables.max_auto_approve_amount}}",
                "branches": {
                    "true": "auto_approve",
                    "false": "request_approval"
                }
            },
            next_nodes=[]  # Populated by branches
        ),
        
        WorkflowNode(
            id="auto_approve",
            type=NodeType.TOOL_CALL,
            name="Auto-Approve Requisition",
            config={
                "tool": "business_object_update",
                "params": {
                    "object_type": "Requisition",
                    "id": "{{workflow.input.requisition_id}}",
                    "data": {"status": "approved", "approved_by": "system"}
                }
            },
            next_nodes=["notify_requester"]
        ),
        
        WorkflowNode(
            id="request_approval",
            type=NodeType.HUMAN_APPROVAL,
            name="Request Manager Approval",
            config={
                "approver": "{{workflow.variables.approver_email}}",
                "message": "Requisition {{workflow.input.requisition_id}} requires approval. Amount: ${{nodes.fetch_requisition.output.total_amount}}",
                "timeout_hours": 48,
                "on_timeout": "escalate"
            },
            next_nodes=["approval_decision"]
        ),
        
        WorkflowNode(
            id="approval_decision",
            type=NodeType.CONDITIONAL,
            name="Check Approval Decision",
            config={
                "condition": "{{nodes.request_approval.output.decision}} == 'approved'",
                "branches": {
                    "true": "approve_requisition",
                    "false": "reject_requisition"
                }
            },
            next_nodes=[]
        ),
        
        WorkflowNode(
            id="approve_requisition",
            type=NodeType.TOOL_CALL,
            name="Approve Requisition",
            config={
                "tool": "business_object_update",
                "params": {
                    "object_type": "Requisition",
                    "id": "{{workflow.input.requisition_id}}",
                    "data": {
                        "status": "approved",
                        "approved_by": "{{nodes.request_approval.output.approver}}"
                    }
                }
            },
            next_nodes=["notify_requester"]
        ),
        
        WorkflowNode(
            id="reject_requisition",
            type=NodeType.TOOL_CALL,
            name="Reject Requisition",
            config={
                "tool": "business_object_update",
                "params": {
                    "object_type": "Requisition",
                    "id": "{{workflow.input.requisition_id}}",
                    "data": {
                        "status": "rejected",
                        "rejected_by": "{{nodes.request_approval.output.approver}}",
                        "rejection_reason": "{{nodes.request_approval.output.comments}}"
                    }
                }
            },
            next_nodes=["notify_requester"]
        ),
        
        WorkflowNode(
            id="notify_requester",
            type=NodeType.EMAIL,
            name="Notify Requester",
            config={
                "to": "{{nodes.fetch_requisition.output.requester_email}}",
                "subject": "Requisition {{workflow.input.requisition_id}} Status Update",
                "body": "Your requisition has been {{nodes.fetch_requisition.output.status}}."
            },
            next_nodes=[]  # End of workflow
        )
    ]
    
    return workflow


# Demo
if __name__ == "__main__":
    workflow = create_requisition_workflow()
    
    print("=== Workflow Definition ===")
    print(f"Name: {workflow.name}")
    print(f"Version: {workflow.version}")
    print(f"Total Nodes: {len(workflow.nodes)}")
    
    print("\n=== Workflow DAG ===")
    for node in workflow.nodes:
        print(f"{node.id} ({node.type.value})")
        if node.next_nodes:
            for next_id in node.next_nodes:
                print(f"  └─> {next_id}")
    
    print("\n=== YAML Export ===")
    print(workflow.to_yaml()[:500] + "...")
```

### 📊 Architecture Comparison

**Fusion AI Workflow Agent vs Our DSL:**

| Feature | Fusion AI | Our DSL | Notes |
|---------|-----------|---------|-------|
| **Node Types** | 9 types | 7 types | Similar coverage |
| **Branching** | IF node | CONDITIONAL | Same concept |
| **Parallel** | Parallel node | PARALLEL | Concurrent execution |
| **Approval** | Via external app | HUMAN_APPROVAL | HITL pattern |
| **Variables** | Workflow-level | Workflow-level | Shared scope |
| **Error Handling** | Email notification | on_error jump | Different approaches |
| **Context Access** | {{expressions}} | {{expressions}} | Template syntax |

### 💡 Interview-Relevant Insights

**Q: "How would you design a workflow DSL for AI agents in enterprise?"**

**A:** **Key design decisions**:

1. **Declarative vs Programmatic**:
   - **Declarative (YAML/JSON)**: Non-technical users can create workflows, versionable, visual tools
   - **Programmatic (Python)**: More flexible, easier testing, but requires coding
   - **Fusion AI choice**: Declarative (visual builder exports to internal format)

2. **Node Types to Include**:
   - **Data Operations**: Fetch, transform, store
   - **AI Operations**: LLM calls, vector search, embeddings
   - **Integration**: Business Object APIs, External REST
   - **Control Flow**: Conditionals, loops (with limits!), parallel
   - **Human-in-the-Loop**: Approvals, forms, escalations
   - **Notifications**: Email, Slack, webhooks

3. **Variable Scoping**:
   - **Workflow-level**: Shared across all nodes (config, metadata)
   - **Node-level**: Output from each node accessible to downstream
   - **Context expressions**: `{{nodes.fetch_data.output.user_id}}`

4. **Error Handling**:
   - **Retry policies**: Exponential backoff per node
   - **Fallback paths**: `on_error` jump to specific node
   - **Dead letter handling**: Log failed workflows for investigation

5. **Security Considerations**:
   - **RBAC on workflow creation**: Who can create/modify workflows?
   - **Tool access control**: Which tools can workflow use?
   - **Data filtering**: Ensure tenant isolation in node outputs
   - **Audit logging**: Track every node execution

**Q: "How does Fusion AI handle workflow state persistence?"**

**A:** **Checkpoint-based approach** (inferred from documentation):

1. **After each node**: Persist state (input, output, status)
2. **Workflow execution table**: Stores current node, completed nodes, variables
3. **On failure**: Can restart from last successful checkpoint
4. **Idempotency**: Nodes designed to be re-executable safely

This enables:
- **Fault tolerance**: Crash doesn't lose all progress
- **Long-running workflows**: Hours/days with human approval gates
- **Audit trail**: Full history of what executed

---

## Day 2: Workflow Execution Engine

### 📚 Core Concepts

**DAG Execution Fundamentals:**

**1. Topological Sort**
- Order nodes based on dependencies
- Ensures parent nodes execute before children
- Detects cycles (invalid DAGs)
- **Algorithm**: Kahn's algorithm (BFS-based) or DFS-based

**2. Execution Modes**
- **Sequential**: One node at a time (predictable, slow)
- **Parallel**: Multiple independent nodes simultaneously (fast, complex)
- **Hybrid**: Parallel within limits, sequential for dependencies

**3. State Transitions**
```
PENDING → RUNNING → COMPLETED
              ↓
           FAILED → RETRYING → COMPLETED/FAILED
```

**4. Error Propagation**
- **Fail-Fast**: Stop entire workflow on first error
- **Fail-Soft**: Continue independent branches, aggregate errors
- **Retry-on-Failure**: Exponential backoff, max attempts

**5. Execution Context**
- Workflow-level variables
- Node outputs (DAG of data)
- External inputs (trigger payload)
- Environment config

### 🎯 Why It Matters

**Oracle Fusion AI Workflow Agent Execution:**

**Runtime Architecture:**
- **Workflow Agent Server**: Executes workflows (stateless pods)
- **State Store**: PostgreSQL (workflow execution state, node outputs)
- **Task Queue**: Async node execution (Redis/message bus)
- **Scheduler**: Cron-based triggers, event-based triggers

**Execution Guarantees:**
- **At-least-once execution**: Nodes may re-execute on failure
- **Idempotency**: Nodes designed for safe re-execution
- **Checkpointing**: State saved after each node
- **Timeout enforcement**: Per-node and per-workflow limits

### 🏢 Enterprise Use Case

**Fusion AI Invoice Processing Workflow:**

```
Trigger: New invoice uploaded
    ↓
Node 1 (Parallel): Extract invoice data with Document Processor
    ├─ Extract line items
    ├─ Extract vendor info
    └─ Extract amounts
    ↓
Node 2: Validate against PO (Business Object GET)
    ↓
Node 3 (Conditional): Amount matches PO?
    ├─ Yes → Node 4: Auto-approve (BO UPDATE)
    └─ No → Node 5: Request human approval
    ↓
Node 6: Create payment (BO CREATE)
    ↓
Node 7: Send confirmation email

Execution characteristics:
- Total nodes: 7
- Parallel execution: Node 1 (3 sub-tasks)
- Checkpoints: After nodes 1, 2, 4/5, 6
- Timeout: 10 minutes total, 2 min per node
- Retry: Nodes 2, 4, 6 (external APIs)
```

### 🔧 Hands-On Exercise

**Build complete DAG execution engine with parallel execution, retries, checkpointing:**

```python
from typing import Dict, List, Set, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
from collections import defaultdict, deque
import time
import json
from concurrent.futures import ThreadPoolExecutor, as_completed

class NodeStatus(Enum):
    """Node execution status."""
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    RETRYING = "retrying"
    SKIPPED = "skipped"

@dataclass
class NodeExecution:
    """Runtime state for a node."""
    node_id: str
    status: NodeStatus = NodeStatus.PENDING
    output: Any = None
    error: str = None
    start_time: float = None
    end_time: float = None
    retry_count: int = 0
    execution_time_ms: float = None

@dataclass
class WorkflowExecution:
    """Runtime state for entire workflow."""
    workflow_id: str
    execution_id: str
    status: str = "running"
    node_executions: Dict[str, NodeExecution] = field(default_factory=dict)
    workflow_variables: Dict[str, Any] = field(default_factory=dict)
    start_time: float = field(default_factory=time.time)
    end_time: float = None

class DAGExecutor:
    """Execute workflow DAG with parallel execution, retries, checkpointing."""
    
    def __init__(
        self,
        workflow_def: 'WorkflowDefinition',
        max_parallel: int = 5,
        node_timeout: float = 120.0,
        max_retries: int = 3
    ):
        self.workflow_def = workflow_def
        self.max_parallel = max_parallel
        self.node_timeout = node_timeout
        self.max_retries = max_retries
        
        # Build dependency graph
        self.dependencies = self._build_dependency_graph()
        self.reverse_dependencies = self._build_reverse_dependencies()
        
        # Tool registry (mock)
        self.tools = self._init_tools()
    
    def _build_dependency_graph(self) -> Dict[str, Set[str]]:
        """Build dependency graph: node_id -> set of parent node_ids."""
        deps = defaultdict(set)
        
        for node in self.workflow_def.nodes:
            # For each node that this node points to, add this node as dependency
            for next_node_id in node.next_nodes:
                # next_node depends on current node
                deps[next_node_id].add(node.id)
        
        # Start node has no dependencies
        if self.workflow_def.start_node:
            deps[self.workflow_def.start_node] = set()
        
        return dict(deps)
    
    def _build_reverse_dependencies(self) -> Dict[str, Set[str]]:
        """Build reverse: node_id -> set of child node_ids."""
        reverse = defaultdict(set)
        
        for node in self.workflow_def.nodes:
            for next_node_id in node.next_nodes:
                reverse[node.id].add(next_node_id)
        
        return dict(reverse)
    
    def _init_tools(self) -> Dict[str, Callable]:
        """Initialize tool functions (mock)."""
        def business_object_get(**kwargs):
            time.sleep(0.1)  # Simulate API call
            return {"id": kwargs.get("id"), "status": "approved", "amount": 3000}
        
        def business_object_update(**kwargs):
            time.sleep(0.1)
            return {"success": True, "id": kwargs.get("id")}
        
        def llm_call(**kwargs):
            time.sleep(0.2)  # Simulate LLM latency
            return {
                "is_compliant": True,
                "reason": "All requirements met",
                "risk_level": "low"
            }
        
        def send_email(**kwargs):
            time.sleep(0.05)
            return {"message_id": "MSG-123", "status": "sent"}
        
        return {
            "business_object_get": business_object_get,
            "business_object_update": business_object_update,
            "llm_call": llm_call,
            "send_email": send_email
        }
    
    def execute(
        self,
        workflow_input: Dict[str, Any],
        checkpoint_callback: Optional[Callable] = None
    ) -> WorkflowExecution:
        """Execute workflow DAG."""
        
        execution = WorkflowExecution(
            workflow_id=self.workflow_def.name,
            execution_id=f"exec_{int(time.time() * 1000)}",
            workflow_variables=self.workflow_def.variables.copy()
        )
        
        # Add input to execution context
        execution.workflow_variables['input'] = workflow_input
        
        # Initialize all nodes as pending
        for node in self.workflow_def.nodes:
            execution.node_executions[node.id] = NodeExecution(node_id=node.id)
        
        print(f"🚀 Starting workflow execution: {execution.execution_id}")
        print(f"   Total nodes: {len(self.workflow_def.nodes)}")
        print(f"   Max parallel: {self.max_parallel}\n")
        
        # Get execution order (topological sort)
        execution_order = self._topological_sort()
        
        if not execution_order:
            execution.status = "failed"
            print("❌ Workflow contains cycles or is invalid")
            return execution
        
        print(f"📋 Execution order: {' → '.join(execution_order)}\n")
        
        # Execute nodes
        completed = set()
        failed = set()
        
        while len(completed) + len(failed) < len(self.workflow_def.nodes):
            # Find nodes ready to execute (all dependencies completed)
            ready_nodes = self._get_ready_nodes(completed, failed)
            
            if not ready_nodes:
                # Check if we're stuck
                remaining = len(self.workflow_def.nodes) - len(completed) - len(failed)
                if remaining > 0:
                    print(f"⚠️  Workflow stuck: {remaining} nodes waiting but none ready")
                    execution.status = "failed"
                    break
                else:
                    break
            
            # Execute ready nodes in parallel (up to max_parallel)
            print(f"🔧 Executing {len(ready_nodes)} nodes in parallel...")
            results = self._execute_parallel(ready_nodes, execution)
            
            for node_id, success in results.items():
                if success:
                    completed.add(node_id)
                    print(f"   ✅ {node_id} completed")
                    
                    # Checkpoint after each node
                    if checkpoint_callback:
                        checkpoint_callback(execution)
                else:
                    node_exec = execution.node_executions[node_id]
                    
                    # Retry logic
                    if node_exec.retry_count < self.max_retries:
                        node_exec.status = NodeStatus.RETRYING
                        node_exec.retry_count += 1
                        print(f"   🔄 {node_id} retrying (attempt {node_exec.retry_count}/{self.max_retries})")
                        
                        # Re-execute
                        success = self._execute_node(node_id, execution)
                        if success:
                            completed.add(node_id)
                            print(f"   ✅ {node_id} completed on retry")
                        else:
                            failed.add(node_id)
                            print(f"   ❌ {node_id} failed after retries")
                    else:
                        failed.add(node_id)
                        print(f"   ❌ {node_id} failed (max retries reached)")
            
            print()
        
        # Finalize execution
        execution.end_time = time.time()
        execution_time = execution.end_time - execution.start_time
        
        if failed:
            execution.status = "failed"
            print(f"❌ Workflow FAILED")
            print(f"   Failed nodes: {', '.join(failed)}")
        else:
            execution.status = "completed"
            print(f"✅ Workflow COMPLETED")
        
        print(f"   Total time: {execution_time:.2f}s")
        print(f"   Completed nodes: {len(completed)}/{len(self.workflow_def.nodes)}")
        
        return execution
    
    def _topological_sort(self) -> List[str]:
        """Topological sort using Kahn's algorithm."""
        # Calculate in-degree for each node
        in_degree = defaultdict(int)
        for node_id, deps in self.dependencies.items():
            in_degree[node_id] = len(deps)
        
        # Start with nodes that have no dependencies
        queue = deque([self.workflow_def.start_node])
        result = []
        
        while queue:
            node_id = queue.popleft()
            result.append(node_id)
            
            # Decrease in-degree for children
            for child_id in self.reverse_dependencies.get(node_id, []):
                in_degree[child_id] -= 1
                if in_degree[child_id] == 0:
                    queue.append(child_id)
        
        # Check if all nodes processed (no cycles)
        if len(result) != len(self.workflow_def.nodes):
            return []  # Cycle detected
        
        return result
    
    def _get_ready_nodes(self, completed: Set[str], failed: Set[str]) -> List[str]:
        """Get nodes ready to execute (all dependencies completed)."""
        ready = []
        
        for node in self.workflow_def.nodes:
            if node.id in completed or node.id in failed:
                continue
            
            node_exec = self.node_executions.get(node.id)
            if node_exec and node_exec.status != NodeStatus.PENDING:
                continue
            
            # Check if all dependencies completed
            deps = self.dependencies.get(node.id, set())
            if all(dep_id in completed for dep_id in deps):
                ready.append(node.id)
        
        return ready
    
    def _execute_parallel(
        self,
        node_ids: List[str],
        execution: WorkflowExecution
    ) -> Dict[str, bool]:
        """Execute multiple nodes in parallel."""
        results = {}
        
        with ThreadPoolExecutor(max_workers=self.max_parallel) as executor:
            # Submit all tasks
            future_to_node = {
                executor.submit(self._execute_node, node_id, execution): node_id
                for node_id in node_ids
            }
            
            # Collect results
            for future in as_completed(future_to_node):
                node_id = future_to_node[future]
                try:
                    success = future.result(timeout=self.node_timeout)
                    results[node_id] = success
                except Exception as e:
                    print(f"   ❌ {node_id} execution error: {str(e)}")
                    results[node_id] = False
        
        return results
    
    def _execute_node(self, node_id: str, execution: WorkflowExecution) -> bool:
        """Execute a single node."""
        node = next((n for n in self.workflow_def.nodes if n.id == node_id), None)
        if not node:
            return False
        
        node_exec = execution.node_executions[node_id]
        node_exec.status = NodeStatus.RUNNING
        node_exec.start_time = time.time()
        
        try:
            # Execute based on node type
            if node.type == NodeType.TOOL_CALL:
                output = self._execute_tool_call(node, execution)
            elif node.type == NodeType.LLM_CALL:
                output = self._execute_llm_call(node, execution)
            elif node.type == NodeType.CONDITIONAL:
                output = self._execute_conditional(node, execution)
            elif node.type == NodeType.SET_VARIABLES:
                output = self._execute_set_variables(node, execution)
            elif node.type == NodeType.EMAIL:
                output = self._execute_email(node, execution)
            else:
                output = {"result": "not_implemented"}
            
            node_exec.output = output
            node_exec.status = NodeStatus.COMPLETED
            node_exec.end_time = time.time()
            node_exec.execution_time_ms = (node_exec.end_time - node_exec.start_time) * 1000
            
            return True
        
        except Exception as e:
            node_exec.error = str(e)
            node_exec.status = NodeStatus.FAILED
            node_exec.end_time = time.time()
            return False
    
    def _execute_tool_call(self, node: WorkflowNode, execution: WorkflowExecution) -> Any:
        """Execute tool call node."""
        tool_name = node.config.get("tool")
        params = node.config.get("params", {})
        
        # Resolve template expressions in params
        resolved_params = self._resolve_expressions(params, execution)
        
        if tool_name not in self.tools:
            raise ValueError(f"Tool '{tool_name}' not found")
        
        return self.tools[tool_name](**resolved_params)
    
    def _execute_llm_call(self, node: WorkflowNode, execution: WorkflowExecution) -> Any:
        """Execute LLM call node."""
        prompt = node.config.get("prompt", "")
        resolved_prompt = self._resolve_expressions(prompt, execution)
        
        return self.tools["llm_call"](prompt=resolved_prompt)
    
    def _execute_conditional(self, node: WorkflowNode, execution: WorkflowExecution) -> Any:
        """Execute conditional node."""
        condition = node.config.get("condition", "")
        # Simple evaluation (production would use safe eval)
        result = True  # Mock evaluation
        
        return {"condition_result": result}
    
    def _execute_set_variables(self, node: WorkflowNode, execution: WorkflowExecution) -> Any:
        """Set workflow variables."""
        variables = node.config.get("variables", {})
        execution.workflow_variables.update(variables)
        return {"variables_set": list(variables.keys())}
    
    def _execute_email(self, node: WorkflowNode, execution: WorkflowExecution) -> Any:
        """Send email."""
        params = node.config.get("params", {})
        resolved_params = self._resolve_expressions(params, execution)
        return self.tools["send_email"](**resolved_params)
    
    def _resolve_expressions(self, obj: Any, execution: WorkflowExecution) -> Any:
        """Resolve {{expression}} templates (simplified)."""
        if isinstance(obj, str):
            # Simple replacement (production would use proper template engine)
            if "{{workflow.input." in obj:
                # Extract and replace
                return obj  # Mock - return as is
            return obj
        elif isinstance(obj, dict):
            return {k: self._resolve_expressions(v, execution) for k, v in obj.items()}
        elif isinstance(obj, list):
            return [self._resolve_expressions(item, execution) for item in obj]
        else:
            return obj


# Demo
if __name__ == "__main__":
    from enum import Enum as WorkflowEnum
    from dataclasses import dataclass as workflow_dataclass
    
    # Import from Day 1 (NodeType, WorkflowNode, WorkflowDefinition)
    # For demo, redefine simplified versions
    
    class NodeType(Enum):
        SET_VARIABLES = "set_variables"
        LLM_CALL = "llm_call"
        TOOL_CALL = "tool_call"
        CONDITIONAL = "conditional"
        EMAIL = "email"
    
    @workflow_dataclass
    class WorkflowNode:
        id: str
        type: NodeType
        name: str
        config: Dict
        next_nodes: List[str] = field(default_factory=list)
    
    @workflow_dataclass
    class WorkflowDefinition:
        name: str
        version: str
        description: str
        variables: Dict[str, Any] = field(default_factory=dict)
        nodes: List[WorkflowNode] = field(default_factory=list)
        start_node: str = ""
    
    # Create simple workflow
    workflow = WorkflowDefinition(
        name="invoice_processing",
        version="1.0",
        description="Process invoice with approval",
        variables={"max_amount": 5000},
        start_node="fetch_invoice"
    )
    
    workflow.nodes = [
        WorkflowNode(
            id="fetch_invoice",
            type=NodeType.TOOL_CALL,
            name="Fetch Invoice",
            config={"tool": "business_object_get", "params": {"id": "INV-123"}},
            next_nodes=["validate_policy"]
        ),
        WorkflowNode(
            id="validate_policy",
            type=NodeType.LLM_CALL,
            name="Validate Policy",
            config={"prompt": "Check invoice compliance"},
            next_nodes=["check_amount"]
        ),
        WorkflowNode(
            id="check_amount",
            type=NodeType.CONDITIONAL,
            name="Check Amount",
            config={"condition": "amount < 5000"},
            next_nodes=["approve", "notify"]
        ),
        WorkflowNode(
            id="approve",
            type=NodeType.TOOL_CALL,
            name="Approve Invoice",
            config={"tool": "business_object_update", "params": {"id": "INV-123", "status": "approved"}},
            next_nodes=["notify"]
        ),
        WorkflowNode(
            id="notify",
            type=NodeType.EMAIL,
            name="Send Notification",
            config={"params": {"to": "user@example.com", "subject": "Invoice processed"}},
            next_nodes=[]
        )
    ]
    
    # Execute workflow
    executor = DAGExecutor(workflow, max_parallel=3, node_timeout=30.0, max_retries=2)
    
    def checkpoint_callback(execution: WorkflowExecution):
        """Called after each node completes."""
        print(f"   💾 Checkpoint: {len([n for n in execution.node_executions.values() if n.status == NodeStatus.COMPLETED])} nodes completed")
    
    result = executor.execute(
        workflow_input={"invoice_id": "INV-123", "amount": 3000},
        checkpoint_callback=checkpoint_callback
    )
    
    print("\n" + "="*60)
    print("📊 EXECUTION SUMMARY")
    print("="*60)
    print(f"Status: {result.status}")
    print(f"Duration: {(result.end_time - result.start_time):.2f}s")
    print(f"\nNode Details:")
    for node_id, node_exec in result.node_executions.items():
        status_icon = "✅" if node_exec.status == NodeStatus.COMPLETED else "❌"
        print(f"  {status_icon} {node_id}: {node_exec.status.value} ({node_exec.execution_time_ms:.0f}ms)")
```

### 📊 Architecture Flow

**Parallel DAG Execution:**
```
┌─────────────────────────────────────────────────┐
│        Workflow Execution Engine                │
├─────────────────────────────────────────────────┤
│                                                 │
│  1. Build Dependency Graph                      │
│     ├─ Parse DAG structure                      │
│     ├─ Topological sort (execution order)       │
│     └─ Detect cycles                            │
│                                                 │
│  2. Execute Nodes                               │
│     ├─ Find ready nodes (deps satisfied)        │
│     ├─ Spawn parallel threads (up to max)       │
│     ├─ Execute with timeout                     │
│     └─ Collect results                          │
│                                                 │
│  3. Handle Completion                           │
│     ├─ Success → Mark completed                 │
│     ├─ Failure → Retry or fail                  │
│     └─ Checkpoint state                         │
│                                                 │
│  4. Continue Until Done                         │
│     ├─ All nodes completed → Success            │
│     ├─ Node failed (no retries) → Fail          │
│     └─ Stuck (no progress) → Fail               │
│                                                 │
└─────────────────────────────────────────────────┘

Execution Timeline:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
T0:  [Node1]
T1:  [Node1] ━━━━━━━━━━━━━━━━━▶ Complete
T2:      [Node2] [Node3] (parallel)
T3:      [Node2] ━━━━▶ Complete
         [Node3] ━━━━━━━━▶ Complete
T4:              [Node4]
T5:              [Node4] ━━━▶ Complete
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### ⚖️ Tradeoffs

**Execution Strategy Trade-offs:**

| Strategy | Pros | Cons | Best For |
|----------|------|------|----------|
| **Sequential** | Simple, predictable, easy debug | Slow, no parallelism | Short workflows, strict ordering |
| **Parallel (unlimited)** | Maximum speed | Resource exhaustion, hard to debug | Small workflows, powerful infra |
| **Parallel (bounded)** | Balanced speed/resources | More complex coordination | Production (Fusion AI uses this) |
| **Event-driven (async)** | Highly scalable, decoupled | Complex state management | Very long workflows (hours/days) |

**Oracle Fusion AI Choice:**
- **Bounded parallel execution** (configurable concurrency)
- **Checkpoint after each node** (state persistence)
- **Retry with exponential backoff** (transient failures)
- **Timeout enforcement** (prevent hangs)

### 🚨 Production Challenges

1. **Deadlock Detection**: Circular dependencies in DAG
   - **Solution**: Topological sort validation at workflow creation time, reject cyclic graphs
   - **Prevention**: Visual workflow builder enforces acyclic structure

2. **Partial Failure Recovery**: Some nodes completed, some failed
   - **Solution**: Checkpoint-based restart from last successful state
   - **Implementation**: Persist node execution state after each completion
   - **Idempotency**: Design nodes to be safely re-executable (use `CREATE OR UPDATE`, not `CREATE`)

3. **Resource Starvation**: Too many parallel nodes exhaust DB connections/memory
   - **Solution**: Bounded thread pool (max_parallel limit)
   - **Monitoring**: Track resource usage per workflow, adjust limits dynamically
   - **Circuit breaker**: Pause new workflow starts if system under stress

### 💡 Interview-Relevant Insights

**Q: "How does Oracle Fusion AI execute workflows with parallel nodes?"**

**A:** **Bounded parallel execution with dependency management**:

1. **DAG Analysis**:
   - Parse workflow definition into dependency graph
   - Topological sort determines valid execution order
   - Identify nodes with no dependencies (entry points)

2. **Execution Loop**:
   - Find all "ready" nodes (dependencies satisfied)
   - Execute up to N nodes in parallel (bounded thread pool)
   - Wait for completion, handle errors
   - Mark completed, find next ready nodes
   - Repeat until all nodes processed

3. **State Management**:
   - Checkpoint after each node completion
   - Store node outputs in execution context
   - Downstream nodes access via {{nodes.node_id.output}}

4. **Failure Handling**:
   - Retry transient failures (network errors)
   - Propagate permanent failures (validation errors)
   - Support partial workflow restart

**Key insight**: Fusion AI's "Parallel Node" explicitly groups concurrent tasks, but implicit parallelism happens when multiple independent branches exist in DAG.

**Q: "How do you ensure workflow execution is resumable after failure?"**

**A:** **Checkpoint-based recovery**:

1. **State Checkpointing**:
   - After each node: Persist (node_id, status, input, output, timestamp)
   - Workflow execution table: (execution_id, current_node, completed_nodes[], variables)
   - Database transaction: Atomic state updates

2. **Resume Logic**:
   - Load execution state by execution_id
   - Identify completed nodes (skip them)
   - Find next "ready" node (dependencies completed but node itself not completed)
   - Continue execution from that point

3. **Idempotency Requirements**:
   - Nodes must be safely re-executable
   - Use `UPSERT` instead of `INSERT`
   - Check "already processed" flags
   - External API calls: Use idempotency keys

4. **Example**:
   ```
   Before crash: Nodes 1,2,3 completed → Crash during Node 4
   On resume: Load state → Skip 1,2,3 → Re-execute Node 4
   ```

**Fusion AI implementation**: Workflow execution persisted in database, can restart workflows manually or automatically after transient failures.

---

## Day 3: Human-in-the-Loop Approvals

### 📚 Core Concepts

**Human-in-the-Loop (HITL) Patterns:**

**1. Approval Gates**
- Pause workflow execution
- Send notification to approver
- Wait for decision (approve/reject)
- Resume with decision context

**2. Approval Types**
- **Single approver**: One person must approve
- **Multi-level**: Sequential approvals (manager → director → VP)
- **Consensus**: Multiple approvers, requires majority/unanimous
- **Parallel**: Any one approver can approve

**3. Timeout Handling**
- **Hard timeout**: Auto-reject after N hours
- **Soft timeout**: Send reminders, escalate
- **Escalation**: Route to higher authority if no response
- **Default action**: Auto-approve/reject based on risk

**4. Notification Strategies**
- **Email**: Traditional (Fusion AI uses HCM Alert system)
- **In-app**: Notification center, badges
- **Mobile push**: High-priority approvals
- **Slack/Teams**: Integrate with collaboration tools
- **SMS**: Critical/urgent approvals

**5. Approval Context**
- What is being approved? (requisition, invoice, change request)
- Why does it need approval? (exceeds threshold, policy violation)
- Who requested it? (user, department, project)
- Risk assessment (low/medium/high)
- Relevant documents/data
- Approval deadline

### 🎯 Why It Matters

**Oracle Fusion AI Approval Patterns:**

**Human Approval Node** (in Workflow Agent):
- **Not a native node type** (requires external app integration)
- **Pattern**: Use conditional node + external REST API
- **Fusion Apps integration**: Requisition approvals, expense approvals
- **Worklist integration**: Approvals appear in user's BPM worklist

**Common Approval Workflows:**
1. **Requisition > $X** → Requires manager approval
2. **Invoice mismatch** → Requires AP specialist review
3. **Employee data change** → Requires HR approval
4. **Contract terms** → Requires legal review
5. **IT access request** → Requires security team approval

### 🏢 Enterprise Use Case

**Fusion AI Multi-Level Expense Approval:**

```python
Workflow: Expense Report Approval

Trigger: Employee submits expense report
    ↓
Node 1: Fetch expense report (Business Object GET)
    ↓
Node 2: Validate policy compliance (LLM)
    Output: {compliant: true/false, violations: [...]}
    ↓
Node 3: Check amount threshold (Conditional)
    < $1000 → Auto-approve (Node 4)
    $1000-$5000 → Manager approval (Node 5)
    > $5000 → Director approval (Node 6)
    ↓
Node 5: Manager Approval Gate
    - Send email to manager
    - Wait for response (timeout: 48h)
    - On timeout: Escalate to director
    - Store decision + comments
    ↓
Node 7: Process decision (Conditional)
    Approved → Update expense status (Node 8)
    Rejected → Send rejection email (Node 9)
    ↓
Node 8: Update expense report (Business Object UPDATE)
    Status: approved
    Approved by: {{approver}}
    Approved at: {{timestamp}}
    ↓
Node 10: Send confirmation email
```

### 🔧 Hands-On Exercise

**Build approval gate system with timeout, escalation, and audit trail:**

```python
from typing import Dict, List, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import time
import threading
from datetime import datetime, timedelta
import uuid

class ApprovalStatus(Enum):
    """Approval status."""
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"
    TIMED_OUT = "timed_out"
    ESCALATED = "escalated"

@dataclass
class ApprovalRequest:
    """Approval request data."""
    request_id: str
    workflow_execution_id: str
    approver_email: str
    subject: str
    message: str
    context_data: Dict
    timeout_hours: float
    escalation_email: Optional[str] = None
    
    # Runtime state
    status: ApprovalStatus = ApprovalStatus.PENDING
    created_at: datetime = field(default_factory=datetime.now)
    responded_at: Optional[datetime] = None
    decision: Optional[str] = None
    comments: Optional[str] = None
    approver_name: Optional[str] = None

@dataclass
class ApprovalDecision:
    """Decision from approver."""
    request_id: str
    decision: str  # "approved" or "rejected"
    comments: str
    approver_name: str
    decided_at: datetime = field(default_factory=datetime.now)

class ApprovalGateManager:
    """Manage approval gates in workflows."""
    
    def __init__(self):
        self.pending_approvals: Dict[str, ApprovalRequest] = {}
        self.approval_history: List[ApprovalRequest] = []
        self.notification_service = MockNotificationService()
        self.timeout_monitor = ApprovalTimeoutMonitor(self)
        self.timeout_monitor.start()
    
    def create_approval_request(
        self,
        workflow_execution_id: str,
        approver_email: str,
        subject: str,
        message: str,
        context_data: Dict,
        timeout_hours: float = 48.0,
        escalation_email: Optional[str] = None
    ) -> ApprovalRequest:
        """Create approval request and send notification."""
        
        request = ApprovalRequest(
            request_id=f"APR-{uuid.uuid4().hex[:8]}",
            workflow_execution_id=workflow_execution_id,
            approver_email=approver_email,
            subject=subject,
            message=message,
            context_data=context_data,
            timeout_hours=timeout_hours,
            escalation_email=escalation_email
        )
        
        self.pending_approvals[request.request_id] = request
        
        # Send notification
        self.notification_service.send_approval_notification(request)
        
        print(f"📬 Approval request created: {request.request_id}")
        print(f"   Approver: {approver_email}")
        print(f"   Subject: {subject}")
        print(f"   Timeout: {timeout_hours}h")
        
        return request
    
    def submit_decision(self, decision: ApprovalDecision) -> bool:
        """Approver submits decision."""
        
        request = self.pending_approvals.get(decision.request_id)
        if not request:
            print(f"❌ Approval request {decision.request_id} not found")
            return False
        
        if request.status != ApprovalStatus.PENDING:
            print(f"⚠️  Approval request {decision.request_id} already processed ({request.status.value})")
            return False
        
        # Update request
        request.decision = decision.decision
        request.comments = decision.comments
        request.approver_name = decision.approver_name
        request.responded_at = decision.decided_at
        
        if decision.decision == "approved":
            request.status = ApprovalStatus.APPROVED
            icon = "✅"
        elif decision.decision == "rejected":
            request.status = ApprovalStatus.REJECTED
            icon = "❌"
        else:
            print(f"⚠️  Invalid decision: {decision.decision}")
            return False
        
        # Move to history
        del self.pending_approvals[decision.request_id]
        self.approval_history.append(request)
        
        # Notify requester
        self.notification_service.send_decision_notification(request)
        
        print(f"{icon} Approval decision recorded: {decision.request_id}")
        print(f"   Decision: {decision.decision}")
        print(f"   By: {decision.approver_name}")
        print(f"   Comments: {decision.comments}")
        
        return True
    
    def check_approval_status(self, request_id: str) -> Optional[ApprovalRequest]:
        """Check current status of approval request."""
        
        # Check pending
        if request_id in self.pending_approvals:
            return self.pending_approvals[request_id]
        
        # Check history
        for request in self.approval_history:
            if request.request_id == request_id:
                return request
        
        return None
    
    def handle_timeout(self, request_id: str):
        """Handle approval timeout."""
        
        request = self.pending_approvals.get(request_id)
        if not request:
            return
        
        print(f"⏰ Approval request timed out: {request_id}")
        
        # Check if escalation configured
        if request.escalation_email:
            print(f"   🔼 Escalating to: {request.escalation_email}")
            
            # Create escalation request
            escalated_request = self.create_approval_request(
                workflow_execution_id=request.workflow_execution_id,
                approver_email=request.escalation_email,
                subject=f"ESCALATED: {request.subject}",
                message=f"Original approver ({request.approver_email}) did not respond within {request.timeout_hours}h.\n\n{request.message}",
                context_data=request.context_data,
                timeout_hours=request.timeout_hours / 2,  # Shorter timeout for escalation
                escalation_email=None  # No further escalation
            )
            
            # Mark original as escalated
            request.status = ApprovalStatus.ESCALATED
            del self.pending_approvals[request_id]
            self.approval_history.append(request)
        
        else:
            # No escalation - mark as timed out (auto-reject or default action)
            print(f"   ❌ No escalation configured - auto-rejecting")
            
            request.status = ApprovalStatus.TIMED_OUT
            request.decision = "rejected"
            request.comments = "Auto-rejected due to timeout"
            request.responded_at = datetime.now()
            
            del self.pending_approvals[request_id]
            self.approval_history.append(request)
            
            # Notify requester
            self.notification_service.send_timeout_notification(request)
    
    def get_pending_count(self) -> int:
        """Get count of pending approvals."""
        return len(self.pending_approvals)
    
    def stop(self):
        """Stop timeout monitor."""
        self.timeout_monitor.stop()

class ApprovalTimeoutMonitor:
    """Background thread that monitors approval timeouts."""
    
    def __init__(self, manager: ApprovalGateManager, check_interval: float = 5.0):
        self.manager = manager
        self.check_interval = check_interval
        self.running = False
        self.thread = None
    
    def start(self):
        """Start monitoring thread."""
        self.running = True
        self.thread = threading.Thread(target=self._monitor_loop, daemon=True)
        self.thread.start()
    
    def stop(self):
        """Stop monitoring thread."""
        self.running = False
        if self.thread:
            self.thread.join(timeout=1.0)
    
    def _monitor_loop(self):
        """Main monitoring loop."""
        while self.running:
            now = datetime.now()
            
            # Check all pending approvals
            for request_id, request in list(self.manager.pending_approvals.items()):
                timeout_at = request.created_at + timedelta(hours=request.timeout_hours)
                
                if now >= timeout_at:
                    self.manager.handle_timeout(request_id)
            
            time.sleep(self.check_interval)

class MockNotificationService:
    """Mock notification service."""
    
    def send_approval_notification(self, request: ApprovalRequest):
        """Send notification to approver."""
        print(f"   📧 Email sent to {request.approver_email}")
        print(f"      Subject: {request.subject}")
        print(f"      Link: https://approval-portal.company.com/approve/{request.request_id}")
    
    def send_decision_notification(self, request: ApprovalRequest):
        """Notify requester of decision."""
        requester_email = request.context_data.get("requester_email", "unknown@company.com")
        print(f"   📧 Decision notification sent to {requester_email}")
    
    def send_timeout_notification(self, request: ApprovalRequest):
        """Notify requester of timeout."""
        requester_email = request.context_data.get("requester_email", "unknown@company.com")
        print(f"   📧 Timeout notification sent to {requester_email}")


# Integration with Workflow Engine
class HumanApprovalNode:
    """Workflow node that implements human approval gate."""
    
    def __init__(self, approval_manager: ApprovalGateManager):
        self.approval_manager = approval_manager
    
    def execute(
        self,
        workflow_execution_id: str,
        node_config: Dict,
        workflow_context: Dict
    ) -> Dict:
        """Execute approval node (blocking until decision received)."""
        
        # Create approval request
        request = self.approval_manager.create_approval_request(
            workflow_execution_id=workflow_execution_id,
            approver_email=node_config.get("approver_email"),
            subject=node_config.get("subject"),
            message=node_config.get("message"),
            context_data=workflow_context,
            timeout_hours=node_config.get("timeout_hours", 48.0),
            escalation_email=node_config.get("escalation_email")
        )
        
        # Wait for decision (polling - production would use event-driven)
        print(f"   ⏳ Waiting for approval decision...")
        
        while True:
            status = self.approval_manager.check_approval_status(request.request_id)
            
            if status and status.status != ApprovalStatus.PENDING:
                # Decision received
                return {
                    "decision": status.decision,
                    "status": status.status.value,
                    "comments": status.comments,
                    "approver": status.approver_name,
                    "responded_at": status.responded_at.isoformat() if status.responded_at else None
                }
            
            time.sleep(1.0)  # Poll every second


# Demo
if __name__ == "__main__":
    manager = ApprovalGateManager()
    
    print("="*60)
    print("APPROVAL GATE DEMO")
    print("="*60 + "\n")
    
    # Scenario 1: Normal approval
    print("--- Scenario 1: Normal Approval ---\n")
    
    request1 = manager.create_approval_request(
        workflow_execution_id="WF-001",
        approver_email="manager@company.com",
        subject="Requisition REQ-12345 Approval Required",
        message="Please review requisition for 10 laptops ($12,000 total)",
        context_data={
            "requisition_id": "REQ-12345",
            "amount": 12000,
            "requester_email": "employee@company.com",
            "line_items": [{"product": "Laptop", "quantity": 10, "unit_price": 1200}]
        },
        timeout_hours=48.0,
        escalation_email="director@company.com"
    )
    
    # Simulate manager approving after 2 seconds
    time.sleep(2)
    
    decision1 = ApprovalDecision(
        request_id=request1.request_id,
        decision="approved",
        comments="Approved - business need confirmed",
        approver_name="John Manager"
    )
    
    manager.submit_decision(decision1)
    
    print("\n" + "-"*60 + "\n")
    
    # Scenario 2: Timeout with escalation
    print("--- Scenario 2: Timeout with Escalation ---\n")
    
    request2 = manager.create_approval_request(
        workflow_execution_id="WF-002",
        approver_email="manager@company.com",
        subject="Expense Report EXP-789 Approval",
        message="Expense report for $3,500 requires approval",
        context_data={
            "expense_id": "EXP-789",
            "amount": 3500,
            "requester_email": "employee2@company.com"
        },
        timeout_hours=0.001,  # 3.6 seconds (for demo)
        escalation_email="director@company.com"
    )
    
    # Wait for timeout and escalation
    time.sleep(6)
    
    print("\n" + "-"*60 + "\n")
    
    # Scenario 3: Rejection
    print("--- Scenario 3: Rejection ---\n")
    
    request3 = manager.create_approval_request(
        workflow_execution_id="WF-003",
        approver_email="legal@company.com",
        subject="Contract Review - CONT-456",
        message="Contract terms need legal review",
        context_data={
            "contract_id": "CONT-456",
            "requester_email": "sales@company.com"
        },
        timeout_hours=72.0
    )
    
    time.sleep(1)
    
    decision3 = ApprovalDecision(
        request_id=request3.request_id,
        decision="rejected",
        comments="Liability clause needs revision before approval",
        approver_name="Jane Legal"
    )
    
    manager.submit_decision(decision3)
    
    print("\n" + "="*60)
    print("SUMMARY")
    print("="*60)
    print(f"Pending approvals: {manager.get_pending_count()}")
    print(f"Completed approvals: {len(manager.approval_history)}")
    
    print("\nApproval History:")
    for request in manager.approval_history:
        print(f"  {request.request_id}: {request.status.value} - {request.decision}")
    
    # Cleanup
    manager.stop()
```

### 📊 Architecture Flow

**Human Approval Flow:**
```
Workflow Node: Human Approval
    ↓
1. Create Approval Request
   ├─ Generate unique request_id
   ├─ Store in pending_approvals table
   ├─ Set timeout deadline
   └─ Store context data
    ↓
2. Send Notification
   ├─ Email with approval link
   ├─ In-app notification
   └─ Mobile push (if enabled)
    ↓
3. Workflow Pauses (waits)
   ├─ Save workflow state
   ├─ Mark node as "waiting_approval"
   └─ Release resources
    ↓
4. Background Timeout Monitor
   ├─ Check pending approvals every N seconds
   ├─ If past deadline:
   │   ├─ Escalation configured? → Create escalation request
   │   └─ No escalation? → Auto-reject (or default action)
    ↓
5. Approver Acts
   ├─ Opens approval portal
   ├─ Reviews context data
   ├─ Submits decision (approve/reject + comments)
   └─ System validates request_id
    ↓
6. Resume Workflow
   ├─ Load workflow state
   ├─ Inject approval decision into context
   ├─ Continue from next node
   └─ Update audit trail
```

### ⚖️ Tradeoffs

**Approval Implementation Patterns:**

| Pattern | Pros | Cons | Use Case |
|---------|------|------|----------|
| **Synchronous Blocking** | Simple, immediate | Ties up workflow resources | Short timeout (minutes) |
| **Async Event-Driven** | Scalable, resource-efficient | More complex state management | Long timeout (hours/days) |
| **Polling** | Simple to implement | Wasteful, latency | Prototypes only |
| **Webhook Callback** | Efficient, real-time | Requires external system integration | Production (Fusion AI pattern) |

**Oracle Fusion AI Approach:**
- **Async event-driven** (workflow persisted, resumed on callback)
- **External approval app** (BPM worklist integration)
- **Escalation support** (configurable approval hierarchies)

### 🚨 Production Challenges

1. **Lost Approval Notifications**: Email goes to spam, user never sees it
   - **Solution**: Multi-channel notifications (email + in-app + Slack)
   - **Monitoring**: Track notification delivery, detect bounces
   - **Escalation**: If no action in 24h, send reminder + escalate

2. **Duplicate Approvals**: Same request approved twice due to retry
   - **Solution**: Idempotency - check request status before processing decision
   - **Locking**: Optimistic locking on approval_request table
   - **UI**: Disable "Approve" button after first click

3. **Approval Bottlenecks**: Single approver for high volume
   - **Solution**: Round-robin assignment to approval pool
   - **Delegation**: Allow approvers to delegate to others
   - **Parallel approval**: Any one of N approvers can approve (configurable)

### 💡 Interview-Relevant Insights

**Q: "How would you implement human-in-the-loop approvals in a workflow system?"**

**A:** **Event-driven async pattern**:

1. **Workflow Execution**:
   - Workflow reaches approval node
   - Create approval_request record in database
   - Send notification to approver(s)
   - Persist workflow state, release resources
   - Workflow status = "waiting_approval"

2. **Approval Portal**:
   - Separate web app/API for approvers
   - Approver logs in, sees pending approvals
   - Reviews context data (requisition details, risk assessment, policy compliance)
   - Submits decision (approve/reject + comments)

3. **Decision Processing**:
   - Validate request_id, check status (prevent duplicates)
   - Update approval_request record
   - Trigger workflow resume event (message queue or webhook)
   - Workflow engine loads state, injects decision, continues execution

4. **Timeout Handling**:
   - Background job checks pending approvals every N minutes
   - If past deadline: Execute configured action (escalate/auto-reject)
   - Send notification to requester

**Key design choices**:
- **Async**: Don't block workflow resources during wait
- **Durable**: Persist state in database (workflow can resume after system restart)
- **Auditable**: Log every approval action (who, when, decision, comments)

**Q: "How does Oracle Fusion AI handle multi-level approvals (manager → director → VP)?"**

**A:** **Sequential approval chain pattern**:

1. **Workflow Design**:
   ```
   Node 1: Check amount
   Node 2: Manager approval (if < $10K)
   Node 3: Director approval (if < $50K)
   Node 4: VP approval (if >= $50K)
   ```

2. **Implementation**:
   - Each approval level is a separate workflow node
   - Conditional routing based on amount/risk
   - Each node creates its own approval_request
   - Sequential execution (next level waits for previous)

3. **Optimization**:
   - **Early rejection**: If manager rejects, skip director/VP
   - **Parallel branches**: If multiple directors can approve, send to all (first to respond wins)
   - **Delegation**: If approver unavailable, route to delegate

4. **Fusion AI Pattern**:
   - Use conditional nodes to route to appropriate approval level
   - Integrate with Fusion BPM approval hierarchies
   - Approval requests appear in user's worklist

---

## Day 4: Workflow State Persistence & Recovery

### 📚 Core Concepts

**Workflow State Management:**

**1. State Components**
- **Workflow Instance**: Unique execution (workflow_id + execution_id)
- **Node State**: Each node's status, input, output, timestamps
- **Workflow Variables**: Shared data across nodes
- **Execution Metadata**: Start time, current node, completion percentage
- **Audit Trail**: Full history of state transitions

**2. Checkpoint Strategies**

**Per-Node Checkpointing** (Oracle Fusion AI uses this):
- After each node completes successfully
- Persist: node_id, status, output, timestamp
- **Pro**: Fine-grained recovery (restart from last completed node)
- **Con**: More database writes

**Periodic Checkpointing**:
- Every N nodes or N minutes
- **Pro**: Fewer writes, better performance
- **Con**: Lose more progress on failure

**Critical-Point Checkpointing**:
- Only after expensive/critical operations
- **Pro**: Minimal overhead
- **Con**: May re-execute cheap operations

**3. Resume After Failure**

**Cold Start Recovery**:
- Load execution state from database
- Identify last successful checkpoint
- Skip completed nodes
- Resume from next node in DAG

**Partial State Recovery**:
- Some node outputs may be cached externally (S3, Redis)
- Reconstruct in-memory state from persistent stores
- Validate data consistency before resuming

**4. Idempotent Execution**

**Why It Matters**: Nodes may execute multiple times (retries, resume, system failure)

**Idempotency Patterns**:
- **Unique operation IDs**: Include execution_id + node_id in API calls
- **Check-before-act**: Query if already processed before executing
- **Upsert operations**: Use `UPDATE OR INSERT` instead of `INSERT`
- **Immutable operations**: Append-only logs, never delete/modify

**5. Consistency Guarantees**

**Exactly-Once**: Ideal but hard (requires distributed transactions)
**At-Least-Once**: Guaranteed delivery, may duplicate (requires idempotency)
**At-Most-Once**: May lose messages, no duplicates (unacceptable for critical workflows)

**Oracle Fusion AI**: At-least-once + idempotent nodes

### 🎯 Why It Matters

**Oracle Fusion AI Durability:**

**State Storage**:
- **Database**: PostgreSQL (workflow execution state, node outputs)
- **Workflow instance table**: (execution_id, workflow_id, status, current_node, variables)
- **Node execution table**: (execution_id, node_id, status, input, output, start_time, end_time)

**Recovery Scenarios**:
1. **Pod crash**: Workflow engine pod dies mid-execution
2. **Database failover**: PostgreSQL primary fails over to standby
3. **Long-running workflows**: Human approval pending for days (48h timeout)
4. **Transient API failures**: External API temporarily unavailable
5. **Deployment**: Rolling update of workflow engine pods

**Durability Requirements**:
- Workflows must not lose state across pod restarts
- Long-running workflows (days/weeks) must persist
- Audit trail must be complete and immutable

### 🏢 Enterprise Use Case

**Fusion AI Long-Running Procurement Workflow:**

```
Timeline: 7 days (RFQ negotiation)

Day 1:
  Node 1: Create RFQ (Business Object CREATE)
  Node 2: Send RFQ to 3 suppliers (Email)
  Node 3: Wait for bids (Human Approval node, 48h timeout)
  💾 Checkpoint: Workflow paused, state persisted

Day 2:
  - Supplier 1 submits bid
  - Workflow resumes
  Node 4: Validate bid (LLM)
  Node 5: Wait for remaining bids
  💾 Checkpoint: Workflow paused again

Day 3:
  - Supplier 2 submits bid (workflow resumes)
  - Supplier 3 submits bid (workflow resumes)
  Node 6: Compare all bids (LLM)
  Node 7: Select winner (Conditional)
  💾 Checkpoint

Day 4:
  Node 8: Send award notification (Email)
  Node 9: Wait for contract signature (48h timeout)
  💾 Checkpoint

[Pod crash during Day 5]

Day 5 (after recovery):
  - System restarts
  - Load execution state from database
  - Resume from Node 9 (waiting for signature)
  - No data loss, workflow continues seamlessly

Day 7:
  - Signature received
  Node 10: Create PO (Business Object CREATE)
  Node 11: Send confirmation (Email)
  ✅ Workflow complete

Key characteristics:
- Duration: 7 days
- Checkpoints: 5 pause points
- Recovery: Survived pod crash on Day 5
- State storage: 11 node execution records + 1 workflow instance
```

### 🔧 Hands-On Exercise

**Build checkpoint-based state persistence and recovery system:**

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass, field, asdict
from enum import Enum
import json
import time
from datetime import datetime
import sqlite3

class WorkflowStatus(Enum):
    """Workflow execution status."""
    RUNNING = "running"
    PAUSED = "paused"
    COMPLETED = "completed"
    FAILED = "failed"

class NodeStatus(Enum):
    """Node execution status."""
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    SKIPPED = "skipped"

@dataclass
class NodeExecutionRecord:
    """Persistent record of node execution."""
    execution_id: str
    node_id: str
    status: str
    input_data: str  # JSON
    output_data: str  # JSON
    error: Optional[str] = None
    start_time: Optional[float] = None
    end_time: Optional[float] = None
    retry_count: int = 0

@dataclass
class WorkflowExecutionRecord:
    """Persistent record of workflow execution."""
    execution_id: str
    workflow_id: str
    workflow_name: str
    status: str
    current_node_id: Optional[str] = None
    workflow_variables: str = "{}"  # JSON
    start_time: float = field(default_factory=time.time)
    end_time: Optional[float] = None
    total_nodes: int = 0
    completed_nodes: int = 0

class StateStore:
    """Persistent storage for workflow execution state."""
    
    def __init__(self, db_path: str = ":memory:"):
        self.conn = sqlite3.connect(db_path, check_same_thread=False)
        self._create_tables()
    
    def _create_tables(self):
        """Create database schema."""
        cursor = self.conn.cursor()
        
        # Workflow execution table
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS workflow_executions (
                execution_id TEXT PRIMARY KEY,
                workflow_id TEXT NOT NULL,
                workflow_name TEXT NOT NULL,
                status TEXT NOT NULL,
                current_node_id TEXT,
                workflow_variables TEXT,
                start_time REAL NOT NULL,
                end_time REAL,
                total_nodes INTEGER,
                completed_nodes INTEGER,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        
        # Node execution table
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS node_executions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                execution_id TEXT NOT NULL,
                node_id TEXT NOT NULL,
                status TEXT NOT NULL,
                input_data TEXT,
                output_data TEXT,
                error TEXT,
                start_time REAL,
                end_time REAL,
                retry_count INTEGER DEFAULT 0,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                FOREIGN KEY (execution_id) REFERENCES workflow_executions(execution_id)
            )
        """)
        
        # Create indexes
        cursor.execute("""
            CREATE INDEX IF NOT EXISTS idx_node_exec_id 
            ON node_executions(execution_id, node_id)
        """)
        
        self.conn.commit()
    
    def save_workflow_execution(self, record: WorkflowExecutionRecord):
        """Save or update workflow execution record."""
        cursor = self.conn.cursor()
        
        cursor.execute("""
            INSERT OR REPLACE INTO workflow_executions
            (execution_id, workflow_id, workflow_name, status, current_node_id, 
             workflow_variables, start_time, end_time, total_nodes, completed_nodes, updated_at)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, CURRENT_TIMESTAMP)
        """, (
            record.execution_id,
            record.workflow_id,
            record.workflow_name,
            record.status,
            record.current_node_id,
            record.workflow_variables,
            record.start_time,
            record.end_time,
            record.total_nodes,
            record.completed_nodes
        ))
        
        self.conn.commit()
    
    def save_node_execution(self, record: NodeExecutionRecord):
        """Save or update node execution record."""
        cursor = self.conn.cursor()
        
        # Check if exists
        cursor.execute("""
            SELECT id FROM node_executions 
            WHERE execution_id = ? AND node_id = ?
        """, (record.execution_id, record.node_id))
        
        existing = cursor.fetchone()
        
        if existing:
            # Update
            cursor.execute("""
                UPDATE node_executions
                SET status = ?, output_data = ?, error = ?, end_time = ?, 
                    retry_count = ?, updated_at = CURRENT_TIMESTAMP
                WHERE execution_id = ? AND node_id = ?
            """, (
                record.status,
                record.output_data,
                record.error,
                record.end_time,
                record.retry_count,
                record.execution_id,
                record.node_id
            ))
        else:
            # Insert
            cursor.execute("""
                INSERT INTO node_executions
                (execution_id, node_id, status, input_data, output_data, error,
                 start_time, end_time, retry_count)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, (
                record.execution_id,
                record.node_id,
                record.status,
                record.input_data,
                record.output_data,
                record.error,
                record.start_time,
                record.end_time,
                record.retry_count
            ))
        
        self.conn.commit()
    
    def load_workflow_execution(self, execution_id: str) -> Optional[WorkflowExecutionRecord]:
        """Load workflow execution record."""
        cursor = self.conn.cursor()
        
        cursor.execute("""
            SELECT execution_id, workflow_id, workflow_name, status, current_node_id,
                   workflow_variables, start_time, end_time, total_nodes, completed_nodes
            FROM workflow_executions
            WHERE execution_id = ?
        """, (execution_id,))
        
        row = cursor.fetchone()
        if not row:
            return None
        
        return WorkflowExecutionRecord(
            execution_id=row[0],
            workflow_id=row[1],
            workflow_name=row[2],
            status=row[3],
            current_node_id=row[4],
            workflow_variables=row[5],
            start_time=row[6],
            end_time=row[7],
            total_nodes=row[8],
            completed_nodes=row[9]
        )
    
    def load_node_executions(self, execution_id: str) -> List[NodeExecutionRecord]:
        """Load all node execution records for a workflow."""
        cursor = self.conn.cursor()
        
        cursor.execute("""
            SELECT execution_id, node_id, status, input_data, output_data, error,
                   start_time, end_time, retry_count
            FROM node_executions
            WHERE execution_id = ?
            ORDER BY id ASC
        """, (execution_id,))
        
        records = []
        for row in cursor.fetchall():
            records.append(NodeExecutionRecord(
                execution_id=row[0],
                node_id=row[1],
                status=row[2],
                input_data=row[3],
                output_data=row[4],
                error=row[5],
                start_time=row[6],
                end_time=row[7],
                retry_count=row[8]
            ))
        
        return records
    
    def get_completed_nodes(self, execution_id: str) -> List[str]:
        """Get list of completed node IDs."""
        cursor = self.conn.cursor()
        
        cursor.execute("""
            SELECT node_id FROM node_executions
            WHERE execution_id = ? AND status = ?
        """, (execution_id, NodeStatus.COMPLETED.value))
        
        return [row[0] for row in cursor.fetchall()]

class DurableWorkflowEngine:
    """Workflow engine with state persistence and recovery."""
    
    def __init__(self, state_store: StateStore):
        self.state_store = state_store
    
    def start_workflow(
        self,
        workflow_def: 'WorkflowDefinition',
        workflow_input: Dict[str, Any]
    ) -> str:
        """Start new workflow execution."""
        
        execution_id = f"exec_{int(time.time() * 1000)}"
        
        # Create workflow execution record
        record = WorkflowExecutionRecord(
            execution_id=execution_id,
            workflow_id=workflow_def.name,
            workflow_name=workflow_def.name,
            status=WorkflowStatus.RUNNING.value,
            current_node_id=workflow_def.start_node,
            workflow_variables=json.dumps({
                **workflow_def.variables,
                "input": workflow_input
            }),
            total_nodes=len(workflow_def.nodes),
            completed_nodes=0
        )
        
        self.state_store.save_workflow_execution(record)
        
        print(f"🚀 Started workflow: {execution_id}")
        print(f"   Workflow: {workflow_def.name}")
        print(f"   Total nodes: {len(workflow_def.nodes)}\n")
        
        # Execute workflow
        self._execute_workflow(execution_id, workflow_def)
        
        return execution_id
    
    def resume_workflow(self, execution_id: str, workflow_def: 'WorkflowDefinition'):
        """Resume workflow from checkpoint."""
        
        print(f"🔄 Resuming workflow: {execution_id}")
        
        # Load execution state
        execution_record = self.state_store.load_workflow_execution(execution_id)
        if not execution_record:
            print(f"❌ Execution {execution_id} not found")
            return
        
        # Load completed nodes
        completed_nodes = self.state_store.get_completed_nodes(execution_id)
        
        print(f"   Status: {execution_record.status}")
        print(f"   Completed nodes: {len(completed_nodes)}/{execution_record.total_nodes}")
        print(f"   Resuming from: {execution_record.current_node_id}\n")
        
        # Continue execution
        self._execute_workflow(execution_id, workflow_def, completed_nodes)
    
    def _execute_workflow(
        self,
        execution_id: str,
        workflow_def: 'WorkflowDefinition',
        completed_nodes: List[str] = None
    ):
        """Execute workflow (with checkpoint support)."""
        
        if completed_nodes is None:
            completed_nodes = []
        
        completed_set = set(completed_nodes)
        
        # Simple sequential execution (for demo)
        for node in workflow_def.nodes:
            # Skip already completed nodes
            if node.id in completed_set:
                print(f"⏭️  Skipping {node.id} (already completed)")
                continue
            
            print(f"🔧 Executing node: {node.id}")
            
            # Update current node
            execution_record = self.state_store.load_workflow_execution(execution_id)
            execution_record.current_node_id = node.id
            self.state_store.save_workflow_execution(execution_record)
            
            # Execute node
            success = self._execute_node(execution_id, node)
            
            if success:
                print(f"   ✅ {node.id} completed")
                
                # Checkpoint: Save node completion
                execution_record.completed_nodes += 1
                self.state_store.save_workflow_execution(execution_record)
                
                print(f"   💾 Checkpoint saved ({execution_record.completed_nodes}/{execution_record.total_nodes})\n")
            else:
                print(f"   ❌ {node.id} failed\n")
                
                # Mark workflow as failed
                execution_record.status = WorkflowStatus.FAILED.value
                execution_record.end_time = time.time()
                self.state_store.save_workflow_execution(execution_record)
                return
        
        # Mark workflow as completed
        execution_record = self.state_store.load_workflow_execution(execution_id)
        execution_record.status = WorkflowStatus.COMPLETED.value
        execution_record.end_time = time.time()
        self.state_store.save_workflow_execution(execution_record)
        
        print(f"✅ Workflow completed: {execution_id}")
        print(f"   Duration: {execution_record.end_time - execution_record.start_time:.2f}s\n")
    
    def _execute_node(self, execution_id: str, node: 'WorkflowNode') -> bool:
        """Execute single node with state persistence."""
        
        # Create node execution record
        node_record = NodeExecutionRecord(
            execution_id=execution_id,
            node_id=node.id,
            status=NodeStatus.RUNNING.value,
            input_data=json.dumps(node.config),
            output_data="",
            start_time=time.time()
        )
        
        self.state_store.save_node_execution(node_record)
        
        try:
            # Simulate node execution
            time.sleep(0.1)
            output = {"result": f"Output from {node.id}"}
            
            # Idempotency check (example)
            # In production: Check if operation already executed via unique operation_id
            
            # Update node record with output
            node_record.status = NodeStatus.COMPLETED.value
            node_record.output_data = json.dumps(output)
            node_record.end_time = time.time()
            
            self.state_store.save_node_execution(node_record)
            
            return True
        
        except Exception as e:
            # Mark node as failed
            node_record.status = NodeStatus.FAILED.value
            node_record.error = str(e)
            node_record.end_time = time.time()
            
            self.state_store.save_node_execution(node_record)
            
            return False


# Demo
if __name__ == "__main__":
    # Setup
    state_store = StateStore(":memory:")
    engine = DurableWorkflowEngine(state_store)
    
    # Create workflow
    from dataclasses import dataclass as wf_dataclass
    from typing import List, Dict, Any
    from dataclasses import field as wf_field
    from enum import Enum as WFEnum
    
    class NodeType(WFEnum):
        TOOL_CALL = "tool_call"
        LLM_CALL = "llm_call"
    
    @wf_dataclass
    class WorkflowNode:
        id: str
        type: NodeType
        name: str
        config: Dict
        next_nodes: List[str] = wf_field(default_factory=list)
    
    @wf_dataclass
    class WorkflowDefinition:
        name: str
        version: str
        description: str
        variables: Dict = wf_field(default_factory=dict)
        nodes: List[WorkflowNode] = wf_field(default_factory=list)
        start_node: str = ""
    
    workflow = WorkflowDefinition(
        name="invoice_processing",
        version="1.0",
        description="Process invoice with checkpoints",
        start_node="fetch_invoice"
    )
    
    workflow.nodes = [
        WorkflowNode("fetch_invoice", NodeType.TOOL_CALL, "Fetch Invoice", {"tool": "get_invoice"}),
        WorkflowNode("validate", NodeType.LLM_CALL, "Validate", {"prompt": "Check invoice"}),
        WorkflowNode("approve", NodeType.TOOL_CALL, "Approve", {"tool": "approve_invoice"}),
        WorkflowNode("notify", NodeType.TOOL_CALL, "Notify", {"tool": "send_email"}),
    ]
    
    print("="*60)
    print("SCENARIO 1: Normal Execution")
    print("="*60 + "\n")
    
    execution_id = engine.start_workflow(workflow, {"invoice_id": "INV-123"})
    
    time.sleep(1)
    
    print("="*60)
    print("SCENARIO 2: Recovery After Failure")
    print("="*60 + "\n")
    
    # Simulate partial execution
    execution_id2 = f"exec_{int(time.time() * 1000)}"
    record2 = WorkflowExecutionRecord(
        execution_id=execution_id2,
        workflow_id="invoice_processing",
        workflow_name="invoice_processing",
        status=WorkflowStatus.RUNNING.value,
        current_node_id="approve",
        workflow_variables=json.dumps({"input": {"invoice_id": "INV-456"}}),
        total_nodes=4,
        completed_nodes=2
    )
    state_store.save_workflow_execution(record2)
    
    # Save completed nodes
    state_store.save_node_execution(NodeExecutionRecord(
        execution_id=execution_id2,
        node_id="fetch_invoice",
        status=NodeStatus.COMPLETED.value,
        input_data="{}",
        output_data='{"invoice": "data"}',
        start_time=time.time() - 10,
        end_time=time.time() - 9
    ))
    
    state_store.save_node_execution(NodeExecutionRecord(
        execution_id=execution_id2,
        node_id="validate",
        status=NodeStatus.COMPLETED.value,
        input_data="{}",
        output_data='{"valid": true}',
        start_time=time.time() - 8,
        end_time=time.time() - 7
    ))
    
    print(f"💥 Simulating system crash during execution {execution_id2}...")
    print(f"   2 nodes completed before crash\n")
    
    time.sleep(1)
    
    print("🔄 System restarted, recovering workflow...\n")
    
    # Resume workflow
    engine.resume_workflow(execution_id2, workflow)
    
    print("="*60)
    print("AUDIT TRAIL")
    print("="*60 + "\n")
    
    # Show audit trail
    for exec_id in [execution_id, execution_id2]:
        exec_record = state_store.load_workflow_execution(exec_id)
        node_records = state_store.load_node_executions(exec_id)
        
        print(f"Execution: {exec_id}")
        print(f"  Status: {exec_record.status}")
        print(f"  Completed: {exec_record.completed_nodes}/{exec_record.total_nodes}")
        print(f"  Nodes:")
        
        for node in node_records:
            duration = (node.end_time - node.start_time) * 1000 if node.end_time and node.start_time else 0
            print(f"    - {node.node_id}: {node.status} ({duration:.0f}ms)")
        
        print()
```

### 📊 Architecture Flow

**State Persistence Architecture:**
```
┌─────────────────────────────────────────────────┐
│         Workflow Engine (Stateless)             │
├─────────────────────────────────────────────────┤
│                                                 │
│  Execute Node                                   │
│    ↓                                            │
│  1. Load execution context from DB              │
│  2. Execute node logic                          │
│  3. Save node output to DB (checkpoint)         │
│  4. Update workflow state (current_node)        │
│    ↓                                            │
│  Next Node or Complete                          │
│                                                 │
└─────────────────────────────────────────────────┘
         ↓                           ↑
         ↓ Write                 Read ↑
         ↓                           ↑
┌─────────────────────────────────────────────────┐
│            State Store (PostgreSQL)             │
├─────────────────────────────────────────────────┤
│                                                 │
│  workflow_executions                            │
│  ├─ execution_id (PK)                           │
│  ├─ status (running/paused/completed/failed)    │
│  ├─ current_node_id                             │
│  ├─ workflow_variables (JSON)                   │
│  └─ completed_nodes (count)                     │
│                                                 │
│  node_executions                                │
│  ├─ execution_id (FK)                           │
│  ├─ node_id                                     │
│  ├─ status                                      │
│  ├─ input_data (JSON)                           │
│  ├─ output_data (JSON)                          │
│  ├─ start_time, end_time                        │
│  └─ retry_count                                 │
│                                                 │
└─────────────────────────────────────────────────┘

Recovery Flow:
1. System restarts after crash
2. Query: SELECT * FROM workflow_executions WHERE status IN ('running', 'paused')
3. For each execution:
   - Load workflow definition
   - Load completed node IDs
   - Identify next node to execute
   - Resume execution (skip completed nodes)
```

### ⚖️ Tradeoffs

**State Storage Strategies:**

| Strategy | Pros | Cons | Use Case |
|----------|------|------|----------|
| **In-Memory Only** | Fast, simple | Lost on crash | Short-lived workflows (<1min) |
| **Checkpoint Every Node** | Fine-grained recovery | High DB load | Critical workflows (Fusion AI) |
| **Checkpoint Periodic** | Balanced | Lose some progress | Long workflows with cheap nodes |
| **Event Sourcing** | Full audit trail, time travel | Complex, storage-heavy | Compliance-critical (financial) |

**Oracle Fusion AI Choice:**
- **Checkpoint every node** (durability over performance)
- **PostgreSQL** (ACID guarantees)
- **Immutable audit trail** (compliance)

### 🚨 Production Challenges

1. **Database Bottleneck**: High-frequency checkpoints overwhelm DB
   - **Solution**: Batch writes (multiple nodes in single transaction)
   - **Optimization**: Write to Redis cache, async flush to PostgreSQL
   - **Monitoring**: Track checkpoint latency, alert if >100ms

2. **Stale State**: Workflow crashes, state partially written
   - **Solution**: Database transactions (atomic checkpoint)
   - **Pattern**: `BEGIN TRANSACTION → Update workflow → Update node → COMMIT`
   - **Rollback**: If node execution fails, rollback entire transaction

3. **Resume Race Condition**: Multiple workers try to resume same workflow
   - **Solution**: Optimistic locking (version number in workflow_executions)
   - **Implementation**: `UPDATE workflow_executions SET status='running', version=version+1 WHERE execution_id=? AND version=?`
   - **Result**: Only one worker succeeds, others detect conflict and abort

### 💡 Interview-Relevant Insights

**Q: "How do you design workflow state persistence for long-running workflows (days/weeks)?"**

**A:** **Multi-tier state management**:

1. **Hot State (In-Memory)**:
   - Currently executing workflows
   - Kept in workflow engine process memory
   - Fast access for active execution

2. **Warm State (Cache)**:
   - Recently completed/paused workflows
   - Redis cache with TTL (24h)
   - Quick resume without DB hit

3. **Cold State (Database)**:
   - All workflows (active + historical)
   - PostgreSQL with indexes on execution_id, status
   - Durable, queryable audit trail

4. **Archive State (Object Storage)**:
   - Old completed workflows (>90 days)
   - S3/blob storage with compression
   - Cost-effective long-term retention

**Workflow lifecycle**:
- **Active**: Hot (memory) + Cold (DB)
- **Paused**: Evict from memory, persist to DB
- **Resume**: Load from DB to memory
- **Complete**: Archive after N days

**Oracle Fusion AI pattern**: Hot + Cold (no separate cache layer mentioned, likely uses DB for all persistent state).

**Q: "How do you ensure idempotency in workflow nodes?"**

**A:** **Idempotency patterns**:

1. **Unique Operation IDs**:
   - Include in every external API call: `operation_id = f"{execution_id}_{node_id}"`
   - External system checks: "Have I processed this operation_id before?"
   - If yes: Return cached result, don't re-execute

2. **Check-Before-Act**:
   ```python
   if not already_processed(execution_id, node_id):
       result = execute_operation()
       mark_processed(execution_id, node_id, result)
   else:
       result = get_cached_result(execution_id, node_id)
   ```

3. **Upsert Pattern**:
   - Instead of: `INSERT INTO invoices ...` (fails on duplicate)
   - Use: `INSERT INTO invoices ... ON CONFLICT (id) DO UPDATE`
   - Safe to re-execute

4. **Immutable Operations**:
   - Append-only logs (never delete/modify)
   - Create new records with timestamp
   - Safe to call multiple times

**Production example** (Business Object CREATE node):
```python
def create_business_object(execution_id, node_id, data):
    operation_id = f"{execution_id}_{node_id}"
    
    # Check if already created
    existing = query_by_operation_id(operation_id)
    if existing:
        return existing  # Idempotent return
    
    # Create with operation_id
    obj = fusion_api.create(data, operation_id=operation_id)
    return obj
```

**Fusion AI implementation**: Business Object Tool likely uses operation IDs or checks for existing records before creating.

---

## Day 5: Production Workflow Patterns

### 📚 Core Concepts

**Enterprise Workflow Patterns:**

**1. Long-Running Workflows**
- **Duration**: Hours, days, or weeks
- **Characteristics**: Human approvals, external system dependencies, batch processing
- **Challenges**: State persistence, resource management, failure recovery
- **Examples**: RFQ negotiations (7 days), employee onboarding (30 days), contract renewals (90 days)

**2. Scheduled Workflows**
- **Trigger**: Cron expressions, time-based
- **Patterns**: Daily reports, weekly aggregations, monthly close processes
- **Implementation**: Workflow scheduler service, cron job, event scheduler
- **Examples**: Daily invoice reconciliation, weekly compliance reports, monthly payroll

**3. Conditional Branching**
- **Logic**: IF/ELSE, switch/case, guard clauses
- **Dynamic Routing**: Route based on data (amount, status, risk level)
- **Parallel Branches**: Multiple paths execute simultaneously
- **Join Patterns**: Wait for all branches (AND) or first branch (OR)

**4. Sub-Workflow Composition**
- **Modularity**: Reusable workflow components
- **Nesting**: Parent workflow calls child workflows
- **Scoping**: Variables isolated or shared
- **Error Propagation**: Child failure can fail parent or be handled

**5. Error Handling Patterns**
- **Retry**: Exponential backoff for transient failures
- **Fallback**: Alternative path if primary fails
- **Compensation**: Undo completed steps (saga pattern)
- **Dead Letter Queue**: Failed workflows for manual review

### 🎯 Why It Matters

**Oracle Fusion AI Production Patterns:**

**1. Autonomous Sourcing** (Long-Running + Conditional):
```
Duration: 5-10 days
Nodes: 15+
Branches: 3 (Direct Buy vs RFQ vs Auction)
Approvals: 2 (Manager + Procurement)
```

**2. Daily Invoice Processing** (Scheduled):
```
Trigger: Cron (daily at 2 AM)
Nodes: 8 (Fetch → Validate → Match PO → Approve → Create Payment)
Volume: 1000s invoices/day
```

**3. Employee Onboarding** (Sub-Workflows):
```
Parent: Onboarding Orchestrator
Children:
  - IT Access Provisioning (Workflow)
  - Benefits Enrollment (Workflow)
  - Training Assignment (Workflow)
  - Equipment Request (Workflow)
```

**4. Expense Report Processing** (Conditional Branching):
```
Branches:
  - < $100: Auto-approve
  - $100-$1000: Manager approval
  - > $1000: Finance approval
  - Policy violation: Auto-reject + notification
```

### 🏢 Enterprise Use Case

**Fusion AI Contract Renewal Workflow** (Complex Production Pattern):

```python
Workflow: Contract Renewal Orchestration
Duration: 90 days before contract expiration
Trigger: Scheduled (daily check for contracts expiring in 90 days)

Node 1: Fetch Expiring Contracts (Business Object Query)
  Query: "status=active AND expiration_date = today + 90 days"
  Output: List of contract IDs

Node 2: For Each Contract (Loop)
  ↓
  Sub-Workflow: Process Single Contract
  
  Node 2.1: Fetch Contract Details
  Node 2.2: Analyze Contract Performance (LLM)
    - Review spend history
    - Check compliance violations
    - Assess vendor performance
    Output: {recommendation: "renew"/"renegotiate"/"terminate"}
  
  Node 2.3: Conditional Branch on Recommendation
    ├─ "renew" → Node 2.4: Auto-Renew (if < $50K)
    │              Node 2.5: Request Approval (if >= $50K)
    │
    ├─ "renegotiate" → Node 2.6: Start RFQ Workflow (sub-workflow)
    │                   - Send RFQ to 3 suppliers
    │                   - Wait for bids (7 days)
    │                   - Select best bid
    │                   - Create new contract
    │
    └─ "terminate" → Node 2.7: Send Termination Notice
                      Node 2.8: Deactivate Supplier Access

Node 3: Aggregate Results (After all contracts processed)
  Output: {renewed: 45, renegotiated: 12, terminated: 3}

Node 4: Send Summary Report (Email to procurement team)

Characteristics:
- Duration: 90 days (long-running)
- Scheduled: Daily trigger
- Conditional: 3 branches based on recommendation
- Sub-workflows: RFQ process (nested)
- Loop: Process each contract
- Parallel: Multiple contracts can process simultaneously
- Checkpoints: After each contract completed
```

### 🔧 Hands-On Exercise

**Build production workflow patterns: scheduled, conditional, sub-workflow composition:**

```python
from typing import Dict, List, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import time
from datetime import datetime, timedelta
import threading

class TriggerType(Enum):
    """Workflow trigger types."""
    MANUAL = "manual"
    SCHEDULED = "scheduled"
    EVENT = "event"

@dataclass
class CronSchedule:
    """Cron-like schedule definition."""
    minute: str = "*"  # 0-59 or *
    hour: str = "*"    # 0-23 or *
    day: str = "*"     # 1-31 or *
    month: str = "*"   # 1-12 or *
    weekday: str = "*" # 0-6 (0=Sunday) or *
    
    def should_run_now(self) -> bool:
        """Check if workflow should run at current time (simplified)."""
        now = datetime.now()
        
        # Simple check (production would use proper cron parsing)
        if self.hour != "*" and int(self.hour) != now.hour:
            return False
        if self.minute != "*" and int(self.minute) != now.minute:
            return False
        
        return True

@dataclass
class WorkflowTrigger:
    """Workflow trigger configuration."""
    type: TriggerType
    schedule: Optional[CronSchedule] = None
    event_type: Optional[str] = None

@dataclass
class ConditionalBranch:
    """Conditional branch definition."""
    condition: str  # Expression to evaluate
    target_node: str  # Node ID to jump to

@dataclass
class SubWorkflowCall:
    """Sub-workflow invocation."""
    workflow_name: str
    input_mapping: Dict[str, str]  # Parent variables → Child input
    output_mapping: Dict[str, str]  # Child output → Parent variables

class WorkflowScheduler:
    """Schedule and trigger workflows based on cron expressions."""
    
    def __init__(self):
        self.scheduled_workflows: Dict[str, tuple] = {}  # workflow_id → (workflow_def, schedule)
        self.running = False
        self.check_interval = 30.0  # Check every 30 seconds
    
    def register_scheduled_workflow(
        self,
        workflow_def: 'WorkflowDefinition',
        schedule: CronSchedule
    ):
        """Register workflow for scheduled execution."""
        self.scheduled_workflows[workflow_def.name] = (workflow_def, schedule)
        print(f"📅 Registered scheduled workflow: {workflow_def.name}")
        print(f"   Schedule: {schedule.hour}:{schedule.minute} (hour:minute)")
    
    def start(self):
        """Start scheduler thread."""
        self.running = True
        thread = threading.Thread(target=self._scheduler_loop, daemon=True)
        thread.start()
        print("🕐 Workflow scheduler started")
    
    def stop(self):
        """Stop scheduler."""
        self.running = False
    
    def _scheduler_loop(self):
        """Main scheduler loop."""
        while self.running:
            now = datetime.now()
            
            for workflow_name, (workflow_def, schedule) in self.scheduled_workflows.items():
                if schedule.should_run_now():
                    print(f"\n⏰ Triggering scheduled workflow: {workflow_name}")
                    print(f"   Time: {now.strftime('%Y-%m-%d %H:%M:%S')}")
                    
                    # Execute workflow (simplified - production would use queue)
                    self._execute_workflow(workflow_def)
            
            time.sleep(self.check_interval)
    
    def _execute_workflow(self, workflow_def: 'WorkflowDefinition'):
        """Execute workflow (mock)."""
        print(f"   🚀 Executing {workflow_def.name}...")
        time.sleep(0.5)
        print(f"   ✅ {workflow_def.name} completed\n")

class ConditionalRouter:
    """Handle conditional branching in workflows."""
    
    def evaluate_condition(
        self,
        condition: str,
        context: Dict[str, Any]
    ) -> bool:
        """Evaluate condition expression (simplified)."""
        # Production would use safe eval or expression parser
        # For demo, simple string matching
        
        if "amount < 1000" in condition:
            amount = context.get("amount", 0)
            return amount < 1000
        elif "amount >= 1000 and amount < 5000" in condition:
            amount = context.get("amount", 0)
            return 1000 <= amount < 5000
        elif "amount >= 5000" in condition:
            amount = context.get("amount", 0)
            return amount >= 5000
        elif "status == 'approved'" in condition:
            return context.get("status") == "approved"
        else:
            return True
    
    def route(
        self,
        branches: List[ConditionalBranch],
        context: Dict[str, Any]
    ) -> Optional[str]:
        """Determine which branch to take."""
        for branch in branches:
            if self.evaluate_condition(branch.condition, context):
                print(f"   🔀 Condition matched: {branch.condition}")
                print(f"   → Routing to: {branch.target_node}")
                return branch.target_node
        
        return None  # No branch matched

class SubWorkflowExecutor:
    """Execute sub-workflows (nested workflow calls)."""
    
    def __init__(self, workflow_registry: Dict[str, 'WorkflowDefinition']):
        self.workflow_registry = workflow_registry
    
    def call_sub_workflow(
        self,
        sub_workflow_call: SubWorkflowCall,
        parent_context: Dict[str, Any]
    ) -> Dict[str, Any]:
        """Execute sub-workflow and return output."""
        
        workflow_def = self.workflow_registry.get(sub_workflow_call.workflow_name)
        if not workflow_def:
            raise ValueError(f"Sub-workflow '{sub_workflow_call.workflow_name}' not found")
        
        print(f"   📦 Calling sub-workflow: {sub_workflow_call.workflow_name}")
        
        # Map parent context to child input
        child_input = {}
        for parent_var, child_param in sub_workflow_call.input_mapping.items():
            child_input[child_param] = parent_context.get(parent_var)
        
        print(f"      Input: {child_input}")
        
        # Execute sub-workflow (simplified)
        time.sleep(0.2)
        child_output = {
            "status": "completed",
            "result": f"Output from {sub_workflow_call.workflow_name}"
        }
        
        print(f"      Output: {child_output}")
        
        # Map child output to parent context
        for child_var, parent_var in sub_workflow_call.output_mapping.items():
            parent_context[parent_var] = child_output.get(child_var)
        
        return child_output

# Demo: Production Workflow Patterns
if __name__ == "__main__":
    from dataclasses import dataclass as prod_dataclass
    from dataclasses import field as prod_field
    from enum import Enum as ProdEnum
    
    class NodeType(ProdEnum):
        TOOL_CALL = "tool_call"
        CONDITIONAL = "conditional"
        SUB_WORKFLOW = "sub_workflow"
        LLM_CALL = "llm_call"
    
    @prod_dataclass
    class WorkflowNode:
        id: str
        type: NodeType
        name: str
        config: Dict
        next_nodes: List[str] = prod_field(default_factory=list)
    
    @prod_dataclass
    class WorkflowDefinition:
        name: str
        version: str
        description: str
        trigger: WorkflowTrigger = None
        variables: Dict = prod_field(default_factory=dict)
        nodes: List[WorkflowNode] = prod_field(default_factory=list)
        start_node: str = ""
    
    print("="*60)
    print("PATTERN 1: Scheduled Workflow")
    print("="*60 + "\n")
    
    # Daily invoice processing workflow
    invoice_workflow = WorkflowDefinition(
        name="daily_invoice_processing",
        version="1.0",
        description="Process invoices daily at 2 AM",
        trigger=WorkflowTrigger(
            type=TriggerType.SCHEDULED,
            schedule=CronSchedule(hour="2", minute="0")
        ),
        start_node="fetch_invoices"
    )
    
    invoice_workflow.nodes = [
        WorkflowNode("fetch_invoices", NodeType.TOOL_CALL, "Fetch Invoices", {"query": "status=pending"}),
        WorkflowNode("validate", NodeType.LLM_CALL, "Validate", {"prompt": "Check compliance"}),
        WorkflowNode("approve", NodeType.TOOL_CALL, "Approve", {"action": "approve"}),
    ]
    
    scheduler = WorkflowScheduler()
    scheduler.register_scheduled_workflow(
        invoice_workflow,
        CronSchedule(hour="2", minute="0")
    )
    
    # Demo: Manually trigger (simulating 2 AM)
    print("Simulating scheduled trigger at 2:00 AM...\n")
    scheduler._execute_workflow(invoice_workflow)
    
    time.sleep(1)
    
    print("="*60)
    print("PATTERN 2: Conditional Branching")
    print("="*60 + "\n")
    
    router = ConditionalRouter()
    
    # Expense approval workflow
    branches = [
        ConditionalBranch(condition="amount < 1000", target_node="auto_approve"),
        ConditionalBranch(condition="amount >= 1000 and amount < 5000", target_node="manager_approval"),
        ConditionalBranch(condition="amount >= 5000", target_node="finance_approval"),
    ]
    
    test_cases = [
        {"amount": 500, "expected": "auto_approve"},
        {"amount": 2500, "expected": "manager_approval"},
        {"amount": 7500, "expected": "finance_approval"},
    ]
    
    for test in test_cases:
        print(f"Expense Amount: ${test['amount']}")
        target = router.route(branches, test)
        print(f"   Expected: {test['expected']}, Got: {target}")
        assert target == test['expected'], "Routing mismatch!"
        print()
    
    print("="*60)
    print("PATTERN 3: Sub-Workflow Composition")
    print("="*60 + "\n")
    
    # Define sub-workflows
    rfq_workflow = WorkflowDefinition(
        name="rfq_process",
        version="1.0",
        description="RFQ negotiation sub-workflow",
        start_node="create_rfq"
    )
    
    approval_workflow = WorkflowDefinition(
        name="approval_process",
        version="1.0",
        description="Approval sub-workflow",
        start_node="request_approval"
    )
    
    workflow_registry = {
        "rfq_process": rfq_workflow,
        "approval_process": approval_workflow
    }
    
    sub_executor = SubWorkflowExecutor(workflow_registry)
    
    # Parent workflow calls sub-workflow
    print("Parent Workflow: Contract Renewal")
    parent_context = {
        "contract_id": "CONT-12345",
        "contract_amount": 50000,
        "vendor_id": "VEN-001"
    }
    
    sub_call = SubWorkflowCall(
        workflow_name="rfq_process",
        input_mapping={
            "contract_id": "requisition_id",
            "contract_amount": "amount",
            "vendor_id": "supplier_id"
        },
        output_mapping={
            "status": "rfq_status",
            "result": "rfq_result"
        }
    )
    
    output = sub_executor.call_sub_workflow(sub_call, parent_context)
    
    print(f"\n   Parent context updated:")
    print(f"      rfq_status: {parent_context.get('rfq_status')}")
    print(f"      rfq_result: {parent_context.get('rfq_result')}")
    
    print("\n" + "="*60)
    print("PATTERN 4: Long-Running Workflow")
    print("="*60 + "\n")
    
    print("Contract Renewal Workflow (90-day process):")
    print("  Day 1: Analyze contract performance")
    print("  Day 2-8: RFQ process (if renegotiate)")
    print("  Day 9-10: Approval process")
    print("  Day 11: Finalize renewal")
    print("\nCharacteristics:")
    print("  - Duration: 90 days")
    print("  - Checkpoints: After each day")
    print("  - Human approvals: 2")
    print("  - Sub-workflows: 2 (RFQ, Approval)")
    print("  - Conditional branches: 3 (renew/renegotiate/terminate)")
    
    print("\n" + "="*60)
    print("SUMMARY: Production Patterns")
    print("="*60)
    print("\n✅ Scheduled Workflows: Cron-based triggers")
    print("✅ Conditional Branching: Dynamic routing based on data")
    print("✅ Sub-Workflow Composition: Modular, reusable components")
    print("✅ Long-Running Workflows: State persistence, human approvals")
```

### 📊 Architecture Flow

**Production Workflow Architecture:**
```
┌──────────────────────────────────────────────────────────┐
│            Workflow Orchestration Platform               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. Workflow Scheduler                                   │
│     ├─ Cron job runner (every minute)                    │
│     ├─ Check scheduled workflows                         │
│     ├─ Trigger execution (push to queue)                 │
│     └─ Track last run time                               │
│                                                          │
│  2. Workflow Execution Engine                            │
│     ├─ Load workflow definition                          │
│     ├─ Execute nodes (DAG traversal)                     │
│     ├─ Handle conditional branching                      │
│     ├─ Call sub-workflows                                │
│     ├─ Checkpoint state after each node                  │
│     └─ Resume from checkpoint on failure                 │
│                                                          │
│  3. Sub-Workflow Registry                                │
│     ├─ Store reusable workflow templates                 │
│     ├─ Version management                                │
│     └─ Access control (who can call which workflows)     │
│                                                          │
│  4. Approval Gateway                                     │
│     ├─ Create approval requests                          │
│     ├─ Send notifications                                │
│     ├─ Wait for decision                                 │
│     └─ Resume workflow on decision                       │
│                                                          │
│  5. State Store (PostgreSQL)                             │
│     ├─ Workflow executions                               │
│     ├─ Node executions                                   │
│     ├─ Approval requests                                 │
│     └─ Audit trail                                       │
│                                                          │
└──────────────────────────────────────────────────────────┘

Multi-Level Workflow Execution:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Parent Workflow: Contract Renewal
  │
  ├─ Node 1: Fetch contract
  │
  ├─ Node 2: Analyze (LLM)
  │
  ├─ Node 3: Conditional Branch
  │    ├─ Branch A: Auto-renew → Node 4
  │    ├─ Branch B: RFQ → Sub-Workflow 1 ───┐
  │    └─ Branch C: Terminate → Node 7       │
  │                                          │
  │                              Sub-Workflow 1 (RFQ)
  │                                ├─ Node 1: Create RFQ
  │                                ├─ Node 2: Send to suppliers
  │                                ├─ Node 3: Wait for bids (7 days)
  │                                ├─ Node 4: Select winner
  │                                └─ Return to parent
  │                                          │
  ├─ Node 5: Request approval ──> Sub-Workflow 2 (Approval)
  │                                ├─ Node 1: Create request
  │                                ├─ Node 2: Notify approver
  │                                ├─ Node 3: Wait (48h timeout)
  │                                └─ Return to parent
  │                                          │
  └─ Node 6: Finalize renewal ◄─────────────┘
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### ⚖️ Tradeoffs

**Workflow Pattern Trade-offs:**

| Pattern | Pros | Cons | When to Use |
|---------|------|------|-------------|
| **Monolithic Workflow** | Simple, atomic | Hard to reuse, inflexible | Simple linear processes |
| **Sub-Workflow Composition** | Modular, reusable, testable | More complex orchestration | Complex processes with shared sub-steps |
| **Inline Conditional** | Fast, no overhead | Duplicated logic across workflows | Simple branching (< 3 branches) |
| **Dynamic Routing** | Flexible, data-driven | Harder to debug, visualize | Complex decision trees |
| **Scheduled (Cron)** | Predictable, reliable | Fixed schedule (not reactive) | Batch processing, reports |
| **Event-Driven** | Reactive, scalable | Complex state management | Real-time processing |

**Oracle Fusion AI Design:**
- **Sub-workflows**: Used for modular components (approval, RFQ, notification)
- **Conditional branching**: Extensive use in Workflow Agents
- **Scheduled**: Supported via external schedulers (Fusion Apps scheduler)
- **Event-driven**: Primary trigger mechanism (business object events)

### 🚨 Production Challenges

1. **Sub-Workflow Version Conflicts**: Parent calls outdated sub-workflow version
   - **Solution**: Semantic versioning (parent specifies version: "approval_process:v1.2")
   - **Compatibility**: Maintain backward compatibility for N-1 versions
   - **Migration**: Blue-green deployment for sub-workflow updates

2. **Conditional Logic Sprawl**: Too many branches, hard to maintain
   - **Solution**: Decision tables (externalize conditions to configuration)
   - **Pattern**: Use LLM to make routing decisions dynamically
   - **Refactoring**: Extract complex conditions into separate decision service

3. **Scheduled Workflow Overlap**: Long-running workflow still executing when next schedule fires
   - **Solution**: Skip if already running (check execution_id in database)
   - **Implementation**: Distributed lock (Redis) before starting execution
   - **Monitoring**: Alert if workflow consistently misses schedule

### 💡 Interview-Relevant Insights

**Q: "How would you design a workflow system that supports both scheduled and event-driven triggers?"**

**A:** **Unified trigger abstraction**:

1. **Trigger Registry**:
   ```python
   workflow_triggers = {
       "daily_invoice_processing": [
           ScheduledTrigger(cron="0 2 * * *"),  # Daily at 2 AM
           EventTrigger(event_type="invoice.uploaded")  # Also on upload
       ],
       "contract_renewal": [
           ScheduledTrigger(cron="0 6 * * *"),  # Daily check
       ]
   }
   ```

2. **Trigger Evaluation**:
   - **Scheduler**: Polls cron triggers every minute, pushes to execution queue
   - **Event Listener**: Subscribes to event bus, pushes matching events to queue
   - **Execution Queue**: Unified queue (Kafka/Redis) for all triggers

3. **Deduplication**:
   - Include trigger source in execution metadata
   - For same workflow: Allow multiple executions (different contexts)
   - For idempotent workflows: Deduplicate by unique key (e.g., invoice_id)

4. **Oracle Fusion AI Pattern**:
   - **Primary**: Event-driven (Fusion Apps business object events)
   - **Secondary**: Scheduled (via Fusion Apps scheduler integration)
   - **Hybrid**: Daily check for missed events (reconciliation)

**Q: "How do you handle sub-workflow failures in a parent workflow?"**

**A:** **Failure propagation strategies**:

1. **Fail-Fast** (default):
   - Sub-workflow fails → Parent workflow fails immediately
   - Use for: Critical sub-workflows (payment processing)
   - **Implementation**: Raise exception, parent catches and fails

2. **Retry Sub-Workflow**:
   - Sub-workflow fails → Retry up to N times
   - Use for: Transient failures (network errors)
   - **Implementation**: Exponential backoff retry loop

3. **Fallback Path**:
   - Sub-workflow fails → Execute alternative workflow
   - Use for: Non-critical with alternatives (notification via email OR Slack)
   - **Implementation**: Conditional node with on_error branch

4. **Compensating Actions** (Saga Pattern):
   - Sub-workflow fails → Undo previous sub-workflows
   - Use for: Distributed transactions (booking + payment)
   - **Implementation**: Each sub-workflow has rollback definition

5. **Partial Success**:
   - Sub-workflow fails → Log error, continue parent
   - Use for: Best-effort operations (send notifications to multiple users)
   - **Implementation**: Try-catch, log error, continue

**Production example**:
```python
try:
    rfq_result = call_sub_workflow("rfq_process")
except SubWorkflowError as e:
    if e.retries_exhausted:
        # Fallback: Direct negotiation instead of RFQ
        rfq_result = call_sub_workflow("direct_negotiation")
    else:
        # Critical failure: Fail parent
        raise WorkflowFailureError(f"RFQ process failed: {e}")
```

**Fusion AI approach**: Sub-workflow failures typically fail parent (fail-fast), with retry configuration per node.

---

## Week 9 Summary

### Key Learnings

**Day 1: Workflow DSL**
- Declarative YAML/JSON for non-technical users
- Node types: Variables, Conditionals, LLM, Business Object, Parallel, Approval, Email
- Context expressions for dynamic data access
- DAG structure prevents cycles

**Day 2: Execution Engine**
- Topological sort for dependency ordering
- Bounded parallel execution (resource-efficient)
- State transitions with retry logic
- Error propagation strategies (fail-fast vs fail-soft)

**Day 3: Human Approvals**
- Approval gates pause workflow execution
- Timeout with escalation (multi-level approvals)
- Notification strategies (email, in-app, Slack)
- Async event-driven resumption

**Day 4: State Persistence**
- Checkpoint after each node (fine-grained recovery)
- Database-backed durability (PostgreSQL)
- Idempotent node execution (safe retries)
- Resume from last checkpoint on failure

**Day 5: Production Patterns**
- Long-running workflows (days/weeks) with checkpoints
- Scheduled workflows (cron triggers)
- Conditional branching (dynamic routing)
- Sub-workflow composition (modular, reusable)

### Oracle Fusion AI Mapping

**Workflow Agent Architecture:**
- **DSL**: Visual builder exports to internal JSON format
- **Execution**: Bounded parallel, checkpoint per node
- **Approvals**: Integration with Fusion BPM worklists
- **Persistence**: PostgreSQL state store
- **Patterns**: All 5 patterns used in production workflows

**Real Implementations:**
1. **Autonomous Sourcing**: RFQ negotiation (7 days, 3 branches, 2 approvals)
2. **Invoice Processing**: Daily scheduled, conditional approval routing
3. **Contract Renewal**: 90-day workflow, sub-workflow composition
4. **Employee Onboarding**: Parent + 4 child workflows (parallel execution)

### Interview Readiness

**System Design Questions:**
- "Design a workflow orchestration system for enterprise"
  → DAG execution, state persistence, human approvals, sub-workflows
  
- "How do you ensure long-running workflows are durable?"
  → Checkpoint per node, database state store, idempotent nodes, resume from checkpoint

- "How would you implement human-in-the-loop approvals?"
  → Async event-driven, approval portal, timeout with escalation, notification strategy

**Architecture Questions:**
- "Explain Oracle Fusion AI Workflow Agent architecture"
  → Node types, DAG execution, business object integration, approval patterns, state persistence

- "Difference between Workflow Agent vs Supervisor Agent?"
  → Workflow = deterministic DAG (predefined steps), Supervisor = agentic (LLM-driven planning)

**Production Challenges:**
- "Handle concurrent workflow executions?"
  → Tenant isolation, resource limits (bounded parallelism), database connection pooling

- "Handle sub-workflow version conflicts?"
  → Semantic versioning, backward compatibility, blue-green deployment

---

# Weeks 7-9 Summary

### Phase Achievement: AI Agents & Orchestration Mastery

**Week 7: AI Agents Fundamentals**
- Agent architectures: ReAct, Plan-and-Execute, Reflexion
- Tool calling with OpenAI function calling
- Tool registry with validation and execution
- Agent state management and scratchpad
- LLM-driven reasoning loops

**Week 8: Multi-Agent Systems**
- Coordination patterns: Sequential, concurrent, handoff, supervisor
- Message bus for agent communication
- Supervisor agent pattern (task decomposition + routing)
- Worker agent specialization
- Fusion AI Agent Teams architecture

**Week 9: Workflow Orchestration**
- Workflow DSL (declarative, node-based)
- DAG execution engine (parallel, checkpointed)
- Human-in-the-loop approval gates
- State persistence and recovery
- Production patterns (scheduled, conditional, sub-workflows)

### Oracle Fusion AI Readiness

**Architecture Understanding:**
- ✅ Workflow Agents (deterministic, node-based)
- ✅ Supervisor Agents (agentic, LLM-driven)
- ✅ Agent Teams (specialized workers)
- ✅ Business Object Tool (native Fusion CRUD)
- ✅ Approval integration (BPM worklists)
- ✅ State durability (PostgreSQL)

**Production Patterns:**
- ✅ Long-running workflows (RFQ negotiation)
- ✅ Scheduled workflows (daily invoice processing)
- ✅ Conditional routing (amount-based approval)
- ✅ Sub-workflow composition (modular onboarding)
- ✅ Error handling (retry, fallback, compensation)

**Interview Topics Covered:**
- Agent architecture patterns and tradeoffs
- Tool calling security and validation
- Multi-agent coordination strategies
- Workflow execution engines
- State persistence and recovery
- Human-in-the-loop patterns
- Production scalability challenges

### Next Steps

**Week 10: RAG & Vector Search** (Coming Next)
- Document preprocessing and chunking
- Embedding strategies
- Vector databases (ChromaDB, Pinecone)
- Hybrid search (semantic + keyword)
- Reranking and result fusion
- Fusion AI Knowledge Topic integration

**Week 11: Production ML Ops**
- LLM observability (tracing, logging)
- Evaluation frameworks (accuracy, relevance)
- Cost optimization (caching, prompt compression)
- Model monitoring (latency, errors)
- A/B testing for prompts
- Fusion AI Agent Analytics

**Week 12: Enterprise Security & Governance**
- RBAC for agents and workflows
- Tenant isolation patterns
- Prompt injection defense
- Data leakage prevention
- Audit logging and compliance
- Fusion AI security model

**Recommended Practice:**
1. Implement a complete workflow orchestration system (DAG executor + approval gates + state persistence)
2. Build a multi-agent system with supervisor + 3 specialist workers
3. Design an enterprise workflow (procurement or HR) with all patterns (scheduled, conditional, sub-workflows, approvals)
4. Prepare for system design interview: "Design Oracle Fusion AI Workflow Agent architecture"

---

*End of Week 9*
