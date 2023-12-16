# DSdriveApi Class

## Methods

### `__init__(self, db_url, hook)`

Initializes the DSdriveApi instance.

**Parameters:**

- `db_url` (str): The URL of the MongoDB database.
- `hook` (HookTool): An instance of the HookTool class.

### `path_splitter(self, path)`

Splits a given path.

**Parameters:**

- `path` (str): The path to be split.

### `open_binary(self, path, mode)`

Opens a binary file.

**Parameters:**

- `path` (str): The path to the file.
- `mode` (str): The mode in which the file should be opened.

### `send_file(self, path)`

Sends a file.

**Parameters:**

- `path` (str): The path to the file.

### `download_file(self, path, target_path)`

Downloads a file.

**Parameters:**

- `path` (str): The path to the file.
- `target_path` (str): The path where the file should be downloaded.

### `list_dir(self, path)`

Lists the contents of a directory.

**Parameters:**

- `path` (str): The path to the directory.

### `remove_tree(self, path)`

Removes a tree. This method is not implemented yet.

**Parameters:**

- `path` (str): The path of the tree.

**Returns:**

- `int`: An error code, or 0 if successful.

### `get_info(self, path)`

Gets the info of a file or directory.

**Parameters:**

- `path` (str): The path of the file or directory.

**Returns:**

- `int`: An error code, or 0 if successful.