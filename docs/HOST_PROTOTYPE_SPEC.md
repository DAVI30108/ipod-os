# Especificação do primeiro protótipo host

**Estado:** especificação aprovada para orientar a primeira implementação; ainda não implementada.  
**Data:** 2027-01-02  
**Ambiente pretendido:** Linux Mint, versão ainda a confirmar.  
**Referência visual inicial:** iPod Classic com tela lógica de 320 × 240 pixels.

## 1. Objetivo

Construir uma aplicação executável no computador que permita desenvolver e validar a lógica de navegação do iPod OS antes da compra do iPod.

O protótipo deve oferecer uma interface compacta e navegável por teclado, simulando os comandos lógicos da Click Wheel. Deve ser possível testar navegação, seleção, retorno, foco e estado de telas sem qualquer hardware Apple.

O protótipo **não é**:
- um sistema operacional;
- um firmware;
- um bootloader;
- um emulador do SoC, LCD, Click Wheel ou circuito de áudio;
- uma prova de compatibilidade com iPod;
- um reprodutor de áudio real nesta primeira etapa.

## 2. Escopo funcional mínimo

### Incluído no primeiro incremento

1. Janela de host com canvas lógico de 320 × 240.
2. Escala configurável da janela, preservando a proporção 4:3.
3. Menu principal navegável.
4. Eventos lógicos independentes do teclado.
5. Seleção, retorno e navegação entre menus.
6. Lista de dados fictícios para demonstrar estados de biblioteca.
7. Indicação visual do item selecionado e da posição na lista.
8. Tela Now Playing demonstrativa, sem decodificação nem saída de áudio.
9. Tela Settings demonstrativa com opções em memória, sem persistência obrigatória.
10. Tela About com nome do projeto, versão de desenvolvimento e aviso “Host prototype”.
11. Testes automatizados para navegação e transições de estado.
12. Encerramento limpo e tratamento de eventos de janela.

### Explicitamente fora do primeiro incremento

- Driver físico da Click Wheel.
- Comunicação USB com iPod.
- Leitura ou escrita de partições do dispositivo.
- DFU, NOR, bootloader ou firmware Apple.
- Decodificação MP3/AAC/ALAC/WAV ou saída de áudio.
- Biblioteca real com varredura de arquivos.
- Sincronização com iTunes.
- Reprodução em segundo plano.
- Instalação ou alteração de qualquer dispositivo.
- Temas customizáveis, animações complexas ou Cover Flow.
- Promessas de desempenho no hardware real.

## 3. Modelo de tela

### Canvas lógico

- Resolução inicial: 320 × 240.
- Proporção: 4:3.
- A renderização deve trabalhar em coordenadas lógicas fixas e deixar o host escalar a imagem.
- O formato RGB565 é uma referência de saída futura observada na configuração Rockbox; o renderer host pode usar formato nativo do backend.
- Não fixar ainda o controlador físico, taxa de atualização ou profundidade de cor real da unidade que será comprada.

### Regiões visuais iniciais

A divisão é uma referência de layout, não um design final:

- Cabeçalho: título da tela e estado contextual.
- Área central: lista, conteúdo ou controles.
- Rodapé: dica curta de navegação e estado selecionado.

A interface deve privilegiar legibilidade, hierarquia, texto curto, poucos itens visíveis e foco claro. O layout deve ser testado em 320 × 240, sem depender de mouse.

### Telas demonstrativas

- **Main Menu:** Music, Now Playing, Playlists, Settings, About.
- **Music:** Songs, Artists, Albums, Genres.
- **Songs:** lista fictícia de faixas.
- **Artists / Albums / Genres:** listas fictícias com transições entre níveis.
- **Playlists:** lista fictícia.
- **Now Playing:** faixa demonstrativa, artista/álbum, progresso simulado apenas se necessário; não reproduzir áudio.
- **Settings:** opções de demonstração em memória.
- **About:** identificação inequívoca do protótipo host.

## 4. Eventos lógicos de entrada

A lógica da aplicação não recebe teclas diretamente. Ela recebe eventos semânticos.

Modelo inicial:

- `Scroll(delta)`: deslocamento relativo; positivo avança, negativo retorna.
- `SelectPressed`: confirma/abre o item focado.
- `BackPressed`: retorna um nível.
- `MenuPressed`: abre o menu principal ou executa a ação de menu definida pela tela.
- `PlayPausePressed`: ação contextual de reprodução demonstrativa.
- `PreviousPressed`: ação contextual de faixa anterior demonstrativa.
- `NextPressed`: ação contextual de próxima faixa demonstrativa.
- `HoldChanged(enabled)`: estado de bloqueio lógico dos comandos, apenas para testar o modelo.
- `QuitRequested`: pedido de encerramento do host.

O evento de rolagem deve aceitar delta inteiro, permitindo que o simulador envie movimentos lentos ou rápidos. A aceleração física da Click Wheel não será implementada no núcleo nesta fase. O adaptador físico futuro, se viável, converterá amostras do hardware nesses eventos.

### Mapeamento de teclado do host

| Tecla | Evento lógico |
|---|---|
| Seta para cima | Scroll(-1) |
| Seta para baixo | Scroll(+1) |
| Enter | SelectPressed |
| Backspace | BackPressed |
| Escape | MenuPressed / retorno conforme política definida |
| Espaço | PlayPausePressed |
| P | PreviousPressed |
| N | NextPressed |
| H | Alternar HoldChanged |

O teclado é apenas uma forma de alimentar o mesmo modelo de eventos. Nenhuma tecla deve ser conhecida pelo controlador de navegação.

## 5. Modelo de navegação

### Regras

