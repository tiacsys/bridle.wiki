Release Notes
: https://bridle.tiac-systems.net/doc/4.3/bridle/release_notes.html

Required Tools
: https://bridle.tiac-systems.net/doc/4.3/bridle/gs_recommended_versions.html#required-tools
- Python 3.10 – **but Bridle requires Python 3.12** (tested 3.12.3 … 3.12.11)
- CMake 3.20.5 (tested 3.20.5 … 4.2.1)
- DTC 1.4.6 (1.4.7 … 1.7.1)

Installing Bridle manually
: https://bridle.tiac-systems.net/doc/4.3/bridle/gs_installing.html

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
   mkdir ws-bridle-4.3 && cd ws-bridle-4.3

   ```
1. Setup Python Virtual Environment for West
   ```
   python3.12 -m venv --clear --copies --prompt="$(basename $(pwd))[$(python3.12 --version)]" .env
   source .env/bin/activate
   pip3 install --upgrade pip
   pip3 install --upgrade setuptools
   pip3 install --upgrade west

   ```
1. Cloning the Repositories with West
   ```
   west init -m https://github.com/tiacsys/bridle --mr v4.3-branch
   west update

   ```
1. Export a [Zephyr CMake package](https://bridle.tiac-systems.net/doc/4.3/zephyr/guides/zephyr_cmake_package.html#cmake-pkg)
   ```
   west zephyr-export

   ```
1. Export a [Bridle CMake package](https://bridle.tiac-systems.net/doc/4.3/bridle/west_bridle_cmds.html#installing-cmake-packages-west-bridle-export)
   ```
   west bridle-export

   ```
1. Installing all required Python dependencies
   ```
   west packages pip --install

   ```
1. Installing additional binary blobs
   ```
   west blobs --auto-accept fetch

   ```

### Install legacy tools locally into the workspace

> [!CAUTION]
> Avoid installation in any global context, e.g. users home or `/opt` folder.
>
> Minimal required versions of legacy tools are:
>
> - CMake 3.20.5
> - DTC 1.4.6 (under Linux provided by Zephyr SDK as 1.7.0)
> - Zephyr SDK 0.17.4

1. Install the [CMake](https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/getting_started/installation_linux.html#cmake)
   into the always activated local Python Virtual Environment
   ```
   pip3 install --upgrade "cmake>=3.20.5,<4.2.2"

   ```

1. Install the [Zephyr Software Development Kit (SDK)](https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk)
   into the global `/opt` folder
   ```
   wget https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.4/zephyr-sdk-0.17.4_linux-x86_64.tar.xz
   wget -O - https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v0.17.4/sha256.sum | shasum --check --ignore-missing

   ```
   ```
   tar -xvf zephyr-sdk-0.17.4_linux-x86_64.tar.xz \
       --xform='s/^zephyr-sdk-0.17.4/zephyr-sdk/'
   ./zephyr-sdk/setup.sh -h -t all

   ```
   > <details>
   >
   > <summary>Zephyr SDK installer output (click to expand or collapse)</summary>
   >
   > ```
   > Zephyr SDK 0.17.4 Setup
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

git -C zephyr checkout -b v4.3-branch origin/v4.3-branch
git -C zephyr checkout -b tiacsys/v4.3-branch origin/tiacsys/v4.3-branch

git -C zephyr track
(cd zephyr && gitk --all) &

```
> <details>
>
> <summary>Git track output for Zephyr (click to expand or collapse)</summary>
>
> ```
> local: manifest-rev <--sync--> remote:
> local: heads/tiacsys/v4.3-branch <--sync--> remote: origin/tiacsys/v4.3-branch
> local: v4.3-branch <--sync--> remote: origin/v4.3-branch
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

### Extend CANnectivity repository for maintenance purposes

> [!IMPORTANT]
> Ensure that you always execute the following commands within and
> at the top level of the previously set up workspace folder!

