# Reverse engineer process
Basically I followed the following steps to reverse engineer the MSXVR:
* Check the Linux hardware/software configuration.
* Made detailed pictures of the PCB and it's IC's. Read the corresponding datasheets.
* Attach a logic analyser to the GPIO ports and run the original MSXVR software.
* Disassemble the MSXVR software with Ghidra.
* Used GDB to log access to functions that read/write GPIO, I2C.
* Build little test scripts to prove that the analysis was correct.

# Check Linux hardware/software configuration
I mounted my MSXVR SD card on another Linux machine. Two volumes pop op. A boot volume and a root filesystem. 

In the boot volume the following is seen in the config.txt:
```
dtparam=i2c_arm=on
dtparam=i2s=on
#dtparam=spi=on
# Enable audio (loads snd_bcm2835)
dtparam=audio=on
```
This shows that both the I2C and I2S driver are activated. SPI is off. HDMI audio is on. I later noticed that the software does not use the I2C and I2S drivers and instead communicates with all hardware directly. For this it needs to run as root to be able to map the whole IO area of the BCM chip in memory. My own developed driver does use the aforementioned drivers and needs only access to the GPIO pins so that the software can run with lower privileges.

Next I ran i2cdetect. This gave me the following output:
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: 20 21 22 23 24 -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: 50 -- -- -- -- -- -- -- 58 -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

After some googling this confirmed that there are 5 MCP23017 ICs which is a 16-bit input/output expander. One CAT24C512 EEPROM of 512Kbit/64KB. And one TPA2016D2 2.8-W/Ch Stereo Class-D Audio Amplifier. This was confirmed by the pictures that I took later on.

I also ran an *lsusb* command which shows the following output:
```
USB:
Bus 001 Device 007: ID 2341:8036 Arduino SA Leonardo (CDC ACM, HID)
Couldn't open device, some information will be missing
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass          239 Miscellaneous Device
  bDeviceSubClass         2
  bDeviceProtocol         1 Interface Association
  bMaxPacketSize0        64
  idVendor           0x2341 Arduino SA
  idProduct          0x8036 Leonardo (CDC ACM, HID)
  bcdDevice            1.00
  iManufacturer           1
  iProduct                2
  iSerial                 3
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0064
    bNumInterfaces          3
    bConfigurationValue     1
    iConfiguration          0
    bmAttributes         0xa0
      (Bus Powered)
      Remote Wakeup
    MaxPower              500mA
    Interface Association:
      bLength                 8
      bDescriptorType        11
      bFirstInterface         0
      bInterfaceCount         2
      bFunctionClass          2 Communications
      bFunctionSubClass       2 Abstract (modem)
      bFunctionProtocol       0
      iFunction               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         2 Communications
      bInterfaceSubClass      2 Abstract (modem)
      bInterfaceProtocol      0
      iInterface              0
      CDC Header:
        bcdCDC               1.10
      CDC Call Management:
        bmCapabilities       0x01
          call management
        bDataInterface          1
      CDC ACM:
        bmCapabilities       0x06
          sends break
          line coding and serial state
      CDC Union:
        bMasterInterface        0
        bSlaveInterface         1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0010  1x 16 bytes
        bInterval              64
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass        10 CDC Data
      bInterfaceSubClass      0
      bInterfaceProtocol      0
      iInterface              0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         3 Human Interface Device
      bInterfaceSubClass      0
      bInterfaceProtocol      0
      iInterface              0
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.01
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength      47
         Report Descriptors:
           ** UNAVAILABLE **
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x84  EP 4 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               1
```

A *dmesg* command gives the following output:
```
[    3.996264] usb 1-1.1.3: new high-speed USB device number 5 using dwc_otg
[    4.126842] usb 1-1.1.3: New USB device found, idVendor=1a40, idProduct=0101, bcdDevice= 1.11
[    4.126860] usb 1-1.1.3: New USB device strings: Mfr=0, Product=1, SerialNumber=0
[    4.126872] usb 1-1.1.3: Product: USB 2.0 Hub
[    4.127591] hub 1-1.1.3:1.0: USB hub found
[    4.127710] hub 1-1.1.3:1.0: 4 ports detected
[    4.756493] usb 1-1.1.3.2: new full-speed USB device number 7 using dwc_otg
[    5.005669] usb 1-1.1.3.2: New USB device found, idVendor=2341, idProduct=8036, bcdDevice= 1.00
[    5.005688] usb 1-1.1.3.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[    5.005716] usb 1-1.1.3.2: Product: Arduino Leonardo
[    5.005732] usb 1-1.1.3.2: Manufacturer: Arduino LLC
[    5.005744] usb 1-1.1.3.2: SerialNumber: HIDPC
[    5.016426] input: Arduino LLC Arduino Leonardo as /devices/platform/soc/3f980000.usb/usb1/1-1/1-1.1/1-1.1.3/1-1.1.3.2/1-1.1.3.2:1.2/0003:2341:8036.0001/input/input0
[    5.286154] usb 1-1.1.3.4: new full-speed USB device number 8 using dwc_otg
[    5.524382] usb 1-1.1.3.4: New USB device found, idVendor=0d8c, idProduct=013c, bcdDevice= 1.00
[    5.524403] usb 1-1.1.3.4: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[    5.524415] usb 1-1.1.3.4: Product: USB PnP Sound Device
[    5.524427] usb 1-1.1.3.4: Manufacturer: C-Media Electronics Inc.
[    5.529344] input: C-Media Electronics Inc.       USB PnP Sound Device as /devices/platform/soc/3f980000.usb/usb1/1-1/1-1.1/1-1.1.3/1-1.1.3.4/1-1.1.3.4:1.3/0003:0D8C:013C.0002/input/input1
[    6.476118] cdc_acm 1-1.1.3.2:1.0: ttyACM0: USB ACM device
```

