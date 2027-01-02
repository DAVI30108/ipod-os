# Pesquisa de referências técnicas — Rockbox e RepriseOS

**Data da pesquisa:** 2027-01-02  
**Escopo:** análise documental e de código-fonte público; sem dispositivo físico e sem testes de instalação ou execução no iPod.

## 1. Resumo executivo

Rockbox e RepriseOS são referências importantes, mas resolvem problemas diferentes:

- **Rockbox** é um firmware alternativo de código aberto, com sistema de build, bootloader, drivers por alvo, interface, biblioteca, codecs e plugins. Seu código contém um alvo denominado iPod Classic/6G e implementação específica para a família S5L8702.
- **RepriseOS** é uma extensão/modificação do firmware original da Apple para iPod Classic 6G, 6.5G e 7G. Mantém a interface e a reprodução da Apple, adicionando um runtime de extensões, correções e ferramentas. Não é um sistema operacional independente nem uma skin do Rockbox.
- O RepriseOS usa componentes do ecossistema Rockbox no caminho de boot e em partes de baixo nível. Isso demonstra que os projetos podem coexistir em uma cadeia de inicialização, mas não significa que seus códigos sejam intercambiáveis.
- A documentação oficial da Apple identifica o iPod classic de 120 GB como modelo A1238, introduzido em setembro de 2008, com Click Wheel e tela colorida de 320 × 240. A Apple não usa a nomenclatura comunitária “6.5G” na página consultada.
- O aparelho pretendido pelo proprietário ainda não foi comprado. Portanto, não há confirmação da unidade, revisão, estado, armazenamento atual, firmware ou possibilidade de recuperação.

**Conclusão para o iPod OS:** a pesquisa permite desenhar um protótipo host independente de hardware, mas ainda não permite escolher ou declarar um caminho de boot, firmware ou compatibilidade. O primeiro protótipo será uma aplicação de navegação simulada no Linux, não um firmware nem um emulador do iPod.

## 2. Identificação preliminar do alvo

A Apple documenta o modelo de 120 GB como A1238, lançado em setembro de 2008. A especificação oficial informa:

- Tela LCD colorida de 2,5 polegadas.
- Resolução de 320 × 240 pixels.
- Click Wheel.
- Disco rígido de 120 GB.
- Formatos de áudio Apple documentados: AAC, MP3, Audible, Apple Lossless, AIFF e WAV.

A documentação Rockbox do alvo iPod Classic/6G também define 320 × 240, LCD colorido, profundidade de 16 bits/RGB565 e suporte a scrollwheel. Seu código de alvo inclui uma pasta S5L8702 com drivers de LCD, áudio, botões, armazenamento, energia e outros componentes.

Isso é evidência útil para a família de alvo, não uma inspeção da unidade que será comprada. A designação “6.5G” é uma convenção comunitária; registrar A1238, capacidade, firmware e evidências da unidade será mais confiável do que depender apenas de nomes de geração.

## 3. Rockbox

### 3.1 O que é

Rockbox é um firmware alternativo para vários reprodutores de áudio. O repositório separa aplicações, firmware, codecs, plugins, bootloader e código específico por plataforma/alvo.

Para o iPod Classic, o código contém:

- Configuração do alvo `ipod6g`.
- Código específico do SoC S5L8702.
- Driver de Click Wheel e mapeamento de botões.
- Driver de LCD.
- Áudio e armazenamento específicos do alvo.
- Sistema de menus, listas, playlists, codecs e plugins.
- Suporte a simulador de host em partes da infraestrutura.

A existência desses arquivos comprova que existe implementação específica no código-fonte. Não comprova que todo recurso esteja perfeito em todas as revisões ou em toda unidade usada.

### 3.2 O que aprender

- Separar lógica comum de drivers por dispositivo.
- Traduzir eventos físicos de entrada em códigos lógicos.
- Tratar rotação, velocidade, aceleração, repetição e toque da Click Wheel como eventos com semântica própria.
- Projetar listas, foco e ações em torno de um dispositivo com poucos controles.
- Manter codecs, playback, buffering, biblioteca e saída de áudio como subsistemas distintos.
- Usar configurações de build por alvo para impedir que recursos de um hardware sejam presumidos em outro.
- Manter testes de host distintos de testes em hardware real.

O driver de Click Wheel do Rockbox demonstra que a roda não deve ser modelada apenas como quatro teclas direcionais. O driver processa posição circular, diferença entre amostras, transição entre o fim e o início da escala, velocidade, limiar de sensibilidade e repetição. Para o protótipo host, não precisamos reproduzir a eletrônica; precisamos definir um evento lógico que preserve a intenção de navegação.

### 3.3 Limites e cuidados

