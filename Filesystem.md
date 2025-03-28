These Docs are Valid for v0.3.0 and later.

# Location
The Filesystem is located under the `system.fs` key.

# Structure
Here is an example filesystem:

```JSON
{
  "/": {
    "children": {
      "bin": {
        "type": "dir",
        "target": "/bin",
        "size": 4,
        "created": 0,
        "edited": 0
      },
      "file.txt": {
        "type": ".txt",
        "contents": "Hello, World!",
        "size": 13,
        "created": 0,
        "edited": 0
      }
    },
    "accessPerms": {
      "@everyone": {
        "read": true,
        "write": false
      },
      "ThatBeaverDev": {
        "read": true,
        "write": false
      }
    }
  },
  "/bin": {
    "children": {
      "ls.js": {
        "type": ".js",
        "contents": "// LS\n\nfunction init(args) {\n    console.post(csw.fs.listDir((args[0] || csw.terminal.dir)).join(\",   \"))\n}",
        "size": 107,
        "created": 0,
        "edited": 0,
        "accessPerms": {
          "ThatBeaverDev": {
            "write": true
          }
        }
      }
    },
    "accessPerms": {
      "@everyone": {
        "read": true,
        "write": true
      },
      "ThatBeaverDev": {
        "read": true,
        "write": false
      }
    }
  }
}
```

As can be seen, the system is indexed by directory with each file being under a directory.

# Directories
Each directory looks something like this:
```JSON
{
  "/": {
    "children": {
      "bin": {
        "type": "dir",
        "target": "/bin",
        "size": 4,
        "created": 0,
        "edited": 0
      },
      "file.txt": {
        "type": ".txt",
        "contents": "Hello, World!",
        "size": 13,
        "created": 0,
        "edited": 0
      }
    },
    "accessPerms": {
      "@everyone": {
        "read": true,
        "write": false
      },
      "ThatBeaverDev": {
        "read": true,
        "write": false
      }
    }
  },
```
Important keys being:
- Children
	- an Object that has each child file / link beneath it
- accessPerms
	- @everyone
		- Permissions for everyone
	- Per user permissions by username
		- Overrides @everyone

# Files
```JSON
{
    "ls.js": {
        "type": ".js",
        "contents": "// LS\n\nfunction init(args) {\n    console.post(csw.fs.listDir((args[0] || csw.terminal.dir)).join(\",   \"))\n}",
        "size": 107,
        "created": 0,
        "edited": 0,
        "accessPerms": {
            "ThatBeaverDev": {
                "write": true
            }
        }
    }
}
```
Important Keys Being:

- **Type**
	- Stores the filetype (extension).
	- *Dir* is written here for a directories.
	- *Link* is written here for aliases
- **Contents**
	- Stores the file contents in plaintext
- **Size**
	- Stores the file size in bits
- **Created**
	- Stores the created date in UNIX Timestamp
- **Edited**
	- Stores the edited date in UNIX Timestamp
- **Access Perms**
	- Stores the access perms in the same way as directories, this overriding the permissions for the directory

# Directory Links
```JSON
{
	"bin": {
		"type": "dir",
		"target": "/bin",
		"size": 4,
		"created": 0,
		"edited": 0,
		"accessPerms": {
			"ThatBeaverDev": {
					"write": true
			}
		}
	}
}
```
This is the same as a `file`, with the exception that:
- **Contents**
	- Not present for this structure
- **Target**
	- The directory name that the link points to

# Aliases
```JSON
{
	"text.txt": {
		"type": "alias",
		"target": "/home/ThatBeaverDev/file.json",
		"size": 4,
		"created": 0,
		"edited": 0,
		"accessPerms": {
			"ThatBeaverDev": {
				"write": true
			}
		}
	}
}
```
This is the same as `directory links`, but the target is the file directory.