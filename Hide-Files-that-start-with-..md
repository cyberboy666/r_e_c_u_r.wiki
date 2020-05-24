_Tristan Rowley 24.05.2020_ Rowley wrote this code, it works with version 2.02

The browser will by default show a bunch of bogus copies of your files that start with . , for example instead of Poop.mp4 it would be .Poop.mp4

These files don't respond and are just in the way, so what you can do is follow the sagely code of Tristan Rowley. He helped me through this over a chain of Facebook posts.

sudo pi@raspberrypi.local password: raspberry

cd r_e_c_u_r

patch -p1

Copy this whole thing in, e-mail headers and all. cmd+a, cmd+c Tristan's Code

Paste that into Terminal

press CTRL D , a few times if it doesn't respond.

if it prompts you, press n then enter. repeat if necessary.

sudo reboot