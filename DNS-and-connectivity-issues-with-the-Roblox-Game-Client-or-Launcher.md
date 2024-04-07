Recently, there has been a strange ongoing problem where the Roblox Game Client/Launcher are unable to connect to the Roblox website. You're encountering this issue if you're seeing one of these error messages whenever you launch Roblox:


<p float="left">

<img src="https://github.com/pizzaboxer/bloxstrap/assets/41478239/7dc8ca30-25ee-40a1-93e7-04a31aeea8ef" />

<img src="https://github.com/pizzaboxer/bloxstrap/assets/41478239/6f79da7b-8cc8-4ab8-9def-aa02d8d665e7" />

</p>

To confirm that this isn't being caused by some antivirus/antimalware messing with Bloxstrap, be sure to [try launching Roblox with the original boostrapper first](https://github.com/pizzaboxer/bloxstrap/wiki/Switching-between-Roblox-and-Bloxstrap).

Aside from that, **this is almost certainly an issue somewhere on Roblox's side**, or at the very least something relating to Roblox itself. We know this because Bloxstrap itself does similar connectivity checks to the Roblox website whenever it launches, and it can do them just fine. Besides, this issue has been occurring for people who don't use Bloxstrap too [[1]](https://devforum.roblox.com/t/bug-on-macos-preventing-users-from-opening-up-roblox/2911331) [[2]](https://devforum.roblox.com/t/dnsresolve-error/520878/6?u=xtremeguy2256).

The best advice we can give you is to simply change your DNS servers, but there's a slim chance of it resolving the problem. [Here's a quick and easy guide on how to do it on Windows](https://www.bitdefender.co.uk/consumer/support/answer/88225/). 

We'd recommend trying both Google DNS (preferred: `8.8.8.8`, alternate: `8.8.4.4`) and Cloudflare DNS (preferred: `1.1.1.1`, alternate: `1.0.0.1`). 

Afterwards, flush the DNS cache by opening a Command Prompt window and entering this command: `ipconfig /flushdns`

If it's still not working for you, we recommend you to wait a few days until this issue is globally resolved, or reach out to Roblox support (and if you do that, please only describe the use of the original launcher).