A documentação de instalação consultada para o iPod Classic possui condições específicas relacionadas ao formato do volume e ao procedimento de instalação. Não se deve transportar instruções de uma revisão ou formato para outra. Esta pesquisa não é um guia de instalação.

O código Rockbox é distribuído sob GPL em seus componentes principais, mas o repositório também contém software importado sob licenças distintas. Qualquer reutilização exige rastrear o arquivo e suas notificações de licença, não apenas olhar uma licença geral. Para o iPod OS, a decisão atual é estudar padrões e interfaces, não copiar código.

## 4. RepriseOS

### 4.1 O que é

RepriseOS descreve-se como uma camada de recursos adicionada ao firmware original do iPod Classic. A interface e o sistema de reprodução continuam sendo os da Apple. Não é um tema do Rockbox nem um fork do Rockbox.

O repositório público contém:

- `core/`: patches residentes e runtime que carrega extensões.
- `rvx-sdk/`: SDK para extensões.
- `boot/`: companion loader, leitor HFS+ e patches relacionados ao bootloader Rockbox.
- `host/`: ferramentas e bibliotecas de host em Rust.
- `usb-helper/`: transferência e verificação no modo DFU.
- `tools/`: importação de insumos de firmware, build, empacotamento e testes.
- `docs/`: documentação de boot, memória, build e localização de músicas.

A documentação declara suporte ao iPod Classic 6G, 6.5G e 7G, em layouts de disco suportados com FAT32 ou HFS+ limpo, case-insensitive. Os builds usam Apple firmware 2.0.5 como base.

### 4.2 Cadeia de inicialização e recuperação

A documentação descreve uma cadeia que começa no bootloader Rockbox modificado. A seleção de sistema permite iniciar RepriseOS, firmware Apple original, Rockbox ou RepriseOS em modo seguro, conforme os controles mantidos durante o início.

Isso é uma arquitetura de boot integrada e específica, não evidência de que o iPod OS possa simplesmente substituir um arquivo e iniciar. Há código de NOR, patches, companion loader, contexto de inicialização Apple, leitura de armazenamento e dependência de firmware de base.

O instalador declara que verifica o firmware e faz backup de NOR/SysCfg. A FAQ alerta que o projeto é experimental e que a restauração de recuperação pode apagar o iPod. A existência de um desinstalador ou backup automatizado não elimina o risco de falha física, incompatibilidade ou perda de dados.

**Decisão de segurança:** não executar nem recomendar instalação no aparelho nesta fase. Quando houver uma unidade, primeiro identificar revisão e estudar backups/recuperação específicos. Não usar os procedimentos do RepriseOS como se fossem universais.

### 4.3 Memória e desempenho

A documentação de memória do RepriseOS é especialmente valiosa porque mostra que o firmware Apple possui orçamento de heap, cache de disco, read-ahead, buffers de arte, listas e overlays com limites reais. O projeto descreve ajustes específicos para diferentes tipos de armazenamento e mecanismos para bibliotecas muito grandes.

Os números publicados pelo RepriseOS são resultados e estimativas do próprio projeto, incluindo uso de emulador com 64 MB de RAM em cenários documentados. Eles não devem ser copiados como especificações garantidas de qualquer iPod nem usados para dimensionar o iPod OS sem confirmar o hardware.

Aprendizado para o iPod OS:

- Tratar memória como orçamento explícito.
- Evitar carregar biblioteca, imagens e listas completas sem necessidade.
- Liberar dados temporários ao sair de telas.
- Separar cache de leitura, read-ahead de áudio e memória de interface.
- Medir consumo em vez de supor que o host representa o dispositivo.
- Projetar limites e comportamento degradado para bibliotecas grandes.

### 4.4 Build e testes

O build descrito usa Python, Make, Perl, compilador C host, toolchain ARM específica, Cargo e libusb. O projeto possui testes Python e Rust, além de etapas que dependem de insumos do firmware Apple e dados específicos do dispositivo.

Isso reforça a necessidade de separar:
- ferramentas que compilam no computador;
- artefatos que dependem de firmware de entrada;
- artefatos individualizados por unidade;
- testes que podem rodar sem dispositivo;
- testes que só podem ser validados no aparelho.

O fato de o build do RepriseOS suportar Linux x86-64 não significa que seu artefato rode em Linux ou que seu código seja um caminho de runtime direto para o iPod OS.

### 4.5 Licença e reutilização

O repositório principal do RepriseOS contém a licença GNU GPL v3. O Rockbox contém código GPL e componentes de terceiros com licenças próprias. Além disso, o RepriseOS credita projetos e componentes externos em sua cadeia de boot, ferramentas e codecs.

Não copiar arquivos, patches, SDKs, binários ou trechos de código para o iPod OS sem análise individual da licença, atribuições, dependências e obrigações de distribuição. A licença MIT do iPod OS não torna automaticamente compatível a incorporação de componentes GPL.

