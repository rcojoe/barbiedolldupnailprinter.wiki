Welcome to the Barbie Doll'd Up Nail Printer wiki!


# Notable Log Entries:

USB Vdr ID: 0813, Prod ID: 000b

Printer Ink status message (out of ink/Defective Cartridge): printer ink level, max drop count 0, cyan used 33623632, magenta used 34684450, yellow used 33912412
* Total drops used = 102,220,494

Printer Ink status message (New Cartridge): printer ink level, max drop count 1110802392, cyan used 0, magenta used 0, yellow used 0

Printer Ink status message (99% ink level Cartridge): printer ink level, max drop count 1110802392, cyan used 1808033, magenta used 1944381, yellow used 2086885

QueryPrinterHeadOEMID: numberOfBytesRead: 2,  return first byte: 0x00 , second byte: 0x00

QueryPrinterHead: No PH installed. 
* If First byte is 0x00, then no print head installed.  
* Second byte describes print head.  Barbie's OEM Print Head was identified as 0x78


So for everyone looking for a way to revive their Barbie Nail Printer for their kids and use a 43 cartridge, here is the quick and dirty way to do it:

Go to https://hexed.it/ Open a file:

Go to your barbie install directory: C:\Program Files (x86)\Mattel\Barbie Doll'd Up Nails

Load the file Models.dll into the hex editor.

Go to address 0x2A73.  It should equal 78 now.  Change it to 7E.

Now click Save As in the hexeditor and save it to your download folder.

Note: To copy the edited Models.dll file into the C:\Program Files (x86)\Mattel\Barbie Doll'd Up Nails directory, you need admin privileges.

Go to your C:\Program Files (x86)\Mattel\Barbie Doll'd Up Nails directory and move the Models.dll file to a safe place to keep the original.

Go to your download folder and Control-C Copy and then go to C:\Program Files (x86)\Mattel\Barbie Doll'd Up Nails directory and paste it into that folder.

That should be all you need to use the 43 Cartridge.  

