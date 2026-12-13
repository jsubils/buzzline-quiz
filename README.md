# Buzzline live quiz

A live quiz game for a room full of people. The host opens the page on a laptop or projector, players join from their phones with a 6-digit code or by scanning the QR code, and tap their answers.

## How to play

1. Open the site and press **Host a game**.
2. Edit the questions (they are saved in that browser), or use the sample quiz. Use **Import / export** to keep a quiz as text.
   Press **Share link** to get a link with the whole quiz inside it. Another host who opens it gets their own copy to edit.
3. Press **Open game**. A code and a QR code appear.
4. Players open the site on their phone, press **Join a game**, and enter the code and a nickname.
5. Press **Start**. After each question you see the votes, then the scoreboard, and at the end a podium.

## Points

A correct answer gives between 1000 points (instant) and 500 points (last second):

$$\text{points} = 1000 \times \left(1 - \frac{t}{2T}\right)$$

where $t$ is the answer time and $T$ is the question time.

## How it works

It is one static HTML file. Phones connect straight to the host's browser with WebRTC through [PeerJS](https://peerjs.com/) and its free public signaling server. The host's tab holds the whole game, so keep it open. No accounts or backend are needed.
