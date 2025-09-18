Release Notes
: https://bridle.tiac-systems.net/doc/3.3/bridle/release_notes.html

Required Tools
: https://bridle.tiac-systems.net/doc/3.3/bridle/gs_recommended_versions.html#required-tools
- Python 3.8 (tested 3.8.2 … 3.8.10)
- CMake 3.20.0 (tested 3.20.5 … 3.24.1)
- DTC 1.4.6 (1.4.7 … 1.6.0)

Installing Bridle manually
: https://bridle.tiac-systems.net/doc/3.3/bridle/gs_installing.html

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
   mkdir ws-bridle-3.3 && cd ws-bridle-3.3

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
   west init -m https://github.com/tiacsys/bridle --mr v3.3-branch
   west update

   ```
1. Export a [Zephyr CMake package](https://bridle.tiac-systems.net/doc/3.3/zephyr/guides/zephyr_cmake_package.html#cmake-pkg)
   ```
   west zephyr-export

   ```
1. <details>

   <summary>OPTIONAL – non mandatory – may cause conflicts with later Bridle releases</summary>

   Export a [Bridle CMake package](https://bridle.tiac-systems.net/doc/3.3/bridle/west_bridle_cmds.html#installing-cmake-packages-west-bridle-export)
   ```
   west bridle-export

   ```

   </details>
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
> - CMake 3.20.0
> - DTC 1.4.6 (under Linux provided by Zephyr SDK as 1.6.0)
> - Zephyr SDK 0.15.2

1. Install the [CMake](https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/getting_started/installation_linux.html#cmake)
   into the always activated local Python Virtual Environment
   ```
   pip3 install --upgrade "cmake>=3.20.0,<3.24.2"

   ```

1. Install the [Zephyr Software Development Kit (SDK)](https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk)
   into the global `/opt` folder
   ```
   wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.15.2/zephyr-sdk-0.15.2_linux-x86_64.tar.gz
   wget -O - https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.15.2/sha256.sum | shasum --check --ignore-missing

   ```
   ```
   tar -xvf zephyr-sdk-0.15.2_linux-x86_64.tar.gz \
       --xform='s/^zephyr-sdk-0.15.2/zephyr-sdk/'
   ./zephyr-sdk/setup.sh -h -t all

   ```
   > <details>
   >
   > <summary>Zephyr SDK installer output (click to expand or collapse)</summary>
   >
   > ```
   > Zephyr SDK 0.15.2 Setup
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

git -C zephyr checkout -b v3.3-branch origin/v3.3-branch
git -C zephyr checkout -b tiacsys/v3.3-branch origin/tiacsys/v3.3-branch

git -C zephyr track
(cd zephyr && gitk --all) &

```
> <details>
>
> <summary>Git track output for Zephyr (click to expand or collapse)</summary>
>
> ```
> local: manifest-rev <--sync--> remote:
> local: heads/tiacsys/v3.3-branch <--sync--> remote: origin/tiacsys/v3.3-branch
> local: v3.3-branch <--sync--> remote: origin/v3.3-branch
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

git -C bridle checkout -b v3.3-next origin/v3.3-next

git -C bridle track
(cd bridle && gitk --all) &

