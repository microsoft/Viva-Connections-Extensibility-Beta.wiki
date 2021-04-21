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

`npm view @microsoft/generator-sharepoint@1.13.0-beta.0`
