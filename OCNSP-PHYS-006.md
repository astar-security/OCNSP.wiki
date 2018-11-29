# Test WiFi security

## Scope
The common Wifi flaws are:
- Non encrypted Wifi
- Wifi encrypted with old standard (WEP, WPA)
- Wifi with weak pre-shared key
- Guest network not segmented with LAN
- Radius certificate not checked for Wifi Enterprise
- WPS enabled
- ...

## Assessment
### Wifi discovery
Disable tools which can badly interact:
```
airmon-ng check kill
```
Activate Wifi monitoring:
```
airmon-ng start wlan0
```
List available networks:
```
airodump-ng -a -M -W wlan0mon
```
Capture handshake:
```
wifi airodump-ng -a -M -W -c <CHANNEL_NUMBER> -w <OUTPUT_FILE> wlan0mon
```

### WEP Attack
``` diff
- Contribution needed
```

### WPA Attack
``` diff
- Contribution needed
```

### WPA2 Attack
``` diff
- Contribution needed
```

### WPS Attack
``` diff
- Contribution needed
```

### Wifi Enterprise Attack
``` diff
- Contribution needed
```

### Segmentation test
``` diff
- Contribution needed
```

### Captive portal evasion
``` diff
- Contribution needed
```