```
> <details>
>
> <summary>Git track output for Bridle (click to expand or collapse)</summary>
>
> ```
> local: v3.3-branch <--sync--> remote: origin/v3.3-branch
> local: v3.3-next <--sync--> remote: origin/v3.3-next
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
: https://bridle.tiac-systems.net/doc/3.3/bridle/boards/arm/tiac_magpie/doc/index.html
- https://bridle.tiac-systems.net/doc/3.3/bridle/boards/arm/tiac_magpie/doc/samples/basic/blinky.html
- https://bridle.tiac-systems.net/doc/3.3/bridle/boards/arm/tiac_magpie/doc/samples/basic/helloshell.html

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
> -- Application: .../ws-bridle-3.3/zephyr/samples/basic/blinky
> -- CMake version: 3.24.1
> Loading Bridle default modules (Bridle workspace).
> -- Bridle version: 3.3.1 (.../ws-bridle-3.3/bridle)
> -- Using Zephyr SDK 0.15.2 for building Bridle. (.../ws-bridle-3.3/zephyr-sdk)
> -- Found Python3: .../ws-bridle-3.3/.env/bin/python3.8 (found suitable exact version "3.8.10") found components: Interpreter
> -- Cache files will be written to: /home/user/.cache/zephyr
> -- Zephyr version: 3.3.0 (.../ws-bridle-3.3/zephyr)
> -- Found west (found suitable version "1.0.1", minimum required is "0.7.1")
> -- Board: tiac_magpie
> -- Found host-tools: zephyr 0.15.2 (.../ws-bridle-3.3/zephyr-sdk)
> -- Found toolchain: zephyr 0.15.2 (.../ws-bridle-3.3/zephyr-sdk)
> -- Found Dtc: .../ws-bridle-3.3/zephyr-sdk/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.6.0", minimum required is "1.4.6")
> -- Found BOARD.dts: .../ws-bridle-3.3/bridle/boards/arm/tiac_magpie/tiac_magpie.dts
> -- Generated zephyr.dts: .../ws-bridle-3.3/build/led_blinky-tiac_magpie/zephyr/zephyr.dts
> -- Generated devicetree_generated.h: .../ws-bridle-3.3/build/led_blinky-tiac_magpie/zephyr/include/generated/devicetree_generated.h
> -- Including generated dts.cmake file: .../ws-bridle-3.3/build/led_blinky-tiac_magpie/zephyr/dts.cmake
> Parsing .../ws-bridle-3.3/zephyr/Kconfig
> Loaded configuration '.../ws-bridle-3.3/bridle/boards/arm/tiac_magpie/tiac_magpie_defconfig'
> Merged configuration '.../ws-bridle-3.3/zephyr/samples/basic/blinky/prj.conf'
> Configuration saved to '.../ws-bridle-3.3/build/led_blinky-tiac_magpie/zephyr/.config'
> Kconfig header saved to '.../ws-bridle-3.3/build/led_blinky-tiac_magpie/zephyr/include/generated/autoconf.h'
> -- The C compiler identification is GNU 12.1.0
> -- The CXX compiler identification is GNU 12.1.0
> -- The ASM compiler identification is GNU
> -- Found assembler: .../ws-bridle-3.3/zephyr-sdk/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
> -- Configuring done
> -- Generating done
> -- Build files have been written to: .../ws-bridle-3.3/build/led_blinky-tiac_magpie
> -- west build: building application
> [1/173] Preparing syscall dependency handling
>
> [3/173] Generating include/generated/version.h
> -- Zephyr version: 3.3.0 (.../ws-bridle-3.3/zephyr), build: zephyr-v3.3.0-75-ge975a5c36bd7
> [4/173] Generating ../../zephyr/include/generated/version_bridle.h
> -- Bridle version: 3.3.1 (.../ws-bridle-3.3/bridle), build: bridle-v3.3.1
> … … …
> … … …
> … … …
> [173/173] Linking C executable zephyr/zephyr.elf
> Memory region         Used Size  Region Size  %age Used
>            FLASH:       23028 B         2 MB      1.10%
>              RAM:        4608 B       384 KB      1.17%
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
> -- Application: .../ws-bridle-3.3/bridle/samples/helloshell
> -- CMake version: 3.24.1
> Loading Bridle default modules (Bridle repository).
> -- Bridle version: 3.3.1 (.../ws-bridle-3.3/bridle)
> -- Using Zephyr SDK 0.15.2 for building Bridle. (.../ws-bridle-3.3/zephyr-sdk)
> -- Found Python3: .../ws-bridle-3.3/.env/bin/python3.8 (found suitable exact version "3.8.10") found components: Interpreter
> -- Cache files will be written to: /home/user/.cache/zephyr
> -- Zephyr version: 3.3.0 (.../ws-bridle-3.3/zephyr)
> -- Found west (found suitable version "1.0.1", minimum required is "0.7.1")
> -- Board: tiac_magpie
> -- Found host-tools: zephyr 0.15.2 (.../ws-bridle-3.3/zephyr-sdk)
> -- Found toolchain: zephyr 0.15.2 (.../ws-bridle-3.3/zephyr-sdk)
> -- Found Dtc: .../ws-bridle-3.3/zephyr-sdk/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.6.0", minimum required is "1.4.6")
> -- Found BOARD.dts: .../ws-bridle-3.3/bridle/boards/arm/tiac_magpie/tiac_magpie.dts
> -- Generated zephyr.dts: .../ws-bridle-3.3/build/helloshell-tiac_magpie/zephyr/zephyr.dts
> -- Generated devicetree_generated.h: .../ws-bridle-3.3/build/helloshell-tiac_magpie/zephyr/include/generated/devicetree_generated.h
> -- Including generated dts.cmake file: .../ws-bridle-3.3/build/helloshell-tiac_magpie/zephyr/dts.cmake
> Parsing .../ws-bridle-3.3/zephyr/Kconfig
> Loaded configuration '.../ws-bridle-3.3/bridle/boards/arm/tiac_magpie/tiac_magpie_defconfig'
> Merged configuration '.../ws-bridle-3.3/bridle/samples/helloshell/prj.conf'
> Configuration saved to '.../ws-bridle-3.3/build/helloshell-tiac_magpie/zephyr/.config'
> Kconfig header saved to '.../ws-bridle-3.3/build/helloshell-tiac_magpie/zephyr/include/generated/autoconf.h'
> -- The C compiler identification is GNU 12.1.0
> -- The CXX compiler identification is GNU 12.1.0
> -- The ASM compiler identification is GNU
> -- Found assembler: .../ws-bridle-3.3/zephyr-sdk/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
> -- Configuring done
> -- Generating done
> -- Build files have been written to: .../ws-bridle-3.3/build/helloshell-tiac_magpie
> -- west build: building application
> [1/224] Preparing syscall dependency handling
>
> [2/224] Generating include/generated/version.h
> -- Zephyr version: 3.3.0 (.../ws-bridle-3.3/zephyr), build: zephyr-v3.3.0-75-ge975a5c36bd7
> [3/224] Generating ../../zephyr/include/generated/version_bridle.h
> -- Bridle version: 3.3.1 (.../ws-bridle-3.3/bridle), build: bridle-v3.3.1
> … … …
> … … …
> … … …
> [224/224] Linking C executable zephyr/zephyr.elf
> Memory region         Used Size  Region Size  %age Used
>            FLASH:       90032 B         2 MB      4.29%
>              RAM:       17928 B       384 KB      4.56%
>             DTCM:          0 GB       128 KB      0.00%
>         IDT_LIST:          0 GB         2 KB      0.00%
> ```
>
> </details>
```
west flash -d build/helloshell-tiac_magpie

```
