# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 23:00** · publicado em **29/12/2026 22:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 23:00 · sessao 5bf6147511cb · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir os dois bloqueios e rodar a suite inteira | onde: app/templates/folha/gestao.html:191

### 1. Aval, item por item

- **(1) Cumprido.** Hora cinza, data e ano quando necessários, avisos no title e uso da foto mais antiga. `app/folha/views_gestao.py:319`
- **(2) Cumprido.** Saíram os dois Raio-X, Mais, legenda e os três quadros. Motivo, Situação e Dias permanecem como informações da pessoa. O endereço com saldo conserva uma etiqueta removível. `app/folha/views_gestao.py:337`, `app/templates/folha/_gestao_barra.html:7`
- **(3) Cumprido.** Seis blocos ordenados, grade de larguras iguais, zeros inertes e tabela abaixo. `app/templates/folha/_gestao_lista.html:7`
- **(4) Cumprido.** Ver em colunas à direita e Situação somente em colunas. `app/templates/folha/_gestao_empresa.html:9`, `app/folha/views_gestao.py:304`
- **(5) Cumprido.** PDF de 128 × 30 px acompanha o bloco e desaparece em colunas. `app/templates/core/_filtro_campos.html:138`
- **(6) Cumprido pelo código.** As três formas recebem a classe e a L9 foi emendada. `app/templates/core/_btn_pdf.html:34`, `app/docs/LEIS-UI.md:118`
- **(7) Parcial — bloqueio 1.** Se a geração termina e a releitura do histórico falha, o erro é silenciado. A versão anterior pode continuar aparecendo como vigente na gaveta após a geração da nova. `app/templates/folha/gestao.html:191`
- **(8) Parcial — bloqueio 2.** Quem edita e vê Folha, mas não acessa Configurações, perde o caminho direto que tinha para Rubricas. As portas antigas existem, mas perderam a entrada pela Folha habitual. `app/folha/views_gestao.py:239`, `app/core/views_config.py:35`, `app/templates/core/config/hub.html:58`

### 2. Os seis blocos

- Somam Falta resolver em cada empresa e em Todas, sem Responsável escolhido. Com Responsável escolhido, somam a pílula dele, conforme D-3. A conta é a mesma de `recortar`. `app/folha/retrato_folha.py:1078`, `app/folha/tests/test_gestao_folha.py:149`
- Os números informados no caso de origem somam 336. A conferência com a foto real permanece [nao verificado].
- `tipo` antigo abre o primeiro bloco correspondente e desaparece dos filtros. `aberto` explícito prevalece. Bloco vazio fica recolhido. Busca, Entram e Rescisão mostram a lista direta. `app/folha/views_gestao.py:79`, `app/folha/views_gestao.py:266`
- `saldo` continua restringindo pessoas e pode ser retirado pela etiqueta Dias. `app/folha/retrato_folha.py:552`, `app/templates/folha/_gestao_barra.html:7`

### 3. PDF

- Bloco aberto leva todos os tipos dele e todas as páginas. Recolhido leva o recorte integral. O endereço antigo é normalizado pela tela antes de construir o PDF. `app/folha/views_gestao.py:309`, `app/folha/tests/test_gestao_folha.py:839`
- O papel lê os mesmos filtros e identifica o motivo correto. `app/folha/views_retrato.py:418`, `app/folha/views_retrato.py:443`

### 4. Histórico

- O juiz continua sendo `anotar_vigencia` e `so_vigentes`. O segundo SELECT busca todas as tentativas das competências representadas, inclusive fora das 200 primeiras. Nenhuma versão antiga é eleita por causa do corte. `app/folha/services/exportacoes.py:17`, `app/folha/models.py:305`
- As palavras vale, substituída e invalidada seguem D-7b. Sem cópia aparece sem link. `app/folha/services/exportacoes.py:29`, `app/templates/folha/_gestao_txts.html:25`
- **Fila 1.** No histórico geral falta desempate por PK antes do limite. Num empate na fronteira das 200, a competência pode desaparecer da lista se a vigente ficar fora da primeira consulta. `app/folha/services/exportacoes.py:14`, `app/folha/models.py:322`

### 5. Permissão

- Histórico exige `ver_folha`. Empresa inexistente, inativa ou de diagnóstico recebe 404 na consulta individual. O seletor de empresas é geral. `app/folha/views_gestao.py:375`, `app/colaboradores/queries.py:83`
- As duas rotas de download continuam exigindo `ver_folha`. A exposição das tentativas anteriores é a autorizada no item 7. `app/folha/views.py:668`, `app/folha/views.py:961`

### 6. Trocas parciais

- A troca comum preserva o campo de busca. Pedidos cruzados são protegidos por `hx-sync` e pela comparação do XHR. `app/templates/folha/gestao.html:7`, `app/templates/folha/gestao.html:85`
- **Fila 2.** Quando PDF ou Situação entra ou sai por troca parcial, `replaceWith` destrói os campos, podendo perder foco, digitação pendente e clique. A troca de modo pelo link normal faz navegação inteira. `app/templates/folha/gestao.html:100`, `app/templates/folha/_gestao_empresa.html:9`

### 7. Botão PDF

- A regra vence a azul, inclusive no hover, preserva o estado desligado e não altera padding, altura ou tamanho de fonte. Afeta somente a classe PDF. `app/static/css/hasner-ponto.css:368`, `app/static/css/hasner-ponto.css:389`, `app/static/css/hasner-ponto.css:554`
- Medição em todas as telas, barra escura, impressão e celular [nao verificado].

### 8. Rubricas

- O Voltar funciona para Configurações ou Folha, conforme o direito existente. `app/templates/folha/rubricas_quadro.html:4`
- A combinação de direitos que causa o bloqueio 2 é possível e consta do teste. Quantas contas reais a possuem [nao verificado]. `app/folha/tests/test_gestao_atalhos.py:149`

### 9. Entre merge e recarga

- As chaves novas dos templates são opcionais e as rotas já existem. Não identifiquei quebra por variável ou rota ausente nessa combinação. Execução dessa transição [nao verificado]. `app/templates/core/_filtro_campos.html:117`, `app/folha/urls.py:24`

### 10. Conta e teto

- Pela alteração fornecida, o cálculo, a classificação, a gravação e o nome canônico do TXT foram preservados. `app/folha/views.py:269`, `app/folha/views.py:341`, `app/folha/export.py:590`
- Histórico sem consulta por linha. O teste exige duas consultas tanto para uma quanto para cinco competências. `app/folha/tests/test_gestao_folha.py:422`
- Teto informado de 198/220 linhas de produto e 349/350 de teste. A cópia não contém metadados Git para conferência independente [nao verificado]. [nao verificado]

### 11. Testes e prova [nao verificado]

- Os três testes acertados acompanham a mudança de interface e conservam as verificações centrais de aprovação, reabertura e PDF. `app/folha/tests/test_gestao_atos.py:148`, `app/folha/tests/test_smoke_gestao_atos.py:49`, `app/folha/tests/test_retrato_pdf.py:363`
- **Fila 3.** O teste auxiliar de Situação passou a recalcular as contagens diretamente, e a sonda de clique passou a ler o href. Houve redução pontual de cobertura da interface. `app/folha/tests/test_gestao_situacao.py:74`, `app/folha/tests/test_smoke_gestao_folha.py:206`
- O x_4 informa a queda dos 14 defeitos, incluindo m9 e m13 na segunda rodada. O motivo exato de cada falha, sem os erros completos, permanece [nao verificado].
- O x_9 informa 178 testes da Folha e 121 de fonte verdes. Suite inteira do novo topo ainda pendente [nao verificado]. [nao verificado]

## 29/12 22:59 · sessao 50719966a313 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: voltar ao dono, suíte inteira no topo novo, bateria de selos e leitura final | onde: app/colaboradores/services/desligamento.py:213,268

### 1. Data envelhecida

- O conserto fecha o ponto 1 de x_6 com o servidor atualizado. Qualquer data preenchida em página de ontem provoca recusa, mesmo quando ainda seria futura. Vale nas duas telas. `app/colaboradores/services/desligamento.py:213-215`
- Data vazia no cadastro também provoca recusa após a virada. Na gaveta, continua obrigatória. `app/folha/views_rescisao.py:211`

### 2. Confirmação ausente

- Página nova com JavaScript funciona. Sem JavaScript, envia `confirmado` vazio e recebe recusa. Com o script antigo em memória, a função ausente impede o envio. `app/templates/colaboradores/_desligar_form.html:6-8`
- **Fila 1.** Pedido sem o campo permanece aceito. Conserva a compatibilidade com o cadastro antigo, inclusive sua falha anterior de confirmação, e alcança a porta nova. Nenhuma página nova normal omite esse campo. `app/colaboradores/services/desligamento.py:212-217`, `x_6_laudo_final.md`, item 3.

### 3. Correspondência entre aviso e ato

- Espaços comuns nas extremidades, barra vertical e acentos conferem. A comparação é do texto inteiro. Data vazia no cadastro representa hoje. `app/templates/core/_dialogo.html:229-235`, `app/colaboradores/services/desligamento.py:65,91,214`
- **Fila 2.** JavaScript `trim()` e Python `strip()` diferem para alguns caracteres Unicode. A divergência provoca recusa. `app/templates/core/_dialogo.html:230`, `app/colaboradores/services/desligamento.py:214`
- **Bloqueio 1.** Motivo com 201 letras passa pelo formulário, pela confirmação e pelo juiz, mas ultrapassa o campo de 200 caracteres do PostgreSQL. A gravação falha sem tratamento dessa exceção. Defeito herdado do cadastro que agora alcança a gaveta. `app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:91,217-219,240,268`, `app/config/settings/saas.py:85`

### 4. Recuperação após recusa

- A gaveta devolve a posição atualizada com a mensagem de recusa e formulário vazio. O cadastro retorna à edição com mensagem de erro. Basta preencher novamente e confirmar. `app/folha/views_rescisao.py:218-222`, `app/templates/folha/_rescisao_previa.html:10`, `app/colaboradores/views.py:1750`, `app/core/respostas.py:173-195`
- **Fila 3.** Alterar campos por Tab continua possível. Mudança da data ou do motivo conferido provoca recusa. `app/templates/core/_dialogo.html:159,231,276`, `app/colaboradores/services/desligamento.py:213`

### 5. Clique duplo

- **Fila 4.** A sonda nas duas larguras é inconclusiva na gaveta. Todos os retângulos do botão começam fora da área visível. A gaveta nasce deslocada horizontalmente e tem transição de abertura. As medidas não comprovam a posição final. `x_4_prova.txt:13-18`, `app/templates/core/_drawer_generico.html:4,22`
- No servidor, repetição de desligamento efetivado é recusada e agendamento idêntico não grava novamente. `app/colaboradores/services/desligamento.py:64,164-181,237-239`
- **Fila 5.** Enter segurado continua podendo responder à confirmação, cujo foco nasce no Sim. `app/templates/core/_dialogo.html:195`

### 6. Confirmação da casa

- A caixa desconectada do documento passa a cancelar em todas as telas. Bater ponto conserva sua exceção. As demais mudanças específicas dependem de `data-desligamento`. `app/templates/core/_dialogo.html:184,249-252,272-276`, `app/templates/ponto/bater_ponto_v2.html:359`

### 7. Comboio e permissões

- O encaixe está coerente. A Folha abre a rota existente de rescisão, e o novo POST devolve a posição ao mesmo conteúdo da gaveta. `app/templates/base.html:141`, `app/folha/views_gestao.py:243`, `app/folha/urls.py:13-24`, `app/templates/colaboradores/_desligar_form.html:5`
- Visibilidade e permissões são conferidas novamente sob trava. TXT continua exigindo `editar_folha`. O executor permanece único. `app/folha/views_rescisao.py:184-215,289-298`, `app/colaboradores/services/desligamento.py:161-181`
- A regra de TXT e HE permanece conforme o diff fornecido. Sem TXT usa a saída vigente e a consulta em lote. `app/folha/services/rescisao.py:49-82`, `app/folha/services/rescisao_veredito.py:112,151-154`
- A comparação independente com a base pelo Git ficou [nao verificado]. A cópia não contém metadados Git.

### 8. Testes [nao verificado]

- Os seis defeitos foram capturados por R3 e R6 segundo o placar. A alteração individual plantada e sua mensagem de falha estão [nao verificado]. `x_4_prova.txt:3-9`
- Navegador e banco usam o mesmo formato de confirmação. R3 também confere que a recusa preserva o registro. `app/folha/tests/test_rescisao_ato_unico.py:72,164-166,244,257`
- **Fila 6.** R6 intercepta o envio. Continua faltando prova integral de navegador até banco. `app/folha/tests/test_rescisao_ato_unico.py:228-231`
- **Fila 7.** Linha de aviso ao DP pendente. `x_6_laudo_final.md`, item 6.

### 9. Merge, recarga e volta atrás

- A rota ausente esconde o formulário da gaveta antes da recarga. `app/templates/folha/_rescisao_posicao.html:102-105`
- **Bloqueio 2.** Cadastro com template novo e servidor antigo, inclusive após reversão, pode apresentar ontem no aviso e gravar hoje. O servidor anterior ignora `confirmado`. O conserto depende do código Python atualizado. `app/templates/core/_dialogo.html:229-235`, `app/colaboradores/views.py:1750-1752` (base, x_1).
- **Fila 8.** Página antiga recebendo a gaveta nova impede o envio silenciosamente. `app/templates/colaboradores/_desligar_form.html:6`

Suíte inteira do topo novo, bateria de selos e leitura final ainda pendentes. `x_9_suite.txt:5` e [nao verificado]. [nao verificado]

## 29/12 22:54 · sessao b4989bc59b4f · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda de classificação abaixo | onde: app/chamados/services/resolver.py:191 e app/chamados/juizes.py:1628

## A. De onde podem sair os 51

Inconsistências por posto conta **furos de batida na ata**. A Resolver conta **chamados com ação atribuída**, descontando competências já entregues. São universos diferentes. `app/ponto/worklist.py:11-76`, `app/chamados/services/resolver.py:42-56`, `app/chamados/services/resolver.py:191-196`.

Pelo anexo x_2, os 449 chamados se repartem em 238 para Resolver, 160 para Cobrar e 51 ausentes dos dois lados. A composição dos 51 permanece [nao verificado].

| Diferença | Exemplo hipotético | Código |
|---|---|---|
| Chamado arquivado | Turno incompleto silenciado até uma data futura. | `app/chamados/services/verbos.py:48-51` |
| Chamado histórico | Turno incompleto cujo prazo de arquivamento venceu. | `app/chamados/services/verbos.py:13-15` |
| Competência entregue | Saída faltante em competência com TXT vigente ou marcada como paga fora do sistema. | `app/chamados/juizes.py:2798-2837`, `app/folha/services/competencia_paga.py:58-62` |
| Fotografia desatualizada | Chamado acionável ausente da fotografia, enquanto a ata já mostra o furo. | `app/chamados/services/resolver_lavrado.py:20-46`, `:109-136` |
| Período | Furo anterior ao período inicial da Resolver. | `app/chamados/views_resolver.py:125-139` |
| Dia desconhecido | A worklist encontrou a data em `pendentes`, mas o juiz da data devolveu `None`. | `app/ponto/worklist.py:59-65`, `app/core/filtro.py:206-212` |
| Posto diferente | Escala ativa aponta para posto A e cadastro atual aponta para posto B. | `app/ponto/worklist.py:55-57`, `app/chamados/services/resolver.py:59-70` |
| Empresa selecionada | Furo de uma pessoa da empresa B quando a Resolver está filtrada pela empresa A. | `app/chamados/services/resolver.py:105-109` |

**Eliminações importantes para a contagem específica dos 51:**

- Período, busca, empresa selecionada e posto selecionado foram retirados na sonda anterior. Portanto, esses filtros não explicam os 51 daquela execução. `app/chamados/views_resolver.py:114-139`, anexo x_1.
- Os dois módulos da worklist, `turno_aberto` e `entrada_bloqueada_turno_aberto`, pertencem ao motivo Batida e são acionáveis. `app/chamados/catalogo/premissa.py:22`, `app/chamados/catalogo/modulos.py:207-210`, `app/chamados/catalogo/natureza.py:18-38`.
- Ambas as fontes usam os estados `aberto`, `em_analise` e `registrado`. O estado `registrado`, isoladamente, não exclui um chamado da Resolver. `app/chamados/catalogo/motor.py:24`, `app/ponto/worklist.py:46-48`, `app/chamados/services/painel.py:153-155`, `app/chamados/services/verbos.py:44-52`.
- Não existe exclusão automática de empresas inativas nem de pessoas sem posto na montagem integral da lista Resolver. `empresas_visiveis()` limita as opções do filtro. A worklist também aceita posto vazio. `app/chamados/views_resolver.py:114-123`, `app/chamados/services/resolver.py:59-70`, `app/colaboradores/queries.py:83-92`, `app/ponto/worklist.py:96`.
- O vínculo fora da vigência é examinado pelo leitor da célula utilizado pela worklist. `app/escala/services/leitor_celula.py:524-530`, `app/ponto/worklist.py:23-25`.

Os **104 sem correspondência no mesmo dia e posto** constituem outra comparação do anexo x_2. A divergência de posto ou de dia pode explicar parte desse número, mesmo quando o chamado aparece na Resolver. `app/ponto/worklist.py:55-76`, `app/chamados/services/resolver.py:59-70`, `:95-102`.

## B. Quando a ausência seria defeito

O juiz que responde se alguém precisa agir sobre determinado dia é `tarefa_do_dia`, C19. Ele identifica a ação, o responsável e a porta disponível. `app/chamados/services/tarefa_do_dia.py:1-27`, `:45-58`, `:1300-1311`.

| Causa | Julgamento pelo código |
|---|---|
| Fotografia omite chamado que a leitura viva considera acionável e cuja competência não foi entregue | Candidato direto a defeito da Resolver. `app/chamados/services/lista_resolver_lavrada.py:138-155` |
| Arquivado ou histórico | Exclusão prevista, mas pode esconder um problema ainda pendente. O arquivamento preserva o furo e a apuração. `app/chamados/management/commands/arquivar_prescritos.py:1-7` |
| Competência entregue | Exclusão prevista da lista. Ainda pode existir uma correção que dependa do DP. A própria Resolver encaminha o contador à Central. `app/chamados/views_resolver.py:38-40`, `:288-291` |
| Isenção de ponto, competência trancada sem toque posterior ou marco ainda não vencido | Nenhuma ação exigível segundo o C19. `app/chamados/services/tarefa_do_dia.py:229-257`, `:325-327` |
| Ausência aguardando documento ou decisão | Existe ação do colaborador ou do administrador, respectivamente. `app/chamados/services/tarefa_do_dia.py:328-336` |

Uma diferença importante é a resposta validada cujo efeito ainda falta. O C19 prevê a tarefa `materializar`, atribuída ao **sistema**. Mandar o colaborador responder novamente seria inadequado. `app/chamados/services/tarefa_do_dia.py:184-192`.

Quantos dos 51 ainda exigem ação humana ou do sistema? [nao verificado].

## C. As 35 perguntas nas disputas fechadas

### O caminho que permite fechar antes de gravar

**Encontrei a condição que permite esse estado.**

1. O materializador seleciona perguntas com validação, instante de resposta e sem carimbo de materialização. `app/chamados/services/materializacao.py:2445-2458`.
2. O C6 considera a pergunta morta assim que encontra a validação vigente. `app/chamados/juizes.py:1626-1629`.
3. O C7 permite fechar a disputa quando nenhuma pergunta está viva e nenhuma resposta aguarda veredito. `app/chamados/models.py:2149-2158`.
4. A própria cauda do materializador utiliza o C7 para fechar a disputa. `app/chamados/services/materializacao.py:2348-2379`.
5. O fechamento dispara o S144, que tenta carimbar as perguntas restantes somente quando o juiz confirma a materialização de fato. Uma reprovação deixa a pergunta sem carimbo. `app/chamados/signals.py:162-183`, `app/chamados/services/materializacao.py:2621-2634`.

Portanto, uma disputa pode fechar por **veredito** mesmo quando a validação ainda não produziu o efeito esperado. `app/chamados/juizes.py:1628`, `app/chamados/models.py:2313`.

Existe uma proteção posterior para a resposta de hora cuja gravação foi recusada com motivo registrado. Ela devolve a validação ao administrador e pode reabrir a disputa. Isso tem escopo específico. `app/chamados/services/validacao.py:199-208`, `:248-270`, `:874-897`.

### Motivos de fechamento registrados

| Motivo | Significado |
|---|---|
| `veredito` | C6 e C7 liberaram o fechamento. |
| `vazia` | A disputa não tinha perguntas ao fechar. |
| `admin_encerra` | Administrador encerrou perguntas com motivo registrado. |
| `desligamento` | Encerramento pela cascata do desligamento. |
| `competencia_trancada` | Fechamento autorizado pela competência trancada. |
| Vazio | Fechamento legado sem motivo estruturado registrado. |

Fonte dos seis estados: `app/chamados/models.py:2024-2056`. A migração admite o legado vazio. `app/chamados/migrations/0049_disputa_motivo_fechamento.py:15`.

### Pode ter dinheiro em jogo?

**Pode.** Uma validação que não gerou a batida esperada pode deixar o turno incompleto. O catálogo de recusas reconhece inclusive situações em que o turno incompleto deixa de contar horas ou abonos. `app/chamados/catalogo/recusa.py:78-84`.

Há também situações em que:

- A batida esperada já existe e a validação não precisa criar outra. `app/chamados/juizes.py:830-865`.
- A resposta é uma escolha que resolve sem produzir batida. `app/chamados/services/materializacao.py:2514-2517`.
- A gravação foi recusada para preservar a marcação existente. `app/chamados/services/materializacao.py:969-980`.
- Falta conferir a data ou o tipo da marcação, corrigir o cadastro ou aguardar a solução de Declarado × Gravado. `app/chamados/services/materializacao.py:2218-2250`, `app/chamados/services/explicador.py:113-148`.

Quantas das 35 efetivamente provocaram pagamento a menor? [nao verificado].

### Onde aparece hoje

- **Central, modal do fio do colaborador, detalhes do chamado.** O explicador exibe “Já validada”, “Não gravado”, a causa e quem resolve. `app/chamados/services/fio.py:685-711`, `app/templates/chamados/partials/modal_fio.html:483-491`.
- **Histórico do fio.** Mostra a informação de disputa fechada. `app/templates/chamados/partials/modal_fio.html:422-428`.
- **Painel situacional, aba Falta materializar.** O relatório seleciona disputas abertas, portanto exclui as 35 perguntas em disputas fechadas. `app/colaboradores/views.py:3378-3387`, `app/chamados/relatorios_disputa.py:47-50`.
- **Administração de disputas.** Também lista somente as abertas. `app/chamados/views_disputa_admin.py:43-50`.

Uma tela que reúna exatamente o estoque das 35 perguntas fechadas sem materialização [nao verificado].

## D. Sonda de classificação

Para E, a ordem exclusiva será competência paga na fonte da tela, outro motivo, fora do universo vivo, sem verbo, arquivado, histórico, divergências entre a fotografia e a leitura viva. O saldo entra em `sem_causa`. As regras vêm de `app/chamados/services/resolver.py:42-56`, `:112-115`, `:182-196`.

Para D, a sonda usa o motivo de fechamento registrado, a competência do dia da pergunta e o juiz oficial de exportação K6. O mês corresponde à janela da competência da empresa atual. `app/chamados/models.py:2053-2056`, `app/chamados/juizes.py:373-377`, `app/ponto/services/fechamento.py:2011-2018`, `app/folha/export.py:724-762`.

Ela também conta testemunhas de materialização e recusas registradas, usando os leitores da casa. `app/chamados/juizes.py:765-768`, `app/chamados/services/materializacao.py:921-934`, `:2627-2633`.

O prazo máximo programado é de 52 segundos. O tempo efetivo em produção está [nao verificado]. O invólucro `wraps` apenas captura os argumentos entregues à função real que separa os casos pagos.

