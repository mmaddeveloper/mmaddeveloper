<h1 align="center">Hi 👋, I'm Mohammad</h1>

<p align="center">I work on network security and write my own tools in Python and bash.</p>

<table>
<tr>
<td width="50%" align="center" valign="top">
<img src="assets/card-net.webp" width="100%" alt="14,000 bytes, then dead. SSH keeps going, every other TCP port stops at the same byte.">
<b>Path probing</b><br>
I count the bytes that really arrive, port by port
</td>
<td width="50%" align="center" valign="top">
<a href="https://github.com/mmaddeveloper/ai-shops"><img src="assets/card-web.webp" width="100%" alt="144 attacks, 1 got through. Output of node attack.mjs with one BUG."></a>
<b><a href="https://github.com/mmaddeveloper/ai-shops">ai-shops</a></b><br>
8 shops written by AI, attacked in 18 ways each
</td>
</tr>
</table>

<p align="center">
<img src="assets/stats.svg" width="43%" alt="Stats since May 2026: 485 commits, 58 active days, longest streak 11 days, mostly Python, focus network security">
<img src="assets/lab.svg" width="56%" alt="144 attacks run on 8 AI-written shops, 143 blocked and 1 got through. 14,000 bytes per connection before the path cut it.">
</p>

**Right now:** working through the [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) and practising recon in bash, on labs and on sites I have permission to test.

<details>
<summary><b>How I found the 14,000-byte cut</b> 🔎</summary>
<br>

A server of mine answered from a mobile carrier, but nothing would load. A connection that opens proves very little, so I counted the bytes that reached the other side:

![Bytes that arrived on each port. SSH on port 22 keeps going, every other TCP connection dies at 14,000 bytes. One UDP flow delivers 3 of 10 packets, a new source port per packet delivers 10 of 10.](assets/path.svg)

Changing the port or my config made no difference. Eight connections in parallel each got their own 14,000 bytes, and only traffic that looked like SSH was left alone. Everything else ran into the same counter.

</details>

<details>
<summary><b>All 18 attacks on the AI shops</b> 💥</summary>
<br>

![Output of node attack.mjs. Every attack on shops 1 to 8 is blocked except known_secret on shop 4.](assets/attack.svg)

The `broken` column is a shop I broke on purpose, to check that the script catches what it should. The other `BUG` is real: shop 4 falls back to a signing key that sits in its source, so a login token can be forged. If you find another way in, [open an issue](https://github.com/mmaddeveloper/ai-shops/issues).

</details>
