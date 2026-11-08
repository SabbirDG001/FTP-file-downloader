# How FTP downloads work: voice-over script (60 s)

The narration in `soundtrack.m4a` uses this script. The voice is Kokoro "af_heart", generated offline. The track also has a soft music bed and small sound effects.

1. **(0–7.3 s)** You click download, and a file appears on your computer. But how does it actually get there?
2. **(7.3–15 s)** There are two sides. The server holds the files. Your FTP app is the client. They talk, like two people on the phone.
3. **(15–25 s)** First, the client calls on port twenty-one, and logs in with a username and password. Careful! Plain FTP sends that password as readable text.
4. **(25–33.4 s)** That line is just for talking. For files, the client asks for a second line, and the server opens a data connection on a new port.
5. **(33.4–40.3 s)** Now the client asks: what's in this folder? The file list comes back over the data line.
6. **(40.3–51.5 s)** The client asks for photo dot JPG. The server breaks the file into small pieces, and streams them down the data line, until all of it arrives and the photo is rebuilt.
7. **(51.5–60 s)** Transfer complete! The data line closes, and the file lands in your Downloads folder. That's FTP: the File Transfer Protocol.

## Files

- `index.html`: the animation, with sound from `soundtrack.m4a`. Double-click it to play; it loops. If the browser blocks sound, it waits on the first frame until you click or press a key. Add `?debug=1` to the address for a scrub bar. Press R to restart or Space to pause.
- `soundtrack.m4a`: the voice, music and sound effects.
- `how-ftp-downloads-work.mp4`: the rendered video with sound (1080×1920, 30 fps).
