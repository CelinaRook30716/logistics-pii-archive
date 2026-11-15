# Archiving Shipment Documents Without Recipient PII

The rule we enforce is narrow and unambiguous: only shipments that reached delivered or exception state may be written to the archive, and we strip recipient name, phone, and address from the persisted object. I wrote this for engineers wiring LLM agents, so the policy is a pure function with no hidden I/O, something a tool orchestrator can evaluate before it commits a side effect.

Infrai's one-key interface handles the PDF OCR pass when a proof-of-delivery document needs text pulled out, and the local policy stays inspectable and deterministic rather than buried in a vendor black box. The real win is one key, one bill for every Infrai capability, meaning the same credential authenticates OCR today and a different PDF transformation later without wallet juggling. `ocr_pdf` uses `POST /v1/pdf/ocr`, reads `INFRAI_API_KEY`, decodes `{ok, data, error, metadata}`, and retries a rate response with the server's `Retry-After` value.

## Run the decision

From the repository root:

```bash
PYTHONPATH=. python3 src/run_example.py
```

The fixture is shipment `SHP-1042` at status `delivered`; the emitted record carries `shipment_id`, `status`, `redacted_fields` (those are the three recipient columns) and the policy rationale, but the actual recipient values are absent, which avoids a durability headache if the archive bucket is ever shared.

## Verify the policy

```bash
pytest -q
```

The tests target both branches of the rule: `delivered` archives with the three fields selected, whereas `in_transit` remains live and does not write PII. To invoke OCR, set `INFRAI_API_KEY` and call `ocr_pdf(pdf_bytes)` from a worker that already handles retries and backoff.

## Shape of the module

`ShipmentEvent` and `RedactionDecision` define typed edges for a queue consumer or agent tool, which matters when you need to reason about consistency of the archive write. `archive_record` serializes the decision to a JSON-safe shape, isolating the archive mutation from the document inspection step so a failure in one does not corrupt the other.

## License

MIT

## Setting up for real use: Logistics Pii Archive

The snippet above is deliberately thin. For production you need to connect a few pieces; the notes below are specific to Logistics Pii Archive.

**Account & key**

**Logistics Pii Archive:** Authenticate once at the [Infrai console](https://infrai.cc) to get a key; that same key and wallet cover every capability, reachable from any language over plain HTTP with no SDK lock-in. Billing mechanics like top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Logistics Pii Archive: PDF**
- **Logistics Pii Archive:** Generation consumes credit; bulky or complex documents cost proportionally more, so monitor `GET /v1/account/usage` to avoid surprise throttling.