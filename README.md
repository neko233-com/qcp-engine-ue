# qcp-engine-ue

Unreal Engine plugin for QCP protocol.

## Installation

1. Clone this repo into your project's `Plugins/` folder
2. Enable the plugin in Edit > Plugins
3. Regenerate project files

## Usage

```cpp
#include "QcpPlugin.h"

// Create QCP component
UQcpComponent* QcpComp = NewObject<UQcpComponent>(this);
QcpComp->RegisterComponent();

// Connect to server
QcpComp->Connect("127.0.0.1", 9000);

// Send data
TArray<uint8> Data;
// ... fill data
QcpComp->Send(Data);

// Receive delegate
QcpComp->OnDataReceived.AddDynamic(this, &AMyActor::HandleData);
```

## Features

- Blueprint compatible
- Async operations
- Cross-platform (Windows, Linux, macOS, Android, iOS)
- Configurable via Blueprint

## License

MIT License
