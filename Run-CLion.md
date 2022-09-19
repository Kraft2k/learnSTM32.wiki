cd Downloads/clion-2022.1.2/bin
sudo ./clion.sh


gcc main.c -o my_first_c


Preprocess only; do not compile, assemble or link.
----------------------------------
gcc -E main.c >> main.i

Compile only; do not assemble or link.
----------------------------------
gcc -S main.i -o main.s


gcc main.o -o first_prog





