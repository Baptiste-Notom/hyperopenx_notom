# beremiz-runtime

SlapOS software release of the headless runtime of
[Beremiz](https://github.com/beremiz/beremiz). It compiles and runs a PLC
program given as a gzipped project file.

It starts from `software/beremiz-runtime` of the official Nexedi `slapos`
repository and targets **Beremiz v1.6.2** (`b857b7f75`, 2026-11-07), which is
39 commits after the commit of the official release (`5e3a749da`,
2026-09-22).

Differences with the official release, all in [software.cfg](software.cfg):

- `extends` use the raw URLs of a fixed `slapos` commit
  (`5c42c75c1499456c1d0116933ca2b590e3b396dc`) instead of relative paths, so
  the folder works outside the `slapos` repository.
- `[beremiz-source]`: repository `beremiz/beremiz`, revision `v1.6.2`.
- `open62541`: v1.5.9 instead of v1.3.17 (section `[open62541-1.5]`, was
  `[open62541-1.3]`). Beremiz 1.6.2 moved to 1.5.9 (commit "open62541
  v1.3.7->v1.5.9") and its CI builds it with `UA_ENABLE_ENCRYPTION=OPENSSL` and
  position independent code, as a static library. The v1.3 patch, the
  MQTT-C clone and the PubSub options of the official section are dropped.
  The layout `build/bin/libopen62541.a` and `OPEN62541_PATH` are kept: Beremiz
  1.6.2 still finds open62541 that way (`util/paths.py`, `opc_ua/client.py`).
- `matiec`: commit `01a3a6c0c` (the one of the Beremiz 1.6.2 CI) instead of
  `3a41303bc` of the `slapos` component.

The instance files (`instance.cfg.in`, the schemas, `software.cfg.json`) are
unchanged, and `buildout.hash.cfg` is the official one.

## Status

**Not built yet.** Nothing in this folder has been compiled. What was checked
without building: the 12 `extends` URLs answer, `software.cfg` parses, the md5
of `instance.cfg.in` matches `buildout.hash.cfg`, the md5 sums of the
open62541 and matiec archives were computed from the downloads.

Open points, in order of risk:

- The `open62541` v1.5.9 section is written from the Beremiz CI, not tested
  with the `slapos` toolchain (`cmmi`, `openssl` from `slapos`). The base
  section `[open62541]` of the component also builds `mbedtls` as a
  dependency, which this section does not use.
- The new matiec commit has not been checked against the `slapos` build recipe
  (`autoreconf -i`, `make`).
- The Python eggs of `[python-interpreter]` and `[versions]` are those of the
  official release. Between the two Beremiz commits only `asyncua` and
  `autobahn` changed in `requirements.txt` (from pinned git commits to the
  released versions). `requirements_pinned.txt` of 1.6.2 lists newer versions
  (for example `asyncua==2.1.0`, `autobahn==26.7.1`) than what is pinned here.
- `[nevow-py3-source]` is at the same commit as in the Beremiz
  `requirements.txt`.

## Use

The URL of the software release is the raw URL of `software.cfg` at a fixed
commit:

```
https://raw.githubusercontent.com/notomio/hyperopenx_notom/<commit>/beremiz-runtime/software.cfg
```

Software type: `default`. The serialisation is `xml`, so the parameters are
plain key-value pairs:

| Parameter | Description |
| --- | --- |
| `runtime_plc_url` | http(s) address of the gzipped PLC project file |

`instance.cfg.in` also reads `runtime_plc_md5sum`, which is not in
`instance-input-schema.json`. That is how the official release is.

The instance publishes `beremiz_runtime_url` (port 8009).

## Not included

The `tests/` folder and `software-dev.cfg` of the official release are not
copied.
