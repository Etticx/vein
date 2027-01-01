<div align="center">

# vein

**Find the right paragraph, not just the right file.**

vein is a document search engine written from scratch in [Blood](https://github.com/anomalyco/blood), a brand-new systems language. It's being built to run on your own machine, with no cloud and no search library underneath.

[See it](#see-it) · [How it works](#how-it-works) · [Progress](#progress) · [Quick start](#quick-start) · [Under the hood](#under-the-hood)

<img src="docs/images/tokens.svg" width="820" alt="The text 'Late payment, fee!' splitting into three words: late, payment and fee">

</div>

> **Early days.** The tokenizer is written and search comes next. [Progress](#progress) shows exactly what exists today.

## See it

Every search engine starts by turning messy text into clean words. That part is here now:

```
$ blood run
late | payment | fee
```

This is where v1 is heading:

```
vein index ./docs
vein query "late payment"
```

Point it at a folder of `.txt` files, ask for something, and get the five best passages with their filename, score and a snippet.

## How it works

1. **Split the text into words.** Lowercase everything and drop the punctuation, so `Late payment, fee!` and `late payment fee` match.
2. **Cut documents into passages.** Overlapping chunks of about 200 words, so a result points to a paragraph instead of a whole file.
3. **Build an index.** For each word, store which passages contain it and how often.
4. **Rank with BM25.** Rare words count for more and long passages don't win just by being long. It's the classic ranking method behind engines like Elasticsearch.

Step 1 is written. Steps 2 to 4 are the rest of v1.

## Progress

| Version | What it adds | Status |
|---|---|---|
| **v0.1** | Keyword search with BM25, all in Blood | In progress |
| **v0.2** | Vector search, to match by meaning | Planned |
| **v0.3** | Hybrid search, combining both scores | Planned |

On the way to v0.1:

- [x] Tokenizer
- [ ] Chunker
- [ ] Index
- [ ] BM25 ranking
- [ ] Reading folders of `.txt` files
- [ ] Saving and loading the index
- [ ] `index` and `query` commands
- [ ] Benchmarks

## Quick start

You need Linux, macOS on Apple Silicon, or Windows with [WSL](https://learn.microsoft.com/windows/wsl/install), plus [Git](https://git-scm.com/downloads) and Clang 16 or newer.

**1. Install Blood.**

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh && sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
```

**2. Get the code and run it.**

```sh
git clone https://github.com/Etticx/vein.git
cd vein
blood test
blood run
```

> Blood is pre-alpha and changes often, so a newer release may break the build. If it does, please [open an issue](https://github.com/Etticx/vein/issues).

## Under the hood

| File | What it does |
|---|---|
| `tokenizer.blood` | Splits text into lowercase words, including accented letters |
| `tokenizer_tests.blood` | Covers punctuation, numbers, line breaks, curly quotes and empty text |
| `main.blood` | Runs the small demo above |

**Why Blood?** It compiles to native code and manages memory without a garbage collector, which suits a search engine. It's also new enough that there's little to copy from, so each piece has to be understood before it's written.

## About

A side project by Alif Asyraf, Intelligent Systems Engineering student at Universiti Teknologi MARA, built to learn how search works underneath.

vein is a learning project and isn't ready for real use yet.
