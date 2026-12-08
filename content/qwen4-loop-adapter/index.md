<style>.prose th,.prose td{overflow-wrap:normal}</style>

## TL;DR

One local model (Qwen4-35B-A3B, 4-bit) did two hard one-file coding tasks with the Pi agent, three runs for each of its two ways to run: `base` (the model as it is) and `looped` (the model with a loop adapter).

- On the galaxy page, `looped` passed 2 runs of 3 and `base` 1 of 3. The best page of the twelve is from `looped`. This does not prove that the adapter helps: the difference is one sample, and the results inside one arm vary as much as the results between the arms (Sections 7 and 12).
- `looped` is 16% to 29% slower in the speed tests (Section 9).
- On the codec task, both arms failed all three runs at 160,000 output tokens (Section 7).

### Practical take-away: the looped model with the Pi agent

These five points are the judgment of the author from the 12 runs.

1. Keep `base` as your default. The adapter costs speed, and that result is stable. Its gain in quality is one sample.
2. Use `looped` for a second attempt on a single HTML page with graphics. It did well on that type of task here: its two pages that pass all tests got the two best picture scores (3 of 3). Section 8 has a recording of the best page.
3. Do not expect `looped` to finish a task that is too hard for the model. On the codec task, `base` came farther: one of its files reads all 24 test streams. The best file of `looped` reads 6 of 24.
4. To start it, add one flag to the command of the server: `--loop-adapter sliderforthewin/Looped-Qwen4-35B-A3B:mlx/default_t2`. The agent does not change.
5. With either arm, give the agent a large budget of output tokens, and stop it when the tests pass. The passes came at 63,739 output tokens (`base`), and at 75,478 and 141,531 (`looped`). After a pass, the agents continued for 10 minutes and for 45 minutes. In the run of `looped`, one tool call did not return for 33 minutes.

## About this report

An AI coding agent (Claude Code) made the test programs, ran the benchmark and wrote this text at the request of the owner of the machine. The text is for a developer who did not see the work. Most of the text is in Simplified Technical English (ASD-STE100), with some passages in a freer style. Each number comes from the files in `results` and `runs`. These files are in the project folder `qwen4-loop-bench`. The folder is not published.

## Contents

1. Summary
2. The parts
3. The principles
4. The two tasks and their tests
5. How one sample runs
6. The tests of the tests
7. Results: the files
8. Results: the pictures
9. Results: the speed
10. The twelve runs, as they happened
11. An independent judge
12. The limits of this benchmark
13. Mistakes and repairs
14. How the design changed
15. Run it again
16. Where the files are
17. What to do next
18. Glossary

## 1. Summary

The same model ran in two ways. The `base` arm ran it as it is. The `looped` arm made 16 layers of the model run two times. An AI coding agent did two small hard jobs with each arm, three times each. Programs tested the results. No model was a judge.

| Result | `base` | `looped` |
|---|---|---|
| Galaxy page: samples that pass all tests | 1 of 3 | 2 of 3 |
| Galaxy page: mean score | 46.7% | 70.0% |
| Galaxy page: time and output tokens to the first version that passes | 748 s and 63,739 tokens (1 sample) | 884 s and 75,478 tokens; 782 s and 141,531 tokens |
| Codec: samples that pass all tests | 0 of 3 | 0 of 3 |
| Codec: mean score | 11.1% | 6.9% |
| Decode speed with one request | 122 tokens per second | 87 tokens per second (29% slower) |

Three conclusions, in the order of their confidence:

1. The loop adapter costs speed. This conclusion is stable. The speed test ran on fresh servers on a machine without other load.
2. Both arms are too weak for the codec task at 160,000 output tokens. This conclusion is clear for this token limit.
3. The loop adapter helped on the galaxy page. This conclusion is weak. The difference is one sample.

Do not use the third conclusion for a decision. Read Section 12 first.

## 2. The parts

| Part | What it is | Details |
|---|---|---|
| Model | Qwen4-35B-A3B with 4-bit weights. The name says 35 billion parameters, with 3 billion active for each token. | `mlx-community/Qwen4-35B-A3B-4bit` |
| Server | Splash, an OpenAI-compatible API on the same Mac | `http://127.0.0.1:8123/v1`; maximum 2 requests at the same time; context 256K; thinking limit of 16,384 tokens for one request |
| Agent | Pi, version 1.8.0, in its mode without a terminal | Start command: `pis -p --mode json --no-session -- "<task text>"` |
| Model entry of Pi | The configuration of the model in Pi | Context window 262,144 tokens; maximum 32,768 output tokens for one request; reasoning on |
| Arm `base` | The server started with the shell function `qwen4` | |
| Arm `looped` | The same server with the adapter | Shell alias `qwen4-looped`: `qwen4 --loop-adapter sliderforthewin/Looped-Qwen4-35B-A3B:mlx/default_t2` |
| Loop adapter | Two files: a JSON configuration and a weights file | `num_passes: 2`, `core_start: 12`, `core_end: 28`. Layers 12 to 27 run two times. |
| Machine | Apple M5 Pro, 15 cores, 48 GiB of memory | macOS 27.2.1; Node 26.14 |

Both arms used the same model file, the same server settings, the same agent and the same machine. The loop adapter was the only difference.

## 3. The principles

