# ToRe

## Learning When to Recur: Token-Adaptive Recursion for Imbalanced Ophthalmic Domain Incremental Learning

This repository accompanies **ToRe**, a rehearsal-free and parameter-efficient framework for ophthalmic domain incremental learning under class imbalance, label distribution shift, and imaging-style variations.

## Method overview

ToRe builds on frozen ophthalmic foundation models and combines three components:

- **Token-adaptive recursion:** a learned gating module selects tokens for further refinement within a recursion loop, while unselected tokens retain their current states.
- **Parameter isolation:** domain-specific modules are trained separately while the backbone and previously learned modules remain frozen.
- **Domain identification:** features from the frozen backbone are matched to stored domain keys to select a module at inference, without requiring a test-time domain label.

The current manuscript evaluates ToRe on three ophthalmic benchmarks covering nine datasets: diabetic retinopathy grading, age-related macular degeneration classification, and OCT B-scan multi-label biomarker prediction.

## Code availability

The implementation and supporting documentation are being organized and are **not yet publicly released**. We plan to upload the code after manuscript submission. This repository currently provides the project overview; training and evaluation instructions will accompany the code release.

