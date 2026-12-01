# Obsidian conceptual notes setup

My [Obsidian] vault setup with my personal notes taken out. It has the
folder layout, templates, themes, CSS snippets, plugins and plugin
settings, plus a handful of example notes so you can see how it looks
in use. Clone it and open the folder as a vault to try it.

[Obsidian]: https://obsidian.md

## Conceptual note-taking

The whole vault is built around one idea from Chris Pomeroy's video
[How to achieve more while studying less: Obsidian & Conceptual Notes][video].
My notes on the video are in
[`Library/Chris Pomeroy - How to achieve more while studying less.md`](<Library/Chris Pomeroy - How to achieve more while studying less.md>).

Most people take notes in order: one notebook per class, copying the
lecture top to bottom. Those notes are stuck in the professor's
structure and get thrown out at the end of the term.

I write notes about concepts instead. If a lecture covers decision trees,
the notes go in `Decision Tree.md`. When decision trees come up again in
another course or a paper, I open that same note and add to it.

What I do during a lecture or while reading:

1. Listen for the concepts underneath what's being said.
2. If it's a concept I don't have a note for, make a new note.
3. If I already have a note, add to it.
4. Link it to the other concepts it depends on, even if those notes
   don't exist yet. A dead link is a reminder to write that note later.
5. Skip anything obvious, anything I can look up in ten seconds, and
   worked examples. For examples I try to predict the next step, and only
   write down the steps where I guessed wrong.

The first version of a note is usually rough. It gets better each time
I come back to it.

### The example notes

The examples are a small machine learning cluster that shows how this
plays out:

- `Notes/` has the concepts: [Bias], [Variance], [Overfitting],
  [Bias-Variance Tradeoff], [Decision Tree], [Bagging], [Random Forest]
  and [Ensemble Learning]. Each one is short and links to the others.
  Open the graph view to see the cluster.
- [`MOC/Machine Learning.md`](<MOC/Machine Learning.md>) is a map of
  content, a page of links that gives you a way into the topic.
- [`Courses/Example Term/Example Course.md`](<Courses/Example Term/Example Course.md>)
  is a course hub. It links to concept notes and holds no lecture notes
  itself.
- `Library/` has a video note and a book note. Source notes stay short;
  anything worth keeping becomes its own concept note.
- [`Notes/Example Show - Example Episode.md`](<Notes/Example Show - Example Episode.md>)
  is what the Spotify clipper (below) produces.

Some links point at notes that don't exist, like `[[Boosting]]` and
`[[Cross-Validation]]`. That's on purpose. In a real vault those are the
notes waiting to be written.

[video]: https://youtu.be/MYJsGksojms
[Bias]: Notes/Bias.md
[Variance]: Notes/Variance.md
[Overfitting]: Notes/Overfitting.md
[Bias-Variance Tradeoff]: <Notes/Bias-Variance Tradeoff.md>
[Decision Tree]: <Notes/Decision Tree.md>
[Bagging]: Notes/Bagging.md
[Random Forest]: <Notes/Random Forest.md>
[Ensemble Learning]: <Notes/Ensemble Learning.md>

## Structure

New notes go into one flat `Notes/` folder. I find things through
search, links and MOCs, so I almost never open the folder tree.

```
Notes/         concept notes, all in one place
MOC/           maps of content, plus Bookshelf.base
Library/       books, videos, articles, web clippings
Courses/       one hub note per course that links into Notes/
Projects/
Meta/
  Templates/   Note, MOC, Book, Source, Library Item
  Web Clipper/ browser clipper templates
  Attachments/ images and PDFs
Scripts/       Spotify to Obsidian clipper for Scriptable
```

The templates only set frontmatter (`type`, `tags`, and sometimes
`status`, `source` or `author`). `Bookshelf.base` shows every `type: book`
note as a grid of covers.

## Spotify to Obsidian clipper (iOS)

[`Scripts/Spotify Now Playing to Obsidian.js`](<Scripts/Spotify Now Playing to Obsidian.js>)
is a [Scriptable] script for iPhone. One tap on a home screen widget
saves the podcast episode you're playing in Spotify as an Obsidian note,
with the current timestamp under `## Notes` so you can write the thought
down next to it. Tapping again later in the same episode adds another
timestamp to the same note.

It picks the episode in this order: an episode link shared to it from
Spotify's share sheet, then whatever is playing on your account, then an
episode link on the clipboard. The note gets frontmatter (`title`, `show`
as a `[[link]]`, `author`, `source`, `published`, `created`, `duration`,
`cover`, `tags`), the cover image and a `## Notes` section.

[Scriptable]: https://scriptable.app

### Setup

1. Install Scriptable from the App Store. Tap +, paste in the script and
   name it "Podcast to Obsidian".
2. Go to the [Spotify Developer Dashboard] and log in with the account
   you listen on. Create an app with any name, set the Redirect URI to
   `http://127.0.0.1:8888/callback`, check **Web API** and save. Copy the
   Client ID and Client Secret.
