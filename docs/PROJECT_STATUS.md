# iPod OS — Project Status & Development Handoff

**Última atualização:** 2027-01-02  
**Branch de referência:** `main`  
**Repositório:** https://github.com/DAVI30108/ipod-os

> **Documento operacional obrigatório.** Este arquivo registra o estado conhecido do projeto, a metodologia de desenvolvimento, os critérios de validação, o progresso mensurável e o ponto de retomada. Deve ser lido no início de cada nova conversa ou bloco substancial de trabalho. O GitHub é a fonte de verdade do código; este documento é um retrato que precisa ser reconciliado com o repositório atual.

## 1. Identidade e objetivo

iPod OS é um projeto independente de pesquisa e desenvolvimento de software para explorar uma experiência de software alternativa para a família Apple iPod, inicialmente com interesse no iPod Classic.

O objetivo de produto é construir uma experiência nativa, organizada e centrada na navegação por Click Wheel, com biblioteca musical e recursos que sejam tecnicamente viáveis no hardware identificado.

**Não chamar o projeto de sistema operacional inicializável, firmware substituto ou sistema compatível com iPod enquanto isso não existir e tiver sido demonstrado.** Interface simulada no computador, aplicação host e firmware/dispositivo são níveis diferentes.

### Direção inicial

- Desenvolver primeiro uma aplicação/protótipo executável no Linux, sem depender de um iPod físico.
- Separar lógica, interface, navegação, domínio musical e serviços de plataforma.
- Usar eventos lógicos de entrada para simular Click Wheel e botões.
- Pesquisar Rockbox, RepriseOS e documentação técnica antes de decidir o caminho de execução no dispositivo. A primeira revisão está registrada em [UPSTREAM_RESEARCH.md](UPSTREAM_RESEARCH.md).
- Só definir integração de hardware após identificar o aparelho real e validar a viabilidade técnica.
- Preservar dados e possibilidade de recuperação; não realizar gravações no dispositivo durante a fase de pesquisa/protótipo.

### Limites conhecidos

- O proprietário ainda **não comprou o iPod**. Não existe unidade física disponível para inspeção ou teste.
- A referência inicial é um iPod Classic anunciado/pretendido como 120 GB, mas nem a unidade nem a revisão foram verificadas.
- Capacidade de armazenamento não identifica sozinha a revisão, placa, CPU, memória ou cadeia de boot.
- Nenhum código executável do iPod OS, firmware, bootloader ou driver foi validado no dispositivo.
- O protótipo Linux, quando existir, provará apenas o comportamento implementado e testado no host.
- A especificação do primeiro protótipo está em [HOST_PROTOTYPE_SPEC.md](HOST_PROTOTYPE_SPEC.md); ainda não existe implementação executável.

## 2. Fonte de verdade e auditoria obrigatória

Antes de criar, editar, apagar, renomear ou substituir qualquer arquivo:

1. Verificar repositório, branch alvo, HEAD e commits recentes.
2. Confirmar que a branch de trabalho continua sendo `main`, salvo decisão explícita posterior.
3. Ler o estado atual dos arquivos relevantes e obter seus SHAs atuais antes de atualizá-los.
4. Inspecionar estrutura, tecnologias, build, dependências, testes e documentação relacionados à tarefa.
5. Rastrear contratos, chamadas, responsabilidades e integrações existentes antes de criar uma segunda implementação.
6. Classificar o que está implementado, parcial, ausente, duplicado, quebrado ou apenas planejado.
7. Comparar o repositório vivo com este documento e corrigir informações desatualizadas.
8. Preservar alterações do usuário. Não fazer reset, limpeza destrutiva, force push ou sobrescrita sem compreender o impacto e obter autorização quando necessária.

O GitHub é a fonte de verdade do código publicado. Uma alteração feita no GitHub não significa que o clone local do usuário foi atualizado, compilado ou testado.

Para atualizar arquivos pela API do GitHub, buscar o arquivo atual e usar o SHA retornado nessa mesma sessão. Nunca reutilizar SHA de conversas antigas. Após publicar, buscar novamente os arquivos/commits alterados e conferir o conteúdo.

## 3. Metodologia de desenvolvimento

### 3.1 Blocos integrados de trabalho

Trabalhar em blocos substanciais, coerentes e integrados. Evitar mudanças fragmentadas que obriguem o usuário a compilar a cada arquivo. Um bloco deve entregar uma fatia vertical ou subsistema com implementação, integração, testes e documentação relacionados.

