# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 22:56** · publicado em **01/01/2027 22:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 22:56 · sessao 950ecb741f33 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

TRIAGEM: bloqueia 5 | onde: app/chamados/views_cobrar.py:467

| Ponto | Fato, origem e aval | Dano | Veredito |
|---|---|---|---|
| 1. Validar em lote | Confirmado. Já era global ontem. A escolha guardada agrava o desencontro. O aval exige «cada uma [...] gravando e cobrando no seu» (x_2_aval.txt:23). | A prévia mostra pessoas de B e permite validá-las com A escolhido. app/chamados/views_cobrar.py:467-501. | **SEGURA** |
| 2. Validar várias | Confirmado. O envelope protege referências e identidade da resposta, mas não o dono atual. Defeito desta peça. «Validar varias [...] na previa e no envio» (x_2_aval.txt:10). | Validação fora do recorte após transferência. app/chamados/views_resolver.py:402-408; app/chamados/services/disputa_vista.py:120. | **SEGURA** |
| 3. Fio aberto | Confirmado. Já ocorria ontem. O nome da pessoa continua visível. O aval anterior retirou expressamente a referência ao botão de cobrança individual (x_3_aval_do_filtro_de_ontem.txt:22). | Cobra a pessoa cujo fio o operador abriu deliberadamente. app/templates/chamados/painel_gestao.html:490; app/chamados/views_cobrar.py:145. | **FILA** |
| 4. Lista pronta | Confirmado se a transferência não gerar aviso de reconstrução. O posto antigo já existia na fotografia, mas agora determina o recorte. «Vale igual quando a tela le a tabela pronta [...] e quando consulta ao vivo» (x_2_aval.txt:10). | Lista, contagem e gaveta divergem. app/chamados/services/resolver_lavrado.py:79,142-146; app/chamados/views_resolver.py:564. | **SEGURA** |
| 5. Link externo | Confirmado. Ontem `colab` já era ignorado como filtro. Agora a escolha guardada pode esconder a pessoa. «Link vindo de fora que aponta uma pessoa [...] abre como hoje, sem o supervisor» (x_2_aval.txt:8). | Caso apontado pode desaparecer. app/templates/ponto/partials/painel_justificativa.html:86; app/chamados/views.py:859,866. | **SEGURA** |
| 6. Arquivados | Confirmado. Ontem a consulta já era global. A peça passa o supervisor, mas a consulta não o aplica. «A tela leva o dela em tudo o que pede» (x_2_aval.txt:8). | Gaveta mostra arquivados de B com A escolhido. app/templates/chamados/painel_gestao.html:372; app/chamados/views_arquivar.py:184-200. | **SEGURA** |

**Trocas propostas**

**1. Validar em lote — 10 linhas de produto, mais 5 compartilhadas com o ponto 2.**

- app/templates/chamados/painel_gestao.html:16 — trocar a URL fixa da prévia por `'{% url "chamados:lote_preview" %}?' + supervisorDaCentral()`.
- app/chamados/views_cobrar.py:467 — trocar `f = fila_validar_classificada()` por estas cinco linhas.
  ```python
  from chamados.models import perguntas_respondidas_a_validar
  supervisor = request.GET.get('supervisor_id', '')
  corte = estrutura.recorte_supervisor(supervisor)
  pessoas = set(corte[1].values_list('pk', flat=True)) if corte else None
  f = fila_validar_classificada(None if pessoas is None else [p for p in perguntas_respondidas_a_validar() if p.disputa.colaborador_id in pessoas])
  ```
- Acrescentar `'supervisor_id': supervisor` ao contexto em app/chamados/views_cobrar.py:469 e o campo oculto correspondente em app/templates/chamados/partials/_lote_preview.html:21.
- app/templates/chamados/painel_gestao.html:306 — acrescentar `&& !e.detail.elt.closest('[data-lote-previa]')` à condição que sobrescreve o supervisor. Linha da peça, custo zero.
- app/chamados/views_cobrar.py:501 — trocar a chamada por `corte = estrutura.recorte_supervisor(request.POST.get('supervisor_id', ''))` e `r = validar_lote_tela_com_trilha(request, refs, pessoas=corte[1] if corte else None)`.
- Teste previsto, +15 linhas. Prévia de A com sessão em B, envio incluindo referência de B e conferência dos carimbos. Deve pegar tanto a prévia global quanto o envio sem recorte. app/chamados/tests/test_fila_validar_lote.py:391-432.

**2. Validar várias — 13 linhas de produto, mais a troca compartilhada.**

- app/chamados/views_resolver.py:8 — acrescentar `parse_qs` e `urlsplit` ao import.
- Antes de `escolhidas`, em app/chamados/views_resolver.py:402, inserir:
  ```python
  pessoas = None
  if chamado is None:
      consulta = parse_qs(urlsplit(recorte).query, keep_blank_values=True)
      if 'supervisor_id' not in consulta:
          return JsonResponse({'ok': False, 'erros': ['Abra a prévia novamente.']}, status=403)
      corte = estrutura.recorte_supervisor(consulta['supervisor_id'][0])
      pessoas = corte[1] if corte else None
  ```
- app/chamados/views_resolver.py:404 — após selecionar os itens, restringi-los às referências de `PerguntaDisputa.objects.filter(pk__in=[i[0] for i in selecionados], disputa__colaborador_id__in=pessoas)` quando `pessoas is not None` (4 linhas). Na chamada da linha 408, acrescentar `pessoas=pessoas`.
- **Troca compartilhada** em app/chamados/services/validacao.py:1269,1351 — acrescentar `pessoas=None` à assinatura e substituir as duas linhas da releitura sob trava por `qs = PerguntaDisputa.objects.filter(pk=perg.pk)`, `if pessoas is not None:`, `    qs = qs.filter(disputa__colaborador_id__in=pessoas)` e `perg = qs.select_related('disputa').prefetch_related('decisoes').first()`. São 5 linhas. Reutiliza o juiz existente e a consulta sob trava.
- Teste previsto, +18 linhas. Transferência entre oferta e prévia, transferência antes da confirmação e envelope antigo sem supervisor. Verificar ausência de carimbos indevidos. app/chamados/tests/test_resolver_validacao_lote.py:193-207.

**4. Lista pronta — 4 linhas de produto.** Antes de `_adaptar`, em app/chamados/services/resolver_lavrado.py:142, inserir:
```python
if entradas.get('supervisor_id') and universo is None:
    postos_atuais = dict(Colaborador.objects.filter(pk__in={l.colaborador_id for l in linhas}).values_list('pk', 'posto_id'))
    if any(postos_atuais.get(l.colaborador_id) != l.posto_id for l in linhas):
        return None, None
```
O retorno já aciona a leitura viva. Teste previsto, +10 linhas. Lavrar, transferir sem nova lavra e conferir lista, contagens e gaveta de A e B. app/chamados/views_resolver.py:449-451; app/chamados/tests/test_supervisor_grudado.py:153.

**5. Link externo — 1 linha de produto.** Acrescentar `'colab'` à tupla da linha 859, já introduzida pela peça. Na linha 866, trocar `request.GET.get('colab_id', '')` por `request.GET.get('colab_id', request.GET.get('colab', ''))`. Teste previsto, +1 linha, ampliando o teste existente para conferir também `f_colab` e preservar a sessão em B. app/chamados/tests/test_supervisor_grudado.py:43.

**6. Arquivados — 2 linhas de produto.** Em app/chamados/views_arquivar.py:184, acrescentar `from chamados.services.painel import montar_qs_filtrado` e trocar `ChamadoColaborador.objects.filter(` por `montar_qs_filtrado(f_supervisor=request.GET.get('supervisor_id', ''), leve=True).filter(`. Teste previsto, +8 linhas. Conferir A, B, Todos e valor torto, preservando arquivados antigos no recorte correspondente. app/chamados/tests/test_f9_busca_historico.py:51.

**Teto:** +35 de produto e estimativa de +52 de teste. Total conjunto previsto de **184/150 e 312/260**. Sobram apenas 1 linha de produto e zero de teste antes das trocas. **Não cabe. Volta ao Ronald.** x_2_aval.txt:21. Contagem definitiva dos testes e execução das curas [nao verificado]. [nao verificado]

Ocorrências e impacto em produção [nao verificado]. Os três anexos de leitura e aval estavam disponíveis no texto fornecido, mas ausentes como arquivos locais.

## 01/01 22:56 · sessao 5bb9188d287b · PILULA-UMA-MEDIDA · verificador · origem=Code

TRIAGEM: bloqueia 1 | onde: app/colaboradores/views.py:3340

**1. Quem pode regularizar quem**

- A porta antiga já aceitava qualquer ficha, mediante a permissão `regularizar_batida` e as guardas do escritor. `app/colaboradores/views.py:3316-3318`, `app/chamados/services/regularizacao_ext.py:240-255`.
- O formulário antigo avulso não mostrava o nome. A gaveta já mostrava. A peça acrescenta nome no título visível e mensagem de sucesso com nome, datas e estado da confirmação. `app/templates/colaboradores/partials/_form_regularizar.html:1-25` (lado antigo do patch), `app/templates/colaboradores/partials/_drawer_diagnostico.html:5`, `app/templates/colaboradores/regularizar.html:5`, `app/colaboradores/views.py:3344`.
- Sonda fornecida: 21 contas enxergam as 1.030 fichas. Cinco da supervisão enxergam 1.028 cada. Das 53 regularizações, uma está fora da visibilidade atual do autor. Visibilidade na data da gravação [nao verificado].

**2. As três entradas**

- Gaveta: respeita o recorte individual. `app/colaboradores/views.py:3300`.
- Cadastro x realidade: usa empresas ativas, sem recorte por conta, e publica o link de regularização. `app/escala/views.py:949`, `app/colaboradores/queries.py:83-92`, `app/escala/services/cadastro_realidade.py:905-906`.
- Diagnóstico: busca por token, sem recorte individual, devolvendo nome e link. `app/api/views_mensageria.py:2003-2027`, `app/core/busca.py:116-151`, `app/ponto/services/diagnostico_escala.py:221-228`.
- Estreitar a porta retiraria de cada uma das cinco contas o acesso a duas fichas. Qual entrada originou a regularização encontrada pela sonda [nao verificado].

**3. Permissão — FILA**

A porta é o lugar correto para eventual restrição. Porém, mudar quem pode regularizar exige decisão de Ronald. O aval proíbe expressamente mudar permissão. `CLAUDE.md:193-196`, `x_2_aval.txt:13,22` (anexo).

**4. Observação — SEGURA**

O aval exige conservar o digitado na recusa. O `.strip()` elimina os espaços antes de devolver o formulário. `x_2_aval.txt:13`, `app/colaboradores/views.py:3323,3340`.

**5. Troca exata**

`app/colaboradores/views.py:3340`, na linha já acrescentada pela peça:

- Antes: `motivo=motivo`
- Depois: `motivo=request.POST.get('motivo') or ''`

Teste em `app/chamados/tests/test_regularizacao_criar_view.py`:

- L32: `'motivo': 'selfie travou no posto',` → `'motivo': '  selfie travou no posto  ',`
- L101: `'selfie travou no posto</textarea>'` → `'  selfie travou no posto  </textarea>'`
- Após L45, acrescentar `self.assertEqual(reg.motivo, 'selfie travou no posto')`.

Pega dois defeitos: aparar a observação na recusa e gravar os espaços que antes eram aparados. Teste proposto, execução [nao verificado]. [nao verificado]

**Teto após a troca:** produto 39/40, testes 61/70, uma volta. `x_3_peca.patch` (anexo), `x_2_aval.txt:21`. [nao verificado]

## 01/01 22:55 · sessao cd266277daa1 · O280 · leitura · origem=Code

RESUMO: achado | proximo: A — reduzir, escrever o caso e curar na 11a antes da 13 | onde: app/ponto/calculador/ajustes_semanais.py:158

**1. O fato existe? Sim, pela leitura do código.**

- Segunda: 540 minutos de relógio, dos quais 60 noturnos. Extra diária autorizada de 60 minutos, com unidade `relogio`. `he_diaria.py:120-152`.
- Trabalho semanal legal = 4 × 480 + 540 + 60 × 8/7 − 60 = 2.468,571429. `noturno.py:76-77`, `ajustes_semanais.py:86`.
- Limite = 2.520. Já pago em minutos legais = 68,571429. Excedente semanal = zero. `ajustes_semanais.py:27-40,94-105`.
- Base = 60, espera = zero. Descanso publicado = (2.468,571429 − 60)/6 = **401,428571**. `ajustes_semanais.py:118,141-158`. [nao verificado]
- A regra exige minutos legais também na subtração: (2.468,571429 − 68,571429)/6 = **400**. D-9, Portaria art. 11 §4 e CLT art. 73 §1, conforme `app/docs/CORTES.md:4989,4997-4999`. Execução independente [nao verificado].

**2. Mesma classe? Não.** x_2: “publicar dúvida onde a perda já determina zero”. x_1: “mistura minutos legais [...] com minutos de relógio”. São erros de publicação e de unidade, respectivamente. `ajustes_semanais.py:148,158`.

**3. Sonda fornecida:** 11 pessoas horistas, 13 vínculos de 1.695, 11 tipos de 426. Todos intermitentes nos dois atributos. Horistas com ciclo semanal: **zero pessoas, zero vínculos**. Conferência independente da sonda e incidência histórica por competência [nao verificado].

**4. DECIDIDO PELA LEI 7b: A, reduzir | contestável.**

- A classe cadastral medida está abaixo de dez pessoas. Cabe caso escrito e aviso, com cura antes da troca de pagamento. `CLAUDE.md:166-183,250-272,277-281`; `app/docs/CORTES.md:4985-4987`.
- D-9 conserva os gabaritos diurnos de 400 e 420, perda zero, dúvida no vínculo misto e na regra antiga, além do zero sem horas normais. `test_v3_ajustes_semanais.py:228-232`. A exceção fecha o escopo reduzido, mas sua prova numérica fica pendente até a cura.
- Troca proposta sobre x_6: preservar separadamente os trechos pendentes, pois `tolerados` reúne também recusados. Em `noturno.py:12-13`, acrescentar o campo `pendentes` com default `()`. Em `noturno.py:116`, acrescentar ao construtor `_unir(t for h in hes if h.pendente_min for t in h.retidos)`.
- Em `ajustes_semanais.py:123`, acrescentar a função abaixo e, na linha 158, substituir `base+espera` por `sum(_extras_legais(diarios[d]) for d in dias if d in diarios)+(s.autorizada or 0)+(s.pendente or 0)`.
```python
def _extras_legais(n):
    fator = n.noturno_legais_min/n.noturno_relogio_min if n.noturno_relogio_min else 1
    ts = [t for q in n.cotas if q.origem not in ('folga','feriado') for t in q.trechos]
    if not n.nao_decide.keys() & set(RUBRICAS[4:]):
        ts.extend(n.pendentes)
    return _minutos(_unir(ts),n.semana.janela,fator)
```
- Estimativa de 13 linhas de produto adicionais, reutilizando a conversão de `ajustes_semanais.py:27-28`. Cabe isoladamente junto de x_6 no teto 205/200 informado em x_7. Contagem completa da 11a e testes da cura [nao verificado]. [nao verificado]

**5. Caso para x_8**

