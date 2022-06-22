# formloco

formloco is a zero to low-code project for the creation, connecting and sharing of data.

Data is represented by forms. Forms can collect and display data. Forms consist of controls, connectors and IoT widgets.

Controls and IoT widgets are put on the form canvas using the drag-n-drop studio. Text boxes, multi-selects, file upload, and GPS are some of the controls that are included with the project. Things like analog or digital gauges that represent live, or near-live data are examples of IoT Widgets.

formloco can run anywhere. For more information check out:

https://github.com/formloco/wiki/Deployment

## Software Development Guide
Customize and rebrand formloco as your own. For more information check out: 

https://github.com/formloco/formloco/wiki/Software-Development-Guide.

## Micro Services
The app uses several Micro services based on an area of functionality. For example, there is an API Micro service, and another one for authentication, etc. For more information check out: 

https://github.com/formloco/formloco/wiki/Micro-Services.

## Security
The security model focuses on protecting your important data and the means by which it is shared and accessed.

Forms must be `Published` so that others can gain access.
Forms can be `Shared` without giving access to form data stored on the cloud.
Form data can be shared by invite only.
`Un-Publishing` an existing form removes access to all users but the Owner.
All data requests sent to the API endpoints require a valid token. 

Tokens are obtained in one of three ways:

- Upon signing up or by signing in, a token is issued.
- Forms shared by a link are issued a temporary token.
- Once signed in a temporary token can be issued by clicking on the `Token` button.

Each registered user `Owner` receives a `Tenant` database that is independent of other Tenants. For more information check out: 

https://github.com/formloco/formloco/wiki/Software-Development-Guide

## Documented API
When a form is published, the form itself can be shared and launched. In addition, each form comes with its own unique API that can be accessed through any REST tool. The API is documented using `Swagger`.

## Offline Support, Publish Form & Synchronization
The app communicates with a local IndexedDB that is automatically installed the first time run. This allows users to create and use formloco without creating an account or logging in. All form structures and related data are stored in indexedDB until the user logs in at which point form structures and data are synchronized to the cloud. For more information check out:

https://github.com/formloco/formloco/wiki/Offline-Support-&-Synchronization

## Sharing & Copy Link
Both forms and data can be shared with other users. Forms exist in your form library and they can be shared from there. Alternatively, you can share your entire library.

When you create a share, there are two roles to choose from; `Admin` or `Reporter`. The Admin role grants access to the form as well as data, while the Reporter is limited to launching the form.

Any published file can be shared by a `Copy Link`. The link can be pasted into emails, slack, web pages, etc. Copy Link comes with optional PIN protection. Unique PINs are generated and encrypted into the form upon creation.