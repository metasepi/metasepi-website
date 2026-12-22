# Map

Metasepi has tried four ways to build a safer kernel.
Each one is called an iteration, and the newest comes first.

## Iterations

### Doushi {#doshi}

Create a new language and a kernel together.
When we fix a kernel bug, we look for a language rule or a build check that rejects the same kind of bug from then on.

The kernel boots on QEMU and Raspberry Pi 5, and runs unmodified Alpine Linux programs such as BusyBox.

* Phase: Running
* Language: [Takibi language](https://github.com/takibi-lang/takibi)
* Design: A systems language with refinement types, ownership and effects, and a Linux-compatible kernel written in it
* Product: [Takibi compiler and kernel](https://github.com/takibi-lang/takibi), [Linux-capable RISC-V SoC in Hardcaml](https://github.com/takibi-lang/takibi-hardware)
* Demo: [Serving HTTP with BusyBox on Takibi](en/posts/2026-11-28-osdev-jp-54.html), [Debugging Takibi on Raspberry Pi 5](en/posts/2026-10-27-raspberry-jam-tokyo.html)

### Chiers

Keep the kernel in C, and add annotations that a verifier can check.

We tried this on FreeRTOS and ChibiOS/RT.
VeriFast could not parse some of the C that real kernels use, so the code needed rewriting anyway, and [we closed the iteration](en/posts/2018-11-13-see-you-verifast.html).

* Phase: Closed
* Language: [C](https://en.wikipedia.org/wiki/C_(programming_language)) verified by [VeriFast](https://people.cs.kuleuven.be/~bart.jacobs/verifast/)
* Design: Apply annotation to NetBSD kernel
* Demo: [Verify sample application on ChibiOS/RT using VeriFast](https://github.com/fpiot/chibios-verifast), [Trying FreeRTOS using VeriFast](https://github.com/metasepi/amazon-freertos)

### Bohai

Rewrite C code in ATS, little by little.
ATS has dependent and linear types, and compiles to C.

We ran ATS on small boards, and wrote tools to help move C code to ATS: c2ats generates ATS interfaces from C code, and idiomaticca translates C code into ATS.

* Phase: Closed
* Language: [ATS](http://www.ats-lang.org/)
* Design: Snatch NetBSD kernel using ATS
* Product: [c2ats](https://github.com/metasepi/c2ats), [idiomaticca](https://github.com/metasepi/idiomaticca)
* Demo: [ATS programing on Arduino](https://github.com/fpiot/arduino-mega2560-ats), [ATS programing on ChibiOS/RT](https://github.com/fpiot/chibios-ats), [ATS programing on mbed](https://github.com/fpiot/mbed-ats)
* Paper: ["ATS言語を使って不変条件をAPIに強制する"](/doc/20141101_prosym_summer2014.pdf), ["Arduino programing of ML-style in ATS"](/doc/metasepi-icfp2015-arduino-ats.pdf)

### Arafura

Replace parts of the NetBSD kernel with Haskell while keeping it running.
We call this way of working "snatch".

We made Ajhc, a fork of the jhc Haskell compiler, and used it to rewrite the interrupt handler of a NetBSD sound driver in Haskell.
Ajhc is no longer developed.

* Phase: Closed
* Language: [Haskell (Ajhc compiler)](http://ajhc.metasepi.org/)
* Design: [Snatch NetBSD kernel using Ajhc Haskell compiler](en/posts/2013-01-09-design_arafura.html)
* Product: [Ajhc Haskell compiler](http://ajhc.metasepi.org/)
* Demo: [Application on Android NDK](https://github.com/ajhc/demo-android-ndk), [Application on Cortex-M3](https://github.com/ajhc/demo-cortex-m3), [Application on ChibiOS/RT](https://github.com/metasepi/chibios-arafura), [NetBSD kernel driver](https://github.com/metasepi/netbsd-arafura-s1)
* Paper: ["強い型によるOSの開発手法の提案"](/doc/20140110_prosym55.pdf), ["Systems Demonstration: Writing NetBSD Sound Drivers in Haskell"](/doc/metasepi-icfp2014-demo.pdf)
