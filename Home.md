Welcome to the IMD-NEB wiki!

**NEB_IMD v1.4p**

Zhiming Chen

Institut für Zuverlässigkeit von Bauteilen und Systemen

zhiming.chen@izbs.uni-karlsruhe.de

IMD version: 2007/11/15

Thanks to Franz Gähler for his help.

Wiki:
http://zbslin15.izbs.uni-karlsruhe.de/wiki/index.php/NEB_IMD

Features:

Basic NEB

H. Jonsson, G. Mills and K. W. Jacobsen, “Nudged Elastic Band Method for
Finding Minimum Energy Paths of Tansitions”, in Classical and Quantum
Dynamics in Condensed Phase Systems, (World Scientific, Singapore, 1998),
385-404

Improved tangent estimation

G. Henkelman and H. Jonsson, JOURNAL OF CHEMICAL PHYSICS, 2000, 133-9978
Free end method
T. Zhu, J Li, et al., PNAS, 2007, 104-3031

Automatic spring constant adjustment

J Li, in “Notes on NEB method”

Angle check (*.eng file)

check folding backs

Multi climbing images method

G. Henkelman, et al., JOURNAL OF CHEMICAL PHYSICS, 2000, 113-9901

Multi sliding images method


Usage:

Example:

Peierls barrier energy for ½<111>{100} screw dislocation, which moves from one
stable site to its neighboring stable site.

Initial image number: 13

Cpu required: 11

Compile:

# Add “neb” option in the gmake command, e.g.,

gmake IMDSYS=x86_64-gcc3 imd_neb_mik_glok_eam

mv imd_neb_mik_glok_eam test/

Run:

mpirun –np 11 ./ imd_neb_mik_glok_eam –p w.param > output

postprocessing:

./tails

xv mep.jpg

Commands:

e.g., “test/w.param”

coordname image # initial band name. In the example the initial band
is from “image.00” to “image.12”

outfiles neb # output files name

neb_eng_int 10 # number of steps between energy data writes

neb_nrep 13 # total number of images

neb_climb 6 # which image climbs

neb_slide 11 # which image slides

neb_k 1.0 # set a spring constant

neb_ke_step 100 # ever 100 steps automatically adjust spring constant

neb_fe 1 # free-end method: 1 yes, 0 no

neb_ofe 1 # free-end method suggested by J Li: 1 yes, 0 no
