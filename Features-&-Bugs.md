# Ticketing System Enhancements and Bugs

This document outlines all planned enhancements and bugs that will be implemented in separate branches as modular additions to the base ticketing system.

## Enhancement Structure
- **15 total enhancements** across 3 levels of complexity
- **5 enhancements per level** 
- Each enhancement in its own git branch
- Branches follow naming convention: `enhancement-l[1-3]-[feature-name]`

## Bug Structure  
- **15 total bugs** across 3 levels of complexity
- **5 bugs per level**
- Each bug in its own git branch
- Branches follow naming convention: `bug-l[1-3]-[bug-name]`

## Recent Updates
**Updated bug implementations:**
- `bug-l1-kb-duplicate-records` → `bug-l1-navigation-broken-links` (more suitable for Level 1)
- All bugs now include "Files to Fix" sections showing exactly which files students need to modify

**Enhanced documentation:**
- Added "Files to Modify" sections to all enhancements showing implementation locations
- Specified exact file paths and line numbers where applicable
- Included fix instructions for bug branches

---

# ENHANCEMENTS

## Level 1 Features (Foundation Features)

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
- **Description:** Implement frontend search interface utilizing existing backend search API with real-time search, filtering, and pagination
- **Impact:** Faster problem resolution, reduced duplicate tickets
- **Learning Goals:** Frontend search implementation, API integration, real-time search UX
- **Files to Modify:**
  - `frontend/app/knowledge-base/page.tsx` - Add search interface with TextInput, search state management, debounced search, search results display, clear search functionality
  - `frontend/src/app/shared/components/SearchBar.tsx` - Create reusable search component
  - `frontend/src/hooks/useDebounceSearch.ts` - Create debounced search hook
- **Frontend Tasks:**
  - Build search interface with real-time suggestions
  - Create search results page with filtering
  - Add search highlighting in results
  - Implement pagination for search results
  - Add search history/recent searches
  - Integrate with existing `articlesApi.search()` method

### Feature 4 - AI Ticket Summary
- **Branch:** `enhancement-l1-ai-ticket-summary`
- **Feature Area:** AI Features
- **Affected Roles:** Agents
- **Technology Stack:** FastAPI, LangChain, OpenAI API, Next.js
- **Issue:** Agents need quick overview of long ticket conversations
- **Description:** Frontend implementation for AI-powered ticket summaries utilizing existing backend endpoint `/tickets/{id}/summary`
- **Impact:** Faster ticket processing, improved agent productivity
- **Learning Goals:** AI API integration, async UI handling, loading states, error handling
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add AI summary section with Brain/Sparkles icons, summary generation button, loading states, summary display component with timestamp
  - `frontend/src/app/shared/types/ticket.ts` - Add Ticket interface fields: `aiSummary`, `summaryGeneratedAt`; Add `TicketSummaryResponse` interface
  - `frontend/src/lib/api/tickets.ts` - Add `generateSummary()` API method that calls existing backend endpoint
  - `frontend/src/app/shared/components/AISummaryCard.tsx` - Create AI summary display component
- **Frontend Tasks:**
  - Add "Generate Summary" button to ticket details
  - Create summary display component with loading states
  - Add loading states for AI processing
  - Implement summary refresh functionality
  - Show summary timestamps and metadata
  - Handle API errors gracefully

### Feature 5 - AI Closing Suggestions
- **Branch:** `enhancement-l1-ai-closing-suggestions`
- **Feature Area:** AI Features
- **Affected Roles:** Agents
- **Technology Stack:** FastAPI, LangChain, OpenAI API, Next.js
- **Issue:** Agents need assistance with appropriate closing comments
- **Description:** Frontend implementation for AI-powered closing comment suggestions utilizing existing backend endpoint `/tickets/{id}/closing_comments`
- **Impact:** Consistent closing documentation, improved resolution quality
- **Learning Goals:** AI API integration, form enhancement, suggestion UI patterns
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add AI closing suggestions section in close ticket form, suggestion generation button, loading states, suggestion display with reason and comment, apply suggestion functionality
  - `frontend/src/app/shared/types/ticket.ts` - Add `ClosingCommentsResponse` interface with `reason` and `comment` fields
  - `frontend/src/lib/api/tickets.ts` - Add `generateClosingComments()` API method that calls existing backend endpoint
  - `frontend/src/app/shared/components/AIClosingSuggestions.tsx` - Create closing suggestions component
