## Home Site
The Viva Connections Dashboard will be available from your [Home Site](https://docs.microsoft.com/en-us/sharepoint/home-site). 

```diff
- For the developer Beta, you can create Dashboards on any Communication Site. 
- This functionality will NOT be available in production.
```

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

> **Note**: Two-factor Authentication must be enabled on your account.

### Generate a PAT

Follow GitHub's documentation [creating a personal access token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token).

> **Note**: The PAT only needs `read:packages` permissions.

> **Note**: If you are a part of the Microsoft organization in GitHub
> you must enable SSO for the Microsoft organization on the generated
> PAT.

### Update .npmrc

If it exists, create a backup of your `.npmrc` file. Paste the following into a blank `.npmrc` file
in your home directory. Replace `<TOKEN>` with the PAT from the previous step.

```
@microsoft:registry=https://npm.pkg.github.com/microsoft
//npm.pkg.github.com/:_authToken=<TOKEN>
```

Verify access to the feed.

`npm view @microsoft/generator-sharepoint`

Should output metadata about the package referencing GitHub's NPM package feed.

```shell
C:\Users\User> npm view @microsoft/generator-sharepoint

@microsoft/generator-sharepoint@1.13.0-beta.3 | SEE LICENSE IN "EULA" FOLDER | deps: 8 | versions: 2
Yeoman generator for the SharePoint Framework
http://aka.ms/spfx

dist
.tarball: https://npm.pkg.github.com/download/@microsoft/generator-sharepoint/1.13.0-beta.3/a185d7319bbe1cccfed840965bf849d5f305c1c4d03b176d00bcf159b6a38449
.shasum: fdfbaebfce2140b7b35a92e55dc59f5e7c333dba
.integrity: sha512-PXZf5uIRASLDPBQ4AGyuPE2W4Sqt+ihnoU6uJ4dx8PIg5D06zvdmrBWyzOdIOnspsbq5lRDZVj5iFBuv8j1qCA==

dependencies:
@microsoft/spfx-heft-plugins: 1.13.0-beta.3 update-notifier: ~1.0.2
@rushstack/node-core-library: 3.36.0        uuid: ~3.1.0
colors: ~1.2.1                              yeoman-generator: ~2.0.5
lodash: 4.17.19                             yosay: ~1.1.1

dist-tags:
latest: 1.13.0-beta.3
```
