## Collection of tips and tricks found by go-flutter users

This list may be converted to go-flutter Option of plugins.

### 1. Windows console
On the Windows OS, the console keep showing and disappearing when using Dart [Process](https://api.dartlang.org/stable/2.4.1/dart-io/Process-class.html)?

Place the following `hide-cmd_windows.go` file into the `go/cmd/` directory: 
```go
package main

// the file hide-cmd_windows.go is used to hide console windows that keep
// showing up on each Dart Process.run calls

import "github.com/gonutz/w32"

func init() {
	console := w32.GetConsoleWindow()
	if console != 0 {
		_, consoleProcID := w32.GetWindowThreadProcessId(console)
		if w32.GetCurrentProcessId() == consoleProcID {
			w32.ShowWindowAsync(console, w32.SW_HIDE)
		}
	}
}
```
Found by [@Tokenyet](https://github.com/go-flutter-desktop/go-flutter/issues/156#issuecomment-527554137).  