Para cada bloco:

1. Auditar o repositório vivo e a implementação existente.
2. Definir problema, comportamento esperado, escopo, dependências, critérios de aceitação e riscos.
3. Projetar respeitando contratos e arquitetura existentes; preservar o que funciona.
4. Implementar o conjunto completo de mudanças relacionadas, evitando trechos desconectados.
5. Integrar o recurso ao fluxo real da aplicação/protótipo quando estiver no escopo.
6. Atualizar build, testes, documentação, roadmap e este status quando aplicável.
7. Revisar ownership/lifetime, erros, limites de memória, concorrência, desempenho e regressões.
8. Executar as verificações disponíveis; nunca inventar resultados.
9. Publicar commits coerentes na branch correta.
10. Buscar novamente e verificar arquivos e commits publicados.
11. Entregar ao usuário um conjunto consolidado de comandos de validação adequado ao bloco.
12. Aguardar o resultado do usuário quando a validação depender do ambiente local dele. Se falhar, diagnosticar e corrigir o bloco antes de avançar.
13. Só então iniciar o próximo bloco independente.

Não agrupar vários subsistemas grandes e independentes em uma entrega sem critério. Também não pedir validação intermediária para cada arquivo. A entrega do bloco precisa ser integrada e verificável.

### 3.2 Host primeiro; dispositivo depois

Enquanto não houver iPod físico:

- Desenvolver e testar lógica portátil no host Linux.
- Usar teclado/controles simulados para gerar eventos lógicos de navegação.
- Criar fakes e testes determinísticos para serviços ainda sem backend real.
- Manter APIs de sistema operacional, hardware e formatos proprietários atrás de interfaces.
- Não criar drivers fictícios nem assumir que uma API Linux poderá ser usada no iPod.
- Não chamar o simulador de emulador de hardware: ele simula apenas os comportamentos explicitamente implementados.

Quando o iPod for adquirido:

1. Registrar modelo exato e identificadores não sensíveis.
2. Pesquisar revisão, CPU, memória, display, Click Wheel, armazenamento, áudio e cadeia de inicialização.
3. Identificar opções reais de backup e recuperação.
4. Comparar evidências de Rockbox, RepriseOS e fontes técnicas primárias.
5. Atualizar arquitetura e decisões antes de qualquer integração.
6. Só realizar experimentos no aparelho quando houver procedimento específico para o modelo, backup verificado e recuperação plausível.

### 3.3 Arquitetura e escolhas técnicas

A arquitetura deve evoluir a partir de requisitos verificados. Não escolher linguagem, framework gráfico ou estratégia de boot apenas por preferência.

Princípios:

- Lógica de navegação não depende do teclado nem do driver físico da Click Wheel.
- Modelos de tela e estado da aplicação não dependem do renderer.
- Renderização não acessa diretamente armazenamento ou hardware.
- Biblioteca, playlists e estado de reprodução são domínio independente da interface.
- Decodificação, estado de reprodução, buffering e saída de áudio são responsabilidades separadas.
- Serviços host e futuros serviços de dispositivo são adaptadores distintos.
- Interfaces devem ser pequenas e justificadas; evitar abstrações especulativas sem necessidade.
- Recursos e dependências só entram após análise de manutenção, licença, compatibilidade e custo.
- Código de Pulso360 pode inspirar padrões, mas não deve ser copiado sem licença e revisão de compatibilidade.

### 3.4 Build e validação no Linux

O ambiente pretendido é Linux Mint, mas a versão instalada, ferramentas e recursos disponíveis devem ser confirmados antes de fixar comandos como padrão.

Quando a estrutura de build estiver implementada, documentar um único fluxo consolidado para configurar, compilar e testar. Ajustar comandos ao sistema real do projeto; não presumir CMake, compilador ou dependências antes da escolha técnica.

Host tests provam somente o comportamento no ambiente host. Não comprovam boot, firmware, drivers, áudio, consumo de energia, desempenho ou compatibilidade com iPod.

### 3.5 Validação no dispositivo

Somente após existir um caminho tecnicamente justificado e seguro:

- Identificar exatamente o modelo/revisão suportado.
- Registrar o commit e hash do artefato testado.
- Documentar ferramentas e versões.
- Manter backup verificado e procedimento de recuperação.
- Distinguir teste de leitura, teste de execução reversível e operação que grava/modifica o aparelho.
- Registrar passos, resultado esperado, resultado observado, logs, limitações e possíveis regressões.
- Não generalizar o resultado de uma unidade para todos os iPods Classic.

