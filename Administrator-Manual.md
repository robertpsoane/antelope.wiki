# Video Demo
There is a video demo of Antelope on [YouTube](https://www.youtube.com/watch?v=msIH9agVkDo), which summarises the content of this manual.

# User Management
User management is carried out via the Django user management system.  This can be from `Settings > Admin Panel`.

![Django user management system page.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/add_user.png)

To create a new user, select the `Add` button highlighted under `AUTHENTICATION AND AUTHORIZATION`

![User info input page.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/user_info.png)

Add a username and password in the `Add user` form, then press `Save`. The password must satisfy the following conditions:
* It be too similar to other personal information.
* It must contain at least 8 characters.
* It can’t be a commonly used password.
* It can’t be entirely numeric.

## User Permissions
The default user is a 'normal' user; they are not an administrator.  To set a user as admin, modify the user and check the `Staff status` box.

![User permissions.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/permissions.png)

# Schema Management
Schemas can be added from the `Settings > Labels` page within the admin panel, and pressing either the `New Class` or `Upload Schema` button.

![Add new label to schema.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/new_class_upload.png)

There are two methods to add schemas:
* Labels can be added individually via the web interface
* Entire schemas can be uploaded in JSON format.

Please note that once a label has been added it cannot be removed without resetting the entire system.  Class names, acronyms and descriptions can be edited via the yellow edit button on each class.

## Graphical Schema Setup
The `New Class` button brings up a form to add a new labelling class.  From here a class can be added.

![Add class modal.](https://raw.githubusercontent.com/wiki/robertpsoane/antelope/images/add_class.png)

## Schema Upload
To upload a schema in one go press the `Upload Schema` button, and upload a JSON containing the schema of the structure described below:

```
{
  "schema": [
    {
      "name": "[Name Goes Here]",
      "short": "NGH",
      "description": "The name goes in the name field, an acronym of 3 letters in the acronym, and the description here.  Put the levels in the levels field as below.",
      "levels": [-1, 0, 1]
    },
    {
      "name": "Put as many as you like!",
      "short": "PAL",
      "description": "Put as many of these structures as you like, one for each class",
      "levels": [-1, 0, 1]
    }
  ]
}

```
# Model Management
The model can be managed via the `Model` button in the Admin Settings.  From here the following can be changed:
* **Retrain Rate** - Number of turns labelled between retrains of the model. 
* **Batch Size** - How many turns are labelled at a time.  If Antelope is being run on a personal computer, should be set to 1, otherwise should be set to balance server load with inconvenience of high batch size.  Note that a batch is only saved once the entire batch has been labelled.
* **Models (if implemented)** - Which ML backend to use. Currently only one ML backend is implemented.
* **Model Parameters** - The parameters for the ML backend.