- **Frontend Tasks:**
  - Add AI suggestions panel to ticket closing modal
  - Create suggestion selection interface
  - Add loading states and error handling
  - Implement suggestion acceptance/editing
  - Show suggestion reasoning and confidence

## Level 2 Features (Intermediate Features)

### Feature 1 - File Attachments
- **Branch:** `enhancement-l2-file-attachments`
- **Feature Area:** File Management
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, MongoDB GridFS, Next.js
- **Issue:** Users need ability to attach files to tickets and comments
- **Description:** Enable file uploads with security validation, preview, and GridFS storage
- **Impact:** Better issue documentation, reduced back-and-forth communication
- **Learning Goals:** File handling in FastAPI, GridFS, security validation
- **Files to Modify:**
  - `frontend/app/tickets/create/page.tsx` - Add file upload component to ticket creation
  - `frontend/app/tickets/[id]/page.tsx` - Add file attachment display and upload to comments
  - `frontend/src/app/shared/components/FileUpload.tsx` - Create reusable file upload component
  - `frontend/src/lib/api/files.ts` - Add file upload/download API methods
- **Frontend Tasks:**
  - Build drag-and-drop file upload component
  - Create file preview gallery
  - Add file type validation and size limits
  - Implement download functionality
  - Show upload progress and error handling

### Feature 2 - SLA with Automation
- **Branch:** `enhancement-l2-sla-automation`
- **Feature Area:** SLA Management
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, MongoDB, Celery, N8N, Next.js
- **Issue:** Need automatic SLA tracking with escalation workflows
- **Description:** Implement SLA monitoring with background tasks and automatic escalations
- **Impact:** Improved service levels, automatic priority management
- **Learning Goals:** Background task processing, time-based automation, Celery integration
- **Files to Modify:**
  - `frontend/app/admin/sla/page.tsx` - Create SLA configuration interface
  - `frontend/app/tickets/[id]/page.tsx` - Add SLA countdown timer component
  - `frontend/src/app/shared/components/SLATimer.tsx` - Create SLA countdown component
  - `frontend/src/lib/api/sla.ts` - Add SLA management API methods
- **Frontend Tasks:**
  - Create SLA configuration interface
  - Add SLA countdown timers to tickets
  - Build escalation notification system
  - Create SLA reporting dashboard
  - Add SLA breach indicators and alerts

### Feature 3 - AI Document Metadata Suggestions
- **Branch:** `enhancement-l2-ai-metadata-suggestions`
- **Feature Area:** Knowledge Base AI
- **Affected Roles:** Agents, Content Creators
- **Technology Stack:** FastAPI, LangChain, OpenAI API, MongoDB, Next.js
- **Issue:** Content creators need assistance with proper categorization
- **Description:** AI-powered suggestions for categories, tags, and metadata when creating KB articles
- **Impact:** Better organized knowledge base, consistent categorization
- **Learning Goals:** Content analysis, metadata extraction, classification models
- **Files to Modify:**
  - `frontend/app/knowledge-base/create/page.tsx` - Add AI suggestion panel to document creation
  - `frontend/src/app/shared/components/AIMetadataSuggestions.tsx` - Create AI suggestion component
  - `frontend/src/lib/api/ai-suggestions.ts` - Add AI suggestion API methods
  - `frontend/app/knowledge-base/edit/[id]/page.tsx` - Add metadata suggestion to edit form
- **Frontend Tasks:**
  - Add AI suggestion panel to document creation
  - Create metadata suggestion acceptance/rejection interface
  - Implement bulk metadata application
  - Add suggestion confidence indicators
  - Build metadata analytics dashboard

