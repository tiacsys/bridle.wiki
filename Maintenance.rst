.. role:: raw-html(raw)
   :format: html

.. contents:: **Table of Contents**
   :backlinks: top
   :depth: 2

List of supported features per release
======================================

.. list-table::
   :align: center
   :widths: 50 55 50 50 45 55 40
   :header-rows: 1
   :stub-columns: 1

   * - Bridle_ (Zephyr_)
     - PIP resolver
     - Zephyr_
     - West_ [#]_
     - CMake_
     - Sphinx_
     - QA

   * - ..
       ..
       .. Bridle v4.2
       ..
       ..
       | `4.3 <br43_>`_ (`4.3 <zr43_>`_)
       |
       | `4.3.0 <br430_>`_ (`4.3.0 <zr430_>`_)
       | :sup:`2025-12`
       |
     - | :code:`west packages pip`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┣ `Package Managers <https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/modules.html#package-manager-dependencies>`__
       | ┃ ┗ `PIP <https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/modules.html#python-pip>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`requirement-`\ …
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| :code:`files`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v4.2-branch/soc/st/stm32/stm32f7x/Kconfig.soc#L6>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v4.3-branch>`__
       | `CANnectivity <https://github.com/tiacsys/cannectivity/tree/tiacsys/v1.3-branch>`__
       | `UBXLib (U-Blox) <https://github.com/tiacsys/ubxlib/tree/62c0021cbf079b43cdd9a219e9b10b49ea616e19>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/modules/bridle/doc.cmake>`__
       | `Boards Extens. <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/modules/bridle/boards_extensions.cmake>`__
       | `Boards Deprec. <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/modules/bridle/boards_deprecated.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v4.3-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v4.3-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v4.3-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/CMakeLists.txt#L513>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/CMakeLists.txt#L347>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/CMakeLists.txt#L436>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/CMakeLists.txt#L449>`__,
         `CANnectivity <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/CMakeLists.txt#L456>`__
       |
       | **TURBO:**
         :code:`DT`,
         :code:`HW_FEATURES`
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/bridle/conf.py#L180>`__
       | :code:`{API}`\ -ref: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/bridle/conf.py#L181>`__
       | :code:`{API}`\ -tip: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/bridle/conf.py#L182>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/bridle/conf.py#L185>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `API Overview <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/_extensions/bridle/api_overview.py>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v4.3-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Tables from Rows or Sample YAML <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/_extensions/bridle/table_from_rows.py>`__,
         `Manifest Projects <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/_extensions/bridle/manifest_projects_table.py>`__,
         `Warnings Filter <https://github.com/tiacsys/bridle/blob/v4.3-branch/doc/_extensions/bridle/warnings_filter.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | BinaryFiles
       | BoardYml
       | Checkpatch
       | ClangFormat
       | DevicetreeBindings
       | GitDiffCheck
       | Gitlint
       | Identity
       | ImageSize
       | KconfigBasic
       | |nbsp| |nbsp| …NoModules
       | KconfigHWMv2
       | KeepSorted
       | MaintainersFormat
       | ModulesMaintainers
       | Nits
       | Pylint
       | Ruff
       | SphinxLint
       | SysbuildKconfigBasic
       | |nbsp| |nbsp| …NoModules
       | TextEncoding
       | YAMLLint
       |
       | **Tests:**
       | Samples Integration
       | Shield Integration
       | HiL Integration
       | Upstream Tests

   * - ..
       ..
       .. Bridle v4.2
       ..
       ..
       | `4.2 <br42_>`_ (`4.2 <zr42_>`_)
       |
       | `4.2.0 <br420_>`_ (`4.2.0 <zr420_>`_)
       | :sup:`2025-08`
       |
     - | :code:`west packages pip`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┣ `Package Managers <https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/modules.html#package-manager-dependencies>`__
       | ┃ ┗ `PIP <https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/modules.html#python-pip>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`requirement-`\ …
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| :code:`files`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v4.2-branch/soc/st/stm32/stm32f7x/Kconfig.soc#L6>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v4.2-branch>`__
       | `UBXLib (U-Blox) <https://github.com/tiacsys/ubxlib/tree/62c0021cbf079b43cdd9a219e9b10b49ea616e19>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/modules/bridle/doc.cmake>`__
       | `Boards Extens. <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/modules/bridle/boards_extensions.cmake>`__
       | `Boards Deprec. <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/modules/bridle/boards_deprecated.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v4.2-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v4.2-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v4.2-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/CMakeLists.txt#L502>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/CMakeLists.txt#L347>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/CMakeLists.txt#L436>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/CMakeLists.txt#L449>`__
       |
       | **TURBO:**
         :code:`DT`,
         :code:`HW_FEATURES`
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/bridle/conf.py#L139>`__
       | :code:`{API}`\ -ref: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/bridle/conf.py#L140>`__
       | :code:`{API}`\ -tip: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/bridle/conf.py#L141>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/bridle/conf.py#L144>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `API Overview <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/_extensions/bridle/api_overview.py>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v4.2-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Tables from Rows or Sample YAML <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/_extensions/bridle/table_from_rows.py>`__,
         `Manifest Projects <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/_extensions/bridle/manifest_projects_table.py>`__,
         `Warnings Filter <https://github.com/tiacsys/bridle/blob/v4.2-branch/doc/_extensions/bridle/warnings_filter.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | BinaryFiles
       | BoardYml
       | Checkpatch
       | ClangFormat
       | DevicetreeBindings
       | GitDiffCheck
       | Gitlint
       | Identity
       | ImageSize
       | KconfigBasic
       | |nbsp| |nbsp| …NoModules
       | KconfigHWMv2
       | KeepSorted
       | MaintainersFormat
       | ModulesMaintainers
       | Nits
       | Pylint
       | Ruff
       | SphinxLint
       | SysbuildKconfigBasic
       | |nbsp| |nbsp| …NoModules
       | TextEncoding
       | YAMLLint
       |
       | **Tests:**
       | Samples Integration
       | Shield Integration
       | HiL Integration
       | Upstream Tests

   * - ..
       ..
       .. Bridle v4.1
       ..
       ..
       | `4.1 <br41_>`_ (`4.1 <zr41_>`_)
       |
       | `4.1.0 <br410_>`_ (`4.1.0 <zr410_>`_)
       | :sup:`2025-04`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v4.1-branch/soc/st/stm32/stm32f7x/Kconfig.soc#L6>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v4.1-branch>`__
       | `UBXLib (U-Blox) <https://github.com/tiacsys/ubxlib/tree/62c0021cbf079b43cdd9a219e9b10b49ea616e19>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/modules/bridle/doc.cmake>`__
       | `Boards Extens. <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/modules/bridle/boards_extensions.cmake>`__
       | `Boards Deprec. <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/modules/bridle/boards_deprecated.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v4.1-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v4.1-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v4.1-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/CMakeLists.txt#L502>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/CMakeLists.txt#L347>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/CMakeLists.txt#L436>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/CMakeLists.txt#L449>`__
       |
       | **TURBO:**
         :code:`DT`,
         :code:`HW_FEATURES`
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/bridle/conf.py#L142>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/bridle/conf.py#L145>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v4.1-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
         `Warnings Filter <https://github.com/tiacsys/bridle/blob/v4.1-branch/doc/_extensions/bridle/warnings_filter.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | BinaryFiles
       | BoardYml
       | Checkpatch
       | DevicetreeBindings
       | GitDiffCheck
       | Gitlint
       | Identity
       | ImageSize
       | KconfigBasic
       | |nbsp| |nbsp| …NoModules
       | KconfigHWMv2
       | KeepSorted
       | MaintainersFormat
       | ModulesMaintainers
       | Nits
       | Pylint
       | YAMLLint
       |
       | **Tests:**
       | Samples Integration
       | Shield Integration
       | HiL Integration
       | Upstream Tests

   * - ..
       ..
       .. Bridle v4.0
       ..
       ..
       | `4.0 <br40_>`_ (`4.0 <zr40_>`_)
       |
       | `4.0.0 <br400_>`_ (`4.0.0 <zr400_>`_)
       | :sup:`2024-12`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v4.0-branch/soc/st/stm32/stm32f7x/Kconfig.soc#L6>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v4.0-branch>`__
       | `UBXLib (U-Blox) <https://github.com/tiacsys/ubxlib/tree/62c0021cbf079b43cdd9a219e9b10b49ea616e19>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/modules/bridle/doc.cmake>`__
       | `Boards Extens. <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/modules/bridle/boards_extensions.cmake>`__
       | `Boards Deprec. <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/modules/bridle/boards_deprecated.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v4.0-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v4.0-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v4.0-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/CMakeLists.txt#L490>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/CMakeLists.txt#L345>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/CMakeLists.txt#L424>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/CMakeLists.txt#L437>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/bridle/conf.py#L142>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/bridle/conf.py#L145>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v4.0-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
         `Warnings Filter <https://github.com/tiacsys/bridle/blob/v4.0-branch/doc/_extensions/bridle/warnings_filter.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | BinaryFiles
       | BoardYml
       | Checkpatch
       | DevicetreeBindings
       | GitDiffCheck
       | Gitlint
       | Identity
       | ImageSize
       | KconfigBasic
       | |nbsp| |nbsp| …NoModules
       | KconfigHWMv2
       | KeepSorted
       | MaintainersFormat
       | ModulesMaintainers
       | Nits
       | Pylint
       | YAMLLint
       |
       | **Tests:**
       | Samples Integration
       | Shield Integration
       | HiL Integration
       | Upstream Tests

   * - ..
       ..
       .. Bridle v3.7
       ..
       ..
       | `3.7 <br37_>`_ (`3.7 <zr37_>`_)
       |
       | `3.7.1 <br371_>`_ (`3.7.1 <zr371_>`_)
       | :sup:`2024-12`
       | `3.7.0 <br370_>`_ (`3.7.0 <zr370_>`_)
       | :sup:`2024-09`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.7-branch/soc/st/stm32/stm32f7x/Kconfig.soc#L6>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.7-branch>`__
       | `UBXLib (U-Blox) <https://github.com/tiacsys/ubxlib/tree/62c0021cbf079b43cdd9a219e9b10b49ea616e19>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/modules/bridle/doc.cmake>`__
       | `Boards Extens. <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/modules/bridle/boards_extensions.cmake>`__
       | `Boards Deprec. <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/modules/bridle/boards_deprecated.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.7-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.7-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.7-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/CMakeLists.txt#L430>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/CMakeLists.txt#L339>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/CMakeLists.txt#L417>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/CMakeLists.txt#L430>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/bridle/conf.py#L137>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/bridle/conf.py#L140>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.7-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.7-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | BinaryFiles
       | BoardYml
       | Checkpatch
       | DevicetreeBindings
       | GitDiffCheck
       | Gitlint
       | Identity
       | ImageSize
       | KconfigBasic
       | |nbsp| |nbsp| …NoModules
       | KconfigHWMv2
       | KeepSorted
       | MaintainersFormat
       | ModulesMaintainers
       | Nits
       | Pylint
       | YAMLLint
       |
       | **Tests:**
       | Samples Integration
       | Shield Integration
       | HiL Integration
       | Upstream Tests

   * - ..
       ..
       .. Bridle v3.6
       ..
       ..
       | `3.6 <br36_>`_ (`3.6 <zr36_>`_)
       |
       | `3.6.1 <br361_>`_ (`3.6.1 <zr361_>`_)
       | :sup:`2024-08`
       | `3.6.0 <br360_>`_ (`3.6.0 <zr360_>`_)
       | :sup:`2024-03`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.6-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.6-branch>`__
       | `UBXLib (U-Blox) <https://github.com/tiacsys/ubxlib/tree/tiacsys/master>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.6-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.6-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.6-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.6-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.6-branch/cmake/modules/bridle/doc.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.6-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.6-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.6-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/CMakeLists.txt#L455>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/CMakeLists.txt#L339>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/CMakeLists.txt#L391>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/CMakeLists.txt#L403>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/bridle/conf.py#L137>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/bridle/conf.py#L139>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.6-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.6-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Nits
       | Identity
       | GitDiffCheck
       | Gitlint
       | Pylint
       | YAMLLint
       | MaintainersFormat
       | ModulesMaintainers
       | DevicetreeBindings
       | KconfigBasic
       | |nbsp| |nbsp| …NoModules
       | KconfigBasic
       | KeepSorted
       | ImageSize
       | BinaryFiles
       |
       | **Tests:**
       | Samples Integration
       | Shield Integration
       | HiL Integration

   * - ..
       ..
       .. Bridle v3.5
       ..
       ..
       | `3.5 <br35_>`_ (`3.5 <zr35_>`_)
       |
       | `3.5.1 <br351_>`_ (`3.5.1 <zr351_>`_)
       | :sup:`2024-03`
       | `3.5.0 <br350_>`_ (`3.5.0 <zr350_>`_)
       | :sup:`2023-10`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.5-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.5-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.5-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.5-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.5-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.5-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.5-branch/cmake/modules/bridle/doc.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.5-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.5-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.5-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/CMakeLists.txt#L455>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/CMakeLists.txt#L339>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/CMakeLists.txt#L391>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/CMakeLists.txt#L403>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/bridle/conf.py#L114>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/bridle/conf.py#L116>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.5-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.5-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | MaintainersFormat
       | Gitlint
       | YAMLLint
       | Devicetree
       | KconfigBasic
       | Pylint
       | Identity
       | Nits
       | ImageSize
       | BinaryFiles
       |
       | **Tests:**
       | Samples Integration
       | Shield Integration
       | HiL Integration

   * - ..
       ..
       .. Bridle v3.4
       ..
       ..
       | `3.4 <br34_>`_ (`3.4 <zr34_>`_)
       |
       | `3.4.1 <br341_>`_ (`3.4.1 <zr341_>`_)
       | :sup:`2023-08`
       | `3.4.0 <br340_>`_ (`3.4.0 <zr340_>`_)
       | :sup:`2023-06`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`snippet_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.4-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.4-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.4-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.4-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.4-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.4-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.4-branch/cmake/modules/bridle/doc.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.4-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.4-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.4-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/CMakeLists.txt#L412>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/CMakeLists.txt#L309>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/CMakeLists.txt#L356>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/CMakeLists.txt#L365>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/bridle/conf.py#L102>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/bridle/conf.py#L104>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.4-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.4-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | MaintainersFormat
       | Gitlint
       | YAMLLint
       | Devicetree
       | KconfigBasic
       | Pylint
       | Identity
       | Nits
       | ImageSize
       | BinaryFiles
       |
       | **Tests:**
       | Shield Integration
       | HiL Integration

   * - ..
       ..
       .. Bridle v3.3
       ..
       ..
       | `3.3 <br33_>`_ (`3.3 <zr33_>`_)
       |
       | `3.3.1 <br331_>`_ (`3.3.1 <zr331_>`_)
       | :sup:`2023-06`
       | `3.3.0 <br330_>`_ (`3.3.0 <zr330_>`_)
       | :sup:`2023-03`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.3-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       | $\\small\\textcolor{red}{\\textsf{may cause conflicts with}}$
       | $\\small\\textcolor{red}{\\textsf{later Bridle releases}}$
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.3-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.3-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.3-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.3-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.3-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.3-branch/cmake/modules/bridle/doc.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.3-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.3-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.3-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/CMakeLists.txt#L412>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/CMakeLists.txt#L309>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/CMakeLists.txt#L356>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/CMakeLists.txt#L365>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/bridle/conf.py#L102>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/bridle/conf.py#L104>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.3-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.3-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | MaintainersFormat
       | Gitlint
       | YAMLLint
       | Devicetree
       | KconfigBasic
       | Pylint
       | Identity
       | Nits
       | ImageSize
       | BinaryFiles
       |
       | **Tests:**
       | Shield Integration
       | HiL Integration

   * - ..
       ..
       .. Bridle v3.2
       ..
       ..
       | `3.2 <br32_>`_ (`3.2 <zr32_>`_)
       |
       | `3.2.0 <br320_>`_ (`3.2.0 <zr320_>`_)
       | :sup:`2023-02`
       |
     - | :code:`pip install`
       |
       | **2025-09:** broken
       |  :code:`clang-format` ⟵ :code:`pip`
       |  :code:`clang-format` ⟵ :code:`setuptools`
       | $\\small\\textcolor{red}{\\textsf{Invalid requirement:}}$
       | $\\small\\textcolor{red}{\\textsf{clang-format>=1.13x}}$
       | $\\small\\textcolor{red}{\\textsf{Expected end or}}$
       | $\\small\\textcolor{red}{\\textsf{semicolon}}$
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.2-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       | $\\small\\textcolor{red}{\\textsf{may cause conflicts with}}$
       | $\\small\\textcolor{red}{\\textsf{later Bridle releases}}$
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.2-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.2-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.2-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.2-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.2-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.2-branch/cmake/modules/bridle/doc.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.2-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.2-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.2-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/CMakeLists.txt#L412>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/CMakeLists.txt#L309>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/CMakeLists.txt#L356>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/CMakeLists.txt#L365>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/bridle/conf.py#L102>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/bridle/conf.py#L104>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.2-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.2-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | Gitlint
       | Devicetree
       | KconfigBasic
       | pylint
       | Identity
       | Nits
       |
       | **Tests:**
       | HiL Integration

   * - ..
       ..
       .. Bridle v3.1
       ..
       ..
       | `3.1 <br31_>`_ (`3.1 <zr31_>`_)
       |
       | `3.1.0 <br310_>`_ (`3.1.0 <zr310_>`_)
       | :sup:`2022-10`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.1-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       | $\\small\\textcolor{red}{\\textsf{may cause conflicts with}}$
       | $\\small\\textcolor{red}{\\textsf{later Bridle releases}}$
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.1-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.1-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.1-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.1-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.1-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.1-branch/cmake/modules/bridle/doc.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.1-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.1-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.1-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/CMakeLists.txt#L412>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/CMakeLists.txt#L309>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/CMakeLists.txt#L356>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/CMakeLists.txt#L365>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/bridle/conf.py#L102>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/bridle/conf.py#L104>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.1-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.1-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | Gitlint
       | Devicetree
       | KconfigBasic
       | pylint
       | Identity
       | Nits
       |
       | **Tests:**
       | HiL Integration

   * - ..
       ..
       .. Bridle v3.0
       ..
       ..
       | `3.0 <br30_>`_ (`3.0 <zr30_>`_)
       |
       | `3.0.1 <br301_>`_ (`3.0.1 <zr301_>`_)
       | :sup:`2024-02`
       | `3.0.0 <br300_>`_ (`3.0.0 <zr300_>`_)
       | :sup:`2022-04`
       |
     - | :code:`pip install`
       |
     - | `Module <https://bridle.tiac-systems.net/doc/3.0/zephyr/guides/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/3.0/zephyr/guides/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/3.0/zephyr/guides/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/3.0/zephyr/guides/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v3.0-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       | :code:`west bridle-export`
       | $\\small\\textcolor{red}{\\textsf{may cause conflicts with}}$
       | $\\small\\textcolor{red}{\\textsf{later Bridle releases}}$
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v3.0-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v3.0-branch/cmake/modules/bridle/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v3.0-branch/cmake/gen_version_h.cmake>`__
       |
       | `Required Tools <https://github.com/tiacsys/bridle/blob/v3.0-branch/cmake/modules/bridle/requirements.cmake>`__
       | `Toolchain Guard <https://github.com/tiacsys/bridle/blob/v3.0-branch/cmake/modules/bridle/toolchain.cmake>`__
       | `Doc Tools <https://github.com/tiacsys/bridle/blob/v3.0-branch/cmake/modules/bridle/doc.cmake>`__
       |
       | `Bridle Modules <https://github.com/tiacsys/bridle/blob/v3.0-branch/cmake/modules/bridle/default.cmake>`__
       |
       | `Bridle Package <https://github.com/tiacsys/bridle/tree/v3.0-branch/share/bridle-package/cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v3.0-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/CMakeLists.txt#L484>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/CMakeLists.txt#L317>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/CMakeLists.txt#L364>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/CMakeLists.txt#L435>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/bridle/conf.py#L102>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/bridle/conf.py#L104>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v3.0-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v3.0-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | Gitlint
       | Devicetree
       | KconfigBasic
       | pylint
       | Identity
       | Nits
       |
       | **Tests:**
       | HiL Integration

   * - ..
       ..
       .. Bridle v2.7
       ..
       ..
       | `2.7 <br27_>`_ (`2.7 <zr27_>`_)
       |
       | `2.7.1 <br271_>`_ (`2.7.1 <zr271_>`_)
       | :sup:`2022-03`
       |
     - | :code:`pip install`
       |
       | **2025-09:** broken
       |  :code:`junit2html` ⟵ :code:`Jinja2`
       | $\\small\\textcolor{red}{\\textsf{junit2html 31.0.2}}$
       | $\\small\\textcolor{red}{\\textsf{requires jinja2>=3.0}}$
       | $\\small\\textcolor{red}{\\textsf{but you have}}$
       | $\\small\\textcolor{red}{\\textsf{jinja2 2.11.3}}$
       |  :code:`sphinx-notfound-page` ⟵ :code:`Sphinx`
       | $\\small\\textcolor{red}{\\textsf{sphinx-notfound-page 1.1.0}}$
       | $\\small\\textcolor{red}{\\textsf{requires sphinx>=5}}$
       | $\\small\\textcolor{red}{\\textsf{but you have}}$
       | $\\small\\textcolor{red}{\\textsf{sphinx 4.5.0}}$
       |
     - | `Module <https://bridle.tiac-systems.net/doc/2.7/zephyr/guides/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/2.7/zephyr/guides/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/2.7/zephyr/guides/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/2.7/zephyr/guides/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v2.7-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v2.7-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v2.7-branch/cmake/version.cmake>`__
       | `version.h <https://github.com/tiacsys/bridle/blob/v2.7-branch/cmake/gen_version_h.cmake>`__
       |
       | `boilerplate <https://github.com/tiacsys/bridle/blob/v2.7-branch/cmake/boilerplate.cmake>`__
       |
       | `TSN Package <https://github.com/tiacsys/bridle/blob/v2.7-branch/share/tsn-package/cmake/TsnConfig.cmake>`__
       | `Zephyr Package <https://github.com/tiacsys/bridle/blob/v2.7-branch/share/zephyrbuild-package/cmake/ZephyrBuildConfig.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/CMakeLists.txt#L436>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/CMakeLists.txt#L259>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/CMakeLists.txt#L308>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/CMakeLists.txt#L387>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/bridle/conf.py#L99>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/bridle/conf.py#L100>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v2.7-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/_extensions/bridle/inventory_builder.py>`__,
         `Manifest Revisions <https://github.com/tiacsys/bridle/blob/v2.7-branch/doc/_extensions/bridle/manifest_revisions_table.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | Gitlint
       | Devicetree
       | KconfigBasic
       | pylint
       | Identity
       | Nits
       |
       | **Tests:**
       | HiL Integration

   * - ..
       ..
       .. Bridle v2.6
       ..
       ..
       | `2.6 <br26_>`_ (`2.6 <zr26_>`_)
       |
       | `2.6.0 <br260_>`_ (`2.6.0 <zr260_>`_)
       | :sup:`2021-07`
       |
     - | :code:`pip install`
       |
       | **2025-09:** broken
       |  :code:`Sphinx 3.5.4` ⟵ :code:`Jinja2 3.1.6`
       | $\\small\\textcolor{red}{\\textsf{ImportError: cannot import}}$
       | $\\small\\textcolor{red}{\\textsf{name 'environmentfilter'}}$
       | $\\small\\textcolor{red}{\\textsf{from 'jinja2'}}$
       |
     - | `Module <https://bridle.tiac-systems.net/doc/2.6/zephyr/guides/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/2.6/zephyr/guides/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/2.6/zephyr/guides/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/2.6/zephyr/guides/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v2.6-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v2.6-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v2.6-branch/cmake/version.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/CMakeLists.txt#L456>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/CMakeLists.txt#L262>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/CMakeLists.txt#L316>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/CMakeLists.txt#L400>`__
       |
       | :code:`{API}`\ -gen: `Sphinx <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/bridle/conf.py#L107>`__
       | :code:`{S}`\ to\ :code:`{B}`: `Sphinx <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/bridle/conf.py#L108>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/tree/v2.6-branch/doc/_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/_extensions/bridle/options_from_kconfig.py>`__
       |
       | **Sphinx files:**
         `TSN Include <https://github.com/tiacsys/bridle/tree/v2.6-branch/doc/_extensions/tsn_include>`__,
         `Inventory <https://github.com/tiacsys/bridle/blob/v2.6-branch/doc/_extensions/bridle/inventory_builder.py>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | Gitlint
       | Devicetree
       | KconfigBasic
       | pylint
       | Identity
       | Nits
       |
       | **Tests:**
       | HiL Integration

   * - ..
       ..
       .. Bridle v2.5
       ..
       ..
       | `2.5 <br25_>`_ (`2.5 <zr25_>`_)
       |
       | `2.5.0 <br250_>`_ (`2.5 <zr25_>`_)
       | :sup:`2021-06`
       |
     - | :code:`pip install`
       |
       | **2025-09:** broken
       |  :code:`Sphinx 3.3.1` ⟵ :code:`Jinja2 3.1.6`
       | $\\small\\textcolor{red}{\\textsf{ImportError: cannot import}}$
       | $\\small\\textcolor{red}{\\textsf{name 'environmentfilter'}}$
       | $\\small\\textcolor{red}{\\textsf{from 'jinja2'}}$
       |
     - | `Module <https://bridle.tiac-systems.net/doc/2.5/zephyr/guides/modules.html>`__
       | ┣ `Build <https://bridle.tiac-systems.net/doc/2.5/zephyr/guides/modules.html#module-integration-files-in-module>`__
       | ┃ ┣\ :code:`cmake`
       | ┃ ┣\ :code:`kconfig`
       | ┃ ┗ `Settings <https://bridle.tiac-systems.net/doc/2.5/zephyr/guides/modules.html#build-settings>`__
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`module_ext_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`board_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`dts_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`soc_root`
       | ┃ |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`arch_root`
       | ┗ `Twister <https://bridle.tiac-systems.net/doc/2.5/zephyr/guides/modules.html#twister-test-runner>`__
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`samples`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┣\ :code:`boards`
       | |nbsp| |nbsp| |nbsp| |nbsp| ┗\ :code:`tests`
       |
       | **SoC:**
       | `STM32F777XX <https://github.com/tiacsys/bridle/blob/v2.5-branch/soc/arm/stm32f767xx/Kconfig#L21>`__
       |
     - |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       |
       | **Custody:**
       | `Zephyr <https://github.com/tiacsys/zephyr/tree/tiacsys/v2.5-branch>`__
       |
     - | `BRIDLEVERSION <https://github.com/tiacsys/bridle/blob/v2.5-branch/cmake/version.cmake>`__
       |
     - | **DOCSET:**
         `Bridle <https://github.com/tiacsys/bridle/blob/v2.5-branch/doc/CMakeLists.txt#L283>`__,
         `Zephyr <https://github.com/tiacsys/bridle/blob/v2.5-branch/doc/CMakeLists.txt#L113>`__,
         `Devicetree Bindings <https://github.com/tiacsys/bridle/blob/v2.5-branch/doc/CMakeLists.txt#L426>`__,
         `Kconfig Reference <https://github.com/tiacsys/bridle/blob/v2.5-branch/doc/CMakeLists.txt#L383>`__
       |
       | :code:`{API}`\ -gen: `CMake <https://github.com/tiacsys/bridle/blob/v2.5-branch/doc/CMakeLists.txt#L197>`__
       | :code:`{S}`\ to\ :code:`{B}`: `CMake <https://github.com/tiacsys/bridle/blob/v2.5-branch/doc/CMakeLists.txt#L208>`__
       |
       | **Bridle files:**
         `Link Roles <https://github.com/tiacsys/bridle/blob/v2.5-branch/scripts/sphinx_extensions/bridle/link-roles.py>`__
       |
       | **API and Kconfig bridge:**
         `Interbreathe <https://github.com/tiacsys/bridle/blob/v2.5-branch/scripts/sphinx_extensions/interbreathe>`__,
         `Options from Kconfig <https://github.com/tiacsys/bridle/blob/v2.5-branch/scripts/sphinx_extensions/options_from_kconfig>`__
       |
     - | **License:**
       | Apache-2.0
       | Permissive
       |
       | **Merge:**
       | Conflicts
       |
       | **Manifest:**
       | Compare
       | DNM Labeling
       |
       | **Compliance:**
       | Codeowners
       | Gitlint
       | Devicetree
       | KconfigBasic
       | pylint
       | Identity
       | Nits
       |
       | **Tests:**
       | HiL Integration

.. [#]

   .. rubric:: **Custody:**

   :Zephyr: with TSN patches, adaptions, and contributions
   :UBXlib: with TSN patches, adaptions, and contributions

List of used third-party components per release
===============================================

.. list-table::
   :align: center
   :widths: 75 50 50 50 50 50 50 50 50
   :header-rows: 1
   :stub-columns: 3

   * - Bridle_
     - West [#]_
     - Zephyr [#]_
     - .. west list | grep hal
       HAL
     - .. west list | grep lib
       LIB
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       CRYPTO/BOOT/TEE
     - .. west list | grep fs
       FS
     - .. west list | grep debug
       DEBUG
     - .. west list | grep tools
       TOOLS

   * - ..
       ..
       .. Bridle v4.3
       ..
       ..
       | `4.3 <br43_>`_
       | :sup:`2025-12`
       |
       |
       | `RN <br43rn_>`_
       | `RQ <br43rqt_>`_
       | `GS <br43gs_>`_
       |
       | CANnectivity [#]_
       |
       | `GS <cannectivity13gs_>`_
       |
     - .. West
       | `1.4.0 <west140_>`_
       | :sup:`2025-05`
       |
       |
       | `RN <west140rn_>`_
       |
       |
     - .. Zephyr
       | `4.3 <zr43_>`_
       | :sup:`2025-11`
       |
       | $\\small\\textcolor{green}{\\textsf{2026-10}}$
       | `RN <zr43rn_>`_
       |
       | `GS <zr43gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v6
       | CMSIS v5
       |
       | ADI
       | Altera
       | Ambiq
       | Bouffalo Lab
       | Espressif
       | Ethos-U NPU
       | GigaDevice
       | Infineon
       | Intel
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | SiFli Technologies
       | Silicon Labs
       | ST
       | STM32
       | TDK
       | Telink
       | TI
       | WinChipHead
       | WürthElektronik
       | Xtensa
     - .. west list | grep lib
       | HostAP
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | ACPICA
       | CHRE
       | UBXLib (U-Blox)
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       |
       | MCUboot
       |
       | TF-A
       | TF-M
       |
       | TF-M Tests
       | PSA Tests
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v4.2
       ..
       ..
       | `4.2 <br42_>`_
       | :sup:`2025-08`
       |
       |
       | `RN <br42rn_>`_
       | `RQ <br42rqt_>`_
       | `GS <br42gs_>`_
       |
     - .. West
       | `1.4.0 <west140_>`_
       | :sup:`2025-05`
       |
       |
       | `RN <west140rn_>`_
       |
       |
     - .. Zephyr
       | `4.2 <zr42_>`_
       | :sup:`2025-07`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr42rn_>`_
       |
       | `GS <zr42gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v6
       | CMSIS v5
       |
       | ADI
       | Altera
       | Ambiq
       | Atmel
       | Bouffalo Lab
       | Espressif
       | Ethos-U NPU
       | GigaDevice
       | Infineon
       | Intel
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | Silicon Labs
       | ST
       | STM32
       | TDK
       | Telink
       | TI
       | WinChipHead
       | WürthElektronik
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | ACPICA
       | CHRE
       | UBXLib (U-Blox)
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
       |
       | MCUboot
       |
       | TF-A
       | TF-M
       |
       | TF-M Tests
       | PSA Tests
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v4.1
       ..
       ..
       | `4.1 <br41_>`_
       | :sup:`2025-04`
       |
       |
       | `RN <br41rn_>`_
       | `RQ <br41rqt_>`_
       | `GS <br41gs_>`_
       |
     - .. West
       | `1.3.0 <west130_>`_
       | :sup:`2024-10`
       |
       |
       | `RN <west130rn_>`_
       |
       |
     - .. Zephyr
       | `4.1 <zr41_>`_
       | :sup:`2025-03`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr41rn_>`_
       |
       | `GS <zr41gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | ADI
       | Altera
       | Ambiq
       | Atmel
       | Espressif
       | Ethos-U NPU
       | GigaDevice
       | Infineon
       | Intel
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | Silicon Labs
       | ST
       | STM32
       | TDK
       | Telink
       | TI
       | WürthElektronik
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | ACPICA
       | CHRE
       | UBXLib (U-Blox)
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
       |
       | MCUboot
       |
       | TF-A
       | TF-M
       |
       | TF-M Tests
       | PSA Tests
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v4.0
       ..
       ..
       | `4.0 <br40_>`_
       | :sup:`2024-12`
       |
       |
       | `RN <br40rn_>`_
       | `RQ <br40rqt_>`_
       | `GS <br40gs_>`_
       |
     - .. West
       | `1.3.0 <west130_>`_
       | :sup:`2024-10`
       |
       |
       | `RN <west130rn_>`_
       |
       |
     - .. Zephyr
       | `4.0 <zr40_>`_
       | :sup:`2024-11`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr40rn_>`_
       |
       | `GS <zr40gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | ADI
       | Altera
       | Ambiq
       | Atmel
       | Espressif
       | Ethos-U NPU
       | GigaDevice
       | Infineon
       | Intel
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | Silicon Labs
       | ST
       | STM32
       | Telink
       | TI
       | WürthElektronik
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | ACPICA
       | CHRE
       | UBXLib (U-Blox)
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
       |
       | MCUboot
       |
       | TF-A
       | TF-M
       |
       | TF-M Tests
       | PSA Tests
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.7
       ..
       ..
       | `3.7 <br37_>`_
       | :sup:`2024-12`
       |
       |
       | `RN <br37rn_>`_
       | `RQ <br37rqt_>`_
       | `GS <br37gs_>`_
       |
     - .. West
       | `1.3.0 <west130_>`_
       | :sup:`2024-10`
       |
       |
       | `RN <west130rn_>`_
       |
       |
     - .. Zephyr
       | `3.7 <zr37_>`_
       | :sup:`2024-11`
       |
       | $\\large\\textcolor{green}{\\textsf{LTS}}$
       | `RN <zr37rn_>`_
       |
       | `GS <zr37gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | ADI
       | Altera
       | Ambiq
       | Atmel
       | Espressif
       | Ethos-U NPU
       | GigaDevice
       | Infineon
       | Intel
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | Silicon Labs
       | ST
       | STM32
       | Telink
       | TI
       | WürthElektronik
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | ACPICA
       | CHRE
       | UBXLib (U-Blox)
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
       |
       | MCUboot
       |
       | TF-A
       | TF-M
       |
       | TF-M Tests
       | PSA Tests
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.6
       ..
       ..
       | `3.6 <br36_>`_
       | :sup:`2024-08`
       |
       |
       | `RN <br36rn_>`_
       | `RQ <br36rqt_>`_
       | `GS <br36gs_>`_
       |
     - .. West
       | `1.2.0 <west120_>`_
       | :sup:`2023-10`
       |
       |
       | `RN <west120rn_>`_
       |
       |
     - .. Zephyr
       | `3.6 <zr36_>`_
       | :sup:`2024-02`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr36rn_>`_
       |
       | `GS <zr36gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Atmel
       | Espressif
       | GigaDevice
       | Infineon
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | Silicon Labs
       | ST
       | STM32
       | Telink
       | TI
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | CHRE
       | UBXLib (U-Blox)
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
       |
       | MCUboot
       |
       | TF-A
       | TF-M
       |
       | TF-M Tests
       | PSA Tests
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.5
       ..
       ..
       | `3.5 <br35_>`_
       | :sup:`2024-03`
       |
       |
       | `RN <br35rn_>`_
       | `RQ <br35rqt_>`_
       | `GS <br35gs_>`_
       |
     - .. West
       | `1.2.0 <west120_>`_
       | :sup:`2023-10`
       |
       |
       | `RN <west120rn_>`_
       |
       |
     - .. Zephyr
       | `3.5 <zr35_>`_
       | :sup:`2023-10`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr35rn_>`_
       |
       | `GS <zr35gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Atmel
       | Espressif
       | GigaDevice
       | Infineon
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | Silicon Labs
       | ST
       | STM32
       | Telink
       | TI
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
       |
       | MCUboot
       |
       | TF-A
       | TF-M
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.4
       ..
       ..
       | `3.4 <br34_>`_
       | :sup:`2023-08`
       |
       |
       | `RN <br34rn_>`_
       | `RQ <br34rqt_>`_
       | `GS <br34gs_>`_
       |
     - .. West
       | `1.0.1 <west101_>`_
       | :sup:`2023-06`
       |
       |
       | `RN <west101rn_>`_
       |
       |
     - .. Zephyr
       | `3.4 <zr34_>`_
       | :sup:`2023-06`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr34rn_>`_
       |
       | `GS <zr34gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Atmel
       | Espressif
       | GigaDevice
       | Infineon
       | Microchip
       | Nordic
       | Nuvoton
       | NXP
       | OpenISA
       | QuickLogic
       | Renesas
       | Raspberry Pico
       | Silicon Labs
       | ST
       | STM32
       | Telink
       | TI
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | CHRE
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
       |
       | MCUboot
       |
       | TF-A
       | TF-M
       |
       | TF-M Tests
       | PSA Tests
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.3
       ..
       ..
       | `3.3 <br33_>`_
       | :sup:`2023-06`
       |
       |
       | `RN <br33rn_>`_
       | `RQ <br33rqt_>`_
       | `GS <br33gs_>`_
       |
     - .. West
       | `1.0.1 <west101_>`_
       | :sup:`2023-06`
       |
       |
       | `RN <west101rn_>`_
       |
       |
     - .. Zephyr
       | `3.3 <zr33_>`_
       | :sup:`2023-02`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr33rn_>`_
       |
       | `GS <zr33gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Atmel
       | Altera
       | Espressif
       | Nordic
       | NXP
       | Raspberry Pico
       | ST
       | STM32
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | LC3Codec
       | Picolibc
       | CHRE
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.2
       ..
       ..
       | `3.2 <br32_>`_
       | :sup:`2023-02`
       |
       |
       | `RN <br32rn_>`_
       | `RQ <br32rqt_>`_
       | `GS <br32gs_>`_
       |
     - .. West
       | `1.0.1 <west101_>`_
       | :sup:`2023-06`
       |
       |
       | `RN <west101rn_>`_
       |
       |
     - .. Zephyr
       | `3.2 <zr32_>`_
       | :sup:`2022-09`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr32rn_>`_
       |
       | `GS <zr32gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Espressif
       | Nordic
       | STM32
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | TinyCBOR
       | LC3Codec
       | Picolibc
       | CHRE
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.1
       ..
       ..
       | `3.1 <br31_>`_
       | :sup:`2022-10`
       |
       |
       | `RN <br31rn_>`_
       | `RQ <br31rqt_>`_
       | `GS <br31gs_>`_
       |
     - .. West
       | `0.14.0 <west0140_>`_
       | :sup:`2022-10`
       |
       |
       | `RN <west0140rn_>`_
       |
       |
     - .. Zephyr
       | `3.1 <zr31_>`_
       | :sup:`2022-06`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr31rn_>`_
       |
       | `GS <zr31gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Espressif
       | Nordic
       | STM32
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | TinyCBOR
       | LC3Codec
       | CHRE
       | CivetWeb
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v3.0
       ..
       ..
       | `3.0 <br30_>`_
       | :sup:`2024-02`
       |
       |
       | `RN <br30rn_>`_
       | `RQ <br30rqt_>`_
       | `GS <br30gs_>`_
       |
     - .. West
       | `0.14.0 <west0140_>`_
       | :sup:`2022-10`
       |
       |
       | `RN <west0140rn_>`_
       |
       |
     - .. Zephyr
       | `3.0 <zr30_>`_
       | :sup:`2022-02`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr30rn_>`_
       |
       | `GS <zr30gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Espressif
       | Nordic
       | STM32
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | TinyCBOR
       | CivetWeb
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v2.7
       ..
       ..
       | `2.7 <br27_>`_
       | :sup:`2022-03`
       |
       |
       | `RN <br27rn_>`_
       | `RQ <br27rqt_>`_
       | `GS <br27gs_>`_
       |
     - .. West
       | `0.12.0 <west0120_>`_
       | :sup:`2021-11`
       |
       |
       | `RN <west0120rn_>`_
       |
       |
     - .. Zephyr
       | `2.7 <zr27_>`_
       | :sup:`2024-03`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       | $\\large\\textcolor{green}{\\textsf{LTS}}$
       | `RN <zr27rn_>`_
       |
       | `GS <zr27gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Espressif
       | Nordic
       | STM32
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | MCUmgr
       | TinyCBOR
       | CivetWeb
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v2.6
       ..
       ..
       | `2.6 <br26_>`_
       | :sup:`2021-07`
       |
       |
       | `RN <br26rn_>`_
       | `RQ <br26rqt_>`_
       | `GS <br26gs_>`_
       |
     - .. West
       | `0.12.0 <west0120_>`_
       | :sup:`2021-11`
       |
       |
       | `RN <west0120rn_>`_
       |
       |
     - .. Zephyr
       | `2.6 <zr26_>`_
       | :sup:`2021-06`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr26rn_>`_
       |
       | `GS <zr26gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Espressif
       | Nordic
       | STM32
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | MCUmgr
       | TinyCBOR
       | CivetWeb
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

   * - ..
       ..
       .. Bridle v2.5
       ..
       ..
       | `2.5 <br25_>`_
       | :sup:`2021-06`
       |
       |
       | `RN <br25rn_>`_
       | `RQ <br25rqt_>`_
       | `GS <br25gs_>`_
       |
     - | `0.10.1 <west0101_>`_
       | :sup:`2021-03`
       |
       |
       | `RN <west0101rn_>`_
       |
       |
       |
     - | `2.5 <zr25_>`_
       | :sup:`2021-02`
       | $\\large\\textcolor{red}{\\textsf{EOL}}$
       |
       | `RN <zr25rn_>`_
       |
       | `GS <zr25gs_>`_
       |
     - .. west list | grep hal
       | libmetal
       | CMSIS v5
       |
       | Altera
       | Espressif
       | Nordic
       | STM32
       | Xtensa
     - .. west list | grep lib
       | OpenAMP
       | OpenThread
       | LoRaWANNode
       | CANopenNode
       | LVGL
       | MCUmgr
       | TinyCBOR
       | CivetWeb
     - .. west list | grep crypto
       .. west list | grep boot
       .. west list | grep tee
       | mbedTLS
       | TinyCrypt
     - .. west list | grep fs
       | FatFs
       | LittleFs
     - .. west list | grep debug
       | Segger RTT/SV
       | MIPI SyS-T
     - .. west list | grep tools
       | EDTT
       | NETTools
       |

.. [#]

   :West_: Zephyr RTOS meta tool

.. [#]

   :Zephyr_:
      - `Committee and Working Groups <https://github.com/zephyrproject-rtos/zephyr/wiki/Zephyr-Committee-and-Working-Groups>`__
      - `Release Management <https://github.com/zephyrproject-rtos/zephyr/wiki/Release-Management>`__
      - `Change Control <https://github.com/zephyrproject-rtos/zephyr/wiki/Change-Control-and-Backports-to-stable-branches>`__
      - `Dashboards <https://github.com/zephyrproject-rtos/zephyr/wiki/Dashboards>`__
      - `Filters <https://github.com/zephyrproject-rtos/zephyr/wiki/Filters>`__

.. [#]

   :CANnectivity_: Hardware-agnostic USB to CAN Adapter Firmware

List of required tools per release
==================================

.. list-table::
   :align: center
   :widths: 50 50 50 50 50
   :header-rows: 1
   :stub-columns: 1

   * - Bridle_ (Zephyr_)
     - Python_
     - CMake_
     - DTC_ (DT Compiler)
     - Zephyr SDK [#]_

   * - ..
       ..
       .. Bridle v4.3
       ..
       ..
       | `4.3 <br43_>`_ (`4.3 <zr43_>`_)
       |
       | `4.3.0 <br430_>`_ (`4.3.0 <zr430_>`_)
       | :sup:`2025-12`

     - :used: `3.12.0 <py3120_>`_ … `3.12.11 <py31211_>`_
       :`Bridle <br42rqt_>`__: >= `3.12 <py3120_>`_
       :`Zephyr <zr42lpy_>`__: >= `3.10 <py3100_>`_

       .. rubric:: requires:

       :West_:   `1.4.0 <west140_>`_
       :Sphinx_: `8.2.3 <spx823_>`_

     - :used: `3.20.5 <cm3205_>`_ … `4.2.1 <cm421_>`_
       :`Bridle <br42rqt_>`__: >= `3.20.5 <cm3205_>`_
       :`Zephyr <zr42lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.13.1 <ninja1131_>`_
       :Doxygen_: >= `1.9.2 <dxg192_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.7.1 <dtc171_>`_
       :`Bridle <br42rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr42ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.17.0 <zrsdk0170_>`_ … `0.17.4 <zrsdk0174_>`_
       :`Bridle <br42rqt_>`__: >= `0.17.0 <zrsdk0170_>`_
       :`Zephyr <zr42lzrsdk_>`__: == `0.17.4 <zrsdk0174_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.10\ :strong:`⨹`
       :DTC_:      `1.7.0 <dtc170_>`_
       :QEMU_:     | `10.0.2 <qemu1002_>`_\ :strong:`⨹`
                   | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `8.2.7 <qemu827_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.12.0 <oocd0120_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v4.2
       ..
       ..
       | `4.2 <br42_>`_ (`4.2 <zr42_>`_)
       |
       | `4.2.0 <br420_>`_ (`4.2.0 <zr420_>`_)
       | :sup:`2025-08`

     - :used: `3.12.0 <py3120_>`_ … `3.12.11 <py31211_>`_
       :`Bridle <br42rqt_>`__: >= `3.12 <py3120_>`_
       :`Zephyr <zr42lpy_>`__: >= `3.10 <py3100_>`_

       .. rubric:: requires:

       :West_:   `1.4.0 <west140_>`_
       :Sphinx_: `8.2.3 <spx823_>`_

     - :used: `3.20.5 <cm3205_>`_ … `4.1.1 <cm411_>`_
       :`Bridle <br42rqt_>`__: >= `3.20.5 <cm3205_>`_
       :`Zephyr <zr42lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.13.1 <ninja1131_>`_
       :Doxygen_: >= `1.9.2 <dxg192_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.7.1 <dtc171_>`_
       :`Bridle <br42rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr42ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.17.0 <zrsdk0170_>`_ … `0.17.4 <zrsdk0174_>`_
       :`Bridle <br42rqt_>`__: >= `0.17.0 <zrsdk0170_>`_
       :`Zephyr <zr42lzrsdk_>`__: == `0.17.4 <zrsdk0174_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.10\ :strong:`⨹`
       :DTC_:      `1.7.0 <dtc170_>`_
       :QEMU_:     | `10.0.2 <qemu1002_>`_\ :strong:`⨹`
                   | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `8.2.7 <qemu827_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.12.0 <oocd0120_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v4.1
       ..
       ..
       | `4.1 <br41_>`_ (`4.1 <zr41_>`_)
       |
       | `4.1.0 <br410_>`_ (`4.1.0 <zr410_>`_)
       | :sup:`2025-04`

     - :used: `3.12.0 <py3120_>`_ … `3.12.11 <py31211_>`_
       :`Bridle <br41rqt_>`__: >= `3.12 <py3120_>`_
       :`Zephyr <zr41lpy_>`__: >= `3.10 <py3100_>`_

       .. rubric:: requires:

       :West_:   `1.3.0 <west130_>`_
       :Sphinx_: `8.2.3 <spx823_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.28.6 <cm3286_>`_
       :`Bridle <br41rqt_>`__: >= `3.20.5 <cm3205_>`_
       :`Zephyr <zr41lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.12.1 <ninja1121_>`_
       :Doxygen_: >= `1.9.2 <dxg192_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.7.1 <dtc171_>`_
       :`Bridle <br41rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr41ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.17.0 <zrsdk0170_>`_
       :`Bridle <br41rqt_>`__: == `0.17.0 <zrsdk0170_>`_
       :`Zephyr <zr41lzrsdk_>`__: == `0.17.0 <zrsdk0170_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.8\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v4.0
       ..
       ..
       | `4.0 <br40_>`_ (`4.0 <zr40_>`_)
       |
       | `4.0.0 <br400_>`_ (`4.0.0 <zr400_>`_)
       | :sup:`2024-12`

     - :used: `3.12.0 <py3120_>`_ … `3.12.11 <py31211_>`_
       :`Bridle <br40rqt_>`__: >= `3.12 <py3120_>`_
       :`Zephyr <zr40lpy_>`__: >= `3.10 <py3100_>`_

       .. rubric:: requires:

       :West_:   `1.3.0 <west130_>`_
       :Sphinx_: `8.2.3 <spx823_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.28.6 <cm3286_>`_
       :`Bridle <br40rqt_>`__: >= `3.20.5 <cm3205_>`_
       :`Zephyr <zr40lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.12.1 <ninja1121_>`_
       :Doxygen_: >= `1.9.2 <dxg192_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.7.1 <dtc171_>`_
       :`Bridle <br40rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr40ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.17.0 <zrsdk0170_>`_
       :`Bridle <br40rqt_>`__: == `0.17.0 <zrsdk0170_>`_
       :`Zephyr <zr40lzrsdk_>`__: == `0.17.0 <zrsdk0170_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.8\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.7
       ..
       ..
       | `3.7 <br37_>`_ (`3.7 <zr37_>`_)
       |
       | `3.7.1 <br371_>`_ (`3.7.1 <zr371_>`_)
       | :sup:`2024-12`
       | `3.7.0 <br370_>`_ (`3.7.0 <zr370_>`_)
       | :sup:`2024-09`

     - :used: `3.10.4 <py3104_>`_ … `3.10.18 <py31018_>`_
       :`Bridle <br37rqt_>`__: >= `3.10 <py3100_>`_
       :`Zephyr <zr37lpy_>`__: >= `3.10 <py3100_>`_

       .. rubric:: requires:

       :West_:   `1.3.0 <west130_>`_
       :Sphinx_: `7.4.7 <spx747_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.28.6 <cm3286_>`_
       :`Bridle <br37rqt_>`__: >= `3.20.5 <cm3205_>`_
       :`Zephyr <zr37lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.12.1 <ninja1121_>`_
       :Doxygen_: >= `1.9.2 <dxg192_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.7.1 <dtc171_>`_
       :`Bridle <br37rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr37ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.16.8 <zrsdk0168_>`_ … `0.16.9 <zrsdk0169_>`_
       :`Bridle <br37rqt_>`__: >= `0.16.6 <zrsdk0166_>`_
       :`Zephyr <zr37lzrsdk_>`__: == `0.16.9 <zrsdk0169_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.6\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.6
       ..
       ..
       | `3.6 <br36_>`_ (`3.6 <zr36_>`_)
       |
       | `3.6.1 <br361_>`_ (`3.6.1 <zr361_>`_)
       | :sup:`2024-08`
       | `3.6.0 <br360_>`_ (`3.6.0 <zr360_>`_)
       | :sup:`2024-03`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br36rqt_>`__: >= `3.8 <py380_>`_
       :`Zephyr <zr36lpy_>`__: >= `3.8 <py380_>`_

       .. rubric:: requires:

       :West_:   `1.2.0 <west120_>`_
       :Sphinx_: `7.1.2 <spx712_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.27.7 <cm3277_>`_
       :`Bridle <br36rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr36lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.9.2 <dxg192_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br36rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr36ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.16.5 <zrsdk0165_>`_ … `0.16.8 <zrsdk0168_>`_
       :`Bridle <br36rqt_>`__: >= `0.16.6 <zrsdk0166_>`_
       :`Zephyr <zr36lzrsdk_>`__: == `0.16.5 <zrsdk0165_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.6\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.5
       ..
       ..
       | `3.5 <br35_>`_ (`3.5 <zr35_>`_)
       |
       | `3.5.1 <br351_>`_ (`3.5.1 <zr351_>`_)
       | :sup:`2024-03`
       | `3.5.0 <br350_>`_ (`3.5.0 <zr350_>`_)
       | :sup:`2023-10`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br35rqt_>`__: >= `3.8 <py380_>`_
       :`Zephyr <zr35lpy_>`__: >= `3.8 <py380_>`_

       .. rubric:: requires:

       :West_:   `1.2.0 <west120_>`_
       :Sphinx_: `7.1.2 <spx712_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.27.7 <cm3277_>`_
       :`Bridle <br35rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr35lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.9.2 <dxg192_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br35rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr35ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.16.1 <zrsdk0161_>`_ … `0.16.3 <zrsdk0163_>`_
       :`Bridle <br35rqt_>`__: >= `0.16.1 <zrsdk0161_>`_
       :`Zephyr <zr35lzrsdk_>`__: == `0.16.3 <zrsdk0163_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.2\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.4
       ..
       ..
       | `3.4 <br34_>`_ (`3.4 <zr34_>`_)
       |
       | `3.4.1 <br341_>`_ (`3.4.1 <zr341_>`_)
       | :sup:`2023-08`
       | `3.4.0 <br340_>`_ (`3.4.0 <zr340_>`_)
       | :sup:`2023-06`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br34rqt_>`__: >= `3.8 <py380_>`_
       :`Zephyr <zr34lpy_>`__: >= `3.8 <py380_>`_

       .. rubric:: requires:

       :West_:   `1.0.1 <west101_>`_
       :Sphinx_: `5.3.0 <spx530_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.24.1 <cm3241_>`_
       :`Bridle <br34rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr34lcm_>`__: >= `3.20.5 <cm3205_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.9.1 <dxg191_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br34rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr34ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.15.1 <zrsdk0151_>`_ … `0.16.1 <zrsdk0161_>`_
       :`Bridle <br34rqt_>`__: >= `0.15.1 <zrsdk0151_>`_
       :`Zephyr <zr34lzrsdk_>`__: == `0.16.1 <zrsdk0161_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.2.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :Picolibc_: 1.8.1\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.3
       ..
       ..
       | `3.3 <br33_>`_ (`3.3 <zr33_>`_)
       |
       | `3.3.1 <br331_>`_ (`3.3.1 <zr331_>`_)
       | :sup:`2023-06`
       | `3.3.0 <br330_>`_ (`3.3.0 <zr330_>`_)
       | :sup:`2023-03`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br33rqt_>`__: >= `3.8 <py380_>`_
       :`Zephyr <zr33lpy_>`__: >= `3.8 <py380_>`_

       .. rubric:: requires:

       :West_:   `1.0.1 <west101_>`_
       :Sphinx_: `5.3.0 <spx530_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.24.1 <cm3241_>`_
       :`Bridle <br33rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr33lcm_>`__: >= `3.20.0 <cm3200_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.9.1 <dxg191_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br33rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr33ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.15.1 <zrsdk0151_>`_ … `0.15.2 <zrsdk0152_>`_
       :`Bridle <br33rqt_>`__: >= `0.15.1 <zrsdk0151_>`_
       :`Zephyr <zr33lzrsdk_>`__: == `0.15.2 <zrsdk0152_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.1.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.2
       ..
       ..
       | `3.2 <br32_>`_ (`3.2 <zr32_>`_)
       |
       | `3.2.0 <br320_>`_ (`3.2.0 <zr320_>`_)
       | :sup:`2023-02`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br32rqt_>`__: >= `3.8 <py380_>`_
       :`Zephyr <zr32lpy_>`__: >= `3.8 <py380_>`_

       .. rubric:: requires:

       :West_:   `1.0.1 <west101_>`_
       :Sphinx_: `5.3.0 <spx530_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.24.1 <cm3241_>`_
       :`Bridle <br32rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr32lcm_>`__: >= `3.20.0 <cm3200_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.9.1 <dxg191_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br32rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr32ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.15.1 <zrsdk0151_>`_ … `0.15.2 <zrsdk0152_>`_
       :`Bridle <br32rqt_>`__: >= `0.15.1 <zrsdk0151_>`_
       :`Zephyr <zr32lzrsdk_>`__: == `0.15.0 <zrsdk0150_>`_

       .. rubric:: provides:

       :Binutils_: 2.38\ :strong:`⨹`
       :GCC_:      12.1.0\ :strong:`⨹`
       :GDB_:      12.1\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `7.0.0 <qemu700_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.1
       ..
       ..
       | `3.1 <br31_>`_ (`3.1 <zr31_>`_)
       |
       | `3.1.0 <br310_>`_ (`3.1.0 <zr310_>`_)
       | :sup:`2022-10`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br31rqt_>`__: >= `3.8 <py380_>`_
       :`Zephyr <zr31lpy_>`__: >= `3.6 <py360_>`_

       .. rubric:: requires:

       :West_:   `0.14.0 <west0140_>`_
       :Sphinx_: `4.5.0 <spx450_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.24.1 <cm3241_>`_
       :`Bridle <br31rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr31lcm_>`__: >= `3.20.0 <cm3200_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.9.1 <dxg191_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br31rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr31ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.14.1 <zrsdk0141_>`_ … `0.14.2 <zrsdk0142_>`_
       :`Bridle <br31rqt_>`__: >= `0.14.1 <zrsdk0141_>`_
       :`Zephyr <zr31lzrsdk_>`__: == `0.14.2 <zrsdk0142_>`_

       .. rubric:: provides:

       :Binutils_: 2.35.1\ :strong:`⨹`
       :GCC_:      10.3.0\ :strong:`⨹`
       :GDB_:      9.2\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `6.2.0 <qemu620_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v3.0
       ..
       ..
       | `3.0 <br30_>`_ (`3.0 <zr30_>`_)
       |
       | `3.0.1 <br301_>`_ (`3.0.1 <zr301_>`_)
       | :sup:`2024-02`
       | `3.0.0 <br300_>`_ (`3.0.0 <zr300_>`_)
       | :sup:`2022-04`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br30rqt_>`__: >= `3.8 <py380_>`_
       :`Zephyr <zr30lpy_>`__: >= `3.6 <py360_>`_

       .. rubric:: requires:

       :West_:   `0.14.0 <west0140_>`_
       :Sphinx_: `4.5.0 <spx450_>`_

     - :used: `3.20.5 <cm3205_>`_ … `3.24.1 <cm3241_>`_
       :`Bridle <br30rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr30lcm_>`__: >= `3.20.0 <cm3200_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.9.1 <dxg191_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br30rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr30ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.14.1 <zrsdk0141_>`_ … `0.14.2 <zrsdk0142_>`_
       :`Bridle <br30rqt_>`__: >= `0.14.1 <zrsdk0141_>`_
       :`Zephyr <zr30lzrsdk_>`__: == `0.13.2 <zrsdk0132_>`_

       .. rubric:: provides:

       :Binutils_: 2.35.1\ :strong:`⨹`
       :GCC_:      10.3.0\ :strong:`⨹`
       :GDB_:      9.2\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `6.2.0 <qemu620_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v2.7
       ..
       ..
       | `2.7 <br27_>`_ (`2.7 <zr27_>`_)
       |
       | `2.7.1 <br271_>`_ (`2.7.1 <zr271_>`_)
       | :sup:`2022-03`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br27rqt_>`__: >= `3.6 <py360_>`_
       :`Zephyr <zr27lpy_>`__: >= `3.6 <py360_>`_

       .. rubric:: requires:

       :West_:   `0.12.0 <west0120_>`_
       :Sphinx_: `4.5.0 <spx450_>`_

     - :used: `3.20.0 <cm3200_>`_ … `3.22.2 <cm3222_>`_
       :`Bridle <br27rqt_>`__: >= `3.20.0 <cm3200_>`_
       :`Zephyr <zr27lcm_>`__: >= `3.20.0 <cm3200_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.8.0 <dxg180_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.6.0 <dtc160_>`_
       :`Bridle <br27rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr27ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.13.1 <zrsdk0131_>`_ … `0.13.2 <zrsdk0132_>`_
       :`Bridle <br27rqt_>`__: >= `0.13.1 <zrsdk0131_>`_
       :`Zephyr <zr27lzrsdk_>`__: == `0.13.1 <zrsdk0131_>`_

       .. rubric:: provides:

       :Binutils_: 2.35.1\ :strong:`⨹`
       :GCC_:      10.3.0\ :strong:`⨹`
       :GDB_:      9.2\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :DTC_:      `1.6.0 <dtc160_>`_
       :QEMU_:     | `6.0.0 <qemu600_>`_\ :strong:`⨹`
                   | `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.11.0 <oocd0110_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v2.6
       ..
       ..
       | `2.6 <br26_>`_ (`2.6 <zr26_>`_)
       |
       | `2.6.0 <br260_>`_ (`2.6.0 <zr260_>`_)
       | :sup:`2021-07`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br26rqt_>`__: >= `3.6 <py360_>`_
       :`Zephyr <zr26lpy_>`__: >= `3.6 <py360_>`_

       .. rubric:: requires:

       :West_:   `0.12.0 <west0120_>`_
       :Sphinx_: `3.5.4 <spx354_>`_

     - :used: `3.16.3 <cm3163_>`_ … `3.17.3 <cm3173_>`_
       :`Bridle <br26rqt_>`__: >= `3.13.1 <cm3131_>`_
       :`Zephyr <zr26lcm_>`__: >= `3.13.1 <cm3131_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.8.0 <dxg180_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.5.1 <dtc151_>`_
       :`Bridle <br26rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr26ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.12.2 <zrsdk0122_>`_ … `0.12.4 <zrsdk0124_>`_
       :`Bridle <br26rqt_>`__: >= `0.12.2 <zrsdk0122_>`_
       :`Zephyr <zr26lzrsdk_>`__: == `0.12.2 <zrsdk0122_>`_

       .. rubric:: provides:

       :Binutils_: 2.35.1
       :GCC_:      10.2.0\ :strong:`⨹`
       :GDB_:      9.2\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :DTC_:      `1.5.1 <dtc151_>`_
       :QEMU_:     `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.10.0 <oocd0100_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

   * - ..
       ..
       .. Bridle v2.5
       ..
       ..
       | `2.5 <br25_>`_ (`2.5 <zr25_>`_)
       |
       | `2.5.0 <br250_>`_ (`2.5.0 <zr250_>`_)
       | :sup:`2021-06`

     - :used: `3.8.2 <py382_>`_ … `3.8.10 <py3810_>`_
       :`Bridle <br25rqt_>`__: >= `3.6 <py360_>`_
       :`Zephyr <zr25lpy_>`__: >= `3.6 <py360_>`_

       .. rubric:: requires:

       :West_:   `0.10.1 <west0101_>`_
       :Sphinx_: `3.3.1 <spx331_>`_

     - :used: `3.16.3 <cm3163_>`_ … `3.17.3 <cm3173_>`_
       :`Bridle <br25rqt_>`__: >= `3.13.1 <cm3131_>`_
       :`Zephyr <zr25lcm_>`__: >= `3.13.1 <cm3131_>`_

       .. rubric:: requires:

       :Ninja_:   `1.8.2 <ninja182_>`_ … `1.10.0 <ninja1100_>`_
       :Doxygen_: >= `1.8.0 <dxg180_>`_

     - :used: `1.4.7 <dtc147_>`_ … `1.5.1 <dtc151_>`_
       :`Bridle <br25rqt_>`__: >= `1.4.6 <dtc146_>`_
       :`Zephyr <zr25ldtc_>`__: >= `1.4.6 <dtc146_>`_

     - :used: `0.12.2 <zrsdk0122_>`_ … `0.12.4 <zrsdk0124_>`_
       :`Bridle <br25rqt_>`__: >= `0.12.2 <zrsdk0122_>`_
       :`Zephyr <zr25lzrsdk_>`__: == `0.12.2 <zrsdk0122_>`_

       .. rubric:: provides:

       :Binutils_: 2.35.1
       :GCC_:      10.2.0\ :strong:`⨹`
       :GDB_:      9.2\ :strong:`⨹`
       :Newlib_:   3.3.0\ :strong:`⨹`
       :DTC_:      `1.5.1 <dtc151_>`_
       :QEMU_:     `5.1.0 <qemu510_>`_\ :strong:`⨹`
       :OpenOCD_:  `0.10.0 <oocd0100_>`_\ :strong:`⨹`
       :BOSSA_:    `1.9.1 <bossa191_>`_\ :strong:`⨹`

.. [#]

   :`Zephyr SDK`_:
      - `Quality Assurance Process <https://github.com/zephyrproject-rtos/sdk-ng/wiki/Quality-Assurance-Process>`__
      - `Version Compatibility <https://github.com/zephyrproject-rtos/sdk-ng/wiki/Zephyr-Version-Compatibility>`__
      - `Version Compatibility Matrix <https://docs.google.com/spreadsheets/d/1wzGJLRuR6urTgnDFUqKk7pEB8O6vWu6Sxziw_KROxMA>`__

   .. list-table::
      :align: center
      :widths: 20 20 20 50 50 50 50 50 50 50 50 50 50
      :header-rows: 1
      :stub-columns: 1

      * - | Release
          | *EOL*/*LTS*
          | :sup:`YYYY-MM`
        - | |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp|
          | *ARCH*
          | :sup:`32-bit`
        - | |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp| |nbsp|
          | *ARCH*
          | :sup:`64-bit`
        - |Binutils|_
        - |GCC|_
        - |GDB|_
        - |Clang|_
        - |Newlib|_
        - |Picolibc|_
        - |DTC|_
        - |QEMU|_
        - |OOCD|_
        - |BOSSA|_

      * - |
          | $\\Huge\\textcolor{orange}{\\textsf{1.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          .. | $\\Large\\textcolor{green}{\\textsf{LTS}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          .. | $\\Large\\textcolor{green}{\\textsf{LTS}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{X.Y.Z}}$

      * - | *1.0.0*
          | ➖ / ➖
          | :sup:`2025-10`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | :raw-html:`<s>Nios II</s>`
          | RISC-V
          | RX
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| HiFi1DSP
          | |nbsp| |nbsp| HiFi4DSP
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        -
        -
        -
        -
        -
        -
        -
        -
        -
        -

      * - | *0.18.x*
          | ➖ / ➖
          | :sup:`2025-05`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | :raw-html:`<del datetime="2025-05" cite="omit in 0.18"><b>Nios II</b></del>`
          | RISC-V
          | RX
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| HiFi1DSP
          | |nbsp| |nbsp| HiFi4DSP
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.18.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.43.1\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.18.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 14.3.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.18.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 16.2\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.18.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 19.1.7\ :strong:`⨹`
        - .. Newlib (find zephyr-sdk-0.18.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          |
        - .. Picolibc (find zephyr-sdk-0.18.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.10\ :strong:`⨹`
        - .. DTC (for i in $(find zephyr-sdk-0.18.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.7.0 <dtc170_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.18.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. OpenOCD (for i in $(find zephyr-sdk-0.18.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.12.0 <oocd0120_>`_\ :strong:`⨹`
        - .. BOSSA (for i in $(find zephyr-sdk-0.18.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`

      * - |
          | $\\Huge\\textcolor{orange}{\\textsf{0.17}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          .. | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          .. | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.38}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{12.2.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{12.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          | $\\large\\textcolor{orange}{\\textsf{1.8.10}}$
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.6.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{10.0.2}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.12.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.9.1}}$

      * - .. tar xvf zephyr-sdk-0.17.4_linux-x86_64.tar.xz && ./zephyr-sdk-0.17.4/setup.sh -h -t all
          | `0.17.4 <zrsdk0174_>`_
          | ✅ / ➖
          | :sup:`2025-08`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | RX
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| HiFi1DSP
          | |nbsp| |nbsp| HiFi4DSP
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.17.4 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.17.4 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.17.4 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.17.4 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.17.4 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.17.4 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.10\ :strong:`⨹`
          |
          | |picolibc1810-zephyr-4.2|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.17.4 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.7.0 <dtc170_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.17.4 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `10.0.2 <qemu1002_>`_\ :strong:`⨹`
          | |gfe132ed|_
          | |qemu1002-zephyr|_
          | |zrsdk0174-patches-qemu1002|_
          |
          | :sub:`Nios II`
          | :sub:`SPARC`
          | Legacy 
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g06740e6|_
          | |qemu700-zephyr|_
          | |zrsdk0174-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | :sub:`RISC-V32`
          | :sub:`RISC-V64`
          | Xilinx 
          | :sup:`2025.1`
          | `8.2.7 <qemu827_>`_\ :strong:`⨹`
          | |gb05c975|_
          | |zrsdk0174-patches-gb05c975|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.17.4 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.12.0 <oocd0120_>`_\ :strong:`⨹`
          | |gb89d626|_
          | |oocd-zephyr-20250213|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.17.4 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.17.3_linux-x86_64.tar.xz && ./zephyr-sdk-0.17.3/setup.sh -h -t all
          | `0.17.3 <zrsdk0173_>`_
          | ✅ / ➖
          | :sup:`2025-07`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | RX
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| HiFi1DSP
          | |nbsp| |nbsp| HiFi4DSP
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.17.3 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.17.3 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.17.3 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.17.3 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.17.3 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.17.3 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.10\ :strong:`⨹`
          |
          | |picolibc1810-zephyr-branch|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.17.3 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.7.0 <dtc170_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.17.3 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `10.0.2 <qemu1002_>`_\ :strong:`⨹`
          | |gfe132ed|_
          | |qemu1002-zephyr|_
          | |zrsdk0173-patches-qemu1002|_
          |
          | :sub:`Nios II`
          | :sub:`SPARC`
          | Legacy 
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g06740e6|_
          | |qemu700-zephyr|_
          | |zrsdk0173-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | :sub:`RISC-V32`
          | :sub:`RISC-V64`
          | Xilinx 
          | :sup:`2025.1`
          | `8.2.7 <qemu827_>`_\ :strong:`⨹`
          | |gb05c975|_
          | |zrsdk0173-patches-gb05c975|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.17.3 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.12.0 <oocd0120_>`_\ :strong:`⨹`
          | |gb89d626|_
          | |oocd-zephyr-20250213|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.17.3 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.17.2_linux-x86_64.tar.xz && ./zephyr-sdk-0.17.2/setup.sh -h -t all
          | `0.17.2 <zrsdk0172_>`_
          | ✅ / ➖
          | :sup:`2025-06`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | RX
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| HiFi1DSP
          | |nbsp| |nbsp| HiFi4DSP
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.17.2 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.17.2 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.17.2 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.17.2 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.17.2 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.17.2 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.10\ :strong:`⨹`
          |
          | |picolibc1810-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.17.2 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.7.0 <dtc170_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.17.2 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `10.0.2 <qemu1002_>`_\ :strong:`⨹`
          | |g9b2cc10|_
          | |qemu1002-zephyr|_
          | |zrsdk0172-patches-qemu1002|_
          |
          | :sub:`Nios II`
          | :sub:`SPARC`
          | Legacy 
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g06740e6|_
          | |qemu700-zephyr|_
          | |zrsdk0172-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | :sub:`RISC-V32`
          | :sub:`RISC-V64`
          | Xilinx 
          | :sup:`2025.1`
          | `8.2.7 <qemu827_>`_\ :strong:`⨹`
          | |gb05c975|_
          | |zrsdk0172-patches-gb05c975|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.17.2 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.12.0 <oocd0120_>`_\ :strong:`⨹`
          | |gb89d626|_
          | |oocd-zephyr-20250213|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.17.2 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.17.1_linux-x86_64.tar.xz && ./zephyr-sdk-0.17.1/setup.sh -h -t all
          | `0.17.1 <zrsdk0171_>`_
          | ✅ / ➖
          | :sup:`2025-05`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | :raw-html:`<ins datetime="2025-05" cite="new in 0.17.1"><b>RX</b></ins>`
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| HiFi1DSP
          | |nbsp| |nbsp| HiFi4DSP
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.17.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.17.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.17.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.17.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.17.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.17.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.10\ :strong:`⨹`
          |
          | |picolibc1810-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.17.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.7.0 <dtc170_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.17.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `9.2.3 <qemu923_>`_\ :strong:`⨹`
          | |g1fcd2c9|_
          | |qemu923-zephyr|_
          | |zrsdk0171-patches-qemu923|_
          |
          | :sub:`Nios II`
          | :sub:`SPARC`
          | Legacy 
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g06740e6|_
          | |qemu700-zephyr|_
          | |zrsdk0171-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | :sub:`RISC-V32`
          | :sub:`RISC-V64`
          | Xilinx 
          | :sup:`2025.1`
          | `8.2.7 <qemu827_>`_\ :strong:`⨹`
          | |gb05c975|_
          | |zrsdk0171-patches-gb05c975|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.17.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.12.0 <oocd0120_>`_\ :strong:`⨹`
          | |gb89d626|_
          | |oocd-zephyr-20250213|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.17.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.17.0_linux-x86_64.tar.xz && ./zephyr-sdk-0.17.0/setup.sh -h -t all
          | `0.17.0 <zrsdk0170_>`_
          | ✅ / ➖
          | :sup:`2024-10`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| HiFi1DSP
          | |nbsp| |nbsp| HiFi4DSP
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.17.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.17.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.17.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.17.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.17.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.17.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.8\ :strong:`⨹`
          |
          | |picolibc188-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.17.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.17.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |gffe03b7|_
          | |qemu700-zephyr|_
          | |zrsdk0170-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0170-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.17.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gb6f95a1|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.17.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - | $\\Large\\textcolor{green}{\\textsf{LTS}}$
          | $\\Huge\\textcolor{orange}{\\textsf{0.16}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          | $\\Large\\textcolor{green}{\\textsf{LTS}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          | $\\Large\\textcolor{green}{\\textsf{LTS}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.38}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{12.2.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{12.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          | $\\large\\textcolor{orange}{\\textsf{1.8.6}}$
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.6.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{7.0.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.11.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.9.1}}$

      * - .. tar xvf zephyr-sdk-0.16.9_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.9/setup.sh -h -t all
          | `0.16.9 <zrsdk0169_>`_
          | ✅ / ✅
          | :sup:`2024-10`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
          | |nbsp| |nbsp| :raw-html:`<ins datetime="2024-10" cite="new in 0.16.9"><b>HiFi1DSP</b></ins>`
          | |nbsp| |nbsp| :raw-html:`<ins datetime="2024-10" cite="new in 0.16.9"><b>HiFi4DSP</b></ins>`
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.9 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.9 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.9 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.9 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.9 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.9 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.6\ :strong:`⨹`
          |
          | |picolibc186-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.9 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.9 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |gffe03b7|_
          | |qemu700-zephyr|_
          | |zrsdk0169-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0169-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.9 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gb6f95a1|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.9 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.16.8_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.8/setup.sh -h -t all
          | `0.16.8 <zrsdk0168_>`_
          | ✅ / ➖
          | :sup:`2024-05`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.8 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.8 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.8 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.8 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.8 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.8 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.6\ :strong:`⨹`
          |
          | |picolibc186-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.8 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.8 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0168-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0168-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.8 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gb6f95a1|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.8 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.16.7_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.7/setup.sh -h -t all
          | *0.16.7*
          | ➖ / ➖
          | :sup:`2024-05`
        -
        -
        -
        -
        -
        -
        -
        -
        -
        -
        -
        -

      * - .. tar xvf zephyr-sdk-0.16.6_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.6/setup.sh -h -t all
          | `0.16.6 <zrsdk0166_>`_
          | ❌ / ➖
          | :sup:`2024-04`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.6 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.6 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.6 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.6 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.6 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.6 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.6\ :strong:`⨹`
          |
          | |picolibc186-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.6 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.6 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0166-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0166-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.6 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gb6f95a1|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.6 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.16.5_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.5/setup.sh -h -t all
          | `0.16.5 <zrsdk0165_>`_
          | ❌ / ➖
          | :sup:`2024-01`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| DC233C
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.5 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.5 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.5 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.5 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.5 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.5 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.6\ :strong:`⨹`
          |
          | |picolibc186-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.5 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.5 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0165-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0165-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.5 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gb6f95a1|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.5 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.16.4_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.4/setup.sh -h -t all
          | `0.16.4 <zrsdk0164_>`_
          | ❌ / ➖
          | :sup:`2023-11`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| :raw-html:`<ins datetime="2023-11" cite="new in 0.16.4"><b>DC233C</b></ins>`
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.4 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.4 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.4 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.4 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.4 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.4 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.5\ :strong:`⨹`
          |
          | |picolibc185-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.4 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.4 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0164-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0164-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2023.07.28`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20230728|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.4 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |ge2b6f56|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.4 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.16.3_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.3/setup.sh -h -t all
          | `0.16.3 <zrsdk0163_>`_
          | ❌ / ➖
          | :sup:`2023-09`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.3 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.3 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.3 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.3 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.3 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.3 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.2\ :strong:`⨹`
          |
          | |picolibc182-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.3 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.3 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0163-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0163-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.08.04`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220804|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.3 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |ge2b6f56|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.3 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.16.2_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.2/setup.sh -h -t all
          | *0.16.2*
          | ➖ / ➖
          | :sup:`2023-07`
        -
        -
        -
        -
        -
        -
        -
        -
        -
        -
        -
        -

      * - .. tar xvf zephyr-sdk-0.16.1_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.1/setup.sh -h -t all
          | `0.16.1 <zrsdk0161_>`_
          | ❌ / ➖
          | :sup:`2023-05`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | MicroBlaze
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| ESP32S3
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.1\ :strong:`⨹`
          |
          | |picolibc181-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0161-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0161-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.08.04`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220804|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |ge2b6f56|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.16.0_linux-x86_64.tar.xz && ./zephyr-sdk-0.16.0/setup.sh -h -t all
          | `0.16.0 <zrsdk0160_>`_
          | ❌ / ➖
          | :sup:`2023-03`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | :raw-html:`<ins datetime="2023-03" cite="new in 0.16.0"><b>MicroBlaze</b></ins>`
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
          | |nbsp| |nbsp| :raw-html:`<ins datetime="2023-03" cite="new in 0.16.0"><b>ESP32S3</b></ins>`
        - | ARC
          | ARM
          |
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.16.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.16.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.2.0\ :strong:`⨹`
          |
          | |gcc1220-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.16.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.16.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.16.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.16.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          | 1.8.0\ :strong:`⨹`
          |
          | |picolibc180-zephyr|_
          |
        - .. DTC (for i in $(find zephyr-sdk-0.16.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.16.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0160-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0160-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.08.04`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220804|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.16.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gc5c4794|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.16.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - |
          | $\\Huge\\textcolor{orange}{\\textsf{0.15}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.38}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{12.1.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{12.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.6.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{7.0.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.11.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.9.1}}$

      * - .. tar xvf zephyr-sdk-0.15.2_linux-x86_64.tar.gz && ./zephyr-sdk-0.15.2/setup.sh -h -t all
          | `0.15.2 <zrsdk0152_>`_
          | ❌ / ➖
          | :sup:`2022-11`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.15.2 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.15.2 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.1.0\ :strong:`⨹`
          |
          | |gcc1210-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.15.2 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.15.2 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.15.2 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.15.2 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.15.2 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.15.2 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0152-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0152-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.08.04`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220804|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.15.2 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gc5c4794|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.15.2 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0152-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.15.1_linux-x86_64.tar.gz && ./zephyr-sdk-0.15.1/setup.sh -h -t all
          | `0.15.1 <zrsdk0151_>`_
          | ❌ / ➖
          | :sup:`2022-10`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| ESP32
          | |nbsp| |nbsp| ESP32S2
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.15.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.15.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.1.0\ :strong:`⨹`
          |
          | |gcc1210-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.15.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.15.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.15.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.15.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.15.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.15.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0151-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0151-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.08.04`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220804|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.15.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gc5c4794|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.15.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0151-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.15.0_linux-x86_64.tar.gz && ./zephyr-sdk-0.15.0/setup.sh -h -t all
          | `0.15.0 <zrsdk0150_>`_
          | ❌ / ➖
          | :sup:`2022-08`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
          | |nbsp| |nbsp| :raw-html:`<ins datetime="2022-08" cite="new in 0.15.0"><b>ESP32</b></ins>`
          | |nbsp| |nbsp| :raw-html:`<ins datetime="2022-08" cite="new in 0.15.0"><b>ESP32S2</b></ins>`
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.15.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.38\ :strong:`⨹`
          |
          | |binutils238-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.15.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 12.1.0\ :strong:`⨹`
          |
          | |gcc1210-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.15.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 12.1\ :strong:`⨹`
          |
          | |gdb121-zephyr|_
          |
        - .. CLANG (for i in $(find zephyr-sdk-0.15.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.15.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.15.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.15.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.15.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |g2cc2e86|_
          | |qemu700-zephyr|_
          | |zrsdk0150-patches-qemu700|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0150-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.08.04`
          | `7.0.0 <qemu700_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220804|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.15.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |g42b6471|_
          | |oocd-zephyr-20220611|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.15.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0150-patches-g3532de8|_

      * - |
          | $\\Huge\\textcolor{orange}{\\textsf{0.14}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.35.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{10.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{9.2}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.6.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{6.2.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.11.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.9.1}}$

      * - .. tar xvf zephyr-sdk-0.14.2_linux-x86_64.tar.gz && ./zephyr-sdk-0.14.2/setup.sh -h -t all
          | `0.14.2 <zrsdk0142_>`_
          | ❌ / ➖
          | :sup:`2022-05`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.14.2 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1\ :strong:`⨹`
          |
          | |binutils2351-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.14.2 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.3.0\ :strong:`⨹`
          |
          | |gcc1030-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.14.2 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
          |
          | |gdb92-zephyr|_
          |
          |
          | :sub:`ARC64`
          | :sup:`not yet`
        - .. CLANG (for i in $(find zephyr-sdk-0.14.2 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.14.2 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.14.2 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.14.2 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.14.2 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `6.2.0 <qemu620_>`_\ :strong:`⨹`
          | |gd68d237|_
          | |qemu620-zephyr|_
          | |zrsdk0142-patches-qemu620|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0142-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.04.26`
          | `6.2.0 <qemu620_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220426|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.14.2 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |gaf169e8|_
          | |oocd-zephyr-20210630|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.14.2 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0142-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.14.1_linux-x86_64.tar.gz && ./zephyr-sdk-0.14.1/setup.sh -h -t all
          | `0.14.1 <zrsdk0141_>`_
          | ❌ / ➖
          | :sup:`2022-04`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.14.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1\ :strong:`⨹`
          |
          | |binutils2351-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.14.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.3.0\ :strong:`⨹`
          |
          | |gcc1030-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.14.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
          |
          | |gdb92-zephyr|_
          |
          |
          | :sub:`ARC64`
          | :sup:`not yet`
        - .. CLANG (for i in $(find zephyr-sdk-0.14.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.14.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.14.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.14.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.14.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `6.2.0 <qemu620_>`_\ :strong:`⨹`
          | |gd68d237|_
          | |qemu620-zephyr|_
          | |zrsdk0141-patches-qemu620|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0141-patches-ge40b634|_
          |
          | :sub:`ARC`
          | :sup:`2022.03.15`
          | `6.2.0 <qemu620_>`_\ :strong:`⨹`
          | |synopsys-qemu-arc-20220315|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.14.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |g7e3dbbb|_
          | |oocd-zephyr-20210630|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.14.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0141-patches-g3532de8|_

      * - .. tar xvf zephyr-sdk-0.14.0_linux-x86_64.tar.gz && ./zephyr-sdk-0.14.0/setup.sh -t
          | `0.14.0 <zrsdk0140_>`_
          | ❌ / ➖
          | :sup:`2022-03`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.14.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1\ :strong:`⨹`
          |
          | |binutils2351-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.14.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.3.0\ :strong:`⨹`
          |
          | |gcc1030-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.14.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
          |
          | |gdb92-zephyr|_
          |
          |
          | :sub:`ARC64`
          | :sup:`not yet`
        - .. CLANG (for i in $(find zephyr-sdk-0.14.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.14.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |newlib330-zephyr|_
          |
        - .. Picolibc (find zephyr-sdk-0.14.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.14.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.14.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `6.0.0 <qemu600_>`_\ :strong:`⨹`
          | |g44596c4|_
          | |qemu600-zephyr|_
          | |zrsdk0140-patches-qemu600|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | :sup:`2021.1`
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0140-patches-ge40b634|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.14.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |g7e3dbbb|_
          | |oocd-zephyr-20210630|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.14.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0140-patches-g3532de8|_

      * - | $\\Large\\textcolor{green}{\\textsf{LTS}}$
          | $\\Huge\\textcolor{orange}{\\textsf{0.13}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.35.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{10.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{9.2}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.6.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{6.0.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.11.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.9.1}}$

      * - .. ./zephyr-sdk-0.13.2-linux-x86_64-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.13.2"
          | `0.13.2 <zrsdk0132_>`_
          | ❌ / ✅
          | :sup:`2021-11`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.13.2 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1\ :strong:`⨹`
          |
          | |binutils2351-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.13.2 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.3.0\ :strong:`⨹`
          |
          | |gcc1030-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.13.2 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
          |
          | |gdb92-zephyr|_
          |
          |
          | :sub:`ARC64`
          | :sup:`not yet`
        - .. CLANG (for i in $(find zephyr-sdk-0.13.2 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.13.2 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |g2893dbb|_
          |
        - .. Picolibc (find zephyr-sdk-0.13.2 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.13.2 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.13.2 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `6.0.0 <qemu600_>`_\ :strong:`⨹`
          | |g44596c4|_
          | |qemu600-zephyr|_
          | |zrsdk0132-patches-qemu600|_
          |
          | :sub:`AArch64`
          | :sub:`MicroBlaze`
          | Xilinx 
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          | |ge40b634|_
          | |zrsdk0132-patches-ge40b634|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.13.2 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |g7e3dbbb|_
          | |oocd-zephyr-20210630|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.13.2 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0132-patches-g3532de8|_

      * - .. ./zephyr-sdk-0.13.1-linux-x86_64-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.13.1"
          | `0.13.1 <zrsdk0131_>`_
          | ❌ / ➖
          | :sup:`2021-09`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - | ARC
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.13.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1\ :strong:`⨹`
          |
          | |binutils2351-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.13.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.3.0\ :strong:`⨹`
          |
          | |gcc1030-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.13.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
          |
          | |gdb92-zephyr|_
          |
          |
          | :sub:`ARC64`
          | :sup:`not yet`
        - .. CLANG (for i in $(find zephyr-sdk-0.13.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.13.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |g2893dbb|_
          |
        - .. Picolibc (find zephyr-sdk-0.13.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.13.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.13.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `6.0.0 <qemu600_>`_\ :strong:`⨹`
          | |g44596c4|_
          | |qemu600-zephyr|_
          | |zrsdk0131-patches-qemu600|_
          |
          | :sub:`AArch64`
          | Xilinx 
          | `5.0.0 <qemu500_>`_\ :strong:`⨹`
          | |gfe968e2|_
          | |zrsdk0131-patches-gfe968e2|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.13.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |g7036ed5|_
          | |oocd-zephyr-20210630|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.13.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0131-patches-g3532de8|_

      * - .. ./zephyr-sdk-0.13.0-linux-x86_64-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.13.0"
          | `0.13.0 <zrsdk0130_>`_
          | ❌ / ➖
          | :sup:`2021-08`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - | :raw-html:`<ins datetime="2021-08" cite="new in 0.13.0"><b>ARC</b></ins>`
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.13.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1\ :strong:`⨹`
          |
          | |binutils2351-zephyr|_
          |
        - .. GCC (for i in $(find zephyr-sdk-0.13.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.3.0\ :strong:`⨹`
          |
          | |gcc1030-zephyr|_
          |
        - .. GDB (for i in $(find zephyr-sdk-0.13.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
          |
          | |gdb92-zephyr|_
          |
          |
          | :sub:`ARC64`
          | :sup:`not yet`
        - .. CLANG (for i in $(find zephyr-sdk-0.13.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.13.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |g4f5997d|_
          |
        - .. Picolibc (find zephyr-sdk-0.13.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.13.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.6.0 <dtc160_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.13.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `6.0.0 <qemu600_>`_\ :strong:`⨹`
          | |gbe53120|_
          | |qemu600-zephyr|_
          | |zrsdk0130-patches-qemu600|_
          |
          | :sub:`AArch64`
          | Xilinx 
          | `5.0.0 <qemu500_>`_\ :strong:`⨹`
          | |gfe968e2|_
          | |zrsdk0130-patches-gfe968e2|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.13.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.11.0 <oocd0110_>`_\ :strong:`⨹`
          | |g7036ed5|_
          | |oocd-zephyr-20210630|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.13.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0130-patches-g3532de8|_

      * - |
          | $\\Huge\\textcolor{orange}{\\textsf{0.12}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.35.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{10.2.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{9.2}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.5.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{5.1.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.10.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.9.1}}$

      * - .. ./zephyr-sdk-0.12.4-x86_64-linux-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.12.4"
          | `0.12.4 <zrsdk0124_>`_
          | ❌ / ➖
          | :sup:`2021-03`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.12.4 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1
        - .. GCC (for i in $(find zephyr-sdk-0.12.4 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.12.4 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.12.4 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.12.4 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |gb1fe440|_
          |
        - .. Picolibc (find zephyr-sdk-0.12.4 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.12.4 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.12.4 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0124-patches-qemu510|_
          |
          | :sub:`AArch64`
          | Xilinx 
          | `5.0.0 <qemu500_>`_\ :strong:`⨹`
          | |gfe968e2|_
          | |zrsdk0124-patches-gfe968e2|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.12.4 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |gf79c902|_
          | |oocd-zephyr-20200722|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.12.4 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0124-patches-g3532de8|_

      * - .. ./zephyr-sdk-0.12.3-x86_64-linux-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.12.3"
          | `0.12.3 <zrsdk0123_>`_
          | ❌ / ➖
          | :sup:`2021-02`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.12.3 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1
        - .. GCC (for i in $(find zephyr-sdk-0.12.3 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.12.3 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.12.3 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.12.3 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |gb1fe440|_
          |
        - .. Picolibc (find zephyr-sdk-0.12.3 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.12.3 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.12.3 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0123-patches-qemu510|_
          |
          | :sub:`AArch64`
          | Xilinx 
          | `5.0.0 <qemu500_>`_\ :strong:`⨹`
          | |gfe968e2|_
          | |zrsdk0123-patches-gfe968e2|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.12.3 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |gf79c902|_
          | |oocd-zephyr-20200722|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.12.3 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0123-patches-g3532de8|_

      * - .. ./zephyr-sdk-0.12.2-x86_64-linux-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.12.2"
          | `0.12.2 <zrsdk0122_>`_
          | ❌ / ➖
          | :sup:`2021-01`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | MIPS
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.12.2 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1
        - .. GCC (for i in $(find zephyr-sdk-0.12.2 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.12.2 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.12.2 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.12.2 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |gb1fe440|_
          |
        - .. Picolibc (find zephyr-sdk-0.12.2 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.12.2 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.12.2 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0122-patches-qemu510|_
          |
          | :sub:`AArch64`
          | Xilinx 
          | `5.0.0 <qemu500_>`_\ :strong:`⨹`
          | |gfe968e2|_
          | |zrsdk0122-patches-gfe968e2|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.12.2 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |gf79c902|_
          | |oocd-zephyr-20200722|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.12.2 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0122-patches-g3532de8|_

      * - .. ./zephyr-sdk-0.12.1-x86_64-linux-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.12.1"
          | `0.12.1 <zrsdk0121_>`_
          | ❌ / ➖
          | :sup:`2021-01`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | :raw-html:`<ins datetime="2021-01" cite="new in 0.12.1"><b>MIPS</b></ins>`
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.12.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1
        - .. GCC (for i in $(find zephyr-sdk-0.12.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.12.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.12.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.12.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |gb1fe440|_
          |
        - .. Picolibc (find zephyr-sdk-0.12.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.12.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.12.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0121-patches-qemu510|_
          |
          | :sub:`AArch64`
          | Xilinx 
          | `5.0.0 <qemu500_>`_\ :strong:`⨹`
          | |gfe968e2|_
          | |zrsdk0121-patches-gfe968e2|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.12.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |gf79c902|_
          | |oocd-zephyr-20200722|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.12.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0121-patches-g3532de8|_

      * - .. ./zephyr-sdk-0.12.0-x86_64-linux-setup.run -- -norc -nocmake -y -d "$(pwd)/zephyr-sdk-0.12.0"
          | `0.12.0 <zrsdk0120_>`_
          | ❌ / ➖
          | :sup:`2020-12`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | :raw-html:`<s>MIPS</s>`
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.12.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.35.1
        - .. GCC (for i in $(find zephyr-sdk-0.12.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 10.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.12.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 9.2\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.12.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.12.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.3.0\ :strong:`⨹`
          |
          | |gb1fe440|_
          |
        - .. Picolibc (find zephyr-sdk-0.12.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.12.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.12.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `5.1.0 <qemu510_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0120-patches-qemu510|_
          |
          | :sub:`MIPS`
          | :sup:`kept`
          | :sub:`AArch64`
          | Xilinx 
          | `5.0.0 <qemu500_>`_\ :strong:`⨹`
          | |gfe968e2|_
          | |zrsdk0120-patches-gfe968e2|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.12.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |gf79c902|_
          | |oocd-zephyr-20200722|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.12.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3532de8|_
          |
          | |zrsdk0120-patches-g3532de8|_

      * - |
          | $\\Huge\\textcolor{orange}{\\textsf{0.11}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.32}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{9.2.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{8.3.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.1.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.5.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{4.2.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.10.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.7.0}}$

      * - .. ./zephyr-sdk-0.11.4-setup.run -- -norc -y -d "$(pwd)/zephyr-sdk-0.11.4"
          | `0.11.4 <zrsdk0114_>`_
          | ❌ / ➖
          | :sup:`2020-06`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | :raw-html:`<s>MIPS</s>`
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.11.4 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.11.4 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 9.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.11.4 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.3.1\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.11.4 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.11.4 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.11.4 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.11.4 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.11.4 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0114-patches-qemu420|_
          |
          | :sub:`MIPS`
          | :sup:`kept`
          | :sub:`AArch64`
          | Xilinx 
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          | |g293badb|_
          | |zrsdk0114-patches-g293badb|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.11.4 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |g580d06d|_
          | |oocd-zephyr-20200116|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.11.4 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - .. ./zephyr-sdk-0.11.3-setup.run -- -norc -y -d "$(pwd)/zephyr-sdk-0.11.3"
          | `0.11.3 <zrsdk0113_>`_
          | ❌ / ➖
          | :sup:`2020-05`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | :raw-html:`<s>MIPS</s>`
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.11.3 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.11.3 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 9.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.11.3 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.3.1\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.11.3 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.11.3 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.11.3 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.11.3 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.11.3 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0113-patches-qemu420|_
          |
          | :sub:`MIPS`
          | :sup:`kept`
          | :sub:`AArch64`
          | Xilinx 
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          | |g293badb|_
          | |zrsdk0113-patches-g293badb|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.11.3 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |g580d06d|_
          | |oocd-zephyr-20200116|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.11.3 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - .. ./zephyr-sdk-0.11.2-setup.run -- -y -d "$(pwd)/zephyr-sdk-0.11.2"
          | `0.11.2 <zrsdk0112_>`_
          | ❌ / ➖
          | :sup:`2020-02`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | :raw-html:`<s>MIPS</s>`
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.11.2 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.11.2 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 9.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.11.2 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.3.1\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | Intel
          | 7.6.1
          | :sup:`S1000`
        - .. CLANG (for i in $(find zephyr-sdk-0.11.2 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.11.2 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.11.2 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.11.2 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.11.2 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0112-patches-qemu420|_
          |
          | :sub:`MIPS`
          | :sup:`kept`
          | :sub:`AArch64`
          | Xilinx 
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          | |g293badb|_
          | |zrsdk0112-patches-g293badb|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.11.2 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |ga0e8edc|_
          | |oocd-zephyr-20200116|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.11.2 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - .. ./zephyr-sdk-0.11.1-setup.run -- -y -d "$(pwd)/zephyr-sdk-0.11.1"
          | `0.11.1 <zrsdk0111_>`_
          | ❌ / ➖
          | :sup:`2020-02`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | :raw-html:`<s>MIPS</s>`
          | Nios II
          | RISC-V
          | SPARC
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | ARM
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.11.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.11.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 9.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.11.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.3.1\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | Intel
          | 7.6.1
          | :sup:`S1000`
        - .. CLANG (for i in $(find zephyr-sdk-0.11.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.11.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.11.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.11.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.11.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0111-patches-qemu420|_
          |
          | :sub:`MIPS`
          | :sup:`kept`
          | :sub:`AArch64`
          | Xilinx 
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          | |g293badb|_
          | |zrsdk0111-patches-g293badb|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.11.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |ga0e8edc|_
          | |oocd-zephyr-20200116|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.11.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - .. ./zephyr-sdk-0.11.0-setup.run -- -y -d "$(pwd)/zephyr-sdk-0.11.0"
          | `0.11.0 <zrsdk0110_>`_
          | ❌ / ➖
          | :sup:`2020-01`
        - | ARC
          | ARM
          | :raw-html:`<s>iaMCU</s>`
          | :raw-html:`<s>MIPS</s>`
          | Nios II
          | RISC-V
          | :raw-html:`<ins datetime="2020-01" cite="new in 0.11.0"><b>SPARC</b></ins>`
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          | :raw-html:`<ins datetime="2020-01" cite="new in 0.11.0"><b>ARM</b></ins>`
          |
          |
          |
          | RISC-V
          |
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.11.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.11.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 9.2.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.11.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.3.1\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | Intel
          | 7.6.1
          | :sup:`S1000`
        - .. CLANG (for i in $(find zephyr-sdk-0.11.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.11.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.11.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.11.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.5.1 <dtc151_>`_
        - .. QEMU (for i in $(find zephyr-sdk-0.11.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0110-patches-qemu420|_
          |
          | :sub:`MIPS`
          | :sup:`kept`
          | :sub:`AArch64`
          | Xilinx 
          | `4.2.0 <qemu420_>`_\ :strong:`⨹`
          | |g293badb|_
          | |zrsdk0110-patches-g293badb|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.11.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |gb84543a|_
          | |oocd-zephyr-20200116|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.11.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - |
          | $\\Huge\\textcolor{orange}{\\textsf{0.10}}$
        - | $\\small\\textcolor{blue}{\\textsf{32-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{64-bit}}$
          | $\\Large\\textcolor{red}{\\textsf{EOL}}$
        - | $\\small\\textcolor{blue}{\\textsf{Binutils}}$
          | $\\large\\textcolor{orange}{\\textsf{2.32}}$
        - | $\\small\\textcolor{blue}{\\textsf{GCC}}$
          | $\\large\\textcolor{orange}{\\textsf{8.3.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{GDB}}$
          | $\\large\\textcolor{orange}{\\textsf{8.2.1}}$
        - | $\\small\\textcolor{blue}{\\textsf{Clang}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{Newlib}}$
          | $\\large\\textcolor{orange}{\\textsf{3.1.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{Picolibc}}$
          |
        - | $\\small\\textcolor{blue}{\\textsf{DTC}}$
          | $\\large\\textcolor{orange}{\\textsf{1.4.7}}$
        - | $\\small\\textcolor{blue}{\\textsf{QEMU}}$
          | $\\large\\textcolor{orange}{\\textsf{4.1.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{OpenOCD}}$
          | $\\large\\textcolor{orange}{\\textsf{0.10.0}}$
        - | $\\small\\textcolor{blue}{\\textsf{BOSSA}}$
          | $\\large\\textcolor{orange}{\\textsf{1.7.0}}$

      * - .. ./zephyr-sdk-0.10.3-setup.run -- -y -d "$(pwd)/zephyr-sdk-0.10.3"
          | `0.10.3 <zrsdk0103_>`_
          | ❌ / ➖
          | :sup:`2019-08`
        - | ARC
          | ARM
          | :raw-html:`<del datetime="2019-08" cite="omit in 0.10.3 and earlier"><b>iaMCU</b></del>`
          | :raw-html:`<del datetime="2019-08" cite="omit in 0.10.3 and earlier"><b>MIPS</b></del>`
          | Nios II
          | RISC-V
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          |
          |
          |
          |
          | RISC-V
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.10.3 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.10.3 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 8.3.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.10.3 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.2.1\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.10.3 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.10.3 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.10.3 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.10.3 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.4.7 <dtc147_>`_\ :strong:`⨹`
          | |g78e113e|_
          | |zrsdk0103-patches-dtc147|_
        - .. QEMU (for i in $(find zephyr-sdk-0.10.3 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `4.1.0 <qemu410_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0103-patches-qemu410|_
          |
          | :sub:`AArch64`
          | :sup:`prept`
        - .. OpenOCD (for i in $(find zephyr-sdk-0.10.3 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |g3333261|_
          | |oocd-zephyr-20190226|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.10.3 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - .. ./zephyr-sdk-0.10.2-setup.run -- -y -d "$(pwd)/zephyr-sdk-0.10.2"
          | `0.10.2 <zrsdk0102_>`_
          | ❌ / ➖
          | :sup:`2019-08`
        - | ARC
          | ARM
          | iaMCU
          | MIPS
          | Nios II
          | RISC-V
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          |
          |
          |
          |
          | :raw-html:`<ins datetime="2019-08" cite="new in 0.10.2"><b>RISC-V</b></ins>`
          | x86
          |
          |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.10.2 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.10.2 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 8.3.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.10.2 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.2.1\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.10.2 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.10.2 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.10.2 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.10.2 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.4.7 <dtc147_>`_\ :strong:`⨹`
          | |g78e113e|_
          | |zrsdk0102-patches-dtc147|_
        - .. QEMU (for i in $(find zephyr-sdk-0.10.2 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `4.1.0 <qemu410_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0102-patches-qemu410|_
          |
          | :sub:`AArch64`
          | :sup:`prept`
        - .. OpenOCD (for i in $(find zephyr-sdk-0.10.2 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |g3333261|_
          | |oocd-zephyr-20190226|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.10.2 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - .. ./zephyr-sdk-0.10.1-setup.run -- -y -d "$(pwd)/zephyr-sdk-0.10.1"
          | `0.10.1 <zrsdk0101_>`_
          | ❌ / ➖
          | :sup:`2019-06`
        - | ARC
          | ARM
          | iaMCU
          | :raw-html:`<ins datetime="2019-06" cite="new in 0.10.1 and earlier"><b>MIPS</b></ins>`
          | Nios II
          | RISC-V
          | x86
          | Xtensa
          | |nbsp| |nbsp| ADSP
        - |
          |
          |
          |
          |
          |
          | :raw-html:`<ins datetime="2019-06" cite="new in 0.10.1 and earlier"><b>x86</b></ins>`
        - .. BINUTILS (for i in $(find zephyr-sdk-0.10.1 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32\ :strong:`⨹`
        - .. GCC (for i in $(find zephyr-sdk-0.10.1 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 8.3.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.10.1 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.2.1\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.10.1 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.10.1 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.10.1 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.10.1 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.4.7 <dtc147_>`_\ :strong:`⨹`
          | |g78e113e|_
          | |zrsdk0101-patches-dtc147|_
        - .. QEMU (for i in $(find zephyr-sdk-0.10.1 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `3.1.0 <qemu310_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0101-patches-qemu310|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.10.1 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |g1df07a9|_
          | |oocd-zephyr-20190226|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.10.1 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.7.0 <bossa170_>`_

      * - .. ./zephyr-sdk-0.10.0-setup.run -- -y -d "$(pwd)/zephyr-sdk-0.10.0"
          | `0.10.0 <zrsdk0100_>`_
          | ❌ / ➖
          | :sup:`2019-03`
        - | :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>ARC</b></ins>`
          | :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>ARM</b></ins>`
          | :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>iaMCU</b></ins>`
          | :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>Nios II</b></ins>`
          | :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>RISC-V</b></ins>`
          | :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>x86</b></ins>`
          | :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>Xtensa</b></ins>`
          | |nbsp| |nbsp| :raw-html:`<ins datetime="2019-03" cite="new in 0.10.0 and earlier"><b>ADSP</b></ins>`
        - |
        - .. BINUTILS (for i in $(find zephyr-sdk-0.10.0 ! -type d -executable -iname '*[_-]zephyr-*-as' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 2.32
        - .. GCC (for i in $(find zephyr-sdk-0.10.0 -executable -iname '*[_-]zephyr-*-gcc' | sort -u); do echo -n "$(basename $i): "; $i --version | head -1; done)
          | 8.3.0\ :strong:`⨹`
        - .. GDB (for i in $(find zephyr-sdk-0.10.0 ! -type d -executable -iname '*[_-]zephyr-*-gdb' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | 8.2.1\ :strong:`⨹`
        - .. CLANG (for i in $(find zephyr-sdk-0.10.0 ! -type d -executable -iname '*[_-]zephyr-*-clang' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          |
        - .. Newlib (find zephyr-sdk-0.10.0 -type f -iname '_newlib_version.h' | xargs grep -h "_NEWLIB_VERSION\s" | sort -u)
          | 3.1.0\ :strong:`⨹`
          |
          | :sub:`Xtensa`
          | 2.2.0\ :strong:`⨹`
          | |jcmvbkbc-newlib-xtensa|_
        - .. Picolibc (find zephyr-sdk-0.10.0 -type f -iname 'picolibc.h' | xargs grep -h "__PICOLIBC_VERSION__\s" | sort -u)
          |
        - .. DTC (for i in $(find zephyr-sdk-0.10.0 ! -type d -executable -iname 'dtc' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `1.4.7 <dtc147_>`_\ :strong:`⨹`
          | |g78e113e|_
          | |zrsdk0100-patches-dtc147|_
        - .. QEMU (for i in $(find zephyr-sdk-0.10.0 ! -type d -executable -iname 'qemu-system-*' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `3.1.0 <qemu310_>`_\ :strong:`⨹`
          |
          |
          | |zrsdk0100-patches-qemu310|_
        - .. OpenOCD (for i in $(find zephyr-sdk-0.10.0 ! -type d -executable -iname 'openocd' | sort -u); do echo -n "$(basename $i): "; $i --version 2>&1 | head -1; done)
          | `0.10.0 <oocd0100_>`_\ :strong:`⨹`
          | |g0b1cbf1|_
          | |oocd-zephyr-20190226|_
          |
        - .. BOSSA (for i in $(find zephyr-sdk-0.10.0 ! -type d -executable -iname 'bossac' | sort -u); do echo -n "$(basename $i): "; $i --help 2>&1 | head -5; done)
          | `1.9.1 <bossa191_>`_\ :strong:`⨹`
          | |g3279031|_
          |
          |

   .. raw:: html

      <dl>
        <dt>⨹</dt>
        <dd>Changed by patches or later repository commits.</dd>
        <dt>ARCH</dt>
        <dd>Architectures</dd>
        <dt>Binutils</dt>
        <dd>GNU Binutils (linker, assembler, profiler, converter)</dd>
        <dt>BOSSA</dt>
        <dd>Basic Open Source SAM-BA Application</dd>
        <dt>Clang</dt>
        <dd>C language family frontend for LLVM</dd>
        <dt>DTC</dt>
        <dd>Device Tree Compiler</dd>
        <dt>EOL</dt>
        <dd>End Of Life</dd>
        <dt>GCC</dt>
        <dd>GNU Compiler Collection</dd>
        <dt>GDB</dt>
        <dd>GNU Project Debugger</dd>
        <dt>LTS</dt>
        <dd>Long Time Stable (Support)</dd>
        <dt>OOCD (OpenOCD)</dt>
        <dd>Open On-Chip-Debugger</dd>
        <dt>Newlib</dt>
        <dd>C library for embedded systems,
          precompiled library for each supported architecture (<code>libc.a</code> and <code>libm.a</code>).</dd>
        <dt>Picolibc</dt>
        <dd>C library for embedded systems, targeting
          <a href="https://www.iso.org/standard/74528.html">C17 (ISO/IEC 9899:2018)</a> and
          <a href="https://pubs.opengroup.org/onlinepubs/9699919799.2018edition">POSIX 2018 (IEEE Std 1003.1-2017)</a>
          standards, precompiled library for each supported architecture (<code>libc.a</code> and <code>libm.a</code>).</dd>
        <dt>QEMU</dt>
        <dd>Quick Emulator</dd>
      </dl>

.. ........................................................................................

.. |Binutils| replace:: *Binutils*
.. _Binutils: https://www.gnu.org/software/binutils
.. |binutils2351-zephyr| replace:: :sup:`(zephyr)`
.. _binutils2351-zephyr: https://github.com/zephyrproject-rtos/binutils-gdb/commits/zephyr-binutils-2_35_1
.. |binutils238-zephyr| replace:: :sup:`(zephyr)`
.. _binutils238-zephyr: https://github.com/zephyrproject-rtos/binutils-gdb/commits/zephyr-binutils-2_38

.. |BOSSA| replace:: *BOSSA*
.. _BOSSA: https://www.shumatech.com/web/products/bossa
.. _bossa170: https://github.com/shumatech/BOSSA/releases/tag/1.7.0
.. _bossa180: https://github.com/shumatech/BOSSA/releases/tag/1.8
.. _bossa191: https://github.com/shumatech/BOSSA/releases/tag/1.9.1
.. |g3279031| replace:: :sup:`g3279031`
.. _g3279031: https://github.com/shumatech/BOSSA/commits/3279031
.. |g3532de8| replace:: :sup:`g3532de8`
.. _g3532de8: https://github.com/shumatech/BOSSA/commits/3532de8
.. |zrsdk0120-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0120-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.0/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0121-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0121-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.1/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0122-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0122-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.2/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0123-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0123-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.3/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0124-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0124-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.4/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0130-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0130-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.0/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0131-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0131-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.1/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0132-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0132-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.2/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0140-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0140-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.0/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0141-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0141-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.1/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0142-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0142-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.2/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0150-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0150-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.0/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0151-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0151-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.1/meta-zephyr-sdk/recipes-hosttools/bossa/files
.. |zrsdk0152-patches-g3532de8| replace:: :sup:`(patches)`
.. _zrsdk0152-patches-g3532de8: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.2/meta-zephyr-sdk/recipes-hosttools/bossa/files

.. _Bridle: https://bridle.tiac-systems.net/
.. Bridle v2.5
.. _br25: https://bridle.tiac-systems.net/doc/2.5/bridle/index.html
.. _br250: https://bridle.tiac-systems.net/doc/2.5.0/bridle/index.html
.. _br25rn: https://bridle.tiac-systems.net/doc/2.5/bridle/release_notes.html
.. _br25gs: https://bridle.tiac-systems.net/doc/2.5/bridle/getting_started.html
.. _br25rqt: https://bridle.tiac-systems.net/doc/2.5/bridle/gs_recommended_versions.html#required-tools
.. Bridle v2.6
.. _br26: https://bridle.tiac-systems.net/doc/2.6/bridle/index.html
.. _br260: https://bridle.tiac-systems.net/doc/2.6.0/bridle/index.html
.. _br26rn: https://bridle.tiac-systems.net/doc/2.6/bridle/release_notes.html
.. _br26gs: https://bridle.tiac-systems.net/doc/2.6/bridle/getting_started.html
.. _br26rqt: https://bridle.tiac-systems.net/doc/2.6/bridle/gs_recommended_versions.html#required-tools
.. Bridle v2.7
.. _br27: https://bridle.tiac-systems.net/doc/2.7/bridle/index.html
.. _br271: https://bridle.tiac-systems.net/doc/2.7.1/bridle/index.html
.. _br27rn: https://bridle.tiac-systems.net/doc/2.7/bridle/release_notes.html
.. _br27gs: https://bridle.tiac-systems.net/doc/2.7/bridle/getting_started.html
.. _br27rqt: https://bridle.tiac-systems.net/doc/2.7/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.0
.. _br30: https://bridle.tiac-systems.net/doc/3.0/bridle/index.html
.. _br300: https://bridle.tiac-systems.net/doc/3.0.0/bridle/index.html
.. _br301: https://bridle.tiac-systems.net/doc/3.0.1/bridle/index.html
.. _br30rn: https://bridle.tiac-systems.net/doc/3.0/bridle/release_notes.html
.. _br30gs: https://bridle.tiac-systems.net/doc/3.0/bridle/getting_started.html
.. _br30rqt: https://bridle.tiac-systems.net/doc/3.0/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.1
.. _br31: https://bridle.tiac-systems.net/doc/3.1/bridle/index.html
.. _br310: https://bridle.tiac-systems.net/doc/3.1.0/bridle/index.html
.. _br31rn: https://bridle.tiac-systems.net/doc/3.1/bridle/release_notes.html
.. _br31gs: https://bridle.tiac-systems.net/doc/3.1/bridle/getting_started.html
.. _br31rqt: https://bridle.tiac-systems.net/doc/3.1/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.2
.. _br32: https://bridle.tiac-systems.net/doc/3.2/bridle/index.html
.. _br320: https://bridle.tiac-systems.net/doc/3.2.0/bridle/index.html
.. _br32rn: https://bridle.tiac-systems.net/doc/3.2/bridle/release_notes.html
.. _br32gs: https://bridle.tiac-systems.net/doc/3.2/bridle/getting_started.html
.. _br32rqt: https://bridle.tiac-systems.net/doc/3.2/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.3
.. _br33: https://bridle.tiac-systems.net/doc/3.3/bridle/index.html
.. _br330: https://bridle.tiac-systems.net/doc/3.3.0/bridle/index.html
.. _br331: https://bridle.tiac-systems.net/doc/3.3.1/bridle/index.html
.. _br33rn: https://bridle.tiac-systems.net/doc/3.3/bridle/release_notes.html
.. _br33gs: https://bridle.tiac-systems.net/doc/3.3/bridle/getting_started.html
.. _br33rqt: https://bridle.tiac-systems.net/doc/3.3/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.4
.. _br34: https://bridle.tiac-systems.net/doc/3.4/bridle/index.html
.. _br340: https://bridle.tiac-systems.net/doc/3.4.0/bridle/index.html
.. _br341: https://bridle.tiac-systems.net/doc/3.4.1/bridle/index.html
.. _br34rn: https://bridle.tiac-systems.net/doc/3.4/bridle/release_notes.html
.. _br34gs: https://bridle.tiac-systems.net/doc/3.4/bridle/getting_started.html
.. _br34rqt: https://bridle.tiac-systems.net/doc/3.4/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.5
.. _br35: https://bridle.tiac-systems.net/doc/3.5/bridle/index.html
.. _br350: https://bridle.tiac-systems.net/doc/3.5.0/bridle/index.html
.. _br351: https://bridle.tiac-systems.net/doc/3.5.1/bridle/index.html
.. _br35rn: https://bridle.tiac-systems.net/doc/3.5/bridle/release_notes.html
.. _br35gs: https://bridle.tiac-systems.net/doc/3.5/bridle/getting_started.html
.. _br35rqt: https://bridle.tiac-systems.net/doc/3.5/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.6
.. _br36: https://bridle.tiac-systems.net/doc/3.6/bridle/index.html
.. _br360: https://bridle.tiac-systems.net/doc/3.6.0/bridle/index.html
.. _br361: https://bridle.tiac-systems.net/doc/3.6.1/bridle/index.html
.. _br36rn: https://bridle.tiac-systems.net/doc/3.6/bridle/release_notes.html
.. _br36gs: https://bridle.tiac-systems.net/doc/3.6/bridle/getting_started.html
.. _br36rqt: https://bridle.tiac-systems.net/doc/3.6/bridle/gs_recommended_versions.html#required-tools
.. Bridle v3.7
.. _br37: https://bridle.tiac-systems.net/doc/3.7/bridle/index.html
.. _br370: https://bridle.tiac-systems.net/doc/3.7.0/bridle/index.html
.. _br371: https://bridle.tiac-systems.net/doc/3.7.1/bridle/index.html
.. _br37rn: https://bridle.tiac-systems.net/doc/3.7/bridle/release_notes.html
.. _br37gs: https://bridle.tiac-systems.net/doc/3.7/bridle/getting_started.html
.. _br37rqt: https://bridle.tiac-systems.net/doc/3.7/bridle/gs_recommended_versions.html#required-tools
.. Bridle v4.0
.. _br40: https://bridle.tiac-systems.net/doc/4.0/bridle/index.html
.. _br400: https://bridle.tiac-systems.net/doc/4.0.0/bridle/index.html
.. _br40rn: https://bridle.tiac-systems.net/doc/4.0/bridle/release_notes.html
.. _br40gs: https://bridle.tiac-systems.net/doc/4.0/bridle/getting_started.html
.. _br40rqt: https://bridle.tiac-systems.net/doc/4.0/bridle/gs_recommended_versions.html#required-tools
.. Bridle v4.1
.. _br41: https://bridle.tiac-systems.net/doc/4.1/bridle/index.html
.. _br410: https://bridle.tiac-systems.net/doc/4.1.0/bridle/index.html
.. _br41rn: https://bridle.tiac-systems.net/doc/4.1/bridle/release_notes.html
.. _br41gs: https://bridle.tiac-systems.net/doc/4.1/bridle/getting_started.html
.. _br41rqt: https://bridle.tiac-systems.net/doc/4.1/bridle/gs_recommended_versions.html#required-tools
.. Bridle v4.2
.. _br42: https://bridle.tiac-systems.net/doc/4.2/bridle/index.html
.. _br420: https://bridle.tiac-systems.net/doc/4.2.0/bridle/index.html
.. _br42rn: https://bridle.tiac-systems.net/doc/4.2/bridle/release_notes.html
.. _br42gs: https://bridle.tiac-systems.net/doc/4.2/bridle/getting_started.html
.. _br42rqt: https://bridle.tiac-systems.net/doc/4.2/bridle/gs_recommended_versions.html#required-tools
.. Bridle v4.3
.. _br43: https://bridle.tiac-systems.net/doc/4.3/bridle/index.html
.. _br430: https://bridle.tiac-systems.net/doc/4.3.0/bridle/index.html
.. _br43rn: https://bridle.tiac-systems.net/doc/4.3/bridle/release_notes.html
.. _br43gs: https://bridle.tiac-systems.net/doc/4.3/bridle/getting_started.html
.. _br43rqt: https://bridle.tiac-systems.net/doc/4.3/bridle/gs_recommended_versions.html#required-tools

.. |Clang| replace:: *Clang*
.. _Clang: https://clang.llvm.org/

.. _CMake: https://cmake.org/
.. _cm3131: https://github.com/Kitware/CMake/releases/tag/v3.13.1
.. _cm3163: https://github.com/Kitware/CMake/releases/tag/v3.16.3
.. _cm3173: https://github.com/Kitware/CMake/releases/tag/v3.17.3
.. _cm3200: https://github.com/Kitware/CMake/releases/tag/v3.20.0
.. _cm3205: https://github.com/Kitware/CMake/releases/tag/v3.20.5
.. _cm3222: https://github.com/Kitware/CMake/releases/tag/v3.22.2
.. _cm3241: https://github.com/Kitware/CMake/releases/tag/v3.24.1
.. _cm3277: https://github.com/Kitware/CMake/releases/tag/v3.27.7
.. _cm3283: https://github.com/Kitware/CMake/releases/tag/v3.28.3
.. _cm3284: https://github.com/Kitware/CMake/releases/tag/v3.28.4
.. _cm3286: https://github.com/Kitware/CMake/releases/tag/v3.28.6
.. _cm411: https://github.com/Kitware/CMake/releases/tag/v4.1.1
.. _cm421: https://github.com/Kitware/CMake/releases/tag/v4.2.1

.. _Doxygen: https://www.doxygen.nl/
.. _dxg180: https://github.com/doxygen/doxygen/releases/tag/Release_1_8_0
.. _dxg180rn: https://www.doxygen.org/manual/changelog.html#log_1_8_0
.. _dxg191: https://github.com/doxygen/doxygen/releases/tag/Release_1_9_1
.. _dxg191rn: https://www.doxygen.org/manual/changelog.html#log_1_9_1
.. _dxg192: https://github.com/doxygen/doxygen/releases/tag/Release_1_9_2
.. _dxg192rn: https://www.doxygen.org/manual/changelog.html#log_1_9_2
.. _dxg198: https://github.com/doxygen/doxygen/releases/tag/Release_1_9_8
.. _dxg198rn: https://www.doxygen.org/manual/changelog.html#log_1_9_8
.. _dxg1140: https://github.com/doxygen/doxygen/releases/tag/Release_1_14_0
.. _dxg1140rn: https://www.doxygen.org/manual/changelog.html#log_1_14_0

.. _DT: https://devicetree.org/
.. |DTC| replace:: *DTC*
.. _DTC: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/about
.. _dtc146: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/tag/?h=v1.4.6
.. _dtc147: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/tag/?h=v1.4.7
.. _dtc151: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/tag/?h=v1.5.1
.. _dtc160: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/tag/?h=v1.6.0
.. _dtc170: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/tag/?h=v1.7.0
.. _dtc171: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/tag/?h=v1.7.1
.. |zrsdk0100-patches-dtc147| replace:: :sup:`(patches)`
.. _zrsdk0100-patches-dtc147: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.0/meta-zephyr-sdk/recipes-kernel/dtc/files
.. |zrsdk0101-patches-dtc147| replace:: :sup:`(patches)`
.. _zrsdk0101-patches-dtc147: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.1/meta-zephyr-sdk/recipes-kernel/dtc/files
.. |zrsdk0102-patches-dtc147| replace:: :sup:`(patches)`
.. _zrsdk0102-patches-dtc147: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.2/meta-zephyr-sdk/recipes-kernel/dtc/files
.. |zrsdk0103-patches-dtc147| replace:: :sup:`(patches)`
.. _zrsdk0103-patches-dtc147: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.3/meta-zephyr-sdk/recipes-kernel/dtc/files
.. |g78e113e| replace:: :sup:`g78e113e`
.. _g78e113e: https://git.kernel.org/pub/scm/utils/dtc/dtc.git/log?id=78e113e

.. |GCC| replace:: *GCC*
.. _GCC: https://gcc.gnu.org/
.. .. _GCC: https://www.gnu.org/software/gcc
.. |gcc1030-zephyr| replace:: :sup:`(zephyr)`
.. _gcc1030-zephyr: https://github.com/zephyrproject-rtos/gcc/commits/zephyr-gcc-10.3.0
.. |gcc1210-zephyr| replace:: :sup:`(zephyr)`
.. _gcc1210-zephyr: https://github.com/zephyrproject-rtos/gcc/commits/zephyr-gcc-12.1.0
.. |gcc1220-zephyr| replace:: :sup:`(zephyr)`
.. _gcc1220-zephyr: https://github.com/zephyrproject-rtos/gcc/commits/zephyr-gcc-12.2.0

.. |GDB| replace:: *GDB*
.. _GDB: https://www.sourceware.org/gdb
.. |gdb92-zephyr| replace:: :sup:`(zephyr)`
.. _gdb92-zephyr: https://github.com/zephyrproject-rtos/binutils-gdb/commits/zephyr-gdb-9.2
.. |gdb121-zephyr| replace:: :sup:`(zephyr)`
.. _gdb121-zephyr: https://github.com/zephyrproject-rtos/binutils-gdb/commits/zephyr-gdb-12.1

.. |Newlib| replace:: *Newlib*
.. _Newlib: https://sourceware.org/newlib
.. |jcmvbkbc-newlib-xtensa| replace:: :sup:`(jcmvbkbc)`
.. _jcmvbkbc-newlib-xtensa: https://github.com/jcmvbkbc/newlib-xtensa/tree/xtensa
.. |newlib330-zephyr| replace:: :sup:`(zephyr)`
.. _newlib330-zephyr: https://github.com/zephyrproject-rtos/newlib-cygwin/commits/zephyr-newlib-3.3.0
.. |gb1fe440| replace:: :sup:`gb1fe440`
.. _gb1fe440: https://github.com/zephyrproject-rtos/newlib-cygwin/commits/b1fe440
.. |g4f5997d| replace:: :sup:`g4f5997d`
.. _g4f5997d: https://github.com/zephyrproject-rtos/newlib-cygwin/commits/4f5997d
.. |g2893dbb| replace:: :sup:`g2893dbb`
.. _g2893dbb: https://github.com/zephyrproject-rtos/newlib-cygwin/commits/2893dbb

.. _Ninja: https://ninja-build.org/
.. _ninja182: https://github.com/ninja-build/ninja/releases/v1.8.2
.. _ninja1100: https://github.com/ninja-build/ninja/releases/v1.10.0
.. _ninja1120: https://github.com/ninja-build/ninja/releases/v1.12.0
.. _ninja1121: https://github.com/ninja-build/ninja/releases/v1.12.1
.. _ninja1131: https://github.com/ninja-build/ninja/releases/v1.13.1

.. |OOCD| replace:: *OOCD*
.. _OOCD: https://openocd.org/
.. _OpenOCD: https://openocd.org/
.. _oocd0100: https://github.com/openocd-org/openocd/releases/tag/v0.10.0
.. .. _oocd0100: https://sourceforge.net/p/openocd/code/ci/v0.10.0/tree
.. _oocd0110: https://github.com/openocd-org/openocd/releases/tag/v0.11.0
.. .. _oocd0110: https://sourceforge.net/p/openocd/code/ci/v0.11.0/tree
.. _oocd0120: https://github.com/openocd-org/openocd/releases/tag/v0.12.0
.. .. _oocd0120: https://sourceforge.net/p/openocd/code/ci/v0.12.0/tree
.. Zephyr Project RTOS custodian repository
.. - zephyr-20190226
.. |oocd-zephyr-20190226| replace:: :sup:`(zephyr)`
.. _oocd-zephyr-20190226: https://github.com/zephyrproject-rtos/openocd/commits/zephyr-20190226
.. - zephyr-20190226
     0b1cbf1  "rtos/Zephyr: support Cortex-M devices that use hla_target"
     1df07a9  "gdb-server: Create arch-specific structure type for every feature"
     3333261  "Moved double nSRST workaround from script to XDS110 and CMSIS-DAP drivers"
.. |g0b1cbf1| replace:: :sup:`g0b1cbf1`
.. _g0b1cbf1: https://github.com/zephyrproject-rtos/openocd/commits/0b1cbf1
.. |g1df07a9| replace:: :sup:`g1df07a9`
.. _g1df07a9: https://github.com/zephyrproject-rtos/openocd/commits/1df07a9
.. |g3333261| replace:: :sup:`g3333261`
.. _g3333261: https://github.com/zephyrproject-rtos/openocd/commits/3333261
.. - zephyr-20200116
.. |oocd-zephyr-20200116| replace:: :sup:`(zephyr)`
.. _oocd-zephyr-20200116: https://github.com/zephyrproject-rtos/openocd/commits/zephyr-20200116
.. - zephyr-20200116
     b84543a  "Moved double nSRST workaround from script to XDS110 and CMSIS-DAP drivers"
     a0e8edc  "git: Update modules to point to different repo locations"
     580d06d  "target/arc: introduce basic smp support"
.. |gb84543a| replace:: :sup:`gb84543a`
.. _gb84543a: https://github.com/zephyrproject-rtos/openocd/commits/b84543a
.. |ga0e8edc| replace:: :sup:`ga0e8edc`
.. _ga0e8edc: https://github.com/zephyrproject-rtos/openocd/commits/a0e8edc
.. |g580d06d| replace:: :sup:`g580d06d`
.. _g580d06d: https://github.com/zephyrproject-rtos/openocd/commits/580d06d
.. - zephyr-20200722
.. |oocd-zephyr-20200722| replace:: :sup:`(zephyr)`
.. _oocd-zephyr-20200722: https://github.com/zephyrproject-rtos/openocd/commits/zephyr-20200722
.. - zephyr-20200722
     f79c902  "Flash, FRAM and EEPROM driver for STM32 QUAD-/OCTOSPI interface"
.. |gf79c902| replace:: :sup:`gf79c902`
.. _gf79c902: https://github.com/zephyrproject-rtos/openocd/commits/f79c902
.. - zephyr-20210630
.. |oocd-zephyr-20210630| replace:: :sup:`(zephyr)`
.. _oocd-zephyr-20210630: https://github.com/zephyrproject-rtos/openocd/commits/zephyr-20210630
.. - zephyr-20210630
     7036ed5  "[RV32M1] Add RV32M1 spport"
     7e3dbbb  "target/arc: implement dummy checksum_memory()"
     af169e8  "openocd: target: changing the order of the JATG devices"
.. |g7036ed5| replace:: :sup:`g7036ed5`
.. _g7036ed5: https://github.com/zephyrproject-rtos/openocd/commits/7036ed5
.. |g7e3dbbb| replace:: :sup:`g7e3dbbb`
.. _g7e3dbbb: https://github.com/zephyrproject-rtos/openocd/commits/7e3dbbb
.. |gaf169e8| replace:: :sup:`gaf169e8`
.. _gaf169e8: https://github.com/zephyrproject-rtos/openocd/commits/af169e8
.. - zephyr-20220611
.. |oocd-zephyr-20220611| replace:: :sup:`(zephyr)`
.. _oocd-zephyr-20220611: https://github.com/zephyrproject-rtos/openocd/commits/zephyr-20220611
.. - zephyr-20220611
     42b6471  "openocd: target: changing the order of the JATG devices"
     c5c4794  Revert "target: reset target examined flag if target::examine() fails"
     e2b6f56  "rtos/zephyr: Remove Zephyr RTOS suport for ARC_SEC cores"
     b6f95a1  "flash/stm32l4x: support STM32WBA5xx devices"
.. |g42b6471| replace:: :sup:`g42b6471`
.. _g42b6471: https://github.com/zephyrproject-rtos/openocd/commits/42b6471
.. |gc5c4794| replace:: :sup:`gc5c4794`
.. _gc5c4794: https://github.com/zephyrproject-rtos/openocd/commits/c5c4794
.. |ge2b6f56| replace:: :sup:`ge2b6f56`
.. _ge2b6f56: https://github.com/zephyrproject-rtos/openocd/commits/e2b6f56
.. |gb6f95a1| replace:: :sup:`gb6f95a1`
.. _gb6f95a1: https://github.com/zephyrproject-rtos/openocd/commits/b6f95a1
.. - zephyr-20250213
.. |oocd-zephyr-20250213| replace:: :sup:`(zephyr)`
.. _oocd-zephyr-20250213: https://github.com/zephyrproject-rtos/openocd/commits/zephyr-20250213
.. - zephyr-20250213
     b89d626  "openocd: target: changing the order of the JATG devices"
.. |gb89d626| replace:: :sup:`gb89d626`
.. _gb89d626: https://github.com/zephyrproject-rtos/openocd/commits/b89d626

.. |Picolibc| replace:: *Picolibc*
.. _Picolibc: https://github.com/picolibc/picolibc
.. |picolibc180-zephyr| replace:: :sup:`(zephyr)`
.. _picolibc180-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/98e59b7
.. .. _picolibc180-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/1.8
.. .. _picolibc180-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/98e59b7
.. |picolibc181-zephyr| replace:: :sup:`(zephyr)`
.. _picolibc181-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/1.8.1
.. .. _picolibc181-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/93b5d5f
.. |picolibc182-zephyr| replace:: :sup:`(zephyr)`
.. _picolibc182-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/1.8.2
.. .. _picolibc182-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/d07c38f
.. |picolibc185-zephyr| replace:: :sup:`(zephyr)`
.. _picolibc185-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/1a5c603
.. .. _picolibc185-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/1.8.5
.. .. _picolibc185-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/1a5c603
.. |picolibc186-zephyr| replace:: :sup:`(zephyr)`
.. _picolibc186-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/1.8.6
.. .. _picolibc186-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/764ef4e
.. |picolibc188-zephyr| replace:: :sup:`(zephyr)`
.. _picolibc188-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/d492d5f
.. .. _picolibc188-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/1.8.8
.. .. _picolibc188-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/d492d5f
.. |picolibc1810-zephyr| replace:: :sup:`(zephyr)`
.. _picolibc1810-zephyr: https://github.com/zephyrproject-rtos/picolibc/commits/zephyr-sdk-0.17
.. .. _picolibc1810-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/zephyr-sdk-0.17
.. .. _picolibc1810-zephyr: https://github.com/zephyrproject-rtos/picolibc/tree/c7cc248
.. |picolibc1810-zephyr-branch| replace:: :sup:`(zephyr)`
.. _picolibc1810-zephyr-branch: https://github.com/zephyrproject-rtos/picolibc/commits/zephyr-sdk-v0.17-branch
.. .. _picolibc1810-zephyr-branch: https://github.com/zephyrproject-rtos/picolibc/tree/zephyr-sdk-v0.17-branch
.. .. _picolibc1810-zephyr-branch: https://github.com/zephyrproject-rtos/picolibc/tree/0ee74ee
.. |picolibc1810-zephyr-4.2| replace:: :sup:`(zephyr)`
.. _picolibc1810-zephyr-4.2: https://github.com/zephyrproject-rtos/picolibc/commits/proposed-zephyr-4.2
.. .. _picolibc1810-zephyr-4.2: https://github.com/zephyrproject-rtos/picolibc/tree/proposed-zephyr-4.2
.. .. _picolibc1810-zephyr-4.2: https://github.com/zephyrproject-rtos/picolibc/tree/ca8b6eb
.. .. _picolibc1810-zephyr-4.2: https://github.com/zephyrproject-rtos/picolibc/tree/zephyr-4.2
.. .. _picolibc1810-zephyr-4.2: https://github.com/zephyrproject-rtos/picolibc/tree/zephyr-1.8.10
.. .. _picolibc1810-zephyr-4.2: https://github.com/zephyrproject-rtos/picolibc/tree/560946f

.. _Python: https://python.org/
.. _py360: https://www.python.org/downloads/release/python-360
.. _py380: https://www.python.org/downloads/release/python-380
.. _py382: https://www.python.org/downloads/release/python-382
.. _py3810: https://www.python.org/downloads/release/python-3810
.. _py3100: https://www.python.org/downloads/release/python-3100
.. _py3104: https://www.python.org/downloads/release/python-3104
.. _py31018: https://www.python.org/downloads/release/python-31018
.. _py3119: https://www.python.org/downloads/release/python-3119
.. _py3120: https://www.python.org/downloads/release/python-3120
.. _py3123: https://www.python.org/downloads/release/python-3123
.. _py3127: https://www.python.org/downloads/release/python-3127
.. _py31211: https://www.python.org/downloads/release/python-31211

.. |QEMU| replace:: *QEMU*
.. _QEMU: https://qemu.org/
.. _qemu310: https://gitlab.com/qemu-project/qemu/-/tree/v3.1.0
.. _qemu310cl: https://wiki.qemu.org/ChangeLog/3.1
.. _qemu410: https://gitlab.com/qemu-project/qemu/-/tree/v4.1.0
.. _qemu410cl: https://wiki.qemu.org/ChangeLog/4.1

.. - qemu-v4.2.0
.. _qemu420: https://gitlab.com/qemu-project/qemu/-/tree/v4.2.0
.. _qemu420cl: https://wiki.qemu.org/ChangeLog/4.2
.. - xilinx-qemu-v4.2.0
.. |g293badb| replace:: :sup:`g293badb`
.. _g293badb: https://github.com/Xilinx/qemu/commits/293badb

.. - qemu-v5.0.0
.. _qemu500: https://gitlab.com/qemu-project/qemu/-/tree/v5.0.0
.. _qemu500cl: https://wiki.qemu.org/ChangeLog/5.0
.. - xilinx-qemu-v5.0.0
.. |gfe968e2| replace:: :sup:`gfe968e2`
.. _gfe968e2: https://github.com/Xilinx/qemu/commits/fe968e2

.. - qemu-v5.1.0
.. _qemu510: https://gitlab.com/qemu-project/qemu/-/tree/v5.1.0
.. _qemu510cl: https://wiki.qemu.org/ChangeLog/5.1
.. - xilinx-qemu-v5.1.0
.. |ge40b634| replace:: :sup:`ge40b634`
.. _ge40b634: https://github.com/Xilinx/qemu/commits/e40b634

.. - qemu-v6.0.0
.. _qemu600: https://gitlab.com/qemu-project/qemu/-/tree/v6.0.0
.. _qemu600cl: https://wiki.qemu.org/ChangeLog/6.0
.. - zephyr-qemu-v6.0.0
.. |qemu600-zephyr| replace:: :sup:`(zephyr)`
.. _qemu600-zephyr: https://github.com/zephyrproject-rtos/qemu/commits/zephyr-qemu-v6.0.0
.. - zephyr-qemu-v6.0.0
     be53120  "target/arm: Use correct SP in M-profile exception return"
     44596c4  "arc: virt: Make target memory size configurable"
.. |gbe53120| replace:: :sup:`gbe53120`
.. _gbe53120: https://github.com/zephyrproject-rtos/qemu/commits/be53120
.. |g44596c4| replace:: :sup:`g44596c4`
.. _g44596c4: https://github.com/zephyrproject-rtos/qemu/commits/44596c4

.. - qemu-v6.2.0
.. _qemu620: https://gitlab.com/qemu-project/qemu/-/tree/v6.2.0
.. _qemu620cl: https://wiki.qemu.org/ChangeLog/6.2
.. - zephyr-qemu-v6.2.0
.. |qemu620-zephyr| replace:: :sup:`(zephyr)`
.. _qemu620-zephyr: https://github.com/zephyrproject-rtos/qemu/commits/zephyr-qemu-v6.2.0
.. - zephyr-qemu-v6.2.0
     d68d237  "Kconfig: Add 'imply I2C_DEVICES' on boards with available i2c bus"
.. |gd68d237| replace:: :sup:`gd68d237`
.. _gd68d237: https://github.com/zephyrproject-rtos/qemu/commits/d68d237
.. - synopsys-qemu-v6.2.0
.. |synopsys-qemu-arc-20220315| replace:: :sup:`(synopsys)`
.. _synopsys-qemu-arc-20220315: https://github.com/foss-for-synopsys-dwc-arc-processors/qemu/tree/arc-master-2022.03.15
.. |synopsys-qemu-arc-20220426| replace:: :sup:`(synopsys)`
.. _synopsys-qemu-arc-20220426: https://github.com/foss-for-synopsys-dwc-arc-processors/qemu/tree/arc-master-2022.04.26

.. - qemu-v7.0.0
.. _qemu700: https://gitlab.com/qemu-project/qemu/-/tree/v7.0.0
.. _qemu700cl: https://wiki.qemu.org/ChangeLog/7.0
.. - zephyr-qemu-v7.0.0
.. |qemu700-zephyr| replace:: :sup:`(zephyr)`
.. _qemu700-zephyr: https://github.com/zephyrproject-rtos/qemu/commits/zephyr-qemu-v7.0.0
.. - zephyr-qemu-v7.0.0
     2cc2e86  "hw/sparc/leon: Fix compilation errors with qemu 6 changes"
     ffe03b7  "target/xtensa: fix sample_controller32 build for QEMU 7"
     06740e6  "target/nios2: Honour -semihosting-config userspace=on"
.. |g2cc2e86| replace:: :sup:`g2cc2e86`
.. _g2cc2e86: https://github.com/zephyrproject-rtos/qemu/commits/2cc2e86
.. |gffe03b7| replace:: :sup:`gffe03b7`
.. _gffe03b7: https://github.com/zephyrproject-rtos/qemu/commits/ffe03b7
.. |g06740e6| replace:: :sup:`g06740e6`
.. _g06740e6: https://github.com/zephyrproject-rtos/qemu/commits/06740e6
.. - synopsys-qemu-v7.0.0
.. |synopsys-qemu-arc-20220804| replace:: :sup:`(synopsys)`
.. _synopsys-qemu-arc-20220804: https://github.com/foss-for-synopsys-dwc-arc-processors/qemu/tree/arc-master-2022.08.04-for-zephyr-sdk-0.15.0
.. |synopsys-qemu-arc-20230728| replace:: :sup:`(synopsys)`
.. _synopsys-qemu-arc-20230728: https://github.com/foss-for-synopsys-dwc-arc-processors/qemu/tree/arc-master-2023.07.28-for-zephyr-sdk-0.16.2

.. - qemu-v8.2.7
.. _qemu827: https://gitlab.com/qemu-project/qemu/-/tree/v8.2.7
.. _qemu827cl: https://wiki.qemu.org/ChangeLog/8.2
.. - xilinx-qemu-v8.2.7
.. |gb05c975| replace:: :sup:`gb05c975`
.. _gb05c975: https://github.com/Xilinx/qemu/commits/b05c975

.. - qemu-v9.2.3
.. _qemu923: https://gitlab.com/qemu-project/qemu/-/tree/v9.2.3
.. _qemu923cl: https://wiki.qemu.org/ChangeLog/9.2
.. - zephyr-qemu-v9.2.3
.. |qemu923-zephyr| replace:: :sup:`(zephyr)`
.. _qemu923-zephyr: https://github.com/zephyrproject-rtos/qemu/commits/zephyr-qemu-v9.2.3
.. - zephyr-qemu-v9.2.3
     1fcd2c9  Revert "target/xtensa: Make use of 'segment' in pptlb helper less confusing"
.. |g1fcd2c9| replace:: :sup:`g1fcd2c9`
.. _g1fcd2c9: https://github.com/zephyrproject-rtos/qemu/commits/1fcd2c9

.. - qemu-v10.0.2
.. _qemu1002: https://gitlab.com/qemu-project/qemu/-/tree/v10.0.2
.. _qemu1002cl: https://wiki.qemu.org/ChangeLog/10.0
.. - zephyr-qemu-v10.0.2
.. |qemu1002-zephyr| replace:: :sup:`(zephyr)`
.. _qemu1002-zephyr: https://github.com/zephyrproject-rtos/qemu/commits/zephyr-qemu-v10.0.2
.. - zephyr-qemu-v10.0.2
     9b2cc10  "target/rx: Update flow of interrupt execution for target rx"
     fe132ed  "target/rx: Reset the CPU at qemu reset time"
.. |g9b2cc10| replace:: :sup:`g9b2cc10`
.. _g9b2cc10: https://github.com/zephyrproject-rtos/qemu/commits/9b2cc10
.. |gfe132ed| replace:: :sup:`gfe132ed`
.. _gfe132ed: https://github.com/zephyrproject-rtos/qemu/commits/fe132ed

.. - zephyr-sdk-patches
.. |zrsdk0100-patches-qemu310| replace:: :sup:`(patches)`
.. _zrsdk0100-patches-qemu310: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0101-patches-qemu310| replace:: :sup:`(patches)`
.. _zrsdk0101-patches-qemu310: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0102-patches-qemu410| replace:: :sup:`(patches)`
.. _zrsdk0102-patches-qemu410: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.2/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0103-patches-qemu410| replace:: :sup:`(patches)`
.. _zrsdk0103-patches-qemu410: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.10.3/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0110-patches-qemu420| replace:: :sup:`(patches)`
.. _zrsdk0110-patches-qemu420: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0110-patches-g293badb| replace:: :sup:`(patches)`
.. _zrsdk0110-patches-g293badb: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.0/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0111-patches-qemu420| replace:: :sup:`(patches)`
.. _zrsdk0111-patches-qemu420: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0111-patches-g293badb| replace:: :sup:`(patches)`
.. _zrsdk0111-patches-g293badb: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.1/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0112-patches-qemu420| replace:: :sup:`(patches)`
.. _zrsdk0112-patches-qemu420: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.2/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0112-patches-g293badb| replace:: :sup:`(patches)`
.. _zrsdk0112-patches-g293badb: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.2/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0113-patches-qemu420| replace:: :sup:`(patches)`
.. _zrsdk0113-patches-qemu420: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.3/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0113-patches-g293badb| replace:: :sup:`(patches)`
.. _zrsdk0113-patches-g293badb: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.3/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0114-patches-qemu420| replace:: :sup:`(patches)`
.. _zrsdk0114-patches-qemu420: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.4/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0114-patches-g293badb| replace:: :sup:`(patches)`
.. _zrsdk0114-patches-g293badb: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.11.4/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0120-patches-qemu510| replace:: :sup:`(patches)`
.. _zrsdk0120-patches-qemu510: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0120-patches-gfe968e2| replace:: :sup:`(patches)`
.. _zrsdk0120-patches-gfe968e2: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.0/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0121-patches-qemu510| replace:: :sup:`(patches)`
.. _zrsdk0121-patches-qemu510: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0121-patches-gfe968e2| replace:: :sup:`(patches)`
.. _zrsdk0121-patches-gfe968e2: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.1/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0122-patches-qemu510| replace:: :sup:`(patches)`
.. _zrsdk0122-patches-qemu510: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.2/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0122-patches-gfe968e2| replace:: :sup:`(patches)`
.. _zrsdk0122-patches-gfe968e2: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.2/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0123-patches-qemu510| replace:: :sup:`(patches)`
.. _zrsdk0123-patches-qemu510: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.3/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0123-patches-gfe968e2| replace:: :sup:`(patches)`
.. _zrsdk0123-patches-gfe968e2: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.3/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0124-patches-qemu510| replace:: :sup:`(patches)`
.. _zrsdk0124-patches-qemu510: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.4/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0124-patches-gfe968e2| replace:: :sup:`(patches)`
.. _zrsdk0124-patches-gfe968e2: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.12.4/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0130-patches-qemu600| replace:: :sup:`(patches)`
.. _zrsdk0130-patches-qemu600: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0130-patches-gfe968e2| replace:: :sup:`(patches)`
.. _zrsdk0130-patches-gfe968e2: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.0/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0131-patches-qemu600| replace:: :sup:`(patches)`
.. _zrsdk0131-patches-qemu600: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0131-patches-gfe968e2| replace:: :sup:`(patches)`
.. _zrsdk0131-patches-gfe968e2: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.1/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0132-patches-qemu600| replace:: :sup:`(patches)`
.. _zrsdk0132-patches-qemu600: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.2/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0132-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0132-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.13.2/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0140-patches-qemu600| replace:: :sup:`(patches)`
.. _zrsdk0140-patches-qemu600: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0140-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0140-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.0/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0141-patches-qemu620| replace:: :sup:`(patches)`
.. _zrsdk0141-patches-qemu620: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0141-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0141-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.1/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0142-patches-qemu620| replace:: :sup:`(patches)`
.. _zrsdk0142-patches-qemu620: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.2/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0142-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0142-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.14.2/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0150-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0150-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0150-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0150-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.0/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0151-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0151-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0151-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0151-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.1/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0152-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0152-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.2/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0152-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0152-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.15.2/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0160-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0160-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0160-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0160-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.0/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0161-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0161-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0161-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0161-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.1/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0163-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0163-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.3/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0163-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0163-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.3/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0164-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0164-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.4/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0164-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0164-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.4/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0165-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0165-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.5/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0165-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0165-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.5/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0166-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0166-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.6/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0166-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0166-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.6/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0168-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0168-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.8/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0168-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0168-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.8/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0169-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0169-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.9/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0169-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0169-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.16.9/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0170-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0170-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.0/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0170-patches-ge40b634| replace:: :sup:`(patches)`
.. _zrsdk0170-patches-ge40b634: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.0/meta-zephyr-sdk/recipes-devtools/xilinx_qemu/files
.. |zrsdk0171-patches-qemu923| replace:: :sup:`(patches)`
.. _zrsdk0171-patches-qemu923: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.1/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0171-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0171-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.1/meta-zephyr-sdk/recipes-devtools/qemu_legacy/files
.. |zrsdk0171-patches-gb05c975| replace:: :sup:`(patches)`
.. _zrsdk0171-patches-gb05c975: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.1/meta-zephyr-sdk/recipes-devtools/qemu_xilinx/files
.. |zrsdk0172-patches-qemu1002| replace:: :sup:`(patches)`
.. _zrsdk0172-patches-qemu1002: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.2/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0172-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0172-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.2/meta-zephyr-sdk/recipes-devtools/qemu_legacy/files
.. |zrsdk0172-patches-gb05c975| replace:: :sup:`(patches)`
.. _zrsdk0172-patches-gb05c975: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.2/meta-zephyr-sdk/recipes-devtools/qemu_xilinx/files
.. |zrsdk0173-patches-qemu1002| replace:: :sup:`(patches)`
.. _zrsdk0173-patches-qemu1002: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.3/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0173-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0173-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.3/meta-zephyr-sdk/recipes-devtools/qemu_legacy/files
.. |zrsdk0173-patches-gb05c975| replace:: :sup:`(patches)`
.. _zrsdk0173-patches-gb05c975: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.3/meta-zephyr-sdk/recipes-devtools/qemu_xilinx/files
.. |zrsdk0174-patches-qemu1002| replace:: :sup:`(patches)`
.. _zrsdk0174-patches-qemu1002: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.4/meta-zephyr-sdk/recipes-devtools/qemu/files
.. |zrsdk0174-patches-qemu700| replace:: :sup:`(patches)`
.. _zrsdk0174-patches-qemu700: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.4/meta-zephyr-sdk/recipes-devtools/qemu_legacy/files
.. |zrsdk0174-patches-gb05c975| replace:: :sup:`(patches)`
.. _zrsdk0174-patches-gb05c975: https://github.com/zephyrproject-rtos/sdk-ng/tree/v0.17.4/meta-zephyr-sdk/recipes-devtools/qemu_xilinx/files

.. _Sphinx: https://sphinx-doc.org/
.. _spx331: https://github.com/sphinx-doc/sphinx/releases/tag/v3.3.1
.. _spx331rn: https://www.sphinx-doc.org/en/master/changes/3.3.html#release-3-3-1-released-nov-12-2020
.. _spx354: https://github.com/sphinx-doc/sphinx/releases/tag/v3.5.4
.. _spx354rn: https://www.sphinx-doc.org/en/master/changes/3.5.html#release-3-5-4-released-apr-11-2021
.. _spx450: https://github.com/sphinx-doc/sphinx/releases/tag/v4.5.0
.. _spx450rn: https://www.sphinx-doc.org/en/master/changes/4.5.html#release-4-5-0-released-mar-28-2022
.. _spx530: https://github.com/sphinx-doc/sphinx/releases/tag/v5.3.0
.. _spx530rn: https://www.sphinx-doc.org/en/master/changes/5.3.html#release-5-3-0-released-oct-16-2022
.. _spx712: https://github.com/sphinx-doc/sphinx/releases/tag/v7.1.2
.. _spx712rn: https://www.sphinx-doc.org/en/master/changes/7.1.html#release-7-1-2-released-aug-02-2023
.. _spx747: https://github.com/sphinx-doc/sphinx/releases/tag/v7.4.7
.. _spx747rn: https://www.sphinx-doc.org/en/master/changes/7.4.html#release-7-4-7-released-jul-20-2024
.. _spx823: https://github.com/sphinx-doc/sphinx/releases/tag/v8.2.3
.. _spx823rn: https://www.sphinx-doc.org/en/master/changes/8.2.html#release-8-2-3-released-mar-02-2025

.. _West: https://github.com/zephyrproject-rtos/west
.. _west0101: https://github.com/zephyrproject-rtos/west/releases/tag/v0.10.1
.. _west0101rn: https://bridle.tiac-systems.net/doc/2.6/zephyr/guides/west/release-notes.html#v0-10-1
.. _west0120: https://github.com/zephyrproject-rtos/west/releases/tag/v0.12.0
.. _west0120rn: https://bridle.tiac-systems.net/doc/3.0/zephyr/guides/west/release-notes.html#v0-12-0
.. _west0140: https://github.com/zephyrproject-rtos/west/releases/tag/v0.14.0
.. _west0140rn: https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/west/release-notes.html#v0-14-0
.. _west101: https://github.com/zephyrproject-rtos/west/releases/tag/v1.0.1
.. _west101rn: https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/west/release-notes.html#v1-0-1
.. _west120: https://github.com/zephyrproject-rtos/west/releases/tag/v1.2.0
.. _west120rn: https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/west/release-notes.html#v1-2-0
.. _west130: https://github.com/zephyrproject-rtos/west/releases/tag/v1.3.0
.. _west130rn: https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/west/release-notes.html#v1-3-0
.. _west140: https://github.com/zephyrproject-rtos/west/releases/tag/v1.4.0
.. _west140rn: https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/west/release-notes.html#v1-4-0

.. _Zephyr: https://zephyrproject.org/
.. Zephyr v2.5
.. _zr25: https://bridle.tiac-systems.net/doc/2.5/zephyr/index.html
.. _zr250: https://bridle.tiac-systems.net/doc/2.5.0/zephyr/index.html
.. _zr25rn: https://bridle.tiac-systems.net/doc/2.5/zephyr/releases/index.html
.. _zr25gs: https://bridle.tiac-systems.net/doc/2.5/zephyr/getting_started/index.html
.. _zr25lpy: https://bridle.tiac-systems.net/doc/2.5/zephyr/getting_started/installation_linux.html#python
.. _zr25lcm: https://bridle.tiac-systems.net/doc/2.5/zephyr/getting_started/installation_linux.html#cmake
.. _zr25ldtc: https://bridle.tiac-systems.net/doc/2.5/zephyr/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr25lzrsdk: https://bridle.tiac-systems.net/doc/2.5/zephyr/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v2.6
.. _zr26: https://bridle.tiac-systems.net/doc/2.6/zephyr/index.html
.. _zr260: https://bridle.tiac-systems.net/doc/2.6.0/zephyr/index.html
.. _zr26rn: https://bridle.tiac-systems.net/doc/2.6/zephyr/releases/index.html
.. _zr26gs: https://bridle.tiac-systems.net/doc/2.6/zephyr/getting_started/index.html
.. _zr26lpy: https://bridle.tiac-systems.net/doc/2.6/zephyr/getting_started/installation_linux.html#python
.. _zr26lcm: https://bridle.tiac-systems.net/doc/2.6/zephyr/getting_started/installation_linux.html#cmake
.. _zr26ldtc: https://bridle.tiac-systems.net/doc/2.6/zephyr/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr26lzrsdk: https://bridle.tiac-systems.net/doc/2.6/zephyr/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v2.7
.. _zr27: https://bridle.tiac-systems.net/doc/2.7/zephyr/index.html
.. _zr271: https://bridle.tiac-systems.net/doc/2.7.1/zephyr/index.html
.. _zr27rn: https://bridle.tiac-systems.net/doc/2.7/zephyr/releases/index.html
.. _zr27gs: https://bridle.tiac-systems.net/doc/2.7/zephyr/getting_started/index.html
.. _zr27lpy: https://bridle.tiac-systems.net/doc/2.7/zephyr/getting_started/installation_linux.html#python
.. _zr27lcm: https://bridle.tiac-systems.net/doc/2.7/zephyr/getting_started/installation_linux.html#cmake
.. _zr27ldtc: https://bridle.tiac-systems.net/doc/2.7/zephyr/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr27lzrsdk: https://bridle.tiac-systems.net/doc/2.7/zephyr/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.0
.. _zr30: https://bridle.tiac-systems.net/doc/3.0/zephyr/index.html
.. _zr300: https://bridle.tiac-systems.net/doc/3.0.0/zephyr/index.html
.. _zr301: https://bridle.tiac-systems.net/doc/3.0.1/zephyr/index.html
.. _zr30rn: https://bridle.tiac-systems.net/doc/3.0/zephyr/releases/index.html
.. _zr30gs: https://bridle.tiac-systems.net/doc/3.0/zephyr/getting_started/index.html
.. _zr30lpy: https://bridle.tiac-systems.net/doc/3.0/zephyr/getting_started/installation_linux.html#python
.. _zr30lcm: https://bridle.tiac-systems.net/doc/3.0/zephyr/getting_started/installation_linux.html#cmake
.. _zr30ldtc: https://bridle.tiac-systems.net/doc/3.0/zephyr/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr30lzrsdk: https://bridle.tiac-systems.net/doc/3.0/zephyr/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.1
.. _zr31: https://bridle.tiac-systems.net/doc/3.1/zephyr/index.html
.. _zr310: https://bridle.tiac-systems.net/doc/3.1.0/zephyr/index.html
.. _zr31rn: https://bridle.tiac-systems.net/doc/3.1/zephyr/releases/index.html
.. _zr31gs: https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/getting_started/index.html
.. _zr31lpy: https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/getting_started/installation_linux.html#python
.. _zr31lcm: https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr31ldtc: https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr31lzrsdk: https://bridle.tiac-systems.net/doc/3.1/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.2
.. _zr32: https://bridle.tiac-systems.net/doc/3.2/zephyr/index.html
.. _zr320: https://bridle.tiac-systems.net/doc/3.2.0/zephyr/index.html
.. _zr32rn: https://bridle.tiac-systems.net/doc/3.2/zephyr/releases/index.html
.. _zr32gs: https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/getting_started/index.html
.. _zr32lpy: https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/getting_started/installation_linux.html#python
.. _zr32lcm: https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr32ldtc: https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr32lzrsdk: https://bridle.tiac-systems.net/doc/3.2/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.3
.. _zr33: https://bridle.tiac-systems.net/doc/3.3/zephyr/index.html
.. _zr330: https://bridle.tiac-systems.net/doc/3.3.0/zephyr/index.html
.. _zr331: https://bridle.tiac-systems.net/doc/3.3.1/zephyr/index.html
.. _zr33rn: https://bridle.tiac-systems.net/doc/3.3/zephyr/releases/index.html
.. _zr33gs: https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/getting_started/index.html
.. _zr33lpy: https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/getting_started/installation_linux.html#python
.. _zr33lcm: https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr33ldtc: https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr33lzrsdk: https://bridle.tiac-systems.net/doc/3.3/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.4
.. _zr34: https://bridle.tiac-systems.net/doc/3.4/zephyr/index.html
.. _zr340: https://bridle.tiac-systems.net/doc/3.4.0/zephyr/index.html
.. _zr341: https://bridle.tiac-systems.net/doc/3.4.1/zephyr/index.html
.. _zr34rn: https://bridle.tiac-systems.net/doc/3.4/zephyr/releases/index.html
.. _zr34gs: https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/getting_started/index.html
.. _zr34lpy: https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/getting_started/installation_linux.html#python
.. _zr34lcm: https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr34ldtc: https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr34lzrsdk: https://bridle.tiac-systems.net/doc/3.4/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.5
.. _zr35: https://bridle.tiac-systems.net/doc/3.5/zephyr/index.html
.. _zr350: https://bridle.tiac-systems.net/doc/3.5.0/zephyr/index.html
.. _zr351: https://bridle.tiac-systems.net/doc/3.5.1/zephyr/index.html
.. _zr35rn: https://bridle.tiac-systems.net/doc/3.5/zephyr/releases/index.html
.. _zr35gs: https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/getting_started/index.html
.. _zr35lpy: https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/getting_started/installation_linux.html#python
.. _zr35lcm: https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr35ldtc: https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr35lzrsdk: https://bridle.tiac-systems.net/doc/3.5/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.6
.. _zr36: https://bridle.tiac-systems.net/doc/3.6/zephyr/index.html
.. _zr360: https://bridle.tiac-systems.net/doc/3.6.0/zephyr/index.html
.. _zr361: https://bridle.tiac-systems.net/doc/3.6.1/zephyr/index.html
.. _zr36rn: https://bridle.tiac-systems.net/doc/3.6/zephyr/releases/index.html
.. _zr36gs: https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/getting_started/index.html
.. _zr36lpy: https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/getting_started/installation_linux.html#python
.. _zr36lcm: https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr36ldtc: https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr36lzrsdk: https://bridle.tiac-systems.net/doc/3.6/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v3.7
.. _zr37: https://bridle.tiac-systems.net/doc/3.7/zephyr/index.html
.. _zr370: https://bridle.tiac-systems.net/doc/3.7.0/zephyr/index.html
.. _zr371: https://bridle.tiac-systems.net/doc/3.7.1/zephyr/index.html
.. _zr37rn: https://bridle.tiac-systems.net/doc/3.7/zephyr/releases/index.html
.. _zr37gs: https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/getting_started/index.html
.. _zr37lpy: https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/getting_started/installation_linux.html#python
.. _zr37lcm: https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr37ldtc: https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr37lzrsdk: https://bridle.tiac-systems.net/doc/3.7/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v4.0
.. _zr40: https://bridle.tiac-systems.net/doc/4.0/zephyr/index.html
.. _zr400: https://bridle.tiac-systems.net/doc/4.0.0/zephyr/index.html
.. _zr40rn: https://bridle.tiac-systems.net/doc/4.0/zephyr/releases/index.html
.. _zr40gs: https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/getting_started/index.html
.. _zr40lpy: https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/getting_started/installation_linux.html#python
.. _zr40lcm: https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr40ldtc: https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr40lzrsdk: https://bridle.tiac-systems.net/doc/4.0/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v4.1
.. _zr41: https://bridle.tiac-systems.net/doc/4.1/zephyr/index.html
.. _zr410: https://bridle.tiac-systems.net/doc/4.1.0/zephyr/index.html
.. _zr41rn: https://bridle.tiac-systems.net/doc/4.1/zephyr/releases/index.html
.. _zr41gs: https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/getting_started/index.html
.. _zr41lpy: https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/getting_started/installation_linux.html#python
.. _zr41lcm: https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr41ldtc: https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr41lzrsdk: https://bridle.tiac-systems.net/doc/4.1/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v4.2
.. _zr42: https://bridle.tiac-systems.net/doc/4.2/zephyr/index.html
.. _zr420: https://bridle.tiac-systems.net/doc/4.2.0/zephyr/index.html
.. _zr42rn: https://bridle.tiac-systems.net/doc/4.2/zephyr/releases/index.html
.. _zr42gs: https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/getting_started/index.html
.. _zr42lpy: https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/getting_started/installation_linux.html#python
.. _zr42lcm: https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr42ldtc: https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr42lzrsdk: https://bridle.tiac-systems.net/doc/4.2/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk
.. Zephyr v4.3
.. _zr43: https://bridle.tiac-systems.net/doc/4.3/zephyr/index.html
.. _zr430: https://bridle.tiac-systems.net/doc/4.3.0/zephyr/index.html
.. _zr43rn: https://bridle.tiac-systems.net/doc/4.3/zephyr/releases/index.html
.. _zr43gs: https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/getting_started/index.html
.. _zr43lpy: https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/getting_started/installation_linux.html#python
.. _zr43lcm: https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/getting_started/installation_linux.html#cmake
.. _zr43ldtc: https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/getting_started/installation_linux.html#dtc-device-tree-compiler
.. _zr43lzrsdk: https://bridle.tiac-systems.net/doc/4.3/zephyr/develop/getting_started/installation_linux.html#install-the-zephyr-software-development-kit-sdk

.. _`Zephyr SDK`: https://github.com/zephyrproject-rtos/sdk-ng?tab=readme-ov-file
.. _zrsdk0100: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.10.0
.. _zrsdk0101: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.10.1
.. _zrsdk0102: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.10.2
.. _zrsdk0103: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.10.3
.. _zrsdk0110: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.11.0
.. _zrsdk0111: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.11.1
.. _zrsdk0112: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.11.2
.. _zrsdk0113: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.11.3
.. _zrsdk0114: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.11.4
.. _zrsdk0120: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.12.0
.. _zrsdk0121: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.12.1
.. _zrsdk0122: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.12.2
.. _zrsdk0123: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.12.3
.. _zrsdk0124: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.12.4
.. _zrsdk0130: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.13.0
.. _zrsdk0131: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.13.1
.. _zrsdk0132: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.13.2
.. _zrsdk0140: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.14.0
.. _zrsdk0141: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.14.1
.. _zrsdk0142: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.14.2
.. _zrsdk0150: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.15.0
.. _zrsdk0151: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.15.1
.. _zrsdk0152: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.15.2
.. _zrsdk0160: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.0
.. _zrsdk0161: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.1
.. _zrsdk0162: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.2
.. _zrsdk0163: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.3
.. _zrsdk0164: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.4
.. _zrsdk0165: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.5
.. _zrsdk0166: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.6
.. _zrsdk0168: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.8
.. _zrsdk0169: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.9
.. _zrsdk0170: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.0
.. _zrsdk0171: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.1
.. _zrsdk0172: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.2
.. _zrsdk0173: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.3
.. _zrsdk0174: https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.4

.. _CANnectivity: https://cannectivity.org/
.. CANnectivity v1.3
.. _cannectivity13gs: https://bridle.tiac-systems.net/doc/4.3/cannectivity/getting_started.html

.. ........................................................................................

.. header::

   .. image:: images/bridle_text.svg
      :align: right
      :height: 70px

   Part of *Quality Assurance* (**QA**) for the *Maintenance* (**MA**) of *Bridle* (**BR**).

.. footer::

   .. raw:: html

      <em>

   This document was generated on |date| at |time|.

   .. raw:: html

      </em>

   .. PLEASE LEAVE DISABLED: .. target-notes::

.. ........................................................................................

.. sectnum::
   :prefix: [BRQA-MA-
   :suffix: ]
   :depth: 2

.. |date| date::
.. |time| date:: %H:%M (server location, mostly PT/PDT)

.. |nbsp| unicode:: U+000A0 .. nob-space / non-breaking space
   :trim:

.. ........................................................................................

.. Local variables:
   coding: utf-8
   mode: text
   mode: rst
   End:
   vim: fileencoding=utf-8 filetype=rst number :
