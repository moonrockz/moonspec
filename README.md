# moonspec

[![CI](https://github.com/moonrockz/moonspec/actions/workflows/ci.yml/badge.svg)](https://github.com/moonrockz/moonspec/actions/workflows/ci.yml)

**Docs:** <https://moonrockz.github.io/moonspec/>

**BDD test framework for MoonBit** with Gherkin and Cucumber Expressions.

moonspec brings Behavior-Driven Development to [MoonBit](https://www.moonbitlang.com/).
Write specifications in Gherkin, match steps with Cucumber Expressions, and run
them natively with `moon test` or via the programmatic Runner API.

## Sync and async execution

The sync APIs and async import migration below are pre-1.0 changes that
first ship in 0.12.0; 0.11.0 does not contain these APIs.
Version 0.12.0 and later need MoonBit 0.10.20 or newer: they use the
`#derive(...)` attribute syntax and the `moonbitlang/core/json` package API,
which older toolchains do not accept. On an older toolchain, use 0.11.0.
The tested toolchain is moon/moonrun 0.1.20261126 with moonc and core
1.0.0-rc1+3c0520448. The async facade uses that toolchain's
`moonbitlang/core/async`; moonspec no longer depends on the standalone
`moonbitlang/async` package.

| Execution | Package imported as `@moonspec` | Executed targets |
|---|---|---|
| Sync | `moonrockz/moonspec` | `wasm-gc`, `wasm`, `js`, `native` |
| Async | `moonrockz/moonspec/async` | `wasm`, `js`, `native` |

`wasm-gc` uses WebAssembly GC; `wasm` is the separate linear-memory backend.
Wasm-GC is sync-only: `moonbitlang/core/async` does not support it. LLVM remains
experimental and is outside this support matrix.

The root exports `run_sync` and `run_or_fail_sync` for ordinary `test` blocks.
`run_sync(factory, options)` returns `RunResult`; `run_or_fail_sync` raises a
structured failure report. Existing async callers change one package import:

```moonbit
import {
  "moonrockz/moonspec/async" @moonspec,
}
```

Keep existing `run` / `run_or_fail` calls, their async effects and test bodies.
The optional facade re-exports the shared types and sync APIs. Retain the
`moonbitlang/core/async` test-driver import for async tests. Root and runner no
longer export async aliases. Step handlers and all six hook handlers keep
their synchronous APIs.

From 0.13.0 the async facade runs on `moonbitlang/core/async`, which ships
with the MoonBit toolchain and needs no `moon add`. Remove `moonbitlang/async`
from `moon.mod` and change test imports of `"moonbitlang/async"` to
`"moonbitlang/core/async"`. Rename `max_concurrent=` to `max_concurrency=` in
your own `@async.all` / `@async.any` calls. A program that links both packages
has two separate event loops and can fail at run time. Regenerate shared async
suites with `gen build --apply`.

Separate packages keep the root dependency graph free of the async runtime.
A virtual package cannot change a function's effect from sync to async, so
no virtual packages or implementation overrides are required.

`run_sync` rejects `parallel(true)` with
`SyncExecutionError::ParallelNotSupported` before World factories, hooks or events.
`max_concurrent` applies only to async parallel execution. Both execution modes
share failed-only retries and fresh Worlds per attempt. Dry-run suppresses
step handlers and case/step hooks, but before/after TestRun hooks still execute.

For generated sync tests, select `--execution sync` or config
`execution: "sync"`. CLI selection wins over merged config, then the `async`
default. Execution is independent of `mode` and `test_kind`. Sync generation
embeds the complete original source in `FeatureSource::Text` and emits ordinary
tests calling `run_or_fail_sync`. Async defaults retain `FeatureSource::File`,
`async test` and `run_or_fail`.

`Text` and `Parsed` do not read source files. File input and file/stderr output
depend on the host. Sync output write failures raise
`SyncExecutionError::HostIoFailed`; async output retains best-effort writes.
Raw Wasm and browser hosts must supply the standard MoonBit host ABI used by
the program. Embedding feature text does not provide a browser filesystem.

Run the real generated example from this repository root:

```sh
mise run examples:sync-wasm -- wasm-gc
mise run examples:sync-wasm  # all four sync targets
```

## Quick Start

### Installation

```bash
moon add moonrockz/moonspec
```

### Minimal Working Example

1. Write a feature file (`features/calculator.feature`):

```gherkin
Feature: Calculator

  Scenario: Addition
    Given a calculator
    When I add 2 and 3
    Then the result should be 5
```

2. Define a World struct with step definitions:

```moonbit
#derive(Default)
struct CalcWorld {
  mut result : Int
}

pub extend CalcWorld with Default::{default}

impl @moonspec.World for CalcWorld with configure(self, setup) {
  setup.given0("a calculator", fn() { self.result = 0 })
  setup.when2("I add {int} and {int}", fn(a : Int, b : Int) {
    self.result = a + b
  })
  setup.then1("the result should be {int}", fn(expected : Int) raise {
    assert_eq(self.result, expected)
  })
}
```

3. Import `moonrockz/moonspec` as `@moonspec`, then run the feature:

```moonbit
test "calculator" {
  let feature =
    #|Feature: Calculator
    #|
    #|  Scenario: Addition
    #|    Given a calculator
    #|    When I add 2 and 3
    #|    Then the result should be 5
  @moonspec.run_or_fail_sync(
    CalcWorld::default,
    @moonspec.RunOptions::new([@moonspec.FeatureSource::Text("test://calculator", feature)]),
  )
}
```

Each scenario gets a fresh `CalcWorld` instance (via `#derive(Default)`), so state
never leaks between scenarios. The `pub extend CalcWorld with Default::{default}`
line lets you pass `CalcWorld::default` without a deprecation warning.

## Writing Features

moonspec uses standard [Gherkin](https://cucumber.io/docs/gherkin/) syntax:

```gherkin
@smoke
Feature: Shopping Cart

  Background:
    Given a logged-in user
    And an empty cart

  Scenario: Add item to cart
    When I add "Widget" to the cart
    Then the cart should contain 1 item

  @slow
  Scenario Outline: Bulk discount
    When I add <quantity> of "<product>" to the cart
    Then the discount should be <discount>%

    Examples:
      | quantity | product | discount |
      | 10       | Widget  | 5        |
      | 50       | Widget  | 15       |
      | 100      | Gadget  | 20       |
```

Supported constructs:

- **Feature** -- top-level container with optional description
- **Scenario** -- a concrete test case
- **Scenario Outline** -- parameterized scenario with Examples table
- **Background** -- shared Given steps run before each scenario
- **Rule** -- grouping scenarios under a business rule
- **Data Tables** -- tabular data attached to a step
- **Doc Strings** -- multiline text attached to a step
- **Tags** -- `@tag` annotations for filtering, metadata, `@retry(N)` retry control, and `@skip("reason")`/`@ignore("reason")` for skipping
- **Comments** -- lines starting with `#`

### Markdown with Gherkin

moonspec also reads [Markdown with Gherkin](https://github.com/cucumber/gherkin/blob/main/MARKDOWN_WITH_GHERKIN.md)
(MDG) files. Use the `.feature.md` extension, and moonspec parses the file as
MDG. Other Markdown prose is documentation only, so a feature file can also be
a readable document.

````markdown
# Feature: Shopping Cart

Customers collect items before checkout.

## Background:

- Given a logged-in user

`@smoke`
## Scenario: Add item to cart

- When I add "Widget" to the cart
- Then the cart should contain 1 item

## Scenario Outline: Bulk discount

- When I add <quantity> of "<product>" to the cart
- Then the discount should be <discount>%

### Examples:

  | quantity | product | discount |
  | -------- | ------- | -------- |
  | 10       | Widget  | 5        |
  | 100      | Gadget  | 20       |
````

MDG uses headings for features, rules, backgrounds, scenarios and examples.
It uses `-` or `*` list items for steps, code spans for tags, indented GFM
tables for data tables and examples, and fenced code blocks for doc strings.

`.feature.md` files work everywhere `.feature` files do: `FeatureSource::File`,
`FeatureSource::Text` (the path selects the format), `moonspec gen tests` and
`moonspec check`. `moonspec gen tests features/cart.feature.md` writes
`cart_feature_wbtest.mbt`. Cucumber Messages `source` envelopes use the media type
`text/x.cucumber.gherkin+markdown`.

## World and Step Definitions

Following the [cucumber-rs pattern](https://cucumber-rs.github.io/cucumber/main/quickstart.html),
moonspec uses a **World struct** to hold per-scenario state. Each scenario gets a
fresh instance constructed via MoonBit's `Default` trait.

### Defining a World

```moonbit
#derive(Default)
struct MyWorld {
  mut cucumbers : Int
  mut belly_full : Bool
}

pub extend MyWorld with Default::{default}
```

`#derive(Default)` zero-initializes all fields. For custom initialization, implement
`Default` manually.

The `pub extend` line makes `MyWorld::default` a regular method, so you can pass
`MyWorld::default` as the World factory. Without it, current MoonBit versions warn
that the method is "implicitly promoted" from the `Default` impl.

### Configuring Steps

Implement the `World` trait to configure step definitions. The `self` parameter is
your world instance -- closures capture it to share state between steps.

Use typed, arity-suffixed methods (`given0`, `when1`, `then2`, etc.) where the
numeric suffix matches the number of Cucumber Expression parameters. The handler
receives extracted, typed arguments directly:

```moonbit
impl @moonspec.World for MyWorld with configure(self, setup) {
  setup.given1("I have {int} cucumbers", fn(n : Int) {
    self.cucumbers = n
  })

  setup.when1("I eat {int} cucumbers", fn(n : Int) {
    self.cucumbers = self.cucumbers - n
  })

  setup.then1("I should have {int} cucumbers", fn(expected : Int) {
    assert_eq(self.cucumbers, expected)
  })
}
```

### Cucumber Expression Parameters

| Parameter | StepValue Variant | Example Pattern |
|-----------|-------------------|-----------------|
| `{int}` | `IntVal(Int)` | `"I have {int} items"` |
| `{float}` | `FloatVal(Double)` | `"priced at {float}"` |
| `{double}` | `DoubleVal(Double)` | `"ratio is {double}"` |
| `{long}` | `LongVal(Int64)` | `"id is {long}"` |
| `{byte}` | `ByteVal(Byte)` | `"byte {byte}"` |
| `{short}` | `ShortVal(Int)` | `"port {short}"` |
| `{bigdecimal}` | `BigDecimalVal(@decimal.Decimal)` | `"amount {bigdecimal}"` |
| `{biginteger}` | `BigIntegerVal(BigInt)` | `"value {biginteger}"` |
| `{string}` | `StringVal(String)` | `"named {string}"` |
| `{word}` | `WordVal(String)` | `"as {word}"` |
| custom | `TypedVal(TypedValue)` | handle-based custom values (see [Custom Parameter Types](#custom-parameter-types)) |

### Ctx and StepArg Access

For steps that need access to scenario metadata or attachments, use the `_ctx`
variants. The `Ctx` is passed as the last parameter:

```moonbit
setup.when3_ctx("I transfer {float} from {string} to {string}",
  fn(amount : Double, from : String, to : String, ctx : @moonspec.Ctx) {
    ctx.attach("transferring " + amount.to_string(), "text/plain")
    transfer(amount, from, to)
  },
)
```

The original `setup.given("pattern", fn(ctx) { ... })` form is still available
for advanced use cases requiring manual `StepArg` destructuring via `ctx[i]`.

### Attachments

Steps can attach content to test results for reporting. Use the `_ctx` variant
to access the `Ctx` object for attachments:

```moonbit
setup.given0_ctx("I take a screenshot", fn(ctx : @moonspec.Ctx) {
  // Attach text
  ctx.attach("log output here", "text/plain")

  // Attach binary (auto base64-encoded)
  ctx.attach_bytes(screenshot_bytes, "image/png", file_name="screenshot.png")

  // Attach external URL
  ctx.attach_url("https://ci.example.com/artifacts/log.txt", "text/plain")
})
```

Attachments are emitted as `Attachment` and `ExternalAttachment` envelopes in the Cucumber Messages protocol, visible in the Messages formatter output.

### Generic Steps

Use `setup.step0()`, `setup.step1()`, etc. to register a step that matches any keyword (Given/When/Then):

```moonbit
setup.step1("I wait {int} seconds", fn(seconds : Int) {
  // matches "Given I wait 5 seconds", "When I wait 5 seconds", etc.
  ignore(seconds)
})
```

### Composable Step Libraries

For larger projects, organize step definitions into reusable libraries using the
`StepLibrary` trait. Each library returns an `ArrayView[StepDef]`:

```moonbit
struct AccountSteps { world : BankWorld }

impl @moonspec.StepLibrary for AccountSteps with steps(self) {
  let defs : Array[@moonspec.StepDef] = [
    @moonspec.StepDef::given1("a bank account with balance {int}", fn(n : Int) {
      self.world.balance = n
    }),
    @moonspec.StepDef::then1("the balance should be {int}", fn(n : Int) {
      assert_eq(self.world.balance, n)
    }),
  ]
  defs[:]
}
```

Compose multiple libraries into a single World:

```moonbit
impl @moonspec.World for BankWorld with configure(self, setup) {
  setup.use_library(AccountSteps::new(self))
  setup.use_library(TransactionSteps::new(self))
}
```

See [`examples/bank-account/`](examples/bank-account/) for a complete example.

### Custom Parameter Types

Register custom parameter types to extend Cucumber Expressions beyond the
built-in `{int}`, `{float}`, `{string}`, and `{word}` types:

```moonbit
impl @moonspec.World for MyWorld with configure(self, setup) {
  setup.add_param_type("color", [@cucumber_expressions.RegexPattern("red|green|blue")])

  setup.then1("the light should be {color}", fn(color : String) {
    assert_eq(self.light_color, color)
  })
}
```

Custom parameters registered without a transformer arrive as `StringVal` and
work with `FromStepArg` for `String`. For domain values, define a typed parameter
and keep its handle:

```moonbit
let color = setup.define_param_type1("color", ["red|green|blue"], fn(text) {
  Color::from_text(text)
})
setup.then("the light should be {color}", fn(ctx) raise {
  let actual : Color = ctx[0].get(color)
  assert_eq(self.light_color, actual)
})
```

`Color::from_text` is your domain constructor. `define_param_type_with` accepts
composable `@moonspec.Captures` decoders for multiple capture groups.
Typed parameters arrive as `TypedVal`; retrieve them with `StepArg::get(handle)`.
Registration errors propagate from `World::configure`. Decoder errors are
reported as failed steps, including in dry-run mode.

### Expression tools

The main `@moonspec` import exposes `ExpressionFactory`,
`CucumberExpressionGenerator`, typed `ParameterType` handles, and `Captures`
decoders. Get a factory or generator from `Setup` to use its registered custom
parameter types:

```moonbit
let factory = setup.expression_factory()
let expression = factory.create_expression("the light is {color}")
let candidates = setup.expression_generator().generate_expressions("the light is red")
```

The factory creates Cucumber or regex objects for explicit matching and
validation. The generator suggests Cucumber Expression candidates you can
register as steps. See the [expression tools guide](docs/guide/step-definitions.md#expression-tools)
for examples, errors, and how these tools relate to step registration and
automatic undefined-step snippets.

### Error Handling

moonspec uses a structured error hierarchy (`MoonspecError`) for test failures:

- `UndefinedStep` -- step has no matching definition (includes a copy-paste snippet and "did you mean?" suggestions)
- `PendingStep` -- step is marked as pending (placeholder implementation)
- `StepFailed` -- step assertion failed
- `ParseFailed` -- a feature file did not parse (with its line and the parser message)
- `ScenarioFailed` -- a failed scenario: its location, every step (`StepReport`) and its step errors
- `RunFailed` -- aggregates parse errors and failed scenarios for a run

Use root `run_or_fail_sync` to raise on failure instead of inspecting results manually:

```moonbit
test "my feature" {
  @moonspec.run_or_fail_sync(MyWorld::default, @moonspec.RunOptions::new(features))
}
```

When it fails, `moon test` prints a cucumber-style report:

```
1 failed, 1 total

1) Feature: Add / Scenario: wrong sum # features/add.feature:3
   ✔ Given the numbers 1 and 2
   ✖ Then the result is 4
       Expected 3 to equal 4
   - And it is logged
```

`✔` passed (green), `✖` failed (red), `?` undefined or pending (yellow),
`-` skipped (cyan). See [Colors](#colors) to turn colors off.

## Assertions

### `moonrockz/expect` -- Standalone Matchers

The `moonrockz/expect` package provides fluent `expect(value)` assertions usable in any
MoonBit project, including step handlers:

```bash
moon add moonrockz/expect
```

```moonbit
setup.then1("the result should be {int}", fn(expected : Int) raise {
  @expect.expect(self.result).to_equal(expected)
})

setup.then1("the cart should have {int} items", fn(count : Int) {
  @expect.expect(self.cart).to_have_length(count)
  @expect.expect(self.cart).to_contain_element("Widget")
})
```

Available matchers:

| Matcher | Constraint | Description |
|---------|-----------|-------------|
| `to_equal(expected)` | `T : Eq + Show` | Equality check |
| `to_not_equal(other)` | `T : Eq + Show` | Inequality check |
| `to_be_true()` | `Bool` | Assert true |
| `to_be_false()` | `Bool` | Assert false |
| `to_be_some()` | `T?` | Assert Some |
| `to_be_none()` | `T? : Show` | Assert None |
| `to_contain(substring)` | `String` | Substring check |
| `to_contain_element(item)` | `Array[T] : Eq + Show` | Element check |
| `to_be_empty()` | `Array[T]` | Empty array |
| `to_have_length(n)` | `Array[T]` | Array length |

All matchers raise with descriptive messages on failure, e.g.:
`"Expected [Apple, Banana] to contain Widget"`.

Standard MoonBit assertions (`assert_eq`, `assert_true`, `fail`) continue to work
in step handlers. Step failure messages are automatically enriched with step context:

```
Step 'the result should be 5' (Then): assertion failed: 3 != 5
```

### `moonspec/expect` -- RunResult Assertions

For inspecting test run outcomes, import `moonrockz/moonspec/expect`:

```moonbit
let result = @moonspec.run_sync(MyWorld::default, opts)
@expect.assert_passed(result)
@expect.assert_no_parse_errors(result)
@expect.assert_summary(result.summary, passed=3, failed=0)
```

| Function | Description |
|----------|-------------|
| `assert_passed(result)` | No failures, undefined, or pending steps |
| `assert_failed(result)` | At least one failure |
| `assert_no_parse_errors(result)` | No Gherkin parse errors |
| `assert_summary(summary, passed?, failed?, ...)` | Check specific counts |

## Lifecycle Hooks

Register hooks in your World's `configure` method for setup/teardown logic.
Hook handlers receive typed context objects that provide access to scenario/step
metadata and support attachments:

```moonbit
impl @moonspec.World for MyWorld with configure(self, setup) {
  setup.before_test_case(fn(ctx) {
    // ctx is CaseHookCtx -- access scenario info and attach content
    let name = ctx.scenario().scenario_name
    ctx.attach("starting: " + name, "text/plain")
  })
  setup.after_test_case(fn(ctx, result) {
    // ctx is CaseHookCtx, result is HookResult (Passed or Failed)
    match result {
      @moonspec.HookResult::Passed => ()
      @moonspec.HookResult::Failed(errors) => {
        for err in errors {
          println("Hook error: " + err.to_string())
        }
      }
    }
  })
  setup.before_test_step(fn(ctx) {
    // ctx is StepHookCtx -- access step info and attach content
    let text = ctx.step().step_text
    ctx.attach("running step: " + text, "text/plain")
  })
  setup.after_test_step(fn(ctx, result) {
    // ctx is StepHookCtx, result is HookResult
    ignore(ctx)
    ignore(result)
  })
  // Register steps as usual
  setup.given0("a step", fn() {  })
}
```

Register only the hooks you need -- unregistered hooks are simply not called.

Additional hook types for test run boundaries:

```moonbit
setup.before_test_run(fn(ctx) {
  // ctx is RunHookCtx -- supports attachments
  ctx.attach("test run starting", "text/plain")
})
setup.after_test_run(fn(ctx, result) {
  // ctx is RunHookCtx, result is HookResult
  ignore(ctx)
  ignore(result)
})
```

All hook context types (`RunHookCtx`, `CaseHookCtx`, `StepHookCtx`) implement
the `Attachable` trait, providing these methods:

- `ctx.attach(body, media_type)` -- attach text content
- `ctx.attach_bytes(bytes, media_type, file_name~)` -- attach binary content (auto base64-encoded)
- `ctx.attach_url(url, media_type)` -- attach an external URL

Hook behavior:
- If `before_test_case` raises, all steps are **Skipped** and the scenario is **Failed**
- `after_test_case` is always called, even when `before_test_case` fails
- `after_test_step` is always called after each step, regardless of pass/fail
- Multiple hooks per type are supported and execute in registration order
- `HookResult` is either `Passed` or `Failed(Array[HookError])`

## Running Tests

### Mode 1: Runner API

Use root `run_sync` / `run_or_fail_sync` for synchronous execution.
The async examples in this section import `"moonrockz/moonspec/async" @moonspec`
and keep the `moonbitlang/core/async` test-driver import. They run on `wasm`, `js`
and `native`:

```moonbit
async test "calculator features" {
  // run_or_fail raises MoonspecError on any failure
  let opts = @moonspec.RunOptions::new([
    @moonspec.FeatureSource::File("features/calculator.feature"),
  ])
  opts.tag_expr("@smoke and not @slow")
  opts.parallel(true)
  opts.max_concurrent(4)
  @moonspec.run_or_fail(CalcWorld::default, opts)
}
```

For cases where you need to inspect results programmatically, use `run` directly:

```moonbit
async test "inspect results" {
  let result = @moonspec.run(CalcWorld::default, @moonspec.RunOptions::new(features))
  assert_eq(result.summary.failed, 0)
}
```

`RunOptions` accepts an array of `FeatureSource` values and supports builder-style configuration:

- `FeatureSource::File(path)` -- load a `.feature` file from disk
- `FeatureSource::Text(path, content)` -- parse inline Gherkin text
- `FeatureSource::Parsed(path, feature)` -- use a pre-parsed feature

Builder methods (use `..` cascade syntax):
- `parallel(bool)` -- enable parallel execution (default: `false`)
- `max_concurrent(int)` -- max concurrent scenarios (default: `4`)
- `retries(int)` -- retry failed scenarios up to N times (default: `0`); see [Retrying Flaky Tests](#retrying-flaky-tests)
- `tag_expr(string)` -- boolean tag expression for filtering
- `scenario_name(string)` -- run only the scenario matching this name
- `dry_run(bool)` -- enable dry-run mode (default: `false`); see [Dry-Run Mode](#dry-run-mode)
- `skip_tags(array)` -- set skip tags (default: `["@skip", "@ignore"]`); see [Skipping Scenarios](#skipping-scenarios)
- `no_color(bool)` -- turn off ANSI colors in the failure report (default: `false`); see [Colors](#colors)
- `add_sink(sink)` -- add a message sink for envelope output

### Mode 2: Build-Rule Codegen

Use `moonspec gen tests` as a [`rule` / `dev_build`](https://docs.moonbitlang.com/en/latest/toolchain/moon/package.html)
step so that test files are regenerated automatically from `.feature` files on
every `moon check`, `moon build`, or `moon test`:

```moonbit
// src/moon.pkg
import {
  "moonrockz/moonspec/async" @moonspec,
  "moonrockz/moonspec/format",
  "moonbitlang/core/async",
}

rule(
  name: "moonspec-tests",
  command: "moonspec gen tests $input -w CalcWorld -o $output",
)

dev_build(
  rule: "moonspec-tests",
  input: "../features/calculator.feature",
  output: "calculator_feature_wbtest.mbt",
)
```

`moonspec gen build features/calculator.feature --apply` writes these entries
for you; see [`gen build`](#gen-build----set-up-build-rules).

Add one `dev_build` entry per feature file. A `rule` declared in `moon.mod`
is visible to every package in the module, so you can declare it once there.
The older `options("pre-build": [...])` form still works but is deprecated,
and `moon.pkg.json` supports only `pre-build`.

moon runs build commands from the module root and expands `$input` and
`$output` to paths relative to it. Pass `-o $output` so the test file is written
to the declared output. When `-o` ends in `.mbt`, `gen tests` uses it as the
exact file path. Generated tests use `@format.PrettyFormatter` unless a config
file sets other formatters, so import `moonrockz/moonspec/format`.

The `--world` (`-w`) flag tells codegen which World type to use. Generated tests
call `@moonspec.run_or_fail` with `FeatureSource::File` by default.
With `--execution sync`, they call `@moonspec.run_or_fail_sync` using the root
import, embed the complete original source and need no runtime feature file.

Commit the generated test files. moon does not run `dev_build` steps when your
package is used as a dependency, and a fresh clone then builds without the
moonspec CLI installed. The `.feature` files stay the single source of truth.

See [CLI: `gen tests`](#gen-tests----generate-test-files) and the
[calculator example](examples/calculator/) for a full walkthrough.

### Multiple Feature Files

Pass multiple `FeatureSource::File` entries to run all features in a single call:

```moonbit
async test "all features" {
  let opts = @moonspec.RunOptions::new([
    @moonspec.FeatureSource::File("features/cart.feature"),
    @moonspec.FeatureSource::File("features/checkout.feature"),
    @moonspec.FeatureSource::File("features/inventory.feature"),
  ])
  opts.tag_expr("@smoke and not @slow")
  @moonspec.run_or_fail(MyWorld::default, opts)
}
```

Tag expressions filter across all features in the list. See [`examples/ecommerce/`](examples/ecommerce/) for a complete multi-feature setup.

### Embedding the Runner

You can embed the moonspec runner in your own binary to build custom CLI tools.
Use `run` (not `run_or_fail`) to get the `RunResult` and wire it to a formatter:

```moonbit
async fn main {
  let features = [
    @moonspec.FeatureSource::File("features/cart.feature"),
    @moonspec.FeatureSource::File("features/checkout.feature"),
  ]
  let result = @moonspec.run(MyWorld::default, @moonspec.RunOptions::new(features))
  let fmt = @format.PrettyFormatter::new()
  for feature in result.features {
    @format.Formatter::on_feature_start(fmt, feature.name)
    for scenario in feature.scenarios {
      @format.Formatter::on_scenario_finish(fmt, scenario)
    }
  }
  @format.Formatter::on_run_finish(fmt, result)
  println(fmt.output())
}
```

See [`examples/ecommerce-cli/`](examples/ecommerce-cli/) for a complete CLI runner example.

## CLI

The moonspec CLI generates the World `configure` impl from annotated step
functions, generates one test per scenario from `.feature` files, and writes
the `moon.pkg` build rules that keep the tests up to date.

### Installed CLI or moonx

You can use the CLI in two ways. Both run the same commands.

| | Installed CLI | moonx (no install) |
|---|---|---|
| Set up | `moon install moonrockz/moonspec/cmd/moonspec` | None. `moonx` comes with the MoonBit toolchain |
| Run a command | `moonspec <command>` | `moonx moonrockz/moonspec/cmd/moonspec@latest <command>` |
| Build rules | `moonspec gen build ... --apply` | `... gen build ... --apply --moonx` |

`moon install` puts `moonspec` in `~/.moon/bin`. `moonx` downloads and runs a
registry package without installing it. With `gen build --moonx`, the build
rule runs a pinned CLI version through `moonx`, so contributors and CI need no
installed CLI:

```moonbit
rule(
  name: "moonspec-tests",
  command: "moonx moonrockz/moonspec/cmd/moonspec@<version> gen tests $input -w CalcWorld -o $output",
)
```

The examples below use `moonspec`. With moonx, replace `moonspec` with
`moonx moonrockz/moonspec/cmd/moonspec@latest`. In this repository,
`mise run build:cli` builds the CLI from source as `_build/bin/moonspec`.

`--moonx` pins the version of the CLI that runs it (`0.12.2` for this
release), and the rule includes `--execution async` or `--execution sync`.
The build-rule API accepts stable numeric pins only. Explicit execution
selection starts at `0.12.0`. Pins below `0.12.0` support async generation
only: their rules omit `--execution`, and sync selection fails before writing
files. Unknown and prerelease pins fail for both execution modes.

Target-policy capability is separate from that scalar version threshold.
All shared-policy `--moonx` rules reject until an actual supporting release
is verified. Use the local CLI and runtime for the workflow below.

`moonrockz/moonspec/cmd/main` is a deprecated alias. `moon install` names the
binary after the package directory, so it installs as `main`.

### Workflow

```bash
moonspec gen steps                                                    # World impl from #moonspec.* attributes
moonspec gen build features/calculator.feature -w CalcWorld --apply   # build rules + test files
moon test                                                             # run the scenarios
```

See [Getting Started: Codegen Mode](docs/guide/getting-started.md#codegen-mode)
for the full walkthrough.

### One setup across targets

Define World, steps, hooks and settings once in a portable package of your own
module. The new opt-in policy emits common source plus separate target launchers:

```json5
{
  execution: { default: "async", targets: { "wasm-gc": "sync" } },
  shared: {
    package: "example/multi-target/definitions",
    world_factory: "world",
    options_factory: "options",
  },
}
```

Scalar `execution` still defaults to async. The object resolves every target
and rejects async on Wasm-GC. A nearer config replaces the whole policy; CLI
`--execution sync|async` overrides it while inheriting shared factories. Suites
can run sync and async together on capable hosts. Export the World, World impl
and factories; keep fields private, and create fresh options and stateful sinks
on every call. Legacy same-package whitebox generation still supports a
private World. Sync rejects explicit parallel settings before World factories,
hooks or events.

Run `mise run examples:multi-target` for the actual local-CLI example across all
declared targets. Read the [target-policy guide](docs/guide/testing-strategies.md#one-setup-across-targets) for
manifest ownership, safe regeneration, explicit structural refresh, `moon fmt`
manifest migration and pre-1.0 source API changes. Generated `moonspec_gen`
files belong to the generator. Feature bodies and existing grouping config
regenerate through Moon; structural changes require `gen build --apply`.
Unchanged manual generation performs no writes. The selected Wasm-GC graph
excludes async; standard MoonBit host ABI and file/output I/O limits still apply.

### `gen steps` -- Generate the World Impl

```bash
moonspec gen steps [-d <dir>] [-c <config>]
```

Scans `.mbt` files in `<dir>` (default: `src`) for `#moonspec.world` and
`#moonspec.given` / `when` / `then` / `step` attributes, and writes a
`configure` impl for each World type. By default the file goes next to the
step functions, as `<world>_steps_gen.mbt`. `steps.output` in the config file
selects another strategy; see the
[configuration reference](docs/guide/configuration.md#steps-object).

The generated impl has one registration per annotated function. The
parameters after the world select it:

| Step function parameters | Registration |
|---|---|
| `(world)` or `(world, a : A, ...)` | `given0`, `given2`, ... (typed, up to 22) |
| `(world, a : A, ..., ctx : @moonspec.Ctx)` | `given1_ctx`, ... (typed plus `Ctx`, up to 22) |
| `(world, ctx : @moonspec.Ctx)` | `given("...", fn(ctx) ...)`, a handler that reads its own arguments |
| any of the above with `handler=true` in the attribute | `given("...", fn(ctx) ...)`, decoding typed values with no arity check; `T?` is `None` for a missing argument |

Typed values are decoded with `FromStepArg`. A lambda that calls a raising
step function is generated with `raise`. The generated impl has
`#warnings("-unused_value")`, because only tests use it. See
[Attribute-Based Step Registration](docs/guide/step-definitions.md#attribute-based-step-registration-experimental)
for the generated file and all rules.

### `gen build` -- Set Up Build Rules

Writes the `rule` and `dev_build` entries that regenerate the tests of each
feature file before every `moon check`, `moon build` or `moon test`:

```bash
# Print the entries for src/moon.pkg
moonspec gen build features/calculator.feature -w CalcWorld

# Add the missing entries to src/moon.pkg and generate missing test files
moonspec gen build features/*.feature -w CalcWorld --apply

# The same, but the rule runs the CLI through moonx
moonspec gen build features/*.feature -w CalcWorld --apply --moonx
```

**Arguments:**
- One or more `.feature` file paths, relative to the module root (required)
- `--world` / `-w`: World type name (or `world` in the config file)
- `--package` / `-p`: package directory that gets the tests (default: `src`)
- `--config` / `-c`: path to a `moonspec.json5` config file
- `--apply`: write to `<package>/moon.pkg` instead of printing
- `--execution`: `async` (default) or `sync`; CLI overrides merged config
- `--test-kind`: `wbtest` (default) or `test`; see [`gen tests`](#gen-tests----generate-test-files)
- `--moonx`: the rule pins this CLI version through the registry. From `0.12.0` the pinned CLI supports both `async` and `sync`.

`--apply` adds missing entries and updates an existing rule when the selected
execution changes. Repeating it with the same selection is idempotent. It also writes test
files that do not exist yet: moon does not compile a `dev_build` output that
did not exist when the build started, so without this the first `moon test`
would find no tests. Test files are white-box tests (`*_wbtest.mbt`) by
default, so they can use a private World impl. `moon.pkg.json` does not support build rules;
run `moon fmt` to migrate it to `moon.pkg` first.

### `gen tests` -- Generate Test Files

```bash
moonspec gen tests <feature-files...> -w <WorldType> [-o <dir or file.mbt>]
```

Reads `.feature` files and generates test files. By default each scenario becomes an
`async test` block that calls `@moonspec.run_or_fail` with
`FeatureSource::File` to load the feature at runtime and execute it through
the full runner pipeline. Build rules call this command; you can also run it
by hand.

**Arguments:**
- One or more `.feature` file paths (required)
- `--world` / `-w`: World type name, e.g. `CalcWorld` (required, or `world` in the config file)
- `--output-dir` / `-o`: write generated files to this directory (default: current directory). A value ending in `.mbt` is the exact output file; use it with one feature file
- `--execution`: `async` (default) or `sync`, independent of mode and test kind
- `--mode` / `-m`: `per-scenario` (default) or `per-feature`
- `--config` / `-c`: path to a `moonspec.json5` config file
- `--no-color`: generate tests whose failure report and pretty output have no ANSI colors
- `--test-kind`: `wbtest` (default) or `test` (or `test_kind` in the config file)

**Test kind.** With `-o <dir>`, `--test-kind` selects the file name:

| `--test-kind` | `features/auth/login.feature` becomes | The test can use |
|---|---|---|
| `wbtest` (default) | `auth_login_feature_wbtest.mbt` | private items, such as the World impl from `gen steps` |
| `test` | `auth_login_feature_test.mbt` | only the package's public API, so the World impl must be `pub` |

An `-o` value that ends in `.mbt` is the exact file name, whatever the kind.

**Config file** (`moonspec.json5`):

```json5
{
  "world": "CalcWorld",
  "mode": "per-scenario"  // or "per-feature"
}
```

If a `moonspec.json5` file exists in the current directory, it is loaded
automatically. CLI flags override config file values.

**Generated output** for `features/calculator.feature` (per-scenario mode):

```moonbit
// Generated by moonspec codegen — DO NOT EDIT
// Source: features/calculator.feature
// moonspec:hash:a1b2c3d4

async test "Feature: Calculator / Scenario: Addition" {
  let options = @moonspec.RunOptions::new([@moonspec.FeatureSource::File("features/calculator.feature")])
  options.scenario_name("Addition")
  options.add_formatter(@format.PrettyFormatter::new(), @moonspec.OutputDest::Stdout)
  @moonspec.run_or_fail(
    CalcWorld::default, options,
  )
}
```

Generated tests use `@format.PrettyFormatter` unless the config file sets
other formatters, so both modes need `moonrockz/moonspec/format`. Async tests
also need `moonbitlang/core/async` and the `/async` facade. Sync tests use the root
facade and ordinary test blocks. Build rules retain the selected execution.
After changing it in config, rerun `gen build --apply` to update existing rules.

The `// moonspec:hash:...` comment records a hash of the feature file content.

**Scenario Outlines** expand to one test per Examples row, named
`Feature: Calculator / Scenario: Multiplication (a=2, b=3, result=6)`.

**Per-feature mode** generates a single test that runs the entire feature file.

### `check` -- Validate Feature Files

```bash
moonspec check <feature-files...>
```

Parses `.feature` files and reports their structure. Exits with code 1 on parse errors.

```bash
$ moonspec check features/calculator.feature
features/calculator.feature:
  Feature: Calculator
  Scenarios: 3
  Steps: 7
  Tags: @slow
```

### `version`

```bash
moonspec version
```

Prints `moonspec <version>`.

## Tag Filtering

Filter scenarios by tags using boolean expressions:

```moonbit
let features = [@moonspec.FeatureSource::File("features/my.feature")]

// Run only @smoke scenarios
let opts = @moonspec.RunOptions::new(features)
opts.tag_expr("@smoke")
let result = @moonspec.run(MyWorld::default, opts)

// Run @smoke but not @slow
let opts = @moonspec.RunOptions::new(features)
opts.tag_expr("@smoke and not @slow")
let result = @moonspec.run(MyWorld::default, opts)

// Run @smoke or @regression
let opts = @moonspec.RunOptions::new(features)
opts.tag_expr("@smoke or @regression")
let result = @moonspec.run(MyWorld::default, opts)
```

Tag expression syntax:

| Expression | Meaning |
|------------|---------|
| `@smoke` | Scenarios tagged `@smoke` |
| `not @slow` | Scenarios NOT tagged `@slow` |
| `@smoke and @fast` | Scenarios tagged with BOTH |
| `@smoke or @regression` | Scenarios tagged with EITHER |
| `@smoke and not @slow` | Combined expressions |

Tags are inherited: a tag on a Feature applies to all its scenarios.

## Scenario Outlines

Parameterized scenarios generate one test per row in the Examples table:

```gherkin
Scenario Outline: Arithmetic
  When I compute <a> <op> <b>
  Then the result should be <result>

  Examples:
    | a  | op  | b  | result |
    | 2  | +   | 3  | 5      |
    | 10 | -   | 4  | 6      |
    | 3  | *   | 7  | 21     |
```

Each row produces a separate scenario with `<placeholder>` values substituted.

## Background Steps

Background steps run before every scenario in a feature:

```gherkin
Feature: Account Management

  Background:
    Given a logged-in user
    And the account page is open

  Scenario: Change email
    When I update my email to "new@example.com"
    Then the email should be "new@example.com"

  Scenario: Change password
    When I change my password
    Then I should see a confirmation
```

## Async and Parallel Execution

Import `"moonrockz/moonspec/async" @moonspec` for async execution and bounded
parallel scenario processing:

```moonbit
async test "parallel features" {
  let features = [
    @moonspec.FeatureSource::File("features/auth.feature"),
    @moonspec.FeatureSource::File("features/cart.feature"),
    @moonspec.FeatureSource::File("features/checkout.feature"),
  ]
  // Run up to 4 scenarios concurrently
  let opts = @moonspec.RunOptions::new(features)
  opts.parallel(true)
  opts.max_concurrent(4)
  @moonspec.run_or_fail(MyWorld::default, opts)
}
```

- `parallel(true)` enables concurrent scenarios; `max_concurrent(4)` bounds them
- Each scenario gets a fresh World instance, making parallel execution safe
- Tests must use `async test` blocks
- Supported on `wasm`, `js` and `native`, for example `moon test --target js`
- Sync execution rejects parallel mode before any factory, hook or event runs

## Retrying Flaky Tests

moonspec supports automatic retries for failed scenarios, useful for handling
transient failures in integration or end-to-end tests.

### Global Retry Count

Set a global retry count via `RunOptions`. All failed scenarios will be retried
up to this many additional times:

```moonbit
let opts = @moonspec.RunOptions::new(features)
opts.retries(2) // retry failures up to 2 times
@moonspec.run_or_fail(MyWorld::default, opts)
```

### Per-Scenario Retry via Tags

Use the `@retry(N)` tag on individual scenarios to set a per-scenario retry
count. This overrides the global setting:

```gherkin
Feature: External API

  @retry(3)
  Scenario: Fetch data from flaky endpoint
    Given a connection to the API
    When I request the data
    Then I should receive a response
```

A scenario tagged `@retry(0)` will never be retried, even if a global retry
count is set -- useful for opting specific scenarios out of retries.

### How Retries Work

- Each retry creates a **fresh World instance**, so state never leaks between attempts
- Retries happen **immediately** after a failure (before moving to the next scenario)
- Only the **final attempt's result** counts in the run summary
- The `retried` field in `RunSummary` counts scenarios that needed more than one attempt
- Sync and async share the same immediate retry loop; no async runtime is needed for sync retries
- Only Failed scenarios retry; Undefined, Pending and Skipped scenarios do not

### Cucumber Messages Protocol

Each attempt emits its own `TestCaseStarted`/`TestCaseFinished` envelope pair:

- `TestCaseStarted.attempt` -- 0 for the first attempt, 1 for the first retry, etc.
- `TestCaseFinished.willBeRetried` -- `true` if the attempt failed and more retries remain

This means reporting tools that consume the Cucumber Messages stream will see
the full history of all attempts.

## Dry-Run Mode

Validate step definitions without executing step handlers or case/step hooks:

```moonbit nocheck
let opts = RunOptions::new(features)
opts.dry_run(true)
let result = run(MyWorld::default, opts)
// result.summary.undefined shows unmatched steps
// result.summary.skipped shows matched-but-not-executed steps
```

Matched steps report as `Skipped("dry run")`. Undefined steps remain `Undefined` with snippet suggestions. Before/after TestRun hooks still execute; case/step hooks and handlers do not. No retries are attempted.

## Skipping Scenarios

Tag scenarios with `@skip` or `@ignore` to skip them without execution:

```gherkin
@skip
Scenario: Not ready yet
  Given a step

@skip("flaky")
Scenario: Intermittent failure
  Given a step

@ignore("blocked")
Scenario: Blocked
  Given a step
```

Skipped scenarios appear in the summary as skipped with their reason.

Generated tests (`moonspec gen tests`) put a native `#skip("reason")` attribute
above each skipped scenario, so `moon test` reports it as skipped instead of
passed. To run skipped scenarios anyway, use `moon test --include-skipped`. The
generated test clears the runtime skip tags, so the scenario really runs.

> **Note:** Gherkin tags cannot contain spaces. Use single-word or
> underscore-separated reasons: `@skip("flaky")`, `@skip("not_ready")`.

### Custom Skip Tags

Configure which tags trigger skipping:

```moonbit nocheck
let opts = RunOptions::new(features)
opts.skip_tags(["@skip", "@ignore", "@wip"])
```

The default skip tags are `@skip` and `@ignore`.

## Colors

The `run_or_fail` failure report and `PrettyFormatter` use ANSI colors. Turn
them off when you build the tests:

- `moonspec.json5`: `"no_color": true`
- CLI: `moonspec gen tests --no-color`
- Code: `options.no_color(true)` or `@format.PrettyFormatter::new(no_color=true)`

Environment variables override the compiled value when the tests run:

| Variable | Effect |
|----------|--------|
| `MOONSPEC_COLOR=always` | Color on, even when `no_color` is set |
| `MOONSPEC_COLOR=never` | Color off |
| `NO_COLOR=<any non-empty value>` | Color off, unless `MOONSPEC_COLOR=always` ([no-color.org](https://no-color.org)) |

Editor test panels that read `moon test --test-failure-json` may show ANSI
codes as raw text. Set `NO_COLOR=1` for those runs.

## Formatters

moonspec includes three formatters for different output needs:

### Pretty Formatter (Console)

Human-readable colored output:

```moonbit
let fmt = @format.PrettyFormatter::new()
// or disable colors:
let fmt = @format.PrettyFormatter::new(no_color=true)

// After running, get the formatted output:
let output = fmt.output()
```

### Cucumber Messages (NDJSON)

Standard Cucumber Messages protocol for tool integration:

```moonbit
let fmt = @format.MessagesFormatter::new()
// ... run features with formatter ...
let ndjson = fmt.output()
```

### JUnit XML

For CI/CD integration:

```moonbit
let fmt = @format.JUnitFormatter::new()
// ... run features with formatter ...
let xml = fmt.output()
```

### Using Formatters

Formatters implement the `Formatter` trait with event-driven callbacks:

```moonbit
pub(open) trait Formatter {
  on_run_start(Self, RunInfo) -> Unit
  on_feature_start(Self, String) -> Unit
  on_scenario_start(Self, ScenarioResult) -> Unit
  on_step_finish(Self, StepResult) -> Unit
  on_scenario_finish(Self, ScenarioResult) -> Unit
  on_feature_finish(Self, FeatureResult) -> Unit
  on_run_finish(Self, RunResult) -> Unit
}
```

## Example Projects

### Sync Wasm-GC calculator

See [`examples/sync-wasm/`](examples/sync-wasm/) for actual CLI-generated
ordinary tests importing the public root package. Run
`mise run examples:sync-wasm -- wasm-gc` from this checkout.

### Calculator (PerScenario mode)

See [`examples/calculator/`](examples/calculator/) -- one test per scenario:

- Codegen via `moonspec gen` with per-scenario mode (default)
- World struct with `#derive(Default)` and inline step definitions
- Background steps, Scenario Outlines, and tag filtering
- The same feature as Markdown with Gherkin (`features/calculator.feature.md`)

### Bank Account (PerFeature mode + StepLibrary)

See [`examples/bank-account/`](examples/bank-account/) -- single test per feature:

- Codegen via `moonspec gen -m per-feature`
- Composable step libraries (`AccountSteps`, `TransactionSteps`) via `StepLibrary` trait
- `use_library()` composition in the World

### E-commerce (Multi-Feature + StepLibrary)

See [`examples/ecommerce/`](examples/ecommerce/) -- multiple feature files with tag filtering:

- Three feature files (cart, checkout, inventory) with feature-level and scenario-level tags
- Composable step libraries (`CartSteps`, `CheckoutSteps`, `InventorySteps`) via `StepLibrary` trait
- Codegen (PerScenario) and programmatic tests in a single project
- Cross-feature tag filtering with `@smoke` and `not @inventory`

### E-commerce CLI (Embedded Runner)

See [`examples/ecommerce-cli/`](examples/ecommerce-cli/) -- standalone CLI runner:

- `async fn main` entry point embedding the moonspec runner
- Manual `PrettyFormatter` wiring from `RunResult`
- CLI argument handling for feature file paths
- Exit code semantics (1 on failures or undefined steps)

## Architecture

```
                    .feature files
                         |
          +--------------+--------------+
          |                             |
          v                             v
   +------+------+              +------+------+
   |   codegen   |              |   gherkin   |  (parser)
   +------+------+              +------+------+
          |                             |
    _test.mbt files            GherkinDocument
    (calls runner)                      |
                                +-------+-------+
                                |               |
                                v               v
                          FeatureCache    compile_pickles
                          (parse once)    (flatten/expand)
                                |               |
                                v               v
                          +-----+-------+  PickleFilter
                          |   runner    |  (tags/names)
                          +-----+-------+
                                |
                           World + Setup
                           (StepRegistry + ParamTypeRegistry)
                           cucumber-expressions
                                |
                                v
                         +------+------+
                         |   executor  |
                         +------+------+
                                |
                           RunResult
                                |
                    +-----------+-----------+
                    |           |           |
                    v           v           v
                 Pretty     Messages     JUnit
                (console)   (NDJSON)     (XML)
```

## Packages

| Package | Description |
|---------|-------------|
| `moonrockz/moonspec` | Sync facade: shared types, `run_sync`, `run_or_fail_sync`, `SyncExecutionError` |
| `moonrockz/moonspec/async` | Optional async facade: shared exports plus `run`, `run_or_fail` and parallel scheduling |
| `moonrockz/moonspec/core` | World and StepLibrary traits, Setup, HookRegistry, StepRegistry, ParamTypeRegistry, StepDef, Ctx, MoonspecError |
| `moonrockz/moonspec/runner` | Shared sync executor, filtering, retries, hooks and results |
| `moonrockz/moonspec/format` | Formatter trait + Pretty, Messages, JUnit implementations |
| `moonrockz/moonspec/codegen` | Generate `moon test` runner tests from Gherkin features |

Use `moonrockz/moonspec` for sync or `moonrockz/moonspec/async` as `@moonspec`
for async. Both expose `World`, `Setup`, options, results and message sinks.
See the [sync execution guide](docs/guide/testing-strategies.md#sync-execution-and-target-support) for exact APIs,
host limits and migration, and [sync-wasm](examples/sync-wasm/) for a generated example.

## Dependencies

| Package | Purpose |
|---------|---------|
| [moonrockz/gherkin](https://mooncakes.io/docs/#/moonrockz/gherkin/) | Gherkin parser |
| [moonrockz/cucumber-expressions](https://mooncakes.io/docs/#/moonrockz/cucumber-expressions/) | Step pattern matching |
| [moonrockz/cucumber-messages](https://mooncakes.io/docs/#/moonrockz/cucumber-messages/) | Cucumber Messages protocol |
| [moonbitlang/core/argparse](https://mooncakes.io/docs/moonbitlang/core/argparse) | CLI argument parsing |
| [moonbitlang/x](https://mooncakes.io/docs/#/moonbitlang/x/) | Standard library extensions |
| [moonbitlang/core/async](https://mooncakes.io/docs/#/moonbitlang/core/) | Async execution primitives (MoonBit core library) |
| [moonbitlang/regexp](https://mooncakes.io/docs/#/moonbitlang/regexp/) | Regular expressions |

## Migration Guides

- [0.11.0 to 0.12.0](docs/migrations/v0.12.0.md): MoonBit 0.10.20 or newer,
  `#derive(...)`, the async facade import, `--moonx` execution selection,
  source API changes and cucumber-messages 0.6.0.

- [0.10.x to 0.11.0](docs/migrations/v0.11.0.md): CLI package `cmd/moonspec`,
  white-box test files by default, `gen steps` output location, tag
  expression validation, new struct fields.

## Development

```bash
mise run test:unit                 # project tests on JavaScript
mise run test:compat-generated     # actual CLI-generated consumer tests
mise run examples:sync-wasm        # generated sync example on four targets
mise run examples:multi-target     # one shared setup, target policy and mixed native suites
mise run examples:test             # shared example workspace on JavaScript
mise run site:check                # site tests, both builds and link checks
mise run check:interfaces          # moon info, then moon fmt
```

## License

Apache-2.0.
