# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 08:29** · publicado em **26/12/2026 08:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 08:29 · sessao 65d50336dc5b · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: medir na producao, conferir na sombra e devolver o contrato para aval | onde: app/ponto/services/fechamento.py:875

# TXT-RESCISAO-DOMINIO — Dossiê da parte B

**Há quatro achados que precisam entrar no contrato.**

- O fechamento mensal recebe a competência inteira. O fim do vínculo limita parte da apuração, mas existem caminhos de dinheiro que continuam lendo a janela completa. `app/ponto/services/fechamento.py:875-892, 1048-1055, 1182`.
- O desligado com HE pendente está expressamente dispensado da retenção por HE no mensal. `app/folha/export.py:1119-1134`.
- Guardar o TXT de rescisão no acervo mensal atual interferiria na vigência do mensal e nos juízes que consultam a entrega. `app/folha/models.py:150-169`, `app/folha/export.py:670-742`.
- A gaveta de rescisão já lê horas até a data pelo acervo diário. O montador mensal lê o fechamento mensal e consulta as faltas da competência inteira. A igualdade dos valores exige prova. `app/relatorios/cartao_pela_celula.py:326-378`, `app/folha/export.py:826-859`.

**Medida de produção:** os anexos fornecidos contêm avais, conferências e registros de obras. As quantidades de desligados, códigos inválidos, fechamentos, fatos posteriores à demissão e HE pendentes estão [nao verificado].

## 1. De onde sai o número

### Fechamento gravado

O fechamento recebe a janela da empresa.

`app/ponto/services/fechamento.py:875-892`

> `_data_ini, _data_fim = janela_fechamento(mes, ano, colab.empresa...)`

A apuração por fatia recebe o intervalo da competência, e cada vínculo limita sua própria fatia.

`app/ponto/services/fechamento.py:282-286, 1007`

> `min(fim, esc.data_fim)`

No desligamento, o executor grava a demissão e encerra os vínculos ativos.

`app/colaboradores/services/desligamento.py:230-232`

> `fechar_vinculos_ativos(colaborador, dia, ...)`

Portanto, há um corte indireto pelo vínculo. A garantia de que **todas as rubricas** do fechamento estejam cortadas na demissão ainda falta. `app/ponto/services/fechamento.py:1048-1055, 1182`.

| Componente | Comportamento encontrado |
|---|---|
| Apuração do vínculo | A fatia termina na vigência final da escala. `app/ponto/services/fechamento.py:282-316` |
| Célula de trabalho | A leitura da grade trata o período posterior à demissão como `fora_vinculo`. `app/escala/services/leitor_celula.py:39-68, 520-533` |
| Células futuras | O encerramento alcança a regeneração futura. Células geradas sem vínculo podem perder os marcos e passar a `trabalha=False`. Há guardas para células humanas e exportadas. `app/colaboradores/services/vinculo.py:746-755`, `app/ponto/portas/celula.py:308-349` |
| Batida posterior | A coleta de batidas órfãs ainda usa a janela inteira. Seus minutos podem integrar horas trabalhadas. `app/ponto/services/fechamento.py:1048-1055, 1086-1093` |
| Falta decidida | `_faltas_por_dia` consulta o início e o fim da competência. Uma falta aprovada posterior à demissão pode alcançar o cálculo. `app/ponto/services/fechamento.py:1182`, `app/folha/export.py:125-142` |
| DSR | O motor considera previsto, dias e HE na semana. O resultado mensal contém o reflexo. `app/ponto/motor_calculo_v2.py:3000-3084`, `app/ponto/services/fechamento.py:1382-1386` |
| Feriado | Os feriados são carregados para a janela e julgados nas fatias. A exportação aplica a regra de rubrica conforme a competência. `app/ponto/services/fechamento.py:828-839, 895-907`, `app/folha/export.py:342-397` |

Há ainda uma diferença entre o furo apurado e a falta decidida. O primeiro pertence ao julgamento do dia. A segunda vem de ausência com efeito de desconto. `app/ponto/models.py:354-375`.

### Turno que cruza a demissão

Respondido pela **L-085**.

`app/docs/LEIS.md:119`

> A JORNADA PERTENCE AO DIA DE INICIO, inclusive para domingo, feriado, contagem de semana e DSR: hora depois da meia-noite herda o dia em que o plantao COMECOU, e nunca cria trabalho no dia seguinte.

Assim, um turno pertencente ao dia da demissão conserva sua saída na madrugada seguinte. O motor filtra pelo dia da jornada e calcula o par entrada-saída. `app/ponto/motor_calculo_v2.py:2845-2851, 2880-2884`.

Uma batida em data posterior à demissão, isoladamente, ainda não prova trabalho indevido nem dinheiro indevido. `app/ponto/turnos.py:3045-3059`, `app/docs/LEIS.md:119`.

### Autoridade para o TXT

Existem três funções relevantes.

- `periodo_da_rescisao()` determina o recorte correto, do início da competência à demissão inclusive. `app/folha/services/rescisao.py:12-16`.
- `soma_do_periodo()` lê as horas diárias lavradas dentro de um intervalo. `app/ponto/services/dia_pago.py:836-872`.
- `fechamento_lido()` obtém um fechamento pela mesma apuração mensal, em memória. Atualmente recebe mês e ano, sem argumento para um fim de período arbitrário. `app/ponto/services/fechamento.py:2277-2285`.

**Base do contrato:** conferir primeiro se a lavratura diária já contém todas as rubricas necessárias ao TXT no recorte correto. Onde houver divergência da fonte, a cura pertence à autoridade da apuração. `CLAUDE.md:11-16`, `app/docs/LEIS.md:115`.

O montador também precisa receber a janela de rescisão na consulta das faltas. Já existe `datas_falta_janela(colaborador, ini, fim)`, mas o montador chama `datas_falta(colaborador, empresa, mes, ano)`. `app/folha/export.py:169-185, 852`.

O DSR requer conferência no fechamento. A regra mensal já exclui sua emissão como evento de importação.

`app/folha/export.py:466-474`

> DSR NAO E EVENTO DE IMPORT: e REFLEXO, a folha calcula [...] o Dominio reflete sozinho a partir da HE e do adicional noturno.

Respondido por **MARCA-QUATRO-RESCISAO** e pela regra do montador mensal.

## 2. Duas competências ainda não pagas

H12 responde expressamente o destino da competência anterior.

`app/folha/export.py:54-60`

> Demissao DEPOIS do fim nao e rescisao desta competencia.

`app/folha/export.py:981-984`

> o mes trabalhado sai no TXT mensal como o de qualquer ativo

Exemplo para uma empresa com corte no dia 21 e demissão em 26/12:

| Período trabalhado | Competência da linha | Destino pela regra atual |
|---|---|---|
| 21/11 a 20/12 | `202612` | Mensal |
| 21/12 a 26/12 | `202701` | Rescisão |

As competências são determinadas pelo fim da janela, e o montador representa esse fim em `YYYYMM`. `app/ponto/janelas.py:22-45`, `app/folha/export.py:838`.

Se o Ronald decidir reunir as duas competências numa rescisão, cada evento precisa conservar sua competência de origem. Transferir também a anterior exige decidir o que acontece com sua elegibilidade no mensal pela H12. A interpretação desse arquivo pelo Domínio está [nao verificado].

### Como saber se a anterior já saiu

`app/folha/export.py:670-708`

> predicado = existe ExportacaoDominio vigente para empresa+competencia

Esse é o juiz K6. Com `registro=True`, devolve o próprio registro vigente.

Existe uma ressalva expressa no código.

`app/folha/export.py:1119-1128`

> A entrega pode ter sido parcial. Preserva quem consta do TXT vigente

Para conferir se a pessoa saiu, consulta-se `ExportacaoDominio.conteudo` usando `partes_da_linha()`, pela empresa, competência e matrícula normalizada. A cópia do arquivo permite comprovar a presença dos eventos emitidos. `app/folha/export.py:224-256, 1119-1128`, `app/folha/models.py:116`.

Também existe o juiz K10, que considera o TXT vigente ou a marca de pagamento externo.

`app/folha/services/competencia_paga.py:23-65`

> TXT vigente (K6) ou marca externa ativa.

A importação efetiva, o pagamento efetivo e a presença no arquivo antigo sem conteúdo disponível estão [nao verificado].

## 3. HE pendente

### O que o código faz hoje

**O desligado não é retido por HE sem decisão no mensal**, inclusive quando H12 permite sua entrada na competência anterior.

`app/folha/export.py:1126-1134`

> `if linha['colab'] in aptos and linha['colab'] not in desligados`

A porta também exclui o desligado da coleta dessa pendência.

`app/folha/porta_export.py:537-548`

> `if not esta_desligado(c)`

Existe teste específico para o desligado com 27 minutos de HE pendente. O da competência anterior entra e o da competência da demissão sai por `rescisao_modulo_proprio`. `app/folha/tests/test_he_retem_so_o_colab.py:339-351`.

### O que a lei decide sobre dinheiro

`app/docs/LEIS.md:117`, L-097:

> nenhuma HE nasce sozinha.

> Autorizar e porta propria [...] e so ai os minutos passam a contar

> "Nao" tem o mesmo efeito do padrao e grava CIENCIA com trilha.

A mesma lei recebeu três emendas relevantes:

- A cauda após o marco de saída conta como trabalhado e noturno. A classificação em HE permanece sujeita à decisão.
- Feriado trabalhado com escala correta paga pelo ciclo.
- HE fora da janela, acima do limite e sem decisão retém somente a pessoa no mensal.

`app/docs/LEIS.md:117`.

**Respondido pela L-097:** HE de ponta sem autorização permanece fora da rubrica de HE.

**Ainda há decisão de produto:** o TXT de rescisão pode sair com as horas já decididas e o informativo da HE pendente, ou aguardar a decisão individual quando houver pendência relevante. A nova porta precisa dessa definição. `app/folha/export.py:1111-1154`, `app/docs/LEIS.md:117`.

Pagar a HE pendente automaticamente exigiria emenda da L-097.

## 4. Código Domínio

A função real é `codigo_dominio_e_numerico()`.

`app/colaboradores/services/cadastro.py:53-60`

```python
return codigo.isascii() and codigo.isdigit()
```

O chamador remove os espaços das extremidades. A função aceita um ou mais dígitos ASCII. O cadastro comporta até 20 caracteres, enquanto o layout reserva dez posições à matrícula. `app/colaboradores/models.py:311-315`, `app/folha/export.py:34-45`.

O desligado sem código recebe primeiro o motivo da rescisão.

`app/folha/export.py:985-1001`

```python
if sai_pela_rescisao(colab, _fim_cj):
    ...
    out.append(item); continue
if not item['codigo_dominio']:
    ...
if not codigo_dominio_e_numerico(item['codigo_dominio']):
    ...
```

Por isso o problema do código fica encoberto quando a pessoa sai por rescisão na classificação mensal.

A nova porta deverá conferir código ausente, código inválido pela função existente e validade da linha produzida pelo montador. `app/colaboradores/services/cadastro.py:53-60`, `app/folha/export.py:266-309`.

A quantidade hoje afetada está [nao verificado].

## 5. Onde guardar cada TXT gerado

O modelo atual é `ExportacaoDominio`.

`app/folha/models.py:105-138`

```python
empresa
mes
ano
gerado_em
gerado_por
nome_arquivo
hash_sha256
total_linhas
reexportacao
conteudo
invalidada_em
invalidada_motivo
substituida_por
```

A identidade da vigência é a tripla empresa, mês e ano. As versões são linhas distintas, e a vigente é determinada pela maior combinação de `gerado_em` e `pk`. `app/folha/models.py:150-169, 201-259`.

### Quem lê esse acervo

| Leitor | Efeito de uma rescisão inserida no acervo atual |
|---|---|
| Vigia do TXT | Compararia o recorte rescisório com o cálculo mensal. `app/folha/services/vigia_txt.py:200-251` |
| Diff e Haiku Export | Interpretariam a rescisão como outra versão mensal. `app/folha/haiku_export.py:60-139` |
| Regeneração e retificação | Poderiam selecionar a rescisão como registro vigente ou invalidá-la. `app/folha/management/commands/regerar_txt_dominio.py:72-128` |
| Tela Exportar | Apresentaria uma emissão rescisória como exportação da empresa. `app/folha/views.py:380-395, 549-585` |
| Histórico mensal | Misturaria finalidades de arquivo. `app/folha/services/exportacoes.py:6-25` |
| Juiz de entrega K6 | Passaria a considerar entregue a tripla da rescisão. `app/folha/export.py:670-708` |
| Juiz de pagamento K10 e marcos do fechamento | Poderia considerar a competência paga por sua emissão. `app/folha/services/competencia_paga.py:23-65`, `app/ponto/services/fechamento.py:1905-1943` |
| Guarda da célula e portas dependentes da entrega | Receberiam o marco alterado. `app/folha/export.py:711-742`, `app/ponto/portas/he.py:390-400` |

### Alternativas de armazenamento

Proposta de desenho para aprovação, com custo estrutural baseado no modelo atual. `app/folha/models.py:105-259`.

| Alternativa | Custo |
|---|---|
| Campo ou tipo novo no modelo atual | Migration, adaptação do escritor, separação obrigatória em todos os leitores de vigência, entrega, diff, histórico e guarda. Ainda exige representar mais de uma empresa e competência. |
| Tabela própria de emissão rescisória | Migration, escritor e leitores próprios. Registro do arquivo, conteúdo, hash, ator, data, estado e associação aos itens incluídos. Os leitores mensais atuais podem conservar seu contrato. |

