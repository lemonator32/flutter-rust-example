# flutter-rust-example

A minimal Flutter app that calls Rust code through
[flutter_rust_bridge](https://cjycode.com/flutter_rust_bridge/) (FRB) 2.13.0.
It is meant as a small, working starting point and as a walkthrough for
building your own Flutter + Rust app.

## 1. Expected behavior

When the app launches, you should see:

- An app bar titled **Flutter Demo Home Page**, colored with the theme's
  `inversePrimary` color (a light purple from the `deepPurple` seed).
- A line of text that comes from Rust: **`Hello, Flutter! (from Rust)`**.
  The Dart side calls the Rust function `greet()` in
  `rust/src/api.rs`, and the string it returns is displayed.
- The text "You have pushed the button this many times:" with a counter
  below it, starting at **`0`**.
- A floating **+** button. Each tap adds 1 to the counter and rebuilds the
  screen. The greeting does not change, because it is computed once when the
  page state is created.

Nothing is saved between runs. Restarting the app resets the counter to 0.

## 2. Setup

### Requirements

| Tool | Version used | Notes |
| --- | --- | --- |
| Flutter | 3.50.1 (stable) | `flutter --version` |
| Dart | `^3.14.0` | Included with Flutter; required by `pubspec.yaml` |
| Rust | 1.100.1 | Install with [rustup](https://rustup.rs) |
| flutter_rust_bridge_codegen | 2.13.0 | Must match the `flutter_rust_bridge` version exactly |
| Xcode (macOS/iOS) | Current | Needed for macOS and iOS builds |
| Android Studio / NDK (Android) | Current | Needed for Android builds |

### Steps

1. **Clone the repository and get Dart packages.**

   ```bash
   git clone <this-repo-url> flutter-rust-example
   cd flutter-rust-example
   flutter pub get
   ```

2. **Install the code generator.** It must be the same version as the
   `flutter_rust_bridge` entry in `pubspec.yaml` and `rust/Cargo.toml`
   (both `2.13.0`).

   ```bash
   cargo install flutter_rust_bridge_codegen --version 2.13.0 --locked
   ```

3. **Generate the Dart bindings** (only needed if you change `rust/src/api.rs`;
   the generated files are already committed under `lib/src/rust/` and
   `rust/src/frb_generated.rs`).

   ```bash
   flutter_rust_bridge_codegen generate
   ```

   The settings are in `flutter_rust_bridge.yaml`:
   `rust_input: crate::api`, `rust_root: rust/`, `dart_output: lib/src/rust`.

4. **Run the app.** Flutter builds the Rust crate automatically through
   Cargokit (in `rust_builder/`), so you don't run `cargo build` yourself.

   ```bash
   flutter run -d macos     # or: -d ios, -d android, -d chrome, etc.
   ```

   Use `flutter devices` to list the targets available on your machine.

5. **Run the tests.**

   ```bash
   flutter test
   ```

   > **Known issue:** `test/widget_test.dart` is the default counter test. It
   > builds `MyApp` without calling `RustLib.init()`, so the call to `greet()`
   > will fail. The test needs to initialize the bridge first, or the greeting
   > needs to be stubbed out.

### Troubleshooting

- **`RustLib` not initialized / `greet` errors at startup:** `main()` must
  `await RustLib.init()` before `runApp`. Keep that line.
- **Generated code doesn't match Rust:** rerun step 3, and confirm the
  `flutter_rust_bridge_codegen` version matches `2.13.0`.
- **Rust toolchain errors on Android/iOS:** install the matching Rust targets
  with `rustup target add`, for example `aarch64-apple-ios` or
  `aarch64-linux-android`.

## 3. How this app was built

These are the steps used to make this project, in order. They follow the
project's git history (`Initial commit` → `Set up Flutter/Dart development`
→ `Set up flutter_rust_bridge 2.13.0` → `Call Rust greet() from the app`).
Use them as a recipe for your own app.

### Step 1: Create the Flutter project

```bash
flutter create --org com.example --project-name flutter_rust_example flutter_rust_example
cd flutter_rust_example
```

Commit this as the starting point. The `Initial commit` in this repo is the
result of this step.

### Step 2: Install the Rust toolchain and the bridge generator

```bash
# Rust (skip if already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# The code generator, pinned to one version
cargo install flutter_rust_bridge_codegen --version 2.13.0 --locked
```

### Step 3: Add the Rust crate

Create a library crate in a `rust/` folder at the project root:

```bash
cargo new --lib rust --name rust_lib_flutter_rust_example
```

In `rust/Cargo.toml`, make the crate a dynamic and static library and add
FRB as a dependency:

```toml
[lib]
crate-type = ["cdylib", "staticlib"]

[dependencies]
flutter_rust_bridge = "=2.13.0"
```

The `=` pins the exact version so the Rust and Dart sides always match.

### Step 4: Write the Rust function

Create `rust/src/api.rs`. Anything marked `pub` here becomes callable from Dart:

```rust
use flutter_rust_bridge::frb;

#[frb(sync)]
pub fn greet(name: String) -> String {
    format!("Hello, {name}! (from Rust)")
}
```

`#[frb(sync)]` makes the call synchronous on the Dart side, so it returns a
`String` directly instead of a `Future`. Leave it out for slow work so the
call doesn't block the UI.

Expose the module in `rust/src/lib.rs`:

```rust
pub mod api;
mod frb_generated;
```

(`frb_generated` is created by the generator in the next step.)

### Step 5: Integrate FRB into the Flutter project

From the project root:

```bash
flutter_rust_bridge_codegen integrate
```

This step:

- creates the `rust_builder/` package, which uses Cargokit to compile the
  Rust crate for each platform during `flutter run` and `flutter build`;
- adds `rust_lib_flutter_rust_example` (path `rust_builder`) and
  `flutter_rust_bridge: 2.13.0` to `pubspec.yaml`;
- adds the platform files for each target.

### Step 6: Configure the generator

Create `flutter_rust_bridge.yaml` in the project root:

```yaml
rust_input: crate::api
rust_root: rust/
dart_output: lib/src/rust
```

Then generate the bindings:

```bash
flutter_rust_bridge_codegen generate
```

This writes `lib/src/rust/api.dart`, the `frb_generated` Dart files, and
`rust/src/frb_generated.rs`. Re-run it every time you change a `pub` function
in `api.rs`.

### Step 7: Call Rust from Flutter

In `lib/main.dart`, import the bindings and initialize the bridge before the
app starts:

```dart
import 'package:flutter_rust_example/src/rust/api.dart';
import 'package:flutter_rust_example/src/rust/frb_generated.dart';

Future<void> main() async {
  await RustLib.init();
  runApp(const MyApp());
}
```

Then call `greet` from a widget:

```dart
late final String _greeting = greet(name: 'Flutter');
```

and show it:

```dart
Text(_greeting),
```

`RustLib.init()` loads the compiled Rust library. Without it, the first call
to a Rust function fails.

### Step 8: Run it

```bash
flutter run
```

You should see the greeting from Step 7 on the home page. That completes the
app described in [Expected behavior](#1-expected-behavior).

### Adapting this to your own app

- Add functions in `rust/src/api.rs`, then run
  `flutter_rust_bridge_codegen generate`.
- Keep `#[frb(sync)]` for quick, non-blocking functions. For slow or
  long-running work, leave it off and `await` the result in Dart.
- Supported argument and return types are listed in the
  [FRB documentation](https://cjycode.com/flutter_rust_bridge/).

## License

See [LICENSE](LICENSE).
