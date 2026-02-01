# Architecture Overview

## MetricFlow

### MetricFlow
**context**

### Accounts
**context**

Business accounts and membership management.

### Agencies
**context**

Agency-specific features: team management, white-labeling, client account origination.

Dependencies:
- MetricFlow.Accounts

### Ai
**context**

LLM integration for chat, insights, and report generation.

Dependencies:
- MetricFlow.Metrics
- MetricFlow.Correlations
- MetricFlow.Dashboards

### Application
**context**

### Authorization
**context**

### Binary
**module**

### Correlations
**context**

Correlation calculations and analysis results.

Dependencies:
- MetricFlow.Metrics

### Dashboards
**context**

Visualizations and dashboard collections.

Dependencies:
- MetricFlow.Metrics

### DataSync
**context**

Sync scheduling, execution, and history tracking.

Dependencies:
- MetricFlow.Integrations
- MetricFlow.Metrics

### Integrations
**context**

OAuth connections to external platforms.

### Invitations
**context**

Invitation flow for granting account access.

### Mailer
**context**

### Metrics
**context**

Unified metric storage and retrieval.

### Repo
**context**

### UserPreferences
**context**

### Users
**context**

User authentication, registration, and session management.

### Vault
**context**


## MetricFlowWeb

### MetricFlowWeb
**context**

### Accept
**module**

Accept invitation flow.

Dependencies:
- MetricFlow.Invitations

### Chat
**module**

AI chat interface for data exploration.

Dependencies:
- MetricFlow.Ai

### Confirmation
**module**

### Connect
**module**

OAuth connection flow.

Dependencies:
- MetricFlow.Integrations

### CoreComponents
**context**

### Editor
**module**

Create/edit dashboards, arrange visualizations.

Dependencies:
- MetricFlow.Dashboards

### Editor
**module**

Create/edit individual visualizations.

Dependencies:
- MetricFlow.Dashboards

### Endpoint
**context**

### ErrorHTML
**context**

### ErrorJSON
**context**

### Gettext
**context**

### Goals
**module**

Configure goal metrics.

Dependencies:
- MetricFlow.Metrics

### Index
**module**

View correlation analysis (Raw and Smart modes), displays automated correlation results.

Dependencies:
- MetricFlow.Correlations

### Index
**module**

List and manage integrations, manual sync trigger.

Dependencies:
- MetricFlow.Integrations
- MetricFlow.DataSync

### Index
**module**

List user's accounts with switcher functionality.

Dependencies:
- MetricFlow.Accounts

### Index
**module**

List dashboards (user's and canned).

Dependencies:
- MetricFlow.Dashboards

### Insights
**module**

AI insights panel, suggestion feedback.

Dependencies:
- MetricFlow.Ai

### Layouts
**context**

### Login
**module**

### Members
**module**

Manage account members and permissions.

Dependencies:
- MetricFlow.Accounts

### PageController
**context**

### PageHTML
**context**

### Registration
**module**

### ReportGenerator
**module**

Natural language report generation.

Dependencies:
- MetricFlow.Ai

### Router
**context**

### Send
**module**

Send invitations to users/agencies.

Dependencies:
- MetricFlow.Invitations

### Settings
**module**

### Settings
**module**

Agency configuration: auto-enrollment, white-label.

Dependencies:
- MetricFlow.Agencies

### Settings
**module**

Account settings, ownership transfer, deletion.

Dependencies:
- MetricFlow.Accounts

### Show
**module**

View dashboard with visualizations.

Dependencies:
- MetricFlow.Dashboards

### SyncHistory
**module**

View sync status and history, shows automated daily sync results.

Dependencies:
- MetricFlow.DataSync

### Telemetry
**context**

### UserAuth
**context**

### UserSessionController
**context**