A segunda alternativa tem menor interferência nas autoridades mensais identificadas. A decisão de desenho ainda depende do contrato aprovado. `app/folha/export.py:670-742`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`.

## 6. Várias empresas num arquivo

A linha de evento mensal já contém a identificação da empresa.

`app/folha/export.py:34-45`

```python
return f'10{mat}{comp}{rub}11{val}{cod}'
```

| Campo | Largura |
|---|---:|
| Registro `10` | 2 |
| Código Domínio da pessoa | 10 |
| Competência `YYYYMM` | 6 |
| Código da rubrica | 4 |
| Constante `11` | 2 |
| Valor | 9 |
| Código de integração da empresa | 10 |
| **Total** | **43** |

Fonte das posições e larguras: `app/folha/export.py:266-282`.

`codigo_no_sistema_dominio()` lê a integração ativa da empresa. `_rubricas_map()` resolve as rubricas específicas da empresa sobre as globais. `app/folha/export.py:23-32, 1156-1164`.

A montagem conjunta pode reutilizar o montador por empresa e competência, reunindo os blocos resultantes. Os registros `11` de falta precisam acompanhar imediatamente seu registro `10`, pois contêm somente data e constante. `app/folha/export.py:215-221, 826-859`.

O validador atual:

- Verifica comprimento, constante e campos numéricos.
- Confere a quantidade de registros `11` após a rubrica `8792`.
- Aceita estruturalmente linhas com códigos de empresas diferentes.
- No bloco `8792`, conta os filhos e avança, sem validar individualmente suas datas.

`app/folha/export.py:266-309`.

A aceitação real pelo módulo de rescisão do Domínio, a interpretação de competências distintas no mesmo arquivo, o tratamento da reimportação e o nome exigido para arquivos multiempresa estão [nao verificado].

Outro achado para o histórico futuro. O agregador atual usa somente matrícula e rubrica, podendo juntar pessoas de empresas distintas que tenham a mesma matrícula.

`app/folha/export.py:310-320`

> `d = out.setdefault(L[2:12], {})`

O diff rescisório precisará conservar a identidade da empresa e da competência.

## 7. A mesma pessoa em dois arquivos

Hoje, `ExportacaoDominio.registrar()` sempre cria uma versão e sinaliza se já existia exportação para aquela tripla. Isso controla versões do mensal. `app/folha/models.py:201-220`.

### Contrato de identidade proposto

A emissão rescisória deve identificar o episódio efetivo de desligamento, a pessoa, a empresa e a competência de cada conjunto de eventos, com registro imutável do código Domínio utilizado. Existe fundamentação para essa identidade no histórico de vínculo. `app/colaboradores/models.py:548-591`, `app/colaboradores/services/desligamento.py:260-266`.

| Caso | Guarda proposta |
|---|---|
| Gerar a mesma rescisão duas vezes | Consultar a emissão existente e oferecer o download da mesma cópia. |
| Mensal e rescisão | Conferir os eventos do mensal pela empresa, competência e código; considerar também versões anteriores que possam ter sido importadas. |
| Duas competências | Registrar a participação da pessoa em cada competência incluída no arquivo. |
| Readmissão e nova demissão | Identificar o novo episódio de desligamento. |
| Correção de rescisão já gerada | Emissão de correção com vínculo ao arquivo anterior, motivo e trilha. |

Essas guardas são propostas de contrato. A existência de uma marca rescisória equivalente hoje está [nao verificado]. O modelo mensal fornece o precedente de histórico, invalidação e cópia fiel. `app/folha/models.py:105-220`.

A readmissão exige atenção especial.

`app/colaboradores/services/desligamento.py:315-341`

```python
colaborador.situacao = 'ativo'
colaborador.data_demissao = None
```

O mesmo colaborador pode voltar a ficar ativo. O histórico registra tanto desligamentos efetivos quanto agendamentos, exigindo identificação do episódio correto. `app/colaboradores/services/desligamento.py:193-205, 260-266`.

A tela poderá mostrar **TXT gerado**, quando, por quem, competências incluídas e acesso à cópia. A indicação de importação ou pagamento dependerá de evidência própria, pois a tela mensal já pede que o operador confira se o arquivo anterior foi importado. `app/folha/views.py:287-319`.

## 8. O que o contrato emenda

### CRON15-E-RESCISAO-0512-0050, item 2

`app/docs/PROMPTS.md:3524`

> UI-RESCISAO lei Gerar TXT: SUBSTITUI no 0025 so os trechos do TXT -- DECIDIDO PELA LEI H12 + retrato_folha.py:44 + DINHEIRO item 3: v1 SEM TXT, drawer entrega Preview PDF e resumo das horas ate a data com saldo de banco na data; TXT de rescisao REGISTRADO como obra propria apos layout do contador. PROIBIDO porta nova de export, prorrogar de novo sem aval.

**Emenda:** o aval fornecido em x_1 dispensa a espera pelo layout do contador. A nova porta entra após a aprovação do contrato. O registro literal do novo aval na cópia está [nao verificado].

### DINHEIRO, item 3

`.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`

> 3. O TXT E FOTOGRAFIA, nao pagamento: UM arquivo VIGENTE por empresa/competencia, gerar de novo SUBSTITUI; nome CANONICO (empresa + mes + ano, sem versao/data/hash); versoes anteriores guardadas em silencio em `folha/models.py::ExportacaoDominio` (conteudo, hash, data, quem, substituida por), invalidadas so pela porta `invalidar` (nunca toca conteudo nem hash), NUNCA apagadas e NUNCA na UI -- consulta pelo HAIKU-EXPORT. Nenhuma trava nem aviso de tela por exportada/trancada/paga: correcao provada entra em qualquer competencia; importacao e pagamento sao do Dominio.

**Emenda:** estabelecer a identidade própria, histórico, nome e regras de emissão e correção dos TXT rescisórios, inclusive multiempresa.

### Nota da exportação

`app/folha/export.py:975-980`

> desligado com demissao na janela NAO trafega no TXT mensal — as verbas dele saem pelo modulo de RESCISAO do Dominio [...] Emitir aqui DUPLICA o acerto. Papel do ponto: espelho integro ate a data da demissao [...] ressalva informativa no export, nunca pendencia.

**Emenda:** autorizar o novo arquivo destinado ao módulo de rescisão, preservando o destino definido pela nota.

Também exige ajustar a descrição literal do retrato.

`app/folha/retrato_folha.py:43`

> Rescisao na janela: sai pelo modulo de rescisao do Dominio, nao pelo TXT.

### H12

`app/docs/PROMPTS.md:1860`

> demissao DEPOIS do fim da janela_competencia nao sai como rescisao_modulo_proprio.

**Emenda condicionada:** somente se Ronald decidir transportar a competência anterior pelo arquivo de rescisão e transferir dela a responsabilidade mensal. A H12 já determina a saída mensal da competência anterior. `app/folha/export.py:981-990`.

### LEI-DESLIGADO-NAO-TRAVA

`app/folha/export.py:1372-1374`

> colaborador desligado NAO retem a folha em NENHUM dia da competencia -- nem antes nem depois da saida. Dias sem batida antes da saida nao travam: aparecem como INFORMATIVO para o DP (rescisao), nunca como trava nem na lista do supervisor

**Emenda necessária:** declarar a condição de emissão da rescisão perante HE pendente. Os dias sem batida já têm destino definido pela lei.

### MARCA-QUATRO-RESCISAO

`app/docs/PROMPTS.md:3561`

> DECIDIDO PELA LEI rescisao_modulo_proprio + H12 (UI-RESCISAO-CONSTROI-0512-0025: verba e do Dominio, o Hasner entrega horas e fatos) -- v1 nao calcula avos de ferias, projecao do aviso nem reflexo de DSR/baixa do banco; registro de aviso trabalhado x indenizado vai para a v2 no BACKLOG.

**Respondido por MARCA-QUATRO-RESCISAO:** o Hasner entrega horas e fatos. As verbas rescisórias pertencem ao Domín

[truncado em 20000 de 38810 caracteres]

## 26/12 08:28 · sessao 2fc7d3efca52 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutante | onde: app/chamados/services/resolver.py:125

- Desempate pelo PK numérico, HE ao fim do dia e `ordem_pessoa` preservada (resolver.py:125,128).
- Teste com PKs 99999 e 100000 cobre tela, gaveta, próximo e HE (test_resolver.py:444). [nao verificado]
- Mutante: restaurar o desempate por `caso['chave']`. RED esperado na linha 449.
- Nenhuma outra ordenação pela chave textual encontrada (resolver.py:136,193,261).
- RED, mutante e suíte aguardam certificação do Code. [nao verificado] [nao verificado]

## 26/12 08:26 · sessao 4ad5ad01fa11 · - · - · origem=Ronald (tmux)

**Achado** — a apuração mensal não possui um corte global pela data da demissão. O fechamento normal limita a fatia pela vigência da escala, mas ainda recebe a janela inteira da competência, inclusive para batidas órfãs e faltas decididas. `app/ponto/services/fechamento.py:282`, `:875-892`, `:1007`, `:1050`, `:1182`.

- O desligamento encerra vínculos ativos e regenera células futuras elegíveis. A grade declara dias posteriores como `fora_vinculo`, enquanto o mensal pode preservar valores de fatos posteriores. `app/colaboradores/services/desligamento.py:230-232`, `app/colaboradores/services/vinculo.py:728-755`, `app/ponto/portas/celula.py:308-349`, `app/escala/services/leitor_celula.py:520-533`.
- Turnos que atravessam meia-noite pertencem ao dia de início da jornada, e sua saída posterior pode completar a jornada. `app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:2845-2851`.
- O cálculo de DSR pertence à apuração, mas o TXT mensal não possui evento de importação de DSR. O Domínio calcula o reflexo. `app/ponto/services/fechamento.py:1382`, `app/folha/export.py:466-474`.
- A UI de rescisão lê o intervalo de `DiaPago` até o último dia encerrado. Essa soma exclui o ajuste mensal de DSR e banco. `app/folha/services/rescisao.py:103-108`, `app/relatorios/cartao_pela_celula.py:326-346`, `app/ponto/services/dia_pago.py:836-844`.
- O desligado não é retido por HE, inclusive na competência anterior em que H12 permite o mensal. Há teste específico para essa condição. `app/folha/export.py:1111-1154`, `app/folha/tests/test_he_retem_so_o_colab.py:339-351`.
- A sonda sem motor só pode contar HE pendente presente no retrato gravado, consultando a decisão vigente. A lavra em lote filtra os ativos, embora a relavra individual possa incluir desligados. Ausência de linha não comprova ausência de pendência. `app/ponto/services/he_pendente_lavrado.py:125-158`, `:287-319`, `app/ponto/services/gestao_he.py:69-106`.
- A sombra pode chamar `fechamento_lido` e `montar_linhas_export` com objetos destacados, sem persistência. Essas portas apuram a competência inteira, e o montador consulta as faltas da janela inteira. O recorte rescisório integral ainda precisa de contrato na autoridade existente. `app/ponto/services/fechamento.py:654-684`, `:753-758`, `:2277-2285`, `app/folha/export.py:804-859`.

Os resultados quantitativos de produção e a paridade por rescisão permanecem [nao verificado].

## 26/12 08:25 · sessao c914abaa0480 · - · - · origem=Ronald (tmux)

### Regras a emendar

- **CRON15-E-RESCISAO-0512-0050**, `app/docs/PROMPTS.md:3524`: “v1 SEM TXT, drawer entrega Preview PDF e resumo das horas ate a data com saldo de banco na data; TXT de rescisao REGISTRADO como obra propria apos layout do contador. PROIBIDO porta nova de export”. O aval x_1 dispensa a espera pelo layout e condiciona a nova porta à aprovação do contrato.
- **DINHEIRO 3**, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`: “O TXT E FOTOGRAFIA, nao pagamento: UM arquivo VIGENTE por empresa/competencia, gerar de novo SUBSTITUI”. A mesma regra mantém versões anteriores, invalidação pela porta própria, preservação de conteúdo/hash e importação/pagamento sob responsabilidade do Domínio. O TXT rescisório exige exceção expressa à unidade de armazenamento vigente.
- **H12**, `app/docs/PROMPTS.md:1860`: “demissao DEPOIS do fim da janela_competencia nao sai como rescisao_modulo_proprio”. Preservar.
- **Retenção**, `app/folha/export.py:1372-1374`: “colaborador desligado NAO retem a folha em NENHUM dia da competencia -- nem antes nem depois da saida. Dias sem batida antes da saida nao travam: aparecem como INFORMATIVO para o DP (rescisao), nunca como trava nem na lista do supervisor”.
- **MARCA-QUATRO**, `app/docs/PROMPTS.md:3561`: “verba e do Dominio, o Hasner entrega horas e fatos” e “v1 nao calcula avos de ferias, projecao do aviso nem reflexo de DSR/baixa do banco”.
- **POUSA-E-RESPONDE**, `app/docs/PROMPTS.md:3527`: “drawer le saldo_banco_horas GRAVADO do ultimo FechamentoMensal fechado”, rotulado pelo fim da competência. “PROIBIDO calcular saldo ate a data e juiz novo.”
- **L-002**, `app/docs/LEIS.md:60`: “TESTEMUNHA LE, NAO RECALCULA: tela, PDF, TXT, badge e contador leem a MESMA autoridade; leitor com funcao propria de derivacao = vermelho”.
- **GRADE-E-O66**, `app/docs/PROMPTS.md:3551`: “Desligado COM batida depois da demissao e cadastro errado, nao codigo”. Encaminhamento ao DP para readmissão, sem barrar batida ou alterar vínculo/demissão por código.
- **TRES-RESPOSTAS**, `app/docs/PROMPTS.md:3552`: “dia da propria demissao sem batida nao trava (pagamento do dia e da rescisao); dia antes da admissao nao tem contrato, nao e exigivel”.
- **L-097**, `app/docs/LEIS.md:117`: HE de ponta depende de autorização, recusa constitui decisão, feriado devido pelo ciclo paga diretamente. A emenda de 17/12 retém somente o colaborador com HE acima do limite sem decisão. A nova emissão rescisória necessita decisão sobre esperar a autorização ou emitir as rubricas decididas e informar a pendência ao DP.

### UI rescisória e fontes

