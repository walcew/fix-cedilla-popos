# Fix Cedilha no Pop!_OS (Wayland/COSMIC)

Este script corrige o problema da cedilha (ç) em aplicações baseadas em Chromium/Electron (como **VS Code**, **Google Chrome**, **Discord**, etc.) no **Pop!_OS** utilizando **Wayland** (ou ambiente COSMIC).

## 🛑 O Problema

No Wayland, algumas aplicações ignoram as configurações do arquivo `~/.XCompose`, fazendo com que a combinação `' + c` resulte em **ć** (C com acento agudo) em vez de **ç**.

## ✅ A Solução

O script automatiza a configuração do **fcitx5** como método de entrada (Input Method), que intercepta as teclas corretamente antes de chegarem à aplicação, garantindo que o cedilha funcione conforme esperado.

Esta solução foi validada no **Pop!_OS 24.04 LTS**, resolvendo definitivamente o problema de acentuação no ambiente COSMIC/Wayland. Vale notar que o **fcitx5** é um candidato forte para se tornar o padrão em futuras versões do sistema, dada sua melhor compatibilidade com o Wayland moderno.

## 🚀 Como usar

### Opção 1: Execução Remota (Recomendado)

Você pode rodar o script diretamente do terminal sem precisar clonar o repositório:

```bash
bash <(curl -sL https://raw.githubusercontent.com/walcew/fix-cedilla-popos/main/fix-cedilla-popos.sh)
```

### Opção 2: Manualmente

1. Clone este repositório:
   ```bash
   git clone https://github.com/walcew/fix-cedilla-popos.git
   cd fix-cedilla-popos
   ```

2. Dê permissão de execução e rode o script:
   ```bash
   chmod +x fix-cedilla-popos.sh
   ./fix-cedilla-popos.sh
   ```

> **Nota:** Será necessário digitar sua senha de `sudo` para instalar os pacotes necessários e ajustar configurações do sistema.

## 🔄 Como reverter

Caso queira desfazer as alterações realizadas por este script, execute com a flag `--revert`:

**Remotamente:**
```bash
bash <(curl -sL https://raw.githubusercontent.com/walcew/fix-cedilla-popos/main/fix-cedilla-popos.sh) --revert
```

**Localmente:**
```bash
./fix-cedilla-popos.sh --revert
```

Necessário reiniciar o computador após aplicar ou reverter as correções.
