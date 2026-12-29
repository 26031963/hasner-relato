# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 06:56** · publicado em **29/12/2026 06:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 06:56 · sessao d1c9f678ff23 · ESMERIL-V2 · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 29/12 06:55 · sessao 48750c038b87 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: mesma classe sim | recomenda a | linhas 22 | proximo: pedir novo aval | onde: app/docs/CORTES.md:3244

**1. Mesma classe?**

- B1 — **Sim.** Leitura anterior: «o placar de produção descarta o contador». Hoje: «o placar continua descartando». `bin/placar_code.sh:330-332`.
- B2 — **Não.** Anteriormente, «tranca perdida após selecionar todos». Hoje, tranca indevida durante reabertura simultânea. `app/ponto/views.py:1450-1453`.
- A volta autorizada terminou. Outra exige decisão expressa. `app/docs/CORTES.md:3244`.

**2. Placar**

- O placar fazia parte do plano de correção do ponto 1, com pouso separado por ser instrumento. `app/docs/RELATO.md:27534-27537`.
- O comando `cartao_x_txt_divergentes` publica o número. A porta de exportação exclui entregues, acusa falha e exibe a quantidade na prévia da folha. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:94`, `app/folha/porta_export.py:540-543,1456`, `app/templates/folha/_estado_da_porta.html:8-11`.
- Falta a publicação no painel interno. Nenhuma alteração incorreta de valores da folha decorre dessa omissão. `bin/placar_code.sh:330-332`. Disponibilidade efetiva desses leitores em produção [nao verificado].

**3. Concorrência**

- A janela já existe no ar. O código anterior aprova e depois tranca. A obra diminui a janela ao reconferir os abertos, mas ainda deixa essa consulta fora da trava e acrescenta outro caminho de fechamento. `x_4_no_ar_hoje.txt:59-66`, `app/ponto/views.py:1450-1453`.
- Pode nascer uma tranca com mensal aberto, retirando chamados e perguntas da fila. `app/ponto/services/fechamento.py:1731-1737,1844-1864`.
- Desfaz-se pela reabertura do período, com motivo, devolução à fila e reabertura de todos os mensais aprovados. `app/ponto/views.py:1643-1666`, `app/ponto/services/fechamento.py:1866-1887`.

**4. Competência entregue**

- **Alcança.** O caminho novo pode criar ou reativar a tranca e disparar o encerramento de chamados sem consultar `competencia_entregue`. `app/ponto/views.py:1396-1399`, `app/ponto/services/fechamento.py:1834-1864`.
- Das 39 combinações empresa/competência fornecidas, **zero** satisfazem as condições. As três sem tranca que possuem aprovados somam 201 aprovados e 403 abertos, todas em 09/2026. `x_5_producao.txt:1-39`. Ocorrências de concorrência e minutos afetados [nao verificado].

**5. Conserto mínimo — estimativa**

- B1: 2 linhas de instrumento, extraindo e publicando o contador da saída existente. Até 12 de teste, incluindo o selo de raspagem do placar. `bin/placar_code.sh:332`, `bin/tests/test_placar_conta_o_retido_do_lastro.sh:503,624-656`.
- B2: até 12 de produto, conferindo os mensais sob trava da Empresa e das próprias linhas antes de trancar, com retorno de recusa à tela. Até 30 de teste, intercalando os dois POSTs. `app/ponto/services/fechamento.py:1834`, `app/ponto/views.py:1452`, `app/ponto/tests/test_recalculo_apaga_aprovacao.py:236`.
- Entregue: até 8 de produto, usando `competencia_entregue` no botão, no POST e sob trava no escritor para o caminho novo. Até 25 de teste. `app/folha/export.py:724`, `app/ponto/views.py:1217,1396`, `app/ponto/services/fechamento.py:1834`.
- **Total: 20 de produto + 2 de instrumento + 67 de teste = 89 linhas estimadas, zero juízes novos.** Contagem após implementação [nao verificado]. [nao verificado]

**6. Decisão**

- **(a) Recomendo:** autorizar última volta com teto de 20 linhas de produto, 2 de instrumento em pouso próprio e 67 de teste. Preserva o botão de fechamento e impede as duas trancas indevidas. `app/docs/LEIS.md:133`, `app/ponto/views.py:1396-1453`.
- (b) Reduzir: retirar somente o fechamento sem seleção. Perde-se a possibilidade de trancar mês inteiramente aprovado sem tranca, hoje com zero casos no recorte. A concorrência anterior permanece. `app/ponto/views.py:1217-1224,1396-1399`, `x_5_producao.txt:1-39`.
- (c) Subir como está: conserva o botão novo, a omissão do placar e o risco de trancar competência entregue. Exige novo aval. `app/docs/CORTES.md:3244`, `app/ponto/views.py:1450-1453`.

## 29/12 06:52 · sessao 88965d49557a · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: verde | ganho 1.810 s projetados | sobra depois 37,6 min | teto 2 voltas | proximo: aval do portao por comando | onde: app/docs/BACKLOG.md:924
RECOMENDACAO: tirar o selo dos leitores e a auditoria de chamados do ensaio obrigatório de toda madrugada, mantendo a execução diária em produção e exigindo ensaio na sombra antes de pousos que os afetem. Perde-se a prova antecipada diária desses dois comandos. (x_2; app/docs/CORTES.md:761)

### 1. A saída

Aplicar o corte de 28/10, que já prevê o portão de deploy pelos comandos afetados pela fatia. (app/docs/BACKLOG.md:924)

| Comando retirado da corrida obrigatória | Economia em 29/12 |
|---|---:|
| `selo_leitores_no_mesmo_numero --rollout --origem cron`, inteiro | 1.302 s |
| `auditar_invariantes_chamados --html` | 508 s |
| **Total (x_2)** | **1.810 s** |

- Corrida projetada: 9.306 − 1.810 = **7.496 s**, deixando 41,7 min de sobra na base de 29/12. Com duas noites de crescimento, sobram **37,6 min**. Ganho efetivo após a mudança [nao verificado]. (x_1, x_2)
- O selo continua na VM saas-hasner-sp, em produção, no encadeamento de aproximadamente 07:37. A auditoria continua às 07:56. Ambos conservam seus argumentos, universos e escritores. (app/config/crons.py:1956,605; x_3; .claude/skills/infra-operacional/SKILL.md:13)
- Quando uma fatia afetar esses comandos ou seus insumos, exigir ensaio completo na mesma sombra, na primeira janela disponível após as 04:45, antes do pouso. Impacto desconhecido também exige ensaio completo. Disponibilidade dessa janela [nao verificado]. (app/docs/BACKLOG.md:924; bin/trava.sh:23-52)
- A escolha evita uma alteração nas contas de HE, CXR e folha. A auditoria retirada é somente leitura dos dados, com publicação de HTML. (x_8; app/chamados/management/commands/auditar_invariantes_chamados.py:1-3)

### 2. O que se perde

Hoje o carimbo comprova restauração, máscaras, completude, correspondência de schema e execução ordenada do bloco sem erro técnico. Aceita retorno 2 como alarme de negócio. (bin/sombra.sh:327-431,508-568)

O carimbo reduzido precisa declarar expressamente os dois comandos pendentes. O selo também pode relavrar HE, portanto o estado observado pelos comandos seguintes pode mudar. (app/config/crons.py:2073-2117; x_5)

| Leitor | Comportamento exigido |
|---|---|
| Deploy e trava de dinheiro | Aceitar cobertura suficiente para a fatia. Recusar cobertura desconhecida ou insuficiente. Hoje consultam o verde geral. (bin/deploy.sh:144-147; bin/trava.sh:52) |
| Aviso da esteira | Exibir o alcance do ensaio e os dois resultados pendentes. Hoje o placar lê `sombra_nao_verde_hoje`. (bin/placar_code.sh:151-161) |
| Cron das 08:40 | Continua conferindo as execuções de produção. Sua lista de esperados não inclui diretamente os encadeados, como o selo. (app/core/management/commands/pipeline_placar.py:35-50,113-150) |

A porta do TXT continua lendo o carimbo próprio dos leitores por empresa e competência. O comando registra a recusa crítica quando a medição falha ou diverge. (app/folha/porta_export.py:1267-1292,1377-1410)

O envelope já encaminha falha técnica à Pauta de TI. Para alarmes de negócio, exigir que o responsável Code leia a saída dos dois comandos, inclusive o HTML da auditoria. Aviso automático específico desses alarmes [nao verificado]. (bin/cron_run.sh:19-38; app/chamados/management/commands/auditar_invariantes_chamados.py:1891-1897)

Um defeito detectado às 02:16 pelo selo ou às 02:30 pela auditoria passaria, em condições comparáveis, a ser detectado aproximadamente seis horas depois. Defeitos exclusivos da sombra poderiam esperar o ensaio sob demanda. (x_3; app/config/crons.py:605,1956)

### 3. Por quanto tempo

Projeção mantendo integralmente o crescimento de 123 s/noite. (x_1; ritmo informado)

| Data | Sobra medida projetada |
|---|---:|
| 29/12, base corrigida | 41,7 min |
| 31/12, pouso hipotético | 37,6 min | [nao verificado]
| 03/01 | 31,5 min |
| 04/01 | **29,4 min** |
| 18/01 | 0,7 min |
| 19/01 | **Corredor excedido** |

A saída também retira duas varreduras cujo custo combinado cresceu 727 s entre 15 e 29/12. Parte desse aumento foi o degrau do selo. A redução futura do ritmo permanece [nao verificado]. (x_2)

**Atenção à medida da grade:** o p95 conserva as corridas antigas durante sete dias. Com pouso em 31/12 e crescimento integral de 123 s/noite, a folga de 30 min na grade renderizada não está assegurada, mesmo recuperando essa folga na corrida diária. (bin/crons_duracao.py:69-101)

### 4. Cortes vivos

- Outubro recusou cortar cobertura calado e empurrar o vizinho. Autorizou a solução por cobertura declarada e portão por comando. (app/docs/CORTES.md:761; app/docs/BACKLOG.md:924)
- Duas sombras independentes perderiam os efeitos acumulados dos escritores. A ordem do bloco integra a prova. (x_5; app/config/crons.py:2100-2117)
- O corredor de 250 min, a folga de 1,5 e a tolerância de 2 min estão preservados pelo corte de 26/12. (app/docs/CORTES.md:2461-2475)
- O aval de 26/12 proibiu mexer em HE, CXR e no selo. O de 28/12 retirou a espera pelo TXT da 12. O de 29/12 autorizou somente este contrato. A implementação do portão ainda exige palavra expressa. (x_8; app/docs/CORTES.md:3311-3329; x_0)

### 5. As outras

| Saída | Ganho e motivo para perder |
|---|---|
| Retirar somente o selo inteiro | 1.302 s. Sobra 32,6 min hoje e apenas 28,5 min após duas noites. (x_2) |
| Retirar somente a competência 12 | 709 s medidos isoladamente. A 01/2027 levou 834 s e encontrou divergência. As duas somaram 1.543 s isoladas contra 1.302 s no bloco, impossibilitando atribuir diretamente a economia. (x_7) |
| Recuperar o custo antigo do selo | 673 s projetados. Insuficiente sozinho. (x_2) |
| HE e CXR com recorte protegido | 924 s projetados anteriormente. Sobra 26,97 min mesmo sem crescimento. A guarda teria de conservar a janela antiga quando houver vínculos sobrepostos, evitando 480 min no lugar de 240. Ganho após a guarda [nao verificado]. (x_4) |
| Paralelizar máscaras e selo pessoal | Teto ideal de 219 s. Ganho real [nao verificado]. (x_1, x_3) |
| Paralelizar cartórios | Teto ideal de 201 s, com alteração da ordem das escritas. (x_2, x_5) |
| Dividir internamente os seis maiores com mais CPU | Teto ideal de 2.922 s. Ganho real e contenção [nao verificado]. (x_2, x_5) |
| Duas sombras | Economia ideal de milhares de segundos, com perda de estado acumulado. (x_5) |

### 6. Teto proposto

- **2 voltas.** Uma para provar cobertura e dependências, outra para construir e verificar. Primeira noite possível de efeito em 31/12 [nao verificado].
- **0 linhas de produto em app/**. Instrumentação em `bin/sombra.sh`, `bin/deploy.sh`, `bin/trava.sh`, `bin/placar_code.sh` e respectivos selos. Teto proposto: 180 linhas de instrumento e 120 de teste. Suficiência [nao verificado].
- Dispensa mudança em `app/config/crons.py`. O instrumento de deploy exige construtor Opus, pela lista fechada. (bin/codex_pergunta.sh:317-340)

### 7. Casos obrigatórios

1. **Cobertura:** plantar comando afetado fora do ensaio. Deploy deve recusar. (app/docs/BACKLOG.md:924)
2. **Carimbo:** plantar resultado pendente apresentado como verde integral. O aviso deve denunciar a cobertura incompleta. (bin/placar_code.sh:151-161)
3. **Leitores:** plantar divergência da competência 01/2027. A porta do TXT permanece fechada. (x_7; app/folha/porta_export.py:1377-1410)
4. **Ordem:** plantar relavra de HE cuja ausência altera um leitor posterior. Exigir ensaio completo da fatia. (x_5; app/config/crons.py:2100-2117)
5. **Falha:** plantar retorno técnico diferente de 0 e 2, ou resultado ausente. Deve haver recusa e aviso. (bin/cron_run.sh:19-38)
6. **Economia:** plantar execução inadvertida dos dois comandos na corrida reduzida. O histórico deve demonstrar duração inferior a 8.200 s. (bin/sombra.sh:521-524; x_0, x_2)

**Conclusão:** há uma saída projetada acima dos 30 minutos de sobra na corrida medida. Sua abertura depende da aprovação expressa da cobertura reduzida e da prova do novo portão. (x_0; app/docs/BACKLOG.md:924)

## 29/12 06:51 · sessao a9ed53a3db11 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | commit e1bd4063d687133ba62fe1c752b04388494c172a | proximo: devolver a Ronald | onde: bin/placar_code.sh:332

### 1. Ponto 1 — parcialmente corrigido

- A conferência conta uma vez cada pessoa com lavratura do motor e sem mensal. Exclui as recuperáveis. A porta desconsidera a ausência de referência nas empresas entregues, pelo juiz existente. `app/relatorios/cartao_pela_celula.py:225-238`, `app/folha/porta_export.py:540-543`.
- **Bloqueio 1:** o placar continua descartando `sem_referencia_gravada_competencia`. O comando publica o contador, mas o placar extrai somente as divergências. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:93-95`, `bin/placar_code.sh:330-332`.
- **Reprodução:** lavrar dia pago sem mensal pela porta `lavrar_dias_pagos`. O comando acusa uma referência ausente e o placar omite esse resultado. `app/ponto/management/commands/lavrar_dias_pagos.py:113-114`.
- **RED:** ampliar `app/folha/tests/test_porta_conta_pendente.py:189` para conferir também a publicação do contador pelo placar.