- `app/folha/services/rescisao.py:12-16` determina início pelo corte cadastrado da empresa e fim pela demissão. `:19-70` implementa busca, paginação de 20, lista de datas registradas e histórico dos PDFs. `app/colaboradores/services/desligamento.py:104-112` distingue efetivado, agendado e data registrada.
- `app/folha/views_rescisao.py:27-57` abre a gaveta e a posição com escopo de colaboradores visíveis. `app/templates/folha/_rescisao_posicao.html:8-100` mostra posição, horas, saldo, espelho diário, faltas decididas, ausências, informativos, férias e aviso.
- `app/folha/services/rescisao.py:103-108` chama `_coletar_dados_espelho`. `app/relatorios/pdf_espelho.py:176-240` chama `espelho_do_colab(periodo_exato=True, lavratura_parcial=True)`. A autoridade do espelho utiliza apuração para a evidência diária (`app/ponto/services/espelho.py:1304-1313`), mas o resumo passa por `folha_manda` (`:1373-1379`).
- `app/relatorios/cartao_pela_celula.py:326-380` lê `soma_do_periodo` para recorte parcial. Para competência completa, lê `fechamento_lido`, com fallback para lavratura. `app/ponto/services/dia_pago.py:836-865` soma exclusivamente linhas diárias no intervalo e exclui o ajuste mensal de DSR/banco, indivisível por dia.
- `app/folha/services/rescisao.py:73-88` lê saldo do último fechamento aprovado/exportado, ordenado por ano/mês, e rotula pelo fim da competência. A consulta não limita o saldo pela data de demissão.
- `app/folha/views_rescisao.py:90-102` emite Preview PDF mediante POST, recusando período terminado hoje ou no futuro (`app/relatorios/services.py:15-48`). `app/relatorios/services.py:101-115` registra PDF, período, origem e usuário, sem hash. `app/relatorios/models.py:31-63` guarda autor, data, conteúdo e filtros.
- Há risco demonstrável de fontes diferentes. `app/folha/tests/test_rescisao.py:667-705` testa 7,25 h trabalhadas e 1,50 h HE no drawer e no PDF rescisório, exclui valores posteriores e banco mensal, enquanto o PDF avulso do mesmo recorte resulta em 0 h. Divergência real em produção entre futuro TXT e UI [nao verificado]. O contrato precisa estabelecer fonte comum e verificar a paridade antes de construir.
- A ausência de fechamento e lavratura pode deixar valores de motor sob o rótulo “sem apuracao ainda”. A ausência de lavratura com fechamento limpa as rubricas e usa rótulo “sem lavratura”, conforme `app/relatorios/cartao_pela_celula.py:326-380`.

### HE e limitação relevante à sonda

`app/folha/tests/test_he_retem_so_o_colab.py:339-351` prova com foto de 27 minutos de HE anterior ao desligamento que o desligado cuja demissão é posterior à competência entra no mensal e aquele cuja demissão cai na janela segue `rescisao_modulo_proprio`. `app/folha/export.py:1111-1149` exclui explicitamente desligados da retenção por HE.

A leitura sem motor pode consultar `he_pendente_lavrado.ler` (`app/ponto/services/he_pendente_lavrado.py:313-319`), cruzando a decisão viva por `estado_por_dia` (`app/ponto/services/gestao_he.py:69-107`). A foto completa é apurada somente para ativos (`he_pendente_lavrado.py:155-159`). Uma linha individual pode sobreviver ou ser atualizada pela relavra (`:287-311`). Ausência do desligado na foto não significa ausência de HE. A sonda deve contar separadamente pendências comprovadas e pessoas sem foto disponível. A medida completa fica para a sombra, mediante `dias_na_janela` (`:76-89`), que utiliza o espelho existente e o motor.

## 26/12 08:25 · sessao 5319d3fa8c5f · - · - · origem=Ronald (tmux)

Itens 2, 4, 5, 6 e 7 conferidos e enviados ao agente principal, com trechos e referências.

Achados críticos:

- A entrega mensal é da empresa/competência e pode ser parcial. A presença da pessoa exige conferir o conteúdo do arquivo. `app/folha/export.py:670-708,1119-1128`.
- A montagem aceita fechamentos em memória, mas as faltas continuam consultadas pela competência inteira. `app/folha/export.py:804-859`.
- O layout comporta código da empresa por registro 10. O validador aceita empresas diferentes, enquanto os leitores de diff agregam apenas matrícula e rubrica. `app/folha/export.py:34-45,266-320`.
- Misturar rescisão no `ExportacaoDominio` atual pode substituir o mensal vigente, afetando os juízes de entrega, pagamento e fechamento da célula. `app/folha/models.py:105-259`, `app/folha/export.py:670-742`, `app/folha/services/competencia_paga.py:23-65`.
- A readmissão limpa a data de demissão da mesma pessoa. Existe registro histórico do episódio efetivo, que constitui candidato a lastro da chave de emissão. `app/colaboradores/services/desligamento.py:260-266,315-341`.

Aceitação pelo Domínio e dados efetivos de produção [nao verificado].

## 26/12 08:21 · sessao 42afbb6f2640 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: decisao do Ronald sobre os dois atalhos | onde: app/ponto/urls.py:32-36

## 1. A contagem procurou nas rotas certas?

**Sim.** As duas rotas são:

- `/ponto/fechamento/recalcular/` — `app/config/urls.py:29`, `app/ponto/urls.py:32`.
- `/ponto/fechamento/reavaliar-vazios/` — `app/config/urls.py:29`, `app/ponto/urls.py:36`.

Há outras formas de executar operações relacionadas.

| Porta | O que faz | Fonte |
|---|---|---|
| Recalcular no painel lateral | Link para a mesma rota, por GET. A view exige POST e redireciona o GET. | `app/templates/ponto/partials/painel_fechamento.html:116`, `app/ponto/views.py:1256` |
| Reabrir colaborador | Retira a aprovação individual e registra `reabrir_fech_colab`. | `app/ponto/views.py:1475-1484` |
| Reabrir período | Reabre os fechamentos aprovados da competência. | `app/ponto/services/fechamento.py:1816-1835` |
| Comando `recalcular_fechamento` | Recalcula por competência, empresa ou colaboradores selecionados, com `--apply`. | `app/ponto/management/commands/recalcular_fechamento.py:111-131` |
| Gerar TXT | Executa a apuração em memória antes de montar o arquivo. | `app/folha/views.py:204-212` |

### Quem recalcula automaticamente

