# Supported Radios

Many individual radio models are supported by Hamlib.  Most are in a
collective group related either by manufacuturer or command protocol.  The
idea behind Hamlib is to present one common API for controlling the radios
regardless of their native protocol.

#### Page menu

 * [4.6](#46)
 * [4.5](#45)
 * [4.4](#44)
 * [4.3](#43)
 * [4.2](#42)
 * [4.1](#41)

 * [Model list rig matrix](#model-list-rig-matrix)

## Model list from rigctl by release

### 4.6

```
 Rig #  Mfg                    Model                   Version         Status      Macro
     1  Hamlib                 Dummy                   20240709.0      Stable      RIG_MODEL_DUMMY
     2  Hamlib                 NET rigctl              20240418.0      Stable      RIG_MODEL_NETRIGCTL
     4  FLRig                                          20250107.0      Stable      RIG_MODEL_FLRIG
     5  TRXManager             TRXManager 5.7.630+     20210613.0      Stable      RIG_MODEL_TRXMANAGER_RIG
     6  Hamlib                 Dummy No VFO            20240409.0      Stable      RIG_MODEL_DUMMY_NOVFO
     8  N3FJP                  ACLog                   20230120.0      Stable      RIG_MODEL_ACLOG
     9  Airspy                 SDR#/gpredict           20230127.0      Stable      RIG_MODEL_SDRSHARP
    10  N2ADR James Ahlstrom   Quisk                   20230709.0      Stable      RIG_MODEL_QUISK
  1001  Yaesu                  FT-847                  20230512.0      Stable      RIG_MODEL_FT847
  1002  Yaesu                  FT-1000                 20231124.0      Beta        RIG_MODEL_FT1000
  1003  Yaesu                  FT-1000D                20240228.0      Stable      RIG_MODEL_FT1000D
  1004  Yaesu                  MARK-V FT-1000MP        20241105.0      Stable      RIG_MODEL_FT1000MPMKV
  1005  Yaesu                  FT-747GX                20241108.0      Stable      RIG_MODEL_FT747
  1006  Yaesu                  FT-757GX                20220429.0      Stable      RIG_MODEL_FT757
  1007  Yaesu                  FT-757GXII              20240927.0      Stable      RIG_MODEL_FT757GXII
  1009  Yaesu                  FT-767GX                20230523.0      Stable      RIG_MODEL_FT767
  1010  Yaesu                  FT-736R                 20240921.0      Stable      RIG_MODEL_FT736R
  1011  Yaesu                  FT-840                  20200323.0      Stable      RIG_MODEL_FT840
  1013  Yaesu                  FT-900                  20241122.0      Stable      RIG_MODEL_FT900
  1014  Yaesu                  FT-920                  20220060.0      Stable      RIG_MODEL_FT920
  1015  Yaesu                  FT-890                  20200323.0      Stable      RIG_MODEL_FT890
  1016  Yaesu                  FT-990                  20211231.0      Stable      RIG_MODEL_FT990
  1017  Yaesu                  FRG-100                 20160409.0      Stable      RIG_MODEL_FRG100
  1018  Yaesu                  FRG-9600                20160409.0      Beta        RIG_MODEL_FRG9600
  1019  Yaesu                  FRG-8800                20160409.0      Beta        RIG_MODEL_FRG8800
  1020  Yaesu                  FT-817                  20241117.0      Stable      RIG_MODEL_FT817
  1021  Yaesu                  FT-100                  20240910.0      Stable      RIG_MODEL_FT100
  1022  Yaesu                  FT-857                  20230206.0      Stable      RIG_MODEL_FT857
  1023  Yaesu                  FT-897                  20220404.0      Stable      RIG_MODEL_FT897
  1024  Yaesu                  FT-1000MP               20241105.0      Stable      RIG_MODEL_FT1000MP
  1025  Yaesu                  MARK-V Field FT-1000MP  20241105.0      Stable      RIG_MODEL_FT1000MPMKVFLD
  1026  Yaesu                  VR-5000                 20200505.0      Stable      RIG_MODEL_VR5000
  1027  Yaesu                  FT-450                  20241118.4      Stable      RIG_MODEL_FT450
  1028  Yaesu                  FT-950                  20241118.5      Stable      RIG_MODEL_FT950
  1029  Yaesu                  FT-2000                 20241118.5      Stable      RIG_MODEL_FT2000
  1030  Yaesu                  FTDX-9000               20241118.5      Stable      RIG_MODEL_FT9000
  1031  Yaesu                  FT-980                  20200114.0      Stable      RIG_MODEL_FT980
  1032  Yaesu                  FTDX-5000               20241118.11     Stable      RIG_MODEL_FTDX5000
  1033  Vertex Standard        VX-1700                 20210221.0      Stable      RIG_MODEL_VX1700
  1034  Yaesu                  FTDX-1200               20241118.7      Stable      RIG_MODEL_FTDX1200
  1035  Yaesu                  FT-991                  20241118.18     Stable      RIG_MODEL_FT991
  1036  Yaesu                  FT-891                  20241118.11     Stable      RIG_MODEL_FT891
  1037  Yaesu                  FTDX-3000               20241118.12     Stable      RIG_MODEL_FTDX3000
  1038  Yaesu                  FT-847UNI               20230511.0      Stable      RIG_MODEL_FT847UNI
  1039  Yaesu                  FT-600                  20231001.0      Stable      RIG_MODEL_FT600
  1040  Yaesu                  FTDX-101D               20241118.21     Stable      RIG_MODEL_FTDX101D
  1041  Yaesu                  FT-818                  20221117.0      Stable      RIG_MODEL_FT818
  1042  Yaesu                  FTDX-10                 20241118.9      Stable      RIG_MODEL_FTDX10
  1043  Yaesu                  FT-897D                 20220407.0      Stable      RIG_MODEL_FT897D
  1044  Yaesu                  FTDX-101MP              20241118.12     Stable      RIG_MODEL_FTDX101MP
  1045  M0NKA                  mcHF QRP                20230512.0      Stable      RIG_MODEL_MCHFQRP
  1046  Yaesu                  FT-450D                 20241118.4      Stable      RIG_MODEL_FT450
  1047  Yaesu                  FT-650                  20230512.0      Stable      RIG_MODEL_FT650
  1048  Yaesu                  FT-990 Old Rom          20220628.0      Stable      RIG_MODEL_FT990UNI
  1049  Yaesu                  FT-710                  20241118.7      Stable      RIG_MODEL_FT710
  1050  Yaesu                  FTDX-9000 Old           20241118.5      Stable      RIG_MODEL_FT9000OLD
  1051  Guohe                  Q900                    20241117.0      Stable      RIG_MODEL_Q900
  1052  Guohe                  PMR-171                 20240704.0      Alpha       RIG_MODEL_PMR171
  2001  Kenwood                TS-50S                  20250107.1      Stable      RIG_MODEL_TS50
  2002  Kenwood                TS-440S                 20231002.3      Stable      RIG_MODEL_TS440
  2003  Kenwood                TS-450S                 20250107.0      Stable      RIG_MODEL_TS450S
  2004  Kenwood                TS-570D                 20250107.1      Stable      RIG_MODEL_TS570D
  2005  Kenwood                TS-690S                 20250107.1      Stable      RIG_MODEL_TS690S
  2006  Kenwood                TS-711                  20250107.0      Beta        RIG_MODEL_TS711
  2007  Kenwood                TS-790                  20250107.0      Stable      RIG_MODEL_TS790
  2008  Kenwood                TS-811                  20250107.0      Beta        RIG_MODEL_TS811
  2009  Kenwood                TS-850                  20250107.0      Stable      RIG_MODEL_TS850
  2010  Kenwood                TS-870S                 20250107.1      Stable      RIG_MODEL_TS870S
  2011  Kenwood                TS-940S                 20250107.0      Stable      RIG_MODEL_TS940
  2012  Kenwood                TS-950S                 20250107.1      Stable      RIG_MODEL_TS950S
  2013  Kenwood                TS-950SDX               20250107.1      Stable      RIG_MODEL_TS950SDX
  2014  Kenwood                TS-2000                 20250107.2      Stable      RIG_MODEL_TS2000
  2015  Kenwood                R-5000                  20231002.1      Stable      RIG_MODEL_R5000
  2016  Kenwood                TS-570S                 20250107.3      Stable      RIG_MODEL_TS570S
  2017  Kenwood                TH-D7A                  20231001.1      Stable      RIG_MODEL_THD7A
  2019  Kenwood                TH-F6A                  20231001.0      Stable      RIG_MODEL_THF6A
  2020  Kenwood                TH-F7E                  20231001.0      Stable      RIG_MODEL_THF7E
  2021  Elecraft               K2                      20250107.2      Stable      RIG_MODEL_K2
  2022  Kenwood                TS-930                  20250107.1      Beta        RIG_MODEL_TS930
  2023  Kenwood                TH-G71                  20231001.0      Stable      RIG_MODEL_THG71
  2024  Kenwood                TS-680S                 20250107.1      Stable      RIG_MODEL_TS680S
  2025  Kenwood                TS-140S                 20250107.1      Stable      RIG_MODEL_TS140S
  2026  Kenwood                TM-D700                 20231001.1      Stable      RIG_MODEL_TMD700
  2027  Kenwood                TM-V7                   20231001.0      Stable      RIG_MODEL_TMV7
  2028  Kenwood                TS-480                  20250107.3      Stable      RIG_MODEL_TS480
  2029  Elecraft               K3                      20250107.31     Stable      RIG_MODEL_K3
  2030  Kenwood                TRC-80                  20250107.0      Stable      RIG_MODEL_TRC80
  2031  Kenwood                TS-590S                 20250107.18     Stable      RIG_MODEL_TS590S
  2032  SigFox                 Transfox                20111223.0      Stable      RIG_MODEL_TRANSFOX
  2033  Kenwood                TH-D72A                 20231001.1      Stable      RIG_MODEL_THD72A
  2034  Kenwood                TM-D710(G)              20250107.6      Stable      RIG_MODEL_TMD710
  2035  Kenwood                TM-V71(A)               20250107.1      Stable      RIG_MODEL_TMV71
  2036  FlexRadio              6xxx                    20240829.0      Stable      RIG_MODEL_F6K
  2037  Kenwood                TS-590SG                20250107.12     Stable      RIG_MODEL_TS590SG
  2038  Elecraft               XG3                     20230305.0      Stable      RIG_MODEL_XG3
  2039  Kenwood                TS-990S                 20250107.7      Stable      RIG_MODEL_TS990S
  2040  OpenHPSDR              PiHPSDR                 20250107.2      Stable      RIG_MODEL_HPSDR
  2041  Kenwood                TS-890S                 20250107.16     Stable      RIG_MODEL_TS890S
  2042  Kenwood                TH-D74                  20250107.3      Stable      RIG_MODEL_THD74
  2043  Elecraft               K3S                     20250107.25     Stable      RIG_MODEL_K3S
  2044  Elecraft               KX2                     20250107.21     Stable      RIG_MODEL_KX2
  2045  Elecraft               KX3                     20250107.22     Stable      RIG_MODEL_KX3
  2046  Hilberling             PT-8000A                20250107.2      Stable      RIG_MODEL_PT8000A
  2047  Elecraft               K4                      20250107.32     Stable      RIG_MODEL_K4
  2048  FlexRadio/Apache       PowerSDR                20231107.0      Stable      RIG_MODEL_POWERSDR
  2049  Malachite              DSP                     20250107.4      Stable      RIG_MODEL_MALACHITE
  2050  Lab599                 TX-500                  20250107.3      Stable      RIG_MODEL_LAB599_TX500
  2051  SDRPlay                SDRUno                  20250107.3      Stable      RIG_MODEL_SDRUNO
  2052  QRPLabs                QCX/QDX                 20250107.4      Stable      RIG_MODEL_QRPLABS
  2053  BG2FX                  FX4/C/CR/L              20250107.11     Stable      RIG_MODEL_FX4
  2054  Thetis                                         20231222.0      Stable      RIG_MODEL_THETIS
  2055  DL2MAN                 (tr)uSDX                20250107.1      Stable      RIG_MODEL_TRUSDX
  2056  SDR Radio              SDRConsole              20250107.3      Stable      RIG_MODEL_SDRCONSOLE
  2057  QRPLabs                QMX                     20250107.1      Beta        RIG_MODEL_QRPLABS_QMX
  3002  Icom                   IC-1275                 20250107.0      Stable      RIG_MODEL_IC1275
  3003  Icom                   IC-271                  20250107.0      Beta        RIG_MODEL_IC271
  3004  Icom                   IC-275                  20250107.0      Stable      RIG_MODEL_IC275
  3005  Icom                   IC-375                  20250107.0      Stable      RIG_MODEL_IC375
  3006  Icom                   IC-471                  20250107.0      Beta        RIG_MODEL_IC471
  3007  Icom                   IC-475                  20250107.0      Stable      RIG_MODEL_IC475
  3008  Icom                   IC-575                  20250107.0      Stable      RIG_MODEL_IC575
  3009  Icom                   IC-706                  20250107.1      Stable      RIG_MODEL_IC706
  3010  Icom                   IC-706MkII              20250107.1      Stable      RIG_MODEL_IC706MKII
  3011  Icom                   IC-706MkIIG             20250107.2      Stable      RIG_MODEL_IC706MKIIG
  3012  Icom                   IC-707                  20250107.4      Stable      RIG_MODEL_IC707
  3013  Icom                   IC-718                  20250107.1      Stable      RIG_MODEL_IC718
  3014  Icom                   IC-725                  20250107.0      Stable      RIG_MODEL_IC725
  3015  Icom                   IC-726                  20250107.0      Stable      RIG_MODEL_IC726
  3016  Icom                   IC-728                  20250107.0      Beta        RIG_MODEL_IC728
  3017  Icom                   IC-729                  20250107.0      Stable      RIG_MODEL_IC729
  3019  Icom                   IC-735                  20250107.0      Stable      RIG_MODEL_IC735
  3020  Icom                   IC-736                  20250107.0      Beta        RIG_MODEL_IC736
  3021  Icom                   IC-737                  20250107.0      Beta        RIG_MODEL_IC737
  3022  Icom                   IC-738                  20250107.0      Beta        RIG_MODEL_IC738
  3023  Icom                   IC-746                  20250107.4      Stable      RIG_MODEL_IC746
  3024  Icom                   IC-751                  20250107.0      Stable      RIG_MODEL_IC751
  3026  Icom                   IC-756                  20250107.4      Stable      RIG_MODEL_IC756
  3027  Icom                   IC-756PRO               20250107.3      Stable      RIG_MODEL_IC756PRO
  3028  Icom                   IC-761                  20250107.0      Stable      RIG_MODEL_IC761
  3029  Icom                   IC-765                  20250107.0      Stable      RIG_MODEL_IC765
  3030  Icom                   IC-775                  20250107.0      Beta        RIG_MODEL_IC775
  3031  Icom                   IC-781                  20250107.1      Stable      RIG_MODEL_IC781
  3032  Icom                   IC-820H                 20250107.0      Stable      RIG_MODEL_IC820
  3034  Icom                   IC-821H                 20250107.1      Stable      RIG_MODEL_IC821H
  3035  Icom                   IC-970                  20250107.0      Beta        RIG_MODEL_IC970
  3036  Icom                   IC-R10                  20250107.0      Stable      RIG_MODEL_ICR10
  3037  Icom                   IC-R71                  20250107.0      Beta        RIG_MODEL_ICR71
  3038  Icom                   IC-R72                  20250107.0      Beta        RIG_MODEL_ICR72
  3039  Icom                   IC-R75                  20250107.0      Stable      RIG_MODEL_ICR75
  3040  Icom                   IC-R7000                20250107.0      Beta        RIG_MODEL_ICR7000
  3041  Icom                   IC-R7100                20250107.0      Beta        RIG_MODEL_ICR7100
  3042  Icom                   ICR-8500                20250107.0      Stable      RIG_MODEL_ICR8500
  3043  Icom                   IC-R9000                20250107.0      Stable      RIG_MODEL_ICR9000
  3044  Icom                   IC-910                  20250107.2      Stable      RIG_MODEL_IC910
  3045  Icom                   IC-78                   20250107.0      Beta        RIG_MODEL_IC78
  3046  Icom                   IC-746PRO               20250107.3      Stable      RIG_MODEL_IC746PRO
  3047  Icom                   IC-756PROII             20250107.3      Stable      RIG_MODEL_IC756PROII
  3051  Ten-Tec                Omni VI Plus            20250107.0      Stable      RIG_MODEL_OMNIVIP
  3052  Optoelectronics        OptoScan535             20250107.0      Stable      RIG_MODEL_OS535
  3053  Optoelectronics        OptoScan456             20250107.0      Stable      RIG_MODEL_OS456
  3054  Icom                   IC ID-1                 20250107.0      Beta        RIG_MODEL_ICID1
  3055  Icom                   IC-703                  20250107.2      Stable      RIG_MODEL_IC703
  3056  Icom                   IC-7800                 20250107.8      Stable      RIG_MODEL_IC7800
  3057  Icom                   IC-756PROIII            20250107.3      Stable      RIG_MODEL_IC756PROIII
  3058  Icom                   IC-R20                  20250107.0      Stable      RIG_MODEL_ICR20
  3060  Icom                   IC-7000                 20250107.4      Stable      RIG_MODEL_IC7000
  3061  Icom                   IC-7200                 20250107.2      Stable      RIG_MODEL_IC7200
  3062  Icom                   IC-7700                 20250107.6      Stable      RIG_MODEL_IC7700
  3063  Icom                   IC-7600                 20250107.5      Stable      RIG_MODEL_IC7600
  3064  Ten-Tec                Delta II                20250107.0      Beta        RIG_MODEL_DELTAII
  3065  Icom                   IC-92D                  20250107.0      Beta        RIG_MODEL_IC92D
  3066  Icom                   IC-R9500                20250107.1      Stable      RIG_MODEL_ICR9500
  3067  Icom                   IC-7410                 20250107.3      Beta        RIG_MODEL_IC7410
  3068  Icom                   IC-9100                 20250107.6      Stable      RIG_MODEL_IC9100
  3069  Icom                   IC-RX7                  20250107.0      Beta        RIG_MODEL_ICRX7
  3070  Icom                   IC-7100                 20250107.8      Stable      RIG_MODEL_IC7100
  3071  Icom                   ID-5100                 20250107.9      Stable      RIG_MODEL_ID5100
  3072  Icom                   IC-2730                 20250107.0      Stable      RIG_MODEL_IC2730
  3073  Icom                   IC-7300                 20250107.14     Stable      RIG_MODEL_IC7300
  3074  Microtelecom           Perseus                 20250107.0      Stable      RIG_MODEL_PERSEUS
  3075  Icom                   IC-7850/7851            20250107.8      Stable      RIG_MODEL_IC785x
  3076  Xiegu                  X108G                   20250107.3      Stable      RIG_MODEL_X108G
  3077  Icom                   IC-R6                   20250107.0      Stable      RIG_MODEL_ICR6
  3078  Icom                   IC-7610                 20250107.15     Stable      RIG_MODEL_IC7610
  3079  Icom                   IC-R8600                20250107.4      Stable      RIG_MODEL_ICR8600
  3080  Icom                   IC-R30                  20250107.0      Stable      RIG_MODEL_ICR30
  3081  Icom                   IC-9700                 20250107.20     Stable      RIG_MODEL_IC9700
  3082  Icom                   ID-4100                 20250107.1      Stable      RIG_MODEL_ID4100
  3083  Icom                   ID-31                   20250107.1      Beta        RIG_MODEL_ID31
  3084  Icom                   ID-51                   20250107.1      Beta        RIG_MODEL_ID51
  3085  Icom                   IC-705                  20250107.11     Stable      RIG_MODEL_IC705
  3086  Icom                   IC-F8101                20250107.3      Stable      RIG_MODEL_ICF8101
  3087  Xiegu                  X6100                   20250107.6      Stable      RIG_MODEL_X6100
  3088  Xiegu                  G90                     20250107.11     Stable      RIG_MODEL_G90
  3089  Xiegu                  X5105                   20250107.2      Stable      RIG_MODEL_X5105
  3090  Icom                   IC-905                  20250107.1      Stable      RIG_MODEL_IC905
  3091  Xiegu                  X6200                   20250107.1      Stable      RIG_MODEL_X6200
  3092  Icom                   IC-7760                 20250107.0      Alpha       RIG_MODEL_IC7760
  4001  Icom                   IC-PCR1000              20200323.0      Stable      RIG_MODEL_PCR1000
  4002  Icom                   IC-PCR100               20200323.0      Stable      RIG_MODEL_PCR100
  4003  Icom                   IC-PCR1500              20200323.0      Stable      RIG_MODEL_PCR1500
  4004  Icom                   IC-PCR2500              20200323.0      Stable      RIG_MODEL_PCR2500
  5001  AOR                    AR8200                  20220630.0      Stable      RIG_MODEL_AR8200
  5002  AOR                    AR8000                  20220630.0      Stable      RIG_MODEL_AR8000
  5003  AOR                    AR7030                  20200324.0      Stable      RIG_MODEL_AR7030
  5004  AOR                    AR5000                  20220630.0      Stable      RIG_MODEL_AR5000
  5005  AOR                    AR3030                  20200113.0      Stable      RIG_MODEL_AR3030
  5006  AOR                    AR3000A                 20061007.0      Stable      RIG_MODEL_AR3000A
  5008  AOR                    AR2700                  20220630.0      Beta        RIG_MODEL_AR2700
  5013  AOR                    AR8600                  20220630.0      Stable      RIG_MODEL_AR8600
  5014  AOR                    AR5000A                 20220630.0      Stable      RIG_MODEL_AR5000A
  5015  AOR                    AR7030 Plus             20200319.0      Stable      RIG_MODEL_AR7030P
  5016  AOR                    SR2200                  20220630.0      Stable      RIG_MODEL_SR2200
  6001  JRC                    JST-145                 20200320.4      Stable      RIG_MODEL_JST145
  6002  JRC                    JST-245                 20200320.4      Stable      RIG_MODEL_JST245
  6005  JRC                    NRD-525                 20200320.0      Stable      RIG_MODEL_NRD525
  6006  JRC                    NRD-535D                20200320.1      Stable      RIG_MODEL_NRD535
  6007  JRC                    NRD-545 DSP             20200320.0      Stable      RIG_MODEL_NRD545
  8001  Uniden                 BC780xlt                20200621.0      Stable      RIG_MODEL_BC780
  8002  Uniden                 BC245xlt                20200621.0      Beta        RIG_MODEL_BC245
  8003  Uniden                 BC895xlt                20200621.0      Beta        RIG_MODEL_BC895
  8004  Radio Shack            PRO-2052                20200621.0      Beta        RIG_MODEL_PRO2052
  8006  Uniden                 BC250D                  20200621.0      Beta        RIG_MODEL_BC250
  8010  Uniden                 BCD-396T                20170808.0      Stable      RIG_MODEL_BCD396T
  8011  Uniden                 BCD-996T                20170808.0      Stable      RIG_MODEL_BCD996T
  8012  Uniden                 BC898T                  20200621.0      Beta        RIG_MODEL_BC898
  9002  Drake                  R-8A                    20200319.0      Stable      RIG_MODEL_DKR8A
  9003  Drake                  R-8B                    20200319.0      Beta        RIG_MODEL_DKR8B
 10004  Lowe                   HF-235                  20200112.0      Stable      RIG_MODEL_HF235
 11003  Racal                  RA6790/GM               20200113.0      Beta        RIG_MODEL_RA6790
 11005  Racal                  RA3702                  20210911.0      Stable      RIG_MODEL_RA3702
 12004  Watkins-Johnson        WJ-8888                 20040912.0      Beta        RIG_MODEL_WJ8888
 14002  Skanti                 TRP8000                 20191208.0      Beta        RIG_MODEL_TRP8000
 14004  Skanti                 TRP 8255 S R            20200323.0      Beta        RIG_MODEL_TRP8255
 15001  Winradio               WR-1000                 20110822.0      Beta        RIG_MODEL_WR1000
 15002  Winradio               WR-1500                 20110822.0      Beta        RIG_MODEL_WR1500
 15003  Winradio               WR-1550                 20110822.0      Beta        RIG_MODEL_WR1550
 15004  Winradio               WR-3100                 20110822.0      Beta        RIG_MODEL_WR3100
 15005  Winradio               WR-3150                 20110822.0      Beta        RIG_MODEL_WR3150
 15006  Winradio               WR-3500                 20110822.0      Beta        RIG_MODEL_WR3500
 15007  Winradio               WR-3700                 20110822.0      Beta        RIG_MODEL_WR3700
 15009  Winradio               WR-G313                 20191224.0      Stable      RIG_MODEL_G313
 16001  Ten-Tec                TT-550                  20190817.0      Stable      RIG_MODEL_TT550
 16002  Ten-Tec                TT-538 Jupiter          20240913.0      Stable      RIG_MODEL_TT538
 16003  Ten-Tec                RX-320                  20200113.0      Stable      RIG_MODEL_RX320
 16004  Ten-Tec                RX-340                  20160409.0      Beta        RIG_MODEL_RX340
 16005  Ten-Tec                RX-350                  20191208.0      Beta        RIG_MODEL_RX350
 16007  Ten-Tec                TT-516 Argonaut V       20191208.0      Stable      RIG_MODEL_TT516
 16008  Ten-Tec                TT-565/566 Orion I/II   20240621.0      Stable      RIG_MODEL_TT565
 16009  Ten-Tec                TT-585 Paragon          20200305.0      Stable      RIG_MODEL_TT585
 16011  Ten-Tec                TT-588 Omni VII         20231002.0      Stable      RIG_MODEL_TT588
 16012  Ten-Tec                RX-331                  20200911.0      Stable      RIG_MODEL_RX331
 16013  Ten-Tec                TT-599 Eagle            20240621.0      Stable      RIG_MODEL_TT599
 17001  Alinco                 DX-77                   20200323.1      Stable      RIG_MODEL_DX77
 17002  Alinco                 DX-SR8                  20200323.0      Stable      RIG_MODEL_DXSR8
 18001  Kachina                505DSP                  20240420.0      Stable      RIG_MODEL_505DSP
 22001  TAPR                   DSP-10                  20061007.0      Stable      RIG_MODEL_DSP10
 23001  FlexRadio              SDR-1000                20200323.0      Beta        RIG_MODEL_SDR1000
 23003  DTTS Microwave Society DttSP IPC               20200319.0      Stable      RIG_MODEL_DTTSP
 23004  DTTS Microwave Society DttSP UDP               20200319.0      Stable      RIG_MODEL_DTTSP_UDP
 23005  FlexRadio              SmartSDR Slice A        20240814.0      Stable      RIG_MODEL_SMARTSDR_A
 23006  FlexRadio              SmartSDR Slice B        20240814.0      Stable      RIG_MODEL_SMARTSDR_B
 23007  FlexRadio              SmartSDR Slice C        20240814.0      Stable      RIG_MODEL_SMARTSDR_C
 23008  FlexRadio              SmartSDR Slice D        20240814.0      Stable      RIG_MODEL_SMARTSDR_D
 23009  FlexRadio              SmartSDR Slice E        20240814.0      Stable      RIG_MODEL_SMARTSDR_E
 23010  FlexRadio              SmartSDR Slice F        20240814.0      Stable      RIG_MODEL_SMARTSDR_F
 23011  FlexRadio              SmartSDR Slice G        20240814.0      Stable      RIG_MODEL_SMARTSDR_G
 23012  FlexRadio              SmartSDR Slice H        20240814.0      Stable      RIG_MODEL_SMARTSDR_H
 24001  RFT                    EKD-500                 20031007.0      Stable      RIG_MODEL_EKD500
 25001  Elektor                Elektor 3/04            20200112.0      Stable      RIG_MODEL_ELEKTOR304
 25002  SAT-Schneider          DRT1                    20200112.0      Stable      RIG_MODEL_DRT1
 25003  Coding Technologies    Digital World Traveller 20200112.0      Beta        RIG_MODEL_DWT
 25006  AmQRP                  DDS-60                  20200112.0      Stable      RIG_MODEL_DDS60
 25007  Elektor                Elektor SDR-USB         20200112.0      Stable      RIG_MODEL_ELEKTOR507
 25008  mRS                    miniVNA                 20190817.0      Stable      RIG_MODEL_MINIVNA
 25009  SoftRock               Si570 AVR-USB           20200112.0      Stable      RIG_MODEL_SI570AVRUSB
 25011  KTH-SDR kit            Si570 PIC-USB           20200112.0      Stable      RIG_MODEL_SI570PICUSB
 25012  FiFi                   FiFi-SDR                20200112.0      Stable      RIG_MODEL_FIFISDR
 25013  AMSAT-UK               FUNcube Dongle          20210830.1      Stable      RIG_MODEL_FUNCUBEDONGLE
 25014  N2ADR                  HiQSDR                  20200323.0      Beta        RIG_MODEL_HIQSDR
 25015  Funkamateur            FA-SDR                  20200112.0      Stable      RIG_MODEL_FASDR
 25016  AE9RB                  Si570 Peaberry V1       20200112.0      Stable      RIG_MODEL_SI570PEABERRY1
 25017  AE9RB                  Si570 Peaberry V2       20200112.0      Stable      RIG_MODEL_SI570PEABERRY2
 25018  AMSAT-UK               FUNcube Dongle Pro+     20210830.1      Stable      RIG_MODEL_FUNCUBEDONGLEPLUS
 25019  HobbyPCB               RS-HFIQ                 20220430.0      Stable      RIG_MODEL_RSHFIQ
 26001  Video4Linux            SW/FM radio             20120107.0      Stable      RIG_MODEL_V4L
 26002  Video4Linux2           SW/FM radio             20191223.0      Stable      RIG_MODEL_V4L2
 27001  Rohde&Schwarz          ESMC                    20090803.0      Stable      RIG_MODEL_ESMC
 27002  Rohde&Schwarz          EB200                   20090803.0      Beta        RIG_MODEL_EB200
 27003  Rohde&Schwarz          XK2100                  20210901.0      Stable      RIG_MODEL_XK2100
 27004  Rohde&Schwarz          EK895/6                 20220813.0      Stable      RIG_MODEL_EK89X
 27005  Rohde&Schwarz          XK852                   20240921.0      Alpha       RIG_MODEL_XK852
 28001  Philips/Simoco         PRM8060                 20231002.0.0    Stable      RIG_MODEL_PRM8060
 29001  ADAT www.adat.ch       ADT-200A                20230927.0      Stable      RIG_MODEL_ADT_200A
 30001  Icom                   IC-M700PRO              20181007.0      Stable      RIG_MODEL_IC_M700PRO
 30002  Icom                   IC-M802                 20181007.0      Stable      RIG_MODEL_IC_M802
 30003  Icom                   IC-M710                 20181007.0      Stable      RIG_MODEL_IC_M710
 30004  Icom                   IC-M803                 20181007.0      Stable      RIG_MODEL_IC_M803
 31001  Dorji                  DRA818V                 20191209.0      Beta        RIG_MODEL_DORJI_DRA818V
 31002  Dorji                  DRA818U                 20191209.0      Beta        RIG_MODEL_DORJI_DRA818U
 32001  Barrett                2050                    20240422.0      Stable      RIG_MODEL_BARRETT_2050
 32002  Barrett                950                     20240422.1      Stable      RIG_MODEL_BARRETT_950
 32003  Barrett                4050                    20240422.0      Stable      RIG_MODEL_BARRETT_4050
 32004  Rhode&Schwarz          4100                    20240422.1      Beta        RIG_MODEL_BARRETT_4100
 33001  ELAD                   FDM-DUO                 20220608.0      Stable      RIG_MODEL_ELAD_FDM_DUO
 34001  CODAN                  Envoy                   20240318.0      Stable      RIG_MODEL_CODAN_ENVOY
 34002  CODAN                  NGT                     20240318.0      Stable      RIG_MODEL_CODAN_NGT
 35001  GOMSPACE               GS100                   20211117.0      Stable      RIG_MODEL_GS100
 36001  MDS                    4710                    20221114.0      Beta        RIG_MODEL_MDS4710
 36002  MDS                    9710                    20221116.0      Beta        RIG_MODEL_MDS9710
 37001  AnyTone                D578A                   20231001.0      Beta        RIG_MODEL_ATD578UVIII
 38001  Micom                  Micom 2/3               20240504.0      Alpha       RIG_MODEL_MICOM2
 39001  Commradio              CTX-10                  20240809.0      Stable      RIG_MODEL_CTX10
```

### 4.5

```
 Rig #  Mfg                    Model                   Version         Status      Macro
     1  Hamlib                 Dummy                   20220727.0      Stable      RIG_MODEL_DUMMY
     2  Hamlib                 NET rigctl              20220722.0      Stable      RIG_MODEL_NETRIGCTL
     4  FLRig                  FLRig                   20220910.0      Stable      RIG_MODEL_FLRIG
     5  TRXManager             TRXManager 5.7.630+     20210613.0      Stable      RIG_MODEL_TRXMANAGER_RIG
     6  Hamlib                 Dummy No VFO            20220510.0      Stable      RIG_MODEL_DUMMY_NOVFO
  1001  Yaesu                  FT-847                  20220525.0      Stable      RIG_MODEL_FT847
  1003  Yaesu                  FT-1000D                20210121.0      Stable      RIG_MODEL_FT1000D
  1004  Yaesu                  MARK-V FT-1000MP        20220421.0      Stable      RIG_MODEL_FT1000MPMKV
  1005  Yaesu                  FT-747GX                20220819.1      Stable      RIG_MODEL_FT747
  1006  Yaesu                  FT-757GX                20220429.0      Stable      RIG_MODEL_FT757
  1007  Yaesu                  FT-757GXII              20200325.0      Stable      RIG_MODEL_FT757GXII
  1009  Yaesu                  FT-767GX                20210221.0      Stable      RIG_MODEL_FT767
  1010  Yaesu                  FT-736R                 20210221.0      Stable      RIG_MODEL_FT736R
  1011  Yaesu                  FT-840                  20200323.0      Stable      RIG_MODEL_FT840
  1013  Yaesu                  FT-900                  20200323.0      Stable      RIG_MODEL_FT900
  1014  Yaesu                  FT-920                  20220529.0      Stable      RIG_MODEL_FT920
  1015  Yaesu                  FT-890                  20200323.0      Stable      RIG_MODEL_FT890
  1016  Yaesu                  FT-990                  20211231.0      Stable      RIG_MODEL_FT990
  1017  Yaesu                  FRG-100                 20160409.0      Stable      RIG_MODEL_FRG100
  1018  Yaesu                  FRG-9600                20160409.0      Alpha       RIG_MODEL_FRG9600
  1019  Yaesu                  FRG-8800                20160409.0      Alpha       RIG_MODEL_FRG8800
  1020  Yaesu                  FT-817                  20220419.0      Stable      RIG_MODEL_FT817
  1021  Yaesu                  FT-100                  20210929.0      Stable      RIG_MODEL_FT100
  1022  Yaesu                  FT-857                  20220712.0      Stable      RIG_MODEL_FT857
  1023  Yaesu                  FT-897                  20220404.0      Stable      RIG_MODEL_FT897
  1024  Yaesu                  FT-1000MP               20220421.0      Stable      RIG_MODEL_FT1000MP
  1025  Yaesu                  MARK-V Field FT-1000MP  20220421.0      Stable      RIG_MODEL_FT1000MPMKVFLD
  1026  Yaesu                  VR-5000                 20200505.0      Stable      RIG_MODEL_VR5000
  1027  Yaesu                  FT-450                  20221025.2      Stable      RIG_MODEL_FT450
  1028  Yaesu                  FT-950                  20221025.3      Stable      RIG_MODEL_FT950
  1029  Yaesu                  FT-2000                 20221025.1      Stable      RIG_MODEL_FT2000
  1030  Yaesu                  FTDX-9000               20221025.2      Stable      RIG_MODEL_FT9000
  1031  Yaesu                  FT-980                  20200114.0      Stable      RIG_MODEL_FT980
  1032  Yaesu                  FTDX-5000               20221025.6      Stable      RIG_MODEL_FTDX5000
  1033  Vertex Standard        VX-1700                 20210221.0      Stable      RIG_MODEL_VX1700
  1034  Yaesu                  FTDX-1200               20221025.3      Stable      RIG_MODEL_FTDX1200
  1035  Yaesu                  FT-991                  20221025.13     Stable      RIG_MODEL_FT991
  1036  Yaesu                  FT-891                  20221025.7      Stable      RIG_MODEL_FT891
  1037  Yaesu                  FTDX-3000               20221025.8      Stable      RIG_MODEL_FTDX3000
  1038  Yaesu                  FT-847UNI               20210221.0      Stable      RIG_MODEL_FT847UNI
  1039  Yaesu                  FT-600                  20201009.0      Stable      RIG_MODEL_FT600
  1040  Yaesu                  FTDX-101D               20221025.16     Stable      RIG_MODEL_FTDX101D
  1041  Yaesu                  FT-818                  20220419.0      Stable      RIG_MODEL_FT818
  1042  Yaesu                  FTDX-10                 20221025.3      Stable      RIG_MODEL_FTDX10
  1043  Yaesu                  FT-897D                 20220407.0      Stable      RIG_MODEL_FT897D
  1044  Yaesu                  FTDX-101MP              20221025.7      Stable      RIG_MODEL_FTDX101MP
  1045  M0NKA                  mcHF QRP                20220525.0      Stable      RIG_MODEL_MCHFQRP
  1046  Yaesu                  FT-450D                 20221025.2      Stable      RIG_MODEL_FT450
  1047  Yaesu                  FT-650                  20220525.0      Stable      RIG_MODEL_FT650
  1048  Yaesu                  FT-990 Old Rom          20220628.0      Stable      RIG_MODEL_FT990UNI
  1049  Yaesu                  FT-710                  20221025.1      Stable      RIG_MODEL_FT710
  2001  Kenwood                TS-50S                  20221021.0      Stable      RIG_MODEL_TS50
  2002  Kenwood                TS-440S                 20200407.2      Stable      RIG_MODEL_TS440
  2003  Kenwood                TS-450S                 20221021.0      Stable      RIG_MODEL_TS450S
  2004  Kenwood                TS-570D                 20221021.0      Stable      RIG_MODEL_TS570D
  2005  Kenwood                TS-690S                 20221021.0      Stable      RIG_MODEL_TS690S
  2006  Kenwood                TS-711                  20221021.0      Alpha       RIG_MODEL_TS711
  2007  Kenwood                TS-790                  20221021.0      Stable      RIG_MODEL_TS790
  2008  Kenwood                TS-811                  20221021.0      Alpha       RIG_MODEL_TS811
  2009  Kenwood                TS-850                  20221021.0      Stable      RIG_MODEL_TS850
  2010  Kenwood                TS-870S                 20221021.0      Stable      RIG_MODEL_TS870S
  2011  Kenwood                TS-940S                 20221021.0      Stable      RIG_MODEL_TS940
  2012  Kenwood                TS-950S                 20221021.1      Stable      RIG_MODEL_TS950S
  2013  Kenwood                TS-950SDX               20221021.1      Stable      RIG_MODEL_TS950SDX
  2014  Kenwood                TS-2000                 20221021.0      Stable      RIG_MODEL_TS2000
  2015  Kenwood                R-5000                  20200407.0      Stable      RIG_MODEL_R5000
  2016  Kenwood                TS-570S                 20221021.0      Stable      RIG_MODEL_TS570S
  2017  Kenwood                TH-D7A                  20200701.0      Stable      RIG_MODEL_THD7A
  2019  Kenwood                TH-F6A                  20200701.0      Stable      RIG_MODEL_THF6A
  2020  Kenwood                TH-F7E                  20200701.0      Stable      RIG_MODEL_THF7E
  2021  Elecraft               K2                      20221021.0      Stable      RIG_MODEL_K2
  2022  Kenwood                TS-930                  20221021.0      Alpha       RIG_MODEL_TS930
  2023  Kenwood                TH-G71                  20200701.0      Stable      RIG_MODEL_THG71
  2024  Kenwood                TS-680S                 20221021.0      Stable      RIG_MODEL_TS680S
  2025  Kenwood                TS-140S                 20221021.0      Stable      RIG_MODEL_TS140S
  2026  Kenwood                TM-D700                 20200701.0      Stable      RIG_MODEL_TMD700
  2027  Kenwood                TM-V7                   20200701.0      Stable      RIG_MODEL_TMV7
  2028  Kenwood                TS-480                  20221021.2      Stable      RIG_MODEL_TS480
  2029  Elecraft               K3                      20221021.23     Stable      RIG_MODEL_K3
  2030  Kenwood                TRC-80                  20221021.0      Stable      RIG_MODEL_TRC80
  2031  Kenwood                TS-590S                 20221021.2      Stable      RIG_MODEL_TS590S
  2032  SigFox                 Transfox                20111223.0      Stable      RIG_MODEL_TRANSFOX
  2033  Kenwood                TH-D72A                 20200701.0      Stable      RIG_MODEL_THD72A
  2034  Kenwood                TM-D710(G)              20221021.5      Stable      (null)
  2035  Kenwood                TM-V71(A)               20221021.1      Stable      RIG_MODEL_TMV71
  2036  FlexRadio              6xxx                    20220306.0      Stable      RIG_MODEL_F6K
  2037  Kenwood                TS-590SG                20221021.1      Stable      RIG_MODEL_TS590SG
  2038  Elecraft               XG3                     20200613.0      Stable      RIG_MODEL_XG3
  2039  Kenwood                TS-990S                 20221021.1      Stable      RIG_MODEL_TS990S
  2040  OpenHPSDR              PiHPSDR                 20221021.1      Stable      RIG_MODEL_HPSDR
  2041  Kenwood                TS-890S                 20221021.3      Stable      RIG_MODEL_TS890S
  2042  Kenwood                TH-D74                  20221021.3      Stable      RIG_MODEL_THD74
  2043  Elecraft               K3S                     20221021.18     Stable      RIG_MODEL_K3S
  2044  Elecraft               KX2                     20221021.16     Stable      RIG_MODEL_KX2
  2045  Elecraft               KX3                     20221021.17     Stable      RIG_MODEL_KX3
  2046  Hilberling             PT-8000A                20221021.0      Stable      RIG_MODEL_PT8000A
  2047  Elecraft               K4                      20221021.24     Stable      RIG_MODEL_K4
  2048  FlexRadio/ANAN         PowerSDR/Thetis         20220715.0      Stable      RIG_MODEL_POWERSDR
  2049  Malachite              DSP                     20221021.2      Stable      RIG_MODEL_MALACHITE
  2050  Lab599                 TX-500                  20221021.0      Stable      RIG_MODEL_LAB599_TX500
  2051  SDRPlay                SDRUno                  20221021.2      Stable      RIG_MODEL_SDRUNO
  3002  Icom                   IC-1275                 20220909.0      Stable      RIG_MODEL_IC1275
  3003  Icom                   IC-271                  20220909.0      Alpha       RIG_MODEL_IC271
  3004  Icom                   IC-275                  20220909.0      Stable      RIG_MODEL_IC275
  3005  Icom                   IC-375                  20220909.0      Stable      RIG_MODEL_IC375
  3006  Icom                   IC-471                  20220909.0      Alpha       RIG_MODEL_IC471
  3007  Icom                   IC-475                  20220909.0      Stable      RIG_MODEL_IC475
  3008  Icom                   IC-575                  20220909.0      Stable      RIG_MODEL_IC575
  3009  Icom                   IC-706                  20220909.1      Stable      RIG_MODEL_IC706
  3010  Icom                   IC-706MkII              20220909.1      Stable      RIG_MODEL_IC706MKII
  3011  Icom                   IC-706MkIIG             20220909.2      Stable      RIG_MODEL_IC706MKIIG
  3012  Icom                   IC-707                  20220909.0      Alpha       RIG_MODEL_IC707
  3013  Icom                   IC-718                  20220909.1      Stable      RIG_MODEL_IC718
  3014  Icom                   IC-725                  20220909.0      Stable      RIG_MODEL_IC725
  3015  Icom                   IC-726                  20220909.0      Stable      RIG_MODEL_IC726
  3016  Icom                   IC-728                  20220909.0      Alpha       RIG_MODEL_IC728
  3017  Icom                   IC-729                  20220909.0      Stable      RIG_MODEL_IC729
  3019  Icom                   IC-735                  20220909.0      Stable      RIG_MODEL_IC735
  3020  Icom                   IC-736                  20220909.0      Alpha       RIG_MODEL_IC736
  3021  Icom                   IC-737                  20220909.0      Alpha       RIG_MODEL_IC737
  3022  Icom                   IC-738                  20220909.0      Alpha       RIG_MODEL_IC738
  3023  Icom                   IC-746                  20220909.3      Stable      RIG_MODEL_IC746
  3024  Icom                   IC-751                  20220909.0      Stable      RIG_MODEL_IC751
  3026  Icom                   IC-756                  20220909.3      Stable      RIG_MODEL_IC756
  3027  Icom                   IC-756PRO               20220909.3      Stable      RIG_MODEL_IC756PRO
  3028  Icom                   IC-761                  20220909.0      Stable      RIG_MODEL_IC761
  3029  Icom                   IC-765                  20220909.0      Stable      RIG_MODEL_IC765
  3030  Icom                   IC-775                  20220909.0      Alpha       RIG_MODEL_IC775
  3031  Icom                   IC-781                  20220909.1      Stable      RIG_MODEL_IC781
  3032  Icom                   IC-820H                 20220909.0      Beta        RIG_MODEL_IC820
  3034  Icom                   IC-821H                 20220909.1      Stable      RIG_MODEL_IC821H
  3035  Icom                   IC-970                  20220909.0      Alpha       RIG_MODEL_IC970
  3036  Icom                   IC-R10                  20220909.0      Stable      RIG_MODEL_ICR10
  3037  Icom                   IC-R71                  20220909.0      Alpha       RIG_MODEL_ICR71
  3038  Icom                   IC-R72                  20220909.0      Alpha       RIG_MODEL_ICR72
  3039  Icom                   IC-R75                  20220909.0      Stable      RIG_MODEL_ICR75
  3040  Icom                   IC-R7000                20220909.0      Beta        RIG_MODEL_ICR7000
  3041  Icom                   IC-R7100                20220909.0      Alpha       RIG_MODEL_ICR7100
  3042  Icom                   ICR-8500                20220909.0      Stable      RIG_MODEL_ICR8500
  3043  Icom                   IC-R9000                20220909.0      Beta        RIG_MODEL_ICR9000
  3044  Icom                   IC-910                  20220909.1      Stable      RIG_MODEL_IC910
  3045  Icom                   IC-78                   20220909.0      Alpha       RIG_MODEL_IC78
  3046  Icom                   IC-746PRO               20220909.2      Stable      RIG_MODEL_IC746PRO
  3047  Icom                   IC-756PROII             20220909.3      Stable      RIG_MODEL_IC756PROII
  3051  Ten-Tec                Omni VI Plus            20220909.0      Stable      RIG_MODEL_OMNIVIP
  3052  Optoelectronics        OptoScan535             20220909.0      Stable      RIG_MODEL_OS535
  3053  Optoelectronics        OptoScan456             20220909.0      Stable      RIG_MODEL_OS456
  3054  Icom                   IC ID-1                 20220909.0      Alpha       RIG_MODEL_ICID1
  3055  Icom                   IC-703                  20220909.1      Stable      RIG_MODEL_IC703
  3056  Icom                   IC-7800                 20220909.6      Stable      RIG_MODEL_IC7800
  3057  Icom                   IC-756PROIII            20220909.3      Stable      RIG_MODEL_IC756PROIII
  3058  Icom                   IC-R20                  20220909.0      Stable      RIG_MODEL_ICR20
  3060  Icom                   IC-7000                 20220909.3      Stable      RIG_MODEL_IC7000
  3061  Icom                   IC-7200                 20220909.2      Stable      RIG_MODEL_IC7200
  3062  Icom                   IC-7700                 20220909.2      Stable      RIG_MODEL_IC7700
  3063  Icom                   IC-7600                 20220909.4      Stable      RIG_MODEL_IC7600
  3064  Ten-Tec                Delta II                20220909.0      Alpha       RIG_MODEL_DELTAII
  3065  Icom                   IC-92D                  20220909.0      Alpha       RIG_MODEL_IC92D
  3066  Icom                   IC-R9500                20220909.0      Stable      RIG_MODEL_ICR9500
  3067  Icom                   IC-7410                 20220909.2      Alpha       RIG_MODEL_IC7410
  3068  Icom                   IC-9100                 20220909.3      Stable      RIG_MODEL_IC9100
  3069  Icom                   IC-RX7                  20220909.0      Alpha       RIG_MODEL_ICRX7
  3070  Icom                   IC-7100                 20220909.3      Stable      RIG_MODEL_IC7100
  3071  Icom                   ID-5100                 20220909.1      Beta        RIG_MODEL_ID5100
  3072  Icom                   IC-2730                 20220909.0      Alpha       RIG_MODEL_IC2730
  3073  Icom                   IC-7300                 20220909.8      Stable      RIG_MODEL_IC7300
  3074  Microtelecom           Perseus                 20220909.0      Beta        RIG_MODEL_PERSEUS
  3075  Icom                   IC-7850/7851            20220909.4      Stable      RIG_MODEL_IC785x
  3076  Xiegu                  X108G                   20220909.2      Stable      RIG_MODEL_X108G
  3077  Icom                   IC-R6                   20220909.0      Stable      RIG_MODEL_ICR6
  3078  Icom                   IC-7610                 20220909.7      Stable      RIG_MODEL_IC7610
  3079  Icom                   IC-R8600                20220909.1      Beta        RIG_MODEL_ICR8600
  3080  Icom                   IC-R30                  20220909.0      Beta        RIG_MODEL_ICR30
  3081  Icom                   IC-9700                 20220909.9      Stable      RIG_MODEL_IC9700
  3082  Icom                   ID-4100                 20220909.0      Alpha       RIG_MODEL_ID4100
  3083  Icom                   ID-31                   20220909.0      Alpha       RIG_MODEL_ID31
  3084  Icom                   ID-51                   20220909.0      Alpha       RIG_MODEL_ID51
  3085  Icom                   IC-705                  20220909.6      Stable      RIG_MODEL_IC705
  3086  Icom                   IC-F8101                20220909.2      Stable      RIG_MODEL_ICF8101
  3087  Xiegu                  X6100                   20220909.3      Stable      RIG_MODEL_X6100
  3088  Xiegu                  G90                     20220909.2      Stable      RIG_MODEL_G90
  3089  Xiegu                  X5105                   20220909.1      Stable      RIG_MODEL_X5105
  4001  Icom                   IC-PCR1000              20200323.0      Stable      RIG_MODEL_PCR1000
  4002  Icom                   IC-PCR100               20200323.0      Stable      RIG_MODEL_PCR100
  4003  Icom                   IC-PCR1500              20200323.0      Stable      RIG_MODEL_PCR1500
  4004  Icom                   IC-PCR2500              20200323.0      Stable      RIG_MODEL_PCR2500
  5001  AOR                    AR8200                  20220630.0      Beta        RIG_MODEL_AR8200
  5002  AOR                    AR8000                  20220630.0      Stable      RIG_MODEL_AR8000
  5003  AOR                    AR7030                  20200324.0      Stable      RIG_MODEL_AR7030
  5004  AOR                    AR5000                  20220630.0      Stable      RIG_MODEL_AR5000
  5005  AOR                    AR3030                  20200113.0      Stable      RIG_MODEL_AR3030
  5006  AOR                    AR3000A                 20061007.0      Stable      RIG_MODEL_AR3000A
  5008  AOR                    AR2700                  20220630.0      Alpha       RIG_MODEL_AR2700
  5013  AOR                    AR8600                  20220630.0      Stable      RIG_MODEL_AR8600
  5014  AOR                    AR5000A                 20220630.0      Beta        RIG_MODEL_AR5000A
  5015  AOR                    AR7030 Plus             20200319.0      Stable      RIG_MODEL_AR7030P
  5016  AOR                    SR2200                  20220630.0      Stable      RIG_MODEL_SR2200
  6001  JRC                    JST-145                 20200320.3      Stable      RIG_MODEL_JST145
  6002  JRC                    JST-245                 20200320.3      Stable      RIG_MODEL_JST245
  6005  JRC                    NRD-525                 20200320.0      Beta        RIG_MODEL_NRD525
  6006  JRC                    NRD-535D                20200320.0      Stable      RIG_MODEL_NRD535
  6007  JRC                    NRD-545 DSP             20200320.0      Stable      RIG_MODEL_NRD545
  8001  Uniden                 BC780xlt                20200621.0      Stable      RIG_MODEL_BC780
  8002  Uniden                 BC245xlt                20200621.0      Alpha       RIG_MODEL_BC245
  8003  Uniden                 BC895xlt                20200621.0      Alpha       RIG_MODEL_BC895
  8004  Radio Shack            PRO-2052                20200621.0      Alpha       RIG_MODEL_PRO2052
  8006  Uniden                 BC250D                  20200621.0      Alpha       RIG_MODEL_BC250
  8010  Uniden                 BCD-396T                20170808.0      Beta        RIG_MODEL_BCD396T
  8011  Uniden                 BCD-996T                20170808.0      Beta        RIG_MODEL_BCD996T
  8012  Uniden                 BC898T                  20200621.0      Alpha       RIG_MODEL_BC898
  9002  Drake                  R-8A                    20200319.0      Stable      RIG_MODEL_DKR8A
  9003  Drake                  R-8B                    20200319.0      Alpha       RIG_MODEL_DKR8B
 10004  Lowe                   HF-235                  20200112.0      Beta        RIG_MODEL_HF235
 11003  Racal                  RA6790/GM               20200113.0      Alpha       RIG_MODEL_RA6790
 11005  Racal                  RA3702                  20210911.0      Beta        RIG_MODEL_RA3702
 12004  Watkins-Johnson        WJ-8888                 20040912.0      Alpha       RIG_MODEL_WJ8888
 14002  Skanti                 TRP8000                 20191208.0      Alpha       RIG_MODEL_TRP8000
 14004  Skanti                 TRP 8255 S R            20200323.0      Alpha       RIG_MODEL_TRP8255
 15001  Winradio               WR-1000                 20110822.0      Alpha       RIG_MODEL_WR1000
 15002  Winradio               WR-1500                 20110822.0      Alpha       RIG_MODEL_WR1500
 15003  Winradio               WR-1550                 20110822.0      Alpha       RIG_MODEL_WR1550
 15004  Winradio               WR-3100                 20110822.0      Alpha       RIG_MODEL_WR3100
 15005  Winradio               WR-3150                 20110822.0      Alpha       RIG_MODEL_WR3150
 15006  Winradio               WR-3500                 20110822.0      Alpha       RIG_MODEL_WR3500
 15007  Winradio               WR-3700                 20110822.0      Alpha       RIG_MODEL_WR3700
 15009  Winradio               WR-G313                 20191224.0      Beta        RIG_MODEL_G313
 16001  Ten-Tec                TT-550                  20190817.0      Stable      RIG_MODEL_TT550
 16002  Ten-Tec                TT-538 Jupiter          20191209.0      Stable      RIG_MODEL_TT538
 16003  Ten-Tec                RX-320                  20200113.0      Stable      RIG_MODEL_RX320
 16004  Ten-Tec                RX-340                  20160409.0      Alpha       RIG_MODEL_RX340
 16005  Ten-Tec                RX-350                  20191208.0      Alpha       RIG_MODEL_RX350
 16007  Ten-Tec                TT-516 Argonaut V       20191208.0      Stable      RIG_MODEL_TT516
 16008  Ten-Tec                TT-565 Orion            20220614.0      Stable      RIG_MODEL_TT565
 16009  Ten-Tec                TT-585 Paragon          20200305.0      Stable      RIG_MODEL_TT585
 16011  Ten-Tec                TT-588 Omni VII         20220718.0      Stable      RIG_MODEL_TT588
 16012  Ten-Tec                RX-331                  20200911.0      Stable      RIG_MODEL_RX331
 16013  Ten-Tec                TT-599 Eagle            20220614.0      Stable      RIG_MODEL_TT599
 17001  Alinco                 DX-77                   20200323.0      Stable      RIG_MODEL_DX77
 17002  Alinco                 DX-SR8                  20200323.0      Stable      RIG_MODEL_DXSR8
 18001  Kachina                505DSP                  20061007.0      Beta        RIG_MODEL_505DSP
 22001  TAPR                   DSP-10                  20061007.0      Beta        RIG_MODEL_DSP10
 23001  Flex-radio             SDR-1000                20200323.0      Alpha       RIG_MODEL_SDR1000
 23003  DTTS Microwave Society DttSP IPC               20200319.0      Beta        RIG_MODEL_DTTSP
 23004  DTTS Microwave Society DttSP UDP               20200319.0      Beta        RIG_MODEL_DTTSP_UDP
 24001  RFT                    EKD-500                 20031007.0      Beta        RIG_MODEL_EKD500
 25001  Elektor                Elektor 3/04            20200112.0      Stable      RIG_MODEL_ELEKTOR304
 25002  SAT-Schneider          DRT1                    20200112.0      Stable      RIG_MODEL_DRT1
 25003  Coding Technologies    Digital World Traveller 20200112.0      Alpha       RIG_MODEL_DWT
 25006  AmQRP                  DDS-60                  20200112.0      Beta        RIG_MODEL_DDS60
 25007  Elektor                Elektor SDR-USB         20200112.0      Stable      RIG_MODEL_ELEKTOR507
 25008  mRS                    miniVNA                 20190817.0      Beta        RIG_MODEL_MINIVNA
 25009  SoftRock               Si570 AVR-USB           20200112.0      Stable      RIG_MODEL_SI570AVRUSB
 25011  KTH-SDR kit            Si570 PIC-USB           20200112.0      Stable      RIG_MODEL_SI570PICUSB
 25012  FiFi                   FiFi-SDR                20200112.0      Stable      RIG_MODEL_FIFISDR
 25013  AMSAT-UK               FUNcube Dongle          20210830.1      Stable      RIG_MODEL_FUNCUBEDONGLE
 25014  N2ADR                  HiQSDR                  20200323.0      Alpha       RIG_MODEL_HIQSDR
 25015  Funkamateur            FA-SDR                  20200112.0      Beta        RIG_MODEL_FASDR
 25016  AE9RB                  Si570 Peaberry V1       20200112.0      Stable      RIG_MODEL_SI570PEABERRY1
 25017  AE9RB                  Si570 Peaberry V2       20200112.0      Stable      RIG_MODEL_SI570PEABERRY2
 25018  AMSAT-UK               FUNcube Dongle Pro+     20210830.1      Stable      RIG_MODEL_FUNCUBEDONGLEPLUS
 25019  HobbyPCB               RS-HFIQ                 20220430.0      Stable      RIG_MODEL_RSHFIQ
 26001  Video4Linux            SW/FM radio             20120107.0      Stable      RIG_MODEL_V4L
 26002  Video4Linux2           SW/FM radio             20191223.0      Beta        RIG_MODEL_V4L2
 27001  Rohde&Schwarz          ESMC                    20090803.0      Beta        RIG_MODEL_ESMC
 27002  Rohde&Schwarz          EB200                   20090803.0      Alpha       RIG_MODEL_EB200
 27003  Rohde&Schwarz          XK2100                  20210901.0      Stable      RIG_MODEL_XK2100
 27004  Rohde&Schwarz          EK895/6                 20220813.0      Beta        RIG_MODEL_EK89X
 28001  Philips/Simoco         PRM8060                 20210416.0      Stable      RIG_MODEL_PRM8060
 29001  ADAT www.adat.ch       ADT-200A                20191206.0      Stable      RIG_MODEL_ADT_200A
 30001  Icom                   IC-M700PRO              20181007.0      Beta        RIG_MODEL_IC_M700PRO
 30002  Icom                   IC-M802                 20181007.0      Stable      RIG_MODEL_IC_M802
 30003  Icom                   IC-M710                 20181007.0      Stable      RIG_MODEL_IC_M710
 30004  Icom                   IC-M803                 20181007.0      Stable      RIG_MODEL_IC_M803
 31001  Dorji                  DRA818V                 20191209.0      Alpha       RIG_MODEL_DORJI_DRA818V
 31002  Dorji                  DRA818U                 20191209.0      Alpha       RIG_MODEL_DORJI_DRA818U
 32001  Barrett                2050                    20220113.0      Stable      RIG_MODEL_BARRETT_2050
 32002  Barrett                950                     20220113.0      Stable      RIG_MODEL_BARRETT_950
 32003  Barrett                4050                    20220113.0f     Stable      RIG_MODEL_BARRETT_4050
 33001  ELAD                   FDM-DUO                 20220608.0      Stable      RIG_MODEL_ELAD_FDM_DUO
 34001  CODAN                  Envoy                   20211228.0      Stable      RIG_MODEL_CODAN_ENVOY
 34002  CODAN                  NGT                     20211228.0      Stable      RIG_MODEL_CODAN_NGT
 35001  GOMSPACE               GS100                   20211117.0      Beta        RIG_MODEL_GS100
```

### 4.4

```
 Rig #  Mfg                    Model                   Version         Status      Macro
     1  Hamlib                 Dummy                   20211130.0      Stable      RIG_MODEL_DUMMY
     2  Hamlib                 NET rigctl              20211123.0      Stable      RIG_MODEL_NETRIGCTL
     4  FLRig                  FLRig                   202101014.0     Stable      RIG_MODEL_FLRIG
     5  TRXManager             TRXManager 5.7.630+     20210613.0      Stable      RIG_MODEL_TRXMANAGER_RIG
     6  Hamlib                 Dummy No VFO            20210504.0      Stable      RIG_MODEL_DUMMY_NOVFO
     7  Expert Elec            TCI1.X                  20211125.0      Alpha       RIG_MODEL_TCI1X
  1001  Yaesu                  FT-847                  20210221.0      Stable      RIG_MODEL_FT847
  1003  Yaesu                  FT-1000D                20210121.0      Stable      RIG_MODEL_FT1000D
  1004  Yaesu                  MARK-V FT-1000MP        20211014.0      Stable      RIG_MODEL_FT1000MPMKV
  1005  Yaesu                  FT-747GX                20200323.0      Stable      RIG_MODEL_FT747
  1006  Yaesu                  FT-757GX                20200325.0      Stable      RIG_MODEL_FT757
  1007  Yaesu                  FT-757GXII              20200325.0      Stable      RIG_MODEL_FT757GXII
  1009  Yaesu                  FT-767GX                20210221.0      Stable      RIG_MODEL_FT767
  1010  Yaesu                  FT-736R                 20210221.0      Stable      RIG_MODEL_FT736R
  1011  Yaesu                  FT-840                  20200323.0      Stable      RIG_MODEL_FT840
  1013  Yaesu                  FT-900                  20200323.0      Stable      RIG_MODEL_FT900
  1014  Yaesu                  FT-920                  20210221.0      Stable      RIG_MODEL_FT920
  1015  Yaesu                  FT-890                  20200323.0      Stable      RIG_MODEL_FT890
  1016  Yaesu                  FT-990                  20201009.0      Alpha       RIG_MODEL_FT990
  1017  Yaesu                  FRG-100                 20160409.0      Stable      RIG_MODEL_FRG100
  1018  Yaesu                  FRG-9600                20160409.0      Untested    RIG_MODEL_FRG9600
  1019  Yaesu                  FRG-8800                20160409.0      Untested    RIG_MODEL_FRG8800
  1020  Yaesu                  FT-817                  20210916.0      Stable      RIG_MODEL_FT817
  1021  Yaesu                  FT-100                  20210929.0      Stable      RIG_MODEL_FT100
  1022  Yaesu                  FT-857                  20210330.0      Stable      RIG_MODEL_FT857
  1023  Yaesu                  FT-897                  20201215.0      Stable      RIG_MODEL_FT897
  1024  Yaesu                  FT-1000MP               20211113.0      Stable      RIG_MODEL_FT1000MP
  1025  Yaesu                  MARK-V Field FT-1000MP  20211014.0      Stable      RIG_MODEL_FT1000MPMKVFLD
  1026  Yaesu                  VR-5000                 20200505.0      Alpha       RIG_MODEL_VR5000
  1027  Yaesu                  FT-450                  20211202.1      Stable      RIG_MODEL_FT450
  1028  Yaesu                  FT-950                  20211202.2      Stable      RIG_MODEL_FT950
  1029  Yaesu                  FT-2000                 20211202.1      Stable      RIG_MODEL_FT2000
  1030  Yaesu                  FTDX-9000               20211202.1      Stable      RIG_MODEL_FT9000
  1031  Yaesu                  FT-980                  20200114.0      Stable      RIG_MODEL_FT980
  1032  Yaesu                  FTDX-5000               20211202.1      Stable      RIG_MODEL_FTDX5000
  1033  Vertex Standard        VX-1700                 20210221.0      Alpha       RIG_MODEL_VX1700
  1034  Yaesu                  FTDX-1200               20211202.3      Stable      RIG_MODEL_FTDX1200
  1035  Yaesu                  FT-991                  20211202.8      Stable      RIG_MODEL_FT991
  1036  Yaesu                  FT-891                  20211202.5      Stable      RIG_MODEL_FT891
  1037  Yaesu                  FTDX-3000               20211202.5      Stable      RIG_MODEL_FTDX3000
  1038  Yaesu                  FT-847UNI               20210221.0      Stable      RIG_MODEL_FT847UNI
  1039  Yaesu                  FT-600                  20201009.0      Stable      RIG_MODEL_FT600
  1040  Yaesu                  FTDX-101D               20211202.13     Stable      RIG_MODEL_FTDX101D
  1041  Yaesu                  FT-818                  20200710.0      Stable      RIG_MODEL_FT818
  1042  Yaesu                  FTDX-10                 20211202.1      Stable      RIG_MODEL_FTDX10
  1043  Yaesu                  FT-897D                 20210103.0      Stable      RIG_MODEL_FT897D
  1044  Yaesu                  FTDX-101MP              20211202.4      Stable      RIG_MODEL_FTDX101MP
  1045  M0NKA                  mcHF QRP                20211103.0      Beta        RIG_MODEL_MCHFQRP
  2001  Kenwood                TS-50S                  20211128.0      Alpha       RIG_MODEL_TS50
  2002  Kenwood                TS-440S                 20200407.0      Stable      RIG_MODEL_TS440
  2003  Kenwood                TS-450S                 20211128.0      Stable      RIG_MODEL_TS450S
  2004  Kenwood                TS-570D                 20211128.0      Stable      RIG_MODEL_TS570D
  2005  Kenwood                TS-690S                 20211128.0      Stable      RIG_MODEL_TS690S
  2006  Kenwood                TS-711                  20211128.0      Untested    RIG_MODEL_TS711
  2007  Kenwood                TS-790                  20211128.0      Stable      RIG_MODEL_TS790
  2008  Kenwood                TS-811                  20211128.0      Untested    RIG_MODEL_TS811
  2009  Kenwood                TS-850                  20211128.0      Stable      RIG_MODEL_TS850
  2010  Kenwood                TS-870S                 20211128.0      Stable      RIG_MODEL_TS870S
  2011  Kenwood                TS-940S                 20211128.0      Stable      RIG_MODEL_TS940
  2012  Kenwood                TS-950S                 20211128.0      Stable      RIG_MODEL_TS950S
  2013  Kenwood                TS-950SDX               20211128.0      Stable      RIG_MODEL_TS950SDX
  2014  Kenwood                TS-2000                 20211128.0      Stable      RIG_MODEL_TS2000
  2015  Kenwood                R-5000                  20200407.0      Alpha       RIG_MODEL_R5000
  2016  Kenwood                TS-570S                 20211128.0      Stable      RIG_MODEL_TS570S
  2017  Kenwood                TH-D7A                  20200701.0      Stable      RIG_MODEL_THD7A
  2019  Kenwood                TH-F6A                  20200701.0      Stable      RIG_MODEL_THF6A
  2020  Kenwood                TH-F7E                  20200701.0      Stable      RIG_MODEL_THF7E
  2021  Elecraft               K2                      20211128.0      Stable      RIG_MODEL_K2
  2022  Kenwood                TS-930                  20211128.0      Untested    RIG_MODEL_TS930
  2023  Kenwood                TH-G71                  20200701.0      Stable      RIG_MODEL_THG71
  2024  Kenwood                TS-680S                 20211128.0      Stable      RIG_MODEL_TS680S
  2025  Kenwood                TS-140S                 20211128.0      Stable      RIG_MODEL_TS140S
  2026  Kenwood                TM-D700                 20200701.0      Stable      RIG_MODEL_TMD700
  2027  Kenwood                TM-V7                   20200701.0      Stable      RIG_MODEL_TMV7
  2028  Kenwood                TS-480                  20211128.1      Stable      RIG_MODEL_TS480
  2029  Elecraft               K3                      20211128.19     Stable      RIG_MODEL_K3
  2030  Kenwood                TRC-80                  20211128.0      Alpha       RIG_MODEL_TRC80
  2031  Kenwood                TS-590S                 20211128.0      Stable      RIG_MODEL_TS590S
  2032  SigFox                 Transfox                20111223.0      Alpha       RIG_MODEL_TRANSFOX
  2033  Kenwood                TH-D72A                 20200701.0      Stable      RIG_MODEL_THD72A
  2034  Kenwood                TM-D710(G)              20211128.0      Stable      RIG_MODEL_TMD710
  2036  FlexRadio              6xxx                    20210911.0      Stable      RIG_MODEL_F6K
  2037  Kenwood                TS-590SG                20211128.0      Stable      RIG_MODEL_TS590SG
  2038  Elecraft               XG3                     20200613.0      Stable      RIG_MODEL_XG3
  2039  Kenwood                TS-990s                 20211128.1      Stable      RIG_MODEL_TS990S
  2040  OpenHPSDR              PiHPSDR                 20211128.1      Stable      RIG_MODEL_HPSDR
  2041  Kenwood                TS-890S                 20211128.1      Stable      RIG_MODEL_TS890S
  2042  Kenwood                TH-D74                  20211128.2      Stable      RIG_MODEL_THD74
  2043  Elecraft               K3S                     20211128.15     Stable      RIG_MODEL_K3S
  2044  Elecraft               KX2                     20211128.14     Stable      RIG_MODEL_KX2
  2045  Elecraft               KX3                     20211128.15     Stable      RIG_MODEL_KX3
  2046  Hilberling             PT-8000A                20211128.0      Stable      RIG_MODEL_PT8000A
  2047  Elecraft               K4                      20211128.18     Stable      RIG_MODEL_K4
  2048  FlexRadio/ANAN         PowerSDR/Thetis         20210605.0      Stable      RIG_MODEL_POWERSDR
  2049  Malachite              DSP                     20211128.0      Stable      RIG_MODEL_MALACHITE
  3002  Icom                   IC-1275                 20211120.0      Stable      RIG_MODEL_IC1275
  3003  Icom                   IC-271                  20211120.0      Untested    RIG_MODEL_IC271
  3004  Icom                   IC-275                  20211120.0      Stable      RIG_MODEL_IC275
  3006  Icom                   IC-471                  20211120.0      Untested    RIG_MODEL_IC471
  3007  Icom                   IC-475                  20211120.0      Stable      RIG_MODEL_IC475
  3008  Icom                   IC-575                  20211120.0      Stable      RIG_MODEL_IC575
  3009  Icom                   IC-706                  20211120.1      Stable      RIG_MODEL_IC706
  3010  Icom                   IC-706MkII              20211120.1      Stable      RIG_MODEL_IC706MKII
  3011  Icom                   IC-706MkIIG             20211120.1      Stable      RIG_MODEL_IC706MKIIG
  3012  Icom                   IC-707                  20211120.0      Untested    RIG_MODEL_IC707
  3013  Icom                   IC-718                  20211120.1      Stable      RIG_MODEL_IC718
  3014  Icom                   IC-725                  20211120.0      Stable      RIG_MODEL_IC725
  3015  Icom                   IC-726                  20211120.0      Stable      RIG_MODEL_IC726
  3016  Icom                   IC-728                  20211120.0      Untested    RIG_MODEL_IC728
  3017  Icom                   IC-729                  20211120.0      Stable      RIG_MODEL_IC729
  3019  Icom                   IC-735                  20211120.0      Stable      RIG_MODEL_IC735
  3020  Icom                   IC-736                  20211120.0      Untested    RIG_MODEL_IC736
  3021  Icom                   IC-737                  20211120.0      Untested    RIG_MODEL_IC737
  3022  Icom                   IC-738                  20211120.0      Untested    RIG_MODEL_IC738
  3023  Icom                   IC-746                  20211120.1      Stable      RIG_MODEL_IC746
  3024  Icom                   IC-751                  20211120.0      Stable      RIG_MODEL_IC751
  3026  Icom                   IC-756                  20211120.2      Stable      RIG_MODEL_IC756
  3027  Icom                   IC-756PRO               20211120.2      Stable      RIG_MODEL_IC756PRO
  3028  Icom                   IC-761                  20211120.0      Stable      RIG_MODEL_IC761
  3029  Icom                   IC-765                  20211120.0      Stable      RIG_MODEL_IC765
  3030  Icom                   IC-775                  20211120.0      Untested    RIG_MODEL_IC775
  3031  Icom                   IC-781                  20211120.1      Stable      RIG_MODEL_IC781
  3032  Icom                   IC-820H                 20211120.0      Alpha       RIG_MODEL_IC820
  3034  Icom                   IC-821H                 20211120.1      Stable      RIG_MODEL_IC821H
  3035  Icom                   IC-970                  20211120.0      Untested    RIG_MODEL_IC970
  3036  Icom                   IC-R10                  20211120.0      Stable      RIG_MODEL_ICR10
  3037  Icom                   IC-R71                  20211120.0      Untested    RIG_MODEL_ICR71
  3038  Icom                   IC-R72                  20211120.0      Untested    RIG_MODEL_ICR72
  3039  Icom                   IC-R75                  20211120.0      Stable      RIG_MODEL_ICR75
  3040  Icom                   IC-R7000                20211120.0      Alpha       RIG_MODEL_ICR7000
  3041  Icom                   IC-R7100                20211120.0      Untested    RIG_MODEL_ICR7100
  3042  Icom                   ICR-8500                20211120.0      Stable      RIG_MODEL_ICR8500
  3043  Icom                   IC-R9000                20211120.0      Alpha       RIG_MODEL_ICR9000
  3044  Icom                   IC-910                  20211120.1      Stable      RIG_MODEL_IC910
  3045  Icom                   IC-78                   20211120.0      Untested    RIG_MODEL_IC78
  3046  Icom                   IC-746PRO               20211120.1      Stable      RIG_MODEL_IC746PRO
  3047  Icom                   IC-756PROII             20211120.2      Stable      RIG_MODEL_IC756PROII
  3051  Ten-Tec                Omni VI Plus            20211120.0      Stable      RIG_MODEL_OMNIVIP
  3052  Optoelectronics        OptoScan535             20211120.0      Stable      RIG_MODEL_OS535
  3053  Optoelectronics        OptoScan456             20211120.0      Stable      RIG_MODEL_OS456
  3054  Icom                   IC ID-1                 20211120.0      Untested    RIG_MODEL_ICID1
  3055  Icom                   IC-703                  20211120.1      Stable      RIG_MODEL_IC703
  3056  Icom                   IC-7800                 20211120.5      Stable      RIG_MODEL_IC7800
  3057  Icom                   IC-756PROIII            20211120.2      Stable      RIG_MODEL_IC756PROIII
  3058  Icom                   IC-R20                  20211120.0      Stable      RIG_MODEL_ICR20
  3060  Icom                   IC-7000                 20211120.2      Stable      RIG_MODEL_IC7000
  3061  Icom                   IC-7200                 20211120.1      Stable      RIG_MODEL_IC7200
  3062  Icom                   IC-7700                 20211120.1      Stable      RIG_MODEL_IC7700
  3063  Icom                   IC-7600                 20211120.2      Stable      RIG_MODEL_IC7600
  3064  Ten-Tec                Delta II                20211120.0      Untested    RIG_MODEL_DELTAII
  3065  Icom                   IC-92D                  20211120.0      Untested    RIG_MODEL_IC92D
  3066  Icom                   IC-R9500                20211120.0      Stable      RIG_MODEL_ICR9500
  3067  Icom                   IC-7410                 20211120.1      Untested    RIG_MODEL_IC7410
  3068  Icom                   IC-9100                 20211120.1      Stable      RIG_MODEL_IC9100
  3069  Icom                   IC-RX7                  20211120.0      Untested    RIG_MODEL_ICRX7
  3070  Icom                   IC-7100                 20211120.2      Stable      RIG_MODEL_IC7100
  3071  Icom                   ID-5100                 20211120.0      Untested    RIG_MODEL_ID5100
  3072  Icom                   IC-2730                 20211120.0      Untested    RIG_MODEL_IC2730
  3073  Icom                   IC-7300                 20211120.6      Stable      RIG_MODEL_IC7300
  3074  Microtelecom           Perseus                 20211120.0      Alpha       RIG_MODEL_PERSEUS
  3075  Icom                   IC-7850/7851            20211120.3      Stable      RIG_MODEL_IC785x
  3076  Xeigu                  X108G                   20211120.0      Alpha       RIG_MODEL_X108G
  3077  Icom                   IC-R6                   20211120.0      Stable      RIG_MODEL_ICR6
  3078  Icom                   IC-7610                 20211120.5      Stable      RIG_MODEL_IC7610
  3079  Icom                   IC-R8600                20211120.0      Alpha       RIG_MODEL_ICR8600
  3080  Icom                   IC-R30                  20211120.0      Alpha       RIG_MODEL_ICR30
  3081  Icom                   IC-9700                 20211120.5      Stable      RIG_MODEL_IC9700
  3082  Icom                   ID-4100                 20211120.0      Untested    RIG_MODEL_ID4100
  3083  Icom                   ID-31                   20211120.0      Untested    RIG_MODEL_ID31
  3084  Icom                   ID-51                   20211120.0      Untested    RIG_MODEL_ID51
  3085  Icom                   IC-705                  20211120.3      Stable      RIG_MODEL_IC705
  4001  Icom                   IC-PCR1000              20200323.0      Stable      RIG_MODEL_PCR1000
  4002  Icom                   IC-PCR100               20200323.0      Stable      RIG_MODEL_PCR100
  4003  Icom                   IC-PCR1500              20200323.0      Stable      RIG_MODEL_PCR1500
  4004  Icom                   IC-PCR2500              20200323.0      Stable      RIG_MODEL_PCR2500
  5001  AOR                    AR8200                  20200404.0      Alpha       RIG_MODEL_AR8200
  5002  AOR                    AR8000                  20200404.0      Stable      RIG_MODEL_AR8000
  5003  AOR                    AR7030                  20200324.0      Stable      RIG_MODEL_AR7030
  5004  AOR                    AR5000                  20200404.0      Stable      RIG_MODEL_AR5000
  5005  AOR                    AR3030                  20200113.0      Stable      RIG_MODEL_AR3030
  5006  AOR                    AR3000A                 20061007.0      Stable      RIG_MODEL_AR3000A
  5008  AOR                    AR2700                  20200404.0      Untested    RIG_MODEL_AR2700
  5013  AOR                    AR8600                  20200404.0      Stable      RIG_MODEL_AR8600
  5014  AOR                    AR5000A                 20200404.0      Alpha       RIG_MODEL_AR5000A
  5015  AOR                    AR7030 Plus             20200319.0      Stable      RIG_MODEL_AR7030P
  5016  AOR                    SR2200                  20200404.0      Stable      RIG_MODEL_SR2200
  6005  JRC                    NRD-525                 20200320.0      Alpha       RIG_MODEL_NRD525
  6006  JRC                    NRD-535D                20200320.0      Stable      RIG_MODEL_NRD535
  6007  JRC                    NRD-545 DSP             20200320.0      Stable      RIG_MODEL_NRD545
  8001  Uniden                 BC780xlt                20200621.0      Stable      RIG_MODEL_BC780
  8002  Uniden                 BC245xlt                20200621.0      Untested    RIG_MODEL_BC245
  8003  Uniden                 BC895xlt                20200621.0      Untested    RIG_MODEL_BC895
  8004  Radio Shack            PRO-2052                20200621.0      Untested    RIG_MODEL_PRO2052
  8006  Uniden                 BC250D                  20200621.0      Untested    RIG_MODEL_BC250
  8010  Uniden                 BCD-396T                20170808.0      Alpha       RIG_MODEL_BCD396T
  8011  Uniden                 BCD-996T                20170808.0      Alpha       RIG_MODEL_BCD996T
  8012  Uniden                 BC898T                  20200621.0      Untested    RIG_MODEL_BC898
  9002  Drake                  R-8A                    20200319.0      Stable      RIG_MODEL_DKR8A
  9003  Drake                  R-8B                    20200319.0      Untested    RIG_MODEL_DKR8B
 10004  Lowe                   HF-235                  20200112.0      Alpha       RIG_MODEL_HF235
 11003  Racal                  RA6790/GM               20200113.0      Untested    RIG_MODEL_RA6790
 11005  Racal                  RA3702                  20210911.0      Alpha       RIG_MODEL_RA3702
 12004  Watkins-Johnson        WJ-8888                 20040912.0      Untested    RIG_MODEL_WJ8888
 14002  Skanti                 TRP8000                 20191208.0      Untested    RIG_MODEL_TRP8000
 14004  Skanti                 TRP 8255 S R            20200323.0      Untested    RIG_MODEL_TRP8255
 15001  Winradio               WR-1000                 20110822.0      Untested    RIG_MODEL_WR1000
 15002  Winradio               WR-1500                 20110822.0      Untested    RIG_MODEL_WR1500
 15003  Winradio               WR-1550                 20110822.0      Untested    RIG_MODEL_WR1550
 15004  Winradio               WR-3100                 20110822.0      Untested    RIG_MODEL_WR3100
 15005  Winradio               WR-3150                 20110822.0      Untested    RIG_MODEL_WR3150
 15006  Winradio               WR-3500                 20110822.0      Untested    RIG_MODEL_WR3500
 15007  Winradio               WR-3700                 20110822.0      Untested    RIG_MODEL_WR3700
 15009  Winradio               WR-G313                 20191224.0      Alpha       RIG_MODEL_G313
 16001  Ten-Tec                TT-550                  20190817.0      Stable      RIG_MODEL_TT550
 16002  Ten-Tec                TT-538 Jupiter          20191209.0      Stable      RIG_MODEL_TT538
 16003  Ten-Tec                RX-320                  20200113.0      Stable      RIG_MODEL_RX320
 16004  Ten-Tec                RX-340                  20160409.0      Untested    RIG_MODEL_RX340
 16005  Ten-Tec                RX-350                  20191208.0      Untested    RIG_MODEL_RX350
 16007  Ten-Tec                TT-516 Argonaut V       20191208.0      Stable      RIG_MODEL_TT516
 16008  Ten-Tec                TT-565 Orion            20200324.0      Stable      RIG_MODEL_TT565
 16009  Ten-Tec                TT-585 Paragon          20200305.0      Stable      RIG_MODEL_TT585
 16011  Ten-Tec                TT-588 Omni VII         20200911.0      Stable      RIG_MODEL_TT588
 16012  Ten-Tec                RX-331                  20200911.0      Stable      RIG_MODEL_RX331
 16013  Ten-Tec                TT-599 Eagle            20200324.0      Stable      RIG_MODEL_TT599
 17001  Alinco                 DX-77                   20200323.0      Stable      RIG_MODEL_DX77
 17002  Alinco                 DX-SR8                  20200323.0      Stable      RIG_MODEL_DXSR8
 18001  Kachina                505DSP                  20061007.0      Alpha       RIG_MODEL_505DSP
 22001  TAPR                   DSP-10                  20061007.0      Alpha       RIG_MODEL_DSP10
 23001  Flex-radio             SDR-1000                20200323.0      Untested    RIG_MODEL_SDR1000
 23003  DTTS Microwave Society DttSP IPC               20200319.0      Alpha       RIG_MODEL_DTTSP
 23004  DTTS Microwave Society DttSP UDP               20200319.0      Alpha       RIG_MODEL_DTTSP_UDP
 24001  RFT                    EKD-500                 20031007.0      Alpha       RIG_MODEL_EKD500
 25001  Elektor                Elektor 3/04            20200112.0      Stable      RIG_MODEL_ELEKTOR304
 25002  SAT-Schneider          DRT1                    20200112.0      Stable      RIG_MODEL_DRT1
 25003  Coding Technologies    Digital World Traveller 20200112.0      Untested    RIG_MODEL_DWT
 25006  AmQRP                  DDS-60                  20200112.0      Alpha       RIG_MODEL_DDS60
 25007  Elektor                Elektor SDR-USB         20200112.0      Stable      RIG_MODEL_ELEKTOR507
 25008  mRS                    miniVNA                 20190817.0      Alpha       RIG_MODEL_MINIVNA
 25009  SoftRock               Si570 AVR-USB           20200112.0      Stable      RIG_MODEL_SI570AVRUSB
 25011  KTH-SDR kit            Si570 PIC-USB           20200112.0      Stable      RIG_MODEL_SI570PICUSB
 25012  FiFi                   FiFi-SDR                20200112.0      Stable      RIG_MODEL_FIFISDR
 25013  AMSAT-UK               FUNcube Dongle          20210830.1      Stable      RIG_MODEL_FUNCUBEDONGLE
 25014  N2ADR                  HiQSDR                  20200323.0      Untested    RIG_MODEL_HIQSDR
 25015  Funkamateur            FA-SDR                  20200112.0      Alpha       RIG_MODEL_FASDR
 25016  AE9RB                  Si570 Peaberry V1       20200112.0      Stable      RIG_MODEL_SI570PEABERRY1
 25017  AE9RB                  Si570 Peaberry V2       20200112.0      Stable      RIG_MODEL_SI570PEABERRY2
 25018  AMSAT-UK               FUNcube Dongle Pro+     20210830.1      Stable      RIG_MODEL_FUNCUBEDONGLEPLUS
 25019  HobbyPCB               RS-HFIQ                 20211020.0      Stable      RIG_MODEL_RSHFIQ
 26001  Video4Linux            SW/FM radio             20120107.0      Stable      RIG_MODEL_V4L
 26002  Video4Linux2           SW/FM radio             20191223.0      Alpha       RIG_MODEL_V4L2
 27001  Rohde&Schwarz          ESMC                    20090803.0      Alpha       RIG_MODEL_ESMC
 27002  Rohde&Schwarz          EB200                   20090803.0      Untested    RIG_MODEL_EB200
 27003  Rohde&Schwarz          XK2100                  20210901.0      Stable      RIG_MODEL_XK2100
 28001  Philips/Simoco         PRM8060                 20210416.0      Stable      RIG_MODEL_PRM8060
 29001  ADAT www.adat.ch       ADT-200A                20191206.0      Stable      RIG_MODEL_ADT_200A
 30001  Icom                   IC-M700PRO              20181007.0      Alpha       RIG_MODEL_IC_M700PRO
 30002  Icom                   IC-M802                 20181007.0      Stable      RIG_MODEL_IC_M802
 30003  Icom                   IC-M710                 20181007.0      Stable      RIG_MODEL_IC_M710
 30004  Icom                   IC-M803                 20181007.0      Stable      RIG_MODEL_IC_M803
 31001  Dorji                  DRA818V                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818V
 31002  Dorji                  DRA818U                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818U
 32001  Barrett                2050                    20181111.0      Stable      RIG_MODEL_BARRETT_2050
 32002  Barrett                950                     20181111.0      Stable      RIG_MODEL_BARRETT_950
 33001  ELAD                   FDM-DUO                 20200117.0      Untested    RIG_MODEL_ELAD_FDM_DUO
```

### 4.3

```
 Rig #  Mfg                    Model                   Version         Status      Macro
     1  Hamlib                 Dummy                   20210705.0      Stable      RIG_MODEL_DUMMY
     2  Hamlib                 NET rigctl              20210712.0      Stable      RIG_MODEL_NETRIGCTL
     4  FLRig                  FLRig                   202100814       Stable      RIG_MODEL_FLRIG
     5  TRXManager             TRXManager 5.7.630+     20210613.0      Stable      RIG_MODEL_TRXMANAGER_RIG
     6  Hamlib                 Dummy No VFO            20210504.0      Stable      RIG_MODEL_DUMMY_NOVFO
  1001  Yaesu                  FT-847                  20210221.0      Stable      RIG_MODEL_FT847
  1003  Yaesu                  FT-1000D                20210121.0      Stable      RIG_MODEL_FT1000D
  1004  Yaesu                  MARK-V FT-1000MP        20210318.0      Stable      RIG_MODEL_FT1000MPMKV
  1005  Yaesu                  FT-747GX                20200323.0      Beta        RIG_MODEL_FT747
  1006  Yaesu                  FT-757GX                20200325.0      Beta        RIG_MODEL_FT757
  1007  Yaesu                  FT-757GXII              20200325.0      Stable      RIG_MODEL_FT757GXII
  1009  Yaesu                  FT-767GX                20210221.0      Stable      RIG_MODEL_FT767
  1010  Yaesu                  FT-736R                 20210221.0      Stable      RIG_MODEL_FT736R
  1011  Yaesu                  FT-840                  20200323.0      Stable      RIG_MODEL_FT840
  1013  Yaesu                  FT-900                  20200323.0      Stable      RIG_MODEL_FT900
  1014  Yaesu                  FT-920                  20210221.0      Stable      RIG_MODEL_FT920
  1015  Yaesu                  FT-890                  20200323.0      Stable      RIG_MODEL_FT890
  1016  Yaesu                  FT-990                  20201009.0      Alpha       RIG_MODEL_FT990
  1017  Yaesu                  FRG-100                 20160409.0      Beta        RIG_MODEL_FRG100
  1018  Yaesu                  FRG-9600                20160409.0      Untested    RIG_MODEL_FRG9600
  1019  Yaesu                  FRG-8800                20160409.0      Untested    RIG_MODEL_FRG8800
  1020  Yaesu                  FT-817                  20201015.0      Stable      RIG_MODEL_FT817
  1021  Yaesu                  FT-100                  20210110.0      Stable      RIG_MODEL_FT100
  1022  Yaesu                  FT-857                  20210330.0      Stable      RIG_MODEL_FT857
  1023  Yaesu                  FT-897                  20201215.0      Stable      RIG_MODEL_FT897
  1024  Yaesu                  FT-1000MP               20210318.0      Stable      RIG_MODEL_FT1000MP
  1025  Yaesu                  MARK-V Field FT-1000MP  20210318.0      Stable      RIG_MODEL_FT1000MPMKVFLD
  1026  Yaesu                  VR-5000                 20200505.0      Alpha       RIG_MODEL_VR5000
  1027  Yaesu                  FT-450                  20210805.0      Stable      RIG_MODEL_FT450
  1028  Yaesu                  FT-950                  20210805.1      Stable      RIG_MODEL_FT950
  1029  Yaesu                  FT-2000                 20210805.0      Stable      RIG_MODEL_FT2000
  1030  Yaesu                  FTDX-9000               20210805.0      Untested    RIG_MODEL_FT9000
  1031  Yaesu                  FT-980                  20200114.0      Beta        RIG_MODEL_FT980
  1032  Yaesu                  FTDX-5000               20210805.0      Stable      RIG_MODEL_FTDX5000
  1033  Vertex Standard        VX-1700                 20210221.0      Alpha       RIG_MODEL_VX1700
  1034  Yaesu                  FTDX-1200               20210805.1      Stable      RIG_MODEL_FTDX1200
  1035  Yaesu                  FT-991                  20210805.3      Stable      RIG_MODEL_FT991
  1036  Yaesu                  FT-891                  20210805.3      Stable      RIG_MODEL_FT891
  1037  Yaesu                  FTDX-3000               20210805.4      Stable      RIG_MODEL_FTDX3000
  1038  Yaesu                  FT-847UNI               20210221.0      Stable      RIG_MODEL_FT847UNI
  1039  Yaesu                  FT-600                  20201009.0      Beta        RIG_MODEL_FT600
  1040  Yaesu                  FTDX-101D               20210805.11     Stable      RIG_MODEL_FTDX101D
  1041  Yaesu                  FT-818                  20200710.0      Stable      RIG_MODEL_FT818
  1042  Yaesu                  FTDX-10                 20210805.0      Alpha       RIG_MODEL_FTDX10
  1043  Yaesu                  FT-897D                 20210103.0      Beta        RIG_MODEL_FT897D
  1044  Yaesu                  FTDX-101MP              20210805.2      Stable      RIG_MODEL_FTDX101MP
  2001  Kenwood                TS-50S                  20210829.0      Alpha       RIG_MODEL_TS50
  2002  Kenwood                TS-440S                 20200407.0      Stable      RIG_MODEL_TS440
  2003  Kenwood                TS-450S                 20210829.0      Beta        RIG_MODEL_TS450S
  2004  Kenwood                TS-570D                 20210829.0      Stable      RIG_MODEL_TS570D
  2005  Kenwood                TS-690S                 20210829.0      Stable      RIG_MODEL_TS690S
  2006  Kenwood                TS-711                  20210829.0      Untested    RIG_MODEL_TS711
  2007  Kenwood                TS-790                  20210829.0      Stable      RIG_MODEL_TS790
  2008  Kenwood                TS-811                  20210829.0      Untested    RIG_MODEL_TS811
  2009  Kenwood                TS-850                  20210829.0      Beta        RIG_MODEL_TS850
  2010  Kenwood                TS-870S                 20210829.0      Stable      RIG_MODEL_TS870S
  2011  Kenwood                TS-940S                 20210829.0      Stable      RIG_MODEL_TS940
  2012  Kenwood                TS-950S                 20210829.0      Stable      RIG_MODEL_TS950S
  2013  Kenwood                TS-950SDX               20210829.0      Stable      RIG_MODEL_TS950SDX
  2014  Kenwood                TS-2000                 20210829.0      Stable      RIG_MODEL_TS2000
  2015  Kenwood                R-5000                  20200407.0      Alpha       RIG_MODEL_R5000
  2016  Kenwood                TS-570S                 20210829.0      Stable      RIG_MODEL_TS570S
  2017  Kenwood                TH-D7A                  20200701.0      Beta        RIG_MODEL_THD7A
  2019  Kenwood                TH-F6A                  20200701.0      Beta        RIG_MODEL_THF6A
  2020  Kenwood                TH-F7E                  20200701.0      Beta        RIG_MODEL_THF7E
  2021  Elecraft               K2                      20210829.0      Beta        RIG_MODEL_K2
  2022  Kenwood                TS-930                  20210829.0      Untested    RIG_MODEL_TS930
  2023  Kenwood                TH-G71                  20200701.0      Beta        RIG_MODEL_THG71
  2024  Kenwood                TS-680S                 20210829.0      Beta        RIG_MODEL_TS680S
  2025  Kenwood                TS-140S                 20210829.0      Beta        RIG_MODEL_TS140S
  2026  Kenwood                TM-D700                 20200701.0      Beta        RIG_MODEL_TMD700
  2027  Kenwood                TM-V7                   20200701.0      Beta        RIG_MODEL_TMV7
  2028  Kenwood                TS-480                  20210829.1      Stable      RIG_MODEL_TS480
  2029  Elecraft               K3                      20210829.16     Stable      RIG_MODEL_K3
  2030  Kenwood                TRC-80                  20210829.0      Alpha       RIG_MODEL_TRC80
  2031  Kenwood                TS-590S                 20210829.0      Stable      RIG_MODEL_TS590S
  2032  SigFox                 Transfox                20111223.0      Alpha       RIG_MODEL_TRANSFOX
  2033  Kenwood                TH-D72A                 20200701.0      Beta        RIG_MODEL_THD72A
  2034  Kenwood                TM-D710(G)              20210829.0      Beta        RIG_MODEL_TMD710
  2036  FlexRadio              6xxx                    20210527.0      Stable      RIG_MODEL_F6K
  2037  Kenwood                TS-590SG                20210829.0      Beta        RIG_MODEL_TS590SG
  2038  Elecraft               XG3                     20200613.0      Stable      RIG_MODEL_XG3
  2039  Kenwood                TS-990s                 20210829.1      Beta        RIG_MODEL_TS990S
  2040  OpenHPSDR              PiHPSDR                 20210829.1      Stable      RIG_MODEL_HPSDR
  2041  Kenwood                TS-890S                 20210829.1      Stable      RIG_MODEL_TS890S
  2042  Kenwood                TH-D74                  20210829.2      Stable      RIG_MODEL_THD74
  2043  Elecraft               K3S                     20210829.14     Stable      RIG_MODEL_K3S
  2044  Elecraft               KX2                     20210829.14     Stable      RIG_MODEL_KX2
  2045  Elecraft               KX3                     20210829.14     Stable      RIG_MODEL_KX3
  2046  Hilberling             PT-8000A                20210829.0      Beta        RIG_MODEL_PT8000A
  2047  Elecraft               K4                      20210829.14     Stable      RIG_MODEL_K4
  2048  FlexRadio/ANAN         PowerSDR/Thetis         20210605.0      Stable      RIG_MODEL_POWERSDR
  2049  Malachite              DSP                     20210829.0      Stable      RIG_MODEL_MALACHITE
  3002  Icom                   IC-1275                 20210828.0      Beta        RIG_MODEL_IC1275
  3003  Icom                   IC-271                  20210828.0      Untested    RIG_MODEL_IC271
  3004  Icom                   IC-275                  20210828.0      Beta        RIG_MODEL_IC275
  3006  Icom                   IC-471                  20210828.0      Untested    RIG_MODEL_IC471
  3007  Icom                   IC-475                  20210828.0      Beta        RIG_MODEL_IC475
  3008  Icom                   IC-575                  20210828.0      Beta        RIG_MODEL_IC575
  3009  Icom                   IC-706                  20210828.0      Stable      RIG_MODEL_IC706
  3010  Icom                   IC-706MkII              20210828.0      Stable      RIG_MODEL_IC706MKII
  3011  Icom                   IC-706MkIIG             20210828.0      Stable      RIG_MODEL_IC706MKIIG
  3012  Icom                   IC-707                  20210828.0      Untested    RIG_MODEL_IC707
  3013  Icom                   IC-718                  20210828.0      Stable      RIG_MODEL_IC718
  3014  Icom                   IC-725                  20210828.0      Stable      RIG_MODEL_IC725
  3015  Icom                   IC-726                  20210828.0      Stable      RIG_MODEL_IC726
  3016  Icom                   IC-728                  20210828.0      Untested    RIG_MODEL_IC728
  3017  Icom                   IC-729                  20210828.0      Stable      RIG_MODEL_IC729
  3019  Icom                   IC-735                  20210828.0      Beta        RIG_MODEL_IC735
  3020  Icom                   IC-736                  20210828.0      Untested    RIG_MODEL_IC736
  3021  Icom                   IC-737                  20210828.0      Untested    RIG_MODEL_IC737
  3022  Icom                   IC-738                  20210828.0      Untested    RIG_MODEL_IC738
  3023  Icom                   IC-746                  20210828.0      Stable      RIG_MODEL_IC746
  3024  Icom                   IC-751                  20210828.0      Beta        RIG_MODEL_IC751
  3026  Icom                   IC-756                  20210828.0      Stable      RIG_MODEL_IC756
  3027  Icom                   IC-756PRO               20210828.0      Stable      RIG_MODEL_IC756PRO
  3028  Icom                   IC-761                  20210828.0      Stable      RIG_MODEL_IC761
  3029  Icom                   IC-765                  20210828.0      Stable      RIG_MODEL_IC765
  3030  Icom                   IC-775                  20210828.0      Untested    RIG_MODEL_IC775
  3031  Icom                   IC-781                  20210828.0      Untested    RIG_MODEL_IC781
  3032  Icom                   IC-820H                 20210828.0      Alpha       RIG_MODEL_IC820
  3034  Icom                   IC-821H                 20210828.1      Stable      RIG_MODEL_IC821H
  3035  Icom                   IC-970                  20210828.0      Untested    RIG_MODEL_IC970
  3036  Icom                   IC-R10                  20210828.0      Beta        RIG_MODEL_ICR10
  3037  Icom                   IC-R71                  20210828.0      Untested    RIG_MODEL_ICR71
  3038  Icom                   IC-R72                  20210828.0      Untested    RIG_MODEL_ICR72
  3039  Icom                   IC-R75                  20210828.0      Beta        RIG_MODEL_ICR75
  3040  Icom                   IC-R7000                20210828.0      Alpha       RIG_MODEL_ICR7000
  3041  Icom                   IC-R7100                20210828.0      Untested    RIG_MODEL_ICR7100
  3042  Icom                   ICR-8500                20210828.0      Beta        RIG_MODEL_ICR8500
  3043  Icom                   IC-R9000                20210828.0      Alpha       RIG_MODEL_ICR9000
  3044  Icom                   IC-910                  20210828.1      Stable      RIG_MODEL_IC910
  3045  Icom                   IC-78                   20210828.0      Untested    RIG_MODEL_IC78
  3046  Icom                   IC-746PRO               20210828.0      Stable      RIG_MODEL_IC746PRO
  3047  Icom                   IC-756PROII             20210828.0      Stable      RIG_MODEL_IC756PROII
  3051  Ten-Tec                Omni VI Plus            20210828.0      Beta        RIG_MODEL_OMNIVIP
  3052  Optoelectronics        OptoScan535             20210828.0      Beta        RIG_MODEL_OS535
  3053  Optoelectronics        OptoScan456             20210828.0      Beta        RIG_MODEL_OS456
  3054  Icom                   IC ID-1                 20210828.0      Untested    RIG_MODEL_ICID1
  3055  Icom                   IC-703                  20210828.0      Stable      RIG_MODEL_IC703
  3056  Icom                   IC-7800                 20210828.2      Stable      RIG_MODEL_IC7800
  3057  Icom                   IC-756PROIII            20210828.1      Stable      RIG_MODEL_IC756PROIII
  3058  Icom                   IC-R20                  20210828.0      Beta        RIG_MODEL_ICR20
  3060  Icom                   IC-7000                 20210828.1      Stable      RIG_MODEL_IC7000
  3061  Icom                   IC-7200                 20210828.0      Beta        RIG_MODEL_IC7200
  3062  Icom                   IC-7700                 20210828.0      Stable      RIG_MODEL_IC7700
  3063  Icom                   IC-7600                 20210828.0      Stable      RIG_MODEL_IC7600
  3064  Ten-Tec                Delta II                20210828.0      Untested    RIG_MODEL_DELTAII
  3065  Icom                   IC-92D                  20210828.0      Untested    RIG_MODEL_IC92D
  3066  Icom                   IC-R9500                20210828.0      Beta        RIG_MODEL_ICR9500
  3067  Icom                   IC-7410                 20210828.0      Untested    RIG_MODEL_IC7410
  3068  Icom                   IC-9100                 20210828.0      Stable      RIG_MODEL_IC9100
  3069  Icom                   IC-RX7                  20210828.0      Untested    RIG_MODEL_ICRX7
  3070  Icom                   IC-7100                 20210828.1      Stable      RIG_MODEL_IC7100
  3071  Icom                   ID-5100                 20210828.0      Untested    RIG_MODEL_ID5100
  3072  Icom                   IC-2730                 20210828.0      Untested    RIG_MODEL_IC2730
  3073  Icom                   IC-7300                 20210828.4      Stable      RIG_MODEL_IC7300
  3074  Microtelecom           Perseus                 20210828.0      Alpha       RIG_MODEL_PERSEUS
  3075  Icom                   IC-785x                 20210828.1      Beta        RIG_MODEL_IC785x
  3076  Xiegu                  X108G                   20210828.0      Alpha       RIG_MODEL_X108G
  3077  Icom                   IC-R6                   20210828.0      Beta        RIG_MODEL_ICR6
  3078  Icom                   IC-7610                 20210828.2      Stable      RIG_MODEL_IC7610
  3079  Icom                   IC-R8600                20210828.0      Alpha       RIG_MODEL_ICR8600
  3080  Icom                   IC-R30                  20210828.0      Alpha       RIG_MODEL_ICR30
  3081  Icom                   IC-9700                 20210828.3      Stable      RIG_MODEL_IC9700
  3082  Icom                   ID-4100                 20210828.0      Untested    RIG_MODEL_ID4100
  3083  Icom                   ID-31                   20210828.0      Untested    RIG_MODEL_ID31
  3084  Icom                   ID-51                   20210828.0      Untested    RIG_MODEL_ID51
  3085  Icom                   IC-705                  20210828.2      Stable      RIG_MODEL_IC705
  4001  Icom                   IC-PCR1000              20200323.0      Beta        RIG_MODEL_PCR1000
  4002  Icom                   IC-PCR100               20200323.0      Beta        RIG_MODEL_PCR100
  4003  Icom                   IC-PCR1500              20200323.0      Beta        RIG_MODEL_PCR1500
  4004  Icom                   IC-PCR2500              20200323.0      Beta        RIG_MODEL_PCR2500
  5001  AOR                    AR8200                  20200404.0      Alpha       RIG_MODEL_AR8200
  5002  AOR                    AR8000                  20200404.0      Beta        RIG_MODEL_AR8000
  5003  AOR                    AR7030                  20200324.0      Beta        RIG_MODEL_AR7030
  5004  AOR                    AR5000                  20200404.0      Beta        RIG_MODEL_AR5000
  5005  AOR                    AR3030                  20200113.0      Stable      RIG_MODEL_AR3030
  5006  AOR                    AR3000A                 20061007.0      Beta        RIG_MODEL_AR3000A
  5008  AOR                    AR2700                  20200404.0      Untested    RIG_MODEL_AR2700
  5013  AOR                    AR8600                  20200404.0      Beta        RIG_MODEL_AR8600
  5014  AOR                    AR5000A                 20200404.0      Alpha       RIG_MODEL_AR5000A
  5015  AOR                    AR7030 Plus             20200319.0      Beta        RIG_MODEL_AR7030P
  5016  AOR                    SR2200                  20200404.0      Beta        RIG_MODEL_SR2200
  6005  JRC                    NRD-525                 20200320.0      Alpha       RIG_MODEL_NRD525
  6006  JRC                    NRD-535D                20200320.0      Stable      RIG_MODEL_NRD535
  6007  JRC                    NRD-545 DSP             20200320.0      Beta        RIG_MODEL_NRD545
  8001  Uniden                 BC780xlt                20200621.0      Stable      RIG_MODEL_BC780
  8002  Uniden                 BC245xlt                20200621.0      Untested    RIG_MODEL_BC245
  8003  Uniden                 BC895xlt                20200621.0      Untested    RIG_MODEL_BC895
  8004  Radio Shack            PRO-2052                20200621.0      Untested    RIG_MODEL_PRO2052
  8006  Uniden                 BC250D                  20200621.0      Untested    RIG_MODEL_BC250
  8010  Uniden                 BCD-396T                20170808.0      Alpha       RIG_MODEL_BCD396T
  8011  Uniden                 BCD-996T                20170808.0      Alpha       RIG_MODEL_BCD996T
  8012  Uniden                 BC898T                  20200621.0      Untested    RIG_MODEL_BC898
  9002  Drake                  R-8A                    20200319.0      Beta        RIG_MODEL_DKR8A
  9003  Drake                  R-8B                    20200319.0      Untested    RIG_MODEL_DKR8B
 10004  Lowe                   HF-235                  20200112.0      Alpha       RIG_MODEL_HF235
 11003  Racal                  RA6790/GM               20200113.0      Untested    RIG_MODEL_RA6790
 11005  Racal                  RA3702                  20200114.0      Alpha       RIG_MODEL_RA3702
 12004  Watkins-Johnson        WJ-8888                 20040912.0      Untested    RIG_MODEL_WJ8888
 14002  Skanti                 TRP8000                 20191208.0      Untested    RIG_MODEL_TRP8000
 14004  Skanti                 TRP 8255 S R            20200323.0      Untested    RIG_MODEL_TRP8255
 15001  Winradio               WR-1000                 20110822.0      Untested    RIG_MODEL_WR1000
 15002  Winradio               WR-1500                 20110822.0      Untested    RIG_MODEL_WR1500
 15003  Winradio               WR-1550                 20110822.0      Untested    RIG_MODEL_WR1550
 15004  Winradio               WR-3100                 20110822.0      Untested    RIG_MODEL_WR3100
 15005  Winradio               WR-3150                 20110822.0      Untested    RIG_MODEL_WR3150
 15006  Winradio               WR-3500                 20110822.0      Untested    RIG_MODEL_WR3500
 15007  Winradio               WR-3700                 20110822.0      Untested    RIG_MODEL_WR3700
 15009  Winradio               WR-G313                 20191224.0      Alpha       RIG_MODEL_G313
 16001  Ten-Tec                TT-550                  20190817.0      Stable      RIG_MODEL_TT550
 16002  Ten-Tec                TT-538 Jupiter          20191209.0      Stable      RIG_MODEL_TT538
 16003  Ten-Tec                RX-320                  20200113.0      Stable      RIG_MODEL_RX320
 16004  Ten-Tec                RX-340                  20160409.0      Untested    RIG_MODEL_RX340
 16005  Ten-Tec                RX-350                  20191208.0      Untested    RIG_MODEL_RX350
 16007  Ten-Tec                TT-516 Argonaut V       20191208.0      Stable      RIG_MODEL_TT516
 16008  Ten-Tec                TT-565 Orion            20200324.0      Beta        RIG_MODEL_TT565
 16009  Ten-Tec                TT-585 Paragon          20200305.0      Beta        RIG_MODEL_TT585
 16011  Ten-Tec                TT-588 Omni VII         20200113.0      Stable      RIG_MODEL_TT588
 16012  Ten-Tec                RX-331                  20200323.0      Beta        RIG_MODEL_RX331
 16013  Ten-Tec                TT-599 Eagle            20200324.0      Untested    RIG_MODEL_TT599
 17001  Alinco                 DX-77                   20200323.0      Beta        RIG_MODEL_DX77
 17002  Alinco                 DX-SR8                  20200323.0      Beta        RIG_MODEL_DXSR8
 18001  Kachina                505DSP                  20061007.0      Alpha       RIG_MODEL_505DSP
 22001  TAPR                   DSP-10                  20061007.0      Alpha       RIG_MODEL_DSP10
 23001  Flex-radio             SDR-1000                20200323.0      Untested    RIG_MODEL_SDR1000
 23003  DTTS Microwave Society DttSP IPC               20200319.0      Alpha       RIG_MODEL_DTTSP
 23004  DTTS Microwave Society DttSP UDP               20200319.0      Alpha       RIG_MODEL_DTTSP_UDP
 24001  RFT                    EKD-500                 20031007.0      Alpha       RIG_MODEL_EKD500
 25001  Elektor                Elektor 3/04            20200112.0      Stable      RIG_MODEL_ELEKTOR304
 25002  SAT-Schneider          DRT1                    20200112.0      Beta        RIG_MODEL_DRT1
 25003  Coding Technologies    Digital World Traveller 20200112.0      Untested    RIG_MODEL_DWT
 25006  AmQRP                  DDS-60                  20200112.0      Alpha       RIG_MODEL_DDS60
 25007  Elektor                Elektor SDR-USB         20200112.0      Stable      RIG_MODEL_ELEKTOR507
 25008  mRS                    miniVNA                 20190817.0      Alpha       RIG_MODEL_MINIVNA
 25009  SoftRock               Si570 AVR-USB           20200112.0      Beta        RIG_MODEL_SI570AVRUSB
 25011  KTH-SDR kit            Si570 PIC-USB           20200112.0      Beta        RIG_MODEL_SI570PICUSB
 25012  FiFi                   FiFi-SDR                20200112.0      Beta        RIG_MODEL_FIFISDR
 25013  AMSAT-UK               FUNcube Dongle          20210830.0      Stable      RIG_MODEL_FUNCUBEDONGLE
 25014  N2ADR                  HiQSDR                  20200323.0      Untested    RIG_MODEL_HIQSDR
 25015  Funkamateur            FA-SDR                  20200112.0      Alpha       RIG_MODEL_FASDR
 25016  AE9RB                  Si570 Peaberry V1       20200112.0      Beta        RIG_MODEL_SI570PEABERRY1
 25017  AE9RB                  Si570 Peaberry V2       20200112.0      Beta        RIG_MODEL_SI570PEABERRY2
 25018  AMSAT-UK               FUNcube Dongle Pro+     20210830.0      Stable      RIG_MODEL_FUNCUBEDONGLEPLUS
 25019  HobbyPCB               RS-HFIQ                 20210805.0      Stable      RIG_MODEL_RSHFIQ
 26001  Video4Linux            SW/FM radio             20120107.0      Beta        RIG_MODEL_V4L
 26002  Video4Linux2           SW/FM radio             20191223.0      Alpha       RIG_MODEL_V4L2
 27001  Rohde&Schwarz          ESMC                    20090803.0      Alpha       RIG_MODEL_ESMC
 27002  Rohde&Schwarz          EB200                   20090803.0      Untested    RIG_MODEL_EB200
 27003  Rohde&Schwarz          XK2100                  20180307.0      Beta        RIG_MODEL_XK2100
 28001  Philips/Simoco         PRM8060                 20210416.0      Beta        RIG_MODEL_PRM8060
 29001  ADAT www.adat.ch       ADT-200A                20191206.0      Beta        RIG_MODEL_ADT_200A
 30001  Icom                   IC-M700PRO              20181007.0      Alpha       RIG_MODEL_IC_M700PRO
 30002  Icom                   IC-M802                 20181007.0      Stable      RIG_MODEL_IC_M802
 30003  Icom                   IC-M710                 20181007.0      Stable      RIG_MODEL_IC_M710
 30004  Icom                   IC-M803                 20181007.0      Stable      RIG_MODEL_IC_M803
 31001  Dorji                  DRA818V                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818V
 31002  Dorji                  DRA818U                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818U
 32001  Barrett                2050                    20181111.0      Beta        RIG_MODEL_BARRETT_2050
 32002  Barrett                950                     20181111.0      Beta        RIG_MODEL_BARRETT_950
 33001  ELAD                   FDM-DUO                 20200117.0      Untested    RIG_MODEL_ELAD_FDM_DUO
```

### 4.2

```
 Rig #  Mfg                    Model                   Version         Status      Macro
     1  Hamlib                 Dummy                   20210504.0      Stable      RIG_MODEL_DUMMY
     2  Hamlib                 NET rigctl              20210428.0      Stable      RIG_MODEL_NETRIGCTL
     4  FLRig                  FLRig                   20210511        Stable      RIG_MODEL_FLRIG
     5  TRXManager             TRXManager 5.7.630+     20200329.0      Stable      RIG_MODEL_TRXMANAGER_RIG
     6  Hamlib                 Dummy No VFO            20210504.0      Stable      RIG_MODEL_DUMMY_NOVFO
  1001  Yaesu                  FT-847                  20210221.0      Stable      RIG_MODEL_FT847
  1003  Yaesu                  FT-1000D                20210121.0      Stable      RIG_MODEL_FT1000D
  1004  Yaesu                  MARK-V FT-1000MP        20210318.0      Stable      RIG_MODEL_FT1000MPMKV
  1005  Yaesu                  FT-747GX                20200323.0      Beta        RIG_MODEL_FT747
  1006  Yaesu                  FT-757GX                20200325.0      Beta        RIG_MODEL_FT757
  1007  Yaesu                  FT-757GXII              20200325.0      Stable      RIG_MODEL_FT757GXII
  1009  Yaesu                  FT-767GX                20210221.0      Stable      RIG_MODEL_FT767
  1010  Yaesu                  FT-736R                 20210221.0      Stable      RIG_MODEL_FT736R
  1011  Yaesu                  FT-840                  20200323.0      Stable      RIG_MODEL_FT840
  1013  Yaesu                  FT-900                  20200323.0      Stable      RIG_MODEL_FT900
  1014  Yaesu                  FT-920                  20210221.0      Stable      RIG_MODEL_FT920
  1015  Yaesu                  FT-890                  20200323.0      Stable      RIG_MODEL_FT890
  1016  Yaesu                  FT-990                  20201009.0      Alpha       RIG_MODEL_FT990
  1017  Yaesu                  FRG-100                 20160409.0      Beta        RIG_MODEL_FRG100
  1018  Yaesu                  FRG-9600                20160409.0      Untested    RIG_MODEL_FRG9600
  1019  Yaesu                  FRG-8800                20160409.0      Untested    RIG_MODEL_FRG8800
  1020  Yaesu                  FT-817                  20201015.0      Stable      RIG_MODEL_FT817
  1021  Yaesu                  FT-100                  20210110.0      Stable      RIG_MODEL_FT100
  1022  Yaesu                  FT-857                  20210330.0      Stable      RIG_MODEL_FT857
  1023  Yaesu                  FT-897                  20201215.0      Stable      RIG_MODEL_FT897
  1024  Yaesu                  FT-1000MP               20210318.0      Stable      RIG_MODEL_FT1000MP
  1025  Yaesu                  MARK-V Field FT-1000MP  20210318.0      Stable      RIG_MODEL_FT1000MPMKVFLD
  1026  Yaesu                  VR-5000                 20200505.0      Alpha       RIG_MODEL_VR5000
  1027  Yaesu                  FT-450                  20210406.0      Stable      RIG_MODEL_FT450
  1028  Yaesu                  FT-950                  20210406.1      Stable      RIG_MODEL_FT950
  1029  Yaesu                  FT-2000                 20210406.0      Stable      RIG_MODEL_FT2000
  1030  Yaesu                  FTDX-9000               20210406.0      Untested    RIG_MODEL_FT9000
  1031  Yaesu                  FT-980                  20200114.0      Beta        RIG_MODEL_FT980
  1032  Yaesu                  FTDX-5000               20210406.0      Stable      RIG_MODEL_FTDX5000
  1033  Vertex Standard        VX-1700                 20210221.0      Alpha       RIG_MODEL_VX1700
  1034  Yaesu                  FTDX-1200               20210406.1      Stable      RIG_MODEL_FTDX1200
  1035  Yaesu                  FT-991                  20210406.2      Stable      RIG_MODEL_FT991
  1036  Yaesu                  FT-891                  20210406.3      Stable      RIG_MODEL_FT891
  1037  Yaesu                  FTDX-3000               20210406.4      Stable      RIG_MODEL_FTDX3000
  1038  Yaesu                  FT-847UNI               20210221.0      Stable      RIG_MODEL_FT847UNI
  1039  Yaesu                  FT-600                  20201009.0      Beta        RIG_MODEL_FT600
  1040  Yaesu                  FTDX-101D               20210406.11     Stable      RIG_MODEL_FTDX101D
  1041  Yaesu                  FT-818                  20200710.0      Stable      RIG_MODEL_FT818
  1042  Yaesu                  FTDX-10                 20210406.0      Alpha       RIG_MODEL_FTDX10
  1043  Yaesu                  FT-897D                 20210103.0      Beta        RIG_MODEL_FT897D
  1044  Yaesu                  FTDX-101MP              20210406.2      Stable      RIG_MODEL_FTDX101MP
  2001  Kenwood                TS-50S                  20210427.0      Alpha       RIG_MODEL_TS50
  2002  Kenwood                TS-440S                 20200407.0      Stable      RIG_MODEL_TS440
  2003  Kenwood                TS-450S                 20210427.0      Beta        RIG_MODEL_TS450S
  2004  Kenwood                TS-570D                 20210427.0      Stable      RIG_MODEL_TS570D
  2005  Kenwood                TS-690S                 20210427.0      Stable      RIG_MODEL_TS690S
  2006  Kenwood                TS-711                  20210427.0      Untested    RIG_MODEL_TS711
  2007  Kenwood                TS-790                  20210427.0      Stable      RIG_MODEL_TS790
  2008  Kenwood                TS-811                  20210427.0      Untested    RIG_MODEL_TS811
  2009  Kenwood                TS-850                  20210427.0      Beta        RIG_MODEL_TS850
  2010  Kenwood                TS-870S                 20210427.0      Stable      RIG_MODEL_TS870S
  2011  Kenwood                TS-940S                 20210427.0      Stable      RIG_MODEL_TS940
  2012  Kenwood                TS-950S                 20210427.0      Stable      RIG_MODEL_TS950S
  2013  Kenwood                TS-950SDX               20210427.0      Stable      RIG_MODEL_TS950SDX
  2014  Kenwood                TS-2000                 20210427.0      Stable      RIG_MODEL_TS2000
  2015  Kenwood                R-5000                  20200407.0      Alpha       RIG_MODEL_R5000
  2016  Kenwood                TS-570S                 20210427.0      Stable      RIG_MODEL_TS570S
  2017  Kenwood                TH-D7A                  20200701.0      Beta        RIG_MODEL_THD7A
  2019  Kenwood                TH-F6A                  20200701.0      Beta        RIG_MODEL_THF6A
  2020  Kenwood                TH-F7E                  20200701.0      Beta        RIG_MODEL_THF7E
  2021  Elecraft               K2                      20210427.0      Beta        RIG_MODEL_K2
  2022  Kenwood                TS-930                  20210427.0      Untested    RIG_MODEL_TS930
  2023  Kenwood                TH-G71                  20200701.0      Beta        RIG_MODEL_THG71
  2024  Kenwood                TS-680S                 20210427.0      Beta        RIG_MODEL_TS680S
  2025  Kenwood                TS-140S                 20210427.0      Beta        RIG_MODEL_TS140S
  2026  Kenwood                TM-D700                 20200701.0      Beta        RIG_MODEL_TMD700
  2027  Kenwood                TM-V7                   20200701.0      Beta        RIG_MODEL_TMV7
  2028  Kenwood                TS-480                  20210427.1      Stable      RIG_MODEL_TS480
  2029  Elecraft               K3                      20210427.11     Stable      RIG_MODEL_K3
  2030  Kenwood                TRC-80                  20210427.0      Alpha       RIG_MODEL_TRC80
  2031  Kenwood                TS-590S                 20210427.0      Stable      RIG_MODEL_TS590S
  2032  SigFox                 Transfox                20111223.0      Alpha       RIG_MODEL_TRANSFOX
  2033  Kenwood                TH-D72A                 20200701.0      Beta        RIG_MODEL_THD72A
  2034  Kenwood                TM-D710(G)              20210427.0      Beta        RIG_MODEL_TMD710
  2036  FlexRadio              6xxx                    20201227.0      Stable      RIG_MODEL_F6K
  2037  Kenwood                TS-590SG                20210427.0      Beta        RIG_MODEL_TS590SG
  2038  Elecraft               XG3                     20200613.0      Stable      RIG_MODEL_XG3
  2039  Kenwood                TS-990s                 20210427.1      Beta        RIG_MODEL_TS990S
  2040  OpenHPSDR              PiHPSDR                 20210427.1      Stable      RIG_MODEL_HPSDR
  2041  Kenwood                TS-890S                 20210427.1      Stable      RIG_MODEL_TS890S
  2042  Kenwood                TH-D74                  20210427.0      Alpha       RIG_MODEL_THD74
  2043  Elecraft               K3S                     20210427.9      Stable      RIG_MODEL_K3S
  2044  Elecraft               KX2                     20210427.9      Stable      RIG_MODEL_KX2
  2045  Elecraft               KX3                     20210427.9      Stable      RIG_MODEL_KX3
  2046  Hilberling             PT-8000A                20210427.0      Beta        RIG_MODEL_PT8000A
  2047  Elecraft               K4                      20210427.9      Stable      RIG_MODEL_K4
  2048  FlexRadio/ANAN         PowerSDR/Thetis         20201231.0      Stable      RIG_MODEL_POWERSDR
  2049  Malachite              DSP                     20210427.0      Stable      RIG_MODEL_MALACHITE
  3002  Icom                   IC-1275                 20210507.0      Beta        RIG_MODEL_IC1275
  3003  Icom                   IC-271                  20210507.0      Untested    RIG_MODEL_IC271
  3004  Icom                   IC-275                  20210507.0      Beta        RIG_MODEL_IC275
  3006  Icom                   IC-471                  20210507.0      Untested    RIG_MODEL_IC471
  3007  Icom                   IC-475                  20210507.0      Beta        RIG_MODEL_IC475
  3009  Icom                   IC-706                  20210507.0      Stable      RIG_MODEL_IC706
  3010  Icom                   IC-706MkII              20210507.0      Stable      RIG_MODEL_IC706MKII
  3011  Icom                   IC-706MkIIG             20210507.0      Stable      RIG_MODEL_IC706MKIIG
  3012  Icom                   IC-707                  20210507.0      Untested    RIG_MODEL_IC707
  3013  Icom                   IC-718                  20210507.0      Stable      RIG_MODEL_IC718
  3014  Icom                   IC-725                  20210507.0      Stable      RIG_MODEL_IC725
  3015  Icom                   IC-726                  20210507.0      Stable      RIG_MODEL_IC726
  3016  Icom                   IC-728                  20210507.0      Untested    RIG_MODEL_IC728
  3017  Icom                   IC-729                  20210507.0      Stable      RIG_MODEL_IC729
  3019  Icom                   IC-735                  20210507.0      Beta        RIG_MODEL_IC735
  3020  Icom                   IC-736                  20210507.0      Untested    RIG_MODEL_IC736
  3021  Icom                   IC-737                  20210507.0      Untested    RIG_MODEL_IC737
  3022  Icom                   IC-738                  20210507.0      Untested    RIG_MODEL_IC738
  3023  Icom                   IC-746                  20210507.0      Stable      RIG_MODEL_IC746
  3024  Icom                   IC-751                  20210507.0      Beta        RIG_MODEL_IC751
  3026  Icom                   IC-756                  20210507.0      Stable      RIG_MODEL_IC756
  3027  Icom                   IC-756PRO               20210507.0      Stable      RIG_MODEL_IC756PRO
  3028  Icom                   IC-761                  20210507.0      Stable      RIG_MODEL_IC761
  3029  Icom                   IC-765                  20210507.0      Stable      RIG_MODEL_IC765
  3030  Icom                   IC-775                  20210507.0      Untested    RIG_MODEL_IC775
  3031  Icom                   IC-781                  20210507.0      Untested    RIG_MODEL_IC781
  3032  Icom                   IC-820H                 20210507.0      Alpha       RIG_MODEL_IC820
  3034  Icom                   IC-821H                 20210507.1      Stable      RIG_MODEL_IC821H
  3035  Icom                   IC-970                  20210507.0      Untested    RIG_MODEL_IC970
  3036  Icom                   IC-R10                  20210507.0      Beta        RIG_MODEL_ICR10
  3037  Icom                   IC-R71                  20210507.0      Untested    RIG_MODEL_ICR71
  3038  Icom                   IC-R72                  20210507.0      Untested    RIG_MODEL_ICR72
  3039  Icom                   IC-R75                  20210507.0      Beta        RIG_MODEL_ICR75
  3040  Icom                   IC-R7000                20210507.0      Alpha       RIG_MODEL_ICR7000
  3041  Icom                   IC-R7100                20210507.0      Untested    RIG_MODEL_ICR7100
  3042  Icom                   ICR-8500                20210507.0      Beta        RIG_MODEL_ICR8500
  3043  Icom                   IC-R9000                20210507.0      Alpha       RIG_MODEL_ICR9000
  3044  Icom                   IC-910                  20210507.1      Stable      RIG_MODEL_IC910
  3045  Icom                   IC-78                   20210507.0      Untested    RIG_MODEL_IC78
  3046  Icom                   IC-746PRO               20210507.0      Stable      RIG_MODEL_IC746PRO
  3047  Icom                   IC-756PROII             20210507.0      Stable      RIG_MODEL_IC756PROII
  3051  Ten-Tec                Omni VI Plus            20210507.0      Beta        RIG_MODEL_OMNIVIP
  3052  Optoelectronics        OptoScan535             20210507.0      Beta        RIG_MODEL_OS535
  3053  Optoelectronics        OptoScan456             20210507.0      Beta        RIG_MODEL_OS456
  3054  Icom                   IC ID-1                 20210507.0      Untested    RIG_MODEL_ICID1
  3055  Icom                   IC-703                  20210507.0      Stable      RIG_MODEL_IC703
  3056  Icom                   IC-7800                 20210507.1      Untested    RIG_MODEL_IC7800
  3057  Icom                   IC-756PROIII            20210507.0      Stable      RIG_MODEL_IC756PROIII
  3058  Icom                   IC-R20                  20210507.0      Beta        RIG_MODEL_ICR20
  3060  Icom                   IC-7000                 20210507.1      Stable      RIG_MODEL_IC7000
  3061  Icom                   IC-7200                 20210507.0      Beta        RIG_MODEL_IC7200
  3062  Icom                   IC-7700                 20210507.0      Stable      RIG_MODEL_IC7700
  3063  Icom                   IC-7600                 20210507.0      Stable      RIG_MODEL_IC7600
  3064  Ten-Tec                Delta II                20210507.0      Untested    RIG_MODEL_DELTAII
  3065  Icom                   IC-92D                  20210507.0      Untested    RIG_MODEL_IC92D
  3066  Icom                   IC-R9500                20210507.0      Beta        RIG_MODEL_ICR9500
  3067  Icom                   IC-7410                 20210507.0      Untested    RIG_MODEL_IC7410
  3068  Icom                   IC-9100                 20210507.0      Stable      RIG_MODEL_IC9100
  3069  Icom                   IC-RX7                  20210507.0      Untested    RIG_MODEL_ICRX7
  3070  Icom                   IC-7100                 20210507.1      Stable      RIG_MODEL_IC7100
  3071  Icom                   ID-5100                 20210507.0      Untested    RIG_MODEL_ID5100
  3072  Icom                   IC-2730                 20210507.0      Untested    RIG_MODEL_IC2730
  3073  Icom                   IC-7300                 20210507.4      Stable      RIG_MODEL_IC7300
  3074  Microtelecom           Perseus                 20210507.0      Alpha       RIG_MODEL_PERSEUS
  3075  Icom                   IC-785x                 20210507.1      Beta        RIG_MODEL_IC785x
  3076  Xiegu                  X108G                   20210507.0      Alpha       RIG_MODEL_X108G
  3077  Icom                   IC-R6                   20210507.0      Beta        RIG_MODEL_ICR6
  3078  Icom                   IC-7610                 20210507.2      Stable      RIG_MODEL_IC7610
  3079  Icom                   IC-R8600                20210507.0      Alpha       RIG_MODEL_ICR8600
  3080  Icom                   IC-R30                  20210507.0      Alpha       RIG_MODEL_ICR30
  3081  Icom                   IC-9700                 20210507.3      Stable      RIG_MODEL_IC9700
  3082  Icom                   ID-4100                 20210507.0      Untested    RIG_MODEL_ID4100
  3083  Icom                   ID-31                   20210507.0      Untested    RIG_MODEL_ID31
  3084  Icom                   ID-51                   20210507.0      Untested    RIG_MODEL_ID51
  3085  Icom                   IC-705                  20210507.2      Stable      RIG_MODEL_IC705
  4001  Icom                   IC-PCR1000              20200323.0      Beta        RIG_MODEL_PCR1000
  4002  Icom                   IC-PCR100               20200323.0      Beta        RIG_MODEL_PCR100
  4003  Icom                   IC-PCR1500              20200323.0      Beta        RIG_MODEL_PCR1500
  4004  Icom                   IC-PCR2500              20200323.0      Beta        RIG_MODEL_PCR2500
  5001  AOR                    AR8200                  20200404.0      Alpha       RIG_MODEL_AR8200
  5002  AOR                    AR8000                  20200404.0      Beta        RIG_MODEL_AR8000
  5003  AOR                    AR7030                  20200324.0      Beta        RIG_MODEL_AR7030
  5004  AOR                    AR5000                  20200404.0      Beta        RIG_MODEL_AR5000
  5005  AOR                    AR3030                  20200113.0      Stable      RIG_MODEL_AR3030
  5006  AOR                    AR3000A                 20061007.0      Beta        RIG_MODEL_AR3000A
  5008  AOR                    AR2700                  20200404.0      Untested    RIG_MODEL_AR2700
  5013  AOR                    AR8600                  20200404.0      Beta        RIG_MODEL_AR8600
  5014  AOR                    AR5000A                 20200404.0      Alpha       RIG_MODEL_AR5000A
  5015  AOR                    AR7030 Plus             20200319.0      Beta        RIG_MODEL_AR7030P
  5016  AOR                    SR2200                  20200404.0      Beta        RIG_MODEL_SR2200
  6005  JRC                    NRD-525                 20200320.0      Alpha       RIG_MODEL_NRD525
  6006  JRC                    NRD-535D                20200320.0      Stable      RIG_MODEL_NRD535
  6007  JRC                    NRD-545 DSP             20200320.0      Beta        RIG_MODEL_NRD545
  8001  Uniden                 BC780xlt                20200621.0      Stable      RIG_MODEL_BC780
  8002  Uniden                 BC245xlt                20200621.0      Untested    RIG_MODEL_BC245
  8003  Uniden                 BC895xlt                20200621.0      Untested    RIG_MODEL_BC895
  8004  Radio Shack            PRO-2052                20200621.0      Untested    RIG_MODEL_PRO2052
  8006  Uniden                 BC250D                  20200621.0      Untested    RIG_MODEL_BC250
  8010  Uniden                 BCD-396T                20170808.0      Alpha       RIG_MODEL_BCD396T
  8011  Uniden                 BCD-996T                20170808.0      Alpha       RIG_MODEL_BCD996T
  8012  Uniden                 BC898T                  20200621.0      Untested    RIG_MODEL_BC898
  9002  Drake                  R-8A                    20200319.0      Beta        RIG_MODEL_DKR8A
  9003  Drake                  R-8B                    20200319.0      Untested    RIG_MODEL_DKR8B
 10004  Lowe                   HF-235                  20200112.0      Alpha       RIG_MODEL_HF235
 11003  Racal                  RA6790/GM               20200113.0      Untested    RIG_MODEL_RA6790
 11005  Racal                  RA3702                  20200114.0      Alpha       RIG_MODEL_RA3702
 12004  Watkins-Johnson        WJ-8888                 20040912.0      Untested    RIG_MODEL_WJ8888
 14002  Skanti                 TRP8000                 20191208.0      Untested    RIG_MODEL_TRP8000
 14004  Skanti                 TRP 8255 S R            20200323.0      Untested    RIG_MODEL_TRP8255
 15001  Winradio               WR-1000                 20110822.0      Untested    RIG_MODEL_WR1000
 15002  Winradio               WR-1500                 20110822.0      Untested    RIG_MODEL_WR1500
 15003  Winradio               WR-1550                 20110822.0      Untested    RIG_MODEL_WR1550
 15004  Winradio               WR-3100                 20110822.0      Untested    RIG_MODEL_WR3100
 15005  Winradio               WR-3150                 20110822.0      Untested    RIG_MODEL_WR3150
 15006  Winradio               WR-3500                 20110822.0      Untested    RIG_MODEL_WR3500
 15007  Winradio               WR-3700                 20110822.0      Untested    RIG_MODEL_WR3700
 15009  Winradio               WR-G313                 20191224.0      Alpha       RIG_MODEL_G313
 16001  Ten-Tec                TT-550                  20190817.0      Stable      RIG_MODEL_TT550
 16002  Ten-Tec                TT-538 Jupiter          20191209.0      Stable      RIG_MODEL_TT538
 16003  Ten-Tec                RX-320                  20200113.0      Stable      RIG_MODEL_RX320
 16004  Ten-Tec                RX-340                  20160409.0      Untested    RIG_MODEL_RX340
 16005  Ten-Tec                RX-350                  20191208.0      Untested    RIG_MODEL_RX350
 16007  Ten-Tec                TT-516 Argonaut V       20191208.0      Stable      RIG_MODEL_TT516
 16008  Ten-Tec                TT-565 Orion            20200324.0      Beta        RIG_MODEL_TT565
 16009  Ten-Tec                TT-585 Paragon          20200305.0      Beta        RIG_MODEL_TT585
 16011  Ten-Tec                TT-588 Omni VII         20200113.0      Stable      RIG_MODEL_TT588
 16012  Ten-Tec                RX-331                  20200323.0      Beta        RIG_MODEL_RX331
 16013  Ten-Tec                TT-599 Eagle            20200324.0      Untested    RIG_MODEL_TT599
 17001  Alinco                 DX-77                   20200323.0      Beta        RIG_MODEL_DX77
 17002  Alinco                 DX-SR8                  20200323.0      Beta        RIG_MODEL_DXSR8
 18001  Kachina                505DSP                  20061007.0      Alpha       RIG_MODEL_505DSP
 22001  TAPR                   DSP-10                  20061007.0      Alpha       RIG_MODEL_DSP10
 23001  Flex-radio             SDR-1000                20200323.0      Untested    RIG_MODEL_SDR1000
 23003  DTTS Microwave Society DttSP IPC               20200319.0      Alpha       RIG_MODEL_DTTSP
 23004  DTTS Microwave Society DttSP UDP               20200319.0      Alpha       RIG_MODEL_DTTSP_UDP
 24001  RFT                    EKD-500                 20031007.0      Alpha       RIG_MODEL_EKD500
 25001  Elektor                Elektor 3/04            20200112.0      Stable      RIG_MODEL_ELEKTOR304
 25002  SAT-Schneider          DRT1                    20200112.0      Beta        RIG_MODEL_DRT1
 25003  Coding Technologies    Digital World Traveller 20200112.0      Untested    RIG_MODEL_DWT
 25006  AmQRP                  DDS-60                  20200112.0      Alpha       RIG_MODEL_DDS60
 25007  Elektor                Elektor SDR-USB         20200112.0      Stable      RIG_MODEL_ELEKTOR507
 25008  mRS                    miniVNA                 20190817.0      Alpha       RIG_MODEL_MINIVNA
 25009  SoftRock               Si570 AVR-USB           20200112.0      Beta        RIG_MODEL_SI570AVRUSB
 25011  KTH-SDR kit            Si570 PIC-USB           20200112.0      Beta        RIG_MODEL_SI570PICUSB
 25012  FiFi                   FiFi-SDR                20200112.0      Beta        RIG_MODEL_FIFISDR
 25013  AMSAT-UK               FUNcube Dongle          20200112.0      Stable      RIG_MODEL_FUNCUBEDONGLE
 25014  N2ADR                  HiQSDR                  20200323.0      Untested    RIG_MODEL_HIQSDR
 25015  Funkamateur            FA-SDR                  20200112.0      Alpha       RIG_MODEL_FASDR
 25016  AE9RB                  Si570 Peaberry V1       20200112.0      Beta        RIG_MODEL_SI570PEABERRY1
 25017  AE9RB                  Si570 Peaberry V2       20200112.0      Beta        RIG_MODEL_SI570PEABERRY2
 25018  AMSAT-UK               FUNcube Dongle Pro+     20200112.0      Stable      RIG_MODEL_FUNCUBEDONGLEPLUS
 25019  HobbyPCB               RS-HFIQ                 20191209.0      Beta        RIG_MODEL_RSHFIQ
 26001  Video4Linux            SW/FM radio             20120107.0      Beta        RIG_MODEL_V4L
 26002  Video4Linux2           SW/FM radio             20191223.0      Alpha       RIG_MODEL_V4L2
 27001  Rohde&Schwarz          ESMC                    20090803.0      Alpha       RIG_MODEL_ESMC
 27002  Rohde&Schwarz          EB200                   20090803.0      Untested    RIG_MODEL_EB200
 27003  Rohde&Schwarz          XK2100                  20180307.0      Beta        RIG_MODEL_XK2100
 28001  Philips/Simoco         PRM8060                 20210416.0      Beta        RIG_MODEL_PRM8060
 29001  ADAT www.adat.ch       ADT-200A                20191206.0      Beta        RIG_MODEL_ADT_200A
 30001  Icom                   IC-M700PRO              20181007.0      Alpha       RIG_MODEL_IC_M700PRO
 30002  Icom                   IC-M802                 20181007.0      Stable      RIG_MODEL_IC_M802
 30003  Icom                   IC-M710                 20181007.0      Stable      RIG_MODEL_IC_M710
 30004  Icom                   IC-M803                 20181007.0      Stable      RIG_MODEL_IC_M803
 31001  Dorji                  DRA818V                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818V
 31002  Dorji                  DRA818U                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818U
 32001  Barrett                2050                    20181111.0      Beta        RIG_MODEL_BARRETT_2050
 32002  Barrett                950                     20181111.0      Beta        RIG_MODEL_BARRETT_950
 33001  ELAD                   FDM-DUO                 20200117.0      Untested    RIG_MODEL_ELAD_FDM_DUO
```

### 4.1

```
 Rig #  Mfg                    Model                   Version         Status      Macro
     1  Hamlib                 Dummy                   20200606.0      Stable      RIG_MODEL_DUMMY
     2  Hamlib                 NET rigctl              20210108.0      Stable      RIG_MODEL_NETRIGCTL
     4  FLRig                  FLRig                   20210128.0      Stable      RIG_MODEL_FLRIG
     5  TRXManager             TRXManager 5.7.630+     20200329.0      Stable      RIG_MODEL_TRXMANAGER_RIG
     6  Hamlib                 Dummy No VFO            20200606.0      Stable      RIG_MODEL_DUMMY_NOVFO
  1001  Yaesu                  FT-847                  20200509.0      Stable      RIG_MODEL_FT847
  1003  Yaesu                  FT-1000D                20210120.0      Stable      RIG_MODEL_FT1000D
  1004  Yaesu                  MARK-V FT-1000MP        20210120.0      Stable      RIG_MODEL_FT1000MPMKV
  1005  Yaesu                  FT-747GX                20200323.0      Beta        RIG_MODEL_FT747
  1006  Yaesu                  FT-757GX                20200325.0      Beta        RIG_MODEL_FT757
  1007  Yaesu                  FT-757GXII              20200325.0      Stable      RIG_MODEL_FT757GXII
  1009  Yaesu                  FT-767GX                20200325.0      Stable      RIG_MODEL_FT767
  1010  Yaesu                  FT-736R                 20200113.0      Stable      RIG_MODEL_FT736R
  1011  Yaesu                  FT-840                  20200323.0      Stable      RIG_MODEL_FT840
  1013  Yaesu                  FT-900                  20200323.0      Stable      RIG_MODEL_FT900
  1014  Yaesu                  FT-920                  20100823.0      Stable      RIG_MODEL_FT920
  1015  Yaesu                  FT-890                  20200323.0      Stable      RIG_MODEL_FT890
  1016  Yaesu                  FT-990                  20201009.0      Alpha       RIG_MODEL_FT990
  1017  Yaesu                  FRG-100                 20160409.0      Beta        RIG_MODEL_FRG100
  1018  Yaesu                  FRG-9600                20160409.0      Untested    RIG_MODEL_FRG9600
  1019  Yaesu                  FRG-8800                20160409.0      Untested    RIG_MODEL_FRG8800
  1020  Yaesu                  FT-817                  20201015.0      Stable      RIG_MODEL_FT817
  1021  Yaesu                  FT-100                  20210110.0      Stable      RIG_MODEL_FT100
  1022  Yaesu                  FT-857                  20201215.0      Stable      RIG_MODEL_FT857
  1023  Yaesu                  FT-897                  20201215.0      Stable      RIG_MODEL_FT897
  1024  Yaesu                  FT-1000MP               20210120.0      Stable      RIG_MODEL_FT1000MP
  1025  Yaesu                  MARK-V Field FT-1000MP  20210120.0      Stable      RIG_MODEL_FT1000MPMKVFLD
  1026  Yaesu                  VR-5000                 20200505.0      Alpha       RIG_MODEL_VR5000
  1027  Yaesu                  FT-450                  20210130.0      Stable      RIG_MODEL_FT450
  1028  Yaesu                  FT-950                  20210130.1      Stable      RIG_MODEL_FT950
  1029  Yaesu                  FT-2000                 20210130.0      Stable      RIG_MODEL_FT2000
  1030  Yaesu                  FTDX-9000               20210130.0      Untested    RIG_MODEL_FT9000
  1031  Yaesu                  FT-980                  20200114.0      Alpha       RIG_MODEL_FT980
  1032  Yaesu                  FTDX-5000               20210130.0      Stable      RIG_MODEL_FTDX5000
  1033  Vertex Standard        VX-1700                 20200320.0      Alpha       RIG_MODEL_VX1700
  1034  Yaesu                  FTDX-1200               20210130.1      Stable      RIG_MODEL_FTDX1200
  1035  Yaesu                  FT-991                  20210130.2      Stable      RIG_MODEL_FT991
  1036  Yaesu                  FT-891                  20210130.3      Stable      RIG_MODEL_FT891
  1037  Yaesu                  FTDX-3000               20210130.2      Stable      RIG_MODEL_FTDX3000
  1038  Yaesu                  FT-847UNI               20200509.0      Stable      RIG_MODEL_FT847UNI
  1039  Yaesu                  FT-600                  20201009.0      Beta        RIG_MODEL_FT600
  1040  Yaesu                  FTDX-101D               20210130.8z     Stable      RIG_MODEL_FTDX101D
  1041  Yaesu                  FT-818                  20200710.0      Stable      RIG_MODEL_FT818
  1042  Yaesu                  FTDX-10                 20210130.0      Alpha       RIG_MODEL_FTDX10
  1043  Yaesu                  FT-897D                 20210103.0      Beta        RIG_MODEL_FT897D
  2001  Kenwood                TS-50S                  20201231.0      Alpha       RIG_MODEL_TS50
  2002  Kenwood                TS-440S                 20200407.0      Stable      RIG_MODEL_TS440
  2003  Kenwood                TS-450S                 20201231.0      Beta        RIG_MODEL_TS450S
  2004  Kenwood                TS-570D                 20201231.0      Stable      RIG_MODEL_TS570D
  2005  Kenwood                TS-690S                 20201231.0      Stable      RIG_MODEL_TS690S
  2006  Kenwood                TS-711                  20201231.0      Untested    RIG_MODEL_TS711
  2007  Kenwood                TS-790                  20201231.0      Stable      RIG_MODEL_TS790
  2008  Kenwood                TS-811                  20201231.0      Untested    RIG_MODEL_TS811
  2009  Kenwood                TS-850                  20201231.0      Beta        RIG_MODEL_TS850
  2010  Kenwood                TS-870S                 20201231.0      Stable      RIG_MODEL_TS870S
  2011  Kenwood                TS-940S                 20201231.0      Stable      RIG_MODEL_TS940
  2012  Kenwood                TS-950S                 20201231.0      Stable      RIG_MODEL_TS950S
  2013  Kenwood                TS-950SDX               20201231.0      Stable      RIG_MODEL_TS950SDX
  2014  Kenwood                TS-2000                 20201231.0      Stable      RIG_MODEL_TS2000
  2015  Kenwood                R-5000                  20200407.0      Alpha       RIG_MODEL_R5000
  2016  Kenwood                TS-570S                 20201231.0      Stable      RIG_MODEL_TS570S
  2017  Kenwood                TH-D7A                  20200701.0      Beta        RIG_MODEL_THD7A
  2019  Kenwood                TH-F6A                  20200701.0      Beta        RIG_MODEL_THF6A
  2020  Kenwood                TH-F7E                  20200701.0      Beta        RIG_MODEL_THF7E
  2021  Elecraft               K2                      20201231.0      Beta        RIG_MODEL_K2
  2022  Kenwood                TS-930                  20201231.0      Untested    RIG_MODEL_TS930
  2023  Kenwood                TH-G71                  20200701.0      Beta        RIG_MODEL_THG71
  2024  Kenwood                TS-680S                 20201231.0      Beta        RIG_MODEL_TS680S
  2025  Kenwood                TS-140S                 20201231.0      Beta        RIG_MODEL_TS140S
  2026  Kenwood                TM-D700                 20200701.0      Beta        RIG_MODEL_TMD700
  2027  Kenwood                TM-V7                   20200701.0      Beta        RIG_MODEL_TMV7
  2028  Kenwood                TS-480                  20201231.0      Stable      RIG_MODEL_TS480
  2029  Elecraft               K3                      20201231.3      Stable      RIG_MODEL_K3
  2030  Kenwood                TRC-80                  20201231.0      Alpha       RIG_MODEL_TRC80
  2031  Kenwood                TS-590S                 20201231.0      Stable      RIG_MODEL_TS590S
  2032  SigFox                 Transfox                20111223.0      Alpha       RIG_MODEL_TRANSFOX
  2033  Kenwood                TH-D72A                 20200701.0      Beta        RIG_MODEL_THD72A
  2034  Kenwood                TM-D710(G)              20201231.0      Beta        RIG_MODEL_TMD710
  2036  FlexRadio              6xxx                    20201227.0      Stable      RIG_MODEL_F6K
  2037  Kenwood                TS-590SG                20201231.0      Beta        RIG_MODEL_TS590SG
  2038  Elecraft               XG3                     20200613.0      Stable      RIG_MODEL_XG3
  2039  Kenwood                TS-990s                 20201231.0      Beta        RIG_MODEL_TS990S
  2040  OpenHPSDR              PiHPSDR                 20201231.0      Stable      RIG_MODEL_HPSDR
  2041  Kenwood                TS-890S                 20201231.0      Stable      RIG_MODEL_TS890S
  2042  Kenwood                TH-D74                  20201231.0      Alpha       RIG_MODEL_THD74
  2043  Elecraft               K3S                     20201231.2      Stable      RIG_MODEL_K3S
  2044  Elecraft               KX2                     20201231.2      Beta        RIG_MODEL_KX2
  2045  Elecraft               KX3                     20201231.2      Beta        RIG_MODEL_KX3
  2046  Hilberling             PT-8000A                20201231.0      Beta        RIG_MODEL_PT8000A
  2047  Elecraft               K4                      20201231.2      Alpha       RIG_MODEL_K4
  2048  FlexRadio/ANAN         PowerSDR/Thetis         20201231.0      Stable      RIG_MODEL_POWERSDR
  3002  Icom                   IC-1275                 20210129.0      Beta        RIG_MODEL_IC1275
  3003  Icom                   IC-271                  20210129.0      Untested    RIG_MODEL_IC271
  3004  Icom                   IC-275                  20210129.0      Beta        RIG_MODEL_IC275
  3006  Icom                   IC-471                  20210129.0      Untested    RIG_MODEL_IC471
  3007  Icom                   IC-475                  20210129.0      Beta        RIG_MODEL_IC475
  3009  Icom                   IC-706                  20210129.0      Stable      RIG_MODEL_IC706
  3010  Icom                   IC-706MkII              20210129.0      Stable      RIG_MODEL_IC706MKII
  3011  Icom                   IC-706MkIIG             20210129.0      Stable      RIG_MODEL_IC706MKIIG
  3012  Icom                   IC-707                  20210129.0      Untested    RIG_MODEL_IC707
  3013  Icom                   IC-718                  20210129.0      Stable      RIG_MODEL_IC718
  3014  Icom                   IC-725                  20210129.0      Stable      RIG_MODEL_IC725
  3015  Icom                   IC-726                  20210129.0      Stable      RIG_MODEL_IC726
  3016  Icom                   IC-728                  20210129.0      Untested    RIG_MODEL_IC728
  3017  Icom                   IC-729                  20210129.0      Stable      RIG_MODEL_IC729
  3019  Icom                   IC-735                  20210129.0      Beta        RIG_MODEL_IC735
  3020  Icom                   IC-736                  20210129.0      Untested    RIG_MODEL_IC736
  3021  Icom                   IC-737                  20210129.0      Untested    RIG_MODEL_IC737
  3022  Icom                   IC-738                  20210129.0      Untested    RIG_MODEL_IC738
  3023  Icom                   IC-746                  20210129.0      Stable      RIG_MODEL_IC746
  3024  Icom                   IC-751                  20210129.0      Beta        RIG_MODEL_IC751
  3026  Icom                   IC-756                  20210129.0      Stable      RIG_MODEL_IC756
  3027  Icom                   IC-756PRO               20210129.0      Stable      RIG_MODEL_IC756PRO
  3028  Icom                   IC-761                  20210129.0      Stable      RIG_MODEL_IC761
  3029  Icom                   IC-765                  20210129.0      Stable      RIG_MODEL_IC765
  3030  Icom                   IC-775                  20210129.0      Untested    RIG_MODEL_IC775
  3031  Icom                   IC-781                  20210129.0      Untested    RIG_MODEL_IC781
  3032  Icom                   IC-820H                 20210129.0      Alpha       RIG_MODEL_IC820
  3034  Icom                   IC-821H                 20210129.0      Beta        RIG_MODEL_IC821H
  3035  Icom                   IC-970                  20210129.0      Untested    RIG_MODEL_IC970
  3036  Icom                   IC-R10                  20210129.0      Beta        RIG_MODEL_ICR10
  3037  Icom                   IC-R71                  20210129.0      Untested    RIG_MODEL_ICR71
  3038  Icom                   IC-R72                  20210129.0      Untested    RIG_MODEL_ICR72
  3039  Icom                   IC-R75                  20210129.0      Beta        RIG_MODEL_ICR75
  3040  Icom                   IC-R7000                20210129.0      Alpha       RIG_MODEL_ICR7000
  3041  Icom                   IC-R7100                20210129.0      Untested    RIG_MODEL_ICR7100
  3042  Icom                   ICR-8500                20210129.0      Beta        RIG_MODEL_ICR8500
  3043  Icom                   IC-R9000                20210129.0      Alpha       RIG_MODEL_ICR9000
  3044  Icom                   IC-910                  20210129.0      Stable      RIG_MODEL_IC910
  3045  Icom                   IC-78                   20210129.0      Untested    RIG_MODEL_IC78
  3046  Icom                   IC-746PRO               20210129.0      Stable      RIG_MODEL_IC746PRO
  3047  Icom                   IC-756PROII             20210129.0      Stable      RIG_MODEL_IC756PROII
  3051  Ten-Tec                Omni VI Plus            20210129.0      Beta        RIG_MODEL_OMNIVIP
  3052  Optoelectronics        OptoScan535             20210129.0      Beta        RIG_MODEL_OS535
  3053  Optoelectronics        OptoScan456             20210129.0      Beta        RIG_MODEL_OS456
  3054  Icom                   IC ID-1                 20210129.0      Untested    RIG_MODEL_ICID1
  3055  Icom                   IC-703                  20210129.0      Stable      RIG_MODEL_IC703
  3056  Icom                   IC-7800                 20210129.0      Untested    RIG_MODEL_IC7800
  3057  Icom                   IC-756PROIII            20210129.0      Stable      RIG_MODEL_IC756PROIII
  3058  Icom                   IC-R20                  20210129.0      Beta        RIG_MODEL_ICR20
  3060  Icom                   IC-7000                 20210129.1      Stable      RIG_MODEL_IC7000
  3061  Icom                   IC-7200                 20210129.0      Beta        RIG_MODEL_IC7200
  3062  Icom                   IC-7700                 20210129.0      Stable      RIG_MODEL_IC7700
  3063  Icom                   IC-7600                 20210129.0      Stable      RIG_MODEL_IC7600
  3064  Ten-Tec                Delta II                20210129.0      Untested    RIG_MODEL_DELTAII
  3065  Icom                   IC-92D                  20210129.0      Untested    RIG_MODEL_IC92D
  3066  Icom                   IC-R9500                20210129.0      Beta        RIG_MODEL_ICR9500
  3067  Icom                   IC-7410                 20210129.0      Untested    RIG_MODEL_IC7410
  3068  Icom                   IC-9100                 20210129.0      Stable      RIG_MODEL_IC9100
  3069  Icom                   IC-RX7                  20210129.0      Untested    RIG_MODEL_ICRX7
  3070  Icom                   IC-7100                 20210129.0      Stable      RIG_MODEL_IC7100
  3071  Icom                   ID-5100                 20210129.0      Untested    RIG_MODEL_ID5100
  3072  Icom                   IC-2730                 20210129.0      Untested    RIG_MODEL_IC2730
  3073  Icom                   IC-7300                 20210129.2      Stable      RIG_MODEL_IC7300
  3074  Microtelecom           Perseus                 20210129.0      Alpha       RIG_MODEL_PERSEUS
  3075  Icom                   IC-785x                 20210129.0      Beta        RIG_MODEL_IC785x
  3076  Xiegu                  X108G                   20210129.0      Alpha       RIG_MODEL_X108G
  3077  Icom                   IC-R6                   20210129.0      Beta        RIG_MODEL_ICR6
  3078  Icom                   IC-7610                 20210129.0      Stable      RIG_MODEL_IC7610
  3079  Icom                   IC-R8600                20210129.0      Alpha       RIG_MODEL_ICR8600
  3080  Icom                   IC-R30                  20210129.0      Alpha       RIG_MODEL_ICR30
  3081  Icom                   IC-9700                 20210129.1      Stable      RIG_MODEL_IC9700
  3082  Icom                   ID-4100                 20210129.0      Untested    RIG_MODEL_ID4100
  3083  Icom                   ID-31                   20210129.0      Untested    RIG_MODEL_ID31
  3084  Icom                   ID-51                   20210129.0      Untested    RIG_MODEL_ID51
  3085  Icom                   IC-705                  20210129.0      Stable      RIG_MODEL_IC705
  4001  Icom                   IC-PCR1000              20200323.0      Beta        RIG_MODEL_PCR1000
  4002  Icom                   IC-PCR100               20200323.0      Beta        RIG_MODEL_PCR100
  4003  Icom                   IC-PCR1500              20200323.0      Beta        RIG_MODEL_PCR1500
  4004  Icom                   IC-PCR2500              20200323.0      Beta        RIG_MODEL_PCR2500
  5001  AOR                    AR8200                  20200404.0      Alpha       RIG_MODEL_AR8200
  5002  AOR                    AR8000                  20200404.0      Beta        RIG_MODEL_AR8000
  5003  AOR                    AR7030                  20200324.0      Beta        RIG_MODEL_AR7030
  5004  AOR                    AR5000                  20200404.0      Beta        RIG_MODEL_AR5000
  5005  AOR                    AR3030                  20200113.0      Stable      RIG_MODEL_AR3030
  5006  AOR                    AR3000A                 20061007.0      Beta        RIG_MODEL_AR3000A
  5008  AOR                    AR2700                  20200404.0      Untested    RIG_MODEL_AR2700
  5013  AOR                    AR8600                  20200404.0      Beta        RIG_MODEL_AR8600
  5014  AOR                    AR5000A                 20200404.0      Alpha       RIG_MODEL_AR5000A
  5015  AOR                    AR7030 Plus             20200319.0      Beta        RIG_MODEL_AR7030P
  5016  AOR                    SR2200                  20200404.0      Beta        RIG_MODEL_SR2200
  6005  JRC                    NRD-525                 20200320.0      Alpha       RIG_MODEL_NRD525
  6006  JRC                    NRD-535D                20200320.0      Stable      RIG_MODEL_NRD535
  6007  JRC                    NRD-545 DSP             20200320.0      Beta        RIG_MODEL_NRD545
  8001  Uniden                 BC780xlt                20200621.0      Stable      RIG_MODEL_BC780
  8002  Uniden                 BC245xlt                20200621.0      Untested    RIG_MODEL_BC245
  8003  Uniden                 BC895xlt                20200621.0      Untested    RIG_MODEL_BC895
  8004  Radio Shack            PRO-2052                20200621.0      Untested    RIG_MODEL_PRO2052
  8006  Uniden                 BC250D                  20200621.0      Untested    RIG_MODEL_BC250
  8010  Uniden                 BCD-396T                20170808.0      Alpha       RIG_MODEL_BCD396T
  8011  Uniden                 BCD-996T                20170808.0      Alpha       RIG_MODEL_BCD996T
  8012  Uniden                 BC898T                  20200621.0      Untested    RIG_MODEL_BC898
  9002  Drake                  R-8A                    20200319.0      Beta        RIG_MODEL_DKR8A
  9003  Drake                  R-8B                    20200319.0      Untested    RIG_MODEL_DKR8B
 10004  Lowe                   HF-235                  20200112.0      Alpha       RIG_MODEL_HF235
 11003  Racal                  RA6790/GM               20200113.0      Untested    RIG_MODEL_RA6790
 11005  Racal                  RA3702                  20200114.0      Alpha       RIG_MODEL_RA3702
 12004  Watkins-Johnson        WJ-8888                 20040912.0      Untested    RIG_MODEL_WJ8888
 14002  Skanti                 TRP8000                 20191208.0      Untested    RIG_MODEL_TRP8000
 14004  Skanti                 TRP 8255 S R            20200323.0      Untested    RIG_MODEL_TRP8255
 15001  Winradio               WR-1000                 20110822.0      Untested    RIG_MODEL_WR1000
 15002  Winradio               WR-1500                 20110822.0      Untested    RIG_MODEL_WR1500
 15003  Winradio               WR-1550                 20110822.0      Untested    RIG_MODEL_WR1550
 15004  Winradio               WR-3100                 20110822.0      Untested    RIG_MODEL_WR3100
 15005  Winradio               WR-3150                 20110822.0      Untested    RIG_MODEL_WR3150
 15006  Winradio               WR-3500                 20110822.0      Untested    RIG_MODEL_WR3500
 15007  Winradio               WR-3700                 20110822.0      Untested    RIG_MODEL_WR3700
 15009  Winradio               WR-G313                 20191224.0      Alpha       RIG_MODEL_G313
 16001  Ten-Tec                TT-550                  20190817.0      Stable      RIG_MODEL_TT550
 16002  Ten-Tec                TT-538 Jupiter          20191209.0      Stable      RIG_MODEL_TT538
 16003  Ten-Tec                RX-320                  20200113.0      Stable      RIG_MODEL_RX320
 16004  Ten-Tec                RX-340                  20160409.0      Untested    RIG_MODEL_RX340
 16005  Ten-Tec                RX-350                  20191208.0      Untested    RIG_MODEL_RX350
 16007  Ten-Tec                TT-516 Argonaut V       20191208.0      Stable      RIG_MODEL_TT516
 16008  Ten-Tec                TT-565 Orion            20200324.0      Beta        RIG_MODEL_TT565
 16009  Ten-Tec                TT-585 Paragon          20200305.0      Beta        RIG_MODEL_TT585
 16011  Ten-Tec                TT-588 Omni VII         20200113.0      Stable      RIG_MODEL_TT588
 16012  Ten-Tec                RX-331                  20200323.0      Beta        RIG_MODEL_RX331
 16013  Ten-Tec                TT-599 Eagle            20200324.0      Untested    RIG_MODEL_TT599
 17001  Alinco                 DX-77                   20200323.0      Beta        RIG_MODEL_DX77
 17002  Alinco                 DX-SR8                  20200323.0      Beta        RIG_MODEL_DXSR8
 18001  Kachina                505DSP                  20061007.0      Alpha       RIG_MODEL_505DSP
 22001  TAPR                   DSP-10                  20061007.0      Alpha       RIG_MODEL_DSP10
 23001  Flex-radio             SDR-1000                20200323.0      Untested    RIG_MODEL_SDR1000
 23003  DTTS Microwave Society DttSP IPC               20200319.0      Alpha       RIG_MODEL_DTTSP
 23004  DTTS Microwave Society DttSP UDP               20200319.0      Alpha       RIG_MODEL_DTTSP_UDP
 24001  RFT                    EKD-500                 20031007.0      Alpha       RIG_MODEL_EKD500
 25001  Elektor                Elektor 3/04            20200112.0      Stable      RIG_MODEL_ELEKTOR304
 25002  SAT-Schneider          DRT1                    20200112.0      Beta        RIG_MODEL_DRT1
 25003  Coding Technologies    Digital World Traveller 20200112.0      Untested    RIG_MODEL_DWT
 25006  AmQRP                  DDS-60                  20200112.0      Alpha       RIG_MODEL_DDS60
 25007  Elektor                Elektor SDR-USB         20200112.0      Stable      RIG_MODEL_ELEKTOR507
 25008  mRS                    miniVNA                 20190817.0      Alpha       RIG_MODEL_MINIVNA
 25009  SoftRock               Si570 AVR-USB           20200112.0      Beta        RIG_MODEL_SI570AVRUSB
 25011  KTH-SDR kit            Si570 PIC-USB           20200112.0      Beta        RIG_MODEL_SI570PICUSB
 25012  FiFi                   FiFi-SDR                20200112.0      Beta        RIG_MODEL_FIFISDR
 25013  AMSAT-UK               FUNcube Dongle          20200112.0      Stable      RIG_MODEL_FUNCUBEDONGLE
 25014  N2ADR                  HiQSDR                  20200323.0      Untested    RIG_MODEL_HIQSDR
 25015  Funkamateur            FA-SDR                  20200112.0      Alpha       RIG_MODEL_FASDR
 25016  AE9RB                  Si570 Peaberry V1       20200112.0      Beta        RIG_MODEL_SI570PEABERRY1
 25017  AE9RB                  Si570 Peaberry V2       20200112.0      Beta        RIG_MODEL_SI570PEABERRY2
 25018  AMSAT-UK               FUNcube Dongle Pro+     20200112.0      Stable      RIG_MODEL_FUNCUBEDONGLEPLUS
 25019  HobbyPCB               RS-HFIQ                 20191209.0      Beta        RIG_MODEL_RSHFIQ
 26001  Video4Linux            SW/FM radio             20120107.0      Beta        RIG_MODEL_V4L
 26002  Video4Linux2           SW/FM radio             20191223.0      Alpha       RIG_MODEL_V4L2
 27001  Rohde&Schwarz          ESMC                    20090803.0      Alpha       RIG_MODEL_ESMC
 27002  Rohde&Schwarz          EB200                   20090803.0      Untested    RIG_MODEL_EB200
 27003  Rohde&Schwarz          XK2100                  20180307.0      Beta        RIG_MODEL_XK2100
 28001  Philips/Simoco         PRM8060                 20101027.0      Alpha       RIG_MODEL_PRM8060
 29001  ADAT www.adat.ch       ADT-200A                20191206.0      Beta        RIG_MODEL_ADT_200A
 30001  Icom                   IC-M700PRO              20181007.0      Alpha       RIG_MODEL_IC_M700PRO
 30002  Icom                   IC-M802                 20181007.0      Stable      RIG_MODEL_IC_M802
 30003  Icom                   IC-M710                 20181007.0      Stable      RIG_MODEL_IC_M710
 30004  Icom                   IC-M803                 20181007.0      Stable      RIG_MODEL_IC_M803
 31001  Dorji                  DRA818V                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818V
 31002  Dorji                  DRA818U                 20191209.0      Untested    RIG_MODEL_DORJI_DRA818U
 32001  Barrett                2050                    20181111.0      Beta        RIG_MODEL_BARRETT_2050
 32002  Barrett                950                     20181111.0      Beta        RIG_MODEL_BARRETT_950
 33001  ELAD                   FDM-DUO                 20200117.0      Untested    RIG_MODEL_ELAD_FDM_DUO
```

Models marked with "Untested" means that the backend author only wrote the
code based on available documentation but did not have access to the actual
radio.

Models marked with "Alpha" means that work is in progress and more support is
likely to be added to the backend.

Models marked "Beta" are generally perfectly usable in most applications but
the developer is looking for more testing before declaring it stable.

Models marked as "Stable" are generally feature complete and will only receive
minimal updates.

## Model list rig matrix

In addition to the list above, there is also a rig matrix for each release
which shows the status of each model and a graphical table of its capabilities.
This matrix is generated with each Hamlib stable release.  Though the list is
sorted by model number, to find a desired radio model, please use your
browser's search function (often bound to `Ctrl-F`) as the page is huge!

  * [4.4 matrix](http://hamlib.sourceforge.net/sup-info/4.4/rigmatrix.html)
  * [4.3 matrix](http://hamlib.sourceforge.net/sup-info/4.3/rigmatrix.html)
  * [4.2 matrix](http://hamlib.sourceforge.net/sup-info/4.2/rigmatrix.html)
  * [4.1 matrix](http://hamlib.sourceforge.net/sup-info/4.1/rigmatrix.html)
