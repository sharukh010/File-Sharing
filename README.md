# Why I am doing this Project?
- I use telegram frequently for sharing files and downloading files. I have also used many other applications like whatsapp,instagram,etc. for sharing files but telegram is different form them. 
## The differences I noticed:
- Forwarding files : Here is telegram different from all the other applications.When you try to forward a file let say of 20mb in whatsapp, 20mb of data will be consumed to share the file.But incase of telegram it won't consume 20mb to forward a 20mb file.It will consume the same data as sending a normal message.This helps in forwarding larger files of let say GB's very easily with less data consumption. 
## Why this is happening? (My guess)
- I think that when ever your forwarding the file, you are not actually forwarding the file instead you are forwarding the reference of the file i.e, the location of where the file is stored in telegram database. This is the reason why telegram is not consuming much data while forwarding big files. 
## What makes me beleive this?
- If you are a telegram user you might have observed this. When ever you forward the file to your saved files or to someone else, even if the original file is deleted from the source (sender/channel) you still be able to download the file, access it and share it. 
- This also says that when ever your delete a file from telegram it is not getting deleted from telegram servers instead it just deleted the message/file from the chat i.e, the access to the file in the chat or channel is removed not the actual file.   