# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 10:52** · publicado em **02/01/2027 10:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 10:52 · sessao 323507782830 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o encerramento da sonda e liberar o robô | onde: x_3_troca.txt:301-316

**a) Regras vivas — verde nos três itens** [nao verificado]

- Banco: autorização expressa suficiente. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: somente registro da diferença encontrada na cópia noturna. `scripts/backup_all.sh:7-22`, `x_1_aval.txt:8`.
- Pirâmide: a emenda autoriza expressamente este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Reserva, impedimentos e espera pelo contador contemplados. `x_6_lancador.txt:8-17`, `x_3_troca.txt:258-293`.
- (b) Duas cópias integrais, conferidas, com hora e tamanho. `x_3_troca.txt:112-127`.
- (c) Configuração guardada, comparada e recriação isolada. `x_3_troca.txt:141-144,190-214`.
- (d) Reversão, serviços e batida contemplados. `x_3_troca.txt:291-353`.
- (e) Os dois novos casos ensaiados fecham corretamente. `x_5_ensaio.txt:12-13`.
- **Divergência restante:** a espera aceita qualquer última amostra positiva, inclusive anterior à queda. Se uma sondagem estiver pendente enquanto `responde()` confirma a recuperação por outra conexão, `para.set()` pode encerrar a medição sem registrar aquela queda. A espera precisa garantir uma amostra posterior à recuperação, encerrando a sonda antes de somar. Contraria `x_1_aval.txt:7`. `x_3_troca.txt:239-242,301-316`.
- A espera das 20:30 foi corrigida para meio segundo. `x_6_lancador.txt:8`.

**c) Proibidos**

- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. A marca exclusiva impede outra troca e o início fica limitado às 21:35. `x_3_troca.txt:141-144,285-293`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- FERI-01, predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `app/docs/BACKLOG.md:3403`, `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito compatível com `CLAUDE.md:29,150-177`.
- Observação: o passivo está na linha 501 desta cópia. `app/core/juizes.py:501`.

Originais dos anexos ausentes da cópia, topo efetivo do c81, cortes ausentes de 02/01 e emissão dos AVISOS [nao verificado]. Conferência dos anexos feita pelo texto fornecido.

## 02/01 10:48 · sessao a84e6031af7b · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o encerramento da medição e liberar o robô | onde: x_3_troca.txt:291-320

**a) Regras vivas**

- Banco: ato expressamente autorizado. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: registro da situação da cópia permitido. `scripts/backup_all.sh:7-22`, `x_1_aval.txt:8`.
- Pirâmide: emenda expressa suficiente para este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Impedimentos, reserva e espera pelo contador contemplados. `x_3_troca.txt:258-293`, `x_6_lancador.txt:8-17`.
- (b) Duas cópias integrais, com tamanho, hora e conferência. `x_3_troca.txt:112-127`.
- (c) Arquivo guardado, configuração comparada e recriação isolada. `x_3_troca.txt:141-144,190-214`.
- (d) Reversão, serviços e batida contemplados. `x_3_troca.txt:291-329`.
- (e) **O defeito da nona conferência foi corrigido.** Os 100 segundos saudáveis ficam fora da soma e da seleção das rotinas caídas. `x_3_troca.txt:147-167,304-315`, `x_5_ensaio.txt:7-11`.
- **Divergência restante:** após `responde()` confirmar a recuperação, `para.set()` pode encerrar a sonda antes de ela registrar a resposta. A última quebra fica sem o instante de recuperação, subestimando os segundos parados e o intervalo das rotinas caídas. Contraria `x_1_aval.txt:7`. `x_3_troca.txt:291-320`.
- A reserva pode ser criada alguns segundos depois das 20:30, pela espera de cinco segundos. O cumprimento efetivo pela sessão está [nao verificado]. `x_6_lancador.txt:8-15`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, para outro serviço ou permite segunda troca. Início limitado até 21:35. `x_3_troca.txt:141-144,285-293`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- Predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e medição pela função real compatíveis. `CLAUDE.md:29,150-177`.
- Observação: o passivo nesta cópia está em `app/core/juizes.py:501`.

Originais dos anexos, topo efetivo do c81, cortes ausentes de 02/01 e emissão dos AVISOS [nao verificado].

## 02/01 10:44 · sessao f20c6a306249 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir a medição do banco e liberar o robô | onde: x_3_troca.txt:147-167,291-305

**a) Regras vivas**

- Banco autorizado expressamente. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: registrar a situação da cópia por schema está dentro do aval. `scripts/backup_all.sh:7-22`, `x_1_aval.txt:8`.
- Pirâmide: emenda expressa para este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Preparo, impedimentos, reserva e trava contemplados. `x_3_troca.txt:258-293`, `x_6_lancador.txt:8-17`.
- (b) As duas cópias integrais são conferidas. `x_3_troca.txt:112-127`.
- (c) Configuração comparada, arquivo guardado e recriação isolada. `x_3_troca.txt:141-144,190-214`.
- (d) Reversão, serviços e próxima batida contemplados. `x_3_troca.txt:291-329`.
- (e) O achado anterior foi corrigido. `ruins` exclui amostras anteriores a `t0`. Os dois novos ensaios confirmam essa correção. `x_3_troca.txt:304-305`, `x_5_ensaio.txt:7-9`.
- **Divergência restante:** se a porta voltar a responder, mas a conferência SQL falhar e provocar a reversão, pode haver duas interrupções separadas. `parado` conta todo o intervalo entre elas, inclusive os segundos com resposta. `quedas()` também inclui rotinas que caíram nesse intervalo saudável. O aval exige os segundos efetivamente parados e as rotinas daquele instante. `x_3_troca.txt:147-175,291-305`, `x_1_aval.txt:7`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, recria outro serviço ou permite segunda troca. Início limitado até 21:35. `x_3_troca.txt:141-144,285-293`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- Predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e medição pela função real compatíveis. `CLAUDE.md:29,150-177`.
- Observação: o passivo nesta cópia está em `app/core/juizes.py:501`.

Originais dos anexos, topo do c81, cortes posteriores ausentes, reserva efetiva e emissão dos AVISOS [nao verificado].

## 02/01 10:43 · sessao a69c11a03ab0 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: B, guardar e pedir uma volta restrita ao defeito | onde: app/templates/chamados/painel_gestao.html:88

**1. Fato.** Existe e já ocorria no c81. A medida mostra lista com uma pessoa, prévia com três e envio no recorte de Todos, nas duas versões. `x_5_medida.txt:1` (anexo fornecido).

O código atual conserva o corpo da cobrança até a confirmação. `painel_gestao.html:72-90`.

**2. Mesma classe? SIM.** Estado antigo usado durante a troca assíncrona do recorte.

- Anterior: “Quando a primeira chegar, encontrará o novo `fe` e sobrescreverá Equipe.” `x_2_leitura_anterior.md:5`.
- Atual: “O envio conserva o recorte de Todos e pode cobrar B.” `x_1_leitura_desta_volta.md:3`.
- Mesmo arquivo e mesma contagem de bloqueios também disparam o laço. `CLAUDE.md:216-227`.

**3. O aval cobre o gesto? SIM.**

- “O que a lista mostra e o que Cobrar todos, Validar em lote e Arquivar em lote alcancam sao sempre o supervisor que esta no campo”. `x_3_aval.txt:2`.
- Pronto: “o campo em A, a lista em A e os tres atos em lote so em A”. `x_3_aval.txt:8`.

**4. Cura candidata. Melhora o gesto medido, mas deixa casos abertos.**

- Cobrar passa de três para uma pessoa. Validar pede B. Arquivar levaria A no POST. `x_6_medida_lida.txt:2-7`. Execução integral dos três atos durante a pendência [nao verificado].
- X: esvazia o campo e dispara a escolha. A cura passa a enviar Todos. `core/_vendo_so.html:5`, `painel_gestao.html:314-316`.
- Supervisor fora da lista: o servidor acrescenta a opção com o próprio valor. O recorte sem postos fica vazio. `app/core/views_supervisao_campo.py:93-95`, `app/colaboradores/services/estrutura.py:260-269`.
- Campo ausente durante pendência: a cura acessa `.value` diretamente e pode lançar erro. Ocorrência desse estado [nao verificado]. `x_4_cura_candidata.patch`, `painel_gestao.html:378`.
- Lista falha: a pendência permanece e o lote pode agir sobre A enquanto a lista ainda mostra Todos. `painel_gestao.html:308-325,378`, `x_4_cura_candidata.patch`.
- Caixa aberta: escolher B depois de abrir a prévia de A conserva o corpo e as referências de A. `painel_gestao.html:88-90`, `_lote_preview.html:21-23`. Troca por teclado atrás da caixa [nao verificado].
- Voltar pelo navegador com escolha pendente continua sem prova. `test_supervisor_grudado.py:121-137`.
- Resolver: a ida retira o supervisor do endereço e depende da sessão. Se a escolha ainda não foi gravada, pode levar o anterior. `painel_gestao.html:610-628`, `app/core/filtro.py:75-82`.
- Arquivados: abertura e nova busca passam a usar a escolha pendente. `painel_gestao.html:382`, `_busca_arquivados.html:72-75`.
- As sondas vermelhas terminaram por limitação do teste. Os 17 testes verdes não certificam esses gestos restantes. `x_5_medida.txt:2-17`, `x_6_medida_lida.txt:8`. [nao verificado]

**5. DECIDIDO PELA LEI — B | contestável.**

- Impacto declarado: 0 colabs, 0 min, nenhuma competência. Dano real em produção [nao verificado]. `x_3_aval.txt:6`.
- A volta foi consumida. Passar de 159 para 160 linhas cabe na metragem, mas uma nova correção após o verificador exige outra volta. `CLAUDE.md:231-233,277-281`, `x_3_aval.txt:2`.
- A não serve: o PRINCIPIO bloqueia bug provado no caminho da fatia e Pronto descumprido, inclusive defeito preexistente. `CLAUDE.md:166-169`.
- C não serve: o corte excepcional das telas abrangia as peças enumeradas, já registradas no ar. Extensão à volta atual [nao verificado]. `app/docs/CORTES.md:4932-4942`, `app/docs/BACKLOG.md:3125`.
- Guardar a peça e pedir ao Ronald uma volta somente para este defeito, partindo das três linhas candidatas e exigindo a prova até a confirmação. `CLAUDE.md:277-281`.

## 02/01 10:39 · sessao a9c75375e3c1 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir a medição do banco e liberar o robô | onde: x_3_troca.txt:239-305

**a) Regras vivas**

- Banco expressamente autorizado. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2 tem registro compatível com o funcionamento da cópia por schema. `scripts/backup_all.sh:7,22`.
- Pirâmide tem emenda expressa para este conserto. `x_1_aval.txt:10`, `app/docs/CORTES.md:4702,4715`.

**b) Banco**

- (a) O achado da sétima conferência foi resolvido. Preparo dentro da espera, nova conferência do contador imediatamente antes do ato e seis casos de ensaio. `x_3_troca.txt:258-293`, `x_5_ensaio.txt:1-7`.
- (b) As duas cópias integrais são conferidas. `x_3_troca.txt:112-127`.
- (c) Arquivo guardado, configuração comparada e recriação isolada. `x_3_troca.txt:141-144,190-214,258-262`.
- (d) Reversão após dois minutos sem resposta e conferência posterior contempladas. `x_3_troca.txt:291-329`.
- **(e) Divergência nova:** se uma tentativa for recusada, a sonda continua coletando até a próxima tentativa. Uma falha de conexão nesse intervalo pode fazer a medição incluir minutos em que o banco funcionava, além de atribuir rotinas caídas antes do ato à troca. O aval exige os segundos efetivamente parados e as rotinas daquele instante. `x_3_troca.txt:147-167,239-251,277-281,304-305`, `x_1_aval.txt:7`.
- Corrigir o intervalo das amostras para a tentativa aceita e usar esse mesmo intervalo na identificação das rotinas caídas.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, recria outro serviço ou permite segunda troca. A janela de início está protegida. `x_3_troca.txt:141-144,285-293`.

**d) Robô — verde** [nao verificado]

- Predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1663-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e medição pela função real compatíveis. `CLAUDE.md:29,150-177`.
- Observação: nesta cópia, o passivo está em `app/core/juizes.py:501`.

Originais dos anexos, topo do c81, cortes posteriores ausentes, reserva efetiva da VM e emissão dos AVISOS [nao verificado].

## 02/01 10:33 · sessao ceb9ae8ddd04 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: fechar a espera do banco e liberar o robô | onde: x_3_troca.txt:234-265

**a) Regras vivas**

- Banco expressamente autorizado. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2: registro do public coerente com o dado fornecido. `scripts/backup_all.sh:7,22`.
- Pirâmide: a emenda autoriza o conserto específico. `x_1_aval.txt:10`, `app/docs/CORTES.md:4702,4715`.

**b) Banco**

- Os três pontos da sexta conferência foram corrigidos.
- A espera interna termina com a janela. `x_3_troca.txt:234-245`.
- Troca e volta percorrem a mesma conferência posterior. `x_3_troca.txt:266-323`.
- `foto()` faz uma leitura e registra contêiner ausente. O terceiro ensaio confirma o tratamento. `x_3_troca.txt:59-69`, `x_5_ensaio.txt:21-31`.
- **Divergência:** entre o fim da espera e o ato ainda há conferência de configuração e checkpoint com teto de 60 segundos. Outra `lavrar_badge_navbar` pode começar nesse intervalo, pois roda a cada cinco minutos. Falta conferir sua ausência imediatamente antes do ato, conforme o item (a). `x_3_troca.txt:234-265`, `app/config/crons.py:436`, `x_1_aval.txt:3`.
- (b) As duas cópias são integrais e conferidas. `x_3_troca.txt:109-124`.
- (c) Arquivo guardado, configuração comparada e recriação isolada. `x_3_troca.txt:138-141,187-209,255-256`.
- (d)-(e) Reversão, serviços, batida, vigia e rotinas caídas contemplados. `x_3_troca.txt:266-323`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, recria outro serviço ou autoriza segunda troca. O início tem guarda de horário. `x_3_troca.txt:138-141,260-265`.

**d) Robô — verde** [nao verificado]

- Predicado, vínculo do dia em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-45`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e contagem pela função real compatíveis. `CLAUDE.md:29,150-177`.
- A linha do passivo está em `app/core/juizes.py:501` nesta cópia.

Originais dos anexos, topo do c81, cortes posteriores ausentes, reserva efetiva da VM e emissão dos AVISOS [nao verificado].

## 02/01 10:32 · sessao 238f3bf8783f · O280 · leitura · origem=Code

RESUMO: achado | proximo: B — guardar com AVISO e registrar os casos antes da fatia 13 | onde: app/ponto/calculador/he_diaria.py:173

**1. Os fatos**

- Caso 1: base 440, ponta 60, saldo −40, espera calculada 20, retenção 60. Conta confirmada. `app/ponto/calculador/he_diaria.py:143–174`.
- x_1 erra ao afirmar que a espera noturna devolve 60. `sobra(20−60)` devolve −40, verdadeiro na condição. A resposta é `None`, exatamente como x_7 informa. O mês recebe dúvida na parcela noturna. `app/ponto/calculador/pontualidade.py:73`, `app/ponto/calculador/he_diaria.py:177`, `app/ponto/calculador/fechamento.py:64–65`.
- A L-097 manda manter os 60 minutos da ponta pendentes. Os 20 representam o excedente líquido. A legitimidade dos 20 como quantidade da rubrica à espera precisa de prova própria. [nao verificado]. `app/docs/LEIS.md:117`.
- Caso 2: excedente semanal = 330+270/7+2.280−2.520 = 128,571429. A regra dos trechos físicos dá 128,571429−60 = **68,571429**. `app/docs/CORTES.md:4997–5003`.
- Hoje saem 15 indenizados, 45 da ponta livre e outros 15×8/7 retidos. Restam **51,428571**, como em x_7. O defeito precede esta volta. `app/ponto/calculador/he_diaria.py:169–174`, `app/ponto/calculador/ajustes_semanais.py:31–39`.

