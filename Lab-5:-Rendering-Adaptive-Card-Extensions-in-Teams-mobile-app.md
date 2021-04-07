## 1 - Configure Dashboard on HomeSite
> Go to SharePoint HomeSite and Click on New => Dashboard

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-newdashboard.png?raw=true)

If a Dashboard already exists for site, it will open existing Dashboard. If no dashboard, it will create new dashboard in edit mode.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-dashboard.png?raw=true)

> To test out of box scenarios, Select “Static Card” template and provide relevant details for card. 

* To add select action on card, add a SharePoint page, External Page link.
* To navigate to another Teams app as part of Select action, provide Teams’s app deeplink in the following format:

`https://teams.microsoft.com/l/entity/<appId>/<entityId>`

* For more details on finding/building deeplinks for navigation, use this page: [Create deep links to content - Teams | Microsoft Docs](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/deep-links)
* To configure Buttons on card, which can help with Quick action or navigations, provide appropriate details.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-configure.png?raw=true)

> Publish your dashboard page.

## 2 - Pick Bridge URL (TODO: Get required steps from @Ping/Team)

From the same communication site which contains Dashboard, we can create Bridge Url, which is of the following form:

`https://constoso.sharepoint.com/<teams>/<commsite>/_layouts/15/meebridge.aspx?list=<list_guid>&id=<item_id>`

To get the bridge URL for the default home site dashboard, you can call the following rest API from the browser address bar

`https://constoso.sharepoint.com/<teams>/<commsite>/_api/EE/Configuration`

To generate bridge URL for dashboard in other communication site, you will need construct the URL with list guid and item id. To fetch the list guid and item id, you can either call the following rest API in browser address bar

`https://constoso.sharepoint.com/<teams>/<commsite>/_api/web/lists/GetByTitle('Site%20Pages')/items?$filter=Title%20eq%20%27Dashboard%27&$select=id`

From the returned XML you can located the list guid and item id highlighted below

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-guid.png?raw=true)

Or from the UI

### 2.1 - Fetching list_guid
> Go to Site Pages (CommSite->Pages):

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-pages.png?raw=true)

> Go to Library settings:

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-librarysettings.png?raw=true)

> Get List guid from url

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-listguid.png?raw=true)

### 2.2 - Fetching Item id

> Fetch Dashboard’s Item id
1. Goto Site Pages (CommSite->Pages):

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-pages.png?raw=true)

2. Click on Add column -> Show/Hide columns

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-showhide.png?raw=true)

3. Select ‘Id’ and Apply:
![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-showid.png?raw=true)

4. Get Dashboard.aspx Id. This value will be the item_id in aforementioned url

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-columns.png?raw=true)

## 3 - Teams mobile app with name “Company Home”

> Login to Teams mobile with user credentials for that tenant. Now look for app named “Company Home” in app tray.
* Refer below screenshot for app icon (Company Home in app tray):

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams1.jpg?raw=true)
![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams2.jpg?raw=true)

* On click of it, Company Home app should show below 2 tabs (Dashboard and Feed). The cards will be different for different tenants.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams3.jpg?raw=true)
![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams4.jpg?raw=true)

* In case, you see a screen like below, please wait for few more seconds to let Teams app get ready for Company Home app.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams5.jpg?raw=true)
![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams6.jpg?raw=true)

### 3.1 - If Dashboard already configured on homesite with a few cards, it should load without any additional dev work.

The cards will be different for different tenants

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams7.jpg?raw=true)

**For iOS**, refer MEEBridge URL steps and manually enter Bridge URL in DevSettings section.

### 3.2 - If Dashboard not already configured on HomeSite

Refer below instructions to configure DevSettings for pointing to another Dashboard page or scenarios where Dashboard is not present on HomeSite.

## 4 - Configuring DevSettings

### 4.1 - Modify and provide MEEBridge url (from above step)

When you open the Dashboard tab, you would see the following developer settings component. Tap on the highlighted toggle switch to expand the settings menu.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams8.png?raw=true)
![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams9.jpg?raw=true)

If a dashboard had already been configured for you, you would see a bridge URL in the text field pointed to by the red arrow. In this case, you should be able to see the corresponding cards in the dashboard tab too!

_(Known issue: You may have to toggle the dev settings on and off once to refresh the bridge URL in case it is configured and does not display on the first toggle on)_

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams10.png?raw=true)
![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams11.jpg?raw=true)

### 4.2 - Configuring a custom dashboard URL

In case you want to override the default dashboard, or if a dashboard has not been configured from you, you can modify the dashboard as follows:

1. Enter the bridge URL in the text box marked by (1) (Refer instructions above to pick MEE Bridge url)
2. Press submit button.

You will now be able to see the new dashboard! Please note this override will be persistent until you manually reset to default.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams12.png?raw=true)

### 4.3 - Resetting and clearing local storage

* If you want to reset the dashboard to the default value configured for you, tap the reset button (marked as **3**).
* If you want to clear the local storage associated with the app, tap on the clear storage toggle button (marked by **4**). You will need to re-open the app to see any changes. Please note that the dashboard URL, if overriden, will also be reset to default by this process.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams13.png?raw=true)

Please note Dev Settings will not be available in final version of app.

## Few more sample card scenarios reflecting from Web to Mobile
* Teams app deeplink navigation
* SharePoint links navigation
* External links navigation
* Immediate actions
* Large and Medium size cards
* Quick look navigation (limited*)

## Known issues/limitations/Upcoming features.
* Teams deeplink (current vs upcoming change)
* iOS specific known issues
  * App title missing on pinning the app
* Image templates (coming soon). Will not work in current build.
* Supported fluent icons list.

## Troubleshooting Issues

### Across iOS and Android

**Issue:** Empty/Blank App 

**Solution:** Make sure that Dashboard is configured on that tenant. If configured, refer “_Configure DevSettings_” option and enter Bridge url manually.

**Issue:** Icon for a card showing as Red warning Icon

**Solution:** This is a placeholder icon shown when card is using a fluent icon, which is not yet supported on mobile. Refer supported Fluent icon list in Appendix

**Issue:** Company Home app crashing on launch

**Solution:** It could be due to not supported card types on mobile. For example, check if you are using any image template-based card, which are not yet supported. If it’s a URL/Page card, that may crash, you can achieve similar functionality with Static card. Other Out of box cards support on mobile will come soon.


### iOS Platform specific

**Issue:**: If Dashboard tab is empty on boot, but tenant has Dashboard with cards configured on HomeSite

**Solution:** Refer “_Configure DevSettings_” option and enter Bridge url manually.

**Issue:**: On boot, MEE app navigating to Authenticator app multiple times

**Solution:** Go to [Azure portal](https://portal.azure.com/) in Incognito and login with tenant admin credential. Now navigate to Azure Active Directory => App Registration => All Applications and search for “**SharePoint Online Client Extensibility Web Application Principal**” => Click on App and go to “Expose an API” section from left panel.

Teams mobile AAD client (1fec8e78-bce4-4aaf-ab1b-5451cc387264) should be pre-authorized on “**SharePoint Online Client Extensibility Web Application Principal**” AAD principal.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams14.png?raw=true)

**Issue:**: Dashboard not showing images/icons from public (CDN) endpoints

**Solution:** There is a known issue on iOS 14 with React-native, which will be resolved soon with next version of Teams app on App store.

### Android Platform specific
None
## Upcoming features
### Try out - Dark Theme support


![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab5-teams15.jpg?raw=true)