- Batidas, alterações de células, decisões de HE, folgas e respostas validadas. `app/ponto/registro_batida.py:274-284`, `app/ponto/portas/celula.py:1621-1634`, `app/ponto/portas/he.py:249-250`, `app/chamados/services/validacao.py:637-638,864-865`.
- O cron `gerar_celulas`, às 05:50, recalcula os colaboradores tocados. `app/config/crons.py:467`, `app/ponto/portas/celula.py:1715-1716`.
- A fila `EventoCelula` também executa recálculos decorrentes de regeneração, com consumidor a cada minuto. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1744-1770`.

**Desde quando:** o aval de 27/09/2026 estabeleceu o recálculo por evento. O relato de 28/09 registra sua entrada em funcionamento. `app/ponto/services/fechamento.py:2295-2305`, `app/docs/RELATO-ARQUIVO.md:4801-4817`.

O botão continua oferecendo recálculo integral sob demanda. O caminho automático admite falhas e vetos de competências guardadas. `app/ponto/services/fechamento.py:2408-2425,1599-1627`. A atualização efetiva de todos os números em produção hoje permanece [nao verificado].

## 2. Contagem e limites das fontes

| Fonte | Recalcular | Reavaliar vazios |
|---|---:|---:|
| Acesso, 19 a 26/12/2026, até 08:18 | 0 chamadas | 0 chamadas |
| Auditoria, últimos 30 dias até 26/12 | Sem ação própria | 0 registros |
| Auditoria, 21/04 a 26/12/2026 | Sem ação própria | 1 registro, em 31/07 às 21:28, P1 |

Números dos anexos x_2 e x_3 fornecidos. Conferência direta dos registros de produção [nao verificado].

**Registro de acesso**

- Guarda sete dias rotacionados, mais o arquivo corrente. `app/core/management/commands/rotacionar_access_log.py:31-32,63-78`.
- Registra método, rota e resposta HTTP, incluindo chamadas recusadas que chegaram ao Gunicorn. O status HTTP sozinho não comprova que houve recálculo ou reabertura. `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/ponto/views.py:1420-1448`.
- Escapam os cliques cancelados antes do envio, os comandos e os recálculos internos. `app/templates/ponto/fechamento.html:91-109`, `app/config/crons.py:1239-1249`.
- A janela pega o corte padrão da competência, dia 20/12, mas termina na manhã do dia 26. O corte efetivo de cada empresa e a cobertura da semana real de processamento da folha estão [nao verificado]. `app/ponto/janelas.py:25-33,52-69`.
- O extrato informa três linhas fora do formato e somente uma abertura bem-sucedida da tela antiga. Anexo x_2 [nao verificado].

**Auditoria**

- Reavaliar vazios registra uma linha por lote com resultado. Uma tentativa recusada ou sem aprovados vazios retorna antes do registro. `app/ponto/views.py:1419-1456`.
- Uma falha na própria gravação da auditoria também pode deixar a operação sem registro. `app/core/auditoria.py:16-25`, `app/core/observ.py:94-110`.
- Recalcular chama diretamente o serviço e retorna o resultado, sem ação própria de auditoria. `app/ponto/views.py:1254-1281`.

### Outros rastros do Recalcular

| Rastro | O que permite contar |
|---|---|
| `ponto.log` | Recálculos por evento, falhas, avisos de exportadas e vetos. Cobertura parcial do serviço. `app/config/settings/saas.py:160-181`, `app/ponto/services/fechamento.py:769-775,2415-2425` |
| `FechamentoMensal.derivado_em` | Última apuração de cada pessoa e competência. O carimbo é sobrescrito a cada derivação. `app/ponto/models.py:459-469`, `app/ponto/services/fechamento.py:1452` |
| `DiaPago.evento_origem` | Registros lavrados pelo serviço comum. O rótulo abrange os diferentes chamadores. `app/ponto/models.py:381-385`, `app/ponto/services/fechamento.py:1506` |
| `EventoCelula` | Pedidos de recálculo da regeneração e respectivas baixas, inclusive vetos definitivos. Eventos processados têm retenção de sete dias. `app/escala/models.py:2022-2028`, `app/chamados/reconciliador.py:1543,1740,1764-1766` |
| `/app/logs/recalculo/` | Arquivos de antes/depois das execuções do comando. `app/ponto/management/commands/recalcular_fechamento.py:233-243` |

Nenhum desses rastros permite reconstruir com precisão o total histórico de cliques no botão. Seus números em produção estão [nao verificado].

## 3. Ações parecidas na auditoria

| Ação | Registros em 30 dias (x_3) | Origem no código |
|---|---:|---|
| `recalculo_barrado_guarda` | 82 | Veto do serviço compartilhado pelo botão, eventos, comandos e regenerações. Também pode vir de `DiaPago`. `app/ponto/services/fechamento.py:30-36,1599-1627`, `app/ponto/services/dia_pago.py:522-533` |
| `fechamento_recusado` | 1.514 | Recusas de encerramento de chamados, como dia ainda furado, pergunta viva ou conversa pendente. `app/chamados/models.py:449-484,760-783,858-865` |
| `fechamento_por_dedup` | 16 | Encerramento de chamado duplicado quando outra cobrança do mesmo dia permanece viva. `app/chamados/models.py:747-750,841-854` |

As três contagens são as fornecidas no x_3. A origem individual das 82 recusas de recálculo e sua distribuição por chamador estão [nao verificado].

## 4. Texto para o Ronald

De 19 a 26/12, até 08:18, tivemos zero chamadas aos dois botões no registro de acesso. (x_2, [nao verificado])  
Esse registro guarda sete dias mais o dia corrente e deixa de fora os recálculos automáticos. (`app/core/management/commands/rotacionar_access_log.py:31-32`, `app/config/crons.py:1239-1249`)  
Na auditoria, Reavaliar teve zero registros em 30 dias e um desde 21/04, em 31/07. (x_3, [nao verificado])  
A auditoria deixa de fora tentativas sem resultado e Recalcular não tem registro próprio. (`app/ponto/views.py:1280-1281,1445-1456`)  
Desde 28/09, o recálculo também acontece automaticamente conforme os fatos mudam. (`app/docs/RELATO-ARQUIVO.md:4816-4817`)  
O uso em outras semanas e a cobertura do fechamento efetivo de todas as empresas estão [nao verificado].  
**Você quer trazer os dois atalhos para a Folha nova, trazer apenas um ou manter ambos na tela antiga?**

## 26/12 08:20 · sessao 334e7fe84d5b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 26/12 08:17 · sessao 8e9bd17b4b87 · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: registrar o aval e preparar o dossie na vez | onde: app/docs/BACKLOG.md:3053

## DIVERGENCIA

**Nenhuma confirmada.** O aval preserva as autoridades existentes, mantém o rito de mão única e condiciona a construção da parte B a uma aprovação posterior. Os limites são compatíveis com `CLAUDE.md:14`, `CLAUDE.md:32` e `CLAUDE.md:163-178`.

## OBSERVACAO

### 1. A1 — Cada pessoa conta uma vez

O pedido é possível com a classificação atual.

- Cada linha tem um único tipo principal. A tabela `MOTIVOS_DA_GESTAO` distribui os tipos entre seis motivos exclusivos. `app/folha/retrato_folha.py:542-549`, `app/folha/retrato_folha.py:1034-1044`.
- O número da pílula sai de `recortar`. A própria ajuda explica que uma pessoa com vários motivos conta pelo de maior precedência no retrato. `app/folha/retrato_folha.py:1042-1044`, `app/folha/retrato_folha.py:1077-1082`.
- Já existe teste que exige a soma dos motivos igual a Falta resolver e o número de pessoas igual ao da pílula clicada. `app/folha/tests/test_gestao_folha.py:125-144`.

A paginação deve preservar essa unidade. A quantidade total corresponde ao motivo inteiro, conforme a L1. `app/docs/LEIS-UI.md:12-15`.

### 2. A1 — Fonte gravada e carregamento

O retrato guarda motivo, datas, dias, fio do responsável, tipo e saldo. Os detalhes diários também são lidos do retrato. `app/folha/retrato_folha.py:103-123`, `app/folha/retrato_folha.py:1439-1460`.

Há duas particularidades da leitura atual:

- O responsável **Hoje** depende da comparação das datas gravadas com o dia recebido pela view. `app/folha/retrato_folha.py:511-540`.
- Com período selecionado, o leitor conta as datas gravadas dentro da janela e ajusta o saldo pelo derivador existente. `app/folha/retrato_folha.py:1516-1565`.

Essas duas operações devem ser preservadas.

Hoje a view carrega todos os retratos do recorte e projeta todas as pessoas visíveis. A1 precisa adiar a projeção das linhas e dos detalhes para a abertura paginada do motivo. `app/folha/views_retrato.py:200-237`, `app/folha/views_gestao.py:55-71`.

O PDF deve continuar lendo o recorte completo pela mesma autoridade, independentemente da página aberta. `app/folha/views_retrato.py:418-429`, `app/docs/LEIS-UI.md:12-15`.

### 3. A2 — Escala, Raio-X e Saldo

Os três já têm fontes utilizáveis.

- **Escala:** `_cadastro` fornece `_escala`, que a tela do retrato já apresenta. `app/folha/views_retrato.py:106-122`, `app/folha/views_retrato.py:330`.
- **Raio-X:** a porta adequada é `folha:retrato_raiox`, que lê `_recorte_da_barra`, agrupa por tipo e usa a mesma gaveta. Existe também o Raio-X da exportação, com finalidade diferente. `app/folha/urls.py:30-39`, `app/folha/views_retrato.py:517-565`.
- **Saldo:** existem as faixas 1 dia, 2 a 5, 6 ou mais e Cadastro. A última é necessária para incluir pessoas cujo motivo não tem forma de dia. `app/folha/retrato_folha.py:312-313`, `app/docs/CORTES.md:574`.

O corte O256-RAIO-X-DO-RETRATO e o corte do Saldo continuam atendidos mediante reutilização. `app/docs/CORTES.md:574`, `app/docs/CORTES.md:583`.

### 4. A2 — Horas gravadas e limite de `ponto/`

O `FechamentoMensal` possui os campos pedidos:

| Dado | Fonte |
|---|---|
| Horas trabalhadas | `app/ponto/models.py:417` |
| Horas noturnas | `app/ponto/models.py:418` |
| Horas extras e suas rubricas | `app/ponto/models.py:419-424` |
| Semanas de DSR e horas de reflexo | `app/ponto/models.py:470-472` |

A leitura por pessoa pode acontecer em `folha/` ao abrir a linha. A ausência de fechamento deve ser distinguida de horas gravadas iguais a zero. `app/ponto/models.py:403-424`, `CLAUDE.md:14-16`.

**A parte A altera código Python em `folha/`, além dos templates.** A paginação, o contexto dos quadros, o PDF e o retorno da exportação passam pelas views desse aplicativo. `app/folha/views_gestao.py:55-71`, `app/folha/views_retrato.py:375-505`, `app/folha/views.py:128-319`.

Nenhum dos pedidos identificados exige alterar `ponto/`. O menu Fechamento já aponta para o retrato em `folha/`, com acesso à tela anterior por atalho. `app/templates/base.html:153`, `app/templates/folha/_retrato_barra.html:93`.

### 5. A2 — Gerar TXT na gaveta

É possível reutilizar as portas atuais.

| Operação | Porta existente |
|---|---|
| Prévia de elegíveis e retidos | `app/folha/views.py:340-474` |
| Estado da porta | `app/folha/views.py:322-336` |
| Geração por POST | `app/folha/views.py:128-319` |
| Montagem das linhas | `app/folha/export.py:804-859` |

O atalho atual exige empresa selecionada e `editar_folha`. A tela Folha exige também `ver_folha` e `ver_saude_sistema`. Essas permissões devem ser preservadas na gaveta. `app/folha/views_gestao.py:21-24`, `app/folha/views_gestao.py:40-49`.

**Retorno atual:**

- **Gerado:** resposta de download com `Content-Disposition: attachment`, registro da exportação, auditoria e cookies de aviso. `app/folha/views.py:286-319`.
- **Recusado:** normalmente retorna à página Exportar, com empresa e competência. `app/folha/views.py:141-154`.
- **Recusa especial por HE:** devolve uma página HTML com os casos e o link de volta à exportação. `app/folha/views.py:263-275`.
- O envelope comum trata redirecionamento HTTP e HTMX. `app/core/respostas.py:173-193`.

A construção precisa contemplar também a recusa especial por HE para cumprir o retorno à Folha.

### 6. A2 — As três afirmações sobre o código

| Afirmação do aval | Conferência |
|---|---|
| Gerar TXT aprova quem entra sem turno aberto | **Confere com ressalva.** Também permanece a trava `sem_ancora_12x36`. `conta_vazia` não impede o carimbo. A aprovação alcança fechamentos gravados em aberto. `app/folha/export.py:875`, `app/folha/export.py:949-955`, `app/folha/views.py:213-247`. |
| Os botões de fechar e reabrir estão escondidos | **Confere.** O bloco começa com `display:none` e contém ambos os formulários. `app/templates/ponto/fechamento.html:167`, `app/templates/ponto/fechamento.html:222-249`. |
| A rescisão sai antes de o código Domínio ser olhado | **Confere.** A exclusão por rescisão precede as verificações de código ausente e inválido. `app/folha/export.py:985-1001`. |

O corte LEITURA-LITERAL-DO-CARIMBO, de 12/10, confirma que turno aberto continua impedindo a aprovação. `app/docs/CORTES.md:575`.

### 7. A2 — Recalcular, Reavaliar vazios e Quem cobrar

- **Recalcular:** a view chama o serviço real sem registrar uma ação própria na auditoria. `app/ponto/views.py:1254-1281`.
- **Reavaliar vazios:** só registra a ação de auditoria quando encontra fechamentos aprovados vazios e os reabre. Uma tentativa sem resultado retorna antes desse registro. `app/ponto/views.py:1440-1456`.
- **Access log:** a retenção configurada é de sete dias. A contagem deve distinguir chamadas HTTP de reaberturas efetivamente realizadas. `app/core/management/commands/rotacionar_access_log.py:31-32`, `app/ponto/views.py:1445-1456`.
- **Quem cobrar:** o corte CENTRAL-DE-ACAO-MAPA-DA-TROCA manda levar as ações de cobrança para a Resolver. A tela anterior ainda contém o atalho para a auditoria de espelhos, que pode permanecer conforme o aval. `app/docs/CORTES.md:2015`, `app/templates/ponto/fechamento.html:90`.

A retirada definitiva dos controles do Fechamento pode aguardar a etapa 3, conforme a separação de etapas registrada em `app/docs/BACKLOG.md:3053`.

### 8. Parte B — Emendas necessárias no contrato

A dispensa expressa da ENTRADA-DE-OBRA item (2) vale para B. Os demais itens continuam aplicáveis. `CLAUDE.md:259-281`.

| Regra viva | O que o contrato precisa estabelecer |
|---|---|
| CRON15-E-RESCISAO-0512-0050: “v1 SEM TXT” e “PROIBIDO porta nova de export”. `app/docs/PROMPTS.md:3524` | A exigência de confirmação do layout pelo contador fica dispensada. A autorização da nova porta depende da aprovação do contrato. |
| DINHEIRO item 3: “UM arquivo VIGENTE por empresa/competencia, gerar de novo SUBSTITUI”. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50` | Delimitar a exceção para arquivos de rescisão, inclusive de várias empresas, com armazenamento, trilha e controle de duplicidade próprios. |
| Nota de 31/07: “desligado com demissao na janela NAO trafega no TXT mensal” e “Emitir aqui DUPLICA o acerto”. `app/folha/export.py:975-980` | Autorizar expressamente o arquivo destinado ao módulo de rescisão. Preservar a exclusão do mensal. |
| H12: “Demissao DEPOIS do fim da janela nao e rescisao DESTA competencia”. `app/folha/export.py:54-60`, `app/docs/PROMPTS.md:1860` | Preservar H12. Definir como tratar competências anteriores ainda não pagas sem duplicar eventos que já integraram o mensal. |
| LEI-DESLIGADO-NAO-TRAVA: “desligado nao retem a folha em nenhum dia; dias sem batida = INFORMATIVO ao DP”. `app/docs/BACKLOG.md:747` | Definir se HE pendente impede o novo arquivo de rescisão. A regra vigente resolve a retenção da folha e os dias sem decisão, mas não explicita essa condição para a nova emissão. |
| MARCA-QUATRO-RESCISAO: “v1 nao calcula avos de ferias, projecao do aviso nem reflexo de DSR/baixa do banco”. `app/docs/PROMPTS.md:3561` | Preservar a entrega de horas e fatos ao Domínio. Qualquer cálculo rescisório adicional exige emenda expressa. |
| POUSA-E-RESPONDE, item (3): “PROIBIDO calcular saldo ate a data e juiz novo”. `app/docs/PROMPTS.md:3527` | Caso o novo TXT pretenda levar saldo bancário calculado na data do desligamento, será necessária outra emenda. |

Há base técnica para a montagem: o layout contém código da pessoa, competência, rubrica, valor e código da empresa. O montador mensal, porém, recebe uma empresa por chamada e resolve suas rubricas e integração. `app/folha/export.py:23-45`, `app/folha/export.py:826-859`.

O validador atual confere a estrutura das linhas e os blocos de faltas. A prevenção de dupla emissão exige contrato próprio. `app/folha/export.py:266-309`.

### 9. QUEM E COMO, TETO, Proibido e Pronto

O rito normal do Codex, RED, verificador, suite inteira, mutantes e opus final corresponde à mão única. O corte CODEX-VOLTOU encerrou as dispensas anteriores para voltas novas. `CLAUDE.md:163-178`, `app/docs/CORTES.md:2059`.

Antes da construção:

- Continua devido o dossiê técnico de mão única, com censo, contrato de entrada, matriz RED e arquivos em comum. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.
- A dispensa do LACO no teto está expressa no próprio aval. As obrigações de suite e B3 continuam vigentes. `CLAUDE.md:230-235`, `.claude/skills/paradas-e-avais/SKILL.md:20-31`.
- O carregamento lento deve usar o feedback obrigatório da casa. `app/docs/LEIS-UI.md:56-66`.
- O smoke humano posterior é compatível com alterações locais de templates e views. Caso a implementação toque `static/js/`, service worker ou template base, a regra de smoke humano nas duas cascas passa a ser portão. `.claude/skills/front-ui/SKILL.md:15-17`.
- O ajuste de 500 px também integra o aceite, além das larguras 1920 e 1366. `app/docs/BACKLOG.md:3054`.

### 10. ORDEM

O marcador vigente da cópia é ORDEM-VIVA-1912-1012. As precedências estruturais continuam valendo. `app/docs/BACKLOG.md:8-10`, `app/docs/BACKLOG.md:2042`.

Pelos anexos x_1, x_4 e x_5, a precedência adicional da Folha fica:

1. PERGUNTA-CHEGOU-E-VIU.
2. CENTRAL-DE-ACAO-GAVETA.
3. CENTRAL-DE-ACAO-LISTA.
4. Fatia 1 da velocidade.
5. Fatia 1 do Haiku.
6. FOLHA-GESTAO-ETAPA-2.

Os registros anteriores confirmam as dependências da Lista e do Haiku. `app/docs/CORTES.md:2089`, `app/docs/BACKLOG.md:3049`, `app/docs/BACKLOG.md:3059`.

Uma predecessora encerrada sem pouso deixa de segurar a etapa pela exceção expressa do aval. Isso não altera as dependências efetivas de código nem a prioridade estrutural. A leitura antecipada cabe em vaga ociosa. `.claude/skills/fila-e-dossie/SKILL.md:16-29`, `.claude/skills/fila-e-dossie/SKILL.md:35`.

## NAO VERIFICADO

- Registro literal do aval FOLHA-GESTAO-ETAPA-2-2612-0815 e do QUATRO-RESPOSTAS-2612-0620 na cópia. Foram considerados os anexos fornecidos. [nao verificado]
- Os 581 colaboradores, impacto em produção e tempos de abertura atuais e futuros. [nao verificado]
- Quantidade de usos de Recalcular e Reavaliar vazios, cobertura efetiva de 30 dias da auditoria e quantidade de desligados sem código Domínio válido. [nao verificado]
- Se a lavratura mensal de todos os desligados termina exatamente na demissão. O fechamento recebe a janela da competência, enquanto a posição de rescisão já utiliza o período até a demissão. `app/ponto/services/fechamento.py:875-892`, `app/folha/services/rescisao.py:103-108`. A paridade dos valores depende da medida solicitada em B. [nao verificado]
- Aceitação pelo Domínio de arquivos de rescisão envolvendo múltiplas empresas e o estado atual dos pousos das predecessoras. [nao verificado]

## 26/12 08:13 · sessao 05db9af4ad18 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code verificar RED e mutantes | onde: app/core/tests/navegador_com_portas.py:89
E-1 — Busca pela fonte com manifesto invertido e retorno 404 para arquivo ausente ou caminho inválido.
Guarda explícita em navegador_com_portas.py:97. Implementação interna do Django [nao verificado].
E-2/E-3 — Laço simples, falhas identificadas pela casca e pedidos resumidos em texto. test_smoke_resolver_portas.py:92-124.
E-5/E-6 — Geometria por seletor e 503 somente após POST. test_smoke_resolver.py:63-65 e 158-159.
Outros dois percursos GPS injetam MAPA (test_smoke_resolver_portas.py:319 e 356). Diferenças dos demais JavaScript publicados [nao verificado]. [nao verificado]
Mutantes propostos — restaurar STATIC_ROOT, subTest, mensagens com Pedido, seleção posicional e 503 antes do POST.
Os três arquivos passaram na análise sintática. Suíte e mutantes [nao verificado]. [nao verificado]

## 26/12 08:08 · sessao ade8b170bc9b · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: seguir a volta 1 da GAVETA e preparar a prova do item (3) | onde: app/docs/CORTES.md:2059

## DIVERGENCIA

Nenhuma contradição comprovada com regra vigente que o aval não dispense. Os quatro itens podem seguir, cada qual nos limites autorizados. (`CLAUDE.md:31`, `CLAUDE.md:212-215`; `x_1_aval.txt:2-11`).

## OBSERVACAO

**O1 — Item (1): GPS ausente.** A decisão confirma o comportamento da cópia.

