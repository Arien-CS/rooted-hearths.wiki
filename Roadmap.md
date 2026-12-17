# Development Roadmap

Rooted Hearths follows an incremental release strategy.
Security, testing, and documentation are integrated
throughout development.

Release versions represent planned milestones rather than
guaranteed completion dates.

# Version 1.0 — Core Household Platform

## Phase 1 — Project Foundation

- [x] Project requirements and planning
- [x] GitHub repository
- [x] Architecture documentation
- [x] AI collaboration guidelines
- [x] Angular frontend
- [x] ASP.NET Core backend
- [x] API health endpoint
- [x] Frontend and backend communication
- [x] Frontend automated testing
- [x] Backend integration testing
- [x] GitHub Actions continuous integration
- [x] NuGet vulnerability auditing
- [x] npm vulnerability auditing
- [x] Dependabot integration
- [x] CodeQL static security analysis
- [x] Feature branch development workflow
- [x] Main branch ruleset configuration
- [ ] Verify secret scanning and push protection
- [ ] Select project license
- [ ] PostgreSQL configuration
- [ ] Entity Framework Core setup
- [ ] Database migrations
- [ ] Development and production environment separation
- [ ] Threat modeling

## Phase 2 — Authentication and Households

- [ ] Individual user accounts
- [ ] Secure authentication
- [ ] Secure password hashing
- [ ] Session management
- [ ] Multi-factor authentication
- [ ] Account recovery
- [ ] Invite-only registration
- [ ] Household creation
- [ ] Multiple household memberships
- [ ] Household switching
- [ ] Invitations and membership management
- [ ] Household roles and permissions
- [ ] Personal and shared data separation
- [ ] Server-side authorization
- [ ] Rate limiting
- [ ] Audit logging
- [ ] Automated authorization testing

## Phase 3 — Shared Infrastructure

- [ ] Real-time communication using SignalR
- [ ] Automatic synchronization between household members
- [ ] Concurrent edit handling
- [ ] Reconnection and synchronization recovery
- [ ] Device-local time zone display
- [ ] Recurring event time zone handling
- [ ] Soft deletion
- [ ] Deleted item restoration
- [ ] Permanent deletion
- [ ] Configurable data retention
- [ ] Data import infrastructure
- [ ] Data export infrastructure
- [ ] Notification infrastructure
- [ ] Future AI permission infrastructure
- [ ] Versioned user layout preferences

## Phase 4 — Home Dashboard

- [ ] Responsive dashboard
- [ ] Upcoming calendar events
- [ ] Upcoming work shifts
- [ ] Grocery list summaries
- [ ] Assigned tasks and chores
- [ ] Quick-add controls
- [ ] Modular widget architecture
- [ ] Rearrangeable widgets and shortcuts
- [ ] Individual user dashboard preferences

## Phase 5 — Shared Calendar

- [ ] Personal calendars
- [ ] Household calendars
- [ ] Daily calendar view
- [ ] Weekly calendar view
- [ ] Monthly calendar view
- [ ] Agenda view
- [ ] Recurring events
- [ ] All-day events
- [ ] Event editing and deletion
- [ ] Calendar visibility controls
- [ ] User and source-based event colors
- [ ] Calendar importing and exporting
- [ ] Current-device time zone conversion

## Phase 6 — Grocery Lists

- [ ] Multiple grocery lists
- [ ] Personal and shared lists
- [ ] Real-time item synchronization
- [ ] Quantities and units
- [ ] Completed item tracking
- [ ] Item editing and restoration

## Phase 7 — Tasks and Chores

- [ ] Personal tasks
- [ ] Shared household tasks
- [ ] Task assignments
- [ ] Due dates
- [ ] Recurring chores
- [ ] Completion tracking
- [ ] Dashboard integration

## Phase 8 — Personalization

- [ ] Private photo uploads
- [ ] Personal photo library
- [ ] Rotating photo headers
- [ ] Photo headers on every major page
- [ ] Gentle photo transitions
- [ ] Adjustable photo overlays and blur
- [ ] Adjustable header height
- [ ] User-selectable page backgrounds
- [ ] Preset color palettes
- [ ] Custom color selection
- [ ] Light, dark, and system themes
- [ ] Individual theme preferences
- [ ] Rearrangeable navigation shortcuts
- [ ] Long-press rearrangement mode
- [ ] Hide and unhide main shortcuts
- [ ] All Features menu
- [ ] Feature search
- [ ] Default layout restoration
- [ ] Accessible contrast and reduced motion

## Phase 9 — Calendar Integrations

### Microsoft Outlook

- [ ] Microsoft Graph integration
- [ ] Secure OAuth authentication
- [ ] Read-only calendar synchronization
- [ ] Configurable synchronization intervals
- [ ] Manual synchronization
- [ ] Secure token storage
- [ ] Duplicate event prevention

### Sling and External Calendars

- [ ] Generic iCalendar subscription support
- [ ] Sling personal work schedule importing
- [ ] Automatic schedule refresh
- [ ] Manual schedule synchronization
- [ ] Updated and cancelled shift reconciliation

