# 🐍 Snake RJ45 — Rack de Servidor

Um jogo da cobrinha com temática de redes e infraestrutura de servidores! Controle um cabo Ethernet RJ45 pelo interior de um rack, colete fios de cobre, evite vírus e tente alcançar a maior pontuação possível.

## 🎮 Sobre o jogo

O Snake RJ45 reinventa o clássico jogo Snake com uma temática de cabeamento de redes.

A cobrinha é representada por um cabo Ethernet colorido seguindo o padrão **T568B**, com um conector RJ45 na cabeça.

O objetivo é coletar pedaços de cobre para aumentar sua pontuação e o tamanho do cabo, evitando colisões com obstáculos, paredes e o próprio corpo.

## ✨ Recursos

- Interface com tema de rack de servidores.
- Gráficos desenhados com HTML5 Canvas.
- Cabo Ethernet com cores do padrão T568B.
- Seis modos de jogo.
- Sistema de pontuação e recordes individuais por modo.
- Efeitos sonoros com Web Audio API.
- Efeitos visuais e animações.
- Controles para teclado e dispositivos móveis.
- Salvamento automático de recordes e configurações.
- Interface adaptável para computadores e celulares.

## 🕹️ Modos de jogo

| Modo | Descrição |
|---|---|
| 🔌 Clássico | Regras tradicionais: não bata nas paredes ou no próprio cabo. |
| 🌀 Sem Paredes | Atravesse uma borda e apareça do outro lado. |
| 🦠 Infecção | Vírus aparecem pelo rack e precisam ser evitados. |
| 🧩 Caça ao Plástico | Colete fragmentos de plástico bônus antes que desapareçam. |
| ⚡ Gigabit | A velocidade aumenta a cada pedaço de cobre coletado. |
| 🔥 Desafio Total | Todas as mecânicas especiais ficam ativadas simultaneamente. |

## 📋 Regras e pontuação

Existem diferentes elementos no tabuleiro:

- **Cobre:** vale 10 pontos e aumenta o tamanho do cabo.
- **Plástico bônus:** vale de 20 a 80 pontos, dependendo do tempo de coleta, e faz o cabo crescer dois segmentos extras.
- **Vírus:** provocam o fim da partida ao serem atingidos.
- **Paredes:** encerram a partida quando tocadas, exceto no modo Sem Paredes.

### Mecânicas especiais

- **Sem paredes:** permite atravessar os limites do tabuleiro.
- **Vírus:** novos obstáculos aparecem a cada quatro pedaços de cobre coletados.
- **Plástico bônus:** aparece temporariamente durante a partida.
- **Velocidade progressiva:** aumenta a velocidade do cabo a cada coleta de cobre.

## 🎯 Controles

### Computador

| Tecla | Ação |
|---|---|
| ↑ ou W | Mover para cima |
| ↓ ou S | Mover para baixo |
| ← ou A | Mover para esquerda |
| → ou D | Mover para direita |
| Espaço | Pausar ou iniciar |
| P ou Esc | Pausar ou continuar |
| Enter | Iniciar ou reiniciar |

### Celular e tablet

- Deslize o dedo sobre o tabuleiro para mudar a direção.
- Utilize os botões direcionais exibidos na tela.

## 🏆 Recordes

O jogo salva automaticamente os melhores resultados de cada modo utilizando o `localStorage` do navegador.

Também é possível zerar todos os recordes pelo painel de configurações.

As preferências de áudio são salvas automaticamente.

**Observação:** os dados ficam armazenados localmente no navegador e não são sincronizados entre dispositivos.

## 🔊 Áudio

O jogo possui efeitos sonoros gerados dinamicamente com a Web Audio API.

É possível ativar ou desativar os sons pelo botão correspondente no painel lateral.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** layout, responsividade, cores e animações.
- **JavaScript:** lógica, movimentação, colisões e pontuação.
- **Canvas API:** renderização do tabuleiro e dos elementos gráficos.
- **Web Audio API:** geração dos efeitos sonoros.
- **LocalStorage:** armazenamento dos recordes e preferências.

## 🚀 Como executar

O jogo não necessita de instalação de dependências ou servidor backend.

1. Baixe ou clone o projeto.
2. Localize o arquivo `index.html`.
3. Abra o arquivo diretamente em um navegador moderno.
4. Escolha um modo de jogo.
5. Clique em **JOGAR** e divirta-se!

### Estrutura do projeto

```text
Snake-RJ45/
│
├── index.html
└── README.md
```

## 🌐 Compatibilidade

Desenvolvido para navegadores modernos que oferecem suporte a:

- HTML5 Canvas.
- JavaScript moderno (ES6+).
- LocalStorage.
- Web Audio API.
- ResizeObserver.

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

**Snake RJ45 — Crimpe seu caminho pelo rack!** 🔌🌐
