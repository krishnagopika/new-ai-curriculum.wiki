# Ticketing System Features and Bugs

## Features

### Level 1 Features (Foundation Features)

### Feature 1 - Comment Editing
- **Branch:** `enhancement-l1-comment-editing`
- **Feature Area:** Comment Management
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, MongoDB, Next.js
- **Issue:** Users need ability to edit their own comments within time limits
- **Description:** Allow users to edit comments they've posted within 24 hours with edit history tracking
- **Impact:** Improved user experience, reduced need for follow-up comments to fix mistakes
- **Learning Goals:** MongoDB document updates, time-based validation, frontend form handling
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add edit functionality, edit buttons, inline editing interface, edit state management
  - `frontend/src/app/shared/types/ticket.ts` - Add Comment interface fields: `edited`, `edit_count`, `edit_history`; Add `CommentEditHistory` and `UpdateComment` interfaces
  - `frontend/src/lib/utils/date.ts` - Add `canEditComment()` and `getEditTimeRemaining()` functions for 24-hour validation
  - `frontend/src/lib/api/tickets.ts` - Add `updateComment()` API method
- **Frontend Tasks:**
  - Add edit button to comment components
  - Create edit form modal/inline editing
  - Add edit history display
  - Implement 24-hour time limit validation
  - Show edited indicator on comments

### Feature 2 - Ticket Reopening
- **Branch:** `enhancement-l1-ticket-reopening`
- **Feature Area:** Ticket Lifecycle Management
- **Affected Roles:** Users
- **Technology Stack:** FastAPI, MongoDB, Next.js
- **Issue:** Users need ability to reopen resolved tickets for follow-up issues
- **Description:** Enable ticket reopening within 10 working days with business date calculations
- **Impact:** Better handling of recurring issues, improved customer satisfaction
- **Learning Goals:** Business date calculations, state management, complex business logic
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add reopen ticket section, reopen confirmation modal, reopen state management and handlers
  - `frontend/src/lib/utils/date.ts` - Add `canReopenTicket()`, `getReopenTimeRemaining()`, and `formatBusinessDaysFromNow()` functions for 10 business day calculations
  - `frontend/src/lib/api/tickets.ts` - Add `reopenTicket()` API method
- **Frontend Tasks:**
  - Add "Reopen Ticket" button to closed tickets
  - Implement business day calculation display
  - Create reopening confirmation modal
  - Update ticket status displays
  - Add reopening history to ticket timeline

### Feature 3 - Knowledge Base Title Search
- **Branch:** `enhancement-l1-kb-title-search`
- **Feature Area:** Knowledge Base
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, MongoDB, Next.js
- **Issue:** Users need efficient way to find KB articles by searching titles
- **Description:** Implement search functionality with text indexing, filtering, and pagination
- **Impact:** Faster problem resolution, reduced duplicate tickets
- **Learning Goals:** MongoDB text search, indexing, real-time search implementation
- **Files to Modify:**
  - `frontend/app/knowledge-base/page.tsx` - Add search interface with TextInput, search state management, debounced search, search results display, clear search functionality
  - `frontend/src/lib/api/articles.ts` - Add `search()` API method with query parameters (already exists in base-version)
- **Frontend Tasks:**
  - Build search interface with real-time suggestions
  - Create search results page with filtering
  - Add search highlighting in results
  - Implement pagination for search results
  - Add search history/recent searches

### Feature 4 - AI Ticket Summary
- **Branch:** `enhancement-l1-ai-ticket-summary`
- **Feature Area:** AI Features
- **Affected Roles:** Agents
- **Technology Stack:** FastAPI, LangChain, OpenAI API, Next.js
- **Issue:** Agents need quick overview of long ticket conversations
- **Description:** Generate AI-powered summaries of ticket conversations for agent efficiency
- **Impact:** Faster ticket processing, improved agent productivity
- **Learning Goals:** AI API integration, prompt engineering, async processing
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add AI summary section with Brain/Sparkles icons, summary generation button, loading states, summary display component with timestamp
  - `frontend/src/app/shared/types/ticket.ts` - Add Ticket interface fields: `aiSummary`, `summaryGeneratedAt`; Add `TicketSummaryResponse` interface
  - `frontend/src/lib/api/tickets.ts` - Add `generateSummary()` API method
