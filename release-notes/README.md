# Release Notes Sample

## Product Changelog

This sample demonstrates release notes documentation for a SaaS application. It communicates product updates clearly to multiple audiences: end users, developers, and stakeholders.

**Documentation Type:** Release Notes / Changelog
**Audience:** Product users, developers, stakeholders
**Skills Demonstrated:** Concise writing, version tracking, breaking change communication, multi-audience awareness

---

# Release Notes

Stay up to date with the latest improvements to our platform. For detailed migration guides and API changes, see the [Developer Changelog](#developer-changelog).

---

## January 2024

### Version 4.2.0 — January 22, 2024

#### New Features

**Dashboard Redesign**
Your dashboard now loads 40% faster with a cleaner, more intuitive layout. Key metrics are front and center, and you can customize which widgets appear.
- Drag-and-drop widget arrangement
- New quick-action toolbar
- Dark mode now available (Settings > Appearance)

**Scheduled Reports**
Automatically receive reports in your inbox on the schedule you choose.
- Daily, weekly, or monthly delivery
- Choose recipients from your team
- Export as PDF, CSV, or Excel
- Set up in Reports > Schedule

**Two-Factor Authentication Improvements**
- Added support for hardware security keys (YubiKey, Google Titan)
- Backup codes now show which codes have been used
- Recovery flow simplified for lost devices

#### Improvements

- **Search** — Results now include matches from file contents, not just titles
- **Notifications** — New digest option sends one email per day instead of per event
- **Tables** — Added column resizing and row reordering
- **Mobile** — Pull-to-refresh added to all list views

#### Bug Fixes

- Fixed issue where exported CSV files showed incorrect timestamps in some time zones
- Fixed dashboard widgets not saving position after browser refresh
- Fixed rare case where notifications were sent for muted channels
- Fixed keyboard navigation in dropdown menus

---

### Version 4.1.2 — January 10, 2024

#### Security Update

This release includes important security fixes. We recommend updating immediately.

- Fixed authentication bypass vulnerability in SSO flow (CVE-2024-XXXXX)
- Improved rate limiting on login endpoints
- Added additional logging for suspicious account activity

#### Bug Fixes

- Fixed file uploads failing for files larger than 50MB
- Fixed incorrect character encoding in PDF exports
- Fixed "Save" button remaining disabled after clearing validation errors

---

## December 2023

### Version 4.1.0 — December 15, 2023

#### New Features

**Team Workspaces**
Collaborate with your team in shared workspaces with granular permissions.
- Create unlimited workspaces
- Invite members with Admin, Editor, or Viewer roles
- Share projects, files, and dashboards within workspaces

**API v2.0** (Beta)
Our new API is faster, more consistent, and easier to use. Key changes:
- RESTful design with predictable URLs
- Pagination on all list endpoints
- Webhook support for real-time updates
- Comprehensive error responses

> **Note:** API v1.0 will be deprecated on June 1, 2024. See the [migration guide](#migration-guides).

**Integrations**
- **Slack** — Get notifications in your Slack channels
- **Zapier** — Connect to 5,000+ apps with pre-built templates
- **Jira** — Sync tasks bidirectionally

#### Improvements

- **Performance** — Page load times reduced by 25% across the application
- **Accessibility** — Improved screen reader support and keyboard navigation
- **Onboarding** — New interactive tutorial for first-time users

#### Deprecations

| Feature | Deprecated | End of Life | Migration |
|---------|------------|-------------|-----------|
| API v1.0 | Dec 15, 2023 | Jun 1, 2024 | [Guide](#migration-guides) |
| Legacy export format | Dec 15, 2023 | Mar 1, 2024 | Use new export wizard |
| IE11 support | Dec 15, 2023 | Immediate | Use Chrome, Firefox, Safari, or Edge |

---

### Version 4.0.1 — December 5, 2023

#### Bug Fixes

- Fixed crash when uploading files with special characters in filename
- Fixed team member list not updating after removing a member
- Fixed date picker showing wrong month in Safari
- Fixed email notifications not respecting user timezone

---

## November 2023

### Version 4.0.0 — November 20, 2023

#### Breaking Changes

> **Important:** This major release includes breaking changes. Please review before upgrading.

**Authentication Changes**
- Sessions now expire after 7 days of inactivity (previously 30 days)
- All users will be logged out upon deployment
- API tokens created before Nov 1, 2023 must be regenerated

**Data Model Changes**
- `project.owner` field renamed to `project.created_by`
- `user.name` split into `user.first_name` and `user.last_name`
- Deleted items now purge after 30 days (previously retained indefinitely)

#### New Features

**Complete UI Overhaul**
We've rebuilt our interface from the ground up for speed and usability.
- Modern design with improved typography and spacing
- Consistent navigation across all sections
- Faster, smoother interactions

**Advanced Search**
Find anything instantly with our new search engine.
- Full-text search across all content
- Filter by date, type, owner, and custom fields
- Save searches for quick access
- Keyboard shortcut: `/` to open search

**Audit Log**
Enterprise customers now have access to detailed audit logs.
- Track all user actions
- Filter by user, action type, or date range
- Export logs for compliance reporting
- Retain logs for up to 7 years

#### Improvements

- **File storage** — Increased limit from 5GB to 25GB for all plans
- **Bulk actions** — Select multiple items to move, delete, or archive
- **Comments** — Added @mentions and emoji reactions

---

## Developer Changelog

Technical changes for developers integrating with our platform.

### API Changes — January 2024

#### New Endpoints

```
POST /v2/reports/schedule    Create a scheduled report
GET  /v2/reports/schedule    List scheduled reports
DELETE /v2/reports/schedule/{id}  Delete a scheduled report

POST /v2/auth/webauthn/register   Register a hardware security key
POST /v2/auth/webauthn/verify     Verify with hardware security key
```

#### Modified Endpoints

| Endpoint | Change | Migration |
|----------|--------|-----------|
| `GET /v2/users/{id}` | Added `security_keys` array to response | No action needed |
| `GET /v2/search` | Now searches file contents by default | Add `scope=metadata` to restore old behavior |
| `POST /v2/exports` | Added `timezone` parameter | Recommended for consistent timestamps |

#### Webhooks

New events available:
- `report.scheduled` — Scheduled report created
- `report.delivered` — Scheduled report sent
- `security_key.registered` — Hardware security key added
- `security_key.removed` — Hardware security key removed

---

### Breaking Changes Log

| Version | Change | Impact | Migration |
|---------|--------|--------|-----------|
| 4.0.0 | `project.owner` → `project.created_by` | API integrations | Update field references |
| 4.0.0 | `user.name` → `first_name` + `last_name` | API integrations | Update field references |
| 4.0.0 | Pre-Nov 2023 API tokens invalidated | API integrations | Regenerate tokens |
| 4.1.0 | API v1.0 deprecated | API integrations | Migrate to v2.0 by Jun 1, 2024 |

---

### Migration Guides

#### API v1.0 to v2.0 Migration

**Timeline:**
- December 15, 2023: v2.0 available, v1.0 deprecated
- March 1, 2024: v1.0 rate limits reduced
- June 1, 2024: v1.0 endpoints return 410 Gone

**Key Differences:**

| v1.0 | v2.0 |
|------|------|
| `/api/getUsers` | `GET /v2/users` |
| `/api/createProject` | `POST /v2/projects` |
| `?offset=10&limit=20` | `?page=2&per_page=20` |
| `{"error": "message"}` | `{"error": {"code": "...", "message": "..."}}` |

**Step-by-Step Migration:**

1. Update base URL from `api.example.com/api/` to `api.example.com/v2/`
2. Update authentication header from `X-API-Key` to `Authorization: Bearer`
3. Update endpoint names (see mapping table above)
4. Update pagination parameters
5. Update error handling for new error format
6. Test thoroughly in sandbox environment

Full migration guide: [docs.example.com/api/migration](https://docs.example.com/api/migration)

---

## Upcoming Features

We're working on these features for upcoming releases:

| Feature | Status | Expected |
|---------|--------|----------|
| Mobile app redesign | In development | Q1 2024 |
| AI-powered search suggestions | Beta testing | Q1 2024 |
| Custom branding for Enterprise | Planning | Q2 2024 |
| SCIM provisioning | Planning | Q2 2024 |

Want to request a feature? [Submit feedback](https://example.com/feedback)

---

## Notifications

Stay informed about releases:
- **Email** — [Subscribe to release notes](https://example.com/subscribe)
- **RSS** — [releases.example.com/feed.xml](https://releases.example.com/feed.xml)
- **Twitter** — [@ExampleUpdates](https://twitter.com/ExampleUpdates)
- **Status** — [status.example.com](https://status.example.com)

---

**Previous Releases:** [View full changelog archive](https://docs.example.com/changelog)
