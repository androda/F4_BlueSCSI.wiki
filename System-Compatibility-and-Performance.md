# System Compatibility and Performance
Systems listed here have been tested by at least one person to work with F4 and/or F4Lite BlueSCSI.  If you have used a system with these, please report your compatibility and results!

Max read / write speeds are presented in the format:
F4Lite X/Y, F4 X/Y where X is read speed in kilobytes per second and Y is write speed in kilobytes per second.  System specific benchmarks might be attached later as images showing benchmark results.  These are max speeds and will vary with SD card / SCSI disk driver / OS version / etc.

## Apple Hardware
### Desktops
* 68k Macs
  * Macintosh SE
    * Not enough RAM to run benchmark, :(
  * Macintosh IIci
    * F4 1400/1000
  * Quadra 700
    * F4 1400/1100
  * LC II
    * F4 900/650
  * LC III
    * F4 1400/900
* PowerMacs
  * PowerMac 9600
    * F4 1500/1250
  * Beige G3
    * F4 1800/1300  (sometimes 1800/1500, depends on the SD card's mood)
    * F4Lite 1800/1300

### PowerBooks
* PowerBook 180
  * F4Lite 1100/750
* PowerBook 5x0 Series
  * F4Lite 930/750

## SGI Hardware
### Desktops
* Indy
  * One report of F4 BlueSCSI booting IRIX on the SGI Indy
  * IRIX 6.5.22, MIPS R4600 Processor at 133MHz, F4 BlueSCSI is the only device on the bus
  * Max read and write speed near 2MB per second, [full benchmark results here](https://github.com/androda/F4_BlueSCSI/blob/main/docs/Bench_Results/SGI/Indy_R6400_133.txt)