### Feature 4 - Advanced Ticket States and Progress Tracking
- **Branch:** `enhancement-l2-advanced-states`
- **Feature Area:** Ticket State Management
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, MongoDB, Next.js
- **Issue:** Need detailed progress tracking beyond basic open/closed states
- **Description:** Enhanced state machine with progress indicators and automatic transitions
- **Impact:** Better visibility into ticket progress, improved workflow management
- **Learning Goals:** State machine implementation, progress calculation, visual indicators
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add progress bar and state transition components
  - `frontend/src/app/shared/components/TicketProgressBar.tsx` - Create progress visualization component
  - `frontend/src/lib/utils/ticketStates.ts` - Enhance state machine with progress calculation
  - `frontend/app/tickets/page.tsx` - Add progress indicators to ticket list
- **Frontend Tasks:**
  - Create progress bar components for tickets
  - Build state transition interface
  - Add workflow visualization
  - Implement milestone tracking
  - Create progress analytics views

### Feature 5 - Automatic Agent Assignment using AI
- **Branch:** `enhancement-l2-ai-agent-assignment`
- **Feature Area:** Agent Assignment
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, LangChain, MongoDB, N8N, Next.js
- **Issue:** Need intelligent agent assignment based on skills and availability
- **Description:** Basic AI-powered assignment considering agent skills, availability, and workload
- **Impact:** Better workload distribution, faster ticket resolution
- **Learning Goals:** Skills matching algorithms, load balancing, AI decision making
- **Files to Modify:**
  - `frontend/app/admin/agents/page.tsx` - Add agent skills management interface
  - `frontend/app/tickets/[id]/page.tsx` - Add AI assignment suggestions display
  - `frontend/src/app/shared/components/AgentSkillsManager.tsx` - Create skills management component
  - `frontend/src/lib/api/ai-assignment.ts` - Add AI assignment API methods
- **Frontend Tasks:**
  - Create agent skills management interface
  - Build assignment suggestion display
  - Add assignment override functionality
  - Create workload visualization dashboard
  - Implement assignment analytics

## Level 3 Features (Advanced Features)

### Feature 1 - Chat with Knowledge Base
- **Branch:** `enhancement-l3-kb-chat`
- **Feature Area:** AI-Powered Search
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, LangChain, Vector Database, OpenAI API, Next.js
- **Issue:** Users need conversational interface to find relevant KB content
- **Description:** RAG implementation allowing natural language queries against knowledge base
- **Impact:** Dramatically improved self-service capabilities, reduced agent workload
- **Learning Goals:** Vector embeddings, RAG architecture, conversational AI
- **Files to Modify:**
  - `frontend/app/knowledge-base/chat/page.tsx` - Create main chat interface
  - `frontend/src/app/shared/components/ChatInterface.tsx` - Build reusable chat component
  - `frontend/src/lib/api/kb-chat.ts` - Add KB chat API methods
  - `frontend/src/hooks/useChatHistory.ts` - Create chat history management hook
- **Frontend Tasks:**
  - Build chat interface for KB queries
  - Create conversation history management
  - Add document citation and linking
  - Implement chat-to-ticket conversion
  - Build chat analytics dashboard

