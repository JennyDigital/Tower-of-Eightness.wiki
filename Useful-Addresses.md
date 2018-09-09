There's a few useful addresses and specifically bits within some of those addresses that need explaining.

Address $5E0 is used to turn on output options. 1 means on and 0 means off.

Bit 0. Serial output which defaults to 0. Set this to 1 if you want the ToE to output serial.
Bit 1. ANSI Card output. Defaults to 1. Controls output to the ANSI video card.
Bit 2. Centronics output. defaults to 0. Controls output to a parallel printer.

NOTE:- Bits 0 and 1 defaults are swapped with the ANSI version of the prebuilt ROM images.

It should be noted that any of these outputs being stalled will stall the ToE, and currently there's no mechanism for timeout _yet_.

Address $5E1 is used to turn the ACIA input filter on and off.  The default is 1. This filters out line feeds so as not to confuse the ToE when loading ASCII BASIC listings via the ACIA.

Address $5F8-5F9 holds a 2 byte length of the block size.

Address $5FA-B, is the block start address.


There are some useful(ish) addresses to call which have been vectored to keep the calling address constant.

$FFD0 ANSI_init_vec. Initialises the ANSI Video card.

$FFD3 ANSI_write_vec. Write's to the ANSI Video card whatever is in the accumulator.

$FFD6 TPB_init_vec. Initialises the Tower Peripheral Bus card.

$FFD9 TPB_LPT_write_vec. Write's to the Centronics port whatever is in the accumulator.

$FFDC TPB_tx_byte_vec. Write the byte in the accumulator to the TPB. (Very low level at present)

$FFDF TPB_tx_block_vec. Write a block of bytes to the TPB.

$FFE2 TPB_ATN_handler_vec. This is the _part_ written Attention signal handler.

$FFE5 TPB_rx_byte_vec. Reads a byte from the TPB.

$FFE8 TPB_rx_block_vec. Reads a block of bytes from the TPB to the specified address.

$FFFB TPB_Dev_presence_vec. Checks for the presence of a given device ID specified in A and valid replies are indicated by a set Carry bit on return.


This list will grow but I have no plans to move the table any time soon as this would break any code written to take advantage of it.