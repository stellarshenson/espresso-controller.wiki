1. Clone the project. Next, initialize and sync all submodules (recursively):
```shell
git clone --recursive https://github.com/stellarshenson/espresso-controller.git
cd espresso-controller
git submodule update --init --recursive
```
2. Install [esp-open-sdk](https://github.com/pfalcon/esp-open-sdk), build it with `make toolchain esptool libhal STANDALONE=n`, then edit your PATH and add the generated toolchain bin directory. The path will be something like /path/to/esp-open-sdk/xtensa-lx106-elf/bin. (Despite the similar name esp-open-sdk has different maintainers - but we think it's fantastic!)

3. Install [esptool.py](https://github.com/themadinventor/esptool) and make it available on your PATH. If you used esp-open-sdk then this is done already.
4. Checkout [esp-open-rtos](https://github.com/SuperHouse/esp-open-rtos) and set SDK_PATH environment variable pointing to it.
5. Build espresso_switch firmware:
```shell
make -C projects/espresso_switch suite
```