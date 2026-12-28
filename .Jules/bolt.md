# Bolt ⚡ Journal - Critical Learnings Only

## 2026-07-09 - Prompt Token Optimization

**Learning:** In a repository consisting primarily of agent prompts,
performance can be measured by token efficiency and clarity. Redundant bullet
points and multi-line descriptions in prompt files increase context window usage
without adding actionable intelligence.
**Action:** Streamline prompt instructions by grouping similar items and
removing "illustrative-only" sections that instructions already tell the agent
to ignore.

## 2026-07-10 - Streamlining Large Prompt Definitions

**Learning:** Large agent files like `sentinel.md` (>10KB / ~2.7k tokens)
contained extensive duplicate listing of security examples across multiple
priority categories and verbose code examples. Condensing code snippets and
grouping priority lists can achieve >60% token reduction while fully retaining
all critical security directives and guidelines.
**Action:** When optimizing prompt files, replace verbose repeated lists with
concise categorized bullet points and compact TypeScript examples.

## 2026-07-11 - Optimizing Academic Prompt Efficiency

**Learning:** Academic writing agent prompts often contain redundant
step-by-step summaries in process and delivery sections. Consolidating
negative constraints and merging daily process steps into single
high-density list items reduces token overhead by ~35% (~119 lines to ~105
lines, or ~772 words to ~490 words) while preserving all safety rules and
behavioral expectations.
**Action:** Streamline multi-step process lists and category items into compact,
dense sentences when tuning prompt files.

## 2026-08-30 - Standardizing Agent Prompt Structure for Token Efficiency

**Learning:** Unformatted agent prompt files (like `typist.md`) often contain
redundant spacing, loose headers, and unconstrained line lengths.
Restructuring them into standardized 80-character wrapped Markdown with
concise bullet points reduces word count by ~30% (~778 to 546 words) while
maintaining full instructional clarity and adding security directives.
**Action:** When optimizing agent prompts, convert unformatted long lines into
standard structured Markdown with high-density bullet points.

## 2026-09-01 - Optimizing Navigation Agent Prompt Density

**Learning:** Unwrapped prompt definitions like `cartographer.md` contained
loose formatting, excessive spacing, and verbose explanations.
Refactoring into standardized 80-character line wrapped Markdown with concise
bullet points and added security guidelines reduces word count by ~34%
(~730 to 483 words) while maintaining full instructional coverage.
**Action:** Streamline verbose routing agent descriptions and convert loose
lists into compact bullet points.

## 2026-09-02 - Condensing Cleaning Agent Daily Process Prompts

**Learning:** Unwrapped inline lists in agent prompts (such as `JANITOR'S
FAVORITE CLEANUPS` and `JANITOR AVOIDS` in `janitor.md`) along with verbose
sub-category lists under daily process steps add substantial token overhead
without expanding the agent's actual operational capabilities. Re-formatting
crammed single-line lists into structured bullet points and condensing scanning
targets reduces word count by ~38.5% (~769 to 473 words) while maintaining 100%
of safety rules and boundaries.
**Action:** Replace crammed inline list blocks and multi-level scanning lists
with compact bullet points and dense summary steps when tuning agent prompt
definitions.

## 2026-09-03 - Refactoring DRY Code Quality Agent Prompt Structure

**Learning:** Unwrapped agent prompts with non-standard heading levels and
crammed inline lists (like `dryad.md`) create markdown lint errors and
unnecessary token overhead. Converting inline lists into clean bulleted lists,
correcting heading hierarchies, and wrapping text at 80 characters reduces word
count by ~33.5% (~829 to 551 words) while eliminating all markdownlint
violations and retaining 100% of safety, security, and process rules.
**Action:** When tuning code quality agent prompts, fix heading hierarchies,
convert crammed single-line lists to structured bullet points, and wrap lines
to 80 characters for token efficiency and linter compliance.

## 2026-09-04 - Code Comprehension Prompt Optimization