# PCB pictures
I made multiple pictures. Also zooming in on the markings on the ICs. I am not listing them all but two overview pictures:
![Top](media/top.jpeg)
![Bottom](media/bottom.jpeg)

Interestingly I also found an Atmel Mega32U that is connected to the keyboard matrix on one side and USB on the other. A CM108AH Integrated USB Audio I/O Controller is also present which is visible as an additional sound card. Taking the analog cartridge audio as input and converting it to digital signals which are mixed together before outputting it via Analog and the HDMI ports.

# Output logic analyser
I did long sessions trying to make sense of what was happening on the GPIO lines. The I2C communication was quickly determined because this is only 2 wires plus ground. The other GPIO communication was hard because I only have a 8 wire Logic Analyser. Luckily I found the PiScope project(https://abyz.me.uk/rpi/pigpio/piscope.html) that is able to capture everything that is happening on the GPIO bus and save it in a file that can be read by PulseView(https://sigrok.org/wiki/PulseView). The only problem here was the capture speed of PiScope. It just doesn't capture fast enough to see all signal transitions. But enough to make some sense of it all.

Examples: 
![PulseView output 1](media/pulseview.png)
![PulseView output 2](media/pulseview2.png)

# Disassemble MSXVR software
Armed with all the above information I fired up Ghidra and let it do it's analysis on the MSXVR_pi3 executable. This converts the binary in assembly and pseudo-C. I wanted to understand where the GPIO read/write where happening so that I could better monitor this process. The logic-analyser bit showed me where the address and data lines where but I didn't understand the control lines yet.

The first thing I found was the routine initialising the memory-mapped IO ports of the Raspberry PI:
```
undefined4 get_IO_addresses(void)

{
  undefined4 uVar1;
  FILE *pFVar2;
  char *pcVar3;
  int fdMem;
  void *virt_IO_peripherals_address;
  int *piVar4;
  int local_ac;
  char acStack168 [132];
  
                    /* scan system address map */
  if (DAT_008b9d80 == '\0') {
    pFVar2 = fopen("/proc/iomem","r");
    if (pFVar2 != (FILE *)0x0) {
      while( true ) {
        fdMem = feof(pFVar2);
        if (fdMem != 0) break;
        fgets(acStack168,0x80,pFVar2);
        pcVar3 = strstr(acStack168,"/soc/gpio");
        if (pcVar3 == (char *)0x0) {
          pcVar3 = strstr(acStack168,"bcm2708_gpio");
          if (pcVar3 == (char *)0x0) {
            pcVar3 = strstr(acStack168,"gpio");
            if (pcVar3 != (char *)0x0) {
              sscanf(acStack168,"%x-%x : gpio",&phy_IO_peripherals_address,&local_ac);
              mm_length = (local_ac + 1) - phy_IO_peripherals_address;
              phy_IO_peripherals_address = phy_IO_peripherals_address + -0x200000;
            }
          }
          else {
            sscanf(acStack168,"%x-%x : bcm2708_gpio",&phy_IO_peripherals_address,&local_ac);
            mm_length = (local_ac + 1) - phy_IO_peripherals_address;
            phy_IO_peripherals_address = phy_IO_peripherals_address + -0x200000;
          }
        }
        else {
          sscanf(acStack168,"%x-%x : /soc/gpio",&phy_IO_peripherals_address,&local_ac);
          mm_length = (local_ac + 1) - phy_IO_peripherals_address;
          phy_IO_peripherals_address = phy_IO_peripherals_address + -0x200000;
        }
      }
    }
    mm_length = 0x1000000;
                    /* open and map physical memory in virtual address space */
    fdMem = open("/dev/mem",(int)&DAT_00101002);
    if (fdMem < 0) {
      piVar4 = __errno_location();
      pFVar2 = stderr;
      pcVar3 = strerror(*piVar4);
      fprintf(pFVar2,"bcm2835_init: Unable to open /dev/mem: %s\n",pcVar3);
    }
    else {
      virt_IO_peripherals_address = mmap((void *)0x0,mm_length,3,1,fdMem,phy_IO_peripherals_address)
      ;
                    /* get relative addresses vs virtual IO peripherals address */
      if (virt_IO_peripherals_address != (void *)0xffffffff) {
        WDM_PM_address = (int)virt_IO_peripherals_address + 0x100000;
        SPI0_address = &UNK_00204000 + (int)virt_IO_peripherals_address;
        GPIO_address = (int)virt_IO_peripherals_address + 0x200000;
        CM_address = &UNK_00101000 + (int)virt_IO_peripherals_address;
        I2C0_address = &UNK_00205000 + (int)virt_IO_peripherals_address;
        I2C1_address = &DAT_00804000 + (int)virt_IO_peripherals_address;
        ST_address = (int)virt_IO_peripherals_address + 0x3000;
        PWM_address = &UNK_0020c000 + (int)virt_IO_peripherals_address;
        virtual_IO_peripherals_address = virt_IO_peripherals_address;
        close(fdMem);
        return 1;
      }
      piVar4 = __errno_location();
      pFVar2 = stderr;
      pcVar3 = strerror(*piVar4);
      fprintf(pFVar2,"bcm2835_init: %s mmap failed: %s\n",&DAT_0073dbac,pcVar3);
      virtual_IO_peripherals_address = (void *)0xffffffff;
      fwrite("bcm2835_init: mapmem error\n",1,0x1b,stderr);
      close(fdMem);
    }
    if (DAT_008b9d80 == '\0') {
      if (virtual_IO_peripherals_address != (void *)0xffffffff) {
        munmap(virtual_IO_peripherals_address,mm_length);
      }
      ST_address = 0xffffffff;
      GPIO_address = 0xffffffff;
      PWM_address = (undefined *)0xffffffff;
      CM_address = (undefined *)0xffffffff;
      WDM_PM_address = 0xffffffff;
      SPI0_address = (undefined *)0xffffffff;
      I2C0_address = (undefined *)0xffffffff;
      virtual_IO_peripherals_address = (void *)0xffffffff;
      I2C1_address = (undefined *)0xffffffff;
      return 0;
    }
    uVar1 = 0;
  }
  else {
    uVar1 = 1;
    virtual_IO_peripherals_address = (void *)0x20000000;
    WDM_PM_address = 0x20100000;
    CM_address = (undefined *)0x20101000;
    GPIO_address = 0x20200000;
    PWM_address = (undefined *)0x2020c000;
    SPI0_address = (undefined *)0x20204000;
    I2C0_address = (undefined *)0x20205000;
    I2C1_address = (undefined *)0x20804000;
    ST_address = 0x20003000;
  }
  return uVar1;
}
```
From this moment I could follow all read/writes to GPIO addresses and I2C addresses.
```
void gpio_pin0_31_clear(undefined4 param_1,undefined4 param_2)
{
  coproc_moveto_Data_Memory_Barrier(0x891154);
  *(undefined4 *)(GPIO_address + 0x28) = param_2;
  coproc_moveto_Data_Memory_Barrier(0x891154);
  return;
}
undefined4 gpio_pin0_31_get(void)
{
  coproc_moveto_Data_Memory_Barrier(0x8b9d80);
  coproc_moveto_Data_Memory_Barrier(*gpio_P0);
  return *gpio_P0;
}
void gpio_pin0_31_set(undefined4 param_1,undefined4 param_2)
{
  coproc_moveto_Data_Memory_Barrier(0x891154);
  *(undefined4 *)(GPIO_address + 0x1c) = param_2;
  coproc_moveto_Data_Memory_Barrier(0x891154);
  return;
}

undefined i2c_readreg(int param_1,int param_2,undefined4 param_3)
{
  int iVar1;
  undefined uVar2;
  uint uVar3;
  char *pcVar4;
  int iVar5;
  undefined local_19;
  
  iVar5 = param_1 + param_2 * 8;
  uVar3 = *(uint *)(iVar5 + 0xc);
  if (uVar3 == 0xffffffff) {
    uVar2 = 0;
  }
  else {
    if (uVar3 != DAT_00891174) {
      coproc_moveto_Data_Memory_Barrier(0x891154);
      *(uint *)(I2C1_address + 0xc) = uVar3 & 0xff;
      coproc_moveto_Data_Memory_Barrier(0x891154);
      DAT_00891174 = *(uint *)(iVar5 + 0xc);
    }
    if (*(int *)(iVar5 + 0x10) != DAT_00891178) {
      uVar3 = __aeabi_uidiv(150000000);
      iVar1 = I2C1_address;
      coproc_moveto_Data_Memory_Barrier(I2C1_address);
      *(uint *)(I2C1_address + 0x14) = uVar3 & 0xfffe;
      coproc_moveto_Data_Memory_Barrier(iVar1);
      DAT_00891178 = *(int *)(iVar5 + 0x10);
      DAT_008b9d8c = ROUND((float)(ulonglong)(uVar3 & 0xfffe) * 0.06);
    }
    local_19 = (undefined)param_3;
    iVar5 = i2c_write_bytes(&local_19,1);
    if (iVar5 == 0) {
      iVar5 = i2c_read_bytes(&local_19,1);
      if (iVar5 == 0) {
        *(undefined4 *)(param_1 + 0x90) = 0;
        return local_19;
      }
      if (iVar5 == 2) {
        pcVar4 = "CLK ERROR";
      }
      else if (iVar5 == 4) {
        pcVar4 = "DATA ERROR";
      }
      else if (iVar5 == 1) {
        pcVar4 = "NACK ERROR";
      }
      else {
        pcVar4 = "UNKNOWN ERROR";
      }
      debug_print("CH:%d I2C_ReadReg(%d) ERROR:%s Data=%d",param_2,param_3,pcVar4,local_19);
      *(undefined4 *)(param_1 + 0x90) = 1;
      return 1;
    }
    if (iVar5 == 2) {
      pcVar4 = "CLK ERROR";
    }
    else if (iVar5 == 4) {
      pcVar4 = "DATA ERROR";
    }
    else if (iVar5 == 1) {
      pcVar4 = "NACK ERROR";
    }
    else {
      pcVar4 = "UNKNOWN ERROR";
    }
    debug_print("CH:%d I2C_ReadReg(%d) ERROR Code:%s",param_2,param_3,pcVar4);
    uVar2 = 1;
    *(undefined4 *)(param_1 + 0x90) = 1;
  }
  return uVar2;
}

undefined4 i2c_write_bytes(int buffer,uint len)
{
  undefined4 uVar1;
  int iVar2;
  byte *pbVar3;
  uint uVar4;
  uint uVar5;
  uint uVar6;
  uint uVar7;
  uint *i2c;
  
  i2c = I2C1_address;
  coproc_moveto_Data_Memory_Barrier(buffer);
  coproc_moveto_Data_Memory_Barrier(buffer);
  coproc_moveto_Data_Memory_Barrier(buffer);
  *I2C1_address = *I2C1_address | 0x20;
  coproc_moveto_Data_Memory_Barrier(buffer);
  coproc_moveto_Data_Memory_Barrier(buffer);
  i2c[1] = 0x302;
  coproc_moveto_Data_Memory_Barrier(buffer);
  coproc_moveto_Data_Memory_Barrier(buffer);
  i2c[2] = len;
  coproc_moveto_Data_Memory_Barrier(buffer);
  uVar6 = len;
  if (len != 0) {
    pbVar3 = (byte *)(buffer + -1);
    len = 0;
    do {
      uVar6 = uVar6 - 1;
      pbVar3 = pbVar3 + 1;
      len = len + 1;
                    /* write byte to FIFO */
      i2c[4] = (uint)*pbVar3;
    } while (len < 0x10 && uVar6 != 0);
  }
  coproc_moveto_Data_Memory_Barrier(buffer);
  *i2c = 0x8080;
  coproc_moveto_Data_Memory_Barrier(buffer);
LAB_00036b88:
  do {
    do {
      uVar7 = uVar6;
      uVar5 = len;
      coproc_moveto_Data_Memory_Barrier(buffer);
      coproc_moveto_Data_Memory_Barrier(buffer);
      if ((i2c[1] & 2) != 0) {
        iVar2 = DAT_008b9d90;
        if (DAT_008b9d90 != 0) {
          iVar2 = FUN_00035e58(DAT_008b9d90,DAT_008b9d90 >> 0x1f);
        }
        coproc_moveto_Data_Memory_Barrier(iVar2);
        coproc_moveto_Data_Memory_Barrier(iVar2);
        if ((i2c[1] & 0x100) == 0) {
          coproc_moveto_Data_Memory_Barrier(iVar2);
          coproc_moveto_Data_Memory_Barrier(iVar2);
          if ((i2c[1] & 0x200) == 0) {
            if (uVar7 == 0) {
              uVar1 = 0;
            }
            else {
              uVar1 = 4;
            }
          }
          else {
            uVar1 = 2;
          }
        }
        else {
          uVar1 = 1;
        }
        coproc_moveto_Data_Memory_Barrier(uVar1);
        coproc_moveto_Data_Memory_Barrier(uVar1);
        coproc_moveto_Data_Memory_Barrier(uVar1);
        *i2c = *i2c | 2;
        coproc_moveto_Data_Memory_Barrier(uVar1);
        return uVar1;
      }
      len = uVar5;
      uVar6 = uVar7;
    } while (uVar7 == 0);
    uVar4 = uVar7 & 3;
    pbVar3 = (byte *)(buffer + (uVar5 - 1));
    if (uVar4 == 0) {
      do {
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        len = uVar5;
        uVar6 = uVar7;
        if ((i2c[1] & 0x10) == 0) break;
        coproc_moveto_Data_Memory_Barrier(buffer);
        i2c[4] = (uint)pbVar3[1];
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        len = uVar5 + 1;
        uVar6 = uVar7 - 1;
        if ((i2c[1] & 0x10) == 0) break;
        coproc_moveto_Data_Memory_Barrier(buffer);
        i2c[4] = (uint)pbVar3[2];
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        len = uVar5 + 2;
        uVar6 = uVar7 - 2;
        if ((i2c[1] & 0x10) == 0) break;
        coproc_moveto_Data_Memory_Barrier(buffer);
        i2c[4] = (uint)pbVar3[3];
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        len = uVar5 + 3;
        uVar6 = uVar7 - 3;
        if ((i2c[1] & 0x10) == 0) break;
        pbVar3 = pbVar3 + 4;
        uVar7 = uVar7 - 4;
        coproc_moveto_Data_Memory_Barrier(buffer);
        uVar5 = uVar5 + 4;
        i2c[4] = (uint)*pbVar3;
        coproc_moveto_Data_Memory_Barrier(buffer);
joined_r0x00036c4c:
        len = uVar5;
        uVar6 = uVar7;
      } while (uVar7 != 0);
      goto LAB_00036b88;
    }
    if (uVar4 != 1) {
      if (uVar4 != 2) {
        coproc_moveto_Data_Memory_Barrier(buffer);
        coproc_moveto_Data_Memory_Barrier(buffer);
        if ((i2c[1] & 0x10) == 0) goto LAB_00036b88;
        pbVar3 = pbVar3 + 1;
        uVar5 = uVar5 + 1;
        coproc_moveto_Data_Memory_Barrier(buffer);
        i2c[4] = (uint)*pbVar3;
        coproc_moveto_Data_Memory_Barrier(buffer);
        uVar7 = uVar7 - 1;
      }
      coproc_moveto_Data_Memory_Barrier(buffer);
      coproc_moveto_Data_Memory_Barrier(buffer);
      len = uVar5;
      uVar6 = uVar7;
      if ((i2c[1] & 0x10) == 0) goto LAB_00036b88;
      pbVar3 = pbVar3 + 1;
      uVar5 = uVar5 + 1;
      uVar7 = uVar7 - 1;
      coproc_moveto_Data_Memory_Barrier(buffer);
      i2c[4] = (uint)*pbVar3;
      coproc_moveto_Data_Memory_Barrier(buffer);
    }
    coproc_moveto_Data_Memory_Barrier(buffer);
    coproc_moveto_Data_Memory_Barrier(buffer);
    len = uVar5;
    uVar6 = uVar7;
    if ((i2c[1] & 0x10) != 0) {
      pbVar3 = pbVar3 + 1;
      uVar7 = uVar7 - 1;
      coproc_moveto_Data_Memory_Barrier(buffer);
      uVar5 = uVar5 + 1;
      i2c[4] = (uint)*pbVar3;
      coproc_moveto_Data_Memory_Barrier(buffer);
      goto joined_r0x00036c4c;
    }
  } while( true );
}

undefined4 i2c_read_bytes(uint buffer,uint data_len)
{
  undefined4 result;
  undefined *puVar1;
  uint uVar2;
  uint uVar3;
  int iVar4;
  uint *i2c;
  
  i2c = I2C1_address;
  coproc_moveto_Data_Memory_Barrier(buffer);
  coproc_moveto_Data_Memory_Barrier(buffer);
  coproc_moveto_Data_Memory_Barrier(buffer);
                    /* clear FIFO */
  *I2C1_address = *I2C1_address | 0x20;
  coproc_moveto_Data_Memory_Barrier(buffer);
                    /* clear Status */
  i2c[1] = 0x302;
                    /* data length */
  i2c[2] = data_len;
                    /* start READ transfer */
  *i2c = 0x8081;
                    /* check transfer DONE */
  uVar3 = i2c[1] & 2;
                    /* while not done */
  if (uVar3 == 0) {
    do {
      if ((i2c[1] & 0x20) != 0) {
        puVar1 = (undefined *)(buffer + (uVar3 - 1));
        iVar4 = data_len + uVar3;
        do {
          uVar3 = uVar3 + 1;
                    /* read byte from FIFO */
          puVar1 = puVar1 + 1;
          *puVar1 = (char)i2c[4];
          data_len = iVar4 - uVar3;
        } while ((i2c[1] & 0x20) != 0);
      }
    } while ((i2c[1] & 2) == 0);
  }
  else {
    uVar3 = 0;
  }
  if (data_len != 0) {
    uVar2 = data_len & 7;
    puVar1 = (undefined *)(buffer + (uVar3 - 1));
    if (uVar2 != 0) {
      if (uVar2 != 1) {
        if (uVar2 != 2) {
          if (uVar2 != 3) {
            if (uVar2 != 4) {
              if (uVar2 != 5) {
                if (uVar2 != 6) {
                  uVar3 = data_len;
                  if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
                  puVar1 = puVar1 + 1;
                  *puVar1 = (char)i2c[4];
                  data_len = data_len - 1;
                }
                uVar3 = data_len;
                if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
                data_len = data_len - 1;
                puVar1 = puVar1 + 1;
                *puVar1 = (char)i2c[4];
              }
              uVar3 = data_len;
              if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
              data_len = data_len - 1;
              puVar1 = puVar1 + 1;
              *puVar1 = (char)i2c[4];
            }
            uVar3 = data_len;
            if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
            data_len = data_len - 1;
            puVar1 = puVar1 + 1;
            *puVar1 = (char)i2c[4];
          }
          uVar3 = data_len;
          if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
          data_len = data_len - 1;
          puVar1 = puVar1 + 1;
          *puVar1 = (char)i2c[4];
        }
        uVar3 = data_len;
        if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
        data_len = data_len - 1;
        puVar1 = puVar1 + 1;
        *puVar1 = (char)i2c[4];
      }
      uVar3 = data_len;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      data_len = data_len - 1;
      puVar1 = puVar1 + 1;
      *puVar1 = (char)i2c[4];
      if (data_len == 0) goto LAB_000370f8;
    }
    do {
      uVar3 = data_len;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      puVar1[1] = (char)i2c[4];
      uVar3 = data_len - 1;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      buffer = i2c[4];
      puVar1[2] = (char)buffer;
      uVar3 = data_len - 2;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      puVar1[3] = (char)i2c[4];
      uVar3 = data_len - 3;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      puVar1[4] = (char)i2c[4];
      uVar3 = data_len - 4;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      puVar1[5] = (char)i2c[4];
      uVar3 = data_len - 5;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      puVar1[6] = (char)i2c[4];
      uVar3 = data_len - 6;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      puVar1[7] = (char)i2c[4];
      uVar3 = data_len - 7;
      if ((i2c[1] & 0x20) == 0) goto LAB_000370fc;
      data_len = data_len - 8;
      puVar1 = puVar1 + 8;
      *puVar1 = (char)i2c[4];
    } while (data_len != 0);
  }
LAB_000370f8:
  uVar3 = 0;
LAB_000370fc:
  coproc_moveto_Data_Memory_Barrier(buffer);
  coproc_moveto_Data_Memory_Barrier(buffer);
                    /* no ACK error? */
  if ((i2c[1] & 0x100) == 0) {
    coproc_moveto_Data_Memory_Barrier(buffer);
    coproc_moveto_Data_Memory_Barrier(buffer);
                    /* no timeout error? */
    if ((i2c[1] & 0x200) == 0) {
                    /* ok */
      if (uVar3 == 0) {
        result = 0;
      }
      else {
                    /* send error */
        result = 4;
      }
    }
    else {
      result = 2;
    }
  }
  else {
    result = 1;
  }
  coproc_moveto_Data_Memory_Barrier(result);
  coproc_moveto_Data_Memory_Barrier(result);
  coproc_moveto_Data_Memory_Barrier(result);
  *i2c = *i2c | 2;
  coproc_moveto_Data_Memory_Barrier(result);
  return result;
}
```
Interesting to see here is I2C is all done by directly communicating with the low-level IO not via the SMBus driver.

# Debug tracing
Getting a sense of what the software was doing I created a couple of debug scripts that tell GDB to emit a trace the moment a breakpoint is hit and then continues.
```
break *0x34ee20
commands
    silent
    printf "\nRB: "
    p /tz$r10
    printf "==========\n"
    cont
end
break *0x38cf0
commands
    silent
    printf "GET: "
    p /tz$r0
    cont
end
break *0x38bcc
commands
    silent
    printf "SET: "
    p /tz$r1
    cont
end
break *0x38c7c
commands
    silent
    printf "CLR: "
    p /tz$r1
    cont
end
```
This produced the following output for the GeekReader instructions for PEEK/POKE/OUT/INP. I added aditional clarifications to this as part of my analysis.

## GR /s1 /peek 0x4010
```
// FIRST LATCH                  .432 1... LLWM RCCC .I.. .... .... - Order L1,L2,CS12,CS1,CS2    
// ----------------------------------------------------------------
SET: $442 = 0x0f71a800 - 0b0000 1111 0111 0001 1010 1000 0000 0000 - slot1,memrq,nowr,rd,cs1
CLR: $443 = 0x00825400 - 0b0000 0000 1000 0010 0101 0100 0000 0000 - inverse, xor 0ff3fc00
SET: $444 = 0x00080000 - 0b0000 0000 0000 1000 0000 0000 0000 0000 - L1 set
CLR: $445 = 0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing

// SECOND LATCH                 AAAA AAAA LLAA AAAA AADD DDDD   DD
// ----------------------------------------------------------------
SET: $446 = 0x04004000 - 0b0000 0100 0000 0000 0100 0000 0000 0000 - 0x4010 0x00
CLR: $447 = 0x0bf3bc00 - 0b0000 1011 1111 0011 1011 1100 0000 0000 - inverse, xor 0ff3fc00
GET: $448 = 0xc40843ff - 0b1100 0100 0000 1000 0100 0011 1111 1111 - 0x4010 0xff
CLR: $449 = 0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing
SET: $450 = 0x00040000 - 0b0000 0000 0000 0100 0000 0000 0000 0000 - L2 set

// read seven times             AAAA AAAA LLAA AAAA AADD DDDD   DD
// ----------------------------------------------------------------
GET: $451 = 0xc40c410f - 0b1100 0100 0000 1100 0100 0001 0000 1111 - 0x4010 0x43 
GET: $452 = 0xc40c410f - 0b1100 0100 0000 1100 0100 0001 0000 1111 - 0x4010 0x43 
GET: $453 = 0xc40c410f - 0b1100 0100 0000 1100 0100 0001 0000 1111 - 0x4010 0x43 
GET: $454 = 0xc40c410f - 0b1100 0100 0000 1100 0100 0001 0000 1111 - 0x4010 0x43 
GET: $455 = 0xc40c410f - 0b1100 0100 0000 1100 0100 0001 0000 1111 - 0x4010 0x43 
GET: $456 = 0xc40c410f - 0b1100 0100 0000 1100 0100 0001 0000 1111 - 0x4010 0x43 
GET: $457 = 0xc40c410f - 0b1100 0100 0000 1100 0100 0001 0000 1111 - 0x4010 0x43 

// signal done?
// ----------------------------------------------------------------
CLR: $458 = 0x000c0000 - 0b0000 0000 0000 1100 0000 0000 0000 0000 - L1 + L2 reset
```
## GR /s1 /poke 0x4010 0xaa
```
// FIRST LATCH                 .432 1... LLWM RCCC .I             - Order L1,L2,CS12,CS1,CS2    
// ----------------------------------------------------------------
SET: $1 =  0x0f732800 - 0b0000 1111 0111 0011 0010 1000 0000 0000 - slot1,memrq,wr,nord,cs1
CLR: $2 =  0x0080d400 - 0b0000 0000 1000 1100 1101 0100 0000 0000 - inverse, xor 0ff3fc00
SET: $3 =  0x00080000 - 0b0000 0000 0000 1000 0000 0000 0000 0000 - L1 set
CLR: $4 =  0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing

// SECOND LATCH                AAAA AAAA LLAA AAAA AADD DDDD   DD
// ----------------------------------------------------------------
SET: $5 =  0x04004000 - 0b0000 0100 0000 0000 0100 0000 0000 0000 - 0x4010 0x00 - 
CLR: $6 =  0x0bf3bc00 - 0b0000 1011 1111 0011 1011 1100 0000 0000 - inverse
CLR: $7 =  0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing
SET: $8 =  0x00040000 - 0b0000 0000 0000 0100 0000 0000 0000 0000 - L2 set

// SET VALUE
// ----------------------------------------------------------------
CLR: $9 =  0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing
SET: $10 = 0x0002a800 - 0b0000 0000 0000 0010 1010 1000 0000 0000 - 0x00aa 0x00 - 
CLR: $11 = 0x0ff15400 - 0b0000 1111 1111 0001 1001 0100 0000 0000 - inverse, xor 0ff3fc00
CLR: $12 = 0x00080000 - 0b0000 0000 0000 1000 0000 0000 0000 0000 - L1 reset

// 9 times clear
// ----------------------------------------------------------------
CLR: $13 = 0x00000000
CLR: $14 = 0x00000000
CLR: $15 = 0x00000000
CLR: $16 = 0x00000000
CLR: $17 = 0x00000000
CLR: $18 = 0x00000000
CLR: $19 = 0x00000000
CLR: $20 = 0x00000000
CLR: $21 = 0x00000000

// FIRST LATCH                  432 1    LLWM RCCC I              - Order L1,L2,CS12,CS1,CS2
// ----------------------------------------------------------------
SET: $22 = 0x0f732800 - 0b0000 1111 0111 0011 0010 1000 0000 0000 - slot1,memrq,wr,nord,cs1
CLR: $23 = 0x0080d400 - 0b0000 0000 1000 0000 1101 0100 0000 0000 - inverse
CLR: $24 = 0x00040000 - 0b0000 0000 0000 0100 0000 0000 0000 0000 - L2 reset
```
## GR /INP 0x10
```
// FIRST LATCH                   .432 1... LLWM RCCC .I.. .... .... - Order L1,L2,CS12,CS1,CS2
// ----------------------------------------------------------------
SET: $4544 = 0x0ff0fc00 - 0b0000 1111 1111 0000 1111 1100 0000 0000 - noslot, nowr, rd, iorq 
CLR: $4545 = 0x00030000 - 0b0000 0000 0000 0011 0000 0000 0000 0000 - inverse, xor 0ff3fc00
SET: $4546 = 0x00080000 - 0b0000 0000 0000 1000 0000 0000 0000 0000 - L1
CLR: $4547 = 0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 -

// SECOND LATCH                  AAAA AAAA LLAA AAAA AADD DDDD   DD
// ----------------------------------------------------------------
SET: $4548 = 0x00004000 - 0b0000 0000 0000 0000 0100 0000 0000 0000 - 0x10
CLR: $4549 = 0x0ff3bc00 - 0b0000 1111 1111 0011 1011 1100 0000 0000 - inverse, xor 0ff3fc00
CLR: $4550 = 0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing
SET: $4551 = 0x00040000 - 0b0000 0000 0000 0100 0000 0000 0000 0000 - L2

// read seven times              AAAA AAAA LLAA AAAA AADD DDDD   DD
// ----------------------------------------------------------------
GET: $4552 = 0xc00c43ff - 0b1100 0000 0000 1100 0100 0011 1111 1111 - 0x0010 0xff
GET: $4553 = 0xc00c43ff - 0b1100 0000 0000 1100 0100 0011 1111 1111 - 0x0010 0xff
GET: $4554 = 0xc00c43ff - 0b1100 0000 0000 1100 0100 0011 1111 1111 - 0x0010 0xff
GET: $4555 = 0xc00c43ff - 0b1100 0000 0000 1100 0100 0011 1111 1111 - 0x0010 0xff
GET: $4556 = 0xc00c43ff - 0b1100 0000 0000 1100 0100 0011 1111 1111 - 0x0010 0xff
GET: $4557 = 0xc00c43ff - 0b1100 0000 0000 1100 0100 0011 1111 1111 - 0x0010 0xff
GET: $4558 = 0xc00c43ff - 0b1100 0000 0000 1100 0100 0011 1111 1111 - 0x0010 0xff

// signal done
// ----------------------------------------------------------------
CLR: $4559 = 0x000c0000 - 0b0000 0000 0000 1100 0000 0000 0000 0000 - L1+2 reset
```
## GR /OUTP 0x10 0x55
```
// FIRST LATCH                    432 1... LLWM RCCC .I.. .... .... - Order L1,L2,CS12,CS1,CS2
// ----------------------------------------------------------------
SET: $4937 = 0x0ff27c00 - 0b0000 1111 1111 0010 0111 1100 0000 0000 - noslot, wr, nord, iorq
CLR: $4938 = 0x00018000 - 0b0000 0000 0000 0001 1000 0000 0000 0000 - inverse, xor 0ff3fc00
SET: $4939 = 0x00080000 - 0b0000 0000 0000 1000 0000 0000 0000 0000 - L1 set
CLR: $4940 = 0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing

// SECOND LATCH                  AAAA AAAA LLAA AAAA AADD DDDD   DD
// ----------------------------------------------------------------
SET: $4941 = 0x00004000 - 0b0000 0000 0000 0000 0100 0000 0000 0000 - 0x10
CLR: $4942 = 0x0ff3bc00 - 0b0000 1111 1111 0011 1011 1100 0000 0000 - inverse
CLR: $4943 = 0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing
SET: $4944 = 0x00040000 - 0b0000 0000 0000 0100 0000 0000 0000 0000 - L2

// SET VALUE
// ----------------------------------------------------------------
CLR: $4945 = 0x00000000 - 0b0000 0000 0000 0000 0000 0000 0000 0000 - do nothing
SET: $4946 = 0x00015400 - 0b0000 0000 0000 0001 0101 0100 0000 0000 - 0x0055 0x00
CLR: $4947 = 0x0ff2a800 - 0b0000 1111 1111 0010 1010 1000 0000 0000 - inverse,xor 0ff3fc00
CLR: $4948 = 0x00080000 - 0b0000 0000 0000 1000 0000 0000 0000 0000 - L1 reset

// 9 times clear
CLR: $4949 = 0x00000000
CLR: $4950 = 0x00000000
CLR: $4951 = 0x00000000
CLR: $4952 = 0x00000000
CLR: $4953 = 0x00000000
CLR: $4954 = 0x00000000
CLR: $4955 = 0x00000000
CLR: $4956 = 0x00000000
CLR: $4957 = 0x00000000

// FIRST LATCH                   .432 1... LLWM RCCC I              - Order L1,L2,CS12,CS1,CS2
SET: $4958 = 0x0ff27c00 - 0b0000 1111 1111 0010 0111 1100 0000 0000 - noslot, wr, nord, nomem
CLR: $4959 = 0x00018000 - 0b0000 0000 0000 0001 1000 0000 0000 0000 - inverse
CLR: $4960 = 0x00040000 - 0b0000 0000 0000 0100 0000 0000 0000 0000 - L2 reset
```
There are a number of lines marked as 'do nothing'. Clearing the GPIO pins is done via setting its clear bit to 1. When you do a clear with 0 then this essentially doesn't do anything. Similary with additional get pin request. Without these you get read and write errors when communicating with cartridges. So I believe this is done to slow down access and to wait until signals have settled. The RPI is much faster then the MSX was plus there are in-between bus-driver ICs that buffer the cartridge signals before being fed into the RPI GPIO pins.

Also interesting to see is the latching mechanism. The GPIO bus is used for two kinds of traffic. Control-line traffic and Address+Data traffic. The control lines select the right physical slot, set it to read or write, select if it's an IO request or a memory request, etc. The Address+Data traffic carry the 16-bits address and the 8-bits value. Note that with a write the value is carried by the lower byte of the address lines in the set value sequence. 

# The results
Based on the above I got a good sense on what was going on.
## I2C
The following IC's are present that are wired to the MSXVR hardware:
### Joysticks
```
Address:    0x20
Device:     MCP23017
Register:   0x00 = IODIRA = 0x3f (bits 0-5 input)
Register:   0x01 = IODIRB = 0x3f (bits 0-5 input)
Register:   0x0C = GPUBA = 0x3f (bits 0-5 pull-ups)
Register:   0x0D = GPUBB = 0x3f (bits 0-5 pull-ups)
Register:   0x12 = GPIOA = Joystick A
Register:   0x13 = GPIOB = Joystick B
    bit 0 - UP 
    bit 1 - DOWN 
    bit 2 - LEFT 
    bit 3 - RIGHT 
    bit 4 - TRG1 
    bit 5 - TRG2
```
### LEDs + relais
```
Address:    0x21
Device:     MCP23017
Register:   0x00 = IODIRA = 0x00 (all output)
Register:   0x01 = IODIRB = 0x0F (lower nibble is input, rest output)
Register:   0x0D = GPUBB = 0x0F (lower nibble pull-ups active)

Register:   0x12 = GPIOA
    4CKF 321P
    C = caps-lock
    K = kana
    P = pause
    F = FDD
    1 = UD1
    2 = UD2
    3 = UD3
    4 = UD4

Register:   0x13 = GPIOB 
    XX1S PRSV
    1 = relais 1    (output, inverse polarity)
    S = VCC SLOT    (output, inverse polarity)
    P = Power (input, inverse polarity, pull-ups on)
    R = Reset (input, inverse polarity, pull-ups on)
    S = Pause (input, inverse polarity, pull-ups on)
    V = 5V off (input, inverse polarity, pull-ups on)

    vcc - off:      1101 1111
    vcc - on, rest: 1100 1111
```
### General purpose 16-bits input/output port
```
Address:    0x22
Device:     MCP23017
Register:   0x00 = IODIRA = 0 (all output)
Register:   0x01 = IODIRB = 0 (all output)
Register:   0x0C = GPUBA
Register:   0x0D = GPUBB
Register:   0x12 = GPIOA - bit 0-7
Register:   0x13 = GPIOB - bit 8-15

Address:    0x23
Device:     MCP23017
Register:   0x00 = IODIRA = 0 (all output)
Register:   0x01 = IODIRB = 0 (all output)
Register:   0x0C = GPUBA
Register:   0x0D = GPUBB
Register:   0x12 = GPIOA - bit 16-23
Register:   0x13 = GPIOB - bit 24-31
```
### Additional power switches?
```
Address:    0x24
Device:     MCP23017
Register:   0x0a, 0x20 = IOCON = SEQOP (sequential operation disabled)
Register:   0x00, 0xff = IODIRA (all input)
Register:   0x01, 0x00 = IODIRB (all out)
Register:   0x0c, 0xff = GPUBA (all pull-ups)
Register:   0x0d, 0x00 = GPUBB (no pull/up/down)
Register:   0x12 = GPIOA - not used?
Register:   0x13 = GPIOB
    bit 0 - not used
    bit 1 - 0x02 / 0xfd - *
    bit 2 - 0x04 / 0xfb - *
    bit 3 - 0x08 / 0xf7 - *
    bit 4 - 0x10 / 0xef - *
    bit 5 - 0x20 / 0xdf - *
    bit 6 - 0x40 / 0xbf - +/- 12V
    bit 7 - 0x80 / 0x7f - *

    ON:   0xFE - 0b11111110 (bit 6 is 0b1) r24
          0xCF - 0b11001111 (bit 5 and 4 is 0b0) r21
    OFF:  0xBE - 0b10111110 (bit 6 is 0b0) r24
          0xDF - 0b11011111 (bit 5 is 0b0) r21

VCC ON:
========
pi@msxvr:~ $ i2cdump -y -r 0-31 1 0x21
No size specified (using byte-data access)
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: XX 0f 00 00 00 00 00 00 00 00 20 20 00 0f 00 00    X?........  .?..
10: 00 00 00 cf 00 c0 00 00 00 00 00 00 00 00 00 00    ...?.?..........
pi@msxvr:~ $ i2cdump -y -r 0-31 1 0x24
No size specified (using byte-data access)
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: XX 00 00 00 00 00 00 00 00 00 20 20 ff 00 00 00    X.........  ....
10: 00 00 ff fe 00 fe 00 00 00 00 00 00 00 00 00 00    ...?.?..........
pi@msxvr:~ $
VCC OFF:
=========
pi@msxvr:~ $ i2cdump -y -r 0-31 1 0x21
No size specified (using byte-data access)
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: XX 0f 00 00 00 00 00 00 00 00 20 20 00 0f 00 00    X?........  .?..
10: 00 00 00 df 00 d0 00 00 00 00 00 00 00 00 00 00    ...?.?..........
pi@msxvr:~ $ i2cdump -y -r 0-31 1 0x24
No size specified (using byte-data access)
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: XX 00 00 00 00 00 00 00 00 00 20 20 ff 00 00 00    X.........  ....
10: 00 00 ff be 00 be 00 00 00 00 00 00 00 00 00 00    ...?.?..........
```
### EEPROM
```
Device: 0x50
Type:   CAT24C512 - EEPROM - 512Kbit - 64KB
Write 16 bits start address
Read bytes or range of bytes from that address
```
### Stereo Class-D Audio Amplifier
```
Device: 0x58
TPA2016D2 2.8-W/Ch Stereo Class-D Audio Amplifier With Dynamic Range Compression and Automatic Gain Control
Defaults set by MSXVR:
debug_print("SLOTMIXER_SETREG(%x)=%x",1,0xe3);
debug_print("SLOTMIXER_SETREG(%x)=%x",2,1);
debug_print("SLOTMIXER_SETREG(%x)=%x",3,1);
debug_print("SLOTMIXER_SETREG(%x)=%x",4,0);
debug_print("SLOTMIXER_SETREG(%x)=%x",5,0);
debug_print("SLOTMIXER_SETREG(%x)=%x",6,0x20);
debug_print("SLOTMIXER_SETREG(%x)=%x",7,3);
```