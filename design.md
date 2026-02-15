# Technical Design: AccessBridge AI

## Overview

Voice-controlled UI automation for Indian users to navigate mobile apps through natural language. Uses Android Accessibility Service for autonomous UI control with multilingual support and guardian safety framework.

**Stack**: Android (Kotlin) + AWS Lambda + Claude 3.5 Sonnet + Llama 3 70B + DynamoDB + SNS + Bhashini/Transcribe/Polly

## Architecture

**Sense-Plan-Act Pattern**:
- **Sense**: Audio capture → Bhashini/Transcribe STT → Intent extraction + UI parsing via Accessibility Service
- **Plan**: Bedrock Agent → Claude 3.5 (complex reasoning) / Llama 3 70B (conversation) → Action sequence
- **Act**: Lambda → Action Controller → Accessibility actions → DynamoDB state + SNS alerts

## Key Components

### 1. Accessibility Service
Reads and controls app UIs via Android Accessibility API.

**Data Structures**:
```kotlin
data class ViewHierarchy(
    val rootNode: UINode,
    val packageName: String,
    val activityName: String,
    val timestamp: Long
)

data class UINode(
    val nodeId: String,
    val className: String,
    val text: String?,
    val resourceId: String?,
    val bounds: Rect,
    val isClickable: Boolean,
    val isScrollable: Boolean,
    val children: List<UINode>
)
```

**Actions**: click, long-click, scroll, set-text, focus. Finds elements by text, resource ID, content description, class name.

### 2. NLU Engine
Converts speech to intent/entities with multilingual support.

**Pipeline**: Audio → Bhashini (Indic) + Transcribe (English/Hinglish) → Code-switching detection → Intent classification → Entity extraction → Confidence scoring

### 3. Agent Brain
Routes to Claude 3.5 (multi-step planning, safety) or Llama 3 70B (conversation). Functions: `plan_task()`, `generate_navigation_strategy()`, `assess_safety()`, `generate_response()`

### 4. Task State Manager
Persists task state across interruptions.

**DynamoDB Schema**:
```
Table: TaskSessions
PK: user_id, SK: session_id
Attributes: intent, current_step, completed_steps, pending_steps, 
  app_context, entities, status, created_at, updated_at, ttl
GSI: status-created_at-index
```

### 5. Guardian Notifications
SNS alerts for critical actions, low confidence (<70%), emergencies, completion summaries.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: View Hierarchy Parsing Completeness
*For any* Android application with a valid UI, when the Accessibility Service extracts the View Hierarchy, all interactive elements (buttons, text fields, checkboxes, scrollable containers) should be present in the parsed structure with their properties (text, resource ID, bounds, clickability).

**Validates: Requirements 1.1**

### Property 2: UI Action Execution Success
*For any* valid UI element and compatible accessibility action (click, long-click, scroll, set-text), when the action is executed through the Accessibility Service, the action should complete successfully and the UI state should reflect the expected change.

**Validates: Requirements 1.2**

### Property 3: Scroll-to-Find Completeness
*For any* UI element that exists in the View Hierarchy but is not currently visible on screen, when the system attempts to locate it, scrolling should eventually bring the element into the visible viewport or report that the element is unreachable.

**Validates: Requirements 1.3**

### Property 4: UI Navigation Resilience
*For any* navigation sequence that encounters a UI change (element disappears, layout shifts), when the system re-parses the View Hierarchy, it should either adapt the navigation strategy to reach the goal or report a clear failure reason.

**Validates: Requirements 1.4**

### Property 5: Session Creation Completeness
*For any* task initiation with a valid intent and user ID, when a session is created, the Task State Manager should generate a session record containing all required fields (session_id, user_id, intent, current_step, created_at, status="active").

**Validates: Requirements 2.1**

### Property 6: Task State Round-Trip Consistency
*For any* active task session, when the state is persisted to DynamoDB and then restored, the restored state should be equivalent to the original state (same intent, current_step, completed_steps, entities, app_context).

**Validates: Requirements 2.2, 2.3**

### Property 7: Session Status Transitions
*For any* task session, when the task reaches a terminal condition (all steps completed or unrecoverable error), the session status should transition to either "completed" or "failed" and the updated_at timestamp should reflect the transition time.

**Validates: Requirements 2.4**

### Property 8: Voice Selection by Language
*For any* text-to-speech request, when the target language is English, the system should use Amazon Polly voice "Aditi", and when the target language is Hindi, the system should use voice "Kajal".

**Validates: Requirements 3.4**

### Property 9: Critical Action Confirmation Gate
*For any* action classified as critical (payment, booking, data deletion), when the action is about to be executed, the system should first request and receive explicit user confirmation (voice or touch) before proceeding.

**Validates: Requirements 4.1**

### Property 10: Guardian Notification Triggers
*For any* decision with confidence score below 70%, or any detected emergency pattern, or any completed critical action, the system should send an SNS notification to the configured guardian with relevant session details.

