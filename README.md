# Open Laptop-to-ITX Rack Adapter Project

**Turn donor laptop mainboards into standard Mini-ITX-compatible, rack-mountable compute units.**

This project provides open hardware (KiCad + Gerbers) for mounting bare laptop
mainboards - starting with ThinkPads - into standard Mini-ITX form factor
cases and 10" rack enclosures, using the existing ITX mounting standard as the
mechanical interface rather than inventing a new one.

The goal is a repeatable, community-extensible way to convert a cheap or
broken-screen laptop into a small, quiet, rack-mountable server, NAS, or
home-lab node; with the laptop's own battery acting as a built-in UPS.

This is **not** brand-specific. ThinkPads are the first supported platform
because of strong community documentation (coreboot/libreboot ecosystem,
well-understood EC and charging behaviour), but the repo structure and
mounting standard are designed from day one to support other brands
(Dell Latitude, ASUS, etc.) as forks/additions.

---

## Why this exists

- Home-lab and self-hosting demand has grown well past Raspberry Pi clusters
  and Mac minis, but there's no equivalent "standard case" for reusing real
  laptop-class compute in a rack.
- 10" ("mini") racks already have a mature ecosystem of patch panels, PDUs,
  and switch shelves — but almost no real compute enclosures with proper
  PSU support. What exists is either picoPSU-only commercial cases, or
  unmaintained one-off 3D-printed designs.
- Laptop mainboards, once stripped of the screen/keyboard/palmrest, are
  narrow enough to fit a 10" rack width comfortably, and come with a
  battery + charge controller that functions as a free UPS.
- The only thing missing is a **repeatable, standardised mechanical and
  electrical interface** between a bare laptop board and a case. That's what
  this repo provides.

---

## Design principles

1. **Conform to existing standards, don't invent new ones.** The adapter
   plate uses the real Mini-ITX mounting hole pattern (170mm × 170mm) and
   respects the standard rear I/O cutout position, so anything built to
   this spec is compatible with existing Mini-ITX cases and 10" rack
   shells — not just a bespoke enclosure designed for this project.
2. **PCB-as-mounting-hardware.** Adapter plates and I/O breakout panels are
   PCBs, not machined brackets; precise, cheaply reproducible via any
   PCB fab, and versionable in this repo like software.
3. **No internal high-speed signal routing through the I/O plate.** The I/O
   plate is a mechanical panel populated with off-the-shelf panel-mount
   connectors (RJ45, USB-A, etc.), wired back to the board's native
   ports via short pigtail cables. This avoids needing controlled-impedance
   PCB routing for USB3/Gigabit Ethernet.
4. **Reference designs only, safety-conscious by default.** This repo
   provides dimensioned, documented hardware references. What an end user
   does with them (case choice, PSU approach, cable routing) is their
   decision. 
5. **Per-model, not universal.** Laptop mainboards are not standardised
   across models the way ITX boards are. Every adapter, I/O breakout, and
   compatibility note is scoped to a specific model/variant, not assumed
   to generalise.

---

## Mechanical spec (v1)

- **Mounting grid:** Standard Mini-ITX, 170mm × 170mm, 4 mounting holes.
- **Board placement:** Donor mainboard is offset toward the front two
  mounting points (away from the standard rear I/O cutout), since this
  project does not use the case's native I/O shield. This frees the rear
  zone (normally PSU territory in a stock ITX build) for cable slack and
  optional add-on panels (see IPKVM, below).
- **Adapter plate spans all 4 standard mounting holes**, even though the
  donor board itself is only fixed near the front two, to avoid flex/stress
  on solder joints from a 2-point-only span.
- **Default orientation: component-side-down.** The donor board is mounted
  upside down relative to its original laptop orientation, so the heatsink/
  fan stack drops into the void space below the ITX mounting plane (space a
  standard case already reserves for cable clearance). The adapter plate
  includes a per-model cutout sized to that model's heatsink/fan footprint.
  Flat backside of the board faces up, providing a clear surface for cable
  routing.
- **Target form factor:** 1U 10" rack, where a given model's stock fan
  height and available low-profile connector options allow it. 2U as the
  documented fallback for bulkier models. This is a **per-model
  determination**, not a universal target; some laptop models may be
  flagged "not recommended" for rackmounting entirely.
- **Cable tie mounting points included by default** on the adapter plate
  (through-hole loop points preferred over adhesive bases), positioned
  along the natural path from board connectors to the I/O panel and PSU
  pigtail entry.

---

## I/O panel

- Off-the-shelf panel-mount connectors (RJ45 keystone, USB-A/C, etc.),
  wired to the board's native internal connectors via short pigtails.
- **Low-profile connector variants required for 1U builds** — standard
  keystone/panel jacks may not fit 1U's height budget once case wall
  thickness and standoff hardware are accounted for. Max mounting height
  should be documented per connector choice.
- **Ethernet requires per-model verification**: some laptop RJ45 jacks have
  integrated magnetics. If magnetics live in the jack itself, a simple
  keystone pass-through will not work, the original jack (or a daughter
  card carrying it) must be relocated to the panel instead. Confirm with a
  continuity check / datasheet lookup before finalising a model's I/O
  breakout design.
