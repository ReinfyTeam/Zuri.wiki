# Creating your own Custom Check

This guide shows how to create your own check module for **Zuri** on a **PocketMine-MP** server.

The goal is to keep checks:

- safe for gameplay,
- easy to maintain,
- and consistent with the plugin’s module style.

If a check can be done simply on the main thread, keep it simple. If it needs heavier calculations or more state, use the async path like the existing combat and timer modules.

## Quick start

If you want the shortest path to a working module, follow this order:

1. Pick the closest existing module.
2. Copy it into the correct folder.
3. Change `getName()` and `getSubType()`.
4. Add your detection logic.
5. Use `checkName` and `checkSubType` in async payloads.
6. Add `getCorrelationGroup()` only if the check should contribute to correlation.
7. Register the module in `ZuriAC::loadChecks()`.
8. Test it on a local PocketMine-MP server.

That is the safest way to build a new module without breaking gameplay.

## 1) Decide what your check should detect

Before writing code, decide:

- what player behavior you want to detect,
- which packet or event proves that behavior,
- whether the check should be synchronous or async,
- and how to reduce false positives.

Good checks are narrow. Avoid combining too many behaviors in one module.

Examples:

- movement speed abuse
- impossible packet timing
- suspicious combat rotation
- block interaction abuse

## 2) Find the right folder

Checks are grouped by behavior.

Use the existing module structure under:

- `src/ReinfyTeam/Zuri/checks/modules/moving/`
- `src/ReinfyTeam/Zuri/checks/modules/combat/`
- `src/ReinfyTeam/Zuri/checks/modules/badpackets/`
- `src/ReinfyTeam/Zuri/checks/modules/inventory/`
- and similar folders

Put your new check beside the modules that behave most like it.

Example:

- movement speed check → `modules/moving/speed/`
- combat reach check → `modules/combat/reach/`
- packet timing check → `modules/badpackets/timer/`

## 3) Extend `Check`

Every module extends the base class:

- `src/ReinfyTeam/Zuri/checks/Check.php`

Your class must at least implement:

- `getName()`
- `getSubType()`

Optional overrides:

- `check()` for packet-based checks
- `checkEvent()` for event-based checks
- `checkJustEvent()` for event-only state updates
- `evaluateAsync()` for async worker evaluation
- `getCorrelationGroup()` if the module should participate in cross-check correlation

## 4) Create the class skeleton

Use the same naming pattern as the existing modules:

- `SpeedA`
- `KillAuraB`
- `TimerD`

The class name should match the file name.

Typical structure:

- namespace for the module folder
- imports for the packet/event classes you need
- class extending `Check`
- name + subtype methods
- packet/event logic

## 5) Implement `getName()` and `getSubType()`

These two methods identify the module inside the plugin.

Example:

- `getName()` returns the group name like `Speed`, `KillAura`, or `Timer`
- `getSubType()` returns the subtype letter like `A`, `B`, or `C`

This means a module is identified as:

- `SpeedA`
- `KillAuraC`
- `TimerD`

Do not hardcode the full combined token unless you really need it. The preferred pattern is to build identity from `getName()` and `getSubType()`.

## 6) Add the detection logic

### Main-thread checks

If the logic is lightweight, implement it directly in `check()`.

Use this for:

- quick packet validation,
- basic state checks,
- simple comparisons,
- early filtering.

### Async checks

If the check needs heavier analysis, collect data in `check()` and send it through `dispatchAsyncCheck()`.

This is the pattern used by several combat and timer modules.

Your `check()` method should:

1. confirm the packet/event type,
2. gather the needed data,
3. dispatch the payload,
4. keep the main-thread logic small.

## 7) Use `checkName` and `checkSubType` in async payloads

For new modules, use this pattern instead of hardcoded strings like `"type" => "TimerA"`.

Send:

- `checkName` → `$this->getName()`
- `checkSubType` → `$this->getSubType()`

This makes the module identity clearer and easier to maintain.

Example payload fields:

- `checkName`
- `checkSubType`
- packet values
- player state values
- config constants
- timestamps when needed

Inside `evaluateAsync()`, validate that the payload matches the expected check name and subtype before doing any expensive work.

## 8) If the module belongs to cross-check correlation, declare it

Some punishments should wait until multiple behavior groups are seen.

If your module should count toward correlation, override:

- `getCorrelationGroup()`

Valid groups are:

- `CrossCheckCorrelation::GROUP_MOVEMENT`
- `CrossCheckCorrelation::GROUP_COMBAT`
- `CrossCheckCorrelation::GROUP_PACKET_TIMING`

