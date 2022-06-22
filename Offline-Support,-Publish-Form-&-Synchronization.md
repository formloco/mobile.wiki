## Offline IndexedDB
The app communicates with a local `IndexedDB` that is automatically installed the first time run. The database consists of four data stores:

`Data` - Used to store data from forms when not online.

`Form` - Form json used to launch forms.

`List` - List json used for select and multi-select controls.

`List_Data` - List data for select and multi-select controls.

`Share` - Shared and update form json with other users.

## Publish Form
Forms are stored locally in IndexedDB until they are published at which point the form structure is copied to the cloud. Forms can be un-published which will prevent the form from being accessed by other users. When a form is un-published the form structure along with any data relating to the form is kept on the cloud.

## Form & Data Synchronization
Upon sign-in, Data, Form, List, List_Data, and Share are synced to the cloud. The purpose of syncing is to provide backup and distribution for data and form json, here is how it works:

<b>Data</b> - insert into user Tenant database, removed from local IndexedDB.

<b>Form</b> - insert or update (if form has data) to user Tenant database.

<b>List</b> - insert into user Tenant database, kept on local IndexedDB.

<b>List_Data</b> - insert or update into user Tenant database, kept on local IndexedDB.

<b>Share</b> - insert or update (if shared form has data) to form Tenant database.