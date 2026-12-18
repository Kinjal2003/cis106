Name: KInjal Maheshwaria 


## Using Wildcards (`*`, `?`, and `[]`)

Wildcards (also called **globbing** patterns) are expanded by your shell (such as `bash` or `zsh`) **before** the command runs. The command itself usually sees the matching filenames rather than the wildcard characters.

| Wildcard | Meaning | Matches |
| :--- | :--- | :--- |
| `*` | Zero or more of any character | Any string length, including empty (`""`) |
| `?` | Any single character | Exactly one character (not empty) |
| `[]` | Any one character inside the set/range | One character from the list, range, or class |

---

### 1. The Asterisk (`*`)

Matches zero or more characters of any type.

* **List all `.log` files in a directory:**
  ```bash
  ls -lh *.log
  ```
* **Archive all files starting with `report_` into a backup folder:**
  ```bash
  cp report_* /tmp/backups/
  ```
* **Remove temporary files ending in `~` or `.tmp`:**
  ```bash
  rm -f *~ *.tmp
  ```

---

### 2. The Question Mark (`?`)

Matches **exactly one** character in that position—useful when filenames have fixed-width numbering or small variations.

* **Match two-digit backups like `db_01.sql` through `db_99.sql` (but not `db_100.sql`):**
  ```bash
  ls db_??.sql
  ```
* **Find image files with a single-character variation (`img1.png`, `img2.png`, `imgA.png`):**
  ```bash
  file img?.png
  ```
* **Move logs from a single month in `2026` (`app-2026-05-01.log` .. `app-2026-05-31.log`):**
  ```bash
  mv app-2026-05-??.log ./may-logs/
  ```

---

### 3. Character Classes (`[]`)

Matches **any single character** listed or ranged inside the brackets. You can also negate a set using `!` (or `^` in some shells) at the start: `[!0-9]`.

* **List files starting with `a`, `b`, or `c`:**
  ```bash
  ls [abc]*
  ```
* **Delete numbered drafts `draft1.md` through `draft5.md`:**
  ```bash
  rm draft[1-5].md
  ```
* **Copy files whose second character is NOT a digit (`f_a.txt`, `f_x.txt`, but not `f_1.txt`):**
  ```bash
  cp f_[!0-9].txt /tmp/review/
  ```

> **Tip:** Always test destructive commands like `rm` with `ls` or `echo` first (for example, `echo rm draft[1-5].md`) so you can verify which files match before deleting anything.

---

## Brace Expansion for Directory Structures

**Brace expansion** (`{...}`) generates multiple strings from comma-separated lists or ranges (`start..end` or `start..end..step`). Unlike wildcards, brace expansion does **not** require files or directories to already exist on disk—the shell generates the combinations first, and `mkdir -p` creates any missing parent folders automatically.

### Example 1: Multi-Environment Project Layout

Create a full application tree across `src`, `tests`, and `config` for multiple environments in one command:

```bash
mkdir -p my-app/{src/{api,models,utils},tests/{unit,integration},config/{dev,staging,prod}}
```

This creates:
* `my-app/src/api`, `my-app/src/models`, `my-app/src/utils`
* `my-app/tests/unit`, `my-app/tests/integration`
* `my-app/config/dev`, `my-app/config/staging`, `my-app/config/prod`

---

### Example 2: Year, Month, and Day Log/Archive Hierarchy

Combine numeric ranges (`..`) with zero-padding (`01..12`) to build a dated folder structure:

```bash
mkdir -p logs/2026/{01..12}/{raw,processed}
```

And if you need numbered worker or shard directories (`01` through `04`) inside each environment:

```bash
mkdir -p clusters/{us-east,eu-central}/worker-{01..04}/{data,logs}
```

---

### Example 3: Cross-Product Matrix (`{a,b}/{c,d}`)

Because brace expansions nest and multiply across segments, placing `{...}` on both sides of a `/` creates every combination:

```bash
mkdir -p media/{raw,edited}/{4k,1080p}/{landscape,portrait}
```

This generates $2 \times 2 \times 2 = 8$ leaf directories (`media/raw/4k/landscape`, `media/raw/4k/portrait`, and so on) in a single line.

