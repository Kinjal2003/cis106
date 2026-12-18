# Linux File Inspection and Text Processing Commands

## `cat`

* **Definition:** Concatenates and prints the contents of one or more files to standard output, or creates/appends to files via redirection.
* **Usage/Formula:**
  ```bash
  cat [options] [file1] [file2] ...
  ```
* **Examples:**
  * Display a single file:
    ```bash
    cat notes.txt
    ```
  * Display multiple files with line numbers using `-n`:
    ```bash
    cat -n file1.txt file2.txt
    ```

---

## `tac`

* **Definition:** Prints files in reverse line order—starting from the last line and working up to the first (the reverse of `cat`).
* **Usage/Formula:**
  ```bash
  tac [options] [file1] [file2] ...
  ```
* **Examples:**
  * Print a file from bottom line to top line:
    ```bash
    tac log.txt
    ```
  * Reverse the lines of a file and save to a new file:
    ```bash
    tac input.txt > reversed.txt
    ```

---

## `head`

* **Definition:** Outputs the first part of files—by default the first `10` lines, or a specified number of lines or bytes.
* **Usage/Formula:**
  ```bash
  head [options] [file1] [file2] ...
  ```
* **Examples:**
  * Show the first `10` lines of a file:
    ```bash
    head data.txt
    ```
  * Show the first `5` lines of a file using `-n`:
    ```bash
    head -n 5 data.txt
    ```

---

## `tail`

* **Definition:** Outputs the last part of files—by default the last `10` lines—and can follow new lines appended to a file in real time.
* **Usage/Formula:**
  ```bash
  tail [options] [file1] [file2] ...
  ```
* **Examples:**
  * Show the last `10` lines of a file:
    ```bash
    tail syslog.txt
    ```
  * Show the last `20` lines using `-n`, or watch updates live using `-f`:
    ```bash
    tail -n 20 syslog.txt
    tail -f /var/log/syslog
    ```

---

## `cut`

* **Definition:** Extracts specific sections or columns from each line of input using a character/byte range or a field delimiter.
* **Usage/Formula:**
  ```bash
  cut [options] [file]
  ```
* **Examples:**
  * Extract the first and third colon-separated fields (common for `/etc/passwd` or CSV/delimited data) using `-d` and `-f`:
    ```bash
    cut -d':' -f1,3 /etc/passwd
    ```
  * Extract characters `1` through `5` of each line using `-c`:
    ```bash
    cut -c1-5 names.txt
    ```

---

## `sort`

* **Definition:** Sorts lines of text files or standard input alphabetically, numerically, or by a specified column/key.
* **Usage/Formula:**
  ```bash
  sort [options] [file]
  ```
* **Examples:**
  * Sort lines alphabetically:
    ```bash
    sort names.txt
    ```
  * Sort numbers in reverse (descending) order using `-n` and `-r`, and remove duplicates using `-u`:
    ```bash
    sort -nr numbers.txt
    sort -u list.txt
    ```

---

## `wc`

* **Definition:** Counts **w**ords, lines, bytes, and characters in files or standard input ("word count").
* **Usage/Formula:**
  ```bash
  wc [options] [file1] [file2] ...
  ```
* **Examples:**
  * Display line count, word count, and byte count for a file:
    ```bash
    wc report.txt
    ```
  * Count only lines (`-l`), words (`-w`), or characters (`-c`):
    ```bash
    wc -l report.txt
    wc -w report.txt
    wc -c report.txt
    ```