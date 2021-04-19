Adaptive Card Extensions can be used as supplemental pieces to a larger Teams App story. An
ACE on the Viva Connections Dashboard can link directly to a Teams Personal Tab or Bot.

## 1 - Scaffold a SPFx Teams Personal App

Start with the solution from the previous labs.

```Shell
yo @microsoft/sharepoint --plusbeta
```

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-yo.png?raw=true)

> **IMPORTANT NOTE**: `npm install` will fail during the package scaffolding for a known issue.

> Navigate to `package.json`.

> Remove `@microsoft/sp-webpart-workbench` from the `devDependencies`.

Re-start the dependency installation.

```Shell
npm install
```

### 1.1 - Edit the manifest

> Navigate to `src/webparts/helloWorld/HelloWorldWebPart.manifest.json`.

> Set `supportedHosts` to Teams Personal Tab.

```json
"supportedHosts": ["TeamsPersonalApp"]
```

### 1.2 - Package and Deploy

```Shell
gulp bundle --ship
```

```Shell
gulp package-solution --ship
```

Take your solution `.sppkg` from the `sharepoint/solution/` folder and upload it to Tenant
App Catalog.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-catalog.png?raw=true)

Deploy your solution. Ensure the *"Make this solution available to all sites in the
organization"* box is checked.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-deploy.png?raw=true)

Sync the solution to Teams.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-sync.png?raw=true)

Confirm the sync was successful.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-confirm.png?raw=true)

### 1.3 - Add a new Personal Tab

Go to [Teams Web](https://teams.microsoft.com) and click on the `...` icon. Click on *"More apps"*.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-apps.png?raw=true)

You should see your newly uploaded Teams Personal App. Click on it and select *"Add"*.

Open your new Personal Tab and grab this highlighted portion from the URL.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-url.png?raw=true)

This is the Tab's `appID`. Save this information for later.

## 3 - Scaffold a second ACE

```Shell
yo @microsoft/sharepoint --plusbeta
```

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-yo-2.png?raw=true)

### 3.1 - Add a Teams deep link

Teams deep link have the following format:

```
https://teams.microsoft.com/l/entity/{appID}/{entityID}
```

Replace `{appID}` with the `appID` value we saved earlier and replace `{entityID}` with `0`. More
details about deep links can be found [here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/deep-links).

> **Note**: If you're linking to a non-SPFx Teams App, the `entityID` value is the
> entity ID specified in the Static Tabs section of the Teams manifest.

> Navigate to `src/adaptiveCardExtensions/teamsHelloWorld/cardView/CardView.ts`.

> Change `onCardSelection` to open a deep link.

```typescript
public get onCardSelection(): IQuickViewCardAction | IExternalLinkCardAction | undefined {
  return {
    type: 'ExternalLink',
    parameters: {
      isTeamsDeepLink: true,
      target: '' // Set this to your Teams deep link URL
    }
  };
}
```

Repeat Step 1.2 to re-package and re-deploy the solution.

## 4 - Viva Connections Dashboard

The Viva Connections Dashboard is available on the Home Site of the tenant. A Home Site should have already been provisioned in the test Tenants at (https://<yourtenant>.sharepoint.com).

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-new.png?raw=true)

### 4.1 - Add cards to the Dashboard

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab4-add.png?raw=true)

Add your HelloWorld and TeamsHelloWorld ACEs to the Dashboard, and publish the Dashboard.

### 4.2 - Deep link

Click on the TeamsHelloWorld ACE. The Desktop App will automatically open to the Personal App created
earlier.

## Conclusion

After this lab  you should be familar with:
- Packaging and deployment of heterogeneous SPFx solutions
- Manually creating a Teams deep link URL
- Deep linking from an ACE to a Teams Personal Tab