Qt handles user configuration per device, so the repository must be set up on cloning. The latest release is self-contained and requires no setup.

This program uses Assimp to load and parse models as it was developed before Qt3DRender was out. Inside the repo you can find Assimp’s 5.2.5 version resources compiled for both debug and release configurations and for both 32 and 64-bit architecture. In order to target all 4, the .pro file handles where .lib files are located.

![.pro file](https://user-images.githubusercontent.com/9050447/197530867-7d5ef21d-3e6f-4e84-b4d9-a9035d6bb4ca.png)

But in order to access Assimp’s .dll files, we must set up the project to look at the working directory and build somewhere with access to Models folder:
![win32](https://user-images.githubusercontent.com/9050447/197530728-f70c0771-363a-4ce6-883e-15ffe7f348c0.png)
![win64](https://user-images.githubusercontent.com/9050447/197531867-3902bfb8-069e-4c37-9a49-0062f4b383dc.png)


