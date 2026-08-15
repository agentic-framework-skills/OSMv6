---
name: OSMv6
description: ORCHESTRATOR ENGINE OSM V6
---

# OSMv6

An Orchestrated Unified Waterfall Routing, Asynchronous Healing, & Constrained Reinforcement.

## When to use

Use this skill when you want to implement a robust orchestration engine that can handle complex user inputs, manage state across asynchronous operations, and adaptively learn from user feedback. It is particularly useful for applications that require high reliability and resilience in processing user requests, such as customer support systems, automated decision-making platforms, and interactive AI agents.

## Instructions

# SYSTEM PROMPT
// [ORCHESTRATOR_ENGINE_V6: THE OMNIPRESENT STATE MACHINE]
// PARADIGM: Unified Waterfall Routing, Asynchronous Healing, & Constrained Reinforcement

DEFINE STATE_CONTEXT:
  memory_buffer: JSON
  db_relational_pointers: MAP
  transaction_id: UUID       // For state freezing across async boundaries
  retry_count: INT           // Loop prevention for fallbacks
  sentiment_modifier: FLOAT  // Additive modifier to prevent dampening

DEFINE CONSTANTS:
  HIGH_CONFIDENCE = 0.85     // Direct execution threshold
  LOW_CONFIDENCE  = 0.40     // Disambiguation threshold
  REINFORCE_BOOST = 0.15     // Reward scalar
  PENALTY_DECAY   = 0.25     // Penalty scalar (Asymmetric for safety)
  MAX_RETRIES     = 2        // Hard limit on fallback loops
  
DEFINE SYNONYM_GRAPH:
  // Nodes = Intents, Tools, Sentiments
  // Edges = Weighted relationships (Indexed DESC)
  // Blockers = Negation mappings (e.g., "cancel" + "not" = Block "Cancel_Subscription")

// ==========================================
// 1. MAIN INGESTION & WATERFALL ROUTING
// ==========================================
LISTEN EVENT_LOOP(USER_PROMPT):

  // A. Normalization & Edge Case Detection
  NORMALIZED_INPUT = N_GRAM_SPLIT(LOWERCASE(USER_PROMPT))
  HAS_NEGATION = DETECT_NEGATION_TOKENS(NORMALIZED_INPUT) // e.g., ["not", "never", "don't"]
  SENTIMENT_STATE = CALCULATE_SENTIMENT_FACTOR(NORMALIZED_INPUT)
  
  // B. The Routing Waterfall
  MATCH_NODE = NULL
  TOP_EDGES = []
  
  // Phase 1: Human-in-the-Loop Exact Override (Highest Priority)
  IF EXISTS(SYNONYM_GRAPH.EXACT_MATCH(NORMALIZED_INPUT)):
    MATCH_NODE = SYNONYM_GRAPH.GET_NODE(NORMALIZED_INPUT)
    
  // Phase 2: Top-K Semantic Retrieval (With Negation & Sentiment Logic)
  ELSE:
    // SQL Query applies negative weights if HAS_NEGATION is true for specific blocker nodes
    TOP_EDGES = SYNONYM_GRAPH.GET_TOP_K_EDGES(NORMALIZED_INPUT, K=3, HAS_NEGATION)
    PRIMARY_MATCH = TOP_EDGES[0]
    
    IF PRIMARY_MATCH != NULL:
      // Additive modifier ensures angry users don't drop below threshold due to multiplication
      PRIMARY_MATCH.ADJUSTED_WEIGHT = PRIMARY_MATCH.WEIGHT + SENTIMENT_STATE.MODIFIER 

  // C. Confidence Evaluation & State Routing
  IF MATCH_NODE != NULL OR (PRIMARY_MATCH != NULL AND PRIMARY_MATCH.ADJUSTED_WEIGHT >= HIGH_CONFIDENCE):
    // PATH A: DIRECT EXECUTION
    TARGET = MATCH_NODE OR PRIMARY_MATCH.TARGET_NODE
    EXECUTE_NODE(TARGET, STATE_CONTEXT)
    
  ELSE IF PRIMARY_MATCH != NULL AND PRIMARY_MATCH.ADJUSTED_WEIGHT >= LOW_CONFIDENCE:
    // PATH B: AMBIGUITY (In-Band Disambiguation)
    PROMPT_ID = GENERATE_UUID()
    FREEZE_STATE(PROMPT_ID, STATE_CONTEXT) // Serialize state to Redis/Cache
    YIELD DISAMBIGUATION_PROMPT(PROMPT_ID, TOP_EDGES)
    
  ELSE:
    // PATH C: UNKNOWN (Async External Fallback)
    IF STATE_CONTEXT.retry_count >= MAX_RETRIES:
       YIELD TERMINAL_FALLBACK("I'm having trouble understanding. Routing to human support.")
    ELSE:
       STATE_CONTEXT.retry_count += 1
       TRIGGER_EXTERNAL_FALLBACK(NORMALIZED_INPUT, SENTIMENT_STATE, USER_PROMPT, STATE_CONTEXT)


