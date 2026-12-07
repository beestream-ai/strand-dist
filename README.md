# Strand 0.1.0

In-DataNode GPU time-series analytics for [Apache IoTDB](https://iotdb.apache.org), with
[TornadoVM](https://github.com/beehive-lab/TornadoVM). Strand runs clustering, anomaly detection and zero-shot
forecasting as IoTDB user-defined functions inside the DataNode, on the GPU, with a CPU fallback for every
device path.

| Function | What it does |
|---|---|
| `cluster_gpu`, `kshape_gpu` | k-Shape clustering of windows or series |
| `anomaly_gpu`, `vus_gpu` | TSB-AD anomaly detectors and the VUS accuracy metric |
| `jitcast_forecast` | Zero-shot forecasts with Chronos-2, Timestral and TiRex-2 |

Strand is distributed in binary form, under the Apache License 2.0 (`LICENSE` and `NOTICE`). The bundled open-source
libraries keep their own licences; see `THIRD-PARTY-NOTICES.md`.

## Get the distribution

`strand-0.1.0.tar.gz` holds the compiled functions, the deploy script, the benchmark client and scripts, and the
evaluation's documentation and results. Check and unpack it, then follow the steps below from the unpacked
directory:

```bash
shasum -a 256 -c SHA256SUMS      # or: sha256sum -c SHA256SUMS
tar -xzf strand-0.1.0.tar.gz
cd strand-0.1.0
```

## Contents of the archive

| Path | What it is |
|---|---|
| `lib/strand-0.1.0.jar` | The functions, in one jar for IoTDB's `ext/udf` |
| `lib/strand-bench-0.1.0.jar` | The benchmark client |
| `scripts/iotdb/deploy-udfs.sh` | Installs the jar, restarts the DataNode with TornadoVM and registers every function |
| `scripts/bench/`, `scripts/ainode/`, `python/`, `ainode/models/` | The benchmark runs, the AINode baselines and the analysis |
| `docs/functions.md` | Every function and its arguments |
| `docs/results.md`, `docs/ainode.md`, `results/iotdb/` | The evaluation against IoTDB's AINode, and its raw results |

## Requirements

* Apache IoTDB 2.0.11 (the `all-bin` release), and its `library-udf` release for the CPU fallback of
  `cluster_gpu`. Newer IoTDB releases are untested.
* JDK 22 or newer (tested with JDK 25), for the DataNode.
* TornadoVM 8.2.0, with `TORNADOVM_HOME` set: the CUDA backend on NVIDIA GPUs (tested on A100 and A10),
  Metal on Apple Silicon, OpenCL otherwise. Only the CUDA backend has been tested.
* For `jitcast_forecast`: model checkpoints, which you obtain yourself under their authors' licences, in one
  directory. Each checkpoint is an entry of that directory whose name starts with `chronos`, `timestral` or
  `tirex` (case is ignored); that name is the `model_id`:
  * Chronos-2: a subdirectory, such as `chronos-2`, with `config.json` and `model.safetensors` of
    [amazon/chronos-2](https://huggingface.co/amazon/chronos-2).
  * Timestral: a subdirectory, such as `Timestral-5M`, with `config.json` and `model.safetensors` of a
    Timestral checkpoint, such as
    [mistralai/Timestral-5M](https://huggingface.co/mistralai/Timestral-5M). Its licence grants no rights to
    companies above a revenue threshold; read it first.
  * TiRex-2: the checkpoint of [NX-AI/TiRex-2](https://huggingface.co/NX-AI/TiRex-2), converted to a single
    `.safetensors` file as described in jitCast's
    [installation guide](https://github.com/beestream-ai/jitCast/blob/main/docs/INSTALL.md#get-the-weights).
    Put the file itself in the directory, under a name such as `tirex2.safetensors`.
  A `model_id` may also be the absolute path of a checkpoint.

## 1. Install and start

Unpack the distribution, start IoTDB's ConfigNode, then run the deploy script:

```bash
export JAVA_HOME=/path/to/jdk-25 TORNADOVM_HOME=/path/to/tornadovm-8.2.0-cuda
$IOTDB_HOME/sbin/start-confignode.sh -d
JITCAST_MODELS=/path/to/checkpoints scripts/iotdb/deploy-udfs.sh lib/strand-0.1.0.jar $IOTDB_HOME
```

The script stops the DataNode, copies the jar into `$IOTDB_HOME/ext/udf/`, starts the DataNode with
TornadoVM's JVM options and registers every function, which can be used at once. `UDF_TIMING=FILE` writes
per-stage timings, and `EXTRA_JVM_OPTS` adds DataNode JVM options (see Settings). Copy IoTDB's
`library-udf` jar into `$IOTDB_HOME/ext/udf/` as well for the CPU fallback of `cluster_gpu`.

The script assumes a DataNode on the same host with IoTDB's defaults: it connects to `127.0.0.1:6667` as
`root` with password `root`. It stops the DataNode with IoTDB's `stop-datanode.sh`, which stops every DataNode
process on the host, not only the one in `$IOTDB_HOME`. On a host with another IoTDB, or with a changed port or
password, install by hand.

To do the same by hand:

```bash
cp lib/strand-0.1.0.jar $IOTDB_HOME/ext/udf/
IOTDB_JVM_OPTS="@$TORNADOVM_HOME/tornado-argfile --add-modules jdk.incubator.vector \
  -Dstrand.jitcast.models=/path/to/checkpoints -Dtornado.device.memory=16GB" \
  $IOTDB_HOME/sbin/start-datanode.sh -d
```

and register the functions. Tree model (UDTFs), in the default SQL dialect:

```sql
CREATE FUNCTION anomaly_gpu AS 'ai.beestream.strand.tsbad.UDTFAnomalyGPU'
CREATE FUNCTION vus_gpu     AS 'ai.beestream.strand.tsbad.UDTFVusGPU'
CREATE FUNCTION cluster_gpu AS 'ai.beestream.strand.kshape.UDTFClusterGPU'
CREATE FUNCTION kshape_gpu  AS 'ai.beestream.strand.kshape.UDTFKShapeGPU'
```

Table model (table functions), in the CLI with `-sql_dialect table`:

```sql
CREATE FUNCTION jitcast_forecast AS 'ai.beestream.strand.jitcast.JitcastForecast'
CREATE FUNCTION anomaly_gpu      AS 'ai.beestream.strand.tsbad.TableAnomalyGPU'
CREATE FUNCTION cluster_gpu      AS 'ai.beestream.strand.kshape.TableClusterGPU'
CREATE FUNCTION kshape_gpu       AS 'ai.beestream.strand.kshape.TableKShapeGPU'
```

In a cluster, install the jar, TornadoVM and the same JVM options on every DataNode; each uses its own GPU,
and a function runs on the DataNode that holds its input's region.

## 2. Query

```sql
-- tree model
SELECT anomaly_gpu(v, 'method'='sub_pca') FROM root.tsbad.f1
SELECT vus_gpu(score, label, v, 'output'='both') FROM root.tsbad.f1
SELECT cluster_gpu(s, 'l'='256', 'k'='8') FROM root.demo.d1

-- table model
SELECT * FROM anomaly_gpu(targets => (SELECT time, v FROM t WHERE device = 'd1'), method => 'sub_pca')
SELECT * FROM jitcast_forecast(targets => (SELECT time, s FROM fc WHERE device = 'd1'),
                               model_id => 'chronos-2', output_length => 96)
SELECT * FROM kshape_gpu(targets => (SELECT time, device, v FROM t) PARTITION BY device, l => 128, k => 4)

-- the result composes with SQL
SELECT device, max(score) FROM anomaly_gpu(
    targets => (SELECT time, device, v FROM t) PARTITION BY device, method => 'sub_pca')
GROUP BY device
```

The table-model examples name tables without a database: run them after `USE <database>`, or start the CLI
with `-sql_dialect table -database <database>`. The table functions themselves take no database prefix
(`anomaly_gpu(...)`, not `mydb.anomaly_gpu(...)`).

`docs/functions.md` lists every argument of every function.

## Settings

DataNode JVM options (`IOTDB_JVM_OPTS`, or `EXTRA_JVM_OPTS` for `deploy-udfs.sh`):

| Option | Default | Effect |
|---|---|---|
| `-Dstrand.gpu.slots=N` | 4 | Queries that use the device at once; each has its own plan and CUDA stream. 1 serialises them. |
| `-Dstrand.gpu.mode=auto\|cpu\|gpu` | `auto` | `auto`: device, CPU on failure. `cpu`: always CPU. `gpu`: device only, failures are errors. |
| `-Dstrand.gpu.retry.ms=MS` | 30000 | After a device failure, how long queries skip the device before trying it again. |
| `-Dstrand.jitcast.models=DIR` | none | Checkpoint directory for `jitcast_forecast`'s `model_id`; an absolute `model_id` needs none. |
| `-Dtornado.device.memory=SIZE` | TornadoVM's (4 GB) | Device heap. Raise it to keep several forecasting models and many compiled plans loaded. |
| `-Dstrand.udf.timing=FILE` | none | Appends the per-stage times of every call to `FILE`. |

To check that the functions run on the GPU, start the DataNode with `-Dstrand.gpu.mode=gpu`: a device failure
is then an error instead of a CPU fallback.

## Failure behaviour

* Device errors (TornadoVM out-of-memory, runtime and compilation errors, CUDA errors, a missing TornadoVM)
  fall back to the CPU and are logged; the device is skipped for `strand.gpu.retry.ms`.
* A host `OutOfMemoryError` is not caught.
* A crash in native code, such as the GPU driver, ends the DataNode, as any native fault in its JVM would.

| Symptom | Cause |
|---|---|
| `NoClassDefFoundError` for a TornadoVM class, every query on the CPU | The DataNode was started without `@$TORNADOVM_HOME/tornado-argfile`. |
| `jitcast_forecast`: "is not an absolute path and the DataNode has no -Dstrand.jitcast.models" | Set `strand.jitcast.models`, or pass an absolute `model_id`. |
| Forecasts fall back to the CPU, with "Unable to allocate" in the DataNode log | The device heap is full; raise `tornado.device.memory`. |
| `cluster_gpu` fails after a device error, naming the library-udf jar | IoTDB's `library-udf` jar is not in `ext/udf`. |
| `deploy-udfs.sh` waits and then fails to connect | The ConfigNode is not running. |

## Benchmarks

`docs/results.md` describes the evaluation against IoTDB's AINode and its results, which are in
`results/iotdb/`. The benchmarks compare the functions with AINode, so they need:

* the DataNode deployed with `UDF_TIMING=$TIMING_DIR/udf_timing.csv`;
* AINode started by `scripts/ainode/start-ainode.sh` with `STRAND_AINODE_TIMING=$TIMING_DIR/ainode_timing.csv`,
  and the baseline models registered by `scripts/ainode/build-models.sh` (its header lists the sources and
  checkpoints it needs);
* the [TSB-AD](https://github.com/TheDatumOrg/TSB-AD) univariate data (`TSB-AD-U`), and a CSV file whose
  `file_name` column lists the series to load from it;
* the k-Shape series, written by `python python/iotdb/validate_baselines.py kshape-data`.

Point the scripts at the benchmark client and IoTDB's client libraries, load the data once with the `load`
phase, then run the benchmarks:

```bash
export IOTDB_HOME=/path/to/iotdb HARNESS_CP="$PWD/lib/strand-bench-0.1.0.jar:$IOTDB_HOME/lib/*"
export TIMING_DIR=/path/to/timing   # where the DataNode (UDF_TIMING) and AINode write stage timings
export TSBAD_DIR=/path/to/TSB-AD-U TSBAD_LIST=/path/to/series.csv
scripts/bench/run-all.sh results/mine load
scripts/bench/run-all.sh results/mine latency series concurrency ingest
```

`scripts/bench/run-all.sh` and `scripts/bench/rounds.sh` describe their phases and environment in their
headers; `scripts/ainode/` installs and starts AINode with the baseline models in `ainode/models/`, and
`python/iotdb/` holds the analysis and validation scripts. The scripts for runs across several hosts are not
included.
