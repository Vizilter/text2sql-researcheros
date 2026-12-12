# Which methods improve text-to-SQL accuracy when all questions refer to the same database?

Query hash `5b48b186a34354c2` · Run date 2026-12-12 UTC · 3 workers · 3 papers · Independent review 92/100

## Clusters

### Retrieving solved questions for the prompt

The generator receives SQL examples chosen for the current question from the same database.

#### BookSQL: A Large Scale Text-to-SQL Dataset for Accounting Domain

2024 · Rahul Kumar, Amar Raja Dibbu, Shrutendra Harsola, Vignesh Subrahmaniam, Ashutosh Modi · [Paper](https://doi.org/10.18653/v1/2024.naacl-long.28)

**TLDR.** GPT-4 receives the schema and the ten nearest training questions with their SQL answers.

**Ответ на вопрос.** On held-out templates, DFew+GPT4 returned the expected result in 67.2% of cases versus 7.6% for DIN-SQL+GPT4. The comparison covers complete prompting pipelines on a random 10% of the test set. Among models fine-tuned and evaluated on the full test set, RESDSQL achieved 54.4% execution accuracy, ahead of UniSAr (47.6%) and SEDE (44.3%).

**Цитаты.**

> DIN-SQL+GPT4 60% 85.3% 9.3% 0.63 7.6% 0.43 0.68
>
> — Строка базового метода в таблице 5. Первые два значения относятся к Spider. Для BookSQL далее приведены EMA, PCM-F1, EA, BLEU-4 и ROUGE-L.

> DFew+GPT4 - - 47.5% 0.89 67.2% 0.86 0.90
>
> — Строка динамического подбора примеров в той же таблице и с тем же порядком метрик.

#### PromptMind Team at EHRSQL-2024: Improving Reliability of SQL Generation using Ensemble LLMs

2024 · Satya Gundabathula, Sriram Kolar · [Paper](https://doi.org/10.18653/v1/2024.clinicalnlp-1.34)

**TLDR.** The system retrieves clinical question–SQL pairs and checks whether different models’ queries return the same result.

**Ответ на вопрос.** Adding examples retrieved by AnglE raised GPT-3.5’s RS0 from 32.84 to 66.98. Adding PubMedBERT raised it to 69.13, then including sample column values yielded 69.30. In a separate comparison, unanimous agreement improved RS10 from 40.53 for GPT-4 to 74.89 while reducing RS0 from 88.51 to 82.60. RS0 credits correct refusals as well as correct query results. Tables 2–4 do not explicitly identify the split used for each comparison.

**Цитаты.**

> No Few-shot 83.84 32.84 -440.06
>
> — Исходная строка таблицы 4 для GPT-3.5 без обучающих примеров в промпте.

> a match among all the results qualifies the query as correct.
>
> — В разделе 4.2 задан критерий принятия ответа ансамблем.

### Supervised training on database-specific examples

The model learns to generate SQL from paired questions and queries during fine-tuning.

#### Text-to-SQL in the Wild: A Naturally-Occurring Dataset Based on Stack Exchange Data

2021 · Moshe Hazoom, Vibhor Malik, Ben Bogin · [Paper](https://doi.org/10.18653/v1/2021.nlp4prog-1.9)

**TLDR.** The authors fine-tune T5 on Stack Exchange titles paired with SQL and vary model size and schema input.

**Ответ на вопрос.** Without schema text, increasing model size raised test PCM-F1 from 49.4 to 50.6 and test PCM-EM from 3.6 to 4.1. With schema text, PCM-F1 rose from 48.9 to 51.0 while PCM-EM fell from 4.5 to 3.3. These scores compare SQL components. Execution accuracy was unmeasured.

**Цитаты.**

> T5-Base 46.8 4.0 49.4 3.6
>
> — Базовая модель без схемы, таблица 5. Первые два числа — PCM-F1 и PCM-EM на валидации, следующие два — на тесте.

> T5-Large 48.2 4.0 50.6 4.1
>
> — Та же последовательность метрик для более крупной модели без схемы позволяет сравнить модели при одинаковом входе.

## Paper assignments

- **BookSQL: A Large Scale Text-to-SQL Dataset for Accounting Domain** — Retrieving solved questions for the prompt. Retrieval explains the primary assignment. The paper also compares supervised parsers.
- **Text-to-SQL in the Wild: A Naturally-Occurring Dataset Based on Stack Exchange Data** — Supervised training on database-specific examples. The experiments vary the capacity and input of a supervised generator.
- **PromptMind Team at EHRSQL-2024: Improving Reliability of SQL Generation using Ensemble LLMs** — Retrieving solved questions for the prompt. Retrieval is shared with BookSQL. One ensemble member also undergoes fine-tuning. Execution agreement is specific to this paper.

## Related Work

On both BookSQL and MIMIC-IV, prompts containing similar solved questions outperformed the baselines used in each study [1, 2]. On BookSQL’s seven-table accounting schema, GPT-4 given the schema and the ten nearest training examples returned the expected result for 67.2% of questions, compared with 7.6% for DIN-SQL with GPT-4. Both pipelines were evaluated on a random tenth of the test set, whose query templates were held out from training. The pipelines also differed in decomposition and correction, so the 59.6-point difference measures the whole prompting procedure [1]. On the MIMIC-IV demo database, adding retrieved examples to GPT-3.5 raised RS0 from 32.84 to 66.98. Combining the general and clinical retrievers raised it to 69.13. Neither study compared similarity-based retrieval with an equally sized random set of examples. RS0 gives credit both for a correct execution result and for recognizing an unanswerable question [2].

Training on the database’s own examples also helped. On BookSQL, RESDSQL, which ranks relevant tables and columns before generating a SQL skeleton and filling it in, improved from 10.8% to 51.5% exact match after fine-tuning. The paper reports execution accuracy only after fine-tuning, at 54.4% on the full test set, so the change on that metric is unknown [1]. On Stack Exchange, scaling a fine-tuned T5 from Base to Large raised test component-match F1 from 49.4 to 50.6 with question-only input. Appending the full schema had mixed effects across models and metrics, and the study did not evaluate execution results [3]. When wrong answers carry a high cost, a further option is to execute candidates from several models and return an answer only when all results agree. On MIMIC-IV, three-model agreement raised the error-penalized RS10 score from 40.53 for GPT-4 alone to 74.89, while RS0 fell from 88.51 to 82.60. The choice depends on whether the objective rewards answering more questions correctly or avoiding costly wrong answers [2].

### References

[1] [BookSQL: A Large Scale Text-to-SQL Dataset for Accounting Domain](https://aclanthology.org/2024.naacl-long.28/)

[2] [PromptMind Team at EHRSQL-2024: Improving Reliability of SQL Generation using Ensemble LLMs](https://aclanthology.org/2024.clinicalnlp-1.34/)

[3] [Text-to-SQL in the Wild: A Naturally-Occurring Dataset Based on Stack Exchange Data](https://aclanthology.org/2021.nlp4prog-1.9/)

## Similarity evidence

Both reviewers of the BookSQL–PromptMind pair identified retrieval of solved questions as a shared mechanism (2 of 2 votes, mean confidence 0.99). Both comparisons involving the Stack Exchange study received 0 of 2 similarity votes for the primary mechanism, despite overlap in supervised training. Confidence values express reviewer judgments.