- **Frontend Tasks:**
  - Add "Generate Summary" button to ticket details
  - Create summary display component
  - Add loading states for AI processing
  - Implement summary refresh functionality
  - Show summary timestamps and metadata

### Feature 5 - AI Closing Suggestions
- **Branch:** `enhancement-l1-ai-closing-suggestions`
- **Feature Area:** AI Features
- **Affected Roles:** Agents
- **Technology Stack:** FastAPI, LangChain, OpenAI API, Next.js
- **Issue:** Agents need assistance with appropriate closing comments
- **Description:** Provide context-aware AI suggestions for resolution comments when closing tickets
- **Impact:** Consistent closing documentation, improved resolution quality
- **Learning Goals:** Context-aware AI prompting, template-based responses
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add AI closing suggestions section in close ticket form, suggestion generation button, loading states, suggestion display with reason and comment, apply suggestion functionality
  - `frontend/src/app/shared/types/ticket.ts` - Add `ClosingCommentsResponse` interface with `reason` and `comment` fields
  - `frontend/src/lib/api/tickets.ts` - Add `generateClosingComments()` API method
- **Frontend Tasks:**
  - Add AI suggestions panel to ticket closing modal
  - Create suggestion selection interface

### Level 2 Features (Intermediate Features)

#### Feature 1 - File Attachments
* **Branch:** `enhancement-l2-file-attachments`
* **Feature Area:** File Management
* **Affected Roles:** Users, Agents
* **Technology Stack:** FastAPI, MongoDB GridFS, Next.js
* **Issue:** Users need ability to attach files to tickets and comments
* **Description:** Enable file uploads with security validation, preview, and GridFS storage
* **Impact:** Better issue documentation, reduced back-and-forth communication
* **Learning Goals:** File handling in FastAPI, GridFS, security validation

#### Feature 2 - SLA with Automation
* **Branch:** `enhancement-l2-sla-automation`
* **Feature Area:** SLA Management
* **Affected Roles:** Agents, Administrators
* **Technology Stack:** FastAPI, MongoDB, Celery, N8N, Next.js
* **Issue:** Need automatic SLA tracking with escalation workflows
* **Description:** Implement SLA monitoring with background tasks and automatic escalations
* **Impact:** Improved service levels, automatic priority management
* **Learning Goals:** Background task processing, time-based automation, Celery integration

#### Feature 3 - AI Document Metadata Suggestions
* **Branch:** `enhancement-l2-ai-metadata-suggestions`
* **Feature Area:** Knowledge Base AI
* **Affected Roles:** Agents, Content Creators
* **Technology Stack:** FastAPI, LangChain, OpenAI API, MongoDB, Next.js
* **Issue:** Content creators need assistance with proper categorization
* **Description:** AI-powered suggestions for categories, tags, and metadata when creating KB articles
* **Impact:** Better organized knowledge base, consistent categorization
* **Learning Goals:** Content analysis, metadata extraction, classification models

#### Feature 4 - Advanced Ticket States and Progress Tracking
* **Branch:** `enhancement-l2-advanced-states`
* **Feature Area:** Ticket State Management
* **Affected Roles:** Users, Agents
* **Technology Stack:** FastAPI, MongoDB, Next.js
* **Issue:** Need detailed progress tracking beyond basic open/closed states
* **Description:** Enhanced state machine with progress indicators and automatic transitions
* **Impact:** Better visibility into ticket progress, improved workflow management
* **Learning Goals:** State machine implementation, progress calculation, visual indicators

#### Feature 5 - Automatic Agent Assignment using AI
* **Branch:** `enhancement-l2-ai-agent-assignment`
* **Feature Area:** Agent Assignment
* **Affected Roles:** Agents, Administrators
* **Technology Stack:** FastAPI, LangChain, MongoDB, N8N, Next.js
* **Issue:** Need intelligent agent assignment based on skills and availability
* **Description:** Basic AI-powered assignment considering agent skills, availability, and workload
* **Impact:** Better workload distribution, faster ticket resolution
* **Learning Goals:** Skills matching algorithms, load balancing, AI decision making

