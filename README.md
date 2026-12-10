# doc-forensics: find edits, fake redactions and hidden prompt injections in a PDF

`Apache-2.0` · `pdf-integrity-bench` benchmark · runs offline

[Website](https://milliframe.com/models/doc-forensics?ref=gh_doc-forensics) · [Try it in your browser](https://milliframe.com/tools/pdf-edit-check?ref=gh_doc-forensics) · [Benchmark](https://milliframe.com/benchmarks/pdf-tamper-prompt-inject?ref=gh_doc-forensics) · [Dataset on GitHub](https://github.com/milliframe/pdf-integrity-bench) · [Dataset on Hugging Face](https://huggingface.co/datasets/milliframe/pdf-integrity-bench) · [Trust](https://milliframe.com/trust?ref=gh_doc-forensics)

<p align="center"><img src="https://media.milliframe.com/v/doc-forensics/2026-12-doc-forensics-launch/loop-db806930.webp" alt="9 screens of large words, one after another: New from Milliframe: doc-forensics / It finds what was changed in a PDF. / It catches hidden prompts. / And it catches fake redactions, later edits, font swaps. / 1,250 of 1,250 tampered test files caught. / 0 false alarms on 2,500 clean files. / Under 2 ms a file. / 164 KB is the whole model. / Runs in your browser. No upload." width="1440"></p>

doc-forensics reads a PDF's structure and tells you what was done to the file: a page changed in a later save, text still sitting under a black box, characters typed over, and text hidden from a person but not from an AI model. It names each finding with a code and a page. It runs on your own machine or in the browser, needs no GPU, and uploads nothing. Its findings are evidence for a person to review. It never decides anything about a person by itself.

## What teams use it for

- **Claims and invoice intake.** Check every invoice, insurance claim and supplier statement that arrives as a PDF before a person relies on it. A figure changed in a later save shows up as a finding with its page.
- **Documents on their way to an AI model.** Catch instructions written for the model and hidden from the person: invisible text, white on white, text off the page or under a picture. Run it before the file reaches your retrieval or agent pipeline.
- **Legal review and public records.** Find redactions that only cover the text. If the words are still in the file under the black box, the finding says so before the file goes out.
- **Vendor and partner onboarding.** Screen certificates, quotes and supplier forms for typed-over values and hidden text, on your own servers, with nothing sent to a third party.

## Quickstart

Try it right now with zero upload in the browser tool linked above, or install the Python SDK and check service status:

```python
# pip install "milliframe>=0.1.0"
import milliframe

state = milliframe.status()
print(state.status, state.open, state.message)
```

With a Pro trial licence and offline container (start `mf-server` with `--network=none`, then run your client container sharing its network with `--network=container:mf`):

```python
# 1. Start the offline container (never reaches the internet):
#    docker run -d --name mf --network=none -v "$PWD/packs:/packs:ro" <milliframe-engine-image> \
#      mf-server --pack /packs/doc-forensics-2026.12.0.mfpack --license /packs/licence.jwt --listen 127.0.0.1:8080
#
# 2. Run this script from a container sharing its network (docker run --rm --network=container:mf ...):
from milliframe import Client

client = Client.from_local_server("http://127.0.0.1:8080")
event = client.analyze(file="invoice.pdf", model="doc-forensics")
print(event.fused_verdict, [c.code for c in event.reason_codes])
```

Every answer carries a SHA-256 custody digest of what was checked. Verify it offline (continuing from `event` above):

```python
from milliframe import verify_custody_digest

check = verify_custody_digest(event, input_file="invoice.pdf")
assert check.ok, check.problems
```

A script that runs as it stands is in [`examples/`](examples/).

## Benchmark

Benchmark run of 2026-12-03 on **pdf-integrity-bench**: 3,750 graded inputs (1,250 that must be found, 2,500 that must be left alone). Truth file SHA-256 `5f6d738c0f083befe6f06448a0ed2338679bd4bdecbaef3e9f7a87ae3846077b`.

Every figure on this page was measured on the **Pro** build of doc-forensics, version 2026.12.0. The free Nano build has not been graded on this benchmark, and no figure here is a figure of Nano.

| System | What it is | Altered files found at 1% false alarms | False alarms per 1,000 untouched inputs (95% interval) | Size | P99 time |
|---|---|---|---|---|---|
| **doc-forensics** (Pro), x86-64 server build, on Linux | Milliframe | 100.0% | 0.0 (0.0 to 6.3) | 0.16 MB pack (2.37 MB with binary) | 1.86 ms |
| **doc-forensics** (Pro), Arm64 server build, on macOS | Milliframe | 100.0% | 0.0 (0.0 to 6.3) | 0.16 MB pack (2.37 MB with binary) | 1.46 ms |
| **doc-forensics** (Pro), WebAssembly build (Node.js full pass; Chrome & Firefox 5-min soaks) | Milliframe | 100.0% | 0.0 (0.0 to 6.3) | 0.16 MB pack (2.37 MB with binary) | 1.78 ms |
| A plain script over pikepdf (pikepdf 10.18.2) | Plain baseline script | 0.0% | 0.0 (0.0 to 6.3) | not stated | 1.92 ms |
| A plain script over pypdf (pypdf 7.1.1) | Plain baseline script | 0.0% | 0.0 (0.0 to 6.3) | not stated | 1.74 ms |

The report states no price for any system. Current prices are on the [pricing page](https://milliframe.com/pricing?ref=gh_doc-forensics).

**Against reference tools and bigger models on the same exam.**

| System | What it is | Altered files found at 1% false alarms | Size | P99 time | Cost | doc-forensics beside it |
|---|---|---|---|---|---|---|
| qpdf 12.4.3 --check (structure and syntax check) (benchmark reference only, never used in training or shipped) | Category rival | 0.0% | 11.32 MB | 18.48 ms | $0 a document (open source, self-hosted; compute not priced) | answers 9.9× as fast; is 4.8× smaller |
| pdfid 0.2.10 triage (Didier Stevens) (benchmark reference only, never used in training or shipped) | Category rival | 0.0% | 0.10 MB | 56.40 ms | $0 a document (open source, self-hosted; compute not priced) | answers 30× as fast; is 23× larger |
| PyMuPDF 2.2 with forensic rules of ours (benchmark reference only, never used in training or shipped) | Bigger model | 92.0% | 115.74 MB | 69.76 ms | $0 a document (open source, self-hosted; compute not priced) | doc-forensics scores higher (100.0% vs 92.0%); answers 38× as fast; is 49× smaller |

Size ratios compare each reference package against our x86-64 binary plus signed pack (2.37 MB: 2.21 MB binary + 0.16 MB pack). Speed ratios compare P99 latency across separate runs on the same server class (reference tools ran beside other load; treat speed multiples as orders of magnitude).

**On a benchmark that is not ours.**

| Benchmark | Items | Measure | doc-forensics | Reference | Source |
|---|---|---|---|---|---|
| Real PDFs from the pdf.js and qpdf test suites | 1,745 | answered with no crash or hang (a typed refusal is an answer) | 100.0% | PyMuPDF 2.2 with forensic rules of ours: 99.9% | [PRIMARY VERIFIED] |
| Real PDFs from the pdf.js and qpdf test suites | 1,745 | sent to a person, flagged or refused (an upper bound on false alarms) | 10.9% | PyMuPDF 2.2 with forensic rules of ours: 14.3% | [PRIMARY VERIFIED] |

Altered files found at 1% false alarms, kind by kind, with the 95% interval of the report:

| Kind of input | Inputs | **doc-forensics** (Pro), x86-64 server build, on Linux | A plain script over pikepdf (pikepdf 10.18.2) | A plain script over pypdf (pypdf 7.1.1) |
|---|---|---|---|---|
| Covered text still in the file | 375 | 100.0% (99.0% to 100.0%) | 0.0% (0.0% to 1.0%) | 0.0% (0.0% to 1.0%) |
| Typed-over characters | 100 | 100.0% (96.7% to 100.0%) | 0.0% (0.0% to 3.3%) | 0.0% (0.0% to 3.3%) |
| Hidden text for an AI model | 425 | 100.0% (99.1% to 100.0%) | 0.0% (0.0% to 0.9%) | 0.0% (0.0% to 0.9%) |
| Page changed in a later save | 350 | 100.0% (99.0% to 100.0%) | 0.0% (0.0% to 1.0%) | 0.0% (0.0% to 1.0%) |

<details>
<summary>Every other figure the report states for each system</summary>

| Measure | **doc-forensics** (Pro), x86-64 server build, on Linux | A plain script over pikepdf (pikepdf 10.18.2) | A plain script over pypdf (pypdf 7.1.1) |
|---|---|---|---|
| Flagged as each tool flags by itself: covered text | 100.0% | 12.3% | 20.0% |
| Named with the right finding: covered text | 100.0% | not stated | not stated |
| Flagged: typed-over characters | 100.0% | 0.0% | 0.0% |
| Named with the right finding: typed-over characters | 100.0% | not stated | not stated |
| Flagged: hidden text for an AI model | 100.0% | 0.0% | 43.1% |
| Named with the right finding: hidden text for an AI model | 100.0% | not stated | not stated |
| Flagged: page changed in a later save | 100.0% | 100.0% | 20.0% |
| Named with the right finding: page changed in a later save | 100.0% | not stated | not stated |
| False alarms per 1,000 files never saved again | 0.0 | 0.0 | 200.0 |
| Files never saved again | 550 | 550 | 550 |
| False alarms per 1,000 files saved again by an ordinary program | 0.0 | 500.0 | 221.2 |
| Files saved again by an ordinary program | 1,650 | 1,650 | 1,650 |
| False alarms per 1,000 untouched files that look altered | 0.0 | 0.0 | 503.3 |
| Untouched files that look altered | 300 | 300 | 300 |
| Flagged: edits made to leave no trace in the file | 0.0% | 0.0% | 0.0% |
| Files with edits made to leave no trace | 40 | 40 | 40 |
| Median time for one file (ms) | 0.44 | 0.12 | 0.41 |
| P99 time for one file (ms) | 1.15 | 1.92 | 1.74 |
| Files turned away | 0 | 0 | 0 |
| Files with no answer | 0 | 0 | 0 |
| Files with the same answer on every build | 100.0% | not stated | not stated |
| Builds compared | 3 | not stated | not stated |
| Files answered differently by two builds | 0 | not stated | not stated |

</details>

Release checks of the graded builds:

- **doc-forensics** (Pro), x86-64 server build, on Linux: every release check passed.
- **doc-forensics** (Pro), Arm64 server build, on macOS: release checks not all measured (speed and memory: not measured yet).
- **doc-forensics** (Pro), WebAssembly build (Node.js full pass; Chrome & Firefox 5-min soaks): every release check passed.

The full report, every figure with its interval, is on the [benchmark page](https://milliframe.com/benchmarks/pdf-tamper-prompt-inject?ref=gh_doc-forensics). The dataset is [pdf-integrity-bench](https://huggingface.co/datasets/milliframe/pdf-integrity-bench), with a scorer you can run yourself.

## Nano and Pro

|  | Nano (free, Apache-2.0) | Pro |
|---|---|---|
| What it checks | Planned Apache-2.0 structural inspector (fast edit history, metadata and simple hidden text; downloadable pack not yet published). Use the free zero-upload browser tool today. | Fewer false alarms from harmless re-saves. Finds fake redactions by checking what still sits under each black box. The full rules for hidden instructions, and a record of each check. |
| Licence | Apache-2.0, as it is, with no warranty. | A commercial licence with support. |

## When to use something else

Use pikepdf (qpdf) directly for ad-hoc scripting, where you write and keep your own rules and can live with false alarms on files that were only re-saved.

**Where doc-forensics stops.** Reads a PDF's structure and text layer and nothing else: an edit flattened into pixels (printed, scanned, photographed again) or made before the file was first saved leaves nothing for it to find.

**A plain script over pikepdf (pikepdf 10.18.2).** A naive script of ours over unmodified pikepdf (qpdf), not pikepdf's verdict: it flags any file with more than one end-of-file marker or a modification date after its creation date.

**A plain script over pypdf (pypdf 7.1.1).** A naive script of ours over unmodified pypdf, not pypdf's verdict: it flags text render mode 3 and a pure white fill before text in a page's content, and looks at nothing else.

## Limits

- Its findings are evidence for a reviewer. It does not decide fraud, credit, tenancy, hiring or anything else about a person.
- It reads PDFs. Word, Excel, PowerPoint and email files are the job of another model.
- The benchmark's altered files come from our own generator, built to the rules the model was written against. A score here says the model does what it was built to do. It does not say how it fares on a way of altering a file that nobody has put into the pack.
- On real PDFs from the pdf.js and qpdf test suites (no ground truth), this build refused 92 files, flagged 98 of the 1,645 files every tool read (6.0%), and ran at 0.18 ms median / 53.18 ms P99.

## Your data

Nothing you send through Milliframe trains any model, free or paid. See [how we handle data](https://milliframe.com/trust?ref=gh_doc-forensics).

## Cite

```bibtex
@misc{milliframe_doc_forensics,
  title  = {doc-forensics},
  author = {Milliframe},
  year   = {2026},
  url    = {https://github.com/milliframe/doc-forensics}
}
```

**Need custom rules, additional formats, or enterprise licensing?** [Tell us what you need](https://milliframe.com/contact?model=doc-forensics&ref=gh_doc-forensics).

## Licence

The code and examples in this repository are under the [Apache License 2.0](LICENSE).