- **HORISTA-EXTRA-NOTURNA-5X2:** semana de 04–10/01/2027, CLT, base intermitente, ciclo 5x2, carga 42h, dois repousos. Batidas de segunda a sexta: 13h, 17h, 18h, 22h. Segunda sai às 23h, autorizada. Sem falta. Resposta da regra: descanso de 400 minutos. Motor novo: 401,428571 minutos. `regras.py:386-387`, `ajustes_semanais.py:86,158`.

**6. Censo aritmético de `ajustes_semanais.py`** (R = relógio, L = legal):

| Linha | Operação e unidades |
|---|---|
| 28, 86 | R + acréscimo legal noturno = L. Conversão correta. |
| 57, 67 | Soma das cargas legais e soma do noturno R, respectivamente. |
| 88–89, 94–95, 103–105 | Acumulações e diferenças L com L. |
| 102 | Data/hora menos duração R, obtida dividindo L pelo fator. |
| 118, 139 | Cotas diárias R ou L somadas diretamente. Mistura possível. |
| 120 | Espera R ou L + noturno L − noturno R. Pode converter duas vezes ou acrescentar noite alheia à extra. |
| 141–144 | Semanal L, diária e espera R ou L. Mistura possível. x_6 elimina parte dela, mas a base ainda agrega unidades diferentes. |
| 156, 158 | Soma de repousos é contagem. Na 158, base + espera mistura R/L e é subtraída do trabalho L. |
| 54, 130, 136 | Soma de data com duração e concatenação textual. |

A unidade da base do reflexo também precisa de prova, especialmente com cotas de unidades diferentes, combinação já representada em `test_v3_ajustes_semanais.py:145-151`. Incidência desse segundo problema em produção [nao verificado].

## 01/01 22:54 · sessao 97102c98d042 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:96

- **Troca aplicada integralmente.** Os seis hashes coincidem com o anexo. Nenhuma discordância com a troca (`x_1_troca.patch`). [nao verificado]
- **Teto:** produto **10/25**, testes **18/100**, conforme `git diff --numstat HEAD` (app/colaboradores/tests/test_gaveta_da_ficha.py:96; app/templates/ponto/_fech_linha.html:3).
- A varredura de templates encontrou zero confirmações com nome de pessoa interpolado sem `escapejs` no padrão T-4 (app/colaboradores/tests/test_gaveta_da_ficha.py:106-107).

**RED e mutantes**

O RED detecta o apóstrofo que sobra fora da string JavaScript e a interpolação sem escape (app/colaboradores/tests/test_gaveta_da_ficha.py:96-107).

Cinco mutantes previstos, retirando `escapejs` dos pontos alterados em cada arquivo:

- `editar.html:234,256,263,288`
- `gestao_usuarios.html:65,73`
- `painel_colaborador.html:25`
- `_fech_linha.html:3,63`
- `flip_fila.html:17`

Diff entregue na cópia, sem commit. Execução do RED, mutantes e suíte [nao verificado], conforme reservado à sessão. [nao verificado]

## 01/01 22:54 · sessao fa24c17c6626 · PILULA-UMA-MEDIDA · verificador · origem=Code

TRIAGEM: bloqueia 3 | onde: app/colaboradores/services/detalhe.py:50

**1. Conta sem username — FILA.**

- Sonda fornecida: 1.030 fichas com conta, nenhuma com username vazio ou só espaços. Das 1.068 contas, nenhuma com username vazio.
- Admissão exige CPF e edição valida sua troca antes de atualizar o login. `app/colaboradores/services/cadastro.py:65-75`, `app/colaboradores/views.py:1377-1403,1574-1588,1630`
- Gestão de usuários recusa nome vazio, Contas e setores gera código e o admin usa os formulários de usuário do Django. `app/core/views_usuarios.py:290-311`, `app/colaboradores/services/contas_setores.py:124,419`, `app/core/admin.py:131-161`
- Bootstrap de tenant repassa o nome ao `create_superuser` sem retirar espaços. Aceitação pelo Django [nao verificado]. Não liga essa conta à ficha. `app/tenants/bootstrap.py:35-39`
- Nenhum produtor de username vazio ligado à ficha encontrado. `CLAUDE.md:168-171`

**2. Batida fora da janela — SEGURA.**

- Sonda fornecida: 153.513 batidas, nenhuma antes de 2000 ou a partir de 2100.
- Aplicativo aceita até 48 horas de atraso. Fora disso, grava a hora do servidor. `app/api/hora_do_aparelho.py:63,141-154`
- Existe porta produtora: regularização externa aceita a data informada e, após confirmação, cria ou corrige a batida sem limite de ano. `app/chamados/views_regularizacao.py:91-133,221`, `app/chamados/services/regularizacao_ext.py:61-70,157,184-189`
- O escritor também não impõe limite de ano. `app/ponto/registro_batida.py:205-232`
- A janela antiga representava “de sempre”. Na base medida, nenhum total da ficha muda. A alteração pode mudar o total em caso alcançável pela regularização. `app/colaboradores/services/detalhe.py:46-52`, `app/ponto/turnos.py:3137-3157`

**3. Os cinco pontos da fila anterior.**

- **SEGURA:** Último acesso reaparece, contrariando o “Nada mais muda” do aval. `app/templates/colaboradores/partials/painel_colaborador.html:159-164`
- **FILA:** censo. Conferi em memória, com o mesmo contador, 129 antes e 128 depois. A peça retira exatamente uma leitura. A divergência restante já existia na base de 141. Origem histórica [nao verificado]. `bin/esmeril_batida_censo.py:228-271`, `bin/esmeril_batida_censo_de_hoje.txt:4,66`
- **FILA:** existe teste ORM do texto Instalado. Prova visual específica e canais simultâneos continuam pendentes. `app/colaboradores/tests/test_gaveta_da_ficha.py:94-114`
- **SEGURA:** o aval exige registrar a quantidade de pessoas afetadas pelo Vincular. A divergência está provada, mas a quantidade segue [nao verificado]. `app/colaboradores/views.py:120-122`
- **FILA:** metadados Git [nao verificado].

A classificação segue o PRINCIPIO, especialmente regressão, entrega obrigatória e prova por porta de produção. `CLAUDE.md:166-173`

## 01/01 22:53 · sessao 8c058445bf3e · ENTRADA-LOTE69-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente; medir os saldos e respeitar os cortes | onde: app/docs/BACKLOG.md:2953

O BACKLOG da cópia está deslocado uma linha em relação ao anexo. Uso a numeração do anexo na tabela e a da cópia nas referências. O arquivo `x_1_linhas.md`, os laudos de `logs/` e a confirmação independente do hash estão [nao verificado].

**Regra comum:** menos de dez pessoas, sem dinheiro exportado errado, sai por lista ao DP ou aviso. Sem dano demonstrado, fecha. Teto dos fechamentos: zero voltas. Alterar motor v2, gravado exportado, escala ou vínculo exige `!`. CLAUDE.md:255–289,193–196; app/docs/CORTES.md:1208; app/docs/LEIS.md:67,124.

### Fecho e respostas da entrada

Os exemplos históricos abaixo têm a data da respectiva medida. Ocorrência em produção hoje, salvo quando expressamente indicada, [nao verificado]. As consultas B estão após a tabela.

| BACKLOG anexo / item | Saída | Motivo | Estado atual, prova, medida, cruzamento e teto |
|---|---|---|---|
| 2936 HE-MAPA | JA FAZ | Lavrador reconfere vigentes antes de publicar. | Arquivada 18/12. `_publicar_lote` relê e repete se mudou. Segundo cron virou vigia. [nao medido]. app/docs/BACKLOG.md:2935; app/ponto/services/he_pendente_lavrado.py:186–233; app/config/crons.py:1718–1733. B1. |
| 2939 RETRATO, idade | JA FAZ | Tela informa horário do lote e da relavra. | app/templates/ponto/gestao_he.html:53–56; app/ponto/views.py:946–980. A view cruza o livro dos toques. B1. |
| 2939 RETRATO, aviso posterior | FECHAR | Falta comprovar dano atual do aviso ausente. | Em 18/11, retrato das 04:37 mostrou col830, 15/11, 06:50–18:53, 713 min sem decisão contra zero no espelho. Aviso específico ainda falta. app/docs/RELATO-ARQUIVO.md:48549; app/docs/BACKLOG.md:2938. Divergência real vai ao DP. B1. |
| 2947(a) IRMÃ | JA FAZ | Irmã única reconhecida pelo elo de origem. | No ar 22/12, 50 perguntas de 27 pessoas, três voltas cumpridas. Uma irmã deixa de conflitar, duas mantêm conflito. app/docs/BACKLOG.md:2984; app/chamados/services/validacao.py:1502–1546. B2. |
| 2947(b) DECLARADO | JA FAZ | Plantio novo respeita a hora declarada. | Complemento arquivado 18/12, legado sem célula conserva S139. Em 12/11, 62 de 152 divergiam, 31 acima de 30 min. app/docs/BACKLOG.md:2663,2990; app/chamados/services/materializacao.py:758–831; app/docs/RELATO-ARQUIVO.md:46540. B3. |
| 2947(c) LÂMPADA | FECHAR | Arquivada sem caso comprovado. | Juiz já consulta lâmpadas da ata, inclusive duas pausas. app/docs/BACKLOG.md:2985; app/chamados/juizes.py:1031–1103. REGISTRO-LIMPO só admite retorno com caso real, app/docs/CORTES.md:1094. B4. |
| 2948 INTERVALO, passivo | LISTA AO DP | Nove pessoas, nenhuma exportada, decisão já tomada. | Chamado 40588, dia 20/11, emissão 23/11 12:36 com pausa 11–12, regeneração 12:42 sem pausa: duas perguntas contra zero. Sonda 28/11: 88/2.403. Em 20/12: 54 perguntas, 9 pessoas, 31 dias. Fechada 01/01 07:30, volta se superar dez. app/docs/BACKLOG.md:2947,2953; app/docs/RELATO.md:4999. B5. |
| 2948 INTERVALO, cura | ESPERA PALAVRA | Regeneração pertence à RAIZ da disputa. | A dona genérica ainda aguarda palavra após censo, teto proposto duas voltas. app/docs/BACKLOG.md:2173; app/ponto/portas/celula.py:144; app/docs/PROMPTS.md:2942,3411. Literal correspondente em CORTES [nao verificado]. **Autoriza reavaliar as perguntas após regeneração, pelo juiz existente, depois do censo?** |
| 2969 OPUS 1 | FECHAR | Consultas repetidas, custo abaixo do teto. | Persiste carga por dia. Em 18/12, 180 dias levaram 14,6–18,2 s na sombra, teto 30 s. app/ponto/services/ausencia.py:294–310; app/docs/RELATO.md:17169. B6. |
| 2969 OPUS 2 | FECHAR | Travas existentes, espera prejudicial sem medida. | Empresa e colaborador permanecem travados durante consulta. Cruza HAIKU em app/core/views_ia.py:1083–1093; app/ponto/services/ausencia.py:118–128,506. B7. |
| 2969 OPUS 3 | JA FAZ | Resolver acumula e entrega aviso do lote. | Teste prevê 27 e 29/10 às 08h, três dias resolvidos e um aviso. app/ponto/views.py:3680,3719–3722; app/ponto/tests/test_aviso_abono_portas_f2.py:434–460. Cruza livro dos toques em `views.py`. B6. |
| 2969 OPUS 4 | JA FAZ | Teste cobre ausência com fim nulo. | Teste 27/10 às 08h cobre dia único e casos abertos de 14 e 16/12. app/ponto/tests/test_aviso_abono_portas_f2.py:180–198; app/ponto/turnos.py:3056–3071. B8. |
| 2969 OPUS 5 | JA FAZ | Vigia semanal tem alcance deliberado. | Lê exclusivamente semana anterior. app/ponto/services/vigia_ausencia.py:50–75; app/ponto/tests/test_a6_vigia_familia_ausencia.py:199–233; app/docs/LEIS.md:96. B9. |
| 2969 OPUS 6 | FECHAR | Falha possível, contador derrubado sem ocorrência medida. | Uma exceção pode impedir retorno dos oito contadores. app/ponto/services/vigia_ausencia.py:61–64,243–250; app/api/views_mensageria.py:1436. B10. |
| 2969 OPUS 7 | FECHAR | Diferença de ocorrências sem dano comprovado. | Mesmo número com pessoas diferentes mantém assinatura. APIs descartam ocorrências. app/pautas/semanal.py:245–255; app/api/views_mensageria.py:1437–1446,2240–2249. B11. |
| 2969 OPUS 8 | FECHAR | Rótulos internos velhos, contadores efetivos presentes. | app/api/views_mensageria.py:1421–1446; mensageria/nucleo/ferramentas.py:1675–1690. B12. |
| 2969 OPUS 9 | FECHAR | Omissão documental específica sem laudo disponível. | Leitores atuais em app/ponto/views.py:2436,2625,2859,2910,3067; app/core/views_ia.py:1093. Quais quatro foram omitidos [nao verificado]. B12. |
| 2969 OPUS 10 | FECHAR | Literal registrado, separação documental sem dano funcional. | Aval 03/12 11:45 indexado em app/docs/PROMPTS.md:3418. Golden case ficou em registro; obra do aviso fechada em app/docs/BACKLOG.md:2967. Literal no CORTES [nao verificado]. B12. |
| 2970 G2 1 | FECHAR | Sucesso incorreto demonstrável, ocorrência real sem medida. | Cenário do teste de 04/11: uma falta bloqueada, zero aprovadas, resposta `ok=True`; correto informar recusa. app/ponto/views.py:2426–2457; app/ponto/tests/test_aviso_abono_portas_f2.py:287–294. Cruza livro dos toques em `views.py`. B13. |
| 2970 G2 2 | FECHAR | Mensagem sobrescrita, uso prejudicado sem medida. | Exemplo estático: dois retornos separados por 899 ms, aparece só o último; deveriam aparecer dois. app/templates/ponto/ausencias.html:183–186,288–293. Cruza aparência/PILULA-UMA-MEDIDA, app/docs/CORTES.md:4848–4867. B12. |
| 2970 G2 3 | FECHAR | Fixture direta não comprova defeito do produto. | Estado de férias sem agendamento preparado diretamente no teste. app/ponto/tests/test_aviso_abono_portas_f2.py:93,287–294. B12. |
| 2970 G2 4 | FECHAR | Duplicata do OPUS 1. | Mesma carga, mesma medida e mesma sonda. app/docs/BACKLOG.md:2968–2969. B6. |
| 2971 O50 | FECHAR | Obra-mãe encerrada expressamente pelo Ronald. | A cópia gera pela vigência e janela corrente, sem ramo específico para dia pós-demissão adiado. app/ponto/portas/celula.py:1673–1707; app/ponto/management/commands/gerar_celulas.py:293–350. As 214 células de quatro pessoas foram para o DP em 23/12; classe do adiamento [nao medido]. app/docs/CORTES.md:1168–1175,1615–1617. B14. |
| 2974 DESCANSO | ESPERA ! | Motor depende de autorização nova. | Col174, 14/11, 02–03h: desconto duplicado, −60 min trabalhados e −68,6 noturnos. Col474, 17/12, 21–22h: −60 min. Guarda atual já exclui pausa reconhecida pelo turno. app/docs/RELATO.md:979–980,14524; app/ponto/motor_calculo_v2.py:2194–2256. Cruza O280 e juiz de turno. Teto proposto uma volta. B15. |
| 2975 COMP10 | ESPERA ! | Medida obrigatória antes de qualquer recálculo autorizado. | B1 mediu 11 e 12, respectivamente 130 pessoas/406 dias e 137/404. Comp10 [nao medido]. Foi paga manualmente. app/docs/RELATO.md:14443,14518; app/docs/CORTES.md:1528,3767. Cruza motor/O280, teto de construção zero. B15. |
| 2976 HJ 1 | JA FAZ | Retirada dos quatro cards foi pedido expresso. | 20/12, 719 pessoas elegíveis, sem medida de uso perdido. Saldo próprio permanece acessível por URL. Comentário velho em app/templates/base.html:256; app/ferias/views.py:108–130; app/colaboradores/views.py:2235–2245; app/docs/RELATO.md:5066,5594. B16. |
| 2976 HJ 2 | FECHAR | Teste passa sem exercer a porta. | POST em `/ferias/solicitar/` inexiste. Uma solicitação inicial continua uma; o teste não verifica a resposta. app/ponto/tests/test_fluxos.py:150–168; app/ferias/urls.py:5–28. B17. |
| 2976 HJ 3 | FECHAR | Lacuna de teste sem regressão comprovada. | Comparação literal aceita um link restaurado com query string. app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:25–55. B12. |
| 2977 VÍNCULO 1 | FECHAR | Consulta repetida sem prejuízo medido. | Dois dias com turno produzem duas consultas de flips. app/colaboradores/services/calendario.py:870–874; app/ponto/services/flip_batida.py:132–142. B18. |
| 2977 VÍNCULO 2 | FECHAR | Teste incompleto, juiz de vigência existente. | app/colaboradores/tests/test_drawer_caracterizacao.py:281–327; app/colaboradores/services/drawer.py:129–143; app/escala/alimentacao.py:248–308. B19. |
| 2977 VÍNCULO 3 | FECHAR | Custo medido, sem regressão. | 20/12, cinco pessoas de maior histórico, 85–169 ms na janela de 40 dias. Só revisitar se crescer. app/docs/RELATO.md:4995,5004; app/colaboradores/services/drawer.py:74–83. B18. |
| 3001 CÉLULA, trilha | FECHAR | Falha possível, registro histórico de zero ocorrências. | `evento_kw` pode retornar `None` e deixar a escrita sem trilha, contrariando L-007. Em 17/12 02:35, zero mensagens de falha desde 14/12 08:19, sonda limitada. app/ponto/portas/celula.py:467–488; app/core/observ.py:94–110,151–163; app/docs/RELATO.md:15074; app/docs/LEIS.md:65. B20. |
| 3001 CÉLULA, juiz/recálculo | FECHAR | Exceções ainda engolidas, impacto sem prova. | Ramo comum registra falha e continua. app/ponto/portas/celula.py:581–591,603–608. Alterar dado real ou exportada exige `!`. B20. |
| 3002 REVERSÃO | FECHAR | Colisão estática, nenhuma perda real demonstrada. | Duas corridas às 10:10:01 e 10:10:59 produziriam um arquivo em vez de dois. Precisão de minuto e abertura em `w` antes do NO_OP persistem. app/escala/management/commands/censo_fase_12x36.py:398–423. B21. |