### Level 3 Features (Advanced Features)

#### Feature 1 - Chat with Knowledge Base
* **Branch:** `enhancement-l3-kb-chat`
* **Feature Area:** AI-Powered Search
* **Affected Roles:** Users, Agents
* **Technology Stack:** FastAPI, LangChain, Vector Database, OpenAI API, Next.js
* **Issue:** Users need conversational interface to find relevant KB content
* **Description:** RAG implementation allowing natural language queries against knowledge base
* **Impact:** Dramatically improved self-service capabilities, reduced agent workload
* **Learning Goals:** Vector embeddings, RAG architecture, conversational AI

#### Feature 2 - Analytics Dashboard
* **Branch:** `enhancement-l3-analytics-dashboard`
* **Feature Area:** Reporting and Analytics
* **Affected Roles:** Agents, Administrators, Management
* **Technology Stack:** FastAPI, MongoDB, Chart.js, WebSockets, Next.js
* **Issue:** Management needs comprehensive insights into ticket system performance
* **Description:** Real-time dashboard with performance metrics, trends, and data visualization
* **Impact:** Data-driven decision making, performance optimization insights
* **Learning Goals:** Complex MongoDB aggregation, real-time visualization, advanced charts

#### Feature 3 - Escalations and Automatic Reassignments
* **Branch:** `enhancement-l3-escalation-reassignment`
* **Feature Area:** Workflow Automation
* **Affected Roles:** Agents, Administrators
* **Technology Stack:** FastAPI, MongoDB, Celery, N8N, Next.js
* **Issue:** Need sophisticated escalation workflows with automatic reassignment
* **Description:** Multi-level escalation chains with complex criteria and automatic routing
* **Impact:** Ensures critical issues get proper attention, prevents tickets from being forgotten
* **Learning Goals:** Complex workflow automation, multi-level escalation logic

#### Feature 4 - NLP Sentiment Analysis
* **Branch:** `enhancement-l3-nlp-sentiment`
* **Feature Area:** Advanced AI Analytics
* **Affected Roles:** Agents, Administrators
* **Technology Stack:** FastAPI, LangChain, OpenAI API, MongoDB, Next.js
* **Issue:** Need to identify customer satisfaction and emotional tone in communications
* **Description:** Real-time sentiment analysis with trend tracking and automated responses
* **Impact:** Proactive customer satisfaction management, early identification of escalation risks
* **Learning Goals:** Advanced NLP techniques, sentiment scoring, trend analysis

#### Feature 5 - Advanced AI Agent Assignment with Workload Consideration
* **Branch:** `enhancement-l3-advanced-ai-assignment`
* **Feature Area:** Intelligent Assignment
* **Affected Roles:** Agents, Administrators
* **Technology Stack:** FastAPI, LangChain, MongoDB, Machine Learning Models, N8N, Next.js
* **Issue:** Need sophisticated assignment considering multiple factors and predictive analytics
* **Description:** ML-powered assignment with performance history, workload optimization, and predictions
* **Impact:** Optimal agent utilization, predictive workload management, improved performance
* **Learning Goals:** Advanced ML algorithms, multi-factor optimization, performance prediction

---

## Ticketing System Application Bugs

### Level 1 Bugs

### Bug 1 - Navigation broken links
- **Branch:** `bug-l1-navigation-broken-links`
- **Feature Area:** Navigation System
- **Affected Roles:** Users, Agents
- **Technology Stack:** Next.js
- **Issue:** Several sidebar navigation links contain typos or incorrect paths leading to 404 pages
- **Description:** Categories link has typo '/categoires', Profile link uses wrong path '/user-profile', Knowledge Base for users uses '/kb' instead of '/knowledge-base'
- **Impact:** Users cannot navigate to key sections of the application, broken user experience
- **Root Cause:** Typos and incorrect URL paths in sidebar navigation configuration
- **Files to Fix:**
  - `frontend/src/app/shared/components/Sidebar.tsx` - Fix href paths in sidebarItems array
- **Frontend Fix:** Correct the href paths: '/categoires' → '/categories', '/user-profile' → '/profile', '/kb' → '/knowledge-base'