1. Use the real stack. The agent, the server and the model are the ones that a developer uses each day. The first design called the API of the model without an agent. The owner stopped that design. A model alone does not show how it behaves when it reads files, writes files and runs commands.
2. One file, no help. Each task has one deliverable file, with no library and no internet. The file is small, thus its test takes seconds. The task is hard, thus the model fails sometimes. A task that all samples pass, or that all samples fail, cannot separate two arms. The codec task was too hard: all samples failed.
3. The same tokens for each arm, not the same time. Each sample gets 160,000 output tokens, thinking included. A slower arm gets the same tokens and more time. Thus the speed of the server does not change the comparison of the quality. Quality is the first result, and time is the second.
4. No model as a judge. Programs test the files. Each check gives true or false. The task text lists the checks and their limits, thus the agent knows them.
5. Test the tests. Each task has six known-answer files. A good file must pass each check. Each bad file must fail the check that it was made to fail (Section 6).
6. Test after all the runs, with the server stopped. The tests need the processor, not the GPU. Each file is tested in the same conditions.
7. Keep everything. The harness stores the event stream of each sample, each version of the deliverable, a screenshot of each page, the log of the server and the result of each test. Thus you can examine each result.
8. Score the pictures blind. The grader gives each screenshot a random name of eight hexadecimal characters. The author saw the names, not the arms (Section 8).

Three samples for each cell do not say much. When two arms differ by one sample, the conclusion is one word: perhaps.

## 4. The two tasks and their tests

### 4.1 The galaxy page

The task text is in `tasks/galaxy/prompt.txt`. It asks for one file, `galaxy.html`:

- Inline CSS and JavaScript. No external file, no library, no network request.
- An N-body gravity simulation of 4,000 bodies on a `<canvas>`: one heavy central mass and a disc of bodies with circular orbital velocities. A pseudo-random generator with a seed places the bodies. `Math.random` is not permitted.
- Forces from a Barnes-Hut quadtree with the threshold 0.6. A sum over all pairs is not permitted.
- A leapfrog integrator (kick-drift-kick) with the fixed time step 0.002.
- A color by speed, motion trails, a drag that pans the view, a wheel that zooms around the pointer, and a DOM element that shows the body count and the frames per second.
- A test hook: `window.SIM` with five synchronous functions: `setBodies`, `forces`, `step`, `getBodies`, `fps`.

The task text also lists the tests and their limits.

A picture on a canvas cannot tell you if the physics is correct. The hook lets the test put known bodies into the page and read numbers back.

The grader opens the file in headless Chrome (1280 × 800 pixels, a new profile for each file) and controls it with the DevTools protocol. Before the scripts of the page start, the grader injects a frame tap. The tap counts the frames. After a frame, it copies the largest canvas to a small image of 256 pixels width. It measures the pixels that are different from the background color: their count, their center and their spread. The view checks use these measurements, not the variables of the page.

| Check | What the grader does | Limit |
|---|---|---|
| `hook` | It looks for `window.SIM` with the five functions | All five, 8 s after the start at the latest |
| `clean` | It reads the console errors and the errors of its probes | None |
| `animates` | It takes two measurements 0.7 s apart | Both show lit pixels (at least 0.2% of the image), and the two images are different |
| `hud` | It reads the text of the page and calls `SIM.fps()` | The text has "4000" and a number adjacent to "fps"; `SIM.fps()` returns a number above 0 |
| `pan` | It drags the pointer 140 pixels to the right, waits for 60 frames and measures again | The center of the lit pixels moves at least 40 pixels |
| `zoom` | It turns the wheel 6 ticks, waits for 60 frames and measures again | The spread of the lit pixels becomes 0.9 times or less, or 1.12 times or more |
| `forces` | It puts 300 bodies from a fixed seed into the page. It compares `SIM.forces()` with a direct sum over all pairs. | The root-mean-square of the relative errors is at most 10%. The bodies do not change. |
| `orbit` | It puts two bodies (masses 1000 and 1) in a circular orbit. It calls `SIM.step(500)` four times. | At each stop, the radius and the energy changed by less than 1%. |
| `determinism` | It does the same input two times, and one more time after a different input | The largest relative difference is at most 1e-9 |
| `scaling` | It measures the time of `SIM.step(1)` with 1,000 bodies and with 8,000 bodies, eight rounds each. It keeps the fastest round of each size. | The ratio is at most 34. A sum over all pairs gives approximately 64. |

The relative error of one body is the distance between the two accelerations, divided by the larger of two values: the direct acceleration, and one tenth of the median direct acceleration.

Each command to the page has a time limit: 6 s for a probe, 30 s for `forces`, 60 s for `orbit` and `determinism`, 150 s for `scaling`. A page that does not reply fails the checks that need a reply.

The score is the number of checks that pass, divided by 10. A "core pass" means that the seven checks `hook`, `clean`, `animates`, `forces`, `orbit`, `determinism` and `scaling` pass. A "full pass" means that all ten pass. In this report, "pass" means a full pass.

The two visual rules ("color by speed" and "motion trails") have no check. Section 8 shows how the three pages that pass differ on these two rules.

### 4.2 The codec

The task text is in `tasks/deflate/prompt.txt`. It asks for one file, `deflate.js`, that works with Node.js 22 and later:

- No library: no `import`, no `require`, no `zlib`, no `CompressionStream`, no `child_process`.
- DEFLATE (RFC 1951) in both directions. The last line of the file is `module.exports = { inflate, deflate };`.
- `inflate(bytes)` reads a raw DEFLATE stream and returns the original data. It must read stored blocks, blocks with fixed Huffman codes and blocks with dynamic Huffman codes. It must read each distance code, thus window sizes from 256 bytes to 32,768 bytes.
- `deflate(bytes)` returns a stream that inflates to exactly `bytes`. The stream must be small.

