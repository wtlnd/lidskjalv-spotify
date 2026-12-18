# lidskjalv-spotify

The page Spotify sends your phone back to after you sign in to Spotify for [Lidskjalv](https://github.com/wtlnd), a Home screen for Android TV.

It passes Spotify's one-time code on to the TV on your home network and does nothing else: no secrets, no tracking, no storage. It only forwards to home-network addresses (10.x, 192.168.x, 172.16–31.x), and only when you tap Send with that address in view: the TV shows its own beside the code. The code is worthless without the secret the TV kept back (PKCE).

Served at https://wtlnd.github.io/lidskjalv-spotify/, which is the redirect URI in the Spotify app.