### 2. Ponto 2 — corrigido no percurso sequencial

- Marcar todos tranca. Marcar parte mantém aberto enquanto houver mensal aberto. O último aprovado tranca. O botão reaparece para o mês aprovado sem tranca. Mês vazio recebe «Nada aprovado». `app/ponto/views.py:1217-1224,1396-1414,1450-1453`.
- Dois aprovadores simultâneos passam pelo mesmo escritor de tranca, serializado pela Empresa. A unicidade e o predicado `ato` impedem repetir a trilha. `app/ponto/services/fechamento.py:1834-1864`, `app/ponto/models.py:990`.
- **Bloqueio 2:** o caminho novo de tranca consulta os mensais abertos antes de adquirir a trava da Empresa. O escritor reconfere somente contas pendentes. `app/ponto/views.py:1450-1453`, `app/ponto/services/fechamento.py:1834-1844`.
- **Reprodução:** DP A aprova todos e passa pela consulta de abertos. DP B reabre uma dessas contas pelo POST de reabertura individual. DP A prossegue e grava a tranca com uma conta aberta. `app/ponto/urls.py:33-35`, `app/ponto/views.py:1549-1568`, `app/ponto/services/fechamento.py:1731-1737`.
- **RED:** ampliar `app/ponto/tests/test_recalculo_apaga_aprovacao.py:236` com essa intercalação, exigindo ausência de tranca após a reabertura.

