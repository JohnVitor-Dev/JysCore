# chime-custom-kernel

Build automatizado via GitHub Actions para kernel customizado **Linux 4.19** da plataforma Xiaomi **chime** (POCO M3 `citrus` / Redmi 9T `lime`, Qualcomm SM6115 / Bengal), voltado para **LineageOS 20 (Android 13)**.

## O que este build inclui

- **Base do kernel:** [`Joe7500/valeryn_xiaomi_sm6115`](https://github.com/Joe7500/valeryn_xiaomi_sm6115) (branch `android13`)
- **Root em nível de kernel:** [`KernelSU-Next`](https://github.com/KernelSU-Next/KernelSU-Next) (branch `legacy`, compatível com kernels 4.19 non-GKI via `KPROBES`)
- **Compilador oficial:** Google AOSP Clang 17.0.4 (`clang-r498229b`, baixado direto de `android.googlesource.com`)
- **Empacotamento:** [`osm0sis/AnyKernel3`](https://github.com/osm0sis/AnyKernel3) oficial (`.zip` instalável via OrangeFox/TWRP)

## Patches aplicados (`patches/`)

Todos os arquivos `.patch` em `patches/` são aplicados automaticamente em ordem alfabética durante o build:

1. **`0001-clk-qcom-gcc-bengal-bypass-gpll9-for-camera-mclk.patch`**
   - **Problema diagnosticado:** falha de travamento (*lock timeout*) da PLL interna `gpll9` no SoC (`gpll9: failed to enable!` em `wait_for_pll`), impedindo o fornecimento de `MCLK` (24 MHz) para os sensores de câmera (`GetPhysicalCameraNum = [0]`).
   - **Solução aplicada em `drivers/clk/qcom/gcc-bengal.c`:**
     - Redireciona `ftbl_gcc_camss_mclk0_clk_src` (usada por `mclk0`–`mclk3`) de `P_GPLL9_OUT_MAIN` para `P_GPLL0_OUT_EARLY` (600 MHz → `24 MHz` exatos com `hid=5, m=1, n=5` e `64 MHz` exatos com `hid=1, m=8, n=75`).
     - Remove `CLK_SET_RATE_PARENT` de `gcc_camss_mclk0..3_clk_src` para que os clocks de câmera nunca tentem alterar a taxa da `gpll0` compartilhada.
     - Remove a entrada de `576 MHz` (`P_GPLL9_OUT_MAIN`) de `gcc_camss_ope_clk_src`, limitando `VDD_HIGH` a `465 MHz` via `P_GPLL8_OUT_MAIN`.

## Como compilar no GitHub Actions

1. Acesse a aba **Actions** deste repositório no GitHub.
2. Selecione o workflow **Build Custom Kernel (chime)**.
3. Clique em **Run workflow** (você pode escolher se quer incluir o KernelSU-Next e/ou os patches).
4. Ao terminar (~10–15 minutos), baixe o arquivo `.zip` em **Artifacts**.

## Como instalar no aparelho (OrangeFox Recovery)

1. Faça backup da partição **Boot** (e **DTBO**) no OrangeFox antes de instalar.
2. Instale o `.zip` gerado pelo GitHub Actions no OrangeFox.
3. Reinicie para o sistema e instale o **KernelSU Next Manager** para gerenciar o root.
