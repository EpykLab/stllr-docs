---
title: Understanding projects in Stellarbridge
description: Learn how projects organize files, relationships, policies, approvals, and activity in Stellarbridge.
video_status: script
---

# Understanding projects in Stellarbridge

Use projects to organize files, access, and sharing around a clear workspace,
set of relationships, and policy context.

## Production brief

- **Audience:** Organization administrators, SurfaceAdmins, and Drive users
  who need to understand the project model
- **Outcome:** Viewers can explain what a project contains, choose between an
  organization-only or partner-scoped project, and navigate a project
  workspace
- **Target runtime:** 4 minutes 30 seconds
- **Narration length:** 505 words, approximately 3 minutes 36 seconds at 140
  words per minute; allow the remaining time for interface transitions and
  deliberate pauses
- **Prerequisites:** Read access to Projects or Drive; the SurfaceAdmin role is
  required to create or change projects
- **Demo starting state:** A synthetic organization with an organization-only
  project named **Internal Compliance Review**, a partner named **Acme CNC**,
  and a partner-scoped project named **Prototype Exchange**. Use synthetic
  files and identities only.
- **Related guide:** [Using the Drive](/docs/guides/drive/)
- **Narrative mode:** Engineer Peer

## Script

### 0:00–0:25 — Define the project

**Narration**

Use projects to organize files, access, and sharing around a clear workspace,
set of relationships, and policy context. A project is more than a folder. It
brings the files, people, partners, policies, approvals, and activity for a
body of work into one explicit boundary.

**On screen**

Open **Projects**. Start on the project catalog, then highlight the page text:
“A project brings its files, partners, people, policies, approvals, and
activity into one understandable workspace.”

**Production notes**

Use a clean demo tenant. Keep organization names, partner names, identities,
and files synthetic.

### 0:25–1:05 — Show the project-centered model

**Narration**

Stellarbridge Drive is project-centered. Files do not live in one global
folder tree. You select a project first, then work with the folders and files
inside that workspace.

That project context stays attached as you move between files, people,
policies, approvals, and activity. It gives Stellarbridge the information
needed to resolve the organization, any partner relationships, and the policy
catalog that applies to the work.

**On screen**

Open **Drive**. Show the **Open a project** workspace picker and its description:
“Projects keep files, people, and policies in one workspace.” Select **Internal
Compliance Review**, show its empty or synthetic folder tree, then return to
**Projects**.

### 1:05–1:45 — Explain why projects are required

**Narration**

This boundary matters because access is not just a property of a user or a
file. The same person may participate in different work under different
relationships and policies.

A project makes that context explicit. It separates internal work from work
shared with a counterparty. It also gives policy evaluation, approval routing,
and audit activity a stable project reference. Logs can show what happened;
the project and its applicable controls shape what is allowed to happen.

**On screen**

Return to the project catalog. Show **Internal Compliance Review** beside
**Prototype Exchange**. Highlight the **Sharing** or **Partner access** column,
then open one project and show its **Overview** and **Activity** tabs.

### 1:45–2:40 — Compare organization-only and partner-scoped projects

**Narration**

Every project has one of two relationship scopes.

An organization-only project has no partners. Use it for internal work such as
an audit review, a policy library, or an internal investigation. Its Drive
objects use policies from the organization catalog.

A partner-scoped project is connected to one or more partners. Use it when the
work crosses an organizational boundary, such as a supplier exchange or a
joint diligence process. Its Drive context includes the selected partner
relationships, and policies must come from the matching partner catalog.

Connecting a partner does not grant every person unrestricted access. It
establishes the relationship context. Roles and the applicable policy versions
still determine which actions can occur.

**On screen**

Open **Internal Compliance Review** and highlight **Organization only** and
**No external access**. Then open **Prototype Exchange** and show its connected
partner, **Acme CNC**. On the project workspace, open **People & partners** and
then **Policies**. Keep policy outcomes out of frame unless the demo policies
have been verified.

### 2:40–3:30 — Create a project deliberately

**Narration**

To create a project, select **Create project** from the Projects page. Give it
a clear name and, when useful, a stable slug.

Choose **Organization-only project** when the work stays internal. Otherwise,
assign one or more existing partners. If the project contains electronic
protected health information, select **Contains ePHI** so future project audit
activity carries that classification.

After creation, assign a project data custodian when gated actions require
approval. The custodian receives approval requests for that project. Without
an assigned custodian, gated actions may be blocked.

**On screen**

From **Projects**, select **Create project**. In the **Create project** panel,
show **Name**, **Slug**, **Contains ePHI**, **Organization-only project**, and
**Assign partners**. Do not submit the form. Return to **Internal Compliance
Review**, then highlight **Project data custodian** and **Assign custodian** on
the **Overview** tab.

### 3:30–4:15 — Read the complete project context

**Narration**

Open a project to see its complete context. **Overview** summarizes its setup
and relationships. **Files** carries the project into the full Drive
workspace. **People & partners** shows the external relationships connected to
the project. **Policies** shows the versions and applicability reported for
that scope. **Activity** provides the project-focused operational history.

These views do not replace authorization. They make the current context
observable, while roles and policy enforcement continue to determine whether
an action is allowed.

**On screen**

Open **Prototype Exchange**. Move across the **Overview**, **Files**, **People &
partners**, **Policies**, and **Activity** tabs. Pause briefly on the project
name and the **Shared with 1 partner** status. Use **Open files** to show that
the project selection carries into Drive.

### 4:15–4:35 — Close with the design rule

**Narration**

Create a project around work that should share the same files, relationships,
policy context, approvals, and audit lens. When those boundaries need to be
independent, create a separate project. That keeps access explicit and makes it
clear where files belong and who they may be shared with.

**On screen**

Return to the project catalog. End on the two example projects with their
different relationship scopes visible.

## Resources

- [Using the Drive](/docs/guides/drive/) — Browse and manage files inside a
  project workspace
- [Bridge transfers and Drive access control](/docs/security/bridge-vs-drive-access/#projects-partner-scoped-vs-organization-only)
  — Understand project scope and policy tenancy
- [Managing policies](/docs/guides/managing-policies/) — Create and attach
  policies from the correct catalog
- [Role-based access control](/docs/security/rbac/) — Review who can view,
  create, and manage projects
- [Platform hands-on scenarios](/docs/training/platform-hands-on-scenarios/#phase-5--partners-and-groups)
  — Practice project, partner, and custodian workflows

## Review notes

- Confirm the recording tenant uses the current **Projects** experience and
  that the **Create project** handoff opens the fields shown in this script.
- Confirm the demo policy catalogs and project activity contain only synthetic,
  presentation-ready data before recording.