**Cortes ainda relevantes:** REGISTRO-LIMPO, de 18/12, permite reabrir arquivados sem prova mediante caso real (app/docs/CORTES.md:1094). TRES-RESPOSTAS encerrou a O50 sem construção em 23/12 (1615). A-12-SAI-DO-CAMINHO, de 28/12, eliminou o prazo da 12, conservou o `!` do motor (3400–3410). O ESMERIL-V2-DISPARO, de 29/12, liberou leitura e exige outra palavra para cada nova fatia da sua auditoria (3746–3752). CURA-DE-FASE-1800 reserva a execução ao Ronald, comp11/2026 (965). Esses cortes não têm liberação automática pelo calendário.

### B — Consultas de leitura para 12/2026 e 01/2027

Todas as sondas usam, para cada `(m,a) in [(12,2026),(1,2027)]` e `e in Empresa.objects.all()`, `i,f=janela_fechamento(m,a,e)`. Contagem `N(D)=(len({c for c,d in D}),len(D))`, sendo `D` um conjunto de pares colaborador/dia. Isso respeita a competência da empresa. app/ponto/janelas.py:66–69; app/colaboradores/models.py:46,323. **Resultados atuais [nao medido]**. As sondas de exposição indicadas abaixo precisam de confirmação causal antes de significarem pessoas prejudicadas.

| B | Consulta ou sonda mínima, sem escrita |
|---|---|
| B1 | `L=he_pendente_lavrado; r,h=L.ler(e,m,a); s=L.apurar(e,m,a,decisoes=L._decisoes_da_janela(e,i,f))`. Mapear ambos por `(c['colab'],d['data']):(d['minutos'],d['estado'])` em `r['colabs']/c['dias']`. Contar chaves com valores diferentes e delta de minutos. Sem retrato, registrar ausência. Sonda de idade: `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),regenerada_em__gt=h).values_list('colaborador_id','data')`. Deploy posterior não é recuperável desse modelo. app/ponto/services/he_pendente_lavrado.py:98–183,217,313–322; app/escala/models.py:1976–2026. |
| B2 | `Q=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f),motivo__in=('intervalo_saida','intervalo_volta'),respondida_em__isnull=False)`. Aplicar `classe_do_lote(p)`; contar a classe `LOTE_A` com exatamente uma batida apurável próxima do `_slot_esperado(p)` reconhecida por `sao_metades_irmas_do_intervalo`, conforme o predicado da própria função. app/chamados/services/validacao.py:1502–1546; app/chamados/models.py:3037–3076. |
| B3 | `B=Batida.objects.filter(colaborador__empresa=e,pergunta_origem__data_evento__range=(i,f),pergunta_origem__motivo__in=('intervalo_saida','intervalo_volta'),retratada_em__isnull=True).select_related('pergunta_origem')`; `D={(b.colaborador_id,b.pergunta_origem.data_evento) for b in B if divergencia_declarado_x_gravado(b.pergunta_origem,b.timestamp,b.tipo)}`. Separar legado sem célula. app/ponto/models.py:26–49,72; app/chamados/services/materializacao.py:820–831. |
| B4 | Em `Q` de B2, removendo o filtro de resposta, contar `D={(p.colaborador_id,p.data_evento) for p in Q if pergunta_viva(p) and fato_do_marco_no_espelho(p) is True}`. Candidatos para conferência, causa original da sonda28 [nao verificado]. app/chamados/juizes.py:963,1031–1103. |
| B5 | `Q` de B2 sem filtro de resposta, `select_related('celula__escala_geradora__tipo_escala','disputa')`. Filtrar `pergunta_viva(p)`. Estratos: célula ausente; célula com `not any(((p.celula.dna or {}).get('marcos') or {}).get(k) for par in CelulaDia.PARES_PAUSA_DNA for k in par)`; escala geradora com `tipo_escala.intervalo_indenizavel=True`. Contar perguntas e `N({(p.colaborador_id,p.data_evento)})` separadamente. app/chamados/models.py:3037–3058; app/escala/models.py:164,1133,1950,1985; app/chamados/juizes.py:963. |
| B6 | `A=ausencias_vigentes(i,f).filter(colaborador__empresa=e,status='aprovada')`; `P={(a.colaborador_id,d) for a in A for d in datas_de_abono_com_batidas(a,inicio=i,fim=f)}`. Para custo por dia, usar `dias_da_ausencia(a.tipo,a.data,a.data_fim,i,f)` nos abonos elegíveis ao juiz. Medir duração e SELECTs da função real. app/ponto/models.py:753–835,860; app/ponto/services/ausencia.py:294–310; app/ponto/turnos.py:3056,3629–3651. |
| B7 | B6, restringindo `A` por `pk__in=LogAuditoria.objects.filter(acao='ia_lancou_ausencia',modelo='Ausencia').values_list('objeto_id',flat=True)`. Conta lançamentos expostos, espera por trava não registrada [nao verificado]. app/core/models.py:349–370; app/core/views_ia.py:1090–1093. |
| B8 | B6 com `A.filter(data_fim__isnull=True)`, separando `TIPOS_EM_ABERTO`. app/ponto/models.py:753–766; app/ponto/turnos.py:3056–3071. |
| B9 | B6, por ocorrência `(a,d)`, filtrar `a.aprovada_em > timezone.make_aware(datetime.combine(d+timedelta(days=7-d.weekday()),time(8,42)))`. Conta aprovações posteriores à segunda-feira da vigia. app/ponto/models.py:823–835; app/config/crons.py:816; app/ponto/services/vigia_ausencia.py:54–55. |
| B10 | Iterar `A` de B6 e capturar exceção individual de `datas_de_abono_com_batidas`, contando pessoa e dias abrangidos pela ausência que falhou. Falha histórica [nao verificado]. app/ponto/services/vigia_ausencia.py:61–64. |
| B11 | Avaliar `_contador_abonos_em_dias_trabalhados(segunda)` em semanas consecutivas das competências. Quando `n` for igual e conjuntos `(ausencia_id,data)` divergirem, resolver IDs por `Ausencia.objects.filter(pk__in=ids).values_list('pk','colaborador_id')` e contar os pares. Histórico exato das ocorrências descartadas [nao verificado]. app/ponto/services/vigia_ausencia.py:50–75; app/pautas/models.py:83–104. |
| B12 | Rótulo, documentação, mensagem de navegador e lacuna de teste não têm ocorrência persistida nesses modelos. Sonda mínima é leitura dos oito leitores ou reprodução dos cenários dos testes respectivos. Contagem exata de pessoas/dias [nao verificado]. | [nao verificado]
| B13 | `A=ausencias_vigentes(i,f).filter(colaborador__empresa=e,status__in=ABERTAS)`; `D={(a.colaborador_id,d) for a in A if not gate_aprovacao_ausencia(a,False)[0] for d in dias_da_ausencia(a.tipo,a.data,a.data_fim,i,f)}`. Mede faltas bloqueadas, não tentativas de lote só bloqueado. app/ponto/services/ausencia.py:946; app/ponto/views.py:2425–2457; app/ponto/models.py:753–835. |
| B14 | Para `c` em `esta_desligado(lote=Colaborador.objects.filter(empresa=e,data_demissao__isnull=False))`, obter `dia_das_batidas(c,i,f).values()`. Contar `D={(c.pk,d)}` se `i<=d<=f`, `d>c.data_demissao`, `not CelulaDia.objects.filter(colaborador=c,data=d).exists()` e fora de `_janela_default(date(2027,1,1))`. Separar competências guardadas por `competencia_fechada_para_celula(e.pk,m,a,c.pk)`. Mede classe sem célula; causa histórica da trava [nao verificado]. app/colaboradores/models.py:323–327; app/ponto/turnos.py:3170–3198; app/escala/models.py:1976–1985; app/folha/export.py:772–802. |
| B15 | Para `c in Colaborador.objects.filter(empresa=e)`, `r=autoridade_do_periodo(c,i,f).resultado`; `dias={t.data_turno for t in turnos_do_colab(c,i,f) if any(timezone.localtime(z).date()>t.data_turno for _,z in intervalos_do_turno(t))}`; `D={(c.pk,r.dia_da_jornada[id(p)]) for p in r.periodos if p.pausa_pre_assinalada_min is not None and r.dia_da_jornada[id(p)] in dias}`. Repetir na comp10. DIFF de minutos main × B1 exige referência B1, indisponível [nao verificado]. app/ponto/services/espelho.py:1057; app/ponto/turnos.py:499,1993; app/ponto/motor_calculo_v2.py:267,325. |
| B16 | Exposição ao login web: `LogAuditoria.objects.filter(modelo='User',acao='login',usuario__colaborador__empresa=e,usuario__colaborador__perfil='colaborador',criado_em__date__range=(i,f)).annotate(d=TruncDate('criado_em')).values_list('usuario__colaborador__pk','d')`. Visita ao saldo frustrada não é registrada [nao verificado]. app/core/views.py:54–81; app/core/models.py:349–370; app/colaboradores/models.py:353–354. |
| B17 | `SolicitacaoFerias.objects.filter(colaborador__empresa=e,data_inicio_desejada__range=(i,f),status='pendente').values('colaborador_id','data_inicio_desejada').annotate(n=Count('pk')).filter(n__gt=1)`. Conta duplicatas existentes, não falsos verdes do teste. app/ferias/models.py:467–495. |
| B18 | Para cada `c` da empresa, `D={(c.pk,t.data_turno) for t in CargaDaJanela([c],i,f,dias_anteriores=1).turnos(c,ate=agora) if i<=t.data_turno<=f and t.batidas}`; medir duração da leitura real do painel. Uso histórico do painel [nao verificado]. app/colaboradores/services/calendario.py:469–489,870–874; app/ponto/turnos.py:3438. |
| B19 | `vinculos_dos_dias((c.pk,d) para cada c e d da janela)`; contar pares com vencedor `v.tipo_escala.tipo_ciclo=='personalizado' and not v.tipo_escala.horarios_por_dia`, destacando colaboradores com essa classe em todos os dias. Mede exposição da fixture. app/escala/alimentacao.py:354–379; app/escala/models.py:175,261,1130–1135. |
| B20 | Exposição `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),regeneracoes__gt=0).values_list('colaborador_id','data')`. Para cada célula regenerada, procurar trilha `LogAuditoria` com `acao='regenerar_celulas_vinculo',modelo='EscalaColaborador',objeto_id=cel.escala_geradora_id`, instante e intervalo correspondentes. Ausência é suspeita, pois a trilha é agregada. Número exato de falhas [nao verificado]. app/escala/models.py:1985–2028; app/core/models.py:349–370; app/ponto/portas/celula.py:470–484. |
| B21 | Colisão de nomes de arquivos não é fato de modelo. Sonda mínima: confrontar horários e conteúdo das reversões existentes por minuto, sem executar `--curar`. Perda histórica [nao verificado]. app/escala/management/commands/censo_fase_12x36.py:381–423. |

O aviso de abono teve medida de alcance em 19/12 às 02:55: comp11, 37 pessoas/53 dias; comp12, 18 pessoas/20 dias. Resolver e Haiku, zero naquela medida. Os números não identificam dano dos itens da fila do verificador. app/docs/RELATO.md:6260.

**Nenhuma obra independente abre.** Os casos financeiros ficam sujeitos às autorizações já registradas, as perguntas órfãs seguem a dona RAIZ e a lista ao DP. Não há pedido de construtor elegível neste lote. CLAUDE.md:263–289; app/docs/BACKLOG.md:2173,2953; app/docs/CORTES.md:3400–3410.

## 01/01 22:51 · sessao fec1a4dd9116 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir exposição do nome e preservar o digitado | onde: app/colaboradores/views.py:3318

**Bloqueios**

1. A supervisão recebe permissão para regularizar, mas sua visibilidade é limitada à empresa. A view busca qualquer colaborador e agora exibe seu nome no título e na confirmação. A gaveta já respeita esse recorte. `app/colaboradores/mixins.py:258-262,395-397`, `app/colaboradores/views.py:3300,3318,3344`, `app/templates/colaboradores/regularizar.html:5`.
2. Uma observação digitada com espaços nas pontas perde esses espaços na recusa. O `.strip()` serve ao gravado antigo, mas o formulário recebe o texto já aparado. `app/colaboradores/views.py:3323,3340`, `app/templates/colaboradores/partials/_form_regularizar.html:12`.