Sling integration depends on the availability of a
personal calendar subscription through the employer.

### Integration Management

- [ ] Synchronization status
- [ ] Last successful synchronization
- [ ] Error reporting
- [ ] Calendar sharing permissions
- [ ] Integration disconnection
- [ ] Protection of external calendar URLs

## Phase 10 — Progressive Web Application

- [ ] Installable PWA
- [ ] Application manifest
- [ ] Application icons
- [ ] Mobile bottom navigation
- [ ] Desktop sidebar
- [ ] Responsive layouts
- [ ] Safe offline fallback
- [ ] Private data caching restrictions
- [ ] Cross-device testing
- [ ] iOS compatibility testing
- [ ] Android compatibility testing

## Phase 11 — Production Deployment

- [ ] Raspberry Pi 5 deployment
- [ ] SSD storage
- [ ] ARM64 compatibility testing
- [ ] Docker Compose configuration
- [ ] Secure HTTPS access
- [ ] Remote access without mandatory client VPN
- [ ] Private database networking
- [ ] Encrypted database backups
- [ ] Optional encrypted photo backups
- [ ] Off-device backup storage
- [ ] Backup restoration testing
- [ ] Performance monitoring
- [ ] Storage monitoring
- [ ] Production security assessment
- [ ] Installation documentation
- [ ] Fictional demonstration data
- [ ] Version 1.0 release

---

# Version 1.1 — Intelligence and Convenience

- [ ] AI household assistant
- [ ] Permission-based AI actions
- [ ] Human confirmation of sensitive AI actions
- [ ] AI-assisted calendar importing
- [ ] Schedule screenshot extraction
- [ ] Availability finder
- [ ] Daily and weekly household briefings
- [ ] Push notifications
- [ ] Event and task reminders
- [ ] Quiet hours
- [ ] Configurable notification preferences
- [ ] Two-way Outlook synchronization, where authorized
- [ ] Multiple dashboards
- [ ] Resizable widgets
- [ ] Device-specific layouts
- [ ] Household routines and shortcuts

---

# Version 1.2 — Household Management

## Food and Household Organization

- [ ] Recipe management
- [ ] Weekly meal planning
- [ ] Grocery list generation from recipes
- [ ] Pantry inventory
- [ ] Barcode support
- [ ] Shared notes
- [ ] Household maintenance tracking
- [ ] Household inventory
- [ ] Delivery tracking

## Memories and Digital Photo Frame

- [ ] Shared photo albums
- [ ] Memory timelines
- [ ] Raspberry Pi digital photo frame
- [ ] Automatic photo slideshow
- [ ] Remote control from the PWA
- [ ] Configurable slideshow speed
- [ ] Photo shuffle
- [ ] Display scheduling
- [ ] Optional date, weather, and calendar overlays
- [ ] Optional touchscreen dashboard

The initial physical display will use a lightweight,
display-only slideshow to minimize resource consumption.

---

# Version 1.3 — Finances and Relationships

## Finances

- [ ] Shared expense tracking
- [ ] Household budgets
- [ ] Savings goals
- [ ] Bill reminders
- [ ] Wishlists

## Relationships

- [ ] Anniversary reminders
- [ ] Date night ideas
- [ ] Shared bucket lists
- [ ] Private gift planning
- [ ] Love notes
- [ ] Shared memories
- [ ] Prayer and devotional features
- [ ] Travel planning

---

# Version 2.0 — Complete Customization

- [ ] Visual layout editor
- [ ] Completely customizable dashboards
- [ ] Configurable widgets
- [ ] Custom widget sizes
- [ ] Custom navigation layouts
- [ ] Typography customization
- [ ] Spacing customization
- [ ] Custom themes
- [ ] Layout templates
- [ ] Layout importing and exporting
- [ ] Layout sharing
- [ ] Backward-compatible layout migrations
- [ ] Widget extension documentation

---

# Version 3.0 — Voluntary Location Sharing

A major release dedicated to privacy-focused household
location sharing.

- [ ] OwnTracks-compatible integration
- [ ] Individual opt-in location sharing
- [ ] Real-time location map
- [ ] Last known location and update time
- [ ] Temporary location sharing
- [ ] Pause and resume sharing
- [ ] Revoke location access
- [ ] Saved locations
- [ ] Geofencing
- [ ] Arrival and departure notifications
- [ ] Optional trip history
- [ ] Configurable location retention
- [ ] Location data export
- [ ] Location data deletion
- [ ] Secure location storage
- [ ] Location-specific security assessment

Location sharing must remain voluntary, transparent,
and revocable. Background update frequency will depend
on device and operating system restrictions.

---

# Long-Term Feature Backlog

- Smart home integrations
- Encrypted household document storage
- Emergency information
- Homestead management
- Livestock management
- Garden planning
- Equipment maintenance
- Feed inventory
- 4-H project tracking

Features in the backlog are exploratory and are not
committed to a particular release.

Network-wide ad blocking and Pi-hole functionality
are outside the project's scope.