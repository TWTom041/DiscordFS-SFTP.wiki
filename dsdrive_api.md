# DSdrive API Reference

## HookTool Class

A tool to send data to multiple webhooks.

### Attributes

- **hooks (list):** A list of webhook URLs.
- **index (int):** The index of the current webhook URL.

### Methods

#### `__init__(self, hooks: List[str]) -> None`

Initialize the HookTool with a list of webhook URLs.

#### `get_hook(self) -> str`

Get the current webhook URL.

#### `send(self, *args, **kwargs) -> requests.Response`

Send data to the current webhook URL, handling rate limits.

- **args:** Arguments to be passed to `requests.post`.
- **kwargs:** Keyword arguments to be passed to `requests.post`.

Returns: `requests.Response` - The response of the request.

#### `get(self, *args, **kwargs) -> requests.Response`

Send a GET request to a URL, handling rate limits and nothing.

- **args:** Arguments to be passed to `requests.get`.
- **kwargs:** Keyword arguments to be passed to `requests.get`.

Returns: `requests.Response` - The response of the request.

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

Create a DSFile object.

#### `readable(self) -> bool`

Whether the file is readable.

#### `writable(self) -> bool`

Whether the file is writable.

#### `read(self, size: int = -1) -> bytes`

Read the file.

- **size (int):** The number of bytes to read. If -1, read the whole file.

Returns: `bytes` - The bytes read.

Raises: `OSError` - If the file is not readable.

#### `write(self, b: bytes) -> int`

Write to the file.

- **b (bytes):** The bytes to write.

Returns: `int` - The number of bytes written.

Raises: `OSError` - If the file is not writable.

#### `close(self) -> None`

Close the file and send the file to DSdrive if the file is writable.

## DSdriveApi Class

A class to interact with Discord's file storage system.

### Attributes

- **db (pymongo.database.Database):** The database object.
- **hook (HookTool):** The HookTool object.
- **root_id (bson.objectid.ObjectId):** The ID of the root directory.

### Methods

#### `__init__(self, url: str, hook: HookTool) -> None`

Create a DSdriveApi object, creates the root directory if it doesn't exist.

#### `clear(self) -> None`

Clear the database safely.

#### `path_splitter(self, path: str) -> List[str]`

Split a path into a list of directories.

#### `makedirs(self, paths: List[str], allow_many: bool = False, exist_ok: bool = False) -> Union[int, ObjectID]`

Create directories.

#### `find(self, paths: List[str], return_obj: bool = False) -> Union[int, ObjectID, dict]`

Find a path.

#### `send_file(self, path: str, file_obj: Union[str, BytesIO, DSFile] = None) -> None`

Send a file to DSdrive.

#### `open_binary(self, path: str, mode: str) -> DSFile`

Open a file.

#### `get_file_urls(self, path: str) -> List[str]`

Get the URLs of a file.

#### `download_file(self, path_src: str, path_dst: Optional[str] = None) -> None`

Download a file from Discord to the local filesystem.

#### `list_dir(self, path: str) -> Union[bool, NoneType, list, int]`

List a directory.

#### `remove_file(self, path: str) -> int`

Remove a file.

#### `remove_dir(self, path: str) -> int`

Remove a directory.

#### `remove_tree(self, path: str) -> int`

Remove a tree (not implemented).

#### `get_info(self, path: str) -> Union[int, dict]`

Get the info of a file or directory.

#### `set_info(self, path: str, info: dict) -> int`

Set the info of a file or directory.

## Main Block

The main block contains an example usage of the DSdriveApi and HookTool classes. The example involves creating instances, sending files, and performing various file operations.