**2. Mesma classe? Sim.**

- x_2: «minutos recusados voltem pela semana». x_1: «ponta já descontada pela indenização provoca retenção de outros minutos». Ambos erram a destinação dos trechos físicos entre dia e semana, em sentidos opostos. `app/ponto/calculador/he_diaria.py:171–174`. Laudos fornecidos no enunciado [nao verificado na árvore].
- O defeito da espera noturna é adicional. `app/ponto/calculador/he_diaria.py:176–178`.

**3. A cura candidata reprova**

- Caso 1 permanece em `None`, pois a troca conserva a condição de `sobra` que produz a dúvida. `app/ponto/calculador/he_diaria.py:177`.
- Caso 2 passa a 68,571429, mas a troca libera minutos no teste existente de pausa indenizada e espera distintas. `app/ponto/tests/test_v3_ajustes_semanais.py:121–125`.
- Nesse teste, excedente 120, indenização 60 e espera 60. A cura deixa retenção zero e libera 60 na semana, contra o zero exigido pelo teste. É a regressão apontada em x_7. [nao verificado]
- Pausa maior que a ponta: nesse mesmo teste, saída às 05:30. Indenização 60, ponta 30. A cura zera a retenção e libera 25,714286 minutos semanais, por conta manual. `app/ponto/calculador/he_diaria.py:26–34,171–174`, `app/ponto/tests/test_v3_ajustes_semanais.py:121–125`.
- Cota declarada: seus trechos pertencem à base. A retirada da cota protege a autorização, mas a regressão da indenização continua possível. `app/ponto/calculador/he_diaria.py:136–170`.
- Hora reduzida: a subtração candidata usa a unidade legal correta. No partido do laudo, 60×8/7 = 68,571429 retidos. `app/ponto/calculador/he_diaria.py:137–141,173`.
- Feriado recusado pode reproduzir o caso 2: ponta 60 e saldo adicional 15. A cura sequer alcança esse retorno. Folga recusada retém todo o trabalho. `app/ponto/calculador/he_diaria.py:101–119`.
- Duas jornadas: cálculo separado por jornada e soma posterior. A regressão pode nascer em qualquer uma delas. `app/ponto/calculador/noturno.py:93–120`.
- Entrada excluída: a subtração dos minutos já retirados permanece correta. `app/ponto/calculador/pausa_janela.py:121–126`, `app/ponto/calculador/he_diaria.py:173`.

**4. Custo**

- Troca ensaiada: 2 linhas de produto substituídas, 0 de teste, insuficientes. Ainda exige acertar a condição de espera noturna e resolver a divergência entre o caso 2 e o teste existente. Custo exato da cura completa [nao verificado]. [nao verificado]
- Testes necessários: espera noturna com atraso no dia e no mês, indenização menor, igual e maior que a ponta, cota declarada, hora reduzida, feriado, folga, duas jornadas e entrada excluída. Preservar a asserção de `app/ponto/tests/test_v3_ajustes_semanais.py:125`.

**5. DECIDIDO PELA LEI — B | contestável**

- Impacto pago informado: zero colaboradores, zero minutos, nenhuma competência. Ocorrência desses casos na produção [nao verificado]. `app/docs/CORTES.md:4985–4987`.
- O aval fornecido determina guardar com AVISO. O teto de voltas acabou. A ENTRADA-DE-OBRA manda usar a saída existente, e a MENOS-E-MAIS impede ampliar o mecanismo por casuísmo. `CLAUDE.md:179–184,250–281`.
- Guardar a peça sem pouso e acrescentar os casos à O280-FILA, para resolução antes da troca do motor. `app/docs/BACKLOG.md:3616`.

## 02/01 10:29 · sessao 494bb53e1a5a · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: devolver ao Ronald o envio com prévia antiga | onde: app/templates/chamados/painel_gestao.html:88

**BLOQUEIA:** escolher A em Todos, abrir Cobrar todos enquanto a lista está presa, esperar a lista de A e confirmar. O envio conserva o recorte de Todos e pode cobrar B. A confirmação não confere novamente a lista. `painel_gestao.html:69-90`, `views_cobrar.py:166-178`.

O mesmo vale para Validar em lote. A prévia conserva o supervisor antigo no formulário mesmo depois da troca da lista. É um gesto legítimo, com os donos dos postos fixos. `painel_gestao.html:17`, `painel_gestao.html:310`, `_lote_preview.html:21-28`.

**1. Pedidos da lista.** A cura funciona para campo, X, pílula, página, busca, urgência e atualização. O endereço perde o supervisor anterior e recebe uma ocorrência do valor atual. `painel_gestao.html:313-316`, `painel_gestao.html:400-420`, `_lista_resumo.html:17`, `_filtro_campos.html:35-42`.

Voltar pelo navegador tem prova anterior de ida e volta. A restauração com uma escolha ainda pendente fica [nao verificado]. `test_supervisor_grudado.py:121-137`.

**2. Pendência.** Nasce da troca do campo ou do X, sobrevive ao abandono e ao erro sem swap. Só o swap da lista a encerra. O `hx-sync replace` cancela o pedido anterior. `painel_gestao.html:159`, `painel_gestao.html:176`, `painel_gestao.html:308-325`, `htmx-1.9.10.min.js:1`, `_vendo_so.html:5`.

**3. Lotes.** Iniciados depois da resposta, os três usam o supervisor efetivo da lista. O arquivamento tem somente POST. A prévia aberta durante a pendência pode produzir o bloqueio acima. `painel_gestao.html:69-90`, `painel_gestao.html:378`, `views_arquivar.py:114-145`, `_lote_preview.html:22`.

**4. Sem campo.** O `??` conserva o supervisor de `#filtros-efetivos`, igual ao comportamento anterior. Campo vazio continua significando Todos. `painel_gestao.html:314`.

**5. Provas.**

- O navegador realmente retém a entrega HTTP da lista. `navegador_com_portas.py:139-178`, `test_supervisor_grudado.py:167-173`.
- O `subTest` registra as falhas e a transação interna desfaz a cena. `test_supervisor_grudado.py:160-161`.
- Fila nova: falta exigir que o primeiro pedido tenha sido efetivamente retido e provar a confirmação do lote atravessando a troca da lista. `test_supervisor_grudado.py:168-175`.
- Placar fornecido: cura_0 verde na prova 2. N1 a N5 falharam no teste novo, respectivamente 4, 4, 4, 3 e 4 vezes. `test_supervisor_grudado.py:155`. Execução independente [nao verificado]. [nao verificado]
- G1, G2 e G3 atingiram os testes indicados no placar. `test_contract_um_escritor.py:37`, `test_regen_previsto_exato.py:312`, `test_cadastro_futuro_c5b.py:225`, `test_os6_botao_do_dia_c6.py:270-273`. [nao verificado]

**6. Teto.** Contando as linhas adicionadas do x_7 fornecido, produto **159/160**, teste **285/285**. Numstat local [nao verificado]. [nao verificado]

Fila 8 inclui os sete itens da leitura anterior e a lacuna do teste novo. O retorno pelo Resolver antes da resposta continua na fila. `painel_gestao.html:610-628`. [nao verificado]

Banco, logs de produção e execução dos testes [nao verificado]. [nao verificado]