```
git -C cannectivity config set --local pull.ff only

git -C cannectivity remote add upstream https://github.com/CANnectivity/cannectivity.git
git -C cannectivity remote add origin git@github.com:tiacsys/cannectivity.git
git -C cannectivity remote update --prune

git -C cannectivity checkout -b v1.3-branch origin/v1.3-branch
git -C cannectivity checkout -b tiacsys/v1.3-branch origin/tiacsys/v1.3-branch

git -C cannectivity track
(cd cannectivity && gitk --all) &

```
> <details>
>
> <summary>Git track output for Zephyr (click to expand or collapse)</summary>
>
> ```
> local: manifest-rev <--sync--> remote:
> local: heads/tiacsys/v1.3-branch <--sync--> remote: origin/tiacsys/v1.3-branch
> local: v1.3-branch <--sync--> remote: origin/v1.3-branch
> --Remotes
> origin	git@github.com:tiacsys/cannectivity.git (fetch)
> origin	git@github.com:tiacsys/cannectivity.git (push)
> tiacsys	https://github.com/tiacsys/cannectivity (fetch)
> tiacsys	https://github.com/tiacsys/cannectivity (push)
> upstream	https://github.com/CANnectivity/cannectivity.git (fetch)
> upstream	https://github.com/CANnectivity/cannectivity.git (push)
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

git -C bridle checkout -b v4.3-next origin/v4.3-next

git -C bridle track
(cd bridle && gitk --all) &

```
> <details>
>
> <summary>Git track output for Bridle (click to expand or collapse)</summary>
>
> ```
> local: v4.3-branch <--sync--> remote: origin/v4.3-branch
> local: v4.3-next <--sync--> remote: origin/v4.3-next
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

TiaC Magpie F777NI
: https://bridle.tiac-systems.net/doc/4.3/bridle/boards/tiac/magpie_f777ni/doc/index.html
- https://bridle.tiac-systems.net/doc/4.3/bridle/boards/tiac/magpie_f777ni/doc/samples/basic/blinky.html
- https://bridle.tiac-systems.net/doc/4.3/bridle/boards/tiac/magpie_f777ni/doc/samples/basic/helloshell.html

### Zephyr LED Blinky

```
west build -p always -b magpie_f777ni -d build/led_blinky-magpie_f777ni zephyr/samples/basic/blinky