```python
# CENTRAL-DE-ACAO-LISTA-F5
# bash bin/sonda_leitura.sh <arquivo.py>
# Entrada: bin/sonda_leitura.sh:239
# Leitura executada pelo shell Django.

import signal
from collections import Counter
from functools import lru_cache
from time import monotonic
from types import SimpleNamespace
from unittest.mock import patch

inicio = monotonic()


def limite(signum, frame):
    raise SystemExit("Prazo atingido. Sonda incompleta.")


signal.signal(signal.SIGALRM, limite)
signal.setitimer(
    signal.ITIMER_REAL,
    max(0.001, 52 - (monotonic() - inicio)),
)

from django.db import connection, transaction
from django.db.models import Count, Q
from django.utils import timezone

from chamados.catalogo.modulos import (
    MOTIVO_BATIDA,
    motivo_do_modulo,
)
from chamados.catalogo.recusa import traduzir_recusa
from chamados.juizes import (
    _dia_de_turno_da_pergunta,
    _pergunta_materializada_de_fato,
    chamados_de_folha_paga,
    pergunta_respondida,
)
from chamados.models import (
    DecisaoPergunta,
    DisputaSupervisao,
    PerguntaDisputa,
)
from chamados.services import resolver, resolver_lavrado
from chamados.services.materializacao import (
    ACAO_PAR_RECUSADO_NO_FECHO,
    perguntas_prontas_da_disputa,
)
from chamados.services.verbos import ARQUIVADO, HISTORICO
from chamados.views_resolver import _leitura_get
from colaboradores.queries import empresas_visiveis
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto.services.fechamento import competencia_do_fato
from ponto.worklist import coletar_gaps_dp, agrupar_por_posto


@lru_cache(maxsize=None)
def exportada(empresa_id, mes, ano):
    # app/folha/export.py:724
    return int(competencia_entregue(empresa_id, mes, ano))


def contar_d(agora):
    # Mesmo universo da sonda anterior.
    # app/chamados/services/materializacao.py:2450
    prontas = perguntas_prontas_da_disputa(
        SimpleNamespace(perguntas=PerguntaDisputa.objects.all())
    )

    abertas = Q(disputa__fechada_em__isnull=True)
    saldo = prontas.aggregate(
        total=Count("pk"),
        abertas=Count("pk", filter=abertas),
        disputas_abertas=Count(
            "disputa_id", filter=abertas, distinct=True
        ),
    )

    fechadas = list(
        prontas.filter(disputa__fechada_em__isnull=False)
        .select_related(
            "disputa__colaborador__empresa",
            "disputa__chamado",
            "chamado_destino",
            "celula",
        )
        .prefetch_related("decisoes")
    )

    assert len(fechadas) == saldo["total"] - saldo["abertas"]

    print(
        f"D universo_total={saldo['total']}"
        f" abertas={saldo['abertas']}"
        f" disputas_abertas={saldo['disputas_abertas']}"
        f" fechadas={len(fechadas)}"
        f" disputas_fechadas={len({p.disputa_id for p in fechadas})}",
        flush=True,
    )

    motivos = dict(DisputaSupervisao.MOTIVOS_FECHAMENTO)
    grupos = Counter()
    evidencias = Counter()
    recusas = Counter()

    for p in fechadas:
        d = p.disputa
        motivo = d.motivo_fechamento

        # app/chamados/models.py:2053-2056
        if not motivo:
            motivo = "legado_sem_motivo"
        elif motivo not in motivos:
            motivo = "motivo_desconhecido"

        # Conversa nao tem competencia de turno.
        # app/chamados/juizes.py:373
        dia = _dia_de_turno_da_pergunta(p)

        if dia is None:
            mes, ano, entregue = 0, 0, -1
        else:
            mes, ano = competencia_do_fato(d.colaborador, dia)
            entregue = (
                exportada(d.colaborador.empresa_id, mes, ano)
                if d.colaborador.empresa_id is not None
                else -1
            )

        grupos[motivo, ano, mes, entregue] += 1

        # Valida a leitura atual do ato e a testemunha real.
        # app/chamados/models.py:5161
        # app/chamados/juizes.py:765
        leitura = DecisaoPergunta.composta(p, agora=agora)

        evidencias["validacao_vigente"] += int(
            leitura.validada_em is not None
        )
        evidencias["resposta_com_texto_vigente"] += int(
            pergunta_respondida(leitura)
        )
        evidencias["juiz_confirma_materializacao"] += int(
            _pergunta_materializada_de_fato(p, agora=agora)
        )
        evidencias["pendencia_admin_registrada"] += int(
            bool(p.pendencia_admin)
        )

        # app/chamados/catalogo/recusa.py:96
        if p.recusa_motivo.strip():
            codigo, _, _ = traduzir_recusa(p.recusa_motivo)
            recusas[codigo] += 1
        else:
            recusas["SEM_MOTIVO_REGISTRADO"] += 1

    ids = [p.pk for p in fechadas]

    # Trilhas existentes. Conta perguntas distintas.
    # app/chamados/services/materializacao.py:921-934
    # app/chamados/services/materializacao.py:2627-2633
    auditoria = LogAuditoria.objects.filter(
        modelo="PerguntaDisputa",
        objeto_id__in=ids,
    )

    for acao in (
        "veto_competencia_do_fato",
        ACAO_PAR_RECUSADO_NO_FECHO,
    ):
        n = (
            auditoria.filter(acao=acao)
            .order_by()
            .values("objeto_id")
            .distinct()
            .count()
        )
        print(f"D trilha_{acao}={n}", flush=True)

    for (motivo, ano, mes, entregue), n in sorted(grupos.items()):
        print(
            f"D motivo={motivo} ano={ano} mes={mes}"
            f" exportada={entregue} n={n}",
            flush=True,
        )

    for chave, n in sorted(evidencias.items()):
        print(f"D {chave}={n}", flush=True)

    for codigo, n in sorted(recusas.items()):
        print(f"D recusa={codigo} n={n}", flush=True)

    assert sum(grupos.values()) == len(fechadas)


def contar_e(agora):
    # Worklist real.
    # app/ponto/worklist.py:38-76
    gaps, sem_class = coletar_gaps_dp()
    agrupado = agrupar_por_posto(gaps)

    ids_gaps = {
        pk for _, _, _, _, pks in gaps for pk in pks
    }

    empresas = list(empresas_visiveis())
    leitura, _, _, _ = _leitura_get(
        {"ver_todos": "1"},
        agora=agora,
        empresas=empresas,
        legado=True,
    )

    # Mesmo recorte da sonda anterior.
    assert not leitura["entradas"]
    assert not leitura["empresa"]

    # Captura os casos ANTES da separacao dos entregues.
    # A funcao original continua executando normalmente.
    # app/chamados/services/resolver.py:191
    with patch.object(
        resolver,
        "separar_entregues",
        wraps=resolver.separar_entregues,
    ) as separacao:
        dados, integral = resolver_lavrado.fila(
            leitura["entradas"],
            leitura["empresa"],
            None,
            agora,
            user=None,
            empresas=empresas,
        )

        if dados is None:
            dados = resolver.fila(
                leitura["entradas"],
                leitura["empresa"],
                None,
                agora,
                user=None,
            )

        assert separacao.call_count == 1
        fonte = separacao.call_args.args[1]

    casos = {
        c["chamado"].pk: c
        for c in fonte
        if c["chamado"] is not None
    }

    por_lado = {
        lado: {
            c["chamado"].pk
            for c in resolver.do_quadro(
                dados["vivos"], lado, MOTIVO_BATIDA
            )
            if c["chamado"] is not None
        }
        for lado in resolver.LADOS
    }

    ids_resolver = por_lado[resolver.RESOLVER]
    ids_cobrar = por_lado[resolver.COBRAR]
    ausentes = ids_gaps - (ids_resolver | ids_cobrar)

    print(
        f"E gaps={sum(b['total'] for b in agrupado)}"
        f" chamados={len(ids_gaps)}"
        f" resolver={len(ids_gaps & ids_resolver)}"
        f" cobrar={len(ids_gaps & ids_cobrar)}"
        f" ausentes={len(ausentes)}"
        f" sem_classificar={len(sem_class)}"
        f" leitura_lavrada={int(integral is not None)}",
        flush=True,
    )

    # Consulta integral da particao viva.
    # Preserva os creditos entre pai e chamado-destino.
    # app/chamados/services/resolver.py:42-56
    verbos = {}
    lados_vivos = resolver.chamados_por_lado(
        agora, verbos=verbos
    )

    # Somente ausentes que o juiz vivo considera acionaveis.
    candidatos = ausentes - casos.keys()
    candidatos_vivos = resolver.casos_de_chamado({
        pk: lados_vivos[pk]
        for pk in candidatos
        if pk in lados_vivos
    })

    vivos_por_id = {
        c["chamado"].pk: c for c in candidatos_vivos
    }

    # Mesmo juiz do dia e K10 da montagem original.
    # app/chamados/services/resolver.py:95-102, 172-179
    if candidatos_vivos:
        dias = resolver._com_dia(candidatos_vivos)
        pagos_vivos = chamados_de_folha_paga(
            [c["chamado"] for c in candidatos_vivos],
            agora=agora,
            dias=dias,
        )
    else:
        pagos_vivos = set()

    ordem = (
        "folha_paga_na_fonte",
        "outro_motivo_na_fonte",
        "fora_do_universo_vivo",
        "sem_verbo",
        "arquivado",
        "historico",
        "lavra_ausente_outro_motivo_vivo",
        "lavra_ausente_folha_paga_viva",
        "lavra_ausente_acionavel_vivo",
        "sem_causa",
    )

    contagem = Counter()

    for pk in ausentes:
        caso = casos.get(pk)
        vivo = vivos_por_id.get(pk)

        if caso is not None:
            if caso["folha_paga"]:
                causa = "folha_paga_na_fonte"
            elif caso["motivo"] != MOTIVO_BATIDA:
                causa = "outro_motivo_na_fonte"
            else:
                causa = "sem_causa"

        elif pk not in verbos:
            causa = "fora_do_universo_vivo"

        elif verbos[pk] is None:
            causa = "sem_verbo"

        elif verbos[pk] == ARQUIVADO:
            causa = "arquivado"

        elif verbos[pk] == HISTORICO:
            causa = "historico"

        elif integral is not None and vivo is not None:
            if motivo_do_modulo(
                vivo["chamado"].modulo_origem
            ) != MOTIVO_BATIDA

[truncado em 20000 de 21426 caracteres]

## 29/12 22:51 · sessao 8bdafc2317ba · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/chamados/tests/test_resolver_conversa.py:104

**Diff entregue:** 19 linhas inseridas, 2 removidas, zero linhas de produto. Teto de 20 respeitado. Apenas os dois testes solicitados foram alterados. `git diff --numstat` conferido. [nao verificado]

**RED esperado [não verificado por execução]:**

- **G03** — remover `_exige_acesso` (`app/chamados/views_resolver.py:594`). O envelope agora pertence à conta autenticada. A linha 104 do teste receberá 200 em vez de 404.
- **G12** — substituir `transaction.atomic()` por `if True` (`app/chamados/views_resolver.py:603`). A linha 221 confirma a leitura dentro da falha. A linha 227 deverá cair porque o carimbo persiste.

A prova anterior de falha na renderização foi preservada (`app/chamados/tests/test_resolver_conversa.py:203`).

**Outros testes:** nenhum identificado como obsoleto na classe. Os testes de leitura efetiva já confirmam o recibo (`app/chamados/tests/test_resolver_conversa.py:74`, `:133`, `:195`, `:238`).

Certificação dos REDs e da suíte pendente pelo Code. [nao verificado]

## 29/12 22:50 · sessao a3b3d45e9d72 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: certificação pela sessão | onde: app/folha/views_gestao.py:93

**Cura entregue**

- D-1 aplicada em `app/folha/views_gestao.py:93`.
- D-2 aplicada com leitura única de `motivo_aberto` em `app/folha/views_gestao.py:303`.
- D-3 aplicada em `app/templates/folha/_gestao_barra.html:7`.

A busca nos dois arquivos não encontrou outra ocorrência ofensora aos contratos (`app/chamados/tests/test_contract_status_literal.py:41` e `app/core/tests/test_selo_volta_ao_contexto.py:288`).

**Teto pelo diff contra a BASE**

| Arquivo | Entram | Saem |
|---|---:|---:|
| app/folha/views_gestao.py | 4 | 3 |
| app/templates/folha/_gestao_barra.html | 1 | 1 |
| **Produto** | **5/8** | **4** |
| **Testes** | **0/0** | **0** | [nao verificado]

**Dois defeitos a plantar**

1. `app/folha/views_gestao.py:93`  
   Trocar `m |= {'aberto': esta_aberto}` por `m['aberto'] = esta_aberto`.  
   Derruba `test_nenhuma_tupla_literal_de_status_fora_do_catalogo` (`app/chamados/tests/test_contract_status_literal.py:50`).

2. `app/templates/folha/_gestao_barra.html:7`  
   Trocar `{% for dia in saldo_ativo %}`, `{{ dia.href }}` e `{{ dia.rotulo }}` pelas respectivas formas com `p`.  
   Derruba `test_templates_leem_a_volta_pela_tag` (`app/core/tests/test_selo_volta_ao_contexto.py:412`).

RED de origem registrado em x_2. Mutantes, suíte e comportamento no navegador [não verificado]. Nenhuma suíte ou compilação executada. [nao verificado]

## 29/12 22:49 · sessao b9cb80561a64 · O280 · construtor · origem=Code

RESUMO: achado | proximo: verificação independente, RED e mutantes | onde: app/ponto/calculador/dia_e_pares.py:16

## Entrega

- Juiz `vao_da_jornada` registrado, com herança inclusiva de seis horas. `app/ponto/turnos.py:394`, `app/core/juizes.py:217`.
- Porta nova em memória, carga em lote e recorte por competência após o julgamento. `app/ponto/calculador/dia_e_pares.py:16`, `:104`.
- Opção exclusiva de teto de 26 horas no pareador. `app/ponto/turnos.py:1194`.
- DIFF com `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:61`.
- Bateria R1–R6 escrita e pino A6 identificado como testemunha do legado. `app/ponto/tests/test_o280_bateria_da_lei.py:2359`, `:6445`, `app/ponto/tests/test_s5b_porta_unica.py:49`.

### Teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `ponto/turnos.py` | 84 |
| `ponto/calculador/dia_e_pares.py` | 118 |
| `core/juizes.py` | 1 |
| `ponto/management/commands/diff_calculador.py` | 17 |
| **Produto** | **220/220** |
| `ponto/tests/test_o280_bateria_da_lei.py` | 136 |
| `ponto/tests/test_s5b_porta_unica.py` | 24 |
| **Teste** | **160/160** | [nao verificado]

Contagem conferida pelo `git diff --numstat` contra a base indicada, incluindo separadamente as 118 linhas do arquivo novo, ainda não rastreado. `git diff --check` sem apontamentos.

## Os 20 casos pela lei

Resultados esperados inscritos na bateria. Execução [nao verificado].

| Caso | Dia e resultado pela lei | Teste | [nao verificado]
|---|---|---|
| 01. Origem | Dia 20, **364 + 290 = 654 min** | `test_o280_bateria_da_lei.py:6498` |
| 02. Madrugada | Dia 20, 525 min | `:6499` |
| 03. Madrugada | Dia 19, 523 min | `:6500` |
| 04. Virada | Dia 20, 360 min | `:6501` |
| 05. Vão inferior a 6 h | Dia 20, 540 min e 1 s | `:6502` |
| 06. Seis horas exatas | Dia 20, 540 min | `:6503` |
| 07. Seis horas e 1 s | Dia 20, 240 min. Dia 21, 299 min e 59 s | `:6504` |
| 08. Vão zero | Dia 20, 300 min, dois blocos | `:6505` |
| 09. Entrada nova comprovada | Dia 20, 360 min. Dia 21, 240 min | `:6506` |
| 10. Troca de vínculo | Dia 20, 240 min. Dia 21, 300 min | `:6508` |
| 11. Partido | Dia 20, 480 min, dois blocos | `:6509` |
| 12. Plantão | Dia 20, 900 min | `:6511` |
| 13. Saída disputada | Aberto, zero minutos fechados | `:6512` |
| 14. Ata invertida | Dia 20, 419 min | `:6513` |
| 15. Aberto anterior | Dia 20 aberto. Dia 21, 240 min | `:6514` |
| 16. Saída órfã | Zero pares fechados, pendência | `:6516` |
| 17. Degenerado | Até 60 s, sobra. 61 s, par | `:6518` |
| 18. Teto absoluto | 26 h, 1.560 min. 26 h + 1 s, aberto | `:6521` |
| 19. Teto cadastral | Dia 20, 1.020 min e aviso | `:6524` |
| 20. Competência | Dia 20, 480 min, inclusive com repetição e ordem invertida | `:6525` |

## 18 defeitos a plantar

A coluna RED identifica o teste que deve derrubar cada mutante. A morte dos mutantes ainda está [nao verificado]. [nao verificado]

| Nº | Arquivo e trecho literal | Troca | RED |
|---:|---|---|---|
| 1 | `turnos.py:402` — `vao > 21600` | `vao >= 21600` | 06 |
| 2 | `turnos.py:402` — `vao > 21600` | `vao > 21601` | 07 |
| 3 | `turnos.py:400` — `if vao < 0:` | `if vao <= 0:` | 08 |
| 4 | `turnos.py:402` — `entrada_nova or vinculo_anterior != vinculo_novo or` | Apagar ambas as exceções | 09, 10 |
| 5 | `turnos.py:1871` — `if intra_max_s == 0:` | Apagar a guarda e seu `continue` | 11 |
| 6 | `dia_e_pares.py:86` — `sorted(_pares_marcados(t))` | `()` | 01, 12, R3 |
| 7 | `dia_e_pares.py:69` — `if dia in recusadas or novo in recusadas or motivo == 'aberto':` | `if motivo == 'aberto':` | 11 recusa, 13 |
| 8 | `turnos.py:1419` — atribuição de `t` pelo papel da ata | Usar somente `(getattr(b, "tipo", "") or "").upper()[:1]` | 14 |
| 9 | `dia_e_pares.py:73` — `anterior = inicio, dia, s, dono` | `anterior = inicio, dia, s or e, dono` | 15 sem prova |
| 10 | `dia_e_pares.py:80` — `if e is None:` | Acrescentar par com entrada fictícia uma hora antes da saída | 16 |
| 11 | `turnos.py:139` — `dur_s <= DURACAO_ECO_SEG` | `dur_s < DURACAO_ECO_SEG` | 17 |
| 12 | `turnos.py` — `ENVELOPE_FECHO_SEGUNDOS = 26 * 3600` | `27 * 3600` | 18 |
| 13 | `dia_e_pares.py` — `papel_por_minuto=papel, jornada_v3=True` | `jornada_v3=False` | 19 |
| 14 | `dia_e_pares.py:74` — `if not ini <= dia <= fim:` | Recortar pela data local da entrada | 20 |
| 15 | `dia_e_pares.py:20` — `b.timestamp.astimezone(dt.timezone.utc)` | Acrescentar `.replace(second=0, microsecond=0)` | 05, 07, 17 |
| 16 | `dia_e_pares.py:114` — `celulas_do_periodo(ids, lo, hi)` | Consultar individualmente dentro de laço por pessoa | R4 |
| 17 | `diff_calculador.py:78` — `if o.get('dia_e_pares_v3'):` | Apagar o desvio e seu retorno | R5 |
| 18 | `turnos.py:1194` — `jornada_v3=False` | `jornada_v3=True` | R6 |

## Achado e pendências

- A porta nova delega a geometria aos juízes existentes, que ainda possuem leituras de constantes do legado. A ausência absoluta de import transitivo do v2 merece conferência em `app/ponto/turnos.py:1755` e `app/escala/utils.py:307`.
- Igualdade dos leitores atuais, custo da batida e do recálculo, dinheiro, espelho, TXT, RED e suíte inteira permanecem [nao verificado]. [nao verificado]
- Pausa paga e janela de HE pertencem à fatia 3. A retirada das cópias legadas pertence à fatia 13, conforme D-12 do brief. O mapa fica com a sessão, conforme D-13.

**LEI-AKITA:** origem=`app/ponto/calculador/dia_e_pares.py:16`, testemunha=`parear_turnos`, `vinculo_do_dia` e `vao_da_jornada`, RED=R1–R6, quem-mais-le=`diff_calculador.py:63`, juízes novos=1, padrão=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 22:46 · sessao 315389093193 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: rodar suite inteira do topo e repetir igualdade na sombra | onde: x_9_suite.txt:5 [nao verificado]

**Tetos cumpridos.** Produto com 40 adições e 18 remoções pelo diff fornecido. Teste com exatamente 200 linhas, conferido na cópia. Caiu o bloqueio da leitura anterior. (x_1_diff.patch:1, x_2_aval.txt:13, app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:200)

**1. Busca, filtros, números, ordem e paginação**

- Busca por nome e CPF, filtros por empresa, dia, posto e praça e catálogo usam campos presentes no caso leve. (app/chamados/services/resolver.py:105-148, app/core/filtro.py:153-218)
- Pílulas, entregues e dica de HE usam `lado`, `motivo` e `folha_paga`. (app/chamados/views_resolver.py:234-297, app/chamados/services/resolver.py:191-195)
- Ordem usa dia, abertura, PK do chamado, nome e PK da pessoa. Página corta os principais em 50. (app/chamados/services/resolver.py:198-214, app/chamados/views_resolver.py:330-347)
- `contados` usa todos os vivos das pessoas da página. `chave_contada` conserva chave, empresa, competência HE e PK da pessoa. (app/chamados/views_resolver.py:364-370, app/chamados/services/resolver.py:234-238)

**2. Fotografia única**

- A porta de produção executa as duas adaptações e a renderização em `REPEATABLE READ, READ ONLY`. (app/chamados/urls.py:31, app/chamados/views_resolver.py:303-311)
- Os testes novos usam `TransactionTestCase` e GET real. A comparação direta abre sua própria fotografia. (app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:22, app/chamados/tests/test_resolver_lavrado.py:97-111, app/chamados/tests/test_resolver.py:100-103)
- **Fila 1.** Referência ausente na primeira adaptação aciona leitura viva. Se a segunda devolver `None`, o `zip` lança `TypeError`. Nenhuma porta de produção exposta a essa corrida foi encontrada. (app/chamados/services/resolver_lavrado.py:75-78,142-157, app/chamados/views_resolver.py:303-329)

**3. Respostas**

- Permanecem o corte histórico, a igualdade do carimbo, o juiz da resposta e a conferência anterior ao filtro de motivo e à página. O texto usa a resposta já conferida. (app/chamados/services/resolver_lavrado.py:97-119,147-162)

**4. Outros leitores**

- Resolver, Meu dia e a comparação de testes são os leitores identificados. `_adaptar` tem as duas chamadas internas e a instrumentação do teste. (app/chamados/views_resolver.py:324,349, app/core/views_gestao_campo.py:80, app/chamados/tests/test_resolver_lavrado.py:57, app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:46-70)
- Publicação, reconciliação, cobrança e validação em massa conservam suas fontes próprias. (app/chamados/services/lista_resolver_lavrada.py:138-156, app/chamados/services/resolver_lavrado.py:43-45, app/chamados/views_cobrar.py:55-63,177,458-511)

**5. Consultas**

- Oito nas duas adaptações quando presentes as quatro referências. Para 500 pessoas, oito por página e 80 ao percorrer dez páginas, nas mesmas condições. (app/chamados/services/resolver_lavrado.py:59-74,142,156)
- **Fila 2.** Postos e praças são consultados novamente. O teste mede as adaptações de 52 pessoas. Total do GET e medição com 500 pessoas [nao verificado]. (app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:41-85)

**6. Defeitos plantados**

- M1–M6, M8 e M10 caíram nos testes esperados. M7 e M9 também caíram, com erros de execução cuja causa exata está [nao verificado]. N1 derrubou o teste da Meu dia, mas seu trecho literal está [nao verificado]. (x_4_prova.txt:2-13) [nao verificado]
- Falta o teste de desaparecimento de referência entre adaptações. A ausência atual é plantada antes do GET. Já consta na fila 1. (app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:184-200)

**7. Merge e recarga**

- Template recebe os casos completos, com os campos e tokens esperados. (app/chamados/views_resolver.py:348-370, app/templates/chamados/resolver.html:85-112)
- Coexistência efetiva dos processos durante a recarga [nao verificado].

**8. Meu dia**

- `universo` fornecido implica `leve=False` e `restrito=True`. Permanecem verbo, dia do fato, hora e preenchimento da resposta. (app/chamados/services/resolver_lavrado.py:86-92,106-116,142-147)
- O recorte continua limitado à equipe ativa dos postos do supervisor, excluindo seus próprios chamados. (app/colaboradores/services/estrutura.py:426-435, app/core/views_gestao_campo.py:54-108)
- Os serviços consumidos pela Meu dia recebem chamados completos. O verbo determina dono e validação, e o template exibe dia e hora da resposta. (app/core/views_gestao_campo.py:84-108, app/templates/core/_gestao_campo_meu_dia.html:23-29)
- Testes cobrem sigilo, igualdade, ausência de gravações e limites de consultas. (app/core/tests/test_gestao_campo.py:552-590,613-668)

**9. Sobras e fechamento**

- **Fila 3.** Documentação do módulo desatualizada quanto ao contrato leve e à Meu dia. Argumento `empresas` segue sem uso. (app/chamados/services/resolver_lavrado.py:1-6,122)
- Igualdade anterior à junção informa 223 páginas, 5.593 pessoas e zero diferenças. (x_8_igualdade.txt:1-11)
- Correção do relógio com 41 testes verdes. Suite inteira do topo e igualdade posterior à junção pendentes. (x_9_suite.txt:5-7, x_8_igualdade.txt:1-2) [nao verificado]
- Cinco comandos pedidos executados. `git grep` executado, mas a cópia não contém repositório Git. Censo completado com `grep` e `rg`. Hash independente [nao verificado].

## 29/12 22:46 · sessao e513eccee96e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: rodar a suite inteira do topo novo | onde: x_9_suite.txt:1 [nao verificado]

**1. Itens do corte**

- (1) Cumprido. Botão entre Colunas e Raio-X, mesmo estilo, ícone existente e sem número. `app/templates/chamados/painel_gestao.html:254`
- (2) Cumprido. Lê os filtros no clique e navega na mesma aba. `app/templates/chamados/painel_gestao.html:679`
- (3) Cumprido. Grava os sete filtros no endereço e retira os identificadores da pessoa e do chamado. `app/templates/chamados/painel_gestao.html:681`
- (4) Cumprido. Usa a permissão existente e testa presença e ausência do botão. `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`
- Registro da etapa 3 cumprido pelo texto fornecido. Bloqueio anterior encerrado. `app/docs/BACKLOG.md:3074`, anexo x_6.

**2. Clique**

- Duas trocas de empresa, pílula acesa ou apagada, Arquivados, filtro por pessoa e busca ainda não enviada funcionam pela leitura direta dos campos. `app/templates/chamados/painel_gestao.html:461`, `app/templates/chamados/painel_gestao.html:681`
- Pedidos pendentes não interferem. Sem rede, o botão permanece habilitado e tenta navegar. `app/templates/chamados/painel_gestao.html:679`
- A Resolver mantém seu período inicial e usa a mesma fonte de empresas visíveis da Central. `app/chamados/views_resolver.py:124`, `app/chamados/services/painel.py:438`

**3. Volta**

- A view aceita os sete filtros gravados. A página restaurada da memória do navegador é recarregada. `app/chamados/views.py:842`, `app/static/pwa.js:431`
- O campo oculto da pessoa nasce vazio. A lista volta à primeira página. `app/templates/chamados/painel_gestao.html:152`, `app/templates/chamados/painel_gestao.html:686`
- O quadro lateral ainda pode abrir o primeiro chamado da lista, pelo comportamento existente. `app/templates/chamados/painel_gestao.html:504`
- `contexto_volta` e seus nomes legados podem alimentar o botão Voltar existente, mediante outro clique. A abertura automática da pessoa depende dos identificadores retirados. `app/core/respostas.py:38`, `app/templates/chamados/painel_gestao.html:12`, `app/templates/chamados/painel_gestao.html:489`

**4. Quem vê**

- Uma chamada à permissão por página cheia. Botão, função e destino protegidos pela mesma condição. O ramo parcial retorna antes dessa chamada. `app/chamados/views.py:856`, `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**5. Outros componentes e importação**

