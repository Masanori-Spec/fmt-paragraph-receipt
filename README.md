# FmtParagraphReceipt 1.0

[配布ZIPをダウンロード](./FmtParagraphReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Review paragraph reflow policy changes around GNU fmt. A preserved word sequence is not enough if input lines were meaningful, indentation defined a paragraph, or sentence spacing changed. Declare the observations that must survive, test explicitly permitted choices and produce a minimum-edit receipt with actual GNU text and word-origin evidence.

日本語（配布ZIP内: README.ja.md） · Evidence and validation（配布ZIP内: VALIDATION.md） · [MIT](LICENSE)

## Try offline

Existing trusted GNU fmt **9.7**, LC_ALL=C and locale charmap ANSI_X3.4-1968, Python 3.10+ intended (3.12.16 verified). No installations, network, accounts, fees, shell, arbitrary flags or native file operands; fabricated small printable ASCII/LF snapshots via stdin only. Other runtimes held.

    python3 -B fmt_paragraph.py plan examples/01-join-lines-versus-split.json --out receipt.json --export replay
    python3 -B fmt_paragraph.py check examples/01-join-lines-versus-split.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir actual-fmt > actual.json
    cmp actual.json replay/trace.json
    cmp actual-fmt/Main.txt replay/Main.txt

Fresh output paths only. In the first example plain mode joins three input lines a b / c d / e f into one line, whereas split-only keeps three physical boundaries. Exactly one permitted edit restores old bytes. If only the word list is locked the changed candidate can remain. More synthetic examples in examples/index.json and walkthrough/.

## Bounded model and actual GNU semantics

- Printable ASCII and LF only, space-based indent and word separation. No maps to Unicode display width, tabs, prefixes, or arbitrary fmt options.
- Plain mode: successive nonblank lines with same indentation form a modeled paragraph. A different indent or blank line starts a new paragraph. Split-only never combines physical input lines, though it may introduce more line breaks.
- Crown groups a first line and available nonblank second line even when their indentation differs; continuation matches second-line indentation until it changes. Tagged is similar except a following line with the same first indentation starts its own paragraph. For a **tagged singleton**, continuation indentation can depend on native history (e.g. a single unindented long line can use three-space continuations; another paragraph can use prior indentation). The model intentionally leaves that particular expected indent null, records actual continuation indent and allows it to be locked. It still checks first-line indentation, paragraph membership, word order, width, spacing and blank placement. This is a conservative structural audit, not an emulator of every internal fmt indent heuristic.
- The width is maximum intended line length; goal optionally controls native choice of line breaks. Word tokens stay indivisible. A single word including its indent may exceed width; multiword overflow is held. Goal/width differences can change native break choice without changing the paragraph or words. The model does **not** reproduce GNU's optimal line-breaking cost algorithm; it certifies the actual selected breaks against the modeled paragraph, width and spacing constraints.
- In each output line original internal gaps are preserved when uniform=false and both words were on the same original input line. Joined physical lines get one or two spaces according to sentence boundary. Uniform mode normalizes to one space between words, two at sentence boundaries. Modeled sentence boundary is .?! followed by input EOL or ≥2 spaces, ignoring terminal closing quotes, apostrophe, parenthesis and square bracket. GNU 9.7/C examples x.] then spaces → two; x.} → one. Words and gaps are tested, not semantic NLP sentence detection.
- Blank/space-only physical rows produce empty LF rows in tested scope, in corresponding positions relative to words. Input with a nonempty or space-only final row lacking LF gets output LF; empty input emits nothing. Trailing spaces on formatted lines are removed.
- Actual native words must match the input word sequence byte-for-byte, in order, without splitting even identical adjacent words (ordinal identity). Output rows must respect modeled paragraph membership and blank positions, indent constraints where specified, width and gap rules. Any inconsistency explicitly holds; actual raw bytes/diagnostic are evidence only. Native exact output is used for comparison and replay; no prediction claimed for its internal optimization.

## Contract

Exactly version, steps, fixtures, views:

    {
      "version":1,
      "steps":[{
        "old":{"source":"A","width":12,"goal":null,"mode":"plain","uniform":false,"locale":"C"},
        "choices":[
          {"source":"A","width":12,"goal":null,"mode":"split","uniform":false,"locale":"C"},
          {"source":"A","width":12,"goal":null,"mode":"plain","uniform":false,"locale":"C"}
        ]
      }],
      "fixtures":{"Main":{"streams":{"A":"6120620a6320640a6520660a","B":"","C":"","S":"","O":""},"probes":["0a","20"]}},
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
    }

