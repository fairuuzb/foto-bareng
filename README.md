# our half

4 poses, 1 song, 2 hearts. An online photo booth for two people in different places.

How to use:

1. Open the site, press Start, allow the camera.
2. Send the invite link to them (Copy link or Send on WhatsApp).
3. They open the link, press Join, allow the camera.
4. Press Take photos. Last Christmas starts on both devices, each pose shows a prompt, then a 3-2-1 countdown.
5. Write a caption, then press Save strip.

Tech: `index.html` + `song.mp3`. Camera via getUserMedia, connection between the two devices via PeerJS (WebRTC), song played from the site's own file so it starts together on both sides.
