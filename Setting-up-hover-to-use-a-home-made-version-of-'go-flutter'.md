#### Work on 'go-flutter' source code
If you want to work on the 'go-flutter' source code and try your change in a hover project, you must:

 - clone the 'go-flutter' repo.  
   `git clone https://github.com/go-flutter-desktop/go-flutter` 
   `cd go-flutter`   
   `pwd` => `/home/drakirus/lab/go/src/github.com/go-flutter-desktop/go-flutter` in my case.

 - On your 'hover' test project, you must tell the golang tool-chain to use the `/home/drakirus/lab/go/src/github.com/go-flutter-desktop/go-flutter` path instead of the latest release available in github.   
   Place the following [`replace`](https://github.com/golang/go/wiki/Modules#when-should-i-use-the-replace-directive) directive in  `go.mod`:
   ```
   replace github.com/go-flutter-desktop/go-flutter => /home/drakirus/lab/go/src/github.com/go-flutter-desktop/go-flutter
   ```

You're all setup to work on 'go-flutter' source code! :confetti_ball: 

#### Linting
As 'go-flutter' uses the [`flutter/engine`](https://github.com/flutter/flutter/wiki/Custom-Flutter-Engine-Embedders) shared library, the linting tool might fail because the tool doesn't find the shared library.

```
$ go vet .
# github.com/go-flutter-desktop/go-flutter/embedder
/usr/sbin/ld: cannot find -lflutter_engine
collect2: error: ld returned 1 exit status
```

To solve the problem, you have to set the env variable `CGO_LDFLAGS` to the engine cache path.

On my machine it's:

```
export CGO_LDFLAGS="-L/home/drakirus/.cache/hover/engine/linux/"
```
