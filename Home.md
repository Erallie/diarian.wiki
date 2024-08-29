Welcome to the Diarian wiki!

Here, you'll find in-depth documentation on the different features offered by this plugin.
# About Diarian
Diarian is your all-in-one journaling plugin for [Obsidian](https://obsidian.md).

This plugin adds functionality from the [Diarium](https://diariumapp.com/) journal app to the note-taking app we all know and love.

This plugin is *unofficial* to both [Obsidian](https://obsidian.md/) and [Diarium](https://diariumapp.com/).
# Features
## Key features
- A **Calendar** view that displays which days have daily notes on them.
	- Open daily notes directly from the calendar.
	- Create daily notes on any day from the calendar.
	- Commands to navigate between daily notes.
	- Display attached images on the tiles of days that include them.
- An **On this day** review pane in the sidebar.
	- Specify in the settings:
		- The interval between days to review (eg. every 3 months)
		- How long ago to start including notes (eg. 6 months ago or earlier)
	- Get notified when there are daily notes to review.
- Import a pre-existing journal from [Diarium](https://diariumapp.com/).
- A rating for each daily note that displays in the status bar.
	- Customize the Unicode characters or emojis used for the rating.
- Insert a timestamp into the active note.
- Optionally open the **Calendar** view and/or the **On this day** view on startup.
- Supports multiple notes per day.
	- The number of dots on each calendar tile is the number of notes that exist on that day.
- Supports daily notes that have the date or time specified in the file path instead of just the file name.
	- Allows for nested daily notes sorted in folders by year, month, or day (etc).
	- Unlike most other plugins I’ve encountered on the Obsidian marketplace.
## Planned features
Being in early development, there are some important features I have yet to add:
- The ability to automatically insert your template defined under **Settings → Daily notes** when creating a daily note.
- Options to specify what to do when importing a note/entry with a name that already exists.
	- Currently, the existing note is left untouched, and the new entry is not inserted.
## Excluded features
Since this plugin started as a project for my own personal use, there are features present in [Diarium](https://diariumapp.com/) that I do *not* plan on including in this plugin:
- The following views from [Diarium](https://diariumapp.com/):
	- The **Timeline** view
	- The **Map** view
		- I recommend using the [Map View](obsidian://show-plugin?id=obsidian-map-view) ([github](https://github.com/esm7/obsidian-map-view)) plugin for this feature. Diarian will automatically use your settings for it.
- Any embedded feeds & events not mentioned in [Key features](#key-features) or [Planned features](#planned-features).
- I *may* exclude the ability to insert a location based on your device's current location data.
	- It depends on the feasibility of implementation.
	- The [Map View](obsidian://show-plugin?id=obsidian-map-view) ([github](https://github.com/esm7/obsidian-map-view)) plugin can also be used as an alternative for this.
- The ability to lock and encrypt your vault.
	- For those features, I suggest plugins from the [Obsidian Marketplace](obsidian://show-plugin?id=password) like [Protected Note](obsidian://show-plugin?id=protected-note) ([github](https://github.com/mmiksaa/obsidian-protected-note)), [Password Protection](obsidian://show-plugin?id=password-protection) ([github](https://github.com/qing3962/password-protection)),[^1] or [Lock Screen](obsidian://show-plugin?id=obsidian-lock-screen-plugin) ([github](https://github.com/ericbiewener/obsidian-lock-screen-plugin)).[^1]
	- If you sync your vault, [Remotely Save](obsidian://show-plugin?id=remotely-save) ([github](https://github.com/remotely-save/remotely-save)) has an option to encrypt your files on the remote location. The files on your local computer will not be encrypted though.

Feel free to create an [issue](https://github.com/Erallie/diarian/issues) if you'd like me to include any of these features!
# Credits
- I made use of this [React calendar](https://github.com/wojtekmaj/react-calendar#readme) for my own **Calendar** view.
- I modified [this code](https://github.com/liamcain/obsidian-daily-notes-interface/blob/123969e461b7b0927c91fe164a77da05f43aba6a/src/settings.ts#L22-L47) from the [obsidian-daily-notes-interface](https://github.com/liamcain/obsidian-daily-notes-interface) to retrieve settings from the Daily notes core plugin and the [Map View](https://obsidian.md/plugins?id=obsidian-map-view) plugin.
	- The modifications in my own code can be found in [`get-daily-notes.ts`](https://github.com/Erallie/diarian/blob/eb08ddda08fdbe91632e4a4a4e966986e2bff052/src/get-daily-notes.ts#L9-L31) and in [`import-journal.ts`](https://github.com/Erallie/diarian/blob/eb08ddda08fdbe91632e4a4a4e966986e2bff052/src/import-journal.ts#L520-L543).
- I modified [this source](https://github.com/Kageetai/obsidian-plugin-journal-review/blob/c353550c49c274bbf3cc00026feca7e8766b0e48/src/main.ts#L82-L100) from the [Journal Review](https://obsidian.md/plugins?id=journal-review) plugin to learn how to open a custom view pane.
	- My own modifications can be found in [`main.ts`](https://github.com/Erallie/diarian/blob/eb08ddda08fdbe91632e4a4a4e966986e2bff052/main.ts#L533-L569) and [`note-preview.tsx`](https://github.com/Erallie/diarian/blob/73d8512a37c18f1cbc63e0a4d37bbb771c2f7716/src/views/react-nodes/note-preview.tsx#L84-L135).
- I modified [`NotePreview.tsx`](https://github.com/Kageetai/obsidian-plugin-journal-review/blob/33a69940a5fcb5cb0eb45d34fca619f570ab5854/src/components/NotePreview.tsx) and [`TimeSpan.tsx`](https://github.com/Kageetai/obsidian-plugin-journal-review/blob/33a69940a5fcb5cb0eb45d34fca619f570ab5854/src/components/TimeSpan.tsx) from the [Journal Review](https://obsidian.md/plugins?id=journal-review) plugin to display note previews.
	- The modifications in my own code are found in [`note-preview.tsx`](https://github.com/Erallie/diarian/blob/eb08ddda08fdbe91632e4a4a4e966986e2bff052/src/views/react-nodes/note-preview.tsx) and [`time-span.tsx`](https://github.com/Erallie/diarian/blob/ab81a1afddb1f90964b1d20501ebbbf7859204bc/src/views/react-nodes/note-preview.tsx#L51-L68).
- I referenced [JSON/CSV Importer](https://obsidian.md/plugins?id=obsidian-import-json) and the official [Importer](https://obsidian.md/plugins?id=obsidian-importer) to understand how to code my own import feature.
	- [These 7 lines](https://github.com/Erallie/diarian/blob/eb08ddda08fdbe91632e4a4a4e966986e2bff052/src/import-journal.ts#L217-L223) in my code were modified from [these 5 lines](https://github.com/farling42/obsidian-import-json/blob/8a995389f0bfac485c8d3b43621aed9b546ba963/main.ts#L610-L614) in [JSON/CSV Importer](https://obsidian.md/plugins?id=obsidian-import-json).
	- No substantial code (that I can find) was borrowed from the official [Importer](https://obsidian.md/plugins?id=obsidian-importer), but I used it for reference. If you find substantial borrowed code, please let me know in an [issue](https://github.com/Erallie/diarian/issues).