- Nenhuma alteração nos demais botões pelo diff fornecido. `x_1_diff.patch`, `app/templates/chamados/painel_gestao.html:261`
- O import de retorno é local à função. O teste que executa a view extraída da fonte usa o ramo parcial. `app/colaboradores/mixins.py:370`, `app/core/tests/test_selo_volta_ao_contexto.py:347`

**6. Merge e recarga**

- Com código antigo, o template novo omite o botão e a função pela ausência da variável de permissão. `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**7. Prova e tetos**

- **Fila 1.** O Chromium mede destino, endereço de origem, histórico e pedidos pendentes. Faltam retorno efetivo, desligamento da pílula e filtro por pessoa ativo. `app/chamados/tests/test_smoke_central_abre_resolver.py:55`
- **Fila 2.** Os nove vermelhos foram informados. Motivo individual das falhas [nao verificado].
- **Fila 3.** Foto da barra [nao verificado].
- Tetos respeitados pelo diff fornecido, 26 linhas de produto e 80 de teste. `app/templates/chamados/painel_gestao.html:254`, `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`
- A suite inteira do novo topo continua pendente e segura o pouso. `x_9_suite.txt:1` [nao verificado]

## 29/12 22:43 · sessao 27a50da544cb · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: devolver excesso do teto ao dono e rodar suite do topo | onde: app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:201

**Bloqueio único — teto de testes.** São 201 linhas para um teto de 200. A leitura anterior registrava 199. A correção do relógio acrescentou duas linhas. Adotei a contagem literal do teto do aval. (`x_2_aval.txt:13`, `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:26-28,201`)

**1. Busca, filtros, números, ordem e paginação**

- Todos os campos necessários permanecem no caso leve. Empresa, dia, nome, CPF, posto e praça sustentam os filtros e o catálogo. (`app/chamados/services/resolver.py:105-148`, `app/core/filtro.py:153-218`)
- As pílulas usam `lado`, `motivo` e `folha_paga`. A dica de HE usa lado e motivo. (`app/chamados/views_resolver.py:234-297`, `app/chamados/services/resolver.py:191-195`)
- A ordem usa dia, abertura, PK do chamado, nome e PK da pessoa. A paginação corta os principais em 50. (`app/chamados/services/resolver.py:198-214`, `app/chamados/views_resolver.py:330-347`)
- `contados` conserva todos os casos vivos das pessoas da página. `chave_contada` mantém chave, competência HE, empresa e PK da pessoa. (`app/chamados/views_resolver.py:364-370`, `app/chamados/services/resolver.py:234-238`)

**2. Fotografia e referências ausentes**

- A porta de produção envolve ambas as adaptações e a renderização em `REPEATABLE READ, READ ONLY`. (`app/chamados/urls.py:31`, `app/chamados/views_resolver.py:303-311`)
- Os testes novos usam `TransactionTestCase` com GET real. A comparação direta abre sua própria fotografia. Chamadas dentro de `TestCase` herdam a transação existente. (`app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:22`, `app/chamados/tests/test_resolver_lavrado.py:97-111`, `app/chamados/tests/test_resolver.py:35,100`)
- **Fila 1.** Ausência na primeira adaptação provoca leitura viva. Se a segunda devolver `None`, o `zip` lança `TypeError`. Nenhuma porta de produção exposta a essa corrida foi identificada. (`app/chamados/services/resolver_lavrado.py:75-78,142-157`, `app/chamados/views_resolver.py:303-329`)

**3. Respostas**

- A conferência conserva o corte histórico, a igualdade do carimbo e o juiz da resposta. O texto nasce depois, usando a resposta conferida. Nenhuma mudança de julgamento encontrada. (`app/chamados/services/resolver_lavrado.py:97-119,147-162`)

**4. Outros leitores**

- A Resolver chama `fila` e `apresentar`. Meu dia chama `fila` com universo restrito. A comparação de testes chama `apresentar` para todo o recorte. (`app/chamados/views_resolver.py:324,349`, `app/core/views_gestao_campo.py:80`, `app/chamados/tests/test_resolver_lavrado.py:57`)
- Comando de publicação, reconciliação, cobrança e validação em massa conservam suas fontes próprias de casos completos. (`app/chamados/services/lista_resolver_lavrada.py:138-156,456`, `app/chamados/views_cobrar.py:55-63,177,458-511`)

**5. Consultas**

- Oito consultas nas duas adaptações quando presentes as quatro referências. Para 500 pessoas, oito por página e 80 ao percorrer dez páginas, nas mesmas condições. (`app/chamados/services/resolver_lavrado.py:59-74,142,156`)
- **Fila 2.** Postos e praças são consultados novamente. O teste mede as adaptações de 52 pessoas. O total do GET e o volume de 500 pessoas não foram medidos no dado entregue. (`app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:42-85`, `app/chamados/models.py:4488-4511`)

**6. Defeitos plantados**

- M1–M6, M8 e M10 apresentam falhas coerentes com os testes esperados. M7 e M9 também caíram. N1 derrubou o teste específico da Meu dia. (`x_4_prova.txt:2-12`) [nao verificado]
- A causa exata dos erros de execução e o trecho literal de N1 estão [nao verificado].
- Falta testar o desaparecimento de referência entre as duas adaptações. O teste atual planta a ausência antes do GET. Já registrado na fila 1. (`app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:185-201`)

**7. Merge e recarga**

- O template continua recebendo casos completos, com os mesmos campos e formato dos tokens. (`app/chamados/views_resolver.py:348-370`, `app/templates/chamados/resolver.html:85-112`)
- A coexistência efetiva dos processos durante a recarga está [nao verificado].

**8. Meu dia**

- `leve=universo is None` preserva a montagem completa para o supervisor. Verbo, dia do fato e hora da resposta permanecem disponíveis. (`app/chamados/services/resolver_lavrado.py:86-92,142-147`)
- `restrito=True` continua preenchendo a resposta e conferindo o vínculo da pergunta com a pessoa e o chamado. (`app/chamados/services/resolver_lavrado.py:106-116`)
- O recorte permanece limitado à equipe ativa dos postos do supervisor, excluindo seus próprios chamados. (`app/colaboradores/services/estrutura.py:426-435`, `app/core/views_gestao_campo.py:54-108`)
- Os testes cobrem sigilo, igualdade entre fotografia e leitura viva, ausência de gravações e limites de consultas. (`app/core/tests/test_gestao_campo.py:552-590,613-668`)

**9. Sobras e fechamento**

- **Fila 3.** Documentação do módulo desatualizada quanto ao contrato leve e à Meu dia. Argumento `empresas` continua sem uso. (`app/chamados/services/resolver_lavrado.py:1-6,122`)
- Produto dentro das 80 linhas. Testes acima do teto literal. (`x_1_diff.patch:1`, `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:201`)
- Igualdade anterior à junção informada em 223 páginas, 5.593 pessoas, zero diferenças. (`x_8_igualdade.txt:1-11`)
- Correção do relógio com 41 testes verdes. A suite inteira do topo novo permanece pendente. (`x_9_suite.txt:5-7`) [nao verificado]
- Os cinco comandos pedidos foram executados. `git grep` falhou pela ausência do repositório Git na cópia. O censo foi completado com `grep` e `rg`. Hash independente e igualdade posterior à junção [nao verificado].

## 29/12 22:42 · sessao 0818acab8594 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: registrar etapa 3 e rodar a suite inteira do topo novo | onde: app/docs/BACKLOG.md:3074

**1. Itens do corte**

- (1) Cumprido. Botão entre Colunas e Raio-X, mesmo estilo, ícone existente e sem número. `app/templates/chamados/painel_gestao.html:254`
- (2) Cumprido. Abre na mesma aba, com empresa e lado escolhidos no instante do clique. `app/templates/chamados/painel_gestao.html:679`
- (3) Cumprido. Grava os sete filtros no endereço e remove os identificadores da pessoa e do chamado. `app/templates/chamados/painel_gestao.html:681`
- (4) Cumprido. Permissão compartilhada com a Resolver e teste de presença e ausência do botão. `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`
- **Bloqueio 1.** O registro obrigatório da etapa 3 continua com a redação anterior, inclusive sobre substituir o Raio-X. `app/docs/BACKLOG.md:3074`

**2. Clique**

- Duas trocas de empresa, pílula acesa ou apagada, Arquivados e busca ainda sem envio funcionam pela leitura direta dos campos. `app/templates/chamados/painel_gestao.html:461`, `app/templates/chamados/painel_gestao.html:681`
- O filtro por pessoa e os pedidos pendentes não interferem na escolha. Sem rede, o botão permanece habilitado e tenta navegar. `app/templates/chamados/painel_gestao.html:679`
- O período inicial continua sendo definido pela Resolver. `app/chamados/views_resolver.py:124`

**3. Volta**

- A view aceita todos os filtros gravados. A página restaurada da memória é recarregada pelo PWA. `app/chamados/views.py:842`, `app/static/pwa.js:431`
- O campo oculto da pessoa nasce vazio. O quadro lateral pode abrir o primeiro chamado da lista, conforme o comportamento existente. `app/templates/chamados/painel_gestao.html:152`, `app/templates/chamados/painel_gestao.html:504`
- `contexto_volta` e os nomes legados podem alimentar o botão Voltar já existente, mediante outro clique. A abertura automática do fio usa os identificadores removidos. `app/core/respostas.py:38`, `app/templates/chamados/painel_gestao.html:12`, `app/templates/chamados/painel_gestao.html:489`

**4. Permissão**

- Uma chamada a `pode_abrir_resolver` por página cheia. Botão, função e endereço estão protegidos pela mesma condição. A resposta parcial sai antes dessa chamada. `app/chamados/views.py:856`, `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**5. Outros componentes e importação**

- Nenhuma alteração funcional nos demais botões pelo diff fornecido. O import de retorno é local à função, evitando o ciclo na carga. `app/chamados/views.py:12`, `app/colaboradores/mixins.py:370`
- O teste que executa a função extraída da fonte usa o ramo parcial, anterior à nova chamada. `app/core/tests/test_selo_volta_ao_contexto.py:347`

**6. Merge e recarga**

- Template novo com contexto antigo omite o botão e sua função pelas condições do template. `app/templates/chamados/painel_gestao.html:254`, `app/templates/chamados/painel_gestao.html:678`

**7. Prova e tetos**

- **Fila 1.** O smoke mede destino, endereço de origem, histórico e ausência de espera. Falta testar o retorno efetivo pelo navegador, desligar a pílula e ativar o filtro por pessoa. `app/chamados/tests/test_smoke_central_abre_resolver.py:55`
- **Fila 2.** Os nove vermelhos foram informados. Sem os mutantes e as falhas detalhadas, o motivo individual permanece [nao verificado].
- **Fila 3.** Foto da barra [nao verificado].
- Tetos respeitados pelo diff fornecido, com 26 linhas de produto e 80 de teste. `app/templates/chamados/painel_gestao.html:254`, `app/chamados/views.py:858`, `app/chamados/tests/test_resolver.py:147`, `app/chamados/tests/test_smoke_central_abre_resolver.py:1`
- Suite inteira do topo novo ainda pendente, conforme x_9. Resultado final [nao verificado]. [nao verificado]

## 29/12 22:41 · sessao 9eae77826a3a · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: rodar suite inteira do topo novo | onde: x_9_suite.txt:4 [nao verificado]

**1. Contas pela regra**

- **Regra 25:** L-035 manda respeitar a prorrogação cadastrada. L-036 fixa a hora em 60 minutos. `app/docs/LEIS.md:85-86`.
- Trabalhado = 780 − 60 = 720 min. Previsto = 720 − 60 = 660 min. HE50 = 60 min.
- Noturno com prorrogação = 600 − 60 = 540 min. A extra das 07h às 08h é inteiramente noturna: 60 min. Sem prorrogação, o noturno cai para 360 min e a extra noturna para zero. `test_o280_bateria_da_lei.py:4509-4552`.
- **Regra 51:** segunda tem 540 − 480 = 60 min de HE. Terça tem 570 − 480 = 90 min. Sexta tem 300 min de dobra, excluídos pelo aval. Reflexo = 150 ÷ 5 × 2 = **60 min**, inclusive no controle sem feriado. `test_o280_bateria_da_lei.py:1562-1615`, `x_3_regra51.txt:1`.
- Os dois resultados legais são constantes calculadas previamente. `test_o280_bateria_da_lei.py:1598,4523`.

**2. Pino e gêmeo**

- Correto. O pino exige (60, 60) e o gêmeo exige (0, 0), nas duas portas. Se houver cura, o pino dará sucesso inesperado e o gêmeo falhará. `test_o280_bateria_da_lei.py:50-61,4507-4538`.
- O defeito está no recorte isolado da extra, que perde a passagem anterior às 05h. As duas portas usam a mesma função. `motor_calculo_v2.py:107-116,473-480`, `calculador/regras.py:956-970`.

**3. Cadastro, batidas e calendário**

- F4d cadastra CCT vigente, ativa a régua, afasta a hora reduzida, confere a fonte e exercita o N12 real em dia de trabalho. `test_o280_bateria_da_lei.py:1182-1186,4554-4596`.
- F12 usa COM 5x2, confirma cinco dias trabalhados, uma semana com DSR válido e 300 minutos trabalhados na sexta, com a dobra efetivamente presente. `test_o280_bateria_da_lei.py:1173-1177,1562-1597`.
- Datas fixas, feriados explícitos e relógios congelados nos cinco testes. `test_o280_bateria_da_lei.py:1562-1615,4507-4583`. [nao verificado]

**4. Defeitos plantados**

- Regra 51 confirmada: inclusão da dobra dá 180 min, um repouso dá 30 min e divisão por sete dá 42,857 min. O controle sem feriado resistiu ao primeiro defeito. `x_4_prova.txt:4-15`.
- Regra 25: M1 inverteu o pino e derrubou o gêmeo. M2 derrubou o gêmeo e M3 derrubou o controle sem prorrogação. `x_4_prova.txt:2`.
- **Fila 1:** faltam as asserções numéricas dos defeitos F4d para confirmar o motivo exato de cada queda. [nao verificado].
- As curas fornecidas registram 183 e 185 testes verdes, com 14 falhas esperadas. `x_4_prova.txt:1,3`. [nao verificado]

**5. Cobertura da regra 51**

- **Fila 2:** F12 cobre a conta comercial, que sobrescreve a geral. Falta nesta fatia um caso que cobre a exclusão da dobra diretamente na conta geral. `motor_calculo_v2.py:3096-3118,3944-3989`.

**6. Integridade da fatia**

- Pelo diff fornecido, nenhum teste antigo saiu ou afrouxou e nenhum produto mudou. Foram acrescentadas 2 + 10 + 55 + 91 = 158 linhas, dentro do teto de 180. `x_1_diff.patch:1-4`, `x_2_aval.txt:1`. [nao verificado]
- A comparação independente pelo Git ficou indisponível porque a base indicada não está acessível. [nao verificado].
- O pouso segue condicionado à suite inteira do topo novo. `x_9_suite.txt:4`. [nao verificado]

## 29/12 22:41 · sessao 6f9a4133f0d9 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em producao | onde: app/chamados/services/regularizacao_ext.py:351