### 3. Encaixe com o comboio

- A falta coberta pelo abono integral conserva o horizonte de 12/2026. O mensal, o cartão e o leitor da conta pendente continuam passando pelo juiz da falta. `app/folha/export.py:130-160,232-238`, `app/relatorios/cartao_pela_celula.py:99-100,370-415`, `app/ponto/services/fechamento.py:1181-1184`.
- A Folha em colunas apresenta a marca conta chegando, suprime prontidão e números e impede oferecer aprovação da conta pendente. `app/ponto/services/fechamento_lista.py:99-136`, `app/folha/services/gestao_fechamento.py:122-147`, `app/templates/folha/_gestao_colunas.html:28-48`.
- O calendário conserva a oferta de abono e a marca da conta. O espelho conserva o valor diário lavrado. `app/colaboradores/services/calendario.py:1028-1029,1057-1086`, `app/ponto/services/espelho.py:178-188`. Botão ADMIN e relavra individual da Resolver em funcionamento [nao verificado].

### 4. Encaixe com TXT da rescisão

- Data de início, corte e chave permanecem no mesmo ato transacional, com as respectivas trilhas. Os chamadores antigos conservam compatibilidade por parâmetros opcionais. `app/colaboradores/services/estrutura.py:77-121`, `app/colaboradores/views.py:638-679`, `app/colaboradores/admin.py:35-44`.
- A rescisão conserva as faltas do período recortado. O TXT mensal conserva a montagem existente e a pendência afeta o carimbo de aprovação. `app/folha/services/rescisao_txt.py:203-207`, `app/folha/export.py:904-934,1028-1034`, `app/folha/views.py:273-316`.
- O PDF identifica os emissores efetivos e conserva o alerta de código repetido. `app/folha/validacao_pdf.py:70-77,103-128`. Igualdade efetiva dos bytes [nao verificado].

### 5. Proibido e conclusão

- O novo caminho de tranca alcança também competência entregue com mensais aprovados e sem tranca viva. Pode gravar a tranca e disparar o encerramento de chamados naquela competência. `app/ponto/views.py:1396-1399,1450-1453`, `app/ponto/services/fechamento.py:1834-1864`.
- Ausência de outras alterações proibidas no commit integral e identidade Git independente [nao verificado]. Execução da pista, suíte, sombra e produção [nao verificado]. [nao verificado]
- Fila de novos achados desta releitura: 0. Os dois bloqueios exigem retorno a Ronald conforme o aval. `app/docs/CORTES.md:3244`.

## 29/12 06:49 · sessao 4dd2a010296e · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

D-1 a D-7 aplicadas na cópia. [nao verificado]

- Busca de postos remove o caractere nulo, conforme a busca de pessoas. `app/core/busca.py:176`
- Testes de Postos corrigidos para `POSTOS`. `app/core/tests/test_gestao_campo.py:224,231,234`
- R1 acrescentado para comparar as buscas com e sem nulo. `app/core/tests/test_gestao_campo.py:539`
- Teto de leituras ajustado para 2. `app/core/tests/test_gestao_campo.py:604`

**Contagem da fatia**, conferida por `git diff --numstat` contra `3c57a416`:

| Escopo | Adições | Limite |
|---|---:|---:|
| Produto | 230 | 230 |
| Testes | 210 | 210 | [nao verificado]

**Mutante R1** em `app/core/busca.py:176`, substituir literalmente `nome__icontains=q.replace('\x00', '')` por `nome__icontains=q`.

O RED esperado é a ausência dos postos na busca com nulo. `app/core/tests/test_gestao_campo.py:539` [nao verificado em execução].

`git diff --check` passou. Suíte, compilação e mutante não executados. [nao verificado]

## 29/12 06:48 · sessao 37b61687277a · ESCOPO-POR-BASE · verificador · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 29/12 06:48 · sessao f098c8e731b2 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | commit 070748332f2af3c4f79d83904a161f6d9d4f0848 | proximo: seguir o aval e medir os 172 desligados após a entrega de 12/2026 | onde: x_1_aval.txt:1

**1. Migrations**

