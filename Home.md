Welcome to the SPARC_ARCHITECTURE wiki!

![Screenshot from 2024-02-08 20-32-41](https://github.com/Sameekshapu/SPARC_ARCHITECTURE/assets/109358747/022e683e-1217-4a56-bb90-762517668fdc)

* The most interesting feature which was brought out by SPARC architecture was the concept of register windows.
what they have is there is a large number of registers which could be as much as 128 to 256 or even more;
in different implementations actually the size differs but a program sees only 32 registers at a time so to say it has a window of 32 registers at any time which can move up or down as you go from one context to other context.

* If you have a larger requirement then you need to do lot of transfers to
memory, save them and restore them. So it is this problem which is addressed by register
windows that when you make a call to a procedure or function you get a fresh set of
registers so that the caller and the callee can work independently on their own set of
registers. 

* But this is another extreme; you also want some linkages some flow of data
between caller and callee in terms of parameters. 

* So therefore the two windows are not totally disjoint they are overlapping and overlap is in a very regular fashion.

* For example, suppose you are in the main program you will see total of 32 registers and
these are divided into four parts: input, local, output, global. 

* So as the windows change the global registers eight of them remain unchanged so you see same eight registers
which are let us say out of array of 256 registers and the first eight are always part of the
window and local are those which are totally exclusive to a given context whereas in and
out are overlapping.

* So when, for example, from this context you make a call to another
function then the set of eight registers which was out here become in for that. 

* Essentially this is a way you pass parameters.
Whatever information up to eight values which you want to pass on you can load into
these eight registers and then when you make a call the window slides, you get these 24