- `gps_ausente` pertence aos módulos de auditoria e recebe verbo `None`. A Resolver seleciona somente chamados com verbo. (`app/chamados/catalogo/natureza.py:18-23`, `:57-75`; `app/chamados/services/resolver.py:35-38`).
- O detalhe oferece autorização com e sem advertência. A recusa é reservada ao GPS fora do geofence. (`app/templates/chamados/detalhe_local.html:255-268`).
- Há um corte adicional que merece atualização no registro. O CENTRAL-DE-ACAO-LISTA-5000-2612-0110, item (2), previa a frase sobre batida sem localização na lista. A decisão mais recente de deixá-la fora esclarece também esse trecho. (`app/docs/CORTES.md:2120`; `x_1_aval.txt:2`).

**O2 — Item (1): L-111.** A expressão *“fica, por este aval, se nao custar volta”* constitui autorização literal e restrita ao código já escrito para esse caso. (`x_1_aval.txt:2`; `CLAUDE.md:212-215`).

A L-111 continua exigindo a remoção de funções órfãs, seus testes e pendentes no mesmo commit. Se a intenção for conservar especificamente uma função comprovadamente sem chamador de produção, convém explicitar a dispensa da L-111. O esmeril da volta deve identificar essa situação. (`app/docs/LEIS.md:139`; `CLAUDE.md:172`; `.claude/skills/cura-e-selos/SKILL.md:23-25`).

A existência desse órfão na cópia da gaveta é [nao verificado].

**O3 — Item (2): encerramento da construção antes do TXT.** Cabe nas regras da ENTRADA-DE-OBRA e da L-099. Lista ao DP, aproveitamento de porta existente e registro de casos na bateria V3 são saídas expressamente previstas. (`CLAUDE.md:260-283`; `app/docs/LEIS.md:124`).

O registro dos 28 dias da pausa e dos 21 dias da leitura das horas cabe na L-110. A construção da bateria fica para o momento autorizado. (`CLAUDE.md:39-57`; `x_1_aval.txt:3`).

**O4 — Item (3): autorização e porta Vincular escala.** Cabe na PARADA 2. O aval reserva a gravação em produção ao Ronald ou ao admin. Existe precedente expresso desse mesmo procedimento no COMPLEMENTO-1-CORTES-F2-F9-1611. (`CLAUDE.md:193-196`; `app/docs/CORTES.md:751`).

A porta existente percorre estes sítios.

| Sítio | Responsabilidade |
|---|---|
| `app/templates/colaboradores/partials/painel_vinculo.html:151-188` | Formulário POST com template, início e âncora. |
| `app/colaboradores/urls.py:13` | Rota `vincular/escala/`. |
| `app/colaboradores/views.py:485-535` | Permissão `editar_escalas`, juiz e executor. |
| `app/colaboradores/services/vinculo.py:90-176` | Validação e julgamento da operação. |
| `app/colaboradores/services/vinculo.py:241-330` | Fechamento das vigências anteriores, absorção das posteriores, criação ou atualização do vínculo. |
| `app/colaboradores/services/vinculo.py:339-409` | Regeneração das células, reconciliação, histórico e auditoria. |

**O5 — Item (3): condições da prova na sombra.**

O smoke deve passar pela porta HTTP real, em banco lateral `juliani_ref_*` dentro do `sombra_db`, com `atomic()` e exceção para desfazer a transação, contagem antes/depois e inicialmente um único caso. São condições cumulativas. (`CLAUDE.md:158-159`; `app/docs/LEIS.md:106`).

A prova da col990 precisa mostrar:

- **Célula-dia:** correção efetiva do cadastro errado, preservação das células editadas e denúncia da regeneração em `dna_anterior`, `regenerada_em` e `regeneracoes`. (`CLAUDE.md:130-136`; `app/ponto/portas/celula.py:148-162`, `:371-379`).
- **Dia vizinho:** previsto, DNA, vigências, atribuição das batidas, veredito e minutos antes/depois. Salvar uma escala a partir de D reescreve a linha do tempo de D em diante e absorve vigências posteriores. Esse é um risco concreto para a proposta de dois salvamentos consecutivos. (`app/docs/BACKLOG.md:1295`; `app/colaboradores/services/vinculo.py:278-287`, `:355-374`).
- **Dinheiro:** pausa, trabalhado, noturno e HE pela regra aplicada ao cadastro e às batidas. (`CLAUDE.md:39-45`; `app/docs/LEIS.md:80`, `:117-119`).
- **TXT:** classificação antes/depois pelo juiz existente, incluindo motivo de eventual retenção e HE pendente. (`app/folha/export.py:881-898`, `:1111-1153`).

O próprio aval determina parar se qualquer dessas condições falhar. Portanto, o risco da porta é objeto do ensaio autorizado, sem constituir divergência do aval. (`x_1_aval.txt:4`).

**O6 — Item (4): contrato conjunto depois do TXT.** Compatível.

O BACKLOG confirma o encerramento da NOTURNO-NAO-APURADO em 21/12 pela opção (b). O ENTRADA-IGUAL-SAIDA-V2 permanece como referência para o alcance da regra. (`app/docs/BACKLOG.md:2161`; `app/docs/CORTES.md:865`).

O contrato deve herdar literalmente:

- Turnos que cruzam a meia-noite, nos regimes 12x36 e Comercial, excluído o Partido.
- Entrada antecipada computada no trabalhado e no noturno, com a pontualidade preservada.
- Uma regra para as duas pontas e aplicação da HE conforme sua janela. (`app/docs/CORTES.md:865`).

A assimetria permanece na cópia. A entrada devolve `marco, fora`, enquanto a saída possui o ramo que preserva a batida no turno que cruza. (`app/ponto/motor_calculo_v2.py:1969`, `:2015-2019`).

A submissão do contrato ao Ronald antes de construir atende à zona inviolável. A futura construção exige aval explícito para o motor e teto escrito. (`CLAUDE.md:123`, `:193-196`, `:277-281`).

**O7 — ORDEM, Proibido e Pronto.** Compatíveis.

- A prova do item (3) entra depois da medida da PILHA, respeitando a prioridade absoluta do ensaio de pouso e a possibilidade de informar a prova pendente no prazo. (`app/docs/CORTES.md:2062-2063`; `x_1_aval.txt:5,8`).
- O rito da GAVETA permanece com verificador Codex e leitura final opus, conforme a emenda do CODEX-VOLTOU. (`app/docs/CORTES.md:2059`).
- Permanecem os portões do aval original da GAVETA, incluindo RED, permissões, suite inteira e bateria. (`app/docs/CORTES.md:2050-2051`).
- As proibições de mudar o motor, gravar em produção, incluir registros sem verbo e alterar a Central são coerentes com as regras citadas. (`CLAUDE.md:123`, `:158`, `:193-196`; `app/docs/CORTES.md:2022`; `x_1_aval.txt:9`).

**O8 — IMPACTO e conferência dos dias.**

| Número do aval | Conferência |
|---|---|
| 17 colabs, 1.573 min | Confere por arredondamento: 1.585 − 12,4 = 1.572,6 min pagos a mais. (`x_5_resultado.md:35`) |
| Comp. 09 a 01/2027 | Confere. (`x_5_resultado.md:7-33`) |
| Comp. 12, 7 colabs, 540 min | Confere: nove dias de 60 min pagos indevidamente. (`x_5_resultado.md:24-32`) |
| Cinco dias candidatos à tela | Conferem pessoas, datas e pausa devida zero. São 300 min em três pessoas. (`x_5_resultado.md:24-32`) |
| Quatro dias restantes | Conferem pessoas, datas e pausa devida zero. São 240 min em quatro pessoas. (`x_5_resultado.md:25-31`) |
| Col788, 19/12 | Confere: 12min27s devidos, aproximadamente 12,4 min, contra zero pago. (`x_5_resultado.md:36`) |

Os 1.573 min representam o excesso dos 27 dias. O caso contrário da col788 deve permanecer discriminado, como faz o aval. (`x_5_resultado.md:35-36`).

A leitura das horas contém efetivamente 21 dias, dos quais cinco somente A certa. São col502 em 01/12 e col923 em 16, 17, 18 e 19/12. O col502 apresenta perda da segunda perna da jornada, causa distinta do recorte da entrada noturna. (`x_6_leitura_das_horas.md:28-33`, `:45-50`).

## NAO VERIFICADO

- A classificação dos cinco dias como cadastro incorreto. Os anexos não demonstram os marcos cadastrados e as duas pontas afastadas mais de três horas, exigidos pela L-084. (`app/docs/LEIS.md:118`). [nao verificado].
- A atribuição causal dos cinco dias piorados à cura isolada da pausa. O placar de cinco dias confere, mas a identificação integral dos candidatos A/B permanece ausente. [nao verificado].
- A eficácia dos dois salvamentos da escala, a preservação dos dias vizinhos e a elegibilidade posterior no TXT. [nao verificado].
- O valor integral do noturno nos casos, dependente do cadastro contratual e sindical. [nao verificado].
- Os avais de 26/12 posteriores ao CENTRAL-DE-ACAO-LISTA-5000-2612-0110 ainda não constam no CORTES desta cópia, cujo registro termina em `app/docs/CORTES.md:2138`. Foram considerados pelos anexos fornecidos. Sua incorporação ao registro oficial é [nao verificado].

**Destino:** a GAVETA segue. O item (3) segue para a prova condicionada na sombra. O item (4) aguarda a confirmação da entrega do TXT e a posterior autorização do Ronald. (`x_1_aval.txt:2-6`).

## 26/12 08:07 · sessao 90269ca73d82 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: provar col990 na sombra, com atenção à regeneração dos dias vizinhos | onde: app/ponto/portas/celula.py:371

**A troca por um dia não é isolada.** Mesmo retomando o template anterior, as células geradas posteriores podem receber outro DNA e outro vínculo gerador. `app/ponto/portas/celula.py:371-386`

### 1. A porta

- Tela `/colaboradores/vincular/`. View `vincular_escala`, POST em `/colaboradores/<cid>/vincular/escala/`. Exige login e permissão `editar_escalas`. `app/colaboradores/urls.py:9-13`, `app/colaboradores/views.py:484-500`.
- Campos `template_id`, `data_inicio`, `data_ancora`, `modo` e `confirm_txt`. A tela usa `modo=direto`. A confirmação é produzida pelo botão Salvar, sem exigência de carta ou motivo digitado. Aceita início retroativo até o começo do período anterior. Exige posto, colaborador não desligado e âncora para vínculo cíclico novo. Não recebe data de fim. `app/colaboradores/services/vinculo.py:64-177`, `app/templates/colaboradores/partials/_salvar_vinculo.html:2-7`.
- A tranca não impede a alteração cadastral, mas TXT entregue ou holerite publicado protegem as células da regeneração. `app/colaboradores/services/vinculo.py:64-80`, `app/folha/export.py:711-744`.

### 2. O que ela grava

São dois atos, supondo uma vigência anterior contínua e sem vínculos já cadastrados nessas datas.

| Ato | Resultado |
|---|---|
| Vincular em 11/12 | Encerra vínculo antigo em 10/12 e abre o novo em 11/12. |
| Vincular novamente em 12/12 | Encerra o vínculo de 11/12 e abre outro com o template original. |

`app/colaboradores/services/vinculo.py:241-330`

O ato também absorve vigências posteriores. O vínculo novo recebe calendário padrão do template, quando existente, e não herda automaticamente o calendário particular anterior. Folgas manuais podem ser reparentadas. `app/colaboradores/services/vinculo.py:180-195,278-330`, `app/escala/folgas.py:699-769`.

**Atenção ao 12x36:** a opção de data declarada na tela iguala início da vigência e âncora. Se 12/12 era folga, essa escolha pode inverter a fase. A fase efetiva de col990 é [nao verificado]. `app/colaboradores/views_fase.py:82-95`, `app/escala/models.py:1439-1445`.

### 3. A célula-dia

A view chama explicitamente `regenerar_celulas_vinculo`, desde o início informado até hoje, e alcança também células futuras já geradas. `app/colaboradores/services/vinculo.py:347-367`.

| Dia | Efeito esperado em célula gerada |
|---|---|
| 10/12 | Fora do alcance direto da regeneração retroativa. |
| 11/12 | DNA e vínculo gerador passam a descrever a escala nova. |
| 12/12 em diante | Primeiro recebem a escala nova, depois a anterior por outro vínculo. |

O DNA contém `vinculo_id`. A regeneração mantém `origem='gerada'`, grava `dna_anterior`, `regenerada_em` e incrementa `regeneracoes`. Células editadas manualmente são preservadas por esse ramo. `app/ponto/management/commands/gerar_celulas.py:104-113`, `app/ponto/portas/celula.py:363-386`.

O cron `gerar_celulas_periodo` segue outro caminho e preserva DNA passado já preenchido. `app/ponto/portas/celula.py:1638-1717`.

A neutralidade financeira dos vizinhos de col990 é [nao verificado].

### 4. O recálculo

- O vínculo dispara sinais de vigência, âncora, folgas, invalidação do previsto e recomposição de turnos materializados. `app/escala/signals.py:35-208`, `app/ponto/signals.py:65-86`.
- A regeneração rejulga células, agenda recálculo mensal, reconcilia chamados, revê cobranças e reapura `FuroDiario`. Há efeitos em `on_commit` e pedidos duráveis em `EventoCelula`. `app/ponto/portas/celula.py:430-445,506-656`, `app/colaboradores/services/pos_vinculo.py:56-111`.
- O modo direto dispensa chamado de aceite. Podem nascer perguntas de marcos faltantes e chamados de batida ausente, conforme o novo veredito. A tela Minha Escala mostra o vínculo ativo e a previsão dos próximos dias. `app/colaboradores/services/vinculo.py:411-467`, `app/chamados/services/fabrica_da_celula.py:110-157,180-222`, `app/escala/views.py:27-86`.
- A decisão humana de HE permanece vigente, embora os minutos apurados possam mudar. `app/ponto/models.py:1330-1337`, `app/ponto/portas/he.py:515-538`.

Chamados, perguntas e avisos efetivamente produzidos para 10, 11 e 12/12 são [nao verificado].

### 5. O TXT

O juiz é `folha.export.classificar_export`, que consulta `motivos_retencao_celula` para a pendência do espelho. Retém, entre outras hipóteses, por célula ausente, veredito acusador, cadastro sem horas e HE sem decisão quando a respectiva trava está ativa. `app/folha/export.py:881-885,1030-1153,1418-1495`.