```python
# CENTRAL-DE-ACAO-LISTA-F5
# Executar com bash bin/sonda_leitura.sh <arquivo.py>
# Entrada pelo shell Django: bin/sonda_leitura.sh:239.
# Resultados de producao, tempo de execucao e identidade Git:
# [nao verificado].

import signal
from datetime import timedelta
from time import monotonic
from types import SimpleNamespace

inicio = monotonic()

from django.contrib.auth import get_user_model
from django.db import connection, transaction, OperationalError
from django.db.models import Q, F, Count
from django.utils import timezone

from core.models import LogAuditoria
from chamados.models import (
    ChamadoColaborador,
    FollowupChamado,
    RegularizacaoExterna,
    PerguntaDisputa,
)
from chamados.views import GRUPOS_GESTOR, _is_gestor
from chamados.utils import pode_agir_chamado
from chamados.services.materializacao import perguntas_prontas_da_disputa
from chamados.services.painel import qs_vivos
from chamados.services import resolver, resolver_lavrado
from chamados.views_resolver import _leitura_get
from chamados.catalogo.modulos import MOTIVO_BATIDA
from colaboradores.mixins import tem_acao
from colaboradores.models import Posto
from colaboradores.queries import empresas_visiveis
from ponto.worklist import coletar_gaps_dp, agrupar_por_posto
from ponto.management.commands.reconciliar_fantasmas import MODULOS_ALVO


class PrazoE(BaseException):
    pass


def limite_e(signum, frame):
    raise PrazoE("Prazo da comparacao integral atingido")


def limite_total(signum, frame):
    raise SystemExit("Prazo total atingido. Sonda incompleta.")


agora = timezone.now()
corte30 = agora - timedelta(days=30)
corte90 = agora - timedelta(days=90)
User = get_user_model()

signal.signal(signal.SIGALRM, limite_total)
signal.setitimer(
    signal.ITIMER_REAL, max(0.001, 52 - (monotonic() - inicio))
)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )
        cursor.execute("SET LOCAL statement_timeout = '5s'")

    # A — Eventos efetivos de atribuicao.
    # A nota e a auditoria nascem quando mudou o responsavel.
    # app/chamados/views.py:1152-1163
    # A auditoria pode falhar: app/core/auditoria.py:22.
    # Conferir as duas trilhas sem somar uma a outra.

    auditoria = LogAuditoria.objects.filter(
        modelo="ChamadoColaborador",
        criado_em__range=(corte30, agora),
    )

    notas = FollowupChamado.objects.filter(
        autor_tipo="sistema",
        criado_em__range=(corte30, agora),
    )

    print(
        "A ultimos_30_dias"
        f" assumir_auditoria={auditoria.filter(acao='assumir').count()}"
        f" liberar_auditoria={auditoria.filter(acao='liberar').count()}"
        f" assumir_notas={notas.filter(conteudo__startswith='👤 Chamado assumido por ').count()}"
        f" liberar_notas={notas.filter(conteudo__startswith='🔓 Chamado liberado por ').count()}"
        " app/chamados/views.py:1152-1163",
        flush=True,
    )

    # B — Regularizacao externa.
    # Existe data de criacao.
    # app/chamados/models.py:5476-5498
    # O envio altera o status e dispara push, sem trilha datada [nao verificado]
    # vinculada ao lote.
    # app/chamados/services/regularizacao_ext.py:351-356
    # app/chamados/views_regularizacao.py:158-188

    criados = RegularizacaoExterna.objects.filter(
        criada_em__range=(corte90, agora)
    ).count()

    print(
        f"B lotes_criados_90_dias={criados}"
        " lotes_enviados_90_dias=[nao verificado: sem trilha datada]"
        " app/chamados/models.py:5496"
        " app/chamados/services/regularizacao_ext.py:351",
        flush=True,
    )

    # C — Mesmo teste do botao, inclusive a permissao contextual. [nao verificado]
    # Universo: chamados de ancora abertos nos quais pelo menos
    # um gestor ativo pode agir.
    # app/templates/chamados/partials/modal_fio.html:684
    # app/chamados/views.py:47-50
    # app/chamados/utils.py:76-80

    gestores = User.objects.filter(is_active=True).filter(
        Q(is_staff=True) | Q(groups__name__in=GRUPOS_GESTOR)
    ).distinct().order_by("-is_superuser", "-is_staff", "pk")

    gestores = [u for u in gestores if _is_gestor(u)]

    ancoras = list(ChamadoColaborador.objects.filter(
        categoria="ancora_limbo",
        status_local="aberto",
    ))

    com_botao = sum(
        any(pode_agir_chamado(u, ch) for u in gestores)
        for ch in ancoras
    )

    print(
        f"C ancoras_abertas={len(ancoras)}"
        f" com_botao_para_algum_gestor_ativo={com_botao}"
        " app/templates/chamados/partials/modal_fio.html:684"
        " app/chamados/utils.py:76",
        flush=True,
    )

    # D — Inventario real do materializador.
    # O seletor recebe .perguntas e aplica a regra inteira.
    # Passar o queryset de todas as perguntas permite contar em lote.
    # app/chamados/services/materializacao.py:2445-2458
    # app/chamados/services/materializacao.py:2539
    # Sao entradas do materializador. O ato ainda possui guardas
    # e pode recusar a gravacao:
    # app/chamados/services/acoes_disputa.py:174
    # app/chamados/services/materializacao.py:2559-2565

    prontas = perguntas_prontas_da_disputa(
        SimpleNamespace(perguntas=PerguntaDisputa.objects.all())
    )

    abertas = Q(disputa__fechada_em__isnull=True)

    saldo = prontas.aggregate(
        perguntas=Count("pk"),
        perguntas_abertas=Count("pk", filter=abertas),
        disputas_abertas=Count(
            "disputa_id", filter=abertas, distinct=True
        ),
    )

    print(
        f"D perguntas_prontas_total={saldo['perguntas']}"
        f" em_disputas_abertas={saldo['perguntas_abertas']}"
        f" em_disputas_fechadas={saldo['perguntas'] - saldo['perguntas_abertas']}"
        f" disputas_abertas_com_saldo={saldo['disputas_abertas']}"
        " app/chamados/services/materializacao.py:2450"
        " app/chamados/services/materializacao.py:2539",
        flush=True,
    )

    # F — Preparada antes de E para preservar a contagem se E
    # atingir seu limite.
    # Porta administrativa:
    # app/chamados/views_disputa_admin.py:38
    # app/chamados/services/acoes_disputa.py:275
    # Permissao efetiva: app/colaboradores/mixins.py:348-371.
    # Entradas: last_login e trilha de login da propria casa.
    # app/core/views.py:62-73
    # app/core/views_contas_setores.py:124-130

    admins = list(
        User.objects.filter(is_active=True).filter(
            Q(is_staff=True) | Q(groups__name="admin_ti")
        ).distinct()
    )

    sem_saude = [
        u for u in admins
        if not tem_acao(u, "ver_saude_sistema")
    ]

    entraram = {
        u.pk for u in sem_saude
        if u.last_login and corte30 <= u.last_login <= agora
    }

    entraram.update(
        LogAuditoria.objects.filter(
            modelo="User",
            acao="login",
            usuario_id__in=[u.pk for u in sem_saude],
            objeto_id=F("usuario_id"),
            criado_em__range=(corte30, agora),
        ).order_by().values_list("usuario_id", flat=True).distinct()
    )

    linha_f = (
        f"F contas_ativas_staff_ou_admin_ti={len(admins)}"
        f" sem_ver_saude_sistema={len(sem_saude)}"
        f" dessas_entraram_30_dias={len(entraram)}"
        " app/chamados/views_disputa_admin.py:38"
        " app/chamados/services/acoes_disputa.py:275"
        " app/colaboradores/mixins.py:348"
        " app/core/views.py:73"
    )

    # E — Cobertura da pagina de inconsistencias.
    # O juiz da pagina consulta a ata por chamado e dia.
    # app/ponto/worklist.py:38-78
    # app/escala/services/leitor_celula.py:494
    # O custo integral em producao esta [nao verificado].
    #
    # Comecar pelo universo candidato e pela particao real.
    # Se houver tempo, chegar a comparacao integral das duas telas.

    candidatos = set(
        qs_vivos().filter(
            modulo_origem__in=MODULOS_ALVO
        ).order_by().values_list("pk", flat=True)
    )

    linha_e = (
        f"E chamados_vivos_candidatos_a_worklist={len(candidatos)}"
        " app/ponto/worklist.py:38-48"
        " app/chamados/services/painel.py:135"
    )

    sinal_anterior = signal.signal(signal.SIGALRM, limite_e)
    signal.setitimer(
        signal.ITIMER_REAL,
        max(0.001, 44 - (monotonic() - inicio)),
    )

    try:
        with transaction.atomic():
            lados = resolver.chamados_por_lado(agora)

            linha_e = (
                f"E chamados_vivos_candidatos_a_worklist={len(candidatos)}"
                f" candidatos_sem_lado_na_resolver={len(candidatos - lados.keys())}"
                " app/ponto/worklist.py:38-48"
                " app/chamados/services/resolver.py:42"
            )

            gaps, sem_class = coletar_gaps_dp()
            agrupado = agrupar_por_posto(gaps)

            total_gaps = sum(b["total"] for b in agrupado)
            ids_gaps = {
                pk for _, _, _, _, pks in gaps for pk in pks
            }

            linha_e = (
                f"E gaps_reais_da_worklist={total_gaps}"
                f" chamados_dos_gaps={len(ids_gaps)}"
                f" chamados_dos_gaps_sem_lado={len(ids_gaps - lados.keys())}"
                f" entradas_sem_classificar={len(sem_class)}"
                " app/ponto/worklist.py:38"
                " app/chamados/services/resolver.py:42"
            )

            # Mesma escolha da tela entre fotografia e leitura viva.
            # app/chamados/views_resolver.py:324-329
            # Ver todos remove o periodo inicial: :125-139.
            # HE nao integra a comparacao de chamados de Batida.

            empresas = list(empresas_visiveis())

            leitura, _, _, _ = _leitura_get(
                {"ver_todos": "1"},
                agora=agora,
                empresas=empresas,
                legado=True,
            )

            dados, integral = resolver_lavrado.fila(
                leitura["entradas"],
                leitura["empresa"],
                None,
                agora,
                user=None,
                empresas=empresas,
            )

            if dados is None:
                dados = resolver.fila(
                    leitura["entradas"],
                    leitura["empresa"],
                    None,
                    agora,
                    user=None,
                )

            # Considerar Batida nos dois lados e todas as paginas.
            # app/chamados/services/resolver.py:112
            # app/chamados/services/resolver.py:191

            casos = [
                c for lado in resolver.LADOS
                for c in resolver.do_quadro(
                    dados["vivos"], lado, MOTIVO_BATIDA
                )
                if c["chamado"] is not None
            ]

            ids_lista = {c["chamado"].pk for c in casos}
            ids_resolver = {
                c["chamado"].pk for c in casos
                if c["lado"] == resolver.RESOLVER
            }

            # A worklist devolve o rotulo do posto.
            # Comparar chamado, dia e esse mesmo rotulo.
            # app/ponto/worklist.py:55-76
            # app/colaboradores/models.py:277

            postos = Posto.objects.filter(
                pk__in={c["posto"].pk for c in casos if c["posto"]}
            ).select_related("empresa")

            rotulos = {p.pk: str(p) for p in postos}

            chaves = {
                (
                    c["chamado"].pk,
                    c["dia"],
                    rotulos[c["posto"].pk] if c["posto"] else None,
                )
                for c in casos
            }

            gaps_sem_equivalente = sum(
                not chaves.intersection(
                    (pk, dia, posto) for pk in pks
                )
                for posto, _, dia, _, pks in gaps
            )

            linha_e = (
                f"E gaps_reais_da_worklist={total_gaps}"
                f" chamados_dos_gaps={len(ids_gaps)}"
                f" chamados_ausentes_do_lado_resolver={len(ids_gaps - ids_resolver)}"
                f" chamados_ausentes_dos_dois_lados={len(ids_gaps - ids_lista)}"
                f" gaps_sem_caso_no_mesmo_dia_e_posto={gaps_sem_equivalente}"
                f" entradas_sem_classificar={len(sem_class)}"
                f" leitura_lavrada={int(integral is not None)}"
                " app/ponto/worklist.py:38"
                " app/colaboradores/views.py:3405-3411"
                " app/chamados/views_resolver.py:324-329"
            )

    except PrazoE:
        linha_e += (
            " comparacao_integral=[nao verificado: prazo atingido]"
        )

    except OperationalError as erro:
        causa = erro.__cause__
        codigo = (
            getattr(causa, "sqlstate", None)
            or getattr(causa, "pgcode", None)
        )
        if codigo != "57014":
            raise
        linha_e += (
            " comparacao_integral=[nao verificado: consulta cancelada 57014]"
        )

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, sinal_anterior)
        signal.setitimer(
            signal.ITIMER_REAL,
            max(0.001, 52 - (monotonic() - inicio)),
        )

    print(linha_e, flush=True)
    print(linha_f, flush=True)

signal.setitimer(signal.ITIMER_REAL, 0)
print("FIM", flush=True)
```

## 29/12 22:37 · sessao c520ec97c235 · ESCOPO-POR-BASE · sonda · origem=Code

RESUMO: verde | 0 divergem | proximo: semear o nome atual sob trava | onde: app/colaboradores/services/contas_setores.py:46

1. A sonda perguntou a coisa certa. A classificação guarda o nome vigente naquele momento, enquanto a entrada usa o username atual. (app/colaboradores/services/contas_setores.py:295, app/api/login_helpers.py:151)

   Falta garantir a cobertura das contas criadas pelo botão + cujo username tenha mudado. Elas nascem sem reserva anterior. (app/colaboradores/services/contas_setores.py:324) Cobertura efetiva desse caso pela sonda [nao verificado].

2. **0 contas com código e 0 divergências**, segundo o TOTAL anexado. Outras bases [nao verificado].

3. Antes da subida, o username ainda pode mudar por duas portas.

   - Edição de usuário pelo admin, exceto conta de campo. (app/core/admin.py:118,147,167)
   - Alteração do CPF na ficha do colaborador vinculado. (app/colaboradores/views.py:1632)

**Regra segura:** semear como alias o username vigente na migration, mantendo o nome antigo reservado. Isso cumpre o item (2) e preserva a entrada atual. Recusar a subida identificando a conta se houver colisão de nomes. (app/colaboradores/services/contas_setores.py:56,78, app/api/login_helpers.py:151)

Repetir a conferência sob a trava de nomes no momento da migration. (app/colaboradores/services/contas_setores.py:46)

## 29/12 22:35 · sessao 26c3fb25f4cd · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: religar espera unica e colher | onde: CLAUDE.md:302 [nao verificado]

**Conferencia item por item**

1. Correto. Os quatro numeros permanecem. So o detalhe novo exige Gestao de campo. x_1:1, x_2:3, app/templates/chamados/painel_gestao.html:132-137.
2. Correto manter a retirada parada. x_4:1.
3. Correto. LEITURA (a) aceita a verificacao ja feita. x_1:1.
4. Correto. A emenda abrange exclusivamente os arquivos desta obra. x_1:1.
5. Correto. Outro opus, independente, com APROVA-DIFF. x_3:7.
6. Correto. Prova na arvore que sobe e pouso num ato. CORTES.md:3710, LEIS.md:135. [nao verificado]

**DIVERGENCIA:** nenhuma encontrada. A excecao de leitura foi expressamente concedida. CORTES.md:1756-1762, x_1:1.

**OBSERVACAO**

- A espera para construir o detalhe e decisao de ordem da sessao. A retirada exige nova palavra expressamente. x_4:1.
- Limite ou queda do Codex continuam esperando. Recusa de construcao da fatia 3 continua voltando ao chat. x_3:7-9.
- Refazer a lista antes da virada. Esta exige a 12/2026 entregue nas tres empresas, tabela e novo sim. x_2:3, app/docs/CORTES.md:2927.
- Antes do pouso dos arquivos, registrar quantas contas perdem acesso, por pasta, numero e setor. app/docs/CORTES.md:3710.
- Conferir e registrar a triagem antes da leitura final. .claude/skills/cura-e-selos/SKILL.md:40-50.

**NAO VERIFICADO:** registro dos avais de tarde e noite na copia, laudos, suite executada, retomada efetiva e contagens de producao. [nao verificado] [nao verificado]

## 29/12 22:29 · sessao 04fb63660053 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | portas 4 | casos 18 | proximo: RED da entrada e do escritor de alias | onde: app/colaboradores/services/contas_setores.py:295

## mapa

- **Item (1):** código, conta e reserva do nome anterior já existem. Falta aceitar os dois nomes na entrada. app/colaboradores/services/contas_setores.py:295-303.
- **Item (2):** existem reserva exclusiva, revisão, transação e trilha. Falta distinguir nome reservado de alias vigente. app/colaboradores/services/contas_setores.py:46-83,178-194.
- **Item (3):** `_em_preparacao` distingue conta legada de conta nova pela reserva do tipo `anterior`. O admin ainda permite editar o nome da conta classificada. app/core/credenciais.py:313; app/core/admin.py:118-128,167-176.
- O vínculo da pessoa já tem escritor próprio. app/colaboradores/services/contas_setores.py:352-367.
- A conta interna criada pelo + nasce inativa e marcada para troca de senha. app/colaboradores/services/contas_setores.py:315-330; app/core/credenciais.py:345-364.

## portas

| Porta | Função | Fonte |
|---|---|---|
| Site | `login_view` | app/core/views.py:49-82 |
| API completa | `api_login` | app/api/views.py:220-268 |
| API kernel core | `api_login` | app/api/views_core.py:199-247 |
| Admin | `LoginAdmin` | app/core/admin.py:140-144,281 |

São quatro entradas concretas, correspondentes às três famílias de portas do aval. Site e APIs compartilham o leitor atual. app/api/login_helpers.py:137-183.

Portas relacionadas que devem conservar o comportamento existente.

- Troca de senha pelo site e pelas duas APIs. app/core/views.py:291; app/api/views.py:2889; app/api/views_core.py:1194.
- Redefinição administrativa. app/core/admin.py:214; app/core/views_usuarios.py:46; app/colaboradores/views.py:1802.
- Renovação de token e WebView. app/api/urls.py:63-65; app/core/views.py:1254.
- Painel público encaminha ao admin. app/tenants/views.py:21-25.
- Trocar de conta como porta independente [nao verificado].

**Recomendação:** concentrar a regra na camada comum de autenticação, conservando a identidade da conta, a validação de senha, as recusas existentes e a compatibilidade das sessões. O ponto definitivo precisa passar pelos quatro testes de entrada. app/api/login_helpers.py:152; app/core/admin.py:140; app/core/signals.py:91-97.

## leitores

| Leitor | Resultado esperado na peça A | Fonte |
|---|---|---|
| Busca de Contas | Preservar até B | app/core/views_contas_setores.py:37 |
| Identificação na lista | Nome gravado e código atual | app/core/views_contas_setores.py:149-156 |
| Trilha de entrada | Mesma conta e identificação gravada | app/core/views.py:72-74 |
| Trilha de configuração | Registrar antes e depois do alias | app/colaboradores/services/contas_setores.py:155-175 |
| Atividades | Conservar autoria e acrescentar frases dos atos novos em B | app/core/atos_de_gestao.py:399-400,721 |
| Busca de Atividades | Busca pelo alias em B | app/core/views_contas_setores.py:379-398 |
| Sessão | Conservar a conta identificada atualmente | app/core/signals.py:50-57,83-97 |
| Token | Conservar identidade e regras de renovação | app/api/views_core.py:22,129 |
| Usuários e Grupos | Nome gravado | app/templates/core/config/usuarios_ad.html:60,76 |
| Avisos de credencial | Nome gravado | app/core/credenciais.py:358,372,381 |
| Relatórios PDF | Nome gravado na autoria | app/relatorios/pdf_base.py:151-184 |
| Cache de Contas | Leitura sem cache | app/core/views_contas_setores.py:104-117 |
| Limite efetivo de tentativas em produção | [nao verificado] | [nao verificado] |

Comandos que recebem nome de usuário também dependem da identidade gravada. Exemplos confirmados em `app/core/management/commands/semear_aplicacao_convencao.py:87`, `app/pautas/management/commands/suporte_hasner.py:55` e `app/escala/management/commands/propostas_de_escala.py:53`. A conclusão do censo integral desses comandos permanece [nao verificado].

## escritores

- **Código, reserva e futuro alias:** `contas_setores.py`, com a revisão e trilha do `_ato`. app/colaboradores/services/contas_setores.py:178-194,295-330.
- Criação de conta pela tela antiga. app/core/views_usuarios.py:288-311.
- Criação e alteração do login pessoal. app/colaboradores/views.py:1441-1442,1633-1634.
- O admin grava os campos do formulário de usuário. A nova regra deve recusar alterações de nome da conta classificada e indicar **Contas e setores**. app/core/admin.py:118-128,202-211,232-240.
- O registro de escritores já atribui a reserva e a conta ao serviço correto. app/core/portas.py:475-480.

## contrato de entrada

| Aspecto | Contrato recomendado |
|---|---|
| Fonte | Código e reserva vinculados à mesma conta. app/colaboradores/models.py:755-777. |
| Unidade | Uma identidade de usuário, uma senha, até um alias vigente. app/colaboradores/models.py:756. |
| Universo | Contas internas classificadas, preservadas as condições atuais de entrada. app/colaboradores/services/contas_setores.py:197-215. |
| Exclusões | Campo, contas pessoais, contas protegidas e contas sem código conservam suas regras. app/colaboradores/services/contas_setores.py:208-215,245-252. |
| Maiúsculas e minúsculas | Comparação pela normalização única da reserva. app/colaboradores/services/contas_setores.py:60,82. |
| Espaço nas pontas | Preservar a normalização existente e testá-la em todas as portas. app/core/identifiers.py:81-94. |
| CPF formatado ou simples | Preservar o caminho atual e provar igualdade do número de consultas. app/core/identifiers.py:81-94. |
| Nome igual entre contas | Recusar a atribuição, inclusive quando houver reserva histórica. app/colaboradores/services/contas_setores.py:56-83. |

## transicoes

Os resultados abaixo são os RED propostos pelo aval. A execução permanece [nao verificado].

| Nº | Caso | Resposta certa | `_em_preparacao` |
|---:|---|---|---|
| 1 | Sem código | Entrada atual | Falso |
| 2 | Ganha código | Nome anterior vira alias | Falso |
| 3 | Entra pelo código | Mesma conta e senha | Falso |
| 4 | Entra pelo alias | Mesma conta e senha | Falso |
| 5 | Alias tirado | Recusa na próxima entrada, reserva mantida | Falso |
| 6 | Alias reposto | Volta a entrar | Falso |
| 7 | Alias novo | Aceita se válido e disponível | Falso |
| 8 | Segundo alias | Recusa | Falso |
| 9 | Alias com formato de código | Recusa | Falso |
| 10 | Nome de outra conta, inclusive antigo | Recusa | Igual |
| 11 | Bloqueada | Entrada recusada | Igual |
| 12 | Campo | Entrada recusada | Falso |
| 13 | Interna criada pelo + | Entrada recusada até a virada | Verdadeiro |
| 14 | CPF simples ou formatado | Resposta e consultas atuais | Igual |
| 15 | Login pessoal | Resposta atual | Igual |
| 16 | Painel da Hasner | Resposta atual | Igual |
| 17 | Token e sessão já abertos | Continuam válidos conforme regras atuais | Igual |
| 18 | Dois pedidos simultâneos pelo mesmo alias | Apenas uma atribuição válida | Igual |

Fontes das invariantes da tabela: app/core/credenciais.py:313-315; app/colaboradores/services/contas_setores.py:46-83,178-194,295-330; app/api/login_helpers.py:137-183; app/core/signals.py:83-97.

## dado

**Precisa de campo novo.** A reserva atual guarda grafia, normalização, dona e tipo. Ela não representa a vigência do alias. app/colaboradores/models.py:770-777.

Proposta [nao verificado]:

- Adicionar `alias_ativo`, booleano, em `NomeReservadoConta`.
- Garantir no banco um único alias ativo por conta.
- Conservar o tipo `anterior` independentemente da vigência.
- Acrescentar o tipo de reserva para aliases novos.
- Migration aditiva após `0064_conta_campo`, com semeadura dos aliases anteriores aplicáveis. app/colaboradores/migrations/0064_conta_campo.py:90-92.

As duas colunas que armazenam nomes já estão inventariadas no raspador. O novo booleano dispensa outra coluna textual mascarada. bin/sombra_regras_pessoais.py:97-100.

As transições de alias conservam a resposta de `_em_preparacao` porque a reserva anterior continua existindo. app/core/credenciais.py:313-315.

## testes [nao verificado]

**Existentes que precisam revisão na peça A**

- `test_r1_origem_preserva_login_e_33_direitos` — conservar senha, identidade e direitos, acrescentando a vigência do alias. app/colaboradores/tests/test_contas_setores_escritor.py:63.
- `test_r5_admin_permite_dona_salvar_o_proprio_nome` — acrescentar recusa de mudança do nome da conta classificada. app/colaboradores/tests/test_contas_setores_escritor.py:168.
- `test_r6_reserva_sobrevive_a_exclusao_e_a_caixa` — conservar reserva também após remover alias. app/colaboradores/tests/test_contas_setores_escritor.py:172.
- `test_r9_trilha_falha_desfaz_tudo` — incluir rollback do alias. app/colaboradores/tests/test_contas_setores_escritor.py:210.
- `test_r12_preparacao_inativa_sem_privilegios_e_sem_login` — continuar recusando conta criada pelo +. app/colaboradores/tests/test_contas_setores_escritor.py:281.
- `test_R1_R40_caso_JSP04_e_provisoria_so_na_resposta` — conservar identidade e provar entrada pelos dois nomes. app/core/tests/test_contas_setores_tela.py:58.
- `test_campo_nao_autentica` — conservar recusas nas portas existentes. app/api/tests/test_login_campos.py:38.
- `test_cpf_formatado_funciona` — acrescentar igualdade de consultas. app/api/tests/test_login_helpers.py:48.
- `test_S8_api_login_refresh_e_webview` — conservar marca e comportamento de tokens. app/core/tests/test_senha_da_conta_de_gestao.py:241.

**Contratos de fonte**

- Registro de escritor único. app/core/portas.py:475-480.
- Censo de escritas e validade das portas declaradas. app/core/tests/test_censo_escritas.py:298,354.
- Inventário de dados pessoais. bin/sombra_regras_pessoais.py:7-8,100.
- Checagem de import tardio antes da prova. bin/import_tardio_contra_o_ar.py:150-217.
- Igualdade dos 33 direitos. app/colaboradores/tests/test_contas_setores_catalogo.py:69.

## obras em voo

| Obra | Interseção identificada |
|---|---|
| Comboio c52 | Lista exata de arquivos [nao verificado] |
| Fatia 2 anterior | Contrato cita `credenciais.py` e `login_helpers.py`. app/docs/RELATO.md:25325 |
| Conta própria de Campo | Compartilha `models.py` e `contas_setores.py`. app/docs/CORTES.md:3567-3578 |
| Três telas do celular | Dependência da identidade e ligação de Campo. app/docs/CORTES.md:3576 |
| Peça B | Consome o escritor, os atos admissíveis e a reserva entregues em A. app/core/views_contas_setores.py:487,585-634 |

## padrao

- **Single Writer Principle**, escritor único. app/docs/GLOSSARIO.md:12; app/docs/LEIS.md:65.
- **Parallel Change / Expand-Contract**, migration aditiva e conservação do dado histórico. app/docs/GLOSSARIO.md:18.

## tamanho

Estimativa de orçamento para construção [nao verificado].

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `core/signals.py` ou camada comum equivalente | 32 | |
| `colaboradores/models.py` | 8 | |
| Migration aditiva | 29 | |
| `colaboradores/services/contas_setores.py` | 62 | |
| `core/admin.py` | 12 | |
| Inventário de dados pessoais | 2 | |
| `test_contas_setores_escritor.py` | | 110 |
| `test_login_campos.py` | | 105 |
| `test_contas_setores_tela.py` | | 35 |
| `test_senha_da_conta_de_gestao.py` | | 35 |
| **Total estimado** | **145/150** | **285/300** |

Cabe em estimativa, com pouca folga. A interface de alias, a busca e a apresentação dos nomes ficam na peça B, conforme a divisão expressa no aval. [nao verificado].

Nenhum arquivo foi alterado. Os sete comandos solicitados foram executados. A suíte, a contagem real do diff, os dados de produção e a confirmação independente do hash permanecem [nao verificado]. [nao verificado]

## perguntas de lei

1. **Se existir conta já classificada cujo nome vigente diverge do nome anterior reservado, qual deve nascer como alias?** A lei do escritor único exige preservar o estado e a trilha, mas não escolhe entre esses dois nomes. app/docs/LEIS.md:65; app/colaboradores/services/contas_setores.py:299; app/core/admin.py:118-128. Recomendo preservar a entrada vigente e a reserva histórica. A existência desse caso no estoque permanece [nao verificado].

PERGUNTAS DE LEI: 1

## 29/12 22:26 · sessao afc45d229fc5 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir o censo da peca (A) | onde: app/docs/CORTES.md:3572

**DIVERGENCIA**

Nenhuma restante. A correção do item (6) resolve a divergência anterior. A conta Campo vale quando recebe pessoa e a conta interna em preparação espera a virada. app/docs/CORTES.md:3572; app/core/credenciais.py:313.

**1. ENTRADA-DE-OBRA**

- (a) Parcialmente. Código, vínculo e reserva existem. Alias e entrada pelos dois nomes faltam. app/colaboradores/services/contas_setores.py:295; app/api/login_helpers.py:152.
- (b) O escopo autorizado tem impacto zero em folha, ponto e batida. A medição em produção permanece [nao verificado].
- (c) A alteração exige a entrada e a tela existente de Contas. app/core/urls.py:52; CLAUDE.md:268.
- (d) Nenhuma mudança necessária no juiz de acesso identificado. app/colaboradores/mixins.py:348.
- (e) Tetos escritos no anexo x_1. A: 150/300; B: 500/500; uma volta cada. CLAUDE.md:277.

**2. AVAL, ITEM POR ITEM**

