# Results

The files below are the logs and reviews of Section 6 of the notebook, which writes the AI monthly commentary. Development period: 2007–2015, used to tune the prompts. Test period: 2016–2025, kept for the final evaluation. "Constrained" and "free" are the two versions of the prompt.

## Tuning the prompts (development period)

- `tuning_log.csv`: every text generated during tries 1 to 5, with the prompt, the problems found by the automatic checks and whether the text passed (Section 6.6). Try 1 stops at the end of 2012, and try 5 covers the constrained version only.
- `review_try1.csv` to `review_try5.csv`: the review of each try, made outside the notebook. Each text refused by the checks is classed as a false alarm (the text was right), a rule error (true, but against the writing rules) or a fact error (wrong), with a note. The reviews of tries 2 and 3 also list 20 errors that the checks missed.

## Second attempt and delivery

- `delivery_log.csv`: every attempt to write each month's commentary, for both versions and both periods: first attempt, second attempt or template, with the problems found by the checks and whether the text passed (Sections 6.7 and 6.8). This file was committed on 23 November 2026, before anyone read the test-period texts, and has not changed since ([history](https://github.com/quentin-garcia-3b1724235/canadian-banks-portfolio-analysis/commits/main/results/delivery_log.csv)).
- `second_attempt_test.csv`: a stress test of the second attempt, for information only, on the 75 texts of tries 2 to 5 with an error: 55 refused by the checks and 20 found by the reviews (Section 6.7).
- `delivery_log_run1.csv` and `second_attempt_test_run1.csv`: the first runs of these two files, before the second attempt was revised (amendment of 21 November 2026, Section 6.1), kept as a record.

## Test period

- `test_draws.csv`: the random draws, made once and then only read (Section 6.8): the 20 months read by hand, the order of the months for the blind comparison, and the side (A or B) of the model's text. They were first committed on 21 November 2026, in `data/` ([commit 99ff475](https://github.com/quentin-garcia-3b1724235/canadian-banks-portfolio-analysis/commit/99ff475cbb5dc5d312eeca502f390ec7ed40b046)), two days before the test-period texts, and moved here without change.
- `hand_review.csv`: the hand review of these 20 months, for both versions (Section 6.9).
- `blind_pairs.csv` and `blind_test.csv`: the first blind comparison, without the month shown above the texts. Only 7 pairs were judged before the amendment of 25 November 2026: they are kept as a record and do not count toward the decision.
- `blind_pairs_v2.csv` and `blind_test_v2.csv`: the blind comparison after this amendment, on the next 40 months of the same order, with the month shown above both texts (Section 6.9).