- A 0060 é a folha única de colaboradores. Depende da 0059 existente e acrescenta um campo anulável. `app/colaboradores/migrations/0060_empresa_data_inicio_rescisao.py:5-13`
- A 0015 depende da 0014, da 0059 e do usuário configurado. As referências existem na cópia. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:74-77`
- Nenhuma dependência remanescente das futuras migrations das contas encontrada. Cobertura de setor e nome reservado também não aparecem nas dependências da obra. Aplicação efetiva das migrations [nao verificado].

**2. Falta com abono**

- Mensal: `datas_falta` chama `datas_falta_janela`. `app/folha/export.py:232-238,922-928`
- Rescisão: chama essa mesma autoridade e entrega as datas recortadas à montagem compartilhada. `app/folha/services/rescisao_txt.py:145,200-207`
- A posição da gaveta também usa essa autoridade. `app/folha/services/rescisao.py:150`
- A falta aprovada coberta por abono integral fica fora do desconto a partir do horizonte estabelecido, respeitada a guarda. `app/folha/export.py:130-164`
- O desligado na janela continua excluído do mensal. Quando elegível à rescisão, a prévia e o TXT usam as mesmas linhas. `app/folha/export.py:1053-1058` · `app/folha/services/rescisao_emissao.py:78-85,95-100`

**3. Folha nova**

- O atalho abre a gaveta correta. Seu alvo `#rescisao-conteudo` existe e recebe a posição, a preparação e a emissão. `app/folha/views_gestao.py:257-261` · `app/templates/folha/_rescisao_drawer.html:24-25` · `app/templates/folha/_rescisao_previa.html:55,68`
- O download devolve o conteúdo guardado. `app/folha/views_rescisao.py:329-336`
- Há testes da abertura pela Folha nova e da emissão com download. Execução [nao verificado]. `app/folha/tests/test_smoke_gestao_folha.py:244-245` · `app/folha/tests/test_rescisao_gaveta_txt.py:63-86`

**4. Junção**

- A regra da falta coberta e a passagem explícita da empresa na posição foram preservadas. `app/folha/export.py:143-164` · `app/folha/services/rescisao.py:150`
- FOLGA, botão ADMIN e os respectivos contratos permanecem presentes. `app/colaboradores/views.py:2298-2302` · `app/core/configuracao_efeito.py:132` · `app/core/tests/test_contract_configuracao_nao_mente.py:253-258`

**5. Pouso com todas as datas de início nulas** [nao verificado]

- A emissão de rescisão fica desabilitada. O mensal conserva sua porta de classificação e montagem. `app/folha/services/rescisao_veredito.py:127-135,169-171` · `app/folha/views.py:269-270,312`
- Há mudanças visíveis independentes da data. Campo no cadastro, novo atalho, informativo de saída sem célula e tratamento de matrícula ambígua no PDF de validação. `app/templates/colaboradores/empresa_form.html:58-59` · `app/folha/views_gestao.py:260` · `app/folha/export.py:1545-1549` · `app/folha/validacao_pdf.py:106-118`
- A igualdade dos arquivos mensais em produção [nao verificado].

**Fila**

- 1–4. Mantidos os quatro achados de x₂, sem reabertura. Dono: obra TXT-RESCISAO-DOMINIO. `app/folha/tests/test_rescisao_txt.py:403-419,547-594`
- 5. Dono Folha. Completar a prova integrada de falta coberta, desligamento, prévia e TXT emitido. Os testes existentes cobrem essas partes separadamente. `app/folha/tests/test_falta_coberta_por_abono.py:164-200` · `app/folha/tests/test_rescisao_txt.py:240-258`
- 6. Dono Folha/DP. Medir o efeito do novo informativo de saída sem célula sobre o retrato com início nulo. Incidência nos 172 desligados [nao verificado]. `app/folha/retrato_folha.py:1518-1520`

Nenhum bloqueio demonstrado pelo material fornecido. Identidade Git da cópia, execução dos testes e resultados em produção [nao verificado]. [nao verificado]

## 29/12 06:27 · sessao e4ea9603100d · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Acerto aplicado na cópia. [nao verificado]

- Consulta reduzida aos campos de D-1, preservando a comparação de pessoa. `app/core/views_gestao_campo.py:92-93`
- R1 substitui o `print` pela conferência de que, com `fresco`, no máximo uma consulta seleciona o texto da pergunta. `app/core/tests/test_gestao_campo.py:607`

**Contagem do diff**

| Escopo | Adições | Remoções |
|---|---:|---:|
| Produto do acerto | 1 | 1 |
| Teste do acerto | 1 | 1 | [nao verificado]
| Produto acumulado | 230 | 57 |
| Testes acumulados | 210 | 21 | [nao verificado]

Limites preservados, conforme `git diff --numstat`.

**Mutantes a executar**

1. `app/core/views_gestao_campo.py:92` — remover literalmente
   ```python
   .select_related(None).select_related('disputa').only('chamado_destino_id', 'colaborador_id', 'disputa__chamado_id')
   ```
2. `app/core/views_gestao_campo.py:92` — remover literalmente
   ```python
   .select_related(None)
   ```
3. `app/core/views_gestao_campo.py:93` — remover literalmente
   ```python
    and p.colaborador_id == chamados[chamado_que_lista(p)].colaborador_id
   ```

`git diff --check` passou. Suíte, RED, morte dos mutantes e desempenho após o acerto [nao verificado], conforme D-5. [nao verificado]

## 29/12 06:24 · sessao 4ac5e527b8be · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit bcd52519e772382af9b1b486cac5d39639d016c1 | proximo: suíte inteira e bateria | onde: app/docs/CORTES.md:3303

1. **Erro de x_2 fechado.** Histórico e lote recuperam o total do lançamento para descontos e preservam a regra anterior dos abonos. As três faltas do anexo voltam a dizer 22h, 16h e 27h. `app/ponto/services/dia_decidido.py:544-558,662`, `app/ponto/services/atestados_lote.py:57,128`.

2. **Leitores diários conferidos.** Calendário, drawer e espelho passam a data efetiva. O portal, o app e o PDF recebem a montagem do espelho. O resumo do Histórico conta lançamentos. `app/colaboradores/services/calendario.py:931`, `app/colaboradores/services/drawer.py:142`, `app/ponto/services/espelho.py:329`, `app/ponto/views.py:164,2063`, `app/api/views.py:1410`, `app/relatorios/pdf_espelho.py:641`.

3. **Vigência correta.** A competência é calculada pelo dia lido, respeitando o corte da empresa, o horizonte individual e a guarda. O denominador continua sendo o registro inteiro. `app/folha/export.py:110-136`, `app/ponto/janelas.py:72-75`.

4. **Condensação preservou as conferências.** F2 mantém a pendência, F4 mantém os oito pares e F3 acrescenta Histórico e virada de competência. Comparação de x_4 com `app/folha/tests/test_falta_coberta_por_abono.py:89-133,175-192`.

5. **Conta financeira correta pelo corte.** Somente a falta aprovada coberta pelo abono integral vencedor sai da soma e das datas do TXT. Os demais descontos e a multiplicidade são preservados. `app/folha/export.py:150-161,198-201,228-234`, `app/ponto/turnos.py:2817-2834`.

**Fila**

- **Ponto/Folha:** divergência preexistente na multiplicidade. Na montagem de F6, o último dia mostra a falta vencedora de 440 min, enquanto a folha soma 920 min. A decisão de x_3 mantém essa dívida na lista. `app/folha/tests/test_falta_coberta_por_abono.py:171-175`, `app/ponto/services/dia_decidido.py:486`, `app/folha/export.py:200`.
- **ESMERIL:** custo de consultas por falta alcançada no absenteísmo. `app/relatorios/views.py:214`, `app/folha/export.py:159,167`.

**[nao verificado]** Entregas efetivas da competência 12 por empresa, sonda final, resultado da pista e identidade Git independente da cópia. Nenhuma suíte executada nesta leitura. [nao verificado]

