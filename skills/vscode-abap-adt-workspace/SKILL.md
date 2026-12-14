---
name: vscode-abap-adt-workspace
description: Operate on SAP ABAP objects in a VSCode virtual file system using ADT URIs and file tools. Use whenever reading, searching, creating, editing, syntax-checking, or activating ABAP classes, programs, interfaces, or test classes in an ADT-mounted repository (`abap:/repotree-v1/...`).
---

# ABAP ADT Workspace

Read, edit, create, check, and activate ABAP repository objects mounted via the ABAP Development Tools (ADT) virtual file system in VSCode.

## When to Use

- Searching for ABAP repository objects (classes, programs, interfaces, function modules, test classes)
- Viewing, editing, or creating source files inside `abap:/repotree-v1/...`
- Validating syntax and activating modified ABAP objects

## Workflow

### 1. Locate the Object and Retrieve ADT URIs

- If the exact object name or type is unknown, call `abap_repository_search_object`.
- Retrieve the object's file URIs with `abap_object_list_file_uris` (or `abap_object_get_file_uri`).
- Do not use `glob` or `grep` to search for, mount, or confirm ABAP file paths—ABAP code lives in a virtual file system over SAP, not on the local disk.

### 2. Convert the ADT URI to a Session File Path

`view`, `edit`, and `create` reject raw `abap:/` URIs because the editor appends them to the local working directory. Convert every ADT URI before calling file tools:

1. Replace the `abap:/` prefix with `/abap/-/`.
2. Replace each `%20` with a literal space.
3. Keep everything else identical (casing, object names, forward slashes `/`).

**Example:**

- **ADT URI:** `abap:/repotree-v1/<DEST>/System%20Library/<PKG>/Source%20Code%20Library/Classes/<CLASS>/<class>.clas.testclasses.abap`
- **Tool path:** `/abap/-/repotree-v1/<DEST>/System Library/<PKG>/Source Code Library/Classes/<CLASS>/<class>.clas.testclasses.abap`

### 3. Read, Edit, or Create the File

- **Read:** Use `view` with the converted `/abap/-/...` path. If `view` fails, fall back to `abap_object_read_file` using the original `abap:/...` URI, then still attempt edits with `edit`.
- **Modify existing file:** Always use `edit` with the converted `/abap/-/...` path. Never use `apply_patch`.
- **Create new file:** Always use `create` with the converted `/abap/-/...` path.

### 4. Validate and Activate

After every modification to an ABAP object:

1. Run a syntax check with `abap_object_check`.
2. Activate the object with `abap_object_activate`.

## Gotchas

- **Never use Windows backslashes (`\`) or relative paths** for ABAP files, even on Windows. Relative paths combine with the working directory and normalize to `\abap\-\...`, causing tool failures. Only local disk paths (such as `d:\...`) use backslashes.
- **Path errors on `edit`:** If `edit` fails with a path error (for example, `Expected an absolute session filesystem path`), verify the URI-to-path conversion and retry before assuming the file is read-only or asking the user to paste code manually.
- **Unrecoverable failures:** If `edit` still fails after verifying the path conversion, report the exact error message to the user and stop. If file tools cannot access a local disk folder (such as `d:\...`), inform the user directly instead of guessing path variants.