- (1) Conforme a emenda dos dois nomes. Preservar troca obrigatória, CPF e recusas existentes. app/docs/CORTES.md:3197; app/api/views_core.py:215.
- (2) Conforme. Reserva, revisão e trilha têm escritor próprio. app/core/portas.py:479; app/colaboradores/services/contas_setores.py:178.
- (3) Conforme. O admin precisa da nova trava de edição. app/core/admin.py:118; app/core/admin.py:167.
- (4) Conforme a emenda das pílulas. Contadores e listas precisam compartilhar universo. app/docs/CORTES.md:3261; app/docs/LEIS-UI.md:12.
- (5) Conforme. A conversão já existe individualmente. Conversão coletiva exige atomicidade. app/colaboradores/services/contas_setores.py:95; app/docs/LEIS.md:65.
- (6) Conforme após x_3. Campo sem alias, senha, pessoa externa ou espera pela virada. app/docs/CORTES.md:3571-3573.
- (7) Conforme. Reutilizar admissibilidade, travas e confirmações existentes. app/colaboradores/services/contas_setores.py:197; app/docs/CORTES.md:3259.
- (8) Conforme a emenda expressa da obrigatoriedade de praça. app/docs/CORTES.md:3199; app/colaboradores/services/contas_setores.py:132.
- (9) Conforme. Desfazer condicionado à revisão e às regras do escritor. app/colaboradores/services/contas_setores.py:178; app/docs/LEIS.md:65.
- (10) Conforme. Atividades mantém seu leitor único. app/docs/CORTES.md:3234; app/core/atos_de_gestao.py:640.
- (11) Conforme as leis de UI. app/docs/LEIS-UI.md:39-95.
- ETIQUETA e EMENDA conformes, com preservação dos direitos até a virada. app/docs/CORTES.md:2927-2930.
- REGISTRAR, VEZ e QUEM E COMO conformes ao escopo e rito. app/docs/CORTES.md:3460-3467; CLAUDE.md:327-335.

**OBSERVACAO**

1. A obra de limite de tentativas tem autorização para medida e contrato. A correção preserva essa separação. app/docs/CORTES.md:3710.
2. O censo deve incluir comandos que procuram contas pelo nome, obrigação ainda vigente. app/docs/CORTES.md:3198.
3. Preservar o motivo visível sem botão de ação inadmissível, conforme x_3. app/docs/LEIS-UI.md:39.
4. Acrescentar ao rito o checador de import tardio após o commit e antes da reserva da VM, inclusive na peça empilhada. app/docs/CORTES.md:2419-2420.
5. A tabela da virada continua exigida, inclusive contas sem setor e logins pessoais com direitos diretos. app/docs/CORTES.md:2927; app/docs/CORTES.md:3463.

**3. PORTAS**

- Site, API nas duas cascas e admin. Site e API compartilham `autenticar_colaborador`; admin usa `LoginAdmin`. app/core/views.py:60; app/api/views.py:227; app/api/views_core.py:206; app/core/admin.py:140.
- O comando de diagnóstico também chama `authenticate`. WebView usa token e o painel público remete ao admin. app/colaboradores/management/commands/diagnostico_login.py:57; app/core/views.py:1254; app/tenants/views.py:21.

**4. `_em_preparacao`**

Lê conta com código fora de Campo e ausência de reserva do tipo `anterior`. Dar ou retirar alias deve conservar essa reserva, evitando alterar a resposta. app/core/credenciais.py:313-315; app/colaboradores/services/contas_setores.py:299.

**5. PLANO**

- 1 e 2 conformes à entrada e ao censo. 3 e 4 conformes à escrita única e à construção em cópia. CLAUDE.md:255-280; app/core/portas.py:475-479.
- 5 conforme após x_3, observada a checagem de import tardio. 6 conforme à prova dos 33 direitos. app/docs/CORTES.md:2419; app/docs/CORTES.md:2931.
- 7 conforme após incluir competência entregue nas três empresas. 8 conforme ao anexo x_1, REGISTRAR e Pronto. app/docs/CORTES.md:2927.

**6. PROIBIDO** — Compatível. Os atos disponíveis ao proprietário conservam as travas existentes. Nenhum arquivo fechado ao construtor é exigido pelo desenho; `models.py`, migrations e o raspador de nomes são permitidos. app/core/credenciais.py:455; bin/codex_pergunta.sh:317-359.

**7. SEGURAM OS DOIS POUSOS** — Perda de entrada vigente, entrada na conta alheia, entrada de bloqueada ou Campo, direito alterado ou sessão derrubada pela subida. Também cumprir os portões de prova, teto, navegador, suíte, bateria e leitura final do anexo x_1. CLAUDE.md:277; .claude/skills/cura-e-selos/SKILL.md:50; .claude/skills/raias-e-pouso/SKILL.md:41.

**NAO VERIFICADO** — Quantidade atual de contas, limite efetivo de tentativas por nome em produção, desenho externo, estado dos pedidos e provas futuras. Nenhum desses dados foi medido nesta leitura. [nao verificado]

## 29/12 22:25 · sessao 7fc5f8b039bc · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado de abertura indevida do ADMIN se mudar somente a porta | atos 59 | mais largos 7 | mais estreitos 10 | proximo: construtor da porta | onde: app/colaboradores/mixins.py:368

## 1. Tabela ato por ato

Comparação considerando a porta geral já igual à da Central. As diferenças de permissão da tela e do servidor estão indicadas separadamente.

**Perguntas de permissão**

- G = `is_staff` ou grupo `dp_rh`, `gestor`, `admin_ti`. Central exige G. `app/chamados/views.py:40,51,853`.
- A = `pode_agir_chamado`: departamento dono, gestor geral, departamento desconhecido ou conta sem competência declarada. `app/chamados/utils.py:35,55,60,76`.
- T = `is_staff` ou grupo `admin_ti`. `app/chamados/services/acoes_disputa.py:272`.
- C = `tem_acao('gerir_chamados')`. S = permissão contextual da Supervisão. `app/chamados/views_cobrar.py:448`.
- P = `regularizar_batida`. K = `ver_cadastro`. `app/ponto/services/retratar_humano.py:131`; `app/colaboradores/views.py:36`.

**Referências abreviadas da tabela** — cada sigla identifica o arquivo abaixo.

| Sigla | Arquivo |
|---|---|
| R / RC / RH | `app/chamados/views_resolver.py` / `app/chamados/services/resolver_caso.py` / `app/chamados/services/resolver_he.py` |
| V / F / CB | `app/chamados/views.py` / `app/chamados/services/fio.py` / `app/chamados/views_cobrar.py` |
| M / D / FC | `app/templates/chamados/partials/modal_fio.html` / `app/templates/chamados/detalhe_local.html` / `app/templates/chamados/fio_colaborador.html` |
| RP / RL / CP | `app/templates/chamados/partials/_resolver_pessoa.html` / `app/templates/chamados/resolver.html` / `app/templates/chamados/painel_gestao.html` |
| PV / CV | `app/ponto/views.py` / `app/colaboradores/views.py` |
| CG / VD / VL | `app/templates/colaboradores/partials/_calendario_grade.html` / `app/templates/ponto/partials/_veredito_dia.html` / `app/templates/ponto/partials/_veredito_lote_barra.html` |
| AD / DA | `app/chamados/services/acoes_disputa.py` / `app/chamados/views_disputa_admin.py` |

As rotas abaixo usam os nomes registrados em `app/chamados/urls.py:11,24-38,39-62`, ou o namespace indicado.

| Ato | Rota | Tela Resolver | Servidor Resolver | Tela Central/fio/detalhe ou equivalente | Servidor Central/equivalente | Comparação |
|---|---|---|---|---|---|---|
| 1. Lista, filtros, abrir pessoa/caso | resolver / resolver_pessoa | G, RL:108 | R:409,511 | G, CP:17 | V:853,1013 | igual |
| 2. Ligar | `tel:` | K, R:576; RP:21 | telefone entregue sob K, R:576 | G, M:14; `app/colaboradores/services/ficha.py:267` | V:1013,1074 | Resolver mais estreita |
| 3. Ver conversa e marcar lida | resolver_conversa | chamado presente, R:577; RP:129 | G, identidade e recibo, R:594-615 | G, M:126 | V:1013,1019 | igual |
| 4. Ver batidas, previsto e respostas do dia | resolver_pessoa | dia do caso, RP:139-150 | G, R:511,537 | só na Resolver nesse formato; calendário exige K, CV:2274 | CV:2274 | Resolver mais larga |
| 5. Ver mapa GPS | resolver_pessoa | coordenadas, RP:82-92 | G, RC:433 | G, FC:123 | V:792,818 | igual |
| 6. Ver espelho/calendário | colaboradores:calendario_ponto | K, R:556 | K, CV:2274 | só na Resolver embutido; calendário do cadastro | CV:2274 | igual |
| 7. Histórico HE, inclusive dias decididos | resolver_pessoa | `ver_folha` ou `autorizar_he`, R:518,527; RP:47 | V:895; RH:45 | Gestão HE, PV:927 | PV:927 | igual |
| 8. Abrir documento/atestado | ponto:servir_documento_ausencia | `ver_ausencias`, RC:229; RP:97 | PV:2153 | detalhe leva à ausência, D:214; V:1706 | PV:2153 | igual |
| 9. Aprovar ausência/atestado | ponto:aprovar_ausencia | `editar_ausencias` + A, RC:252,462 | PV:2806, `editar_ausencias` | painel exige `ver_ausencias`, decisão exige edição, PV:2107,2124 | PV:2806 | Resolver mais larga na leitura necessária ao botão; mais estreita por A |
| 10. Rejeitar ausência | ponto:rejeitar_ausencia | edição + A, RC:260,462 | PV:2911 | PV:2107,2124 | PV:2911 | Resolver mais larga na leitura necessária ao botão; mais estreita por A |
| 11. Validar resposta, inclusive implausível confirmada | resolver_decidir | A e resposta elegível, RC:113-124,462 | R:660; F:1108,1135 | A, M:126,287-324 | V:1013; F:1108,1135 | igual |
| 12. Não aceitar resposta | resolver_decidir | A, RC:130,462 | F:1108,1190 | A, M:126,337 | F:1108,1190 | igual |
| 13. Corrigir horário | resolver_decidir | A, RC:127,462 | F:1108,1190 | A, M:126,348 | F:1108,1190 | igual |
| 14. Aceitar GPS | resolver_decidir | A, RC:195,462 | F:1042 | A, M:548,554 | F:1042; V:474 | igual |
| 15. Aceitar GPS com advertência | resolver_decidir | A, RC:196,462 | F:1042 | A, M:548,565 | F:1042 | igual |
| 16. Recusar batida GPS | resolver_decidir | A e módulo adequado, RC:200,462 | F:1042,1046 | A, M:548,576 | F:1042 | igual |
| 17. Aprovar exceção de horário | resolver_decidir | A + `_pode_aprovar`, R:545; RC:438,462 | R:625,627 | A, M:643; D:238 | V:474,480 | Resolver mais estreita na tela; servidor igual |
| 18. Só responder | resolver_decidir | A, RC:205,450,462 | F:1328 | A, M:699-700 | F:1328 | igual |
| 19. Responder e encerrar | resolver_decidir | A, RC:207,462 | F:1328,1351 | A, M:700,716 | F:1328,1353 | igual |
| 20. Cobrar resposta individual | cobrar_chamado | C+A, RC:460,462 | CB:139,78 | A ou botão da lista, M:126,395; `app/templates/chamados/partials/_lista_chamados.html:85` | CB:139,78 | Resolver mais estreita na tela |
| 21. Cobrar todos | resolver_cobrar_massa | C, lado Cobrar, R:425 | R:405; CB:155,189 | G, CP:104 | CB:155,189 | Resolver mais estreita na tela |
| 22. Validar várias, prévia e confirmação | resolver_validar | C+S, R:467; RL:84-91 | R:370,381 | botão visível a G, CP:17; prévia C+S, CB:466 | CB:508,448 | Resolver mais estreita na tela |
| 23. Validar todas do chamado | resolver_validar | C+A, R:549 | R:370,381 | botão da lista por estado, `app/templates/chamados/partials/_lista_chamados.html:82-83` | CB:245,253 | Resolver mais estreita na tela |
| 24. Reenviar questionário | reabrir_disputa_supervisao | G+(C ou A), RC:326; V:65 | V:1556,1568,1605 | A, M:126,413 | V:1556,1568 | Resolver mais larga na tela; servidor compartilha C ou A |
| 25. Conferir data | conferir_data_pergunta | C, RC:337 | V:1462 | A+C no contexto parcial, M:126,177; F:873 | V:1462 | Resolver mais larga na tela |
| 26. Encerrar perguntas sem resposta | encerrar_disputa_admin | T, RC:322,348 | DA:52,37 | T, FC:12; `app/templates/chamados/disputa_admin.html:16` | DA:37,53 | igual |
| 27. Reabrir pela TI | resolver_decidir | T+A, RC:371-375 | F:1108; AD:325 | T+A, M:126,431 | F:1108; AD:325 | igual |
| 28. Perguntar ao colaborador/orfãos | resolver_decidir | G, RC:314,365 | F:1055; AD:246 | G, M:665 | F:1055 | igual |
| 29. Regularizar disputa | resolver_decidir | A, RC:371,382 | F:1108,1213 | A, M:126,398 | F:1108,1213 | igual |
| 30. Aplicar hora escrita na conversa | resolver_decidir | A, RC:371,391 | F:1108,1110 | A, M:126,143 | F:1108,1110 | igual |
| 31. Regularizar batidas, abrir lotes | regularizacao_painel | G+S, RC:359 | `app/chamados/views_regularizacao.py:19,28` | link direto, FC:19 | mesma rota | Resolver mais estreita na tela |
| 32. Aceitar folga sugerida | detalhe_local | G+A, RC:274,462 | V:474,487 | A, M:595 | V:474,487 | igual |
| 33. Confirmar cadastro errado | detalhe_local | G+A, RC:280,462 | V:494 | A, M:611,614 | V:474,494 | igual |
| 34. Realocar escala | detalhe_local | G+A, RC:282,462 | V:474,515 | A, M:611,623 | V:474,515 | igual |
| 35. Aplicar proposta de escala | resolver_decidir | `editar_escalas`+A, RC:295,462 | F:1008; `app/chamados/services/proposta_no_fio.py:136` | proposta presente, M:50 | mesma função, F:1013 | Resolver mais estreita na tela |
| 36. Recusar proposta de escala | resolver_decidir | `editar_escalas`+A, RC:295,462 | F:1016; `app/chamados/services/proposta_no_fio.py:168` | M:57 | mesma função | Resolver mais estreita na tela |
| 37. Trocar plantão | ponto:troca_de_plantao_confirmar | edição de escalas e ausências, RC:300; CG:92 | `app/ponto/views_troca_de_plantao.py:38,48,92` | calendário, CG:92 | mesma rota | igual |
| 38. Desfazer troca | ponto:troca_de_plantao_desfazer | mesmas permissões, `app/templates/ponto/partials/_troca_de_plantao.html:12` | `app/ponto/views_troca_de_plantao.py:38,114` | calendário, CG:92 | mesma rota | igual |
| 39. Autorizar HE | resolver_he | `autorizar_he`, R:542; RH:76 | RH:147; `app/ponto/portas/he.py:206` | PV:988 | mesma porta HE, PV:508 | igual |
| 40. Dar ciência HE individual | resolver_he | `autorizar_he`, RH:82 | RH:147 | Gestão HE, PV:988 | `app/ponto/portas/he.py:206` | igual |
| 41. Ciência HE em lote | resolver_he | `autorizar_he`, RH:86 | RH:147 | Gestão HE, `app/templates/ponto/gestao_he.html:144` | PV:555 | igual |
| 42. Inverter batida | ponto:flip_batida | K+P, CV:2274,2286; CG:142 | PV:3516 | calendário, CG:142 | PV:3516 | igual |
| 43. Retratar batida | ponto:retratar_batida | K+P, CG:142 | PV:3533 | calendário, CG:142 | PV:3533 | igual |
| 44. Desfazer retratação | ponto:desfazer_retratacao | K+P e prazo, CG:146 | PV:3545 | calendário, CG:146 | PV:3545 | igual |
| 45. Trabalhou | ponto:veredito_celula | K+P, CG:159; VD:58 | PV:3604 | só na Resolver embutido; calendário | PV:3604 | igual |
| 46. Falta/refazer falta | ponto:veredito_celula | K+P, VD:61,71 | PV:3604 | calendário, VD:61,71 | mesma rota | igual |
| 47. Justificar dia | ponto:veredito_celula | K+P, VD:62 | PV:3604 | calendário, VD:62 | mesma rota | igual |
| 48. Abonar dia | ponto:veredito_celula | K+P, VD:76-80 | PV:3604,3640 | calendário, VD:76 | mesma rota | igual |
| 49. Trabalharam, lote | ponto:veredito_celula | K+P, VL:10 | PV:3604,3656 | calendário, VL:10 | mesma rota | igual |
| 50. Faltas, lote | ponto:veredito_celula | K+P, VL:11 | PV:3604,3656 | calendário, VL:11 | mesma rota | igual |
| 51. Justificados, lote | ponto:veredito_celula | K+P, VL:13 | PV:3604,3656 | calendário, VL:13 | mesma rota | igual |
| 52. Cobrar este dia | cobrar_dia | K+P+S, CV:2317; VD:64 | CB:426,430 | calendário mostra sob P, VD:64 | CB:426,430 | Resolver mais estreita na tela |
| 53. Validar hora pelo calendário | ponto:veredito_celula | K+P, CG:159; `app/colaboradores/services/calendario.py:169` | PV:3604; `app/ponto/services/veredito_celula.py:342` | fio exige A, M:126,287; calendário usa P | F:1108 no fio; PV:3604 no calendário | Resolver mais larga frente ao fio; igual à porta do calendário |
| 54. Tornar feriado dia de trabalho | ponto:feriado_vira_trabalho | K+`editar_escalas`, CG:98; CV:2304 | PV:3737 | calendário, CG:98 | mesma rota | igual |
| 55. Ver ausência/desfazer abono | ponto:lista_ausencias | P; rótulo depende de `editar_ausencias`, CG:155-156 | PV:2217; PV:2179 | calendário, CG:155 | mesmas portas | igual |
| 56. Abrir quadro ADMIN | resolver_escala_admin | porta geral, CV:2309 | R:76,410,512 | só na Resolver; ADMIN do calendário | R:76 | Resolver mais larga se apenas mudar a porta |
| 57. ADMIN: aplicar escala | escala:aplicar_proposta_da_lista | G, sem recorte por posto, R:101 | `app/escala/views.py:830` | só na Resolver ADMIN; Cadastro x Realidade | mesma rota | igual |
| 58. ADMIN: vincular escala | colaboradores:vincular | edição cadastro + escalas, R:103 | CV:43,502 | tela de vínculos, CV:41 | CV:43,502 | igual |
| 59. ADMIN: folgas | escala:plano_folgas | `ver_escalas` e vínculo visível, R:105 | `app/escala/views_plano_folgas.py:28,40` | Plano de Folgas | mesma rota | igual |

Contagem por classificação principal da última coluna. Aprovar e rejeitar ausência têm diferenças nos dois sentidos.

Não encontrei botão próprio de histórico médico na Resolver. A porta existente é `historico_atestados`, com `ver_ausencias`. PV:3076,3079. O histórico da conversa e o histórico de HE estão nas linhas 3 e 7.

## 2. O que só se lê

- **Previsto, batidas, tipo do dia, diferenças de horário e GPS:** a gaveta entrega esses dados sem pedir K. O calendário exige K, mas o relógio resumido exige somente a porta geral. R:537,556; `app/chamados/services/resolver.py:360-392`; RP:139-150.
- **Respostas:** a lista mostra a última declaração e a gaveta reúne as respostas do caso. A Central já permite ler o fio inteiro sem autorização para agir. `app/chamados/services/resolver.py:242,270,385`; V:792,810.
- **Ausência:** datas, dias de trabalho/folga e data da entrega aparecem pela porta geral. O documento exige `ver_ausencias`. RC:229-244. O servidor do documento repete essa trava. PV:2153.
- **HE:** dias, minutos e decisões anteriores exigem `ver_folha` ou `autorizar_he`. A Central já oferece esse mesmo acesso pela pílula HE. V:895,904; R:518; RH:45,76.
- **Espelho:** competência ou semana, com K. R:556-566; CV:2274.
- **Telefone:** a Resolver exige K; o fio já recebe a ficha com contato. R:576; `app/colaboradores/services/ficha.py:267,271`.

## 3. As quatro contas se mudar somente a porta

| Conta | O que aparece | O que o servidor recusa / diferença |
|---|---|---|
| Só DP, direitos de faltas | Todos os casos, datas e respostas. Aprovar/rejeitar ausência própria da área. HE oculta se faltarem ambos os direitos de leitura. RC:252,260,462; V:895 | Lote de validação da Supervisão, HE sem autorização e atos dependentes de A fora do DP. CB:448; RH:147; F:1108. Se for staff, também poderá encerrar perguntas como na Central. DA:37 |
| Só Supervisão | Decisões dos chamados de sua área; calendário com K+P; HE se possuir um dos direitos correspondentes. RC:462; CV:2286; V:895 | Ausência sem edição, HE sem autorização, atos de outra área. PV:2806,2911; RH:147; F:1108. Se staff, T passa |
| TI | Acesso geral; com os direitos semeados e competência TI, vê os atos correspondentes. `app/colaboradores/mixins.py:411-428`; R:545 | Recusas por estado e alcance continuam. R:361-382,625-632 |
| Conta sem Central | Resolver não abre | 404 nas portas próprias, pois G continua exigida. V:51; R:47 |

**Atenção:** o calendário permite validar hora pela permissão de regularizar batida, enquanto o fio exige autorização da área. Uma conta com P e fora da área pode encontrar essa decisão na Resolver embutida, pela porta de calendário já existente. PV:3604; F:1108; `app/ponto/services/veredito_celula.py:342`. A ocorrência concreta nas quatro contas é [nao verificado].

O DP sem `autorizar_he` não autoriza HE. O DP com `ver_folha` ainda a lê. A semeadura atual do DP inclui `ver_folha`. Portanto, o caso de origem precisa de uma conta com os direitos de faltas especificados no aval. `app/colaboradores/mixins.py:400-410`; V:895; RH:147.

## 4. Só da TI — ADMIN

| Lugar | Pergunta hoje |
|---|---|
| Calendário, oferta do botão | `pode_abrir_resolver`, CV:2309 |
| Rota do fragmento roxo | `_exige_acesso`, R:75-76 |
| Pessoa indicada na URL da lista | `_exige_acesso` e depois `_pessoa_escala_admin`, R:409-410 |
| Quadro da escala na gaveta | `_exige_acesso` e depois `escala_admin`, R:511-516 |

Os quatro passam hoje por G + `ver_saude_sistema`. `app/colaboradores/mixins.py:368`. Nenhum quinto consumidor específico do ADMIN encontrado no censo. O fragmento é renderizado em `app/templates/colaboradores/calendario_partial.html:53`.

Demais consumidores da porta geral: validação R:360, cobrança R:392, lista R:409, pessoa R:511, conversa R:594, decisão R:641, HE R:679. A origem de atos compartilhados também pergunta pela porta, V:57-60, usada na conferência V:1459, reenvio V:1555 e encerramento DA:52.

## 5. Diferença entre texto e código — AVISO

- **Encerrar disputa, só TI:** `app/docs/CORTES.md:2113,2984`. A Central aceita qualquer `is_staff` ou membro de `admin_ti`. DA:37.
- **Reabrir pela TI:** RC:376; comentário e recusa AD:316,326. O código aceita T, acrescentando a área do chamado no fio. AD:272; F:1108.
- **Aprovação de exceção:** comentário diz gestor e `admin_ti`, mas `is_staff` também passa. V:70-74.
- **Documento de ausência:** comentário diz somente staff, mas a porta aceita qualquer conta autorizada em `ver_ausencias`. PV:2148,2153.

Para a sessão contar: contas ativas com **T e sem `ver_saude_sistema`**. Para reabertura, cruzar também com A de cada chamado. Para distinguir pertencimento real à TI do direito emprestado, conferir a competência do setor. `app/colaboradores/mixins.py:128,338-365`; AD:272; F:1108.

Quantidade de contas em produção em cada condição: [nao verificado]. Os anexos fornecidos não contêm esse censo.

## 6. Menor mudança

| Linhas a tocar | Mudança | Estimativa de produto |
|---|---|---:|
| `app/colaboradores/mixins.py:368` | Porta geral igual a G; pergunta própria ADMIN conserva G + saúde do sistema | 5–7 |
| CV:7,2309; R:32,76,410,512 | Usar pergunta ADMIN nos quatro lugares, com recusa antes da leitura especial | 9–12 |
| R:48; RC:252,260,295,462 | Acertar oferta de ausência e proposta pela autoridade da porta correspondente; evitar que a guarda genérica A esconda atos com direito próprio | 7–11 |
| R:549; RC:326,337 | Preservar as guardas de servidor de validação, reenvio e conferência | 0–3 |

