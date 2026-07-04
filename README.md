This box has 11 flags that need to be collected to beat the box-necromancer. I did number of nmap commands, 
but I didn’t find anything, every time it show there's no ports open. So I open my wireshark to see if any handshakes 
happen or any requests.

![](Images/93cf2adf4c9c4565855452d28bfe7b9f.png)

And see, vm wants to make connection with our machines on port 4444 with tcp. So after listening on port 4444 
we got a big code looks like base64, so let's try to decode.

![](Images/34369b98cb2b4c7eb6690b0d52374646.png)

Correct! it's encoded in base64 and in the last line its mention that we have to chant the string of flag1 at port 666, 
string inside flag looks like a MD5 encoded, you can check on hash-identifier also….let’s decode it first and start 
listening on port number 666.

![](Images/1ca433c991f142df98658dd05d6f0d81.png)

string is “opensesame” now listen it on port 666.

![](Images/8367913792ab421db60d0b3ead050afb.png)

Oops! Made a mistake.

![](Images/8d97e10d4ce84b8f8c266e81524f8d9f.png)

We got 2nd flag and as you can see in last third line its mentioned that “formation looks like the numeral 80” , 
I think port 80 (HTTP port) is open now, let’s check!

![](Images/a2d8edf8ce7e4e91910d4320582fe9ed.png)

There is a photo and a poem. I downloaded the photo to see if I can get anything from it.

![](Images/a8c3e8f699ec4e66aea0d94ab4fa9236.png)

I tried binwalk the photo and i got a directory (\_pileoffeathers.jpg.extracted). The directory had feathers.txt 
which is our flag3, it is also in base64. After decoding the text we got a new page to traversal to 
(/amagicbridgeappearsatthechasm) for our http server. Let’s explore more..

![](Images/cbd05badf7d045dcbdbfecc928368b9e.png)

again a photo , download it and check what's inside.

![](Images/b18b9fcb08944d5c872fce4d8500defe.png)

Well, i got nothing from this file :( …. I didn't have any tricks, so I just run gobuster to check if there are 
any hidden directories.

![](Images/4c5639ebd75643fab941e385aedf9288.png)

Damn it XD! a hidden page called “talisman” , let's check it…

![](Images/d3e3646928b64e8c9b6ad93fa609066c.png)

It's a downloadable file. It is a 32 bit LSB executable file, give it permissions and run it.

![](Images/3becf3c90b51496f92b757139240d141.png)

Arghhh! didn’t get anything from this …. i tried to debug it.

![](Images/eba77b43b31c40659636d70a39a5cf54.png)

okay so function name “WearTalisman” is working and below this function there is another function named 
“chantToBreakSpell” …. probabily it is a function where we get our next flag ..just check it!

![](Images/0cd6d09789c947f3af56306a7ad7bf5e.png)

gotchaaa! we got our 4th flag NICE!, okay now we have to chant the string on port number 31337, decode it

![](Images/98c06e3fb2ed4879ad8773885413ce33.png)

After decoding the string i got “blackmagic”. Now chant it and listen on port 31337

![](Images/18310d16d6eb4657861a4f353680dc6d.png)

Okay! Got one more directory with flag5.

![](Images/1dd21d08bf324f738ba3e443b05f5813.png)

![](Images/d0413bc886244292bb93dbce60249cd9.png)

In the last statement we got a hint for port number 161, there is a file necromancer , downloaded it and check. 
The file is bzip2 compressed. Unzip the file to tar archive after unarchiving the file we get “necromancer.cap”. 
I then opened the file with wireshark for analysis. I realized 802.11 protocol is used which clicked for me 
that it is WPA key data, I then run aircrack-ng to crack it.

![](Images/7fc37437a63f46089a778cad866ab6fb.png)
we got key → “death2all”, as we saw previously we have to chant this and open port number 161.

![](Images/6fa40a35fae8486d9f3d13b34addacf3.png)

Got it, flag7 for port 22 which is a ssh port, after decoding this string from md5 i got “demonslayer” it looks like
a username for ssh port. We need password to login though.

![](Images/1eb3b7c7c2664e6b842b6ee1e0258c20.png)

So I used hydra to brute force the password and got **12345678**

![](Images/740ad03b36ef406eb1f708575113ac80.png)

Found flag 8. Now we got another hint that port 777 is open. I tried to listen to the port on my machine but got 
nothing. Then I tried to do the same on the ssh logged in target's machine as the local host. It was successful but a 
weird test came in which I had to google the answers LMAO :D…

![](Images/d1988983e357481b8a0d11ff4444bfba.png)

Okay, what is small vile? I just run 'locate vile' command to find it and I got .smallvile file.

![](Images/cda2a0bfda324630866c94dca3c28c82.png)

Had me scratching my had for the last flag then I remembered a small trick for privilege escalation.

![](Images/10c662bd5319470cb05d73a18d357f12.png)

And just like that I found the last flag.

![](Images/2999b274d2384744bcbe777f4cb6a76a.png)
