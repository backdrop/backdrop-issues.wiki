Work in progress - list of things to manually test with new versions of CKEditor 5.
If something's missing, please complement, or report in our chat.

## Core functionality

- [ ] Link dialog and balloon toolbar
- [ ] Image dialog (open it, upload or select image and insert, replace image)
- [ ] Image caption toggle
- [ ] Image alignment
- [ ] Image drag-and-drop upload
- [ ] Styles configuration and usage in content
- [ ] Try different editor toolbar setups (less toolbar buttons, more toolbar buttons, different button combinations)
- [ ] Nested tags like tables or lists (save and then re-open the editor)
- [ ] Create a list (ol or ul) and save the node, make sure, the data-list-item-id attribute got removed from li after saving
- [ ] Add the Emojis button to the toolbar and open a node form - verify the button is there and functional

## Caused trouble in the past

**Code block indent lost**

Add a code block (pre) to content, which contains indentation. Save the node, open the node form again.

_Correct behavior:_ Code block indent is the same.


**Lists trigger reformat warning**

Add a list (ol or ul) to content, save the node, open the node form again.

_Correct behavior:_ Editor initializes without warnings, the list is unchanged.

The problem not only occurs with lists, but also with any nested tag structure, like tables or paragraphs nested in blockquotes.

**Lists trigger reformat warning when multiple editors in form**

Make sure there's another long text field with editor attached to the form.
Create a list in the second editor, save and reopen the node form.
