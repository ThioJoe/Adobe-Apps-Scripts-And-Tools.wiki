Extendscript external libraries allow adding native javascript methods, functions, etc that can be used with Extendscript. I've created my own to add various functionality that wasn't built into extendscript. Currently there's just one method for playing a system error sound but I'll add more to it over time.

## How to Use

1. Get the latest `ThioUtils.dll` from the Releases page of this repo
2. Load in your Extendscript script. For example:
```javascript
// Define full path to the dll file
var libFilename = "ThioUtils.dll";
var libPath = File($.fileName).parent.fsName + "/" + libFilename; // Assumes the dll is in the same path as the current script
// Load library into thioUtils object
var thioUtils = new ExternalObject("lib:" + libPath);
```

3. Use the methods like you would any other, such as:
```javascript
// Play system error sound
thioUtils.systemBeep();
```

4. Optional: Unload the library. Though it's really lightweight so you probably don't need to bother. Especially if you'll repeatedly be using it.
```javascript
thioUtils.unload()
```

## Currently available methods

- ### systemBeep()
  - Plays the standard windows error sound. Useful if you want to indicate an error / failure without popping up a message box.
  - Useful if you want to 