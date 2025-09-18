Release Notes
: https://bridle.tiac-systems.net/doc/3.5/bridle/release_notes.html

Required Tools
: https://bridle.tiac-systems.net/doc/3.5/bridle/gs_recommended_versions.html#required-tools
- Python 3.8 (tested 3.8.2 … 3.8.10)
- CMake 3.20.5 (tested 3.20.5 … 3.27.7)
- DTC 1.4.6 (1.4.7 … 1.6.0)

Installing Bridle manually
: https://bridle.tiac-systems.net/doc/3.5/bridle/gs_installing.html

> [!NOTE]
> The `git track` command is a Git alias function and should be defined
> as shown below:
>
> ```
> git config get --global alias.track
>
> ```
> > <details open>
> >
> > <summary>Git alias function of `git track` (click to expand or collapse)</summary>
> >
> > ```
> > !f() { ([ $# -eq 2 ] && \
> >     ( echo "Setting tracking for branch " $1 " -> " $2; \
> >       git branch $1 $2; \
> >       git branch --set-upstream-to=$2 $1; \
> >     ) || ( \
> >       git for-each-ref --format="local: %(refname:short) <--sync--> remote: %(upstream:short)" \
> >           refs/heads && echo --Remotes && git remote -v \
> >     )); }; f
> > ```
> >
> > </details>

## Maintenance Workspace Setup

> [!IMPORTANT]
> Ensure that the workspace folder created below does not exist.
> If so, it must first be renamed or removed.

1. Create Workspace Folder
   ```
   mkdir ws-bridle-3.5 && cd ws-bridle-3.5

   ```
1. Setup Python Virtual Environment for West
   ```
   python3.8 -m venv --clear --copies --prompt="$(basename $(pwd))[$(python3.8 --version)]" .env
   source .env/bin/activate
   pip3 install --upgrade pip
   pip3 install --upgrade setuptools
   pip3 install --upgrade west

   ```
1. Cloning the Repositories with West
   ```
   west init -m https://github.com/tiacsys/bridle --mr v3.5-branch
   west update

   ```
