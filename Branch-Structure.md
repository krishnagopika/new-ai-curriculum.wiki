# Complete Branch Structure

## Core Progressive Branches

**`main`** - Production-ready system with all Level 1-3 enhancements (complete feature set)

**`level-1-complete`** - Base system + all Level 1 enhancements (foundation features like comment editing, ticket reopening, basic AI features)

**`level-2-complete`** - Base system + all Level 1 & 2 enhancements (adds file attachments, SLA automation, advanced AI features)

**`level-3-complete`** - Base system + all Level 1, 2 & 3 enhancements (same as main - includes analytics, chat with KB, advanced ML)

## Individual Enhancement Branches

### Level 1 Enhancement Branches
**`enhancement-l1-comment-editing`** - Allow users to edit comments within 24 hours with edit history tracking

**`enhancement-l1-ticket-reopening`** - Enable ticket reopening within 10 working days with business date calculations

**`enhancement-l1-kb-title-search`** - Knowledge base title search with text indexing and pagination

**`enhancement-l1-ai-ticket-summary`** - AI-powered summaries of ticket conversations for agent efficiency

**`enhancement-l1-ai-closing-suggestions`** - Context-aware AI suggestions for resolution comments when closing tickets

### Level 2 Enhancement Branches
**`enhancement-l2-file-attachments`** - File upload system with security validation, preview, and GridFS storage

**`enhancement-l2-sla-automation`** - SLA monitoring with background tasks and automatic escalations

**`enhancement-l2-ai-metadata-suggestions`** - AI-powered category and metadata suggestions for KB articles

**`enhancement-l2-advanced-states`** - Enhanced ticket state machine with progress indicators and transitions

**`enhancement-l2-ai-agent-assignment`** - Basic AI-powered agent assignment based on skills and workload

### Level 3 Enhancement Branches
**`enhancement-l3-kb-chat`** - RAG implementation for conversational queries against knowledge base

**`enhancement-l3-analytics-dashboard`** - Real-time dashboard with performance metrics and data visualization

**`enhancement-l3-escalation-reassignment`** - Multi-level escalation chains with complex criteria and automatic routing

**`enhancement-l3-nlp-sentiment`** - Real-time sentiment analysis with trend tracking for customer communications

**`enhancement-l3-advanced-ai-assignment`** - ML-powered assignment with performance history and workload optimization

## Bug Branches with Enhancements

**`bugs-l1-on-level-1`** - Level 1 complete system with all Level 1 bugs introduced (5 bugs for testing/training)

**`bugs-l2-on-level-2`** - Level 2 complete system with all Level 1 & 2 bugs introduced (10 bugs total)

**`bugs-l3-on-level-3`** - Level 3 complete system with all Level 1, 2 & 3 bugs introduced (15 bugs total)

## Individual Bug Branches

### Level 1 Bug Branches
**`bug-l1-kb-duplicate-records`** - KB document updates create duplicate records instead of updating existing

**`bug-l1-ticket-comment-history`** - Ticket reassignment causes comment history to disappear from view

**`bug-l1-comment-timezone`** - Comment timestamps display in UTC instead of user's local timezone

**`bug-l1-duplicate-ticket-submission`** - Form double-submission creates multiple identical tickets

**`bug-l1-ai-priority-assessment`** - AI consistently assigns incorrect "Critical" priority to routine requests

### Level 2 Bug Branches
**`bug-l2-category-dropdown-refresh`** - New categories don't appear in dropdown until page refresh

**`bug-l2-sla-weekend-calculation`** - SLA deadline calculations incorrectly include weekends and holidays

**`bug-l2-inactive-user-notifications`** - Email notifications continue sending to inactive/disabled user accounts

**`bug-l2-search-filter-persistence`** - Advanced search filters reset when navigating between result pages

**`bug-l2-file-size-display`** - File attachment previews show incorrect file sizes (bytes displayed as MB)

### Level 3 Bug Branches
**`bug-l3-csv-export-html-tags`** - Ticket export CSV includes unescaped HTML tags in description fields

**`bug-l3-dashboard-refresh-inconsistency`** - Different dashboard widgets update at inconsistent intervals

**`bug-l3-kb-search-missing-dates`** - Knowledge base search results don't display article creation/update dates

**`bug-l3-autoclose-timezone`** - Auto-close notifications display UTC time instead of user's local timezone

**`bug-l3-agent-status-sync`** - Agent availability status doesn't sync across multiple browser tabs

---

**Total: 37 branches** (4 core + 15 individual enhancements + 3 bug collections + 15 individual bugs)