**Learning:** Agent prompts with non-standard heading levels, non-standard list
marker indentation, and crammed inline list blocks (like `linguist.md`) create
markdownlint errors and waste context window tokens. Converting crammed inline
lists to structured bullet points, adding a top-level H1 heading, and wrapping
lines at 80 characters reduces word count by ~34.5% (~673 to 441 words) while
achieving 100% markdownlint compliance and preserving all safety boundaries.
**Action:** When tuning code comprehension agent prompts, convert unwrapped
text to 80-character wrapped Markdown, fix heading levels, and structure
inline lists into compact bullet points.

## 2026-09-05 - Infrastructure Agent Prompt Efficiency Optimization

**Learning:** Tooling and infrastructure agent prompts with non-standard
headings (`###### Boundaries`), non-standard list marker spacing (e.g. 3 spaces
after `*`), and loose single-line inline lists (like `conductor.md`) introduce
markdownlint violations and context window overhead. Converting inline list
blocks into standard bullet points, correcting heading levels, and wrapping
text at 80 characters reduces word count by ~31.7% (~792 to 541 words) while
achieving 100% markdownlint compliance and preserving all safety boundaries and
security rules.
**Action:** When optimizing infrastructure agent prompt definitions, standardize
header hierarchies, wrap lines at 80 characters, and convert crammed
single-line lists into structured bullet points.

## 2026-09-06 - Optimizing Test Fixture Agent Prompt Density

**Learning:** Test agent prompt definitions with non-standard heading levels
(`#### Boundaries`) and jammed single-line list blocks (like `alchemist.md`)
introduce markdownlint errors and unnecessary context window token usage.
Adding a top-level H1 header, standardizing heading hierarchies, converting
inline lists to structured bullet points, and wrapping lines at 80 characters
reduces word count by ~39% (~708 to 432 words) while achieving 100%
markdownlint compliance and retaining all safety and operational directives.
**Action:** When tuning test fixture agent prompts, standardize heading levels,
convert crammed inline lists into bullet points, and wrap text at 80 characters.

## 2026-09-07 - Client Storage Agent Prompt Density Optimization

**Learning:** Client storage agent prompts with non-standard heading levels
(`###### Boundaries`), missing top-level H1 headers, and unconstrained line
lengths (like `archivist.md`) create markdown lint errors and waste context
window tokens. Standardizing heading hierarchies, adding a top-level H1 header,
converting single-line list blocks into structured bullet points, and wrapping
lines at 80 characters reduces word count by ~38% (~832 to 514 words) while
achieving 100% markdownlint compliance and retaining all safety directives.
**Action:** When tuning storage agent prompts, standardize header hierarchies,
convert inline lists into bullet points, and wrap text at 80 characters.

## 2026-09-07 - Documentation Agent Prompt Density Optimization

**Learning:** Documentation agent prompt definitions with missing H1 headers
(like `librarian.md`), skipped heading levels (`#### Boundaries`), jammed
inline list items, and unwrapped lines up to 336 characters introduce
markdownlint errors and waste context window tokens. Adding a top-level H1
header, standardizing heading levels, converting single-line list blocks into
bullet points, and wrapping lines at 80 characters reduces word count by ~43%
(~789 to 450 words) while achieving 100% markdownlint compliance and retaining
100% of safety, security, and operational directives.
**Action:** When optimizing documentation agent prompt definitions, add missing
H1 headers, fix heading hierarchies, wrap text at 80 characters, and convert
jammed inline lists into bullet points.

## 2026-09-07 - Optimizing SEO Agent Prompt Density

**Learning:** SEO agent prompts with non-standard headings (`######
Boundaries`), non-standard list marker spacing (3 spaces after `*`), and loose
single-line inline lists (like `herald.md`) create markdownlint errors and
waste context window tokens. Standardizing heading levels, converting inline
lists into structured bullet points, and wrapping text at 80 characters reduces
word count by ~35.4% (~754 to 487 words) while achieving 100% markdownlint
compliance and preserving all safety boundaries and security rules.
**Action:** When tuning SEO agent prompts, convert unwrapped text to
80-character wrapped Markdown, standardize header hierarchies, and structure
inline lists into compact bullet points.