**Conferência**

- **Painel e pendências.** Ambos abrem a mesma gaveta por `fetch`. O Referer é a página que os contém, com sua consulta. O placar prova a volta a `/colaboradores/vincular/?estado=pendentes`, com menu e confirmação. `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/pendencias_disputa.html:10`, `app/templates/core/_drawer_generico.html:29`, `app/chamados/tests/test_regularizacao_criar_view.py:62-79`.
- **Lista.** Abre pelo link publicado. O endereço `/escala/cadastro-x-realidade/?assinatura=C9&pagina=2` sobrevive inteiro à volta, conforme o teste. `app/templates/escala/cadastro_x_realidade.html:31`, `app/chamados/tests/test_regularizacao_criar_view.py:66-79`.
- **Diagnóstico.** Publica a mesma porta. Com Referer interno, volta à página de origem com a consulta. Com origem ausente ou externa, volta ao Início. `app/ponto/services/diagnostico_escala.py:221-224`, `app/core/respostas.py:80-95`.
- **Duas recusas.** O envelope original é herdado e o Voltar continua apontando para a primeira origem. Cada recusa do teste conserva o envelope. `app/core/templatetags/nav_extras.py:63-70`, `app/colaboradores/views.py:3320`, `app/chamados/tests/test_regularizacao_criar_view.py:104`.
- **Recarregar.** Reenviando o mesmo POST, conserva a origem. Um GET novo depende novamente do Referer. Comportamento efetivo no navegador [nao verificado]. `app/core/respostas.py:38-48,80-88`.
- **Gravado.** Dia sem hora continua gerando item com horas `None`. Hora sem dia continua ignorada. Listas desiguais mantêm o pareamento por posição, a ordem e as horas ausentes. `app/colaboradores/views.py:3324-3329`, `x_1_peca.patch`.
- Espaços continuam aparados antes do escritor. Categoria desconhecida impede a chamada. Motivo vazio continua permitido. Colaborador, autor, categoria, motivo e itens chegam ao mesmo escritor transacional. `app/colaboradores/views.py:3322-3337`, `app/chamados/services/regularizacao_ext.py:234-260`.
- **Datas e horas tortas.** `ValueError` da conversão é capturado, incluindo dia impossível e hora 25:00. A recusa escapa o texto pelo template Django, sem `safe`. `app/colaboradores/views.py:3326-3334`, `app/templates/colaboradores/regularizar.html:6`.
- Categoria desconhecida fica sem opção selecionada. Datas e horas inválidas aparecem no motivo da recusa, mas sua permanência nos controles nativos do navegador está [nao verificado]. `app/templates/colaboradores/partials/_form_regularizar.html:7-20`.
- **Endereço externo.** O Voltar e o redirecionamento usam o mesmo validador de destino, que rejeita host externo. `app/core/respostas.py:51-71,88-95,186-192`.
- **Gaveta.** Conserva o desenho e o botão `+ dia`. O único montador de produção usa `contexto_drawer`, que fornece a linha vazia. `app/templates/colaboradores/partials/_form_regularizar.html:14-26`, `app/colaboradores/services/drawer.py:161`, `app/colaboradores/views.py:3302-3303`.
- **Selo.** Migração justificada pelo sucesso via `resposta_acao` com `volta_padrao`. Permanecem as 75 identidades e as guardas dos desvios. `app/core/tests/test_selo_volta_ao_contexto.py:59,72,639-663`.
- **Testes antigos.** As asserções de criação, chamado, dois itens e permissão foram preservadas. O 403 continua igual. `app/chamados/tests/test_regularizacao_criar_view.py:38-55`, `app/colaboradores/views.py:3316-3317`.
- **Placar.** 415 testes nas duas rodadas, um pulado. Os 15 defeitos plantados foram detectados. `x_5_placar.txt:1-17`. [nao verificado]
- **Teto.** Pelo patch fornecido, produto 39/40 e testes 59/70. Nenhum arquivo do Proibido atingido. `x_7_construtor.md:20-27`, `x_1_peca.patch`. [nao verificado]

**Fila**

1. Diagnóstico da escala publica o endereço pela API. A abertura real pelo consumidor ficou [nao verificado]. `app/api/views_mensageria.py:2025-2027`.
2. Prova visual das três entradas, nas duas resoluções e por teclado, [nao verificado].
3. Hora impossível numa linha sem data continua ignorada, inclusive junto de outro dia válido. Preserva a gravação antiga, mas merece definição no aval. `app/colaboradores/views.py:3327-3329`.
4. Envelope apontando a um parcial interno continua admissível. Falta prova desse caso pelas entradas normais. `app/core/respostas.py:80-118`.
5. Numstat real e mensagem do commit, frase a frase, [nao verificado]. A cópia não contém metadados Git. [nao verificado]

## 01/01 22:51 · sessao 402534d082de · - · - · origem=Ronald (tmux)

- **2936 – FECHAR.** Fechamento registrado em `app/docs/BACKLOG.md:2935`. O lavrador confere novamente as decisões vigentes antes de publicar e repete se mudaram (`app/ponto/services/he_pendente_lavrado.py:186-233`). O segundo cron virou vigia em 24/11 (`app/ponto/management/commands/recusar_ponta_pequena.py:9-22`; `app/config/crons.py:1718-1733`). Ocorrência atual [nao medido].
- **2939 – JA FAZ parcialmente.** Data/hora do lote e relavra individual aparecem (`app/templates/ponto/gestao_he.html:53-56`); aviso específico de pouso/escala posterior [nao verificado]. Caso histórico col830, 15/11, 06:50–18:53, retrato mostrou 713 min e espelho zero (`app/docs/RELATO-ARQUIVO.md:48549`). Sonda de leitura: por empresa e janela, comparar `L.ler(e,m,a)[0]` com `L.apurar(e,m,a,decisoes=L._decisoes_da_janela(e,i,f))`, por par colaborador/data e minutos; comparar `CelulaDia.regenerada_em` ao carimbo do lote (`app/escala/models.py:1976-2026`). Cruza `app/ponto/views.py:946-980` com livro dos toques.
- **2947a – JA FAZ.** Pousada 22/12, 50 perguntas/27 pessoas e três voltas (`app/docs/BACKLOG.md:2984`). `classe_do_lote` aceita somente irmã única por elo de origem (`app/chamados/services/validacao.py:1502-1546`). **2947b – JA FAZ** para novos atos com célula; legado sem FK conserva S139 (`app/chamados/services/materializacao.py:758-781`). Complemento de sonda arquivado (`app/docs/BACKLOG.md:2990`); linha geral mede (`:2663`). **2947c – FECHAR**, sem prova ou caso (`:2985`). Para medir b, filtrar `Batida.objects.filter(colaborador__empresa=e,pergunta_origem__data_evento__range=(i,f),pergunta_origem__motivo__in=('intervalo_saida','intervalo_volta'),retratada_em__isnull=True).select_related('pergunta_origem')` e aplicar `divergencia_declarado_x_gravado(p,b.timestamp,b.tipo)` (`materializacao.py:821-831`; `app/ponto/models.py:26-78`).
- **2948 – LISTA AO DP.** Caso 40588, perguntas emitidas 23/11 12:36, DNA 07–11/12–19, regeneração 12:42, sem pausa, duas perguntas indevidas contra zero correto (`app/docs/RELATO-ARQUIVO.md:57271`). Em 20/12 foram 54 perguntas/9 pessoas/31 dias, zero exportado (`app/docs/RELATO.md:4999`). Passivo específico fechado em 01/01 (`app/docs/BACKLOG.md:2953`); RAIZ genérica ainda ESPERA PALAVRA para reavaliar perguntas após censo, teto proposto duas voltas (`:2173`). Cortes indexados `app/docs/PROMPTS.md:2942,3411`; literal em CORTES [nao verificado]. Consulta `PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f),motivo__in=('intervalo_saida','intervalo_volta'),celula__isnull=False).select_related('celula__escala_geradora__tipo_escala','disputa')`; aplicar `pergunta_viva(p)` e estratificar célula sem pares em `dna['marcos']` ou `celula.escala_geradora.tipo_escala.intervalo_indenizavel` (`app/chamados/juizes.py:963`; `app/chamados/models.py:3037-3073`; `app/escala/models.py:164,1133,1950-2026`).
- **2974 – ESPERA ! e lista ao DP.** Col174, 14/11, pausa 02–03, menos 60 min trabalhados e 68,6 noturnos; col474, 17/12, pausa 21–22, menos 60 trabalhados (`app/docs/RELATO.md:979-980,14524`). Uma pessoa, um dia, zero no TXT da 12, quatro dias de três pessoas a conferir (`:943`). Corte TETO-PAUSA-BATIDA recusa ! para descanso (`app/docs/CORTES.md:1259`); A-12-SAI retira prazo, conserva ! (`:3400-3410`); DIA congelada e dívida do v2 destinada ao v3 (`:3691-3707,3750`). Guarda atual já rejeita novo desconto quando o juiz reconhece a pausa batida do turno (`app/ponto/motor_calculo_v2.py:2194-2256`). Caso atual [nao verificado]. Teto uma volta conforme `RELATO.md:943`.
- **2975 – ESPERA ! para recálculo, medida sem obra.** Exige comparação antes de recalcular a 10 (`app/docs/RELATO.md:14518`). Baseline b1 mediu apenas 11/12, respectivamente 130/406 e 137/404 pessoas/dias (`:14443`). Corte `MANHA-SEIS-RESPOSTAS-2912-0645`, item 3, deixa porta da 10 como está por pagamento manual (`app/docs/CORTES.md:3767`). Comparação entre código anterior e atual [nao verificado], cópia anterior indisponível.
- **B motor 2974/2975:** por colaborador de cada empresa, `aut=autoridade_do_periodo(c,i,f)`; `D={t.data_turno for t in turnos_do_colab(c,i,f) if any(timezone.localtime(z).date()>t.data_turno for _,z in intervalos_do_turno(t))}`; contar pares `(c.pk,aut.resultado.dia_da_jornada[id(p)])` onde `p.pausa_pre_assinalada_min is not None` e dia pertence a D. Sonda da classe, sem escrita (`app/ponto/services/espelho.py:997,1057`; `app/ponto/turnos.py:499,1993`; `app/ponto/motor_calculo_v2.py:267,325`). Usar janela por empresa `janela_fechamento(m,a,e)` (`app/ponto/janelas.py:66`), para 12/2026, 01/2027 e 10/2026 na última linha. Contar pessoas e pares únicos; diferença monetária requer confronto com referência anterior pela mesma autoridade.

## 01/01 22:50 · sessao 0695de3cc055 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: um bloqueio procede | proximo: C, subir só o apóstrofo | onde: app/templates/ponto/espelho.html:206

**1. Mesma classe? NÃO.**

- Anterior: “O ouvinte do posto não devolve o foco”. `x_1_leitura_anterior.md:5`.
- Atual: “Falta aguardando decisão fica amarela no Espelho”. `x_2_leitura_de_agora.md:5`.
- A pendência da cor já aparecia na fila anterior, sem bloquear aquela leitura. `x_1_leitura_anterior.md:23`.

**2. Os dois bloqueios**