## 29/12 06:22 · sessao b9c5ac317b09 · ESCALA-BOTAO-ADMIN · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 77eaeb360911794e5ac588441af2e17735bc7982 | proximo: suíte inteira e bateria | onde: app/chamados/tests/test_escala_botao_admin.py:28

**Conferência do corte**

1. **Botão — cumprido.** ADMIN roxo, carregado separadamente e condicionado à trava compartilhada da Resolver. app/chamados/views_resolver.py:70-78; app/colaboradores/mixins.py:338-341.
2. **Quando acende — cumprido.** Pessoa ativa, escala não intermitente, janela inclusiva de ontem até 56 dias atrás, limitada pelo início da escala vigente. Mínimo de oito dias, desvio estritamente superior a 60 minutos e proporção estritamente superior a 20%. app/escala/services/escala_descreve.py:20-58.
3. **Dias elegíveis — cumprido.** Agrupa pelo `data_turno` do juiz, conta cada dia uma vez e consulta os marcos da célula. Exclui folga, feriado, turno incompleto e ausência de horário previsto. app/escala/services/escala_descreve.py:33-57.
4. **Clique — cumprido.** Abre a gaveta mesmo sem caso, com horários predominantes e quantidade de dias divergentes. O quadro não contém número de chamado. app/chamados/views_resolver.py:384-385; app/templates/chamados/partials/_resolver_pessoa.html:19-30.
5. **Medida — passou.** Col592 acesa, 40/40; col219 apagada, 1/26; 94 acesos entre 559 examinados, zero erros. Abaixo do teto de 130. x_6_producao.txt:4-7. Medição anterior registrada em app/docs/RELATO.md:28071.

**Portas e guardas**

- O fragmento ADMIN, a página direta e a gaveta com `escala_admin=1` validam pessoa, posto e empresa pelo recorte compartilhado. app/chamados/views_resolver.py:48-56,71-72,316,398-403.
- Aplicar reutiliza o juiz da proposta e replica as condições da porta. Vincular exige ambas as permissões. Folgas reutiliza o predicado do 6x1 e o recorte de vínculos. app/chamados/views_resolver.py:91-102; app/escala/views.py:830-839; app/escala/views_plano_folgas.py:28-60.
- Lista, pílulas, totais, paginação e próximo caso continuam calculados pelas funções existentes. Há teste comparativo na mesma fotografia. app/chamados/views_resolver.py:324-385,450-456; app/chamados/tests/test_escala_botao_admin.py:71-87.
- As releituras da mesma pessoa conservam `escala_admin=1`, mantendo a navegação anterior. app/templates/chamados/partials/_resolver_pessoa.html:4; app/templates/chamados/partials/_js_resolver.html:467-495.
- Falha do juiz retorna fragmento vazio ou gaveta sem quadro. app/chamados/views_resolver.py:59-74,88-90.
- Custo coberto por testes de até uma consulta adicional na abertura, oito no juiz e vinte no fragmento. Valores efetivamente medidos nesta leitura [nao verificado]. app/chamados/tests/test_escala_botao_admin.py:28-52.
- HTMX neutraliza `hx-include`, `hx-select` e `hx-sync` ancestrais. Na gaveta Resolver, o carregador é suprimido. app/templates/colaboradores/calendario_partial.html:53-54; app/colaboradores/views.py:2281-2284.
- Espelho próprio, PDF e aplicativo conservam suas portas. app/ponto/views.py:213-214; app/relatorios/pdf_espelho.py:812-830; app/api/views.py:1346-1378.
- As portas novas são de leitura. Aplicar exige POST e clique explícito. app/chamados/views_resolver.py:67-78,389-403; app/escala/views.py:830-846.

**Fila**

1. **Dono Resolver.** A porta legada da gaveta, sem `escala_admin=1`, conserva busca sem recorte pessoal e pode renderizar identidade e posto. Comportamento anterior à obra, conforme diff fornecido. app/chamados/views_resolver.py:399-401; app/templates/chamados/partials/_resolver_pessoa.html:4,14.
2. **Dono Chamados.** O logger registra PK, mas também inclui a mensagem integral da exceção. Ausência de nome em qualquer mensagem de erro [nao verificado]. app/chamados/views_resolver.py:59-64.
3. **Dono Testes da Resolver.** Faltam controles específicos para recusa do fragmento fora do recorte e falha do juiz durante abertura direta da gaveta. app/chamados/tests/test_escala_botao_admin.py:43-52,89-115.

**Limite da conferência:** a cópia não disponibiliza metadados Git. Identidade do commit e inventário integral do diff contra a base [nao verificado]. Nenhuma violação nova do Proibido demonstrada pelo código e pelos anexos fornecidos. Pouso [nao verificado]. [nao verificado]

## 29/12 06:19 · sessao 90592676f2d9 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

**FOLGA-NO-RESOLVER-DIA — cura entregue na cópia.**

A guarda consulta o juiz existente após `_abrir_ato` e antes de qualquer gravação, exclusivamente quando existe `cel_desfazer`. Os cancelamentos individual e em lote já propagam a frase da recusa. (`app/ponto/services/ausencia.py:1314-1320`, `app/ponto/views.py:2985-2986`, `2503-2515`)

### Diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/ponto/services/ausencia.py:1314` | 5 | 0 |
| `app/ponto/tests/test_folga_no_resolver_dia.py:238` | 10 | 1 |

Teto respeitado. `git diff --check` sem apontamentos.

### RED R1 e mutantes

O teste aprova e tranca a competência pelas portas reais, exige a recusa pela F6 e verifica a preservação da ausência e da célula. (`app/ponto/tests/test_folga_no_resolver_dia.py:238-249`)

- **M1:** remover integralmente o bloco `if cel_desfazer:` das linhas 1314-1318. RED esperado na linha 242.
- **M2:** mover esse mesmo bloco para imediatamente depois da chamada `_decidir_no_ato`. RED esperado na linha 244, pois a instância já terá recebido o status `rejeitada`. (`app/ponto/services/ausencia.py:1186`)

RED, mutantes e suíte aguardam execução pela sessão. [nao verificado] [nao verificado]

**LEI-AKITA:** origem=`ausencia.py:1263`, testemunha=`fechamento.py:2044`, RED=R1, quem-mais-le=`views.py:2498,2970`, juízes novos=0, padrão=Single Source of Truth.

## 29/12 06:15 · sessao 4eef4e607d0d · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit 6a51e45c4630f5f2aa25fc080e23451830928757 | proximo: corrigir guarda do Desfazer | onde: app/ponto/services/ausencia.py:1308

**BLOQUEIO 1 — Desfazer grava veredito em competência trancada**

- Reprodução por portas de produção: lançar falta, conceder o abono pelo Resolver dia, aprovar e trancar a competência, cancelar o abono pela tela de ausências. `app/ponto/views.py:3658`, `:1392`, `:2970`.
- O cancelamento passa a lavrar `faltou` na célula, sem consultar a guarda exigida para o ato humano. A lavratura grava efetivamente o novo veredito. `app/ponto/services/ausencia.py:1308-1320`, `app/ponto/portas/celula.py:1950-1956`.
- RED a acrescentar ao teste de Desfazer com falta por baixo, trancando a competência antes do cancelamento e exigindo preservação da célula. `app/ponto/tests/test_folga_no_resolver_dia.py:234`.

