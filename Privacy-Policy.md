We're going to keep this quick and simple.

We don't collect any identifiable information about you, nor the portals you access on HubSpot. We do track the number of installs, uninstalls, current number of users with the app installed, and impressions. These statistics are all provided and stored by Google.

We may track events, for example, if you click a button or use a keyboard shortcut in the extension we may log it with the purpose of identifying the most commonly used features and identify features that are not being used. We do not track any interactions outside of the extension's popup, options screen, and injected developer menu. We use Google Analytics and basic stats that the Google Chrome developer dashboard provides. 

Broken down very simply we track(or plan to track):
* views of the extension popup
* views of the Options page
* clicks to all of the buttons on the Debug Tab
* clicks to all of the buttons on the Develop Tab
* We have the "demographics" feature of Google Analytics installed, this is to get an idea of the types of people that develop on the HubSpot platform. Though for extensions this functionality is more limited in what it can do than the normal version of the feature.
* Interactions with the toggle switches on the Develop Tab.
* Interactions with the developer Menu
* Error and bug data
All of this data is stored anonymized per the methods Google Analytics uses.


We do NOT track and do NOT plan to track:
* HubIDs
* any personally identifiable information.
* Your activity on any websites, including HubSpot (outside of the injected functionality we provide).

This data may be shared publicly only in aggregate and anonymized with the other developers involved in the development of this chrome extension, as well as with HubSpot. The data will never be personally identifiable or individualized. 

If you would rather have a peak under the hood to keep the honest honest, we encourage you to take a look at the code and feel free to contribute. 

As an active gesture to show our commitment to protecting your privacy, we are working on changing the required permissions for the extension to not require the "tabs" permission for Google Chrome. This permission enables us to grab the URL of a tab and do something with it. We use this for the debug buttons, because we need to modify the URL. Because we grab the URL, google will show a permission stating the extension can view your browsing history. We cannot do that, there is no connection from the extension to anywhere but Google none of our extension resources are located externally, meaning there is no way for us to collect that data. It is also not stored anywhere, not even on your computer.

We are testing a switch to a more restrictive permission "activeTab" which will enable us to pull off the same functionality but imposes a rule where the URL can only be accessed temporarily for that action and then it "dies". This improves security and privacy, but needs testing to be sure it causes no issues.

Our long term plans are to try to use optional permissions whenever possible to add features that require a permission. This means you will not need to give the extension permission for most functionality until you want to actually use it. An example of a feature that will likely require this: We want to detect if you have the design manager for the same site open in multiple tabs so we can alert you, preventing you from accidentally overwriting your own code. This requires grabbing tab URLs and we hope we can do this as an optional permission.