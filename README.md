# 📖 README.md completo — HykeKernel A21s

Aqui está o README atualizado com **todas as alterações e estado do projeto**. Basta copiar o conteúdo abaixo, salvar como `README.md` no repositório e enviar:

---

```markdown
# 🚀 HykeKernel A21s
### Kernel Linux 5.10 para Samsung Galaxy A21s (Exynos 850)

> **Status:** ⚠️ Em desenvolvimento — Não testado em hardware ainda
> **Versão base:** Linux 5.10.x / Android Common Kernel
> **Alvo:** Samsung Galaxy A21s (SM-A217F/M) — Exynos 850 (S5E3830)
> **Base original:** Kernel A12s do Rissu — rebaseado e adaptado para A21s

---

## 📋 Sobre este repositório

Este é um kernel customizado para o Samsung Galaxy A21s, construído sobre a base do kernel do A12s do Rissu. O trabalho inclui remoção de componentes específicos do A12s/M12s, port de drivers e configurações do A21s, e integração de firmwares próprios do dispositivo.

---

## ✅ O que já foi feito

### 🧹 Limpeza e Estrutura
- ✅ Remoção de Device Trees específicos do A12s e M12s
- ✅ Remoção de firmwares de touchscreen/painel do A12s
- ✅ Atualização de `arch/arm64/boot/dts/Makefile` — removidas referências a arquivos do A12s/M12s
- ✅ Remoção de configurações de compilação do A12s
- ✅ Renomeação e reorganização da identidade do projeto para HykeKernel-A21s-5.10

### 📥 Integração de arquivos do A21s
- ✅ Device Trees do A21s adicionados (`a21s_eur_open_w00_r00` até `r06`)
- ✅ Firmware de touchscreen Novatek NT36675 (A21s) configurado
- ✅ Firmware do SensorHub (`shub_nacho_a21s.bin`) — regra de conversão `.ihex` → `.bin` implementada
- ✅ Painéis de exibição do A21s adicionados e compilando
- ✅ Sensores de câmera habilitados no defconfig: **S5KGM2, HI1336, GC02M1, 4HA, SR846**
- ✅ PMIC **S2MPB03** — reguladores e DTS corretos
- ✅ ACPM, GPU Mali-G52 e controladores de performance já presentes e habilitados

---

## 🔧 Em desenvolvimento / Pendente

| Item | Descrição | Status |
|---|---|---|
| 📝 Registrar SensorHub no `firmware/Makefile` | Garantir que `shub_nacho_a21s.bin` seja incorporado à imagem final | ⏳ Pendente |
| 🔄 Migração propriedades `ssp-*` no DTS | Revisar e alinhar nomes de propriedades do SensorHub entre DTS e driver 5.10 — NÃO copiar DTS do Atlas inteiro | ⏳ Pendente |
| ⚠️ Validação completa em hardware | Primeiros testes de inicialização e funcionalidade | ⏳ Pendente |
| 🔄 Ajustes finais no Device Tree | Revisão final de pinos, reguladores e calibração | ⏳ Pendente |
| 💤 Suspensão/Resumo | Teste e ajuste de suspensão do sistema | ⏳ Pendente |

---

## 📁 Estrutura principal

```
arch/arm64/boot/dts/samsung/a21s/   # Device Trees do A21s
drivers/input/touchscreen/novatek/nt36525/  # Touchscreen NT36675
drivers/video/fbdev/exynos/panel/   # Painéis de exibição
firmware/tsp_novatek/               # Firmware touch A21s
firmware/sensorhub/                 # Firmware SensorHub A21s
arch/arm64/configs/                 # Defconfig: exynos850-a217x_defconfig
```

---

## 🛠️ Como compilar

```bash
# Configurar
make ARCH=arm64 exynos850-a217x_defconfig

# Compilar
make ARCH=arm64 -j$(nproc)
```

---

## 🙏 Créditos e agradecimentos

- **Rissu** — Base original do kernel Exynos 850 (A12s)
- **Comunidade samsungexynos850** — Kernel Atlas para A21s (referência de hardware e sensores)
- **Samsung** — Código fonte oficial do kernel
- **Comunidade Linux** — Base do kernel 5.10

---

## ⚠️ Aviso de responsabilidade

> Este kernel está em fase de desenvolvimento. É fornecido "como está", sem garantias de qualquer tipo. Usar por sua conta e risco. Sempre faça backup completo antes de instalar versões de desenvolvimento em seu dispositivo.

---

**© 2026 SaneHyuke / HykeKernel** — Disponível sob a licença do Linux Kernel (GPL-2.0)
```
