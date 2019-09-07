The dart code cannot control the [`glfw.Window`](https://godoc.org/github.com/go-gl/glfw/v3.2/glfw#Window) size, position, ...  
To gain control over the `glfw.Window` we need to build your own plugin in order to access the underlying API, please read the [plugin wiki](https://github.com/go-flutter-desktop/go-flutter/wiki/Plugin-info) in order to learn more about the plugin architecture.

## Examples
### Case study #1
In this example, we answer the issue [#126](https://github.com/go-flutter-desktop/go-flutter/issues/126), _How to make the window not resizable_.

To make the window not resizable for the entire lifetime of the application, there is no need to use the [dart](https://flutter.dev/docs/development/platform-integration/platform-channels) and [Golang](https://godoc.org/github.com/go-flutter-desktop/go-flutter/plugin) platform-channels (one time call, no communication needed).

Using hover the file to edit is `go/cmd/options.go`.
By creating a custom [GLFW Plugin](https://godoc.org/github.com/go-flutter-desktop/go-flutter#PluginGLFW), we gain access to the [`glfw.Window`](https://godoc.org/github.com/go-gl/glfw/v3.2/glfw#Window) interface. Having access to the glfw.Window interface allows users to customize the window to their needs. 

Source code:
```go
package main

import (
	"github.com/go-flutter-desktop/go-flutter"
	"github.com/go-flutter-desktop/go-flutter/plugin"
	"github.com/go-gl/glfw/v3.2/glfw"
)

var options = []flutter.Option{
	flutter.WindowInitialDimensions(800, 600),
	flutter.AddPlugin(&WindowNotResizable{}),
	// ...
}

type WindowNotResizable struct{}

var _ flutter.Plugin = &WindowNotResizable{}     // compile-time type check
var _ flutter.PluginGLFW = &WindowNotResizable{} // compile-time type check
// WindowNotResizable struct must implement InitPlugin and InitPluginGLFW

func (p *WindowNotResizable) InitPlugin(messenger plugin.BinaryMessenger) error {
	// nothing to do
	return nil
}

func (p *WindowNotResizable) InitPluginGLFW(window *glfw.Window) error {
	window.SetSizeLimits(800, 600, 800, 600)
	return nil
}
```

### Case study #2
In this example, we answer the issue [#214](https://github.com/go-flutter-desktop/go-flutter/issues/214), _how to drag undecorated window_.

go-flutter has multiples [option](https://github.com/go-flutter-desktop/go-flutter/wiki/Options), one of them been [`flutter.WindowMode(flutter.WindowModeBorderless)`](https://github.com/go-flutter-desktop/examples/blob/0ea7805b51b086723f1f663a3adcf5db58691a33/draggable_borderless/go/cmd/options.go#L11).  
When this option is set, the window decoration (title bar, close/maximize/.. buttons) isn't displayed, meaning the window can't be `dragged around`, `maximize`, `closed`,.. using 'classic' mouse interaction.  

Wouldn't it be natural to use the [`AppBar` widget](https://api.flutter.dev/flutter/material/AppBar-class.html) to move the window?  

Well, it has been implemented as a example. If you launch [draggable_borderless](https://github.com/go-flutter-desktop/examples/tree/master/draggable_borderless), grab the `AppBar` and start dragging, the window will follow your cursor! 

In order to implement this feature, a [GLFW Plugin](https://godoc.org/github.com/go-flutter-desktop/go-flutter#PluginGLFW) has been created, the plugin code source is available directly in [options.go](https://github.com/go-flutter-desktop/examples/blob/master/draggable_borderless/go/cmd/options.go), making this example a good GLFW Plugin starting point.

### Note:
Make sure to read the [GLFW documentation](https://www.glfw.org/docs/latest/group__window.html) to know which functions are thread safe or not.  
If you happens to need to call functions on the main thread, use [`MethodChannel.HandleFuncSync`](https://godoc.org/github.com/go-flutter-desktop/go-flutter/plugin#MethodChannel.HandleFuncSync), in your Golang handler (the example `draggable_borderless` does it).

