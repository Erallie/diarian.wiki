# Instructions
## Calendar
Access the **Calendar** view from the context menu that opens after clicking the **ribbon icon**.

![open-calendar](https://github.com/Erallie/diarian/blob/master/Attachments/open-calendar.png)

The **Calendar** view displays all your daily notes in a calendar layout.

![calendar-view](https://github.com/Erallie/diarian/blob/master/Attachments/calendar-view.png)

- The number of **dots** ( • ) on a tile represents how many daily notes you have written that day.
- If you have images attached, the first image you attached that day will show up on the tile of that day.

Select the **plus button** ( ![plus button](https://github.com/Erallie/diarian/blob/master/Attachments/icons/lucide-plus.svg) ) to create a new note on that day.

![new-note-calendar](https://github.com/Erallie/diarian/blob/master/Attachments/new-note-calendar.png)

Select a note preview to open it.

![note-preview-calendar](https://github.com/Erallie/diarian/blob/master/Attachments/note-preview-calendar.png)

### Editor navigation
You can navigate between daily notes from the editor by using the following commands (See [Command palette](https://help.obsidian.md/Plugins/Command+palette)):
- **Diarian: Show daily note in calendar**
- **Diarian: Go to previous daily note**
- **Diarian: Go to next daily note**

These commands can also be accessed from the file and editor context menus.

![calendar-navigation](https://github.com/Erallie/diarian/blob/master/Attachments/calendar-navigation.png)
## On this day
Access the **On this day** view from the context menu that opens after clicking the **ribbon icon**.

![open-on-this-day](https://github.com/Erallie/diarian/blob/master/Attachments/open-on-this-day.png)

The **On this day** view displays notes written on previous days.

![on-this-day-view](https://github.com/Erallie/diarian/blob/master/Attachments/on-this-day-view.png)

The interval between days to review (eg. every 3 months) and how long ago to start including notes (eg. 6 months ago or earlier) can be adjusted under **Settings → Diarian → On this day**.

Select a note preview to open it.

![note-preview-on-this-day](https://github.com/Erallie/diarian/blob/master/Attachments/note-preview-on-this-day.png)
### Notifications
You can optionally receive a notification when there are daily notes from **On this day** to review.

To enable notifications, set **Settings → Diarian → On this day → Notifications** to either **Pop-up modal** or **Notice**.
#### Pop-up modals
Pop-up notifications will appear as a modal when you first open your vault.

![pop-up-notifications.png](https://github.com/Erallie/diarian/blob/master/Attachments/pop-up-notifications.png)

If dismissed by selecting **Open on this day** or **Ignore**, pop-up notifications will not appear again that day.

If **Remind me later** is selected, the notification will appear again after the chosen duration when your vault is open.
#### Notices
Notice notifications will appear when you first open your vault.

![notice-notifications.png](https://github.com/Erallie/diarian/blob/master/Attachments/notice-notifications.png)

Notices will remain onscreen until selected.
- Select the link to open the **On this day** view.
- Click or tap elsewhere on the notice to dismiss the notice.
## Importer
Access the **Importer** from the context menu that opens after clicking the **ribbon icon**.

![open-importer](https://github.com/Erallie/diarian/blob/master/Attachments/open-importer.png)

The **Importer** allows you to import a pre-existing journal from [Diarium](https://diariumapp.com/):
1. Follow the instructions onscreen to export your [Diarium](https://diariumapp.com/) journal to your local files.
2. After they've been exported, choose the exported zip file, and then select **Import**.
### Importer notes
- Attachments will be uploaded to the location specified under **Settings → Files and links → Default location for new attachments**.
- Properties will be populated according to the data exported from [Diarium](https://diariumapp.com/).
	- The **rating** property name can be set under **Settings → Diarian → Rating → Property name**.
	- If [Map View](obsidian://show-plugin?id=obsidian-map-view) ([github](https://github.com/esm7/obsidian-map-view)) is installed, the **location** property will use the name set under **Settings → Map View → Settings for the map view plugin. → Key for front matter location**.
	- Each tracker exported from [Diarium](https://diariumapp.com/) will be imported as an individual property.
## Rating
A rating will appear in the status bar whenever you're viewing a daily note.

![rating-status-bar](https://github.com/Erallie/diarian/blob/master/Attachments/rating-status-bar.png)

The status bar reads the note properties to determine the rating. If no rating has been set, the status bar will display an empty rating.

To set a rating, do one of the following things:
- Click the rating in the status bar (on desktop).
- Perform the **Diarian: Insert rating** command (See [Command palette](https://help.obsidian.md/Plugins/Command+palette)).
- Select **Insert rating** from the file context menu or the editor context menu.
	![rating-context-menu](https://github.com/Erallie/diarian/blob/master/Attachments/rating-context-menu.png)

A modal will then open that will allow you to set the rating as you like.

![rating-modal](https://github.com/Erallie/diarian/blob/master/Attachments/rating-modal.png)
### Customization
Under **Settings → Diarian → Rating**, you can set the **Filled rating item** and the **Empty rating item** to any Unicode character or emoji you like.

For example, here are some hearts:

![rating-heart-example](https://github.com/Erallie/diarian/blob/master/Attachments/rating-heart-example.png)

And here is some food:

![rating-pizza-example](https://github.com/Erallie/diarian/blob/master/Attachments/rating-pizza-example.png)
## Timestamp
To insert a timestamp, do one of the following:
- Perform the **Diarian: Insert timestamp** command (See [Command palette](https://help.obsidian.md/Plugins/Command+palette)).
- Select **Insert timestamp** from the editor context menu.
    ![timestamp-context-menu](https://github.com/Erallie/diarian/blob/master/Attachments/timestamp-context-menu.png)

If the active note is from the current day, only the time will be inserted in the timestamp. Otherwise, both the date and the time will be inserted.
## Multiple/nested daily notes
This plugin reads your settings under **Settings → Daily notes** to create new daily notes.
- To create **multiple notes per day**, you must change the **Date format** to include the time within the note name.
- To create **nested daily notes**, change the **Date format** to include **slashes** ( / ) to indicate folders and subfolders.

> #### Format example
> If you create a new daily note when
> - The **Date format** is set to `YYYY/M-MMMM/dddd, Do [at] h.mm A`
> - The current date is August 23, 2024
> - The time is 11:15 AM
> 
> A new note will be created:
> - Named **"Friday, 23rd at 11.15 AM"**
> - In the subfolder **"8-August"**
> 	- Nested under the folder **"2024"**

Once that is done, new notes with the new format will show up in the **Calendar**.