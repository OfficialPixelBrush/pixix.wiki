# TCC
By default, Pixix comes with `tcc` on the software disk, alongside a musl-based libc.

The mandelbrot example program can be compiled via
```bash
/mnt/bin/tcc -m32 -v -nostdlib -I/mnt/include /mnt/src/mandel.c /mnt/lib/crt1.o /mnt/lib/crti.o /mnt/lib/crtn.o /mnt/lib/libc.a /mnt/lib/libgcc_s.so -o /mnt/bin/mandel
```