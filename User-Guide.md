# RPG Sheet User Guide

Welcome to the user guide ! In this guide, we will try and go through every functionnality our little application has to offer !

## Start screen

On start screen, you will see these two icons : New page and Open sheet.

The New page button will allow you to start your own RPG Sheet : simply click it and it will open a dialog to select your first pages background.

The open sheet button will allow you to open an existing ".rpSheet" file and start editing the sheet.

## Main sheet edition screen

When you open a sheet or select a new image for your first page, you land on the sheet edition screen. Here you can do many things.

### Tools

* Default tool : This is the tool you can use to fill in your sheet once every field has been placed
* Edition tool : This tool is used to fine tune the fields you place on the sheet. Its usage will be described later in this document.
* Text input tool : This tool is used to create simple, one-line text fields on the sheet
* Text area tool : This tool is used to create multi-line text fields on the sheet
* Checkbox tool : This tool is used to create checkboxes on the sheet
* Page edition tool : This tool is used to manage pages order, add pages and replace pages background
* Field ordering tool : This tool is used to easily set the fields order in the page to allow easier navigation for the players

### Adding fields

You can add a field to the page by selecting the text input tool, the text area tool or the checkbox tool. Then click and drag the mouse to trace the field. Release the click to add the field to the page. You can add as many fields as you want on the page, without changing tool if you have multiple field of the same kind to add.
The three tools work similarly.

### Editing fields

After adding a field, you might want to move it a little to be more precise, or to change its size. The editing tool is what you need !

After selecting the editing tool, all fields will have a red border to help you locate it more precisely. When you click a field, its border will turn blue and a box will appear, describing the field settings. In this box, you can : 

* Change the field type, with the select field on top of the settings box
* Move the field by changing the position h (horizontal) and v (vertical) values, or using the arrows on your keyboard
* Resize the field by changing the size h (horizontal) and v (vertical) values, or using the arrows on your keyboard with the Shift key
* Change the field order in the sheet
* Set it as reference to align other fields to it
* Add custom CSS (Warning : some CSS values, such as the border or positionning values, are uneditable and will not be taken into account. All other values are accepted)
* Copy the field, allowing you to place an identical field regarding size and custom CSS on the sheet (shortcut: Ctrl+C)
* Delete the field (shortcut: Delete)
* Save the field settings and close the window (shortcut: Esc)

The movement and resize controls can be modified by the Ctrl key to have a greater impact, or the Alt key for more precision.

### Align fields

In the field settings view, four buttons can help you align fields. Once you have selected a field and clicked one of those buttons, the field border will turn green. Then, any red field you click will be aligned with the green field, on the side you selected. Once done, you can click the "Done" button at the bottom of the screen, or hit the Escape key.

### Ordering fields

When filling your sheet, a useful shortcut is the Tab key, used to jump from one field to another in order. You can specify that order when editing the sheet, with two solutions : 

* You can use the Edition tool to set the order numbers one by one
* You can use the Field ordering tool to make this process easier

Once you select the field ordering tool, every field will have a red border with a little box at their top-right indicating its current order in the sheet. On the bottom left of the creen, a text-box will indicate the next order to be set. You now just have to click the fields in the right order to set the order correctly.

## Page edition

Once ou completed a page, you might add some more. To do so, select the Page edition tool. A box will open, showing you all the pages created so far. On this box, you can delete pages, move them in the document and add pages. You can also replace a page's background by clicking it on the box. A dialog will open to select the new background on your filesystem. Once done, click the save button to return to the sheet filling tool.

## Saving and opening pages

You can click File > Save to save your sheet. If no file has been created before, a dialog will open to let your select the right folder and file name for your sheet (shortcut: Ctrl+S).
You can also Save As to select a new file without replacing the old one (shortcut: Ctrl+Shift+S).
Lastly, you can save you file as a sheet template, which will create a "*rpSheet" file without any value saved. Useful when creating your sheet, or modifying an existing one without losing your character's values.

To open a page, you can select File > Open (shortcut: Ctrl+O).

## Zooming on pages

You can zoom on the sheets with Ctrl+Scroll, or Ctrl++ or Ctrl+-. Three presets are there to easen your zooming : Ctrl+0 will zoom to have the page's height displayed entirely on screen, Ctrl+1 will zoom to the original sheet size, and Ctrl+2 will zoom to have the page's width filling the screen.

## What now ?

That's about it ! Do not hesitate to create issues requesting new features or bug fixes, I will look into them ! Thank you for downloading my app, I hope you like it !