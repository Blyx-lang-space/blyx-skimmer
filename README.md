<img src="assets/logo.png" width="112" height="112" alt="A skimmer holds its long red-and-black lower bill against the water.">

# Skimmer

Compare parity and marginal balance in two-bit shot data. This Blyx workflow framework is part of the quantum computing collection.

Balanced single-bit frequencies can mask different joint outcomes. Inspect parity alongside both marginals. [IBM Quantum, multiple systems](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-skimmer](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-skimmer.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-skimmer)

## Editor extension

Install **RahulChaube.blyx-skimmer** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-skimmer-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/skimmer#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-skimmer-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-skimmer-starter-0.1.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-skimmer.git
cd blyx-skimmer
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-skimmer) · [Package page](https://www.blyx-lang.space/packages/skimmer) · [Handbook](https://doc.blyx-lang.space/guide/skimmer)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-skimmer.git vendor/skimmer
```

```blyx
use vendor::skimmer::skimmer;

fn main() {
    let counts = [4, 0, 0, 4];
    let expected_even = 1.0;
    let tolerance = 0.1;
    let result = skimmer_characterize(counts, expected_even, tolerance);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
1
0.5
0.5
1
```

## API

`skimmer_characterize(counts, expected_even, tolerance)`

Returns [parity expectation, left-one frequency, right-one frequency, parity matches target]. A single measurement basis characterizes this histogram only. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| counts | Vector of values, each a nonnegative exact integer |
| expected_even | A probability in [0,1] |
| tolerance | A probability in [0,1] |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- "4,0,0,4" 1 0.1
```

## Libraries

- [BitParity](https://github.com/Rahulchaube1/blyx-bitparity/tree/v0.1.0) — Measure even/odd parity from a two-bit measurement histogram.
- [ShotMargins](https://github.com/Rahulchaube1/blyx-shotmargins/tree/v0.1.0) — Extract both individual bit frequencies from joint two-bit shots.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-skimmer/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/skimmer/verify_install.blyx
```

On success it prints `skimmer: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 6 checks from your own Blyx test program, import `vendor::skimmer::verification` and call `skimmer_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `skimmer_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::skimmer::batch` and call `skimmer_batch_record(row)` to apply `skimmer_characterize` to one tab-separated record. The columns, in order, are `counts`, `expected_even`, `tolerance`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/skimmer/batch_cli.blyx -- vendor/skimmer/batch_sample.tsv` from the extracted Nest package. The first line must match `skimmer_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `counts, expected_even, tolerance`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `skimmer_bind_columns(header)` once and pass the result to `skimmer_bound_record(binding, row)` from `vendor::skimmer::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/skimmer/batch_cli.blyx -- vendor/skimmer/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
