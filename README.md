# Cantaê AI models

A mirror of the AI models that [Cantaê](https://cantae.app) downloads on first run, exactly as their authors published them. The app tries this mirror first and the original publication next, and keeps a file only when its size and SHA-256 match its catalog.

Each model is a release, and a release is never changed: a new version of a model gets a new tag. Each release lists its source, license and the SHA-256 of every file.

| Release | Model | Source | License |
|---|---|---|---|
| `kim-vocal-2` | MDX-Net Kim_Vocal_2 | [Ultimate Vocal Remover](https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models) | MIT |
| `uvr-mdxnet-kara-2` | MDX-Net UVR_MDXNET_KARA_2 | [Ultimate Vocal Remover](https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models) | MIT |
| `uvr-mdxnet-1-9703` | MDX-Net UVR-MDX-NET 1 (9703) | [Ultimate Vocal Remover](https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models) | MIT |
| `spleeter-2stems-fp16` | Spleeter 2 stems, ONNX FP16 | [sherpa-onnx](https://huggingface.co/csukuangfj/sherpa-onnx-spleeter-2stems-fp16) | Spleeter by Deezer Research, MIT; ONNX export Apache-2.0 |
| `rmvpe` | RMVPE | [RVC](https://huggingface.co/lj1995/VoiceConversionWebUI) | MIT |
| `parakeet-tdt-0.6b-v3-int8` | NVIDIA Parakeet-TDT 0.6B v3, ONNX int8 | [onnx-asr export](https://huggingface.co/istupakov/parakeet-tdt-0.6b-v3-onnx) | CC-BY-4.0 (NVIDIA) |

All credit for the models goes to their authors.
