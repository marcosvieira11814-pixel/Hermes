# 📋 PRD - FlowListener (Product Requirements Document)

## 1. Visão Geral
Aplicação nativa para macOS (Swift) projetada para capturar, transcrever e estruturar áudio de reuniões e pensamentos em voz alta.
**Core Value:** Transformar áudio em ativos de texto utilizáveis (resumos, tickets, prompts) através de IA, priorizando privacidade (armazenamento local) e BYOK (Bring Your Own Key).

## 2. Stack Tecnológica
* **Linguagem:** Swift 6.0+
* **Interface:** SwiftUI (macOS 14.0+ target)
* **Audio Engine:** AVFoundation (Mic) + ScreenCaptureKit (System Audio)
* **AI Services:** Deepgram API (Transcrição/Diarização) + OpenAI API (Estruturação)
* **Persistência:** FileManager (Arquivos .txt locais)

## 3. Funcionalidades Principais

### A. Onboarding & Configuração
* Tela inicial obrigatória para input de:
    * Nome do Usuário (User Speaker Label)
    * Deepgram API Key
    * OpenAI API Key
    * Diretório de salvamento (Sandbox access request)

### B. Interface Principal (Dashboard)
* **Audio Visualizer:** Duas ondas sonoras distintas (Mic Input vs System Output).
* **Context Selector:** Dropdown para escolher o "Modo" (System Prompt da LLM).
    * Ex: Reunião Geral, Brainstorm, Jira Ticket, Free Thought.
* **Controles:** Gravar, Pausar, Parar.
* **Modo Co-piloto:** Checkbox "Estou acompanhado?" (Altera lógica de diarização do Mic).

### C. Pipeline de Processamento
1. **Input:** Captura de áudio híbrida.
2. **STT (Speech-to-Text):** Envio para Deepgram.
3. **LLM Processing:** Transcrição + Prompt do Modo -> OpenAI GPT-4o-mini (ou config do user).
4. **Output:** Geração de arquivo local + Exibição na UI.

### D. Pós-Evento (Review)
* Janela SplitView: Texto Bruto (Esquerda) | Texto Processado/Resumo (Direita).
* Ações: Copiar, Salvar, Descartar.

## 4. Requisitos Não-Funcionais
* **Privacidade:** Nenhuma telemetria. Chaves salvas no Keychain.
* **Limpeza:** Auto-purge de arquivos antigos (>60 dias, configurável).
* **Performance:** Baixo uso de CPU em idle.