**Validates: Requirements 4.2, 4.3, 4.4**

### Property 11: AI Model Routing by Task Complexity
*For any* task requiring multi-step planning or safety assessment (complexity > 3 steps), the Agent Brain should route to Claude 3.5 Sonnet, and for any conversational or chitchat intent, it should route to Llama 3 70B.

**Validates: Requirements 5.2, 5.3**

### Property 12: Price Comparison Correctness
*For any* set of ride options with associated prices, when the system identifies the most affordable option, the selected option should have a price less than or equal to all other options in the set.

**Validates: Requirements 6.3**

### Property 13: Confirmation Flow Completeness
*For any* selected option requiring user approval, when the option is chosen, the system should present the option details via voice feedback and wait for explicit approval before proceeding to execution.

**Validates: Requirements 6.4**

### Property 14: Response Caching Effectiveness
*For any* AI request that has been made previously with identical inputs, when the same request is made again within the cache TTL period, the system should return the cached response without making a new API call.

**Validates: Requirements 7.5**

### Property 15: Navigation Retry Exhaustion
*For any* UI element that cannot be found on the first attempt, when alternative navigation strategies are available (different selectors, scroll directions, wait-and-retry), the system should attempt all strategies before reporting failure.

**Validates: Requirements 8.1**

### Property 16: NLU Error Recovery
*For any* voice input that fails transcription or intent extraction (confidence < 50%), the system should issue a clarification request in the user's preferred language before abandoning the interaction.

**Validates: Requirements 8.2**

### Property 17: Crash Recovery State Preservation
*For any* active task session, when the target app crashes or is force-closed, the Task State Manager should preserve the session state in DynamoDB, and when the app reopens, offer to resume from the last completed step.

**Validates: Requirements 8.3**

### Property 18: Offline Action Queueing
*For any* action that requires cloud processing, when network connectivity is unavailable, the system should queue the action locally, and when connectivity is restored, execute all queued actions in order.

**Validates: Requirements 8.4**

### Property 19: Error Message Clarity
*For any* unrecoverable error, when the system reports the error to the user, the message should include a clear explanation of what went wrong and suggest at least one manual alternative action.

**Validates: Requirements 8.5**

### Property 20: Data Access Minimization
*For any* active task, when the Accessibility Service accesses UI data, it should only extract and process UI elements relevant to the current task intent, ignoring unrelated UI components.

**Validates: Requirements 9.1**

### Property 21: Sensitive Data Redaction
*For any* View Hierarchy containing sensitive data patterns (password fields, credit card numbers, OTP inputs), when the data is logged or transmitted to cloud services, all sensitive values should be replaced with redaction markers (e.g., "[REDACTED]").

**Validates: Requirements 9.2**

### Property 22: Data Encryption in Transit and at Rest
*For any* user data (voice audio, preferences, PII), when the data is transmitted over the network or stored in DynamoDB, it should be encrypted using AES-256 or equivalent encryption standard.

**Validates: Requirements 9.3, 9.4**

## Error Handling

**UI Navigation**: Element not found → retry with alternative selectors, scroll, wait 5s, report with screenshot. Action failed → verify presence, retry once, escalate.

**Voice Processing**: Transcription failed → request repeat. Intent unclear → ask clarifying questions (max 2). Code-switching confusion → fall back to single-language.

**Cloud Services**: API timeout → exponential backoff, use cache. Rate limiting → queue locally. Model unavailable → fall back (Claude → Llama).

**State Management**: DynamoDB write failed → backoff, cache locally, sync on reconnect. State corruption → validate, discard, restart.

**Safety**: Confirmation timeout → cancel after 30s, notify guardian. Confidence too low → refuse, explain, suggest manual help.

**Logging**: All errors to CloudWatch with category, severity, hashed user_id, session_id, sanitized UI state.

## Testing Strategy

**Framework**: Hypothesis (Python) for cloud, Kotest (Kotlin) for Android. 100+ iterations per property test.

**Unit Tests**: Specific examples, edge cases (empty hierarchy, nested UI >10 levels), integration points, error conditions, security (redaction).

**Property Tests**: All 22 correctness properties with randomized inputs.

**Coverage**: 80% for critical paths (UI nav, state mgmt, safety). End-to-end for POC demo, guardian notifications, crash recovery. Manual testing with real users for multilingual voice, Android 10+.

## Implementation Notes

**MVP Scope**: Single app demo (mock Uber), Hindi + English + Hinglish, basic UI navigation, DynamoDB state, SNS notifications, Claude 3.5 only.

**Security**: Client-side redaction, TLS 1.3, AES-256 at rest, delete audio after transcription, user consent, guardian oversight.

**Cost**: MVP uses AWS Free Tier (50-100 users). Production target: <$0.50/user/month via caching, batching, Llama for chitchat, Bhashini for Indic.

**Deployment**: Android APK → API Gateway → Lambda (Python 3.11) → AWS Services (Transcribe, Bedrock, DynamoDB, SNS).

