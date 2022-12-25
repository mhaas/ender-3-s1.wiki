When running Klipper without a display, the following GPIOs may be available:

* PB13 - Buzzer - unverified


Trace: 
DWIN_LCD_PROUI and  is defined in MRiscoC config.

USE_STOCK_DWIN_SET

Similar to DWIN_CREALITY_LCD probably.

Need to understand which section applies: https://github.com/mriscoc/Ender3V2S1/blob/72b609366965ba83826b6124878193de20c3d664/Marlin/src/pins/stm32f1/pins_CREALITY_V4.h#L164

When using the CRTouch instead of the Z endstop, the folloeing may be available:

* PA15 - unverified. Source: https://github.com/mriscoc/Ender3V2S1/blob/72b609366965ba83826b6124878193de20c3d664/Marlin/src/pins/stm32f1/pins_CREALITY_V24S1_301.h#L56