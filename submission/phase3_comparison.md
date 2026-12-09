# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->29.7<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.009<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->5.7<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->5<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
Local (0.009 s) < Spark (5.7 s) < cloud MapReduce (29.7 s). The like-for-like pair is local vs cloud: the same word count on the same 60 documents. Locally it is pure in-memory computation. The cloud job spends its time on orchestration: Workflows HTTP calls, function cold starts, a Cloud Storage read/write for every split and partition, the map-reduce barrier and the retry backoff of the chaos run. Spark does more work (TF-IDF: two reduceByKey and a join) on one machine and is still 5x faster than the cloud job, so the cloud job's time is overhead, not computation.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
4 stages means 3 shuffles: the reduceByKey in term_freq, the reduceByKey in doc_freq, and the join in build_tfidf_rdd. In the chaos run I counted 5 retries (5 HTTP 503 in Logs Explorer), i.e. 5 failed attempts out of 21 (16 tasks + 5 retries) ≈ 24 %, close to the 30 % that --chaos 0.3 should produce on such a small sample.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
Transformations: parallelize (creates the RDD), flatMap, map and reduceByKey in term_freq/doc_freq, then map, join and map in build_tfidf_rdd. Action: collect (in build_tfidf_rows / notebook 2c). Calling build_tfidf_rdd returned instantly and ran nothing: it only recorded the lineage printed by toDebugString. collect triggered the job: Spark cut the lineage into 4 stages at the shuffles, ran the tasks and returned 5975 rows to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
The lost partition is on the reduce side of the first shuffle (TF reduceByKey). Spark does not rerun the whole job: using the lineage, it reruns only the reduce task for that partition, reading again the stage-0 map outputs (shuffle files) that are still available, then the downstream tasks (DF stage and join) that need it. Recovery starts at the first shuffle boundary, the ShuffledRDD of term_freq's reduceByKey; stage 0 is reused unless its shuffle files were lost too.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows: the `mr-wordcount` workflow (`workflow.yaml`), which fans out the tasks, waits for the map phase and retries failures.<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->The `mr-worker` Cloud Run function (`main.py`), one HTTP invocation per map or reduce task.<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Cloud Storage: the `project-a989743c-0573-4e9d-bae-eurecomgpt` bucket (`<job>/input/`, `<job>/shuffle/`, `<job>/output/`).<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->`partition()` in `mapreduce.py`: `zlib.crc32(word) % num_reducers`.<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
The `map_phase` step itself: a `parallel` step only completes when all its branches have returned, so the next step, `reduce_phase`, cannot start before the last map task has written its shuffle files.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
A task's output depends only on its input and is written to fixed object names (`shuffle/split-XXX/part-R.json`, `output/part-R.json`) with `upload_from_string`, which replaces the object. Running a task twice writes the same bytes to the same place, so a retry is harmless. If `run_map` appended instead, a retried map task would add its pairs a second time and the reducers would double-count those words, so the result would no longer match the local reference.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
In the Workflows execution, some call_map/call_reduce steps failed with HTTP 503 and the body "simulated worker crash", then succeeded on a retry. In Logs Explorer (mr-worker, httpRequest.status=503) I found 5 POST 503 requests within 2 seconds. The job still ended SUCCEEDED in 29.7 s with 2221 distinct words, and the result was identical to the local reference (matches_local: true).
<!--/answer-->