```
> <details>
>
> <summary>West build output for Zephyr LED Blinky (click to expand or collapse)</summary>
>
> ```
> -- west build: generating a build system
> Loading Zephyr default modules (Zephyr base).
> -- Application: .../ws-bridle-4.3/zephyr/samples/basic/blinky
> -- CMake version: 4.2.1
> Loading Bridle default modules (Bridle workspace).
> -- Bridle version: 4.3.0 (.../ws-bridle-4.3/bridle)
> -- Found Python3: .../ws-bridle-4.3/.env/bin/python3.12 (found suitable version "3.12.11", minimum required is "3.10") found components: Interpreter
> -- Cache files will be written to: /home/user/.cache/zephyr
> --  [✓] Found toolchain: 0.17.4 (.../ws-bridle-4.3/zephyr-sdk)
> -- Zephyr version: 4.3.0 (.../ws-bridle-4.3/zephyr)
> -- Found west (found suitable version "1.4.0", minimum required is "0.14.0")
> -- Board: magpie_f777ni, qualifiers: stm32f777xx
> -- Found host-tools: zephyr 0.17.4 (.../ws-bridle-4.3/zephyr-sdk)
> -- Found toolchain: zephyr 0.17.4 (.../ws-bridle-4.3/zephyr-sdk)
> -- Found Dtc: .../ws-bridle-4.3/zephyr-sdk/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.7.0", minimum required is "1.4.6")
> -- Found BOARD.dts: .../ws-bridle-4.3/bridle/boards/tiac/magpie_f777ni/magpie_f777ni.dts
> -- Generated zephyr.dts: .../ws-bridle-4.3/build/led_blinky-magpie_f777ni/zephyr/zephyr.dts
> -- Generated pickled edt: .../ws-bridle-4.3/build/led_blinky-magpie_f777ni/zephyr/edt.pickle
> -- Generated devicetree_generated.h: .../ws-bridle-4.3/build/led_blinky-magpie_f777ni/zephyr/include/generated/zephyr/devicetree_generated.h
> Parsing .../ws-bridle-4.3/zephyr/Kconfig
> Loaded configuration '.../ws-bridle-4.3/bridle/boards/tiac/magpie_f777ni/magpie_f777ni_defconfig'
> Merged configuration '.../ws-bridle-4.3/zephyr/samples/basic/blinky/prj.conf'
> Configuration saved to '.../ws-bridle-4.3/build/led_blinky-magpie_f777ni/zephyr/.config'
> Kconfig header saved to '.../ws-bridle-4.3/build/led_blinky-magpie_f777ni/zephyr/include/generated/zephyr/autoconf.h'
> -- Found GnuLd: .../ws-bridle-4.3/zephyr-sdk/arm-zephyr-eabi/arm-zephyr-eabi/bin/ld.bfd (found version "2.38")
> -- The C compiler identification is GNU 12.2.0
> -- The CXX compiler identification is GNU 12.2.0
> -- The ASM compiler identification is GNU
> -- Found assembler: .../ws-bridle-4.3/zephyr-sdk/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
>
> 	---------------------------------------------------------------------
> 	--- NOTICE: Use unofficially supported SoC:	'stm32f777xx'
> 	--- Relying on upstream startup and initialization code in:
> 	---	'zephyr/soc/st/stm32'
> 	---	'zephyr/soc/st/stm32/stm32f7x'
> 	---------------------------------------------------------------------
>
> -- Using ccache: /usr/bin/ccache
> -- Found gen_kobject_list: .../ws-bridle-4.3/zephyr/scripts/build/gen_kobject_list.py
> -- Configuring done (13.0s)
> -- Generating done (0.3s)
> -- Build files have been written to: .../ws-bridle-4.3/build/led_blinky-magpie_f777ni
> -- west build: building application
> [1/164] Preparing syscall dependency handling
>
> [2/164] Generating include/generated/zephyr/version.h
> -- Zephyr version: 4.3.0 (.../ws-bridle-4.3/zephyr), build: v4.3.0-183-g2cce1bd5c7c3
> [3/164] Generating ../../zephyr/include/generated/bridle/version.h
> -- Bridle version: 4.3.0 (.../ws-bridle-4.3/bridle), build: bridle-v4.3.0-31-g64678895cf0d
> … … …
> … … …
> … … …
> [164/164] Linking C executable zephyr/zephyr.elf
> Memory region         Used Size  Region Size  %age Used
>            FLASH:       25540 B         2 MB      1.22%
>              RAM:        4864 B       384 KB      1.24%
> QSPI_PLACEHOLDER:          0 GB       256 MB      0.00%
>            SRAM0:          0 GB       384 KB      0.00%
>             DTCM:          0 GB       128 KB      0.00%
>         IDT_LIST:          0 GB        32 KB      0.00%
> Generating files from .../ws-bridle-4.3/build/led_blinky-magpie_f777ni/zephyr/zephyr.elf for board: magpie_f777ni
> ```
>
> </details>
```
west flash -d build/led_blinky-magpie_f777ni

```

### Bridle Hello Shell

```
west build -p always -b magpie_f777ni -d build/helloshell-magpie_f777ni bridle/samples/helloshell

