# 🎨 UX Flow & Interface Guidelines - FlowListener

## Estilo Visual
* **Design System:** Nativo macOS (Human Interface Guidelines).
* **Vibe:** Clean, utilitário, "Glassmorphism" sutil onde apropriado.
* **Cores:** Neutras, com acentos em cores de sistema (Azul/Laranja) para indicar gravação ativa.

## Fluxos de Tela

### 1. Welcome View (Primeira Execução)
* **Layout:** Wizard simples (Passo a passo ou Form único).
* **Elementos:** Campos de texto para APIs, Botão de "Escolher Pasta", Botão "Começar".
* **Validação:** Verificar se as chaves não estão vazias.

### 2. Main Window (Dashboard) - Estado Idle
* **Top Bar:** Seletor de "Contexto/Modo" (Menu Picker). Ícone de Engrenagem (Settings).
* **Center:** Placeholder visual "Pronto para ouvir".
* **Bottom:** Botão circular grande "GRAVAR" (Vermelho/Cinza). Checkbox "Co-piloto".

### 3. Main Window - Estado Gravando
* **Visualizer:**
    * Top half: Onda sonora do Sistema (Cor: Azul System).
    * Bottom half: Onda sonora do Microfone (Cor: Laranja System).
    * Animação fluida baseada na amplitude do áudio.
* **Timer:** Contador de tempo decorrido.
* **Ações:** Botão Pause (Amarelo), Botão Stop (Quadrado).

### 4. Result Window (Sheet ou Nova Janela)
* Disparado automaticamente após "Stop" e processamento.
* **Layout:** HSplitView.
    * **Left Pane (Transcrição):** ScrollView com texto diarizado (Ex: [00:10] Você: Olá...).
    * **Right Pane (AI Output):** Markdown renderizado com o resultado da estruturação.
* **Toolbar:** Botões "Copy Raw", "Copy AI", "Open in Finder".