AMD

    Note: Following instructions have not been tested for Windows.

    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm5.4.2
    pip uninstall onnxruntime
    git clone https://github.com/microsoft/onnxruntime && cd onnxruntime
    ./build.sh --config Release --build_wheel --update --build --parallel --cmake_extra_defines CMAKE_PREFIX_PATH=/opt/rocm/lib/cmake ONNXRUNTIME_VERSION=$ONNXRUNTIME_VERSION onnxruntime_BUILD_UNIT_TESTS=off --use_rocm --rocm_home=/opt/rocm
    pip install build/Linux/Release/dist/*.whl


NVIDIA

If you are on windows, try [this detailed explanation](https://github.com/s0md3v/roop/issues/68#issuecomment-1567722709) or [this one](https://github.com/s0md3v/roop/issues/68#issuecomment-1572026325). One of them will most likely work for you. If you are on linux, well read on:

    install CUDA toolkit from [here](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
    install CUDNN from [here](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html)
    pip uninstall onnxruntime onnxruntime-gpu
    pip install torch torchvision torchaudio --force-reinstall --index-url https://download.pytorch.org/whl/cu118
    pip install onnxruntime-gpu


Mac

pip install onnxruntime-silicon

[Having trouble?](https://github.com/s0md3v/roop/wiki/Troubleshooting)
Intel

    pip uninstall onnxruntime
    install the intel-specific onnxruntime called [OpenVINO](https://onnxruntime.ai/docs/execution-providers/OpenVINO-ExecutionProvider.html#install)

[Having trouble?](https://github.com/s0md3v/roop/wiki/Troubleshooting)