**Conferência dos sete itens do corte**

1. **Cumprido.** Marca desligada de fábrica, validação no cadastro e nome do botão vindo do tipo cadastrado. `app/ponto/models.py:590`, `app/ponto/services/ausencia.py:2069`, `app/templates/ponto/partials/_veredito_dia.html:80`.
2. **Cumprido.** Motivo obrigatório no servidor, descrição da ausência, trilha, aprovação e fecho pela porta existente. `app/ponto/services/veredito_celula.py:512`, `:568`, `:650-682`, `:723`.
3. **Cumprido no caso de origem.** Oferta adicional por juiz próprio, inclusive hoje após a entrada. `app/colaboradores/services/calendario.py:114-142`.
4. **Cumprido.** Sobreposição autorizada, alcance compartilhado com a folha e recusa também no POST. `app/ponto/precedencia.py:136-179`, `app/folha/export.py:130-159`, `app/ponto/services/veredito_celula.py:550-556`.
5. **Cumprido para batida existente.** Batida posterior pendente de prova específica. `app/colaboradores/services/calendario.py:118`, `app/ponto/tests/test_folga_no_resolver_dia.py:156`.
6. **Parcial.** Desfazer e refazer implementados, com o bloqueio acima. `app/ponto/services/ausencia.py:1308-1320`, `app/ponto/services/veredito_celula.py:658-673`.
7. **Cumprido no servidor.** `regularizar_batida` para resolver e `editar_ausencias` para cancelar. `app/ponto/views.py:3604`, `:2485`, `:2963`. Direitos da conta indicada [nao verificado].

**Caso de origem e caminhos antigos**

- As duas formas do caso de origem têm testes que exigem ausência aprovada, célula justificada, cobertura vencedora, zero desconto, trilha e encerramento do chamado e da pergunta. Também há cobertura dos três ciclos e do caso sem pergunta. `app/ponto/tests/test_folga_no_resolver_dia.py:80-145`.
- Sem os parâmetros novos, permanece a ordem das recusas anteriores: veredito inválido, tranca, guarda quando aplicável, motivo da pergunta aberta e validação da operação. Justificado, Trabalhou, Não trabalhou e lote conservam seus caminhos. `app/ponto/services/veredito_celula.py:509-568`, `:648-682`, `app/ponto/views.py:3641-3663`.
- Com `botao_abono`, exige primeiro motivo, depois cadastro válido, oferta e guardas do dia. Competência aprovada sem TXT e trancada recusam. TXT vigente livre admite ato humano pela regra existente. `app/ponto/services/fechamento.py:2073-2105`, `app/colaboradores/services/calendario.py:140`.

**Leitores e alcance**

- `resolver_dia_oferecido` conserva o predicado e seus insumos. O lote conserva a seleção pelo campo antigo. `app/colaboradores/services/calendario.py:100-108`, `:1058`, `app/templates/colaboradores/partials/_calendario_grade.html:161`.
- Ficha e gaveta da tela Resolver habilitam a carga nova conforme o direito. Uma consulta aos tipos marcados, mais histórico e trancas quando houver marca. `app/colaboradores/views.py:2260`, `app/colaboradores/services/drawer.py:142`, `app/colaboradores/services/calendario.py:1041-1053`.
- Relatório de furos e PDF recebem os dois campos adicionais de histórico vazios, sem ativar as consultas novas. Tarefa do dia e seus consumidores continuam lendo TT11. O portal/app lê D4 por outra entrada. `app/relatorios/furos.py:184`, `app/relatorios/views.py:1629`, `app/chamados/services/tarefa_do_dia.py:785-799`, `app/api/views.py:1491-1494`.
- Alcance anterior à 12/2026 ou protegido pela guarda recusa falta aprovada. `app/folha/export.py:130-136`, `app/ponto/tests/test_folga_no_resolver_dia.py:181`. Horizonte efetivo por empresa no pouso [nao verificado].

**Desfazer e outros cancelamentos**

- Sequência abono → desfazer → Não trabalhou → abono preserva a identidade do registro e o outro dia. Falta nova de vários dias recusa integralmente. `app/ponto/tests/test_folga_no_resolver_dia.py:207`, `:245`, `:257`.
- Falta anterior abrangendo vários dias fica vigente, com exclusão do desconto apenas no dia coberto. `app/ponto/turnos.py:2906-2922`, `app/folha/export.py:152-159`.
- Pergunta encerrada administrativamente fica fora da devolução de perguntas absorvidas. `app/chamados/services/materializacao.py:1332-1335`, `app/ponto/tests/test_folga_no_resolver_dia.py:234`.
- Cancelamento individual e lote entram em `decidir`. Chamados encaminham rejeição de abertas. App e cron sem chamador direto de cancelamento encontrado. `app/ponto/views.py:2498`, `:2930`, `:2970`, `app/chamados/services/resolver_caso.py:256`.
- Tipo não marcado ganha consulta de marca. Tipo marcado pode relavrar a célula. Dois cancelamentos simultâneos são serializados pela trava e releitura da ausência, com recusa da segunda transição. `app/ponto/services/ausencia.py:131-145`, `:1284`, `:1308-1320`.

**Fila — não segura**

1. **Migration / deploy.** 0083 aditiva, após 0082, com `default=False`. Falta `db_default` persistente para garantir INSERT pelo código velho durante a recarga. Conflito com outra obra viva e SQL efetivo [nao verificado]. `app/ponto/migrations/0083_tipo_ausencia_botao_no_resolver_dia.py:4-9`.
2. **Construtor.** Histórico identifica qualquer ausência de tipo marcado pela data inicial, inclusive lançamento manual de vários dias. Conferir identidade do registro apontado pelo Desfazer. `app/colaboradores/services/calendario.py:1047-1065`.
3. **Permissões.** O link Desfazer consulta `editar_ausencias`, mas a página de destino exige também `ver_ausencias`. `app/templates/colaboradores/partials/_calendario_grade.html:156`, `app/ponto/views.py:2215-2218`.
4. **Folha.** TXT vigente livre admite abono, mas o caminho novo não aciona expressamente a relavra síncrona reservada ao Trabalhou. Conferir mensal e retrato. `app/ponto/services/veredito_celula.py:704-720`, `app/ponto/services/fechamento.py:2348-2359`.
5. **Testes.** Acrescentar batida posterior ao abono e conferir pagamento pela regra vigente. `app/ponto/tests/test_folga_no_resolver_dia.py:156`.

Leitura exclusivamente estática. Hash independente, resultado da pista, sombra e produção [nao verificado].

## 29/12 06:07 · sessao 100cb73cc132 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

Correção entregue em `app/ponto/services/veredito_celula.py:567-571`. O import de `PerguntaDisputa` passou para dentro da função, preservando a consulta e sua ordem.

- **Diff:** 1 arquivo, 2 adições, 2 remoções.
- **RED R1:** falha registrada no anexo fornecido, em `app/core/tests/test_contract_direcao_a16.py:132`.
- **Mutante:** restaurar o import no topo e o acesso por `chamados_models`. Deve reproduzir R1 [nao verificado].

