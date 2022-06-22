# Mobile App
The mobile app is an Angular application specifically developed for mobile phone usage. The app is designed to deploy custom forms that consume and post data against the formloco cloud API.

The app has the following functionality:

### Security 
  - When the app is first run the user will be prompted for their user name. The name along with a unique ID is stored on the device.
### Custom Forms 
  - The app is loaded with custom form models that are presented to the user once the user enters their name. Custom forms are registered for each device when the user clicks on the form name in the list on the home page. Once the form is registered to the phone the user can post data to the formloco API. New forms are deployed in the app and will be available the next time the user runs the app.
### Form Administration 
  - Custom forms can contain pull-down lists. These lists can be updated via an administration app that is accessible via a secure login on the app. Additionally, form data can be accessed and downloaded as well.