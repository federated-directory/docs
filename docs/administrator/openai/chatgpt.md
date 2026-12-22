---
title: ChatGPT - Federated Directory in ChatGPT
description: Use the Federated Directory plugin in ChatGPT. Ask ChatGPT to find colleagues, look up contact details or see who someone reports to.
head:
  - - link
    - rel: canonical
      href: https://docs.federated.directory/administrator/openai/chatgpt
  - - meta
    - property: og:title
      content: ChatGPT Integration for Federated Directory
  - - meta
    - property: og:description
      content: Use the Federated Directory plugin in ChatGPT. Ask ChatGPT to find colleagues, look up contact details or see who someone reports to.
  - - meta
    - property: og:url
      content: https://docs.federated.directory/administrator/openai/chatgpt
  - - meta
    - name: twitter:title
      content: ChatGPT Integration for Federated Directory
  - - meta
    - name: twitter:description
      content: Use the Federated Directory plugin in ChatGPT. Ask ChatGPT to find colleagues, look up contact details or see who someone reports to.
---

# ChatGPT

Federated Directory is available as a plugin in ChatGPT. With it, people in your company can ask ChatGPT questions such as "Who is the manager of Jane Doe?" or "List everyone in the finance department" and get answers from your Federated Directory. The plugin uses our [Model Context Protocol (MCP)](/mcp) server.

Every user signs in to Federated Directory individually (OAuth 2.0) and only sees the contacts and attributes that are shared with them through a [group](/groups). All tools are read-only.

## Prerequisites

- A Federated Directory [group](/groups#create-a-group) containing the members whose contact data should be available in ChatGPT. When creating the group, make sure **ChatGPT** is selected under _Allowed applications_ (or choose the "all applications" option). This can not be changed after the group is created, so if your existing groups don't allow ChatGPT, create a new group for it.
- A ChatGPT account for every user. The Federated Directory plugin is also available in the free version of ChatGPT.
- In a business or enterprise ChatGPT workspace, a ChatGPT workspace administrator must approve the Federated Directory plugin before your users can use it.

::: tip No application to register
Unlike a custom integration, you don't need to create an [Application](/administrator/integrations#applications-oauth-2-0) or enter any OAuth settings. ChatGPT is a built-in application of Federated Directory, and the plugin is already configured to use it.
:::

## Configuration steps

1. [Create a group](/groups#create-a-group) in Federated Directory with the members and [shared attributes](/groups#create-a-group) you want to make available, and select **ChatGPT** under _Allowed applications_. Only the shared attributes of the group are returned to ChatGPT.
2. If you use a business or enterprise ChatGPT workspace, make sure the Federated Directory plugin is approved for your users in ChatGPT.

There is nothing to install on the Federated Directory side. Each user connects the plugin themselves, as described below.

## Using it

Users open **Plugins** in ChatGPT, search for **Federated Directory** and select **Connect**. ChatGPT then asks them to sign in to Federated Directory and to give consent.

After that, a user can type `@Federated Directory` in a chat to direct ChatGPT to the plugin and get the answer from Federated Directory. For example:

- `@Federated Directory` Find the email address and phone number of a colleague.
- `@Federated Directory` Who does this person report to?
- `@Federated Directory` List everyone in the finance department.

Where ChatGPT supports it, the management chain is shown as an interactive org chart.

Users that are not a member of a group that allows ChatGPT will not see any data. A user can revoke access at any time under [Connected apps](/myaccount) in their account.

For the list of available tools, see the [MCP documentation](/mcp#capabilities).

## Troubleshooting

| Problem                                           | Possible cause                                                                                              |
| :------------------------------------------------ | :---------------------------------------------------------------------------------------------------------- |
| Users can't find or connect the plugin            | In a business or enterprise workspace, the plugin isn't approved by your ChatGPT workspace administrator.   |
| Sign-in succeeds, but the user can't give consent | The user is not a member of a group that allows ChatGPT as an application.                                  |
| Tools return no contacts or fewer details         | The group doesn't contain the requested contacts, or doesn't share the requested attributes.                |
| ChatGPT doesn't use Federated Directory           | Type `@Federated Directory` in the message, or check that the plugin is connected under **Plugins**.       |