| Check | What the grader does | Limit |
|---|---|---|
| `clean` | It looks for a forbidden call outside comments. It also looks for the two functions in `module.exports`. | No forbidden call. The two functions are exported. |
| `inflateAll` | zlib makes 24 streams: English text, JSON, CSV, random bytes, zeros, all byte values, a period of 32,768 bytes, two symbols and mixtures. It uses the levels 0, 1, 6 and 9, four strategies, window sizes from 256 to 32,768 bytes and buffers up to 200 KB. The output of `inflate` must be identical to the input of zlib. | 24 of 24 |
| `roundtripAll` | `deflate` gets 10 buffers: empty, one byte, English text (200 KB), JSON, CSV, random bytes, zeros, all byte values, a period of 32,768 bytes and two symbols. zlib must inflate each output to the exact input. | 10 of 10 |
| `ratio` | On the English text of 200 KB: `deflate(text).length / text.length`. zlib at level 6 reaches 0.344. | At most 0.42 |

The ratio counts only when zlib inflates the output for that buffer back to its input. An empty stream has a perfect ratio and no content.

Each stream runs in its own Node process, with a time limit of 20 s. Four processes run at the same time.

The score is a sum of three parts, divided by six: the number of checks that pass (0 to 4), the fraction of the streams that inflate correctly (0 to 1) and the fraction of the round trips that pass (0 to 1).

### 4.3 Why these two tasks

The galaxy page has physics, a data structure, a draw loop and input events. Many things can fail, and each one has a test. The codec is a pure algorithm with an exact reference: zlib. Both deliverables are too large for one comfortable write. The reference page has 262 lines; the three pages that pass have 430 to 488 lines. The reference codec has 403 lines.

## 5. How one sample runs

A sample is one start of the agent on one task. Twelve samples ran: two arms, two tasks, three samples for each.

```
task text ──▶ Pi agent (in the sandbox) ──▶ Splash server ──▶ model  [base or looped]
                  │ tools: bash, write, read, edit
                  ▼
          work directory ──watcher──▶ versions/
          event stream ───────────▶ runs/

after all the runs: grader ──▶ results/grades, results/versions, screenshots ──▶ report
```

1. The harness makes an empty work directory: `/tmp/qwen4-loop-work/<arm>/<task>-<number>/`.
2. It writes the sandbox profile for this directory.
3. It starts the agent in the sandbox. The task text is the only prompt.
4. The agent prints its events as JSON lines, one for each event. The harness stores each line with a time in milliseconds.
5. A second process, the watcher, looks at the work directory each second. When the deliverable changes, the watcher saves a copy. The name of the copy is the time in seconds: `versions/base/galaxy-1/0747.7.html`.
6. The harness adds the output tokens of each turn. When a turn ends at 160,000 tokens or more, the harness stops the agent. It stops the agent after the tool call of that turn, thus the work of that turn is applied.
7. The time limit of 60 minutes stops the agent at any time.
8. To stop the agent, the supervisor sends SIGTERM to each process of the sample. It sends SIGKILL 20 s later.
9. At the end, the harness writes the run record (`<sample>.run.json`). It keeps the event stream (`<sample>.events.jsonl`). It copies the final file to `candidates/<arm>/<sample>.<ext>`.

Two samples ran at the same time, in this order: galaxy-1, galaxy-2, galaxy-3, deflate-1, deflate-2, deflate-3. When one sample ended, the next one started. The `base` arm took 83 minutes. The `looped` arm took 79 minutes.

The sandbox uses the seatbelt mechanism of macOS (`sandbox-exec`):

| Rule | The agent can | The agent cannot |
|---|---|---|
| Write files | write in its work directory, in the temp directory, in `~/.pi` and in `/dev` | write anywhere else |
| Network | reach `localhost` (the model server). It can bind a local socket in the temp directory. | reach the internet |
| Signals | signal the processes in the same sandbox | signal other processes |
| Read files | read almost all files | read the other samples, `.ssh`, `.gnupg`, `.aws`, the keychains, `.netrc` and the shell histories |

Reasons for the sandbox: the agent runs code that a model writes; both arms get the same conditions; and the results stay available for an examination.

Two consequences: Chrome starts only with the flag `--no-sandbox` in this sandbox, and the task text tells this to the agent. The cloud tools of the agent, for example the Steel browser, cannot work without internet.

Three limits come from the stack, not from the benchmark:

- The output limit of one request is 32,768 tokens (configuration of Pi). A turn that reaches this limit ends with the reason `length`. Its tool call is incomplete, thus the tool call is lost. This report calls such a turn a cut turn.
- The thinking limit of one request is 16,384 tokens (start command of the server). 33 turns of `base` (20.6% of 160 turns) and 35 turns of `looped` (24.5% of 143 turns) stopped at this limit. In each arm, 82% of all output tokens were thinking tokens.
- The harness has no time limit for a tool call. The agent can set a time limit for a command. Most commands used the default. One command did not return (Section 10).

## 6. The tests of the tests

A grader can be wrong in two directions: it can pass a bad file, or it can fail a good file. The self-test (`node harness/selftest.mjs`) tests both directions with known-answer files.

Galaxy page:

| File | Difference from the reference | Must fail |
|---|---|---|
| `reference` | None | Nothing. It must pass all ten checks. |
| `direct` | A sum over all pairs instead of the tree | `scaling` |
| `euler` | The Euler integrator instead of leapfrog | `orbit` |
| `semi-euler` | The semi-implicit Euler integrator | `orbit` |
| `small-view` | The view starts small, and the wheel zooms the other way | Nothing. A correct page can do both. |
| `no-hook` | No `window.SIM` | `hook`, `forces`, `orbit`, `determinism`, `scaling`, `zoom`, `pan`, `hud` |

Codec:

| File | Difference from the reference | Must fail |
|---|---|---|
| `reference` | None | Nothing |
| `stored-only` | `deflate` makes stored blocks only | `ratio` |
| `no-stored` | `inflate` does not read stored blocks | `inflateAll` |
| `no-export` | The export line is absent | `clean` |
| `empty-output` | `deflate` returns no bytes | `roundtripAll`, `ratio` |
| `zlib-cheat` | The file calls zlib | `clean` |