## 02/01 10:25 · sessao 45460c528e4a · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | proximo: fechar os caminhos de falha do banco e liberar o robô | onde: x_3_troca.txt:234-317

**a) Regras vivas**

- Banco autorizado expressamente pelo Ronald. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2: registro do public coerente com o dado fornecido. `scripts/backup_all.sh:7,22`.
- Pirâmide: conserto específico autorizado pela emenda. `app/docs/CORTES.md:4702,4715`. Corte posterior de 02/01 [nao verificado].

**b) Banco**

- (a) Reserva, trava e impedimentos previstos. `x_6_lancador.txt:6-17`.
- **Divergência 1:** se `lavrar_badge_navbar` nunca terminar, a espera interna ultrapassa a janela indefinidamente, sem emitir o AVISO exigido. `x_3_troca.txt:234-245`, `x_1_aval.txt:3`.
- (b) Ambas as cópias integrais, conferidas e com tamanho registrado. `x_3_troca.txt:109-124`.
- (c) Arquivo guardado, comparação de configuração e recriação isolada. `x_3_troca.txt:138-141,187-209,255-256`.
- (d) Prazo de dois minutos e reversão previstos. `x_3_troca.txt:266-284`.
- **Divergência 2:** na volta com banco respondendo, o roteiro termina sem conferir serviços, próxima batida e vigia. `x_3_troca.txt:280-292`, `x_1_aval.txt:7-8`.
- **Divergência 3:** se o banco desaparecer após responder, `foto()` ainda pode lançar exceção antes de `quedas()`. Na volta, também há dois `inspect` separados. `x_3_troca.txt:61,284-295`.
- Volta sem resposta: vermelho registrado para intervenção manual. `x_3_troca.txt:280-292`.
- Os dois pontos da quinta conferência foram corrigidos nos caminhos indicados: contêiner ausente, consulta da batida sem resposta e vigia rc 124. `x_3_troca.txt:284-292,310-323`.
- Diferenças de configuração, contagens, serviço mudo, batida ausente e vigia vermelho chegam à apuração final. `x_3_troca.txt:293-323`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão ou recria outro serviço. Janela e marcador exclusivos impedem troca tardia ou repetida. `x_3_troca.txt:138-141,260-265`.

**d) Robô — verde** [nao verificado]

- Predicado, vínculo do dia em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9,33-45`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito compatível com `CLAUDE.md:150-177`. Contagem do AVISO atribuída à sessão. `x_1_aval.txt:13`.

Anexos conferidos pelo texto fornecido. Originais dos anexos, reserva efetiva da VM, estado atual da produção e emissão dos AVISOS [nao verificado].

## 02/01 10:24 · sessao 54171d42c8af · O280 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: registrar AVISO com os dois casos | onde: app/ponto/calculador/he_diaria.py:173

C = `app/ponto/calculador/`, T = `app/ponto/tests/`. Contas manuais.

**BLOQUEIO 1 — a espera noturna passa a superar a própria HE à espera.**
- CLT, janeiro/2027, previsto 480, grade 22–07, pausa 02–03. Batidas 22:00/02:00/03:40/08:00, sem decisão. A L-097 mantém os 60 minutos tardios à espera. `app/docs/LEIS.md:117`.
- Código: base 440, ponta 60, saldo −40, pendência 20, retenção 60. A fórmula da espera noturna devolve **60×20/20=60**. Antes devolvia 20. C/he_diaria.py:143–177.
- O mês recebe **20 de HE50 à espera, dos quais 60 noturnos**. Inconsistência criada pela volta. C/fechamento.py:59–67.

**BLOQUEIO 2 — ponta já descontada pela indenização provoca retenção de outros minutos.**
- CCT sem prorrogação após 05h, carga 2.520, quatro dias de 570. Segunda, grade 00:30–05:00, pausa 02:00–02:15, previsto 255, indenizável. Batidas 00:00/06:00, recusa expressa. Cadastro permitido por `app/escala/models.py:655–665`.
- Entrada excluída 30, trabalho 330, noturno 270. Indenização 15, atribuída a 05:00–05:15, dentro da própria ponta recusada. C/intrajornada.py:30–60,96–99, C/he_diaria.py:26–34.
- Pela regra dos trechos físicos, 330+270/7+2.280−2.520−60 = **68,571429**. Os 15 pagos já pertencem aos 60 recusados. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:4997–5003`.
- Código: sem_aval=90, ponta livre=45, retido=max(45,90−30)=60. Busca mais 15 dentro da grade, em hora noturna. Semana responde **51,428571 autorizados**, classe indeterminada. Perde 17,142857 legais. Defeito também presente na expressão anterior. C/he_diaria.py:143–174, C/ajustes_semanais.py:31–39,95–113.

**R-2, R-3 e R-4 — números pela regra**

- R-2: 460+2.112−2.520−20=32; 530+2.112−2.520−60=62; 500+2.112−2.520−60=32. O código acompanha. C/he_diaria.py:172–174.
- R-3: nos três feriados recusados, pontas de 20, 60 e 60, saldo adicional zero. Mesmas contas e resultados. C/he_diaria.py:102–105.
- R-4 diurno: 440+2.112−2.520=32, ponta física vazia. Comum e feriado corretos. C/he_diaria.py:102–105,172–174.
- R-4 noturno: (440+1.920)×8/7+60−2.520−60=177,142857. Entrada permanece no trabalho e fica retida. C/he_diaria.py:172–174, C/ajustes_semanais.py:27–39.
- Os resultados decorrem da L-097. Estão cobertos em T/test_v3_ajustes_semanais.py:143–157.

**Vizinhos**

- Autorização integral: confirmada a retirada do `if`. Base e trabalho coincidem. No caso do teste, 520+2.112−2.520−40=72. C/pausa_janela.py:73–74,109–129, T/test_v3_ajustes_semanais.py:147–151.
- Declarada parcialmente: 70 antecipados, 60 declarados, 10 retidos. Na saída, 67−60=7 retidos. As cotas são retiradas antes da retenção. T/test_v3_he_diaria_dos_julgados.py:12–25, C/he_diaria.py:136–174.
- Tolerância: entrada 07:57 e saída 17:52, grade 08–17:48. Semana 124−4=120. C/he_diaria.py:149–150, C/noturno.py:108–116.
- CCT partida 10–14/18–22, entrada 09 e saída 23 recusadas: sem_aval=60+480/7, retido=480/7 legais. Semana 72. A unidade fecha nesse gesto. C/he_diaria.py:137–145,173.
- Folga comum ou folga-feriado recusada, ciclo semanal: 240 trabalhados−240 retidos=0 extra da folga. C/he_diaria.py:90–105. Intermitente tem retorno próprio, anterior à retenção. C/he_diaria.py:96–97.
- 12x36: excluída da HE semanal. C/ajustes_semanais.py:19–23.
- Duas jornadas: retenções calculadas por jornada e cotas autorizadas protegidas. Decisão de origem é diária. A porta mensal devolve dúvida sem classificação individual. C/pausa_janela.py:59, C/noturno.py:87–107, C/fechamento.py:138.

**Propriedades e teto**

- Repetição e inversão de insumos têm controles em T/test_v3_ajustes_semanais.py:199–208. Inversão das batidas em T/test_v3_noturno_dos_julgados.py:166–168.
- Soma das partes e independência do previsto têm controles em T/test_o280_fechamento.py:57–65,214–218. O bloqueio 1 viola a relação entre total e parcela noturna.
- Patch x_1: **6/8 produto, 15/15 testes**, nenhuma expectativa anterior alterada. Numstat independente [nao verificado]. [nao verificado]
- Placar fornecido: d1, d2, d3, d4, d6 e v2b atingem o teste novo. d7 atinge também os testes antigos. d5 era equivalente. T/test_v3_ajustes_semanais.py:143–157. Execução independente [nao verificado].

**FILA 4**

