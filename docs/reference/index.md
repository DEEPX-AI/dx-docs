---
title: Reference
description: Release notes, glossary, compatibility matrix, supported ONNX operators, the Python and C++ APIs, the config file keys and the command line tools of the DEEPX SDK.
---

# Reference

This section lets you look up a fact fast: what changed in a release, what a term means, which versions belong together, and the APIs, config keys and commands.

<div class="grid cards" markdown>

- :material-book-open-variant: **Glossary**

    ---

    Terms, abbreviations and old product names mapped to the names we use now.

    [:octicons-arrow-right-24: Glossary](glossary.md)

- :material-file-document-outline: **Release notes**

    ---

    What changed in each DEEPX SDK release, what is new and what is no longer supported.

    [:octicons-arrow-right-24: Release notes](release-notes.md)

- :material-check-circle: **Compatibility**

    ---

    Which component versions belong together, supported OS, Python and hardware, and how to check what you have installed.

    [:octicons-arrow-right-24: Compatibility](../get-started/compatibility.md)

- :material-vector-triangle: **Supported ONNX operators**

    ---

    The operators DX-COM compiles for the NPU, with the shape and attribute limits of each.

    [:octicons-arrow-right-24: ONNX operators](../compiler/onnx-operators.md)

- :material-language-python: **DX-RT Python API**

    ---

    Every public class and method of the `dx_engine` Python package.

    [:octicons-arrow-right-24: Python API](../runtime/python-api.md)

- :material-code-braces: **DX-RT C++ API**

    ---

    Every public class and method in the `dxrt` namespace.

    [:octicons-arrow-right-24: C++ API](../runtime/cpp-api.md)

- :material-file-cog-outline: **Config file reference**

    ---

    Every key of the DX-COM JSON config file, every preprocessing operation, and complete working examples.

    [:octicons-arrow-right-24: Config file reference](../compiler/config-reference.md)

- :material-console: **DX-RT command line tools**

    ---

    `dxparse`, `dxrun`, `dxcli`, `dxtop` and `dxbenchmark`: inspect models, test inference, benchmark and manage devices.

    [:octicons-arrow-right-24: Command line tools](../runtime/cli.md)

</div>

## In the product sections

Product specific references live next to the product:

| Reference | Where |
|---|---|
| `dx_com.compile()`, `PPUConfig`, `QMasterConfig` | [DX-COM Python API](../compiler/python-api.md) |
| Calling DX-RT from C# with P/Invoke | [C# through the C API](../runtime/csharp.md) |
| `dxmz` commands and model YAML keys | [dxmz CLI](../tools/model-zoo/cli.md), [YAML configuration](../tools/model-zoo/yaml-config.md) |
| GStreamer elements and their properties | [DX-Stream elements](../tools/stream/elements/index.md) |
| Environment variables, ports and licenses | [DX AI Studio reference](../tools/ai-studio/reference.md) |