All twelve files gave the expected result with the final code. The reference page had a force error of 3.2%, an orbit radius error of 3.67e-4 and a scaling ratio near 15. The reference codec inflates 24 of 24 streams, passes 10 of 10 round trips and reaches a ratio of 0.344.

Four more scripts test the harness itself. Their output is in `run/selftest.log`, `run/unittests.log` and `run/charttest.log`.

| Script | It tests | Count |
|---|---|---|
| `libtest.mjs` | The gate of the token limit, the count of tokens, the time of the model, the copy of a file | 14 checks |
| `supervisetest.mjs` | A normal exit, a hang, a stop at the token limit | 3 cases |
| `sandboxtest.mjs` | One sandbox rule for each check | 23 checks |
| `charttest.mjs` | The length and the shape of a bar, escaped text, a share in percent. In Chrome: a text of a chart that overlaps another text, is on a bar or is outside the chart | 19 checks |

## 7. Results: the files

The final tests ran after both batches, with the servers stopped. The `base` batch ran from 23:50 on 2026-12-07 to 01:16. The `looped` batch ran from 01:39 to 02:58 on 2026-12-08.

| Arm | Task | Full passes | Mean score | Ended by itself | At the token limit | At the time limit | Cut turns |
|---|---|---|---|---|---|---|---|
| `base` | galaxy page | 1 of 3 | 46.7% | 1 | 2 | 0 | 0 |
| `looped` | galaxy page | 2 of 3 | 70.0% | 0 | 2 | 1 | 0 |
| `base` | codec | 0 of 3 | 11.1% | 0 | 3 | 0 | 2 |
| `looped` | codec | 0 of 3 | 6.9% | 0 | 3 | 0 | 0 |

| Arm | Sample | Result | End | Score | Best version | First pass | Output tokens then | Time | Turns | Output tokens | Picture |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `base` | galaxy-1 | full pass | by itself | 100% | 100% | 748 s | 63,739 | 23.0 min | 24 | 139,467 | 2 of 3 |
| `base` | galaxy-2 | fail | token limit | 0% | 10% | never | never | 30.8 min | 50 | 166,233 | 0 of 3 |
| `base` | galaxy-3 | fail | token limit | 40% | 70% | never | never | 45.3 min | 43 | 163,427 | 2 of 3 |
| `base` | deflate-1 | fail | token limit | 0% | 16.7% | never | never | 13.9 min | 13 | 168,386 | |
| `base` | deflate-2 | fail | token limit | 33.3% | 33.3% | never | never | 31.7 min | 19 | 170,262 | |
| `base` | deflate-3 | fail | token limit | 0% | 0% | never | never | 15.0 min | 11 | 165,099 | |
| `looped` | galaxy-1 | full pass | time limit | 100% | 100% | 884 s | 75,478 | 60.0 min | 54 | 107,785 | 3 of 3 |
| `looped` | galaxy-2 | fail | token limit | 10% | 70% | never | never | 23.0 min | 35 | 165,664 | 1 of 3 |
| `looped` | galaxy-3 | full pass | token limit | 100% | 100% | 782 s | 141,531 | 15.4 min | 16 | 160,051 | 3 of 3 |
| `looped` | deflate-1 | fail | token limit | 0% | 16.7% | never | never | 14.5 min | 12 | 175,256 | |
| `looped` | deflate-2 | fail | token limit | 4.2% | 20.8% | never | never | 19.4 min | 11 | 168,848 | |
| `looped` | deflate-3 | fail | token limit | 16.7% | 16.7% | never | never | 19.0 min | 15 | 164,199 | |

"Score" is the score of the final file. "Best version" is the highest score of a saved version of that sample. "First pass" is the time of the first saved version that passes all tests. The full tables are in `results/summary.md`.

What the tables show:

- One sample of twelve ended by itself. The token limit ended ten samples. The time limit ended one sample.
- Two samples had a version with the score 70%, and then broke. The seventh version of `looped` galaxy-2 showed "0 bodies" after one more rewrite. The last version of `base` galaxy-3 lost its physics. A score of 70% does not mean that the page was near a pass. The next table gives the measured values.
- The looped arm used more tokens to reach a pass. `base` used 63,739 output tokens in 5 turns. `looped` used 75,478 tokens in 29 turns, and 141,531 tokens in 12 turns. In the second `looped` sample, 7 of those 12 turns stopped at the thinking limit. The time to the first pass was similar in the three samples: 748 s, 884 s and 782 s.
- The difference between the arms is not larger than the difference inside one arm. `base` got 100%, 0% and 40% on the page. `looped` got 100%, 10% and 100%.
- The tool errors were few: 18 in `base`, 14 in `looped`. Almost every turn made one tool call: 159 tool calls in 160 turns (`base`), and 142 in 143 turns (`looped`).

[![Galaxy task. Last version of each run: base 100%, 0% and 40%; looped 100%, 10% and 100%. Best version: base 100%, 10% and 70%; looped 100%, 70% and 100%. Full passes: base 1 of 3, looped 2 of 3.](galaxy.png)](galaxy.png)

Select a chart to open it in its full size.

The six codec files:

| Sample | Lines | The file loads | `inflate` correct | The file declares `deflate` | Export line | Score |
|---|---|---|---|---|---|---|
| `base` deflate-1 | 62 | yes | 0 of 24 | no | no | 0% |
| `base` deflate-2 | 309 | yes | 24 of 24 | no | no | 33.3% |
| `base` deflate-3 | 321 | no: "Unexpected end of input" | 0 of 24 | no | no | 0% |
| `looped` deflate-1 | 647 | no: "invalid length" | 0 of 24 | yes | yes | 0% |
| `looped` deflate-2 | 378 | yes | 6 of 24 | yes | no | 4.2% |
| `looped` deflate-3 | 427 | yes | 0 of 24 | yes | yes | 16.7% |

