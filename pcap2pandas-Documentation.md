### Initial parsing with scapy in `_iter_pcap_dict`

The process of converting a pcap to a pandas Dataframe in netml begins with reading the pcap file with [scapy](https://scapy.readthedocs.io/en/latest/index.html), a python program that supports a variety of operations on network packets. In this case, netml takes the given pcap and converts each packet into a scapy Packet object (documentation [here](https://scapy.readthedocs.io/en/latest/api/scapy.packet.html)) This object contains information on the packet that will be used to populate the Dataframe.

After reading the packets with scapy, netml iterates through the packets and creates a dictionary for each packet with the following keys:

- `time` (epoch time of the packet)
- `datetime` (datetime of the packet, derived from epoch time)
- `length` (packet length)
- `mac_dst` (destination MAC address)
- `mac_src` (source MAC address)
- `ip_dst` (destination IP)
- `ip_src` (source IP)
- `protocol` (protocol)
- `port_dst` (destination port)
- `port_src` (destination source)
- `is_dns` (whether the packet is DNS traffic)
- `dns_query` (whether the packet is a DNS query)
- `dns_resp` (whether the packet is a DNS response)

For each packet, this dictionary is populated with the appropriate values for that packet. The information is obtained from the scapy representation of the packet.

### Additional parsing in `_pcap2pandas`

After parsing the pcap with scapy, netml converts the dictionaries generated with `_iter_pcap_dict` into a pandas Dataframe. Then, the following additional columns were added:
- `ip_dst_int` (source IP as an integer)
- `ip_src_int` (destination IP as an integer)
- `mac_dst_int` (destination MAC address as an integer)
- `mac_src_int` (source MAC address as an integer)
- `time_normed` (time of the packet compared to the first packet in the pcap)

The resulting Dataframe is the output of `PCAP.pcap2pandas()`.