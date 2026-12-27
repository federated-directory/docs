---
title: Teams App and Copilot Agent - Directory in Microsoft 365
description: Access your Federated Directory from Teams, Outlook, and Microsoft 365 apps. Search contacts, chat, call, and email from one interface.
head:
  - - link
    - rel: canonical
      href: https://docs.federated.directory/administrator/microsoft/teams-app
  - - meta
    - property: og:title
      content: Microsoft Teams App for Federated Directory
  - - meta
    - property: og:description
      content: Access your Federated Directory from Teams, Outlook, and Microsoft 365 apps. Search contacts, chat, call, and email from one interface.
  - - meta
    - property: og:url
      content: https://docs.federated.directory/administrator/microsoft/teams-app
  - - meta
    - name: twitter:title
      content: Microsoft Teams App for Federated Directory
  - - meta
    - name: twitter:description
      content: Access your Federated Directory from Teams, Outlook, and Microsoft 365 apps. Search contacts, chat, call, and email from one interface.
---

# Microsoft Teams app and Copilot agent


Access your Federated Directory directly from within Microsoft Teams.

Although we call this our Microsoft Teams app, it is actually also available from within the desktop, web and mobile apps of Outlook and Microsoft 365.

<img src="/images/microsoft-teams-app-supported-apps.svg" alt="The Federated Directory app is supported in Microsoft Teams, Outlook and Microsoft 365" style="border: none; max-width: 500px;"/>

From all these Office apps you can search your Federated Directory and start a chat, call or email.

The app also includes an agent for Microsoft 365 Copilot, so your users can ask Copilot to find colleagues or see who someone reports to. See [Microsoft 365 Copilot](/administrator/microsoft/copilot) for the setup.

## Installation

Our Teams app is called "Federated Directory" and is available via <a href="https://appsource.microsoft.com/en-us/product/office/wa200007331" target="_blank">
Microsoft AppSource
</a>

<a href="https://appsource.microsoft.com/en-us/product/office/wa200007331" target="_blank">
  <img src="/images/microsoft-teams-app-appsource.png" alt="Federated Directory in the Microsoft AppSource store"/>
</a>

As a user: follow this [Microsoft Guide](https://support.microsoft.com/en-us/office/add-an-app-to-microsoft-teams-b2217706-f7ed-4e64-8e96-c413afd02f77).

As an administrator: If you would like to deploy our Teams app in your organization, use [Microsoft's Integrated Apps portal](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/teams-apps-work-on-outlook-and-m365?view=o365-worldwide)

## Opening

The app can be opened in the web and app versions of Microsoft Teams, Outlook and Microsoft 365. On your desktop or on your mobile (Android & IOS).
If your administrator enabled [authentication with a Microsoft account](/administrator/microsoft/entra-id), you will log in automatically.

### On your desktop

After the app is installed, you can select the **Apps** button on the left side of Teams to search and browse for apps available to your organization. Select "Federated Directory".

<img src="/images/microsoft-teams-app-desktop.png" alt="The Federated Directory app in Teams on a desktop" style="border: none; max-width: 500px;"/>

Once the Federated Directory app is opened, the icon can be pinned to the left menu by right clicking it. This makes it easily accessible in the future.

<img src="/images/microsoft-teams-app-desktop-pin.png" alt="Pin the Federated Directory app in the menu of Teams"/>

### On your mobile

After the app is installed, you can open the "Federated Directory" app via the bottom menu.

<img src="/images/microsoft-teams-app-mobile-open.png" alt="Open the Federated Directory app in the menu of Teams on mobile" style="border: none; max-width: 200px;"/>

The icon can also be pinned to the bottom menu. This makes it easily accessible in the future.

<img src="/images/microsoft-teams-app-mobile-pin.png" alt="Pin the Federated Directory app to the menu of Teams on mobile" style="border: none; max-width: 200px;"/>

## Searching

This works exactly as described on the [search](/search) documentation page. All the advanced search and filtering functionality is available in the Teams app.

## Chat

When a chat method is [enabled in a group](/groups), the users are able to initiate a chat directly from the Federated Directory app.

<img src="/images/microsoft-teams-app-mobile-chat.png" alt="Chat directly from our Teams app on mobile" style="border: none; max-width: 200px;"/>

In case our app is opened within a desktop or mobile Office app (like Teams or Outlook), a Teams chat is always opened in the app version as well. The same goes when the user is using the web version of Teams or Outlook.

## Email

Start writing a new email to a contact by selecting the email address in the detail card of the user. The new email is opened in the default email client on the users device.

## Call

Initiate a phone call, by selecting the phone number of the contact. The call is started in the default phone app on the users device.