1. Export a [Zephyr CMake package](https://bridle.tiac-systems.net/doc/3.5/zephyr/guides/zephyr_cmake_package.html#cmake-pkg)
   ```
   west zephyr-export

   ```
1. Export a [Bridle CMake package](https://bridle.tiac-systems.net/doc/3.5/bridle/west_bridle_cmds.html#installing-cmake-packages-west-bridle-export)
   ```
   west bridle-export

   ```
1. Installing all required Python dependencies
   ```
   pip3 install --upgrade --requirement zephyr/scripts/requirements.txt
   pip3 install --upgrade --requirement bridle/scripts/requirements.txt

   ```

### Install legacy tools locally into the workspace

> [!CAUTION]
> Avoid installation in any global context, e.g. users home or `/opt` folder.
>
> Minimal required versions of legacy tools are:
>
> - CMake 3.20.5
> - DTC 1.4.6 (under Linux provided by Zephyr SDK as 1.6.0)
> - Zephyr SDK 0.16.3

1. Install the [CMake](https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/getting_started/installation_linux.html#cmake)
   into the always activated local Python Virtual Environment
   ```
   pip3 install --upgrade "cmake>=3.20.5,<3.27.8"

   ```

1. Install the [Zephyr Software Development Kit (SDK)](https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk)
   into the global `/opt` folder
   ```
   wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.16.3/zephyr-sdk-0.16.3_linux-x86_64.tar.xz
   wget -O - https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.16.3/sha256.sum | shasum --check --ignore-missing

   ```
   ```
   tar -xvf zephyr-sdk-0.16.3_linux-x86_64.tar.xz \
       --xform='s/^zephyr-sdk-0.16.3/zephyr-sdk/'
   ./zephyr-sdk/setup.sh -h -t all

   ```
   > <details>
   >
   > <summary>Zephyr SDK installer output (click to expand or collapse)</summary>
   >
   > ```
   > Zephyr SDK 0.16.3 Setup
   >
   > Installing host tools ...
   >
   > All done.
   ```
   export ZEPHYR_TOOLCHAIN_VARIANT="zephyr"
   export ZEPHYR_SDK_INSTALL_DIR="$(pwd)/zephyr-sdk"

   ```

### Extend Zephyr repository for maintenance purposes

> [!IMPORTANT]
> Ensure that you always **execute** the following commands **within** and
> **at** the **top level** of the previously set up **workspace folder**!
> The local Python Virtual Environment must be enabled and the Zephyr SDK
> environment variables must be set properly (see above).

```
git -C zephyr config set --local pull.ff only

git -C zephyr remote add upstream https://github.com/zephyrproject-rtos/zephyr.git
git -C zephyr remote add origin git@github.com:tiacsys/zephyr.git
git -C zephyr remote update --prune
git -C zephyr fetch --unshallow

git -C zephyr checkout -b v3.5-branch origin/v3.5-branch
git -C zephyr checkout -b tiacsys/v3.5-branch origin/tiacsys/v3.5-branch

git -C zephyr track
(cd zephyr && gitk --all) &

```
> <details>
>
> <summary>Git track output for Zephyr (click to expand or collapse)</summary>
>
> ```
> local: manifest-rev <--sync--> remote:
> local: heads/tiacsys/v3.5-branch <--sync--> remote: origin/tiacsys/v3.5-branch
> local: v3.5-branch <--sync--> remote: origin/v3.5-branch
> --Remotes
> origin	git@github.com:tiacsys/zephyr.git (fetch)
> origin	git@github.com:tiacsys/zephyr.git (push)
> tiacsys	https://github.com/tiacsys/zephyr (fetch)
> tiacsys	https://github.com/tiacsys/zephyr (push)
> upstream	https://github.com/zephyrproject-rtos/zephyr.git (fetch)
> upstream	https://github.com/zephyrproject-rtos/zephyr.git (push)
> ```
>
> </details>

### Extend Bridle repository for maintenance purposes

> [!IMPORTANT]
> Ensure that you always execute the following commands within and
> at the top level of the previously set up workspace folder!

```
git -C bridle config set --local pull.ff only
git -C bridle remote set-url --push origin git@github.com:tiacsys/bridle.git
git -C bridle remote update --prune

git -C bridle checkout -b v3.5-next origin/v3.5-next

git -C bridle track
(cd bridle && gitk --all) &

```
> <details>
>
> <summary>Git track output for Bridle (click to expand or collapse)</summary>
>
> ```
> local: v3.5-branch <--sync--> remote: origin/v3.5-branch
> local: v3.5-next <--sync--> remote: origin/v3.5-next
> --Remotes
> origin	https://github.com/tiacsys/bridle (fetch)
> origin	git@github.com:tiacsys/bridle.git (push)
> ```
>
> </details>

## Simple Build Test

> [!IMPORTANT]
> Ensure that you always execute the following commands within and
> at the top level of the previously set up workspace folder!

TiaC Magpie STM32F777NIHx
: https://bridle.tiac-systems.net/doc/3.5/bridle/boards/arm/tiac_magpie/doc/index.html
- https://bridle.tiac-systems.net/doc/3.5/bridle/boards/arm/tiac_magpie/doc/samples/basic/blinky.html
- https://bridle.tiac-systems.net/doc/3.5/bridle/boards/arm/tiac_magpie/doc/samples/basic/helloshell.html

### Zephyr LED Blinky

```
west build -p always -b tiac_magpie -d build/led_blinky-tiac_magpie zephyr/samples/basic/blinky

```
> <details>
>
> <summary>West build output for Zephyr LED Blinky (click to expand or collapse)</summary>
>
> ```
> -- west build: generating a build system
> Loading Zephyr default modules (Zephyr base).
> -- Application: .../TIAC/ws-bridle-3.5/zephyr/samples/basic/blinky
> -- CMake version: 3.27.7
> Loading Bridle default modules (Bridle workspace).
> -- Bridle version: 3.5.1 (.../TIAC/ws-bridle-3.5/bridle)
> -- Using Zephyr SDK 0.16.3 for building Bridle. (.../TIAC/ws-bridle-3.5/zephyr-sdk)
> -- Found Python3: .../TIAC/ws-bridle-3.5/.env/bin/python3.8 (found suitable version "3.8.10", minimum required is "3.8") found components: Interpreter
> -- Cache files will be written to: /home/user/.cache/zephyr
> -- Zephyr version: 3.5.0 (.../TIAC/ws-bridle-3.5/zephyr)
> -- Found west (found suitable version "1.2.0", minimum required is "0.14.0")
> -- Board: tiac_magpie
> -- Found host-tools: zephyr 0.16.3 (.../TIAC/ws-bridle-3.5/zephyr-sdk)
> -- Found toolchain: zephyr 0.16.3 (.../TIAC/ws-bridle-3.5/zephyr-sdk)
> -- Found Dtc: .../TIAC/ws-bridle-3.5/zephyr-sdk/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.6.0", minimum required is "1.4.6")
> -- Found BOARD.dts: .../TIAC/ws-bridle-3.5/bridle/boards/arm/tiac_magpie/tiac_magpie.dts
> -- Generated zephyr.dts: .../TIAC/ws-bridle-3.5/build/led_blinky-tiac_magpie/zephyr/zephyr.dts
> -- Generated devicetree_generated.h: .../TIAC/ws-bridle-3.5/build/led_blinky-tiac_magpie/zephyr/include/generated/devicetree_generated.h
> -- Including generated dts.cmake file: .../TIAC/ws-bridle-3.5/build/led_blinky-tiac_magpie/zephyr/dts.cmake
> Parsing .../TIAC/ws-bridle-3.5/zephyr/Kconfig
> Loaded configuration '.../TIAC/ws-bridle-3.5/bridle/boards/arm/tiac_magpie/tiac_magpie_defconfig'
> Merged configuration '.../TIAC/ws-bridle-3.5/zephyr/samples/basic/blinky/prj.conf'
> Configuration saved to '.../TIAC/ws-bridle-3.5/build/led_blinky-tiac_magpie/zephyr/.config'
> Kconfig header saved to '.../TIAC/ws-bridle-3.5/build/led_blinky-tiac_magpie/zephyr/include/generated/autoconf.h'
> -- Found GnuLd: .../TIAC/ws-bridle-3.5/zephyr-sdk/arm-zephyr-eabi/bin/../lib/gcc/arm-zephyr-eabi/12.2.0/../../../../arm-zephyr-eabi/bin/ld.bfd (found version "2.38")
> -- The C compiler identification is GNU 12.2.0
> -- The CXX compiler identification is GNU 12.2.0
> -- The ASM compiler identification is GNU
> -- Found assembler: .../TIAC/ws-bridle-3.5/zephyr-sdk/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
> -- Configuring done (7.1s)
> -- Generating done (0.1s)
> -- Build files have been written to: .../TIAC/ws-bridle-3.5/build/led_blinky-tiac_magpie
> -- west build: building application
> [1/147] Preparing syscall dependency handling
>
> [2/147] Generating include/generated/version.h
> -- Zephyr version: 3.5.0 (.../ws-bridle-3.5/zephyr), build: zephyr-v3.5.0-133-g8aaece64bb17
> [3/147] Generating ../../zephyr/include/generated/version_bridle.h
> -- Bridle version: 3.5.1 (.../ws-bridle-3.5/bridle), build: bridle-v3.5.1
> … … …
> … … …
> … … …
> [147/147] Linking C executable zephyr/zephyr.elf
> Memory region         Used Size  Region Size  %age Used
>            FLASH:       22944 B         2 MB      1.09%
>              RAM:        4672 B       384 KB      1.19%
>             QSPI:          0 GB       256 MB      0.00%
>             DTCM:          0 GB       128 KB      0.00%
>         IDT_LIST:          0 GB         2 KB      0.00%
> ```
>
> </details>
```
west flash -d build/led_blinky-tiac_magpie

```

### Bridle Hello Shell

```
west build -p always -b tiac_magpie -d build/helloshell-tiac_magpie bridle/samples/helloshell

```
> <details>
>
> <summary>West build output for Bridle Hello Shell (click to expand or collapse)</summary>
>
> ```
> -- west build: generating a build system
> Loading Zephyr default modules (Zephyr base).
> -- Application: .../TIAC/ws-bridle-3.5/bridle/samples/helloshell
> -- CMake version: 3.27.7
> Loading Bridle default modules (Bridle repository).
> -- Bridle version: 3.5.1 (.../TIAC/ws-bridle-3.5/bridle)
> -- Using Zephyr SDK 0.16.3 for building Bridle. (.../TIAC/ws-bridle-3.5/zephyr-sdk)
> -- Found Python3: .../TIAC/ws-bridle-3.5/.env/bin/python3.8 (found suitable version "3.8.10", minimum required is "3.8") found components: Interpreter
> -- Cache files will be written to: /home/user/.cache/zephyr
> -- Zephyr version: 3.5.0 (.../TIAC/ws-bridle-3.5/zephyr)
> -- Found west (found suitable version "1.2.0", minimum required is "0.14.0")
> -- Board: tiac_magpie
> -- Found host-tools: zephyr 0.16.3 (.../TIAC/ws-bridle-3.5/zephyr-sdk)
> -- Found toolchain: zephyr 0.16.3 (.../TIAC/ws-bridle-3.5/zephyr-sdk)
> -- Found Dtc: .../TIAC/ws-bridle-3.5/zephyr-sdk/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.6.0", minimum required is "1.4.6")
> -- Found BOARD.dts: .../TIAC/ws-bridle-3.5/bridle/boards/arm/tiac_magpie/tiac_magpie.dts
> -- Generated zephyr.dts: .../TIAC/ws-bridle-3.5/build/helloshell-tiac_magpie/zephyr/zephyr.dts
> -- Generated devicetree_generated.h: .../TIAC/ws-bridle-3.5/build/helloshell-tiac_magpie/zephyr/include/generated/devicetree_generated.h
> -- Including generated dts.cmake file: .../TIAC/ws-bridle-3.5/build/helloshell-tiac_magpie/zephyr/dts.cmake
> Parsing .../TIAC/ws-bridle-3.5/zephyr/Kconfig
> Loaded configuration '.../TIAC/ws-bridle-3.5/bridle/boards/arm/tiac_magpie/tiac_magpie_defconfig'
> Merged configuration '.../TIAC/ws-bridle-3.5/bridle/samples/helloshell/prj.conf'
> Merged configuration '.../TIAC/ws-bridle-3.5/bridle/samples/helloshell/boards/tiac_magpie.conf'
> Configuration saved to '.../TIAC/ws-bridle-3.5/build/helloshell-tiac_magpie/zephyr/.config'
> Kconfig header saved to '.../TIAC/ws-bridle-3.5/build/helloshell-tiac_magpie/zephyr/include/generated/autoconf.h'
> -- Found GnuLd: .../TIAC/ws-bridle-3.5/zephyr-sdk/arm-zephyr-eabi/bin/../lib/gcc/arm-zephyr-eabi/12.2.0/../../../../arm-zephyr-eabi/bin/ld.bfd (found version "2.38")
> -- The C compiler identification is GNU 12.2.0
> -- The CXX compiler identification is GNU 12.2.0
> -- The ASM compiler identification is GNU
> -- Found assembler: .../TIAC/ws-bridle-3.5/zephyr-sdk/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
> -- Configuring done (5.9s)
> -- Generating done (0.1s)
> -- Build files have been written to: .../TIAC/ws-bridle-3.5/build/helloshell-tiac_magpie
> -- west build: building application
> [1/212] Preparing syscall dependency handling
>
> [2/212] Generating include/generated/version.h
> -- Zephyr version: 3.5.0 (.../ws-bridle-3.5/zephyr), build: zephyr-v3.5.0-133-g8aaece64bb17
> [3/212] Generating ../../zephyr/include/generated/version_bridle.h
> -- Bridle version: 3.5.1 (.../ws-bridle-3.5/bridle), build: bridle-v3.5.1
> … … …
> … … …
> … … …
> [212/212] Linking C executable zephyr/zephyr.elf
> Memory region         Used Size  Region Size  %age Used
>            FLASH:      110376 B         2 MB      5.26%
>              RAM:       26824 B       384 KB      6.82%
>             QSPI:          0 GB       256 MB      0.00%
>             DTCM:          0 GB       128 KB      0.00%
>         IDT_LIST:          0 GB         2 KB      0.00%
> ```
>
> </details>
```
west flash -d build/helloshell-tiac_magpie

```
