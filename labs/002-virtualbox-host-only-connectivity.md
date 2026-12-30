# Lab 002 — VirtualBox Host-Only Connectivity

## Objective
Restore two-way connectivity while keeping the Windows 11 VM isolated from the internet.

## Environment
Windows 11 guest, Oracle VirtualBox, host-only network.

## Troubleshooting
- Guest-to-host ping worked; host-to-guest ping timed out.
- Confirmed both devices were on the same subnet.
- Allowed inbound ICMPv4 echo requests from the host only.
- Left Windows Firewall enabled and the network profile set to Public.

## Results
- Host to guest: 4/4 replies.
- Guest to host: 4/4 replies.
- Internet access: unavailable in verification checks.

## Lesson learned
Test in both directions, limit firewall exceptions to required traffic, and verify that isolation still works after the fix.
