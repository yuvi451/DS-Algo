# Groot — our personal version control system

Groot is a v0 of a Git-like version control system written in plain JavaScript (Node.js). It is built on the same core ideas Git uses internally: content-addressed objects identified by SHA-1 hashes, a staging area (index), a `HEAD` pointer, and commits that link to their parent commit to form a history tree.

## Features (v0)

| Command | What it does |
|---|---|
| `./groot.mjs init` | Creates the `.groot` folder (`objects/`, `HEAD`, `index`) — like `git init` |
| `./groot.mjs add <file>` | Hashes the file content (SHA-1), stores it as a blob in `.groot/objects`, and adds `{ path, hash }` to the staging area |
| `./groot.mjs commit "<message>"` | Creates a commit object (timestamp, message, staged files, parent), stores it by its hash, moves `HEAD` to it and clears the staging area |
| `./groot.mjs log` | Walks from `HEAD` through each commit's `parent` and prints the history |
| `./groot.mjs show <commitHash>` | Shows the files of a commit and a coloured line diff against the same file in the parent commit |

## How it works

```
.groot/
├── objects/   # blobs (file contents) and commits, each stored in a file named by its 40-char SHA-1 hash
├── HEAD       # hash of the latest commit
└── index      # staging area: JSON array of { path, hash }
```

- **Hashing** — `crypto.createHash('sha1').update(content, 'utf-8').digest('hex')` gives the same 40-character hex hash format Git uses.
- **Add** — read file → hash content → write blob to `objects/<hash>` → push `{ path, hash }` into `index`.
- **Commit** — read `index` → read current `HEAD` as parent → build `{ timeStamp, message, files, parent }` → hash the JSON → write it to `objects/<hash>` → update `HEAD` → reset `index` to `[]`.
- **Log** — iterative traversal from the current commit up to the root (the first commit has no parent), like walking from a child node to its ancestors.
- **Show / diff** — for every file in the commit, find the same path in the parent commit and compute a line diff with the `diff` package; added lines print in green with `++`, removed lines in red with `--`, unchanged lines in grey.

## Setup

```bash
npm install
chmod +x groot.mjs
```

The `#!/usr/bin/env node` shebang lets the file run directly as `./groot.mjs`, and `commander` parses the command-line arguments from `process.argv`.

## Example

```bash
./groot.mjs init
./groot.mjs add sample.txt
./groot.mjs add sample2.txt
./groot.mjs commit "First commit"

# edit sample.txt
./groot.mjs add sample.txt
./groot.mjs commit "Second commit"

./groot.mjs log
./groot.mjs show <commitHash>
```

## Dependencies

- [`commander`](https://www.npmjs.com/package/commander) — CLI commands
- [`diff`](https://www.npmjs.com/package/diff) — line-by-line diffing (`diffLines`)
- [`chalk`](https://www.npmjs.com/package/chalk) — coloured terminal output

Everything else (`fs/promises`, `path`, `crypto`) is built into Node.js.

## Simplifications compared to Git

- Objects are stored as `objects/<full 40-char hash>`. Git uses the first 2 characters as a folder name and the remaining 38 as the file name.
- Objects are stored as plain text, not zlib-compressed.
- No author information on commits yet.
- No branching yet. Branches are just pointers to commits, so they could be added by storing branch names → commit hashes in a branches file.
- Every command creates a `Groot` instance, whose constructor calls `init()`. So after the first `init`, each command also prints "Already initialised the .groot folder".
