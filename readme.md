# Another NDP Proxy(andpp)
Turn a none routeable ipv6 subnet to routeable

This will be a replacement for https://github.com/google/ndprbrd and https://github.com/DanielAdolfsson/ndppd

Hope you guys can give it a try!

# Requirements
1. Python 3.x
2. Scapy
3. Google Fire

## For conda
```bash
conda create -n andpp python
conda activate andpp
pip install fire scapy
```

## For Debian
```bash
sudo aptitude install python3-fire python3-scapy
```

# Usage
Run the script from the command line, providing necessary parameters:

```bash
sudo python3 andpp.py outer_iface proxy_net_prefix

# you can add to your cron table by crontab -e like:
# @reboot sleep 120; sudo python3 ~/projects/andpp/andpp.py eth0 2a03:dddd:a11f:
```

## Parameters
outer_iface:

    The outer interface to use (e.g., ens11 or eth0). get from:
```bash
    ip link
```

proxy_net_prefix: 

    How the addresses to answer for begin (e.g., 2001:db8:1:2:). You get it from your ISP.

    It is compared as plain text: write 2001:db8:1:2: and not 2001:db8:1:2::/64, which matches nothing.

The same text is in `python3 andpp.py --help`. The Ethernet addresses are found by the script itself.
