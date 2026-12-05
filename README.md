<img src="assets/logo.png" width="112" height="112" alt="An apricot hoopoe raises a black-tipped fan above its striped wings.">

# Hoopoe

Plan a thumbnail and check the decoded pixel buffer against a byte budget. This Blyx workflow framework is part of the documents, images and media collection.

Encoded file size gives a poor estimate of decoded thumbnail memory. Account for output dimensions and scanline padding before allocating. [Pillow, aspect-preserving containment](https://pillow.readthedocs.io/en/stable/reference/ImageOps.html#PIL.ImageOps.contain)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-hoopoe](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-hoopoe.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-hoopoe)

## Editor extension

Install **RahulChaube.blyx-hoopoe** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-hoopoe-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/hoopoe#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-hoopoe-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-hoopoe-starter-0.1.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-hoopoe.git
cd blyx-hoopoe
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-hoopoe) · [Package page](https://www.blyx-lang.space/packages/hoopoe) · [Handbook](https://doc.blyx-lang.space/guide/hoopoe)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-hoopoe.git vendor/hoopoe
```

```blyx
use vendor::hoopoe::hoopoe;

fn main() {
    let width = 400.0;
    let height = 200.0;
    let box_w = 100.0;
    let box_h = 100.0;
    let channels = 3.0;
    let align = 4.0;
    let memory = 14000.0;
    let result = hoopoe_thumbnail(width, height, box_w, box_h, channels, align, memory);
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
100
50
300
15000
0
```

## API

`hoopoe_thumbnail(width, height, box_w, box_h, channels, align, memory)`

Returns [output width, output height, aligned stride, bytes, fits budget]. Includes one output buffer with one byte per channel. Decoder and encoder overhead are outside this estimate. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| width | A positive exact integer |
| height | A positive exact integer |
| box_w | A positive exact integer |
| box_h | A positive exact integer |
| channels | A positive exact integer |
| align | A positive exact integer |
| memory | A nonnegative exact integer |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- 400 200 100 100 3 4 14000
```

## Libraries

- [AspectFit](https://github.com/Rahulchaube1/blyx-aspectfit/tree/v0.1.0) — Fit an image inside a box while preserving aspect ratio.
- [RasterBytes](https://github.com/Rahulchaube1/blyx-rasterbytes/tree/v0.1.0) — Estimate uncompressed raster storage with aligned scanlines.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-hoopoe/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/hoopoe/verify_install.blyx
```

On success it prints `hoopoe: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 10 checks from your own Blyx test program, import `vendor::hoopoe::verification` and call `hoopoe_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `hoopoe_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::hoopoe::batch` and call `hoopoe_batch_record(row)` to apply `hoopoe_thumbnail` to one tab-separated record. The columns, in order, are `width`, `height`, `box_w`, `box_h`, `channels`, `align`, `memory`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/hoopoe/batch_cli.blyx -- vendor/hoopoe/batch_sample.tsv` from the extracted Nest package. The first line must match `hoopoe_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `width, height, box_w, box_h, channels, align, memory`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `hoopoe_bind_columns(header)` once and pass the result to `hoopoe_bound_record(binding, row)` from `vendor::hoopoe::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/hoopoe/batch_cli.blyx -- vendor/hoopoe/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
