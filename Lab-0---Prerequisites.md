# Lab \#0 Prerequisites

## Environment

Attendees must ensure they are using the following major versions of these dependencies:
- [Node v12](https://nodejs.org/en/blog/release/v12.13.0/)
  - Can be installed as the primary Node environment or through a Node environment manager.
- Gulp v4
  - Must be installed globally.
  - `npm install -g gulp`
- Yeoman v3
  - Must be installed globally.
  - `npm install -g yo`

> **Note**: You may need to restart your console session after running these commands.

The labs and documentation are provided as Markdown documents. A modern text editor, which can render
Markdown, is recommended e.g. [Visual Studio Code](https://code.visualstudio.com/).

There are no specific Operating System requirements. However, these steps have only been verified on
MacOS and Windows 10.

## Browser

Attendees must use Chromium Edge, Firefox, Chrome, or an equivalent modern browser.

## GitHub

Ensure your GitHub credentials have been shared with Microsoft. You will receive an
invitation to a private repository named
[Microsoft/DK-February-2021](https://github.com/microsoft/DK-February-2021/).

> **Note**: Two-factor Authentication must be enabled on your account.

### Generate a PAT

Follow GitHub's documentation [creating a personal access token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token).

> **Note**: The PAT only needs `read:packages` permissions.

> **Note**: If you are a part of the Microsoft organization in GitHub
> you must enable SSO for the Microsoft organization on the generated
> PAT.

> **Note**: If your account has not been added to the GitHub repo yet. You may
> temporarily use this PAT `c95bb4b8e40c6728ece3e539ae5d983a6ff8195a`.

### Update .npmrc

If it exists, create a backup of your `.npmrc` file. Paste the following into a blank `.npmrc` file
in your home directory. Replace `<TOKEN>` with the PAT from the previous step.

```
@microsoft:registry=https://npm.pkg.github.com/microsoft
//npm.pkg.github.com/:_authToken=<TOKEN>
```

Verify access to the DevKitchen feed.

`npm view @microsoft/generator-sharepoint@1.13.0-abeta.7`

## DevKitchen Tenant Prep

### Home Site

The root site collection of the DevKitchen Tenant has already been set up as the
Home Site of the tenant. The Home Site is where the Viva Connections Dashboard can be
created.

### App Catalog

Go to the tenant admin portal (https://<yourtenant>-admin.sharepoint.com) and
click on the `More features` in the left nav.  Then click `Open` underneath
`Apps`.  Choose "App Catalog" and fill out the form to create a new app catalog.

### Disable AAD Security Defaults

Go to the [AAD Properties Page](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/Overview)
and click on `Manage Security Defaults`. Toggle `Enable Security defaults` to `No`.

### API Permissions

Approximately 5 minutes after you create your app catalog you can run this step.
Go to the tenant admin portal (https://<yourtenant>-admin.sharepoint.com) and
click the `API access` option under `Advanced` in the left nav (if this is not
yet available and you already created the app catalog please ensure you have
waited 5 minutes).  Allow the API access page to fully load as it will ensure
updates to the service principal.