# Telegraf: configuration examples

Four input/output combinations, written for the parameters the release
accepts today (`agent`, `opcua`, `mqtt`, `extra-config`).

| # | Input | Output | How |
|---|-------|--------|-----|
| 1 | OPC UA | MQTT | native parameters |
| 2 | OPC UA | HTTP (Wendelin) | `opcua` + `extra-config` |
| 3 | MQTT | HTTP (Wendelin) | `extra-config` only |
| 4 | MQTT | MQTT (bridge) | `extra-config` only |

Status: case 1 is tested on a SlapOS node. Cases 2 to 4 are **not tested**.
They use standard Telegraf plugins (`outputs.http`, `inputs.mqtt_consumer`),
which are in the binary, but the parameters below have not been run
against a real Wendelin or a real broker.

Replace every `HOST`, `USER`, `PASSWORD` and `REFERENCE` placeholder.

## Request

Parameters are passed as one JSON file. The release uses `json-in-xml`
serialisation, so the CLI needs `--force-serialisation json-in-xml`:

```
slapos request telegraf_demo \
  https://raw.githubusercontent.com/notomio/hyperopenx_notom/main/telegraf/software.cfg \
  --type default \
  --node computer_guid=COMP-XXXX \
  --force-serialisation json-in-xml \
  --parameters-file params.json
```

Telegraf needs at least one input. Without one it stops with
`no inputs found`.

## Putting TOML in `extra-config`

`extra-config` is a string inside the JSON file. Write the TOML in its own
file and let `jq` insert it, so there is no escaping to do:

```
jq --rawfile extra extra.toml '. + {"extra-config": $extra}' base.json > params.json
```

## Case 1: OPC UA to MQTT (native)

`params.json`:

```json
{
  "agent": {"interval": "10s"},
  "opcua": {
    "endpoint": "opc.tcp://HOST:4840",
    "security-policy": "None",
    "security-mode": "None",
    "nodes": [{"name": "ServerStatus", "id": "ns=0;i=2259"}]
  },
  "mqtt": {
    "servers": ["mqtt://HOST:1883"],
    "topic": "plc/test",
    "username": "USER",
    "password": "PASSWORD"
  }
}
```

## Case 2: OPC UA to HTTP (Wendelin)

Keep `opcua`, leave out `mqtt`. `base.json`:

```json
{
  "opcua": {
    "endpoint": "opc.tcp://HOST:4840",
    "security-policy": "None",
    "security-mode": "None",
    "nodes": [{"name": "ServerStatus", "id": "ns=0;i=2259"}]
  }
}
```

`extra.toml`:

```toml
[[outputs.http]]
  url = "https://WENDELIN_HOST/erp5/portal_ingestion_policies/POLICY/ingest?reference=REFERENCE"
  method = "POST"
  username = "USER"
  password = "PASSWORD"
  data_format = "json"
  # Fluentd's Wendelin plugin does not verify the certificate either.
  insecure_skip_verify = true
  [outputs.http.headers]
    Content-Type = "application/octet-stream"
```

## Case 3: MQTT to HTTP (Wendelin)

Leave out both `opcua` and `mqtt`. `base.json`:

```json
{
  "agent": {"interval": "10s"}
}
```

`extra.toml`:

```toml
[[inputs.mqtt_consumer]]
  servers = ["mqtt://HOST:1883"]
  topics = ["plc/#"]
  username = "USER"
  password = "PASSWORD"
  data_format = "json"

[[outputs.http]]
  url = "https://WENDELIN_HOST/erp5/portal_ingestion_policies/POLICY/ingest?reference=REFERENCE"
  method = "POST"
  username = "USER"
  password = "PASSWORD"
  data_format = "json"
  insecure_skip_verify = true
  [outputs.http.headers]
    Content-Type = "application/octet-stream"
```

## Case 4: MQTT to MQTT (bridge)

`base.json` is the same as in case 3. `extra.toml`:

```toml
[[inputs.mqtt_consumer]]
  servers = ["mqtt://SOURCE_HOST:1883"]
  topics = ["plc/#"]
  username = "USER"
  password = "PASSWORD"
  data_format = "json"

[[outputs.mqtt]]
  servers = ["mqtt://DEST_HOST:1883"]
  topic = "bridged/{{ .Name }}"
  username = "USER"
  password = "PASSWORD"
  data_format = "json"
```

If the source and the destination are the same broker, the output topic must
not match the input topics, or Telegraf will read its own messages.

## Notes on Wendelin

What the Fluentd plugin of Nexedi (`fluent-plugin-wendelin`) sends, and what
the `outputs.http` examples above copy:

- `POST <streamtool_uri>/ingest?reference=<reference>`
- `Content-Type: application/octet-stream`
- HTTP basic authentication

Not copied: Fluentd sends its own binary encoding of the events. Telegraf
sends JSON here (it can also send `msgpack`). Check that whatever reads the
`reference` in Wendelin accepts that format.

`outputs.http` has one fixed URL, so one `reference` per output. For several
references, write several `[[outputs.http]]` blocks and route data to them
with `namepass` or `tagpass`.

---

# Proposal: typed `inputs` and `outputs`

