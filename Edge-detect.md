Super simple modules to detect signal edges. `pedge`, `nedge`, `npedge` signals kept high for 1 cycle when corresponding edges detected.
Mapping:
| Signal | Detected edge |
| ------ | ------ |
| `pedge` | Raising |
| `nedge` | Falling |
| `npedge` | Any |

Modules are simulated with [Icarus Verilog](http://iverilog.icarus.com).