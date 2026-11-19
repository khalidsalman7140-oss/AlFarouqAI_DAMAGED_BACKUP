# AlFarouqAI

### Local-first AI tools. One unified Python interface. Bounded agent workflows.

**AlFarouqAI** is a lightweight Python toolkit that brings together AI utilities, local processing, machine-learning integrations, document workflows, language tools, and bounded agent capabilities through a unified interface.

Developed by **Khalid Salman — AI Solutions Engineering, Yemen**.

[PyPI](https://pypi.org/project/alfarouqai/) · [Source Code](https://github.com/khalidsalman7140-oss/AlFarouqAI) · [Arabic Documentation](README.ar.md)

---

## Installation

```bash
python -m pip install alfarouqai==0.3.0a1
```

Requires **Python 3.10 or later**.

The core package declares no mandatory runtime dependencies. Install optional integrations only when you need them:

```bash
python -m pip install "alfarouqai[ml]"
python -m pip install "alfarouqai[nlp]"
python -m pip install "alfarouqai[vision]"
python -m pip install "alfarouqai[documents]"
python -m pip install "alfarouqai[speech]"
python -m pip install "alfarouqai[api]"
```

For development:

```bash
python -m pip install "alfarouqai[dev]"
```

## Quick Start

```python
from alfarouqai import AI

result = AI(
    "حلل هذا النص",
    text="الذكاء الاصطناعي يساعد الطلاب على التعلم."
)

print(result.to_dict())
```

## What AlFarouqAI brings together

The project provides a unified interface and integration paths across several areas:

| Area | Capabilities |
|---|---|
| Arabic and NLP | Text processing and language workflows |
| Machine Learning | Data analysis, prediction and model-training workflows |
| Documents | Document and file-processing integrations |
| Vision | Image-processing and computer-vision integrations |
| Speech | Speech recognition and synthesis integrations |
| Retrieval | Retrieval-augmented generation (RAG) workflows |
| Agents | Bounded agent workflows and task orchestration |
| Local AI | Local model and compatible endpoint integrations |
| Developer Tools | CLI, API integrations and development utilities |
| Industrial & IoT | Software transport integrations for MQTT, serial and Modbus |

The project registry currently describes **64 capabilities**. The verification report distinguishes experimental paths from adapters that have not yet received full validation. A registered capability does not automatically mean that every external model, device, or service has been tested.

## Local Models and External Services

AlFarouqAI can work with an explicitly configured local model session or a compatible endpoint, including supported Ollama configurations.

Resource plans are guidance, not guarantees. Hardware compatibility depends on the actual device, drivers, model, memory, and installed dependencies.

No paid API or automatic model download is required by the core package.

## Optional Integrations

Install only the extras relevant to your workflow:

- `ml` — machine-learning and data tools
- `nlp` — natural-language processing
- `vision` — computer-vision utilities
- `documents` — document-processing libraries
- `speech` — speech-related integrations
- `semantic` and `vector` — semantic search and vector workflows
- `objects` and `local` — model-related integrations
- `onnx` and `tensorflow` — model-runtime integrations
- `api` — API service integrations
- `iot` and `industrial` — communication and industrial protocol integrations
- `gdrive` — Google Drive integration

Optional extras may require additional system libraries, model files, credentials, hardware, or external services.

## Documentation

- [English README](README.md)
- [Arabic README](README.ar.md)
- [English User Guide](USER_GUIDE_EN.md)
- [Arabic User Guide](USER_GUIDE_AR.md)
- [API Reference](docs/en/api.md)
- [Architecture](docs/en/architecture.md)
- [Capabilities](docs/en/capabilities.html)
- [Development Guide](docs/en/development.html)
- [Security Policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

## Verification and Limitations

This is an **Alpha release**. Test results apply only to the environments and configurations described in the project's verification reports.

Important limitations:

- GPU hardware and vendor-specific drivers have not been universally validated.
- Cloud-platform compatibility is not guaranteed.
- Image/video generation and the legacy `image.objects` adapter have not received full real-weight validation.
- PTY, MQTT and Modbus checks demonstrate software transport behavior; they are not physical certification of robots, PLCs or industrial installations.
- Model availability and performance depend on separately installed models and dependencies.
- Experimental capabilities should be validated in the intended environment before use.

**AlFarouqAI is not a medical, financial, credit, or safety-critical decision system.**

## Project Status

- Package: `alfarouqai`
- Current published version documented here: `0.3.0a1`
- Release stage: Alpha
- Python: `>=3.10`
- License: Apache License 2.0

## Author and License

Created and maintained by **Khalid Salman**, Yemen — AI Solutions Engineering.

The original project code and documentation covered by the license are distributed under the **Apache License 2.0**.

Third-party libraries, models, datasets, trademarks, and other external materials remain subject to their respective licenses and terms. The founder's personal image and identity materials are not automatically included in the software license. Private owner documentation is not part of the public package.

See [LICENSE](LICENSE), [NOTICE](NOTICE), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

**AlFarouqAI — Practical AI integration with clear boundaries.**
