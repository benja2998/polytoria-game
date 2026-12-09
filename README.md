# Self hostable Polytoria

[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-brightgreen.svg)](https://opensource.org/licenses/MPL-2.0)
[![Godot Engine](https://img.shields.io/badge/Godot-4.7-blue?logo=godot-engine)](https://godotengine.org/)
[![.NET](https://img.shields.io/badge/.NET-10-purple?logo=dotnet)](https://dotnet.microsoft.com/)

## Usage

Export the client and/or server in Godot

### Environment

Set the `MainEndpoint` and `ApiEndpoint` environment variables to set the endpoints Polytoria will connect to for the API.

### Command line arguments

- `-network`: Role in the network. Can be either client or server (`out string? networkMode`)
  - Note: EVERY value of this argument that is not "server" is assumed to be client for some reason, instead of it throwing an error on unrecognized values
	```csharp
	if (networkMode == "server")
	{
		isServer = true;
	}
	else
	{
		isClient = true;
	}
	```
- `-entry`: Path entry (`out string? pathEntry`)
- `-token`: Token (`out string? token`)
- `-debug`: Debug address (`out string? debugAddress`)
- `-debug-id`: Debug ID (`out string? debugID`)
- `-address`: Address for client to connect to (`out string? connectAddress`)
  - Defaults to "127.0.0.1"
- `-world`: World for server to load (`out string? worldPath`)
- `-port`: Port for client to connect to (`out string? portStr`)
  - Defaults to "24221" (or "24220" for the creator)
- `-id`: Player ID (`out string? testUserID`)
- `-solo`: Solo path (`out string? soloPath`)
- `-nplr`: No idea what this is (`out string? nPlrStr`)
  - Defaults to "1"
- `-spawnpos`: Spawn position (`out string? spawnPosStr`)
- `-spawnrot`: Spawn rotation? (`out string? spawnRotStr`)
- `-ctoken`: Creator test token (`out string? ctoken`)
