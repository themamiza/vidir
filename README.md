# vidir

`vidir` is a lightweight Python utility for managing files and directories through your preferred text editor. It lets you rename, move, or delete multiple entries by editing a plain-text list.

## Installation

```sh
git clone https://github.com/themamiza/vidir.git
cd vidir
mkdir -p ~/.local/bin
install -m 755 vidir ~/.local/bin/vidir
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

```sh
vidir [files or directories...]
```

```sh
vidir
vidir ~/Downloads
vidir file1.txt file2.txt
EDITOR=nvim vidir
```

With no arguments, `vidir` lists the entries in the current directory. For directory arguments, it lists their immediate contents.

Each entry has a numeric ID followed by its path:

```text
1   report.txt
2   notes.txt
3   old.txt
```

- Edit a path to rename or move the entry, keeping its ID unchanged.
- Remove an entire line to delete the corresponding entry.
- Leave a line unchanged to preserve the entry.

Changes are applied after the editor closes.

## Dependencies

- Python 3 (standard library only)
- A text editor specified by `$EDITOR` (defaults to `vim`)

**Note:** Deletions are permanent; only empty directories can be removed. Existing destination files may be overwritten, and name swaps are not safely supported. Review edits carefully before closing the editor.

## License

[GNU General Public License v3.0](LICENSE).
