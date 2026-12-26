# JysCore

**JysCore** é um projeto de compilação automatizada de kernel customizado para smartphones Xiaomi da família **chime** (como o POCO M3 e o Redmi 9T) rodando **Android 13 / LineageOS 20**.

## Por que este projeto foi criado?

O objetivo principal do JysCore é fornecer um kernel limpo, auditável e fácil de compilar na nuvem (via GitHub Actions), já trazendo:

- **Acesso Root moderno (KernelSU-Next):** como o kernel original desses aparelhos (Linux 4.19) não é suportado oficialmente pelas versões mais recentes do KernelSU padrão, o JysCore integra automaticamente o **KernelSU-Next (versão legacy)** direto no código-fonte.
- **Correções e ajustes personalizados:** permite aplicar facilmente correções próprias (na pasta `patches/`) sem depender de arquivos prontos de terceiros.

## O que ele inclui atualmente

- **Base do kernel:** código-fonte Linux 4.19 para a plataforma Xiaomi `chime` (`Joe7500/valeryn_xiaomi_sm6115`, branch `android13`).
- **Root integrado:** KernelSU-Next (`legacy`), gerenciável pelo app *KernelSU Next Manager*.
- **Otimizações seguras de bateria e rede:** `WQ_POWER_EFFICIENT_DEFAULT` (agrupamento eficiente de tarefas internas sem afetar apps em segundo plano) e **TCP BBR** como controle de congestionamento padrão.
- **Build 100% transparente e com cache (`ccache`):** todas as ferramentas (compilador Clang oficial do Google AOSP, KernelSU-Next e AnyKernel3 oficial) são baixadas diretamente das fontes oficiais durante a compilação.

### Modificações incluídas (`patches/`)

Todos os arquivos `.patch` colocados na pasta `patches/` são aplicados automaticamente na hora da compilação:

1. **Contorno de falha de clock da câmera (`0001-clk-qcom-gcc-bengal-bypass-gpll9-for-camera-mclk.patch`):**
   - Em aparelhos onde o gerador de clock dedicado às câmeras (`gpll9`) apresenta falha de inicialização, as câmeras deixam de ser detectadas pelo sistema.
   - Este ajuste faz o kernel usar outro gerador de clock saudável do próprio processador (`gpll0`) para alimentar as câmeras, evitando a falha sem comprometer o restante do sistema.

## Como compilar

1. Abra a aba **Actions** aqui no GitHub.
2. Selecione **Build JysCore Kernel (chime)** e clique em **Run workflow**.
3. Escolha se deseja incluir o KernelSU-Next e os patches da pasta `patches/`.
4. Quando a compilação terminar (~10–15 minutos), baixe o arquivo `.zip` em **Artifacts**.

## Como instalar

1. Faça um backup da partição **Boot** (e **DTBO**) antes de começar.
2. Instale o arquivo `.zip` gerado pelo GitHub Actions usando um recovery customizado.
3. Reinicie o aparelho e use o app **KernelSU Next Manager** para gerenciar o acesso root.