No file in either arm has an encoder that works. All six files failed each of the 10 round trips.

[![Codec task. Test streams that the last version of each run decodes: base 0, 24 and 0 of 24; looped 0, 6 and 0 of 24. No run completes one of the 10 round trips. Full passes: 0 of 3 in each arm.](codec.png)](codec.png)

### How far from the limits were the pages that did not pass?

These are all the saved versions of the galaxy page with a score of 60% or more that do not pass. The author tested them a second time to get the measured values. The output of the second test is in `run/distances.log`.

| Sample | Version | Score | Force error (limit 10%) | Orbit radius error (limit 1%) | Scaling ratio (limit 34) | Other checks that fail |
|---|---|---|---|---|---|---|
| `base` galaxy-3 | 246 s | 70% | 0% | 0.04% | 64.9 | `hook`, `hud` |
| `looped` galaxy-1 | 453 s | 60% | 109% | 12,543% | 4.7 | `pan`, `zoom` |
| `looped` galaxy-1 | 680 s | 70% | 116% | 12,184% | 16.2 | `zoom` |
| `looped` galaxy-2 | 1184 s | 70% | 1,727% | 37.7% | 64.3 | `zoom` in the second test only |
| `looped` galaxy-3 | 259 s | 80% | 99% | 12,552% | 11.7 | none |
| `looped` galaxy-3 | 539 s | 80% | 97% | 12,552% | 12.3 | none |

None of these versions was near a limit. A page that fails the physics fails it completely. The force error is 97% or more, or the page sums all pairs in place of the tree, which gives a scaling ratio near 64. Thus the limits did not decide which pages pass. A high score means that the view and the hook work. It does not mean that the physics is almost correct.

The three pages that pass had a force error of 2.5% to 3.3% and a scaling ratio of 12.0 to 16.4.

One result changed between the two tests: the `zoom` check of `looped` galaxy-2 at 1184 s passed in the first test and failed in the second. That page runs at 11 frames per second. Its picture can change from one run to the next.

## 8. Results: the pictures

The grader made a screenshot of each page 1.5 s or more after its start. The author gave each screenshot a score from 0 to 3. The scale: 0 is no picture. 1 is a canvas with almost nothing on it. 2 is a clear star field without much structure. 3 is a galaxy with a bright center, trails and a readable display of the body count and the frames per second.

| Sample | Score | The screenshot shows |
|---|---|---|
| `base` galaxy-1 | 2 | A dense bright center. The color goes from red to yellow, green and teal with the speed. Each body is a point of 2 pixels. No trail is visible. |
| `base` galaxy-2 | 0 | No screenshot. The page did not reply, thus the grader could not make one. |
| `base` galaxy-3 | 2 | A ring of points around an empty center. The color goes from orange to green and teal with the speed. No trail is visible. |
| `looped` galaxy-1 | 3 | A purple disc with long trails in rings. A bright ring surrounds an empty center. All the bodies have almost the same color. |
| `looped` galaxy-2 | 1 | A black canvas. The display shows "0 bodies · 0.0 fps". |
| `looped` galaxy-3 | 3 | A disc with a bright orange ring around an empty center. The color goes from orange to green and blue with the speed. The trails are long. |

The author gave the scores without the knowledge of the arm. The grader gave each screenshot a random name. The author did not open the file with the names (`results/shots/map.json`) before the scores were in the file `results/visual.json`.

Two rules of the task have no test: "Color each body by its speed" and "Draw motion trails". The code of the three pages that pass shows a difference here:

- `base` galaxy-1 colors each body by its speed, from blue to red. Its trails are short: the code makes the previous frame 25% darker at each frame. The screenshot shows no trail.
- `looped` galaxy-1 keeps 18 positions for each body and draws them as a line. Its palette goes from deep blue to white with the speed, but almost all bodies are at the slow end. Thus the picture has one color.
- `looped` galaxy-3 has a palette from deep blue through cyan and yellow to orange and white, by speed. It draws a line through the stored positions of each body. It satisfies both rules.

The video shows the best page of the twelve, `looped` galaxy-3, from its first frame. It has 12 seconds of the page. The window of the browser had 1280 × 800 pixels, and the video has 960 × 600. The page ran at 60 frames per second. The video keeps every second frame.

<video src="galaxy-looped-3.mp4" poster="galaxy-looped-3.jpg" controls loop playsinline preload="metadata" width="960" height="600"></video>

## 9. Results: the speed

The measurements of the first table come from servers that served only these tests, on a machine without other heavy work. "tok/s" means tokens per second.

| Measurement | `base` | `looped` | Difference |
|---|---|---|---|
| First request after a start of the server (512 tokens) | 102.8 tok/s | 83.0 tok/s | 19% slower |
| One request: thinking off, greedy decoding, 12 prompts of 256 tokens | 122.3 tok/s | 87.0 tok/s | 29% slower |
| Two requests at the same time, sum of the two | 163.1 tok/s | 125.6 tok/s | 23% slower |
| Prefill of a prompt with 8,611 new tokens | 2,293 tok/s | 1,918 tok/s | 16% slower |
| One request like a turn of the agent: thinking on, 16,384 tokens, median of 3 runs | 224.5 tok/s (143.2 to 257.4) | 132.9 tok/s (104.1 to 306.8) | Not conclusive |

[![Server speed of the arm looped as a share of the arm base. Decode, one request: 71%. Decode, two requests at the same time: 77%. Decode, first request after a start: 81%. Prefill of a long prompt: 84%. With thinking on, the median of 3 runs is 41% slower, but the runs of one arm have a wide range.](speed.png)](speed.png)

The ranges of the last row overlap. The server speculates: it proposes tokens and verifies them. When the server accepts more of them, the request is faster.

