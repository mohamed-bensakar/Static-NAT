# Cabling Table

| Device A | Port | Device B | Port | Cable |
|---|---|---|---|---|
| Router0 | Gi0/0 | Switch0 | Fa0/1 | Copper straight-through |
| Switch0 | Fa0/2 | PC1 | Fa0 | Copper straight-through |
| Switch0 | Fa0/3 | PC0 | Fa0 | Copper straight-through |
| Router0 | Se0/0/0 | Router1 | Se0/0/0 | Serial (Router0 is the DCE end) |
| Router1 | Gi0/0 | Server0 | Fa0 | Copper cross-over |

Packet Tracer device names are used. Both routers have the hostname `Router` inside their configurations, so the files in `configs/` are named after the device names above.