Troca de escala no meio da competência e `regenerada_em` não são predicados diretos de retenção. O novo julgamento pode, entretanto, produzir uma causa que retenha. O resultado para col990 é [nao verificado]. `app/folha/export.py:1098-1153,1456-1486`.

### 6. O turno

Sim, desde que a célula seja regenerada como dia de trabalho contínuo. O DNA alimenta `turnos_do_colab`, `parear_turnos` e o motor, inclusive na fronteira entre vigências. `app/ponto/turnos.py:1927-1966`, `app/ponto/motor_calculo_v2.py:509-563`, `app/ponto/services/fechamento.py:344-424`.

Para a geometria pretendida:

- As pontas `hi/hf` devem descrever a entrada e saída reais.
- As duas batidas internas devem casar com `hii/hfi`, dentro do raio de 90 minutos e mais próximas dos marcos da pausa que das bordas da jornada.
- A saída final precisa fechar o turno dentro do envelope admitido.

`app/ponto/turnos.py:1217-1239,1356-1383,1437-1487`

Com mínimo de 60 minutos, pausa efetiva de 60,4 minutos dentro da base apurada e turno fechado, a indenização deve zerar. A tolerância financeira é de 10 minutos, distinta do raio de pareamento. `app/ponto/motor_calculo_v2.py:69,2129-2155,3196-3239,3663-3696`.

O trabalhado, noturno e HE corretos de col990 dependem dos horários completos e da régua aplicável, ausentes no anexo [nao verificado].

### 7. Outra porta mais curta

Não encontrei tela que permita alterar arbitrariamente os quatro marcos normativos de uma única célula [nao verificado].

As portas existentes têm outros efeitos.

- **Editar dia da agenda** grava `AgendaDia` e `AgendaBloco`, de natureza informativa. `app/colaboradores/views.py:2544-2587`, `app/escala/models.py:1557-1569`.
- **Plano de Folgas e feriado trabalhado** usam `editar_dia`, que grava `trabalha`, origem editada e DNA derivado do vínculo. `app/ponto/portas/celula.py:693-805`.
- **Troca de plantão** envolve contraparte e altera os dias de trabalho e folga segundo os templates existentes. `app/ponto/views_troca_de_plantao.py:92-109`, `app/ponto/portas/celula.py:866-876`.

### 8. A prova na sombra

1. Banco lateral `juliani_ref_*` dentro de `sombra_db`. Usar `Client`, admin autorizado e `transaction.atomic()` com rollback obrigatório. `CLAUDE.md:158-159`.
2. Escolher o template comparando `TipoEscala.marcos_do_dia(11/12)` com as quatro batidas. Conferir `horarios_por_dia`, `tipo_ciclo`, `tipo_base`, `minutos_jornada`, `intervalo_modo`, perfil de apuração, HE declarada e fase. `app/escala/models.py:48-142,169-209,335-354`.
3. Executar `Client.post()` na porta real, primeiro com `data_inicio=2026-12-11`, depois `2026-12-12`, restaurando o template anterior. Usar os parâmetros efetivamente oferecidos pela tela, inclusive âncora. `app/colaboradores/tests/test_vincular_escala.py:54-59`.
4. Medir antes, entre os POSTs e depois, por dia de 08 a 15/12:

| Medida | Fonte |
|---|---|
| Pausa paga, trabalhado, noturno e HE por rubrica | `DiaPago`, `versao='motor'`. `app/ponto/models.py:320-356` |
| Pareamento e minutos efetivos | `autoridade_do_periodo`, agrupando por `resultado.dia_da_jornada`. `app/ponto/services/espelho.py:1031,1231-1264` |
| DNA, origem, regenerações e veredito | `CelulaDia`. `app/ponto/portas/celula.py:363-386` |
| Chamados, perguntas e decisão HE | `app/chamados/models.py:41,3005`, `app/ponto/models.py:1322` |
| Retenção | `classificar_export` e `motivos_retencao_celula(com_dias=True)`. `app/folha/export.py:881,1352` |

5. Capturar callbacks de `on_commit`. **O rollback externo limita a prova:** há callbacks que exigem sair do atomic e consumidores com transação durável. Esses efeitos permanecem [nao verificado] nessa modalidade. `app/ponto/services/cartorio.py:2455-2463`, `app/chamados/reconciliador.py:1744-1769`.

**Critério de parada:** o anexo x_2 informa 60 minutos pagos em 11/12, com alvo zero. Se houver mudança nos vizinhos, retenção nova ou pergunta de lei, parar conforme x_1. A correção de col990 e dos outros quatro candidatos permanece [nao verificado].

## 26/12 08:06 · sessao 1631d4e79680 · - · - · origem=Ronald (tmux)

**Achado principal**. O procedimento com dois vínculos reescreve as células geradas dos dias a partir de 12/12, mesmo que os horários anteriores voltem, porque o DNA inclui o identificador do vínculo. A regeneração também altera `regenerada_em`, `regeneracoes` e `dna_anterior`. `app/ponto/portas/celula.py:371-386`, `app/ponto/management/commands/gerar_celulas.py:104-113`.

- **1. Porta:** POST `/colaboradores/<cid>/vincular/escala/`, com `editar_escalas`, `template_id`, `data_inicio`, `data_ancora`, `modo` e `confirm_txt`. Retroatividade até o início da competência anterior. Sem campo de fim. A tranca da competência deixou de impedir o cadastro. A regeneração respeita TXT válido e holerite publicado. `app/colaboradores/urls.py:13`, `app/colaboradores/views.py:484-535`, `app/colaboradores/services/vinculo.py:64-177`, `app/ponto/management/commands/gerar_celulas.py:135-189`.
- **2. Vínculos:** dois gestos. Fecha o anterior em 10/12, abre o novo em 11/12, fecha-o em 11/12 e abre outro vínculo em 12/12. Reutiliza linha de mesma data se existir. Vigências posteriores ativas podem ser absorvidas. Novo vínculo recebe calendário padrão, e as folgas manuais sem cobertura podem migrar. A opção de data declarada do ciclo força início e âncora iguais, podendo trocar a fase na volta. `app/colaboradores/services/vinculo.py:180-195`, `:241-330`, `app/escala/signals.py:189-211`, `app/escala/folgas.py:699-769`, `app/colaboradores/views_fase.py:82-95`.
- **3. Células:** fechamento anterior via `update` possui alcance passado vazio. A regeneração explícita alcança da data escolhida até hoje, mais futuras geradas existentes sem teto. O segundo vínculo reescreve novamente as células geradas desde dia 12. A célula editada manualmente sobrevive. O cron `gerar_celulas_periodo` não substitui a regeneração da view. `app/colaboradores/services/vinculo.py:347-374`, `:729-755`, `app/ponto/services/cadastro_futuro.py:8-67`, `app/ponto/portas/celula.py:371-386`, `:1690-1717`.
- **7. Alternativa:** existe “Editar o dia da agenda”, mas grava `AgendaDia` e `AgendaBloco` informativos, não normativos. Existe edição pontual de folga, feriado vira trabalho e troca de plantão. Essas portas recompõem o DNA pelo template do vínculo e mudam a natureza trabalho/folga, sem receber novos marcos arbitrários. A tela apropriada para editar somente marcos de jornada [nao verificado]. `app/colaboradores/urls.py:19-22`, `app/escala/services/agenda.py:11-22`, `app/escala/models.py:1557-1569`, `app/ponto/portas/celula.py:776-805`, `:866-876`, `:1262-1282`.

## 26/12 08:06 · sessao 29c3cef58258 · - · - · origem=Ronald (tmux)

**4. Recálculo.** Vincular escala invalida o previsto, recomputa o turno materializado entre hoje−2 e hoje+1, regenera células e reavalia disputas de âncora ausente quando calibrada. O pós-vínculo rejulga o trecho até hoje, reapura `FuroDiario` e encerra adesão desmentida pelas batidas. `app/escala/signals.py:35-186`, `app/ponto/signals.py:65-86`, `app/colaboradores/services/pos_vinculo.py:56-111`.

O mensal é agendado por competência no `on_commit`, ou encaminhado pelo `EventoCelula` quando há cobrança viva. O consumidor também reapura cobranças, perguntas e recusas automáticas de HE. `app/ponto/portas/celula.py:430-445`, `:642-656`, `:1621-1634`, `app/chamados/reconciliador.py:1654-1718`.

Podem surgir perguntas de entrada, saída ou pausa após o julgamento de marcos faltantes. O chamado de batida ausente pode avisar supervisão e originar disputa com push ao colaborador. A fábrica de perguntas da célula silencia seu próprio push. O modo aceite gera chamado de confirmação e push específico. `app/chamados/services/declaracao_texto.py:43-48`, `app/chamados/services/fabrica_da_celula.py:180-222`, `app/ponto/management/commands/detectar_ausencias.py:788-820`, `app/chamados/services/disputa_emissao.py:1457-1459`, `:2054-2086`, `app/colaboradores/services/vinculo.py:411-467`.

A decisão de HE do admin permanece vigente por pessoa-dia. A revogação automática alcança somente recusa originada pelo sistema cuja ponta ultrapassou o limite. Os minutos pagos podem mudar. Chamados e perguntas concretos de col990 nos três dias [nao verificado]. `app/ponto/models.py:1315-1337`, `app/ponto/portas/he.py:520-550`.

**5. TXT.** `classificar_export` é o juiz geral. A retenção diária decorre de `motivos_retencao_celula`, que lê o veredito gravado, ausência de célula ou de decisão, com isenções inclusive para furo exclusivamente de intervalo. Troca de escala, origem e `regenerada_em` não são motivos diretos. A troca pode ocasionar novo veredito acusador, cadastro zero ou HE sem decisão. Retenção efetiva de col990 [nao verificado]. `app/folha/export.py:881-885`, `:1030-1153`, `:1334-1388`, `:1418-1495`.

