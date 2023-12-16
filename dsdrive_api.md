# DSdrive API Reference

## HookTool Class

A tool to send data to multiple webhooks.

### Attributes

- **hooks (list):** A list of webhook URLs.
- **index (int):** The index of the current webhook URL.

### Methods

#### `__init__(self, hooks: List[str]) -> None`

Initializes the HookTool with a list of webhook URLs.

**Parameters**
- **hooks (List[str]):** A list of webhook URLs.

#### `get_hook(self) -> str`

Gets the current webhook URL.

**Returns**
- str: The current webhook URL.

#### `send(self, *args, **kwargs) -> requests.Response`

Sends data to the current webhook URL, handling rate limits.

**Parameters**
- **args:** Arguments to be passed to `requests.post`.
- **kwargs:** Keyword arguments to be passed to `requests.post`.

**Returns**
- requests.Response: The response of the request.

#### `get(self, *args, **kwargs) -> requests.Response`

Sends a GET request to a URL, handling rate limits and nothing.

**Parameters**
- **args:** Arguments to be passed to `requests.get`.
- **kwargs:** Keyword arguments to be passed to `requests.get`.

**Returns**
- requests.Response: The response of the request.

## DSFile Class

A file-like object that can be used to read and write files on DSdrive.

### Attributes

- **url (str):** The URL of the file.
- **path (str):** The path of the file.
- **dsdrive (DSdriveApi):** The DSdriveApi object.
- **mode (str):** The mode of the file.
- **_read (bool):** Whether the file is readable.
- **_write (bool):** Whether the file is writable.

### Methods

#### `__init__(self, url: str, path: str, dsdrive: DSdriveApi, mode: str = "r") -> None`

Creates a DSFile object.

**Parameters**
- **url (str):** The URL of the file.
- **path (str):** The path of the file.
- **dsdrive (DSdriveApi):** The DSdriveApi object.
- **mode (str):** The mode of the file.

#### `readable(self) -> bool`

Checks whether the file is readable.

**Returns**
- bool: True if the file is readable, False otherwise.

#### `writable(self) -> bool`

Checks whether the file is writable.

**Returns**
- bool: True if the file is writable, False otherwise.

#### `read(self, size: int = -1) -> bytes`

Reads the file.

**Parameters**
- **size (int):** The number of bytes to read. If -1, reads the whole file.

**Returns**
- bytes: The bytes read.

**Raises**
- OSError: If the file is not readable.

#### `write(self, b: bytes) -> int`

Writes to the file.

**Parameters**
- **b (bytes):** The bytes to write.

**Returns**
- int: The number of bytes written.

**Raises**
- OSError: If the file is not writable.

#### `close(self) -> None`

Closes the file and sends the file to DSdrive if the file is writable.

## DSdriveApi Class

A class to interact with Discord's file storage system.

### Attributes

- **db (pymongo.database.Database):** The database object.
- **hook (HookTool):** The HookTool object.
- **root_id (bson.objectid.ObjectId):** The ID of the root directory.

### Methods

#### `__init__(self, url: str, hook: HookTool) -> None`

Creates a DSdriveApi object, creates the root directory if it doesn't exist.

**Parameters**
- **url (str):** The URL of the MongoDB database.
- **hook (HookTool):** The HookTool object.

#### `clear(self) -> None`

Clears the database safely.

#### `path_splitter(self, path: str) -> List[str]`

Splits a path into a list of directories.

#### `makedirs(self, paths: List[str], allow_many: bool = False, exist_ok: bool = False) -> Union[int, ObjectID]`

Creates directories.

#### `find(self, paths: List[str], return_obj: bool = False) -> Union[int, ObjectID, dict]`

Finds a path.

#### `send_file(self, path: str, file_obj: Union[str, BytesIO, DSFile] = None) -> None`

Sends a file to DSdrive.

#### `open_binary(self, path: str, mode: str) -> DSFile`

Opens a file.

#### `get_file_urls(self, path: str) -> List[str]`

Gets the URLs of a file.

#### `download_file(self, path_src: str, path_dst: Optional[str] = None) -> None`

Downloads a file from Discord to the local filesystem.

#### `list_dir(self, path: str) -> Union[bool, NoneType, list, int]`

Lists a directory.

#### `remove_file(self, path: str) -> int`

Removes a file.

#### `remove_dir(self, path: str) -> int`

Removes a directory.

#### `remove_tree(self, path: str) -> int`

Removes a tree (not implemented).

#### `get_info(self, path: str) -> Union[int, dict]`

Gets the info of a file or directory.

#### `set_info(self, path: str, info: dict) -> int`

Sets the info of a file or directory.