### Bug 2 - Category update page doesn't save changes
- **Branch:** `bug-l1-category-update-failure`
- **Feature Area:** Category Management
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, MongoDB, Next.js
- **Issue:** Category edit form appears to save but changes aren't persisted to database
- **Description:** Users edit category names/descriptions but changes revert after page refresh
- **Impact:** Administrators cannot properly manage category structure, wasted time
- **Root Cause:** Update API call not being made despite form submission appearing successful
- **Files to Fix:**
  - `frontend/src/app/features/categories/CategoriesList.tsx` - Uncomment the `categoriesApi.update()` call in handleSubmit function (lines 149-152)
- **Frontend Fix:** Ensure category update API is actually called and properly handles responses

### Bug 3 - Comment timestamps display in UTC instead of user timezone
- **Branch:** `bug-l1-comment-timezone`
- **Feature Area:** Comment System
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, Next.js
- **Issue:** All comment timestamps show in UTC time regardless of user's local timezone
- **Description:** Comments show confusing timestamps that don't match user's local time
- **Impact:** Users confused about when comments were made, affects communication timing
- **Root Cause:** Frontend not converting UTC timestamps to user's local timezone
- **Files to Fix:**
  - `frontend/src/lib/utils/date.ts` - Replace `formatFullDateTime()` function with proper timezone conversion (remove UTC forcing on lines 46 and 55-56)
- **Frontend Fix:** Implement timezone conversion, add user timezone preference setting

### Bug 4 - Duplicate tickets created on single submission
- **Branch:** `bug-l1-duplicate-ticket-creation`
- **Feature Area:** Ticket Creation
- **Affected Roles:** Users
- **Technology Stack:** FastAPI, Next.js
- **Issue:** Single ticket submission creates two identical tickets in the system
- **Description:** Form submits request twice to backend, resulting in duplicate tickets from single user action
- **Impact:** Agents work on duplicate issues, wasted effort, customer confusion
- **Root Cause:** Frontend makes duplicate API calls on single form submission
- **Files to Fix:**
  - `frontend/src/app/features/tickets/CreateTicketForm.tsx` - Add form submission state management to prevent double-submit
- **Frontend Fix:** Ensure only one API call is made per form submission, add request deduplication

### Bug 5 - Knowledge Base search returns no results
- **Branch:** `bug-l1-kb-search-failure`
- **Feature Area:** Knowledge Base
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, MongoDB, Next.js
- **Issue:** Knowledge Base search always returns empty results regardless of query
- **Description:** Search functionality appears to work but never finds any articles
- **Impact:** Users cannot find help documents, increased support tickets
- **Root Cause:** Search API call not properly formatted or missing search parameters
- **Files to Fix:**
  - `frontend/app/knowledge-base/page.tsx` - Uncomment the actual API call `articlesApi.search({ q: query })` in handleSearch function (line 53-54)
- **Frontend Fix:** Correct search API integration, ensure search terms are properly passed to backend

### Level 2 Bugs

#### Bug 1 - Category dropdown doesn't refresh after new category creation
* **Branch:** `bug-l2-category-dropdown-refresh`
* **Feature Area:** Category Management
* **Affected Roles:** Agents, Administrators
* **Technology Stack:** FastAPI, Next.js, MongoDB
* **Issue:** Newly created categories don't appear in ticket creation dropdown until page refresh
* **Description:** Users create new categories but cannot immediately use them in ticket forms
* **Impact:** Users forced to refresh page, disrupted workflow
* **Root Cause:** Category cache not invalidated after creation

### Bug 2 - SLA deadline calculations ignore weekends and holidays
- **Branch:** bug-l2-sla-weekend-calculation
- **Feature Area:** SLA Management
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, MongoDB, Celery
- **Issue:** SLA deadlines calculate business days incorrectly by including weekends and holidays
- **Description:** When SLA automation calculates response deadlines, it counts Saturday/Sunday and company holidays as business days, making deadlines unrealistic
- **Impact:** Agents receive false SLA breach warnings, SLA metrics are inaccurate, unrealistic expectations set
- **Root Cause:** Business day calculation logic doesn't account for weekend/holiday exclusions

