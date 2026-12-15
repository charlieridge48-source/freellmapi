# Model Verification Status

## Catalog integrity

- Signed catalog verification and catalog synchronization remain in use.
- Catalog, user, and discovered provenance are distinct.
- Catalog and operator-managed rows take precedence over discovered rows.
- Automatic catalog synchronization does not overwrite explicitly operator-managed state.

## NVIDIA Nemotron

| Model | Exact API ID | Documentation status | Live status |
|---|---|---|---|
| Nemotron 3 Nano 30B | `nvidia/nemotron-3-nano-30b-a3b` | ID appears in an official NVIDIA GenerativeAIExamples repository example; NVIDIA Build page not fetched in this environment | LIVE NOT VERIFIED |
| Nemotron 3 Super 120B | `nvidia/nemotron-3-super-120b-a12b` | ID appears in an official NVIDIA GenerativeAIExamples repository example; NVIDIA Build page not fetched in this environment | LIVE NOT VERIFIED |

Official references:

- https://build.nvidia.com/nvidia/nemotron-3-nano-30b-a3b
- https://build.nvidia.com/nvidia/nemotron-3-super-120b-a12b
- https://docs.api.nvidia.com/nim/reference
- https://github.com/NVIDIA/GenerativeAIExamples/blob/20729c2b259be8f6b5425f800528c7a96fa1ccb1/nemo/NeMo-Data-Designer/managed-service-tutorials/getting-started/1-the-basics.ipynb
- https://github.com/NVIDIA/GenerativeAIExamples/blob/20729c2b259be8f6b5425f800528c7a96fa1ccb1/community/5g-network-operator-agent/README.md

## Unknown metadata

The following were not claimed as verified without live or official response evidence:

- Live availability.
- Pricing and free-tier status.
- Current context limits.
- Maximum output limits.
- Live reasoning behavior.
- Live tool-call behavior.
- Live vision or multimodal support.
- Retirement status.

The bundled database baseline already contains both chat IDs as NVIDIA catalog rows. On a normally initialized database the discovery eligibility guard returns `catalog_managed`; model existence in the seed is not evidence that the remote API currently serves them.
