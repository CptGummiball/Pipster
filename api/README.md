# Pipster API for mod developers

API version **1** · package `dev.cptgummiball.pipster.api` · mod id `pipster`

**Most mods need nothing from this page.** Pipster pipes connect to any block that offers the
standard interfaces of the loader (see [below](#1-interfaces-pipster-uses)). You only need the
Pipster API for:

* **gas**: neither Fabric nor NeoForge has a gas interface. Pipster brings its own small one
  (`pipster:gas`).
* **endpoint providers**: if you want to offer gas handlers for blocks that are not yours.

## Getting the API

| What | Where | Use |
|---|---|---|
| `pipster-api-1.jar` + `pipster-api-1-javadoc.jar` | [Releases](../../../releases) of this repository | compile-only dependency for gas handlers and gas registration |
| the Pipster mod jar | Modrinth Maven (`maven.modrinth:pipster:<version>`) | compile-only, only needed for `PipsterEndpointProviders` |

Example (Gradle). Put the API jar into a `libs/` folder of your project:

```groovy
dependencies {
    compileOnly files("libs/pipster-api-1.jar")
    // only for endpoint providers:
    // modCompileOnly "maven.modrinth:pipster:<version>"   // Fabric (Loom)
    // compileOnly    "maven.modrinth:pipster:<version>"   // NeoForge (ModDevGradle)
}
repositories {
    maven { url = "https://api.modrinth.com/maven" }
}
```

**Do not ship the API or any Pipster files in your mod.** Players install Pipster separately.
If Pipster is optional for your mod, only touch Pipster classes after checking that the mod
`pipster` is loaded (`FabricLoader.getInstance().isModLoaded("pipster")` /
`ModList.get().isLoaded("pipster")`).

The Pipster license (see [`LICENSE`](../LICENSE), section 5) allows you to compile against the
API and to publish mods that use it. It does not allow modifying or redistributing the API.

## 1. Interfaces Pipster uses

| Resource | Fabric (all versions) | NeoForge 1.21.1 | NeoForge 1.21.11 and 26.x |
|---|---|---|---|
| Items | `ItemStorage.SIDED` (`Storage<ItemVariant>`) | `Capabilities.ItemHandler.BLOCK` (`IItemHandler`) | `Capabilities.Item.BLOCK` (`ResourceHandler<ItemResource>`) |
| Fluids | `FluidStorage.SIDED` (`Storage<FluidVariant>`) | `Capabilities.FluidHandler.BLOCK` (`IFluidHandler`) | `Capabilities.Fluid.BLOCK` (`ResourceHandler<FluidResource>`) |
| Energy | Team Reborn Energy `EnergyStorage.SIDED` | `Capabilities.EnergyStorage.BLOCK` (`IEnergyStorage`) | `Capabilities.Energy.BLOCK` (`EnergyHandler`) |
| Gas | Pipster `GasHandler` via `BlockApiLookup` | Pipster `GasHandler` via `BlockCapability` | Pipster `GasHandler` via `BlockCapability` |

Pipster 1.6.0 is made for Minecraft 1.21.1, 26.3, 26.4 and 26.4.1; the 26.x versions use the last column. Pipster 1.5.1
is the last version for 1.21.11, 26.1 to 26.1.2 and 26.2. Pipster 1.2.0 also covers 1.21.2 – 1.21.10: there, NeoForge
1.21.2 – 1.21.8 uses the interfaces of the 1.21.1 column and NeoForge 1.21.9 and 1.21.10 those of the last column.

Team Reborn Energy versions Pipster was tested with: 4.1.0 (1.21.1), 4.2.0 (1.21.11), 5.0.0 (26.x);
Pipster 1.2.0 also 4.1.0 (1.21.2–1.21.4) and 4.2.0 (1.21.5–1.21.10).

### Semantics Pipster relies on

* **Transactional APIs** (Fabric Transfer API, NeoForge `ResourceHandler`/`EnergyHandler`):
  Pipster plans a transfer in a nested transaction and commits exactly once.
* **Simulate/execute APIs** (NeoForge `IItemHandler` etc. on 1.21.1, Pipster `GasHandler`):
  simulations are only a hint. Pipster extracts into a buffer it owns, then inserts. Anything
  left over goes back to the source or stays in the buffer. It is never deleted.
* **Quarantine:** handlers that return more than requested, hand out something other than
  requested, or report more accepted than offered are paused for a while (default 1200 ticks).
* **Fabric energy push convention:** generators push into cables. Pipster never pulls energy out of
  a Fabric energy storage. A port must be set to Extract or Both to accept the push. On NeoForge,
  Extract ports may pull if the storage allows extraction.
* **Units:** items = count; fluids internally in droplets (81,000 per bucket). NeoForge mB handlers
  only ever see whole mB; fractions stay with their owner. Energy: 1 E = 1 FE = 1 Team Reborn
  Energy unit. Gas: the unit your gas declares, never converted.
* **Components** (enchantments, names, custom data) are part of every item and fluid variant and
  are always kept.
* Pipster only queries **loaded** positions, only on the server thread, and never loads chunks.

## 2. Gas (`pipster:gas`)

### Register a gas

```java
// during mod initialisation, on both loaders
GasRegistry.register(new GasType("examplemod:steam", "mB"));
```

The unit string is yours. Gas pipe throughput counts in this unit.

### Offer a gas handler

```java
// Fabric
BlockApiLookup<GasHandler, Direction> GAS = BlockApiLookup.get(
        ResourceLocation.fromNamespaceAndPath("pipster", "gas_handler"), GasHandler.class, Direction.class);
GAS.registerForBlockEntity((be, side) -> be.gasHandler(side), MY_BE_TYPE);

// NeoForge, in RegisterCapabilitiesEvent
BlockCapability<GasHandler, Direction> GAS = BlockCapability.createSided(
        ResourceLocation.fromNamespaceAndPath("pipster", "gas_handler"), GasHandler.class);
event.registerBlockEntity(GAS, MY_BE_TYPE, (be, side) -> be.gasHandler(side));
```

On Minecraft 1.21.11 and 26.x the class is called `Identifier` instead of `ResourceLocation`.

### The `GasHandler` contract

```java
public interface GasHandler {
    int tanks();
    GasStack gas(int tank);
    long capacity(int tank);
    long insert(String gasId, String components, long amount, boolean simulate);   // returns 0..amount
    long extract(String gasId, String components, long amount, boolean simulate);  // returns 0..amount
}
```

* `insert` returns how much was accepted, between 0 and `amount`.
* `extract` removes **only exactly this gas** and returns how much, between 0 and `amount`.
* With `simulate == true` nothing may change.
* `components` is your own canonical string for gas variants (`""` if there are none). It is part
  of the gas identity.

### Domains

A gas pipe network carries exactly one gas domain at a time. The first successful transfer picks it:

* `pipster:gas`: gases from this API
* `pipster:fluid_gas`: fluids in the fluid tag `#pipster:gaseous`. These go through gas pipes instead of fluid
  pipes. Until 1.3.0 the tag was empty by default. Since 1.4.1 it holds optional entries (`required: false`) for
  fluids that other mods model as gases: Ad Astra (`oxygen`, `hydrogen`), Modern Industrialization (its fluids with
  `isGas = true`) and Tech Reborn (its gases and helium plasma). A datapack can add fluids, or replace the tag
  (`"replace": true`) to change the default content.

* `mekanism:chemical` (since 1.1.0, NeoForge 1.21.1 with Mekanism): Mekanism chemicals through
  Mekanism's own `mekanism:chemical_handler` capability. Nothing to do for mod developers; Mekanism
  blocks and blocks that offer that capability work directly.

Pipster never converts between domains, even for identical ids. The API is unchanged in 1.1.0, 1.2.0,
1.3.0, 1.4.1, 1.5.0, 1.5.1 and 1.6.0: mods built against `pipster-api-1` keep working.

## 3. Endpoint providers

Endpoint providers let you offer gas handlers for blocks you cannot change. They need the mod jar
at compile time (see [Getting the API](#getting-the-api)).

```java
PipsterEndpointProviders.register(new TransportEndpointProvider<PipsterEndpointProviders.Context, GasHandler>() {
    public int apiVersion() { return PipsterApi.API_VERSION; }
    public ResourceKind kind() { return ResourceKind.GAS; }
    public ResourceDomain domain() { return ResourceDomain.GAS; }
    public TransferSemantics semantics() { return TransferSemantics.SIMULATE_EXECUTE; }
    public GasHandler find(PipsterEndpointProviders.Context ctx, Runnable invalidate) {
        return /* handler at ctx.level() / ctx.pos() for side ctx.side(), or null */;
    }
});
```

* `PipsterEndpointProviders` is in package `dev.cptgummiball.pipster.integration` of the mod jar.
* `register` rejects providers with a different `apiVersion()` or any kind or domain other than
  `GAS` / `pipster:gas` (`IllegalArgumentException`).
* Providers are asked before the loader's own lookup. `find` must be cheap, must not load chunks,
  and must call `invalidate` when a handler it returned is no longer valid.
* Returned handlers go through the same checks (and quarantine) as all simulate/execute handlers.

## 4. Datapack hooks

* Fluid tag `#pipster:gaseous`: see [Domains](#domains).
* Block tag `#pipster:energy_no_insert` (1.1.0): ports never push energy into these blocks.
* Block tag `#pipster:extract_warning` (1.1.0): extract ports at these blocks warn that they may
  pull storage media out.
* All recipes are normal datapack recipes. Upgrade recipes use the recipe type
  `pipster:empty_contents_shaped`: a shaped recipe that refuses ingredients which still carry
  buffered contents or block data.

## 5. Built-in integrations (no code needed)

These work without any code in your mod. They are only active when the other mod is installed.

### CC: Tweaked

Conduits, tesseracts and pulse amplifiers are a generic peripheral with the additional type `pipster`
(`peripheral.find("pipster")`). Reading is always possible. Switching needs the port's (or
tesseract side's) redstone mode **Computer**, which a player with build rights sets in the port
screen. Channel names are never exposed, and channels cannot be selected from Lua. All methods run
on the server thread and stay within the one block.

| Method (target) | Returns / does |
|---|---|
| `getConduit()` (conduit) | `{kind, tier, rebuilding, network?, nodes?, ports?, valve?}`; `valve` (1.6.0) only when a valve is built in: `{open, scale, inverted}`, `scale` is the opening from 0 (closed) to 15 (open), `inverted` = a signal opens it |
| `getNetworkWarnings()` (conduit, 1.5.0) | warning state of the conduit's network: `{network, watched, maxLoad?, fullSeconds?, quarantined?, overloaded?, warnings? = ["saturated" \| "quarantined" \| "overloaded"], lastWarning?, lastWarningSecondsAgo?}`; only networks watched with the Network Analyzer are measured (`watched = false` otherwise), values from the last 5 s sample |
| `getPorts()` (conduit) | ports by side name: `{mode, status, priority, redstone, enabled?, face?, separateFilters?, signal, quarantined, blocked, buffer = [{name, amount, unit}]}`; `face` (1.4.1) only when the port uses another face of the neighbour than the facing side, `separateFilters` (1.4.1) only when a port in mode `both` has a separate out filter; `blocked` (1.5.0) is what the comparator signal of the pipe reports for this port: it cannot deliver because every matching target is full or there is none, or its block refused goods because it is full; `redstone` is `ignore`, `require_signal`, `forbid_signal`, `computer` or, since 1.6.0, `analog` (the signal strength sets the speed); `signal` (1.6.0) is the redstone signal 0 to 15 at the pipe |
| `getPort(side)` (conduit) | one port; error if there is none |
| `setPortEnabled(side, enabled)` (conduit) | switches the port on or off (redstone mode "computer" only) |
| `setPortMode(side, mode)` (conduit) | `insert`, `extract`, `both`, `disabled` (redstone mode "computer" only) |
| `getTesseract()` (tesseract) | `{quantum, item/fluid/gas/energy = {bound, sides = {side = {mode, status, ...}}}}` |
| `setSideEnabled(kind, side, enabled)` (tesseract) | switches a side on or off (redstone mode "computer" only) |
| `getAmplifier()` (pulse amplifier, 1.1.0) | `{stored, capacity, input, output, efficiency, banks, banksShared, pulseLimit, target, mode, status, fired}`, read only; `mode` is `auto`, `charge` or `burst`, `status` is `charging`, `ready`, `bursting` or `depleted` |

Sides are `down`, `up`, `north`, `south`, `west`, `east`. Amounts use display units (items, mB,
E). Status values are the port statuses in lower case, for example `active`, `source_empty`,
`targets_full`, `claim_protected`, `computer_off`, since 1.6.0 `valve_closed`, since 1.5.0 `only_higher_priority`, `set_collecting`, `set_waiting` and `set_impossible`, and since 1.1.0 `accept_only` (an accept port: it only takes
what the neighbour pushes in).

### Permission nodes

`pipster.admin` (see and edit foreign private tesseract channels) and `pipster.command`
(`/pipster`). Fabric: through fabric-permissions-api. NeoForge: through NeoForge's permission
system. Without a permission tool, or with a node unset, the operator check (level 2) applies.

### Claims and teams

Pipster honours Open Parties and Claims and FTB Chunks claims for ports and pipe connections, and
treats members of one FTB Teams team or OPAC party as co-owners of channels, tesseracts and
conduits. Your mod does not need to do anything for this.

### Tags

* `c:tools/wrench` contains `pipster:conduit_wrench`. Pipster's own actions still require the
  Conduit Wrench.

### Blocks that push without a storage of their own

If your block pushes items or fluids into neighbours but offers no handler on that side, players
can set the Pipster pipe side to **Accept** (1.1.0). The pipe then offers its normal insert handler
there, and your push arrives as usual. Pipster also sends one neighbour update to your block when
a pipe side starts or stops accepting, so cached neighbour lookups stay current.

## 6. Stability

* `PipsterApi.API_VERSION` changes with every incompatible change to the API package. The API jar
  carries the API version in its name.
* The only supported entry points are the package `dev.cptgummiball.pipster.api` and
  `dev.cptgummiball.pipster.integration.PipsterEndpointProviders`. Everything else is internal
  and can change in any release.

Questions and requests: please open an [issue](../../../issues/new/choose).
