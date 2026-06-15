# AI Building Blocks Demos — Meta Quest MR/VR Research Project

A Unity research project exploring real-time AI-powered perception in Mixed Reality (MR) and Virtual Reality (VR) environments using the **Meta Quest 3S** platform. Built on [Meta XR Core SDK v83+](https://developers.meta.com/horizon/documentation/unity/unity-ai-building-blocks-overview/) AI Building Blocks.

---

## Research Overview

This project investigates the development and deployment of a real-time object detection system for MR/VR environments. Leveraging the AI Building Blocks introduced in Meta XR Core SDK v83+ and Meta XR MR Utility Kit v83+, it explores how embedded AI capabilities can enhance spatial understanding and interaction within immersive environments.

Key areas of focus:
- **Passthrough Camera Access** for real-world scene perception
- **On-device object detection** using Unity Inference Engine (YOLO12n) and cloud-based HuggingFace providers
- **Context-aware MR interactions** where virtual content responds intelligently to detected real-world entities
- **LLM integration** for conversational AI and image analysis via Groq, OpenAI, Llama, and HuggingFace providers
- **Text-to-Speech (TTS)** synthesis via ElevenLabs
- **Performance analysis** targeting minimal latency on standalone head-mounted devices

The research contributes to advancing AI-driven perception in XR by demonstrating how SDK-level AI features can be used to build scalable, responsive, and context-aware MR/VR applications — with practical applications in intelligent assistance, interactive training simulations, and human–AI collaboration.

---

## System Requirements

| Requirement | Details |
|---|---|
| Unity | Unity 6 or newer |
| Headset | Meta Quest 3 or Quest 3S |
| SDK | Meta XR Core SDK v83+ |
| SDK | Meta XR MR Utility Kit v83+ |
| Connectivity | Stable internet connection required for cloud-based AI providers |

---

## Scenes

| Scene | Feature |
|---|---|
| `AIBuildingBlocksOnDevice` | Object detection using Unity Inference Engine (YOLO12n, on-device) |
| `AIBuildingBlocksOnCloud` | Object detection via HuggingFace cloud provider |
| `AIBuildingBlocksLLMs` | Conversational AI — LLM with passthrough camera image analysis |
| `AIBuildingBlocksTTS` | Text-to-Speech synthesis via ElevenLabs |

---

## Key Scripts

| Script | Description |
|---|---|
| `ObjectDetectionVisualizerV2.cs` | Renders 3D bounding boxes in world space by projecting detected 2D boxes using passthrough camera intrinsics and environment depth |
| `ObjectDetectionMetrics.cs` | Logs per-detection timing metrics for performance analysis |
| `ImageAnalysisController.cs` | Captures passthrough frames and sends them to an LLM agent for analysis; plays back the response via TTS |
| `QuestTMPKeyboard.cs` | On-device keyboard input for Quest controllers using TextMesh Pro |

---

## AI Providers Configured

| Capability | Provider |
|---|---|
| Object Detection | Unity Inference Engine (on-device, YOLO12n) |
| Object Detection | HuggingFace (cloud) |
| LLM | OpenAI |
| LLM | Groq |
| LLM | Llama |
| LLM | HuggingFace |
| Text-to-Speech | ElevenLabs |

---

## Demo

| Feature | Preview |
|:-:|:-:|
| **Object Detection** (On-Device & Cloud)<br>Scenes: `AIBuildingBlocksOnDevice`, `AIBuildingBlocksOnCloud` | |
| <img src="Docs/images/AIBuildingBlocks_ObjectDetection.gif" width="560"> | |
| **Conversational AI (LLM)**<br>Scene: `AIBuildingBlocksLLMs` | |
| <img src="Docs/images/AIBuildingBlocks_LargeLanguageModels.gif" width="560"> | |
| **Text-to-Speech (TTS)**<br>Scene: `AIBuildingBlocksTTS` | |
| <img src="Docs/images/AIBuildingBlocks_TextToSpeech.gif" width="560"> | |

---

## Getting Started

1. Clone this repository.
2. Open in **Unity 6** or newer.
3. Install **Meta XR Core SDK v83+** and **Meta XR MR Utility Kit v83+** via the Package Manager.
4. Configure your AI provider credentials in the `Assets/MetaXR/` provider assets (e.g. `LLMs_OpenAI_Provider.asset`).
5. Build and deploy to a **Meta Quest 3 or 3S** device.

---

## References

- [Meta AI Building Blocks Documentation](https://developers.meta.com/horizon/documentation/unity/unity-ai-building-blocks-overview/)
- [Meta XR Core SDK](https://developer.oculus.com/downloads/package/unity-integration/)
- [Unity Inference Engine (Sentis)](https://docs.unity3d.com/Packages/com.unity.sentis@latest)