- **Falta aguardando decisão — defeito real.** Antes, o Espelho mostrava laranja (`#9a3412`, fundo `#ffedd5`) com “Falta (Aguardando decisao do DP)”. A peça passa a aceitar o amarelo do juiz, contrariando T-1. `app/templates/ponto/espelho.html:206`, `app/ponto/models.py:712`, `app/ponto/services/dia_decidido.py:475-481`, `x_3_contrato.md:44`.
- **Atraso aprovado — comportamento previsto.** T-1 inclui expressamente atrasos e saídas antecipadas que descontam o dia inteiro. `x_3_contrato.md:44`.
- Antes, esse atraso aparecia laranja (`#c2410c`, borda `#fdba74`), com “Atraso” no chip e “Atraso (desconta …)” no título. Com a peça, fica vermelho. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/ponto/catalogo/ausencias.py:90,144`, `app/ponto/services/dia_decidido.py:48,255-257`.
- Quantidade de pessoas atingidas pela regressão da pendência [nao verificado].

**3. DECIDIDO PELA LEI: C | contestável**

- A LEI-AKITA 2 e 4 manda ler a autoridade existente. O juiz já distingue ausência decidida de pedido pendente. `CLAUDE.md:14-21`, `app/ponto/services/dia_decidido.py:474-488`.
- **A não cabe:** existe regressão de tela e descumprimento de T-1. `CLAUDE.md:167-168`.
- **B não cabe:** seriam duas substituições de linha, dentro do teto numérico de produto. Porém, a construção inicial e a volta única prevista já ocorreram. O contrato esgotou suas voltas. `x_3_contrato.md:7,11`, `CLAUDE.md:277-281`.
- O aval extraordinário vale para a fatia 3, especificamente a gaveta da Ausência. Seu alcance não inclui esta peça. `app/docs/CORTES.md:4932,4935,4938,4943`.
- Portanto, reduzir o escopo conforme a ENTRADA-DE-OBRA, item (5). `CLAUDE.md:280-281`.

**Retirar:**

- `app/templates/colaboradores/partials/_calendario_grade.html:110` — restaurar as cores anteriores.
- `app/templates/ponto/espelho.html:206` — restaurar as cores anteriores.
- `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:74,222-230` — retirar somente o import e o RED da cura retirada.

Os dez escapes são independentes da cor. Permanecem em `app/templates/colaboradores/editar.html:234,256,263,288`, `app/templates/colaboradores/gestao_usuarios.html:65,73`, `app/templates/colaboradores/partials/painel_colaborador.html:25`, `app/templates/ponto/_fech_linha.html:3,63` e `app/templates/ponto/flip_fila.html:17`.

**4. Prova**

- Permanecem os cinco mutantes do apóstrofo, t7 a t11. Saem t1 e t13, exclusivos da cor. `x_6_placar.txt:8-15`.
- Refazer os cinco mutantes restantes, os oito grupos `cura_*`, a leitura e a suíte na árvore reduzida. O placar anterior serve como prova histórica. `x_6_placar.txt:1-15`, `CLAUDE.md:175-178`. [nao verificado]
- Resultado na árvore reduzida [nao verificado].

## 01/01 22:50 · sessao 6877a0e2fe47 · - · - · origem=Ronald (tmux)

Abono, linhas do anexo 2969–2970, atuais `app/docs/BACKLOG.md:2968–2969`:

- **JA FAZ:** OPUS 3 e 4. Resolver em lote entrega o aviso e há teste de ausência com fim nulo (`app/ponto/views.py:3680,3719–3722`, `app/ponto/tests/test_aviso_abono_portas_f2.py:180,434`).
- **FECHAR:** OPUS 1, 2, 8, 9, 10 e G2 1–4. Permanecem custos, riscos ou falhas estáticas, sem dano atual medido. OPUS 1 teve custo abaixo do teto de 30 segundos (`app/docs/RELATO.md:17169`).
- **JA FAZ:** OPUS 5, vigia semanal intencional (`app/ponto/services/vigia_ausencia.py:50–75`).
- **ESPERA PALAVRA:** OPUS 6–7, caso sejam mantidos no Esmeril. O corte de 29/12 autoriza somente leitura e exige nova palavra para construir (`app/docs/CORTES.md:3746–3752`). Sem impacto comprovado, cabe fechar pela entrada.

Os predicados, modelos, medidas e cruzamentos específicos foram enviados ao agente principal. O literal 1145 está referenciado em `app/docs/PROMPTS.md:3418`, mas seu arquivo e os dois laudos citados estão ausentes. [nao verificado]

## 01/01 22:50 · sessao c26e2fd4d9d2 · - · - · origem=Ronald (tmux)

| Linha anexo | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2977 | 1 | FECHAR | Consulta repetida, sem dano demonstrado. | calendario.py:874 |
| 2977 | 2 | FECHAR | Lacuna de teste, juiz correto. | drawer.py:131; escala/alimentacao.py:248 |
| 2977 | 3 | FECHAR | 85–169 ms, sem regressão, 20/12. | RELATO.md:4995 |
| 3001 | Trilha/julgamento | FECHAR | Falha possível, ocorrência histórica medida zero. | RELATO.md:15074; celula.py:467–488 |
| 3002 | Reversão | FECHAR | Colisão possível, nenhuma perda medida. | censo_fase_12x36.py:398 |

Teto zero para as entradas encerradas, pela CLAUDE.md:255–283. Em eventual reabertura da regeneração, alteração de dado de escala/vínculo ou competência exportada exige `!` (CLAUDE.md:193–196). O comando de cura permanece reservado ao Ronald, exclusivamente competência 11/2026 (CORTES.md:965).

Consultas e ressalvas detalhadas já enviadas ao agente principal. Nenhum arquivo alterado.

## 01/01 22:48 · sessao b48ba0a5706f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 5 | proximo: devolver ao construtor | onde: app/chamados/views_cobrar.py:468

**Bloqueios**

1. **Validar em lote na Central.** A prévia consulta a fila inteira e o envio valida as referências recebidas sem conferir supervisor. Com A na tela, pode validar gente de B. app/chamados/views_cobrar.py:468,501.
2. **Validar várias na Resolver.** O envelope guarda o recorte da tela, mas a confirmação usa apenas as referências. Se o posto mudar de dono após a oferta, a validação pode alcançar gente de outro supervisor. app/chamados/views_resolver.py:387-412; app/chamados/services/validacao.py:1235.
3. **Fio da Central.** Trocar de A para B atualiza a lista e mantém aberto o fio anterior. O botão de cobrança desse fio continua podendo cobrar a pessoa de A. app/templates/chamados/painel_gestao.html:337-349; app/templates/chamados/partials/modal_fio.html:395; app/chamados/views_cobrar.py:145.
4. **Lista pronta.** Após transferência de pessoa entre postos, a lista lavrada usa o posto antigo e a gaveta usa o atual. Podem divergir no mesmo supervisor até nova lavra. app/chamados/services/resolver_lavrado.py:79; app/chamados/services/resolver.py:60; app/chamados/views_resolver.py:551-565.
5. **Link externo.** A justificativa aponta a Central com `?colab=`, mas a exceção para links externos reconhece `colab_id`. A escolha guardada pode esconder a pessoa apontada. app/templates/ponto/partials/painel_justificativa.html:86; app/chamados/views.py:859.
6. **Gaveta Arquivados.** O navegador envia o supervisor, mas a consulta ignora esse campo. Pode mostrar arquivados de B quando a pílula conta somente A. app/templates/chamados/painel_gestao.html:372; app/chamados/views_arquivar.py:184-200; app/chamados/services/painel.py:215,261.

**Conferências**

- **Cobrar todos:** o mapa de donos é relido no envio, uma vez. Posto que trocou de dono entre prévia e envio sai do recorte. A releitura sob trava reutiliza esse mapa. app/chamados/views_cobrar.py:182-184,91.
- Envelope antigo da Resolver sem `supervisor_id` recebe 403 com “Abra a prévia novamente.” Provados a recusa e o deslocamento de pessoas entre postos. app/chamados/views_cobrar.py:175; app/chamados/tests/test_supervisor_grudado.py:89-106.
- **Arquivar em lote:** usa o supervisor explícito do POST. Provados zero para torto e nove chamados exclusivamente de A. app/chamados/views_arquivar.py:134-141; app/chamados/tests/test_central_supervisor.py:83-85.
- **Gaveta e Validar várias:** o JavaScript envia o supervisor da própria tela, inclusive vazio. app/templates/chamados/partials/_js_resolver_gaveta.html:108-109.
- **Recorte:** vivo e lavrado usam o mesmo aplicador. Sem posto e posto sem dono entram em `sem`. Supervisor inexistente produz zero. app/chamados/services/resolver.py:105-110,171; app/chamados/services/resolver_lavrado.py:146.
- **Sessão:** único escritor da chave exige a marca e valor explícito. A troca do campo e o X emitem essa marca. app/core/filtro.py:75-82; app/templates/core/_filtro_campos.html:36; app/templates/core/_vendo_so.html:5.
- **Links externos:** busca, pessoa, chamado, foco e pauta identificada dispensam a escolha. Gaveta da Folha também. app/chamados/views.py:859; app/chamados/views_resolver.py:441,557-561.
- **Abas e seta:** pedidos normais preservam o recorte explícito. A ida e volta entre centrais consulta a escolha conforme o aval. app/templates/chamados/painel_gestao.html:306,608-618; app/templates/chamados/partials/_js_resolver.html:252.
- **Placar:** as nove execuções de cura passaram. Os 24 defeitos plantados falharam nos testes. x_5_placar.txt:2-36. [nao verificado]
- As conferências antigas alteradas conservam as verificações de contagem, custo, endereços e campos enviados. app/chamados/tests/test_resolver_lista.py:441-447; app/chamados/tests/test_smoke_central_abre_resolver.py:79-87; app/core/tests/test_smoke_resolver.py:152,329.
- **Teto:** a contagem manual do patch fornecido dá 110 linhas de produto e 195 de teste. Restam 40 e 65 para a parte 2. Numstat do commit [nao verificado]. [nao verificado]

**Fila (5)**

1. Número inexistente de até 19 algarismos, inclusive acima do limite do identificador, pode ser guardado com a marca. O recorte continua vazio. app/core/filtro.py:80; app/colaboradores/services/estrutura.py:267.
2. Aplicativo ignora a escolha guardada, mas a Resolver ganhou campo e filtragem explícita também nessa casca. O teste confere sessão e ausência do aviso. app/templates/chamados/resolver.html:55; app/core/filtro.py:78; app/chamados/tests/test_supervisor_grudado.py:66-70.
3. Links genéricos da pauta semanal abrem na escolha guardada. app/pautas/semanal.py:137,186; app/chamados/views.py:859.
4. A prova de navegador cobre paginação, X e seta, mas não executa gravação e cobrança nas duas abas simultaneamente. app/chamados/tests/test_supervisor_grudado.py:108-144.
5. Mensagem do commit frase a frase, hash, teto conjunto, fotos e aviso de subida [nao verificado]. A cópia não contém `.git`. [nao verificado]

## 01/01 22:48 · sessao 68c3770f86ba · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: provar a subtração das extras noturnas nas horas normais do horista | onde: app/ponto/calculador/ajustes_semanais.py:158

**ÚLTIMA TROCA**

- A perda decidida agora dá zero ao horista com um, dois ou nenhum repouso cadastrado, inclusive no vínculo misto. Mensalista continua com nulo. As escalas excluídas seguem D-8. `ajustes_semanais.py:132-148`.
- A troca preserva os números anteriormente corretos. Elimina negativos e restos inferiores a um segundo. `ajustes_semanais.py:158`, `pontualidade.py:73`.

**BLOQUEIO NOVO**

- D-9 mistura minutos legais do trabalho semanal com minutos de relógio das extras diárias. O cadastro admite horista por `tipo_base` com ciclo semanal. `regras.py:386-387`, `escala/models.py:415-440`, `test_feriado_um_juiz_porta.py:364-384`.
- Exemplo: 5x2, cinco jornadas de 480 minutos, das 13h às 22h com uma hora de intervalo. Segunda com saída autorizada às 23h. Trabalho legal = 2.400 + 60×8/7 = 2.468,571429. Excedente semanal zero, cota diária de 60 minutos de relógio. `he_diaria.py:120-129,147-152`, `noturno.py:76-77`, `ajustes_semanais.py:86-95`.
- Descanso esperado = 2.400/6 = **400**. A expressão publica (2.468,571429−60)/6 = **401,428571**. Diferença de aproximadamente 86 segundos, independente da fila das decisões pendentes. `ajustes_semanais.py:118,158`, `app/docs/CORTES.md:4989`. Execução do contracaso [nao verificado].

**CONTRATO**

- D-1. Nove campos, ordem e competência herdadas. Uma resposta por semana. Mapas invertidos dão a mesma resposta no teste. `ajustes_semanais.py:16,129,160-161`, `test_v3_ajustes_semanais.py:53-54`. [nao verificado]
- D-2. Domingo escolhe a fórmula. Cadastro ausente produz dúvida com causa, salvo perda decidida. `ajustes_semanais.py:137-146`, `test_v3_ajustes_semanais.py:213,231`.
- D-3. Origem, 04–10/01/2027: 120/6 = **20**. `ajustes_semanais.py:150-156`, `test_v3_ajustes_semanais.py:201-202`.
- D-4. Fórmula antiga: 120×2/5 = **48**. Feriado parado: 120×1/5 = 24. Feriado editado ambíguo: nulo. `ajustes_semanais.py:151-156`, `test_v3_ajustes_semanais.py:203`.
- D-5. 60 diários + (2.700−2.520−60) semanais = 180; reflexo 30. Ressalvas da composição já encaminhadas. `ajustes_semanais.py:94-105,118-144`, `test_v3_ajustes_semanais.py:219`.
- D-6. Falta, suspensão e duas faltas produzem uma perda, reflexo zero. Atraso de seis minutos conserva. `ajustes_semanais.py:135-148`, `test_v3_ajustes_semanais.py:204-207`.
- D-7. Turno aberto ou sumiço deixam 120 conhecidos e reflexo nulo. Falta decidida prevalece. `ajustes_semanais.py:145-148`, `test_v3_ajustes_semanais.py:207-211`.
- D-8. SDF e 12x36 saem com campos nulos. Causa do SDF misto já anotada. `ajustes_semanais.py:19-24,132-134`, `test_v3_ajustes_semanais.py:226-227`.
- D-9. Gabaritos diurnos corretos: 2.400/6 = 400; (2.700−180)/6 = 420. Perda agora correta nos seis arranjos. Resta o bloqueio noturno acima. `test_v3_ajustes_semanais.py:228-232`.
- D-10. Semana vazia conserva, 0/6 = 0. Férias e desligamento continuam na fila anterior de provas. `ajustes_semanais.py:145-156`, `test_v3_ajustes_semanais.py:210`.
- D-11. Uma linha adicional por semana, identificada pelo ID. `diff_calculador.py:116-117`, `test_s5b_porta_unica.py:68-100`.
- D-12. Semana noturna do teste: 5×(420+1/60+(360+1/60)/7) = 2.357,238095. Horas normais zero. `ajustes_semanais.py:158`, `test_v3_ajustes_semanais.py:231`. [nao verificado]

**ORIGEM, ESPERA E BASE**

- Falta na quinta dá perdido e zero em ambas as fórmulas. A conta antiga confirma 48 quando conservado. `ajustes_semanais.py:146-156`, `motor_calculo_v2.py:3964-3989`.
- Pendência comum isolada de 120 dá 20 quando os últimos minutos também estão pendentes. Extra exclusivamente semanal de 120 pendentes também dá 20. `ajustes_semanais.py:94-108,144-156`.
- Na segunda ou quarta, 120 diários pendentes podem reaparecer como autorizados pelos últimos minutos da sexta. Na sexta pendente, permanecem à espera. Mesma raiz já destinada à 11a. `ajustes_semanais.py:98-105,141-144`.
- Cinco jornadas de 528, mais 60 comuns e 240 de folga/feriado pendentes: (420−240)/6 = 30, igual a (60+120)/6 quando tudo é autorizado. Execução das permutações [nao verificado]. `ajustes_semanais.py:118-144`.
- Dobra e folga autorizadas ficam fora da base. F12: 150×2/5 = 60, dobra de 300 excluída. Intervalo indenizado: 2.580−2.520−60 = 0 semanal. `test_v3_ajustes_semanais.py:133,215-218`, `ajustes_semanais.py:35-40,118`.

**CADASTRO, VIRADA E SELO**

- Folga fixa ou mensal é repouso, inclusive no feriado. Feriado que suprimiu trabalho fica fora; célula editada ambígua fica nula. `escala/models.py:1094-1120,1598-1609,1655-1660`, `cadastro.py:69`, `test_v3_cadastro_por_dia.py:120-122`.
- Dia trabalhado e folga trabalhada dividem. Feriado parado em dia previsto fica fora. Domingo de folga conta. Abono integral em dia previsto: 120×2/4 = 60. Intermitente sem trabalho recebe a classificação do cadastro. `ajustes_semanais.py:151-156`, `escala/models.py:1079-1082`, `test_v3_ajustes_semanais.py:208-209`.
- Admissão e desligamento limitam os dias lavrados. Admissão no caso testado: 120/4 = 30. `lavratura_dia.py:45-47`, `test_v3_ajustes_semanais.py:212`.
- Campo novo usa folgas e feriados carregados, sem consulta adicional. `cadastro.py:34-45,69`, `escala/models.py:1569-1577,1687-1692`.
- Virada preserva seleção, ordem e cálculo dos dias publicados. Faltas e abonos são carregados desde `lo`. `diff_calculador.py:85-105`, `pontualidade.py:22-68`, `lavratura_dia.py:45-47`. [nao verificado]
- `_fora_da_semana` mantém condições e precedência da primeira parte. `ajustes_semanais.py:19-24,59-62`, anexo `x_1_peca.patch`.
- Selo captura chamadas diretas, importação por apelido e apelidos encadeados. Atribuição anotada escapa, conforme fila anterior. `test_s5b_porta_unica.py:68-100,685-707`.
- Teto informado **74/75 produto e 66/66 teste**. Os seis hashes dos arquivos conferem com x_7. Numstat independente [nao verificado], pois falta `.git`. [nao verificado]
- Placar fornecido registra as quatro curas verdes e os 33 defeitos capturados. Execução independente e igualdade dos pagamentos reais [nao verificado].

**FAMILIA**

- Permanecem as comparações diretas de restos inferiores a um segundo já encaminhadas à 11a. `ajustes_semanais.py:119,141,144`. Fila nova zero, além da fila anterior fornecida em x_6.

## 01/01 22:48 · sessao 50f86ad3d221 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir login vazio e preservar a janela original da ficha | onde: app/colaboradores/services/detalhe.py:50

**Bloqueios**

1. Conta com username vazio recebe selo verde de Login existente, sem mostrar login. A existência desse dado em produção é [nao verificado]. `app/templates/colaboradores/partials/painel_colaborador.html:130-135`
2. Uma batida válida gravada fora de 2000–2100 passa a aumentar o total anterior da ficha, inclusive o total GPS se tiver coordenadas. O modelo admite essas datas. Existência em produção [nao verificado]. `app/ponto/models.py:28,111`, `app/colaboradores/services/detalhe.py:50-52`, `app/ponto/turnos.py:3151-3157`

**Conferências**

- Sem conta aparece Sem login. Conta inativa conserva o nome registrado. `app/templates/colaboradores/partials/painel_colaborador.html:130-135`
- O login já era visível no Vincular, protegido pelo mesmo `ver_cadastro`. Gestão de Usuários exige outra permissão, mas o dado já era acessível pelo Vincular. `app/colaboradores/views.py:327,338,1162,1753`, `app/templates/colaboradores/partials/painel_vinculo.html:93-95`
- Aplicativo certo nas quatro combinações, inclusive assinatura inativa e token só de espaços. Havendo assinatura ativa, mostra a data da mais recente. `app/core/canal.py:19-30`, `app/colaboradores/views.py:1173,1239`
- Gaveta e ficha consultam o mesmo universo de batidas. Retratadas ficam fora e o mapa continua cru. `app/colaboradores/views.py:1174`, `app/colaboradores/services/detalhe.py:40-52`
- Uma consulta adicional por abertura da gaveta. O login vem no JOIN, e o juiz do aplicativo reutiliza a assinatura consultada. Nenhuma consulta nova por linha. `app/colaboradores/views.py:1169-1174,1239`
- Registro dos juízes preserva um pendente mensal, com impressão única e motivo compatível com o mês civil. `app/core/juizes.py:910-911`, `app/colaboradores/views.py:1177-1181`
- As portas convergem na mesma view. Nenhum outro renderizador de produção do partial encontrado. `app/colaboradores/urls.py:58`, `app/colaboradores/views.py:1236-1239`
- Os testes que executam pedaços da view preservam o contexto original ou executam somente o bloco do Retrato. `app/colaboradores/tests/ui_painel_fontes.py:75-79`, `app/folha/tests/test_os6_botao_do_dia_c5.py:25-34`
- Placar verde nas quatro suítes, 651 testes e um skip. Os nove defeitos plantados morreram por asserção. `x_5_placar.txt:1-13` [nao verificado]
- Teto pelo patch fornecido, 15 linhas de produto e 24 de teste. Nenhuma gravação nova ou alteração proibida no diff. `x_1_peca.patch`, `x_7_construtor.md:15-16` [nao verificado]

**Fila**

1. Último acesso reaparece junto com o login. Já existia no molde, mas é um efeito adicional da cura. `app/templates/colaboradores/partials/painel_colaborador.html:159-164`
2. Censo registrado contém 141 legítimos. A execução somente de leitura na cópia encontrou 128 e situou a leitura mensal na linha 1177, enquanto a base cita 950. Vermelhos continuam zero. Origem da divergência [nao verificado]. `bin/esmeril_batida_censo_de_hoje.txt:4,66`
3. Falta prova visual específica do texto Instalado nativo e prova ORM dos dois canais simultâneos. O navegador usa HTML positivo preparado com assinatura. `app/colaboradores/tests/test_gaveta_da_ficha.py:94-114,136-149`
4. Vincular permanece contando exclusivamente PWA. Quantidade de pessoas afetadas [nao verificado]. `app/colaboradores/views.py:120-122`
5. A cópia não contém metadados Git. Numstat independente e mensagem do commit, frase a frase, [nao verificado]. [nao verificado]

## 01/01 22:47 · sessao 1d869bb3818d · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a condição da cor | onde: app/templates/ponto/espelho.html:206

**Bloqueios**

1. Falta aguardando decisão fica amarela no Espelho. O juiz devolve `#ca8a04` e a tela aceita essa cor, contrariando o laranja exigido sem decisão. `app/ponto/services/dia_decidido.py:58,475-481`; `app/templates/ponto/espelho.html:206`.
2. Outras ausências mudam de cor no calendário. Um atraso aprovado em setembro de 2026 também entra em `dia.ausencia.falta` e passa de laranja para vermelho. `app/colaboradores/services/calendario.py:939`; `app/folha/export.py:130-146`; `app/ponto/catalogo/ausencias.py:90`.

