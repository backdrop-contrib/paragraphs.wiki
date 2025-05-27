## Features in Development

If you're here to help test upcoming new features, you're probably looking for:
  - [Paragraphs Library wiki](https://github.com/backdrop-contrib/paragraphs/wiki/Paragraphs-Library)
  - [Layout Paragraphs wiki](https://github.com/backdrop-contrib/paragraphs/wiki/Layout-Paragraphs)

## Basic Instructions

### 1. Create a Paragraph Bundle: 
  - Go to **Structure > Paragraph Bundles** 
  (`admin/structure/paragraphs`) and click 'Add Paragraph Bundle'. Enter a name 
  for the bundle, and click 'Save Paragraph bundle'.
### 2. Add a field to a Paragraph Bundle
  - Example for adding a text field which can be used for adding content:
    - Click 'manage fields'
    - At 'Add new field'-> enter:
      - Label: 'Text'
      - Field type: 'Long text' 
    - and click the 'Save' button
    - click 'Save field settings'
    - at the bottom of that next page click 'Save settings'
  - Hide field labels
    - If you want to hide the label of the field you created from the page visitor:
      - click on tab 'Manage display'
      - Set the label of 'Paragraphs' to 'hidden' and click 'save'
### 3. Set permissions for your Paragraph Bundle
  - Go to /admin/people/permissions
  - Under "Paragraphs Bundle Permissions" set appropriate permissions for user roles to view, create, edit or delete your Paragraph Bundle
  - Note that if you don't set at least one user role to be able to view the Bundle, it will be invisible to everyone on the front end, including administrator role
  - Click 'Save permissions'
### 4. Add a Paragraphs field to your Content Type
  Go to Structure->Content types (admin/structure/types)
  - click 'manage fields' at the content type you want to add the Paragraph field to
  - At 'Add new field' enter:
    - Label: 'Paragraphs'
    - Field type: 'Paragraphs'
    - Leave widget on 'Embedded'
  - and click the 'Save' button
  - at 'Paragraphs field settings' set 'Number of values' to 'Unlimited'
  - click 'Save settings'
  - Hide field labels
  - If you want to hide the label of the field you created from the front-end page visitor:
    - click on tab 'Manage display'
    - Set the label of 'Paragraphs' to 'hidden' and click 'save'
### 5. Result
  - The content editor of your Backdrop site will now be able to add Paragraphs to the content type you selected.
  - The Paragraph content will display the same way as regular body content does after a default Backdrop installation.
