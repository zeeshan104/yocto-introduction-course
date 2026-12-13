CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc  

CFLAGS := -Wall -Wextra -O2

TARGET := hello
LIBRARY := libmessage.so

########### a rule ###########
# target: dependancies
#(TAB)	actions/cmds
##############################

.PHONY: all clean

all: $(TARGET) $(LIBRARY)

# Rule to compile message library
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

# Rule to create a shared library
$(LIBRARY): message.o
	$(CC) -shared -o $(LIBRARY) message.o

# Rule to compile main
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# Rule to make the target (main executable file)
$(TARGET): main.o $(LIBRARY)
	$(CC) -o $(TARGET) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

# Rule to clean the generated files from the make system
clean:
	rm -f $(TARGET) $(LIBRARY) main.o message.o


