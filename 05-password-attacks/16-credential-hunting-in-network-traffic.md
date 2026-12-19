## Credential Hunting in Network Traffic

1. clone [PCredz](https://github.com/lgandx/PCredz).

```
git clone https://github.com/lgandx/PCredz.git
```

2. inside the repository, install dependencies.

```
cd PCredz

sudo apt install python3-venv python3-dev libpcap-dev build-essential -y

python3 -m venv .venv

source .venv/bin/activate

pip install pcapy-ng
```

3. run pcredz to analyze the provided pcap file.

```
./Pcredz -f ../demo.pcapng -t -o ../pcredz-results
```

`-f` - analyze a pcap file

`-t` - display timestamps

`-o` - specify output directory

4. filter ftp packets to search for the filename downloaded.

<p align="center">
  <img src="screenshots/ftp-packet-filter.png" alt="ftp-packet-filter.png" width="1000">
</p>

5. search packet contents for credit card information, case-insensitively. starting with filtering "credit".

<p align="center">
  <img src="screenshots/frame-contains-credit.png" alt="frame-contains-credit.png" width="1000">
</p>

no results...

6. try a different word, like "card".

<p align="center">
  <img src="screenshots/frame-contains-card.png" alt="frame-contains-card.png" width="1000">
</p>