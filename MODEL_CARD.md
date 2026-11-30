# AI commentary: model card

This card describes the system that writes the monthly commentary of the six-bank portfolio (Section 6 of the notebook): what it is for, how it works, how it was tested, and its limits.

## Model details

- **Task:** write a short monthly commentary on the portfolio, from figures computed by the code.
- **Language model:** Qwen/Qwen3.5-4B (revision 851bf6e), used as it is, without fine-tuning. It runs in Google Colab on the free T4 GPU, in float16, with greedy decoding (no sampling), at most 200 new tokens, and thinking mode turned off.
- **Design:** the code computes the facts and the comparisons. The model writes the sentences with placeholders such as [PORTFOLIO_1M], and the code fills in every number. The model never sees or writes a number.
- **Safety net:** automatic checks on every text. If a text fails, the model gets one second attempt, with the problems listed in plain English. If the second attempt fails too, a fixed template is used. Every attempt is logged in `results/delivery_log.csv`.
- **Developed by:** Quentin Garcia, as part of this portfolio project. The code is under the MIT licence; the model has its own licence (see its Hugging Face page).

## Uses

- **Intended use:** a first draft of the monthly commentary that a portfolio team could send to financial advisors, read and approved by a person before it is sent.
- **Out of scope:** investment advice or forecasts; publishing without a human review; other portfolios, asset classes or languages without new tests.

## Data

- **Facts for each month (Section 6.2):** the returns of the portfolio and of the market (XIC) for the month and the last 12 months, the portfolio's 12-month volatility and its usual level, and the banks with the highest and lowest 12-month returns.
- **Development period:** 2007–2015 (108 months), used to tune the prompts.
- **Test period:** 2016–2025 (120 months), kept for the final evaluation. The protocol was written before any test (Section 6.1), and the 20 months for the hand review were drawn at random, with a fixed seed, before any text was generated.

## Evaluation

- **Automatic checks (Section 6.4):** 50 to 80 words in exactly four sentences, in a fixed order; every required figure present and no other number; the sign and direction of every return and comparison match the facts; the best and worst banks named with their returns; no gaps such as "by 2 points", since gaps are not among the facts; word lists against advice, forecasts and invented causes. The template passes all the checks, and deliberately wrong texts are caught.
- **Development (Section 6.6):** after five tries, the frozen prompt passed the checks at the first attempt in 107 of 108 months. This figure is optimistic, since it is the best of several tries on the same months.
- **Test period (Sections 6.7 and 6.8):** all 120 texts passed the checks at the first attempt; no second attempt or template was needed.
- **Stress test:** the second attempt was tried on the 75 texts of tries 2 to 5 with an error. It fixed 28 of them, then 60 once it had been revised on these same texts (amendment of 21 November 2026), so 60 is optimistic. With the frozen prompt, it was never needed on the test period, so it has not been tested on new months.
- **Hand review (Section 6.9):** no false statement and no broken rule in the 40 texts reviewed (20 random test months, two versions). A second review by an AI assistant found none either.
- **Blind comparison (Section 6.9):** the first 7 pairs, shown without the month, all went to the template. The protocol was then amended (25 November 2026) to show the month above both texts, as in use. In the 40 new pairs, with the sides drawn at random, the model's text was preferred every time (chance of this by luck: below 0.0001). The only judge was the author, who also wrote the template.

## Bias, risks and limitations

- **One judge and a small sample.** The only judge also wrote the template, and only 20 months were read by hand. The template always uses the same wording, so the judge could recognize it: drawing the sides at random did not hide which text came from the model.
- **The test months are older than the model.** The model may have read about 2016–2025 during its training. Since it never writes a number and the checks forbid causes and context, this risk is limited, but a test on months after the model's release would be stronger.
- **The checks cover facts, not style.** Some wording reads oddly: "RBC achieved the highest twelve-month return of -12.7%" is correct, since RBC lost the least, but awkward for a loss.
- **The model writes "this month"** instead of the month's name, so the month must be shown above each text.
- **English only**, and tested on this portfolio only.

## Recommendations

- Keep the automatic checks, the second attempt and the template as a backup.
- Show the month above each text.
- Have a person read and approve each text before it is sent.
- Keep the model revision pinned and log every attempt, so that any text can be traced and generated again.

## Contact

Quentin Garcia — [LinkedIn](https://www.linkedin.com/in/quentin-garcia-3b1724235)
