# PacketByte

PacketByte is a packet generation tool for Roblox developers.

It takes a packet schema and generates Luau code that handles the structure and validation of network packets. Instead of manually writing the same serialization logic for every packet, you define what a packet looks like and let PacketByte generate the code for you.

The idea is simple: define your packets once, generate the code, and use it in your Roblox game.

## Why PacketByte?

When working with RemoteEvents and RemoteFunctions in Roblox, it's easy to end up with networking code that becomes difficult to maintain.

You might have multiple packets carrying different data, repeated validation checks, and slightly different implementations across scripts.

PacketByte aims to make that process more organised by giving your packets a consistent structure.

## How it works

The workflow is fairly simple:

1. Create a JSON schema describing your packet.
2. Run the schema through PacketByte.
3. PacketByte generates a Luau module.
4. Use the generated module in your Roblox project.

For example, you could define a packet called `PlayerInput` and have PacketByte generate the corresponding `PlayerInput.luau` file.

The generated module contains the packet definition and the associated validation logic.

## Example

A packet schema might look something like this:

```json
{
  "name": "PlayerInput",
  "fields": {
    "direction": "Vector3",
    "jumping": "boolean"
  }
}
```
## Installation

### Requirements

Before using PacketByte, make sure you have:

- [Git](https://git-scm.com/) installed.
- [Roblox Studio](https://create.roblox.com/) installed.
- A local copy of the PacketByte repository.

### Getting PacketByte

Clone the repository:

```bash
git clone https://github.com/raycooon/PacketByte.git
```

Navigate into the project directory:

```bash
cd PacketByte
```

You now have the PacketByte source code locally.

### Generating your first packet

1. Create a JSON schema for your packet.
2. Open PacketByte using the project's supported development workflow.
3. Provide your schema to the generator.
4. Generate the corresponding Luau module.
5. Move the generated `.luau` file into your Roblox project.

Once the module is inside your Roblox project, you can require it from your scripts.

**Note:** PacketByte's installation and execution commands may change as the project develops. Check the repository for the latest supported workflow.

PacketByte uses the schema to generate a Luau module.

The generated file can then be required from your Roblox scripts rather than manually recreating the packet structure.

*Note: This is an illustrative schema. Refer to the actual schema format supported by your PacketByte version.*

## Using PacketByte in Roblox

Once you've generated your Luau modules, place them somewhere accessible to the scripts that need them in Roblox Studio.

A typical project structure could look like this:

```text
ReplicatedStorage
└── Packets
    └── PlayerInput
```

You can then require the generated module:

```lua
local PlayerInput = require(
    game.ReplicatedStorage.Packets.PlayerInput
)
```

The generated module can be used wherever your game needs to work with that packet.

## Who is this for?

PacketByte is intended for Roblox developers who:

- Work with RemoteEvents and RemoteFunctions.
- Want a consistent structure for network data.
- Are tired of writing repetitive validation code.
- Want packet definitions to be easier to maintain.
- Prefer generating boilerplate instead of writing it manually.

## Project status

PacketByte is a work in progress. Features, supported field types, and the schema format may change as development continues.

## Contributing

Suggestions, bug reports, and contributions are welcome.

If you find an issue or have an idea that could improve PacketByte, feel free to open an issue or submit a pull request.

---

Built for Roblox developers, with less boilerplate.