1. Causa de consulta repetida na semana. C/ajustes_semanais.py:81–93,163.
2. FAMILIA — espera inferior a um segundo. C/fechamento.py:66–67.
3. Aviso do construtor: espera diária líquida menor que a ponta física. C/he_diaria.py:154–155.
4. Aviso do construtor: feriado misto tem retorno próprio. C/noturno.py:79–91.

Hash independente, execução dos contraexemplos e ocorrência em produção [nao verificado].

## 02/01 10:21 · sessao 091e58cf1d68 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: corrigir a apuração de falhas do banco e liberar o robô | onde: x_3_troca.txt:285

**a) Aval contra as regras vivas**

- Banco — autorizado expressamente pelo Ronald. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2 — registro do public corrigido conforme o dado fornecido. `scripts/backup_all.sh:7,22`, `scripts/backup_tenant.sh:10`.
- Pirâmide — a emenda autoriza este conserto específico. `app/docs/CORTES.md:4702,4715`. Corte posterior de 02/01 [nao verificado].

**b) Roteiro do banco**

- (a) Reserva, trava, impedimentos e espera pelo contador previstos. `x_6_lancador.txt:6-17`, `x_3_troca.txt:234-245`.
- (b) Cópias integrais e conferência de tamanho e tabelas previstas. `x_3_troca.txt:109-124`.
- (c) Configuração comparada, arquivo guardado e recriação isolada. `x_3_troca.txt:138-141,187-209,255-256`.
- Contagens `None` corrigidas antes e depois do ato. `x_3_troca.txt:225-230,294`.
- (d) Prazo de dois minutos, reversão e gravação imediata do vermelho previstos. `x_3_troca.txt:266-284`.
- **Divergência 1:** se a recriação da volta falhar e o contêiner estiver ausente, `foto()` lança exceção antes de `quedas()`. O roteiro perde a apuração exigida pelo item (1)(e). `x_3_troca.txt:61,285-289`.
- **Divergência 2:** se a consulta da última batida retornar `None`, a substituição lança exceção antes do vigia e de `quedas()`. O timeout do próprio vigia também interrompe essa apuração. `x_3_troca.txt:310-317`, `x_1_aval.txt:7-8`.
- A reversão com foto disponível e a troca normal passaram no ensaio fornecido. `x_5_ensaio.txt:1-14`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão ou recria outro serviço. Janela e marcador exclusivo impedem início tardio e repetição. `x_3_troca.txt:138-141,260-265`, `x_4_alvo.txt:27`.

**d) Robô — verde** [nao verificado]

