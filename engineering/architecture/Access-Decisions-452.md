# Project access and archive decisions for #452

**12 December 2026.** Decision record in discussion order. These are agreed requirements. Implementation and verification are tracked separately.

[Issue #452](https://github.com/VolkovDani/project-creator/issues/452) · [Page history](https://github.com/VolkovDani/project-creator/wiki/Access-Decisions-452/_history) · [Русская версия](https://github.com/VolkovDani/project-creator/wiki/Access-Decisions-452-RU)

### Clarifications

- The list `PROJECT_CREATOR_ADMIN_USER_IDS` supersedes the original single `PROJECT_CREATOR_ADMIN_USER_ID` (37).
- Global settings are accessible from the user menu. Project settings live under Technical → Administration (5, 27–29).
- The last-admin rule applies after the first explicit appointment (8, 36). System status alone does not count.
- Revocation leaves project jobs running (25). Archiving cancels them (22).
- [#491](https://github.com/VolkovDani/project-creator/issues/491) was separated after question 14. System admins need diagnostics for missing and invalid settings without exposing values. Fatal startup errors remain in service logs. [#493](https://github.com/VolkovDani/project-creator/issues/493) covers per-user MCP accounts (32–33).

### Active project permissions

Each level inherits the preceding capabilities.

| Role | Capabilities |
| --- | --- |
| Viewer | Read project content and analysis results, search requirements. |
| Editor | Create, edit, import, archive and restore requirements, manage glossary and test cases, confirm classifications, start and cancel analysis. |
| Project administrator | Reindex, edit project name and description, manage participants, read project audit, archive and restore. |
| System administrator | Access all projects, manage global settings and grants, create projects, grant creation rights and read all audit events. |

### Questions and decisions

| No. | Question | Decision | Alternatives |
| --- | --- | --- | --- |
| 1 | Registration | Register on first sign-in with no projects by default. | Manual or pre-provisioned accounts. |
| 2 | Roles | Assign viewer, editor or administrator independently per project. | Two roles or custom permissions. |
| 3 | Identity header | PROJECT_CREATOR_USER_ID_HEADER selects the login header, default X-User-ID. A missing login in gateway mode yields 401. | Fixed name. |
| 4 | Creation | System administrators can grant and revoke creation. Default off. Creators become project admins. Revocation preserves existing roles. | System admins only or all users. |
| 5 | Administration scope | Separate global and project management. See 27–29 for final navigation. | One central or filtered list. |
| 6 | Profile data | Keep only the login as profile information. | Name, email, editable or mixed profiles. |
| 7 | Identifier | The gateway sends the unique login in one header. | Separate technical ID and login. |
| 8 | Admin delegation | Project admins may appoint or demote one another and themselves. Keep the last admin. See 36 for legacy projects. | Reserve appointment or demotion for system admins. |
| 9 | Deletion | No one may delete a project, including system admins. Only archive and restore. | Role-based deletion, special grant or deletion after archiving. |
| 10 | Archive permissions | Both project and system admins may archive and restore. | System only, split or separate grants. |
| 11 | Archive behavior | Use an Archive tab. Members retain read access to content and history. No edits or AI jobs. Membership remains manageable. | Hidden or editable archives. |
| 12 | Existing projects | Only system admins initially see legacy projects in gateway mode and can grant access. | Universal read access or default owner from environment. |
| 13 | Startup | PROJECT_CREATOR_AUTH_MODE defaults to local or explicitly selects gateway. Invalid gateway configuration stops startup. See 35. | Automatic detection or mandatory gateway. |
| 14 | Gateway trust | Isolate the application. The gateway replaces any incoming login. When configured, the additional secret header is mandatory. | Isolation only or always require a secret. |
| 15 | Directory | Project admins can browse and search all registered organization logins. This confers no additional project access. | Exact login or minimum three characters. |
| 16 | Blocking | Only the gateway blocks accounts. The application manages grants. | Local suspension retaining or revoking grants. |
| 17 | Audit | Log registration, creation grants, membership, role changes, archive and restore with time, actor, target, project and before/after values. Project admins see their project, system admins see all. Exclude sign-ins and views. | No audit or comprehensive activity logging. |
| 18 | Bulk management | System admins can select multiple users and projects, assigning a role per project. Project admins can add, change or remove members in bulk. | Single assignments or project-only batches. |
| 19 | Preview | Show before/after roles, additions, removals and unchanged rows. Allow corrections and exclusions. Deselect demotions by default. | Overwrite or skip existing roles. |
| 20 | Errors | Apply one transaction. Any failure rolls back the batch. Refresh and reconfirm stale previews. | Partial success or per-project transactions. |
| 21 | Role matrix | Use the matrix below. Only system admins control global model, token and application settings. | Restrict editor import and requirement archiving or allow reindexing and project editing. |
| 22 | Archive jobs | Preview active and pending counts. Cancel both on confirmation, retain results and never auto-resume on restore. | Block archive or drain work. |
| 23 | Casing | Lowercase logins for registration, search, grants, administrator checks and audit. | Case sensitivity or original display spelling. |
| 24 | Live changes | Authorize each request. Use SSE to refresh controls and lists, clear unavailable data, return to the list on revocation and switch to read-only on archive. | Reload or next request only. |
| 25 | Jobs after revocation | Project jobs continue. A user who lost permission loses control. Other editors or admins may cancel. | Cancel or prompt. |
| 26 | User menu | Top-right menu with login, system admin status, creation grant, current role, language and theme. Show roles on project cards and full access for system admins. | Login only or separate profile. |
| 27 | Placement | Clarification after choosing cards. Add an Administration card under the existing Technical section. | A separate tabbed page or sidebar. |
| 28 | Administration content | Shared section. Project admins see participants and project audit. System admins also see users, global grants, global audit and eventually diagnostics. Others see no card. | Separate participants and system-only sections. |
| 29 | Global entry | The system admin menu also opens global administration without any project, reusing the same components. | Require a project or add a home Technical section. |
| 30 | Assignment tools | Matrix for overview and individual edits, wizard for batches. Both share search, preview and atomic application. | Only one tool. |
| 31 | Leaving | Confirm in the menu. The last admin must delegate first. Preserve content, log the departure and require a new grant to return. | No self-service or viewers and editors only. |
| 32 | MCP now | Only a trusted, separately authorized integration gets system administrator privileges. Ordinary users do not inherit that access. | Delegation, service accounts or both. |
| 33 | Future MCP | Separate #493. One identity per user bound by internal ID, reserved name such as mcp-user with short hash on collision, current owner permissions, token issue and revocation, distinct audit. | Prepare tables or deliver in #452. |
| 34 | No projects | Explain how to contact an admin, offer login copying and show creation only if authorized. SSE updates the list. | Empty list or built-in requests. |
| 35 | Returning to local | Refuse local startup once users are registered. Preserve data and tell operators to use gateway. | Free switching or override flag. |
| 36 | Legacy projects without admins | Allow until first appointment. Show a global warning count and filter. Then enforce the last-admin rule. | Automatic assignment or mandatory wizard. |
| 37 | System administrators | Comma-separated PROJECT_CREATOR_ADMIN_USER_IDS with at least one login in gateway mode. Removal revokes global admin status while preserving explicit grants and roles. Environment only. | One admin or full revocation on replacement. |
| 38 | Participants | Separate explicit members and collapsible global access group. Explicitly assigned system admins appear in both. | Combine or hide system admins. |
| 39 | Unavailable link | “Project not found or you do not have access.” Return to the list without revealing names, data or members. | Reveal project and optionally administrator names. |
| 40 | Delivery | One issue #452 and one PR with parallel agents. Preserve decisions in the Wiki. Keep #491 and #493 separate. | Parent with subissues or several large issues. |

### Gateway settings example

```dotenv
PROJECT_CREATOR_AUTH_MODE=gateway
PROJECT_CREATOR_USER_ID_HEADER=X-User-ID
PROJECT_CREATOR_ADMIN_USER_IDS=admin.one,admin.two
PROJECT_CREATOR_GATEWAY_SECRET_HEADER=X-Gateway-Secret
PROJECT_CREATOR_GATEWAY_SECRET=
```

The logins are illustrative. With an empty secret, the gateway must still overwrite the identity header and direct client access must be prevented.