**Not implemented.** This section shows the same four cases if the release
took lists of typed inputs and outputs, to compare the effort on the user's
side. The names of the keys are a first draft.

Shape:

- `inputs`: a list. Each item has a `type` (`opcua` or `mqtt`) and the fields
  of that type.
- `outputs`: a list. Each item has a `type` (`mqtt` or `wendelin`) and the
  fields of that type.
- `agent` is unchanged.
- An optional `name` on an input and an optional `from` on an output (list of
  input names) route data. With no `from`, an output receives everything.
- A separate `expert` software type would take a single `conf-text` (the whole
  `telegraf.toml`), like the Fluentd release.

Fields for `type: "wendelin"`: `streamtool-uri`, `reference`, `username`,
`password`, `insecure-skip-verify` (default `true`, as in Fluentd's plugin),
`data-format` (default `json`). The release would set the `Content-Type`
header and build the `/ingest?reference=...` URL itself.

## Case 1: OPC UA to MQTT

```json
{
  "inputs": [{
    "type": "opcua",
    "endpoint": "opc.tcp://HOST:4840",
    "security-policy": "None",
    "security-mode": "None",
    "nodes": [{"name": "ServerStatus", "id": "ns=0;i=2259"}]
  }],
  "outputs": [{
    "type": "mqtt",
    "servers": ["mqtt://HOST:1883"],
    "topic": "plc/test",
    "username": "USER",
    "password": "PASSWORD"
  }]
}
```

## Case 2: OPC UA to HTTP (Wendelin)

```json
{
  "inputs": [{
    "type": "opcua",
    "endpoint": "opc.tcp://HOST:4840",
    "security-policy": "None",
    "security-mode": "None",
    "nodes": [{"name": "ServerStatus", "id": "ns=0;i=2259"}]
  }],
  "outputs": [{
    "type": "wendelin",
    "streamtool-uri": "https://WENDELIN_HOST/erp5/portal_ingestion_policies/POLICY",
    "reference": "REFERENCE",
    "username": "USER",
    "password": "PASSWORD"
  }]
}
```

## Case 3: MQTT to HTTP (Wendelin)

```json
{
  "inputs": [{
    "type": "mqtt",
    "servers": ["mqtt://HOST:1883"],
    "topics": ["plc/#"],
    "username": "USER",
    "password": "PASSWORD"
  }],
  "outputs": [{
    "type": "wendelin",
    "streamtool-uri": "https://WENDELIN_HOST/erp5/portal_ingestion_policies/POLICY",
    "reference": "REFERENCE",
    "username": "USER",
    "password": "PASSWORD"
  }]
}
```

## Case 4: MQTT to MQTT (bridge)

```json
{
  "inputs": [{
    "type": "mqtt",
    "servers": ["mqtt://SOURCE_HOST:1883"],
    "topics": ["plc/#"],
    "username": "USER",
    "password": "PASSWORD"
  }],
  "outputs": [{
    "type": "mqtt",
    "servers": ["mqtt://DEST_HOST:1883"],
    "topic": "bridged/{{ .Name }}",
    "username": "USER",
    "password": "PASSWORD"
  }]
}
```

## Several sources, several references

This is the case that is hard today (several `[[outputs.http]]` blocks and
`namepass` filters to write by hand):

```json
{
  "inputs": [
    {"type": "opcua", "name": "press", "endpoint": "opc.tcp://PRESS:4840",
     "nodes": [{"name": "Counter", "id": "ns=2;s=Counter"}]},
    {"type": "mqtt", "name": "sensors", "servers": ["mqtt://HOST:1883"],
     "topics": ["sensors/#"]}
  ],
  "outputs": [
    {"type": "wendelin", "from": ["press"],
     "streamtool-uri": "https://WENDELIN_HOST/erp5/portal_ingestion_policies/POLICY",
     "reference": "REFERENCE_PRESS", "username": "USER", "password": "PASSWORD"},
    {"type": "wendelin", "from": ["sensors"],
     "streamtool-uri": "https://WENDELIN_HOST/erp5/portal_ingestion_policies/POLICY",
     "reference": "REFERENCE_SENSORS", "username": "USER", "password": "PASSWORD"}
  ]
}
```

## Impact

For the user:

- No TOML to write, no `jq` step, no escaping, for these four cases.
- Typos are caught by the JSON schema (`additionalProperties: false`)
  instead of making Telegraf stop at start.
- The structured form covers `opcua`, `mqtt` and `wendelin` only. Anything
  else needs the `expert` type, where the user writes the whole file.

For the release:

- `instance-input-schema.json` is rewritten (lists, one schema per type).
- `telegraf.toml.in` loops over the lists. Routing needs a tag on each input
  and `tagpass` on each output.
- The `tls-files` part in `instance.cfg.in` writes certificate files per
  input and per output (a name with an index), instead of one fixed
  directory per plugin.
- A second software type, with its own schemas, `software.cfg.json` entry and
  a template that only adds the `health` output.
- Tests for each type and for the routing.

Compatibility: the current top-level `opcua` and `mqtt` parameters would no
longer be accepted. The only known instance is the test one.