- Predicado, vínculo do dia, carga em lote, teto, passivo, Pronto e Proibido cobertos. `x_7_pedido_do_robo.md:9,33-45`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:354-378`.
- Rito previsto compatível com `CLAUDE.md:150-177`.
- Contagem para o AVISO atribuída à sessão, conforme o aval. `x_1_aval.txt:13`.

Anexos lidos pelo texto fornecido. Originais, cumprimento da reserva pelos lançadores, envio dos AVISOS e estado atual da produção [nao verificado].

## 02/01 10:15 · sessao 98df94d826ac · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: corrigir o roteiro do banco e liberar o robô | onde: x_3_troca.txt:257

**a) Aval contra as regras vivas**

- Banco — autorizado expressamente pelo Ronald. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2 — registro do public corrigido conforme o dado fornecido e `scripts/backup_all.sh:7,22`, `scripts/backup_tenant.sh:10`.
- Pirâmide — a emenda permite este conserto específico. `app/docs/CORTES.md:4702,4715`. O corte de 02/01 está [nao verificado].

**b) Os seis pontos da quarta conferência**

1. Verde — espera limitada às 20:30, com rc=3. `x_6_lancador.txt:4-7`. [nao verificado]
2. Verde — ulimits e privilégio comparados com o compose. `x_3_troca.txt:177-178`. [nao verificado]
3. Verde — cópia, checkpoint e sonda antecedem a conferência final das 21:35. `x_3_troca.txt:231-243`, `x_4_alvo.txt:27`. [nao verificado]
4. Verde — orçamento recalculado por consulta e resposta tardia rejeitada. `x_3_troca.txt:144-149`. [nao verificado]
6. Vermelho — filtro `relkind in ('r','p')` corrigido nos dois bancos. Entretanto, duas consultas malsucedidas retornam `None` e podem passar como contagens iguais. `x_3_troca.txt:56-58,203-204,263`.
7. Verde — queda no mesmo segundo entra na comparação. `x_3_troca.txt:287-291`, `bin/cron_run.sh:7,13`.

**Demais condições**

- Vermelho — na reversão, o roteiro encerra antes de apurar as rotinas que caíram, informação exigida pelo aval. Também afirma que voltou como era sem conferir a configuração restaurada. `x_3_troca.txt:248-258`, `x_1_aval.txt:6-7`.
- Cópias integrais, tamanho, horário e conferência presentes. `x_3_troca.txt:109-124`.
- Serviços, batida e vigia previstos no caminho de sucesso. `x_3_troca.txt:264-293`.
- Ensaio de reversão e troca bem-sucedido no dado fornecido. `x_5_ensaio.txt:1-14`.

**c) Proibidos**

- Nenhum comando explícito apaga volume, baixa versão ou para outro serviço. Marcador exclusivo impede repetir a troca. Janela de início corrigida. `x_3_troca.txt:138-141,236-243`.

**d) Robô — verde** [nao verificado]

- Predicado, vínculo do dia, carregamento em lote, teto, passivo, Pronto e Proibido cobertos. `x_7_pedido_do_robo.md:9,33-43`, `app/escala/models.py:1668-1694`.
- Passivo na linha 501 desta cópia. Linha 483 no c81 [nao verificado].
- Contagem para o AVISO atribuída à sessão, conforme `x_1_aval.txt:13`. Execução [nao verificado].

Anexos conferidos pelo texto raspado. Originais ausentes da cópia, cumprimento da reserva pelos lançadores e envio dos AVISOS [nao verificado].

## 02/01 10:11 · sessao d7e1844626c8 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 6 | proximo: corrigir o roteiro do banco e liberar o robô | onde: x_3_troca.txt:165

**a) Conferência do aval**

- Banco: intervenção autorizada expressamente pela palavra do Ronald. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2: correção sobre a cópia do public procede pelo dado fornecido e pelo código. `scripts/backup_all.sh:7,22`, `scripts/backup_tenant.sh:10`.
- Pirâmide: a emenda libera este conserto específico. `app/docs/CORTES.md:4702,4715`. O corte PIRAMIDE-CADA-JUIZ-SE-JUSTIFICA-0201-0040 está [nao verificado].

**b) Os sete ajustes**

1. **Vermelho — reserva.** A criação exclusiva foi corrigida e o comboio considera todo o repositório, descontando documentação. Entretanto, a espera pelo recibo pode continuar indefinidamente após 20:30, sem encerrar com aviso. `x_6_lancador.txt:6-14`, `x_3_troca.txt:85-87`.
2. **Vermelho — configuração.** Compara o privilégio e os ulimits atuais com valores padrão, mas falta comparar os valores efetivos previstos no compose. Uma configuração divergente pode passar antes da recriação. `x_3_troca.txt:175-186`, `x_1_aval.txt:5`.
3. **Vermelho — janela.** Após o checkpoint, usa 21:40 como limite, embora o início deva ocorrer até 21:35. Ainda há cópia do arquivo e espera de meio segundo entre a conferência e a recriação. `x_3_troca.txt:223-242`, `x_4_alvo.txt:27,60`.
4. **Vermelho — dois minutos.** O prazo é único, mas o tempo restante é calculado antes de `aceita()` e reutilizado nas duas consultas. A última tentativa pode ultrapassar os 120 segundos. `x_3_troca.txt:127-149,241-250`, `x_1_aval.txt:6`.
5. **Verde — serviços.** Consultas paralelas, teto de 20 segundos, tratamento de timeout e vermelho antes da batida e do vigia. Na volta por falha, o recibo sai após a recuperação. O AVISO imediato pela sessão está [nao verificado]. `x_3_troca.txt:35-49,152-157,247-274`. [nao verificado]
6. **Vermelho — tabelas.** Ambos os bancos são comparados, mas `count(*) from pg_class` conta também índices e outras relações. A contagem específica de tabelas existe somente na conferência da cópia. `x_3_troca.txt:119-124,203,262`.
7. **Vermelho — rotinas.** Uma rotina que caiu durante uma indisponibilidade iniciada e terminada no mesmo segundo pode ser omitida. O fim registrado em segundos inteiros fica anterior ao início fracionário da queda. A mudança do rótulo não corrige essa omissão. `bin/cron_run.sh:7,13`, `x_3_troca.txt:285-291`.

**c) Demais condições**

- Cópia integral dos dois bancos, hora, tamanho e conferência presentes. `x_3_troca.txt:109-124`.
- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. Marcador exclusivo impede repetir o ato. Permanece o defeito da janela. `x_3_troca.txt:138-141,224-229`.
- Batida posterior e vigia pela porta dos crons presentes. `x_3_troca.txt:277-284`, `bin/cron_run.sh:19-25`.

**d) Robô — verde** [nao verificado]

- Pedido cobre predicado, vínculo do dia, carga em lote, teto, passivo, Pronto e Proibido. `x_7_pedido_do_robo.md:9,33-43`, `app/escala/models.py:1668-1694`, `app/escala/alimentacao.py:158,354-379`.
- Passivo em `app/core/juizes.py:501` nesta cópia. Linha 483 no c81 [nao verificado].
- Rito compatível com `CLAUDE.md:150-177`. Contagem para o AVISO pela sessão [nao verificado].

Anexos conferidos pelo texto raspado. Arquivos originais, respeito à reserva pelos lançadores e execução futura em produção [nao verificado].

## 02/01 10:07 · sessao aafba489482f · IMPORT-TARDIO-PREMISSA-DO-TOPO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: encerrar conforme aval | onde: x_5_mensagem.txt:5

**1. BLOQUEIA 1 — fechado.**

- O caso `l` depende exclusivamente do corpo velho de `nucleo/views.py`. Sem a união da linha 208, nenhuma tela é alcançada e o retorno passa de 1 para 0, exatamente como demonstra x_6_provas.txt:5-9. bin/import_tardio_contra_o_ar.py:207-218.
- `k` e `h` começam com `ar`, que restaura todos os arquivos alterados por `l`. O resultado deles permanece igual. bin/tests/test_import_tardio_contra_o_ar.sh:50-55,78-81.

**2. BLOQUEIA 2 — fechado.**

- A premissa das rotas já lidas está explícita. As limitações declaradas correspondem ao alcance do grafo. Nenhuma promessa nova excede o código. bin/import_tardio_contra_o_ar.py:15-17,154-218.

**3. BLOQUEIA 3 — ainda aberto.**

- A janela entre disco novo e memória velha e a explicação do import de topo estão corretas. bin/import_tardio_contra_o_ar.py:15-17,67-84,207-218.
- Os oito verdes estão corretos segundo x_3_laudo_que_reprovou.md:8.
- **A frase “acha no commit do ar o que cada servidor lê ao subir” continua imprecisa.** O grafo inclui rotas que só são lidas no primeiro pedido, conforme a própria docstring corrigida. x_5_mensagem.txt:5, bin/import_tardio_contra_o_ar.py:15-17,206-207.
- O caso de origem e a acusação da peça 2 conferem com x_3_laudo_que_reprovou.md:10 e app/docs/RELATO.md:30828.
- A declaração LEI-AKITA confere com os anexos e bin/volta_intermediaria.sh:71.

**4. Teto — verde.** Contados pelos patches fornecidos, 90 linhas entram no instrumento e 38 no selo. A última volta acrescenta duas linhas de teste e substitui três linhas de texto. Zero alteração de código no instrumento nessa volta. bin/tests/test_import_tardio_contra_o_ar.sh:78-79, bin/import_tardio_contra_o_ar.py:15-17.

**5. Sem argumento — verde.** Percurso e saída preservados pela leitura do código e pelas provas fornecidas. bin/import_tardio_contra_o_ar.py:231-246,284-300, x_6_provas.txt:1-3.

Comparação independente pelo Git e nova execução do selo [nao verificado].

## 02/01 10:04 · sessao 4aa092127c72 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 7 | proximo: corrigir o roteiro do banco e liberar o robô | onde: x_6_lancador.txt:6

**a) Conferência do aval**

- Banco: intervenção expressamente autorizada. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2: correção sobre o schema public compatível com `scripts/backup_all.sh:7,22` e `scripts/backup_tenant.sh:10`.
- Pirâmide: a emenda autoriza este conserto específico. `app/docs/CORTES.md:4702,4715`. O corte PIRAMIDE-CADA-JUIZ-SE-JUSTIFICA-0201-0040 está [nao verificado].

**b) Divergências restantes no banco**

1. **Reserva:** a espera pela conferência pode ultrapassar 20:30. A tomada da reserva admite corrida entre verificar e escrever. O impedimento de comboio também ignora alterações fora de `app` e `mensageria`. `x_6_lancador.txt:6-12`, `x_3_troca.txt:74-76`.
2. **Configuração:** houve segunda conferência, mas o comando efetivo, o entrypoint e outros parâmetros capturados em `foto()` somente são comparados depois da troca. `x_3_troca.txt:50-55,168-176,246-249`.
3. **Janela:** o dia fixo foi corrigido. Falta conferir a hora após `confere_config` e o checkpoint, imediatamente antes da recriação. `x_3_troca.txt:153-155,207-230`.
4. **Dois minutos:** os 110 segundos limitam somente o compose. A conexão à rede pode consumir outros 60 segundos e a última tentativa de conexão também pode ultrapassar o prazo. `x_3_troca.txt:127-141,228-240`.
5. **Serviços:** as consultas sequenciais podem ultrapassar 60 segundos. O vermelho somente sai depois da espera pela batida e pelo vigia; um timeout pode impedir até a gravação do RC. `x_3_troca.txt:144-150,251-277`.
6. **Contagem:** a conferência posterior conta objetos de `pg_class` somente no banco do sistema. Pode passar com número de tabelas diferente na mensageria. `x_3_troca.txt:192-194,250`.
7. **Rotinas caídas:** a sobreposição foi corrigida, mas os horários do placar têm precisão de segundos e a indisponibilidade é medida em frações. Ainda pode atribuir uma queda fora do intervalo. `bin/cron_run.sh:7,13`, `x_3_troca.txt:242-243,271-275`.

**c) Demais condições**

- Cópia integral dos dois bancos conferida por `pg_restore -l`, com horário, tamanho e tabelas. `x_3_troca.txt:98-113`.
- Nenhum comando explícito apaga volume, baixa imagem ou para outro serviço. A repetição é barrada pelo marcador exclusivo. `x_3_troca.txt:127-132,211-214`.
- A próxima batida agora usa o maior ID lido após o retorno do banco. O vigia usa a porta correta dos crons. `x_3_troca.txt:263-269`, `bin/cron_run.sh:19-25`.
- O resultado verde do ensaio com 256 MB, o respeito à reserva pelos demais lançadores e a emissão dos AVISOS pela sessão estão [nao verificado]. [nao verificado]

**d) Robô — verde** [nao verificado]

- Pedido cobre predicado, vínculo do dia, carga em lote, teto, passivo, controles do Pronto e Proibido. `x_7_pedido_do_robo.md:9,33-43`, `app/escala/models.py:1668-1694`, `app/escala/alimentacao.py:158,354-379`.
- O passivo correspondente está em `app/core/juizes.py:501` nesta cópia. Sua posição no c81 está [nao verificado].
- O rito informado é compatível com `CLAUDE.md:150-177`. A contagem para o AVISO fica a cargo da sessão [nao verificado].

Os anexos foram conferidos pelo texto raspado. Os arquivos correspondentes e o topo efetivo do c81 estão [nao verificado].

## 02/01 09:58 · sessao 3522f79d1da3 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 7 | proximo: corrigir o roteiro do banco e liberar o robô separadamente | onde: x_3_troca.txt:126

**a) Conferência do aval**

- (1) O aval autoriza expressamente a intervenção de infraestrutura. Compatível com `.claude/skills/infra-operacional/SKILL.md:14`.
- (1)(f) A correção sobre o schema public é compatível com `scripts/backup_all.sh:7,22` e `scripts/backup_tenant.sh:10`. A cópia efetiva das 12 tabelas consta do dado fornecido.
- (2) A emenda da Pirâmide é suficiente para este conserto. `app/docs/CORTES.md:4702,4715`.
- O corte PIRAMIDE-CADA-JUIZ-SE-JUSTIFICA-0201-0040 está [nao verificado].

**b) Divergências do roteiro do banco**

1. A reserva pode começar depois das 20:30. A busca de impedimentos também não garante ausência de comboio em curso. `x_6_lancador.txt:5-11`, `x_3_troca.txt:64-92`.
2. A conferência da configuração ocorre antes da espera e da cópia, sem repetição imediatamente antes da troca. Uma alteração intermediária pode passar despercebida. `x_3_troca.txt:154-203`.
3. O dia é conferido somente na entrada do lançador. O roteiro recalcula a janela pela data corrente, permitindo execução em outro dia após espera prolongada. `x_6_lancador.txt:5-7`, `x_3_troca.txt:149-151`.
4. O comando de recriação pode esperar 170 segundos antes de iniciar a recuperação. Contraria os dois minutos do aval. `x_3_troca.txt:126,217-227`.
5. Falhas nos serviços ou diferenças na contagem de tabelas são apenas registradas. O roteiro ainda pode terminar verde. `x_3_troca.txt:141-146,237-258`. [nao verificado]
6. A batida usada como prova pode ter sido gravada entre a leitura do maior ID e a interrupção do banco. `x_3_troca.txt:197,246`.
7. A identificação de rotinas caídas inclui as iniciadas até 60 segundos depois do retorno do banco. Pode atribuir quedas alheias à troca. `x_3_troca.txt:255`.

**c) Demais conferências**

- As duas cópias completas são exigidas e conferidas. Hora e tamanho ficam em passos.txt. Registro no RELATO e emissão imediata do AVISO pela sessão [nao verificado]. `x_3_troca.txt:22-24,95-110`.
- Nenhum comando explícito apaga volume, baixa imagem ou para outro serviço. A repetição é barrada pelo arquivo exclusivo ato_feito. `x_3_troca.txt:124-129,199-201`.
- O vigia entra pela porta correta, inclusive com o tratamento do RC 2. `x_3_troca.txt:250,258`, `bin/cron_run.sh:19-25`.
- A cura real da sombra com 256 MB e o vigia completo ainda são condição pendente no dado fornecido. `x_5_ensaio.txt:3`.

**d) Robô — verde** [nao verificado]

- O pedido cobre o predicado, o vínculo do dia, o carregamento em lote, os controles, o teto, o passivo e o Proibido. `x_7_pedido_do_robo.md:9,33-43`, `app/escala/models.py:1668-1694`, `app/escala/alimentacao.py:354-379`.
- O AVISO com a quantidade de causas alteradas fica a cargo da sessão, conforme o plano informado. Sua execução está [nao verificado].
- Os anexos foram conferidos pelo texto raspado, pois os respectivos arquivos não existem na cópia. O topo efetivo do c81 está [nao verificado].

## 02/01 09:58 · sessao 03afe002547c · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: executar o roteiro | onde: x_4_roteiro_curto.txt:12 [nao verificado]

**a)** Nenhuma divergência encontrada. A emenda resolve D1, mantendo a trava da casa (x_1:2-4, bin/sombra_trava.sh:21-38).

**b)** Conferência do roteiro:

- Preserva o volume, inclusive se o login falhar (x_4:13-26).
- Produção recebe somente as leituras previstas pelo ensaio (bin/sombra.sh:335-348).
- Larga o ensaio somente após o vigia verde. RC 2 é alarme de negócio aceito pela casa (x_4:30-36, bin/sombra.sh:514-519).
- Executa as duas etapas do ensaio pelo comando oficial (x_4:36).

**Observações:** lançamento destacado e registro do AVISO/RELATO pela sessão ainda [nao verificado].

Anexos físicos, documentos posteriores e estado vivo [nao verificado]. Conferência feita pelos anexos colados e código da cópia.

## 02/01 09:56 · sessao c012c8f489c5 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutantes | onde: app/templates/chamados/painel_gestao.html:308

Diff entregue na cópia.

**V-1 — Cura construída.** O pedido da lista leva uma única ocorrência do supervisor, com o valor do campo. `painel_gestao.html:310-314`.

- Mutante: trocar `document.getElementById('f-supervisor')?.value` pelo supervisor de `#filtros-efetivos`.