**Estimativa: 21–33 linhas de produto e 115–150 de teste** [nao verificado]. Cabe no teto em princípio. A equivalência entre validar hora no fio e pelo calendário precisa ser conferida antes de fechar o construtor, pois as duas portas existentes perguntam direitos diferentes. F:1108; PV:3604. [nao verificado]

Testes que acompanham a mudança: [nao verificado]

- `app/chamados/tests/test_resolver.py:132` — passar a testar G.
- `app/chamados/tests/test_resolver_decide.py:814` — separar abertura, leitura de HE e autorização.
- `app/chamados/tests/test_resolver_mais_portas.py:326,354` — origem compartilhada com a nova porta.
- `app/chamados/tests/test_escala_botao_admin.py:46,61,108` — pergunta própria e recusa dos três endereços especiais.
- `app/chamados/tests/test_resolver_decide.py:667,1011,1030,1352` e `app/chamados/tests/test_resolver_gaveta.py:269` — paridade de área, ausência e calendário.

## 7. Quem mais muda

- Toda conta que satisfaz G sem `ver_saude_sistema` ganha a Resolver. V:51; `app/colaboradores/mixins.py:368`.
- O botão Resolver da Central deve acompanhar a mesma pergunta geral, conforme `app/docs/CORTES.md:2980`. Não encontrei esse botão implementado na cópia examinada de `app/templates/chamados/painel_gestao.html`. Sua implementação no ar é [nao verificado].
- A virada das contas altera a fonte de `tem_acao`, o alcance e os departamentos, conforme `app/docs/CORTES.md:2921-2924`. A presente obra pode conservar as perguntas existentes.
- A abertura e os atos dependem dos direitos efetivos de cada conta, não apenas do rótulo DP ou Supervisão. `app/colaboradores/mixins.py:128,338-365`.

**Conclusão:** bloquear a abertura do ADMIN junto com a mudança geral e conferir a diferença entre as duas portas de validar hora. R:76,410,512; CV:2309; F:1108; PV:3604.

Leitura estática, sem prova no navegador ou em produção. Hash Git da cópia [nao verificado]. Nenhum teste executado. [nao verificado]

## 29/12 22:25 · sessao 69c8efb4cd22 · O280 · leitura · origem=Code

RESUMO: pausa e janela ainda chegam julgadas pelo v2 | produto 148 | teste 138 | casos 26 | leis 14 | proximo: brief do construtor | onde: app/ponto/calculador/alimentacao.py:96-195

## 1. Mapa curto

- A fatia 3 depende exclusivamente da porta de dia e pares da fatia 2. A prova verde da fatia 2 está [nao verificado]. [nao verificado]
- O calculador já recorta segmentos, soma trabalho e aplica rubricas. Ainda recebe do v2 as pontas efetivas, intervalos, desconto da pausa, base da HE e indenização da pausa pré-assinalada. `app/ponto/calculador/alimentacao.py:35-47,107-195`
- `periodo_do_dia` recebe os intervalos julgados. `reler` ainda consulta carimbos financeiros do v2, inclusive a base da HE. `app/ponto/calculador/periodo.py:335-354,764-801`
- A fatia entrega os fatos necessários às regras 4–9 e 35 do mapa. A unificação da indenização permanece na 6, o noturno na 7 e as rubricas da HE na 8. Fonte: x_3, seção 6.1.
- A cópia está acessível. A confirmação independente do hash por Git, a situação dos arquivos em voo e os resultados da suíte estão [nao verificado]. [nao verificado]

## 2. Censo dos leitores e escritores

Referências abreviadas neste dossiê: `A` = `app/ponto/calculador/alimentacao.py`, `P` = `app/ponto/calculador/periodo.py`, `R` = `app/ponto/calculador/regras.py`, `M` = `app/ponto/motor_calculo_v2.py`, `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`, `L` = `app/docs/LEIS.md`, `C` = `app/docs/CORTES.md`.

**leitores:**

- `segmentos_do_motor` — `insumos_do_calculador`, uma vez por resultado. A:350-362.
- `pausas_descontadas_do_motor` e `entrada_e_pausas_da_base` — alimentação e releitura, por período. A:156-195, P:764-785.
- `segmentos_do_par` — alimentação e período do dia, por par fechado. A:163,192, P:353.
- `periodo_do_dia` — releitura, por período e novamente quando há base distinta. P:776-785.
- `insumos_do_calculador` e `rubricas_por_dia` — fechamento lateral por colaborador/competência. `app/ponto/services/fechamento.py:1525-1556`.
- As mesmas duas funções — DIFF, por colaborador. `app/ponto/management/commands/diff_calculador.py:345-346,451-461`.
- Pontas efetivas, pausa, minutos da base — noturno, HE, pontualidade e releitura. M:1149-1185,3014-3015, A:107-192, P:764-801, R:414,453-460.
- `intervalos_do_turno` — adaptador, realizado, grade e motor. `app/ponto/adaptador_motor.py:53,81`, `app/ponto/turnos.py:739`, `app/escala/utils.py:457-468`, M:2223,3003,3456.
- `pausas_abaixo_do_piso` — mesmos fatos da geometria e serviço de piso. `app/ponto/turnos.py:532-550`, `app/ponto/services/piso_intervalo.py:26,56`.
- `periodos_do_dia` — chamados, turnos, motor, Cadastro x Realidade e exportação. `app/chamados/juizes.py:1094`, `app/ponto/turnos.py:1583,1645`, M:638,677,2227, `app/escala/services/cadastro_realidade.py:286,301`, `app/folha/export.py:1389-1394`.
- `intervalo_cadastrado` — validação da escala, juiz da ata, calculador, DIFF e motor. `app/escala/models.py:679,1049`, `app/ponto/juiz_batida.py:375,417`, P:518-519, A:480, M:945,1208-1213,2242.
- `entrada_efetiva`, `saida_efetiva`, marcos e limites — motor e calculador. M:1820-1822,1971,2021, A:274, R:30-31.
- Recortes da janela — espelho, calendário, tela e PDF. `app/ponto/services/espelho.py:438-444,742-768`, `app/ponto/views.py:163-164`, `app/templates/ponto/espelho.html:204`, `app/colaboradores/services/calendario.py:607-613`, `app/relatorios/pdf_espelho.py:651`.
- Decisões HE — motor, Gestão de HE, retrato de pendências, ponta pequena e rescisão. M:1655-1677, `app/ponto/services/gestao_he.py:69-95,123`, `app/ponto/services/he_pendente_lavrado.py:220,297`, `app/ponto/services/ponta_pequena.py:53`, `app/folha/services/rescisao_txt.py:63-86`.
- Cadastro da janela por empresa — motor, espelho, calendário e exportação. M:1648-1650,1919-1925, `app/ponto/services/espelho.py:438-444`, `app/colaboradores/services/calendario.py:610-613`, `app/folha/export.py:1179`.
- TXT — lê rubricas do fechamento e pendências HE. `app/folha/export.py:491-519,1179-1222`, `app/folha/porta_export.py:192,545`.
- Versão lateral `oraculo` — comandos de lavra, fotografia e auditoria. `app/ponto/management/commands/recalcular_fechamento.py:81-92,202`, `app/ponto/management/commands/lavrar_dias_pagos.py:52,125`, `app/chamados/services/foto_e4b.py:300`.

**escritores:**

- Pontas efetivas e intervalos do período — `MotorBase._carimbar_segmento`. M:2259-2267.
- Base da HE — `_escrever_base_da_he` e `_gravar_base_da_he`. M:2071-2087.
- Desconto e recuperação da entrada — corpos dos motores e `_recuperar_entrada`. M:2089-2100,3246-3269,3710-3722.
- Pausa pré-assinalada — `_pausa_pre_assinalada`. M:2194-2257.
- Resultado da releitura — `reler`, nos objetos do ensaio. P:790-820.
- Decisão HE — `_gravar`, `decidir_he`, atos em lote e revogação. `app/ponto/portas/he.py:46-96,224-237,263-294,424-458,563-651`.
- Cadastro da empresa — `atualizar_empresa`, admin e comando específico. `app/colaboradores/services/estrutura.py:88`, `app/colaboradores/admin.py:37`, `app/ponto/management/commands/aplicar_janela_he_total.py:101-129`.
- DNA dos marcos e pausas — produtor da célula. `app/ponto/management/commands/gerar_celulas.py:36-89`.
- Dinheiro diário pago e versão lateral — fechamento. `app/ponto/services/fechamento.py:1470-1497,1537-1556`.
- **Novo escritor em memória:** somente a porta proposta da fatia 3, com retorno próprio e sem campos persistidos. Base do isolamento: A:50, `app/ponto/services/fechamento.py:1567-1577`.

A frequência acima é a do código. Frequência efetiva em produção e exaustividade de chamadas dinâmicas [nao verificado].

## 3. Quem responde

| Pergunta | Autoridade e resposta | Entrega atual do v2 e regra |
|---|---|---|
| Qual foi a pausa batida? | `intervalos_do_turno(turno)` devolve pares de instantes julgados; `pausas_abaixo_do_piso(turno)` devolve os inferiores a 15 min. `app/ponto/turnos.py:485-550` | M:3246,3710 condiciona desconto pela duração. Pausa reconhecida sai do trabalho, inclusive na jornada curta. L:79-82, CLT art. 71 §2. |
| Qual o papel das marcas? | `periodos_do_dia(celula,tipo_escala,*,com_intervalo=True,vinculos_por_id=None,ata_recusada=False,conferir_tipo_nominal=False)` devolve bordas, pausas, fonte, orfandade, dúvida e abertura. `app/ponto/juiz_batida.py:225-445` | M:638,677,2227. A ata resolve papel; o instante exato vem da batida. L:121-122. |
| Qual a pausa cadastrada? | `EC.pausas_do_dia(data,celulas=...)` e `intervalo_cadastrado(tipo_escala,dia,*,cadastro=True,pausas=...)` devolvem janelas e minutos/fonte. `app/escala/models.py:1433-1475`, `app/ponto/juiz_batida.py:136-188` | M:2194-2257 decide elegibilidade e recorte. L:71,79-82. |
| Quando a fixa sai? | Ata fechada/alinhada, cadastro do dia e janelas alcançadas. Duração sem horário segue corte próprio. `app/core/juizes.py:1218-1225`, C:954,1002,1015,1018 | M:2194-2257 cobre janelas fixas em ramos específicos. Duração sem horário exige tratamento explícito conforme C:954,1018. |
| Onde caem os marcos? | `marco_no_dia`, `marco_de_saida`; `turno_cruza_meia_noite(hi,hf)`. Datetimes locais conscientes do fuso. `app/ponto/janela_he.py:20-61` | M:1763-1925 resolve antes de clipar. L:117,119. |
| Cadastro descreve o dia? | Predicado puro `_ContextoPontualidade._cadastro_nao_descreve`, que já empresta a autoridade. R:90-126, M:2358-2373 | Julgamento pelas duas bordas cruas do dia, ambas estritamente além de 180 min. L:118. |
| Qual a janela da HE? | `entrada_efetiva(entrada,hi,piso_min,teto_min,extra_min,dia)` e `saida_efetiva(saida,marco_saida,piso_min,teto_min,extra_min,dia)` devolvem instante, minutos fora e excesso de teto. `app/ponto/janela_he.py:107-200` | M:1946-2066 compõe trabalho e base HE. L:117 contém as duas emendas factuais. |
| HE fixa autorizada? | `EC.extra_declarada_do_dia(data,celulas=...)`, minutos antes/depois. `app/escala/models.py:1477-1504` | M:1595-1629 memoiza. A célula existente responde inclusive zero. |
| Dia autorizado? | `DecisaoHE.objects.vigentes()` unido às recusas do sistema; mapa carregado com estado por dia. `app/ponto/models.py:1306-1378`, M:1655-1677 | Autorizado libera ambas as pontas; recusa conserva o padrão. Falha da consulta é distinta de consulta vazia. L:117. |
| E folga/feriado? | `eh_dia_trabalho`, `escala_certa_no_dia` e classificação do feriado, entregues pela alimentação. `app/core/juizes.py:193-197`, `app/escala/services/escala_certa.py:49` | M:1679-1760 bloqueia o dia elegível integralmente fora da janela. Feriado com escala certa segue as ressalvas de L:117. |

## 4. Contrato da porta nova

**Proposta:** `pausa_e_janela_dos_julgados(dias_pareados, *, cadastro_por_dia, decisoes_he)` em `app/ponto/calculador/pausa_janela.py`. Complementa a porta da fatia 2. Endereço definitivo desta última [nao verificado]. Base: A:50-195, P:288-354.

- Entrada da fatia 2 por `(colaborador_id, dia_da_jornada, vínculo)`: período, bordas cruas, pausas reconhecidas, marcas em dúvida, turnos separados e identificação das batidas de origem. L:119,121-122,155.
- Cadastro carregado por dia: célula/DNA/ata, vínculo e tipo, marcos, pausas, previsto, empresa, configuração da janela, HE declarada, classificação trabalho/folga/feriado e certeza. `app/escala/alimentacao.py:248`, `app/escala/models.py:1365-1504`, M:1763-1925.
- Retorno por período: envelope factual, envelope da base HE, pausas julgadas e recortadas em cada envelope, segmentos líquidos, duração sem horário quando aplicável, minutos fora do trabalho, minutos de ponta pendentes de HE, fonte, estado e pendências. A:50-195, R:729-743.
- Instantes conservam segundos e microssegundos. Medidas em minutos são `total_seconds()/60`. A ata pode reconhecer uma marca em HH:MM e a batida correspondente fornece o instante original. L:121, P:353, `app/ponto/juiz_batida.py:344-445`.
- Ausência de resposta permanece identificada. Par incompleto conserva a parte fechada; marca avulsa ou em dúvida fica para o DP. L:122, P:335-354.
- Sem célula, o juiz de vínculo e o cadastro aplicável continuam disponíveis. A evidência ausente para pré-assinalação fica declarada; a porta conserva a pausa efetivamente julgada. M:2194-2233, `app/escala/models.py:1433-1475`.
- A troca de vínculo e o dia de competência chegam resolvidos da fatia 2. Pontas da madrugada usam o cadastro e a autorização desse dia, inclusive na fronteira entre competências. L:119,155.
- Carregamento por empresa e janela, incluindo bordas temporais da fatia 2, antes do laço de pessoas. Mapas de células `(id,dia)`, vínculos com tipo, batidas apuráveis e decisões por `(id,dia)`. A consulta de decisões segue o modelo de lote de `app/ponto/services/he_pendente_lavrado.py:217-221`, com a união exigida em M:1667-1677.
- A função pura recebe esses mapas completos. Nenhuma consulta ao banco por pessoa ou período. `app/ponto/tests/test_s5b_porta_unica.py:182-245`, B:3744-3769.

## 5. Decisões para construir

- **D-1** — Acrescentar a etapa à porta da fatia 2 e criar modo explícito de leitura no DIFF, antes da chamada à autoridade financeira atual. `app/ponto/management/commands/diff_calculador.py:148-155`.
- **D-2** — Consumir os períodos e o papel das marcas já julgados; recuperar os instantes exatos pela identidade fornecida pela fatia 2. L:121, `app/ponto/turnos.py:485-550`.
- **D-3** — Descontar toda pausa reconhecida dentro do envelope factual, qualquer que seja a duração do trabalho. L:82, CLT art. 71 §2.
- **D-4** — Medir cada período separadamente. O vão entre jornadas separadas, mesmo atribuídas ao mesmo dia, permanece fora da pausa. P:119-126, `app/ponto/calculador/nucleo.py:116-135`.
- **D-5** — Pausa real e resposta sobre pausa inferior ao piso precedem a pré-assinalação. Preservar a resposta do juiz sem fabricar uma pausa fixa adicional. M:2219-2233, L:79-82.
- **D-6** — Para fixa elegível, consumir todas as janelas do DNA e encadeá-las pelo leitor existente `cadeia_do_dia` ou produtor canônico de marcos. Recortar pela interseção. `app/escala/utils.py:354-365`, `app/ponto/management/commands/gerar_celulas.py:36-66`, M:2270-2315.
- **D-7** — Duração sem horário: publicar o desconto devido acima de quatro horas, com fonte e eventual pergunta; carregar primeiro contra base e trecho diurno. A distribuição financeira posterior recebe esse fato. C:954,1015,1018.
- **D-8** — Julgar L-084 uma vez pelas bordas do dia, antes dos recortes. Ambas acima de 180 min retiram o dia da janela e da presunção de pausa pelo horário incompatível. L:118, R:90-126.
- **D-9** — Aplicar vigência, ativação, piso, teto de cada ponta, HE declarada e decisão do dia. Usar os dois helpers da janela com parâmetros explícitos. M:1630-1653, L:117.
- **D-10** — Construir primeiro a base HE. Ancorar o marco de saída pelo dia julgado. Para medir a sobra da saída, usar `saida_efetiva` com o marco absoluto e `dia=None`, pois o parâmetro `dia` ativa a exceção factual dentro do helper. `app/ponto/janela_he.py:41-61,180-200`.
- **D-11** — A saída factual conserva o trecho posterior pelo texto emendado da L-097, inclusive a saída de turno diurno depois da meia-noite. A entrada factual antecipada é conservada no alcance autorizado para turno que cruza, 12x36 e Comercial. `app/docs/PROMPTS.md:2846,2928,3052,3065`, C:961, L:117.
- **D-12** — Intersectar a base com o envelope factual. Par integralmente fora da base gera base vazia, sem duração negativa. Conservar o fato e sua pendência. M:2056-2066, B:5042-5060.
- **D-13** — Recortar a pausa duas vezes, uma em cada envelope; somar os segmentos pelo núcleo existente. O noturno futuro recebe o envelope inteiro e os intervalos. P:288-305,487-512.
- **D-14** — Separar minutos excluídos do trabalho dos minutos pendentes de autorização HE. Preservar as entradas distintas da pontualidade. L:113,117, C:961.
- **D-15** — Folga comum elegível sem autorização tem base bloqueada; feriado elegível segue o corte próprio, respeitando recusa e consulta indisponível. A classificação salarial chega das fatias correspondentes. M:1679-1760, L:117.
- **D-16** — Entregar fonte, duração devida, gozo e evidência de pré-assinalação à fatia 6. O piso 4–6 h está respondido pelo O270; a resolução da indenização e do pino correspondente fica na fatia 6. `app/docs/BACKLOG.md:1774`, B:3682-3707.
- **D-17** — A saída da porta alimenta a bateria e o DIFF diretamente, usando `segmentos_do_par` e `minutos_do_oraculo` por período. A cadeia lateral continua consumindo a porta atual. P:288-305, `app/ponto/calculador/nucleo.py:104-135`, `app/ponto/services/fechamento.py:1525-1556`.

## 6. Casos pela lei, antes do código

Todos os horários abaixo são de 2026, salvo os explicitamente de 2027. `D` = 20/12 e `D+1` = 21/12. `W` = trabalho factual líquido da pausa; `H` = base líquida da HE; `I` = indenização da pausa. As configurações sintéticas são propostas de teste. [nao verificado]

Arquivo de destino dos 26 grupos: `app/ponto/tests/test_o280_f3_pausa_janela.py`, novo, integrante da bateria pela regra. Referência da integração: B:3639-3717,4972-5252.

| Caso | Cadastro | Batidas | Resposta da lei, em minutos | Lei/fonte |
|---|---|---|---|---|
| 1. Origem col1102 | 12x36 sintético 19–07, pausa 01–02, marcas intermediárias de intervalo | D 18:57; D+1 01:01,02:01,06:51 | W=364+290=654, H=651 com janela ativa sem autorização, I=0 | C:3663, x_1; L:79-82,117,119 |
| 2. Segundos da origem | Mesmo cadastro sintético | D 18:57:00; D+1 01:01:30,02:01:00,06:51:30 | W=364,5+290,5=655; pausa 59,5; I=0 pela tolerância | L:80; segundos reais [nao verificado] |
| 3. Pausa em jornada curta | Pausa 12–13 | D 09:30,12:00,13:00,15:00 | W=150+120=270; pausa=60 | L:82, B:3639 |
| 4. Duas pausas | 08–19, 12–13 e 16–16:15 | D 08:00,12:00,13:00,16:00,16:15,19:00 | W=660−75=585; pausa=75 | L:82, B:3709 |
| 5. Pausa deslocada | 08–19, intervalo devido 60, pausa reconhecida | D 08:00,14:40,15:10,19:00 | W=660−30=630; I=30 | L:80-82, B:3815 |
| 6. Abaixo do piso da geometria | Par assinalado, duração 14:59 | D 08:00,12:00,12:14:59,17:00 | Juiz publica pausa abaixo do piso, trabalho=540; conservar evidência | `app/ponto/turnos.py:485-550` |
| 7. Piso exato | Pausa assinalada | D 08:00,12:00,12:15,17:00 | Pausa reconhecida=15; W=540−15=525 | `app/ponto/turnos.py:485-550` |
| 8. Pausa cruza a borda da janela | 08–17, janela ativa | D 07:30,07:50,08:20,17:00 | Envelope efetivo 08–17; pausa alcançada=20; W=H=520 | L:82,117; M:2270-2315 |
| 9. Fixa congelada | DNA 11–12; template atual 10–11:30; ata fechada | D 07:00,19:00 | W=720−60=660; fixa=60; I=0 se pré-assinalada | L:71,79-82; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:355-365` |
| 10. Fixa parcialmente alcançada | 18–19, sem janela HE ativa, ata válida | D 10:00,18:20 | W=500−20=480; pausa recortada=20 | L:82; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:408-420` |
| 11. Fixa inteiramente fora | Mesmo cadastro | D 10:00,17:30 | W=450; desconto=0 | L:82; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:421-443` |
| 12. Par dentro da fixa | Pausa 11–12, ata válida | D 11:15,11:45 | W=30−30=0 | L:82; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:549-566` |
| 13. Duração sem horário | 60 min, sem batida de pausa e sem trilha de indenizável | D 08:00–12:00; variante 08:00–12:01 | W=240; variante W=241−60=181 com desconto e pergunta pertinente | C:954,1018 |
| 14. Autorização | 12x36, 19–07, pausa 01–02; autorizado em D | D 18:30; D+1 01:00,02:00,07:30 | W=H=780−60=720; pendências=0 | L:117 |
| 15. Recusa/silêncio | Mesmo cadastro, `nao` ou mapa consultado vazio | Mesmas marcas do 14 | W=720; H=720−60=660; 30+30=60 pendentes ou recusados | L:117 |
| 16. HE fixa, piso e teto | Entrada 08, extra declarada 20, piso 0, teto 60 | D entrada 07:40, 07:39:59, 06:40 ou 06:39 | Sobras=0; 1/60; 60; 61. Só 61 excede teto. | `app/ponto/janela_he.py:85-136`, L:117 |
| 17. Cauda diurna | 08–17, pausa 12–13, saída ativa | D 08:00,12:00,13:00,17:30 | W=570−60=510; H=540−60=480; ponta=30 | L:117, `app/docs/PROMPTS.md:3065` |
| 18. Diurno passa da meia-noite | 15–23:50, pausa 19–20 | D 15:00,19:00,20:00; D+1 00:10 | W=550−60=490; H=530−60=470; ponta=20 | L:117,119, `app/docs/PROMPTS.md:2928` |
| 19. I28, cauda em segundo par | 19–07, previsto 720, D+1 folga, janela ativa | D 18:51; D+1 07:04,07:32,07:43, dois períodos julgados | W=733+11=744; H=720+0=720; HE de ponta sem autorização=0 | B:5092-5127,5234-5252, L:117 |
| 20. Par todo antes do marco | 19–07, janela ativa, período do dia já julgado | D 17:30–18:30 | W=60; H=0, base vazia | B:5042-5060, L:117 |
| 21. L-084 | Escala 14:40–23, pausa 18–19 | D 10:00:07.385–18:20:57.797 | Ambas pontas distantes; W≈500,84 íntegros; sem pausa presumida | L:118; `app/ponto/tests/test_v3_pausa_l084.py:74-85,130-149` |
| 22. Folga | Folga comum certa, previsto 0, janela ativa, sem decisão | D 08:00–12:00 | Fato=240; base liberada=0; pendência=240 | L:117, M:1679-1760 |
| 23. Sem célula | Vínculo conhecido, horário 08–17, sem pausa declarada | D 08:00,12:00,13:00,17:00, pausa julgada | W=540−60=480; nenhum marco de pausa inventado | L:82,121; `app/escala/models.py:1433-1475` |
| 24. Avulsa e turno aberto | 08–17 | D 08:00,12:00,13:00 | Parte fechada=240; última marca aberta para DP | L:122, P:335-354 |
| 25. Troca de vínculo | Vínculo novo em D+1 | D 22:00; D+1 02:00,06:00,11:00 | D=240; D+1=300; pausa entre eles=0 | L:155 |
| 26. Virada da competência | 19–07, autorizado somente no dia seguinte, fronteira da janela mensal | 31/12 18:30; 01/01/2027 01:00,02:00,07:30 | Dia 31/12; W=720; H=660; decisão de 01/01 sem alcance | L:117,119; C:1016 |

