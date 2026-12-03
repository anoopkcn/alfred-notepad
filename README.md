# Notepad for Alfred

Notepad is an Alfred workflow that opens a small text editor in its own window. Use it to jot down a note for later or to edit text you have copied. It holds up to five notes, each in its own tab, and saves each note to a plain text file as you type, so it is still there the next time you open the notepad.

The workflow is built with the Alfred UI toolkit, so it needs Alfred 6 with the Powerpack.

## Usage

- Open the notepad with the `notepad` keyword, or with the Hotkey you set on the workflow's Hotkey object. The window stays open while you use other apps or Alfred itself, so you can paste into it from Alfred's Clipboard History.
- Switch notes with the tabs at the bottom of the window, with Cmd-1 to Cmd-5, or cycle through them with Cmd-] and Cmd-[. The icon on each tab shows the state of its file: a check mark when it is saved, a dot while it has unsaved changes, a blue arrow after it was reloaded because it changed on disk, and an orange warning when the file is not UTF-8 text. Hover over a tab to see the path of its file.
- Type text after the keyword, as in `notepad call the bank`, to add a line to a note without opening the notepad. The text goes to the first tab, unless you right-click another tab and choose `Use for "notepad <text>"`. An open notepad window shows the new line within about a second.
- Use the "Add to Notepad" Universal Action on selected text or on a Clipboard History item to add it to the same note and open the notepad.
- Other tools can call the External Trigger `notepad`. Without an argument it opens the notepad, and with an argument it adds the argument to the same note.

## Configuration

| Setting | Default | Meaning |
| --- | --- | --- |
| Keyword | `notepad` | The keyword that opens the notepad. |
| Tab 1 to Tab 5 | empty | The text file each tab shows, chosen with the file picker or typed as a path, and below it an optional tab name. A tab without a file is not shown, and a tab without a name is named after its file. Names longer than 12 characters are cut short. When no tab has a file, the notepad shows one tab for `Notepad.txt` in the workflow's data folder. A leading `~` is expanded. |

Tab 1 keeps the variable `note_file` of the single Note File setting from before tabs, so an existing note becomes the first tab. The other tabs use `note_file_2` to `note_file_5`, and the names use `tab_name_1` to `tab_name_5`.

The font and the window size are set in `workflow/notepad.alfredui/ui.json`.

## Limits

- Each note is passed to the save script as a command-line argument, so it has to stay well under 1 MB.
- The window checks the note files once a second and reloads any file that changed on disk. If that happens while the tab holds text that is not saved yet, the version on disk wins.
- The note files have to be UTF-8 text. A tab for a file in another encoding stays read-only, and the file is never written.
- A file set on two tabs gets only the first of them, because two tabs on one file would overwrite each other.

## Development

The `workflow` folder is the workflow itself. Link it into Alfred's preferences to run it from this repository:

```bash
ln -s "$PWD/workflow" "$HOME/Library/Application Support/Alfred/Alfred.alfredpreferences/workflows/user.workflow.$(uuidgen)"
```

Alfred reads `ui.json` each time the notepad opens, but it caches `info.plist`. After editing `info.plist` outside Alfred, reload the workflow:

```bash
osascript -e 'tell application "Alfred 6" to reload workflow "com.anoopkcn.notepad"'
```

| File | Purpose |
| --- | --- |
| `workflow/info.plist` | The workflow's objects, connections, configuration and About text. |
| `workflow/notepad.alfredui/ui.json` | The notepad window, written for the Alfred UI toolkit. |
| `workflow/notepad.alfredui/notepad` | The zsh script that loads, saves and appends to the note files, switches tabs, and keeps the window in sync with the files. The comment at its top lists its commands, the settings it reads, and the ids of the `ui.json` components it updates. |
| `workflow/icon.png` | The workflow icon, rendered at 512 x 512 from `assets/icon.svg`. |
| `assets/icon.svg` | The source of the workflow icon. It is kept outside `workflow`, so exports leave it out. |

To share the workflow, right-click it in Alfred's preferences and choose "Export...". The export leaves out your own settings.