Nenhum teste de escrita/flash deve ser proposto como etapa rotineira do protótipo host.

## 4. Estados oficiais de implementação

Usar estes rótulos nos relatórios e inventários:

- **Planejado:** ainda não implementado.
- **Em pesquisa:** fontes, requisitos ou viabilidade estão sendo investigados.
- **Em auditoria:** comportamento/código existente está sendo analisado.
- **Em desenvolvimento:** implementação em andamento.
- **Implementado:** código existe, mas validação pode estar pendente.
- **Testado no host:** teste pertinente foi executado no host e passou; informar comando e ambiente.
- **Validado em integração host:** componentes integrados foram exercitados no host.
- **Validado no dispositivo:** comportamento foi testado no modelo físico identificado; informar evidência.
- **Concluído:** critérios de aceitação e validação exigida para o bloco foram atendidos.
- **Bloqueado:** existe impedimento concreto; registrar causa e condição para desbloqueio.

Não promover automaticamente um estado para o seguinte. Código implementado não é código testado; teste host não é teste de dispositivo.

## 5. Percentuais de progresso

Não publicar um percentual geral único de “quanto do sistema operacional está pronto”. Antes da validação do hardware e da estratégia de execução, esse número seria enganoso.

Usar percentuais apenas para um conjunto delimitado de tarefas com denominador explícito:

`progresso = (itens concluídos / total de itens definidos) × 100`

Regras:

- O conjunto de itens deve ser definido antes de calcular o percentual.
- Cada item só conta como concluído quando seu critério de aceitação e validação forem atendidos.
- Itens implementados, mas não testados, aparecem como implementados/pendentes e não como concluídos quando o critério exige teste.
- Sempre mostrar fração e escopo: por exemplo, “3/8 critérios da fase host = 37,5%”.
- Não somar percentuais de fases diferentes nem apresentar média simples como progresso global.
- Não alterar o denominador retroativamente para inflar o número; se o escopo mudar, explicar a mudança e recalcular a série.
- Pesquisa, protótipo, integração e validação física devem ter métricas separadas.
- Se não houver uma contagem útil, usar estados textuais em vez de inventar porcentagem.

### Retrato atualizado em 2027-01-02

| Área | Estado | Progresso mensurável |
|---|---|---|
| Base documental e estrutura inicial | Implementada como scaffold | 3/3 entregas iniciais documentais/estrutura concluídas; não representa software funcional |
| Pesquisa upstream e especificação host | Concluída como bloco documental | 4/4 entregas do sub-bloco de pesquisa/especificação; não inclui identificação física nem execução de código |
| Identificação da unidade | Bloqueada até a compra | Sem percentual confiável |
| Protótipo host — Fase 1 | Especificado, ainda não implementado | 0/8 critérios de aceitação implementados e validados |
| Integração com iPod | Não iniciada | Não aplicável |
| Firmware/bootloader | Sem decisão e fora do escopo atual | Não aplicável |
| Recursos de biblioteca e áudio | Planejados, sem implementação funcional no iPod OS | Não aplicável |

O “3/3” acima mede somente o bloco de preparação inicial do repositório, não a conclusão da Fase 0 nem do produto. O checklist canônico e seus critérios permanecem no [ROADMAP.md](ROADMAP.md).

## 6. Inventário atual do iPod OS

Este inventário é um retrato inicial. Auditar os arquivos vivos antes de mudar qualquer item.

### Documentação e estrutura

- Repositório público com licença MIT.
- README, contribuição, roadmap, decisões, arquitetura, notas de hardware, estratégia de testes e auditoria de referências.
- Estrutura de diretórios preparada para core, UI, navegação, áudio, armazenamento, drivers e plataforma.
- Diretórios de código ainda são scaffolding/README placeholders; não equivalem a módulos implementados.
- Auditoria de Pulso360 e CineVerse documentada em `docs/REFERENCE_AUDIT.md`.
- Pesquisa técnica inicial de Rockbox, RepriseOS e especificações Apple documentada em `docs/UPSTREAM_RESEARCH.md`.
- Especificação do protótipo host documentada em `docs/HOST_PROTOTYPE_SPEC.md`.

### Código e recursos executáveis