### Feature 2 - Real-Time Collaboration and Live Updates
- **Branch:** `enhancement-l3-realtime-collaboration`
- **Feature Area:** Real-Time Communication & Collaboration
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, WebSockets, MongoDB, Next.js, Socket.IO/native WebSockets
- **Issue:** Users and agents need real-time collaboration features for better communication and immediate updates
- **Description:** Comprehensive real-time system with live ticket updates, typing indicators, presence status, and collaborative editing
- **Impact:** Dramatically improved user experience, reduced page refreshes, better agent collaboration, immediate feedback
- **Learning Goals:** WebSocket implementation, real-time state management, connection handling, event broadcasting
- **Files to Modify:**
  - `backend/app/websockets/connection.py` - Create WebSocket connection handler and authentication
  - `backend/app/websockets/ticket_events.py` - Handle real-time ticket update events
  - `backend/app/websockets/presence.py` - Manage user presence and typing indicators
  - `frontend/src/hooks/useWebSocket.ts` - Create WebSocket connection hook
  - `frontend/src/contexts/RealtimeContext.tsx` - Create real-time context for state management
  - `frontend/app/tickets/[id]/page.tsx` - Add real-time updates, typing indicators, and live collaboration
  - `frontend/src/app/shared/components/TypingIndicator.tsx` - Create typing indicator component
  - `frontend/src/app/shared/components/PresenceIndicator.tsx` - Create user presence indicator
- **Frontend Tasks:**
  - Implement WebSocket connection management
  - Create real-time ticket status updates
  - Add typing indicators for comment composition
  - Build user presence indicators (online/offline/typing)
  - Implement live comment updates without page refresh
  - Add real-time assignment notifications
  - Create connection status indicators
  - Handle connection reconnection and error states

### Feature 3 - Escalations and Automatic Reassignments
- **Branch:** `enhancement-l3-escalation-reassignment`
- **Feature Area:** Workflow Automation
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, MongoDB, Celery, N8N, Next.js
- **Issue:** Need sophisticated escalation workflows with automatic reassignment
- **Description:** Multi-level escalation chains with complex criteria and automatic routing
- **Impact:** Ensures critical issues get proper attention, prevents tickets from being forgotten
- **Learning Goals:** Complex workflow automation, multi-level escalation logic
- **Files to Modify:**
  - `frontend/app/admin/escalations/page.tsx` - Create escalation rule configuration
  - `frontend/src/app/shared/components/EscalationRuleBuilder.tsx` - Build rule configuration component
  - `frontend/app/tickets/[id]/page.tsx` - Add escalation history display
  - `frontend/src/lib/api/escalations.ts` - Add escalation management API methods
- **Frontend Tasks:**
  - Create escalation rule configuration interface
  - Build escalation chain visualization
  - Add escalation history tracking
  - Implement escalation override controls
  - Create escalation performance metrics

### Feature 4 - NLP Sentiment Analysis
- **Branch:** `enhancement-l3-nlp-sentiment`
- **Feature Area:** Advanced AI Analytics
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, LangChain, OpenAI API, MongoDB, Next.js
- **Issue:** Need to identify customer satisfaction and emotional tone in communications
- **Description:** Real-time sentiment analysis with trend tracking and automated responses
- **Impact:** Proactive customer satisfaction management, early identification of escalation risks
- **Learning Goals:** Advanced NLP techniques, sentiment scoring, trend analysis
- **Files to Modify:**
  - `frontend/app/tickets/[id]/page.tsx` - Add sentiment indicators to tickets and comments
  - `frontend/src/app/shared/components/SentimentIndicator.tsx` - Create sentiment display component
  - `frontend/app/analytics/sentiment/page.tsx` - Create sentiment analytics dashboard
  - `frontend/src/lib/api/sentiment.ts` - Add sentiment analysis API methods
- **Frontend Tasks:**
  - Add sentiment indicators to tickets and comments
  - Create sentiment trend dashboard
  - Build sentiment-based filtering and alerts
  - Implement sentiment analytics reports
  - Add sentiment-driven escalation triggers

### Feature 5 - Advanced AI Agent Assignment with Workload Consideration
- **Branch:** `enhancement-l3-advanced-ai-assignment`
- **Feature Area:** Intelligent Assignment
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, LangChain, MongoDB, Machine Learning Models, N8N, Next.js
- **Issue:** Need sophisticated assignment considering multiple factors and predictive analytics
- **Description:** ML-powered assignment with performance history, workload optimization, and predictions
- **Impact:** Optimal agent utilization, predictive workload management, improved performance
- **Learning Goals:** Advanced ML algorithms, multi-factor optimization, performance prediction
- **Files to Modify:**
  - `frontend/app/admin/ml-assignment/page.tsx` - Create ML assignment algorithm configuration
  - `frontend/src/app/shared/components/PredictiveWorkloadDashboard.tsx` - Build workload prediction display
  - `frontend/app/analytics/assignment/page.tsx` - Create assignment performance analytics
  - `frontend/src/lib/api/ml-assignment.ts` - Add ML assignment API methods
