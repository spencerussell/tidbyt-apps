# Formotion

The five platonic solids - tetrahedron, cube, octahedron, dodecahedron,
icosahedron - in eased, tumbling 3D motion, in the classical face-count
order with a fade between solids. Render as depth-shaded wireframes
(closer = brighter) or shaded solids lit from the screen's top right,
with a color that drifts through a selectable palette across the loop.

## Config

| Field        | Default          | Notes                                       |
| ------------ | ---------------- | ------------------------------------------- |
| Solid        | All five (cycle) | Or lock to a single solid (seamless loop)   |
| Shaded solid | off              | Fill facets, lit from the screen's top right|
| Color drift  | Rainbow          | Rainbow, Heat map, Synthwave, Ocean, Aurora, or Fixed color |
| Fixed color  | #00FFC8          | Edge color when Fixed color is selected     |

Palettes are RGB gradient stops sampled cyclically across the loop;
stop lists are ping-pong ordered (out and back) so the loop's wrap
point is as smooth as every other transition.

## Develop

```sh
pixlet serve formotion.star                  # live preview at localhost:8080
pixlet render formotion.star --gif -o preview.gif
pixlet render formotion.star solid=icosahedron palette=heat shaded=true
pixlet render formotion.star palette=fixed accent="#FF3366"
pixlet check formotion.star                  # community-repo publish checks
```

## Push to the device

Device ID and API token live in `../.tidbyt-device` (chmod 600, not for git):

```sh
source ../.tidbyt-device
pixlet render formotion.star
pixlet push -t "$TIDBYT_API_TOKEN" -i formotion "$TIDBYT_DEVICE_ID" formotion.webp
```

Unlike a clock, nothing here goes stale - a one-time push keeps looping
correctly forever, so this app needs no re-render schedule.

## Community app store

Published as `apps/formotion/` in
[tidbyt/community](https://github.com/tidbyt/community). Updates are PRs
to the same folder; keep the schema field ids (`solid`, `shaded`,
`palette`, `accent`) stable so existing users' settings survive updates.

## How it works

A tiny software renderer in Starlark:

1. Vertices for each solid are normalized onto the unit sphere; edges are
   derived automatically as the vertex pairs at minimum pairwise distance.
2. Each frame rotates vertices around X and Y, then perspective-projects
   them (camera distance 3, focal 40).
3. Wireframe mode: edges are sorted far-to-near (painter's algorithm)
   and rasterized with a DDA line drawer into a 64x32 buffer, brightness
   scaled by depth.
4. Shaded mode: faces are derived as supporting planes (a vertex-triple
   plane with every other vertex on one side is a face), backface-culled,
   flat-shaded by a light at the screen's top right (ambient 0.18), and
   scanline-filled.
5. Each buffer row becomes a `render.Row` of same-color horizontal runs.

Rotation is eased per segment (smoothstep): each solid starts at rest,
accelerates through the middle of its segment, and settles back to rest
before fading to the next. Timing: 5 solids x 58 frames x 50ms = 14.5s
full cycle, inside pixlet's 15s duration cap (a community-repo
requirement and the device's default dwell). Single-solid mode uses 290
frames (14.5s) with whole-number turn counts, and easing's zero
end-velocity makes the wrap seamless.

Starlark notes: no `while` loops (the DDA uses a bounded `for`), no
`%02x`-style padded formatting, and `math.fabs`/`math.mod` instead of
builtins.
