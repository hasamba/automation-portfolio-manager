# Automation Portfolio Manager - PRD

## Problem Statement
Content creators in tech/cybersecurity domains often manage dozens of automations across multiple platforms (n8n, Zapier, GitHub Actions, Home Assistant, custom scripts, APIs). They lose track of what's running, when things were last updated, how automations interconnect, and struggle with documentation and monitoring of their automation ecosystem.

## Target Audience
- Content creators in AI, cybersecurity, DFIR, automation
- Tech professionals managing personal automation workflows  
- n8n enthusiasts with complex workflow portfolios
- Productivity hackers using multiple automation platforms

## Solution Overview
A single-page web application that serves as a centralized dashboard for cataloging, documenting, and monitoring all automation workflows across different platforms.

## Key Features

### 1. Automation Inventory Management
- Add automation entries with platform, name, description, status
- Categorize by purpose (Content, Security, Productivity, Monitoring, etc.)
- Track creation date, last update, next review date
- Import/export data as JSON

### 2. Visual Dashboard
- Statistics overview (total automations, by platform, by status)
- Recently added/updated automations
- Overdue review alerts
- Platform distribution charts

### 3. Detailed Tracking
- Platform integration (n8n, Zapier, GitHub Actions, Home Assistant, Custom)
- Status monitoring (Active, Paused, Broken, Testing)
- Dependencies between automations
- Resource links (documentation, code repos, workflow URLs)

### 4. Health Monitoring
- Review schedule management (set review intervals)
- Status tracking with visual indicators
- Maintenance alerts and notifications
- Backup/export capabilities

### 5. Documentation
- Rich text descriptions for each automation
- Screenshots/diagrams support (via external links)
- Version history tracking
- Tags and search functionality

## Technical Requirements

### Frontend
- Single-page HTML application
- Dark theme, modern UI
- Responsive design (desktop primary, mobile friendly)
- Local storage for data persistence
- No backend dependencies

### Data Storage
- Browser localStorage for persistence
- JSON export/import for backup
- No external database required

### UI/UX
- Clean, professional dark interface
- Intuitive navigation and filtering
- Quick actions for common tasks
- Visual status indicators

## Success Metrics
- User can track 20+ automations efficiently
- Clear overview of automation health at a glance
- Easy addition of new automations (< 30 seconds)
- Effective search and filtering capabilities
- Reliable data export/import functionality

## Future Enhancements
- Integration with platform APIs for automatic status checking
- Collaboration features for team automation management
- Advanced analytics and reporting
- Integration with monitoring tools
- Mobile app version