3. Fill in the config at the top of the script:

   | Setting | Value |
   | --- | --- |
   | `CLIENT_ID`, `CLIENT_SECRET` | From your Spotify app |
   | `REDIRECT_URI` | Leave it. It has to match the dashboard exactly |
   | `VAULT_BOOKMARK` | Name of the Scriptable file bookmark (`Obsidian`) |
   | `VAULT_NAME` | Your vault's name exactly as Obsidian shows it |
   | `FOLDER` | Folder the notes go in (mine is `Notes`) |
   | `MARKET` | Your country code, like `US` |

   Keep your real Client ID and Secret in Scriptable only. Don't commit
   them anywhere.
4. In Scriptable, go to Settings → File Bookmarks → + → Pick Folder and
   pick the vault's root folder (the one with `.obsidian` in it). Name
   the bookmark `Obsidian`.
5. Open the script, tap the settings icon at the bottom of the editor,
   and under Share Sheet Inputs turn on **URLs** and **Text**.
6. Start a podcast in Spotify and run the script once inside Scriptable.
   Log in with email and password (Google or Apple sign-in may not work
   in that window), tap Agree, then **Close**. The login is saved in the
   iOS Keychain and refreshes itself from then on.
7. Long-press the home screen → Edit → Add Widget → Scriptable → small.
   Long-press the widget → Edit Widget, set Script to "Podcast to
   Obsidian" and When Interacting to **Run Script**.

[Spotify Developer Dashboard]: https://developer.spotify.com/dashboard

### Use

While listening, tap the widget. Scriptable opens for a second, saves the
note and opens it in Obsidian.

To save an episode you aren't playing, open it in Spotify and go to
Share → More → Run Script → "Podcast to Obsidian". This saves the note
without opening Obsidian, because the share sheet can't switch apps.

### Troubleshooting

| Problem | Cause |
| --- | --- |
| No file bookmark named "Obsidian" | Bookmark name doesn't match `VAULT_BOOKMARK` (case-sensitive) |
| INVALID_CLIENT: Invalid redirect URI | The dashboard Redirect URI doesn't match the script |
| User not registered in the Developer Dashboard | You logged in with a different Spotify account. Add it under User Management |
| What's playing isn't a podcast episode | Music is playing |
| Note saves but Obsidian doesn't open | `VAULT_NAME` is wrong, or you ran it from the share sheet (expected) |
| Note lands in the wrong folder | The bookmark points at a subfolder instead of the vault root |
| Token refresh failed | Access was revoked in Spotify. Run the script in Scriptable to log in again |

## Web Clipper

`Meta/Web Clipper/` has templates for the [Obsidian Web Clipper] browser
extension. Import them in the extension's settings. All three save into
`Library/`.

- `podcast.json` saves podcast pages from the web (Spotify, Apple
  Podcasts, Overcast, Pocket Casts).
- `youtube-clipper.json` saves the embedded video, channel and upload date.
- `wikipedia-clipper.json` saves the article body without the navboxes.

[Obsidian Web Clipper]: https://obsidian.md/clipper

## Plugins

Vim mode is on. I keep vim keys on in most apps so I stay fluent.

| Plugin | What it's for |
| --- | --- |
| [Style Settings] | Tweak theme and snippet variables from settings |
| [Minimal Theme Settings] | Line width, color scheme |
| [Hider] | Hides tabs, status bar and vault name |
| [Thumbnails] | YouTube thumbnails inside notes |
| [Calendar] | Sidebar calendar that opens daily notes |
| [Code Styler] | Nicer code blocks |

[Style Settings]: https://github.com/mgmeyers/obsidian-style-settings
[Minimal Theme Settings]: https://github.com/kepano/obsidian-minimal-settings
[Hider]: https://github.com/kepano/obsidian-hider
[Thumbnails]: https://github.com/meikul/obsidian-thumbnails
[Calendar]: https://github.com/liamcain/obsidian-calendar-plugin
[Code Styler]: https://github.com/mayurankv/Obsidian-Code-Styler

## Snippets

- `bigger-headings.css` brings back a normal H1 to H6 scale, since Minimal's
  headings are nearly flat. You can adjust it in Style Settings.
- `hide-system-folders.css` hides `Meta/Templates` and `Meta/Attachments`
  in the file explorer.
- `graph-tag-color.css` makes tag nodes grey in the graph view.
- `TasksMonoEmojis-lucide.css` swaps the Tasks plugin emoji for [Lucide]
  icons. It's off by default.

[Lucide]: https://lucide.dev

## Themes

[Minimal] is the active theme. Baseline, Things, Ash Spruce, Ember Spruce
and LaTeX are installed too in case I want to switch.

[Minimal]: https://github.com/kepano/obsidian-minimal

## Hotkeys

| Keys | Action |
| --- | --- |
| `Ctrl+\` | Split right |
| `Ctrl+Alt+\` | Split down |
| `Alt+H/J/K/L` | Move focus left, down, up, right (Vim directions) |
| `Ctrl+W` | Close the pane (Obsidian default) |
| `Alt+1` / `Alt+2` | Toggle left / right sidebar |
| `Ctrl+T` | Insert template |
| `Ctrl+Alt+N` | New folder |
