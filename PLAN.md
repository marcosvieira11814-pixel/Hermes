# 📅 Plano de Execução (Master Plan)

## FASE 1: Setup & Skeleton (ATUAL)
- [ ] Inicializar projeto Xcode (macOS App, SwiftUI).
- [ ] Configurar Arquitetura MVVM básica.
- [ ] Criar Modelos de Dados (Settings, RecordingState).
- [ ] Implementar Serviço de Persistência de Chaves (KeychainHelper).
- [ ] Criar Tela de Onboarding (Salvar chaves e path).

## FASE 2: Audio Engine (Core)
- [ ] Implementar permissões de Microfone e Gravação de Tela (macOS).
- [ ] Criar `AudioManager` usando AVFoundation (Mic).
- [ ] Integrar `ScreenCaptureKit` para áudio do sistema.
- [ ] Criar Visualizer (Waveform View) conectado aos buffers de áudio.

## FASE 3: Deepgram Integration
- [ ] Criar `DeepgramService`.
- [ ] Implementar lógica de Streaming (WebSocket) ou Upload (REST) - *Decidir por REST para MVP*.
- [ ] Tratar resposta JSON e converter para Structs Swift.

## FASE 4: Intelligence & Output
- [ ] Criar `OpenAIService`.
- [ ] Implementar lógica de Prompts Dinâmicos (Context Modes).
- [ ] Criar `FileManagerService` para salvar .txt locais.
- [ ] Implementar janela de Resultados (SplitView).

## FASE 5: Polimento & Limpeza
- [ ] Implementar Auto-purge (Deletar arquivos velhos).
- [ ] Refinar UI/UX (Animações, transições).
- [ ] Testes finais.