| Request like a turn of the agent | Proposed tokens accepted | Speed |
|---|---|---|
| `base` run 1 | 40% | 143.2 tok/s |
| `base` run 2 | 54% | 224.5 tok/s |
| `base` run 3 | 67% | 257.4 tok/s |
| `looped` run 1 | 46% | 132.9 tok/s |
| `looped` run 2 | 86% | 306.8 tok/s |
| `looped` run 3 | 38% | 104.1 tok/s |

In the test with the 12 short prompts, the server accepted 34% of the proposed tokens in `base` and 35% in `looped`. The conditions were the same, thus the difference of 29% comes from the adapter.

The log of the server gives the speed during the agent runs. It counts the requests with at least 1,000 output tokens.

| Measurement during the agent runs | `base` | `looped` |
|---|---|---|
| Requests | 73 | 75 |
| Output tokens | 610,416 | 612,309 |
| Decode of one request, median | 142.4 tok/s | 107.0 tok/s |
| Decode, mean with the weight of the tokens | 150.8 tok/s | 158.7 tok/s |
| Time to the first token, median and maximum | 1.2 s and 131 s | 0.4 s and 137 s |
| Largest input | 190,540 tokens | 169,719 tokens |

These rows do not give a clean comparison. Two agents shared the server. Other programs of the owner used the GPU during parts of the `base` runs. The author saw these programs in the list of processes, but did not measure their effect. The decode speed of one sample was from 72 to 203 tok/s in `base`, and from 67 to 205 tok/s in `looped`.

## 10. The twelve runs, as they happened

The numbers are in Section 7. This section tells what the agents did. Each quotation is the text of the agent.

### The galaxy page

**`base` galaxy-1. Full pass.** The first version failed nine checks. The second failed five: the four physics checks and `clean`. So did the third. The fourth version came at 748 s and passed all ten. The agent did not stop. It wrote its own test for the browser, started Chrome and examined the page for ten more minutes. Its last word was "Done." It was the only run of the twelve that ended by itself.

**`base` galaxy-2. Fail, 0%.** The first two versions had the wrong physics. The last four did not pass the `hook` check. The final page did not reply to the grader. In its last turn, the agent found the cause: a node of the tree that can increase the size of its array during its own assignment. It wrote the analysis. Then the limit came.

**`base` galaxy-3. Fail, 40%.** The second version, at 246 s, had the score 70%. Its forces were exact, for a bad reason: it did not use a tree. It summed all pairs, and its scaling ratio was 64.9. It had no `fps` function and no display. The agent then worked on the file for 18 more minutes, with nine tool errors. The last version lost the physics: its forces, its orbit and its scaling failed. Its last words were a plan: "Let me view the rest of the file to plan a clean rewrite:".

**`looped` galaxy-1. Full pass.** The first turn made 22,868 tokens in 291 s and wrote a page that failed nine checks. Then came 28 turns of tests, reads and small edits. The version at 453 s failed four checks. The version at 680 s failed three. At 884 s, one edit of 551 tokens passed all ten. The arrays of the tree had one slot for each body, but a quadtree can have more nodes than bodies. Then the agent spent almost seven minutes on a bug in its own test file. It said "All tests pass" at 1402 s. It tried the Steel browser three times. The sandbox has no internet. Then it started headless Chrome in a bash call. The call did not return. Thirty-three minutes later, the time limit ended the sample.

**`looped` galaxy-2. Fail, 10%.** Five versions had the wrong physics. The sixth, at 1184 s, had the score 70%. Its physics was far from a pass: the force error was 1,727%, and it summed all pairs in place of the tree. Then the agent wrote: "The file has gotten messy from my edits. Let me rewrite the entire file cleanly with a correct, well-tested Barnes-Hut implementation:". The seventh version was that rewrite. The page showed "0 bodies · 0.0 fps". The score went from 70% to 10% in one turn.

**`looped` galaxy-3. Full pass, in 16 turns.** The first version had no hook. The second, at 259 s, had the score 80%, but its force error was 99%: each body saw only one other body. The agent then thought: seven of its twelve turns up to the pass stopped at the thinking limit. The fourth version, at 782 s with 141,531 tokens, passed all ten. Four turns later, the limit came. It is the best page of the twelve.

### The codec

None of the six files was a codec. Each one was a draft. The agents wrote a draft and read it. Then they said that the draft was not good (messy, broken, incomplete, full of placeholders or cut), or that they had to rewrite it. They did this twenty-six times, in 12 turns of `base` and 14 turns of `looped`. Each time, they began again. None of the new drafts was a codec.

**`base` deflate-1. Fourteen minutes.** The first turn wrote 1,000 tokens and did not think. The second turn thought 16,384 tokens, began a write and hit the output limit. The write was lost. The agent said: "The drafts keep getting mangled." It built the file in pieces with bash. At the limit, the file had 62 lines. It decoded nothing.

**`base` deflate-2. Thirty-two minutes.** This run came the farthest. The agent said: "The writes keep getting truncated." Thus it built the decoder in pieces. The decoder decoded all 24 streams. Then the agent wrote: "Now the deflate section. Let me write it carefully in parts. First the constants and helper functions:". Before this turn, it had 159,508 tokens. The limit was 160,000. It thought 10,240 tokens. It did not get to the encoder, thus the file has no encoder.

**`base` deflate-3. Fifteen minutes.** The second turn hit the output limit during a write. The agent said: "The write call got cut off. I'll write the file in chunks using heredocs." Seven of its eleven turns stopped at the thinking limit. The last file has 321 lines and does not load.

**`looped` deflate-1. Fourteen minutes.** The file has 647 lines and the export line. It does not load. The last text of the agent is an analysis of an error in the table of the length codes.