**Ressalva da sonda.** O rollback externo descarta callbacks. A captura manual de callbacks é empregada nos testes, porém um ramo do cartório exige estar fora do atomic e o consumidor do pedido financeiro exige atomic durável. Assim, a primeira passagem pode provar a conta e os efeitos síncronos sob rollback. A prova completa exige commit na cópia lateral descartável, com restauração posterior e canais de notificação isolados, pois existe push disparado durante o ato. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:69-72`, `app/ponto/services/cartorio.py:2455-2463`, `app/chamados/reconciliador.py:1744-1769`, `app/chamados/services/disputa_emissao.py:2074-2082`.

## 26/12 08:06 · sessao daff8b0ef170 · - · - · origem=Ronald (tmux)

6. **Turno e pausa.** A célula regenerada congela os marcos da nova escala quando o dia é de trabalho. O pareador e o motor leem esse DNA, ressalvada a regra do segundo intervalo do template. `app/ponto/management/commands/gerar_celulas.py:88-113`, `app/ponto/turnos.py:1927-1966`, `app/ponto/motor_calculo_v2.py:509-563`.

Para o turno contínuo, as batidas internas precisam casar com `hii/hfi` a até 90 minutos e estar mais próximas da pausa que das bordas `hi/hf`. A última saída deve fechar dentro do envelope da jornada. O motor também aceita a ata alinhada, fechada e sem batidas inexplicadas. `app/ponto/turnos.py:1217-1239`, `:1356-1383`, `:1437-1487`, `app/ponto/motor_calculo_v2.py:668-778`.

O motor desconta a pausa efetiva dentro da janela e indeniza somente a falta acima de 10 minutos. Com mínimo de 60 minutos, gozo de 60,4 minutos dentro da base e um turno fechado, a indenização será zero. O perfil de apuração pode determinar outro mínimo. `app/ponto/motor_calculo_v2.py:69`, `:2129-2155`, `:3196-3239`, `:3663-3696`.

Na sonda, comparar os quatro marcos de `TipoEscala.marcos_do_dia(11/12)`, contemplando `horarios_por_dia`, `intervalo_modo`, regime, ciclo, perfil de apuração e HE declarada. Os horários efetivos, as escalas disponíveis e os resultados restantes de col990 são [nao verificado]. `app/escala/models.py:48-109`, `:116-142`, `:169-209`, `:335-354`.

A apuração segmenta as vigências e consulta os dois lados da troca, inclusive células vizinhas. Portanto, a neutralidade de 10 e 12/12 precisa ser provada. `app/ponto/services/fechamento.py:344-424`.

Nenhuma gravação ou execução de suíte foi realizada. [nao verificado]

## 26/12 07:52 · sessao 869943b668f2 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs, mutantes e suíte da volta | onde: app/chamados/services/fio.py:1075

## D-0 — Costura entregue

| Cura | RED escrito | Mutante |
|---|---|---|
| Oferta de aprovação pelo predicado da porta. `app/chamados/services/resolver_caso.py:246` | `app/chamados/tests/test_resolver_atos.py:278` | Restaurar a comparação literal do módulo. |
| Delegação de lado e motivo ao serviço de HE, preservando `no_recorte`. `app/chamados/views_resolver.py:212` | `app/chamados/tests/test_resolver_atos.py:287` | Restaurar a guarda na view ou omitir os argumentos do serviço. |
| Push da recusa após o commit na Resolver, com comportamento síncrono nos demais chamadores. `app/chamados/services/validacao.py:1117` | `app/chamados/tests/test_resolver_atos.py:300` | Executar `avisar()` imediatamente, inclusive dentro da transação externa. |

## D-1 a D-8 — Percursos escritos

O servidor usa HTTP em loopback, atende os pedidos pelo cliente Django na thread principal e executa os callbacks de commit. Os smokes registram os POSTs recebidos e conferem seus efeitos no banco de teste. `app/core/tests/navegador_com_portas.py:97,125`; `app/core/tests/test_smoke_resolver_portas.py:89,114`.

| Percurso e RED esperado | Mutante |
|---|---|
| HE de 16 e 17/12, recusa do motivo curto, gravação dos 122 minutos, mudança de cor e abertura do dia seguinte. `app/core/tests/test_smoke_resolver_portas.py:144` | Suprimir o POST ou a releitura seguinte à autorização. |
| GPS de 08/10 a 405 m, posto, raio, seta, distância, aceitação e próxima pessoa. `app/core/tests/test_smoke_resolver_portas.py:187` | Retirar a seta do mapa ou a atualização da lista após aceitar. |
| Recusa de ausência parcial, mensagem da porta e estado preservado. `app/core/tests/test_smoke_resolver_portas.py:219` | Suprimir a mensagem de erro na gaveta. |
| Decisão pelo espelho real e retorno ao caso com os filtros. `app/core/tests/test_smoke_resolver_portas.py:246` | Retirar a interceptação do formulário do calendário. |
| Outro admin decide antes da abertura da gaveta, com POST identificado pelo usuário. `app/core/tests/test_smoke_resolver_portas.py:286` | Retirar a atualização da lista na primeira abertura. |
| Fechar durante o POST atrasado, indicação de gravação, atualização da linha original e preservação da próxima gaveta. `app/core/tests/test_smoke_resolver_portas.py:327` | Abandonar a releitura quando a seção estiver desconectada ou suprimir a indicação de gravação. |
| Folga coletiva, espera da pílula, aviso persistente e atualização da lista pelo botão. `app/core/tests/test_smoke_resolver_portas.py:364` | Retirar `listaMudou()` após o ato coletivo ou retirar a espera da pílula. |
| Troca real, quatro cartas gravadas, calendário aberto no espelho, decisão pelo calendário e retorno ao caso. `app/core/tests/test_smoke_resolver_portas.py:418` | Restaurar o alvo legado do calendário ou retirar a releitura após a troca. |

Os percursos executam nas duas cascas, com larguras de 1366 e 480 pixels, respectivamente. A geometria do espelho integra as asserções. `app/core/tests/test_smoke_resolver_portas.py:55,89`.

### Prazo

O runner preserva o relógio monotônico de `smoke_processo`, inclusive sob `freeze_time`. O servidor usa esse relógio para controlar seu prazo, consultas não bloqueantes à fila e espera real por evento. `app/core/runner_quarentena.py:78`; `app/core/tests/navegador_com_portas.py:135,143`; `app/core/tests/smoke_processo.py:16,46`.

`abre()` conserva o prazo e aceita HTTP por parâmetro. Os dois endereços iniciais dos smokes anteriores receberam `contados`. `app/core/tests/test_smoke_chromium.py:104`; `app/core/tests/test_smoke_resolver.py:101,293`.

## Achados fora da D-0

Outras ações aceitas por `processar_post_fio` ainda podem enviar avisos antes do commit externo da Resolver. [nao verificado]

- `regularizar_disputa` envia push web e FCM. `app/chamados/services/fio.py:1075`; `app/chamados/services/acoes_disputa.py:151,156`.
- `reabrir_disputa_admin` envia push à supervisão e FCM ao colaborador. `app/chamados/services/acoes_disputa.py:320,331`.
- `pedir_confirmacao_ancora` e `iniciar_disputa_orfaos` alcançam o envio síncrono da disputa. `app/chamados/services/disputa_emissao.py:1458,1560,2074`.
- A materialização de batidas também possui caminho síncrono até a emissão de cobrança. `app/ponto/signals.py:168`; `app/ponto/services/cartorio.py:2136`; `app/ponto/management/commands/detectar_ausencias.py:790`. A ocorrência em cada ato concreto permanece [nao verificado].

Esses sítios ficam para a conferência do Code, conforme o limite desta volta.

## Entrega e verificação

- Dez arquivos autorizados escritos, com sintaxe Python conferida estaticamente e `git diff --check` limpo.
- Suíte, Chromium, resultados dos REDs, morte dos mutantes e duração total abaixo de 60 segundos [nao verificado]. Conforme o brief, a certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/views_resolver.py:282, testemunha=app/chamados/services/acoes_chamado.py:22, RED=app/chamados/tests/test_resolver_atos.py:278+app/core/tests/test_smoke_resolver_portas.py:144, quem-mais-le=app/chamados/views.py:555+app/ponto/services/veredito_celula.py:333, juizes novos=0, padrao=fonte unica.

## 26/12 07:51 · sessao e37f8e68f626 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: verificador | onde: app/templates/core/_copiloto.html:181

Clona somente o SVG por `querySelector('svg')`, eliminando a quebra de linha.
Mutante: restaurar `content.cloneNode(true)`, violando o rótulo esperado em app/core/tests/test_smoke_clique_ia_perguntar.py:251.
RED e mutante [não verificado].

## 26/12 07:50 · sessao 5d1e8db55a04 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar os testes | onde: app/chamados/tests/test_resolver_decide.py:326

- A chave do caso de DIA agora é usada nas duas rodadas (test_resolver_decide.py:329-340).
- A mesma resposta aciona o mesmo prefetch nas duas medições (resolver.py:149,238).
- Igualdade exata, teto de 75 e demais asserts preservados (test_resolver_decide.py:341-346).
- `pessoa` incluída em ordem alfabética (test_medida_turno_do_par.py:355).
- Mutantes propostos: retirar a seleção por chave e retirar a entrada de CLASSIFICAR. Execução e RED [nao verificado].

## 26/12 07:36 · sessao 36d494946b12 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: certificar RED, mutante e suíte | onde: app/core/ia_catalogo.py:644
- H-1. Períodos derivados de `hoje`, preservando conteúdo e ordem em 26/12/2026. `app/core/ia_catalogo.py:644`
- H-2. Novo teste cobre dezembro e março, incluindo `resolver_periodo`. `app/core/tests/test_ia_catalogo.py:1043`
- RED isolado observado. Mutante que restaura a lista fixa morreu pela presença de 2026 em março. `app/core/tests/test_ia_catalogo.py:1054`
- H-3. Retorno direto de `str(valor)` no `except`. `app/core/ia_catalogo.py:133`
- H-4. Situações filtradas por compreensão, preservando a ordem. `app/core/ia_catalogo.py:39`
- H-5. Clone integral do template do ícone antes do texto. `app/templates/core/_copiloto.html:181`
- H-6. Censo atualizado para o nome plural, com igualdade conferida nos dois sentidos. `app/core/censo_pergunta2.py:52`
- H-7. Quatro entradas acrescentadas em ordem alfabética. Censo conferido, sem outras movimentações. `app/core/tests/test_medida_turno_do_par.py:372,448`
- H-8. Contratos preservados. Suíte e equivalência integral da resposta [não verificado]. [nao verificado]
- Nenhuma outra ocorrência nova encontrada no diff de produção do app. O `except-pass` de `app/relatorios/views.py:1387` é anterior à obra e consta na lista legada em `app/ponto/tests/test_contract_no_except_pass.py:42`.

## 26/12 07:35 · sessao d9aa74fbdccb · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: juntar os lotes, certificar os REDs e conferir D-9 | onde: app/ponto/services/gestao_he.py:66

## B6 — Conteúdo do caso

- Respostas e datas das perguntas seguem a identidade do chamado pelo `chamado_que_lista`. O GPS mostra as notas do colaborador e a quantidade de ocorrências. A proposta de escala exige que o chamado aberto esteja entre os resolvidos pela proposta. `app/chamados/services/resolver.py:187,225` e `app/chamados/services/resolver_caso.py:213,266`.
- A consulta de HE decidida respeita o recorte recebido. `app/chamados/views_resolver.py:213`.

**REDs e mutantes**

- Retirar a guarda da identidade da pergunta. Deve voltar a resposta indevida. `app/chamados/tests/test_resolver_gaveta.py:22`.
- Retirar a conversa ou a quantidade de ocorrências do GPS. `app/chamados/tests/test_resolver_gaveta.py:37`.
- Retirar a conferência de `chamados_resolvidos`. A proposta real passa a aparecer no outro chamado. `app/chamados/tests/test_resolver_gaveta.py:48`.
- Retirar as guardas de lado, motivo ou recorte da HE decidida. `app/chamados/tests/test_resolver_gaveta.py:74`.

Consumidores reutilizados: fio e propositor. `app/chamados/services/fio.py:98` e `app/chamados/services/proposta_no_fio.py:72`.

## B8 e D-3 — Espelho e troca

- O calendário aberto pela troca recebe a origem da Resolver e carrega no espelho. Chamados fora do filtro viram texto. `app/templates/ponto/partials/_troca_de_plantao.html:46`, `app/templates/chamados/partials/_resolver_pessoa.html:150,153` e `app/templates/colaboradores/partials/_calendario_grade.html:121`.
- A guarda de cobrança e as permissões adicionais F1A são aplicadas no contexto da Resolver. `app/colaboradores/views.py:2241` e `app/templates/ponto/partials/_veredito_dia.html:62`.

**REDs e mutantes**

- Restaurar o alvo antigo do calendário da troca. `app/chamados/tests/test_resolver_gaveta.py:160`.
- Suprimir o texto do chamado fora do filtro. `app/chamados/tests/test_resolver_gaveta.py:172`.
- Retirar a guarda de cobrança ou de cada ação F1A. `app/chamados/tests/test_resolver_gaveta.py:185`. As opções F1A adicionais são fornecidas ao contexto do teste porque o gerador atual oferece `validar_hora`. `app/colaboradores/services/calendario.py:107`.

Consumidores compartilhados: ficha, calendário e troca. A comparação textual dos ramos legados conservou o código-fonte byte a byte. Equivalência do HTML renderizado [nao verificado].

## B9 — Contadores e decisões concorrentes

- A abertura pela linha envia o retrato assinado. A releitura atualiza os contadores e retira a linha vazia. `app/templates/chamados/resolver.html:52` e `app/templates/chamados/partials/_js_resolver.html:59,106`.
- A atualização após o POST continua mesmo quando a seção saiu do DOM. A troca de pessoa permanece respeitada. `app/templates/chamados/partials/_js_resolver.html:150`.
- A retirada de uma pessoa e os atos de alcance coletivo deixam visível o aviso com **Atualizar a lista**. A escolha foi conservar esse aviso enquanto a lista estiver aberta. `app/templates/chamados/partials/_js_resolver.html:10,106,245,381`.

**RED e mutante:** retirar `contados` do endereço inicial. A abertura do chamado encerrado por outro admin perde a diferença. `app/chamados/tests/test_resolver_gaveta.py:117`.

O comportamento durante o POST requer Chromium [nao verificado].

## B10 — Paginação

O endereço seguinte usa um marco assinado pela ordenação da pessoa e pelas identidades já exibidas. Isso também evita repetir uma pessoa cujo primeiro caso mudou de posição. O endereço com `pagina=` continua atendido. `app/chamados/views_resolver.py:151-174`.

**REDs e mutantes**

- Restaurar a paginação por deslocamento. A passagem das 101 pessoas falha após saírem 30 ou 50. `app/chamados/tests/test_resolver_gaveta.py:128`.
- Retirar a exclusão das pessoas já exibidas. A pessoa deslocada reaparece na página seguinte. `app/chamados/tests/test_resolver_gaveta.py:146`.

## B11 — Desenho e espera

- Cabeçalho com quantidade, posto, escala e período. Espelho responsivo ao lado da decisão. `app/templates/chamados/partials/_resolver_pessoa.html:9,153`.
- Espera das pílulas e indicação de gravação. `app/templates/chamados/partials/_js_resolver.html:230,343,365`.
- Datas cobertas pela ausência acompanhadas do trabalho ou folga, lidos da grade. `app/chamados/services/resolver_caso.py:157` e `app/templates/chamados/partials/_resolver_pessoa.html:88`.

**REDs e mutantes:** retirar o resumo da pessoa ou substituir os tipos de dia por um rótulo constante. `app/chamados/tests/test_resolver_gaveta.py:88,102`.

Autoridade reutilizada: `app/escala/services/leitor_celula.py:494` e `app/escala/servico_jornada.py:15`.

## B13 — Limpeza

Retirados o campo `url` dos casos, `casos_contados`, o ramo `caixa` e a docstring antiga. O grep deixou apenas uma ocorrência de `casos_contados` no nome de um teste. `app/chamados/services/resolver.py:43,74`, `app/chamados/views_resolver.py:1,253`, `app/templates/chamados/partials/_resolver_pessoa.html:131` e `app/chamados/tests/test_resolver.py:330`.

### Asserts antigos alterados

| Local | Motivo |
|---|---|
| `app/chamados/tests/test_resolver.py:343` | Endereço seguinte agora usa o marco. |
| `app/chamados/tests/test_resolver.py:414-415` | Endereço da primeira abertura inclui o retrato. |
| `app/chamados/tests/test_resolver_decide.py:243-246` | Removida a conferência redundante de `casos_contados`. Conservada a assinatura. |
| `app/chamados/tests/test_resolver_decide.py:258,267,298,311,339` | Conferências transferidas para o conteúdo assinado de `contados`. |
| `app/chamados/tests/test_resolver_decide.py:789` | Conferência do endereço do formulário real de ausência parcial. |
| `app/chamados/tests/test_resolver_decide.py:1077` | Retirados o assert do checkbox órfão e seu formulário artificial. A conferência do endereço foi transferida para o teste real acima. |

A montagem antiga da proposta passou a indicar o chamado que ela resolve. `app/chamados/tests/test_resolver_decide.py:983`.

## Achado residual — D-9

O crescimento de consultas da HE já está documentado por um teste que espera nove consultas adicionais para nove pessoas. [nao verificado]

A origem está em `_cadastro`, que carrega o posto sem sua empresa, combinado com a avaliação de `str(_po)` em `enriquecer`. A cura dessa fonte requer alterar um arquivo fora dos ARQUIVOS autorizados para este lote. `app/ponto/services/gestao_he.py:61-66,293`, `app/colaboradores/models.py:276-277` e `app/chamados/tests/test_resolver.py:568-576`.

## Chromium na junção — roteiro e mutantes

1. Resolver um caso por outro admin antes da abertura. Abrir a pessoa pela lista e conferir a retirada da linha, as pílulas e a próxima pessoa. Mutante: retirar a atualização da primeira abertura. `app/templates/chamados/partials/_js_resolver.html:59`.
2. Atrasar a resposta de um POST real, fechar a gaveta, abrir outra pessoa e liberar a resposta. Conferir a atualização da linha original sem perder a pessoa aberta. Mutante: abandonar a releitura quando a seção estiver desconectada. `app/templates/chamados/partials/_js_resolver.html:150`.
3. Aceitar folga que alcance duas pessoas e conferir o aviso persistente e o botão de atualização. Mutante: retirar `listaMudou()` após o ato coletivo. `app/templates/chamados/partials/_js_resolver.html:245`.
4. Abrir Escala, Trocar, Ver o calendário. Conferir a origem do GET, o chamado dentro ou fora do filtro e o retorno de uma decisão real ao caso. Mutante: restaurar o alvo antigo do calendário. `app/templates/ponto/partials/_troca_de_plantao.html:46`.
5. Conferir GPS, Batida, Ausência e Escala em tela larga e estreita. Trocar uma pílula e atrasar um POST real. Mutantes: recolocar o espelho na coluna da decisão, retirar a espera da pílula e retirar a indicação de gravação. `app/templates/chamados/partials/_resolver_pessoa.html:153` e `app/templates/chamados/partials/_js_resolver.html:230,343`.

Os smokes simulados existentes precisam coletar o novo endereço inicial com `contados`. `app/core/tests/test_smoke_resolver.py:103,291`.

## Conferência da entrega

AST dos sete arquivos Python, sintaxe JavaScript no V8 e `git diff --check` conferidos. Os trechos reservados ao lote A foram comparados com a base. `app/chamados/views_resolver.py:38,264,280,311`.

Execução dos REDs, mutantes, suíte, Chromium e medição de consultas [nao verificado]. Certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/views_resolver.py:142, testemunha=app/chamados/services/fio.py:98 e app/escala/services/leitor_celula.py:494, RED=app/chamados/tests/test_resolver_gaveta.py:22, quem-mais-le=ficha app/colaboradores/views.py:2205 e proponente app/chamados/services/proposta_no_fio.py:72, juizes novos=0, padrao=fonte unica (app/docs/GLOSSARIO.md:11).

## 26/12 07:13 · sessao 54089f427603 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: separar os defeitos de pareamento dos defeitos de janela e conferir as entradas esquecidas | onde: app/ponto/turnos.py:1464, app/ponto/motor_calculo_v2.py:1931, app/docs/LEIS.md:652

## Julgamento pela regra

Adotei a lei escrita mais recente para os turnos noturnos contínuos. A emenda RAMO2 preserva o trabalhado nas pontas da jornada, enquanto a janela classifica a HE. O regime geométrico foi inferido pelos marcos, conforme L-091. O cadastro efetivo do regime contratual é [nao verificado]. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:126`, `app/docs/CORTES.md:865`.

