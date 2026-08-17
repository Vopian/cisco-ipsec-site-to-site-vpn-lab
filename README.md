# cisco-ipsec-site-to-site-vpn-lab
Cisco IPSec site-to-site VPN lab with GNS3, Cisco vIOS, NAT, ACLs, CoPP and Wireshark.
# Cisco IPSec Site-to-Site VPN Lab

This repository documents a controlled Cisco IPSec site-to-site VPN lab built in GNS3.

The lab was completed as part of my **Network Security** studies at Folkuniversitetet and focused on encrypted communication between two separate LAN environments over an untrusted WAN segment.

## Lab Goal

The goal of this lab was to build, configure, secure, and verify a site-to-site IPSec VPN between two Cisco vIOS routers.

The lab focused on:

* Site-to-site IPSec VPN design
* Cisco vIOS router configuration
* IKE Phase 1 negotiation
* IPSec Phase 2 transform sets
* NAT and NAT exemption
* VPN traffic ACLs
* WAN filtering
* Control Plane Policing
* Wireshark verification of encrypted ESP traffic
* Basic security testing with Nmap and hping3

## Lab Environment

The lab was built in GNS3 using a fully virtualized network.

Main components:

* Two Cisco vIOS routers
* Two separate LAN networks
* Debian-based Linux clients
* Ethernet switches
* GNS3 NAT node acting as an untrusted WAN/Internet segment
* Wireshark for packet analysis
* Nmap for port scanning
* hping3 for ICMP flood testing

## Network Design

The topology used two separate internal LANs connected through a shared WAN segment.

The WAN segment was treated as untrusted. The purpose of the IPSec tunnel was to protect traffic between the two internal networks so that communication could pass securely through the WAN.

The lab included:

* One LAN behind Router 1
* One LAN behind Router 2
* A shared WAN/NAT segment between the routers
* Static IP addressing for internal clients
* DHCP-based addressing on WAN-facing router interfaces
* NAT for general internet access
* NAT exemption for VPN traffic

## What I Configured

* Cisco vIOS router interfaces
* LAN and WAN interface addressing
* Static client IP addressing
* NAT overload for internet access
* NAT exemption for VPN traffic
* IKE Phase 1 policy
* Pre-shared key authentication
* IPSec transform set
* VPN traffic ACLs
* Crypto maps
* WAN interface crypto map application
* Extended ACL-based WAN filtering
* Control Plane Policing for ICMP rate limiting

## IPSec Configuration Concepts

The IPSec configuration included:

* AES-256 encryption
* SHA-based integrity protection
* Diffie-Hellman group 14
* Pre-shared key authentication
* ESP tunnel mode
* Mirrored ACL rules for interesting VPN traffic
* NAT exemption before general internet NAT

The private pre-shared key is not included in this repository.

## Verification

The VPN tunnel was verified using Cisco IOS commands and packet analysis.

Verification included:

* Testing local LAN connectivity
* Testing internet access through NAT
* Testing communication between the two LANs before IPSec
* Establishing the IPSec tunnel through matching traffic
* Verifying IKE status with `show crypto isakmp sa`
* Verifying IPSec counters with `show crypto ipsec sa`
* Confirming that encapsulation and encryption counters increased
* Capturing WAN traffic in Wireshark
* Confirming ESP traffic instead of cleartext ICMP on the WAN segment

## Security Testing

Basic security tests were performed in the controlled lab environment.

The tests included:

* WAN exposure review
* Nmap scanning against router-facing addresses
* ACL counter verification
* ICMP flood testing with hping3
* Control Plane Policing verification
* Confirming that allowed IPSec traffic continued to work after filtering

## Key Learning Outcomes

This lab helped me understand:

* How site-to-site IPSec VPNs protect traffic between networks
* How IKE and IPSec phases work together
* Why NAT exemption is required for VPN traffic
* How ACL direction and mirroring affect VPN matching
* How Wireshark can verify encrypted ESP traffic
* How WAN filtering can protect router interfaces
* Why CoPP is important for protecting router control planes
* How to combine routing, NAT, ACLs, VPNs, and traffic analysis in one lab

## Tools and Technologies

* GNS3
* Cisco vIOS
* Cisco IOS CLI
* IPSec
* IKE
* ESP
* AES-256
* SHA
* Diffie-Hellman group 14
* NAT
* ACLs
* Crypto maps
* Control Plane Policing
* Debian Linux
* Wireshark
* Nmap
* hping3
* Linux networking tools

## Security Note

This repository contains only sanitized documentation.

It does not include private keys, pre-shared keys, full router configurations, raw packet captures, real credentials, or sensitive lab artifacts.

## Status

Completed as a lab project during my Network Security studies.
