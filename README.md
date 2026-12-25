# Espresso Audio Player
ESP32 based audio player with different display and DAC options running ESPHome firmware with Sendspin support

## Thanks
The modular sendspin firmware is based on the [Esparagus](https://github.com/sonocotta/esparagus-media-center) and [ESP32 Audio Dock](https://github.com/sonocotta/esp32-audio-dock) devices from sonocotta.

The UI of the color display is based on the [SendspinZero](https://github.com/RealDeco/SendspinZero) from Realdeco.

The 3d printed case is based on the [Squeezeboxen Case V2](https://www.printables.com/model/1039577-squeezeboxen-case-v2) from Alidaf.

## Espresso One

![Espresso One logo](images/espresso-one/320x170/splash.png)

### 3D print files

| Part                        | Source                                                                               |
| --------------------------- | -------------------------------------------------------------------------------------|
| Case                        | [Link](https://www.printables.com/model/1949012-espresso-one-audio-player-case)      |
| Encoder Knob 1 (parametric) | [Link](https://knobforge.org/?s=spiral&mk=none&d=30&h=15&sd=5.9&hd=14&rs=1&fc=2&n=24)|
| Encoder Knob 2              | [Link](https://makerworld.com/de/models/1797438-rotary-encoder-knob)                 |
| Encoder Knob 3              | [Link](https://www.printables.com/model/843395-large-encoder-knob)                   |

### Shopping list

#### ESP32-S3
| Part            | Source                                                       |
| --------------- | ------------------------------------------------------------ |
| ESP32-S3 Module | [Link](https://de.aliexpress.com/item/1005010733300926.html) |
| Expansion Board | [Link](https://de.aliexpress.com/item/1005008957932920.html) |  

#### DAC
| Part                | Source                                                       |
| ------------------- | ------------------------------------------------------------ |
| Option 1: PCM5102A  | [Link](https://de.aliexpress.com/item/1005005925091523.html) |  
| Option 2: ES9018K2M | [Link](https://de.aliexpress.com/item/33006265083.html)      |

#### Display
| Part                     | Source                                                       |
| ------------------------ | ------------------------------------------------------------ |
| Option 1: ST7789 (Color) | [Link](https://de.aliexpress.com/item/1005007098895718.html) |  
| Option 2: SSD1322 (OLED) | [Link](https://de.aliexpress.com/item/1005011661045389.html) |

#### Encoder
| Part                   | Source                                                                                                                  |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Option 1: EC11 encoder | [Link](https://amzn.eu/d/05QnKnXQ)                                                                                      |
| Option 2: Adafruit ANO | [Link](https://www.berrybase.de/adafruit-ano-rotary-encoder-breakout-gpio-anschluss-5-taster-2-encoder-2-com-pins-3-5v) |

#### Power socket
| Part         | Source                             |
| ------------ | ---------------------------------- |
| USB-C socket | [Link](https://amzn.eu/d/00QkxuV9) |  

### Wiring

See pin substitutions in [espresso-one.yaml](firmware/esphome/espresso-one.yaml)

#### DAC
| Function      | Pin    |
| ------------- | ------ |
| i2s_lrclk_pin | GPIO13 |
| i2s_bclk_pin  | GPIO11 |
| i2s_dout_pin  | GPIO12 |

#### Display (all) 
| Function          | Pin   |
| ----------------- | ----- |
| spi_clk_pin       | GPIO4 |  
| spi_mosi_pin      | GPIO5 |
| display_cs_pin    | GPIO8 |
| display_dc_pin    | GPIO6 | 
| display_reset_pin | GPIO7 | 

#### Display (color display)
| Function              | Pin   |
| --------------------- | ----- |
| display_backlight_pin | GPIO9 |  

#### Rotary Encoder (EC11 or Adafruit ANO)
| Function       | Pin    |
| -------------- | ------ |
| rotary_pin_a   | GPIO1  |
| rotary_pin_b   | GPIO2  |
| rotary_btn_pin | GPIO42 |

#### Buttons (Adafruit ANO)
| Function    | Pin    |
| ----------- | ------ |
| button_sw_2 | GPIO41 |  
| button_sw_3 | GPIO40 |
| button_sw_4 | GPIO39 |
| button_sw_5 | GPIO38 |

### Pictures

#### ES9018K2M DAC + Color Display + EC11 Encoder

<img width="4080" height="3072" alt="PXL_20261209_161300938" src="https://github.com/user-attachments/assets/c3bd693d-0157-4a23-adda-1d1de00ebbc5" />

<img width="4080" height="3072" alt="PXL_20261209_161659835" src="https://github.com/user-attachments/assets/6425d8ef-98da-4f09-828e-89d09a8531ac" />

<img width="3072" height="4080" alt="PXL_20261127_190501144" src="https://github.com/user-attachments/assets/bcbac3e0-a1f6-4437-bade-71c164cf1320" />


#### PCM5102A DAC + Color Display + Adafruit ANO

<img width="4080" height="3072" alt="PXL_20261209_162136995" src="https://github.com/user-attachments/assets/1dab7f7b-5699-48d3-9124-066f1b5ae03e" />

<img width="4080" height="3072" alt="PXL_20261209_162032561" src="https://github.com/user-attachments/assets/1a3485f2-ae1c-4ebe-930c-0297a102de87" />

<img width="3072" height="4080" alt="PXL_20261119_160845765" src="https://github.com/user-attachments/assets/669f7f71-92af-4f6d-9936-ae81b2abcde7" />

<img width="3072" height="4080" alt="PXL_20261119_160854268" src="https://github.com/user-attachments/assets/60727918-d2e3-413e-a8ee-813b8768e680" />

<img width="4080" height="3072" alt="PXL_20261119_160959135" src="https://github.com/user-attachments/assets/da7be28f-0a2a-4c26-9e59-d30232962f7c" />

<img width="4080" height="3072" alt="PXL_20261119_161028957" src="https://github.com/user-attachments/assets/fc2fc7bf-4daf-4fe1-a61c-59a6b040fbaa" />


#### PCM5102A DAC + OLED Display + EC11 Encoder

<img width="4080" height="3072" alt="PXL_20261209_162513802" src="https://github.com/user-attachments/assets/72e9b456-55d0-4684-b46c-e0ea6de906ec" />

<img width="4080" height="3072" alt="PXL_20261124_113208554" src="https://github.com/user-attachments/assets/3f155e83-91cb-4b3a-9d0d-1dd051607716" />


