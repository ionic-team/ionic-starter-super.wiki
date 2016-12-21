### Tutorial

`TutorialPage` is a slider that walks the user through an introduction to your app.

### Welcome

`WelcomePage` is a "splash" page that directs the user to login or signup, or whatever else you like to display to the user as a welcome message.

Many users will prefer showing the login or signup page first, and not using the splash. YMMV.

### Login

`LoginPagei` is a simple login/signin form

### Signup

`SignupPage` is a simple signup/create account form


### Tabs

`TabsPage` is perfect for apps that wish to utilize a tabbed layout. The Tabs page starts with a default of three tabs and uses some of the other content pages as the default tab root pages.

### List Master

`ListMasterPage` is for those that wish to use a master-detail style page. This is the Master list view that lets you render a selection of items with an optional search, edit/swipe items, and push to the `ItemDetailPage` and `ItemCreatePage`.

### Item Detail

`ItemDetailPage` is `pushed` to by `ListMasterPage`, to view or edit a specific item (for example, a Contact in your app).

### Map

`MapPage` renders a Map, (currently Google maps), using either the JS maps or native Google Maps if desired.

### Settings

`SettingsPage` is a form page that can optionally have nested options. If nesting is used, the Settings page navigates to itself, helping reuse settings code while providing a new UI for the user.