- **Frontend Tasks:**
  - Create advanced assignment algorithm configuration
  - Build predictive workload dashboard
  - Add assignment performance analytics
  - Implement assignment optimization suggestions
  - Create ML model performance monitoring

---

# BUGS

## Level 1 Bugs

### Bug 1 - Navigation broken links
- **Branch:** `bug-l1-navigation-broken-links`
- **Feature Area:** Navigation System
- **Affected Roles:** Users, Agents
- **Technology Stack:** Next.js
- **Issue:** Several sidebar navigation links contain typos or incorrect paths leading to 404 pages
- **Description:** Categories link has typo '/categoires', Profile link uses wrong path '/user-profile', Knowledge Base for users uses '/kb' instead of '/knowledge-base'
- **Impact:** Users cannot navigate to key sections of the application, broken user experience
- **Root Cause:** Typos and incorrect URL paths in sidebar navigation configuration
- **How to Introduce:** Add typos and incorrect paths to navigation links
- **Files to Modify to Create Bug:**
  - `frontend/src/app/shared/components/Sidebar.tsx` - Change href paths to incorrect ones: '/categories' → '/categoires', '/profile' → '/user-profile', '/knowledge-base' → '/kb'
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
- **How to Introduce:** Comment out the actual API call while leaving form submission handling
- **Files to Modify to Create Bug:**
  - `frontend/src/app/features/categories/CategoriesList.tsx` - Comment out the `categoriesApi.update()` call in handleSubmit function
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
- **How to Introduce:** Force UTC timezone display instead of local timezone conversion
- **Files to Modify to Create Bug:**
  - `frontend/src/lib/utils/date.ts` - Add `.toUTCString()` or force UTC timezone in `formatFullDateTime()` function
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
- **How to Introduce:** Remove form submission state management and add duplicate API calls
- **Files to Modify to Create Bug:**
  - `frontend/src/app/features/tickets/CreateTicketForm.tsx` - Remove `isSubmitting` state checks and call API twice in handleSubmit
- **Files to Fix:**
  - `frontend/src/app/features/tickets/CreateTicketForm.tsx` - Add form submission state management to prevent double-submit
- **Frontend Fix:** Ensure only one API call is made per form submission, add request deduplication

### Bug 5 - Knowledge Base search returns no results
- **Branch:** `bug-l1-kb-search-failure`
- **Feature Area:** Knowledge Base
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, MongoDB, Next.js
- **Issue:** Knowledge Base search always returns empty results regardless of query
- **Description:** Search functionality appears to work but never finds any articles even though backend API works correctly
- **Impact:** Users cannot find help documents, increased support tickets
- **Root Cause:** Frontend not properly calling the search API or handling the response
- **How to Introduce:** Comment out the actual API call while keeping search UI functional
- **Files to Modify to Create Bug:**
  - `frontend/app/knowledge-base/page.tsx` - Comment out the API call `articlesApi.search({ q: query })` in handleSearch function
  - `frontend/src/hooks/useDebounceSearch.ts` - Remove actual search execution
- **Files to Fix:**
  - `frontend/app/knowledge-base/page.tsx` - Properly implement API call and result handling
  - `frontend/src/hooks/useDebounceSearch.ts` - Implement proper debounced search with API integration
- **Frontend Fix:** Correct search API integration, ensure search terms are properly passed to backend and results displayed

## Level 2 Bugs

