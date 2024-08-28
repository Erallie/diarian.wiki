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

[^1]: [Password Protection](obsidian://show-plugin?id=password-protection) ([github](https://github.com/qing3962/password-protection)) and [Lock Screen](obsidian://show-plugin?id=obsidian-lock-screen-plugin) ([github](https://github.com/ericbiewener/obsidian-lock-screen-plugin)) *only* put a password on your vault or a folder in your vault; they do *not* encrypt or decrypt it.
	
	If you require an encryption feature, browse the Obsidian Marketplace for [plugins with encryption](obsidian://show-plugin?id=encrypt).

Feel free to create an [issue](https://github.com/Erallie/diarian/issues) if you'd like me to include any of these features!