```
> <details>
>
> <summary>West build output for Bridle Hello Shell (click to expand or collapse)</summary>
>
> ```
> -- west build: generating a build system
> Loading Zephyr default modules (Zephyr base).
> -- Application: .../ws-bridle-4.3/bridle/samples/helloshell
> -- CMake version: 4.2.1
> Loading Bridle default modules (Bridle repository).
> -- Bridle version: 4.3.0 (.../ws-bridle-4.3/bridle)
> -- Found Python3: .../ws-bridle-4.3/.env/bin/python3.12 (found suitable version "3.12.11", minimum required is "3.10") found components: Interpreter
> -- Cache files will be written to: /home/user/.cache/zephyr
> --  [✓] Found toolchain: 0.17.4 (.../ws-bridle-4.3/zephyr-sdk)
> -- Zephyr version: 4.3.0 (.../ws-bridle-4.3/zephyr)
> -- Found west (found suitable version "1.4.0", minimum required is "0.14.0")
> -- Board: magpie_f777ni, qualifiers: stm32f777xx
> -- Found host-tools: zephyr 0.17.4 (.../ws-bridle-4.3/zephyr-sdk)
> -- Found toolchain: zephyr 0.17.4 (.../ws-bridle-4.3/zephyr-sdk)
> -- Found Dtc: .../ws-bridle-4.3/zephyr-sdk/sysroots/x86_64-pokysdk-linux/usr/bin/dtc (found suitable version "1.7.0", minimum required is "1.4.6")
> -- Found BOARD.dts: .../ws-bridle-4.3/bridle/boards/tiac/magpie_f777ni/magpie_f777ni.dts
> -- Generated zephyr.dts: .../ws-bridle-4.3/build/helloshell-magpie_f777ni/zephyr/zephyr.dts
> -- Generated pickled edt: .../ws-bridle-4.3/build/helloshell-magpie_f777ni/zephyr/edt.pickle
> -- Generated devicetree_generated.h: .../ws-bridle-4.3/build/helloshell-magpie_f777ni/zephyr/include/generated/zephyr/devicetree_generated.h
>
> warning: DATE_SHELL (defined at subsys/shell/modules/Kconfig:12) was assigned the value 'y' but got
> the value 'n'. Check these unsatisfied dependencies: POSIX_TIMERS (=n). See
> http://docs.zephyrproject.org/latest/kconfig.html#CONFIG_DATE_SHELL and/or look up DATE_SHELL in the
> menuconfig/guiconfig interface. The Application Development Primer, Setting Configuration Values,
> and Kconfig - Tips and Best Practices sections of the manual might be helpful too.
>
> Parsing .../ws-bridle-4.3/zephyr/Kconfig
> Loaded configuration '.../ws-bridle-4.3/bridle/boards/tiac/magpie_f777ni/magpie_f777ni_defconfig'
> Merged configuration '.../ws-bridle-4.3/bridle/samples/helloshell/prj.conf'
> Merged configuration '.../ws-bridle-4.3/bridle/samples/helloshell/boards/magpie_f777ni.conf'
> Configuration saved to '.../ws-bridle-4.3/build/helloshell-magpie_f777ni/zephyr/.config'
> Kconfig header saved to '.../ws-bridle-4.3/build/helloshell-magpie_f777ni/zephyr/include/generated/zephyr/autoconf.h'
> -- Found GnuLd: .../ws-bridle-4.3/zephyr-sdk/arm-zephyr-eabi/arm-zephyr-eabi/bin/ld.bfd (found version "2.38")
> -- The C compiler identification is GNU 12.2.0
> -- The CXX compiler identification is GNU 12.2.0
> -- The ASM compiler identification is GNU
> -- Found assembler: .../ws-bridle-4.3/zephyr-sdk/arm-zephyr-eabi/bin/arm-zephyr-eabi-gcc
>
> 	---------------------------------------------------------------------
> 	--- NOTICE: Use unofficially supported SoC:	'stm32f777xx'
> 	--- Relying on upstream startup and initialization code in:
> 	---	'zephyr/soc/st/stm32'
> 	---	'zephyr/soc/st/stm32/stm32f7x'
> 	---------------------------------------------------------------------
>
> -- Using ccache: /usr/bin/ccache
> -- Found gen_kobject_list: .../ws-bridle-4.3/zephyr/scripts/build/gen_kobject_list.py
> -- Configuring done (9.4s)
> -- Generating done (0.3s)
> -- Build files have been written to: .../ws-bridle-4.3/build/helloshell-magpie_f777ni
> -- west build: building application
> [1/348] Preparing syscall dependency handling
>
> [2/348] Generating include/generated/zephyr/version.h
> -- Zephyr version: 4.3.0 (.../ws-bridle-4.3/zephyr), build: v4.3.0-183-g2cce1bd5c7c3
> [3/348] Generating ../../zephyr/include/generated/bridle/version.h
> -- Bridle version: 4.3.0 (.../ws-bridle-4.3/bridle), build: bridle-v4.3.0-31-g64678895cf0d
> … … …
> … … …
> … … …
> [348/348] Linking C executable zephyr/zephyr.elf
> Memory region         Used Size  Region Size  %age Used
>            FLASH:      276088 B         2 MB     13.16%
>              RAM:       65464 B       384 KB     16.65%
> QSPI_PLACEHOLDER:          0 GB       256 MB      0.00%
>            SRAM0:          0 GB       384 KB      0.00%
>             DTCM:       12544 B       128 KB      9.57%
>         IDT_LIST:          0 GB        32 KB      0.00%
> Generating files from .../ws-bridle-4.3/build/helloshell-magpie_f777ni/zephyr/zephyr.elf for board: magpie_f777ni
> ```
>
> </details>
```
west flash -d build/helloshell-magpie_f777ni

```