### Bug 1 - Category dropdown doesn't refresh after new category creation
- **Branch:** `bug-l2-category-dropdown-refresh`
- **Feature Area:** Category Management
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, Next.js, MongoDB
- **Issue:** Newly created categories don't appear in ticket creation dropdown until page refresh
- **Description:** Users create new categories but cannot immediately use them in ticket forms
- **Impact:** Users forced to refresh page, disrupted workflow
- **Root Cause:** Category cache not invalidated after creation
- **How to Introduce:** Remove cache invalidation and state updates after category creation
- **Files to Modify to Create Bug:**
  - `frontend/src/app/features/tickets/CreateTicketForm.tsx` - Remove category cache invalidation logic
  - `frontend/src/app/features/categories/CategoriesList.tsx` - Remove state updates after category creation
- **Files to Fix:**
  - `frontend/src/app/features/tickets/CreateTicketForm.tsx` - Add category cache invalidation after creation
  - `frontend/src/app/features/categories/CategoriesList.tsx` - Implement real-time state updates
- **Frontend Fix:** Implement cache invalidation, real-time dropdown updates, optimistic UI updates

### Bug 2 - SLA deadline calculations ignore weekends and holidays
- **Branch:** `bug-l2-sla-weekend-calculation`
- **Feature Area:** SLA Management
- **Affected Roles:** Agents, Administrators
- **Technology Stack:** FastAPI, MongoDB, Celery
- **Issue:** SLA deadlines calculate business days incorrectly by including weekends and holidays
- **Description:** When SLA automation calculates response deadlines, it counts Saturday/Sunday and company holidays as business days, making deadlines unrealistic
- **Impact:** Agents receive false SLA breach warnings, SLA metrics are inaccurate, unrealistic expectations set
- **Root Cause:** Business day calculation logic doesn't account for weekend/holiday exclusions
- **How to Introduce:** Remove weekend/holiday exclusions from business day calculations
- **Files to Modify to Create Bug:**
  - `backend/src/services/sla.py` - Remove weekend/holiday checking in business day calculations
  - `backend/src/core/business_days.py` - Comment out holiday calendar integration
- **Files to Fix:**
  - `backend/src/services/sla.py` - Add proper business day calculation with weekend/holiday exclusions
  - `backend/src/core/business_days.py` - Implement holiday calendar integration
  - `frontend/app/admin/sla/page.tsx` - Add holiday configuration interface

### Bug 3 - Email notifications sent to inactive user accounts
- **Branch:** `bug-l2-inactive-user-notifications`
- **Feature Area:** Notification System
- **Affected Roles:** Users, Agents, Administrators
- **Technology Stack:** FastAPI, N8N, SMTP
- **Issue:** System continues sending notifications to users marked as inactive/disabled
- **Description:** Disabled employees still receive ticket notifications in their email
- **Impact:** Unnecessary email traffic, potential security concerns
- **Root Cause:** Notification service not checking user active status
- **How to Introduce:** Remove active status checking from notification queries
- **Files to Modify to Create Bug:**
  - `backend/src/services/notifications.py` - Remove `active: true` filter from user queries
  - `n8n/workflows/notification-workflow.json` - Remove active status checking in workflow
- **Files to Fix:**
  - `backend/src/services/notifications.py` - Add proper active status filtering for all notification queries
  - `n8n/workflows/notification-workflow.json` - Add active status validation in notification workflow
  - `frontend/app/admin/users/page.tsx` - Add user status indicators and notification preferences management

### Bug 4 - Advanced search filters reset when navigating between pages
- **Branch:** `bug-l2-search-filter-persistence`
- **Feature Area:** Search & Filtering
- **Affected Roles:** Users, Agents
- **Technology Stack:** Next.js, FastAPI
- **Issue:** Applied search filters disappear when moving between search result pages
- **Description:** Users lose their search criteria when paginating through results
- **Impact:** Users must re-enter search criteria repeatedly
- **Root Cause:** Filter state not preserved in URL parameters
- **How to Introduce:** Remove URL parameter preservation for search filters
- **Files to Modify to Create Bug:**
  - `frontend/app/tickets/page.tsx` - Remove URL query parameter handling for filters
  - `frontend/src/hooks/useSearchFilters.ts` - Remove URL state persistence logic
