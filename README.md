# Notepad for Alfred

Notepad is an Alfred workflow that opens a small text editor in its own window. Use it to jot down a note for later or to edit text you have copied. The text is saved to a plain text file as you type, so it is still there the next time you open the notepad.

The workflow is built with the Alfred UI toolkit, so it needs Alfred 6 with the Powerpack.

## Usage

- Open the notepad with the `notepad` keyword, or with the Hotkey you set on the workflow's Hotkey object. The window stays open while you use other apps or Alfred itself, so you can paste into it from Alfred's Clipboard History.
- Type text after the keyword, as in `notepad call the bank`, to add a line to the note without opening the notepad. An open notepad window shows the new line within about a second.
- Use the "Add to Notepad" Universal Action on selected text or on a Clipboard History item to add it to the note and open the notepad.
- Other tools can call the External Trigger `notepad`. Without an argument it opens the notepad, and with an argument it adds the argument to the note.

## Configuration

| Setting | Default | Meaning |
| --- | --- | --- |
| Keyword | `notepad` | The keyword that opens the notepad. |
| Note File | empty | Path of the text file that holds the note. When it is empty, the note is `Notepad.txt` in the workflow's data folder. A leading `~` is expanded. |

The font and the window size are set in `workflow/notepad.alfredui/ui.json`.

## Limits

- The note is passed to the save script as a command-line argument, so it has to stay well under 1 MB.
- The window checks the note file once a second and reloads it when it changed on disk. If that happens while the window holds text that is not saved yet, the version on disk wins.
- The note file has to be UTF-8 text. The window shows nothing and stays read-only for a file in another encoding.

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
| `workflow/notepad.alfredui/notepad` | The zsh script that loads, saves and appends to the note file, and keeps the window in sync with it. |
| `workflow/icon.png` | The workflow icon. |

To share the workflow, right-click it in Alfred's preferences and choose "Export...". The export leaves out your own settings.
