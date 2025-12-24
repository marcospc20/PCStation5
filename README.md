# PCStation 5 (Technical Showcase)

> **Core Stack:** .NET 6+ (WPF) | **Data:** SQLite | **Input:** HidSharp & ViGEmBus
> **Status:** Private Development (Closed Source)

![Banner Principal](Assets/Screenshots/banner.jpg)
*(Coloque uma imagem bem bonita do carrossel aqui e nomeie como banner.jpg)*

## 📖 Visão Geral
O **PCStation 5** é um Shell Replacement para Windows que abstrai a complexidade do sistema operacional para criar uma experiência de console dedicada. Diferente de launchers convencionais, este projeto implementa camadas de **Hardware Abstraction Layer (HAL)** e **Renderização Vetorial em Tempo Real**.

---

## 📸 Galeria do Projeto

### 1. Tela de Login e Gerenciamento de Usuários
Sistema completo com suporte a múltiplos perfis, animações de entrada e segurança.
![Login Screen](Assets/Screenshots/login_screen.jpg)

### 2. Home Screen (Carrossel Dinâmico)
Navegação fluida com recálculo matemático de posicionamento e zoom (1.58x) em tempo real.
![Home Screen](Assets/Screenshots/home_screen.jpg)

### 3. Detalhes do Jogo (Game Hub)
Transição suave entre a visão rápida e a visão detalhada com metadados carregados via API.
![Game Details](Assets/Screenshots/game_details.jpg)

### 4. Control Center e Overlays
Menu flutuante renderizado sobre o jogo, permitindo controle de energia e troca rápida de apps.
![Control Center](Assets/Screenshots/control_center.jpg)

---

## 🎥 Demonstração em Funcionamento

Veja o PCStation5 rodando em tempo real, com as transições de "Teleport & Blink" e o carregamento do carrossel:

[![PCStation5 Demo](https://img.youtube.com/vi/XYZ12345/maxresdefault.jpg)]((https://www.youtube.com/watch?v=R3sLcz2oYTY)

> *Clique na imagem acima para assistir em 4K.*

---
## 🚀 Engenharia e Arquitetura

O projeto vai além de um frontend visual. Ele implementa lógica de sistema operacional em C#:

### 🧠 Gerenciamento de Processos (Kernel-Level)
* **Deep Tracking (WMI):** Monitora a árvore de processos (`Win32_Process`) para detectar jogos lançados por launchers intermediários (Steam, Epic).
* **Protocolo "Scan & Destroy":** Garante o encerramento limpo de todos os processos filhos ao fechar um jogo.
* **Modo Cortina:** Oculta o Shell via WinAPI para liberar recursos de GPU durante o gameplay.

### 🎮 Input System (DualSense Nativo)
* **Leitura Direta:** Driver customizado (`HidSharp`) que lê bateria e status do DualSense via USB/BT.
* **Emulação XInput:** Bridge interna (`ViGEmBus`) que converte os sinais do DualSense para um controle virtual de Xbox 360, garantindo compatibilidade com 100% dos jogos de PC.

### 🎨 Renderização UI (WPF Avançado)
* **Teleport & Blink:** Algoritmo proprietário para movimentação de foco que elimina o "ghosting" visual.
* **Asset Manager Async:** Sistema de cache de imagens thread-safe (`BitmapCacheOption.OnLoad`) que impede travamentos na interface.

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** C# / WPF (.NET 6)
* **Banco de Dados:** SQLite (Sincronização inteligente)
* **Web:** SteamKit2 (Login Nativo) & IGDB API (Metadados)
* **Hardware:** ViGEmBus (Driver Virtual)

---

## 🔒 Licença e Direitos de codigo

⚖️ Aviso Legal e Direitos
Código Fonte: Copyright © 2025 [MarcosPC]. Todos os direitos reservados. A reprodução, distribuição ou engenharia reversa deste software sem permissão expressa é proibida.

Propriedade Intelectual de Terceiros:

Design da Interface: Este software é um projeto de fã ("Fan Project") criado para fins educacionais e de estudo de engenharia de UI. Ele não é afiliado, endossado ou patrocinado pela Sony Interactive Entertainment. O design visual é inspirado na interface do console PlayStation 5.

Assets de Jogos: Todas as imagens de capas de jogos, fanarts e logotipos exibidos nas demonstrações pertencem aos seus respectivos detentores de direitos autorais. O uso destes materiais segue os princípios de "Fair Use" para demonstração de funcionalidade de software.