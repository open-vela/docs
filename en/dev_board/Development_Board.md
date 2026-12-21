# openvela Development Board Examples

[ English | [简体中文](../../zh-cn/dev_board/Development_Board.md) ]

> This page lists openvela development board porting examples. For boards / products that have passed openvela official compatibility certification (XTS), see [openvela Compatibility-Certified Boards](./Certified_Board.md).

| Manufacturer       | Board Model                                                                                                                   | Chip Model                                                                                                | Porting Guide                                                                                                                             | Typical Application Scenarios                                            | Board Support                                                                                |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| STMicroelectronics | [STM32H750B-DK](https://www.st.com/en/evaluation-tools/stm32h750b-dk.html)                                                    | [STM32H750XB](https://www.st.com/en/microcontrollers-microprocessors/stm32h750xb.html)                    | [Deploy openvela on STM32H750](../quickstart/development_board/STM32H750.md)                                                              | Smart Home, Industrial Control, Medical Electronics                      | [ST MCU China Support](mailto:mcu.china@st.com)                                              |
| STMicroelectronics | STM32F411CEU6                                                                                                                 | [STM32F411CE](https://www.st.com/en/microcontrollers-microprocessors/stm32f411ce.html)                    | [Blink an LED with openvela on STM32F411](../quickstart/development_board/STM32F411.md)                                                   | IoT, Industrial Automation                                               | [ST MCU China Support](mailto:mcu.china@st.com)                                              |
| Espressif          | [ESP32-S3-EYE](https://www.espressif.com/en/dev-board/esp32-s3-eye)                                                           | [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3)                                           | [Port openvela to the ESP32-S3-EYE Dev Board](../quickstart/development_board/ESP32-S3-EYE.md)                                            | AIoT, HMI, Smart Home                                                    | [Espressif Developer Community](https://www.espressif.com/en/contact-us/technical-inquiries) |
| Espressif          | [ESP32-S3-BOX](https://www.espressif.com/en/news/ESP32-S3-BOX_video)                                                          | [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3)                                           | [See: Port openvela to the ESP32-S3-EYE Dev Board](../quickstart/development_board/ESP32-S3-EYE.md)                                       | AIoT, HMI, Smart Home                                                    | [Espressif Developer Community](https://www.espressif.com/en/contact-us/technical-inquiries) |
| Bestechnic         | [BES2600WM MAIN BOARD V1.1](https://www.fortune-co.com/index.php?s=/Cn/Public/singlePage/catid/176.html)                      | BES2600WM-AX4F                                                                                            | [Readme](../../../../../vendor_bes/blob/dev-ai-contest-2026/boards/best2003_ep/aos_evb/Readme)                                            | Smart Wearables, AI Toys                                                 | [Contact Distributor](https://www.fortune-co.com/Tech/projectDetail/id/64.html)              |
| Flagchip           | [FC7300F8M-EVB](https://www.flagchip.com.cn/Pro/3/3.html)                                                                     | [FC7300F8MDT](https://www.flagchip.com.cn/Pro/3/3.html)                                                   | [openvela Running Guide for FC7300F8M-EVB](../quickstart/development_board/fc7300f8m_evb_guide.md)                                        | Domain/Zonal Controllers, ADAS, BMS, Motor Control, etc.                 | [Contact Distributor](https://www.flagchip.com.cn/Pro/3/3.html)                              | [Contact Distributor](https://www.flagchip.com.cn/Pro/3/3.html)        |
| Infineon           | [TC4D9-EVB](https://itools.infineon.com/aurix_tc4xx_code_examples/documents/Board_Users_Manual_TriBoard-TC4X9-COM-V2_0_0.pdf) | [AURIX ™ TC4x](https://www.infineon.cn/products/microcontroller/32-bit-tricore/aurix-tc4x/tc4dx#products) | [openvela Running Guide for TC4D9-EVB](../quickstart/development_board/tc4d9_evb_guide.md)                                                | Vehicle Motion Controllers, Zonal Controllers, Automotive Gateways, etc. | [Contact Distributor](https://www.infineon.cn/contact-us/where-to-buy)                       | [Contact Distributor](https://www.infineon.cn/contact-us/where-to-buy) |
| LCKFB              | [Huangshan Pi](https://wiki.sifli.com/board/sf32lb52x/SF32LB52-%E9%BB%84%E5%B1%B1%E6%B4%BE.html)                              | SiFli SF32LB52                                                                                            | [Huangshan Pi (SF32LB52) Board README](../../../../../vendor_sifli/blob/dev-ai-contest-2026/boards/sf32lb52/lckfb_huangshan_pi/README.md) | Smart Wearables, AI Toys, Interactive Panels, Maker Prototyping          | [LCKFB Dev Board Community](https://lckfb.com/)                                              |

## Hardware Newly Adapted in the openvela AI Hardware Contest

> The chips and boards below were adapted by participants of the 2026 openvela AI Hardware Global Developer Contest, one board per row. "New chip" means openvela did not support the chip before the contest; "new board on a supported chip" means the chip was supported and the team got openvela running on a new board. The code lives in each team's contest repository and has not been merged into the openvela mainline. See each repository's README for build steps.

<table>
  <thead>
    <tr>
      <th>Chip Vendor</th>
      <th>Chip Platform</th>
      <th>Board Model</th>
      <th>Adaptation Scope</th>
      <th>Code Repositories</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">Rockchip</td>
      <td>RK3576</td>
      <td>KICKPI-K7</td>
      <td>New chip. openvela boots on the board, either as the only OS or alongside Linux on some of the cores. One port adds USB host support.</td>
      <td><a href="https://github.com/open-vela/contest2026_062_PharosTech">contest2026_062_PharosTech</a><br><a href="https://github.com/open-vela/contest2026_290_dairoot">contest2026_290_dairoot</a><br><a href="https://github.com/open-vela/contest2026_423_nanshannan">contest2026_423_nanshannan</a><br><a href="https://github.com/open-vela/contest2026_483_yuanxinshixisheng">contest2026_483_yuanxinshixisheng</a></td>
    </tr>
    <tr>
      <td rowspan="2">RK3506</td>
      <td>HD-RK3506-EVM</td>
      <td>New chip. Chip support written from scratch; openvela boots on the board.</td>
      <td><a href="https://github.com/open-vela/contest2026_309_MingchengNetworkStudio">contest2026_309_MingchengNetworkStudio</a></td>
    </tr>
    <tr>
      <td>Luckfox Lyra Zero W</td>
      <td>New chip. openvela boots to the command line (NSH).</td>
      <td><a href="https://github.com/open-vela/contest2026_274_Dogking">contest2026_274_Dogking</a></td>
    </tr>
    <tr>
      <td>RV1103</td>
      <td>Luckfox Pico Mini</td>
      <td>New chip. openvela boots to the command line (NSH).</td>
      <td><a href="https://github.com/open-vela/contest2026_274_Dogking">contest2026_274_Dogking</a></td>
    </tr>
    <tr>
      <td>RK3588</td>
      <td>RK3588 EVB7 V11</td>
      <td>New chip. openvela runs on the main cores and on the small Cortex-M0 coprocessor, alongside Linux.</td>
      <td><a href="https://github.com/open-vela/contest2026_160_xiangyonghusuoxiangdui">contest2026_160_xiangyonghusuoxiangdui</a></td>
    </tr>
    <tr>
      <td>Allwinner</td>
      <td>A733</td>
      <td>Radxa Cubie A7Z</td>
      <td>New chip. openvela boots to the command line with all 8 cores and 4 GiB RAM in use.</td>
      <td><a href="https://github.com/open-vela/contest2026_274_Dogking">contest2026_274_Dogking</a></td>
    </tr>
    <tr>
      <td rowspan="4">Beken</td>
      <td rowspan="4">BK7258</td>
      <td>BK7258 DevKit</td>
      <td>New chip. Chip and board support written from scratch; openvela boots, and Wi-Fi networking works.</td>
      <td><a href="https://github.com/open-vela/contest2026_098_zhanshangxingguang">contest2026_098_zhanshangxingguang</a><br><a href="https://github.com/open-vela/contest2026_272_tokenwujixian">contest2026_272_tokenwujixian</a></td>
    </tr>
    <tr>
      <td>Tuya T5-Board</td>
      <td rowspan="2">New chip. openvela runs on all three cores of the chip, with over-the-air (OTA) updates; one port shared by three boards.</td>
      <td rowspan="2"><a href="https://github.com/open-vela/contest2026_135_yongwangzhiqian">contest2026_135_yongwangzhiqian</a></td>
    </tr>
    <tr>
      <td>Tuya T5AI-Core</td>
    </tr>
    <tr>
      <td>AIDK AI Toy board (Agora conversational AI kit R1)</td>
      <td>New chip. Two ports: the three-core port above, used as the board of an AI companion product; and a port that boots openvela on the main cores with camera, dual round displays and vibration motor working.</td>
      <td><a href="https://github.com/open-vela/contest2026_135_yongwangzhiqian">contest2026_135_yongwangzhiqian</a><br><a href="https://github.com/open-vela/contest2026_264_VelaSightsuixingAIzhinengyanjing">contest2026_264_VelaSightsuixingAIzhinengyanjing</a></td>
    </tr>
    <tr>
      <td rowspan="5">Espressif</td>
      <td rowspan="3">ESP32-P4</td>
      <td>ESP32-P4-Function-EV-Board</td>
      <td>New chip (no ESP32-P4 code in openvela before the contest). openvela boots on the board; supported peripherals (display, camera, touch, audio, Ethernet) differ by repository.</td>
      <td><a href="https://github.com/open-vela/contest2026_031_niudanxianqianchong">contest2026_031_niudanxianqianchong</a><br><a href="https://github.com/open-vela/contest2026_261_PYxuexibiji">contest2026_261_PYxuexibiji</a><br><a href="https://github.com/open-vela/contest2026_284_zhuanqianmaibanzi">contest2026_284_zhuanqianmaibanzi</a><br><a href="https://github.com/open-vela/contest2026_330_neiheyoumuzhe">contest2026_330_neiheyoumuzhe</a><br><a href="https://github.com/open-vela/contest2026_345_daxueshiyoushigeiyincangsinianwoquehunranbuzhi">contest2026_345_daxueshiyoushigeiyincangsinianwoquehunranbuzhi</a><br><a href="https://github.com/open-vela/contest2026_359_dengfengzaojidecuipidaxuesheng">contest2026_359_dengfengzaojidecuipidaxuesheng</a><br><a href="https://github.com/open-vela/contest2026_430_zuoyeyushufengzhou">contest2026_430_zuoyeyushufengzhou</a></td>
    </tr>
    <tr>
      <td>ESP32-P4X-C5-Function-EV-Board</td>
      <td>New chip. openvela boots on the board, with MCUboot boot loader and bug fixes in chip and board code.</td>
      <td><a href="https://github.com/open-vela/contest2026_342_ezdezhandui">contest2026_342_ezdezhandui</a></td>
    </tr>
    <tr>
      <td>Metalio Claw4</td>
      <td>New chip. Board support for display, touch, battery gauge, GPS, audio and camera.</td>
      <td><a href="https://github.com/open-vela/contest2026_241_HiOS">contest2026_241_HiOS</a></td>
    </tr>
    <tr>
      <td rowspan="2">ESP32-S31</td>
      <td>ESP32-S31 Function-CoreBoard-1</td>
      <td rowspan="2">New chip, first openvela support for ESP32-S31. Chip support built on the vendor HAL, two boards and peripheral drivers.</td>
      <td rowspan="2"><a href="https://github.com/open-vela/contest2026_497_nitelabu">contest2026_497_nitelabu</a></td>
    </tr>
    <tr>
      <td>ESP32-S31 Korvo-1</td>
    </tr>
    <tr>
      <td>STMicroelectronics</td>
      <td>STM32N647</td>
      <td>ATK-DNN647</td>
      <td>New chip. Chip support written from scratch, including a driver for the on-chip AI accelerator (NPU).</td>
      <td><a href="https://github.com/open-vela/contest2026_294_shiqian">contest2026_294_shiqian</a></td>
    </tr>
    <tr>
      <td>Amlogic</td>
      <td>A311Y2</td>
      <td>LogicPi A1</td>
      <td>New chip. openvela boots to the serial console; I2C, GPIO and display work.</td>
      <td><a href="https://github.com/open-vela/contest2026_349_FedoraVForce">contest2026_349_FedoraVForce</a></td>
    </tr>
    <tr>
      <td>Loongson</td>
      <td>2K0300</td>
      <td>2K0300 Hummingbird board</td>
      <td>New chip and first openvela support for the LoongArch instruction set. Boot, serial and Ethernet work.</td>
      <td><a href="https://github.com/open-vela/contest2026_479_longxindui">contest2026_479_longxindui</a></td>
    </tr>
    <tr>
      <td rowspan="2">ArtInChip</td>
      <td rowspan="2">D13x</td>
      <td>D133EBS</td>
      <td>New chip (no D13x code in openvela before the contest). Chip support written from scratch; Ethernet and LVDS display work, and a graphical app runs.</td>
      <td><a href="https://github.com/open-vela/contest2026_011_ladelamuStudio">contest2026_011_ladelamuStudio</a></td>
    </tr>
    <tr>
      <td>D133CBS Demo88</td>
      <td>New chip. Vendor chip code imported and board support added.</td>
      <td><a href="https://github.com/open-vela/contest2026_052_xinfanzhichuang">contest2026_052_xinfanzhichuang</a></td>
    </tr>
    <tr>
      <td>GigaDevice</td>
      <td>GD32F407</td>
      <td>GD32F470V-START (GD32F407VKT6 on board)</td>
      <td>New chip variant. Added the missing GD32F407 chip definitions, clock and flash settings.</td>
      <td><a href="https://github.com/open-vela/contest2026_443_fengxieke">contest2026_443_fengxieke</a></td>
    </tr>
    <tr>
      <td>SpacemiT</td>
      <td>K1 (RCPU)</td>
      <td>MUSE Pi Pro</td>
      <td>New chip, small real-time core only. openvela runs on the RCPU core; the main cores still run Linux.</td>
      <td><a href="https://github.com/open-vela/contest2026_360_duiduidui">contest2026_360_duiduidui</a></td>
    </tr>
    <tr>
      <td>SiFli</td>
      <td>SF32LB52</td>
      <td>Helm One cycling computer (self-designed)</td>
      <td>New board on a supported chip. Outdoor-readable display, GNSS, motion and pressure sensors, and SD card work.</td>
      <td><a href="https://github.com/open-vela/contest2026_048_dijiugexiaxianyue">contest2026_048_dijiugexiaxianyue</a></td>
    </tr>
    <tr>
      <td rowspan="2">Espressif</td>
      <td rowspan="2">ESP32-S3</td>
      <td>Waveshare ESP32-S3-Touch-LCD-3.5-C</td>
      <td>New board on a supported chip. Touch screen, camera and real-time clock work.</td>
      <td><a href="https://github.com/open-vela/contest2026_043_CircuitForge">contest2026_043_CircuitForge</a></td>
    </tr>
    <tr>
      <td>Waveshare ESP32-S3-Touch-AMOLED-2.06</td>
      <td>New board on a supported chip. Watch-style board: AMOLED display, touch, power management, motion sensor and audio work.</td>
      <td><a href="https://github.com/open-vela/contest2026_034_ISoftStoneSmartFashionPI">contest2026_034_ISoftStoneSmartFashionPI</a></td>
    </tr>
    <tr>
      <td>GigaDevice</td>
      <td>GD32F470</td>
      <td>GD32F470ZE board (self-designed)</td>
      <td>New board on a supported chip. Serial, SPI, LCD, camera (OV2640) and file system work.</td>
      <td><a href="https://github.com/open-vela/contest2026_459_aimizhineng">contest2026_459_aimizhineng</a></td>
    </tr>
  </tbody>
</table>