- **Files to Fix:**
  - `frontend/app/tickets/page.tsx` - Add URL query parameter handling for search filters
  - `frontend/src/hooks/useSearchFilters.ts` - Implement URL state persistence
  - `frontend/src/lib/utils/urlParams.ts` - Create URL parameter utility functions
- **Frontend Fix:** Implement URL state management, preserve filters in query parameters

### Bug 5 - File attachments show incorrect file size in preview
- **Branch:** `bug-l2-file-size-display`
- **Feature Area:** File Management
- **Affected Roles:** Users, Agents
- **Technology Stack:** FastAPI, MongoDB GridFS, Next.js
- **Issue:** Attachment preview displays wrong file sizes (showing bytes as MB)
- **Description:** 1KB file shows as "1MB" in attachment list
- **Impact:** Users confused about actual file sizes, may avoid downloading
- **Root Cause:** Unit conversion error in file size display logic
- **How to Introduce:** Introduce unit conversion errors in file size formatting
- **Files to Modify to Create Bug:**
  - `frontend/src/lib/utils/fileSize.ts` - Change unit conversion logic to display bytes as MB
  - `frontend/src/app/shared/components/FileUpload.tsx` - Use incorrect size formatting
- **Files to Fix:**
  - `frontend/src/lib/utils/fileSize.ts` - Correct file size formatting utility with proper unit conversion
  - `frontend/src/app/shared/components/FileUpload.tsx` - Apply correct file size formatting
  - `frontend/app/tickets/[id]/page.tsx` - Ensure consistent file size display

## Level 3 Bugs

### Bug 1 - WebSocket connection memory leaks cause server crashes
- **Branch:** `bug-l3-websocket-memory-leak`
- **Feature Area:** Real-Time Communication & Memory Management
- **Affected Roles:** All Users (System-wide impact)
- **Technology Stack:** WebSockets, FastAPI, Memory Management
- **Issue:** WebSocket connections are not properly cleaned up when clients disconnect, causing memory leaks and eventual server crashes
- **Description:** Server accumulates dead WebSocket connections in memory, leading to memory exhaustion and system instability under load
- **Impact:** Server becomes unstable, crashes under moderate load, real-time features become unreliable
- **Root Cause:** Missing connection cleanup logic and proper event listener removal
- **How to Introduce:** Remove connection cleanup logic and event listener cleanup from WebSocket handlers
- **Files to Modify to Create Bug:**
  - `backend/app/websockets/connection.py` - Remove connection cleanup and event listener removal
  - `backend/app/websockets/ticket_events.py` - Remove proper disconnection handling
- **Files to Fix:**
  - `backend/app/websockets/connection.py` - Add proper connection cleanup and memory management
  - `backend/app/websockets/ticket_events.py` - Implement proper disconnection event handling
  - `frontend/src/hooks/useWebSocket.ts` - Add proper cleanup in useEffect cleanup functions

### Bug 2 - Docker container resource limits cause FastAPI worker crashes
- **Branch:** `bug-l3-docker-worker-resource-limits`
- **Feature Area:** Docker Deployment & API Performance
- **Affected Roles:** All Users (API requests fail)
- **Technology Stack:** Docker, FastAPI, Gunicorn
- **Issue:** FastAPI workers crash due to insufficient CPU/memory allocation in Docker configuration
- **Description:** Under moderate load, API requests return 502 errors as workers exceed resource limits
- **Impact:** API becomes unreliable, users experience frequent errors
- **Root Cause:** Docker memory/CPU limits set too low for production workload
- **How to Introduce:** Set overly restrictive resource limits in docker-compose.yml
- **Files to Modify to Create Bug:**
  - `docker-compose.yml` - Add very low memory limits (64MB) and CPU limits (0.1) to backend service
