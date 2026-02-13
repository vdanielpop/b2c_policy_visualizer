# Azure B2C Policy Visualization & Trace Analysis Tool - Requirements

## Document Overview

This document outlines the requirements for an interactive web-based tool to visualize and analyze Azure AD B2C custom policy execution flows and Application Insights traces.

**Version:** 1.0  
**Date:** February 6, 2026  
**Status:** Draft

---

## 1. User Stories / Use Cases

### US-1: Understanding Policy Execution Flow
**As a** B2C policy developer  
**I want to** visualize the execution flow of user journeys through orchestration steps  
**So that** I can understand the order in which policy sections are executed without manually navigating thousands of lines of XML

**Acceptance Criteria:**
- Load multiple XML policy files
- View all user journeys in a hierarchical structure
- Drill down from journey → steps → technical profiles → claims transformations
- Navigate bidirectionally between components

---

### US-2: Tracking Claim Transformations
**As a** B2C policy developer  
**I want to** see how claims evolve through each step of a user journey  
**So that** I can understand and debug claim transformation logic

**Acceptance Criteria:**
- Upload Application Insights trace JSON files
- View claim state at each orchestration step
- See diff/delta of what changed between steps
- Timeline/waterfall view showing claim evolution
- Highlight claims that changed vs. static claims
- Parse and display JWT tokens embedded in traces

---

### US-3: Mapping Traces to Policy Definitions
**As a** B2C policy developer  
**I want to** automatically correlate Application Insights traces to specific XML policy sections  
**So that** I don't have to manually count orchestration steps and search through policy files

**Acceptance Criteria:**
- Automatically map ORCH_CS (step numbers) from traces to UserJourney steps in XML
- Match TechnicalProfileId from traces to XML technical profile definitions
- Highlight which steps were executed in a specific trace
- Show claims transformations executed at each step

---

### US-4: Identifying Custom vs. Native Components
**As a** B2C policy developer  
**I want to** distinguish between custom components I can modify and native Azure B2C components  
**So that** I know where I can make changes and what is a "black box"

**Acceptance Criteria:**
- Color-code or visually mark components based on whether they're defined in my XML files
- Show when a component overrides a parent policy definition
- Indicate whether a child component REPLACES or MERGES with parent
- Click to navigate to definition for custom components

---

### US-5: Debugging Production Issues
**As a** B2C policy developer  
**I want to** load traces from failed authentication flows  
**So that** I can identify which step failed and what the claim state was at that point

**Acceptance Criteria:**
- Upload multiple trace files from the same correlation ID
- View success/failure status of each step
- See validation technical profiles that were executed
- Identify where in the journey execution stopped

---

## 2. Functional Requirements

### FR-1: Policy File Management

**FR-1.1** The tool SHALL allow users to manually select which XML policy files to include in analysis

**FR-1.2** The tool SHALL parse and validate selected XML files according to Azure B2C TrustFrameworkPolicy schema

**FR-1.3** The tool SHALL follow BasePolicy references to understand policy inheritance chains

**FR-1.4** The tool SHALL merge policy definitions according to B2C inheritance rules (child overrides/extends parent)

**FR-1.5** The tool SHALL handle all standard B2C policy elements:
- ClaimsSchema
- ClaimsTransformations
- ContentDefinitions
- TechnicalProfiles
- UserJourneys
- SubJourneys
- OrchestrationSteps
- ClaimsExchanges

---

### FR-2: User Journey Visualization

**FR-2.1** The tool SHALL display all user journeys as the top-level navigation structure

**FR-2.2** The tool SHALL show orchestration steps within each user journey in sequential order

**FR-2.3** The tool SHALL display for each orchestration step:
- Step number/order
- Step type (ClaimsExchange, SendClaims, InvokeSubJourney, etc.)
- Associated technical profile(s)
- Preconditions (if any)

