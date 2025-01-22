# Supported Amplifiers

If you would like to see your favorite amplifier supported, please feel free
to contact us through the [hamlib-developer
mailing-list](hamlib-developer@lists.sourceforge.net).

## Amplifier list from ampctl by release

### 4.6

```
 Amp #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20200112.0      Stable        AMP_MODEL_DUMMY
     2  Hamlib                 NET ampctl              20200112.0      Stable        AMP_MODEL_NETAMPCTL
   201  Elecraft               KPA1500                 20220710.0      Beta          AMP_MODEL_ELECRAFT_KPA1500
   301  Gemini                 DX1200/HF-1K            20230318.0      Stable        AMP_MODEL_GEMINI_DX1200
   401  Expert                 1.3K-FA/1.5K-FA/2K-FA   20240709.0      Beta          AMP_MODEL_EXPERT_FA
```

### 4.5

```
 Amp #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20200112.0      Stable        AMP_MODEL_DUMMY
     2  Hamlib                 NET ampctl              20200112.0      Stable        AMP_MODEL_NETAMPCTL
   201  Elecraft               KPA1500                 20220710.0      Alpha         AMP_MODEL_ELECRAFT_KPA1500
   301  Gemini                 DX1200/HF-1K            20220710.0      Alpha         AMP_MODEL_GEMINI_DX1200
```

### 4.3

```
 Amp #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20200112.0      Stable        AMP_MODEL_DUMMY
     2  Hamlib                 NET ampctl              20200112.0      Stable        AMP_MODEL_NETAMPCTL
   201  Elecraft               KPA1500                 20200112.0      Alpha         AMP_MODEL_ELECRAFT_KPA1500
```

### 4.2

```
 Amp #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20200112.0      Stable        AMP_MODEL_DUMMY
     2  Hamlib                 NET ampctl              20200112.0      Stable        AMP_MODEL_NETAMPCTL
   201  Elecraft               KPA1500                 20200112.0      Alpha         AMP_MODEL_ELECRAFT_KPA1500
```

### 4.1

```
 Amp #  Mfg                    Model                   Version         Status        Macro
     1  Hamlib                 Dummy                   20200112.0      Stable        AMP_MODEL_DUMMY
     2  Hamlib                 NET ampctl              20200112.0      Stable        AMP_MODEL_NETAMPCTL
   201  Elecraft               KPA1500                 20200112.0      Alpha         AMP_MODEL_ELECRAFT_KPA1500
```

Models marked with "Untested" means that the backend author only wrote the
code based on available documentation but did not have access to the actual
amplifier.

Models marked with "Alpha" means that work is in progress and more support is
likely to be added to the backend.

Models marked "Beta" are generally perfectly usable in most applications but
the developer is looking for more testing before declaring it stable.

Models marked as "Stable" are generally known to work with WSJT-X, JTDX, gpredict, RigPi, and PiWeb.
