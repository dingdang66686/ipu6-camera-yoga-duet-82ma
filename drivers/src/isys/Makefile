KDIR ?= /lib/modules/$(shell uname -r)/build
PWD := $(CURDIR)

obj-m += intel-ipu6-isys.o
intel-ipu6-isys-y := ipu6-isys.o \
	ipu6-isys-csi2.o \
	ipu6-fw-isys.o \
	ipu6-isys-video.o \
	ipu6-isys-queue.o \
	ipu6-isys-subdev.o \
	ipu6-isys-mcd-phy.o \
	ipu6-isys-jsl-phy.o \
	ipu6-isys-dwc-phy.o

ccflags-y += -I$(src)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