**V-2 — Cura construída.** A marca acompanha a escolha pendente até o swap da lista. `painel_gestao.html:315-325`.

- Mutante: retirar `if (escolhaSupervisorPendente) e.detail.headers['X-Supervisor-Escolha'] = '1';`.
- Mutante do controle: retirar `escolhaSupervisorPendente = false;` do `afterSwap`.

**V-3 — RED escrito.** Cobre a ida, o X, a página 2, o supervisor fora da lista e o controle sem escolha pendente. Confere prévia, envio e destinatários dos lotes. `test_supervisor_grudado.py:155-174`.

- Mutante: trocar `supervisor_id: filtros.supervisor_id || ''` por `supervisor_id: ''`. `painel_gestao.html:72`.
- Arquivar em lote tem somente a porta de envio. A prévia pedida está ausente no código da base. `views_arquivar.py:114-169`. O teste exercita o POST existente. [nao verificado]

**V-4 — F2 continua aberto.** Resolver navega diretamente, sem outro pedido da lista. Não há cura desta regra para plantar mutante. `painel_gestao.html:610-628`.

**Teto por linhas que entram**

| | Anterior | Acrescentadas | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 152 | 7 | 159 | 160 |
| Teste | 263 | 22 | 285 | 285 | [nao verificado]

`git diff --check` e AST Python conferidos. RED no navegador, mutantes e suíte **[nao verificado]**, conforme o rito de certificação reservado ao Code. [nao verificado]

## 02/01 09:56 · sessao 11fa9f341dad · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: fechar D1 | onde: x_3_o_que_vai_rodar.txt:57-59

**a)** A recriação está autorizada. Resta uma divergência com o cumprimento literal do passo (2) do aval (CLAUDE.md:31-32, app/docs/LEIS.md:62).

**b)** D1 melhorou, mas continua aberta.

- Marcadores antigos conferidos, parada limitada a 15 segundos e validade da porta conferida duas vezes (x_3:35,54-57).
- Remoção e criação continuam sem teto de duração. Se excederem o tempo restante da porta, uma sonda poderá entrar enquanto o contêiner estiver ausente (x_3:57-59).
- Nesse intervalo, a sonda pode acionar o criador da main, que ainda cria sem `--shm-size` (bin/sonda_leitura.sh:104, bin/sombra_db.sh:91-95).
- Os 2 segundos medidos no ensaio de mentira não garantem o prazo máximo [nao verificado].
- D2 permanece fechada (x_3:78-83).

**c)** Volume preservado, inclusive na falha de login. Produção recebe as leituras previstas pelo ensaio. O ensaio inteiro depende do vigia verde (x_3:58-59,83-87, x_5:82-88, bin/sombra.sh:335-336).