**FR-2.4** The tool SHALL support drilling down from:
- User Journey → Orchestration Steps
- Orchestration Step → Technical Profile(s)
- Technical Profile → Claims Transformations, Validations, Metadata

**FR-2.5** The tool SHALL provide bidirectional navigation allowing users to:
- Navigate from a step to its definition
- Navigate from a definition to all steps that reference it

---

### FR-3: Trace File Analysis

**FR-3.1** The tool SHALL support uploading multiple JSON trace files via file upload interface

**FR-3.2** The tool SHALL parse Application Insights B2C trace events including:
- SELFASSERTED events
- API events
- TOKEN events
- CLIENT/PERFTRACE events
- Other B2C event types

**FR-3.3** The tool SHALL extract from traces:
- CorrelationId
- EventInstance/EventName
- PolicyId
- Orchestration step number (ORCH_CS)
- Orchestration step index (ORCH_IDX)
- Statebag including Complex-CLMS (claims)
- Technical profile IDs
- Handler results (success/failure)
- Claims transformations executed
- Validation technical profile calls

**FR-3.4** The tool SHALL validate that uploaded trace files belong to the same flow (same CorrelationId)

**FR-3.5** The tool SHALL parse and decode JWT tokens found in trace statebags (e.g., SAA-Claims)

---

### FR-4: Trace-to-Policy Correlation

**FR-4.1** The tool SHALL automatically map trace ORCH_CS values to UserJourney orchestration step numbers in XML

**FR-4.2** The tool SHALL match TechnicalProfileId references in traces to technical profile definitions in XML

**FR-4.3** The tool SHALL identify which ClaimsTransformations were executed based on trace RecorderRecord data

**FR-4.4** The tool SHALL correlate validation technical profile executions in traces to ValidationTechnicalProfile elements in XML

**FR-4.5** When a trace is loaded, the tool SHALL highlight/color-code which steps were executed in that specific flow

---

### FR-5: Claim Tracking and Visualization

**FR-5.1** The tool SHALL display claim values at each orchestration step when traces are loaded

**FR-5.2** The tool SHALL provide a **diff/delta view** showing:
- Which claims were added at each step
- Which claims were modified (old value → new value)
- Which claims were removed

**FR-5.3** The tool SHALL provide a **timeline/waterfall view** showing:
- Sequential progression of claim state through all steps
- Visual representation of claim lifecycle

**FR-5.4** The tool SHALL highlight "interesting" claims (ones that changed) differently from static claims

**FR-5.5** The tool SHALL display claims in a type-aware format:
- Arrays shown with bracket notation: `[gmail.com]`
- Objects shown with structure indication
- Primitive values shown as-is
- Type should be inferable from display format

**FR-5.6** The tool SHALL display decoded JWT claim payloads from parsed tokens

**FR-5.7** The tool SHALL show the complete claim bag state at each step (full state view)

---

### FR-6: Component Identification and Navigation

**FR-6.1** The tool SHALL visually distinguish (via color/icon/badge) between:
- **Navigable components**: Defined in loaded XML policy files
- **Built-in components**: Native Azure B2C components not in user's files

**FR-6.2** For navigable components, the tool SHALL support clicking to view the definition

**FR-6.3** The tool SHALL indicate when a component overrides a parent policy definition

**FR-6.4** The tool SHALL indicate whether an override:
- **REPLACES** the parent definition entirely
- **MERGES** with the parent definition (extends/adds to it)

**FR-6.5** The tool SHALL show inheritance chain for overridden components (defined in Base → overridden in Extensions → finalized in RelyingParty)

---

### FR-7: Detail Display

**FR-7.1** The tool SHALL display **medium detail level** by default for orchestration steps:
- Step number and order
- Technical profile name
- Success/failure status (when trace loaded)
- Claims transformations executed
- Validation technical profiles called
- Claims that changed (delta)

