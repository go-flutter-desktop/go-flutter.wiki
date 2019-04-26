go-flutter exposes the flutter's [platform-channels](https://flutter.dev/docs/development/platform-integration/platform-channels) allowing you to write platform-specific code.  
Plugins development is where this project shine, with the power of Golang we only have to write multi-platform plugin once.

### Add plugins to your application
To add plugin you need to use [AddPlugin](https://godoc.org/github.com/go-flutter-desktop/go-flutter#AddPlugin)

If you are using [hover](https://github.com/go-flutter-desktop/hover) edit `desktop/cmd/options.go`.

Example:
```go
package main

import (
	"github.com/go-flutter-desktop/go-flutter"
	"github.com/go-flutter-desktop/plugins/path_provider"
)

var options = []flutter.Option{
	flutter.WindowInitialDimensions(800, 600),
	flutter.AddPlugin(&path_provider.PathProviderPlugin{
		VendorName:      "myOrganizationOrUsername",
		ApplicationName: "myApplicationName",
	}),
	// flutter.AddPlugin(&SomeOtherPlugin),
}
```

### Implement a plugin

If you want to implement a plugin make sure to read an existing implementation, [path_provider](https://github.com/go-flutter-desktop/plugins/blob/master/path_provider/plugin.go) is a good example.

For more information, read the GoDoc: [here](https://godoc.org/github.com/go-flutter-desktop/go-flutter#Plugin) and [here](https://godoc.org/github.com/go-flutter-desktop/go-flutter/plugin).