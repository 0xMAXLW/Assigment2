#******************************************************************************
# Copyright (C) 2017 by Alex Fosdick - University of Colorado
#
# Redistribution, modification or use of this software in source or binary
# forms is permitted as long as the files maintain this copyright. Users are 
# permitted to modify this and use it to learn about the field of embedded
# software. Alex Fosdick and the University of Colorado are not liable for any
# misuse of this material. 
#
#*****************************************************************************

#------------------------------------------------------------------------------
# Introduction to Embedded Systems Software and Development Environments
# Assignment #2 Makefile by Max Weiss
# 
# Allows cross-compilation of files using GCC for HOST (Linux) and
# ARM-NONE-EABI-GCC for MSP432 devices
#
# Generate the preprocessed output of all c-program implementation files.
#
# Example Use: make main.i
# 
#
# Generate assembly output of c-program implementation files and the final 
# output executable.
#
# Example Use: make main.asm
#
#
# Generate the object file for all c-source files by specifying object file.
#
# Example Use: make main.o
#
#
# Compile all object files without linking.
#
# Example Use: make compile-all
#
#
# Compile all object files and link into a final executable.
#
# Example Use: make build
#
#
# Remove all compiled objects, preprocessed outputs, assembly outputs, 
# executable files and build output files.
#
# Example Use: make clean
#
#
# Build Targets:
#      HOST
#      MSP432
#
#
# Platform Overrides:
#      PLATFORM=HOST   - used for linux compilation
#	   PLATFORM=MSP432 - used for MSP432 based micro controllers
#
#------------------------------------------------------------------------------
include sources.mk

CC       ?=
CFLAGS   ?= -Wall -Werror -g -O0 -std=c99
CPPFLAGS ?=
LDFLAGS  ?= -Wl,-Map=c1m2.map
PLATFORM ?= HOST
SOURCES  ?=
INCLUDES ?=
OBJECTS  := $(SOURCES:.c=.o)
DEPENDS  := $(SOURCES:.c=.d)

ifeq ($(PLATFORM),HOST)
	CC := gcc
	CPPFLAGS += -DHOST
else ifeq ($(PLATFORM),MSP432)
	CC := arm-none-eabi-gcc
	CFLAGS += -mcpu=cortex-m4 -mthumb -march=armv7e-m -mfloat-abi=hard \
 -mfpu=fpv4-sp-d16

	CPPFLAGS += -DMSP432
	LDFLAGS += -T msp432p401r.lds --specs=nosys.specs
endif

%.i: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) $(INCLUDES) -E $< -o $@

%.asm: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) $(INCLUDES) -c $< -o $(@:.asm=.o)
	$(CC) $(CPPFLAGS) $(CFLAGS) $(INCLUDES) -S $< -o $@
	objdump -d $(@:.asm=.o) > $(@:.asm=.objdump)

%.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) $(INCLUDES) -MMD -MP -c $< -o $@

c1m2.out: $(OBJECTS)
	$(CC) $(CPPFLAGS) $(CFLAGS) $(OBJECTS) $(LDFLAGS) -o $@

make-objects: $(OBJECTS)

.PHONY: compile-all
compile-all: make-objects

.PHONY: build
build: c1m2.out

.PHONY: clean
clean:
	rm -f *.o *.d *.i *.asm *.map *.out c1m2.out *.objdump