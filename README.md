# TagPyrenees 🐾

TagPyrenees is a blazingly fast command-line tool that helps you find files in your codebase using a simple but powerful tagging system.

![A beautiful Great Pyrenees dog in the snowy mountains, which inspired the project's name.](https://github.com/QingYunTasha/TagPyrenees/assets/100518681/150bdeef-09bd-4be3-83ab-345e45058966)

## Features

*   **Query by Tag:** Find all files associated with a specific tag.
*   **Powerful Expressions:** Search with complex queries, including AND logic, negative tags, and exact phrase matching.
*   **Tag Discovery:** Instantly list all unique tags used across your project.
*   **Lightweight & Fast:** Built with Go to be a nimble and speedy addition to your workflow.

## How It Works

TagPyrenees finds tags written in a special comment on the **third line** of your `.go` files. The format is simple:

```go
/* @tags: sort,stack,binary-tree */
```

![Example of a tag comment in a Go file](https://github.com/QingYunTasha/TagPyrenees/assets/100518681/5a4e26ba-e699-4d8e-9531-88a9b7530686)

## Installation

You can install TagPyrenees directly using `go install`:

```bash
go install github.com/QingYunTasha/TagPyrenees@latest
```

Make sure your Go environment is set up correctly and that your `GOPATH/bin` is in your system's `PATH`.

## Usage

Here are the commands to get you started:

### `listtags`

Lists all unique tags found in the specified directory.

```bash
# List all tags in the current directory and its subdirectories
tagpyrenees listtags .
```

Example Output:
```
[sort stack binary-tree random set]
```

### `query`

Queries for files based on a tag or a more complex expression.

**1. Simple Tag Query**

Find all files with the `sort` tag.

```bash
tagpyrenees query . "sort"
```

**2. Expression Query**

To use expressions, add the `-e` or `--expression` flag.

*   **AND logic:** Find files with both `tree` AND `sort`.
    ```bash
    tagpyrenees query . "tree sort" -e
    ```
*   **Negative logic:** Find files with `tree` but NOT `binary-tree`.
    ```bash
    tagpyrenees query . "tree -binary-tree" -e
    ```
*   **Phrase matching:** Find files with the exact tag `'divide and conquer'`.
    ```bash
    tagpyrenees query . "'divide and conquer'" -e
    ```

Example Output:
```
[algorithms/sorting/quicksort.go, data-structures/trees/mergesort_tree.go]
```

## Building from Source

If you prefer to build from the source code:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/QingYunTasha/TagPyrenees.git
    ```
2.  **Navigate to the directory:**
    ```bash
    cd TagPyrenees
    ```
3.  **Build the application:**
    ```bash
    go build
    ```
This will create a `tagpyrenees` (or `tagpyrenees.exe` on Windows) executable in the directory.

## Project Background

### The "Why"

This project was born out of a need to organize a large repository of Data Structures and Algorithms code. With each file implementing one or more concepts, I needed a quick way to find all files related to, say, "graphs" or "dynamic programming". TagPyrenees was the solution!

### The Name

Why "Pyrenees"? Simple: I love dogs, especially the majestic Great Pyrenees!

---

Happy Tagging!
