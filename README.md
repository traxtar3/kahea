# Recall Tree

A telephone recall tree in one HTML file: who calls whom, with each person's name, two labels, cell phone, desk phone, an optional third phone of any type, address and a note.

There is nothing to install, no server and no account. The page makes no internet connections. Put it in a folder, including one that syncs such as OneDrive, and open it in Chrome or Edge on a computer.

## Saving

The first time, click **Connect folder** and choose the folder the page is in. The page creates `recall-tree-data.json` there and saves every change to it right away. The browser remembers the folder; later it may ask you to click once to reconnect. Every change re-reads the file first, so two computers sharing a OneDrive folder don't overwrite each other.

The data file holds phone numbers and home addresses. Keep it where only the people who should see it can.

## Using it

- **+ Add person** in the top bar adds someone. With a person selected, it asks whether the new person is called by them or starts at the top level. You can also select someone and click **Add someone they call** in the side panel. A new person starts with the same Label-R as the one calling them.
- Click a tile to edit it in the side panel: name, Label-L, Label-R, cell phone, desk phone, a third phone (optional), address and note. Label-L and Label-R sit at the top left and right of the tile. For the third phone, **Type** is what shows beside the number on the tile, such as Home or DSN; left blank, it shows OTHER. Names and labels stay exactly as typed. Ten-digit phone numbers become 555-555-1234 and seven-digit ones 555-1234.
- **Drag** a person onto someone else to change who calls them, or onto **Whole tree** to make them top level. **Change** in the side panel does the same by clicking. **↑ Call earlier / ↓ Call later** set the order someone's caller makes their calls.
- People who call no one stack in a column, so the tree stays narrow. If a caller also calls people who have their own lists, those who call no one share one column at the start of that row.
- Smaller branches slide into empty space beside wider ones, and each level lines up across the tree.
- **Label-R boxes:** where a new Label-R starts, it also sits in a colored box above the tile. People below with Label-R left blank belong to it. **Label-R boxes** in the top bar hides them.
- **Address** and **Notes** in the top bar show or hide those lines on the tiles. Addresses start hidden. Each browser remembers the choice.
- **Find** searches names, both labels and phone numbers. **Levels**, **Zoom**, the mouse wheel and dragging open space help with a large tree. Double-click a person to show only their branch.
- **Remove** deletes a person and their details. If they call others, you choose whether those move up a level or go too.

## Export and print

- **Export CSV**: a table of everyone, sorted by name as typed, with Label-L, name, Label-R, cell phone, desk phone, the third phone's type and number, and address. Excel opens it.
- **Print** asks what to print and whether to include addresses:
  - **The recall tree**, on landscape pages. A tree too wide to read on one page can print as an overview followed by a page for each branch, or all on one page, small.
  - **Contact list, sorted by name**: the same table as the export, on portrait pages.
