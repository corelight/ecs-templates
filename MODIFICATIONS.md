# Modification notice

This directory contains BSD-3-Clause-licensed content from
[`corelight/ecs-templates`](https://github.com/corelight/ecs-templates).
The upstream baseline is commit `a4ea590`. The original Corelight
license and copyright notices remain with the source.

The pack includes these local Corelight changes.

1. Kept the full `corelight_ecs.py` installation path compatible with the
   local `ecs-mapping` and `ecs-logstash-mappings` components in this pack.
2. Added explicit mappings for asset classification and the official exported
   `anomaly.log` and `first_seen.log` contracts. Added a dedicated
   `anomaly_detection` index template and installer variables so direct ingest
   and Logstash produce identical arrays and keyword, double, integer, and
   boolean types. Sensor-internal `corelight_ad_*` logs are out of scope.
3. Added optional Intel, asset, host/software, Corelight cloud, and AWS VPC
   field mappings used by strict ES|QL controls and the derivative Corelight
   dashboards. Missing optional datasets can therefore render as no results
   instead of failing on unknown columns.
4. Added sanitized fixtures, component-composition and installer tests,
   cross-path schema-parity tests, and separate fresh/existing-deployment
   installation and rollback documentation.
5. Added explicit `suricata_corelight` mappings for raw alert rule/reference/
   XFF values, packet, payload, printable payload, top-level references/XFF,
   and custom rule identifiers. Long payload and raw-rule strings use
   `wildcard`; reference arrays and identifiers use `keyword`.
6. Clarified that a clean install creates the first Suricata backing index
    with current wildcard payload mappings and needs no post-install repair.
    Existing streams install the templates first and roll over only when the
    current backing index predates those mappings; ILM retains and retires the
    older backing indices normally.
7. Added an explicit shared YARA component mapping and dedicated index
    templates for `logs-corelight.yara_corelight-*` and
    `logs-corelight.yara_error_corelight-*`. The standard installer now
    resolves both data-stream suffixes and index patterns, so a clean install
    requires no manual YARA mapping or routing step.
8. Added deterministic `keyword` mappings for `host.address`,
    `rule.namespace`, and `rule.tags`. This stabilizes the official
    `asset_classification` and `yara_corelight` projections without changing
    any normalized field names used by existing dashboards or investigations.
    Extended tests to enforce these mappings and the Suricata packet/Smart-PCAP
    pivot contract.
9. Made the dedicated anomaly-detection mapping component self-contained by
    defining `es_stk_analyzer` and its required character filter and token
    filter in that component. Elasticsearch validates component templates
    independently, so relying on the general protocol mapping component caused
    a 400 response during clean installation. Added regression coverage that
    rejects components which reference this analyzer without defining it. The
    installer now also raises an error after a required upload exhausts its
    retries, preventing dependent resources from uploading and suppressing the
    misleading successful-finish message; explicitly ignored create-only
    conflicts remain nonfatal. Importing the installer for regression testing
    no longer starts an interactive installation.
10. Changed the packaged installer's default ingest and Logstash pipeline
    sources from the upstream Corelight downloads to the sibling
    `ecs-mapping` and `ecs-logstash-mappings` directories when they are present.
    Added pre-build validation for the anomaly-detection and both YARA routing
    variables. This prevents a clean pack install from silently selecting an
    upstream-only source, producing replacement warnings, and omitting the
    pack's dedicated routes. Documented that generated `last_run` content must
    be rebuilt after correcting the source.
