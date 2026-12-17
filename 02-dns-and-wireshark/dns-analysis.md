### DNS traffic Analysis Using Wireshark

## 1. Project Overview
In this project, I Captured and analyzed DNS traffic using wireshark on a Windows 10 computer.
the goal was to understand how DNS queries and responses work and how domain names are resolved into IP addresses.
## 2.Tools Used
- wire shark
- Npcap
- Windows Command Prompt
- nslookup
## 3. Practical tasks
  DNS Query and Responses
  I used the following wireshark display filters :
  ```text dns.flags.response == 0 ```

  to display DNS queries.
  and :
    ```text dns.flags.response == 1 ```

  to display DNS responses.

  ## DNS record Analysis
  I examined an A record and identified the following information :

  - Domain NAME:
      sea-2.frontdoor.licensing.commerce.microsoft.com
    -record type : A
  - TTL : 20 SECONDS
DNS cache :
I learned about DNS caching and tested the following commands :

    ```cmd ipconfig / displaydns
        ipconfig /flushdns
        nslookup goole.com
        ipconfig /all
    ```
## Key Concepts Learned :
-DNS query and DNS response
- DNS A records
- TTL (time to live)
- DNS cache
- Source IP and Destination IP
- DNS Server and Default gateway

## 5.conclusion 
this practical exercise helped me understand how DNS works and how to inspect DNS traffic using wireshark.


    
    