**Casos guardados da DIA a recuperar quando houver os fatos completos:**

- Col922 20/12, col841 13/11 e col407 26/12 — pausa feita e paga; cadastro, marcas e segundos [nao verificado]. C:3666.
- Col592 17/12, col502 01/12, col868 24/11, col382 19/12 e col788 19/12 — casos guardados; o último possui resposta de 12,4 min de indenização. Cadastro completo, batidas e aplicação do filtro posterior [nao verificado]. C:2278,2284,3613-3615.
- Col992 18/12 — conta documentada 62

[truncado em 20000 de 26290 caracteres]

## 29/12 22:25 · sessao bd9d63bcb149 · O280 · leitura · origem=Code

RESUMO: alimentação de dia e pares ainda depende do v2 | produto 218 | teste 158 | casos 20 | leis 8 + 5 cortes | proximo: brief do construtor | onde: app/ponto/calculador/alimentacao.py:96

## 1. MAPA CURTO

- O motor novo já soma pares com dia atribuído. A atribuição chega de `resultado.dia_da_jornada`, preenchido pelo v2. `app/ponto/calculador/nucleo.py:103-136`, `app/ponto/calculador/alimentacao.py:96-115`.
- `periodo_do_dia` sabe calcular um período recebido. `reler` ainda recebe os períodos, as pontas efetivas e os carimbos do v2. `app/ponto/calculador/periodo.py:335-361,542-620,763-800`.
- A casa já tem o pareador, o juiz da ata, o juiz do vínculo e a autoridade dos marcos. Falta o juiz que atribui a mesma jornada aos blocos separados por vão de até seis horas. `app/core/juizes.py:217-232`, `app/docs/CORTES.md:3554`.
- A porta atual tem dois chamadores de produto, o fechamento e o DIFF. Cada um a chama por pessoa na apuração da competência. A frequência efetiva de execução é [nao verificado]. `app/ponto/services/fechamento.py:1527-1556`, `app/ponto/management/commands/diff_calculador.py:345-347,451-460`.
- O hash não pôde ser confirmado pela árvore Git, ausente na cópia. A prova verde da fatia 1 permanece [nao verificado]. [nao verificado]

## 2. CENSO

Escopo dos leitores e escritores abaixo: código de produto e comandos da cópia. Frequência real em produção [nao verificado].

**leitores:**

- `segmentos_do_motor` — `insumos_do_calculador`. `app/ponto/calculador/alimentacao.py:350-362`.
- `insumos_do_calculador`, `rubricas_por_dia` — fechamento lateral e DIFF. `app/ponto/services/fechamento.py:1527-1556`, `app/ponto/management/commands/diff_calculador.py:345-347,451-460`.
- `minutos_do_oraculo` — alimentação, período, DIFF e oráculo antigo E6. `app/ponto/calculador/alimentacao.py:552-556`, `app/ponto/calculador/periodo.py:353`, `app/ponto/management/commands/diff_calculador.py:448`, `app/ponto/management/commands/e6_oraculo.py:163`.
- `dia_da_jornada` — alimentação, releitura e regras. `app/ponto/calculador/alimentacao.py:97,227,275,406,586`, `app/ponto/calculador/periodo.py:601`, `app/ponto/calculador/regras.py:426`.
- `dia_da_jornada` — dia pago, crédito, fechamento e espelho. `app/ponto/services/dia_pago.py:108-118,138,185,237,249,263`, `app/ponto/services/credito_parcial.py:72-80`, `app/ponto/services/fechamento.py:1250,1284,1487,1547`, `app/ponto/services/espelho.py:86,367`.
- `dia_da_jornada` — janela HE, API, portão do TXT e DIFF. `app/ponto/janela_he.py:216`, `app/api/views.py:1488`, `app/folha/porta_export.py:106-109,348-350,593`, `app/ponto/management/commands/diff_calculador.py:217-236,299`.
- `periodos_do_resultado` — espelho, auditoria, janela HE, fechamento e TXT. `app/ponto/services/espelho.py:1190-1234`, `app/ponto/services/esmeril_espelho.py:194-222`, `app/ponto/janela_he.py:203-227`, `app/ponto/services/fechamento.py:1241-1265`, `app/folha/porta_export.py:68-114`.
- `periodos_do_dia` — chamados, Cadastro x Realidade, pareador, v2 e exportação. `app/chamados/juizes.py:1096`, `app/escala/services/cadastro_realidade.py:301`, `app/ponto/turnos.py:1645`, `app/ponto/motor_calculo_v2.py:677,2227`, `app/folha/export.py:1394`.
- `papel_por_minuto_da_ata` — fechamento, juiz histórico, turno aberto e v2. `app/ponto/services/fechamento.py:410`, `app/ponto/turnos.py:1910,2309`, `app/ponto/motor_calculo_v2.py:560`.
- `parear_turnos` — caminhos internos da casa e v2. `app/ponto/turnos.py:1544,1963,2315`, `app/ponto/motor_calculo_v2.py:563`.
- `parear_turnos` — fila, órfãs, defesa de escala, semana e meio período. `app/chamados/services/fila_por_causa.py:197`, `app/ponto/utils_turno_orfao.py:31`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`.
- `parear_turnos` — diagnóstico, piso de intervalo, lastro e reconciliação. `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/lastro.py:317`, `app/ponto/management/commands/reconciliar_fantasmas.py:98`.
- `turnos_de_batidas` — propositor e v2. `app/escala/services/propositor.py:117,152`, `app/ponto/motor_calculo_v2.py:996`.
- `_data_do_turno` — construção de `Turno`. `app/ponto/turnos.py:319-325`.
- `_teto_da_jornada` e `_teto_s_da_jornada` — fecho normal, guarda da véspera e recuperação de abertos. `app/ponto/turnos.py:70,237,1071,1162,1440`.
- `intervalos_do_turno` — adaptador, grade, realizado e v2. `app/ponto/adaptador_motor.py:81`, `app/escala/utils.py:468`, `app/ponto/turnos.py:739`, `app/ponto/motor_calculo_v2.py:2223,3003,3456`.
- `batidas_apuraveis` — universo utilizado na apuração, nos chamados, na grade, no espelho e nos comandos de auditoria. `app/ponto/services/fechamento.py:254-258`, `app/chamados/services/fio.py:2181,2202,2576,2583`, `app/escala/utils.py:1462-1466`, `app/ponto/services/espelho.py:1082`, `app/ponto/management/commands/vigiar_motor_autoridade.py:54`.
- `CargaDaJanela` — API, espelho, grade, furos, calendário, status e rescisão. `app/api/views.py:1501`, `app/ponto/services/espelho.py:181`, `app/escala/services/furos_diarios.py:274`, `app/escala/services/cadastro_realidade.py:1352`, `app/colaboradores/services/calendario.py:468`, `app/ponto/status_dia.py:275`, `app/folha/services/rescisao_veredito.py:50`.
- Versão lateral `oraculo` — comandos de recálculo, lavratura e apuração de furos, fotografia de chamados. `app/ponto/management/commands/recalcular_fechamento.py:60,81-92,202,227`, `app/ponto/management/commands/lavrar_dias_pagos.py:52,125,142-144`, `app/ponto/management/commands/apurar_furo_da_exportada.py:56-79`, `app/chamados/services/foto_e4b.py:300`.
- Tela e espelho — leitores de períodos e autoridade da apuração. `app/ponto/views.py:164`, `app/api/views.py:1347`, `app/relatorios/views.py:571`, `app/ponto/services/espelho.py:362-479,1309`.
- TXT — lê valores gravados e seus eventos mensais. `app/folha/export.py:442-530,858-932`, `app/folha/views.py:313`.

**escritores:**

- `Turno.data_turno`, entrada, saída e aberto — pareador e `_mk`, em memória. `app/ponto/turnos.py:44,319-325,1177-1511`.
- Papéis da ata — julgamento da célula e projeção sobre as marcas reais. `app/ponto/juiz_batida.py:225-374`, `app/ponto/turnos.py:1562-1845`.
- Carimbos de geometria `_papel_ata`, `_intra_dur`, `_intra_ata` — pareador, sobre objetos de batida. `app/ponto/turnos.py:1292-1318`.
- `ResultadoMes.dia_da_jornada` — v2 e composição de fatias do fechamento. `app/ponto/motor_calculo_v2.py:2917,3183`, `app/ponto/services/fechamento.py:124,419-426`.
- Cópia do resultado — DIFF, em memória. `app/ponto/management/commands/diff_calculador.py:296-299`.
- Dinheiro diário — fechamento grava `motor` e tenta gravar `oraculo`. `app/ponto/services/fechamento.py:1470-1556`, `app/ponto/services/dia_pago.py:381-382`.
- Dia e pares da porta proposta — um escritor em memória, chamado exclusivamente pelo caminho novo. [nao verificado].

## 3. QUEM RESPONDE

| Pergunta | Autoridade e contrato | O v2 hoje |
|---|---|---|
| Quais marcas entram? | `batidas_apuraveis(colab, ini=None, fim=None, *, batidas=None)`. Inclui pendentes, exclui retratadas. Instantes reais. `app/ponto/turnos.py:2997-3030`. | Alimenta sua geometria com as apuráveis. `app/ponto/services/fechamento.py:254-258`. |
| Qual vínculo? | `vinculo_do_dia(cid, data, escalas, celulas=None)`. Puro; geradora vigente soberana; sem célula usa vigência; sem resposta retorna `None`. `app/escala/alimentacao.py:248-305`. | Recorta por fatias e consulta dois julgamentos na virada. `app/ponto/services/fechamento.py:350-410`. |
| Qual papel? | `periodos_do_dia(celula, tipo_escala, *, com_intervalo=True, vinculos_por_id=None, ata_recusada=False, ...)`. Devolve papéis, pontas, aberto, órfãs, dúvidas e desalinhamento. Ata tem precisão de minuto. `app/ponto/juiz_batida.py:225-374`. | Lê ata, recupera segundos e substitui pares da geometria. `app/ponto/motor_calculo_v2.py:595-749`. |
| Qual batida cumpriu o marco? | `_match_marcos(abs_marcos, locs, consumed, tol_min, ...)`. Juiz de ocupação registrado. `app/escala/utils.py:617-696`, `app/core/juizes.py:223`. | Parte do julgamento chega pela ata. `app/ponto/motor_calculo_v2.py:647-679`. |
| Quais são os pares? | `parear_turnos(batidas, marcos_intervalo=None, marcos_borda=None, marcos_por_dia=None, intra_max_s=..., cont_max_s=..., papel_por_minuto=None, ultima_batida=None)`. Retorna `Turno` com pontas reais, data e aberto. `app/ponto/turnos.py:44,1177-1511`. | Usa geometria e receita de cada classe, com substituição posterior. `app/ponto/motor_calculo_v2.py:513-749`. |
| Qual dia inicial? | `turnos_do_colab` e `_data_do_turno` respondem pelo turno. `app/ponto/turnos.py:255-325,1864-1884`. | `_dia_do_turno_do_par` e `calcular_mes` ainda completam ausência pela data civil. `app/ponto/motor_calculo_v2.py:1050-1065,2835`. |
| A jornada continua? | Novo `vao_da_jornada`. Até 21.600 segundos inclusive, salvo entrada nova comprovada, troca, dúvida ou teto. `app/docs/CORTES.md:3554,3557`, `app/docs/LEIS.md:119,121-122,155`. | Predicado inclusivo e exceções internas. `app/ponto/motor_calculo_v2.py:2837-2879`. |
| Qual teto? | Regra vigente de 26 h; previsto + 4 h é aviso. `app/docs/CORTES.md:956,3108`, `app/docs/PROMPTS.md:2852`. | O pareador compartilhado ainda corta pelo teto menor. `app/ponto/turnos.py:1431-1462`. |

O último item exige atenção especial. O corte de 17/12 superou o O316 (3) quanto ao teto previsto + 4 h. O318 e o pino A6 antigo não podem servir de gabarito para a nova porta. `app/docs/CORTES.md:956`, `app/docs/BACKLOG.md:1824`, `app/ponto/tests/test_o280_bateria_da_lei.py:2291-2320`.

## 4. CONTRATO DA PORTA NOVA

- Módulo proposto `app/ponto/calculador/dia_e_pares.py`, função `dia_e_pares_dos_juizes(cid, ini, fim, *, batidas, celulas, vinculos)`. Entrada completa em memória. Fundamento `app/ponto/turnos.py:1177,1562,1890`, `app/escala/alimentacao.py:248`.
- Retorno proposto `blocos`, `pares`, `abertos`, `pendencias`, `dia_por_pk`. Cada bloco conserva identificador da jornada, dia atribuído, pontas reais e intervalos geométricos julgados. `app/ponto/turnos.py:44,485`, `app/ponto/calculador/nucleo.py:72-136`.
- `pares` usa `(entrada, saída, dia)`; saída ausente é `None`. Pausas explicitamente julgadas permitem apresentar trechos de trabalho. O julgamento financeiro da pausa e da janela pertence à fatia 3. `app/ponto/calculador/periodo.py:288-305,335-361`, `app/docs/LEIS.md:79-82,117`.
- Instantes aware, ordenação por instante e PK, diferenças em segundos reais, conversão para minutos por `/60`. A luz HH:MM serve para localizar o papel, conservando os segundos da marca. `app/ponto/juiz_batida.py:89-107`, `app/ponto/turnos.py:1618-1640`, `app/ponto/calculador/nucleo.py:114`.
- Dia sem célula usa vínculo e geometria disponíveis. Sem vínculo conhecido, conserva trabalho comprovado e declara ausência cadastral. Marca avulsa ou papel disputado fica aberto, com a ocorrência identificada. `app/escala/alimentacao.py:248-305`, `app/docs/LEIS.md:121-122,124`.
- Carga por lote de pessoas, antes do laço, pela autoridade `batidas_apuraveis`, `celulas_do_periodo`, `escalas_do_periodo_por_colab`, incluindo geradoras. `marcos_dna_periodo` recebe células carregadas. `app/ponto/turnos.py:3172-3237`, `app/escala/alimentacao.py:54-83,111-171`, `app/escala/utils.py:85-110`.
- Julgar o histórico necessário antes do recorte final de competência. A carga histórica existente exemplifica esse procedimento. `app/ponto/turnos.py:3154-3247`.
- `CargaDaJanela.turnos` sozinho é insuficiente. O corpo usa separadores padrão e achata `_TurnosComAta`, perdendo recusas. Reutilizar os carregadores e preservar a resposta completa do pareador direto. `app/ponto/turnos.py:1963-1969,3241,3309-3387`.

## 5. DECISÕES PARA O CONSTRUTOR

- D-1 — Juiz `vao_da_jornada` em `app/ponto/turnos.py`, registrado na família `turno/marcos`. Recebe início da jornada, fim anterior, pontas seguintes, dias julgados, vínculos e evidências. Devolve dia e motivo de continuidade, separação ou abertura. `app/core/juizes.py:217-232`, `app/docs/CORTES.md:3554`.
- D-2 — Ordenar as marcas, preservar PK e trabalhar sobre cópias. Uma reivindicação física não pode virar dois períodos. `app/ponto/turnos.py:1950-1955`, `app/docs/LEIS.md:138`.
- D-3 — O juiz de vínculo alimenta os segmentos por vigência. A troca comprovada vence a herança. `app/escala/alimentacao.py:248-305`, `app/docs/LEIS.md:155`.
- D-4 — Para o pareador, manter separadores Base 3 h, Partido 0, Plantão 8 h; pausa declarada pela ata sem teto próprio. Usar o juiz de desenho para reconhecer o partido. `app/docs/PROMPTS.md:2852`, `app/escala/servico_jornada.py:130-163`.
- D-5 — No partido, os marcos divisórios são bordas de blocos. Preservar papéis da ata e recusas também nessa classe. Hoje `Xi` pode ser absorvido como pausa e a recusa some com `intra_max_s=0`. `app/ponto/turnos.py:1297-1318,1509-1511`.
- D-6 — Entrada nova exige marco ou ata aceitos que provem outra jornada. O papel `E` isolado é insuficiente, porque pode ser interno. `app/ponto/turnos.py:873-895`, `app/ponto/juiz_batida.py:336-351`, `app/docs/CORTES.md:3554`.
- D-7 — Herança somente após fim confirmado, com `0 <= vão <= 21600`. Conservar o início original para o teto de 26 h. Vão negativo ou reivindicação conflitante vai para dúvida. `app/ponto/motor_calculo_v2.py:2838-2839,2868-2879`, `app/docs/CORTES.md:3554,3557`.
- D-8 — Preservar blocos distintos, inclusive quando pertencem ao mesmo dia. Não transformar automaticamente todo vão entre pares do dia em intervalo. `app/docs/CORTES.md:3554`, `app/ponto/calculador/periodo.py:115-122`.
- D-9 — Acrescentar opção exclusiva ao pareador para o teto absoluto de 26 h e aviso cadastral. Aplicá-la também nas recuperações de abertos e na atribuição pela véspera. Os valores padrão permanecem os usados pelos leitores atuais. `app/ponto/turnos.py:237,1071,1162,1440-1462`, `app/docs/CORTES.md:956`.
- D-10 — Preservar par degenerado como sobra, a entrada aberta e a recuperação por saída posterior válida. Preservar L-115 pela borda posicional existente. `app/ponto/turnos.py:621-687,1490-1499`, `app/docs/LEIS.md:158`, `app/docs/BACKLOG.md:1824`.
- D-11 — Recortar por dia final da jornada, depois do julgamento. `app/ponto/turnos.py:3241`, `app/docs/LEIS.md:119`.
- D-12 — DIFF ganha modo explícito `--dia-e-pares-v3`, chamando a nova porta antes de qualquer apuração pelo v2 nesse modo. Apresenta dias, pares, abertos e dúvidas. O motor novo pode consumir os pares diretamente pelo contrato do núcleo. `app/ponto/management/commands/diff_calculador.py:29-60,148,345-347`, `app/ponto/calculador/nucleo.py:103-136`.
- D-13 — Registrar literalmente o aval fornecido em CORTES, o juiz no registro e gerar o mapa. A dívida da guarda da véspera e do v2 vence na fatia 13. `app/docs/BACKLOG.md:2443`, `bin/tests/test_juiz_novo_tem_corte.sh:28-44`.

## 6. CASOS PELA LEI, ANTES DO CÓDIGO

Todos entram em `app/ponto/tests/test_o280_bateria_da_lei.py`, em classe independente que chama a porta nova. Base de casos existentes em `:2291-2519,3663-3680,5335-5392`. Datas sem ano abaixo são de 2026. Cadastros sintéticos explicitados para teste são propostas [nao verificado].

| Caso | Cadastro | Batidas | Resposta da lei, geometria e conta | Lei |
|---|---|---|---|---|
| 01 col1102 | Fixture 19:00–06:50, pausa 01–02; cadastro real [nao verificado] | 20/12 18:57; 21/12 01:01, 02:01, 06:51; miolo marcado intervalo | Dia 20, dois trechos de trabalho, 364+290=654 min. Aval informa 655 com segundos ausentes. Pausa paga zero na F3. | LEIS:79-82,119; CORTES:3663 |
| 02 col922 | Fixture corrigida 23:40–09:20, pausa 06:10–07:10 | 20/12 23:36; 21/12 06:05,07:05,09:21 | Dia 20, 389+136=525 min; pausa 60. | CORTES:3550,3611 |
| 03 col923 | Corrigido 19:30–05:10, pausa 01:20–02:20 | 19/12 19:25; 20/12 01:15,02:14,05:07 | Dia 19, 350+173=523 min; pausa 59. | CORTES:3608,3611; LEIS:80,119 |
| 04 Virada | 21–03, contínuo | 20/12 21:00; 21/12 03:00 | Dia 20, 360 min. | LEIS:119 |
| 05 Vão inferior | Base, mesmo vínculo, sem prova de nova entrada | 20/12 20:00; 21/12 00:00,05:59:59,11:00 | Dia 20, 240+300min01s, dois blocos. | CORTES:3554 |
| 06 Seis exatas | Mesmo cadastro | 20/12 20:00; 21/12 00:00,06:00,11:00 | Dia 20, 240+300=540 min. | CORTES:3554 |
| 07 Seis + 1 s | Mesmo cadastro | 20/12 20:00; 21/12 00:00,06:00:01,11:00 | Dias 20 e 21, 240 e 299min59s. | CORTES:3554 |
| 08 Vão zero | Dois blocos confirmados | 20/12 18:00,22:00,22:00,23:00 | 300 min no dia 20, nenhuma duração duplicada. | CORTES:3554 |
| 09 Entrada nova | Ata comprova novo turno às 03:00 | 20/12 16:00,22:00; 21/12 03:00,07:00 | Dias 20 e 21, 360 e 240 min. | LEIS:119,121 |
| 10 Troca de vínculo | D sem marcos, A termina dia 20, B começa dia 21 | 20/12 22:00; 21/12 02:00,06:00,11:00 | Dia 20=240, dia 21=300. Descanso 4 h. | LEIS:155 |
| 11 Partido | Dois blocos declarados, mesmo vínculo | 20/12 18:00,22:00; 21/12 02:00,06:00 | Dois blocos, dia 20, 480 min. | CORTES:3554; PROMPTS:2852 |
| 12 Plantão | Pausa confirmada dentro de jornada longa | 20/12 10:00,18:00; 21/12 01:00,08:00 | Mesmo turno, dia 20, 480+420=900 min de trechos. | PROMPTS:2852; LEIS:119 |
| 13 Saída disputada | Ata incompatível | 20/12 18:00; 21/12 06:00 disputada | Aberto; sem fechamento inventado. | LEIS:121-122; CORTES:3439 |
| 14 Ata invertida | Marcos 07:00–15:00; pausa 13–14 | 20/12 07:01 E,13:00 S,13:59 S,14:59 E | Papéis pela ata: 359+60=419 min, dia 20. | LEIS:121 |
| 15 Aberto antes de outro | Primeiro turno sem saída; segundo comprovado | 20/12 23:00 E; 21/12 04:00 E,08:00 S | Primeiro aberto, segundo 240 min no dia 21. | LEIS:122; CORTES:3554 |
| 16 Sem célula e avulsa | Vínculo sem marcos | 20/12 08:00 S isolada | Uma órfã, zero pares fechados, pendência. | LEIS:122 |
| 17 Degenerado | Turno simples | 20/12 07:00 E,07:00 S / 07:01 S / 07:01:01 S | Variantes: 0 e 60 s são sobra; 61 s forma par. | BACKLOG:1824; turnos.py:1490 |
| 18 Teto | Plantão com pontas confirmadas | 20/12 07:00; 21/12 09:00 ou 09:00:01 | 26 h exatas=1560 min; +1 s deixa aberto. | CORTES:956 |
| 19 Teto cadastral | 12x36, previsto bruto 12 h | 20/12 07:00; 21/12 00:00 | Par 1020 min, acima de 960 gera aviso. | CORTES:956,3108 |
| 20 Competência, ordem e repetição | Corte dia 20; mesmo vínculo | 20/12 18:00,22:00; 21/12 02:00,06:00, em ordem variável | Dia 20=480 min. Repetir reivindicação não duplica. | LEIS:119,138; CORTES:3554 |

`LEIS`, `CORTES`, `BACKLOG` e `PROMPTS` na tabela referem-se aos arquivos `.md` de `app/docs/`. `turnos.py` refere-se a `app/ponto/turnos.py`.

Dos 46 dias da DIA, 40 fecharam após acertar cadastro ou tipo. A relação individual dos 40 não acompanha o dado. Para col841 e col407, faltam instantes e cadastro. Tampouco estão disponíveis os dados completos dos dez casos de jornada longa, do col820 e dos demais casos guardados. [nao verificado]. `app/docs/CORTES.md:956,3441,3661-3666`.

## 7. DEFEITOS A PLANTAR

| Mutação no código futuro | Caso que precisa cair | Local correspondente na cópia |
|---|---|---|
| Trocar `<=21600` por `<21600` | 06 | `app/ponto/motor_calculo_v2.py:2839` |
| Herdar com 21601 s | 07 | `app/docs/CORTES.md:3554` |
| Exigir vão estritamente positivo | 08 | `app/docs/CORTES.md:3554` |
| Ignorar marco ou ata de entrada nova | 09 | `app/docs/LEIS.md:121` |
| Ignorar mudança de vínculo | 10 | `app/docs/LEIS.md:155` |
| Fundir os blocos do partido | 11 | `app/docs/CORTES.md:3554` |
| Rejeitar pausa julgada do plantão | 12 | `app/docs/PROMPTS.md:2852` |
| Tratar dúvida como saída confirmada | 13 | `app/docs/LEIS.md:122` |
| Usar tipo gravado acima da ata | 14 | `app/ponto/turnos.py:1391` |
| Usar entrada aberta como fim anterior | 15 | `app/ponto/motor_calculo_v2.py:2868-2879` |
| Criar entrada para saída órfã | 16 | `app/docs/LEIS.md:122` |
| Aceitar 60 s como par ou recusar 61 s | 17 | `app/ponto/turnos.py:1493` |
| Cortar 26 h exatas ou aceitar 26 h + 1 s | 18 | `app/ponto/turnos.py:1440-1462` |
| Reintroduzir corte previsto + 

[truncado em 20000 de 24140 caracteres]

## 29/12 22:24 · sessao 21dc5f03fe5f · O280 · leitura · origem=Code

RESUMO: cadastro diário incompleto no motor novo | produto 138 | teste 96 | casos 18 | leis 16 | proximo: brief do construtor | onde: app/ponto/calculador/alimentacao.py:489-666

**O280 — Fatia 4 — Cadastro por dia**

Estimativa de tamanho, aprovação dos testes e impacto em produção [nao verificado]. [nao verificado]

## 1. Mapa curto

- O vínculo já é perguntado por dia, mas, quando o juiz cala, a alimentação conserva o template entregue pelo chamador. A convenção é resolvida uma vez, no início da competência. O feriado também recebe decisões financeiras prontas do v2. `app/ponto/calculador/alimentacao.py:489-548,584-666`
- `regua_do_dia` consulta o banco. A releitura aceita uma régua diária, porém recebe uma única CCT para todos os períodos. `app/ponto/calculador/periodo.py:515-523,542-625`
- O v2 monta um motor por fatia de vínculo e resolve a CCT no primeiro dia dessa fatia. Uma mudança de vigência da convenção dentro do mesmo vínculo pode escapar. `app/ponto/services/fechamento.py:977-1010`
- O fechamento carrega células e feriados em lote, mas ainda carrega vínculos por pessoa. `app/ponto/services/fechamento.py:829-858,900-910`
- A O300 registra crescimento histórico de 10 para 248 consultas entre 1 e 28 dias. A consulta nacional indevida do v2 já foi restringida na cópia. O conjunto injetado, inclusive vazio, responde sozinho. `app/docs/BACKLOG.md:1808`; `app/ponto/motor_calculo_v2.py:1087-1098`
- O284-B registra 570 a 1.372 consultas por chamada, com 70,6% delas na pilha do motor. A F4 entrega a alimentação necessária ao motor novo. A eliminação desse custo na lavra que paga depende da troca. `app/docs/BACKLOG.md:1792`

## 2. Censo de leitores e escritores

**Leitores**

- `insumos_do_calculador` — uma vez por pessoa/competência na lavra lateral e no ramo de períodos do DIFF. `app/ponto/services/fechamento.py:1525-1531`; `app/ponto/management/commands/diff_calculador.py:345-346`
- `rubricas_por_dia` — mesmos dois consumidores, uma vez por pessoa/competência. `app/ponto/services/fechamento.py:1532-1556`; `app/ponto/management/commands/diff_calculador.py:451-459`
- `segmentos_do_motor`, `marcos_por_dia`, `pontualidade_por_dia` — alimentação atual. A última também serve à releitura de ensaio. `app/ponto/calculador/alimentacao.py:359-361`; `app/ponto/calculador/periodo.py:610-611`
- `regua_do_dia`, `reler` — consumidores diretos localizados na bateria e nos testes de releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:3732,3972,4041,4382,4533,4717,5541`; `app/ponto/tests/test_v3_col1023_particao_calculador.py:96`; `app/ponto/tests/test_v3_l084_turno_fechado.py:77`; `app/ponto/tests/test_teto_pausa_batida.py:178`
- Vínculo, célula, previsto e folga — alimentação, grade, fechamento, espelho e calendário. `app/ponto/calculador/alimentacao.py:231-242,523-548,609-655`; `app/escala/utils.py:2339-2510`; `app/ponto/services/fechamento.py:900-910`; `app/ponto/services/espelho.py:1087-1126`
- CCT e fábrica — fechamento, espelho e DIFF, por pessoa ou fatia. `app/ponto/services/fechamento.py:977-1010`; `app/ponto/services/espelho.py:1172-1234`; `app/ponto/management/commands/diff_calculador.py:382`
- CCT e fábrica — explicação de chamado e auditoria do espelho. `app/chamados/juizes.py:2243-2260`; `app/ponto/services/esmeril_espelho.py:110,193`
- CCT e fábrica — instrumentos avulsos. `app/ponto/management/commands/aplicar_09_corte_b.py:98,135`; `app/ponto/management/commands/diff_espelho_alimentacao.py:43,49`; `app/relatorios/management/commands/diff_extrato_parcial.py:60`
- Feriados — calendário do vínculo, classificador de folga e alimentação das rubricas. `app/core/feriados.py:135-168`; `app/escala/models.py:1652-1677`; `app/ponto/calculador/regras.py:344-383`
- Tela do espelho — autoridade do período e leitura de DiaPago. `app/ponto/views.py:163-164`; `app/ponto/services/espelho.py:464,1031,1309-1335`
- PDF e lote — leitor do espelho por pessoa. `app/relatorios/pdf_espelho.py:180,235`; `app/docs/BACKLOG.md:1792`
- Tela do calendário — feriado diário. `app/colaboradores/views.py:2272`; `app/colaboradores/services/calendario.py:587`
- TXT — fechamento gravado, eventos mensais e testemunha de DiaPago. Leitura direta da régua ainda existe no legado. `app/folha/export.py:417-434,442-530,858-864`; `app/folha/porta_export.py:74-77,292,622-623`
- Versão lateral — comandos de recálculo, lavratura avulsa, fotografia de chamado e apuração de furo. `app/ponto/management/commands/recalcular_fechamento.py:60,81-92`; `app/ponto/management/commands/lavrar_dias_pagos.py:125,142-144`; `app/chamados/services/foto_e4b.py:300`; `app/ponto/management/commands/apurar_furo_da_exportada.py:56-79`

