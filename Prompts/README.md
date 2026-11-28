# Experiment prompts

Each text file contains the prompt wording supplied for the experiment. Common indentation from the pasted code has been removed. The judge template retains its two substitution fields.

| File | Configuration | Input and expected output |
| --- | --- | --- |
| 01_extract_failure_candidate.txt | RQ1 | One log chunk → JSON with contains_failure and failure_chunk |
| 02_generate_section_description.txt | RQ2 | One log section → a concise factual description |
| 03_extract_candidate_with_description.txt | RQ2 | One log chunk and its description → JSON with contains_failure and failure_chunk |
| 04_select_root_cause_candidate.txt | RQ1 and RQ2 | Failure candidates and their identifiers → one chunk_id |
| 05_judge_prediction.txt | Evaluation of both configurations | Ground truth followed by prediction → one integer (0, 1, or 2) |
