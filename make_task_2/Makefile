include make1.mk make2.mk make3.mk

.PHONY: all clean

all: program

program: main.o src1.o src2.o src3.o
	gcc -o $@ $^

main.o: main.c
	gcc -c main.c -o main.o

clean:
	rm -rf program *.o