- **Release 2.1.0:** Note: This release still uses the state in the macroeditor to determine the Source [Src] and Destination [Dst] as Flash/SDCard. If the C# App file operations such as Rename. Copy, Delete do not behave as expected open the Macro Editor on the macropad: [Cfg] [Opt] Pad [o] then in the Editor [Nxt] and press either [Src] or [Dst]. Pressing the Pad [o] will now set the C# file operations behaviour. For example if it is Src-Dst Brown-Brown Copy will be from SDCard to SDCard, Brown-White SDCard to Flash. This overrides the A-D state in the C# App and the macropad as the file operation functions were originally written to use the Macro Editor Src and Dst states. It will be changed in a later release. Section L in the manual is as shown below - note that the Src-Dst SDCard-Flash is selected on the two binary digits ab - 00 both flash 11 both sdcard, 01 flash > sdcard 10 sdcard > flash
```
(L) Layout, Layer, and storage changes (1) starcodes *ad*, *ae*, and *lx* (2) serial <*ad* > <*ae* > <*lx* >
    *ad*xs with x = a,b,c,d (change layers A-D) s = s,f (change SDCard or Flash)
    *ad* toggle SDCard <-> Flash
    *ad*d switch to layer D
    *ae* Macroeditor Source-Destination: 00 both flash 01 Src=flash Dst=sdcard 10 Src=sdcard Dst=flash 11 both sdcard
    *ae* with no number = increment Macroeditor Source-Destination by one 0-3 decimal = 00-11 binary
    *ae*n n = 0-3 = 00-11 - set Macroeditor Source-Destination to Flash or SDCard for macro/file copy, rename, remove etc
    *sd*bs switch to layer B on Flash
    *lx*lxs l = 1-4 (change Layout 1-4) x = a,b,c,d (change layers A-D) s = s,f (change SDCard or Flash)
    *lx*3 change to Layout 3 (S keys)
    *lx*1bf change to Layout 1 (M keys), Layer B, and Flash    
    *lx*s *lx*m *lx*n *lx*o *lx*k switch directly to the Pads s k m n o in Layout 2
```
If the SDCard has the *Windows System Volume Information* folder rename it to sys then type in /sys/ in the SDCard filter box in the Config tab, press [Files], and delete the files inside the sys folder such as /sys/WPSettings.dat - select the full path+filename to delete the file. Then use //sys to delete the empty sys folder. Note that instead of selecting a filename to delete, you can type its name in the textbox, and then select the typed name, and right-click that to delete the file.

- **Macropad Tray-icon right-click:** When the macropad is minimized a right-click on the icon now either runs a macro-sequence specified in the filename inside a file named trayR, from either the SDCard or Flash memory (based on A-D brown/white), or it hides/unhides the desktop icons using direct winsys calls. trayRfiles.zip has an example on how to use the tray-icon right-click to run a macro. Toggle between the two options with the Config tab checkbox Tray Icon Right Click. The Media options in the Select tab has been activated. *The macropad will now open the current comport automatically if the Autostart checkbox in the Comms tab is checked. If the Minimize checkbox is checked it will start minimised.*<br>
<img height="140" alt="TrayIcon" src="https://github.com/user-attachments/assets/ec1cf1a2-7383-4097-8fec-4602de854970" /> 
<img height="140" alt="ConfigTab1" src="https://github.com/user-attachments/assets/f6122a17-044b-47d3-8dcb-5c769608d915" />
<img height="140" alt="minimize-autostart" src="https://github.com/user-attachments/assets/e4a35a7a-8b1b-483c-a5be-4a241193abb6" />
<img height="140" alt="Select1" src="https://github.com/user-attachments/assets/328fcf7a-5a06-463a-9da2-aecdd8120583" /><br>