## 5. Comparação dos caminhos possíveis

| Caminho | O que significa | Vantagens | Limitações e riscos |
|---|---|---|---|
| Aplicação/extensão sobre firmware existente | Adicionar uma experiência ou recurso sem substituir todo o sistema | Escopo menor; pode aproveitar serviços existentes | API e liberdade visual limitadas; dependência de firmware/projeto externo |
| Firmware alternativo baseado em projeto existente | Construir sobre uma base como Rockbox, respeitando alvo e licença | Drivers, codecs, navegação e infraestrutura já existem | Forte dependência da arquitetura/licença do upstream; difícil criar identidade independente sem integração profunda |
| Extensão sobre RepriseOS | Criar um módulo para o runtime RVX/eApp | Reaproveita sistema de extensões e recursos Apple | Não controla a interface principal nem substitui o firmware; SDK e ABI próprios |
| Firmware independente | Boot e runtime próprios com drivers e serviços próprios | Maior controle de arquitetura e identidade | Maior complexidade; exige conhecimento de SoC, boot, NOR, drivers, memória, armazenamento e recuperação |

### Recomendação atual

Não selecionar ainda um caminho de execução no iPod. Para o trabalho imediato, o melhor caminho é um **protótipo host próprio**, com lógica de navegação e UI desacopladas. Depois, com hardware identificado e pesquisa adicional, poderemos decidir se o protótipo será portado, adaptado como extensão ou usado como referência para um runtime mais independente.

Não assumir que “iPod OS” já será um firmware substituto. O nome é a identidade do projeto; a categoria técnica final depende da implementação que se provar viável.

## 6. Especificação derivada para o primeiro protótipo host

A especificação executável está em [HOST_PROTOTYPE_SPEC.md](HOST_PROTOTYPE_SPEC.md). Em resumo:

- Canvas lógico inicial de 320 × 240 pixels, baseado na especificação Apple do modelo de 120 GB.
- Interface de navegação compacta, com foco em Click Wheel.
- Eventos lógicos de rolagem e botões; teclado do computador será apenas um adaptador de entrada.
- Menu principal e telas de demonstração com dados fictícios.
- Navegação determinística e testável sem renderer.
- Renderização host substituível, sem dependência da lógica de navegação.
- Nenhum driver físico, firmware, áudio real, leitura de iPod ou gravação de dispositivo nesta fase.

A linguagem e a biblioteca gráfica permanecem em aberto até uma prova técnica curta comparar portabilidade, build, dependências, qualidade do simulador e possibilidade de manter o núcleo independente.

## 7. Fontes consultadas

Fontes primárias e repositórios originais, consultados em 2027-01-02:

1. Apple Support — identificação de modelos: https://support.apple.com/en-us/103823
2. Apple Support — especificações do iPod classic 120 GB: https://support.apple.com/pt-br/112321
3. Rockbox — repositório: https://github.com/Rockbox/rockbox
4. Rockbox — configuração do alvo iPod Classic/6G: https://github.com/Rockbox/rockbox/blob/master/firmware/export/config/ipod6g.h
5. Rockbox — driver de Click Wheel: https://github.com/Rockbox/rockbox/blob/master/firmware/target/arm/ipod/button-clickwheel.c
6. Rockbox — documentação de instalação para iPod Classic 6G: https://github.com/Rockbox/rockbox/blob/master/manual/getting_started/ipod6g_install.tex
7. RepriseOS — repositório: https://github.com/RepriseOS/repriseos
8. RepriseOS — build: https://github.com/RepriseOS/repriseos/blob/main/docs/build.md
9. RepriseOS — boot: https://github.com/RepriseOS/repriseos/blob/main/docs/boot.md
10. RepriseOS — memória: https://github.com/RepriseOS/repriseos/blob/main/docs/memory.md
11. RepriseOS — FAQ e limites de compatibilidade: https://repriseos.com/faq/
12. RepriseOS Installer — verificação, backups e desinstalação: https://github.com/RepriseOS/installer

## 8. O que esta pesquisa não prova

- Não prova que o aparelho pretendido será uma unidade A1238 original e funcional.
- Não confirma a revisão da placa, SoC, RAM ou componentes da unidade a comprar.
- Não comprova que o iPod OS já execute no hardware.
- Não comprova que uma instalação de Rockbox ou RepriseOS seja segura para a unidade específica.
- Não constitui auditoria completa de segurança ou licença dos projetos upstream.
- Não substitui ensaios físicos, medições, backups ou validação de recuperação.

A próxima etapa é a prova técnica do protótipo host definida em [HOST_PROTOTYPE_SPEC.md](HOST_PROTOTYPE_SPEC.md).
