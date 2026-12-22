---
title: Administrator Guide - Directory Management
description: Configure your Federated Directory as an admin. Manage directories, integrations, company settings, and user provisioning from multiple sources.
head:
  - - link
    - rel: canonical
      href: https://docs.federated.directory/administrator/administrator
  - - meta
    - property: og:title
      content: Administrator Guide - Federated Directory
  - - meta
    - property: og:description
      content: Configure your Federated Directory as an admin. Manage directories, integrations, company settings, and user provisioning from multiple sources.
  - - meta
    - property: og:url
      content: https://docs.federated.directory/administrator/administrator
  - - meta
    - name: twitter:title
      content: Administrator Guide - Federated Directory
  - - meta
    - name: twitter:description
      content: Configure your Federated Directory as an admin. Manage directories, integrations, company settings, and user provisioning from multiple sources.
---

# Administrator guide

These pages explain how you, as an administrator, configure your Federated Directory: where your users come from, how they sign in, which apps they use, and how other systems connect to it.

When you sign up, you receive an administrator account in your first directory. With an administrator role you see the administrative items in the main menu, such as **Company**, **Directories** and the **Audit log**.

## Typical setup

1. **Connect your directories.** Create a [directory](/administrator/directories) for each source of users and keep it in sync with your identity provider, for example [Microsoft Entra ID](/administrator/microsoft/entra-id), [Google Workspace](/administrator/google/workspace), [Okta](/administrator/okta) or [OneLogin](/administrator/onelogin). Any other system can provision users through [SCIM 2.0](/administrator/scim).
2. **Set up single sign-on.** Let users sign in with their existing account via Microsoft, Google, [OpenID Connect](/administrator/oidc) or [SAML 2.0](/administrator/saml).
3. **Configure your company.** Add your logo, verified domains, session time, custom user attributes and subscription on the [Company](/administrator/company) page.
4. **Share contacts in groups.** Users share contact data with the members of their [groups](/groups), and each group defines which attributes are shared. Groups can contain members from multiple directories and organizations.
5. **Roll out the apps.** Give users access from the tools they already use: the [Teams app](/administrator/microsoft/teams-app), the [Outlook add-in](/administrator/microsoft/outlook-add-in), [Microsoft 365 Copilot](/administrator/microsoft/copilot), [Gemini Enterprise](/administrator/google/gemini-enterprise) or [ChatGPT](/administrator/openai/chatgpt).
6. **Connect other systems.** Create API keys and OAuth 2.0 applications on the [Integrations](/administrator/integrations) page.

## Administration

| Page                                         | What you manage                                                                                       |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [Directories](/administrator/directories)    | The directories in your tenant, how their users are synced or provisioned, and how they authenticate. |
| [Company](/administrator/company)            | Company profile, logo, verified domains, session time, custom user attributes and subscription.       |
| [Integrations](/administrator/integrations)  | API keys and OAuth 2.0 applications for connecting other services.                                    |
| [Audit logs](/administrator/auditlogs)       | Changes to company information, profiles, API keys and groups, plus a log per directory.              |

## Identity providers

| Provider                                                  | Single sign-on       | User sync          |
| --------------------------------------------------------- | -------------------- | ------------------ |
| [Microsoft Entra ID](/administrator/microsoft/entra-id)   | Microsoft accounts   | Automatic          |
| [Google Workspace](/administrator/google/workspace)       | Google accounts      | Automatic          |
| [Okta](/administrator/okta)                               | SAML                 | SCIM               |
| [OneLogin](/administrator/onelogin)                       | SAML                 | SCIM               |
| [OpenID Connect](/administrator/oidc)                     | Any OIDC provider    | —                  |
| [SAML 2.0](/administrator/saml)                           | Any SAML provider    | —                  |
| [SCIM 2.0](/administrator/scim)                           | —                    | Any SCIM client    |

## Apps for your users

- [Teams app](/administrator/microsoft/teams-app) — Federated Directory in Microsoft Teams, Outlook and other Microsoft 365 apps.
- [Outlook add-in](/administrator/microsoft/outlook-add-in) — search the directory while writing an email.
- [Microsoft 365 Copilot](/administrator/microsoft/copilot) — ask Copilot to find colleagues and contact details.
- [Gemini Enterprise](/administrator/google/gemini-enterprise) — ask Gemini to find colleagues and contact details.
- [ChatGPT](/administrator/openai/chatgpt) — ask ChatGPT to find colleagues and contact details.

## Related

- [Getting started](/getting-started) — set up Federated Directory step by step.
- [Groups](/groups) — how contact data is shared between users and organizations.
- [Developer documentation](/developer/developer) — APIs, authentication and the MCP server.
