**Node.Js tool** is a tool for working with the Node.Js server.

---

### Example usage

```C#
using GM.Windows.Tools;

var nodeJsServer = new NodeJsServer("C:/Program Files/nodejs");
// register for events
nodeJsServer.OutputLine += NodeJs_OutputLine;
nodeJsServer.Started += NodeJs_Started;
nodeJsServer.CompileStarted += NodeJs_CompileStarted;
nodeJsServer.CompileEnded += NodeJs_CompileEnded;

// starts the Node.Js server in the "C:/MyProject" directory
nodeJsServer.Ensure("C:/MyProject");

// ...

// you can check whether the Node.Js is currently compiling at any time
if(nodeJsServer.IsCompiling) {
    // Node.Js is currently compiling ...
}

// ...

// make sure to dispose it when you're done, so that it kills the background processes
nodeJsServer.Dispose();
```