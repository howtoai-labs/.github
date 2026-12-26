# Contributing

HOW TO AI Labs publishes tests of AI tools, models and hardware. **We test. You verify.** Contributions that help verify — or disprove — our results are the most valuable ones.

## Welcome
- **Reproductions**: you followed an experiment and got the same or a different result (use the *Reproduction issue* form).
- **Benchmark results** measured on your hardware (use the *Benchmark result* form).
- **Documentation corrections** backed by an official source or a reproducible measurement.
- Improvements to templates and the methodology.

## Rules
1. **Evidence first.** Every factual statement needs an official source (URL + date read) or a recorded measurement. If something is not known, write "Unknown".
2. **No invented numbers.** No estimates presented as measurements, no fake stars, followers or results.
3. **Failures count.** Failed and partial runs are reported, not removed.
4. **Privacy.** Never commit tokens, API keys, e-mail addresses, account/Drive/Cloudflare IDs, local file paths, private repository names, unredacted screenshots, notebooks with outputs or archives.
5. **Third-party code** keeps its original license and notices. Patches to third-party code go in `patches/` with the upstream license and a modification notice.
6. **Status fields** (`status`, `qa_status`) change only with a QA report.

## Process
1. Open an issue first for anything larger than a typo.
2. Fork, branch, and open a pull request using the template.
3. CI runs a standard-library validation script (metadata + privacy patterns). It must pass.
4. A code owner reviews. Experiment results additionally need an independent QA review before their status can change.

## Licensing of contributions
By contributing you agree that code is released under the MIT License and documentation under CC BY 4.0, as stated in each repository.
