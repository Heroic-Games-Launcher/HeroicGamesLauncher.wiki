On system with hybrid graphic cards (NVIDIA Optimus and AMD CrossFire), some games may fail to detect the dedicated graphics card and use the integrated GPU incorrectly on Linux.

## DirectX games

When running a DirectX game, DXVK is used and it can [already automatically detect](https://github.com/doitsujin/dxvk/blob/master/src/dxvk/dxvk_instance.cpp#L322) the correct GPU to use. There's no need to change any setting in Heroic (the setting in the `Other` tab to force the use of these GPUs must be turned OFF).

## OpenGL games

OpenGL cannot reliably detect the correct GPU to use, and in these cases it is important to configure Heroic to force the use of the dedicated GPU.

## How to enable

A configuration can be found in the game's setting dialog > `Other` tab > "Force use of NVIDIA Optimus or AMD CrossFire GPU".

## List of GPUs that may need this

As mentioned above, you only need to set this IF you are running an OpenGL game AND IF you have a hybrid GPU hardware. Here's a list of GPUs from both NVIDIA and AMD:

### Nvidia Optimus

From: https://www.nvidia.com/en-us/geforce/technologies/optimus/supported-gpus/

- [GeForce GTX 1660 Ti Gaming Laptop](https://www.nvidia.com/en-us/geforce/gaming-laptops/gtx-1660-ti)
- [GeForce GTX 1650 Gaming Laptop](https://www.nvidia.com/en-us/geforce/gaming-laptops/gtx-1650)
- [GeForce GTX 10-Series Notebooks](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-10-series-notebooks)
- [GeForce MX130](https://www.nvidia.com/en-us/geforce/gaming-laptops/nvidia-geforce-mx130)
- [GeForce MX110](https://www.nvidia.com/en-us/geforce/gaming-laptops/nvidia-geforce-mx110) 
- [GeForce MX250](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-mx250)
- [GeForce MX230](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-mx230)
- [GeForce GTX 980](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-980)
- [GeForce GTX 980M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-980m)
- [GeForce GTX 970M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-970m)
- [GeForce GTX 965M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-965m)
- [GeForce GTX 960M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-960m)
- [GeForce GTX 950M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-950m)
- [GeForce 945M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-945m)
- [GeForce 940MX](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-940mx)
- [GeForce 940M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-940m)
- [GeForce 930MX](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-930mx)
- [GeForce 930M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-930m)
- [GeForce 920MX](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-920mx)
- [GeForce 920M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-920m)
- [GeForce 910M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-910m)
- [GeForce GTX 880M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-880m)
- [GeForce GTX 870M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-870m)
- [GeForce GTX 860M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-860m)
- [GeForce GTX 850M](https://www.nvidia.com/en-us/geforce/gaming-laptops/geforce-gtx-850m)

### AMD CrossFire

From: https://graphicscardhub.com/amd-crossfire/ and https://ccm.net/computing/hardware/2447-amd-crossfire-compatibility-chart/ (this links to a now non-existent official AMD list)

> Note that this list might not be complete, as there's no official AMD source available

- Radeon RX Vega 64
- Radeon RX Vega 56
- Radeon RX 590
- Radeon RX 580
- Radeon RX 570
- Radeon RX 560
- Radeon RX 480
- Radeon RX 470
- Radeon RX 460
- Radeon R9 380X
- Radeon R9 295X2
- Radeon R9 290
- Radeon R9 280X
- Radeon R9 280
- Radeon R9 270X
- Radeon R9 270
- Radeon R7 265
- Radeon R7 260X
- Radeon R7 260
- Radeon R7 250X
- Radeon R7 250
- Radeon R7 240
- Radeon HD 7970
- Radeon HD 7950
- Radeon HD 7870
- Radeon HD 7850
- Radeon HD 7770
- Radeon HD 7750
- Radeon HD 6990
- Radeon HD 6970
- Radeon HD 6950
- Radeon HD 6870
- Radeon HD 6850
- Radeon HD 6790
- Radeon HD 6770
- Radeon HD 6750
- Radeon HD 5970
- Radeon HD 5870
- Radeon HD 5850
- Radeon HD 5830
- Radeon HD 5770
- Radeon HD 5750
- Radeon HD 4870 X2
- Radeon HD 4850 X2
- Radeon HD 4890
- Radeon HD 4870
- Radeon HD 4850
- Radeon HD 4830
- Radeon HD 4770
- Radeon HD 4670
- Radeon HD 4650
- Radeon HD 4550
- Radeon HD 4350
- Radeon HD 3870 X2
- Radeon HD 3870
- Radeon HD 3850 X2
- Radeon HD 3850
- Radeon HD 3650
- Radeon HD 3470
- Radeon HD 3450
