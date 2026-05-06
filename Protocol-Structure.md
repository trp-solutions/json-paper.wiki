# Protocol Structure

The JSON Drawing Protocol uses a simple structured JSON payload containing metadata and an ordered list of drawing commands.

---

# Root Object

A protocol payload consists of a single JSON object:

```json
{
  "version": "1.0",
  "commands": []
}
```

---

# Fields

| Field | Type | Required | Description |
|---|---|---|---|
| version | string | Yes | Protocol version |
| commands | array | Yes | Ordered list of drawing commands |

---

# version

Specifies the protocol version used by the payload.

Example:

```json
{
  "version": "1.0"
}
```

## Notes

- Renderers may reject unsupported versions
- Future versions may introduce additional features
- Version values are treated as strings

---

# commands

Contains an ordered array of drawing commands.

Example:

```json
{
  "commands": [
    {
      "cmd": "clear",
      "args": {
        "color": "white"
      }
    }
  ]
}
```

Commands execute sequentially from first to last.

---

# Command Object Structure

Each command is represented as an object:

```json
{
  "cmd": "draw_line",
  "args": {}
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| cmd | string | Yes | Command identifier |
| args | object | Yes | Command arguments |

---

# cmd

The `cmd` field specifies the command type.

Example:

```json
{
  "cmd": "draw_rectangle"
}
```

See:

- [Command Reference](Command-Reference)

---

# args

The `args` object contains command-specific parameters.

Example:

```json
{
  "args": {
    "x_start": 0,
    "y_start": 0,
    "x_end": 100,
    "y_end": 100
  }
}
```

Argument structure depends on the command type.

---

# Sequential Execution

Commands execute in array order.

Example:

```json
{
  "commands": [
    {
      "cmd": "clear",
      "args": {
        "color": "white"
      }
    },
    {
      "cmd": "draw_line",
      "args": {
        "x_start": 0,
        "y_start": 0,
        "x_end": 100,
        "y_end": 100,
        "color": "black",
        "width": "1x1",
        "style": "solid"
      }
    }
  ]
}
```

Later commands may overwrite pixels produced by earlier commands.

---

# Minimal Valid Payload

Example minimal payload:

```json
{
  "version": "1.0",
  "commands": []
}
```

---

# Example Payload

```json
{
  "version": "1.0",
  "commands": [
    {
      "cmd": "clear",
      "args": {
        "color": "white"
      }
    },
    {
      "cmd": "draw_string",
      "args": {
        "x": 10,
        "y": 10,
        "text": "Hello world",
        "font": "font16",
        "foreground": "black",
        "background": "transparent"
      }
    }
  ]
}
```

---

# Renderer Recommendations

Renderers should:

- Process commands sequentially
- Ignore unsupported commands safely
- Ignore invalid arguments where possible
- Continue processing remaining commands after recoverable errors

---

# Related Pages

- [Protocol Overview](Protocol-Overview)
- [Command Reference](Command-Reference)
- [Color Palette](Color-Palette)
- [Image Encoding](Image-Encoding)