# autogrouper

Automatic prefix-based grouping of string collections. No delimiter. No schema. No external dependencies. Pure Python 3.6+.

[![PyPI version](https://badge.fury.io/py/autogrouper.svg)](https://pypi.org/project/autogrouper/)
[![License: AGPL v3 or later](https://img.shields.io/badge/License-AGPL_v3_or_later-blue.svg)](https://github.com/rajat-kumar-mondal/autogrouper/blob/main/LICENSE)
[![Python 3.6+](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)
[![Tests](https://github.com/rajat-kumar-mondal/autogrouper/actions/workflows/tests.yml/badge.svg)](https://github.com/rajat-kumar-mondal/autogrouper/actions/workflows/tests.yml)

What changed in each version is listed in the [changelog](https://github.com/rajat-kumar-mondal/autogrouper/blob/main/CHANGELOG.md).

---

## The story

While I worked with large collections of ontology terms and semantic web URIs, I had a simple need: group these strings by their shared prefix. The strings looked like `http://www.w3.org/1999/02/22-rdf-syntax-ns#type`, `http://www.w3.org/2002/07/owl#Class`, `http://purl.obolibrary.org/obo/GO_0001234`, `http://purl.obolibrary.org/obo/RO_0000001`. Hundreds of them, from different namespaces, mixed together in a flat list.

My question was: does a tool exist that can do this automatically, without being told what the delimiter is, without a predefined schema, without any prior knowledge of the data?

I searched Python libraries, bioinformatics tools and string utilities, and found no maintained library that does this. The libraries I found needed a delimiter, a regex pattern or a list of known prefixes.

The task is older than this package. Answers and scripts that find prefixes without a delimiter have been public since 2011, and for URIs the `curies` package has a `discover` function that cuts each URI at a delimiter. The rule that `autogrouper` uses is my own, and I did not find it described elsewhere. The package also offers the task in one tested library.

So I built `autogrouper`.

---

## What it does

Given a flat list of strings, `autogrouper` automatically finds the shared prefix between strings and groups them under it. You do not need to know the prefix, its length, its delimiter, or how many groups exist. The algorithm discovers all of that from the data.

```python
from autogrouper import AutoPrefixGrouper

strings = [
    "user_id", "user_name", "user_email",
    "order_id", "order_date", "order_total",
    "product_id", "product_name",
]

AutoPrefixGrouper().fit(strings).get_groups()

# {
#     "order_":   ["order_date", "order_id", "order_total"],
#     "product_": ["product_id", "product_name"],
#     "user_":    ["user_email", "user_id", "user_name"],
# }
```

---

## Installation

```bash
pip install autogrouper
```

Requires Python 3.6 or later. No external dependencies.

---

## Basic usage

```python
from autogrouper import AutoPrefixGrouper

g = AutoPrefixGrouper()
g.fit(["rdf:type", "rdf:label", "owl:Class", "owl:ObjectProperty"])
g.get_groups()
# {"owl:": ["owl:Class", "owl:ObjectProperty"], "rdf:": ["rdf:label", "rdf:type"]}
```

`fit()` stores the result inside the object. All other methods read from that stored result. Call `fit()` once before anything else.

### Method chaining

`fit()` returns `self`, so you can chain:

```python
groups = AutoPrefixGrouper().fit(strings).get_groups()
```

---

## Understanding the output

The key in each group is the **longest common character-level prefix** shared by the strings in that group. It is not based on any delimiter.

```python
AutoPrefixGrouper().fit(["GO:0001234", "GO:0005678"]).get_groups()
# {"GO:000": ["GO:0001234", "GO:0005678"]}
```

The algorithm found `GO:000` because that is the longest prefix shared by both strings, not `GO:`. Use `prefix_depth` and `position_index` if you want to control where the prefix stops.

The last string left over in a block of strings with the same first character receives its own key:

```python
AutoPrefixGrouper().fit(["rdf:type", "rdf:label", "owl:Class"]).get_groups()
# {"owl:Class": ["owl:Class"], "rdf:": ["rdf:label", "rdf:type"]}
```

`owl:Class` has no neighbour that starts with `owl:`, so it becomes its own key. This can also happen to a string that shares a short prefix with a group formed earlier: `["abc", "abd", "axy"]` gives `ab` for the first two and `axy` alone.

### Showing what follows the prefix

Pass `display_group_datatype=True` to `get_groups()` and each key ends with a placeholder for what follows the prefix in that group. The printed result ends with a legend of the placeholders it used.

```python
g = AutoPrefixGrouper().fit(
    ["https://a.org/disease/DOID:10", "https://a.org/disease/DOID:20",
     "http://b.org/ggdonto#CON0001", "http://b.org/ggdonto#CON0002"],
    prefix_depth=["#", ":", "/"],
)
print(g.get_groups(display_group_datatype=True))
# {'http://b.org/ggdonto#{an}': [...], 'https://a.org/disease/DOID:{n}': [...]}
#
# Legend:
#   {n} = digits only
#   {an} = letters and digits
```

`{n}` is digits only, `{a}` is letters only, `{an}` is letters and digits, and `{x}` is anything else (ASCII only). A group with nothing after its prefix gets no placeholder. These are simple character class labels, as data profiling tools such as FlashProfile and XSystem produce in more detail. The default is `False`. It also works with `count=True` and `strip_prefix=True`.

---

## What to expect, and what not

The grouping is a simple, fast rule. It gives a first look at a list. It is not a canonical clustering.

**The order of the list can change the result.** Strings with the same first character and the same length keep their input order, and the first two decide the prefix.

```python
AutoPrefixGrouper().fit(["abc", "abd", "axy"]).get_groups()
# {"ab": ["abc", "abd"], "axy": ["axy"]}

AutoPrefixGrouper().fit(["axy", "abc", "abd"]).get_groups()
# {"a": ["axy", "abc", "abd"]}
```

**One short string can take a whole block.** `["user_id", "user_name", "user_email", "u"]` gives one group, `u`.

**Numbered identifiers in order split by their last digits.** 1,000 URIs from `GO_0000001` to `GO_0001000` give 101 groups. The same URIs in random order give a few. With `prefix_depth="/"` they give one group, as expected.

**For URI namespaces, use `prefix_depth`.** Without it, a mixed list of URIs often gives one group keyed `http://`, because all URIs start alike. The next section shows how.

---

## Controlling prefix depth

Sometimes the algorithm finds a prefix that is longer than you want. For example:

```python
uris = [
    "http://semanticscience.org/resource/SIO_000001",
    "http://semanticscience.org/resource/SIO_000255",
    "http://semanticscience.org/resource/SIO_000772",
]

AutoPrefixGrouper().fit(uris).get_groups()
# {"http://semanticscience.org/resource/SIO_000": [...]}
```

You may want the prefix to stop at `http://semanticscience.org/resource/` instead. Use `prefix_depth` and `position_index` on `fit()`.

### Step 1: inspect the string

Use `inspect_prefix()` on a representative string to see what each `position_index` value produces:

```python
g = AutoPrefixGrouper()
g.inspect_prefix("http://semanticscience.org/resource/SIO_000001", "/")

# position_index=1 : "http:/"
# position_index=2 : "http://"
# position_index=3 : "http://semanticscience.org/"
# position_index=4 : "http://semanticscience.org/resource/"
# position_index=5 : "http://semanticscience.org/resource/SIO_000001"
```

`inspect_prefix()` does not require `fit()` to have been called first.

### Step 2: preview the result

Use `preview_fit()` to see what `fit()` would produce before committing:

```python
g.preview_fit(uris, prefix_depth="/", position_index=4)
# {"http://semanticscience.org/resource/": [...]}
```

`preview_fit()` does not change the fitted state of the object.

### Step 3: fit with the chosen depth

```python
g.fit(uris, prefix_depth="/", position_index=4)
g.get_groups()
# {"http://semanticscience.org/resource/": [
#     "http://semanticscience.org/resource/SIO_000001",
#     "http://semanticscience.org/resource/SIO_000255",
#     "http://semanticscience.org/resource/SIO_000772",
# ]}
```

`position_index=-1` (the default) trims at the last occurrence of the delimiter within the discovered prefix.

### When groups collapse after trimming

If two separate groups trim to the same prefix, they stay together as one group by default:

```python
strings = [
    "http://purl.obolibrary.org/obo/GO_0000001",
    "http://purl.obolibrary.org/obo/GO_0000002",
    "http://purl.obolibrary.org/obo/RO_0000001",
    "http://purl.obolibrary.org/obo/RO_0000002",
]

AutoPrefixGrouper().fit(strings, prefix_depth="/", position_index=4).get_groups()
# {"http://purl.obolibrary.org/obo/": [all four strings]}
```

If the groups are different namespaces that should stay apart, pass `resplit=True`. `autogrouper` then re-runs the algorithm on the combined members to restore the distinction:

```python
AutoPrefixGrouper().fit(strings, prefix_depth="/", position_index=4, resplit=True).get_groups()
# {
#     "http://purl.obolibrary.org/obo/GO_000000": ["...GO_0000001", "...GO_0000002"],
#     "http://purl.obolibrary.org/obo/RO_000000": ["...RO_0000001", "...RO_0000002"],
# }
```

Both groups were originally trimmed to `http://purl.obolibrary.org/obo/`, and with `resplit=True` the algorithm detects that they can be split further and does so.

### Multiple delimiters

`prefix_depth` and `position_index` both accept a list when your data contains strings that use different delimiters.

```python
mixed = [
    "http://www.w3.org/2002/07/owl#Class",
    "http://www.w3.org/2002/07/owl#ObjectProperty",
    "http://purl.obolibrary.org/obo/GO_0001234",
    "http://purl.obolibrary.org/obo/GO_0005678",
]

g.fit(mixed, prefix_depth=["#", "/"], position_index=[-1, 5])
```

Delimiters are tried in the order you supply. For each string, the first delimiter found in that string wins. The string is cut once at the paired `position_index`. If none of the delimiters appear in a string, the raw algorithm prefix is kept.

The first string contains `#`, so it is cut at the last `#`. The third string contains no `#`, so `/` is tried next and it is cut at the fifth `/`.

**Single index for all delimiters**

If every delimiter should use the same `position_index`, pass a single int:

```python
g.fit(mixed, prefix_depth=["#", "/"], position_index=-1)
```

**Per-delimiter indices**

When each delimiter needs a different cut point, pass a list of the same length as `prefix_depth`:

```python
g.fit(data, prefix_depth=["#", "/", "@"], position_index=[4, 5, 1])
# "#" cuts at 4th occurrence, "/" at 5th, "@" at 1st
```

**Colons in URLs (`skip_scheme_colon`)**

Every URL contains a colon in its scheme (`http://`). By default that colon is not treated as a delimiter and is not counted by `position_index` (`skip_scheme_colon=True`), so a list such as `["#", ":", "/"]` works the way it reads: `#` first, then a colon in the identifier, then `/`.

```python
data = [
    "http://glycosmos.org/disease/DOID:0001816",       # has a colon in the identifier
    "http://glycosmos.org/glycogene/10",                # no colon after the scheme
    "http://jcggdb.jp/rdf/diseases/ggdonto#CON0001",    # has a hash
]
g.fit(data, prefix_depth=["#", ":", "/"], position_index=-1).get_groups(count=True)
# {'http://glycosmos.org/glycogene/': 1,
#  'http://glycosmos.org/disease/DOID:': 1,
#  'http://jcggdb.jp/rdf/diseases/ggdonto#': 1}
```

The list can hold any number of delimiters and each string uses the first one it contains.

Pass `skip_scheme_colon=False` if you want every colon to count, including the one in `http:`. A `":"` placed before `"/"` then cuts any URL without another colon down to `http:`, as in versions before 0.2.4:

```python
g.fit(data, prefix_depth=["#", ":", "/"], position_index=-1, skip_scheme_colon=False)
```

`inspect_prefix()` and `preview_fit()` accept the same argument, so use the same value in all three and the numbers match.

**The cut is the final grouping (`resplit=False`, the default)**

Each string is cut once and that cut is the group. Identifiers that start with different letters, such as UniProt accessions, stay under one prefix:

```python
uris = [
    "http://glycosmos.org/glycoprotein/A0A076FRG6",
    "http://glycosmos.org/glycoprotein/Q9Y2A7",
    "http://glycosmos.org/glycogene/1000",
]
g.fit(uris, prefix_depth=["#", "/"], position_index=-1).get_groups(count=True)
# {'http://glycosmos.org/glycogene/': 1, 'http://glycosmos.org/glycoprotein/': 2}
```

**Splitting merged groups again (`resplit=True`)**

Pass `resplit=True` when different namespaces share the same cut and should stay apart. A group that was merged from several raw prefixes is then split again if the characters right after the cut differ. For example `.../obo/GO_...` and `.../obo/RO_...` are both cut at `.../obo/`:

```python
obo = [
    "http://purl.obolibrary.org/obo/GO_0000001",
    "http://purl.obolibrary.org/obo/GO_0000002",
    "http://purl.obolibrary.org/obo/RO_0000001",
    "http://purl.obolibrary.org/obo/RO_0000002",
]
g.fit(obo, prefix_depth="/", position_index=-1, resplit=True).get_groups(count=True)
# two groups, one for GO_ and one for RO_
```

Before version 0.2.3 this re-split always ran. `resplit` has no effect when `prefix_depth` is not set, and `preview_fit()` accepts it too.

---

## Recursive grouping

`get_groups_recursive()` applies the algorithm inside each group repeatedly until no further sub-grouping is possible.

```python
strings = ["hasGlycan", "hasGlycanBinding", "hasX", "hasY", "abc"]
g = AutoPrefixGrouper().fit(strings)
```

The top-level result groups everything starting with `has` together:

```python
g.get_groups()
# {"abc": ["abc"], "has": ["hasGlycan", "hasGlycanBinding", "hasX", "hasY"]}
```

`get_groups_recursive()` goes deeper and finds `hasGlycan` inside the `has` group:

```python
g.get_groups_recursive(mode="flat", singletons=False)
# {
#     "abc":       ["abc"],
#     "has":       ["hasGlycan", "hasGlycanBinding", "hasX", "hasY"],
#     "hasGlycan": ["hasGlycan", "hasGlycanBinding"],
# }
```

### mode parameter

`mode="flat"` (default) merges all levels into one dict. Coarser and finer prefixes appear as separate keys side by side.

`mode="nested"` keeps the hierarchy. Each group that could be sub-grouped becomes a nested dict:

```python
g.get_groups_recursive(mode="nested", singletons=False)
# {
#     "abc": ["abc"],
#     "has": {"hasGlycan": ["hasGlycan", "hasGlycanBinding"]},
# }
```

### singletons parameter

`singletons=True` (default) includes sub-prefix keys that cover only one string:

```python
g.get_groups_recursive(mode="flat", singletons=True)
# {
#     "abc":       ["abc"],
#     "has":       ["hasGlycan", "hasGlycanBinding", "hasX", "hasY"],
#     "hasGlycan": ["hasGlycan", "hasGlycanBinding"],
#     "hasX":      ["hasX"],
#     "hasY":      ["hasY"],
# }
```

`singletons=False` omits them, showing only groups with two or more members.

---

## Lookup methods

```python
g = AutoPrefixGrouper().fit(["rdf:type", "rdf:label", "owl:Class", "owl:ObjectProperty"])

g.get_prefix_for("rdf:type")       # "rdf:"
g.get_prefix_for("unknown")        # None
g.get_prefixes()                   # ["owl:", "rdf:"]
g.get_strings_for("owl:")          # ["owl:Class", "owl:ObjectProperty"]
g.summary()                        # {"owl:": 2, "rdf:": 2}
```

---

## Python operators

```python
len(g)        # number of discovered groups
"rdf:" in g   # True if that prefix key exists
```

Iteration yields `(prefix, members)` pairs:

```python
for prefix, members in g:
    print(prefix, members)
```

`repr()` shows the fitted state:

```python
repr(g)
# "AutoPrefixGrouper(fitted=True, n_strings=4, n_groups=2)"
```

---

## Export

Serialise the fitted groups to a string for downstream use.

```python
g = AutoPrefixGrouper().fit(["rdf:type", "rdf:label", "owl:Class", "owl:ObjectProperty"])
```

**JSON** (default):

```python
print(g.export("json"))
# {
#   "owl:": ["owl:Class", "owl:ObjectProperty"],
#   "rdf:": ["rdf:label", "rdf:type"]
# }
```

**CSV**:

```python
print(g.export("csv"))
# prefix,string
# owl:,owl:Class
# owl:,owl:ObjectProperty
# rdf:,rdf:label
# rdf:,rdf:type
```

**TSV**:

```python
print(g.export("tsv"))
# prefix	string
# owl:	owl:Class
# ...
```

**Markdown**:

```python
print(g.export("markdown"))
# | prefix | string |
# | --- | --- |
# | owl: | owl:Class |
# ...
```

Format names are case-insensitive. `export()` with no argument defaults to JSON.

To write to a file:

```python
with open("groups.json", "w") as f:
    f.write(g.export("json"))
```

---

## Non-string inputs

If the list contains integers, floats, or a mix of types, `autogrouper` converts everything to string and prints a warning:

```python
AutoPrefixGrouper().fit([1, 2, 10, 11, 100])
# [autogrouper] Warning: multiple or non-string types detected: int.
# All values converted to string for processing.
```

An empty list raises `ValueError`. Duplicate strings are preserved.

---

## Where can you use this?

`autogrouper` is useful whenever you have a flat list of strings that carry hidden structure in their prefixes and you want to surface that structure without writing custom parsing code.

**Semantic web and ontologies:**
A SPARQL query returns a flat list of URIs like `http://www.w3.org/1999/02/22-rdf-syntax-ns#type`, `http://www.w3.org/2002/07/owl#Class`, `http://purl.obolibrary.org/obo/GO_0001234`, and `http://purl.obolibrary.org/obo/RO_0000001` all in the same column. The same situation arises with structured web URLs such as `https://www.alliancegenome.org/disease/DOID:9976`, `https://www.alliancegenome.org/disease/DOID:999`, and `https://www.alliancegenome.org/disease/DOID:9993`. `autogrouper` groups both kinds by their shared prefix without a hardcoded prefix list.

**Bioinformatics identifiers:**
Accession numbers, gene IDs, protein IDs, and pathway identifiers from multiple databases land in the same column. `autogrouper` separates them by their natural prefix pattern (`ENSG`, `hsa-mir`, `UniRef50_`, `IPR`) without you knowing those patterns in advance. Registry tools such as Bioregistry separate known prefixes. `autogrouper` needs no registry, so it also works on prefixes that no registry lists.

**Log analysis:**
Cloud service logs, S3 keys, or application log lines share structural prefixes like `prod/api/`, `prod/db/`, `staging/api/`. `autogrouper` groups them so you can analyse each subsystem separately. For free text log lines, a log parser such as Drain is the standard tool. `autogrouper` suits keys and paths.

**API and schema exploration:**
You receive a JSON response or a database schema you have never seen before. Field names like `user_id`, `user_name`, `order_id`, `order_total` carry their own grouping. `autogrouper` surfaces it in one line.

**File system analysis:**
A list of file paths from an unfamiliar directory tree. `autogrouper` groups them by shared path prefix so you can see the structure before you decide what to do with the files.

**Configuration and environment variables:**
Environment variables like `DB_HOST`, `DB_PORT`, `DB_NAME`, `REDIS_HOST`, `REDIS_PORT` are easier to audit and validate when grouped by their natural prefix.

**Any flat list you did not design:**
If you received the list from a third-party API, a collaborator, or a legacy system and want to understand its structure quickly, `autogrouper` is the first tool to reach for.

---

## Full API reference

| Method | Requires fit | Description |
|---|---|---|
| `fit(strings, prefix_depth, position_index)` | No | Discover groups. `prefix_depth` and `position_index` each accept a single value or a list. Returns `self`. |
| `get_groups(strip_prefix, count, display_group_datatype)` | Yes | `dict[str, list[str]]` of all groups. `strip_prefix=True` removes the group key from the start of each member. `count=True` returns `dict[str, int]` with the member count per group. The two cannot be combined. `display_group_datatype=True` ends each key with a placeholder for what follows the prefix: `{n}` digits only, `{a}` letters only, `{an}` letters and digits, `{x}` anything else, and the printed result ends with a legend of the placeholders it used. Default `False`. |
| `get_groups_recursive(mode, singletons)` | Yes | Groups at every depth level. |
| `get_prefix_for(string)` | Yes | Prefix key for a string, or `None`. |
| `get_prefixes()` | Yes | Sorted list of all prefix keys. |
| `get_strings_for(prefix)` | Yes | All strings under a prefix. |
| `summary()` | Yes | `dict[str, int]` count per prefix. |
| `export(format)` | Yes | Serialise to `json`, `csv`, `tsv`, or `markdown`. |
| `inspect_prefix(string, delimiter)` | No | Print `position_index=N` values for a delimiter. |
| `preview_fit(strings, prefix_depth, position_index)` | No | Dry run without changing state. `prefix_depth` and `position_index` accept a list. |
| `len(g)` | Yes | Number of groups. |
| `prefix in g` | Yes | Check if a prefix key exists. |
| `for prefix, members in g` | Yes | Iterate over groups. |

---

## Algorithm

The algorithm works in two stages: sort, then scan.

![Algorithm diagram](https://raw.githubusercontent.com/rajat-kumar-mondal/autogrouper/main/docs/algorithm.png)

**Stage 1: sort**

The input list is sorted by this key:

```python
key = lambda x: (x[0] if x else "", len(x))
```

The first character groups strings from the same namespace together. The length criterion places the shortest string at the front of each block. This matters because the prefix extracted from a pair is bounded above by the shorter string.

For example, given `["hasSomething", "hasProteinBinding", "hasX", "hasY", "xyzCoord", "xyzValue", "abc"]`, the sorted order is:

```
abc               (first char 'a', length 3)
hasX              (first char 'h', length 4)
hasY              (first char 'h', length 4)
hasSomething      (first char 'h', length 12)
hasProteinBinding (first char 'h', length 17)
xyzCoord          (first char 'x', length 8)
xyzValue          (first char 'x', length 8)
```

**Stage 2: scan**

The algorithm maintains a pointer at position `i`. At each step:

1. Take the string at position `i` and the string at position `i + 1`.
2. Find the longest common character-level prefix of this pair.
3. Walk forward from `i + 2`, collecting every string that starts with that prefix.
4. All collected strings, including the original pair, form one group under that prefix.
5. Advance `i` to the first string not consumed in step 3. Repeat.

Consider `["hasSomething", "hasProteinBinding", "hasX", "hasY", "xyzCoord", "xyzValue", "abc"]`.

After sorting the list becomes `["abc", "hasX", "hasY", "hasSomething", "hasProteinBinding", "xyzCoord", "xyzValue"]`.

The scan then proceeds:

- `"abc"` has no neighbour sharing a prefix with it. It becomes a singleton group. Pointer advances to index 1.
- Pair 1 and 2: `"hasX"` and `"hasY"` share `"has"`. The scan walks forward and finds `"hasSomething"` and `"hasProteinBinding"` also start with `"has"`. All four are collected. Pointer advances to index 5.
- Pair 5 and 6: `"xyzCoord"` and `"xyzValue"` share `"xyz"`. Both collected. Pointer advances to index 7.
- End of list. Result: `{"abc": [...], "has": [...], "xyz": [...]}`.

A string with no matching neighbour forms its own group, with itself as both the key and the sole member.

**Why consecutive pairs?**

After sorting, the shortest strings of each block come first. The label of a group is the longest common prefix of the two shortest pending strings. This is a heuristic. It works well when the short strings are typical of their block. Other strings of the block may share only a shorter prefix, and they then form later groups.

**What is known and what is specific**

The table that skips grouped strings is a known technique, the successor-delete structure (Tarjan and van Leeuwen 1984; Brodal 2025). The groups are a choice among the LCP intervals of the sorted list (Abouelhoda, Kurtz and Ohlebusch 2004). What is specific to `autogrouper` is the rule that chooses.

**Complexity**

Time: O(S log N) for the sort and the matching rounds, where N is the number of strings and S is the total number of their characters. With L as the average string length this is O(N log N x L). Each round finds the strings that share its prefix by binary search in an alphabetical copy of the list, and a table of live entries skips the strings that earlier rounds already grouped, so a round costs about the size of its own group. The bound is argued from the code and measured on hostile inputs. It is not formally proved. Measured on numbered URIs, the time grows with a slope of 1.0 from 2,500 to 800,000 strings, at about 1.4 microseconds per string. This timing measures speed only: on numbered identifiers in order, the raw groups have about ten members each.

Before version 0.2.5 every round scanned the whole pending list. The time was O(N squared x L), and the same test gave a slope of 1.97. Before version 0.2.7 a contrived input of equal length strings could still make rounds rescan earlier groups, which cost O(N x L squared). The groups are exactly the same in all versions.

Space: O(N x L) for the result and O(N) for the indexes.

No third party package is needed. Standard library only. Runs on CPython 3.6+.

---

## AI usage disclosure

I built this package. I worked out the grouping rule myself. In a limited search I did not find this exact rule elsewhere. Its building blocks are standard, and older methods for the same task exist.

I used Claude Sonnet 4.6 by Anthropic during development. It assisted with code review and edge case identification, writing and refining docstrings, generating and expanding the test suite from an initial set to 301 cases, and structuring and writing this documentation.

I accessed the model through the Claude.ai interface.

In December 2026 I used Claude Fable 5.2 through Claude Code to search for earlier work on this task and to revise this page after that search. The code was not changed in that step.

No other AI tools, code generation assistants, or large language models were used at any stage.

I reviewed all output from the model by hand before it went in. I checked every test case against real algorithm output. Any suggested code that did not match observed behaviour was corrected or discarded.

---

## Development

```bash
git clone https://github.com/rajat-kumar-mondal/autogrouper
cd autogrouper
pip install -e ".[dev]"
```

Run all tests:

```bash
pytest tests/
```

Run with detailed output per test:

```bash
pytest tests/ -v
```

Run with full output including print statements:

```bash
pytest tests/ -v -s
```

363 test cases cover the core algorithm, recursive grouping, prefix depth control (single and list), resplit, skip_scheme_colon, strip_prefix, count, display_group_datatype, inspect, preview, and all four export formats.

---

## Project structure

```
autogrouper/
├── autogrouper/
│   ├── __init__.py        # Package entry point and version
│   └── grouper.py         # Core algorithm and AutoPrefixGrouper class
├── docs/
│   ├── algorithm.png      # Algorithm diagram (embedded in README)
│   └── algorithm.svg      # Algorithm diagram source
├── tests/
│   └── test_grouper.py    # 363 test cases
├── LICENSE                # AGPL license, version 3 or later
├── README.md              # Full documentation
└── pyproject.toml         # Build configuration and metadata
```

---

## Contributing

Contributions are welcome. If you find a bug, have a feature request, or want to improve the documentation, open an issue or a pull request on GitHub. Please include a minimal reproducible example when reporting a bug.

---

## How to cite

If you use `autogrouper` in your work, please cite it:

> Mondal, Rajat Kumar (2026). autogrouper: grouping strings by shared prefix without a delimiter or a schema. Version 0.2.9. Zenodo.
> https://doi.org/10.5281/zenodo.25636647

```bibtex
@software{mondal_autogrouper_2026,
  author  = {Mondal, Rajat Kumar},
  title   = {autogrouper: grouping strings by shared prefix without a delimiter or a schema},
  year    = {2026},
  version = {0.2.9},
  doi     = {10.5281/zenodo.25636647},
  url     = {https://github.com/rajat-kumar-mondal/autogrouper}
}
```

---

## License

Copyright (c) 2026 Rajat Kumar Mondal.

`autogrouper` is free software under the GNU Affero General Public License, version 3 or later ([LICENSE](https://github.com/rajat-kumar-mondal/autogrouper/blob/main/LICENSE)), with no warranty. This holds from version 0.2.9 on. Versions up to 0.2.8 stay under the MIT license.

---

Built with 💙 & overthinking.

Inspired by intuition & simplicity.

Drinking Boss Black Coffee & Itoen Oi Tea while building.

Beautified and documented with Claude.
