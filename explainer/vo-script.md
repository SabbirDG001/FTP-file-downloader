# How FTP downloads work: voice-over script (60 s)

The video is silent for now. Each paragraph matches one scene. Speak naturally and leave about a 1-second pause between paragraphs.

1. **(0–8 s)** You click download, and a file shows up on your computer. But how does it actually get there?
2. **(8–16 s)** There are two sides. The server holds the files. Your FTP app is the client. They talk like two people on the phone.
3. **(16–26 s)** First, the client calls the server on port twenty-one. It sends a username and a password, and the server replies: logged in. Careful: plain FTP sends that password as readable text.
4. **(26–34 s)** That first line is only for talking. To move files, the client asks for a second line. The server answers with a new port, and a separate data connection opens.
5. **(34–42 s)** Now the client asks: what's in this folder? The list of files comes back over the data line.
6. **(42–53 s)** The client asks for photo dot jpg. The server breaks the file into small pieces and streams them down the data line until all one hundred percent arrive and the photo is rebuilt.
7. **(53–60 s)** The server says: transfer complete. The data line closes and the file lands in your Downloads folder. That's FTP, the File Transfer Protocol.

## Files

- `index.html`: the animation. Double-click it to play; it loops. Add `?debug=1` to the address for a scrub bar. Press R to restart or Space to pause.
- `how-ftp-downloads-work.mp4`: the rendered video (1080×1920, 30 fps, silent).