`git diff --check` passou. Suíte e `py_compile` não executados, conforme solicitado. [nao verificado]

## 29/12 06:06 · sessao 626359362874 · ESCALA-BOTAO-ADMIN · construtor · origem=Code

Diff entregue na cópia, nos cinco arquivos autorizados.

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/escala/services/escala_descreve.py:1` | 6 | 1 |
| `app/escala/tests/test_contract_juiz_escala.py:163` | 4 | 1 |
| `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:135` | 2 | 0 |
| `app/chamados/tests/test_e3_r3_c14_sem_banco.py:78` | 7 | 3 |
| `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:677` | 7 | 0 |
| **Total** | **26** | **5** |

**RED-CERTO — mutantes para certificação**

- Retirar o cabeçalho da bolha (`escala_descreve.py:1`).
- Retirar a autoridade do registro (`core/juizes.py:1347`).
- Retirar a inscrição em HOJE (`test_semselo5_ativo_nao_responde_por_dia.py:135`).
- Retirar o carregador ou alterar seu swap (`calendario_partial.html:53`).
- Suprimir a substituição do carregador pela resposta real (`test_smoke_clique_feriado_vira_trabalho.py:680`).

R1, os 20 casos do escopo e a morte dos mutantes aguardam certificação pelo Code. Suíte e `py_compile` não executados. [nao verificado] [nao verificado]

LEI-AKITA: origem=`escala_descreve.py:18`, testemunha=`core/juizes.py:1347`, RED=R1, quem-mais-le=Espelho e Resolver (`chamados/views_resolver.py:73` e `:88`), juizes novos=0, padrao=Single Source of Truth.

## 29/12 05:54 · sessao b42df8265c13 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 9241031b13efb7112002da56533ffed743da288f | proximo: leitura final do pouso | onde: app/core/busca.py:129

1. **F3 fechado.** A remoção do nulo acontece antes de todos os filtros, beneficiando cada consumidor de `qs_colaborador`. `app/core/busca.py:129-151`.

2. **Equivalência confirmada por leitura.** Termos sem nulo permanecem idênticos, inclusive `None` e `''`. Os filtros, parâmetros e ordenação são preservados. `app/core/busca.py:129-151`.

3. **Nenhum novo bloqueio identificado.** A busca continua interceptada pelo recorte dos próprios postos. Os dois testes novos cobrem nulo isolado, combinado e busca sem resultado. `app/core/views_gestao_campo.py:27-34`, `app/core/tests/test_gestao_campo.py:217-230`.

4. **F1 — Portão, dono Core.** Cookie manual permite a entrada, limitada aos postos próprios. Cabe na fila pelo corte. `app/core/utils.py:62-65`, `app/colaboradores/services/estrutura.py:349-357`, `x_1_corte.txt:10`.

5. **F2 — Navegação, dono Construtor.** `?app=1` esconde Voltar. Cabe na fila pelo corte. `app/templates/core/_voltar.html:6`, `x_1_corte.txt:10`.

Confirmação independente do hash, execução dos testes e comportamento em produção [nao verificado]. [nao verificado]

## 29/12 05:46 · sessao e528239d580c · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Acerto entregue na cópia, nos dois arquivos previstos.

- `app/core/cell.py:7-28` — filtros por dia civil restaurados na função registrada. Ordenação, limite de 30 no computador e marcação de geofence compartilhados.
- `app/core/services/painel_op.py:98-103` — consulta direta `EscalaColaborador.objects.filter(ativa=True)` restaurada, com o recorte condicional.

### Contagem conferida pelo Git

| Diff | Produto | Testes | [nao verificado]
|---|---:|---:|
| Fatia na BASE | +230 / −63 | +210 / −21 |
| Acerto | +14 / −13 | 0 |
| Fatia acertada | **+230 / −62** | +210 / −21 |

Teto de 230 adições de produto respeitado. `git diff --check` sem ocorrências.

### Mutantes para o verificador

**R1** — em `app/core/services/painel_op.py:98`, substituir a consulta direta por:

```python
qs_escalas = EscalaColaborador.objects.all()
qs_escalas = qs_escalas.filter(ativa=True)
```

**R2** — em `app/core/cell.py:7-25`, restaurar a versão da BASE, recolocando `timestamp__date=hoje` e `batida__timestamp__date=hoje` dentro de `ultimas_batidas`.

Os mutantes existentes permanecem executáveis:

- `app/ponto/tests/test_contract_no_batida_date.py:451` — inserir `Batida.objects.filter(timestamp__date=hoje)` após `hoje = datetime.date.today()`.
- `app/ponto/tests/test_contract_no_batida_date.py:461` — remover literalmente `batida__timestamp__date=hoje, `.

**Validação pendente:** execução de R1, R2, mutantes e suíte pela sessão. Equivalência em execução e quantidade de consultas [não verificado]. [nao verificado]

## 29/12 05:36 · sessao fe2ff9c2aebb · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 714c55036b2face5a5adce8cc41c17b7a62dbdd8 | proximo: corrigir prazo efetivo e aviso preventivo nos quatro blocos | onde: x_4_instala_pista2.txt:11

**Verificação**

- B3 fecha. O auxiliar foi eliminado e a trava continua comum à instalação e à volta. `x_4_instala_pista2.txt:2`; `x_4_volta_pista2.txt:2`.
- B4 permanece. `timeout 20` sem `--kill-after` pode esperar indefinidamente se o Docker não terminar após SIGTERM. A pista permaneceria fechada sem aviso. O travamento efetivo está [nao verificado]. `x_4_instala_pista2.txt:11-12,23-24`.
- B5 fecha. Se `--abre` retornar erro ou timeout, `FECHOU` permanece marcado e `para` avisa do fechamento. `x_4_instala_pista2.txt:8,24,28`; `x_4_volta_pista2.txt:8,17,20`.
- B1 continua fechado. A máquina é conferida antes da trava. `x_4_instala_pista2.txt:1-2,13`.
- B2 continua fechado. A cópia anterior é preservada e conferida sob a trava. `x_4_instala_pista2.txt:16,21`; `x_4_volta_pista2.txt:14-19`.
- F2 continua fechado. Erro do Docker mantém a lista de vivos não vazia. `x_4_instala_pista2.txt:11`.
- F3 também fecha. O retorno do `flock`, inclusive 73, é preservado. `x_4_instala_pista2.txt:37`; `x_4_volta_pista2.txt:24`.

**Segundo bloqueio**

- Uma interrupção por Ctrl+C durante a espera pode encerrar o bloco sem passar por `para`. Falta o aviso preventivo de reabertura decidido em x_1. `x_1_decisao_do_laco.md:16`; `x_4_instala_pista2.txt:8,12,22-28`; `x_4_volta_pista2.txt:8,12,16-20`. Reprodução [nao verificado].

**Fila**

- O prazo de 3.600 segundos pode ser ultrapassado pela última consulta, pelo `sleep` e pela tentativa de reabertura. `x_4_instala_pista2.txt:11-12,24`.

**Demais respostas**

- Aspas, `$` e quebras internas são preservados. A substituição remove apenas as quebras finais. `x_4_instala_pista2.txt:2-36`. Colagem interativa efetiva [nao verificado].
- A pista3 repete os mesmos mecanismos e achados. `x_4_instala_pista3.txt:1-38`; `x_4_volta_pista3.txt:1-25`.
- O fechamento impede novos pedidos e preserva os executores existentes. `bin/pista.sh:144-146,167-168,280-286`.
- Ensaios relatados e hash Git da cópia [nao verificado].

## 29/12 05:29 · sessao b4d0d2aba2fb · PROVA-NA-MEMORIA · leitura · origem=Code

RESUMO: decisao a | proximo: simplificar os quatro blocos | onde: x_3_instala_pista2.txt:2,37

- **Mesma classe? Sim.** Concorrência no procedimento manual de instalação.
- x_1, B2 — “Duas instalações simultâneas podem passar pelo MD5 antigo.” `x_1_leitura_1.md:6`.
- x_2, B3 — “O `cat >` trunca o auxiliar antes de adquirir a trava.” `x_2_leitura_2.md:5`.
- **Decisão a.** Elimina os scripts auxiliares, preserva a trava existente e atende à MENOS-E-MAIS. `CLAUDE.md:179-184`.
- A opção b deixa B4 e B5 sem solução, mesmo com um único operador. O corte exige esperar esvaziar e entregar a volta. `x_5_corte.txt:8`; `x_2_leitura_2.md:6-7`.
- Impacto declarado: zero colaboradores e zero minutos. `x_5_corte.txt:3`.
- Preservar os argumentos de `docker ps`, tratar erro e timeout como ocupado e conferir o prazo total. As 360 iterações podem ultrapassar 60 minutos após acrescentar o timeout. `x_3_instala_pista2.txt:12-13`.
- Preservar o retorno do `flock`, inclusive 73, depois de emitir eventual aviso. `x_3_instala_pista2.txt:37`.
- **Aspas e `$`: sim.** O delimitador entre aspas protege o conteúdo do heredoc e as aspas externas preservam o argumento de `bash -c`. Colagem interativa efetiva [nao verificado].
- **Entrada padrão:** `pista.sh` não a lê. O executor recebe `DEVNULL` e o `tail` recebe o arquivo de log. `bin/pista.sh:167-168,233,251,276-340`.
- **Ainda pode ficar fechada sem aviso explícito? Sim.** A conferência do MD5 após a troca pode chamar `para` sem mencionar o fechamento. `x_3_instala_pista2.txt:9-11,27-29`; `x_4_volta_pista2.txt:19-21`.
- Emitir a instrução de reabertura antes do fechamento e repeti-la nas falhas até a abertura confirmada.
- `--abre` também pode ficar aguardando a trava de admissão. `bin/pista.sh:34-37,280-287`. Interrupções reais e travamentos [nao verificado].

DECIDIDO PELA LEI `CLAUDE.md:179-184,231-235` — opção a, contestável.

## 29/12 05:28 · sessao ba5891f6b72c · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: cura entregue | proximo: Code conferir RED e mutantes | onde: `app/ponto/services/dia_decidido.py:544`

A palavra do dia usa os minutos rateados. O Histórico e o relatório em lote recebem o total do lançamento. `app/ponto/services/dia_decidido.py:556-558,624,662`

### Diff contra a BASE

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/ponto/services/dia_decidido.py:444` | 13 | 13 |
| `app/ponto/services/espelho.py:329` | 1 | 1 |
| `app/colaboradores/services/calendario.py:931` | 1 | 1 |
| `app/folha/export.py:127` | 1 | 1 |
| `app/folha/tests/test_falta_coberta_por_abono.py:91` | 27 | 39 |