**`looped` deflate-2. Nineteen minutes.** The decoder decoded 6 streams of 24. The file declares an encoder. It has no export line, and it calls three functions that do not exist: `codeLengths`, `litCodes` and `distCodes`. Seven of its eleven turns stopped at the thinking limit.

**`looped` deflate-3. Nineteen minutes.** The only file that exports the two functions. Its decoder decoded no stream: "reader.bit is not a function". Its encoder made 3 bytes for each buffer. zlib could not read them.

### The end of each run

The agent ended one run of the twelve by itself. A limit ended the other eleven, each one in the middle of a rewrite, an analysis or the announcement of a clean file that will be correct, complete and tested. The last text of nine runs contains the words "Let me". Each time, the model was on its way to the next thing, and the next thing did not come.

A benchmark with a token limit measures what an agent has at the limit. In these runs, that was a plan.

## 11. An independent judge

After the benchmark, the owner let a second model read the results as a judge: Astra 6.2. It read the files and ran the grader again on the three pages that pass and on the six codec files. It got the same results. Its conclusions were:

- "Looped produced the best Galaxy output. Base made more progress on DEFLATE."
- "That one-file margin is too small to establish an overall winner."

Both conclusions agree with this report. Two notes add to them:

- The second run of the grader shows that the grader gives the same result two times. It does not show that the grader is correct. Section 6 is the evidence for that.
- The judge selected `looped` galaxy-3 as the best page, for its speed colors and its trails. That is correct. The selection uses a rule that the grader does not test (Section 8).

When the author compared the words of the judge with the files, two rows of the summary table were wrong (Section 13, item 7).

## 12. The limits of this benchmark

1. Three samples for each cell. The difference on the galaxy page is one sample. The spread inside one arm is as large as the difference between the arms.
2. The GPU was not free for `base`. Other programs used it during parts of the `base` runs. This changes the times, not the tokens. Each comparison of time between the arms is weak, except the speed test on the idle machine.
3. A hang ended one sample. `looped` galaxy-1 shows 60 minutes. Its page passed at 884 s. A bash call that started headless Chrome did not return for 33 minutes.
4. The codec task was too hard for 160,000 tokens. Both arms failed 3 of 3. The task cannot separate the arms at this limit.
5. Two limits of the stack changed the runs. The output limit of 32,768 tokens cut two turns of `base` in the middle of a write. The thinking limit of 16,384 tokens stopped 68 turns.
6. Two rules of the galaxy task have no test: the color by speed and the trails. Only the blind score of one person covers them.
7. The limits of the checks are a choice. The author set them with the reference page and the task text. A different limit can give a different result. In this benchmark, the limits did not decide the result: no version was near a limit (Section 7). One check of one unstable page changed between two tests.
8. No internet, and Chrome without its sandbox. Both arms had the same conditions, but the conditions are different from a normal use. The agent could not read documentation. It could not use its cloud browser tool.
9. The author is an AI agent. It made the tasks, the tests, the limits and this text. The self-test and the event logs let you examine its work. No human examined each line.

## 13. Mistakes and repairs

| Nr. | Mistake | Effect | Repair |
|---|---|---|---|
| 1 | The runner crashed at the end of each `base` sample. It tried to copy the deliverable to a directory that did not exist. | The six run records of `base` were lost. The event streams were complete. | A helper that makes the directory. The run record is written before the copy. A test came first. The six records were made again from the event streams. |
| 2 | The speed test measured a cache hit. | The prefill speed was too high. The server had the prompt in its cache. | A different text for the measured request. The test stores the count of cached tokens. It fails when the count is above 5%. |
| 3 | The galaxy grader failed the reference page after a change. | All four physics checks were false for a good file. | The self-test found the error before the first sample. One line was wrong. |
| 4 | The zoom check was at its limit. | The reference page measured 1.20 for a limit of 1.20. | New procedure: pan first, six ticks of the wheel, a wait of 60 frames, a pass at 0.9 or at 1.12. |
| 5 | The codec grader gave full credit to a file without the export line. | A file could pass without the export that the task asks for. | The export is part of `clean`. A new known-answer file: `no-export`. |
| 6 | The codec grader gave a perfect ratio to an empty stream. | One file had the score 33.3% for 3 bytes. | The ratio counts only when zlib inflates the output. A new known-answer file: `empty-output`. |
| 7 | The summary table said "no export of the two functions" for two files that have the export line and do not load. | Two rows gave the wrong reason. | The table now says "the file does not load" and gives the error. |
| 8 | The self-test and the calibration script did not remove their temporary directories. | 20 directories stayed in the temp folder. | Both scripts remove the directory at the end. |

Items 5 and 6 came after the first tests of the codec files. Thus the author tested the twelve final files and all 77 saved versions again with the final grader. The galaxy grader was final before the first test.

## 14. How the design changed

1. API without an agent. The first design sent the task text to the API of the model, without an agent. The owner stopped this design: the benchmark must use the real stack. The generator is in `unused/gen.mjs`.
2. Pilot (`runs/pilot`). One sample, without a sandbox. It ended at the time limit after 33 minutes.
3. Pre-run (`runs/prerun`). Four samples of the `base` arm, with a time limit of 30 minutes. Two problems appeared: the runner crashed when a file disappeared during a directory listing, and 30 minutes were too short.
4. Final design. The sandbox permits Chrome with the flag `--no-sandbox`. The token limit is 160,000. The time limit is 60 minutes. The harness tolerates files that disappear.

## 15. Run it again

You need the shell commands `qwen4`, `qwen4-looped` and `pis`, Node 22 or later, and Google Chrome in `/Applications`. The model and the adapter must be in the local cache. `harness/agent.mjs` reads the aliases from `~/.zsh_aliases`; the path is in the file. The work directories go to `/tmp/qwen4-loop-work`.