- **Optional IPKVM add-on plate**: same physical size as a standard I/O
  plate, carries an HDMI/DP capture chip + USB HID gadget controller
  (reference designs: PiKVM, NanoKVM, TinyPilot). Taps the board's existing
  external video-out (VGA/miniDP/USB-C DP alt-mode, do not tap internal
  eDP). Can also break out a GPIO to the power-button ribbon for real
  out-of-band power cycling.

---

## PSU / power panel

A base **blanking-plate PCB** is the canonical foundation: documented
cutout dimensions, mounting hole spacing, and max component depth, with no
opinion on what powers the board. Forks specialise it:

| Option | Status | Notes |
|---|---|---|
| USB-C PD passthrough | **Recommended default** | Simple extension cable, no mains inside the enclosure. Must use a panel-mount cable that passes CC1/CC2 (many cheap ones only break out VBUS/GND and won't negotiate PD). Applies to newer (~T480+) ThinkPads; older models use a barrel/slim-tip DC jack instead — document per model. |
| Barrel/slim-tip DC passthrough | Supported | For older models without USB-C PD charging. |
| IEC C14 rear inlet + internal pigtail | **Advanced / optional fork** | Follows the pattern used by real server/PC chassis with front-mounted PSUs: fixed rear C14 inlet, pigtail cable to wherever the PSU sits. Standard C14 module cutout/mounting spacing is shared across vendors, so the blanking plate cutout works with inlets from multiple suppliers. **Must terminate into a sealed, certified PSU module** (relocated laptop charger brick or similar) — this repo does not provide or endorse designs terminating bare/exposed mains conductors onto a custom PCB or open wiring. Clearly disclaim: reference only, build at your own risk, verify local electrical code. |

BOM entries for pigtails/cables should specify **rating, gauge, and
certification marks to look for** (e.g. "C14-to-barrel pigtail, CE/UL
marked, 18AWG minimum, matched to donor board's charger wattage") rather
than pinning to a specific marketplace listing, since listings churn.

---

## Cable routing guidance (best practice, not enforced)

- Keep runs clear of the fan intake and heatsink fins, even light contact
  can throttle airflow through a path sized for the original chassis.
- Avoid resting connector bodies or bare wire on unpopulated header pads /
  test points.
- No exposed conductors or unshielded connector jackets inside the
  enclosure — always use properly terminated, insulated cable assemblies.
- Under-board routing (via double standoffs) is fine for low-current
  signal/USB pigtails; keep PSU/power pigtails visible and routed on top
  where a pinch or backing-out screw is a less likely failure mode.

This section is guidance for contributors and builders, the repo provides
designs using valid, properly rated cable assemblies; how carefully an
individual build is dressed and secured is down to the builder.

---

## Repository structure

```
/adapters/<brand>-<model>/          KiCad project + Gerbers, mounting plate
/io-breakout/<brand>-<model>/       KiCad project + Gerbers, I/O panel
/psu-panel/
    blanking-plate/                 Base reference design
    usb-c-pd/                       PD passthrough
    barrel-dc/                      barrel/slim-tip passthrough
    iec-c14/                        advanced, mains inlet
/ipkvm-plate/                       Optional add-on panel
/docs/<brand>-<model>/
    pinouts.md                      Reverse-engineered connector pinouts
    compatibility.md                U-height, fan clearance, connector notes
    photos/
/bom/<brand>-<model>.md
/templates/                         Parametric starting KiCad project for new models
COMPATIBILITY_MATRIX.md             Repo-wide summary table
CONTRIBUTING.md                     PR template, verification tiers, measurement standards
LICENSE                             CERN-OHL-S or CERN-OHL-W
```

---

## Compatibility matrix (schema)

Each model entry should record:

| Field | Example |
|---|---|
| Brand / model / sub-variant | Lenovo ThinkPad T430 (mainboard rev X) |
| Coreboot/libreboot support | Yes — see [link] |
| Charging interface | Barrel / slim-tip / USB-C PD |
| Ethernet magnetics location | On-board / in-jack (relocation required) |
| External video-out present | VGA, Mini DisplayPort |
| Recommended form factor | 1U / 2U / not recommended |
| Stock fan height | e.g. ~10mm off PCB |
| Verification status | Untested / Community-verified / Verified |
| Common source | e.g. frequently listed broken-screen-only on eBay |

---

## Verification tiers

- **Untested** — submitted, dimensions plausible, nobody has built one.
- **Community-verified** — at least one other person has confirmed fit/function.
- **Verified** — maintainer-confirmed, build log and photos attached.

---

## Contributing

- Use the parametric template in `/templates/` as your starting point;
  don't design mounting geometry from scratch per model.
- Submissions must include: exact model/sub-variant, board dimensions taken
  with calipers (not estimated), photos of connector locations, and a
  filled-in pinout doc for anything beyond basic mounting.
- New brands are welcome. Please follow the existing `/adapters/<brand>-
  <model>/` naming convention rather than introducing brand-specific repo
  structure.
- Any design bringing mains voltage into the enclosure (e.g. IEC C14 forks)
  must include the standard safety disclaimer and should terminate into a
  sealed, certified PSU module, not bare wiring.

---

## Disclaimer

All designs in this repository are reference designs provided as-is. Users
are responsible for their own build safety, especially for any fork
involving mains voltage. Verify local electrical code before building
mains-adjacent variants.
