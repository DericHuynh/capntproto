# Failed workspace tests

[Workflow run and full logs](https://github.com/DericHuynh/capntproto/actions/runs/47831313727) · commit `af2eeeb4818f258511f8718c8cb64562b3f9e4ec` · attempt 1

Recorded: **2 failed**, **0 without a terminal result**, 2734 passed and 17 skipped.

<details open>
<summary>1. <code>generics::rust_generics_generate_working_structs_and_rpc_bindings</code></summary>

<p>capntproto::schema_compiler</p>
<pre>thread &#x27;generics::rust_generics_generate_working_structs_and_rpc_bindings&#x27; (55133) panicked at tests&#x2F;schema_compiler&#x2F;generics.rs:408:6:
called `Result::unwrap()` on an `Err` value: &quot;cd \&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto\&quot; &amp;&amp; env -u NEXTEST_PROFILE CARGO_TARGET_DIR=\&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;schema-compiler-acceptance\&quot; \&quot;cargo\&quot; \&quot;nextest\&quot; \&quot;run\&quot; \&quot;--offline\&quot; \&quot;--manifest-path\&quot; \&quot;&#x2F;tmp&#x2F;.tmpcTXr3u&#x2F;Cargo.toml\&quot;: expected 0, got exit status: 102; inspect &#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;verification&#x2F;schema-compiler&#x2F;generics-rust.log\nerror: failed to select a version for the requirement `pin-project-lite = \&quot;^0.2.6\&quot;`\n  version 0.2.17 is yanked\nlocation searched: crates.io index\nrequired by package `futures-util v0.3.34`\n    ... which satisfies dependency `futures-util = \&quot;^0.3.34\&quot;` of package `futures v0.3.34`\n    ... which satisfies dependency `futures = \&quot;^0.3.0\&quot;` of package `capntproto-rpc v0.25.1 (&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;crates&#x2F;capntproto-rpc)`\n    ... which satisfies path dependency `capnp-rpc` of package `rust-generic-acceptance v0.0.0 (&#x2F;tmp&#x2F;.tmpcTXr3u)`\nnote: offline mode (via `--offline`) can sometimes cause surprising resolution failures\nhelp: if this error is too confusing you may wish to retry without `--offline`\nerror: command `&#x2F;home&#x2F;runner&#x2F;.rustup&#x2F;toolchains&#x2F;1.97.0-x86_64-unknown-linux-gnu&#x2F;bin&#x2F;cargo &#x27;--color=never&#x27; metadata --manifest-path &#x2F;tmp&#x2F;.tmpcTXr3u&#x2F;Cargo.toml &#x27;--format-version=1&#x27; --all-features --filter-platform x86_64-unknown-linux-gnu --offline` failed with exit status: 101\n&quot;
stack backtrace:
   0: __rustc::rust_begin_unwind
   1: core::panicking::panic_fmt
   2: core::result::unwrap_failed
   3: schema_compiler::generics::rust_generics_generate_working_structs_and_rpc_bindings
   4: schema_compiler::generics::rust_generics_generate_working_structs_and_rpc_bindings::{closure#0}
   5: &lt;schema_compiler::generics::rust_generics_generate_working_structs_and_rpc_bindings::{closure#0} as core::ops::function::FnOnce&lt;()&gt;&gt;::call_once
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.

running 1 test
test generics::rust_generics_generate_working_structs_and_rpc_bindings ... FAILED

failures:

failures:
    generics::rust_generics_generate_working_structs_and_rpc_bindings

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 42 filtered out; finished in 0.32s



thread &#x27;generics::rust_generics_generate_working_structs_and_rpc_bindings&#x27; (55133) panicked at tests&#x2F;schema_compiler&#x2F;generics.rs:408:6:
called `Result::unwrap()` on an `Err` value: &quot;cd \&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto\&quot; &amp;&amp; env -u NEXTEST_PROFILE CARGO_TARGET_DIR=\&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;schema-compiler-acceptance\&quot; \&quot;cargo\&quot; \&quot;nextest\&quot; \&quot;run\&quot; \&quot;--offline\&quot; \&quot;--manifest-path\&quot; \&quot;&#x2F;tmp&#x2F;.tmpcTXr3u&#x2F;Cargo.toml\&quot;: expected 0, got exit status: 102; inspect &#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;verification&#x2F;schema-compiler&#x2F;generics-rust.log\nerror: failed to select a version for the requirement `pin-project-lite = \&quot;^0.2.6\&quot;`\n  version 0.2.17 is yanked\nlocation searched: crates.io index\nrequired by package `futures-util v0.3.34`\n    ... which satisfies dependency `futures-util = \&quot;^0.3.34\&quot;` of package `futures v0.3.34`\n    ... which satisfies dependency `futures = \&quot;^0.3.0\&quot;` of package `capntproto-rpc v0.25.1 (&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;crates&#x2F;capntproto-rpc)`\n    ... which satisfies path dependency `capnp-rpc` of package `rust-generic-acceptance v0.0.0 (&#x2F;tmp&#x2F;.tmpcTXr3u)`\nnote: offline mode (via `--offline`) can sometimes cause surprising resolution failures\nhelp: if this error is too confusing you may wish to retry without `--offline`\nerror: command `&#x2F;home&#x2F;runner&#x2F;.rustup&#x2F;toolchains&#x2F;1.97.0-x86_64-unknown-linux-gnu&#x2F;bin&#x2F;cargo &#x27;--color=never&#x27; metadata --manifest-path &#x2F;tmp&#x2F;.tmpcTXr3u&#x2F;Cargo.toml &#x27;--format-version=1&#x27; --all-features --filter-platform x86_64-unknown-linux-gnu --offline` failed with exit status: 101\n&quot;
stack backtrace:
   0: __rustc::rust_begin_unwind
   1: core::panic</pre>

Diagnostic excerpt truncated; full output is in the workflow artifact.

</details>

<details open>
<summary>2. <code>interfaces::rust_interfaces_generate_working_rpc_bindings</code></summary>

<p>capntproto::schema_compiler</p>
<pre>thread &#x27;interfaces::rust_interfaces_generate_working_rpc_bindings&#x27; (56315) panicked at tests&#x2F;schema_compiler&#x2F;interfaces.rs:420:6:
called `Result::unwrap()` on an `Err` value: &quot;cd \&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto\&quot; &amp;&amp; env -u NEXTEST_PROFILE CARGO_TARGET_DIR=\&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;schema-compiler-acceptance\&quot; \&quot;cargo\&quot; \&quot;nextest\&quot; \&quot;run\&quot; \&quot;--offline\&quot; \&quot;--manifest-path\&quot; \&quot;&#x2F;tmp&#x2F;.tmpIwxFHr&#x2F;Cargo.toml\&quot;: expected 0, got exit status: 102; inspect &#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;verification&#x2F;schema-compiler&#x2F;interfaces-rust.log\nerror: failed to select a version for the requirement `pin-project-lite = \&quot;^0.2.6\&quot;`\n  version 0.2.17 is yanked\nlocation searched: crates.io index\nrequired by package `futures-util v0.3.34`\n    ... which satisfies dependency `futures-util = \&quot;^0.3.34\&quot;` of package `futures v0.3.34`\n    ... which satisfies dependency `futures = \&quot;^0.3.0\&quot;` of package `capntproto-rpc v0.25.1 (&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;crates&#x2F;capntproto-rpc)`\n    ... which satisfies path dependency `capnp-rpc` of package `rust-interface-acceptance v0.0.0 (&#x2F;tmp&#x2F;.tmpIwxFHr)`\nnote: offline mode (via `--offline`) can sometimes cause surprising resolution failures\nhelp: if this error is too confusing you may wish to retry without `--offline`\nerror: command `&#x2F;home&#x2F;runner&#x2F;.rustup&#x2F;toolchains&#x2F;1.97.0-x86_64-unknown-linux-gnu&#x2F;bin&#x2F;cargo &#x27;--color=never&#x27; metadata --manifest-path &#x2F;tmp&#x2F;.tmpIwxFHr&#x2F;Cargo.toml &#x27;--format-version=1&#x27; --all-features --filter-platform x86_64-unknown-linux-gnu --offline` failed with exit status: 101\n&quot;
stack backtrace:
   0: __rustc::rust_begin_unwind
   1: core::panicking::panic_fmt
   2: core::result::unwrap_failed
   3: schema_compiler::interfaces::rust_interfaces_generate_working_rpc_bindings
   4: schema_compiler::interfaces::rust_interfaces_generate_working_rpc_bindings::{closure#0}
   5: &lt;schema_compiler::interfaces::rust_interfaces_generate_working_rpc_bindings::{closure#0} as core::ops::function::FnOnce&lt;()&gt;&gt;::call_once
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.

running 1 test
test interfaces::rust_interfaces_generate_working_rpc_bindings ... FAILED

failures:

failures:
    interfaces::rust_interfaces_generate_working_rpc_bindings

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 42 filtered out; finished in 0.30s



thread &#x27;interfaces::rust_interfaces_generate_working_rpc_bindings&#x27; (56315) panicked at tests&#x2F;schema_compiler&#x2F;interfaces.rs:420:6:
called `Result::unwrap()` on an `Err` value: &quot;cd \&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto\&quot; &amp;&amp; env -u NEXTEST_PROFILE CARGO_TARGET_DIR=\&quot;&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;schema-compiler-acceptance\&quot; \&quot;cargo\&quot; \&quot;nextest\&quot; \&quot;run\&quot; \&quot;--offline\&quot; \&quot;--manifest-path\&quot; \&quot;&#x2F;tmp&#x2F;.tmpIwxFHr&#x2F;Cargo.toml\&quot;: expected 0, got exit status: 102; inspect &#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;target&#x2F;verification&#x2F;schema-compiler&#x2F;interfaces-rust.log\nerror: failed to select a version for the requirement `pin-project-lite = \&quot;^0.2.6\&quot;`\n  version 0.2.17 is yanked\nlocation searched: crates.io index\nrequired by package `futures-util v0.3.34`\n    ... which satisfies dependency `futures-util = \&quot;^0.3.34\&quot;` of package `futures v0.3.34`\n    ... which satisfies dependency `futures = \&quot;^0.3.0\&quot;` of package `capntproto-rpc v0.25.1 (&#x2F;home&#x2F;runner&#x2F;work&#x2F;capntproto&#x2F;capntproto&#x2F;crates&#x2F;capntproto-rpc)`\n    ... which satisfies path dependency `capnp-rpc` of package `rust-interface-acceptance v0.0.0 (&#x2F;tmp&#x2F;.tmpIwxFHr)`\nnote: offline mode (via `--offline`) can sometimes cause surprising resolution failures\nhelp: if this error is too confusing you may wish to retry without `--offline`\nerror: command `&#x2F;home&#x2F;runner&#x2F;.rustup&#x2F;toolchains&#x2F;1.97.0-x86_64-unknown-linux-gnu&#x2F;bin&#x2F;cargo &#x27;--color=never&#x27; metadata --manifest-path &#x2F;tmp&#x2F;.tmpIwxFHr&#x2F;Cargo.toml &#x27;--format-version=1&#x27; --all-features --filter-platform x86_64-unknown-linux-gnu --offline` failed with exit status: 101\n&quot;
stack backtrace:
   0: __rustc::rust_begin_unwind
   1: core::panicking::panic_fmt
   2: core::result::unwrap_f</pre>

Diagnostic excerpt truncated; full output is in the workflow artifact.

</details>

The workspace command failed or was incomplete. Build/infrastructure errors and tests that never finished are not invented as named failures.
