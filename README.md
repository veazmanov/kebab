# 🥙 kebab

Renames everything that lands in your Downloads folder or on your Desktop to kebab-case, on a Mac.

```
Weber 1946 Science as a Vocation.pdf  ->  weber-1946-science-as-a-vocation.pdf
What's New_in Vim (2).PDF             ->  whats-new-in-vim-2.pdf
Paper v3.5.tar.gz                     ->  paper-v3-5.tar.gz
Заявление за достъп.docx              ->  заявление-за-достъп.docx
```

One Python file, no dependencies.

## Install

```sh
git clone https://github.com/veazmanov/kebab.git
cd kebab
./kebab -n         # shows what it would rename, changes nothing
./kebab install    # turns it on
```

Look at the `-n` list first: turning it on also renames what's already in
both folders, and there is no undo. Keep the folder where it is afterwards,
because macOS runs the script from there. If macOS asks whether Kebab may access
your Downloads or Desktop folder, click Allow.

`./kebab uninstall` turns it off.

## Use it by hand

```sh
kebab FILE...      # rename these files
kebab -n FILE...   # only show what would change
kebab              # rename everything in ~/Downloads and ~/Desktop
```

To run it from anywhere, link it into a folder on your `PATH`:

```sh
ln -s "$PWD/kebab" ~/.local/bin/kebab
```

## How it works

`install` gives macOS's launchd a small job that watches `~/Downloads`
and `~/Desktop` (`WatchPaths`). Whenever something in either folder changes,
launchd runs the script once, and the script goes through both and stops. Nothing stays
running in between, and it doesn't matter which browser or app saved the file.

A new file can keep its old name for about 10 seconds, because launchd waits that
long between runs. In a hurry? Type `kebab` and it happens at once.

macOS blocks background scripts from these folders without asking. So `install` also
makes a tiny app, `~/Applications/Kebab.app`, that does nothing but run the
script. The permission you give is for that app only, not for all of Python.

For each file, the script:

1. splits off the extension (`.tar.gz` stays in one piece)
2. makes the name lowercase and drops apostrophes
3. turns every run of spaces, punctuation and underscores into one hyphen

Letters of any alphabet are kept, accents included.

It is careful about a few things:

- **It never overwrites.** If a name is taken, it adds `-2`, `-3` and so on.
- **It leaves unfinished downloads alone**: `.part`, `.crdownload` and
  `.download` files, and the empty placeholder Firefox makes while downloading.
- **It skips** folders, links and hidden files.

Every rename is listed in `~/Library/Logs/kebab.log`.

## Licence

MIT
