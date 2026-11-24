# Remote Access (Tailscale)

Tailscale builds a private, encrypted network between your own devices, so you can reach the home apps without opening them to the internet.

## How to set it up
1. Install Tailscale on the server from the official repository and sign in.
2. Turn the server into a **subnet router** for your home network, so your phone can reach the home apps from anywhere.
3. Optionally make it an **exit node**, so your phone's traffic can go through home when you want it to.
4. Approve the subnet route and exit node in the Tailscale admin console.
5. Install Tailscale on your phone and sign in with the same account.

## Ad blocking on the go
In the Tailscale admin console, set the Pi-hole as the network's DNS server. Your phone then blocks ads on mobile data too, see [[Homelab-Pi-hole]].