[**trayRfiles.zip**](https://github.com/user-attachments/files/36661301/trayRfiles.zip) [**Serial2Pico81-NET10.zip**](https://github.com/user-attachments/files/36763585/Serial2Pico81-NET10.zip) [**Pico2A4LCD-TrayIconRightClick.zip**](https://github.com/user-attachments/files/36760867/Pico2A4LCD-TrayIconRightClick.zip) [**VolumeMacroPad-Pico2-35IPS-339-TrayIconRightClick.zip**](https://github.com/user-attachments/files/36760869/VolumeMacroPad-Pico2-35IPS-339-TrayIconRightClick.zip) <br>

- **Pico Macropad with PT2313 support is completed:** The new version of the C# App - see the three screendumps below (Win10 and Win11) - and the Waveshare capacitive touch LCD1 macropad code and firmware are attached below. The three Fritzing diagrams below show three of the possible connection options between the LCDMacropad and the PT2313 via the Qwiic connector. It either use the [**Adafruit QT 3V to 5V Level Booster Breakout**](https://www.adafruit.com/product/5649) to interface and supply 5v power, or the PT2313's own 9 volt PSU and interface the I2C SDA and SCL control lines, or you can connect the macropad directly to the PT2313 provided the I2C pull-up resistors are only to the 3v3 line on the macropad side. If the \*pt\*v1 option is used then the macropad's media-keys will control the PT2313 Volume Bass Treble and Mute settings. [**Pico2A4LCDLarge-PT2313.zip**](https://github.com/user-attachments/files/36586372/Pico2A4LCDLarge-PT2313.zip) [**VolumeMacroPad-Pico2-35IPS-339-Large.zip**](https://github.com/user-attachments/files/36591115/VolumeMacroPad-Pico2-35IPS-339-Large.zip) [**Serial2Pico80-NET10.zip**](https://github.com/user-attachments/files/36606113/Serial2Pico80-NET10.zip)<br>
<img height="180" alt="preamp1" src="https://github.com/user-attachments/assets/022b5b9e-716e-42b4-bc7a-d3f9a8451340" />
<img height="180" alt="preamp2" src="https://github.com/user-attachments/assets/9718d3ab-f3e1-4ce6-9597-bc90d6c6094b" />
<img height="180" alt="preamp3" src="https://github.com/user-attachments/assets/13142843-71e2-4454-82ea-578eab6194d2" /><br>
<img height="100" alt="connect3" src="https://github.com/user-attachments/assets/0c59e61d-cc6c-406d-a9bc-6352f1573b3a" />
<img height="100" alt="connect2" src="https://github.com/user-attachments/assets/83838b5d-de4d-47ea-b4f7-6dba86b0f3ed" />
<img height="100" alt="connect1" src="https://github.com/user-attachments/assets/40043e6f-c600-446d-8759-621a62e2362a" />
<img height="100" alt="connect4" src="https://github.com/user-attachments/assets/83038348-d098-4753-bb3f-86542b9600fb" />
<img height="100" alt="Mediakeys" src="https://github.com/user-attachments/assets/7505b9c4-7a90-4ddf-9d6a-f6be11c368c5" />

- ** Pico-Zero RP2350 DAC** The standalone RP2350-Zero DAC is as shown below with the firmware, build files and case.<br>
[**PicoZero-RP2350-DAC.zip**](https://github.com/user-attachments/files/36088097/PicoZero-RP2350-DAC.zip)<br>
<img height="150" alt="c1" src="https://github.com/user-attachments/assets/1cec05b1-7e37-423c-be2a-1286fbda83c6" />
<img height="150" alt="c2" src="https://github.com/user-attachments/assets/f650976a-fb28-493f-8843-666a0480f64b" />

- ** Combined RP2040 Zero + PCM5102A 24bit 96kHz USB-DAC and PT2313 preamplifier**
Building details as below:
```
PC5102A   Pico1/2    PicoZero
------------------------------
DIN 	  GPIO18     GPIO29        
LCRCK 	  GPIO20     GPIO26     
BCLK 	  GPIO21     GPIO27     
MCLK 	  GPIO22     GPIO28 This is SCLK on the DAC
                     Can combine all LED functions in PicoZero WS2812B GPIO16 LED
LED6 6    GPIO6      GPIO6  Green 48kHz 44.1kHz  use 10k resistor 
LED7 7    GPIO7      GPIO7  Red   96kHz 44.1kHz  use 4k7 resistor   
PICOLED   GPIO25     GPIO8  i2s data active - User LED 

VIN       VSYS/VBUS  5V (Note PCM5102A using ME6211 LDO is functional with 3V3 to VIN)
GND       GND        GND
```
Build files: [**PicoZeroBuildFiles.zip**](https://github.com/user-attachments/files/35933825/PicoZeroBuildFiles.zip) [**AudioPT2313Rotary4.zip**](https://github.com/user-attachments/files/36172547/AudioPT2313Rotary4.zip)<br>
Case files: [**PicoZeroCase.zip**](https://github.com/user-attachments/files/35923316/PicoZeroCase.zip)<br>

This is the next I2C extension for the [**Pico Macropad**](https://github.com/TobiasVanDyk/PicoTouchMacroPad) using both PT2314 and PT2313 modules but then without the Nano MCU controller. It is available as two versions: with the PicoZero + PCM5102A DAC, and with just the PT231x pre-amplifier. The macropad's media-control page already has Volume, Bass, and Treble Up-Down controls, and one or more, rotary encoders can also be assigned to them, with touch-buttons for loudness on/off and the other PT2313/4 settings. The PT2313 is 9 volt powered and has only three connections to the macropad - SDA, SCL and GND. No 3v to 5v translate module is required as the only i2c pullups are on the macropad to 3v3. The old Wire0 only PT2313 library is used and will be adapted later for the other i2c bus if required. The PT2313 module is turned out to be very easy to control and configure.

For the standalone PT2313 box, note that the original design was improved by fixing the 9 volt supply to PT2313 pin 2 by removing the 5v pin from the Nano, soldering a wire to it that supplies 5v to the LCD and the rotary encoder, and connecting the old 5v bus to the 9v supply. Refer to the last photo below. This fix does not need any PCB trace modifications - just a re-routing of the 9v and 5v supply lines.<br><br>
<img height="120" alt="d1" src="https://github.com/user-attachments/assets/3cff7c68-c7ef-4a44-9601-49075a3991a4" />
<img height="120" alt="d2" src="https://github.com/user-attachments/assets/71acd4b9-38fe-420f-a247-79038b720e2e" />
<img height="120" alt="d3" src="https://github.com/user-attachments/assets/d1b4918c-ffff-4f0e-b9c3-837d200abedd" />
<img height="120" alt="Fixed" src="https://github.com/user-attachments/assets/350af0bd-b841-44ec-b067-9cb958363bc0" />

- **Waveshare RP2350 Zero A4 stepping** are available at the local [**PiShop**](https://www.pishop.co.za/store/waveshare-rp2350-zero-mini-development-board-no-headers)<br>
<img height="400" alt="RP2350-A4-PiShop" src="https://github.com/user-attachments/assets/c78be328-8d17-4f03-82b7-a6b91492e3bb" />

- **Combined RP2040 Zero + PCM5102A 24bit 96kHz USB-DAC and PT2313 pre-amplifier** This will be the next I2C module for the Touch-Macropad and is as [**discussed here**](https://github.com/TobiasVanDyk/TobiasVanDyk/wiki/PT2313-pre%E2%80%90amplifier) with the build files and case. It will be as two versions: with the PicoZero + PCM5102A DAC, and with just the PT231x pre-amplifier. The macropad's media-control page already has Volume, Bass, and Treble Up-Down controls, and one or more, rotary encoders can also be assigned to them, with touch-buttons for loudness on/off and the other PT2313/4 settings.

- **Perfect right-click menu Microsoft!** I am now ready to use Windows 11 all-day-every-day-and-night. On the left is the new Windows 11 right-click-sendto-menu and on the right my existing Windows 10 right-click-sendto-menu which explains why a missing send-to in Windows 11 top-level right-click, was a deal-breaker for me.
<img height="220" alt="Perfect-Microsoft" src="https://github.com/user-attachments/assets/4301fcc5-0956-40ab-93b3-d570639fa7ae" />
<img height="220" height="1440" alt="Win10-SendTo" src="https://github.com/user-attachments/assets/41f62d29-a189-44a3-acdf-3ae58aeee4a4" />


- **Serial2Pico update** Comms tab combobox [Send List] now has list of file-upload options 
[**Serial2Pico79-NET10.zip**](https://github.com/user-attachments/files/34570500/Serial2Pico79-NET10.zip)<br>

- **Configurable Sensor values from HWInfo** The macropad shows a custom sensor display configured from the Control tab, with 1-4 sensor items using [**HWINFO**](https://www.hwinfo.com/) gadget registry index numbers 0 to 9. For example 0213 could display the CPU temperature and fan speed and the System temperature and fan speed, and 01 would only display the two temperatures. Can also adjust the sensor update time from 1 to 99 seconds, and change the colour from the Colours tab. Use the button "Sensors" on the Control tab or the label "Sensors" at the bottom of the Config tab, to start 10 second updates of for example PSU voltages, GPU/CPU/System temperature and fan speed display on the macropad. Adjust HWInfo gadget indexes and labels, for choosing the four sensors to display on the macropad status line. The PC App does not need nor use, the HWINFO.TXT file which is used by the power-shell script. Sensor colour changes are configured with \*co\*n with n=5, or \*co\*5c with c=0-F colours or \*co\*5RGB, or selected from the Colours tab. The power-shell script can also be re-written to use the registry string directly without saving it to a file - the older textfile script versions are attached here in the HWINFO.zip file. Use the PC App function below to configure the power-shell script string to send to the macropad:
[**Serial2Pico79-NET10.zip**](https://github.com/user-attachments/files/34329095/Serial2Pico79-NET10.zip) 
[**CTouch.zip**](https://github.com/user-attachments/files/34329087/CTouch.zip)
[**RTouch.zip**](https://github.com/user-attachments/files/34329096/RTouch.zip)
[**HWINFO.zip**](https://github.com/user-attachments/files/34241246/HWINFO.zip)<br>
<img height="140" alt="sensors1" src="https://github.com/user-attachments/assets/432c6b9e-f930-49f3-8727-651d642f964b" />
<img height="140" alt="sensors2" src="https://github.com/user-attachments/assets/8016d78c-305e-4c50-8c1c-b6446e3efdc9" />
<img height="140" alt="sensors3" src="https://github.com/user-attachments/assets/c90fd3be-999b-46ed-9380-43bb9fddd582" />
<img height="140" alt="sensors5" src="https://github.com/user-attachments/assets/809fa2bd-85af-43d7-bdf0-3bb56296047a" /><br>

```
        private void Sensor2Macropad()
        {
            if (!SensorData) return;
            string formattedValue, raw, display, label, label1st = "";

            try
            {
                using (RegistryKey key = Registry.CurrentUser.OpenSubKey(@"SOFTWARE\HWiNFO64\VSB"))
                {
                    if (key == null) return; // Disabled by Sensor button

                    string ReadReg(string name) { return key.GetValue(name)?.ToString() ?? ""; } // Read sensor entries

                    string BuildSensor(int number)  // Build macropad sensor string two sensors at a time
                    {
                        label = ReadReg("Label" + number);
                        raw = ReadReg("ValueRaw" + number);
                        display = ReadReg("Value" + number);

                        if (string.IsNullOrWhiteSpace(label) || string.IsNullOrWhiteSpace(raw)) return "";

                        label = label.Trim();
                        if (label.Length > 8) label = label.Substring(0, 8); // Limit label to 8 characters
                        if (label1st == label) label = "";                   // If sensors same label only display once

                        string units = "";                                   // Determine units from HWiNFO Value

                        if (display.Contains("°C")) units = "C";
                        else if (display.Contains("RPM", StringComparison.OrdinalIgnoreCase)) units = "rpm";
                        else if (display.Contains("%")) units = "%";
                        else if (display.Contains("V")) units = "V";

                        if (!decimal.TryParse(raw.Trim(), NumberStyles.Float, CultureInfo.InvariantCulture, out decimal value)) return ""; // Parse numerical value

                        switch (units) // Format according to sensor type
                        {
                            case "C":
                                formattedValue = value.ToString("0", CultureInfo.InvariantCulture);
                                break;
                            case "rpm":
                                formattedValue = value.ToString("0", CultureInfo.InvariantCulture).PadLeft(4);
                                break;
                            case "V":
                                formattedValue = value.ToString("0.000", CultureInfo.InvariantCulture);
                                break;
                            case "%":
                                formattedValue = value.ToString("0", CultureInfo.InvariantCulture);
                                break;
                            default:
                                formattedValue = value.ToString(CultureInfo.InvariantCulture);
                                break;
                        }

                        return " " + label + " " + formattedValue + " " + units; // return " " + label.PadRight(8) + " " + formattedValue + " " + units;
                    }

                    string s1 = "", s2 = "", s3 = "", s4 = "";

                    for (int i = 0; i < SensorList.Length; i++)
                    {
                        string sensor = BuildSensor(SensorList[i] - '0');

                        switch (i)
                        {
                            case 0: s1 = sensor; label1st = label; break;
                            case 1: s2 = sensor; label1st = label; break;
                            case 2: s3 = sensor; label1st = label; break;
                            case 3: s4 = sensor; break;
                        }
                    }

                    SendToPico("<S0" + s1 + s2 + " " + s3 + s4 + ">");  // Send to Pico as complete string
                    lblSensor.Text = s1 + s2 + " " + s3 + s4;
                }
            }
            catch (Exception)
            {
                statusTimer1.Text = "Sensors readings not valid";
            }
        }
```

- **Support for I2S 24kHz sampling rates** Arduino Pico 6.3.2 as used above, includes the 24kHz sampling rate used by the ES8311 in the CTouch macropad.

- **Touch Macropad with three Pads** Pad replacement for previous 5 Pads - access to previous nKeys Show mode and Mouse mode via Symbols mode Pads [n] and [m]. Access the KeyBrd Editor from [Cfg][Opt][o] in the macropad and press [K] in the PC App Serial2Pico78 Layout L2. New CTouchMacropad and RTouchLCD source and build code below.  
[**Serial2Pico79-NET10.zip**](https://github.com/user-attachments/files/33670278/Serial2Pico79-NET10.zip)
[**CTouchLCD.zip**](https://github.com/user-attachments/files/33873679/CTouchLCD.zip)
[**RTouchLCD.zip**](https://github.com/user-attachments/files/33873683/RTouchLCD.zip)

<img height="280" alt="3pads6" src="https://github.com/user-attachments/assets/3fa66b38-4030-4aaa-b67b-d321af461d89" />
<img height="280" alt="3pads5" src="https://github.com/user-attachments/assets/a06d7758-4f7d-4dbb-a989-35a89fb94d24" /><br>
<img height="305" alt="3pads4" src="https://github.com/user-attachments/assets/1634146a-52ad-4c78-b52c-5f03b3d90bc1" />
<img height="305" alt="3pads3" src="https://github.com/user-attachments/assets/74806829-7d64-4026-9eff-ba701a41123b" /><br>
<img height="300" alt="3pads1" src="https://github.com/user-attachments/assets/ec7fc416-1fd3-4aeb-b4c3-d1191ded56a2" />
<img height="300" alt="3pads2" src="https://github.com/user-attachments/assets/86a141a5-9753-49e8-8e8f-4396189c0322" /><br>

- **Touch Macropad with three custom label options** Added a third custom label option = 2, where custom labels are displayed for the nKeys but the file used is the nChar+numbers file i.e. the same file as when the custom labels are turned off with option 0. Use \*0L\*0,1,2 or \*0l\*0,1,2 for the three labels options. Note that using the toggle option \*0L\* will set 0 to 1 only, and set 1 or 2 to 0. Set max label pages with *0L*nn nn =01-84 - on 1st start = 0 which gives only one custom labels page - use \*0L\*12 to set to the 12 pages recommended value.     
[**CTouch-5Pads.zip**](https://github.com/user-attachments/files/33391062/CTouch-5Pads.zip)

- **Touch Macropad and PC App** The C# PC App and the macropad has had further additions - nKeys has custom labels per nKey character, custom max pages per nKey character and custom colour per nKey character - refer to (Ah) and (Ai) in the manual. After changing the colours for nKeys, KeyFont, OSIndicator, CNSLock etc. press [Save to Colour Array] and then press [Cfg][Sav] to save only the newly changed colours. Pressing [Save All Colours] will save all 16 colours displayed which is not always wanted. When adding the background as black, make sure all three RGB numbers are 0. The new colours are shown in the second picture below, note that the Operating system indicator use slot 2+8=10, not the normal slot 2 used by the KeyFont colour. Each nKey symbol (a-z,A-Z,0-9), can have a different colour page if it is programmed as a key sequence.<br>
<img height="300" alt="colours1" src="https://github.com/user-attachments/assets/074948c6-bb65-4e47-b2e5-d9f3212ee743" />
<img height="300" alt="colours2" src="https://github.com/user-attachments/assets/88b7efde-1474-46b4-b985-b95a01ff0cbe" /><br>
<img height="300" height="895" alt="col2" src="https://github.com/user-attachments/assets/d71499ad-1161-47c5-9cb5-1d500fc0e8d2" />
<img height="300" height="900" alt="col3" src="https://github.com/user-attachments/assets/44a9bfad-3c30-43f0-af54-e1d44c9d4740" /><br>

```
New changes: 
1. Expanded nKeys options: Now custom labels for each nKey key - label file (files lbln or LblN with n,N = nKey character - each file has 144 
   zero-terminated labels) for each of the 62 nKey characters with 144 labels (12 pages each with 12 nKeys), can also set nChar maximum number 
   of pages 1-83 also per nKey character, select nKeys Colour for each nKey character, and select for each nKey the n01-n99 or n001-n99 mode. 
   See (Ah) and (Ai) in manual. The nKeys previous starcodes now only change options for the current nKey for example *0p*83 will set the 
   current nKey maximum pages to 83. Because all the options are saved as files (nKeyArr, nColour, lblX X=nChar), it is easy to copy or 
   rename all the files mentioned, from a pool of files kept on the SDCard or Flash, for instant action and colour changes. Instructions and
   files required, for using the lblx label files are included in the file nKeysLabelTool.zip - to summarize the nKeys with custom labels 
   on will use a filename = custom label, and with custom labels off it will use the nKeysChar+Numbers file.
2. Additions to Twist S and X options - S now macropad pages M,S,T,nKeys and Symbols +/- s normal scroll +/- refer to manual section (Z)
3. Added colour change options: 
   *co*nc *co*n n=0-4 c=0-F Added colour change options for the CapNumSCroll-lock using *co* (Green/Orange) or *co*0 (Green/Cyan) or any
   colour using in Colours[n] with *c0*0n=0-F, or any other colour using *co*0HHH with HHHH = RGB565 value such as 6666 = darkgreen. Also
   colour options for background, and colour options for Operating System W L R and for the Key Font Color (can also use *fc* or 
   *fc*c=0-F). For example <*co*41> change key label to white and <*co*4> toggle key label between white and silver. Also colour change 
   option for nKeys *co*2 toggles between default darkcyan and brown-maroon. *co*20 will change nKeys to Black and white labels. 
   Use *co*nc n=0-4 c=0-F to set CapNumSCroll, Background, nKeys, OSColour, KeyFont, to a custom colour in Colour[c]
   Colours 0-F map to:
   Black,White,DCyan,Green,Cyan,Red,Blue,DGreen1,Black1,Silver,Maroon,Orange,SkyBlue2,Purple2,DGreen,Brown1      
   Change Colour Array with:
   *co*nnCCCC nn = colour number 1 - 16 in Colour array. CCCC is the colour value as four hex number 0-9A-F
   *co*000011112222....FFFF *co* + 16 four digit hex colour valuse for the 16 colours in Colour array.
   For example *co*0407FF will change the Colour[3]=White to Cyan. Then press [Cfg][Sav] to save Colour[] to Flash and then 
   *co*43 will change the Keys Font to Green. Reset Colour[3] to white with *co*04FFFF. To set the colour to any colour use 
   *co*407FF which will set the KeyFont to Cyan - it does not have to one of the 16 colours in the Colour array. In general:
   *co*nHHHH n = 0,2,3,4 HHHH = RGB565 as 0000-FFFF. After colour changes made save with [Cfg]->[Sav]. Colour[] is saved 
   to Flash as Colour file (32 bytes). To reset to default values use *co**.
4. Added LockedKeyPad option - to lock KeyPad use *lk* to toggle locked/unlocked - if locked use PC App or press reset button on Keypad    
```

[**CTouchLCD.zip**](https://github.com/user-attachments/files/33304477/CTouchLCD.zip)<br>
[**RTouchLCD.zip**](https://github.com/user-attachments/files/33304479/RTouchLCD.zip)<br>
[**Serial2Pico77-NET10-ColourTest.zip**](https://github.com/user-attachments/files/33285144/Serial2Pico77-NET10-ColourTest.zip)<br>

- **Seeed Xaio RP2350** This [**cute little thing delivered in a round pillbox**](https://www.seeedstudio.com/Seeed-XIAO-RP2350-p-5944.html) that I bought from [**Mantech**](https://www.mantech.co.za/ProductInfo.aspx?Item=ME107772) via [**Bobshop**](https://www.bobshop.co.za/xiao-rp2350-micropython-development-board-102010550/p/668733170) during September 2026 is the **stepping A3 RP2350**

- **ESP32 variants of the Waveshare RP2350 capacitive touch LCD** There are Waveshare 3.5" LCD ESP32-P4, ESP32-C5, and ESP32-S3 versions of the RP2350B LCD as used here. For example at [**P4**](https://www.waveshare.com/esp32-p4-wifi6-touch-lcd-3.5.htm?sku=33511) and at [**C5**](https://www.waveshare.com/esp32-c5-touch-lcd-3.5.htm). The P4 version is especially attractive as it does not need a GPIO-expander to handle all the onboard functions, and it includes an ESP32-C6 for wireless.<br>

- **HomeAssistant Support** The C# PC App and the macropad is being adapted for HA support - including direct Wi-Fi connected and also as a [**direct HA-connected-macropad**](https://www.youtube.com/watch?v=YV0DFPBQbWQ&t=296s). It is already possible to assign a macro-key to access and execute many HA functions via PowerShell commands such as the one below:
```
powershell -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -Command "$headers=@{Authorization='Bearer YOUR_TOKEN'}; $body='{\"entity_id\":\"switch.switch10_sonoff_100a25\"}'; Invoke-RestMethod -Uri 'http://192.168.1.xxx/api/services/switch/toggle' -Method Post -Headers $headers -Body $body -ContentType 'application/json'"
```

- **.NET10 version of Serial2Pico PC App** The .NET10 version of the PC App is attached below. It added the PMIC power-switch function for both the LCD and the devices on the i2c bus. If the PMIC is not present it toggles LCD Blank. When installed for the first time it will download the x64 version of the Microsoft .NET10 desktop installer - install it after the download has completed. The latest version of the capacitive touch LCDs and the Pico 1 and 2 resistive touch LCDs, are now in the repository. They include the new functions for the Function keys F1 - F24 + Shift, Control, Alt, Gui in any combination for nKeys = F option using \*fx\*0,1 or \*fx\* or \*fx\*s,c,a,g and the 27 additional Key options - total now 81 - Control + Keys A N O S P F T W R D H options added and the \*bl\*2 toggles backlight dimmed/not-dimmed. \*bl\*3 Toggles backlight full-on/full-off.<br>
[**Serial2Pico77-NET10.zip**](https://github.com/user-attachments/files/32385645/Serial2Pico77-NET10.zip)<br>

<img width="200" alt="p1" src="https://github.com/user-attachments/assets/0b168989-4388-4b24-929f-dcb15d85e953" />
<img width="200" alt="p2" src="https://github.com/user-attachments/assets/045961db-64b2-4e9b-b325-5c31b693a8fa" />
<img width="200" alt="p3" src="https://github.com/user-attachments/assets/d10d88a0-f119-40fa-9103-15dc9e29211e" />

- **Waveshare Cavity Speaker**
The smaller speaker (the left one in the photo below), supplied with the [**capacitive touch IPS LCD of choice**](https://www.waveshare.com/rp2350-touch-lcd-3.5.htm?sku=33894) has been replaced (the right one in the photo below), with a larger [**Waveshare 2030 Cavity Speaker Type B 8O 2W**](https://www.waveshare.com/product/displays/accessories/speakers/8ohm-2w-speaker-b.htm) with the same 2 pin PH1.25 connector as the supplied speaker. The result is *astounding sound from such a compact setup* - note below. As the addition of audio music, playing different frequencies, and musical notes, tones, and scales, with varying duration and volume, and also voice narration and audio recordings, has proved itself to be an incredibly useful function for a macropad, the resistive touch LCD discussed below, will be enhanced with the same audio capabilities. *Note: Acoustic Cavity refers to the built-in resonance chamber on the 2030 Type B that dramatically boosts bass and mid-range response in low-power applications.*<br>
[**NewAudioFunctionsCTouchLCD.zip**](https://github.com/user-attachments/files/30897934/VolumeMacroPad370.zip)<br><br>

<img height="200" alt="hifispeaker" src="https://github.com/user-attachments/assets/d7fedd2f-dacf-45ba-af45-29034e6ffd0a" /><br>


- **Waveshare RP2350 Plus**
A number of the [**Waveshare RP2350 Plus with steppping A4 16 MB**](https://www.waveshare.com/rp2350-plus.htm?sku=29761) have been obtained directly from Waveshare at a cost similar to what the Raspberry Pi Pico 2 with unknown stepping, are being sold for locally. As expected it is a direct replacement for the Pico 2 when used for the 3.5 inch resistive touch IPS LCD. The 16MB NOR Flash is made by Puya Semiconductor PY25Q128HA. The build and source code files are attached below:<br>
[**VolumeMacroPad339-RP2350Plus16MB.zip**](https://github.com/user-attachments/files/30831422/VolumeMacroPad339-RP2350Plus16MB.zip)<br><br>
<img height="200" alt="RP2350A4Plus1" src="https://github.com/user-attachments/assets/ae6ba965-6e15-4a2e-a8ee-7ac7d4024336" />
<img height="200" alt="RP2350A4Plus2" src="https://github.com/user-attachments/assets/b659299e-490c-431c-bc1a-062b1a28218c" />
<img height="200" alt="RP2350-Plus-details-inter" src="https://github.com/user-attachments/assets/16345bc2-536a-42fd-a6f5-b6bfa4af17e7" /><br>

- Example files and Build Files:<br>
[AppSwitchExample.zip](https://github.com/user-attachments/files/30659005/AppSwitchExample.zip)<br>
[Exercise1-files.zip](https://github.com/user-attachments/files/30659007/Exercise1-files.zip)<br>
[Exercise2-files.zip](https://github.com/user-attachments/files/30659009/Exercise2-files.zip)<br>
[macropadfiles.zip](https://github.com/user-attachments/files/30852764/macropadfiles.zip)<br>
[macropadfirmware.zip](https://github.com/user-attachments/files/30852765/macropadfirmware.zip)<br>
[nuke_universal.zip](https://github.com/user-attachments/files/30659414/nuke_universal.zip)<br>
[Files4Twist.zip](https://github.com/user-attachments/files/30660067/Files4Twist.zip)<br>
[SDCard-Labels.zip](https://github.com/user-attachments/files/30660077/SDCard-Labels.zip)<br>
[SDCard-MathSets.zip](https://github.com/user-attachments/files/30660081/SDCard-MathSets.zip)<br>
[Serial2Pico75.zip](https://github.com/user-attachments/files/30659542/Serial2Pico75.zip)<br>
[3DCase.zip](https://github.com/user-attachments/files/30659752/3DCase.zip)<br>

- **TFT_eSPI warning:** Fix for warning with TFT_eSPI library https://github.com/Bodmer/TFT_eSPI (current 21 July 2026 version) when compiled with the new arduino-Pico 6.0 https://github.com/earlephilhower/arduino-pico/ (Anthropic Claude):

Change the anonymous typedef struct { ... } setup_t; to a named struct:

```
// before
typedef struct
{
  String  version = TFT_ESPI_VERSION;
  ...
} setup_t;

// after
struct setup_t
{
  String  version = TFT_ESPI_VERSION;
  ...
};
```
That is, drop the typedef keyword and give the struct itself the name setup_t right after struct, then drop the trailing setup_t; after the closing brace. This is exactly the pattern  — and naming the struct directly resolves it cleanly with no behavior change.


- **ES8311 Codec:**
The ES8311 codec integrated in the Waveshare RP2350B FT6336 capacitive touch LCD, has been added to the starcode range of functions. For example to play the Virginia Madsen 1984 Dune movie narrated introduction use \*ac\*s/wav/dune.wav Both the Waveshare (modified) and Arduino-Pico i2s library-sets were incorporated, but further development will use the Arduino-Pico set. Google Gemini, Open-AI ChatGPT, Microsoft Co-Pilot and Anthropic Claude all contributed heavily in the integration. All required files are in the set of three zip files below - the Arduino-Pico version does not require any ES8311 library files.<br>
<img height="200" height="476" alt="image" src="https://github.com/user-attachments/assets/97f804fd-2388-4b74-895b-4f100e50bc0a" />
<img height="200" height="476" alt="es8311a" src="https://github.com/user-attachments/assets/04a1d57c-089a-4846-8069-6ad531e87040" /><br>
[RP2350BLCD-ES8311Waveshare.zip](https://github.com/user-attachments/files/30017215/RP2350BLCD-ES8311Waveshare.zip)<br>
[ES8311WaveshareModifiedLibrary.zip](https://github.com/user-attachments/files/30014725/ES8311WaveshareModifiedLibrary.zip)<br>
[Pico2A4LCD.zip](https://github.com/user-attachments/files/30049313/Pico2A4LCD.zip)<br>
<br>
- **Double Twist RGB Encoder Case:**
The 3D-case files and shims are attached below. Note where the Qwiic cable is inserted in the primary Twist (address 0x3F). The secondary Twist use address 0x3E - set with the HW jumper. A third Twist can be added with a software address of 0x3D. Use the shims to adjust for different knob height and depth dimensions.<br>
[**TwistDoubleCase.zip**](https://github.com/user-attachments/files/29434340/TwistDoubleCase.zip)
<img height="200" alt="twist2xA1" src="https://github.com/user-attachments/assets/76bffb9b-c18e-4dec-811e-75fc7ae90e42" />
<img height="200" alt="twist2xA2" src="https://github.com/user-attachments/assets/6b50e610-ae28-4c07-92bb-94bc4cd94b93" />
<br><br>

- **New 3D-case and detailed construction notes:**
Cut three header strips of 10, 10, and 2 and solder it to the RPi Pico 2 pin 20 to pin 11, pin 21 to pin 30, and the 2 pin header to pins 39 and 38 (no pin to the last pin 30).
Solder 2 thin 5 cm wires to the bottom of the Pico 2 under the USB socket named tp and tp.
Format an SDCard of 32GB or 16GB with the files from SDFiles, mcp-files, mathlabels, and the exercise 1 and 2 files, and insert it into the SDCard slot (push and click type)
Insert the Pico 2 into the LCD slot with the two 10 pin rows aligned to the end pins furthest away from the usb socket
Connect the LCD to the PC - then press and hold the white boot button on the Pico 2 and press the reset button once, then release the boot button
Drag the latest release UF2 file [**VolumeMacroPad-Pico2-35IPS-339.zip**](https://github.com/TobiasVanDyk/RPi-Pico1-Pico2-Applications/blob/main/TouchMacroPadPico/Pico2/Build2/VolumeMacroPad-Pico2-35IPS-339.zip), to the RP folder in file explorer
The LCD will show an arrow in the corner - press an the arrow tip or just inside the arrow-tip, for all four corner arrows, then the LCD will start with Layout 2 and the yellow volume up and down controls. Open your Arduino IDE and select the serial port other then COM1. Then open the serial monitor
and press [Cfg] then [Vol] then [Cfg] then [Sav]. Check on the serial monitor if 3 flash files and a long list of SDcard files are shown. (The Volume controls can be replaced by [Del] and [Ret] keys.)
Flash Files (Number Name Size):
1 Config1 90
2 TimersData 36
3 TouchCalData 10
Press [k] then pres [*Cm] until *se* shows then press [EXE] to enable serial comms
Open the PC App and in the config tab make sure that the serial comms markers are < and > else enter them and press [Change]
In the Comms tab select the Comms port (not COM1) the baudrate 115200 and in the config tab select the PC folder where your Symbols JSON file is located. Close and re-open the PC App then press Open Port in the Comms tab.

[**Case-and-Construction-Details-35LCDPico2.zip**](https://github.com/user-attachments/files/29392592/Case-and-Construction-Details-35LCDPico2.zip)

<img height="100" alt="i2c Expansion headers" src="https://github.com/user-attachments/assets/bd7f48f1-9926-4171-ae70-ff793e5bc76e" />
<img height="100" alt="Pic2" src="https://github.com/user-attachments/assets/ba7059b9-dd6b-4b6b-9a15-d894c233aba3" />
<img height="100" alt="Pic10" src="https://github.com/user-attachments/assets/18def93d-dd13-467b-a8a9-bf771ccfb8c4" />
<img height="100" alt="Pic11" src="https://github.com/user-attachments/assets/b03a2b28-50d4-4c54-b1b5-7e5849c0c0e5" />
<img height="100" alt="Pic14" src="https://github.com/user-attachments/assets/11333cee-5b39-4ad2-9c7a-750d5ae8b397" />


- Added up to 10 Sparkfun Twist Encoder i2c devices - default is 2 but change #define twX 2 to the required number 0-9 of twistDevices. If more than one Twist device choose which Twist device to configure and control with the star commands through \*tc\*\*n with n = 0-9 where 0 is when one Twist device connected. For example four Twist devices connected but control the second device through starcodes and the PC App, then use \*tc\*\*1. Note that the Sparkfun Twist library contains a curve-ball here:<br>
**boolean TWIST::begin(TwoWire &wirePort, uint8_t deviceAddress)<br>
{<br>
  _i2cPort = &wirePort;<br>
  _i2cPort->begin();  // This resets any setClock() the user may have done**  
This means that if more than one Twist device is connected the Wire (or Wire1) initialization should move Wire.setClock(x); to AFTER the Twist instantiation, else none of the connected Twists will work. The 10 Twist devices limit is easily increased in the macropad code to many more as an array carries all the Twist objects. If many devices are connected remove the i2c pull-up resistors on all but two or three devices.

- A number of different GPIO expanders are being added to the Touch-macro-pad and a the PC App has a PLC-styled configuration tab with input (0 or 1) and output (2) left-click selection. Delay and repeat functions are currently global but will be changed to GPIO-specific. PC-App I/O control is through a pin (cell) right-click. Auto-device discovery for up to 8 devices is enabled. All functions are starcode controlled (\*i1\*parameters for this set of Expanders), and can therefore be linked to the touch macropad buttons. GPIO inputs triggers either a single macro action or execution of a sequence of macros as a linked-list. Therefore a GPIO input event (such as a button pressed), can trigger the execution of a macro which includes starcode execution, and therefore an input can control one or more outputs, on the same, or other, GPIO expanders. Pressing a button on the Touch Macropad can trigger one or more inputs and/or outputs, in any combination, of the GPIO Expanders. Another set of expanders (\*i2\*parameters), will be added at a later stage, which will include functions such as PWM output etc. The current Set 1 of GPIO Expanders are the Microchip MCP23008, MCP23017, and MCP23018. Although the MCP23XXX library used (Adafruit), does not specifically support the MPC23018 the code deals with this by using a flag for driving LEDs or relays with an inverse state.<br>

<img height="200" alt="Untitled-1" src="https://github.com/user-attachments/assets/0135771f-58b6-49a2-a7cd-0063ba7b2cac" />
<img height="200" alt="GPIOExp2" src="https://github.com/user-attachments/assets/ed3cfc17-1adc-4623-bdc2-819f90a36436" />


- The picture below shows the three ways in which the Pico can send simultaneous HID keypresses - two using the modifier byte and one without the byte. The FE option in the Pico firmware is currently being tested.
<img height="200" alt="3HIDModReport" src="https://github.com/user-attachments/assets/5d6bea49-d2de-42cc-9775-812011d5270a" />


- To delete folders using the PC App add to // before the name then select the name and the two slashes, right-click and choose delete file. The directory must be empty. To delete the files inside the directory type the directory name in the combobox in the Config tab as /folder/ then press list files. From there you can select files inside the folder to delete.
<img height="200" alt="delete-folders" src="https://github.com/user-attachments/assets/d7527ee7-5e40-4548-a287-d178cd320c3b" />


- Changed Time and Clock handlers for Pico 1 (using its RTC where Sunday=0), and Pico 2 (using TimeLib.h where Sunday=1). Power Timers Clock-Restart and Clock-PowerOff functional with a choice of using shorter time-set options hours and minutes as hhmm (i.e. 24 hours max time-span) by using \*ct\*hhmmR,O, or using a full date + time <Pyymmddwhhmm>. To test set time using PC App then [Cfg]->[ROf] type in top grey box below [R-C] and [O-C] buttons current time + 3 minutes for example 1630 if time is 16h27. and press enter. Then if both MST and Other Keys are checked and Delay = 0 in Layout L2, press [R-C] key either in the PC App or on the TouchLCD. After the first enter the LCD will display "Restart Clock ON" and after [R-C] pressed it will display "Restart on Clock" - leave the LCD on and after 3 minutes it will open the run box and type the reboot command. 

For Pico 2 only the set of Macro Timers have been completed.  Use <\*mc\*t\*mnnn> or <\*mc\*t\*mnnn> to program the timer-macro link where t = timer 1-8 m 0-5 with mstakn i.e m = macro M1-M24, same for s and t, a = macrofiles a01-a99, k = Linkfiles Knnlink, n = nKeys 01-999 The start \* is for a Link file, replace it with a space if a Link file is not used. NB: This runs files not macro keys i.e. to run macro S01 there must be a file s01 either on the SDCard or Flash. After sending \*mc\*values press [Cfg]->[mCT] and then press the timer that corresponds to the number t=1-8. NB: Because the same code is used in the macro editor enter nn or nnn as one less than the key value i.e. enters nn-00 for key M01. For example, run one-shot timer [O-t] with K11Link which is on the SD Card and all the files linked in K11zLink are also on the SDCard. Send <\*mc\*4\*410> then press [O-t]. Sending <\*mc\*2 100> will run the repeat timer 2 [R-t] on macro S01. <\*mc\*2 000> will run the one-shot timer 2 [O-t] on macro M01 provided there is a file named m01 on the SD Card or Flash. <\*mc\*2 100> will do the same with macro file s01. To set to macro Clock time timers first link a macro with the timers 5-8 for example <\*mc\*5 100> will link macro file S01 to Timer 5 [R-C]. Then send <A26030771410> which will set alarm timers 5 and 6 [R-C] and [O-C] to 14h10 and press [R-C]. At 14h10 macro file S01 will start to trigger repeatedly. Use <\*mc\*8 100> then <W26030771435> and press [OcT] then at 14h35 S01 will trigger one. Note that is Timer 7's time had been set, but its key [RcT] had not been pressed as well, it should not trigger repeatedly when Timer 8 triggers. Use the button [Data] in the Config tab of the PC App to show the state of the 8 timers. 

Because the Pico 1's RTC HW only allows for setting one alarm callback the existing code will have to be modified cater for that, or, more likely the TimeLib.h library used in the Pico 2 code will be used in the Pico 1 instead of the Pico 1's HW RTC.

- **A PC Windows-based configuration tool for the Pico Touch LCD** in its very early development stages is and are, attached below - it will be developed over the next few months if not years. Additional tabs that will be added include configurations tabs for the Power and Macro Timer-Clocks, a tab for associating PC apps with macros, and a general configuration tab for various parameters such as LCD timeouts etc. *Note that running the executable the first time will download and install .Net 8 run times.*

Much of the code (but not the tab layout design), has been with the help of Google (Gemini?), and mostly various Copilot magical incantations such as the GitHub, Windows 11, and Visual Studio ones. 

A standalone PC clone of the TouchLCD is also planned for the far, far future - probably when humanoid robots wandering the streets are a common occurrence.

**Serial2Pico1and2** loads the current button definitions, labels, Layouts and Layers configuration from the TouchLCD as either raw data or text data, when the Get Config button on the Main tab of Serial2Pico is pressed. This *needs a newer version of the TouchLCD firmware than is currently uploaded*, but can be used with the older firmware but then with fewer options. Download: [Serial2Pico32.zip](https://github.com/user-attachments/files/25153147/Serial2Pico32.zip). The new firmware is available in the TouchLCD section.

<img height="200" alt="Win10-2" src="https://github.com/user-attachments/assets/5e224380-53e5-42e9-85e5-56dc52e608e5" />
<img height="200" alt="Win10-1" src="https://github.com/user-attachments/assets/c3df4ac8-f15c-4e8c-94dc-cb24de1bfab7" />
<img height="200" alt="Win11-15" src="https://github.com/user-attachments/assets/86bdea2e-0657-4921-824c-05efb72fa68c" />


<img height="200" alt="Macro Touch LCD" src="https://github.com/user-attachments/assets/58fc64e4-e26e-40a2-bf93-8e80739cf8b6" />
<br>


- **Pico 2's (only the old stepping A2 are available from them currently - and from what I can extrapolate, for many years into the future), have been acquired from the local Pishop.co.za**, as soon a they were first released here in August 2024.

**Note that the Touch Macro Pad code presented below works fine for a Pico 2 (A2), provided the touch frequency is set to below 2.5MHz and setting it to 1 MHz or even 250kHz works fine**. Translating the Pico 1 RTC code into TimeLib.h code has been completed. I am (im)patiently waiting for Pico 2 stepping A3/A4's to be available here to check whether the touch frequency can be increased.

It would have been really nice - and it would be an optimal (Note A4) business decision - for Raspberry Pi to withdraw all old stepping A2 Pico 2's from their re-sellers and replace them with the new Pico 2 stepping A4's. At the rate our local supplier is now depleting their A2 Pico 2 stock levels it could be **3 OR MORE YEARS** before an updated Pico 2 can be bought.

<img width="100" height="98" alt="RP2350A-Stepping A4" src="https://github.com/user-attachments/assets/7c772ca4-942e-49b2-8e8e-b996ab0cb507" />

**Chip package RP2350A and RP2350B Stepping A4's** are available from almost everywhere including [**South Africa**](https://www.pishop.co.za/store/raspberry-pi-pico_0/rp2354-a4-sample-kit), and also places such as [**ThePiHut**](https://thepihut.com/products/raspberry-pi-rp2350a-microcontroller?srsltid=AfmBOooBJFMLev5FbuZd6v1tMqpe1C8VImPtfPGXbpII2VWejFAKfto7), [**Pimoroni**](https://shop.pimoroni.com/products/rp2350?variant=55092285997435), and [**JLCPD**](https://jlcpcb.com/raspberry-pi-rp2350).

**Note A4** *They can even be re-worked there, fitted with RP2350 A4 chips, and sold at a premium to cover the additional costs.*


- **Power Automate Desktop SendKeys:**  [**Read here**](https://learn.microsoft.com/en-us/power-automate/desktop-flows/actions-reference/mouseandkeyboard)

[PowerAutomateDesktopSendKeys.zip](https://github.com/user-attachments/files/20551388/PowerAutomateDesktopSendKeys.zip)

- **Symbols Sets:** With the ability to select from up to 10 different symbol-sets, each with 108 symbols it is now easy to add dedicated keys for **em-and en-dash**. En dash (–): Type 2013 followed by Alt+X. Em dash (—): Type 2014 followed by Alt+X.

  As an alternative to using the symbol-sets pages any of the 25 M keys can also be programmed to send Unicode Alt+X codes such as:
    En dash: Type 2013 followed by Alt+X.
    Em dash: Type 2014 followed by Alt+X.
 
1. Program key M8 with the string 2014:
   Dst M008 white, [012]3x[ADD][012]1x[ADD][012]2x[ADD][345]2x[ADD][EXE][Up]
2. Program key M9 with the macro Altx:
   Dst M009 white, [ALT]1x[ADD][vwx]3x[ADD][EXE][Up]
3. Program key M10 with the Linklist m08m09:
   Dst M010 white, [mno]1x[ADD][[012]1x[ADD][678]3x[ADD][mno]1x[ADD][[012]1x[ADD][9+-]1x[ADD][Lnk]

Pressing Key [M10] in MS Word will then type Em dash. 
Note that it will make more sense to program files a8, and a9 rather than m8 and m9.

The alternative is use the Numpad keys with Numlock ON and then press Alt + 0151 for em-dash in MSWord.
This can be programmed as:
```
keycode[0] = Kp0; usb_hid.keyboardReport(HIDKbrd, ModAltL, keycode);  delay(dt25); 
keycode[0] = Kp1; usb_hid.keyboardReport(HIDKbrd, ModAltL, keycode);  delay(dt25); 
keycode[0] = Kp5; usb_hid.keyboardReport(HIDKbrd, ModAltL, keycode);  delay(dt25); 
keycode[0] = Kp1; usb_hid.keyboardReport(HIDKbrd, ModAltL, keycode);  delay(dt25); 
usb_hid.keyboardRelease(HIDKbrd); delay(dt25);

Another alternative in the MacroEditor (ensure Numlock is ON):
Press [AlT][ADD][KPd]1x[ADD][KPd]2x][ADD][KPd]6x[ADD][KPd]2x[ADD][Snd] to send em-dash to MSWord
The hex code in the buffer is then E2 62 59 5D 59 which is ALT + KeyPad 0151

Yet another alternative in the MacroEditor (ensure Numlock is ON):
Press [UDM]3x[ADD][AlT][ADD][KPd]1x[ADD][KPd]2x][ADD][KPd]6x[ADD][KPd]2x[ADD][Snd] to send em-dash to MSWord
The four hex codes in the buffer is then Mod=4 62 59 5D 59 which is ModALT + KeyPad 0151
```

- **1 million nKeys macros:** This is a very large number of macros to select and configure. At 1000 macros per day (for example for a 10 hour working day it is 100 macros per hour), it will take three years to configure 1 million macros.  

- **Caps-Num-Scroll-Lock handling:** An interlock was added to this that solves the occasional freezing (note 1), of the TouchPad when booting with a simultaneous change in the state Caps-Num-Scroll-Lock keys. Note 1: Windows 11 does not handle the Caps-Scroll-Lock callback correctly (Linux Debian/Ubuntu/Mint and Windows 10 do), and the freezing referred to is as a result of this. Also see [**Detect OS using CapsNumScroll Lock**](https://github.com/joelsernamoreno/ESP32Sx-DetectOS).

- **Large Text file processing for nKeys:** Can now handle very large text strings strings, preferably stored on SDCard, using nKeys n,o,p,q,r. If nKeys = m,s,t then large strings also enabled for M S T keys 01 - 96. Large strings tested up to 64kB. Keys MST 01-24 are best used for text<200 char and MST 25-96 for large text or use all NKeys NOPQR etc 01-96 for large text. For example copy two large (>10kB) files L1 and S12 on SDCard. Then program nKey n01 with content L1. Use KeyBrd editor with n01 as source in brown not white and add L1[Sav]. Test by pressing key nKey [n01]. Change nKey letter to S with [Cfg][Opt]PadKey[o] then press nKey [S12] - tested both keys both with notepad as the focus.
```
/////////////////////////////////////
int DoLargeFile(const char *STRf)
/////////////////////////////////////
{ int n, s, dTime = 5, nStrLen = 0;
  File f;

  if (LayerAxD)  if (SDFS.exists(STRf))     f = SDFS.open(STRf, "r");     else return 0;
  if (!LayerAxD) if (LittleFS.exists(STRf)) f = LittleFS.open(STRf, "r"); else return 0;
  
  nStrLen = f.size(); if (nStrLen<ByteSize) dTime = 10; 
  
  while( f.position() < f.size() ) { s = f.readBytes((char *)MacroBuff, sizeof(MacroBuff)); delay(dTime);
                                     n = 0; while (MacroBuff[n]!=0) { usb_hid.keyboardPress(HIDKbrd, MacroBuff[n]); delay(dTime);
                                                                      usb_hid.keyboardRelease(HIDKbrd);             delay(dTime); 
                                                                      n++; if (n>=s) break; } 
                                   } 
  f.close();
  return nStrLen;
}
```

- **Added \*Code processing for nKeys:** For example with Source p01 construct \*bb\*7 in the KeyBrd Editor and press [Sav] (not [EXE] that will execute the star command) A file p01 will be saved with a length of 6 - press [Lst] to list the contents which is 2A 62 62 2A 37 00. Press the key [p01] which will set the normal LCD rightness to level 7.

- nKeys are similar to a **combination of symbolic links in Linux and shortcuts in Windows** - as both are redirected files the latter is the term that is used to describe nKeys. As the 24 K1-K24 Link keys used to chain macros, textfiles, nKeys, and *codes in a sequence, are also referred to as "links", using the term (symbolic) links for the nKeys, could be confusing.

Add the code below to void DoNKeys(int Button):
```
  /////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
  // Check for special commands Start with * eg *ab*n n = 0-9 - ignore * codes if double **
  // For example with Source p01 construct *bb*7 in the KeyBrd Editor and press [Sav] (not [EXE] that will execute the star command)
  // A file p01 will be saved with a length of 6 - press [Lst] to list the contents which is 2A 62 62 2A 37 00. Press the key [p01]
  // which will set the normal LCD rightness to level 7
  /////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
  if ((nFile[0]==0x2A)&&(nFile[1]!=0x2A)) 
     {for (n = 0; n < StrLen-1; n++) KeyBrdByte[n] = nFile[n]; KeyBrdByteNum = StrLen;
      if (SendBytesStarCodes()) return; else status("*Code incorrect"); return; }   
  if ((nFile[0]==0x2A)&&(nFile[1]==0x2A)) { for (n = 0; n < StrLen; n++) nFile[n] = nFile[n+1]; StrLen--; }

```
Also corrected position of check for m s t a k in DoNKeys().
```
  ////////////////////////////////////////////////////////// Test if 1sr char is m,s,t,a,k or M,S,T,A,K then handle as macro/text file
  // For example with Source m01 construct GUIx in the KeyBrd Editor and press [EXE] then [Up] key to save. A file m01 will be saved 
  // with a length of 3 - press [Lst] to list the contents which is E3 1B 00. Exit the KeyBrd and then press [Cfg][ and then press [Opt]
  // until the nKeys character choice shows - press the option Pad [o] until m shows as the nKey character press [L2][L3][L4] and then 
  // key [M01] and the Windows Menu will open. Press [L1] thn press Pad [n] and then press nKey [m01] and the Windows Menu will also
  // open.
  //////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
  // which will set the normal LCD rightness to level 7 
  a = NKeysX[Button][0];  strcpy(MSTAName, NKeysX[Button]); 
  for (n=0; n<10; n++) if (a==MacroChar[n]) { if (MacroKeys(c, 3)) return; }   // mstak-MSTAK files is macro/string 
```

- **ST7789 LCD Macropad and TFT_eSP V2.5.43 fix:** 
Recommended fix: Replace line 52 in the file Processors/TFT_eSPI_RP2040.h with the line as below:
```
  // Processor specific code used by SPI bus transaction begin/end_tft_write functions
  #define SET_BUS_WRITE_MODE spi_set_format(SPI_X,  8, (spi_cpol_t)(TFT_SPI_MODE >> 1), (spi_cpha_t)(TFT_SPI_MODE & 0x1), SPI_MSB_FIRST)
  // Old line
  //#define SET_BUS_READ_MODE  spi_set_format(SPI_X,  8, (spi_cpol_t)0, (spi_cpha_t)0, SPI_MSB_FIRST)
  // New line see https://github.com/Bodmer/TFT_eSPI/discussions/3561
  #define SET_BUS_READ_MODE  spi_set_format(SPI_X,  8, (spi_cpol_t)(TFT_SPI_MODE >> 1), (spi_cpha_t)(TFT_SPI_MODE & 0x1), SPI_MSB_FIRST)

Also see: https://github.com/Bodmer/TFT_eSPI/issues/3684

So I checked the differences between the two versions of the code.
And I found in TFT_eSPI_RP2040.h

// version 2.5.34
#define SET_BUS_READ_MODE  // spi_set_format(SPI_X,  8, (spi_cpol_t)0, (spi_cpha_t)0, SPI_MSB_FIRST)

// version  version 2.5.43
#define SET_BUS_READ_MODE  spi_set_format(SPI_X,  8, (spi_cpol_t)0, (spi_cpha_t)0, SPI_MSB_FIRST)

So I change this macro to version 2.5.34, that is commenting out spi_set_format, the code works fine now.
I found using #define RP2040_PIO_SPI macro in User_setup.h also works fine without changing this macro.

```

Also try adding: #define TFT_SPI_MODE SPI_MODE0 to TFT_eSPI.h refer to:
```
https://github.com/Bodmer/TFT_eSPI/issues/3564
It seems that the problem with the black screen depends on this option:
// Some ST7789 boards do not work with Mode 0
#ifndef TFT_SPI_MODE
  #if defined(ST7789_DRIVER) || defined(ST7789_2_DRIVER)
    #define TFT_SPI_MODE SPI_MODE3
  #else
    #define TFT_SPI_MODE SPI_MODE0
  #endif
#endif
The display works only if SPI_MODE0 mode is selected
```

Newer fixes: Use the 3files or 2files fix when using TFT_eSPI-Bodmer version 2.5.43 and also [**read this**](https://github.com/Bodmer/TFT_eSPI/issues/3402)

[Working2Files.zip](https://github.com/user-attachments/files/16044538/Working2Files.zip)
[WorkingFiles3Files.zip](https://github.com/user-attachments/files/16044539/WorkingFiles3Files.zip)

Old fix: To obtain a working Touch-Macropad for the the [**Waveshare IPS ST7789 LCD Pico Board 320x240 2.8 inch**](https://www.waveshare.com/pico-restouch-lcd-2.8.htm) using Bodmer TFT_eSPI version 2.5.43 replace the file Processors/TFT_eSPI_RP2040.h with the same file from the previous version V2.5.34. 

Also see the comment **Bodmer/TFT_eSPI/issues/3476**: For file TFT_eSPI_RP2040.h
```
Replace:
2.5.43 #define SET_BUS_READ_MODE  spi_set_format(SPI_X,  8, (spi_cpol_t)0, (spi_cpha_t)0, SPI_MSB_FIRST)
With:
2.5.34 #define SET_BUS_READ_MODE  // spi_set_format(SPI_X,  8, (spi_cpol_t)0, (spi_cpha_t)0, SPI_MSB_FIRST)
```


- **Choosing an LCD Touch Display:** Of the 5 different LCD displays tested here, with the firmware as presented, my favourite for the Pico 1 is the fast [**Waveshare 3.5 inch Type C 125MHz LCD display**](https://www.waveshare.com/3.5inch-rpi-lcd-c.htm) (even though it is not an IPS screen). It is available [**here**](https://www.pishop.co.za/store/ws-35inch-rpi-lcd-c-480x320-125mhz-high-speed-spi?keyword=display%203.5%20inch&category_id=0). <img src="https://github.com/TobiasVanDyk/Pico-MCU-from-Raspberry-Pi/assets/22213123/0613bbb4-9b1b-46da-a522-9f934b6a5269" width="16" height="16"/> or [**here**](https://www.robotics.org.za/W15811?search=480%20320).


- **Elgato Stream Deck XL:** *Whilst a picture may paint a thousand words it is also true that a thousand pictures may need a thousand words* - when choosing between many icons you do need labels - try to guess what pressing the keys in the picture below will do - the 6th top row launches a SpaceX rocket and the 6th bottom row aborts the launch? (Dijkstra: A picture may be worth a thousand words, a formula is worth a thousand pictures.)

![Image](https://github.com/user-attachments/assets/8631747c-dca9-488f-82b4-f21357ac3b72)

<img width="20" height="20" src="https://github.com/user-attachments/assets/623b4efd-7c89-4d7e-8a1b-9655fe6e8857" /> <img width="20" height="20" src="https://github.com/user-attachments/assets/4a77ff78-d417-42c4-afe3-31f5d65113f4" /> Even with the well-designed **Material Design Icons** it is not always possible to guess the function from just the pictogram - for example study the [**Audio**](https://pictogrammers.com/library/mdi/category/audio/) and [**Music**](https://pictogrammers.com/library/mdi/category/music/) icon-sets.
<br>


- **Win11 24H2 new icon-bar with labels is good!** - but you do not need icons here - they could have used buttons labelled **Cut-Copy-Rename-Delete**.

Old Win11 22H2:
![old2](https://github.com/user-attachments/assets/bfb81b43-d3d4-4e80-a1d7-3462f18b5913)


New Win11 24H2:
![Win11-not-obtuse-icons](https://github.com/TobiasVanDyk/Pico-MCU-from-Raspberry-Pi/assets/22213123/588d45bf-df09-418a-9e21-f46f0cbb5a3e)

New Win 11 26H2 will hopefully return **SendTo** to the top-level right-click context menu - try adding a shortcut to the SendTo folder inside the SendTo folder. I use SendTo for (almost) everything in Window 10 but the 2 extra clicks in Windows 11 prevented me from using it efficiently.
<img width="700" alt="bring sendto back" src="https://github.com/user-attachments/assets/07a6fa51-aa0e-4cf0-beca-a16a759bdec6" />


Feb 2025: [**Enabling SDIO operation for SD**](https://arduino-pico.readthedocs.io/en/latest/fs.html) SDIO support is available thanks to SdFat implementing a PIO-based SDIO controller. This mode can significantly increase IO performance to SD cards but it requires that all 4 DAT0..DAT3 lines to be wired to the Pico (most SD breakout boards only provide 1-but SPI mode of operation). To enable SDIO mode, simply specify the SD_CLK, SD_CMD, and SD_DAT0 GPIO pins. The clock and command pins can be any GPIO (not limited to legal SPI pins). The DAT0 pin can be any GPIO with remaining DAT1…3 pins consecutively connected.   SD.begin(RP_CLK_GPIO, RP_CMD_GPIO, RP_DAT0_GPIO);

Oct 2024: [**Test SDIO for RP2040/RP2350 by Bill Greimann**](https://github.com/greiman/SdFat-beta)

July 2024: The Pico Evaluation Board was was modified by adding 3 connecting wires to convert the SDCard SDIO interface to a standard 1-bit SD interface. Remove pins GP5 GP18 GP19 from the Pico MCU male header. Then use the female Pico SMD header connections on the display board to connect the three wires as indicated below:
```
D3 CS GP22 stay as is
CLK GP5 disconnect from Pico and connect to GP10 SPI-1 CLK
CMD GP18 disconnect from Pico and connect to GP11 SPI-1 MOSI
D0 GP19 disconnect from Pico and connect to GP12 SPI-1 MISO
```
![SDIO-SD](https://github.com/TobiasVanDyk/Pico-MCU-from-Raspberry-Pi/assets/22213123/7c7d4f51-f67d-411f-a9c6-4da9082f90a2)

As an alternative implement SPI using PIO is also a solution - three sources that I know of:
(1) [PioSpiTest.zip](https://github.com/earlephilhower/arduino-pico/files/12419250/PioSpiTest.zip) available [here](https://github.com/earlephilhower/arduino-pico/discussions/1560#discussioncomment-6802243) 

(2) [PIO-SPI](https://github.com/fhoedemakers/pico-infonesPlus) the code is in the drivers/sdcard subdirectory - based on the comments [here](https://forums.pimoroni.com/t/pico-demo-sd-card/21076/11)

(3) [PIOSpi](https://github.com/jpiat/PIOSpi) - Arduino spi driver over PIO to enable SPI over any GPIO

June 2024: From the [**description here**](https://github.com/carlk3/no-OS-FatFS-SD-SDIO-SPI-RPi-Pico/issues/40), which
is also applicable to the Waveshare Eval Board, this can be made to have a functional SDCard using PIO SDIO:
```
You'll have to modify the PIO code:
You need SDIO_CLK offset from D0 by -14, which is 18 in mod32 arithmetic.
(19 + 18) % 32 = 5

In rp2040_sdio.pio you'll need to change this line:
.define PUBLIC SDIO_CLK_PIN_D0_OFFSET 30 ; (-2 in mod32 arithmetic) 
to 
.define PUBLIC SDIO_CLK_PIN_D0_OFFSET 18    ; (-14 in mod32 arithmetic)
```

Store a collection of PC editable macro definitions or music files or picture files on the SDCard and then have the Pico read it on power-up. This [**Waveshare IPS ST7789  LCD Pico Board 320x240 2.8 inch**](https://www.waveshare.com/pico-restouch-lcd-2.8.htm) hardwired the LCD, Touch controller and SDCard to SPI-1 which makes the SDCard usable. But this  [**Waveshare IPS ILI9488 Pico Evaluation Board Touch LCD 480x320 3.5 inch**](https://www.waveshare.com/pico-eval-board.htm) has the SDCard hardwired to SDIO pins which are not in the correct sequence for the current PIO drivers. The RPi SDK example is  a wip (https://github.com/raspberrypi/pico-extras/tree/master/src/rp2_common/pico_sd_card) 

Sep 2022: There is an implementation for the RP2040 here:
https://github.com/ZuluSCSI/ZuluSCSI-firmware/tree/main/lib/ZuluSCSI_platform_RP2040
Also see here:
https://forums.raspberrypi.com/viewtopic.php?t=337143
https://forums.raspberrypi.com/viewtopic.php?t=356274
https://forums.raspberrypi.com/viewtopic.php?t=361335&start=50

And this could be a solution: https://github.com/carlk3/no-OS-FatFS-SD-SDIO-SPI-RPi-Pico or https://github.com/carlk3/no-OS-FatFS-SD-SPI-RPi-Pico/tree/sdio - D0 to D3 are offset correctly  (each D0 + 1) **but SDIO-CLK is not at the required D0 - 2 offset.**

There is a note that "For SDIO, data lines D0 - D3 must be on consecutive GPIOs, with D0 being the lowest numbered GPIO. Furthermore, the CMD signal must be on GPIO D0 GPIO number - 2, modulo 32. (This can be changed in the PIO code.)"

Similarly at [Visrealm](https://github.com/visrealm/no-OS-FatFS-SD-SDIO-SPI-RPi-Pico) it notes: Six GPIOs for signal pins, and, optionally, another for CD (Card Detect). Four pins must be at fixed offsets from D0 (which itself can be anywhere):
    CLK_gpio = D0_gpio - 2.
    D1_gpio = D0_gpio + 1;
    D2_gpio = D0_gpio + 2;
    D3_gpio = D0_gpio + 3;

- Surely as the United Kingdom  is now planning to use (originally) South African developed modular and easily deployed and extended, **Nuclear Pebble Bed technology (PBMR)**, they should reciprocate and make their **closely guarded Pico 2 stepping A4's also available here**. 

<img width="20" height="20" src="https://github.com/user-attachments/assets/d95b7990-489d-4415-a0e7-cba03eb452c0" /> For more news about the UK's modular reactors read [**here**](https://www.centrica.com/media-centre/news/2025/centrica-and-x-energy-agree-to-deploy-uk-s-first-advanced-modular-reactors/), and note the South African PBMR contribution - such as represented by X-energy’s Chief Scientist [**Eben Mulder**](https://x-energy.com/team/eben-mulder) and X-energy’s Vice President (Reactor Development) [**Martin van Staden**](https://x-energy.com/team/martin-van-staden) <br> 