**FR-7.2** The tool SHALL provide a details panel showing:
- Full XML definition of selected component
- Context (which file/policy it's defined in)
- Relationships (what references it, what it depends on)
- When trace is loaded: execution status and timing

**FR-7.3** For technical profiles, the tool SHALL show:
- Protocol type
- Input/output claims
- Input/output claims transformations
- Validation technical profiles
- Metadata
- Include technical profiles (if any)

**FR-7.4** For claims transformations, the tool SHALL show:
- Transformation type
- Input claims
- Input parameters
- Output claim
- Actual values (when trace loaded)

---

### FR-8: User Interface Layout

**FR-8.1** The tool SHALL use a **split-pane layout**:
- **Left half**: Visual/hierarchical navigation tree
- **Right half**: Details panel for selected component

**FR-8.2** The left pane SHALL support:
- Expandable/collapsible tree navigation
- Click to drill down one level of abstraction
- Visual indicators for component status (executed, skipped, failed)
- Color coding for component types

**FR-8.3** The right pane SHALL display:
- Component definition (XML or structured view)
- Metadata and properties
- Relationships and dependencies
- When trace loaded: execution data and claim changes

**FR-8.4** The tool SHALL provide a file selection interface for:
- Selecting XML policy files to analyze
- Uploading JSON trace files

**FR-8.5** The tool SHALL indicate loading/parsing status with appropriate feedback

---

## 3. UI/UX Specifications

### Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│  Header: File Selection & Trace Upload                      │
├──────────────────────────┬──────────────────────────────────┤
│                          │                                  │
│  Left Pane (50%)         │  Right Pane (50%)               │
│  ─────────────           │  ──────────────                 │
│                          │                                  │
│  📁 User Journeys        │  Details Panel                   │
│    ├─ SignUpOrSignIn    │                                  │
│    │  ├─ Step 1         │  [Component Definition]          │
│    │  ├─ Step 2 ✓       │  [Execution Details]             │
│    │  ├─ Step 3 ✓       │  [Claim Changes]                 │
│    │  ├─ Step 4 ✓       │  [Relationships]                 │
│    │  └─ Step 5 ✓       │                                  │
│    └─ RedeemRefreshToken│                                  │
│                          │                                  │
│  [Expandable tree]       │  [Scrollable content]           │
│                          │                                  │
└──────────────────────────┴──────────────────────────────────┘
```

### Visual Indicators

**Component Type Colors:**
- **Navigable (in codebase)**: Blue/teal color
- **Built-in (Azure B2C native)**: Gray color
- **Overrides parent**: Orange badge/icon
- **Executes alongside parent (merge)**: "+ icon"
- **Replaces parent**: "↻ icon"

**Execution Status (when trace loaded):**
- **Executed successfully**: Green checkmark ✓
- **Failed**: Red X ✗
- **Skipped (precondition not met)**: Gray dash –
- **Not executed yet**: No indicator

**Claim Changes:**
- **Added claim**: Green highlight with "+ prefix"
- **Modified claim**: Yellow highlight with "old → new"
- **Removed claim**: Red highlight with "- prefix"
- **Unchanged claim**: Gray/subtle display

### Interaction Patterns

**Click Behaviors:**
- **Single click on journey**: Expand/collapse to show steps
- **Single click on step**: Show step details in right pane
- **Single click on navigable component**: Navigate one level deeper (drill down)
- **Click on "used by" link**: Navigate to referencing component

**Hover Behaviors:**
- **Hover over step**: Show tooltip with quick summary (TP name, type)
- **Hover over claim**: Show full value if truncated
- **Hover over component**: Show definition source (file name)

**Expand/Collapse:**
- Tree nodes should be expandable/collapsible
- Default state: Top-level journeys visible, steps collapsed
- When trace loaded: Auto-expand executed journey, collapse others

---

## 4. Technical Specifications

### Architecture

**Type:** Single-page application (SPA)  
**Deployment:** Static HTML/JS files (no server required)  
**Client-side processing:** All parsing and analysis done in browser

### Technology Stack

**Core Technologies:**
- HTML5
- CSS3 (with modern layout: Flexbox/Grid)
- Vanilla JavaScript (ES6+)

**Libraries (minimal dependencies):**
- XML parsing: DOMParser (native browser API)
- JSON parsing: Native JSON API
- JWT decoding: jwt-decode library or manual base64 decoding
- Optional: Split pane library for resizable layout

### Data Structures

**Policy Model:**
```javascript
{
  policies: [
    {
      policyId: "B2C_1A_TrustFrameworkBase",
      basePolicy: null,
      userJourneys: [...],
      technicalProfiles: {...},
      claimsTransformations: {...}
    }
  ],
  mergedView: {
    // Resolved view after inheritance
    userJourneys: [...],
    technicalProfiles: {...}
  }
}
```

**Trace Model:**
```javascript
{
  correlationId: "...",
  policyId: "...",
  events: [
    {
      eventType: "SELFASSERTED",
      timestamp: "...",
      orchestrationStep: 3,
      statebag: {
        claims: {...},
        otherState: {...}
      },
      recorderRecord: {...}
    }
  ]
}
```

### Processing Pipeline

1. **Policy Loading:**
   - User selects XML files
   - Parse each XML file into DOM
   - Extract policy inheritance chain (BasePolicy references)
   - Build policy hierarchy
   - Merge policies according to B2C rules
   - Extract all user journeys, technical profiles, claims transformations

2. **Trace Loading:**
   - User uploads JSON trace files
   - Parse JSON
   - Validate same correlationId across files
   - Sort events by timestamp
   - Extract orchestration steps and claim states
   - Decode JWT tokens

3. **Correlation:**
   - Match trace ORCH_CS to UserJourney step numbers
   - Match TechnicalProfileId to XML definitions
   - Build execution path through journey
   - Calculate claim deltas between steps

4. **Rendering:**
   - Render journey tree in left pane
   - Highlight executed steps (if trace loaded)
   - Handle user interactions (click, expand/collapse)
   - Update details pane on selection
   - Display claim timeline/waterfall

### Performance Considerations

- **Large XML files**: Policy files can be 100K+ lines
  - Use efficient DOM querying (getElementById, querySelector)
  - Lazy-load/render tree nodes (virtualization if needed)
  - Cache parsed results

- **Multiple traces**: User may upload many trace files
  - Process traces asynchronously
  - Show progress indicator
  - Limit DOM updates (batch rendering)

### Browser Compatibility

- Target modern browsers (Chrome, Firefox, Edge, Safari)
- Minimum versions: Chrome 90+, Firefox 88+, Edge 90+, Safari 14+
- Use standard Web APIs (no polyfills unless necessary)

---

## 5. Out of Scope (Initial Version)

The following features are explicitly **NOT** included in the initial version:

### OS-1: Advanced Filtering
- Complex query/filter capabilities on journeys or steps
- Search across all policies for specific claims or technical profiles
- (Simple expand/collapse navigation is sufficient for v1)

### OS-2: Editing Capabilities
- No ability to edit XML policies within the tool
- No ability to create new policies or components
- Tool is read-only for analysis purposes only

### OS-3: Real-time Monitoring
- No live connection to Application Insights
- No real-time streaming of traces
- User must manually export and upload traces

### OS-4: Comparative Analysis
- No side-by-side comparison of different policy versions
- No diff between environments (dev vs. staging vs. prod)
- No comparison of multiple trace executions

### OS-5: Performance Metrics
- No detailed performance analysis (timing, latency)
- No bottleneck identification
- No recommendations for optimization

### OS-6: Export/Reporting
- No export to PDF, CSV, or other formats
- No printable reports
- No sharing via URL or saved sessions

### OS-7: Collaboration Features
- No multi-user access or comments
- No annotations on policies or traces
- No team sharing or version control integration

### OS-8: Advanced Visualization
- No graph/flowchart rendering (tree view only)
- No sequence diagrams
- No interactive claim flow diagrams

### OS-9: Integration with Development Tools
- No IDE plugins
- No CLI interface
- No API for programmatic access

### OS-10: Authentication/Authorization
- No user login or access control
- Assumes all files are local and trusted

---

## 6. Future Enhancements (Post-v1)

The following features may be considered for future versions:

### FE-1: Search and Filter
- Global search across all policies for text/claims/technical profiles
- Advanced filtering on journey steps (by type, status, technical profile)
- Quick navigation to specific components by ID

### FE-2: Progressive Detail Disclosure
- Toggle between high-level summary, medium detail, and full trace detail
- Expandable sections in details pane
- "Show more" for verbose data

### FE-3: Diff/Comparison Features
- Compare two different trace executions side-by-side
- Diff policy versions between environments
- Highlight differences in execution paths

### FE-4: Performance Analysis
- Display timing information from traces
- Identify slow steps or API calls
- Waterfall chart with timing data

### FE-5: Export Capabilities
- Export visualization as image (PNG/SVG)
- Export claim timeline as CSV
- Save analysis session for later review

### FE-6: Application Insights Integration
- Direct connection to Azure Application Insights API
- Query traces by correlation ID or time range
- Auto-load related traces

### FE-7: Enhanced Visualizations
- Flowchart/graph rendering of user journeys
- Interactive claim flow diagram showing transformations
- Sequence diagram showing protocol exchanges

### FE-8: Policy Validation
- Identify unreferenced technical profiles
- Detect circular dependencies
- Validate claim references

### FE-9: Responsive Design
- Mobile/tablet support
- Collapsible panes for smaller screens

### FE-10: Settings and Preferences
- Remember file selection between sessions (localStorage)
- Customizable color schemes
- Adjustable detail level defaults

### FE-11: Batch Trace Analysis
- Upload and analyze multiple trace sets (different users/sessions)
- Identify common patterns or failures
- Statistical analysis of claim values

### FE-12: SubJourney Support
- Visualize SubJourneys within the main journey flow
- Navigate between UserJourney and invoked SubJourneys
- Track claim state across SubJourney boundaries

---

## 7. Success Criteria

The tool will be considered successful when:

### SC-1: Navigation Efficiency
✓ User can navigate from top-level user journey to specific technical profile definition **in 3 clicks or less**

✓ User can identify which orchestration step corresponds to a trace ORCH_CS value **without manual counting**

### SC-2: Trace Analysis Speed
✓ User can upload and visualize traces from a complete authentication flow **in under 30 seconds** (for typical 10-20 trace files)

✓ User can identify which step failed and what the claim state was **within 1 minute** of loading traces

### SC-3: Understanding Improvement
✓ User can answer "What does orchestration step 5 do?" **by looking at the visualization** rather than reading XML

✓ User can trace how a specific claim (e.g., "signInName") changes through the journey **without manual log analysis**

### SC-4: Component Identification
✓ User can immediately identify whether a technical profile is custom or built-in **via visual indicator**

✓ User can determine if a component overrides a parent policy **at a glance**

### SC-5: Usability
✓ First-time user can load policies and view a user journey **without documentation or training**

✓ Tool works reliably with **actual policy files** (100K+ lines) and **real trace data** from Application Insights

✓ User reports the tool **saves significant time** compared to manual XML and log analysis

### SC-6: Technical Quality
✓ Tool loads and parses **5 policy files totaling 500KB** in under 5 seconds

✓ Tool handles **50 trace files** without performance degradation

✓ No errors or crashes with **well-formed XML and JSON inputs**

✓ Clear error messages when **invalid or mismatched data** is provided

### SC-7: Correctness
✓ Trace-to-policy correlation **accurately matches** ORCH_CS to XML step numbers (100% accuracy for valid data)

✓ Claim diff/delta view **correctly identifies** all claim changes between steps

✓ Policy inheritance merging **correctly resolves** overridden components according to B2C rules

---

## 8. Assumptions and Constraints

### Assumptions

1. Users have basic understanding of Azure B2C custom policies
2. Policy XML files are valid and well-formed
3. Trace JSON files are exported from Application Insights with full detail
4. All trace files for a session share the same CorrelationId
5. Users are analyzing policies locally (files on their machine)
6. Modern browser is available (Chrome 90+, Firefox 88+, etc.)

### Constraints

1. **No server-side processing**: All analysis must happen in browser
2. **No external dependencies**: Tool must work offline after initial load
3. **File size limits**: Browser may have memory constraints for very large files (>10MB)
4. **No persistence**: Tool state is not saved between sessions (v1)
5. **Static analysis only**: No ability to execute or test policies

---

## 9. Glossary

**B2C**: Azure Active Directory Business-to-Consumer  
**CorrelationId**: Unique identifier linking all trace events from a single user flow execution  
**ORCH_CS**: Orchestration Step number in trace data  
**ORCH_IDX**: Orchestration Step index in trace data  
**Statebag**: Key-value store in trace containing claims and execution state  
**Claims**: Attributes/data about the user or session (e.g., email, objectId)  
**Technical Profile**: Reusable component defining protocol interaction or claims processing  
**User Journey**: Sequence of orchestration steps defining authentication/authorization flow  
**Orchestration Step**: Single step in a user journey (e.g., display form, call API, transform claims)  
**Claims Transformation**: Logic to manipulate claim values (e.g., parse email domain)  
**Validation Technical Profile**: Technical profile called to validate user input  
**Self-Asserted**: B2C protocol provider for displaying forms and collecting user input  
**Relying Party**: Entry point policy that applications/services call  

---

## 10. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-06 | Initial | Initial requirements document based on stakeholder interview |

---

## Appendix A: Example User Flow

**Scenario**: Developer is debugging why a user's sign-in failed

1. Developer exports all trace JSON files from Application Insights for the failed sign-in (CorrelationId: xyz)
2. Developer opens the visualization tool in browser
3. Developer selects XML policy files: TrustFrameworkBase.xml, TrustFrameworkExtensions.xml, SignUpOrSignin.xml
4. Tool parses and displays all user journeys
5. Developer uploads the trace JSON files
6. Tool automatically highlights the "SignUpOrSignIn" journey as executed
7. Developer expands the journey and sees steps 1-5 marked as ✓ (executed), but step 6 has ✗ (failed)
8. Developer clicks on step 6
9. Right pane shows:
   - Technical profile: "login-NonInteractive"
   - Status: Failed
   - Claim state before: signInName="user@example.com", password="***"
   - Validation result: Authentication failed (invalid password)
10. Developer clicks on "login-NonInteractive" technical profile
11. Tool navigates to show the technical profile definition with metadata and protocol settings
12. Developer identifies the issue: incorrect resource_id configured in validation TP
13. Developer fixes the XML file and redeploys

**Time saved**: Reduced from 30+ minutes of manual XML searching and log correlation to ~2 minutes

---

## Appendix B: Data Flow Diagram

```
User
  |
  ├─> Select XML Policy Files
  |     └─> Tool parses XML → Builds policy hierarchy → Merges inheritance
  |           └─> Displays User Journeys tree
  |
  ├─> Upload JSON Trace Files
  |     └─> Tool parses JSON → Validates CorrelationId → Extracts events
  |           └─> Correlates to policy structure
  |                 └─> Highlights executed steps
  |                       └─> Calculates claim deltas
  |
  └─> Interact with Visualization
        ├─> Click journey → Expand steps
        ├─> Click step → View details + claims
        └─> Click TP → View definition + relationships
```

---

**END OF REQUIREMENTS DOCUMENT**