- **Files to Fix:**
  - `docker-compose.yml` - Increase memory and CPU limits appropriately
  - `backend/Dockerfile` - Optimize worker configuration for containerized deployment

### Bug 3 - Concurrent ticket updates cause data race conditions
- **Branch:** `bug-l3-concurrent-update-race-condition`
- **Feature Area:** Concurrency & Data Integrity
- **Affected Roles:** Agents (when multiple agents work on same ticket)
- **Technology Stack:** MongoDB, FastAPI, Next.js
- **Issue:** Multiple agents updating the same ticket simultaneously causes data corruption
- **Description:** Comments disappear, status changes get overwritten, assignee changes lost
- **Impact:** Data loss, conflicting ticket states, agent confusion
- **Root Cause:** Missing optimistic locking and transaction handling
- **How to Introduce:** Remove version checking and atomic updates from ticket update operations
- **Files to Modify to Create Bug:**
  - `backend/src/api/v1/routes/tickets.py` - Remove any existing version/timestamp checking
  - `backend/src/models/ticket.py` - Remove version fields or atomic update logic
- **Files to Fix:**
  - `backend/src/api/v1/routes/tickets.py` - Add optimistic locking with version checking
  - `backend/src/models/ticket.py` - Add version field and atomic update methods
  - `frontend/app/tickets/[id]/page.tsx` - Add conflict resolution UI

### Bug 4 - Knowledge Base search index corruption causes inconsistent results
- **Branch:** `bug-l3-kb-search-index-corruption`
- **Feature Area:** Search Performance & Data Integrity
- **Affected Roles:** Users, Agents (KB search functionality)
- **Technology Stack:** MongoDB, Text Search, FastAPI, Next.js
- **Issue:** Knowledge Base search returns different results for identical queries
- **Description:** Search index gets corrupted during article updates, causing inconsistent/missing results
- **Impact:** Users cannot reliably find help articles, increased support burden
- **Root Cause:** Search index not properly maintained during article CRUD operations
- **How to Introduce:** Remove index rebuilding after article updates, add operations that bypass indexing
- **Files to Modify to Create Bug:**
  - `backend/src/api/v1/routes/articles.py` - Remove search index updates after article modifications
  - `backend/src/models/article.py` - Add direct database operations that bypass indexing
- **Files to Fix:**
  - `backend/src/api/v1/routes/articles.py` - Add proper index maintenance after all article operations
  - `backend/src/services/search.py` - Create search index consistency checking and rebuilding
  - `frontend/app/knowledge-base/page.tsx` - Add search result validation and fallback mechanisms

### Bug 5 - JWT token validation bypassed in WebSocket connections
- **Branch:** `bug-l3-websocket-jwt-bypass`
- **Feature Area:** Authentication & Security
- **Affected Roles:** All Users (Security vulnerability)
- **Technology Stack:** WebSockets, JWT, FastAPI, Next.js
- **Issue:** WebSocket connections don't properly validate JWT tokens, allowing unauthorized access to real-time updates
- **Description:** Users can connect to WebSocket endpoints and receive real-time ticket updates, typing indicators, and presence information without valid authentication
- **Impact:** Security vulnerability, unauthorized access to sensitive ticket data, potential data breaches
- **Root Cause:** WebSocket authentication middleware missing or improperly implemented
- **How to Introduce:** Comment out or remove JWT validation in WebSocket connection handlers
- **Files to Modify to Create Bug:**
  - `backend/app/websockets/connection.py` - Remove or comment out JWT validation logic in connection handler
  - `backend/src/core/security.py` - Add a bypass condition in WebSocket token validation
- **Files to Fix:**
  - `backend/app/websockets/connection.py` - Implement proper JWT validation for all WebSocket connections
  - `backend/src/core/security.py` - Add WebSocket-specific token validation middleware
  - `frontend/src/hooks/useWebSocket.ts` - Add proper authentication token handling for WebSocket connections
  - `frontend/src/contexts/RealtimeContext.tsx` - Add authentication state management for real-time features