#### Bug 3 - Email notifications sent to inactive user accounts
* **Branch:** `bug-l2-inactive-user-notifications`
* **Feature Area:** Notification System
* **Affected Roles:** Users, Agents, Administrators
* **Technology Stack:** FastAPI, N8N, SMTP
* **Issue:** System continues sending notifications to users marked as inactive/disabled
* **Description:** Disabled employees still receive ticket notifications in their email
* **Impact:** Unnecessary email traffic, potential security concerns
* **Root Cause:** Notification service not checking user active status

#### Bug 4 - Advanced search filters reset when navigating between pages
* **Branch:** `bug-l2-search-filter-persistence`
* **Feature Area:** Search & Filtering
* **Affected Roles:** Users, Agents
* **Technology Stack:** Next.js, FastAPI
* **Issue:** Applied search filters disappear when moving between search result pages
* **Description:** Users lose their search criteria when paginating through results
* **Impact:** Users must re-enter search criteria repeatedly
* **Root Cause:** Filter state not preserved in URL parameters

#### Bug 5 - File attachments show incorrect file size in preview
* **Branch:** `bug-l2-file-size-display`
* **Feature Area:** File Management
* **Affected Roles:** Users, Agents
* **Technology Stack:** FastAPI, MongoDB GridFS, Next.js
* **Issue:** Attachment preview displays wrong file sizes (showing bytes as MB)
* **Description:** 1KB file shows as "1MB" in attachment list
* **Impact:** Users confused about actual file sizes, may avoid downloading
* **Root Cause:** Unit conversion error in file size display logic

### Level 3 Bugs

#### Bug 1 - Ticket export CSV includes HTML tags in description field
* **Branch:** `bug-l3-csv-export-html-tags`
* **Feature Area:** Reporting & Export
* **Affected Roles:** Agents, Administrators, Management
* **Technology Stack:** FastAPI, Next.js
* **Issue:** Exported ticket data contains unescaped HTML markup in text fields
* **Description:** CSV export shows <p>Issue description</p> instead of clean text
* **Impact:** Exported data difficult to read and analyze in spreadsheet applications
* **Root Cause:** HTML content not being stripped before CSV generation

#### Bug 2 - Dashboard refresh rate inconsistent across widgets
* **Branch:** `bug-l3-dashboard-refresh-inconsistency`
* **Feature Area:** Dashboard
* **Affected Roles:** Agents, Administrators, Management
* **Technology Stack:** Next.js, WebSockets, FastAPI
* **Issue:** Different dashboard widgets update at different intervals
* **Description:** Ticket count updates every 30 seconds while charts update every 5 minutes
* **Impact:** Dashboard shows inconsistent data snapshots, minor confusion
* **Root Cause:** Each widget has independent refresh logic

#### Bug 3 - Knowledge Base articles missing creation date in search results
* **Branch:** `bug-l3-kb-search-missing-dates`
* **Feature Area:** Knowledge Base
* **Affected Roles:** Users, Agents
* **Technology Stack:** FastAPI, MongoDB, Next.js
* **Issue:** KB search results don't show when articles were created or last updated
* **Description:** Users cannot determine if search results contain current information
* **Impact:** Users may rely on outdated information, slightly reduced usefulness
* **Root Cause:** Date fields not included in search result formatting

#### Bug 4 - Ticket auto-close notification uses wrong timezone
* **Branch:** `bug-l3-autoclose-timezone`
* **Feature Area:** Automation
* **Affected Roles:** Users, Agents
* **Technology Stack:** FastAPI, N8N, Celery
* **Issue:** Auto-close notifications show UTC time instead of user's local timezone
* **Description:** Users receive notifications with confusing timestamps
* **Impact:** Minor user experience issue with time display
* **Root Cause:** Timezone conversion missing in notification template

#### Bug 5 - Agent availability status doesn't sync across browser tabs
* **Branch:** `bug-l3-agent-status-sync`
* **Feature Area:** Agent Management
* **Affected Roles:** Agents
* **Technology Stack:** Next.js, WebSockets, FastAPI
* **Issue:** Setting status to "Away" in one browser tab doesn't update other open tabs
* **Description:** Agents show inconsistent availability status across multiple sessions
* **Impact:** Minor confusion about actual agent availability
* **Root Cause:** Status changes not broadcasted to other user sessions