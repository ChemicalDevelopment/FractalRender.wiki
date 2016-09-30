To use OpenCL, first install it.

This differs if you use AMD, or NVIDIA, so just google `(AMD | NVIDIA) how to install opencl`

## Running

## Building
You will need a compile command. Here is mine:
```
#!/bin/bash
gcc -L/opt/AMDAPPSDK-3.0/lib/x86_64/sdk/ -I/opt/AMDAPPSDK-3.0/include mandelbrot.c -o mandelbrot.o -lOpenCL -lm -lpng
```

You should replace the first path with your SDK, which will differ per install. Your include will as well.

This is stored as `compileopencl.sh` in the repo, which you can create your own to suite your install.

Will work if your libraries are correctly linked (Which I have had problems with on Linux).