- Não há sistema inicializável, firmware ou bootloader implementado.
- Não há protótipo host funcional validado.
- Não há driver de Click Wheel, display, armazenamento ou áudio.
- Não há biblioteca musical funcional, decoder integrado ou persistência funcional do iPod OS.
- Não há testes automatizados de implementação executados para o iPod OS.
- Compatibilidade com qualquer modelo de iPod não foi demonstrada.

### Hardware e ambiente

- O usuário ainda vai comprar o iPod; não existe dispositivo físico disponível.
- O alvo pretendido é um iPod Classic de 120 GB; a Apple identifica esse modelo como A1238 (setembro de 2008), mas a unidade ainda não foi comprada e a revisão física não foi verificada.
- Linux Mint é o ambiente de desenvolvimento pretendido; confirmar versão, máquina e ferramentas ao iniciar o bloco de build.
- Nenhum backup de iPod ou procedimento de recuperação foi testado, pois o aparelho ainda não foi adquirido.

## 7. Roadmap e ordem recomendada

O plano detalhado e seus critérios de saída ficam em [ROADMAP.md](ROADMAP.md). Ordem recomendada:

1. Fechar a metodologia, documentação de status e continuidade.
2. Pesquisa inicial de Rockbox, RepriseOS e especificações Apple registrada em [UPSTREAM_RESEARCH.md](UPSTREAM_RESEARCH.md).
3. Especificação inicial do protótipo host registrada em [HOST_PROTOTYPE_SPEC.md](HOST_PROTOTYPE_SPEC.md).
4. Executar prova de toolchain/build e escolher linguagem e renderer para o host.
5. Implementar eventos lógicos e regras de navegação.
6. Implementar menu/navigation e testes unitários no host.
7. Implementar modelos de tela, layout compacto e renderer host.
8. Prototipar modelos de biblioteca e estado de reprodução com dados de teste, sem alegar áudio real no iPod.
9. Após a compra, identificar o hardware e reavaliar a viabilidade de runtime/firmware.
10. Só então decidir se o projeto será uma aplicação sobre firmware existente, firmware alternativo, extensão ou substituição mais profunda.
11. Integrar recursos de dispositivo de forma incremental, com testes e recuperação documentados.

A ordem pode mudar se a auditoria revelar um bloqueio técnico ou uma oportunidade fundamentada. Registrar a justificativa em [DECISIONS.md](DECISIONS.md).

## 8. Relatórios de bloco

Ao concluir cada bloco, relatar de forma consolidada:

- Objetivo e escopo.
- Arquivos criados/alterados e motivo.
- Funcionalidades implementadas e integração realizada.
- Testes executados, comandos e resultados reais.
- O que não foi testado e por quê.
- Limitações, riscos e regressões conhecidas.
- Estado atualizado e percentuais delimitados.
- Commit/branch e verificação no GitHub.
- Próximo bloco recomendado.
- Comando único de validação do usuário, quando aplicável.

Nunca afirmar que algo foi executado, testado, publicado ou validado sem evidência.

## 9. Continuidade entre conversas — handoff obrigatório

No começo de uma nova conversa ou retomada após interrupção:

1. Ler este arquivo inteiro e os documentos vinculados relevantes.
2. Auditar a branch/HEAD/commits atuais do GitHub antes de propor ou realizar mudanças.
3. Buscar os arquivos atuais e SHAs dos arquivos que serão alterados.
4. Verificar se o usuário comprou o iPod e se há novas informações de modelo/hardware; não presumir.
5. Confirmar o último bloco realmente concluído e o resultado da última validação do usuário.
6. Comparar este snapshot com o repositório vivo e corrigir divergências.
7. Identificar trabalho parcial, bloqueios, riscos e o próximo bloco.
8. Não repetir trabalho concluído nem remover implementações funcionais.
9. Planejar um bloco integrado, implementar, testar e documentar.
10. Atualizar este arquivo, roadmap, decisões e changelog quando aplicável.
11. Entregar relatório consolidado e instrução de validação.

### Mensagem de retomada

Se o limite de conversa acabar, a próxima sessão deve começar por esta instrução:

> “Estamos continuando o iPod OS. Leia integralmente docs/PROJECT_STATUS.md e os documentos vinculados. Audite o estado atual do repositório GitHub e a branch antes de alterar qualquer arquivo. Compare o estado vivo com o handoff, preserve tudo que já funciona, confirme a última validação real e continue a partir do próximo bloco pendente. Não recomece o projeto nem invente progresso.”

**Este documento não substitui a auditoria do repositório. Não iniciar do zero, não confiar cegamente neste snapshot e não confundir planejamento com implementação.**