Os valores abaixo estão em **minutos:segundos**, preservando a precisão das batidas. A comparação considera a precisão decimal apresentada em x_2. D+1 indica a manhã seguinte.

Os horários e valores de A/B são os dos anexos fornecidos. Sua correspondência com arquivos locais é [nao verificado].

| Dia | Jornada pela regra e atribuição das marcas | Trabalhado pela regra | Pausa indenizada | A certa? | B certa? | Motivo |
|---|---|---:|---:|---|---|---|
| col243 23/08 | 09:58:47–18:04:38. Pausa 14:58:21–15:53:35 (55:14). E de 24/08 07:00 pertence ao dia seguinte. | **299:34** | 0 | Não | Sim | Corte às 15:00. Suprimido de 4:46 dentro da tolerância. L-097 e L-031, `app/docs/LEIS.md:117`, `:80`. |
| col789 06/09 | 07:59:17–19:22:02. Pausa 15:16:28–16:17:11 (60:43). Todas do dia 06. | **439:17** | 0 | Não | Sim | Conta desde 08:00 até 16:20, retirando a pausa dentro desse período. A conta minutos exteriores e indeniza pausa cumprida. `app/docs/LEIS.md:117`, `:80`. |
| col820 01/09 | 16:19:38–D+1 00:19:51. Pausa 18:38:57–19:39:12 (60:15). Marcas de 31/08 até 01/09 00:01 são do grupo anterior, cuja entrada completa é [nao verificado]. Par de 02/09 14:00–17:39 é outra jornada. | **419:58** | 0 | Não | Não | A perde a pausa e recorta a entrada. B preserva a pausa, mas corta a entrada antecipada do turno noturno. `app/docs/LEIS.md:119`, `:80`, `app/docs/CORTES.md:865`. |
| col840 19/09 | 07:02:09–17:00:06. Pausa 13:34:50–14:34:20 (59:30). S de 18/09 19:00 pertence à véspera. | **180:36** | 0 | Não | Sim | Entrada efetiva às 13:00. Somente uma ponta distante, portanto L-084 não afasta a janela. `app/docs/LEIS.md:117`, `:118`, `:80`. |
| col174 24/10 | Quatro marcas de 23/10 até 24/10 05:12 pertencem a 23/10. As três de 25/10 pertencem à jornada de 24/10. Possível entrada esquecida, pausa 02:32:15–03:31:49 e saída 04:57:35. | [nao verificado] | 0 | Não | [nao verificado] | A regra das três batidas depende da limpeza pelo DP. Se aplicável, há 85:46 comprováveis após a pausa. `app/docs/LEIS.md:119`, `:652`, `app/docs/CORTES.md:1567`. |
| col174 25/10 | Três marcas da manhã de 25/10 pertencem a 24/10. E de 26/10 02:27:46 pertence à jornada de 25/10, aberta, sem pausa ou saída comprovada. | **0 de pares fechados** | 0 | Não | Sim¹ | A transfere a jornada anterior. B conserva a entrada aberta. `app/docs/LEIS.md:119`, `:122`, `:131`. |
| col174 26/10 | E de 26/10 02:27 pertence a 25/10. As três marcas de 27/10 pertencem a 26/10. Possível pausa 02:39:56–03:40:39 e saída 05:01:23, com entrada esquecida. | [nao verificado] | 0 | [nao verificado] | Não | Se aplicada a regra da entrada esquecida, há 80:44 após o retorno. B usa a entrada da jornada anterior. `app/docs/LEIS.md:119`, `:652`, `app/docs/CORTES.md:1567`. |
| col174 01/11 | Cinco marcas de 31/10 até 01/11 05:08 pertencem a 31/10. Papel das duas E iniciais [nao verificado]. Três marcas de 02/11 pertencem a 01/11, possível pausa 02:47:25–03:47:24 e saída 05:09:11. | [nao verificado] | 0 | [nao verificado] | Não | Possível entrada esquecida, com 81:47 comprováveis após retorno. `app/docs/LEIS.md:119`, `:652`, `app/docs/CORTES.md:1567`. |
| col220 10/11 | 21:54:21–D+1 06:00:25. Pausa 03:35:40–04:31:18 (55:38). Todas da jornada de 10/11. | **430:26** | 0 | Não | Não | Última E é saída posicional. Pausa menor em 4:22, dentro da tolerância. `app/docs/LEIS.md:158`, `:80`, `app/docs/CORTES.md:865`. |
| col220 12/11 | 21:59:11–D+1 06:00:20. Pausa 04:01:01–05:00:48 (59:47). Todas da jornada de 12/11. | **421:22** | 0 | Não | Não | Ambas encerram na segunda marca da pausa e perdem a saída posicional. `app/docs/LEIS.md:158`, `:80`. |
| col220 19/12 | Três marcas da manhã de 19/12 pertencem a 18/12. Jornada de 19/12 começa 21:30:36 e termina D+1 07:00:15. Pausa 03:08:25–04:30:08 (81:43). | **487:56** | 0 | Não | Não | Saída posicional e pausa integralmente cumprida. Ambas perdem o trecho após o retorno. `app/docs/LEIS.md:158`, `:80`, `app/docs/CORTES.md:865`. |
| col382 18/12 | Quatro primeiras marcas pertencem a 17/12. Jornada de 18/12 começa 19:25:15 e termina D+1 05:03:05. Pausa 00:47:37–01:27:32 (39:55). | **537:55** | **20:05** | Não | Não | A acerta trabalhado e erra indenização. B também perde pausa e antecipação. `app/docs/LEIS.md:80`, `:118`, `app/docs/CORTES.md:865`. |
| col382 19/12 | Quatro primeiras marcas pertencem a 18/12. Jornada 19:25:06–D+1 05:01:21. Pausa 01:37:13–03:01:50 (84:37). | **491:38** | 0 | Não | Não | A indeniza 60 minutos de pausa cumprida. B perde trabalhado. `app/docs/LEIS.md:80`, `:82`, `app/docs/CORTES.md:865`. |
| col382 20/12 | Quatro primeiras marcas pertencem a 19/12. Jornada 19:20:00–D+1 04:53:58. Pausa 00:57:48–01:49:36 (51:48). | **522:10** | 0 | Não | Sim | B preserva as duas pernas. Suprimido de 8:12 dentro da tolerância. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:865`. |
| col474 17/12 | 19:35:06–D+1 05:00:04. Pausa 00:00:04–01:00:06 (60:02). Todas pertencem a 17/12. | **504:56** | 0 | Não | Não | A retira 60 minutos adicionais. B omite a segunda perna. RAMO2 preserva a cauda. `app/docs/CORTES.md:860`, `:865`, `app/docs/LEIS.md:82`. |
| col502 01/12 | 06:02:48–18:00:06. Pausa 16:53:01–17:53:26 (60:25). Todas do dia 01. | **599:41** | 0 | Sim | Não | Conta desde 07:00. Pausa deslocada e cumprida. B omite a segunda perna e indeniza 60. `app/docs/LEIS.md:117`, `:80`, `:82`. |
| col922 20/12 | 23:36:18–D+1 09:21:02. Pausa 06:05:33–07:05:05 (59:32). Todas da jornada de 20/12. | **525:12** | 0 | Não | Não | A perde a segunda perna e indeniza 60. B desconta 60 adicionais. `app/docs/LEIS.md:80`, `:117`, `app/docs/CORTES.md:865`. |
| col923 16/12 | 19:34:48–D+1 06:42:46. Pausa 00:00:28–01:03:28 (63:00). Todas da jornada de 16/12. | **604:58** | 0 | Sim | Não | B corta a entrada antecipada de turno noturno contínuo. `app/docs/LEIS.md:126`, `app/docs/CORTES.md:865`. |
| col923 17/12 | Quatro primeiras marcas pertencem a 16/12. Jornada 19:33:40–D+1 05:01:09. Pausa 00:00:22–00:59:15 (58:53). | **508:36** | 0 | Sim | Não | Pausa deslocada cumprida dentro da tolerância. B perde antecipação e a geometria da pausa. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:865`. |
| col923 18/12 | Quatro primeiras marcas pertencem a 17/12. Jornada 19:32:50–D+1 05:10:05. Pausa 00:07:24–01:29:50 (82:26). | **494:49** | 0 | Sim | Não | B perde antecipação e pausa efetiva. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:865`. |
| col923 19/12 | Quatro primeiras marcas pertencem a 18/12. Jornada 19:25:23–D+1 05:07:26. Pausa 01:15:44–02:14:08 (58:24). | **523:39** | 0 | Sim | Não | Pausa dentro da tolerância. B perde antecipação e pausa efetiva. `app/docs/LEIS.md:80`, `app/docs/CORTES.md:865`. |

¹ Correta quanto aos pares fechados e à atribuição da entrada aberta. O total efetivamente trabalhado em 25/10 é [nao verificado]. A L-088 exige que o furo permaneça em aberto. `app/docs/LEIS.md:122`.

Nos três dias de col220, a posição também resolve as duas marcas intermediárias gravadas como S. Há precedente expresso dessa figura na bateria da L-115. `app/ponto/tests/test_bateria_lavratura.py:1316`, `:1328`.

## Placar dos 21 dias

Pela interpretação geométrica da L-091, conjugada com a emenda de `app/docs/CORTES.md:865`:

| Veredito | Dias |
|---|---:|
| Somente A certa | **5** |
| Somente B certa | **5** |
| Ambas certas | **0** |
| Nenhuma certa | **8** |
| Sem resposta conclusiva | **3** |
| **Total** | **21** |

Há uma ressalva material. A extensão da RAMO2 à entrada ainda não consta no texto consolidado da L-097 e está registrada como corte em construção. Se prevalecer o recorte antigo da entrada, col820 passa a ter 280:39 trabalhados, tornando B correta. Os casos de col382 e col923 também mudam. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:854`, `:865`.

O adicional noturno em unidade reduzida e sua prorrogação após 05:00 dependem do cadastro contratual e sindical, ausente no anexo. A validação integral da rubrica `noturnos` é [nao verificado]. `app/docs/LEIS.md:85`, `:86`.

## Separação das causas

| Causa | Casos identificados | Sítio no código da cópia |
|---|---|---|
| **Junção e fechamento de turnos** | col174, col220, col474, col502 e col922. Perda de marcas, atribuição à jornada vizinha ou encerramento antes da saída verdadeira. | `app/ponto/turnos.py:255`, `:621`, `:928`, `:1464`. |
| **Corte da janela no motor** | col243 A, col789 A, col840 A. Nos noturnos, col820, col382 e col923 apresentam recortes incompatíveis com a extensão da RAMO2 à entrada. | `app/ponto/motor_calculo_v2.py:1931`, `:1969`, `:2016`, `:2021`. |
| **Valoração da pausa** | col789 A, col840 A, col220, col382 18 e 19/12, col474 A, col502 B e col922. Indenização indevida, suprimido omitido ou desconto adicional. | `app/ponto/motor_calculo_v2.py:2157`, `:3197`, `:3213`, `:3673`. |
| **Batida indeterminada** | col174 24/10, 26/10 e 01/11. A entrada esquecida necessita do tratamento previsto no corte de 23/12. | `app/docs/LEIS.md:652`, `app/docs/CORTES.md:1567`. |

**Achado estrutural na cópia:** `_entrada_efetiva` ainda devolve o marco da entrada quando há minutos exteriores sem autorização. A saída já possui o tratamento específico da RAMO2. Há, portanto, uma assimetria verificável entre as duas pontas diante da lei de 17/12. `app/ponto/motor_calculo_v2.py:1969`, `:2016`, `app/docs/CORTES.md:865`.

A execução específica desses ramos em cada caso e a identidade da conta atualmente utilizada em produção são [nao verificado].

Nenhum arquivo foi criado, editado ou apagado durante esta leitura.

_7089 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