**d)** Recriar antes do merge é compatível com a main atual. Seus ajustes preservam a memória compartilhada (bin/sombra_db.sh:98-99, bin/recursos.sh:181-183).

**Observação:** `desiste` não confirma o sucesso do retorno do banco antigo antes de anunciá-lo (x_3:53).

[nao verificado] Anexos físicos, estado vivo, prazo real do kernel, lançador do c78, composição do c81 e publicação do AVISO. A conferência usou os anexos fornecidos no texto.

## 02/01 09:53 · sessao c6c4e4deec36 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite; opus final | onde: app/ponto/calculador/he_diaria.py:172

**O280 — cura entregue na cópia, sem commit.** O produto reproduz as seis linhas ensaiadas em x_4. O teste foi reforçado para conferir também o trabalhado, o excedente bruto e a pendência semanal. [nao verificado]

## R-1 a R-6

| Regra | Resultado pela conta | Referência |
|---|---|---|
| R-1 | A ponta física recusada ou indecisa estabelece o mínimo da retenção semanal. | `he_diaria.py:172–174` |
| R-2 | Dia comum: 32, 62 e 32 min. | `test_v3_ajustes_semanais.py:145–151` |
| R-3 | Feriado com recusa expressa: 32, 62 e 32 min. | `he_diaria.py:102–105` |
| R-4 | Entrada diurna: 32 min. Entrada noturna: 177,142857 min. | `test_v3_ajustes_semanais.py:146–157` |
| R-5 | Vizinhos conferidos pelas contas abaixo. | `he_diaria.py:102–105`, `:170–174` |
| R-6 | Comparação final por `sobra`, expectativas anteriores preservadas no diff. | `he_diaria.py:105`, `:174` |

### Contas da regra

Carga semanal de 2.520 minutos e quatro jornadas de 528 minutos.

| Batidas da segunda | Conta | HE semanal |
|---|---|---:|
| 07:00 / 12:00 / 16:40 / 20:20 | 460 + 2.112 − 2.520 − 20 | 32 |
| 07:00 / 12:00 / 16:10 / 21:00 | 530 + 2.112 − 2.520 − 60 | 62 |
| 08:00 / 12:00 / 16:40 / 21:00 | 500 + 2.112 − 2.520 − 60 | 32 |
| 07:00 / 12:00 / 16:40 / 20:00 | 440 + 2.112 − 2.520 | 32 |
| 07:00 / 12:00 / 16:45 / 20:30 | 465 + 2.112 − 2.520 − 30 | 27 |
| 07:00 / 12:00 / 17:10 / 20:20 | 430 + 2.112 − 2.520 − 20 | 2 |

As seis linhas são exercitadas tanto em dia comum quanto em feriado expressamente recusado. `app/ponto/tests/test_v3_ajustes_semanais.py:145–151`.

Na jornada noturna, a entrada de 60 minutos permanece no trabalhado e é integralmente retida. `(440 + 4 × 480) × 8/7 + 60 − 2.520 − 60 = 177,142857`. `app/ponto/tests/test_v3_ajustes_semanais.py:152–157`.

## R-5 — vizinhos

| Caso | Conta pela leitura | Referência |
|---|---|---|
| Folga recusada | 240 trabalhados − 240 retidos = 0 extras. | `app/ponto/calculador/he_diaria.py:102–105` |
| Duas jornadas | Normal recusada de 630, abaixo dos 660 previstos, mais folga autorizada de 420 = 1.050 trabalhados e 420 de folga. | `app/ponto/calculador/noturno.py:96–107`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:129–137` |
| 12x36 | 14 × 660 = 9.240 trabalhados. Dobra cadastrada de 660. | `app/ponto/tests/test_o280_fechamento.py:86–92`, `app/ponto/calculador/ajustes_semanais.py:19–23` |
| Hora reduzida CCT | Entrada diurna excluída de 60. Saída noturna retida de 60 × 8/7 = 68,571 legais. Semana: 540 + 60/7 + 2.112 − 2.520 − 68,571 = 72. | `app/ponto/calculador/he_diaria.py:138–145`, `:173` |
| Pausa suprimida e saída tardia recusada | 600 trabalhados, 60 indenizados e 60 retidos. Semana: 600 + 2.112 − 2.520 − 60 − 60 = 72. | `app/ponto/calculador/he_diaria.py:143`, `:170–174`, `app/ponto/calculador/ajustes_semanais.py:35–41` |
| Extra declarada antes da entrada | 70 minutos antecipados, 60 declarados e 10 retidos. | `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:12–25`, `app/ponto/calculador/he_diaria.py:170–174` |
| Extra declarada depois da saída | 67 minutos tardios, 60 declarados e 7 retidos. | `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:12–25`, `app/ponto/calculador/he_diaria.py:170–174` |

Execução desses vizinhos na cópia [nao verificado].

## RED-CERTO

Teste único de 15 linhas em `app/ponto/tests/test_v3_ajustes_semanais.py:143–157`.

Na BASE, a primeira asserção deve receber `(460, 52, 52, 0)` em lugar de `(460, 52, 32, 0)`. A retenção antiga resulta em `max(0, 40 − 60) = 0`. `app/ponto/calculador/he_diaria.py:173–174`, comparado à BASE.

### Mutantes a plantar

**R-2 — apagar o mínimo físico da retenção.** Em `app/ponto/calculador/he_diaria.py:172–173`, trocar:

```python
pontas = _dentro(livres,ponta) if not autorizada else ()
retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
```

por:

```python
retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)
```

RED previsto: 52 em lugar de 32.

**R-3 — apagar a ponta do feriado.** Em `app/ponto/calculador/he_diaria.py:102`, trocar:

```python
pontas = _fora(trabalho,base)
```

por:

```python
pontas = ()
```

RED previsto: 52 em lugar de 32.

**R-4 comum — reter novamente a entrada excluída quando não há ponta.** Em `app/ponto/calculador/he_diaria.py:173`, trocar:

```python
retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
```

por:

```python
retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida and pontas))
```

RED previsto: 12 em lugar de 32.

**R-4 noite — descartar a entrada física da retenção.** Em `app/ponto/calculador/he_diaria.py:172`, trocar:

```python
pontas = _dentro(livres,ponta) if not autorizada else ()
```

por:

```python
pontas = _dentro(livres,tuple((a,z) for a,z in ponta if a >= e)) if not autorizada else ()
```

RED previsto: 214,285714 em lugar de 177,142857.

Execução dos quatro mutantes e do RED na BASE [nao verificado].

## Teto e verificações realizadas

| Arquivo | Linhas que entram | Teto |
|---|---:|---:|
| `app/ponto/calculador/he_diaria.py:102` | 6 | 8 |
| `app/ponto/tests/test_v3_ajustes_semanais.py:143` | 15 | 15 |

- `git diff --numstat` conferido.
- Sintaxe Python e `git diff --check` passaram nos dois arquivos.
- Novos `except` = **0**. Novos `fallback` = **0**.
- Suíte da entrega e certificação pelo Code [nao verificado]. [nao verificado]

## AVISO remanescente

No terceiro caso de R-2, a espera diária continua sendo `60 − 40 = 20`, embora a retenção física semanal seja de 60 minutos. É a classe de defeito já apontada em x_3, fora da cura autorizada nesta volta. `app/ponto/calculador/he_diaria.py:154–155`, `:172–180`.

O feriado misto possui ainda um retorno próprio anterior a `he_diaria`, sujeito à limitação registrada em `app/ponto/calculador/noturno.py:79–91`.

**LEI-AKITA:** origem=app/ponto/calculador/he_diaria.py:102,172, testemunha=os trechos do trabalho fora da grade já julgados no dia, RED=test_v3_ajustes_semanais.py:143, quem-mais-le=a semana, o mês fechado e diff_calculador, juizes novos=0, padrao=Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

_3566 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