Only return one of those values, or `null` if the module should not participate.

Example:

- movement checks → `GROUP_MOVEMENT`
- combat checks → `GROUP_COMBAT`
- timer / packet timing checks → `GROUP_PACKET_TIMING`

If a module does not fit those buckets, leave it ungrouped.

## 9) Add the module to `ZuriAC::loadChecks()`

Creating the file is not enough.

You must instantiate the check in:

- `src/ReinfyTeam/Zuri/ZuriAC.php`

Add the new module to the checks list inside `loadChecks()`.

That is how the plugin knows the module exists at runtime.

If you forget this step, the check will never run.

## 10) Add config entries if the module needs tuning

If your check needs thresholds, limits, or compensation values, add them to:

- `resources/config.yml`

Keep settings small and practical.

Good examples of config values:

- max allowed speed
- tick threshold
- deviation limit
- ping allowance
- warmup samples

Avoid adding many settings unless they are actually useful.

## 11) Keep false positives low

This is the most important part for a PocketMine-MP anti-cheat.

Before failing a player, consider:

- teleport ticks
- attack ticks
- recent cancellation state
- survival / creative / spectator mode
- ping / lag compensation
- current chunk loaded state
- weapon, inventory, or world interaction state

If a condition should skip the check, return early.

That keeps the check safe for real players and reduces weird gameplay problems.

## 12) Reuse existing helpers

Zuri already has helpers for things like:

- math and vector handling
- block checks
- movement snapshots
- async dispatch
- replacements / message formatting

Use existing utilities before writing new ones.

That keeps the plugin consistent and reduces bugs.

## 13) Test the module

After adding the check, validate it in three ways:

1. **Static analysis**
   - run the project analysis command from the repository root

2. **Targeted module tests**
   - add or update a test if the module has async logic

3. **In-game behavior**
   - test on a local PocketMine-MP server with real movement, combat, and lag conditions

Pay special attention to:

- repeated false flags,
- lag spikes,
- teleport handling,
- and interactions with game modes.

## 14) Keep the module small

Do not add unnecessary systems unless they are really needed.

For this plugin, that usually means:

- no extra UI for the check itself,
- no complex new event pipeline unless needed,
- no duplicated logic that already exists in another module,
- no gameplay-impacting punishment shortcuts.

Simple and stable is better than fancy and fragile.

## 15) Example: a minimal async check

This is the overall shape a new async module should follow:

1. Extend `Check`
2. Implement `getName()` and `getSubType()`
3. Optionally implement `getCorrelationGroup()`
4. Collect data in `check()`
5. Dispatch the async payload
6. In `evaluateAsync()`, validate the payload identity with `checkName` and `checkSubType`
7. Return one of:
   - `[]`
   - `['debug' => ...]`
   - `['failed' => true]`
   - `['set' => [...]]`
   - `['unset' => [...]]`

### Example: create a simple packet-based check

Below is a tiny example check called `ExampleA`. It shows the full flow step by step.

#### Step 1: create the file

Create a new file under the right module folder, for example:

- `src/ReinfyTeam/Zuri/checks/modules/moving/example/ExampleA.php`

#### Step 2: create the class skeleton

```php
<?php

declare(strict_types=1);

namespace ReinfyTeam\Zuri\checks\modules\moving\example;

use pocketmine\network\mcpe\protocol\DataPacket;
use pocketmine\network\mcpe\protocol\PlayerAuthInputPacket;
use ReinfyTeam\Zuri\checks\Check;
use ReinfyTeam\Zuri\checks\CrossCheckCorrelation;
use ReinfyTeam\Zuri\player\PlayerAPI;

final class ExampleA extends Check {
   public function getName() : string {
      return "Example";
   }

   public function getSubType() : string {
      return "A";
   }

   public function getCorrelationGroup() : ?string {
      return CrossCheckCorrelation::GROUP_MOVEMENT;
   }

   public function check(DataPacket $packet, PlayerAPI $playerAPI) : void {
      if (!$packet instanceof PlayerAuthInputPacket) {
         return;
      }

      $this->dispatchAsyncCheck($playerAPI->getPlayer()->getName(), [
         "checkName" => $this->getName(),
         "checkSubType" => $this->getSubType(),
         "tick" => $packet->getTick(),
         "ping" => $playerAPI->getPing(),
      ]);
   }

   public static function evaluateAsync(array $payload) : array {
      $check = new self();
      if (($payload["checkName"] ?? null) !== $check->getName() || ($payload["checkSubType"] ?? null) !== $check->getSubType()) {
         return [];
      }

      $tick = is_numeric($payload["tick"] ?? 0) ? (int) $payload["tick"] : 0;
      $ping = is_numeric($payload["ping"] ?? 0) ? (int) $payload["ping"] : 0;

      if ($tick > 100 && $ping < 300) {
         return ["failed" => true, "debug" => "tick={$tick}, ping={$ping}"];
      }

      return [];
   }
}
```

