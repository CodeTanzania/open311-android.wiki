> LAST UPDATED: June 13, 2018

***

**This documentation is a breakdown of each application feature by UI component.**

Included in this breakdown is:
* [splash screen](#launcher-activity) (`feature/initialization`)
* [intro screens](#introduction-activity) (`feature/intro`)
* [home screen](#home-screen) (`feature/home`)
* [report screens](#reporting-an-issue) (`feature/report`)
* [list screen](#seeing-a-list-of-reported-issues) (`feature/list`)
* [issue details screen](#seeing-one-issue) (`feature/issuedetails`)
* [nav bar fragments](#nav-bar-fragments) - new connection, contact us, faq, etc. (`feature/company`)
* [billing screens](#billing) (`feature/company/billing`)
* [settings screens](#settings) (`feature/settings`)

***
# Launcher Activity 
### SplashScreenActivity
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/splash-activity.svg]]

The `SplashScreenActivity` is the first activity opened every time the app is started, and is used to direct users to the correct app screen. Oftentimes, it appears and disappears quickly enough that it is not seen. This screen implements the following logic:
- if this is a new install -> _display language picker dialog and intro screens_
- if user has not yet saved username and phone number -> _show registration screen_
- if SMS verification has not been completed -> _start SMS verification_
- else -> _show home screen_

***
# Introduction Activity
The [AppIntro](https://github.com/apl-devs/AppIntro) library is being used to create intro screens for the MajiFix application. 
### AppIntroActivity
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/intro-activity.svg]]

- defines content of `IntroSlideFragment`s
- defines what to do on completion of intro screens (return to `SplashScreenActivity`)
### IntroSlideFragment
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/intro-fragment.svg]]

- defines custom intro slide layout

> NOTE: Due to a bug in the AppIntro library, we are using a custom implementation of `AppIntroBaseFragment`. 

***
# Home Screen
### MainActivity with navigation bar closed and open
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/home-activity.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/home-activity-nav.svg]]

The `MainActivity` of the application is shown if all checks of the `SplashScreenActivity` pass. It:
- provides buttons for easy navigation throughout the Majifix Application
- defines the right navigation drawer content and navigation

***
# Reporting an Issue

### IssueCategoryPickerDialog
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/category-dialog.svg]]

The `IssueCategoryPickerDialog` shows a list of service categories. It is currently not fully independent, and must be interacted with using the `OnSelectIssueCategory` interface. For example, the following could be used anywhere in the application to start an issue report:  
```java
// define the dialog listener
OnSelectIssueCategory dialog = new OnSelectIssueCategory() {
    @Override
    public void initializeIssueCategoryPickerDialog() {
        if (mIssueCategoryPickerDialog == null) {
            mIssueCategoryPickerDialog = new IssueCategoryPickerDialog(this);
        }
        mIssueCategoryPickerDialog.show();
    }

    @Override
    public void onIssueCategorySelected(Category category) {
        startReportIssueActivity(category);
    }
}

// start an issue report
dialog.initializeIssueCategoryPickerDialog()
``` 
Code for retrieving service categories can be found in `library-core`. Service Categories are retrieved from the MajiFix server on app start, and stored in a local SQLite database.  

### ReportIssueActivity
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/report-activity.svg]]

The `ReportIssueActivity` contains all of the logic necessary to post an issue to the MajiFix server. 

> Note: it is need of refactoring, and fragments are not fully independent. Reporting an issue is still done via the deprecated `Open311Api`.

### SelectLocationFragment
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/location-selection-fragment.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/select-map-fragment.svg]]

The `SelectLocationFragment`, upon receiving required permissions, gets user GPS location, and uses Google Play geocoding to get address for said location using the `FetchAddressIntentService`. See the `LocationTracker` in `library-core` for more details on how this is done. 

Mapbox layers are used to display Open Street Map data, with a blue overlay for current location. When the map is ready to be displayed it is configured in `onMapReady`. For example, an `onMapLongClickListener` has been added to the map to allow user to manually enter an address different than the users current location. Boundaries of map are set in string resources, and can be configured. 

Any activity which uses this fragment must implement the `OnSelectLocation` interface. For example:

```java
public class MyActivity extends AppCompatActivity implements SelectLocationFragment.OnSelectLocation {
    @Override
    public void selectLocation(double lats, double longs, String address) {
        // a location has been chosen by user. Here might be a good place to cache 
        // the information provided by the user
    }
}
```

> Note: Mapbox requires lifecycle calls, which are defined in a parent class, `MapboxBaseFragment`. If you wish to create your own custom screen that shows a Mapbox map, we recommend you extend `MapboxBaseFragment`.

### IssueDetailsFormFragment
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/report-details-fragment.svg]]

