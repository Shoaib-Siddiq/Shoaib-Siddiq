# Hi, I’m Shoaib Siddiq

I build machine learning tools in Python. My favorite part is testing where they fail, from search results that miss the answer to classifiers that look better when the same message turns up twice.

### [Can a study assistant find the answer?](https://github.com/Shoaib-Siddiq/rag-study-assistant)

I compared keyword search with embeddings on 100 questions. BM25 found the right article more often, but BGE found the passage containing the evidence more often. Even then, the answer sometimes cut the evidence short.

[![Results for 80 answerable questions. BM25 and BGE found the right article 74 and 71 times, retrieved the labeled phrase 46 and 52 times, and kept it in the answer 33 and 40 times.](retrieval.svg)](https://github.com/Shoaib-Siddiq/rag-study-assistant/blob/main/PASSAGE_STUDY.md)

[Read the study](https://github.com/Shoaib-Siddiq/rag-study-assistant/blob/main/PASSAGE_STUDY.md) · [Inspect the questions](https://github.com/Shoaib-Siddiq/rag-study-assistant/blob/main/eval/passage_study.jsonl) · [Run the app](https://github.com/Shoaib-Siddiq/rag-study-assistant#run-locally)

### More experiments

| Project | What I found |
| --- | --- |
| [YuNet face detection](https://github.com/Shoaib-Siddiq/face-detection-yunet) | At 640×640, YuNet found faces in 273 frames versus 223 at 320×320. Throughput fell from 155 to 59 FPS on an Apple M4. |
| [SMS spam filtering](https://github.com/Shoaib-Siddiq/spam-email-classifier) | Keeping duplicate messages in the same fold lowered spam F1 from 0.940 to 0.933. |
| [Student performance](https://github.com/Shoaib-Siddiq/student-performance-prediction) | Lowering the failure threshold caught two more failures at the cost of three additional false alarms in 77 test cases. |