#### Step 3: what each part does

- `getName()` and `getSubType()` define the check identity.
- `getCorrelationGroup()` tells Zuri which behavior bucket the check belongs to.
- `check()` collects packet data on the main thread.
- `dispatchAsyncCheck()` sends safe, serializable data to the async worker.
- `evaluateAsync()` re-validates the payload and decides whether the check failed.

#### Step 4: add the module to `ZuriAC::loadChecks()`

Register your new class in `src/ReinfyTeam/Zuri/ZuriAC.php` so the plugin can load it.

For example:

```php
$this->checks[] = new ExampleA();
```

#### Step 5: tune config if needed

If the module needs constants, add them to `resources/config.yml` and read them with `getConstant()`.

#### Step 6: test it

Run analysis and test on a local PocketMine-MP server.

If the check is too aggressive, add more early returns or raise the threshold.

### A shorter checklist for any new async module

1. Create the PHP file.
2. Extend `Check`.
3. Implement `getName()`.
4. Implement `getSubType()`.
5. Add `getCorrelationGroup()` only if needed.
6. Collect data in `check()`.
7. Add `checkName` and `checkSubType` to the async payload.
8. Validate those values in `evaluateAsync()`.
9. Register the module in `ZuriAC::loadChecks()`.
10. Add config values if the module needs tuning.
11. Run tests and verify it does not create false positives.

## 16) Example: a simple sync check

Not every module needs async work. If the detection is small and fast, keep it in `check()`.

This example flags a player when they swing their arm too often while holding nothing special. It is only an example, so you should replace the condition with your own real detection rule.

```php
<?php

declare(strict_types=1);

namespace ReinfyTeam\Zuri\checks\modules\example;

use pocketmine\network\mcpe\protocol\AnimatePacket;
use pocketmine\network\mcpe\protocol\DataPacket;
use ReinfyTeam\Zuri\checks\Check;
use ReinfyTeam\Zuri\player\PlayerAPI;

final class ExampleB extends Check {
   public function getName() : string {
      return "Example";
   }

   public function getSubType() : string {
      return "B";
   }

   public function check(DataPacket $packet, PlayerAPI $playerAPI) : void {
      if (!$packet instanceof AnimatePacket) {
         return;
      }

      if ($packet->action !== AnimatePacket::ACTION_SWING_ARM) {
         return;
      }

      // Replace this with your own condition.
      if ($playerAPI->getAttackTicks() > 40) {
         $this->failed($playerAPI);
      }
   }
}
```

### When to use a sync check

Use this style when:

- the logic is very small,
- you do not need worker offloading,
- and the result depends only on current player state.

This keeps the module easy to read and fast on PocketMine-MP.

## 17) Example: how to wire a module into the plugin

After you create the class, the final steps are:

1. Add the class to `ZuriAC::loadChecks()`.
2. Add config values if needed.
3. Restart the server or reload the plugin.
4. Test the module with normal gameplay.

If the module does not seem to run, check these first:

- Is the file in the correct namespace?
- Is the class name correct?
- Did you add it to `loadChecks()`?
- Is the module enabled in config?
- Does the condition run on the right packet or event?

## 18) Final checklist

Before you consider the module done, confirm:

- [ ] The class is in the right module folder
- [ ] `getName()` is correct
- [ ] `getSubType()` is correct
- [ ] `check()` or `checkEvent()` is implemented
- [ ] async payloads use `checkName` and `checkSubType` when applicable
- [ ] `evaluateAsync()` validates payload identity
- [ ] `getCorrelationGroup()` is set only if needed
- [ ] the module is added to `ZuriAC::loadChecks()`
- [ ] config values exist if the module needs tuning
- [ ] analysis and tests pass
- [ ] the module does not create obvious false positives

## 19) Recommended next step

If you are creating your first module, start by copying the closest existing module and simplifying it.

For example:

- combat detection → copy a combat module
- movement detection → copy a movement module
- timer detection → copy a timer module

Then change only the parts you need.

That is usually the safest way to build a new check without breaking gameplay.