**Escritores**

- Vínculo e vigência — criar, alterar, fechar, encerrar, corrigir retroativo. `app/colaboradores/services/vinculo.py:206,320-324,678,924-943,1082,1210-1252`
- Flag de trabalho em feriado — porta do vínculo, com regeneração e trilha. `app/colaboradores/services/vinculo.py:967-1022`
- Célula/DNA — gerador automático e edição humana pela porta da célula. `app/escala/models.py:1916-1924`; `app/ponto/portas/celula.py:144,367-378,693,796-805,1638,1691-1704`
- Regime da empresa — cadastro da empresa. `app/colaboradores/views.py:620-635`
- Convenção e vigência — cadastro de sindicato. `app/core/views_config.py:263,326-346`
- Aplicação de convenção — cadastrar e desativar pela porta própria. `app/core/services/aplicacao_convencao.py:101-155`; `app/core/views_config.py:393-423`
- Feriado — criar, editar, importar e excluir, com regeneração das células futuras. `app/core/views_config.py:42-97,129-146,187-206`; `app/core/signals.py:19-49`
- Dinheiro diário — lavratura da versão motor e tentativa da versão lateral. `app/ponto/services/fechamento.py:1470-1580`; `app/ponto/services/dia_pago.py:147-154,381-382`

Frequência efetiva de uso das telas em produção e chamadores indiretos além dos caminhos acima [nao verificado].

## 3. Quem responde

| Pergunta | Autoridade, resposta e limites |
|---|---|
| Qual vínculo vale? | `vinculo_do_dia(cid,data,escalas,celulas=None)` → vínculo ou `None`. Geradora da célula vence dentro da vigência inclusiva. Geradora inválida ou ausente da carga produz `None`. Sem geradora, julga candidatos vigentes. `app/escala/alimentacao.py:221-308` |
| Trabalha neste dia? | `EC.eh_dia_trabalho(data,celulas,folgas,feriados=...)` → `True/False/None`. Célula soberana, depois foto e aritmética da escala. `app/escala/models.py:1336-1363,1522-1645` |
| Quais marcos? | `EC.marcos_do_dia(data,celulas)` → horários locais do DNA congelado, com tratamento de ausência já definido. As chaves das duas pausas pertencem à célula. `app/escala/models.py:1365-1465,1926-1951` |
| Quanto previsto e intervalo? | `minutos_previstos_do_dia` e `intervalo_declarado_do_dia` → minutos inteiros. Sem vínculo/dia previsto/marcos suficientes, zero. `app/escala/utils.py:2394-2510` |
| Qual convenção? | `regua_para(colaborador,competencia,tipo_ciclo=None,incluir_carga=True)` → parâmetros e fonte, data obrigatoriamente `date`. Empresa CLT vence aplicação. CCT consulta vigência inclusiva, praça específica vence geral, empate produz piso legal e motivo. `app/core/regua_cct.py:237-280,344-433` |
| Qual feriado? | `feriados_do_colab(c,ini,fim,carregados,vinculos,celulas)` → conjunto de datas. Município do vínculo diário. Nacional para todos, estadual pela UF, municipal pela UF e cidade. Sem lugar, somente nacional. `app/core/feriados.py:57-83,124-168` |
| Feriado virou folga? | `EC.feriado_vira_folga(data,escala=None,feriados=...)` → bool, pelo cadastro do vínculo e ciclo. `app/escala/models.py:1646-1677` |
| Feriado dobra? | `feriado_em_dobra_do_ciclo(tipo_ciclo)` e cláusula convencional. A conta recebe a data da jornada e calendário injetado. `app/ponto/calculador/regras.py:333-383`; `app/core/regua_cct.py:525-529` |

A lei manda usar o cadastro do dia da jornada, inclusive quando o fim do turno cai em outro dia. Troca de vínculo separa jornadas. O registro da casa contém o juiz do vínculo. `app/docs/LEIS.md:71-72,84-86,119-120,155`; `app/core/juizes.py:1343`

**Limite cadastral:** `AplicacaoConvencao` não tem vigência própria. A vigência disponível é a do sindicato. Uma ativação retroativa ou alteração de regime que perdeu seu valor anterior não pode ser reconstruída por esta fatia. Existe obra registrada para essa carência. `app/core/models.py:41-42,122-166`; `app/docs/BACKLOG.md:1864`

## 4. Contrato da entrada nova

Proposta `app/ponto/calculador/cadastro.py::cadastro_dos_dias(colaboradores, inicio, fim)`, chamada uma vez pelo caminho novo, antes de percorrer pessoas e dias. O nome definitivo da porta F2 [nao verificado].

Devolve `{(colaborador_id, dia): CadastroDia}`, contendo vínculo ou ausência, ciclo, marcos, trabalho triestado, `Regua`, parâmetros convencionais e fonte, `CCT` efetiva, calendário completo e causa de cadastro indisponível. Reutiliza `Regua` e `CCT`. `app/ponto/calculador/periodo.py:188-210`; `app/ponto/calculador/nucleo.py:265-336`

**Carga de uma vez**

- Pessoas com empresa carregada; lista integral de vínculos por pessoa, tipo de escala, posto, município e praça. A lista integral é exigida pelos leitores do previsto. `app/escala/utils.py:2339-2364`
- Células com DNA e geradora, chave composta por pessoa e dia. `app/escala/alimentacao.py:54-84`
- Folgas de todos os vínculos, abrangendo os meses civis inteiros da janela. `app/escala/alimentacao.py:87-108`
- Feriados da janela e bordas, carregados uma vez. `app/core/feriados.py:96-168`
- Aplicações ativas das empresas do lote, com sindicato e vigência carregados, resolvidas pela autoridade de CCT existente. `app/core/regua_cct.py:237-280`
- O universo de saída abrange todos os dias da competência e os dias atribuídos pela F2 nas bordas. Somente a lavra da competência seleciona os seus dias. `app/docs/LEIS.md:119,155`; `app/ponto/calculador/alimentacao.py:96-106,591-593`

| Estado | Resposta da porta proposta |
|---|---|
| Dia sem célula | Pergunta aos juízes com mapas completos; conserva a resposta aritmética legítima. `app/escala/models.py:1336-1363` |
| Geradora fora da vigência | Sem vínculo; causa CADASTRO. `app/escala/alimentacao.py:286-308` |
| Batida em dúvida ou avulsa | Cadastro continua disponível; nenhuma duração ou dia de jornada presumido. `app/docs/LEIS.md:119-122`; `app/ponto/calculador/periodo.py:335-354` |
| Buraco entre vínculos | Preserva fato trabalhado julgado e encaminha cadastro ao DP. `app/ponto/tests/test_o280_bateria_da_lei.py:2411-2424` |
| Troca e virada | Cada jornada recebe o cadastro da data atribuída pela F2. `app/docs/LEIS.md:119,155` |
| Unidade | Datas civis para cadastro, datetimes com fuso para batidas, diferença em segundos dividida por 60, minutos fracionários até a conversão da rubrica. `app/ponto/calculador/alimentacao.py:58-60,161-164,409-429` |

## 5. Decisões para o construtor

- **D-1.** Acrescentar a entrada exclusiva, chamada pelo caminho F2 e pelo DIFF explícito. Conservar as duas portas antigas. `app/ponto/calculador/alimentacao.py:350-362,445-448`
- **D-2.** Em `regua_para`, admitir vínculo e aplicações já carregados, distinguindo ausência de alimentação de vínculo explicitamente inexistente. Extrair somente a carga de aplicações; manter um corpo de vigência e precedência. `app/core/regua_cct.py:237-280,344-433`
- **D-3.** Extrair, dentro da autoridade CCT, os parâmetros efetivos hoje aplicados pela fábrica; compartilhar as transformações preservando o comportamento da fábrica e seus argumentos. O caminho novo recebe os parâmetros sem fabricar motor. `app/core/regua_cct.py:480-541`
- **D-4.** Resolver o cadastro novo pela L-034 a L-036. O switch histórico da fábrica permanece com seus leitores atuais. A lacuna do switch desligado já está documentada. `app/docs/LEIS.md:84-86,174`
- **D-5.** Acrescentar `feriados=None` opcional aos dois leitores de previsto/intervalo e encaminhar ao juiz. Sem isso, dia sem célula ainda abre consulta de feriado mesmo com os outros mapas completos. `app/escala/utils.py:2394-2510`; `app/escala/models.py:1652-1677`
- **D-6.** Alimentar `regua_do_dia` com os mapas completos, inclusive listas vazias, e entregar o resultado por `(pessoa,dia)`. `app/ponto/calculador/periodo.py:515-523`; `app/escala/utils.py:2339-2364`
- **D-7.** Passar a CCT efetiva do dia ao cálculo noturno e o calendário ao leitor da dobra com `calendario_injetado=True`. Intermitente recebe calendário vazio declarado. `app/ponto/calculador/periodo.py:487-512`; `app/ponto/calculador/regras.py:344-388`; `app/docs/BACKLOG.md:2564`
- **D-8.** Guardar `r['fonte']` no cadastro diário novo. Fonte e lacuna devem acompanhar a resposta. `app/core/regua_cct.py:414-433`
- **D-9.** A F4 transporta também os parâmetros convencionais que serão usados nas fatias seguintes. Cálculo de degrau, excesso semanal, pausa e pontualidade seguem seus próprios cortes. `app/docs/BACKLOG.md:1784,1808`
- **D-10.** O DIFF ganha ramo explícito para examinar o cadastro da porta nova, antes do laço de pessoas; a comparação com v2 informa divergências, conforme x_1, item (4) [nao verificado na cópia]. `app/ponto/management/commands/diff_calculador.py:26-61,104-120`

## 6. Casos pela lei, antes do código

**Destino proposto:** `app/ponto/tests/test_v3_cadastro_por_dia.py`. Casos sintéticos abaixo são especificações de teste. Os casos de origem conservam a informação fornecida.

| Caso | Cadastro | Batidas | Resposta da lei, com conta | Lei/fonte |
|---|---|---|---|---|
| 1. Origem col1102 | Pausa marcada; escala exata [nao verificado] | 20/12/26 18:57; 21/12 01:01,02:01,06:51 | Dia 20; 364+290=654 min, pausa 60, indenização zero. Os 655 min com segundos vêm de x_1; segundos exatos [nao verificado] | L-031/085, `LEIS.md:79,119` |
| 2. S4 | 12x36 com hora de 60; depois 6x1 com hora de 52,5 | 06/11/26 19–21,22–07; 14/11 22–02,03–05 | Primeiro 660 trabalhados, 420 noturnos legais. Segundo 360 trabalhados, 360×60/52,5=411,428571 legais | L-036, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:19-57` |
| 3. Vigência CCT | Cláusula de hora normal vigente de 06 a 08/11, 12x36 | 06/11,08/11 e 10/11, cada 19–21,22–07 | 420 legais nos dois limites; depois piso aplicável, fonte de ausência. Na lacuna CCT, prorrogação protegida: 540×60/52,5=617,142857 | L-034–036, `regua_cct.py:191-223,237-280` |
| 4. CLT vence | Mesmo cadastro convencional do caso 2, empresa CLT | 06/11/26 19–21,22–07 | 660 trabalhados; 420×60/52,5=480 noturnos legais | L-034/035, `LEIS.md:84-85` |
| 5. Especificidade | CCT geral e específica com flags diferentes, depois duas específicas | 06/11/26 19–21,22–07 | Uma específica: seus parâmetros. Duas: piso com motivo de empate, sem herdar geral | L-034, `regua_cct.py:237-280` |
| 6. Regime vazio | Empresa sem regime declarado, 12x36 | 06/11/26 19–21,22–07 | Lacuna declarada; proteção pós-5h, 540×60/52,5=617,142857 | L-034/035, `regua_cct.py:191-223,404-417` |
| 7. Troca de praça | 6x1, feriado municipal apenas na praça antiga | 04/12 e 05/12/26, 08–12 cada | Feriado vigente no dia correto: 240 min dobrados naquele dia; 0 de dobra no outro | L-085/086, `app/ponto/tests/test_feriado_um_juiz_porta.py:1066-1079,1135-1153` |
| 8. Véspera | 6x1, feriado somente em 25/12 | 24/12/26 21–00; 25/12 01–05 | 180+240=420 trabalhados em 24/12; dobra zero | L-085, `app/ponto/tests/test_feriado_um_juiz_porta.py:1053-1064,1285-1292` |
| 9. Feriado previsto | 12x36 sem cláusula, com cláusula e 6x1 | 25/12/26 21–00; 26/12 01–05 | Trabalho 420 min nos três; dobra respectivamente 0,420,420 | L-086, `regua_cct.py:525-529`; `LEIS.md:120` |
| 10. Virada com troca | D=20/12 vínculo A; D+1 vínculo B | 20/12/26 22–02; 21/12 06–11 | 240 em D, 300 em D+1; descanso de 4h declarado pelo alerta existente | L-132, `LEIS.md:155` |
| 11. Sem célula | 5x2 vigente, segunda-feira de trabalho, 08–17 e pausa 12–13 | 07/12/26 08–12,13–17 | Previsto 540−60=480; realizado 480 e intervalo declarado 60 | L-020, `app/escala/models.py:1336-1404` |
| 12. DNA congelado | Célula com horário do caso 11; template alterado depois | 07/12/26 08–12,13–17 | Previsto continua 480, marcos do DNA | L-020, `app/escala/models.py:1365-1404` |
| 13. Geradora vencida | Vínculo encerrado em 30/11, célula remanescente em dezembro | 07/12/26 08–12 | 240 min de fato, previsto 0; causa CADASTRO | L-021/099, `app/escala/alimentacao.py:286-308`; `app/ponto/tests/test_o280_bateria_da_lei.py:2411-2424` |
| 14. Avulsa e dúvida | Vínculo vigente; uma entrada ou papel de marca duvidoso | 07/12/26 08:00 | Turno aberto; zero minuto inventado, encaminhamento ao DP | L-088, `LEIS.md:122`; `app/ponto/calculador/periodo.py:335-354` |
| 15. Intermitente | Calendário nacional contém 25/12 | 25/12/26 08–12 | 240 trabalhados, previsto zero, calendário financeiro vazio | `app/docs/BACKLOG.md:1781,2564` |
| 16. Col923 | Original 23:30–07:30; fixture com cadastro corrigido 19:30–05:10 | 19/12/26 19:25; 20/12 01:15,02:14,05:07 | 350+173=523, pausa 59; 1 min suprimido, indenização zero | L-031/097, `app/docs/CORTES.md:3608` |
| 17. Col922 | Cadastro correto [nao verificado] | 20/12/26 23:36; 21/12 06:05,07:05,09:21 | 389+136=525, pausa 60. Entra como caso condicionado à confirmação do cadastro | `app/docs/CORTES.md:3438` |
| 18. Lote | Duas pessoas, mesma data, células e praças distintas | 07/12/26 08–12 para ambas | Cada qual recebe seu próprio cadastro. 240 min de fato para cada; calendário e previsto independentes, zero consultas na leitura diária | L-020/110, `app/ponto/calculador/alimentacao.py:197-245`; `app/docs/BACKLOG.md:1808` |

**Casos guardados pela DIA:** dos 46 dias, 40 fecharam mediante acerto de cadastro ou tipo. Restaram quatro com pausa paga, um com batida faltando e um com folga cadastrada. A individualização completa dos 40 e as marcas/cadastros dos demais dias [nao verificado]. `app/docs/CORTES.md:3661-3666`

Col923 entra como fixture de cadastro corrigido, pois o caso original tinha cadastro incompatível. Os casos 1 e 17 conservam a ressalva de dados incompletos. `app/docs/CORTES.md:3608-3615`

## 7. Defeitos a plantar

Linhas-alvo correspondem ao corpo atual que dará origem à alimentação nova.

| Defeito deliberado | Onde plantar no caminho novo | Caso que cai |
|---|---|---|
| CCT fixa no primeiro dia | `alimentacao.py:489-506` | 2, 3 |
| Limite de vigência exclusivo | `core/regua_cct.py:266-268` | 3 |
| CCT prevalece sobre empresa CLT | `core/regua_cct.py:404-408` | 4 |
| Geral prevalece sobre específica; empate escolhe primeira | `core/regua_cct.py:270-280` | 5 |
| Lacuna recebe regra de CLT declarado | `core/regua_cct.py:191-223` | 6 |
| Feriado lê praça atual | `core/feriados.py:161-168` | 7 |
| Feriado lê data civil da saída | `calculador/alimentacao.py:96-106` | 8 |
| 12x36 dobra sem cláusula | `core/regua_cct.py:525-529` | 9 |
| Troca conserva vínculo anterior | `escala/alimentacao.py:286-308` | 10, 13 |
| Ignorar célula ou usar template atual | `escala/models.py:1365-1404` | 11, 12 |
| Marca avulsa recebe saída presumida | `calculador/periodo.py:335-354` | 14 |
| Intermitente recebe calendário comum | `calculador/alimentacao.py:651-654` | 15 |
| Mapa achatado por data, ou vazio dispara consulta | `calculador/alimentacao.py:197-245`; `escala/utils.py:2339-2364` | 18 |

## 8. Selos e contratos

| Selo | Menor alteração proposta |
|---|---|
| Porta única | Manter todos os testes do caminho antigo. Acrescentar a guarda de que bateria e ramo novo do DIFF chamam a mesma entrada exclusiva. `app/ponto/tests/test_s5b_porta_unica.py:49-135` |
| Juiz do vínculo | Conservar a pergunta ao juiz existente e ausência de consulta por dia; incluir a entrada nova no alcance da guarda. `app/ponto/tests/test_s5b_porta_unica.py:182-246` |
| Juiz da convenção | Ajustar o AST para reconhecer a carga única extraída dentro de `core/regua_cct.py`; manter o único resolvedor e os quatro arquivos autorizados. `app/core/tests/test_regua_pela_empresa.py:320-416` |
| Flags CCT | Manter a recusa de defaults booleanos e preservar o leitor dos atributos do motor antig

[truncado em 20000 de 23316 caracteres]

_8573 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
