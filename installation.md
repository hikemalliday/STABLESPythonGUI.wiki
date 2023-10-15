_**UPDATE 10/14/2023:**_
I have sent in the EXE file to windows and they have unflagged it from Windows Defender. If it still becomes flagged, open up a CMD prompt as admin and complete these steps:

1. Open command prompt as administrator and change directory to c:\Program Files\Windows Defender
2. Run “MpCmdRun.exe -removedefinitions -dynamicsignatures”
3. Run "MpCmdRun.exe -SignatureUpdate"

I have compiled the program into an EXE file. This allows easy distribution (you don't have to install python and the required dependencies).
![](https://cdn.discordapp.com/attachments/1162507378340679751/1162512735335092334/image.png?ex=653c355a&is=6529c05a&hm=6cf527f749fa478fa8144b1c7a59d9c1dde785e1584eb77868fedda33ba75670&)

You must download the ZIP, and then you must extract it into a new folder, or else it will not work.

Once you have extracted, go to folder dist -> main -> then double-click main.exe

The EXE may not be in your install, because it may have been denied by windows defender. If this is the case, you will first need to unflag, then redownload. Go to [Unflag Windows Defender](https://github.com/hikemalliday/STABLESPythonGUI/wiki/unflag-windows-defender) to learn how to unflag.