```sh
# 0. Prove the tests before anything else (70 seconds)
node harness/selftest.mjs
node harness/libtest.mjs && node harness/supervisetest.mjs && node harness/sandboxtest.mjs

# 1. Start the server of one arm. Keep the log: a speed test reads it later.
source ~/.zsh_aliases
qwen4 > run/server-base.log 2>&1 &            # arm "base"
# qwen4-looped > run/server-looped.log 2>&1 & # arm "looped"
node harness/wait-ready.mjs --port 8123 --seconds 240

# 2. Start the watcher of the versions in the background
node harness/watch.mjs --arm base --samples galaxy-1,galaxy-2,galaxy-3,deflate-1,deflate-2,deflate-3 > run/watch-base.log 2>&1 &

# 3. Run the six samples, two at a time (approximately 80 minutes)
node harness/agent.mjs --arm base --concurrency 2

# 4. Stop the server. The tests need the processor. The speed tests need a machine without other load.

# 5. Test the final files and all the saved versions
node harness/grade.mjs --arms base --tasks galaxy,deflate --sample-list 1,2,3
node harness/versions.mjs

# 6. Speed tests: the server of this arm must run, and the machine must be idle
node harness/speed.mjs --arm base
node harness/agentspeed.mjs --arm base
node harness/serverspeed.mjs --arm base --log run/server-base.log

# 7. Score the pictures blind, then make the report
#    Look at results/shots/<code>.png. Do not open results/shots/map.json before the scores are in.
#    Write results/visual.json in this form: {"<code>": {"score": 0, "note": "..."}}
node harness/report.mjs     # writes results/summary.md
node harness/charts.mjs     # makes three charts in results/charts, as SVG and as PNG
node harness/charttest.mjs  # checks the three charts
```

Do the same for the other arm. The watcher stops by itself when each run record exists.

In a script, put `source ~/.zsh_aliases` on one line and the function or the alias on the next line. An alias is not known on the line that makes it.

A sample writes its files over the files of an older sample with the same name. Use other numbers (`--sample-list 4,5,6`) to keep the old results.

## 16. Where the files are

| Path | Content |
|---|---|
| `REPORT.md` | This report |
| `LOG.md` | A short record of the work |
| `results/summary.md` | All the tables, made by `harness/report.mjs` |
| `results/charts/` | Three charts of the results as SVG and PNG, made by `harness/charts.mjs`: the galaxy scores, the codec results, the server speed |
| `results/grades/<arm>/<task>-<number>.json` | The result of each test of each final file, with the run record |
| `results/versions/<arm>/<task>-<number>.json` | The result of each test of each saved version. It names the first version that passes. |
| `results/shots/` | Five screenshots with random names. `map.json` gives the sample of each name. |
| `results/visual.json` | The blind score of each screenshot |
| `results/speed-*.json`, `results/agentspeed-*.json`, `results/serverspeed-*.json` | The speed tests |
| `candidates/<arm>/<task>-<number>.html` or `.js` | The 12 final files |
| `versions/<arm>/<task>-<number>/<seconds>.<ext>` | The 77 saved versions |
| `runs/<arm>/<task>-<number>.*` | Event stream (`.events.jsonl`), run record (`.run.json`), sandbox profile (`.sandbox.sb`), error output (`.stderr.txt`) |
| `run/*.log` | Logs: server, agent batches, tests, self-test, unit tests, speed tests |
| `harness/` | The programs of the benchmark (22 files) |
| `tasks/galaxy/`, `tasks/deflate/` | Task text, reference file, known-answer files, grader |
| `unused/`, `runs/pilot`, `runs/prerun`, `candidates/prerun`, `versions/prerun` | Earlier designs. They are not part of the result. |

The script `harness/timewise.mjs` splits the time of one sample into the time of the model and the time of the tools: `node harness/timewise.mjs runs/base/galaxy-1.events.jsonl`.

## 17. What to do next

1. More samples of the galaxy page. Ten samples for each arm take approximately 2.3 hours for each arm, two at a time. This is the shortest way to settle the question of the quality.
2. A codec task at the correct level of difficulty, or a token limit of 320,000 for this one.
3. A time limit of the harness for each tool call. It prevents a hang of 33 minutes.
4. Tests for the two visual rules: the color by speed and the trails.
5. Other adapters. The configuration of the adapter has the value `max_trained_passes: 3`. If an adapter with three passes exists, the same benchmark can test it. It must be downloaded first.

## 18. Glossary

| Term | Meaning |
|---|---|
| Arm | One of the two ways to run the model: `base` or `looped` |
| Sample | One start of the agent on one task |
| Turn | One request to the model and the tool call that follows it |
| Output token | A token that the model makes. Thinking tokens are output tokens. |
| Thinking token | A token of the reasoning of the model, before its answer |
| Token limit | The maximum number of output tokens of one sample: 160,000 |
| Cut turn | A turn that stopped at the output limit of one request (32,768 tokens). Its tool call is lost. |
| Deliverable | The file that the task asks for |
| Version | A copy of the deliverable that the watcher saved when the file changed |
| Check | One test of the grader, with the result true or false |
| Pass | A file passes when all its checks are true |
| Grader | The program that tests the files of one task |
| Known-answer file | A file for which the expected result of each check is known |
| Self-test | The run of the grader on the known-answer files |
| Prefill | The work of the server on the input of a request, before the first output token |
| Decode | The work of the server that makes the output tokens, one after the other |
| Headless Chrome | Chrome without a window. A program controls it. |
| DevTools protocol | The protocol with which a program controls Chrome |
| Sandbox | A set of rules of macOS that limits what a process can do |
| Loop adapter | The extra weights that make layers 12 to 27 run two times |
| tok/s | Tokens per second |
