# TCC
By default, Pixix comes with `tcc` on the software disk, alongside a musl-based libc.

To make this easier, you'll need to link `tcc`, `vim` and the libraries from the disk to the relevant places. This can be automated.
```bash
/mnt/install code
```
The mandelbrot example program can then be compiled.
```bash
tcc -static /mnt/src/mandel.c -o mandel
```