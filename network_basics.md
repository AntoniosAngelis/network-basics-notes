# Network Basics Notes

## IP Address
An IP address identifies a device in a network.

Example:
- 192.168.1.10 = private IP address
- 8.8.8.8 = public DNS server from Google

## Private vs Public IP
Private IP addresses are used inside local networks.

Common private ranges:
- 10.0.0.0 - 10.255.255.255
- 172.16.0.0 - 172.31.255.255
- 192.168.0.0 - 192.168.255.255

Public IP addresses are used on the internet.

## Ports
Ports identify services running on a system.

Examples:
- 22 = SSH
- 53 = DNS
- 80 = HTTP
- 443 = HTTPS

## DNS
DNS translates domain names into IP addresses.

Example:
google.com → IP address

## HTTP and HTTPS
HTTP is used for websites.

HTTPS is the secure version of HTTP and uses encryption.

## TCP and UDP
TCP is reliable and connection-based.

UDP is faster but does not guarantee delivery.

Examples:
- TCP: HTTP, HTTPS, SSH
- UDP: DNS, video streaming, gaming

## OSI Model
The OSI model explains how network communication works.

1. Physical
2. Data Link
3. Network
4. Transport
5. Session
6. Presentation
7. Application

## Basic Network Commands

```bash
ping google.com