Integer version1; steps1–48 each old/choices1–5 distinct allowed; choice0 initial candidate, old not auto-allowed. Fixtures1–6 exact streams/probes, A/B/C/S/O all even lowercase hex, each ≤128 bytes, initial total≤512. Decoded bytes LF or printable ASCII 0x20–7e; TAB/CR/control/UTF-8 excluded. Probes0–16 distinct nonempty lowercase hex1–8 bytes. IDs ASCII letter then up to31 ASCII alphanumeric/underscore/hyphen. UTF-8 JSON6,000,000 bytes, unknown/duplicate keys, wrong types and nonfinite constants rejected.

Policy exactly six keys: source A/B/C/S/O; width integer1–128; goal null (native default) or integer1–width; mode plain/crown/tagged/split (one only); uniform Boolean; locale C. Fixed safe fmt options. All fixture slots remain fixed (including O); each step independent, stage0 empty baseline. No prior output chaining, prefix, arbitrary sections or file operations. Per-stage native stdout cap4,096 bytes, no truncation.

## Observations and provenance

state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count/parts/words/word_spans/paragraph_words/paragraph_count/line_words/line_ends/indents/line_widths/blank_positions/gap_profile/join_count/split_count/overwidth_count/word_count/diagnostic/unsafe_hex.

Parts: input slot/raw hex, input_lines (index, span including actual LF, indent, word IDs, raw_hex without LF, lf flag), word_origins (IDs, text, line, exact byte spans), modeled paragraphs with source lines, word IDs, first and continuation indent, word_paragraphs, input_blanks. Successful result additionally provides actual output_lines and output_blanks, word_mapping (input/output spans, line IDs and text), words, word_spans, modeled paragraph membership, actual line membership and widths/indent/gap sizes, blank positions. All indices zero-based and spans half-open. line_ends are last word IDs of nonblank output rows; blank_positions are count of preceding word tokens (duplicates when blank rows consecutive). gap_profile is [left ordinal,right ordinal,space count] for adjacent words on the same actual output line. join_count counts original nonblank line-end ordinals missing from output line ends; split_count counts output line-end ordinals not in original line ends; overwidth_count counts overwidth single-word lines. Width includes ASCII spaces and excludes LF. For a model/native mismatch parts contain only modeled input facts, raw observed bytes in mismatch.actual_hex, no certified assignments. These are independently checked associations, not internal GNU instrumentation.

1–60 unique views, at least one hard; id,fixture,stage,metric,target (+probe for count). old preserves reference, candidate preserves initial candidate, soft ranks only. Exact equality including order. Use words for text identity, paragraph_words for modeled paragraph membership, line_words/line_ends for actual line placement, indents/gap_profile for formatting constraints, parts for full provenance. Different source positions can produce equal words or output. Count metric nonoverlapping byte probes.

## Minimal repair and fail-closed replay

Reference and candidate checked first. Model/native inconsistency or unsupported runtime ⇒ hold_native (even if another choice might pass), reference/current scope limit ⇒ hold_reference_limit. Invalid inputs rejected by strict contract. Other scope options excluded. Search by increasing edited-site count, complete entire first feasible depth, then minimize # changed observations from initial candidate, then lexicographic choice vector. --cap1–10,000 includes initial candidate; old not counted. Incomplete depth hold_cap, all infeasible hold_infeasible. Four-second per-native timeout; no overall runtime guarantee.

Exit0 match/repair, 3 hold, 2 invalid contract/I/O/check/receipt bound. Receipt includes canonical contract SHA256, runtime, both reference/candidate evidence and selected policies only on success. check regenerates entire receipt including holds (not a signature). Success exports standalone replay.py, recipe/trace/observations JSON and final-stage raw .txt per fixture; intermediate output retained in trace. Standalone invokes actual GNU, recreates validation trace and suppresses all .txt if any stage held. Fresh paths only. Raw input/output included, synthetic data only.

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

No other formats/locales, prefix mode, Unicode/terminal width, unrestricted text processing, large files, model optimization/portability, security or market claims. See VALIDATION.md.

Copyright: FmtParagraphReceipt contributors. MIT planner/replay scaffold adapted through TsortTieReceipt, SeqEndpointReceipt, DumpRowReceipt, BaseFrameReceipt, JoinFieldReceipt, WordShapeReceipt, NumfmtScaleReceipt, UniqRunReceipt, TabStopReceipt, FoldColumnReceipt, TacBoundaryReceipt and TailWindowReceipt; notices retained.
