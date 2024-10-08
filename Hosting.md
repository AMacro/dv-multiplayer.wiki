# Hosting a Game with the Multiplayer Mod

This guide will help you set up and host a game using the Multiplayer mod. We'll walk you through each step, so don't worry if you're not tech-savvy!

## What You Need

- A computer to host the game
- The game with the Multiplayer mod installed
- Access to your router settings (we'll explain this!)

## Network Configuration

### Port Information

- Default port: 7777
- Acceptable port range: 1024 to 49151
- Protocol: UDP only
- IP versions: Compatible with both IPv4 and IPv6

## Setting Up Your Game

1. Make sure you have the game installed with the Multiplayer mod.
2. That's it! The Multiplayer mod is automatically loaded when you start the game.

## Opening Your Network (Port Forwarding)

To let others connect to your game, you need to set up port forwarding. Here's how:

1. Find your router's address:
   - On Windows: Press Win+R, type `cmd`, press Enter, then type `ipconfig` and press Enter. Look for "Default Gateway."
   - On Mac: Click the Apple menu, go to System Preferences > Network. Select your connection and look for "Router."

2. Enter this address in your web browser.

3. Log in to your router (check for a sticker on your router if you don't know the password).

4. Find "Port Forwarding" or "Virtual Server" in the settings.

5. Create a new rule with these details:
   - Protocol: UDP
   - External Port: 7777
   - Internal Port: 7777
   - Internal IP: Your computer's IP address (see "Finding Your IP Address" section)

6. Save your changes.

For visual help, search YouTube for "[Your Router Brand] port forwarding guide".

## Finding Your IP Address

### IPv4 Address
1. Visit [whatismyipaddress.com](https://whatismyipaddress.com/){:target="_blank"}
2. Look for the IPv4 address

### IPv6 Address
To check if IPv6 is available and find your IPv6 address:

1. Visit [test-ipv6.com](https://test-ipv6.com/){:target="_blank"} to check if IPv6 is available with your ISP.

2. If IPv6 is available, find your IPv6 address:

   On Windows:
   1. Press Win+R, type `cmd`, and press Enter to open Command Prompt
   2. Type `ipconfig` and press Enter
   3. Look for "IPv6 Address" under your network adapter
   4. Use the address that doesn't start with "fe80" (that's a link-local address)

   On Mac:
   1. Click the Apple menu and go to System Preferences > Network
   2. Select your active network connection
   3. Click "Advanced" and go to the "TCP/IP" tab
   4. Look for "IPv6 Address" in the list

Note: Don't use the IPv6 address shown on "what's my IP" websites, as these often display temporary addresses. The address from `ipconfig` (Windows) or System Preferences (Mac) is the correct one to use for hosting.

## Hosting Your Game

1. Start the game (the Multiplayer mod will load automatically).
2. Choose the option to host a game.
3. Select the option to make your game publicly visible.

## Joining Your Game

Thanks to the built-in server browser in the Multiplayer mod, other players can find and join your game automatically if it's set to be publicly visible.

If you want to invite specific friends:
1. Send them your public IP address (IPv4 or IPv6) and the port number (7777).
2. They can use this to connect directly to your game.

## Troubleshooting

If players can't join:
1. Ensure the game is running and set to be publicly visible.
2. Double-check your port forwarding settings.
3. Temporarily disable your firewall to test (remember to re-enable it after!).
4. Verify players are using the correct IP and port if connecting directly.

## CGNAT and Alternative Solutions

If you've tried everything and still can't host, you might be behind CGNAT (Carrier-Grade NAT). In this case, try these alternatives:

1. VPN Services - these will allow you to create private networks with friends:
   - [Hamachi](https://www.vpn.net/){:target="_blank"}
   - [ZeroTier](https://www.zerotier.com/){:target="_blank"}

2. Tunneling Services - these will allow you to host a public game:
   - [ngrok](https://ngrok.com/){:target="_blank"} (Free tier available)
   - [playit.gg](https://playit.gg/){:target="_blank"} (Free)
   - [Tailscale](https://tailscale.com/){:target="_blank"} (Free tier available)

These services create a virtual network or tunnel, allowing you to play with friends even if direct connections are blocked.

## Future Updates

We're working on making this process easier in the future. We might add:
- Automatic network configuration
- Dedicated server options

Stay tuned for updates!

## Need More Help?

If you're stuck, don't hesitate to ask for help in our Discord server:
[Multiplayer Mod Discord Channel](https://discord.com/channels/332511223536943105/1234574186161377363){:target="_blank"}

Remember, everyone was new to this once, so don't be afraid to ask questions!
