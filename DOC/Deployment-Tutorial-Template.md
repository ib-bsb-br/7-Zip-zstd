[[
  <purpose>
    Provide a complete, step-by-step deployment tutorial for the 7-Zip-zstd
    software suite on the VPC-3588 (Rockchip RK3588) ARM64 target running
    Debian GNU/Linux 11.11. The guide must cover every feature in the source
    repository and listed release assets, rely on native Debian tooling, and
    avoid containerized approaches.
  </purpose>

  <context>
    <environment>
      <platform>
        <target_device>VPC-3588 / Rockchip RK3588 board</target_device>
        <architecture>ARM64 (aarch64)</architecture>
        <operating_system>Debian GNU/Linux 11.11 (bullseye)</operating_system>
        <kernel>Linux 5.10.198</kernel>
        <memory>~32 GB LPDDR4</memory>
        <storage>eMMC with SATA/PCIe expansion</storage>
      </platform>
      <graphics_and_compute>
        <gpu>ARM Mali-G610 MC4</gpu>
        <api_support>OpenCL 3.0, OpenGL ES 3.2, Vulkan 1.2.162</api_support>
      </graphics_and_compute>
      <networking>
        <ethernet>Gigabit Ethernet</ethernet>
        <wifi>Wi-Fi 6</wifi>
      </networking>
    </environment>

    <constraints>
      <constraint>Deployment must run directly on the host OS; no containers or
        virtual machines are allowed.</constraint>
      <constraint>Prefer APT packages, systemd services, and direct compilation
        compatible with Debian Bullseye.</constraint>
      <constraint>Every dependency must be verified for ARM64 support or built
        from source when missing.</constraint>
      <constraint>Sections must be ordered from easiest to hardest deployment
        tasks.</constraint>
      <constraint>Every feature in the source and release assets must be
        implemented or explicitly excluded with reasons.</constraint>
    </constraints>

    <input_handling>
      Attachment files are treated as additional text sources; no attachments
      were provided for this request.
    </input_handling>
  </context>

  <variables>
    <variable name="[[deployment_goal]]" required="true">
      <description>Deploy 7-Zip-zstd on RK3588 ARM64 Debian 11.11 with all
        codec, hash, and archive features available from the source.</description>
    </variable>
    <variable name="[[source_repo]]" required="true">
      <description>https://github.com/ib-bsb-br/7-Zip-zstd</description>
    </variable>
    <variable name="[[release_assets]]" required="false">
      <description>linux-clang-arm64.zip; Sfx-Setup-arm64-ndm.7z;
        Sfx-Setup-arm64.7z; TotalCmd.7z</description>
    </variable>
    <variable name="[[device_constraints]]" required="true">
      <description>Debian GNU/Linux 11.11, kernel 5.10.198, ARM64 (aarch64),
        eMMC + SATA/PCIe storage, no containers.</description>
    </variable>
    <variable name="[[component_name]]" required="false">
      <description>CLI tools (7z, 7zz, 7za, 7zr), codecs (zstd, brotli, lz4,
        lz5, lizard, flzma2), hashers, SFX modules, GUI integration.</description>
    </variable>
  </variables>

  <instructions>
    <instruction>1. Restate the goal: deploy 7-Zip-zstd on the RK3588 ARM64
      Debian target with full codec and archive capability coverage.</instruction>

    <instruction>2. Summarize the target environment as key-value facts drawn
      from the platform description above (architecture, OS, kernel, memory,
      storage, graphics, networking).</instruction>

    <instruction>3. Inventory software components and features:
      - CLI binaries: 7z, 7zz, 7za, 7zr (including plugin-capable vs. standalone
        differences).
      - Codecs: Zstandard, Brotli, LZ4, LZ5, Lizard, Fast LZMA2.
      - Archive and container handling, including ZIP with Zstandard and
        container formats as documented.
      - Hashers: CRC32/64, MD2/MD4/MD5, SHA1/SHA2/SHA3, XXH32/XXH64, BLAKE2sp,
        BLAKE3.
      - Additional handlers: lzip decompression and squashfs handling.
      - Release assets and optional modules (SFX installers and Total Commander
        assets), noting platform compatibility.</instruction>

    <instruction>4. Plan and present deployment sections in order of
      implementation difficulty, with each section providing:
      - Included Features
      - Excluded/Deferred Features
      - Implementation Plan (numbered steps)
      - Capability Mapping
      - ASCII Pipeline Diagram</instruction>

    <instruction>5. Confirm ARM64 compatibility for toolchains and assembly
      paths: GNU assembler for ARM64 is supported by GCC/Clang, and the
      repository documents ARM64-specific build targets (cmpl_gcc_arm64.mak).</instruction>

    <instruction>6. Tie build steps to Debian Bullseye constraints and avoid
      containerized tooling. Use make + gcc/clang as described in the
      repository build guidance.</instruction>

    <instruction>7. Record conflicts and exclusions (e.g., Windows GUI,
      Explorer integration, and Windows-only plugins) in the relevant section
      or in an OBSERVATIONS note.</instruction>

    <instruction>8. Provide verification steps after each deployment section.
      Ensure the guide is self-contained and suitable for first-time operators.</instruction>
  </instructions>

  <output_format_specification>
    <format>Markdown</format>
    <requirements>
      <requirement>Use headings, numbered steps, and code blocks for commands.</requirement>
      <requirement>Provide a clear mapping from features to deployment actions.</requirement>
      <requirement>List exclusions with concise, evidence-based reasoning.</requirement>
      <requirement>Include ASCII pipeline diagrams per section.</requirement>
    </requirements>
  </output_format_specification>

  <examples>
    <example>
      <input_data>
        <deployment_goal>Deploy core CLI compression tools on RK3588.</deployment_goal>
        <source_repo>https://github.com/ib-bsb-br/7-Zip-zstd</source_repo>
        <release_assets>linux-clang-arm64.zip</release_assets>
      </input_data>
      <output>
        Section 1 (Easy): Command-line tools
        Included Features:
        - 7z, 7za, and supporting CLI utilities

        Implementation Plan:
        1) Install build essentials via apt on Debian Bullseye.
        2) Compile CLI targets for ARM64.
        3) Install binaries into /usr/local/bin and verify with --help.
      </output>
    </example>

    <example>
      <input_data>
        <deployment_goal>Enable ARM64 self-extracting archives without
          containers.</deployment_goal>
        <release_assets>Sfx-Setup-arm64-ndm.7z, Sfx-Setup-arm64.7z</release_assets>
      </input_data>
      <output>
        Capability Mapping:
        - Feature: Self-extracting archives -> Use ARM64 SFX modules.
        - Feature: Installer packaging -> Scripted bundling and post-install
          verification.
      </output>
    </example>
  </examples>

  <self_check>
    <checklist>
      <item>Did I cover every feature in the source and release assets?</item>
      <item>Are sections ordered from easiest to hardest?</item>
      <item>Is ARM64 compatibility addressed for each dependency?</item>
      <item>Are exclusions justified by device constraints?</item>
      <item>Do sections include capability mapping and a pipeline diagram?</item>
    </checklist>
  </self_check>

  <evaluation_notes>
    <test_cases>
      <case>CLI build and verification on Debian Bullseye ARM64.</case>
      <case>ARM64 SFX module usage without containerization.</case>
      <case>Optional GUI integration on X11 displays, if present.</case>
      <case>Installation to eMMC filesystem with verification steps.</case>
    </test_cases>
    <success_definition>The tutorial enables reproducible deployment on the
      RK3588 target and accounts for every feature.</success_definition>
  </evaluation_notes>

  <documentation>
    <usage>
      # Deployment Tutorial: 7-Zip-zstd on VPC-3588 (RK3588)

      ## Environment Overview
      - Architecture: ARM64 (aarch64)
      - OS: Debian GNU/Linux 11.11 (bullseye)
      - Kernel: Linux 5.10.198
      - Memory: ~32 GB LPDDR4
      - Storage: eMMC with SATA/PCIe expansion
      - GPU: ARM Mali-G610 MC4 with OpenCL 3.0, OpenGL ES 3.2, Vulkan 1.2.162
      - Networking: Gigabit Ethernet, Wi-Fi 6

      ## Software Components Overview
      - CLI binaries:
        - 7z (plugin-capable, loads modules via 7z.so)
        - 7zz (standalone binary without external plugins)
        - 7za (standalone with fewer formats)
        - 7zr (minimal standalone focused on 7z)
      - Codecs and formats:
        - Zstandard, Brotli, LZ4, LZ5, Lizard, Fast LZMA2
        - ZIP with Zstandard compression; Zstandard, LZ4, LZ5, Lizard, Brotli
          file formats
      - Hashers: CRC32/64, MD2/MD4/MD5, SHA1/SHA2/SHA3, XXH32/XXH64, BLAKE2sp,
        BLAKE3
      - Additional handlers: lzip decompression, squashfs with LZ4/Zstandard
      - Release assets: linux-clang-arm64.zip; Sfx-Setup-arm64-ndm.7z;
        Sfx-Setup-arm64.7z; TotalCmd.7z

      ## Section Planning (Ordered by Ease)
      1) Section 1 (Easy): Deploy prebuilt ARM64 CLI binaries (if compatible)
      2) Section 2 (Moderate): Build CLI tools from source with GCC/Clang
      3) Section 3 (Advanced): Enable and validate extra codecs, hashers, and
         archive handlers
      4) Section 4 (Hard/Constrained): Handle SFX/TotalCmd assets and Windows-
         specific GUI integration (mostly excluded on Debian)

      ---

      ## Section 1 (Easy): Deploy Prebuilt ARM64 CLI Binaries
      **Included Features**
      - CLI tools (7z/7zz/7za/7zr) if linux-clang-arm64.zip provides them.

      **Excluded/Deferred Features**
      - GUI/Explorer integration (Windows-only).
      - SFX/TotalCmd assets pending platform compatibility review.

      **Implementation Plan**
      1) Fetch linux-clang-arm64.zip from the release assets list.
      2) Extract to a staging directory (e.g., /opt/7zip-zstd).
      3) Install binaries to /usr/local/bin and libraries to /usr/local/lib.
      4) Verify with `7z --help` and `7z i` to ensure codecs are present.

      **Capability Mapping**
      - CLI archive management -> Use 7z/7zz binaries.
      - Standalone fallback -> Use 7za/7zr when plugin loading is unavailable.

      **Pipeline Diagram**
      [Release Asset ZIP] -> [Extract] -> [Install Binaries] -> [CLI Usage]

      ---

      ## Section 2 (Moderate): Build from Source on ARM64
      **Included Features**
      - Full CLI toolchain built natively for ARM64.
      - Optional assembler-optimized build for ARM64.

      **Excluded/Deferred Features**
      - Windows GUI/Explorer integration (not available on Debian).

      **Implementation Plan**
      1) Install build tools: `build-essential`, `gcc`, `clang`, `make`.
      2) Change directory to `CPP/7zip/Bundles/Alone2`.
      3) Build with GCC (default makefile.gcc):
         - `make -j -f makefile.gcc`
      4) Build with ARM64 assembler optimizations:
         - `make -j -f ../../cmpl_gcc_arm64.mak`
      5) (Optional) Build without assembler or with clang:
         - `make -j -f ../../cmpl_gcc.mak`
         - `make -j -f ../../cmpl_clang.mak`
      6) Install resulting binaries into /usr/local/bin.

      **Capability Mapping**
      - ARM64 optimized binaries -> cmpl_gcc_arm64.mak target.
      - Standalone CLI tools -> Alone2 bundle builds.
      - Build without assembler -> cmpl_gcc.mak or cmpl_clang.mak.

      **Pipeline Diagram**
      [Source Tree] -> [makefile.gcc / cmpl_gcc_arm64.mak] -> [Binaries] ->
      [/usr/local/bin]

      ---

      ## Section 3 (Advanced): Codec, Hash, and Handler Validation
      **Included Features**
      - Codecs: Zstandard, Brotli, LZ4, LZ5, Lizard, Fast LZMA2.
      - Hashers: CRC32/64, MD2/MD4/MD5, SHA1/SHA2/SHA3, XXH32/XXH64, BLAKE2sp,
        BLAKE3.
      - Handlers: lzip decompression; squashfs with LZ4/Zstandard.

      **Excluded/Deferred Features**
      - None in CLI scope, assuming codecs are compiled in.

      **Implementation Plan**
      1) Run `7z i` to confirm codecs and hashers are listed.
      2) Validate Zstandard compression levels:
         - `7z a archive.7z -m0=zstd -mx0` (fastest)
         - `7z a archive.7z -m0=zstd -mx22` (ultra)
      3) Validate LZ4 and LZ5 modes:
         - `7z a archive.7z -m0=lz4 -mx12`
         - `7z a archive.7z -m0=lz5 -mx16`
      4) Validate Fast LZMA2:
         - `7z a archive.7z -m0=flzma2 -mx9`
      5) Validate lzip and zstd tar handlers:
         - `7z x -so test.tar.zst | 7z l -si -ttar`
         - `7z x -so test.tar.lz | 7z l -si -ttar`
      6) Validate hashes via `7z h` on sample files.

      **Capability Mapping**
      - Zstandard, Brotli, LZ4, LZ5, Lizard -> codecs integrated in CLI build.
      - Fast LZMA2 -> codec selection via `-m0=flzma2`.
      - Hashers -> `7z h` for CRC, SHA, BLAKE, XXH.
      - Tar handlers -> streaming list/extract via `-so` / `-si` pipelines.

      **Pipeline Diagram**
      [Input Files] -> [7z CLI] -> [Codec/Hasher/Handler] -> [Archive/Hash]

      ---

      ## Section 4 (Hard/Constrained): Release Assets and GUI Components
      **Included Features**
      - Documentation of non-Linux assets and how they map (or do not map) to
        Debian ARM64 deployment.

      **Excluded/Deferred Features**
      - Windows GUI and Explorer context menu integration.
      - Windows-only codec plugin installations.
      - Total Commander integration assets.

      **Implementation Plan**
      1) Review Sfx-Setup-arm64*.7z assets:
         - These are provided as release assets; validate file formats and
           whether they are Linux-native binaries before use.
      2) Review TotalCmd.7z:
         - Treat as Windows integration content unless verified otherwise.
      3) Record exclusions for GUI and Explorer integration, which are Windows
         features described in the repository documentation.

      **Capability Mapping**
      - SFX modules -> Only usable if Linux-native ARM64 binaries are included.
      - GUI/Explorer integration -> Excluded on Debian (Windows-only shell).
      - Total Commander plugin -> Excluded on Debian (Windows-only integration).

      **Pipeline Diagram**
      [Release Assets] -> [Platform Check] -> [Include or Exclude] -> [Deploy]

      ---

      ## OBSERVATIONS
      - The repository documents Windows GUI and Explorer integration features
        that are not available on Debian; these are excluded for the RK3588
        deployment and must be handled by CLI workflows instead.
    </usage>
    <known_limitations>
      <limitation>Some release assets may target other platforms; document any
        non-executable artifacts on Debian.</limitation>
      <limitation>Hardware acceleration paths may require vendor drivers;
        document prerequisites when referenced.</limitation>
    </known_limitations>
  </documentation>
]]