- Cada tela possui estado explícito e uma lista ordenada de itens quando aplicável.
- Existe no máximo um item focado por lista não vazia.
- O foco é sempre um índice válido ou um identificador estável do item.
- A rolagem em listas não vazias é limitada ou circular? **Decisão a testar no primeiro spike:** comportamento circular e limitado serão comparados; a política escolhida será registrada em DECISIONS.md.
- Lista vazia não permite seleção e não causa acesso inválido.
- Select abre a tela/ação associada ao item focado.
- Back retorna ao pai e restaura o foco anterior.
- Menu retorna ao Main Menu conforme política explícita da tela.
- Eventos recebidos em estado Hold não alteram navegação.
- Eventos rápidos/repetidos devem produzir resultado determinístico.
- Eventos desconhecidos ou inválidos devem ser ignorados ou reportados sem corromper o estado.

### Separação mínima

- **Input adapter:** teclado agora; hardware futuro se viável.
- **Input events:** tipos lógicos sem dependência de SDL/teclado.
- **Navigation controller:** recebe eventos e atualiza estado.
- **Application state:** tela atual, pilha de navegação, foco e dados demonstrativos.
- **Screen model:** conteúdo sem chamadas de desenho.
- **Renderer interface:** recebe comandos/modelos visuais e desenha.
- **Host renderer:** janela, escala e desenho no computador.

O renderer não pode alterar diretamente o estado de navegação. O controlador não pode chamar API gráfica. A camada de aplicação não pode acessar registradores ou dispositivos.

## 6. Dados de demonstração

Usar dados locais e determinísticos, escritos no próprio projeto ou em fixtures de teste. Não incluir músicas comerciais, capas protegidas ou dados pessoais.

Modelo inicial de faixa:
- id estável;
- título;
- artista;
- álbum;
- duração demonstrativa;
- gênero opcional.

Os dados devem ser pequenos e suficientes para navegar. O primeiro incremento não precisa fazer scan de diretórios nem interpretar tags ID3.

## 7. Critérios de aceitação

O incremento só poderá ser marcado como concluído quando todos os critérios aplicáveis forem demonstrados:

1. Projeto configura e compila em uma instalação documentada do Linux Mint.
2. Aplicação inicia e encerra sem falha no host.
3. Canvas lógico permanece em 320 × 240 e a escala mantém 4:3.
4. Usuário navega no Main Menu com eventos de rolagem.
5. Select abre telas e Back retorna corretamente.
6. Foco anterior é restaurado ao retornar.
7. Listas vazias, um item, primeiro/último item e rolagem rápida não causam erro.
8. Hold impede ações de navegação conforme regra definida.
9. Renderer e navegação podem ser testados separadamente.
10. Testes automatizados cobrem transições e limites.
11. A tela About identifica o produto como protótipo host.
12. Documentação explica explicitamente o que não é emulado.

Não marcar como validado no iPod. O critério 1–12 valida somente o protótipo no host.

## 8. Comparação técnica antes de escolher linguagem/backend

A escolha de linguagem e biblioteca gráfica ainda precisa de uma prova curta. Avaliar ao menos:

- C++17 com SDL2 como candidato para host.
- C17 com SDL2 como alternativa mais próxima do estilo de código de baixo nível usado por projetos como Rockbox.
- Uma opção de renderer mínimo, se SDL2 for dependência excessiva para o primeiro protótipo.

Critérios de avaliação:
- instalação simples no Linux Mint;
- build reproduzível;
- suporte a janela e eventos de teclado;
- renderização de canvas 320 × 240;
- facilidade para testar a lógica sem janela;
- controle de dependências;
- possibilidade de manter o núcleo sem SDL;
- qualidade do suporte a testes;
- portabilidade do código de domínio;
- custo futuro de adaptação, sem prometer compatibilidade ARM.

A escolha final deve ser registrada em DECISIONS.md com evidência de um pequeno build/prova de conceito. Não escolher apenas por familiaridade.

## 9. Estrutura sugerida — não criar módulos vazios sem implementação

A estrutura atual `src/` é um scaffold. A implementação poderá começar com algo como:

```text
src/
  app/
  core/
  input/
  navigation/
  screens/
  ui/
  platform/
    host/
tests/
```

A árvore final deve refletir arquivos reais e responsabilidades existentes. Evitar criar muitos diretórios e interfaces especulativas antes de existir código que as justifique. Os nomes atuais `audio/`, `storage/` e `drivers/` podem permanecer preparados até que o escopo de implementação os justifique.

## 10. Sequência de implementação

1. Prova de build mínima e escolha de linguagem/backend.
2. Tipos de eventos lógicos e testes unitários.
3. Controlador de navegação e pilha de telas.
4. Dados demonstrativos e telas de lista.
5. Renderer host com canvas 320 × 240.
6. Adaptador de teclado.
7. Integração da aplicação e tratamento de erros.
8. Testes de aceitação, instruções de build e atualização de status.

Cada passo deve resultar em uma entrega integrada; não criar uma UI visual antes de validar o modelo de navegação.

## 11. Limitações conhecidas

- A unidade física ainda não foi comprada.
- A resolução de 320 × 240 é baseada na especificação oficial do modelo de 120 GB pretendido, mas o modelo real precisa ser confirmado.
- O host não simula CPU, RAM, armazenamento, display controller, áudio, bateria, consumo de energia, boot ROM ou firmware.
- O teclado não reproduz a física da Click Wheel.
- Os dados da biblioteca são fictícios.
- A tela Now Playing não reproduz áudio.
- Um protótipo host funcional não prova portabilidade para Rockbox, RepriseOS ou firmware independente.
