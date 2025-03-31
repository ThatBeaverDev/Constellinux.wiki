# Step one: Cloning Repositories
There are 3 repos you are going to need.

These are:
- https://github.com/ThatBeaverDev/thatbeaverdev.github.io
- https://github.com/ThatBeaverDev/nordOS
- https://github.com/ThatBeaverDev/aurora

The commands to pull these are as follows:
```bash
git clone https://github.com/ThatBeaverDev/thatbeaverdev.github.io

cd thatbeaverdev.github.io

git clone https://github.com/ThatBeaverDev/nordOS
git clone https://github.com/ThatBeaverDev/aurora
```

Then, you can open the nordOS folder in your editor.
From there, I'd recommend opening Aurora too, in VS code you can use `File -> Add Folder to Workspace`.

You remember that original directory, thatbeaverdev.github.io?
In there is a python script, `localServer.py`. You can run it (feel free to change the port), and then access nordOS from the browser.

Default port is 8080, so try `http://localhost:555`. You should, in theory, be presented with the github.io homepage. From here, you can navigate to nordOS.

But, before you code away, there is a trick to make it boot faster. You can add ?dev=true to the URL of nordOS and when restarting, it will skip the bootloader and boot without a file. Also, with this enabled, `sse` in the console will allow access to the system object.
This also means you can access process data from `sse.processes[PID]`. Have a mess about! when you run your program, it gets the highest PID yet (rising order), so it should be at the highest PID.

Do note though: Processes without `frame()` get terminated immediately after reaching the runtime, to say, immediately. you can add `function frame() {}` to the end of your code and it will then stay open.

`local` is present under `variables`.

All the terms here will be explained in the next section.d

# Step 2: Folder Structure
Within the nordOS repo, which you generally won't need to edit, is all the nordOS parts.

Within the Aurora repo, the directory `pkgs` has a folder for each package.

You can create one with the name with which you will install it. It is recommended to add this name to the `packages` array within nordOS's index.json file, so it gets auto installed.

Next are the files within the directory. you need an `info.json` file and a `src` file, you can borrow from other packages.

Here's a example info.json file, from fortune since it uses most of the options:
```JSON
{
	"name":"fortune",
	"author":"ThatBeaverDev",
	"directory":"/usr/games",
	"directories": [
		"/usr/games",
		"/usr/share/games",
		"/usr/share/games/fortunes"
	],
	"files": {
		"/fortunes/art": "/usr/share/games/fortunes/art",
		"/fortunes/computers": "/usr/share/games/fortunes/computers",
		"/fortunes/cookie": "/usr/share/games/fortunes/cookie",
		"/fortunes/education": "/usr/share/games/fortunes/education",
		"/fortunes/fortunes": "/usr/share/games/fortunes/fortunes",
		"/fortunes/kids": "/usr/share/games/fortunes/kids",
		"/fortunes/magic": "/usr/share/games/fortunes/magic",
		"/fortunes/miscellaneous": "/usr/share/games/fortunes/miscellaneous",
		"/fortunes/pets": "/usr/share/games/fortunes/pets",
		"/fortunes/wisdom": "/usr/share/games/fortunes/wisdom"
	}
}
```
From here:
- `name` is the filename the src is written to.
- `author` is your name (and doesn't matter too much)
- `directory` is where the `src` file, once renamed, is placed
- `lang` is the file extension (eg: `js` for a value for `.js` file, the `src` must also have the extension)
- `directories` is an array of directories to create - make sure they are in order of you are nesting
- `files` is a mapping of files to system directories
	- `/` here is the base of the directory under `pkgs`

Your `src` file, assuming it is either:
- `.js`
- or starts with `#! /usr/bin/node`
is JavaScript.

Note that your src file will only be callable by name if it either has the `.js` extension or no extension, and is in a directory within the path.

Here is an example function:

```js
function init(args) {
	console.warn("I am ran only at the start, and, if async, will halt execution, frame is never called unless I am done.")

	console.log(args[0] + " is what you entered.")

	console.post(parent)

	local.file = csw.fs.read("/bin/ls.js")
}

function frame() {
	console.log("I am ran every frame, and cannot be async or else I overlap (no waiting for async frames)")
}
```
Now, an explanation of all that:
- Function init and Function frame are called automatically
- **Console**
	- console.log, console.warn and console.error are automatically redirected to parent.
	- console.post also joins these functions as a way to send text to the log without the directory infront of it.
	- These functions return a value, which can be used with `console.edit` to edit a log to another value. See aurora for examples of this
- the Local variable is persistent between init and frame, and different instances of frame
- Parent goes to the parent process's local.shared, and can be used to communicate
- args, only valid with the init function, is an array of options from the terminal.
	- eg:
		- `myFile hello world`
		- args is this: `["hello", "world"]`

# Step 2: System calls
of course, an app isn't really an app without anything relating to calling the system. System calls are as follows:
## Filesystem
```js
csw.fs.read(directory, attribute)
```
Reads a file. attribute is optional and defaults to the contents. Parsed JSON can be returned will even be properly linked
```js
csw.fs.write(directory, contents)
```
Writes a file. Parsed JSON can be written no problems
```js
csw.fs.delete(directory)
```
Deletes a file.

```js
csw.fs.createDir(directory)
```
Creates a directory. Fails if the parent directory doesn't exist.
```js
csw.fs.deleteDir(directory)
```
Deletes a directory. Acts recursively and has no restrictions. Yes, this **can** and **will** delete `/` if you are not careful.
```js
csw.fs.listDir(directory)
```
Lists a directory. Returns as an array.

```js
csw.fs.isDirectory(directory)
```
Checks if a location is a directory.

```js
csw.fs.toDirectory(directory, baseDirectory)
```
Used often in the CLI for casting location inputs to valid directories. Example:

```js
const directory = "games"
const baseDirectory = "/usr/share"

const realDirectory = csw.fs.toDirectory(directory, baseDirectory)

console.log(realDirectory)
```
> Would log '/usr/share/games' to console.

### Processes
```js
csw.processes.execute(directory, arguements, sudoMode?)
```
Runs a file. is sudoMode is provided direct access to the system is provided through the `system` constant.
```js
csw.processes.terminate(PID)
```
Terminates a process. Likely will be removed in the future.

### GUI / Displays
These may be renamed in the future to more fitting names.
```js
csw.terminal.fullscreen(PID)
```
Puts your app in fullscreen, at the top of the stack.
```js
csw.terminal.set(PID, data)
```
Sets data to the display of your app. Note that things like inputs will reset and defocus when this is done, so `document.getElementById` is recommended instead of this most of the time.

# Step 3: Your repository
Please _**Don't**_ submit a pull request to the Aurora repository. Instead, make your own repository (it doesn't even have to be new, just a folder) and put your code in a folder there.

Eg:![[directories.png]]
Then, you can commit to github. You will also need to enable GitHub Pages, since it's simpler.

Now, the command to register this to an Aurora instance so it can install from here is:
```bash
sudo aurora source https://[username].github.io/[repository] as [username]
```
Note that the repository name only appears if there is more than once repository deployed to GitHub pages.

Now, to install packages, you can run this command:
```bash
sudo aurora install [username].[packageName]
```
And there you go! Now you should be able to develop apps for nordOS!