**Saldo líquido do produto: 0. Saldo dos testes: −12.** Ambos dentro do teto, conforme `git diff --numstat`. [nao verificado]

### Mutantes a executar

Sítios em `app/ponto/services/dia_decidido.py`:

| Linha | Substituição literal | Asserção esperada |
|---:|---|---|
| 662 | `cartao = cartao_do_dia(a, dia=a.data)` | R1 |
| 624 | `out[d] = cartao_do_dia(a)` | R3 |
| 486 | `rotulo_de(cobertura)` | R2/R3 |
| 557 | `if _falta_alcancada(ausencia.data, ausencia.colaborador.empresa):` | R3 |
| 582 | `'rotulo': rotulo_de(ausencia),` | R3 |
| 558 | `minutos = ausencia.minutos` | R2/R3 |

Mutante adicional em `app/ponto/services/espelho.py:329`: retirar `dia=_d['data'],`.

As asserções correspondentes estão em `app/folha/tests/test_falta_coberta_por_abono.py:109-123`.

### Mensagem para o merge

Além dos 1.100 minutos retirados de dois colaboradores, há alteração textual em oito dias de outros três colaboradores, correspondentes a 3.900 minutos já descontáveis. A medida anterior antecedeu essa alteração textual. [nao verificado] — dado fornecido, anexo x_1, item 5.

RED, mutantes e suíte ficam para certificação pelo Code, conforme D-8. [nao verificado] [nao verificado]

## 29/12 05:27 · sessao 0686d7d11203 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | commit 714c55036b2face5a5adce8cc41c17b7a62dbdd8 | proximo: corrigir os quatro blocos | onde: x_4_instala_pista2.txt:2

**Bloqueios**

- B3 — O `cat >` trunca o auxiliar antes de adquirir a trava. Uma colagem concorrente pode interromper a leitura do script ativo depois do `--fecha`, deixando a pista fechada silenciosamente. `x_4_instala_pista2.txt:2,23,37`; `x_4_volta_pista2.txt:2,17,24`.
- B4 — Docker travado indefinidamente impede a drenagem de respeitar os 60 minutos, mantendo a pista fechada. `x_4_instala_pista2.txt:12-13,23-24`.
- B5 — No esgotamento da espera, `--abre` pode falhar e o bloco anunciar falsamente que reabriu. `x_4_instala_pista2.txt:24`; `x_4_volta_pista2.txt:18`; `bin/pista.sh:283-286`.

**Respostas**

1. B1 fecha. O `if` protege inclusive o heredoc na colagem interativa, linha a linha. As aspas estão corretas. `x_4_instala_pista2.txt:1-2,36-38`.
2. B2 fecha quanto à preservação do MD5 anterior. A trava é comum aos dois blocos e `-o` impede sua herança pela prova. A segunda instalação após a volta reutiliza a cópia preservada. `x_4_instala_pista2.txt:17,22,37`; `x_4_volta_pista2.txt:19-20,24`; `bin/pista.sh:167-168`.
3. F2 fecha quando o Docker retorna erro. O aviso torna a lista de vivos não vazia. O travamento indefinido permanece em B4. `x_4_instala_pista2.txt:12-13`.
4. A pista3 repete os mesmos mecanismos e achados. `x_4_instala_pista3.txt:1-38`; `x_4_volta_pista3.txt:1-25`.

**Fila**

- F3 — O retorno externo fica invertido: sucesso da instalação retorna 1 e disputa pela trava retorna 0. `x_4_instala_pista2.txt:37`; `x_4_volta_pista2.txt:24`.

Execução real dos blocos e reprodução das corridas [nao verificado].

_8323 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
