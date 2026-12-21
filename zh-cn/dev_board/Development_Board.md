# openvela 开发板案例

[ [English](../../en/dev_board/Development_Board.md) | 简体中文 ]

> 本页汇总 openvela 的开发板适配案例。已通过 openvela 官方兼容性认证（XTS）的开发板 / 产品请见 [openvela 兼容性认证开发板](./Certified_Board.md)。

| 厂商名称                        | 开发板型号                                                                                                                    | 芯片型号                                                                                                  | 适配案例                                                                                                                              | 典型应用场景                                        | 购买渠道                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | 开发板问题咨询                                                                        |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 意法半导体 (STMicroelectronics) | [STM32H750B-DK](https://www.st.com.cn/zh/evaluation-tools/stm32h750b-dk.html#documentation)                                   | [STM32H750XBH6](https://www.st.com.cn/zh/microcontrollers-microprocessors/stm32h750xb.html#documentation) | [在 STM32H750 上部署 openvela](../quickstart/development_board/STM32H750.md)                                                          | 智能家居、工业控制、医疗电子                        | [购买链接](https://shop314814286.taobao.com/?weexShopTab=allitemsbar&weexShopSubTab=allitems&shopFrameworkType=native&sourceType=other&suid=74be4e31-a352-413d-bf81-72909dd711a5&shareUniqueId=31021130754&ut_sk=1.ZUQzpvSPtZsDAM22wgMusrSy_21646297_1743386335140.Copy.shop&un=0ebec934d3cc95cdbbeeeafdb2768e28&share_crt_v=1&un_site=0&spm=a2159r.13376460.0.0&sp_tk=bVZWMmV3bFZkbFI%3D&cpp=1&shareurl=true&short_name=h.6etlMBbY1ZEjXgI&bxsign=scdnpFVDezWrEooi2xHR3oT8fAOZA8b4hwRYH5nD-IkJzr_e6YrW1NWxn3VpZEVnrZ-9OpQT-aJKRxCaAu6Jbcs_PY7aOntLtLTTy6VNNJRR26yZttuARyPNJT51Pyeq_Ei&app=chrome)                                                                                                                                                   | [ST MCU 中国支持](mailto:mcu.china@st.com)                                            |
| 意法半导体 (STMicroelectronics) | STM32F411CEU6                                                                                                                 | [STM32F411CE](https://www.st.com/en/microcontrollers-microprocessors/stm32f411ce.html)                    | [在 STM32F411 上使用 openvela 点亮 LED](../quickstart/development_board/STM32F411.md)                                                 | 物联网、工业自动化                                  | [购买链接](https://item.taobao.com/item.htm?abbucket=11&id=594670660262&ns=1&pisk=g--sY9MMDTfFh3IYhNDUVsm6s9IjkvorC-6vEKEaHGITDxO2Tn7AgVAflIRhkhSwQB1vaB1T0qfaci9XiIRXnAXAMIdfgFuE4dvGmihzG0oyIpevwdA_WlpKHtBuMv7TzUdWfihramaUpNcNDIRWgwmLJTfdBtCADvwdUtjAHOIxd6BfErF9MIHC9tBfHrCYXJedH6UTBsBY9pB5UsBAHZHBp6XADsdAWv9pPvPC3V6vCYgJpnSrQjJdOoEvA9hcbdwLfT-PC9CWBhwaQxX15_pOOfhY-UbW6ZtmFkOBcs_VZN2-EMpk8CBCVcNlCep5XTttnrSJrBtfyggqIG-MBUQv2j4vNCx66U9U1us2fpKNKIw87dbv8hbkbXE12UvNbEd-TP59PtIPVu57qiUbdaqfd_kIdr4DOa-FTSi8kjbOKOnrdvNQoNBhd9MIdr4cW9XtivMQOrf..&priceTId=2147831d17537712154442218e1cfd&spm=a21n57.sem.item.50.51873903rAXiL0&utparam={"aplus_abtest"%3A"88650fbdf45c34af5c7b5b5527a5bc29"}&xxc=taobaoSearch)                       | [ST MCU 中国支持](mailto:mcu.china@st.com)                                            |
| 乐鑫科技 (Espressif)            | [ESP32S3EYE](https://www.espressif.com.cn/zh-hans/dev-board/esp32-s3-eye-cn)                                                  | [ESP32S3](https://www.espressif.com.cn/zh-hans/products/socs/esp32-s3)                                    | [在 ESP32-S3-EYE 开发板上移植 openvela](../quickstart/development_board/ESP32-S3-EYE.md)                                              | AIoT、人机交互、智能家居                            | [购买链接](https://item.taobao.com/item.htm?spm=a21n57.sem.item.1.3d75390372IH5V&priceTId=2147816e17537599042042013e18b1&utparam={"aplus_abtest"%3A"63d6c7ec4d03ab8b3f05e1c978046905"}&id=664295688431&ns=1&abbucket=5&xxc=taobaoSearch&pisk=g6ojYejoDsfX9HqOCrvPA5v-azq11L-ehOwtKAIVBoEAXdGZaczT_Ec_5fluWmrq3bNtTbNAbFVVflMssflsIK2T6fh__q8yYxD0jldF5H-EnbrNkflbWSHJBJ2UHLzA82hIcldeTh_PerA4XflBXBtRyJV8HReAXL18pJZTBlevF7e_KNCx6fp7yRy1HsFT68K8Q7QOW5U92geQH1ITMrpSe72TX5hTWLM-ZlsbUKNohpTpMPPB8XDYNGItDh48OaP8E8iSOrFLl7stU0wblWHxA9rsb8nrVyzPQQq-K4lYFktft-g-doesjpQ_1Pi0V-gksn4jpRhg00pOkW3qgunxROItFoNr60aAGQNKmYn32z-pdYnogxmSQOKTUXP-nmE6vpqbDSE7EcRlD5g-Wmz0jsd_s0M-DVsPMMPQLCb1Fyj_FWJWFNbihI1rYxEZcdaYE8RwFL_EIreuFWJWFNbgk82rQL958Af..) | [乐鑫开发者社区](https://www.espressif.com.cn/zh-hans/contact-us/technical-inquiries) |
| 乐鑫科技 (Espressif)            | [ESP32S3BOX](https://www.espressif.com.cn/zh-hans/news/ESP32-S3-BOX_video)                                                    | [ESP32S3](https://www.espressif.com.cn/zh-hans/products/socs/esp32-s3)                                    | [请参考：在 ESP32-S3-EYE 开发板上移植 openvela](../quickstart/development_board/ESP32-S3-EYE.md)                                      | AIoT、人机交互、智能家居                            | [购买链接](https://item.taobao.com/item.htm?id=732842971319&pisk=gOJq2JVGWxHVbZ7AiL6a8Sea8mWA3OuCnd_1jhxGcZbcldTwjGsanSVco3xlxawsDtGOQF7yWZ1fnZwNQh8951v15drvUey_hqhvjRW1I2gIdvtYGOBiRBruwraAAiqmCibcqtI6UFpmpvtvDNE4SDOodlr9DuE0sNYGE_jAbOj0IZmPEGIGI-fgn3blyaXGj1j0r_jCvo2ciF4lrGS0IGV0nTblfiWGSFXi43bRbObiw4vHBzS1i0bPYQmK2MCV-nbzL3pPmpFv0ali_LRcgw2CzR2MUi-ZrOVgLf_H9Z1C8UD73O-lbU5Bg2y27hxps_JaomTHmEppsnkr-t9vmBfMKVFM8t8NtKfzjJBVEaXPqpm_9a9PlFvVZDwF1TvCttASwq113M8MHEraIexWAKCJQ2zlWIsdEGJtx57Nsg58WgmIXdd4S55c2g7I40o60-dJbzfdD5FOMmIPRmf065Cc2g7I40PT6sLA4wici&spm=a1z10.3-c.w4002-8715811646.9.4dc69a382dycIm)                                                                                                                         | [乐鑫开发者社区](https://www.espressif.com.cn/zh-hans/contact-us/technical-inquiries) |
| 恒玄科技 (Bestechnic)           | [BES2600WM MAIN BOARD V1.1](https://www.fortune-co.com/index.php?s=/Cn/Public/singlePage/catid/176.html)                      | BES2600WM-AX4F                                                                                            | [Readme](../../../../../vendor_bes/blob/dev-ai-contest-2026/boards/best2003_ep/aos_evb/Readme)                                        | 智能穿戴、AI 玩具                                   | [联系代理商](https://www.fortune-co.com/Tech/projectDetail/id/64.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | [联系代理商](https://www.fortune-co.com/Tech/projectDetail/id/64.html)                |
| 旗芯微半导体                    | [FC7300F8M-EVB](https://www.flagchip.com.cn/Pro/3/3.html)                                                                     | [FC7300F8MDT](https://www.flagchip.com.cn/Pro/3/3.html)                                                   | [FC7300F8M-EVB 开发板 openvela 运行指南](../quickstart/development_board/fc7300f8m_evb_guide.md)                                      | 域/区控制器、驾驶辅助系统、电池管理系统、电机控制等 | [联系代理商](https://www.flagchip.com.cn/Pro/3/3.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | [联系代理商](https://www.flagchip.com.cn/Pro/3/3.html)                                |
| 英飞凌半导体                    | [TC4D9-EVB](https://itools.infineon.com/aurix_tc4xx_code_examples/documents/Board_Users_Manual_TriBoard-TC4X9-COM-V2_0_0.pdf) | [AURIX ™ TC4x](https://www.infineon.cn/products/microcontroller/32-bit-tricore/aurix-tc4x/tc4dx#products) | [TC4D9-EVB 开发板 openvela 运行指南](../quickstart/development_board/tc4d9_evb_guide.md)                                              | 车辆运动控制器、区域控制器、车载网关等              | [联系代理商](https://www.infineon.cn/contact-us/where-to-buy)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | [联系代理商](https://www.infineon.cn/contact-us/where-to-buy)                         |
| 嘉立创 (LCKFB)                  | [立创·黄山派](https://wiki.sifli.com/board/sf32lb52x/SF32LB52-%E9%BB%84%E5%B1%B1%E6%B4%BE.html)                               | 思澈 SF32LB52                                                                                             | [黄山派 (SF32LB52) 板级说明](../../../../../vendor_sifli/blob/dev-ai-contest-2026/boards/sf32lb52/lckfb_huangshan_pi/README_zh-cn.md) | 智能穿戴、AI 玩具、交互面板、创客原型               | [嘉立创开发板社区](https://lckfb.com/)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | [嘉立创开发板社区](https://lckfb.com/)                                                |

## 大赛适配过的单板

> 以下为 2026 openvela AI 硬件开发者大赛期间完成适配的开发板，适配代码位于各 vendor 仓库的 `dev-ai-contest-2026` 分支。
>
> 说明：ESP32-S3-EYE、立创·黄山派、STM32H750B-DK 已在上方案例表中列出，此处不再重复；Gemini-S1 见 [openvela 兼容性认证开发板](./Certified_Board.md)。

| 厂商名称                           | 开发板型号                               | 芯片型号                 | 适配案例                                                                                                             | 典型应用场景                                      | 购买渠道                                                                                    | 开发板问题咨询                             |
| ---------------------------------- | ---------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------ |
| 思澈科技 (SiFli)                   | SF32LB52-DevKit-LCD                      | 思澈 SF32LB52            | [板级说明](../../../../../vendor_sifli/blob/dev-ai-contest-2026/boards/sf32lb52/sf32lb52_devkit_lcd/README_zh-cn.md) | 智能手表/手环原型、蓝牙音频终端、LVGL 应用开发    | [SF32LB52-DevKit-LCD wiki](https://wiki.sifli.com/board/sf32lb52x/SF32LB52-DevKit-LCD.html) | [思澈科技 wiki](https://wiki.sifli.com/)   |
| 百问网 (100ASK) / 全志 (Allwinner) | DShanPixVela-Devkit                      | 全志 R528                | [板级说明](../../../../../vendor_allwinnertech/blob/dev-ai-contest-2026/boards/r528/r528s3-dshanpi/README_zh-cn.md)  | 工业控制、智能显示、AIoT 音视频、教学开发         | [百问网](https://www.100ask.net/hardware/detail/16)                                         | [百问网](https://www.100ask.net/)          |
| 恒玄科技 (Bestechnic)              | BES2800BP EVB（板/SDK 代号 best1700_ep） | BES2800BP                | [板级说明](../../../../../vendor_bes/blob/dev-ai-contest-2026/boards/best1700_ep/aos_evb/README_zh-cn.md)            | TWS 耳机、智能手表/手环、低功耗蓝牙音频终端       | 联系厂商                                                                                    | 联系厂商                                   |
| 意法半导体 (STMicroelectronics)    | NUCLEO-H7A3ZI-Q                          | STM32H7A3ZI              | [板级说明](../../../../../vendor_st/blob/dev-ai-contest-2026/boards/stm32h7a3/nucleo-h7a3zi-q/README_zh-cn.md)       | AIoT 边缘节点、低功耗 HMI、可穿戴主控、工业控制器 | 联系代理商                                                                                  | [ST MCU 中国支持](mailto:mcu.china@st.com) |
| 兆易创新 (GigaDevice)              | GD32F470V-START                          | GD32F470V（GD32F4 系列） | [板级说明](../../../../../vendor_gigadevice/blob/dev-ai-contest-2026/boards/gd32f4/gd32f470v_start/README_zh-cn.md)  | 物联网与智能家居、工业自动化与电机控制、HMI 等    | [GD32 MCU 官网](https://www.gd32mcu.com/)                                                   | [GD32 MCU 官网](https://www.gd32mcu.com/)  |
| 匠芯创 (ArtInChip)                 | D12x 系列 EVM 评估板                     | 匠芯创 D12x（RISC-V）    | [板级说明](../../../../../vendor_artinchip/blob/dev-ai-contest-2026/README.md)                                       | 工业 HMI、网关、串口屏等泛工业及智慧家居          | 联系厂商                                                                                    | 联系厂商                                   |
| 匠芯创 (ArtInChip)                 | D13x 系列 EVM 评估板                     | 匠芯创 D13x（RISC-V）    | 待补充                                                                                                               | 工业 HMI、网关、串口屏等泛工业及智慧家居          | 联系厂商                                                                                    | 联系厂商                                   |

## openvela AI 硬件大赛新增适配硬件清单

> 下列芯片与开发板由 2026 首届 openvela AI 硬件全球开发者大赛参赛者完成适配，每行一块开发板。「新芯片」指大赛前 openvela 不支持这颗芯片；「已支持芯片上的新板」指芯片原本已支持，选手让 openvela 在一块新板子上跑了起来。

<table>
  <thead>
    <tr>
      <th>芯片公司</th>
      <th>芯片平台</th>
      <th>开发板型号</th>
      <th>适配范围</th>
      <th>代码仓库</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">瑞芯微 (Rockchip)</td>
      <td>RK3576</td>
      <td>KICKPI-K7</td>
      <td>新芯片。openvela 能在板上开机运行，可以单独运行，也可以和 Linux 同时运行、各占几个核；其中一份还支持了 USB 主机。</td>
      <td><a href="https://github.com/open-vela/contest2026_062_PharosTech">contest2026_062_PharosTech</a><br><a href="https://github.com/open-vela/contest2026_290_dairoot">contest2026_290_dairoot</a><br><a href="https://github.com/open-vela/contest2026_423_nanshannan">contest2026_423_nanshannan</a><br><a href="https://github.com/open-vela/contest2026_483_yuanxinshixisheng">contest2026_483_yuanxinshixisheng</a></td>
    </tr>
    <tr>
      <td rowspan="2">RK3506</td>
      <td>HD-RK3506-EVM</td>
      <td>新芯片。从零编写芯片支持代码，openvela 能在板上开机运行。</td>
      <td><a href="https://github.com/open-vela/contest2026_309_MingchengNetworkStudio">contest2026_309_MingchengNetworkStudio</a></td>
    </tr>
    <tr>
      <td>Luckfox Lyra Zero W</td>
      <td>新芯片。openvela 能开机进入命令行（NSH）。</td>
      <td><a href="https://github.com/open-vela/contest2026_274_Dogking">contest2026_274_Dogking</a></td>
    </tr>
    <tr>
      <td>RV1103</td>
      <td>Luckfox Pico Mini</td>
      <td>新芯片。openvela 能开机进入命令行（NSH）。</td>
      <td><a href="https://github.com/open-vela/contest2026_274_Dogking">contest2026_274_Dogking</a></td>
    </tr>
    <tr>
      <td>RK3588</td>
      <td>RK3588 EVB7 V11</td>
      <td>新芯片。openvela 既能跑在主核上，也能跑在芯片里的 Cortex-M0 小协处理器上，与 Linux 同时运行。</td>
      <td><a href="https://github.com/open-vela/contest2026_160_xiangyonghusuoxiangdui">contest2026_160_xiangyonghusuoxiangdui</a></td>
    </tr>
    <tr>
      <td>全志科技 (Allwinner)</td>
      <td>A733</td>
      <td>Radxa Cubie A7Z</td>
      <td>新芯片。openvela 能开机进入命令行，8 个核和 4 GiB 内存都能用上。</td>
      <td><a href="https://github.com/open-vela/contest2026_274_Dogking">contest2026_274_Dogking</a></td>
    </tr>
    <tr>
      <td rowspan="4">博通集成 (Beken)</td>
      <td rowspan="4">BK7258</td>
      <td>BK7258 DevKit</td>
      <td>新芯片。从零编写芯片和板子的支持代码，openvela 能开机，Wi-Fi 能联网。</td>
      <td><a href="https://github.com/open-vela/contest2026_098_zhanshangxingguang">contest2026_098_zhanshangxingguang</a><br><a href="https://github.com/open-vela/contest2026_272_tokenwujixian">contest2026_272_tokenwujixian</a></td>
    </tr>
    <tr>
      <td>涂鸦 T5-Board</td>
      <td rowspan="2">新芯片。openvela 跑在芯片的 3 个核上，支持远程升级（OTA）；同一套移植用在三块板上。</td>
      <td rowspan="2"><a href="https://github.com/open-vela/contest2026_135_yongwangzhiqian">contest2026_135_yongwangzhiqian</a></td>
    </tr>
    <tr>
      <td>涂鸦 T5AI-Core</td>
    </tr>
    <tr>
      <td>AIDK AI 玩具开发板（声网对话式 AI 开发套件 R1）</td>
      <td>新芯片。两份移植：上面那套三核移植，用作 AI 陪伴产品的主板；另一份让 openvela 在主核上开机，摄像头、双圆屏和振动马达能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_135_yongwangzhiqian">contest2026_135_yongwangzhiqian</a><br><a href="https://github.com/open-vela/contest2026_264_VelaSightsuixingAIzhinengyanjing">contest2026_264_VelaSightsuixingAIzhinengyanjing</a></td>
    </tr>
    <tr>
      <td rowspan="5">乐鑫科技 (Espressif)</td>
      <td rowspan="3">ESP32-P4</td>
      <td>ESP32-P4-Function-EV-Board</td>
      <td>新芯片（大赛前 openvela 没有 ESP32-P4 代码）。openvela 能在板上开机运行；各仓库支持的外设（屏幕、摄像头、触摸、音频、以太网）不尽相同。</td>
      <td><a href="https://github.com/open-vela/contest2026_031_niudanxianqianchong">contest2026_031_niudanxianqianchong</a><br><a href="https://github.com/open-vela/contest2026_261_PYxuexibiji">contest2026_261_PYxuexibiji</a><br><a href="https://github.com/open-vela/contest2026_284_zhuanqianmaibanzi">contest2026_284_zhuanqianmaibanzi</a><br><a href="https://github.com/open-vela/contest2026_330_neiheyoumuzhe">contest2026_330_neiheyoumuzhe</a><br><a href="https://github.com/open-vela/contest2026_345_daxueshiyoushigeiyincangsinianwoquehunranbuzhi">contest2026_345_daxueshiyoushigeiyincangsinianwoquehunranbuzhi</a><br><a href="https://github.com/open-vela/contest2026_359_dengfengzaojidecuipidaxuesheng">contest2026_359_dengfengzaojidecuipidaxuesheng</a><br><a href="https://github.com/open-vela/contest2026_430_zuoyeyushufengzhou">contest2026_430_zuoyeyushufengzhou</a></td>
    </tr>
    <tr>
      <td>ESP32-P4X-C5-Function-EV-Board</td>
      <td>新芯片。openvela 能在板上开机运行，移植了 MCUboot 引导程序，并修复了芯片和板级代码中的问题。</td>
      <td><a href="https://github.com/open-vela/contest2026_342_ezdezhandui">contest2026_342_ezdezhandui</a></td>
    </tr>
    <tr>
      <td>Metalio Claw4</td>
      <td>新芯片。完成板子支持，屏幕、触摸、电量计、GPS、音频、摄像头能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_241_HiOS">contest2026_241_HiOS</a></td>
    </tr>
    <tr>
      <td rowspan="2">ESP32-S31</td>
      <td>ESP32-S31 Function-CoreBoard-1</td>
      <td rowspan="2">新芯片，openvela 首次支持 ESP32-S31。基于厂商 HAL 编写芯片支持代码，适配两块板及外设驱动。</td>
      <td rowspan="2"><a href="https://github.com/open-vela/contest2026_497_nitelabu">contest2026_497_nitelabu</a></td>
    </tr>
    <tr>
      <td>ESP32-S31 Korvo-1</td>
    </tr>
    <tr>
      <td>意法半导体 (STMicroelectronics)</td>
      <td>STM32N647</td>
      <td>正点原子 ATK-DNN647</td>
      <td>新芯片。从零编写芯片支持代码，还自己写了芯片里 AI 加速单元（NPU）的驱动。</td>
      <td><a href="https://github.com/open-vela/contest2026_294_shiqian">contest2026_294_shiqian</a></td>
    </tr>
    <tr>
      <td>晶晨半导体 (Amlogic)</td>
      <td>A311Y2</td>
      <td>LogicPi A1</td>
      <td>新芯片。openvela 能开机进入串口命令行，I2C、GPIO 和屏幕显示能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_349_FedoraVForce">contest2026_349_FedoraVForce</a></td>
    </tr>
    <tr>
      <td>龙芯中科 (Loongson)</td>
      <td>2K0300</td>
      <td>2K0300 蜂鸟板</td>
      <td>新芯片，openvela 首次支持龙芯自主指令集 LoongArch。能开机，串口和以太网能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_479_longxindui">contest2026_479_longxindui</a></td>
    </tr>
    <tr>
      <td rowspan="2">匠芯创 (ArtInChip)</td>
      <td rowspan="2">D13x</td>
      <td>衡山派 D133EBS</td>
      <td>新芯片（大赛前 openvela 没有 D13x 代码）。从零编写芯片支持代码，以太网和 LVDS 屏能用，图形应用能跑。</td>
      <td><a href="https://github.com/open-vela/contest2026_011_ladelamuStudio">contest2026_011_ladelamuStudio</a></td>
    </tr>
    <tr>
      <td>D133CBS Demo88</td>
      <td>新芯片。导入厂商的芯片代码，并新增这块板的支持。</td>
      <td><a href="https://github.com/open-vela/contest2026_052_xinfanzhichuang">contest2026_052_xinfanzhichuang</a></td>
    </tr>
    <tr>
      <td>兆易创新 (GigaDevice)</td>
      <td>GD32F407</td>
      <td>GD32F470V-START（板载芯片实为 GD32F407VKT6）</td>
      <td>新芯片型号。补齐 GD32F407 的芯片定义、时钟和 Flash 设置。</td>
      <td><a href="https://github.com/open-vela/contest2026_443_fengxieke">contest2026_443_fengxieke</a></td>
    </tr>
    <tr>
      <td>进迭时空 (SpacemiT)</td>
      <td>K1 (RCPU)</td>
      <td>MUSE Pi Pro</td>
      <td>新芯片，只做了实时小核。openvela 跑在 RCPU 小核上，大核仍运行 Linux。</td>
      <td><a href="https://github.com/open-vela/contest2026_360_duiduidui">contest2026_360_duiduidui</a></td>
    </tr>
    <tr>
      <td>思澈科技 (SiFli)</td>
      <td>SF32LB52</td>
      <td>自研骑行码表 Helm One</td>
      <td>已支持芯片上的新板。户外也看得清的屏幕、GNSS 定位、运动和气压传感器、SD 卡能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_048_dijiugexiaxianyue">contest2026_048_dijiugexiaxianyue</a></td>
    </tr>
    <tr>
      <td rowspan="2">乐鑫科技 (Espressif)</td>
      <td rowspan="2">ESP32-S3</td>
      <td>微雪 ESP32-S3-Touch-LCD-3.5-C</td>
      <td>已支持芯片上的新板。触摸屏、摄像头和实时时钟能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_043_CircuitForge">contest2026_043_CircuitForge</a></td>
    </tr>
    <tr>
      <td>微雪 ESP32-S3-Touch-AMOLED-2.06</td>
      <td>已支持芯片上的新板。手表形态的板子：AMOLED 屏、触摸、电源管理、运动传感器和音频能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_034_ISoftStoneSmartFashionPI">contest2026_034_ISoftStoneSmartFashionPI</a></td>
    </tr>
    <tr>
      <td>兆易创新 (GigaDevice)</td>
      <td>GD32F470</td>
      <td>自研 GD32F470ZE 板</td>
      <td>已支持芯片上的新板。串口、SPI、LCD、摄像头（OV2640）和文件系统能用。</td>
      <td><a href="https://github.com/open-vela/contest2026_459_aimizhineng">contest2026_459_aimizhineng</a></td>
    </tr>
  </tbody>
</table>