**Conferências**

- Cor chega ao calendário mensal, à ficha, à gaveta de diagnóstico e aos Furos. `app/colaboradores/services/calendario.py:997`; `app/templates/colaboradores/calendario_partial.html:74`; `app/colaboradores/services/drawer.py:142`; `app/relatorios/furos.py:184`.
- Chega também ao Espelho. `app/ponto/services/espelho.py:336-337,1422`.
- Todas as cores não vazias do juiz têm seis algarismos hexadecimais. Acrescentar `66` ou `1a` gera CSS válido. `app/ponto/services/dia_decidido.py:46-59`.
- O teste cria `aguardando`, estado fora das opções válidas, e não confere a cor desse registro. `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:223-230`; `app/ponto/models.py:700-715`.
- Os dez escapes estão presentes. `app/templates/colaboradores/editar.html:234,256,263,288`; `app/templates/colaboradores/gestao_usuarios.html:65,73`; `app/templates/colaboradores/partials/painel_colaborador.html:25`; `app/templates/ponto/_fech_linha.html:3,63`; `app/templates/ponto/flip_fila.html:17`.
- Nenhum outro comando com nome, razão social ou título cru encontrado na varredura. Exaustividade [nao verificado].
- O apóstrofo é interpretado pelo JavaScript e a confirmação usa `textContent`. `app/templates/core/_dialogo.html:190,237-253`.
- As conferências antigas permanecem no recorte fornecido, inclusive o retorno do foco ao posto aberto pelo nome. `app/colaboradores/tests/test_gaveta_da_ficha.py:87-91`.
- Os sete defeitos plantados foram capturados e os oito grupos da cura passaram, com um teste pulado. `x_5_placar.txt:1-15`. [nao verificado]
- Nenhuma alteração de gravação ou consulta está presente no patch de produto fornecido. Medição no banco [nao verificado].
- Teto dentro do limite, **12/25 produto e 29/100 teste**, pela contagem das adições do anexo. `x_7_construtor.md:22`. Numstat independente [nao verificado]. [nao verificado]

**Fila (4)**

