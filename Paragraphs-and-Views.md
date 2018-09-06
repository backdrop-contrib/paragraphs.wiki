If you want to access individual fields from a Paragraph bundle in a View, you need to perform the following steps:

1a\. Set up a view for the content type that your Paragraph bundle has been added to.

1b\. Connect the Paragraph bundle via a "Relationship" in Views (Note: when adding a relationship in your view, it won't match on searches for "paragraph" or "entity", but rather the name of the Paragraph bundle you created.)

2\. Once the relationship to the bundle is added, you can reference fields within the bundle in the Views "Fields" and "Filter Criteria" sections:

![Paragraphs & Views (Backdrop CMS)](https://user-images.githubusercontent.com/871421/43086230-7ce455a0-8e62-11e8-809b-640a28008f93.jpg)

**Please note: *** You can add Paragraph bundles directly to a View, and specify a display mode in the settings. The above is only needed if you want to access the fields directly.