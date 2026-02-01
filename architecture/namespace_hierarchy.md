MetricFlow [context]
├── Accounts [context] Business accounts and membership management.
│   ├── Account [module]
│   ├── AccountsRepository [module]
│   ├── Member [module]
│   └── MembersRepository [module]
├── Agencies [context] Agency-specific features: team management, white-labeling, client account origination.
│   ├── AgenciesRepository [module] Agency feature operations
│   ├── AutoEnrollmentRule [module] Domain-based auto-enrollment config
│   └── WhiteLabelConfig [module] Branding: logo, colors, subdomain
├── Ai [context] LLM integration for chat, insights, and report generation.
│   ├── ChatMessage [module] Individual message: session_id, role, content
│   ├── ChatSession [module] Chat conversation: user_id, account_id, context
│   ├── Insight [module] Generated insight: account_id, correlation_id, content, type
│   ├── InsightsGenerator [module] Correlation-based insights
│   ├── LlmClient [module] LLM API integration
│   ├── ReportGenerator [module] Natural language to Vega-Lite
│   └── SuggestionFeedback [module] User feedback on suggestions
├── Application [context]
├── Authorization [context]
├── Correlations [context] Correlation calculations and analysis results.
│   ├── CorrelationJob [module] Scheduled/running correlation calculation
│   ├── CorrelationResult [module] Calculated correlation: account_id, metric_id, goal_metric_id, coefficient, optimal_lag, calculated_at
│   ├── CorrelationWorker [module] Oban worker for correlation calculations
│   └── CorrelationsRepository [module] Correlation queries
├── Dashboards [context] Visualizations and dashboard collections.
│   ├── Dashboard [module] Collection with name, owner_id, built_in (boolean for canned)
│   ├── DashboardVisualization [module] Junction: dashboard_id, visualization_id, position, size
│   ├── DashboardsRepository [module] Dashboard CRUD
│   ├── Visualization [module] Standalone Vega-Lite spec with name, owner_id, vega_spec, shareable
│   └── VisualizationsRepository [module] Visualization CRUD
├── DataSync [context] Sync scheduling, execution, and history tracking.
│   ├── DataProviders
│   │   ├── FacebookAds [module] Pulls Facebook Ads metrics
│   │   ├── GoogleAds [module] Pulls Google Ads metrics
│   │   ├── GoogleAnalytics [module] Pulls GA metrics
│   │   └── QuickBooks [module] Pulls financial data
│   ├── Scheduler [module] Daily sync scheduling (Oban)
│   ├── SyncHistory [module] Completed sync record with status, records_synced, errors
│   ├── SyncJob [module] Scheduled/running sync job
│   └── SyncWorker [module] Oban worker for sync execution
├── Encrypted
│   └── Binary [module]
├── Integrations [context] OAuth connections to external platforms.
│   ├── Integration [module]
│   ├── IntegrationRepository [module]
│   └── Providers
│       ├── Behaviour [module]
│       ├── GitHub [module]
│       └── Google [module]
├── Invitations [context] Invitation flow for granting account access.
│   ├── Invitation [module]
│   ├── InvitationNotifier [module]
│   └── InvitationRepository [module]
├── Mailer [context]
├── Metrics [context] Unified metric storage and retrieval.
├── Repo [context]
├── UserPreferences [context]
│   └── UserPreference [module]
├── Users [context] User authentication, registration, and session management.
│   ├── Scope [module]
│   ├── User [module]
│   ├── UserNotifier [module]
│   └── UserToken [module]
└── Vault [context]
MetricFlowWeb [context]
├── AccountLive
│   ├── Index [module] List user's accounts with switcher functionality.
│   ├── Members [module] Manage account members and permissions.
│   └── Settings [module] Account settings, ownership transfer, deletion.
├── AgencyLive
│   └── Settings [module] Agency configuration: auto-enrollment, white-label.
├── AiLive
│   ├── Chat [module] AI chat interface for data exploration.
│   ├── Insights [module] AI insights panel, suggestion feedback.
│   └── ReportGenerator [module] Natural language report generation.
├── CoreComponents [context]
├── CorrelationLive
│   ├── Goals [module] Configure goal metrics.
│   └── Index [module] View correlation analysis (Raw and Smart modes), displays automated correlation results.
├── DashboardLive
│   ├── Editor [module] Create/edit dashboards, arrange visualizations.
│   ├── Index [module] List dashboards (user's and canned).
│   └── Show [module] View dashboard with visualizations.
├── Endpoint [context]
├── ErrorHTML [context]
├── ErrorJSON [context]
├── Gettext [context]
├── IntegrationLive
│   ├── Connect [module] OAuth connection flow.
│   ├── Index [module] List and manage integrations, manual sync trigger.
│   └── SyncHistory [module] View sync status and history, shows automated daily sync results.
├── InvitationLive
│   ├── Accept [module] Accept invitation flow.
│   └── Send [module] Send invitations to users/agencies.
├── Layouts [context]
├── PageController [context]
├── PageHTML [context]
├── Router [context]
├── Telemetry [context]
├── UserAuth [context]
├── UserLive
│   ├── Confirmation [module]
│   ├── Login [module]
│   ├── Registration [module]
│   └── Settings [module]
├── UserSessionController [context]
└── VisualizationLive
    └── Editor [module] Create/edit individual visualizations.