Welcome to the interruptor wiki!

## What is Interruptor ?

"Interruptor" is a human-friendly interrupts hook library based on Frida's Stalker. This tool can perform some basic tasks such as system call tracing, but it is designed to do lot of more with system calls such as context tampering or to generate coverage.


## Supported Architectures

| Architecture | OS | Syscall names | Args parsing | Struct/ptr args parsing | Error Code | Signals | Descriptors lookup |
|---|---|---|---|---|---|---|---|
| arm64 |  Linux/Android | :heavy_check_mark:  |  :heavy_check_mark: |  20%  | 30%  | 30%  | :heavy_check_mark:  |
| arm64 |  MacOS | WiP | -  |  - |  - | -  | -  |
| armv7 |  Linux/Android | :heavy_check_mark:  | :heavy_check_mark:  | 0%  |  0% | 0%  | 0%  |
| x64 |  Linux/Android |  :heavy_check_mark: | :heavy_check_mark:  | 0% | 0%  | 0%  | 0%  |
| x64 |  MacOS | WiP  |  - | -  |  - |  - |  - |
