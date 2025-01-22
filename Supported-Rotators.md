# Supported Rotators

Currently supported:

 * Easycomm I and II protocols
 * Fodtrack, a parallel port interface designed by XQ2FOD, which handles up to
   2 rotators. It has been reported to work correctly with ktrack (see the
   applications page).
 * SARtek
 * Rotor-EZ, RotorCard, DCU-1/DCU-1X, DF9GR's ERC
 * GS-232A, GS-232B, GS-232 (not A or B), and F1TE Tracker
 * PcRotor
 * HD 1780 Intellirotor
 * SPID
 * EA4TX's ARS RCI classic and SE, with or without Elevation unit
 * M2/Orion RC2800
 * ts7400 by LA7LKA
 * Celestron NexStar, e.g. Orion TeleTrack AZ-G GoTo Telescope Mount
 * AMSAT IF-100
 * SkyWatcher AllView using Celestron NexStar backend
 * Ether6
 * CNCTRK
 * Prosistel D Azimuth, D Elevation, Combi-Track (Az+El)
 * Meade LX200/Autostar
 * iOptron
 * SatEL
 * Radant

If you would like to see your favorite rotator controller supported, please
feel free to contact us through the [hamlib-developer
mailing-list](hamlib-developer@lists.sourceforge.net).

#### Page menu

 * [4.6](#46)
 * [4.5](#45)
 * [4.4](#44)
 * [4.3](#43)
 * [4.2](#42)
 * [4.1](#41)

## Rotator list from rotctl by release

### 4.6

```
 Rot #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20220531.0      Stable        ROT_MODEL_DUMMY
     2  Hamlib                 NET rotctl              20221110.0      Stable        ROT_MODEL_NETROTCTL
     3  YO3DMU                 PstRotator              20240613.0      Stable        ROT_MODEL_PSTROTATOR
     4  csntechnologies.net    S.A.T. Satellite ctl    20240609.0      Untested      ROT_MODEL_SATROTCTL
   201  Hamlib                 EasycommI               20231219.0      Stable        ROT_MODEL_EASYCOMM1
   202  Hamlib                 EasycommII              20231218.0      Stable        ROT_MODEL_EASYCOMM2
   204  Hamlib                 EasycommIII             2022312180      Stable        ROT_MODEL_EASYCOMM3
   301  XQ2FOD                 Fodtrack                20200107.0      Stable        ROT_MODEL_FODTRACK
   401  Idiom Press            Rotor-EZ                20230328.0      Stable        ROT_MODEL_ROTOREZ
   402  Idiom Press            RotorCard               20230328.0      Stable        ROT_MODEL_ROTORCARD
   403  Hy-Gain                DCU-1/DCU-1X            20230328.0      Stable        ROT_MODEL_DCU
   404  DF9GR                  ERC                     20230328.2      Stable        ROT_MODEL_ERC
   405  Green Heron            RT-21                   20230507.0      Stable        ROT_MODEL_RT21
   406  Hy-Gain                DCU2/DCU3/YRC-1         20230328.2      Stable        ROT_MODEL_YRC1
   501  SARtek                 SARtek-1                20061007.0      Stable        ROT_MODEL_SARTEK1
   601  Yaesu                  GS-232A                 20220109.0      Stable        ROT_MODEL_GS232A
   602  Various                GS-232 Generic          20240921.0      Stable        ROT_MODEL_GS232_GENERIC
   603  Yaesu                  GS-232B                 20220109.0      Stable        ROT_MODEL_GS232B
   604  F1TE                   GS232/F1TE Tracker      20240921.0      Stable        ROT_MODEL_F1TETRACKER
   605  Yaesu/Kenpro           GS-23                   20220109.0      Stable        ROT_MODEL_GS23
   606  Yaesu/Kenpro           GS-232                  20220109.0      Stable        ROT_MODEL_GS232
   607  AMSAT                  LVB Tracker             20240921.0      Stable        ROT_MODEL_LVB
   608  FoxDelta               GS232/ST2               20240921.0      Stable        ROT_MODEL_ST2
   609  Yaesu                  GS-232A azimuth         20220109.0      Stable        ROT_MODEL_GS232A_AZ
   610  Yaesu                  GS-232A elevation       20220109.0      Stable        ROT_MODEL_GS232A_EL
   611  Yaesu                  GS-232B azimuth         20220109.0      Stable        ROT_MODEL_GS232B_AZ
   612  Yaesu                  GS-232B elevation       20220109.0      Stable        ROT_MODEL_GS232B_EL
   701  WA6UFQ                 PcRotor                 20081013.0      Stable        ROT_MODEL_PCROTOR
   801  Heathkit               HD 1780 Intellirotor    20220109.0      Stable        ROT_MODEL_HD1780
   901  SPID                   Rot2Prog                20240815.0      Stable        ROT_MODEL_SPID_ROT2PROG
   902  SPID                   Rot1Prog                20240815.0      Stable        ROT_MODEL_SPID_ROT1PROG
   903  SPID                   MD-01/02 (ROT2 mode)    20240815.0      Stable        ROT_MODEL_SPID_MD01_ROT2PROG
  1001  M2                     RC2800                  20230123        Stable        ROT_MODEL_RC2800
  1002  M2                     RC2800_EARLY_AZ         20230123        Stable        ROT_MODEL_RC2800_EARLY_AZ
  1003  M2                     RC2800_EARLY_AZEL       20230123        Stable        ROT_MODEL_RC2800_EARLY_AZEL
  1101  EA4TX                  ARS RCI AZ&EL           20200112.0      Stable        ROT_MODEL_RCI_AZEL
  1102  EA4TX                  ARS RCI AZ              20200112.0      Stable        ROT_MODEL_RCI_AZ
  1201  AMSAT                  IF-100                  20110531.0      Stable        ROT_MODEL_IF100
  1301  LA7LKA                 ts7400                  20200113.0      Stable        ROT_MODEL_TS7400
  1401  Celestron              NexStar                 20220109.0      Stable        ROT_MODEL_NEXSTAR
  1501  DG9OAA                 Ether6 (via ethernet)   20220109.0      Stable        ROT_MODEL_ETHER6
  1601  CNCTRK                 CNCTRK                  20220109.0      Beta          ROT_MODEL_CNCTRK
  1701  Prosistel              D azimuth               20201215.0      Stable        ROT_MODEL_PROSISTEL_D_AZ
  1702  Prosistel              D elevation             20201215.0      Stable        ROT_MODEL_PROSISTEL_D_EL
  1703  Prosistel              Combi-Track az+el       20201215.0      Stable        ROT_MODEL_PROSISTEL_COMBI_TRACK_AZEL
  1704  Prosistel              D elevation CBOX az     20221215.0      Stable        ROT_MODEL_PROSISTEL_D_EL_CBOXAZ
  1801  Meade                  LX200/Autostar          20220109.0      Stable        ROT_MODEL_MEADE
  1901  iOptron                iOptron                 20220109.0      Stable        ROT_MODEL_IOPTRON
  2101  SatEL                  SatEL                   20210123.0      Stable        ROT_MODEL_SATEL
  2201  Radant                 AZ-1/AZV-1              20210508.0      Stable        ROT_MODEL_RADANT
  2401  BG5DIW                 GRBLTRK via Serial      20220515.0      Stable        ROT_MODEL_GRBLTRK_SER
  2402  BG5DIW                 GRBLTRK via Net         20220515.0      Stable        ROT_MODEL_GRBLTRK_NET
  2501  FLIR                   PTU Serial              20240818.0      Beta          ROT_MODEL_FLIR
  2601  Apex                   Shared Loop             20231013.0      Stable        ROT_MODEL_APEX_SHARED_LOOP
  2701  Hamlib                 SAEBRTrack              20200810.0      Stable        ROT_MODEL_SAEBRTRACK
  2801  Sky-Watcher            Sky-Watcher             20240825.0      Stable        ROT_MODEL_SKYWATCHER
```

### 4.5

```
 Rot #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20220531.0      Stable        ROT_MODEL_DUMMY
     2  Hamlib                 NET rotctl              20200528.0      Stable        ROT_MODEL_NETROTCTL
   201  Hamlib                 EasycommI               20220109.0      Stable        ROT_MODEL_EASYCOMM1
   202  Hamlib                 EasycommII              20191206.0      Stable        ROT_MODEL_EASYCOMM2
   204  Hamlib                 EasycommIII             20201203.0      Stable        ROT_MODEL_EASYCOMM3
   301  XQ2FOD                 Fodtrack                20200107.0      Stable        ROT_MODEL_FODTRACK
   401  Idiom Press            Rotor-EZ                20220109.0      Stable        ROT_MODEL_ROTOREZ
   402  Idiom Press            RotorCard               20100214.0      Beta          ROT_MODEL_ROTORCARD
   403  Hy-Gain                DCU-1/DCU-1X            20100823.0      Stable        ROT_MODEL_DCU
   404  DF9GR                  ERC                     20100823.2      Stable        ROT_MODEL_ERC
   405  Green Heron            RT-21                   20220104.0      Stable        ROT_MODEL_RT21
   406  Hy-Gain                DCU2/DCU3/YRC-1         20100823.2      Stable        ROT_MODEL_YRC1
   501  SARtek                 SARtek-1                20061007.0      Beta          ROT_MODEL_SARTEK1
   601  Yaesu                  GS-232A                 20220109.0      Stable        ROT_MODEL_GS232A
   602  Various                GS-232 Generic          20220109.0      Stable        ROT_MODEL_GS232_GENERIC
   603  Yaesu                  GS-232B                 20220109.0      Stable        ROT_MODEL_GS232B
   604  F1TE                   GS232/F1TE Tracker      20220109.0      Stable        ROT_MODEL_F1TETRACKER
   605  Yaesu/Kenpro           GS-23                   20220109.0      Stable        ROT_MODEL_GS23
   606  Yaesu/Kenpro           GS-232                  20220109.0      Stable        ROT_MODEL_GS232
   607  AMSAT                  LVB Tracker             20220109.0      Stable        ROT_MODEL_LVB
   608  FoxDelta               GS232/ST2               20220109.0      Stable        ROT_MODEL_ST2
   609  Yaesu                  GS-232A azimuth         20220109.0      Stable        ROT_MODEL_GS232A_AZ
   610  Yaesu                  GS-232A elevation       20220109.0      Stable        ROT_MODEL_GS232A_EL
   611  Yaesu                  GS-232B azimuth         20220109.0      Stable        ROT_MODEL_GS232B_AZ
   612  Yaesu                  GS-232B elevation       20220109.0      Stable        ROT_MODEL_GS232B_EL
   701  WA6UFQ                 PcRotor                 20081013.0      Beta          ROT_MODEL_PCROTOR
   801  Heathkit               HD 1780 Intellirotor    20220109.0      Stable        ROT_MODEL_HD1780
   901  SPID                   Rot2Prog                20220109.0      Stable        ROT_MODEL_SPID_ROT2PROG
   902  SPID                   Rot1Prog                20220109.0      Stable        ROT_MODEL_SPID_ROT1PROG
   903  SPID                   MD-01/02 (ROT2 mode)    20220109.0      Stable        ROT_MODEL_SPID_MD01_ROT2PROG
  1001  M2                     RC2800                  20210129        Stable        ROT_MODEL_RC2800
  1002  M2                     RC2800_EARLY_AZ         20201130        Stable        ROT_MODEL_RC2800_EARLY_AZ
  1003  M2                     RC2800_EARLY_AZEL       20201130        Stable        ROT_MODEL_RC2800_EARLY_AZEL
  1101  EA4TX                  ARS RCI AZ&EL           20200112.0      Stable        ROT_MODEL_RCI_AZEL
  1102  EA4TX                  ARS RCI AZ              20200112.0      Stable        ROT_MODEL_RCI_AZ
  1201  AMSAT                  IF-100                  20110531.0      Beta          ROT_MODEL_IF100
  1301  LA7LKA                 ts7400                  20200113.0      Stable        ROT_MODEL_TS7400
  1401  Celestron              NexStar                 20220109.0      Beta          ROT_MODEL_NEXSTAR
  1501  DG9OAA                 Ether6 (via ethernet)   20220109.0      Stable        ROT_MODEL_ETHER6
  1601  CNCTRK                 CNCTRK                  20220109.0      Beta          ROT_MODEL_CNCTRK
  1701  Prosistel              D azimuth               20201215.0      Stable        ROT_MODEL_PROSISTEL_D_AZ
  1702  Prosistel              D elevation             20201215.0      Stable        ROT_MODEL_PROSISTEL_D_EL
  1703  Prosistel              Combi-Track az+el       20201215.0      Stable        ROT_MODEL_PROSISTEL_COMBI_TRACK_AZEL
  1801  Meade                  LX200/Autostar          20220109.0      Stable        ROT_MODEL_MEADE
  1901  iOptron                iOptron                 20220109.0      Stable        ROT_MODEL_IOPTRON
  2101  SatEL                  SatEL                   20210123.0      Stable        ROT_MODEL_SATEL
  2201  Radant                 AZ-1/AZV-1              20210508.0      Stable        ROT_MODEL_RADANT
  2401  BG5DIW                 GRBLTRK via Serial      20220515.0      Beta          ROT_MODEL_GRBLTRK_SER
  2402  BG5DIW                 GRBLTRK via Net         20220515.0      Beta          ROT_MODEL_GRBLTRK_NET
```

### 4.4

```
 Rot #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20211120.0      Stable        ROT_MODEL_DUMMY
     2  Hamlib                 NET rotctl              20200528.0      Stable        ROT_MODEL_NETROTCTL
   201  Hamlib                 EasycommI               20191206.0      Stable        ROT_MODEL_EASYCOMM1
   202  Hamlib                 EasycommII              20191206.0      Stable        ROT_MODEL_EASYCOMM2
   204  Hamlib                 EasycommIII             20201203.0      Alpha         ROT_MODEL_EASYCOMM3
   301  XQ2FOD                 Fodtrack                20200107.0      Stable        ROT_MODEL_FODTRACK
   401  Idiom Press            Rotor-EZ                20100214.0      Stable        ROT_MODEL_ROTOREZ
   402  Idiom Press            RotorCard               20100214.0      Untested      ROT_MODEL_ROTORCARD
   403  Hy-Gain                DCU-1/DCU-1X            20100823.0      Stable        ROT_MODEL_DCU
   404  DF9GR                  ERC                     20100823.2      Alpha         ROT_MODEL_ERC
   405  Green Heron            RT-21                   20210801.0      Stable        ROT_MODEL_RT21
   501  SARtek                 SARtek-1                20061007.0      Untested      ROT_MODEL_SARTEK1
   601  Yaesu                  GS-232A                 20201203.0      Stable        ROT_MODEL_GS232A
   602  Various                GS-232 Generic          20200424.0      Stable        ROT_MODEL_GS232_GENERIC
   603  Yaesu                  GS-232B                 20201203.0      Stable        ROT_MODEL_GS232B
   604  F1TE                   GS232/F1TE Tracker      20200424.0      Stable        ROT_MODEL_F1TETRACKER
   605  Yaesu/Kenpro           GS-23                   20201203.0      Stable        ROT_MODEL_GS23
   606  Yaesu/Kenpro           GS-232                  20201203.0      Stable        ROT_MODEL_GS232
   607  AMSAT                  LVB Tracker             20200424.0      Alpha         ROT_MODEL_LVB
   608  FoxDelta               GS232/ST2               20200424.0      Alpha         ROT_MODEL_ST2
   609  Yaesu                  GS-232A azimuth         20201203.0      Stable        ROT_MODEL_GS232A_AZ
   610  Yaesu                  GS-232A elevation       20201203.0      Stable        ROT_MODEL_GS232A_EL
   611  Yaesu                  GS-232B azimuth         20201203.0      Stable        ROT_MODEL_GS232B_AZ
   612  Yaesu                  GS-232B elevation       20201203.0      Stable        ROT_MODEL_GS232B_EL
   701  WA6UFQ                 PcRotor                 20081013.0      Untested      ROT_MODEL_PCROTOR
   801  Heathkit               HD 1780 Intellirotor    20200112.0      Stable        ROT_MODEL_HD1780
   901  SPID                   Rot2Prog                20211023.0      Stable        ROT_MODEL_SPID_ROT2PROG
   902  SPID                   Rot1Prog                20211023.0      Stable        ROT_MODEL_SPID_ROT1PROG
   903  SPID                   MD-01/02 (ROT2 mode)    20211023.0      Stable        ROT_MODEL_SPID_MD01_ROT2PROG
  1001  M2                     RC2800                  20210129        Stable        ROT_MODEL_RC2800
  1002  M2                     RC2800_EARLY_AZ         20201130        Stable        ROT_MODEL_RC2800_EARLY_AZ
  1003  M2                     RC2800_EARLY_AZEL       20201130        Stable        ROT_MODEL_RC2800_EARLY_AZEL
  1101  EA4TX                  ARS RCI AZ&EL           20200112.0      Stable        ROT_MODEL_RCI_AZEL
  1102  EA4TX                  ARS RCI AZ              20200112.0      Stable        ROT_MODEL_RCI_AZ
  1201  AMSAT                  IF-100                  20110531.0      Untested      ROT_MODEL_IF100
  1301  LA7LKA                 ts7400                  20200113.0      Stable        ROT_MODEL_TS7400
  1401  Celestron              NexStar                 20110821.0      Untested      ROT_MODEL_NEXSTAR
  1501  DG9OAA                 Ether6 (via ethernet)   20201203.0      Stable        ROT_MODEL_ETHER6
  1601  CNCTRK                 CNCTRK                  20191220.0      Untested      ROT_MODEL_CNCTRK
  1701  Prosistel              D azimuth               20201215.0      Stable        ROT_MODEL_PROSISTEL_D_AZ
  1702  Prosistel              D elevation             20201215.0      Stable        ROT_MODEL_PROSISTEL_D_EL
  1703  Prosistel              Combi-Track az+el       20201215.0      Stable        ROT_MODEL_PROSISTEL_COMBI_TRACK
  1801  Meade                  LX200/Autostar          20200610.0      Stable        ROT_MODEL_MEADE
  1901  iOptron                iOptron                 20191209.0      Alpha         ROT_MODEL_IOPTRON
  2101  SatEL                  SatEL                   20210123.0      Alpha         ROT_MODEL_SATEL
  2201  Radant                 AZ-1/AZV-1              20210508.0      Stable        ROT_MODEL_RADANT
```

### 4.3

```
 Rot #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20210207.0      Stable        ROT_MODEL_DUMMY
     2  Hamlib                 NET rotctl              20200528.0      Stable        ROT_MODEL_NETROTCTL
   201  Hamlib                 EasycommI               20191206.0      Beta          ROT_MODEL_EASYCOMM1
   202  Hamlib                 EasycommII              20191206.0      Beta          ROT_MODEL_EASYCOMM2
   204  Hamlib                 EasycommIII             20201203.0      Alpha         ROT_MODEL_EASYCOMM3
   301  XQ2FOD                 Fodtrack                20200107.0      Stable        ROT_MODEL_FODTRACK
   401  Idiom Press            Rotor-EZ                20100214.0      Beta          ROT_MODEL_ROTOREZ
   402  Idiom Press            RotorCard               20100214.0      Untested      ROT_MODEL_ROTORCARD
   403  Hy-Gain                DCU-1/DCU-1X            20100823.0      Stable        ROT_MODEL_DCU
   404  DF9GR                  ERC                     20100823.2      Alpha         ROT_MODEL_ERC
   405  Green Heron            RT-21                   20210801.0      Stable        ROT_MODEL_RT21
   501  SARtek                 SARtek-1                20061007.0      Untested      ROT_MODEL_SARTEK1
   601  Yaesu                  GS-232A                 20201203.0      Beta          ROT_MODEL_GS232A
   602  Various                GS-232 Generic          20200424.0      Beta          ROT_MODEL_GS232_GENERIC
   603  Yaesu                  GS-232B                 20201203.0      Stable        ROT_MODEL_GS232B
   604  F1TE                   GS232/F1TE Tracker      20200424.0      Beta          ROT_MODEL_F1TETRACKER
   605  Yaesu/Kenpro           GS-23                   20201203.0      Stable        ROT_MODEL_GS23
   606  Yaesu/Kenpro           GS-232                  20201203.0      Stable        ROT_MODEL_GS232
   607  AMSAT                  LVB Tracker             20200424.0      Alpha         ROT_MODEL_LVB
   608  FoxDelta               GS232/ST2               20200424.0      Alpha         ROT_MODEL_ST2
   609  Yaesu                  GS-232A azimuth         20201203.0      Beta          ROT_MODEL_GS232A_AZ
   610  Yaesu                  GS-232A elevation       20201203.0      Beta          ROT_MODEL_GS232A_EL
   611  Yaesu                  GS-232B azimuth         20201203.0      Stable        ROT_MODEL_GS232B_AZ
   612  Yaesu                  GS-232B elevation       20201203.0      Stable        ROT_MODEL_GS232B_EL
   701  WA6UFQ                 PcRotor                 20081013.0      Untested      ROT_MODEL_PCROTOR
   801  Heathkit               HD 1780 Intellirotor    20200112.0      Beta          ROT_MODEL_HD1780
   901  SPID                   Rot2Prog                20191208.0      Stable        ROT_MODEL_SPID_ROT2PROG
   902  SPID                   Rot1Prog                20191208.0      Stable        ROT_MODEL_SPID_ROT1PROG
   903  SPID                   MD-01/02 (ROT2 mode)    20191208.0      Stable        ROT_MODEL_SPID_MD01_ROT2PROG
  1001  M2                     RC2800                  20210129        Stable        ROT_MODEL_RC2800
  1002  M2                     RC2800_EARLY_AZ         20201130        Stable        ROT_MODEL_RC2800_EARLY_AZ
  1003  M2                     RC2800_EARLY_AZEL       20201130        Stable        ROT_MODEL_RC2800_EARLY_AZEL
  1101  EA4TX                  ARS RCI AZ&EL           20200112.0      Beta          ROT_MODEL_RCI_AZEL
  1102  EA4TX                  ARS RCI AZ              20200112.0      Beta          ROT_MODEL_RCI_AZ
  1201  AMSAT                  IF-100                  20110531.0      Untested      ROT_MODEL_IF100
  1301  LA7LKA                 ts7400                  20200113.0      Beta          ROT_MODEL_TS7400
  1401  Celestron              NexStar                 20110821.0      Untested      ROT_MODEL_NEXSTAR
  1501  DG9OAA                 Ether6 (via ethernet)   20201203.0      Beta          ROT_MODEL_ETHER6
  1601  CNCTRK                 CNCTRK                  20191220.0      Untested      ROT_MODEL_CNCTRK
  1701  Prosistel              D azimuth               20201215.0      Stable        ROT_MODEL_PROSISTEL_D_AZ
  1702  Prosistel              D elevation             20201215.0      Stable        ROT_MODEL_PROSISTEL_D_EL
  1703  Prosistel              Combi-Track az+el       20201215.0      Stable        ROT_MODEL_PROSISTEL_COMBI_TRACK
  1801  Meade                  LX200/Autostar          20200610.0      Stable        ROT_MODEL_MEADE
  1901  iOptron                iOptron                 20191209.0      Alpha         ROT_MODEL_IOPTRON
  2101  SatEL                  SatEL                   20210123.0      Alpha         ROT_MODEL_SATEL
  2201  Radant                 AZ-1/AZV-1              20210508.0      Beta          ROT_MODEL_RADANT
```

### 4.2

```
 Rot #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20210207.0      Stable        ROT_MODEL_DUMMY
     2  Hamlib                 NET rotctl              20200528.0      Stable        ROT_MODEL_NETROTCTL
   201  Hamlib                 EasycommI               20191206.0      Beta          ROT_MODEL_EASYCOMM1
   202  Hamlib                 EasycommII              20191206.0      Beta          ROT_MODEL_EASYCOMM2
   204  Hamlib                 EasycommIII             20201203.0      Alpha         ROT_MODEL_EASYCOMM3
   301  XQ2FOD                 Fodtrack                20200107.0      Stable        ROT_MODEL_FODTRACK
   401  Idiom Press            Rotor-EZ                20100214.0      Beta          ROT_MODEL_ROTOREZ
   402  Idiom Press            RotorCard               20100214.0      Untested      ROT_MODEL_ROTORCARD
   403  Hy-Gain                DCU-1/DCU-1X            20100823.0      Stable        ROT_MODEL_DCU
   404  DF9GR                  ERC                     20100823.2      Alpha         ROT_MODEL_ERC
   405  Green Heron            RT-21                   20140914.0      Alpha         ROT_MODEL_RT21
   501  SARtek                 SARtek-1                20061007.0      Untested      ROT_MODEL_SARTEK1
   601  Yaesu                  GS-232A                 20201203.0      Beta          ROT_MODEL_GS232A
   602  Various                GS-232 Generic          20200424.0      Beta          ROT_MODEL_GS232_GENERIC
   603  Yaesu                  GS-232B                 20201203.0      Stable        ROT_MODEL_GS232B
   604  F1TE                   GS232/F1TE Tracker      20200424.0      Beta          ROT_MODEL_F1TETRACKER
   605  Yaesu/Kenpro           GS-23                   20201203.0      Stable        ROT_MODEL_GS23
   606  Yaesu/Kenpro           GS-232                  20201203.0      Stable        ROT_MODEL_GS232
   607  AMSAT                  LVB Tracker             20200424.0      Alpha         ROT_MODEL_LVB
   608  FoxDelta               GS232/ST2               20200424.0      Alpha         ROT_MODEL_ST2
   609  Yaesu                  GS-232A azimuth         20201203.0      Beta          ROT_MODEL_GS232A_AZ
   610  Yaesu                  GS-232A elevation       20201203.0      Beta          ROT_MODEL_GS232A_EL
   611  Yaesu                  GS-232B azimuth         20201203.0      Stable        ROT_MODEL_GS232B_AZ
   612  Yaesu                  GS-232B elevation       20201203.0      Stable        ROT_MODEL_GS232B_EL
   701  WA6UFQ                 PcRotor                 20081013.0      Untested      ROT_MODEL_PCROTOR
   801  Heathkit               HD 1780 Intellirotor    20200112.0      Beta          ROT_MODEL_HD1780
   901  SPID                   Rot2Prog                20191208.0      Stable        ROT_MODEL_SPID_ROT2PROG
   902  SPID                   Rot1Prog                20191208.0      Stable        ROT_MODEL_SPID_ROT1PROG
   903  SPID                   MD-01/02 (ROT2 mode)    20191208.0      Stable        ROT_MODEL_SPID_MD01_ROT2PROG
  1001  M2                     RC2800                  20210129        Stable        ROT_MODEL_RC2800
  1002  M2                     RC2800_EARLY_AZ         20201130        Stable        ROT_MODEL_RC2800_EARLY_AZ
  1003  M2                     RC2800_EARLY_AZEL       20201130        Stable        ROT_MODEL_RC2800_EARLY_AZEL
  1101  EA4TX                  ARS RCI AZ&EL           20200112.0      Beta          ROT_MODEL_RCI_AZEL
  1102  EA4TX                  ARS RCI AZ              20200112.0      Beta          ROT_MODEL_RCI_AZ
  1201  AMSAT                  IF-100                  20110531.0      Untested      ROT_MODEL_IF100
  1301  LA7LKA                 ts7400                  20200113.0      Beta          ROT_MODEL_TS7400
  1401  Celestron              NexStar                 20110821.0      Untested      ROT_MODEL_NEXSTAR
  1501  DG9OAA                 Ether6 (via ethernet)   20201203.0      Beta          ROT_MODEL_ETHER6
  1601  CNCTRK                 CNCTRK                  20191220.0      Untested      ROT_MODEL_CNCTRK
  1701  Prosistel              D azimuth               20201215.0      Stable        ROT_MODEL_PROSISTEL_D_AZ
  1702  Prosistel              D elevation             20201215.0      Stable        ROT_MODEL_PROSISTEL_D_EL
  1703  Prosistel              Combi-Track az+el       20201215.0      Stable        ROT_MODEL_PROSISTEL_COMBI_TRACK
  1801  Meade                  LX200/Autostar          20200610.0      Stable        ROT_MODEL_MEADE
  1901  iOptron                iOptron                 20191209.0      Alpha         ROT_MODEL_IOPTRON
  2101  SatEL                  SatEL                   20210123.0      Alpha         ROT_MODEL_SATEL
  2201  Radant                 AZ-1/AZV-1              20210508.0      Beta          ROT_MODEL_RADANT

```

### 4.1

```
 Rot #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20201203.0      Stable        ROT_MODEL_DUMMY
     2  Hamlib                 NET rotctl              20200528.0      Stable        ROT_MODEL_NETROTCTL
   201  Hamlib                 EasycommI               20191206.0      Beta          ROT_MODEL_EASYCOMM1
   202  Hamlib                 EasycommII              20191206.0      Beta          ROT_MODEL_EASYCOMM2
   204  Hamlib                 EasycommIII             20201203.0      Alpha         ROT_MODEL_EASYCOMM3
   301  XQ2FOD                 Fodtrack                20200107.0      Stable        ROT_MODEL_FODTRACK
   401  Idiom Press            Rotor-EZ                20100214.0      Beta          ROT_MODEL_ROTOREZ
   402  Idiom Press            RotorCard               20100214.0      Untested      ROT_MODEL_ROTORCARD
   403  Hy-Gain                DCU-1/DCU-1X            20100823.0      Stable        ROT_MODEL_DCU
   404  DF9GR                  ERC                     20100823.2      Alpha         ROT_MODEL_ERC
   405  Green Heron            RT-21                   20140914.0      Alpha         ROT_MODEL_RT21
   501  SARtek                 SARtek-1                20061007.0      Untested      ROT_MODEL_SARTEK1
   601  Yaesu                  GS-232A                 20201203.0      Beta          ROT_MODEL_GS232A
   602  Various                GS-232 Generic          20200424.0      Beta          ROT_MODEL_GS232_GENERIC
   603  Yaesu                  GS-232B                 20201203.0      Stable        ROT_MODEL_GS232B
   604  F1TE                   GS232/F1TE Tracker      20200424.0      Beta          ROT_MODEL_F1TETRACKER
   605  Yaesu/Kenpro           GS-23                   20201203.0      Stable        ROT_MODEL_GS23
   606  Yaesu/Kenpro           GS-232                  20201203.0      Stable        ROT_MODEL_GS232
   607  AMSAT                  LVB Tracker             20200424.0      Alpha         ROT_MODEL_LVB
   608  FoxDelta               GS232/ST2               20200424.0      Alpha         ROT_MODEL_ST2
   609  Yaesu                  GS-232A azimuth         20201203.0      Beta          ROT_MODEL_GS232A_AZ
   610  Yaesu                  GS-232A elevation       20201203.0      Beta          ROT_MODEL_GS232A_EL
   611  Yaesu                  GS-232B azimuth         20201203.0      Stable        ROT_MODEL_GS232B_AZ
   612  Yaesu                  GS-232B elevation       20201203.0      Stable        ROT_MODEL_GS232B_EL
   701  WA6UFQ                 PcRotor                 20081013.0      Untested      ROT_MODEL_PCROTOR
   801  Heathkit               HD 1780 Intellirotor    20200112.0      Beta          ROT_MODEL_HD1780
   901  SPID                   Rot2Prog                20191208.0      Stable        ROT_MODEL_SPID_ROT2PROG
   902  SPID                   Rot1Prog                20191208.0      Stable        ROT_MODEL_SPID_ROT1PROG
   903  SPID                   MD-01/02 (ROT2 mode)    20191208.0      Stable        ROT_MODEL_SPID_MD01_ROT2PROG
  1001  M2                     RC2800                  20210129        Stable        ROT_MODEL_RC2800
  1002  M2                     RC2800_EARLY_AZ         20201130        Stable        ROT_MODEL_RC2800_EARLY_AZ
  1003  M2                     RC2800_EARLY_AZEL       20201130        Stable        ROT_MODEL_RC2800_EARLY_AZEL
  1101  EA4TX                  ARS RCI AZ&EL           20200112.0      Beta          ROT_MODEL_RCI_AZEL
  1102  EA4TX                  ARS RCI AZ              20200112.0      Beta          ROT_MODEL_RCI_AZ
  1201  AMSAT                  IF-100                  20110531.0      Untested      ROT_MODEL_IF100
  1301  LA7LKA                 ts7400                  20200113.0      Beta          ROT_MODEL_TS7400
  1401  Celestron              NexStar                 20110821.0      Untested      ROT_MODEL_NEXSTAR
  1501  DG9OAA                 Ether6 (via ethernet)   20201203.0      Beta          ROT_MODEL_ETHER6
  1601  CNCTRK                 CNCTRK                  20191220.0      Untested      ROT_MODEL_CNCTRK
  1701  Prosistel              D azimuth               20201215.0      Stable        ROT_MODEL_PROSISTEL_D_AZ
  1702  Prosistel              D elevation             20201215.0      Stable        ROT_MODEL_PROSISTEL_D_EL
  1703  Prosistel              Combi-Track az+el       20201215.0      Stable        ROT_MODEL_PROSISTEL_COMBI_TRACK
  1801  Meade                  LX200/Autostar          20200610.0      Stable        ROT_MODEL_MEADE
  1901  iOptron                iOptron                 20191209.0      Alpha         ROT_MODEL_IOPTRON
  2101  SatEL                  SatEL                   20210123.0      Alpha         ROT_MODEL_SATEL
```

Models marked with "Untested" means that the backend author only wrote the
code based on available documentation but did not have access to the actual
rotator.

Models marked with "Alpha" means that work is in progress and more support is
likely to be added to the backend.

Models marked "Beta" are generally perfectly usable in most applications but
the developer is looking for more testing before declaring it stable.

Models marked as "Stable" are generally feature complete and will only receive
minimal updates.
