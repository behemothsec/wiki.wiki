tcpdump is a fantastic tool for obtaining vision on what is going on in a network or particularly what is being transmitted between hosts.

**USAGE FOR CAPTURING:**

tcpdump -i eth0 -w attackpcap

-Will capture all data transmitted to and from the eth0 interface and write to a pcap file labeled "attackpcap" for review.

**USAGE FOR READING:**

tcpdump -r xss.pcap -nnttttA | more

-r = read pcapfile
-nn = Don't convert addresses (i.e., host addresses, port numbers, etc.) to names.
-tttt = Print a delta (micro-second resolution) between current and first line on each dump line.
-A = Print each packet (minus its link level header) in ASCII. Handy for capturing web pages.
| more = Ability to scroll down through pcap file.

Useful Link = http://www.tcpdump.org/tcpdump_man.html