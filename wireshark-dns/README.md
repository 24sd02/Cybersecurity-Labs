# DNS Packet Analysis with Wireshark

I captured a DNS lookup for `collin.edu` and used Wireshark to see what my computer asked for and what the DNS resolver returned.

## Why I did this lab

I wanted to see what happens between typing a domain name and getting an IP address back. Matching the query to its reply helped me understand where the addresses in `nslookup` came from. If a website fails to load, I can use the same check to see whether DNS returned an address before investigating the connection to the web server.

## How I captured it

1. I started a Wireshark capture on my Wi-Fi interface.
2. In PowerShell, I ran `nslookup -type=A collin.edu 1.1.1.1`. An **A record** maps a name to an IPv4 address.
3. I stopped the capture and applied the display filter `dns.qry.name == "collin.edu"`.

## Wireshark results

![Wireshark showing the DNS query, response, and expanded Answers section](wireshark-collin-dns.webp)

| Packet | What I found |
| --- | --- |
| `8679` | My computer asked the resolver at `1.1.1.1` for the A records for `collin.edu`. |
| `8750` | The resolver replied about 13 ms later with three IPv4 addresses: `34.236.193.193`, `52.73.2.219`, and `3.209.26.193`. |

Both packets share transaction ID `0x0003`. Wireshark also shows **Request In: 8679** in the response details, which links the reply back to the original query.

## PowerShell output

![PowerShell showing nslookup returning three IPv4 addresses for collin.edu](nslookup-collin.webp)

The same three addresses appear in the terminal output and the Wireshark **Answers** section.