1. Foco dos Postos. As três alterações foram retiradas e a conferência antiga continua. Mensagem do commit [nao verificado]. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32,265,277-280`.
2. Contraste. Vermelho sobre branco dá 4,83:1 e sobre o fundo tingido do Espelho dá 4,12:1. Legibilidade no navegador [nao verificado]. `app/templates/ponto/espelho.html:206`.
3. Ampliar a prova de apóstrofo para razão social, título e texto efetivamente mostrado no diálogo. Os mutantes fornecidos já caíram. `app/colaboradores/tests/test_gaveta_da_ficha.py:96-107`.
4. Linha longa do onboarding, com 247 colunas. Cabe no teto de adições solicitado. `app/templates/colaboradores/editar.html:263`.

## 01/01 22:47 · sessao 9668478c76e5 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED e mutantes | onde: app/colaboradores/views.py:3329

Troca aplicada integralmente. Os seis hashes dos arquivos resultantes coincidem com os do `x_1_troca.patch`. [nao verificado]

**Ressalva:** o `if d` preserva o comportamento anterior de ignorar linhas sem data. Se houver uma hora impossível nessa linha e outro dia válido, o dia válido poderá ser registrado. A R-5 merece conferência nesse caso. Mantive a troca literal. (`app/colaboradores/views.py:3327-3335`)

### Decisões

- **R-1:** formulário compartilhado, página com `base_tpl` e rota preservada. `app/templates/colaboradores/regularizar.html:1-8`, `app/colaboradores/urls.py:97`.
- **R-2:** envelope herdado e volta pelo juiz existente. `app/templates/colaboradores/partials/_form_regularizar.html:4`, `app/colaboradores/views.py:3320`.
- **R-3:** sucesso informa nome, dias e confirmação pendente. `app/colaboradores/views.py:3342-3344`.
- **R-4:** recusa renderiza os valores e o motivo. `app/colaboradores/views.py:3340-3341`.
- **R-5:** conversão inválida em linha com data impede a gravação. `app/colaboradores/views.py:3327-3337`.
- **R-6:** permissão e resposta 403 preservadas. `app/colaboradores/views.py:3316-3317`.

### Teto medido

| Arquivo | Linhas acrescentadas |
|---|---:|
| `views.py` | 22 |
| `services/drawer.py` | 1 |
| `_form_regularizar.html` | 8 |
| `regularizar.html` | 8 |
| `test_regularizacao_criar_view.py` | 57 |
| `test_selo_volta_ao_contexto.py` | 2 |

**Produto 39/40. Teste 59/70.** Página nova incluída na contagem. [nao verificado]

### RED e mutantes

- Primeiro RED (`app/chamados/tests/test_regularizacao_criar_view.py:62`): servir o parcial isolado, retirar o envelope ou restaurar o redirecionamento fixo ao Painel.
- Segundo RED (`app/chamados/tests/test_regularizacao_criar_view.py:81`): descartar os valores na recusa, perder o envelope ou retirar o tratamento de `ValueError`.

Na BASE, ambos encontram primeiro a ausência do envelope, cuja extração em `app/chamados/tests/test_regularizacao_criar_view.py:60` gera erro. A certificação do motivo do RED e dos mutantes cabe à sessão.

Suite, mutantes e conferência visual nas duas cascas: [nao verificado]. [nao verificado]

## 01/01 22:44 · sessao e9b3def3920e · ENTRADA-LOTE69-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada [nao verificado] | onde: BACKLOG.md:2936-3002 (raspado fornecido)

A conferência do código e da lei viva ficou pendente. Os registros fornecidos permitem identificar os casos históricos, mas o comportamento em 01/01/2027 e as consultas ORM exatas permanecem [nao verificado].

| Linha | Item | Saída indicada no registro | Motivo |
|---|---|---|---|
| 2936 | Mapa de vigentes | FECHAR | Arquivada em 18/12, conforme BACKLOG.md:2936 |
| 2939 | Idade do retrato | [nao verificado] | Saída simples registrada, BACKLOG.md:2939 |
| 2947 | Raia intervalo | [nao verificado] | Fila condicionada aos censos, BACKLOG.md:2947 |
| 2948 | Intervalo sem previsto | [nao verificado] | Dependência da regeneração, BACKLOG.md:2948 |
| 2969 | Aviso de abono, itens 1–10 | [nao verificado] | BACKLOG.md:2969 |
| 2970 | Verificador G2, itens 1–4 | [nao verificado] | BACKLOG.md:2970 |
| 2971 | O50 fora da janela | [nao verificado] | Falta medir pessoas e dias, BACKLOG.md:2971 |
| 2974 | Intervalo após meia-noite | ESPERA ! | Autorização nova exigida, BACKLOG.md:2974 |
| 2975 | Intervalo comp 10 | [nao verificado] | Medição pendente, BACKLOG.md:2975 |
| 2976 | HJ-066, itens 1–3 | [nao verificado] | BACKLOG.md:2976 |
| 2977 | Vínculo, itens 1–3 | [nao verificado] | BACKLOG.md:2977 |
| 3001 | Falha de trilha | [nao verificado] | Falhas ainda sem medida, BACKLOG.md:3001 |
| 3002 | Reversão por minuto | [nao verificado] | Ocorrência em produção não comprovada, BACKLOG.md:3002 |

Nenhuma abertura de obra foi confirmada pela leitura do código. [nao verificado]

## 01/01 21:45 · sessao 1e11c9405cd9 · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutantes e suíte, e encaminhar ao opus final | onde: app/ponto/calculador/ajustes_semanais.py:158

## 1. Entrega

Apliquei integralmente o **x_4_troca.patch**, na BASE `31d15ffa114f84235bd050e89ce1f7c9eb7b171d`, sem alterações adicionais.

Os seis hashes resultantes coincidem com os do anexo.

| Arquivo | Linhas inseridas | Hash |
|---|---:|---|
| ajustes_semanais.py:7 | 62 | `b322c70547` |
| cadastro.py:15 | 4 | `41868c641a` |
| diff_calculador.py:30 | 8 | `87e7119350` |
| test_v3_ajustes_semanais.py:8 | 61 | `0461407051` |
| test_v3_cadastro_por_dia.py:120 | 3 | `813f2188e6` |
| test_s5b_porta_unica.py:68 | 2 | `2735804507` |

**Teto conferido por `git diff --numstat HEAD`.**

- Produto: **74/75**.
- Testes: **66/66**. [nao verificado]
- Seis arquivos com sintaxe Python validada por AST.
- Novos `except`: **0**.
- Novos `fallback`: **0**.
- `git diff --check HEAD` sem apontamentos.
- HEAD permanece na BASE, sem commit. [nao verificado]

Suíte, RED executado, mutantes executados e igualdade dos pagamentos [nao verificado]. [nao verificado]

## 2. Conferência das decisões

| Decisão | Leitura estática | Onde |
|---|---|---|
| D-1 | Uma resposta de nove campos por semana, preservando ordem e competência. | ajustes_semanais.py:16,128–134,160–161 |
| D-2 | Domingo seleciona a fórmula. Cadastro indisponível produz dúvida com causa. | ajustes_semanais.py:137–146 |
| D-3 | Norma nova com divisor seis. Origem: 120/6 = 20. | ajustes_semanais.py:150–156 |
| D-4 | Fórmula antiga por dias trabalhados e repousos reconhecidos. Feriado editado ambíguo deixa reflexo indeterminado. | cadastro.py:69; ajustes_semanais.py:151–156 |
| D-5 | Cotas comuns mais HE semanal autorizada. Folga e dobra excluídas. Ressalvas de composição destinadas à fatia 11. | ajustes_semanais.py:116–144 |
| D-6 | Falta decidida produz uma perda semanal, com reflexo zero. | ajustes_semanais.py:135–148 |
| D-7 | Dúvida preserva base conhecida. Falta decidida prevalece sobre a dúvida. | ajustes_semanais.py:138–148 |
| D-8 | SDF e ciclos excluídos. Ressalva na causa do SDF misto. | ajustes_semanais.py:19–24,132–134 |
| D-9 | Horista com perda decidida recebe zero, inclusive com cadastro ausente, um repouso ou vínculo misto. Horas normais passam por `sobra` e limite inferior zero. | ajustes_semanais.py:147–159 |
| D-10 | Semana vazia, julgada e sem falta conserva o descanso com reflexo zero. | ajustes_semanais.py:145–156 |
| D-11 | Comando publica um registro adicional por semana, identificado pelo ID. Selo inclui a porta nova. | diff_calculador.py:114–121; test_s5b_porta_unica.py:68,98 |
| D-12 | Corrigida a conta das horas normais. Permanecem as comparações diretas da família encaminhada à fatia 11. | ajustes_semanais.py:119,141,144,158; pontualidade.py:73 |

## 3. RED e mutantes

Na BASE, os três novos testes semanais encontram primeiro a ausência do campo `repouso` em `CadastroDia`, exigido pelo `_replace` da montagem do cenário. O motivo é verificável estaticamente em `cadastro.py:15` e `test_v3_ajustes_semanais.py:47`. [nao verificado]

As mordidas específicas esperadas são as seguintes.

| Caso | Gabarito | Mutante a plantar |
|---|---|---|
| Origem, ambos os regimes | 20 e 48 | Trocar `vezes, divisor = [True], 6` por `[True], 5`. |
| F12 | Base 150, reflexo 60 | Remover `if q.origem not in ('folga','feriado')`. |
| Falta e suspensão | Perdido, reflexo zero | Remover `if True in faltas.values()` da seleção de `descanso`. |
| Abono | Conservado, reflexo 20 | Incluir o dia abonado entre os trabalhados do divisor antigo. |
| Turno aberto | Base conhecida 120, reflexo nulo | Retirar `None in faltas.values()` da dúvida. |
| Atraso de seis minutos | Conservado | Fazer a perda considerar também atraso positivo. |
| Extra diária e semanal | 180/6 = 30 | Trocar `base = decidida+semanal` por `base = decidida`. |
| HE sem decisão | Base zero, reflexo pendente 20 | Somar `espera` à base decidida. |
| SDF e 12x36 | Campos nulos e causa | Suprimir a exclusão em `if _fora_da_semana(cs)`. |
| Horista | 2.400/6 = 400 | Trocar o divisor seis por cinco. |
| Horista com perda | Zero nos seis arranjos | Trocar `0 if True in tipos else None` por `None`. |
| Resto e negativo do horista | Zero | Trocar `max(0,sobra(s.trabalho,max(s.excedente,base+espera)))` pela subtração direta. |

Locais dos gabaritos: `test_v3_ajustes_semanais.py:199–232`. Locais das regras: `ajustes_semanais.py:118–159`. Execução dos mutantes [nao verificado].

**Demais selos e propriedades**

- Cadastro — na BASE, a leitura de `.repouso` encontra campo inexistente. Mutante: substituir a expressão de `repouso` por `trabalha is False`, eliminando a distinção dos feriados. `test_v3_cadastro_por_dia.py:120–122; cadastro.py:69`.
- Porta única — na BASE, falta a chamada exigida pelo conjunto `permitidas`. Mutante: remover `descanso_e_reflexo(...)` do comando. `test_s5b_porta_unica.py:68–91; diff_calculador.py:116`.
- Idempotência e ordem dos dias — comparação da segunda execução com mapas invertidos. `test_v3_ajustes_semanais.py:53–54`.
- Consultas — o caminho do teste está dentro de `assertNumQueries(0)`. `test_v3_lavratura_dia.py:25–43`. [nao verificado]

## 4. Ressalvas e defeitos adicionais a plantar

Mantive a troca literal, conforme solicitado. Discordo de considerar integralmente encerradas estas verificações.

| Caso sem prova suficiente | Trecho literal → troca do mutante |
|---|---|
| Domingo com cadastro diferente da segunda | `cs[-1].parametros` → `cs[0].parametros`. O cenário atual uniformiza o cadastro. `ajustes_semanais.py:137; test_v3_ajustes_semanais.py:47`. |
| Ordem de várias semanas | `for s in semanas:` → `for s in reversed(semanas):`. O teste atual recebe uma semana. `ajustes_semanais.py:129; test_v3_ajustes_semanais.py:196`. | [nao verificado]
| Competência na virada | `Descanso(*s[:3],` → `Descanso(*s[:2], (s.segunda.month,s.segunda.year),`. O gabarito atual compara os campos financeiros. `ajustes_semanais.py:160; test_v3_ajustes_semanais.py:197`. |
| Entrega dos fatos pelo comando | `descanso_e_reflexo(semanas,cadastro,noturno,lavrados)` → `descanso_e_reflexo(semanas,cadastro,noturno,{})`. O teste recompõe os fatos reais depois de interceptar a chamada. `diff_calculador.py:116; test_v3_ajustes_semanais.py:51–53`. | [nao verificado]
| Escala 24x48 | `c.ciclo in TipoEscala.CICLICOS` → `c.ciclo == '12x36'`. Falta o caso explícito 24x48. `ajustes_semanais.py:21; test_v3_ajustes_semanais.py:227`. |
| Apelido por atribuição anotada | `a=h.{porta}` → `a: object=h.{porta}` no cenário do selo. O reconhecedor trata `ast.Assign`. `test_s5b_porta_unica.py:99,703–706`. |

A sobrevivência efetiva dos mutantes propostos está [nao verificado].

**Divergências remanescentes**

- SDF misto recebe a causa `SDF: parcela fixa`. Os valores saem nulos, mas a causa não identifica a mistura. `ajustes_semanais.py:24`.
- D-12 conserva as comparações diretas de restos em `ajustes_semanais.py:119,141,144`, já destinadas à fatia 11.
- B13, B14 e B15 têm cenários equivalentes com base de 120 minutos. Os gabaritos literais de 60 minutos solicitados não aparecem nos testes acrescentados. `test_v3_ajustes_semanais.py:201–211`. [nao verificado]

A execução dos 33 defeitos plantados informados no brief permanece sob certificação da sessão [nao verificado].

**LEI-AKITA:** origem=app/ponto/calculador/ajustes_semanais.py:124, testemunha=semana e falta julgadas, RED=test_v3_ajustes_semanais.py:199–232, quem-mais-le=diff_calculador.py:116, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 01/01 21:39 · sessao 2abf832f70f6 · ENTRADA-LOTE68-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2154

**ENTRADA-LOTE68-0101 — 01/01/2027**

O anexo está deslocado uma linha em relação ao `app/docs/BACKLOG.md:2889-2909`. Mantenho a numeração do anexo na tabela. Hash Git, logs e medidas atuais de produção [nao verificado].

**Regra de entrada aplicada a todos os itens:** medir pessoas, dias e minutos pela autoridade real. Abaixo de 10 pessoas, sem dinheiro exportado errado, cabe saída simples. Dependência de juiz vivo vira fatia da dona. Motor, exportada, dado de escala ou vínculo exigem `!`. Teto obrigatório. CLAUDE.md:193-199,255-283; app/docs/CORTES.md:1045,1094,1208.

### 1. Exame dos itens

- **2890(a) LASTRO — rótulo futuro.** Mãe pousada em 19/12 (BACKLOG.md:2301). Defeito de leitura permanece. Exemplo sintético, 02/01 às 08h, uma recusa: API devolve rótulo vazio, juiz fornece motivo de recusa. app/api/views.py:1598-1630; app/ponto/status_dia.py:274-282. Cruza livro dos toques e ESMERIL-V2 no arquivo `api/views.py`. [nao medido], Q1.
- **2890(b) Semana do posto.** Recusa `TipoSemFaixa` já aparece. Exceção genérica ainda vira trabalho. Exemplo sintético, 31/12 às 08h, uma falha de leitura vira um buraco, cuja causa deveria ficar explícita. app/escala/services/semana_do_posto.py:151-189. Cruza grade da tela de Postos. [nao medido], Q2.
- **2890(c) Reconciliar grade.** Ainda captura exceção e incrementa `GRADE_FAIL` por colaborador. Exemplo sintético, 31/12 às 18h, um processamento falha, contador 1, dia e causa ausentes. app/ponto/management/commands/reconciliar_grade.py:115-120. [nao medido], Q3.
- **2890(d) Cartório.** Linha 2048 mudou. `TipoSemFaixa` já sobe, outras falhas ainda podem terminar em valores ausentes. Exemplo sintético, 31/12 às 18h, uma falha de marcos produz `None`. app/ponto/services/cartorio.py:1306-1309,2307-2318,2525-2532. [nao medido], Q4.
- **2890(e) Builder.** Referência 1209 superada. Juiz D4 já busca recusas internamente. Nove chamadores antigos individualmente [nao verificado]. app/escala/utils.py:1209,2279-2287; app/ponto/status_dia.py:274-282. Q1.
- **2890(f) Efeito de ausência.** Tem registro próprio. Catálogo conserva fallback. Medida de 05/11, seis tipos fora do catálogo, três aprovados, todos entregues, zero aberta. Cabe cadastro/DP. app/ponto/catalogo/ausencias.py:240-298; BACKLOG.md:2133,2888. Q5.
- **2891(a) Reabrir local.** Vivo. Exemplo sintético, 31/12 às 14h, chamado resolvido: uma opção Reabrir oferecida ao supervisor, uma recusa do motor. Correto pela regra vigente: zero opções indisponíveis. app/templates/chamados/detalhe_local.html:351-375; app/chamados/catalogo/motor.py:100-106,139-156.
- **2891(b) GLPI.** Vivo. Exemplo sintético, 31/12 às 14h, um Encerrar selecionado: retorna mensagem enviada, zero transições. Correto: operação com efeito ou opção retirada. app/templates/chamados/detalhe.html:139-144; app/chamados/views.py:329-358. Medida do anexo 12/11, 3/3 conferidos, cinco pares recusados e quatro opções inócuas. Exposição em 17/12, 977 colaboradores e 26 gestores, cliques [nao medido]. BACKLOG.md:2767,2890. Q6.
- **2898 Relógio.** C5e pousou em 13/11, mas a dívida permanece. Teto atual 39, comparado aos aproximadamente 30 sítios do registro inicial. São sítios de código. Pessoas e dias [nao medido]. app/docs/RELATO-ARQUIVO.md:46398; app/ponto/tests/test_cadastro_futuro_c5e.py:386. Q7.
- **2899(1) Update.** Ainda relê relógio nos signals e pós-vínculo. Exemplo sintético, 31/12 23:59 → 01/01 00:00, duas datas de referência em um ato, regra pede uma. app/escala/signals.py:67,119; app/escala/folgas.py:360,423; app/colaboradores/services/pos_vinculo.py:62. Cruza livro pelo chamador `app/ponto/views.py:3690-3700`. [nao medido], Q7.
- **2899(2) Corrigir vigência.** Comando captura hoje, mas não o passa à reabertura. Mesma virada sintética, duas referências em vez de uma. app/escala/management/commands/corrigir_vinculo_vigencia.py:48,86; app/colaboradores/services/vinculo.py:782,848,860. [nao medido], Q7. Alteração de vínculo exige `!`.
- **2899(3) Atomicidade.** Exceção antiga de vínculo superada, falha agora propaga. Porta da célula ainda captura falha de trilha sem savepoint próprio em atos automáticos. Exemplo sintético, 01/01 às 00:01, uma falha de banco pode comprometer a transação inteira. app/colaboradores/services/vinculo.py:370-377; app/ponto/portas/celula.py:471-488. [nao medido], Q7.
- **2899(4) Catraca.** Continua limitada a determinadas formas AST e arquivos. Uma expressão `getattr(time,'time')` pode escapar da contagem. app/ponto/tests/test_cadastro_futuro_c5e.py:339-349,575-596. Dano em pessoas [nao medido].
- **2899(5) Teto.** Já encolheu de 44 leituras registradas em 13/11 para 39. Meta zero ainda pendente. app/ponto/tests/test_cadastro_futuro_c5e.py:386,603-607. Q7 mede exposição dos atos, quantidade de sítios é medida estática.
- **2900 Vigia.** Persiste procura por dia civil. Exemplo sintético derivado do teste, turno 08/10 às 22h → 09/10 às 06:10: órfã de saída guardada no dia 08 resulta zero alerta, deveria resultar um. Há sobras realmente civis que devem ser preservadas. app/ponto/services/vigia_pareador_celula.py:84-116; app/escala/utils.py:1876-1930,1996-2012; LEIS.md:119 (L-085). Cruza juiz de turno consumido pela O280. [nao medido], Q8.
- **2901 ATA A.** Achado documental importante. Mãe marcada pousada com `4533b5ae6`, mas esse pouso foi do instrumento, sem deploy. Acessor tipado não localizado e leituras cruas permanecem. 95 acessos históricos, erro de resposta [nao medido]. BACKLOG.md:2154,2900; RELATO-ARQUIVO.md:44809,55724; app/escala/services/leitor_celula.py:523-574; app/ponto/motor_calculo_v2.py:2213. Cruza O280 em `calculador/pausa_janela.py:36-42` e exige `!` no motor. Q9.
- **2902 ATA B.** Vivo. Órfãs e luzes ainda guardam HH:MM. Exemplo sintético, 31/12 às 21h, um horário sem data/fuso, quando a hora de fato precisaria de instante completo. Há razões de órfãs que já guardam instante. Estoque de novembro 517/7.989 e dezembro 518/7.012, erro e minutos [nao medido]. app/ponto/services/cartorio.py:755,787; app/escala/orfa_classe.py:115-118; BACKLOG.md:2901. Depende A. Q10.
- **2903 DNA.** Vivo, 41 acessos históricos. Exemplo sintético, 31/12 às 19h, grava um `2026-12-31T19:00`, regra de instante pede offset `-03:00`. Motor já localiza na leitura, erro numérico [nao verificado]. app/ponto/management/commands/gerar_celulas.py:66-69; app/ponto/motor_calculo_v2.py:73-79,2245. Cruza O280 em `calculador/cadastro.py:72,86` e `pausa_janela.py:77`. Estoque de escala exige `!`. Q11.
- **2905(2) Resgate.** Docstring permanece imprecisa. Resposta do colaborador também resgata de propósito. Exemplo sintético, 31/12 às 14h, uma pergunta resgatada pode continuar viva, como permite a L-051. app/chamados/services/arquivo.py:180-208; materializacao.py:1446-1452; competencia_trancada.py:75,114-149; LEIS.md:94. Em 12/11, zero vivas resgatadas. Q12.
- **2905(3) Placar.** Ainda omite residual, comando próprio já o mostra. Uma viva residual apareceria no comando e faltaria no placar. bin/placar_code.sh:287-289; app/chamados/management/commands/chamados_em_competencia_trancada.py:27. Cabe aviso existente. Q12.
- **2905(5) Pós-cura.** Mãe pousada 12/11. Medida anterior ao deploy, 15 competências, residual zero. Universo pós-pouso e impacto C20 [nao medido]. RELATO-ARQUIVO.md:55691,55737-55743. Instrumento existente em app/chamados/services/competencia_trancada.py:335-361. Q12.
- **2906 Não lavrada.** 75 células em 12/11 às 20:48. Exemplo sintético, 31/12, turno 07–15h, ata nula: grade apresenta realizados zero e nenhuma órfã, embora os minutos reais sejam desconhecidos. Juiz de status já distingue falta de certidão. app/escala/services/leitor_celula.py:523-559; app/ponto/status_dia.py:290-308. Pessoas, minutos e causa [nao medido]. Lista DP pela L-099. Cruza `app/api/views.py:1501` e `app/core/juizes.py:208`. Q13.
- **2907 Pendente.** Fechada, absorvida pela A. Escritor booleano, leitor aceita truthy. Exemplo sintético, 31/12 às 14:20, `"false"` conta uma pendência, zero pendências válidas seria correto. Em 12/11, 54 atas True, zero não-bool. app/ponto/services/cartorio.py:979-992; app/ponto/services/lastro.py:150-163; BACKLOG.md:2906. Q14.
- **2909 Órfã DNA.** Vivo como possibilidade estrutural. Exemplo sintético, vínculo apagado 01/01 às 00:01, célula futura de 02/01 conserva um `dna.vinculo_id` extinto e geradora NULL, referência extinta deveria ser zero. app/escala/models.py:1989-1998; app/ponto/portas/celula.py:329-332; app/colaboradores/services/vinculo.py:1308-1317. Em 13/11 às 00:43, zero órfãs em 144.202 células, uma divergência passada pk 19829. Q15.
- **2910 Contract.** Fechada sem prova. Exemplo sintético, 31/12 às 21h, `orfas=['21:00'],n_orfas=2` produz segunda sobra `"?"`. Leitura estrita espera passivo zero. app/escala/services/leitor_celula.py:254-277; BACKLOG.md:2909; PROMPTS.md:2207. Q16.

### 2. Sondas somente leitura

Para cada `(m,y)` em `[(12,2026),(1,2027)]`, usar a janela inclusiva de cada empresa `i,f=janela_competencia(e,m,y)` (app/folha/export.py:51-55; app/ponto/janelas.py:66-103). Contar em todo conjunto `S` de pares `(cid,d)` com `len({cid for cid,d in S})` pessoas e `len(S)` dias-pessoa. Nenhuma consulta executada [nao verificado].

Base `R = CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f)).values_list('colaborador_id','data','ata','dna','escala_geradora_id','origem')`, por empresa. `P` são pares `(Colaborador,d)` da respectiva janela. Campos conferidos em app/escala/models.py:1979-1998,2077,2133; app/colaboradores/models.py:323.

| Sonda | Consulta/predicado |
|---|---|
| Q1 | `recusas_de_faixa(P)` e `status_dos_dias_lavrados(P,agora=agora)`; selecionar `fonte=='recusa_precedencia'`, separar futuro `d>agora.date()`. app/ponto/precedencia.py:309-330; status_dia.py:224,274. |
| Q2 | Por posto/semana, `pessoas=_colabs_do_posto(posto,seg,dom)`; para cada par de `_previstos(pessoas,seg,dom)-_bateram(pessoas,seg,dom)`, selecionar exceção genérica de `fatos_do_dia(pessoas[cid],d)`, excluindo `TipoSemFaixa`. app/escala/services/semana_do_posto.py:59-124,175-189. |
| Q3 | Por colaborador na janela, capturar exceção de `montar_grade_prevista_periodo(c,c.batidas.all(),dias=(f-i).days+1,ref=f,agora=agora)`. Pessoas contáveis, dia exato da falha [nao verificado]. app/ponto/management/commands/reconciliar_grade.py:78-120. |
| Q4 | Para cada célula de `R`, consultar `fatos_do_dia(cel.colaborador,cel.data)`, selecionar exceções. Falhas historicamente engolidas [nao verificado]. app/ponto/services/cartorio.py:2398-2418. |
| Q5 | `T={k for k,v in vigente(fresco=True).items() if k not in CATALOGO or v[0]!=CATALOGO[k][0]}`; pares de P cujo `fatos_do_dia(c,d,diagnosticar=True)['tipo_do_dia'] in T`. Exposição. app/ponto/catalogo/ausencias.py:240-298. |
| Q6 | `ChamadoColaborador.objects.select_related('celula','colaborador__empresa')`; dia por `dia_do_fato(ch)`. Local: `ticket_id_glpi is None` e algum gestor ativo com `pode_agir_chamado(u,ch)` e `not ch.pode_transicionar('aberto',get_perfil(u))[0]`. GLPI: `ticket_id_glpi is not None` e `status_local!='fechado'`. Exposição na janela, clique real [nao verificado]. app/chamados/models.py:52-67,134; juizes.py:92; utils.py:76; app/colaboradores/mixins.py:150. |
| Q7 | `HistoricoVinculo.objects.filter(colaborador__empresa=e,data__range=(i,f),tipo__in=['escala','ancora','folgas','vinculo']).values_list('colaborador_id','data','criado_em')`; separar atos próximos da meia-noite e `motivo='correcao'`. Horários internos e rollback não persistidos [nao verificado]. app/colaboradores/models.py:567-586. |
| Q8 | `old=set(censo(m,y)['casos'])`. Reaplicar condições do vigia aos turnos fechados de `turnos_do_colab(c,i,f)`, substituindo a procura de órfã civil pela ata de `t.data_turno`; contar diferenças dos conjuntos por pessoa/dia e conferir sobras civis. app/ponto/services/vigia_pareador_celula.py:42-116; app/escala/utils.py:1996-2012. |
| Q9 | Para cada chave `k` encontrada na ata, selecionar R por `isinstance(ata,dict) and k in ata`. Estoque por chave. app/ponto/services/cartorio.py:780-819. |
| Q10 | Selecionar R por `bool(ata.get('orfas'))`, luzes em `ata['lampadas']` e instantes sem offset em `ata['razoes_orfas']`, tratando JSON inválido separadamente. app/ponto/services/cartorio.py:755,787; app/escala/orfa_classe.py:115-118. |
| Q11 | Selecionar R por `any(semfuso(l.get('instante')) for l in dna.get('lampadas',[]) if isinstance(l,dict))`; `semfuso` testa ISO válido com `datetime.fromisoformat(s).utcoffset() is None`. app/ponto/management/commands/gerar_celulas.py:66-69. |
| Q12 | Para `pf in PeriodoFechado.objects.filter(mes=m,ano=y,reaberto_em__isnull=True)`, `r=medir(pf.empresa_id,m,y)`; para cada chave `vivas_resgatadas`, `vivas_apesar_da_tranca`, `decidir_pelo_dp`, consultar `PerguntaDisputa.objects.filter(pk__in=r[k]).values_list('colaborador_id','data_evento')`. app/ponto/models.py:961-984; app/chamados/models.py:3061; services/competencia_trancada.py:66-158. |
| Q13 | Base R com `ata__isnull=True,data__lt=date(2027,1,1)`; estratificar pelo resultado de `status_dos_dias_lavrados` para distinguir dia legitimamente aberto e falta de lavra. app/escala/models.py:2077; app/ponto/status_dia.py:203-224,290-308. |
| Q14 | Selecionar R por `any('pendente' in l and type(l['pendente']) is not bool for l in ata.get('lampadas',[]) if isinstance(l,dict))`. app/ponto/services/lastro.py:150-163. |
| Q15 | `ids=set(EscalaColaborador.objects.values_list('pk',flat=True))`; selecionar R por `origem=='gerada' and geradora is None and dna.get('vinculo_id') is not None and dna['vinculo_id'] not in ids`; separar futuro e lateral `geradora!=dna['vinculo_id']`. app/escala/models.py:1130,1989-1998. |
| Q16 | Ata dict com `type(ata.get('n_orfas')) is not int or not isinstance(ata.get('orfas'),list) or ata['n_orfas']!=len(ata['orfas'])`. app/escala/services/leitor_celula.py:254-277. |

### 3. Cortes, dependências e teto

- CONGELA-O-20 registra POS-20 até corte que amplie a lista ou prova numérica de quebra de contrato/fio morto. Bug comprovado em produção ganha prioridade. CORTES.md:877. LASTRO continua sem construtor até caso real medido, BACKLOG.md:3558.
- SMOKES-1211 manda registrar Reabrir sem construir. Literal em CORTES.md [nao verificado]; registro em PROMPTS.md:2138 e BACKLOG.md:2890. **ESPERA PALAVRA — Ronald autoriza filtrar Reabrir pelo motor/perfil e retirar o seletor GLPI sem efeito?**
- TIPO A espera item 3 no ar, B espera A, DNA espera as 12 chaves. PROMPTS.md:2199; BACKLOG.md:2900-2902. Literal dos cortes TIPO em CORTES.md [nao verificado]. Teto histórico A um pouso, parar na segunda reprovação; B um por chave; DNA [nao verificado]. REGISTRO-LIMPO exige caso real e medida antes de construção. CORTES.md:1094. [nao verificado]
- DIA-FECHA-PELO-CADASTRO segura os saldos da DIA fora do motor e o ESPELHO-VERDADE até outra palavra. CORTES.md:3695,3701. **ESPERA PALAVRA — Ronald autoriza medir e corrigir só a atribuição das órfãs do vigia pelo dia do turno?**
- SETNULL fica atrás do ESPELHO-VERDADE, com censo fechado. BACKLOG.md:2908. Literal LATERAIS-SEGUNDA-LEVA-1611 em CORTES.md [nao verificado]. **ESPERA PALAVRA — Ronald autoriza abrir a deleção pela porta da célula após o ESPELHO-VERDADE, com o `!` de vínculo?**
- Teto proposto para Reabrir, vigia e demais correções pontuais se autorizadas, uma volta por fatia. Zero voltas de construção para os itens fechados. SETNULL toca vínculo, eventual migration exige autorização. CLAUDE.md:193-199,278-283. Nenhum compartilhamento adicional com HAIKU, PÍLULA ou arquivos guardados foi comprovado [nao verificado].

### Fecho

| BACKLOG anexo | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2890 | a | FECHAR | Rótulo perde causa, impacto sem medida | app/api/views.py:1598 |
| 2890 | b | FECHAR | Recusa específica já tratada, falha genérica sem caso | app/escala/services/semana_do_posto.py:175 |
| 2890 | c | FECHAR | Contador existente, dano desconhecido | app/ponto/management/commands/reconciliar_grade.py:115 |
| 2890 | d | JA FAZ | Recusa específica sobe à origem | app/ponto/services/cartorio.py:1306 |
| 2890 | e | JA FAZ | D4 consulta recusas | app/ponto/status_dia.py:274 |
| 2890 | f | LISTA AO DP | Cadastro de efeito, estoque aberto zero | app/docs/BACKLOG.md:2133 |
| 2891 | local/GLPI | ESPERA PALAVRA | Corte explícito para as duas telas | app/docs/BACKLOG.md:2890 |
| 2898 | relógio | FECHAR | Dívida estática, impacto desconhecido | app/ponto/tests/test_cadastro_futuro_c5e.py:386 |
| 2899 | 1 | FECHAR | Releitura sem caso comprovado | app/escala/signals.py:119 |
| 2899 | 2 | FECHAR | Relógio interno sem dano medido | app/colaboradores/services/vinculo.py:848 |
| 2899 | 3 | FECHAR | Falha transacional residual sem caso | app/ponto/portas/celula.py:471 |
| 2899 | 4 | FECHAR | Ponto cego de instrumento | app/ponto/tests/test_cadastro_futuro_c5e.py:575 |
| 2899 | 5 | JA FAZ | Teto reduziu para 39 | app/ponto/tests/test_cadastro_futuro_c5e.py:386 |
| 2900 | vigia | ESPERA PALAVRA | Juiz do turno ainda sob corte | app/docs/CORTES.md:3701 |
| 2901 | A | FECHAR | Falta prova de dano e do pouso pré-requisito | app/docs/RELATO-ARQUIVO.md:55724 |
| 2902 | B | FECHAR | Estoque sem erro numérico medido | app/docs/BACKLOG.md:2901 |
| 2903 | DNA | FECHAR | Leitor já localiza instante, dano desconhecido | app/ponto/motor_calculo_v2.py:2245 |
| 2905 | 2 | FECHAR | Resgate intencional e zero caso | app/chamados/services/competencia_trancada.py:149 |
| 2905 | 3 | JA FAZ | Comando publica residual | app/chamados/management/commands/chamados_em_competencia_trancada.py:27 |
| 2905 | 5 | FECHAR | Já existe medidor, falta medida posterior | app/chamados/services/competencia_trancada.py:335 |
| 2906 | não lavrada | LISTA AO DP | 75 células, conferir dono e minutos | app/docs/BACKLOG.md:2905 |
| 2907 | pendente | FECHAR | Já absorvida, zero ilegal | app/docs/BACKLOG.md:2906 |
| 2909 | órfã DNA | ESPERA PALAVRA | Portão de desenho e vínculo | app/docs/BACKLOG.md:2908 |
| 2910 | contract | FECHAR | Já arquivada sem caso real | app/docs/BACKLOG.md:2909 |

**Nenhuma obra independente abre neste lote.** Falta a medida exigida pela entrada ou existe corte de espera. O próximo passo concreto é a sonda Q13 para atribuir dono às células não lavradas e decidir pela L-099. CLAUDE.md:255-283; app/docs/LEIS.md:124.

## 01/01 21:37 · sessao f9b43bd4fcfe · - · - · origem=Ronald (tmux)

- **2901/A:** Registro vivo. O pouso 4533b5ae6 da mãe foi somente instrumento, sem deploy. O acessor não existe nesta cópia. Leituras cruas persistem, inclusive no motor, exigindo `!`. Sem erro numérico medido. Teto histórico de um pouso, parada na segunda reprovação. `app/docs/BACKLOG.md:2154,2900`; `app/docs/RELATO-ARQUIVO.md:55713,55724`; `app/ponto/motor_calculo_v2.py:2213`.
- **2902/B:** Estoque histórico de 517 pessoas/7.989 dias em novembro e 518/7.012 em dezembro. Dano [nao medido]. Ata guarda órfãs e luzes por hora, enquanto razões das sobras já podem guardar instante ISO. Espera A, um pouso por chave. `app/docs/BACKLOG.md:2901`; `app/ponto/services/cartorio.py:755,787`; `app/escala/orfa_classe.py:115-118`.
- **2903/DNA:** Instante ainda gravado sem offset. Exemplo sintético de 31/12 às 19h, `2026-12-31T19:00` contra `2026-12-31T19:00-03:00`. Motor localiza na leitura, erro numérico [nao verificado]. Cruza O280 em `app/ponto/calculador/cadastro.py:72,86` e `pausa_janela.py:77`. Alterar estoque de escala exige `!`. `app/ponto/management/commands/gerar_celulas.py:66-69`; `app/ponto/motor_calculo_v2.py:73-79,1204,2245`; `app/docs/BACKLOG.md:2902`.
- **2906/não lavrada:** 75 células em 12/11 às 20:48. Pessoas, minutos e causa atuais [nao medido]. Grade reduz `ata=None` a realizados 0 e órfãs vazias. Juíza de status já distingue `nao_lavrado` e `sem_certidao`, consumida pelo espelho e API. Lista DP por dono L-099 antes de obra. `app/docs/BACKLOG.md:2905`; `app/escala/services/leitor_celula.py:523-559`; `app/ponto/status_dia.py:290-308`; `app/api/views.py:1501`.
- **2907/E3:** Fechada, absorvida pela A. Escritor produz bool. Leitor ainda aceita qualquer truthy, por exemplo `"false"` às 14:20 vira uma pendência indevida. Histórico de 54 atas True, zero ilegais em 12/11. `app/docs/BACKLOG.md:2906`; `app/ponto/services/cartorio.py:979-992`; `app/ponto/services/lastro.py:150-163`.
- **2910/CONTRACT:** Fechada sem prova. Caso sintético `orfas=['21:00'],n_orfas=2` gera segunda sobra `?`. Leitura estrita proibida antes de zerar passivo. `app/docs/BACKLOG.md:2909`; `app/escala/services/leitor_celula.py:254-277`; `app/docs/PROMPTS.md:2207`.

Corte vigente de entrada `app/docs/CORTES.md:1094`, `CLAUDE.md:255-283`. Os cortes TIPO específicos estão registrados em `PROMPTS.md:2199,2201,2207`, texto literal no CORTES [nao verificado]. Nenhuma obra independente fica demonstrada com a medida disponível.

Consultas de estoque sobre `CelulaDia`, por competência real de cada empresa em `folha/export.py:51-55`, com `data__range=janela_competencia(e,m,y)`, `colaborador__empresa=e`, contando pares distintos de `(colaborador_id,data)` e colaboradores distintos (`escala/models.py:1979-1998,2077,2133`). Predicados enviados ao agente principal.

_3220 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