After picking location, the user is directed to the `IssueDetailsFormFragment`, which is automatically populated with chosen service category, location and address. Any activity which uses this fragment must implement the `IssueCategoryPickerDialog.OnSelectIssueCategory` (see example above) and `OnCacheUserData` interfaces. The `OnSelectIssueCategory` callback is required when user changes service category. `OnCacheUserData` is used in `onDestroy` to save description and photo attachment, which is necessary when updating location. 

> Note: This fragment is currently not independent. It assumes that it is used in a `ReportIssueActivity`, and if used elsewhere, will crash when the user clicks the `Submit` button. 

#### ImageAttachmentFragment
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/attachment-fragment.svg]]

The UI logic for taking and removing photo attachments is self contained within the `ImageAttachmentFragment`. The business logic is in `AttachmentUtils` from `library-core`. `AttachmentUtils` sends an intent to start the device camera, saves the new or chosen image to a file, and returns a preview of the image and an image url to the `ImageAttachmentFragment`. The url can be used anywhere to retrieve the image. 

The parent view must implement the `OnRemovePreviewItemClick` interface, which is designed to ensure that any cached url is destroyed if image is changed.

***
# Seeing List of Reported Issues
### IssueListActivity

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/list-activity.svg]]

This activity manages the network call, and displays to the user the relevant loading, error, empty or list fragment. To be more explicit:
- A list of reported issues are saved in `mRequests`.
- The activity makes a call to the server in `onResume`. If `mRequests` is null (first load), a `ProgressBarFragment` is shown. (SEE BELOW)
- The server response is returned in the `onReceive` of the registered `BroadcastReceiver`, currently called `mMyReportedProblemsReceived`. 
    - If the server response is an error, an `ErrorFragment` is shown. (SEE BELOW) 
    - If the server response is an empty list, and this response is from the server not the local database (`isRefreshing = false`), an `EmptyIssuesFragment` is shown. (SEE BELOW)
    - If the server response contains items, a `ServiceRequestsTabFragment` is created with the provided items. (SEE BELOW)

This activity also contains a menu item, which can be used to manually trigger a server update. This menu item is not shown on initial load. Updating (showing and hiding) the action bar menu is controlled by the `onPrepareOptionMenu` function, and is triggered by calling `invalidateOptionsMenu`.

The `getReportedIssues()` function calls `ReportService.fetchProblems(context, number)` (from `library-core`) to get a list of issues, and also registers a `BroadcastReceiver` which is used to handle results.

### ProgressBarFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/loading-fragment.svg]]

- contains a simple loading spinner

### ErrorFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/error-fragment.svg]]

- shows error message and icon
- gives refresh option

Activities creating an `ErrorFragment` must implement the `OnReloadClickListener` interface. For example: 

```java
public class MyActivity extends AppCompatActivity implements ErrorFragment.OnReloadClickListener {
    @Override
    public void onReloadClicked() {
        getReportedIssues();
    }
}
```

To customize, pass in a custom message and icon resource on `getInstance`.

### EmptyIssuesFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/empty-fragment.svg]]

- Shows a simple message prompting the user to report their first issue.

### ServiceRequestsTabFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/list-tab-fragment.svg]]

- is sent a list of requests in `getNewInstance` method.
- contains a `ViewPager`. A `IssueListPagerAdapter` is created with the list of requests and assigned to the view pager. The `IssueListPagerAdapter` sorts the requests into lists of `open`, `closed` and `all` requests, and creates a `ServiceRequestsListFragment` (a tab) for each list.  

### ServiceRequestsListFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/list-fragment.svg]]

- shows a list of `Problems` (also referred to as `ServiceRequests`).
- a `ServiceRequestsListAdapter` is used to create the view for each item row. 

Any activity creating a `ServiceRequestsListFragment` must implement the `OnItemClickListener<Problem>` interface. In this case (showing a list of reported issues) the listener is defined in the `IssueListActivity`. 

***
# Seeing One Issue
### IssueProgressActivity

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/details-activity.svg]]

Please provide the `IssueProgressActivity` with either a service request (passed via intent), or a service request id. If only an id is provided, the activity will make a network call to retrieve the service request from the server, using the deprecated `Open311Api`.

To show an `IssueProgressActivity` please use the utility method provided in `Util.startPreviewIssueActivity(activity, serviceRequest)`. This will pass the service request you wish to display to the activity via an intent.



### PhotoItemFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/photo-fragment.svg]]

### StaticMapFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/static-map-fragment.svg]]

### IssueDetailsFragment

[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/details-fragment.svg]]

***
# Nav Bar fragments
### Splash screen
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/nav-activity.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/new-connection-fragment.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/payment-details-fragment.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/contact-us-fragment.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/faq-fragment.svg]]

***
# Billing
### Issue Details page
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/bill-activity.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/company-login-fragment.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/register-fragment.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/edit-profile-fragment.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/bills-fragment.svg]]

***
# Settings
### Settings page
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/edit-settings-activity.svg]]
[[https://github.com/krtonga/dawasco-v2/blob/develop/wiki-res/edit-profile-fragment-settings.svg]]





