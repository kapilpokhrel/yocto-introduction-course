CC=${CROSS_COMPILE}gcc

all: gcc_log run

gcc_log:
	echo "using: ${CC}"

run: hello
	LD_LIBRARY_PATH=. ./hello

hello: libmessage.so main.c
	$(CC) main.c -L. -lmessage -o $@

libmessage.so: message.c
	$(CC) -shared -fPIC -o $@ $^

.PHONY: clean all gcc_log

clean:
	rm -f hello libmessage.so