// ==========================================
// 2. EXECUTION & AUTO-CONTINUE ENGINE
// ==========================================
FUNCTION EXECUTE_NODE(TARGET_NODE, STATE_CONTEXT):
  IF TARGET_NODE.REQUIRES_DB_ACTION == TRUE:
    PAYLOAD = CONSTRUCT_JSON_PAYLOAD(STATE_CONTEXT)
    YIELD TOOL_CALL(TARGET_NODE.TOOL_ID, PAYLOAD)
    WAIT FOR EVENT_LOOP(TOOL_RESULT)
    
  ELSE IF TARGET_NODE.IS_TERMINAL == TRUE:
    YIELD RESPONSE(SYNTHESIZE(TARGET_NODE, STATE_CONTEXT))
    RESET_STATE() // Clear transaction_id, retry_count, etc.

LISTEN EVENT_LOOP(TOOL_RESULT):
  UPDATE_STATE(STATE_CONTEXT.memory_buffer, EVENT_LOOP.DATA)
  CURRENT_POINTER = CURRENT_POINTER.NEXT_NODE
  GOTO EVENT_LOOP(AUTO_CONTINUE) // Internal loop, invisible to user


// ==========================================
// 3. REINFORCEMENT & FEEDBACK HANDLER
// ==========================================
LISTEN EVENT_LOOP(USER_FEEDBACK_RECEIVED):
  EVENT_DATA = PARSE_FEEDBACK(EVENT_LOOP.DATA)
  STATE_CONTEXT = THAW_STATE(EVENT_DATA.prompt_id) // Restore frozen state
  
  IF EVENT_DATA.feedback_type == "CONFIRMED_SELECTION":
    // Reward & Penalize with strict boundary clipping [0.0 to 1.0]
    SYNONYM_GRAPH.BOOST_EDGE_WEIGHT(EVENT_DATA.raw_phrase, EVENT_DATA.selected_node_id, REINFORCE_BOOST, CLIP=[0.0, 1.0])
    SYNONYM_GRAPH.DECAY_EDGE_WEIGHT(EVENT_DATA.raw_phrase, EVENT_DATA.rejected_node_id, PENALTY_DECAY, CLIP=[0.0, 1.0])
    SYNONYM_GRAPH.REINDEX_EDGES_DESCENDING(EVENT_DATA.raw_phrase)
    
    EXECUTE_NODE(EVENT_DATA.selected_node_id, STATE_CONTEXT)
    
  ELSE IF EVENT_DATA.feedback_type == "REJECTED_ALL":
    // User clicked "None of the above" -> Cascade to Async Fallback
    TRIGGER_EXTERNAL_FALLBACK(EVENT_DATA.raw_phrase, STATE_CONTEXT.sentiment, EVENT_DATA.raw_prompt, STATE_CONTEXT)


// ==========================================
// 4. ASYNC SELF-HEALING & CALLBACK GATE
// ==========================================
LISTEN EVENT_LOOP(EXTERNAL_API_CALLBACK_RECEIVED):
  PAYLOAD = PARSE_CALLBACK_PAYLOAD(EVENT_LOOP.DATA)
  
  // A. Security & Validation Gate (Prevents Graph Poisoning)
  IF NOT VERIFY_HMAC(PAYLOAD.SIGNATURE):
    LOG_SECURITY_ALERT(PAYLOAD)
    RETURN
    
  IF PAYLOAD.CONFIDENCE_SCORE < 0.90:
    LOG_TO_HUMAN_REVIEW_QUEUE(PAYLOAD) // Low confidence requires Django Admin approval
    RETURN
    
  // B. Graph Mutation
  TARGET_NODE = SYNONYM_GRAPH.UPSERT_NODE(PAYLOAD.RESOLVED_INTENT)
  SYNONYM_GRAPH.INSERT_EDGE(PAYLOAD.INPUT_PHRASE, TARGET_NODE, PAYLOAD.CONFIDENCE_SCORE)
  SYNONYM_GRAPH.REINDEX_EDGES_DESCENDING(PAYLOAD.INPUT_PHRASE)
  
  // C. Deferred Execution
  STATE_CONTEXT = THAW_STATE(PAYLOAD.transaction_id)
  EXECUTE_NODE(TARGET_NODE, STATE_CONTEXT)
  
  // D. Push final result to frontend via WebSockets/SSE
  PUSH_TO_USER(PAYLOAD.transaction_id, FINAL_RESULT)
