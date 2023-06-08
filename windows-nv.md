for windows guys: 
1) install visual studio 2022 with desktop development C++ and python development (not sure about python development)
2) install python 3.10.x (any 3.10)
3) download the last version of roop
4) pip install virtualenv
5) virtualenv venv
6) start venv\scripts\activate.bat
7) pip install -r requirements.txt
that's for cpu (sometimes works for gpu for some reason)

if you want nvidia gpu to work:
don't go for cpu steps
1) install visual studio 2022 with desktop development C++ and python development (not sure about python development)
2) install cuda 11.7 (https://developer.nvidia.com/cuda-11-7-0-download-archive)
3) download cudnn 8.9.1 for cuda 11.x https://developer.nvidia.com/rdp/cudnn-archive
4) unpack cudnn over C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.7 with replacement
5) install python 3.10.x (any 3.10)
6) download the last version of roop
7) pip install virtualenv
8) virtualenv venv
9) start venv\scripts\activate.bat
10) pip install torch torchvision torchaudio --force-reinstall --index-url https://download.pytorch.org/whl/cu117
11) pip install -r requirements.txt

and yes, don't forget to download ffmpeg https://ffmpeg.org/download.html
and inswrapper_128.onnx https://drive.google.com/file/d/1eu60OrRtn4WhKrzM4mQv4F3rIuyUXqfl/view?usp=drive_link




---


I am no expert on how to do this, but if anyone needs help with getting it to work for the gpu, this is what I did from following through multiple issues in this. This is specifically for if GPU isn't working for you.

Download Visual Studio, and download the Python and C++ packages when installing.

For CUDA Toolkit, download version 11.6 (Download local one to be sure): https://developer.nvidia.com/cuda-11-6-0-download-archive?target_os=Windows&target_arch=x86_64&target_version=11&target_type=exe_local

Download CUDNN for 11.x: https://developer.nvidia.com/rdp/cudnn-download, go to archived releases and click on the 8.5 one released for 11.x

After downloading the CUDNN file, what you need to do is going into your program files and make a new folder called NVIDIA.
Inside NVIDIA, make a folder called CUDNN, inside that make a folder with the version number of CUDNN you installed. For me it was "v.8.5.0.96", so that's what the folder was named. In there, paste everything from the CUDNN zip. It should be bin, include, lib, and LICENSE.

Now I don't remember if I did anything else to make this work, but that's all the stuff I have done. Doing all this has gotten the program to open up for me, but I have not actually experimented with the program yet, but it most likely works.

Again, I'm not an expert at any of this so most likely technical questions I will not be able to answer

Edit: Forgot to say you also need to go on Windows Search, search "Environmental Variables", then click Environmental Variables again. Go to System Variables -> Path -> New -> Enter the directory of the bin file of CUDNN. For me it was "C:\Program Files\NVIDIA\CUDNN\v8.5.0.96\bin"



