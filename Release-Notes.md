## Release Notes for v1.2.0

_Released June 27 2018_

* In Container, the method GetListItemType has been improved to reduce delays.
* In DocX, the GetSections method and the Sections property will now return the same list of Section values.
* In DocX, inserting a document in an empty document will no longer remove listItems numbering.
* In Footer, the new “Images” property will now be available to get a list of images in the footer.
* In Paragraph, removing text that starts with a tab will no longer throw an exception.
* In Paragraph, a hyperlink can now be added with an anchor to point to a document’s bookmark.
* In Paragraph, the new method InsertTabStopPosition will now be available to position the tabs.
* In Paragraph, shading is now supported for specific text or a whole paragraph.
* In Paragraph, removing text with track changes will no longer cause a crash.
* In Paragraph, when adding an indentation hanging, the first line of text will no longer be offset to the left. Instead, the lines of text following the first line will be offset to the right.
* In Paragraph, the InsertHorizontalLine method now has a “position” parameter, to draw a line on the top or at the bottom of the paragraph.
* In Paragraph, the IndentationFirstLine and IndentationAfter properties will now return the correct values.
* In Paragraph, inserting text with tracking changes will now correctly integrate the new text.
* In Paragraph, adding a list before or after the paragraph will now be possible with the new InsertListBeforeSelf and InsertListAfterSelf methods.

## Release Notes for v1.1.0

_Released Oct. 3, 2017_

* In the Table, the horizontal alignment can now be modified.
* In a paragraph, the MagicText property will now have formatted texts. This will allow supporting highlighting with a specific color and having a strike through.
* In the Table, the Row Height, Cell Width and Cell Margins are no longer 25% too wide.
When merging cells, paragraphs are now trimmed to remove unnecessary blank lines.
* When appending to a paragraph, it is now possible to also provide a Formatting value to specify the format to apply to the text.
* Fixed a possible crash when the application does not have the access rights to retrieve the author of a change.