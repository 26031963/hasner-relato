# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 15:02** · publicado em **20/12/2026 15:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 15:02 · sessao a83371d03cc5 · BO-ROTULO-FILA-DO-LAUDO-J1 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/folha/retrato_folha.py:581

## 1. Entrega

Cura construída sobre a base `acab1f73960a8dedf7ba6fa3489cac026baa9820`, nos quatro arquivos autorizados. Sintaxe e `git diff --check` aprovados. Suite, RED e mutantes [nao verificado].

A linha com múltiplos donos publicados passa a apresentar as contagens por dono e o encaminhamento por data. A gaveta usa a oferta vigente para apresentar a ação. (`app/folha/retrato_folha.py:581–649`).

LEI-AKITA: origem=app/folha/retrato_folha.py:581, testemunha=tarefas_retencao gravada e oferta vigente da gaveta, RED=app/folha/tests/test_dono_cadastral_do_dia.py:420, quem-mais-le=resumo, PDF, raio-X e gaveta, juizes novos=0, padrao=fonte única

## 2. Decisões

| Decisão | Implementação | Evidência |
|---|---|---|
| D1 | Contagem compartilhada de datas distintas por dono. | `app/folha/retrato_folha.py:587`, `:612`, `:645` |
| D2 | Preservação do caminho cadastral, do dono único e da foto legada. | `app/folha/retrato_folha.py:587`, `:602`, `:631`, `:1152` |
| D3 | Rótulo agregado com os donos e respectivas contagens. | `app/folha/retrato_folha.py:646`, `:683` |
| D4 | Ação vigente por data, estado informado pelo leitor e resposta no app. Sem oferta fornecida, leitura da ação gravada. | `app/folha/retrato_folha.py:595–608`, `:1214` |
| D5 | Dono diário, deduplicação do texto e preservação da negativa de acesso. | `app/folha/retrato_folha.py:600`, `:1127`, `:1150–1157` |
| D6 | Preservação dos rótulos de Hoje e das linhas que entram na folha ou seguem para módulo próprio. | `app/folha/retrato_folha.py:617`, `:643` |
| D7 | Alterações restritas à apresentação dos dados já carregados. | `app/folha/retrato_folha.py:581–649`, `:1150–1157`, `:1212–1227` |
| D8 | Uma única expectativa existente alterada. | `app/folha/tests/test_retrato_porta_pelo_motivo.py:439` |
| D9 | Três testes novos com datas fixas. | `app/folha/tests/test_dono_cadastral_do_dia.py:420`, `:452`, `app/folha/tests/test_retrato_folha_quadros.py:114` |

Na união de linhas parcialmente legadas, a condição nova considera os donos dos registros datados publicados. O caminho cadastral conserva a contagem histórica das partes legadas. Essa interpretação de D1 e D2 está coberta em `app/folha/tests/test_retrato_folha_quadros.py:165–168`.

## 3. RED-CERTO

Os motivos abaixo foram identificados por leitura da BASE. A execução permanece [nao verificado].

| Teste novo | RED esperado na BASE | [nao verificado]
|---|---|
| `test_dono_unico_em_dois_dias_e_misto_sem_aviso_nos_quatro_leitores` — `app/folha/tests/test_dono_cadastral_do_dia.py:420` | Depois da inclusão do dia Colab, falta `Admin (2)\nColab (1)` nos leitores e faltam os rótulos diários. |
| `test_misto_sem_aviso_le_estado_vigente_e_preserva_dono_sem_acesso` — `app/folha/tests/test_dono_cadastral_do_dia.py:452` | O estado da ação negada ou indisponível omite o dono publicado. |
| `test_misto_com_sem_porta_preserva_legado_e_le_a_mesma_contagem` — `app/folha/tests/test_retrato_folha_quadros.py:114` | A linha publicada conserva o rótulo agregado `Colab`, omitindo Admin e Sem porta. |

O primeiro teste também cobra os quatro leitores antes da inclusão do segundo dono. O terceiro cobra a preservação da foto legada e a dependência dos dois formatadores em relação ao mesmo ajudante. (`app/folha/tests/test_dono_cadastral_do_dia.py:427–429`, `app/folha/tests/test_retrato_folha_quadros.py:120–134`, `:161–168`).

## 4. Os dez testes da volta 1 [nao verificado]

Compatibilidade avaliada por leitura. Resultado da execução [nao verificado].

| Arquivo e linha | Motivo da compatibilidade ou alteração |
|---|---|
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:294` | Um dia Admin. Conserva o texto agregado do cartão. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:313` | Dias com o mesmo encaminhamento de vínculo, conforme a fixture em `:197`. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:316` | Um dia com encaminhamento ao editor, conforme `:205`. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:344` | Duas ações distintas do mesmo dono Admin. Conserva a união dos textos dos botões. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:411` | Um dia Admin com encaminhamento à ausência. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:439` | **Alterado** de `Admin` para `Admin (1)\nSem leitura (1)`, conforme D8. |
| `app/folha/tests/test_os6_botao_do_dia_c3.py:85` | Um dia Admin sem verbo. Conserva `retrato sem verbo por data`. |
| `app/folha/tests/test_os6_botao_do_dia_c3.py:277` | Uma publicação Admin com cartão e calendário. Conserva o texto agregado. |
| `app/folha/tests/test_os6_botao_do_dia_c5.py:66` | Um dia Admin cuja oferta desapareceu. Conserva a ausência dos textos das ações indisponíveis. |
| `app/folha/tests/test_haiku_fora_da_folha.py:604` | A fixture retém um único dia da pessoa, conforme `:423–477`. Conserva as frases do fio nas transições em `:615`, `:619` e `:642`. |

Nenhum dos outros nove apresentou necessidade de alteração por leitura.

## 5. Mutantes propostos

Todos os mutantes estão pendentes de execução pelo Code.

### M1. Condição por qualquer dia publicado [nao verificado]

Em `app/folha/retrato_folha.py:587`:

**Antes**

```python
if not avisos and len(_datas_por_dono(linha)) <= 1:
```

**Depois**

```python
if not avisos and not any(
    r.get('data') for r in linha.get('tarefas_retencao') or ()
):
```

Asserção que deve matar o mutante em `app/folha/tests/test_dono_cadastral_do_dia.py:428`:

```python
self.assertEqual(self._resumo(resposta)['destrava'], 'Validar no fio')
```

### M2. Condição nova sempre falsa

Em `app/folha/retrato_folha.py:587`:

**Antes**

```python
if not avisos and len(_datas_por_dono(linha)) <= 1:
```

**Depois**

```python
if not avisos:
```

A igualdade dos rótulos diários em `app/folha/tests/test_dono_cadastral_do_dia.py:446` deve matar o mutante.

Para o formatador agregado, mutar `app/folha/retrato_folha.py:646`:

**Antes**

```python
if len(por_dono) > 1:
```

**Depois**

```python
if len(por_dono) > 1 and avisos_cadastrais_da_linha(linha):
```

A expectativa `Admin (2)\nColab (1)` em `app/folha/tests/test_dono_cadastral_do_dia.py:441` deve matar esse mutante.

### M3. Ação gravada em vez da vigente

Em `app/folha/retrato_folha.py:597`:

**Antes**

```python
texto_das_portas(p for p in portas_visiveis if p.get('data') == data)
```

**Depois**

```python
texto_das_portas_gravadas([registro]) or DESTRAVA.get(fio, '')
```

Asserção que deve matar o mutante em `app/folha/tests/test_dono_cadastral_do_dia.py:479`:

```python
self.assertNotIn('Validar no fio', self._resumo(resposta)['destrava'])
```

### M4. Contagem própria no formatador diário

Em `app/folha/retrato_folha.py:587`:

**Antes**

```python
if not avisos and len(_datas_por_dono(linha)) <= 1:
```

**Depois**

```python
nomes = {
    ROTULO_DO_DIA_SEM_ACAO.get(r.get('fio'))
    or ROTULO_DO_DONO.get(r.get('dono'), '')
    for parte in linha.get('linhas_gravadas') or (linha,)
    for r in parte.get('tarefas_retencao') or ()
    if r.get('data')
}
if not avisos and len(nomes - {''}) <= 1:
```

Asserção que deve matar o mutante em `app/folha/tests/test_retrato_folha_quadros.py:163`, dentro do controle do ajudante compartilhado:

```python
self.assertEqual(rf._rotulos_dos_dias_publicados(linha), {})
```

### M5. Dono repetido

Em `app/folha/retrato_folha.py:600`:

**Antes**

```python
' · '.join(dict.fromkeys(filter(None, (dono, acao, *estado.split(' · ')))))
```

**Depois**

```python
' · '.join(filter(None, (dono, acao, *estado.split(' · '))))
```

A igualdade em `app/folha/tests/test_retrato_folha_quadros.py:154` deve matar o mutante, pois exige `Sem porta` uma única vez.

## 6. Verificação e pendências

- Sintaxe dos quatro arquivos aprovada mediante `compile()` em memória, com `PYTHONDONTWRITEBYTECODE=1`.
- `git diff --check` concluído com código zero.
- Os escritores permanecem na BASE. (`app/folha/portas_retencao.py:367`, `app/folha/retrato_folha.py:1300`, `app/folha/management/commands/lavrar_retrato_folha.py:77`).
- Algumas janelas iniciais de leitura excederam o limite solicitado de aproximadamente 120 linhas.
- Execução da suite, comprovação dos REDs, morte dos mutantes, equivalência integral dos HTMLs e efeito sobre os 113 colaboradores da sonda [nao verificado]. [nao verificado]

A certificação da obra cabe ao Code e ao opus verificador.

## 20/12 15:00 · sessao a614493a15cb · - · - · origem=Ronald (tmux)

M confirma regressão da identidade escalar, mesma classe de B3. A perda ocorre em `app/chamados/juizes.py:616`, e a recusa se completa em `app/chamados/services/materializacao.py:556–591,746–755`. A correção precisa impedir a comparação nominal do marco escalar, pois recuperar o tipo sozinho ainda produziria divergência e recusa.

O censo encontrou três filtros que exigem hora e um quarto leitor que exige horas ordenáveis:

- `entrada_de_marco`, `app/chamados/juizes.py:616,644`.
- `motivo_retratacao`, `app/ponto/supra_juiz.py:148–159`.
- `_marcar_cobrancas_orfas`, `app/ponto/management/commands/gerar_celulas.py:259–264`.
- `_relavrar_orfa`, `app/ponto/management/commands/reconciliar_grade.py:443–448`, cuja ordenação de duas horas `None` levanta `TypeError`.

Duas projeções aceitam valores `None`, mas perdem a identidade completa (`app/escala/utils.py:1166–1172`, `app/escala/services/regeneracao.py:196`).

Censo, proposta de sonda para a main e guardas da emissão, validação e materialização enviados ao agente principal. O x8 anunciado não consta do dado fornecido. Comportamento exato dessa função na main [nao verificado].

Total de 17 comandos de leitura. Nenhum arquivo alterado.

## 20/12 14:58 · sessao a11fe9e7ddda · - · - · origem=Ronald (tmux)

**H confirma o defeito do split publicado.** A produção do contraexemplo de parcela única determinada exige passar pelas guardas da composição e permanece [nao verificado]. `app/ponto/juiz_batida.py:1176-1291`.

- O crédito histórico pode sobreviver mesmo quando a composição retorna `conservar_main=True`. O comercial reapura HE diária, atribui ao último período e retorna sem split se esse portador não tiver saída. `app/ponto/motor_calculo_v2.py:3159-3175,3830-3837,3891-3908,1150-1151`.
- O contraexemplo mais adequado ao RED pela porta real é o comercial 16–22, duração60, E16/S17/E18/E23:30. A geometria análoga já consta no teste de borda posicional, com primeira parcela paga e segunda creditada. A nova geometria precisa ser confirmada pelo teste. `app/ponto/tests/test_intervalo_he_parcela_f12.py:111-125`, `app/ponto/turnos.py:393-440,621-658`.
- Crédito e retorno prematuro do split existem no motor da main fornecido em x7. O restante do override comercial foi truncado no anexo, portanto a igualdade integral da reapuração mensal é [nao verificado].
- O split pode ser gravado incorretamente em motor e oráculo, mas o TXT emite HE integral por faixa e adicional noturno integral. O defeito isolado de split não altera os eventos de pagamento. `app/ponto/services/fechamento.py:1218-1221,1423-1426`, `app/ponto/calculador/alimentacao.py:722-731`, `app/folha/export.py:441-460`.
- A fila de mistura exige distinguir fatias. Nas famílias contínuas, `_consumir_intervalo` sempre publica uma decisão, inclusive para período aberto e antes de retornar. A mistura com `None` dentro de uma única fatia contínua fica impedida por essa guarda. `app/ponto/motor_calculo_v2.py:2267-2310,3711-3727`. Mistura efetiva entre diferentes famílias [nao verificado].

Foram utilizados 21 comandos de leitura. Nenhum arquivo alterado.

## 20/12 14:58 · sessao 91928ed257fb · - · - · origem=Ronald (tmux)

**D confirmado.** O caso 295→60 minutos é alcançável pela edição real do cadastro e pelo cartório normal de competência aberta. Com 290 minutos de presença, a guarda inicial rejeita o desconto de 295 e aceita 60 após a edição. A alteração preserva o DNA e a impressão, de modo que o cartório pula a célula antes da nova consulta ao juiz. `app/escala/services/cadastro_tipo.py:240,282,309`, `app/ponto/juiz_batida.py:262,342,840`, `app/ponto/management/commands/gerar_celulas.py:104`, `app/ponto/portas/celula.py:349`, `app/ponto/services/cartorio.py:515,1698,1724`.

A mesma lacuna alcança `intervalo_livre`, `tipo_base` e `tipo_ciclo`, insumos da pergunta escalar. A flag `intervalo_indenizavel` também fica fora da impressão e participa das respostas financeiras do juiz. `app/ponto/services/cartorio.py:515,1725`, `app/ponto/juiz_batida.py:258,326,566,870`.

A classe compartilhada é B4, insuficiência dos insumos para reconhecer corretamente uma fotografia já lavrada. O mecanismo histórico da impressão antecede a publicação escalar, cuja consequência nasce nesta obra. `app/ponto/services/cartorio.py:507,1442,1727`, `x_3_laco_f20d.md`, seção B4.

A medição histórica exata exige prova do instante da alteração da duração. O campo não integra o DNA, e a edição que mantém o DNA não produz regeneração. A trilha completa de alterações da duração permanece [nao verificado]. `app/escala/models.py:109`, `app/escala/services/cadastro_tipo.py:309–352`, `app/ponto/portas/celula.py:349–365`.

RED pela edição cadastral de 295 para 60 e lavra ordinária, exigindo duas identidades sem hora e impressão atualizada. Mutante que retire a duração dos insumos deve restaurar o pulo e falhar nesse RED. A proteção da fotografia entregue exige controle próprio quando apenas a versão muda. `app/ponto/services/cartorio.py:1432,1698,1724–1751`.

Utilizados 17 comandos de leitura. Nenhum arquivo alterado.

## 20/12 14:57 · sessao 91893532af8f · BUG-ORFAO-COM-PAR · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: absorver como fatia da DIA-DA-BATIDA-JUIZ-UNICO e provar a corrida da emissão | onde: app/docs/CORTES.md:854-857

## 1. Completude da sonda

**Sim, pelo envelope recebido.** `completa=1`, zero erros, zero interrupções, 115,69 segundos. Foram consultadas 35.314 perguntas e medidas 7.918 vivas pelo C6. `app/chamados/juizes.py:936-977,1595-1679`.

Dos 770 colaboradores consultados, 496 tiveram geometria medida. O motivo da exclusão dos outros 274 e a implementação de `sonda.py` estão [nao verificado].

Qualquer erro ou estouro de prazo que interrompesse a cobertura invalidaria a afirmação de total completo e eventual conclusão de impacto zero ou abaixo do limiar. Os casos individualmente comprovados continuariam sendo um limite inferior. `CLAUDE.md:233-238`.

## 2. Impacto

Números das respectivas chaves do envelope.

| Medida | Perguntas | Colabs | Colab-dias | Datas distintas |
|---|---:|---:|---:|---:|
| Indevida comprovada | **59** | **31** | **59** | 43 |
| Candidata por PK único do contexto | 10 | 7 | 10 | 9 |
| Ambíguas | 3.720 | 419 | 3.720 | 121 |
| Dia contendo algum par, limite geométrico | 404 | 138 | 404 | 111 |

A associação particular utiliza a identidade da entrada pelo C8. O contexto agregado fornece candidatos cuja identidade histórica permanece [nao verificado]. `app/chamados/juizes.py:2457-2465`, `app/chamados/services/disputa_emissao.py:261-293`.

Há ainda uma cobrança cuja entrada está fechada, mas cujo dia contém outra entrada aberta. A sonda conservadora excluiu esse caso das 59 comprovadas. `app/ponto/turnos.py:1864-1880`.

Os 10 candidatos são compatíveis com a decomposição das 3.720 ambíguas. A interseção individual dos conjuntos está [nao verificado]. Nenhuma dessas medidas foi somada.

## 3. Nascimento nos últimos 14 dias

Das 868 perguntas `orfao_14h` nascidas no período, 17 pertencem ao conjunto comprovado.

| Cronologia das 17 | Perguntas |
|---|---:|
| Saída registrada antes do nascimento, demonstradas | 0 |
| Saída registrada depois do nascimento | 2 |
| Cronologia indeterminada | 15 |

O zero é a quantidade demonstrada por exclusão das duas categorias informadas. A quantidade real que nasceu com a saída registrada está [nao verificado].

A auditoria identifica o nascimento e `Batida.criado_em` permite comparar os registros. A ordem dos commits e a geometria no nascimento estão [nao verificado]. `app/chamados/models.py:3685-3699`, `app/ponto/models.py:27,84`.

## 4. Porta existente

**Uma das 59** recebe `encerra` pelo juiz existente, segundo o envelope. Seu encerramento efetivo na próxima passagem depende de evento disponível e releitura favorável [nao verificado]. `app/chamados/reconciliador.py:1372-1418,1464-1481`.

Sobram **58 perguntas** sem esse veredito no corte medido.

- 15 com célula e lâmpada acesa.
- 43 com célula e lâmpada apagada.

A quantidade adicional encerrável pelas demais portas está [nao verificado]. `app/chamados/reconciliador.py:1868-1880`.

## 5. Entrada da obra

Impacto comprovado por empresa e competência, conforme envelope e juiz K6. `app/folha/export.py:668-708`.

| Empresa | Comp. | Colabs | Colab-dias | Minutos brutos dos pares | Entregue |
|---|---|---:|---:|---:|---|
| 2 | 09/26 | 14 | 24 | 6.136,43 | Sim |
| 2 | 10/26 | 6 | 6 | 1.236,28 | Não |
| 2 | 11/26 | 2 | 2 | 891,31 | Não |
| 2 | 12/26 | 10 | 19 | 10.048,77 | Não |
| 3 | 10/26 | 2 | 4 | 1.266,60 | Não |
| 3 | 11/26 | 3 | 3 | 557,59 | Não |
| 3 | 12/26 | 1 | 1 | 779,46 | Não |

Dinheiro errado exportado [nao verificado]. Os minutos medem a extensão bruta dos pares.

**DECIDIDO PELA LEI ENTRADA-DE-OBRA + LACO-MEDE-IMPACTO: vira fatia da DIA-DA-BATIDA-JUIZ-UNICO | contestavel.**

- **Já faz?** Parcialmente, pois a porta da lâmpada alcança uma das comprovadas. `app/chamados/reconciliador.py:1372-1418`.
- **Quanto afeta?** 31 colaboradores, dos quais 14 em competência entregue. Supera o limiar de dez. `CLAUDE.md:233-238`, `app/docs/CORTES.md:744`.
- **Cabe na origem?** Sim, na alimentação histórica do pareador consumido pelo emissor. `app/ponto/utils_turno_orfao.py:20-31`.
- **Depende de juiz em obra?** Sim. A entrada única pertence à DIA. `app/docs/BACKLOG.md:1929`, `app/docs/CORTES.md:854-857`.

## 6. Contrato da fatia

1. Emissor e consumidores de órfão utilizam a entrada histórica de `turnos_do_colab`. `app/ponto/turnos.py:1864-1880`.
2. A cobrança respeita a identidade particular da entrada e a geometria julgada. `app/chamados/juizes.py:2457-2465`.
3. Emissão e batida concorrentes garantem reavaliação após o último commit pela porta existente. `app/ponto/signals.py:245-257`, `app/chamados/signals.py:272-280`.
4. Releitura serializada pelo colaborador, inclusive nos casos sem célula. `app/chamados/reconciliador.py:1699-1706,1868-1880`.
5. Preservar resposta humana, teto temporal, competência entregue e disponibilidade da batida de chão. `app/chamados/reconciliador.py:1372-1418`, `CLAUDE.md:118-121`.

**REDs exigidos**

- Caso 52340, par noturno existente impede a emissão indevida. `app/docs/BACKLOG.md:3448`.
- Outra entrada realmente aberta no mesmo dia conserva sua cobrança legítima. `app/ponto/utils_turno_orfao.py:31-42`.
- Corrida com e sem célula, nas duas ordens de commit, termina sem a cobrança indevida viva. `app/chamados/reconciliador.py:726-738,1773-1798`.
- Repetição da reavaliação preserva idempotência, resposta humana e competência entregue. `app/chamados/reconciliador.py:1426-1437`, `app/folha/export.py:668-708`.

A reprodução concorrente e a suficiência das portas atuais para todos os casos residuais permanecem [nao verificado]. Esse é o bloqueio do PRONTO preventivo. O passivo segue para conferência do DP pela L-099. `CLAUDE.md:163-172`.

Nenhum arquivo criado, editado ou apagado.

## 20/12 14:57 · sessao 1fd02ae5f52c · O38 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: resolver conflito entre D5 e as assercoes existentes | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:208

**Parei conforme a regra expressa do brief.**

O teste `test_RED_lote_conta_gravada_com_irma_recusada` exige simultaneamente: [nao verificado]

- Uma pergunta validada.
- `nao_gravados == []`.
- `recusados == []`.
- Uma batida criada e a irmã recusada por `COMPETENCIA_APROVADA`.

`app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`

D5 exige apresentar essa recusa no recibo. O template atual somente apresenta motivos pelas duas listas que o teste exige vazias. `app/templates/chamados/partials/_lote_preview.html:7–9`

Preservar ambas as asserções mediante uma chave adicional de avisos exigiria também alterar esse template, que está fora da lista autorizada.

**Entrega interrompida nesse conflito.** Nenhum arquivo alterado. D1–D8, T1–T7, REDs e mutantes permanecem [nao verificado].

## 20/12 14:55 · sessao e51146cac1f0 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e inteira | onde: app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:257

## 1. Entrega

- **D1:** renomeado para `test_RED_c1_par_persistido_recusa_e_colab_nao_reabre_resposta_retirada`. Preservada a primeira metade do teste. A segunda exige a recusa literal da porta, contador zero, fotografia idêntica da pergunta e igualdade integral dos atos persistidos. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:241-264`
- A busca pelo nome antigo encontrou somente sua declaração original na linha 241.
- **D2:** controle já existente. A supervisão reabre em T3, o colaborador responde em T4 e consegue reabrir em T5, totalizando dois atos de REABERTURA. Aproveitada essa cobertura, conforme a instrução de evitar duplicação. `app/chamados/tests/test_saida_noturna_c56_ancora.py:169-187`
- **D3:** acrescentado `q_texto_da_resposta` como `Predicado`, utilizando o `texto_vazio` da fonte. A composta e o juiz de resposta já estavam disponíveis no ambiente. Todas as asserções foram preservadas. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:323-330,362`

O diff contém exclusivamente os dois arquivos autorizados.

## 2. RED-CERTO

| Testemunha | Mutante para o Code | Falha esperada |
|---|---|---|
| D1, resposta retirada pelo ato | Remover `pergunta_respondida(DecisaoPergunta.composta(p)) and` de `app/chamados/juizes.py:1970`. | A porta devolve sucesso e consome uma reabertura, derrubando a igualdade de `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:257`. |
| D2, controle existente | Acrescentar em `app/chamados/juizes.py:1970` uma exclusão de toda pergunta com REABERTURA anterior, independentemente da resposta posterior. | A segunda reabertura recebe recusa, derrubando `app/chamados/tests/test_saida_noturna_c56_ancora.py:184`. |

O D3 é uma adequação do ambiente de execução dos selos existentes. Seu mutante de preservação do lastro continua podendo retirar `and pergunta_sem_lastro_ou_viva(p)` de `app/chamados/juizes.py:1970`, atingindo as expectativas de proteção das perguntas terminais em `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434,442,513,528`.

Execução dos REDs e morte dos mutantes pelo Code [nao verificado].

## 3. D4 — censo dos demais testes [nao verificado]

| Local | Resultado esperado pela leitura |
|---|---|
| `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:302,335` | São os dois cenários cujo resultado muda com a rq6. Ambos já exigem o comportamento corrigido. |
| `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247,264` | A precedência da cobrança da pendente viva já protege as respostas desde a rq5. |
| `app/chamados/tests/test_e4c_f5_guarda_par_s143.py:30,120,133` | Continua exigindo sucesso, pois a DEVOLUÇÃO retira a validação e conserva a resposta. `app/chamados/models.py:5006-5007` |
| `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:299,333,400` | Os casos de RECUSA com texto residual já exigem leitura composta sem resposta vigente. As expectativas permanecem compatíveis. |
| `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:561` | A divergência simulada está na validação. A resposta continua vigente. |

Nenhuma outra expectativa incompatível identificada no censo por leitura. Resultado da suíte desses arquivos [nao verificado]. [nao verificado]

## 4. Prova

- **py_compile:** rc 0 nos dois arquivos alterados, com saída temporária removida após a compilação.
- **C45 sem banco:** a execução direta encontrou `ModuleNotFoundError: django.template`, importado em `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:10`.
- **Ensaio auxiliar em memória:** 10/10 casos passaram com um dublê de `Context` fornecido exclusivamente durante a execução. Os mesmos 10 casos passaram com o seletor anterior simulado em memória. Nenhuma diferença observada nas asserções.
- **Django integral, RED-CERTO e inteira:** [nao verificado]. Homologação a cargo do Code e do opus verificador.

LEI-AKITA: origem=app/chamados/juizes.py:1962, testemunha=DecisaoPergunta.composta, RED=chamados.tests.test_e4c_f5_guarda_reconciliador, quem-mais-le=app/chamados/models.py:2769, app/chamados/services/acoes_disputa.py:121, app/chamados/templatetags/chamados_tags.py:258, app/chamados/views.py:1375, app/api/views.py:2649, juizes novos=0, padrao=juiz unico.

## 20/12 14:55 · sessao 0d1657c9b72f · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir a materialização escalar e a invalidação da impressão | onde: app/chamados/juizes.py:615, app/ponto/services/cartorio.py:515

A volta registra 21.055 testes, zero vermelhos e Ruff zero (`x_5_volta.txt:1`). A ocorrência dos contraexemplos abaixo na frota permanece [nao verificado]. [nao verificado]

## 6. Proteção da ata entregue

**Curada conforme o contrato da f21b.**

- No ramo sem adesão, a chamada original e a reprodução recebem as mesmas batidas, cobertura, chamados, DNA, isenção, cobertura parcial e `sem_adesao`. `app/ponto/services/cartorio.py:1515`, `:1524`.
- No ramo ordinário, ambas compartilham `insumos`, `cel.dna`, `isento` e `detalhes`, inclusive veto, teto, encerramento, fio, cobertura parcial e classe do vínculo. `app/ponto/services/cartorio.py:1675`, `:1693`.
- A reprodução respeita inclusive a inclusão condicional de `isento` pela versão. A condição mora dentro de `impressao_insumos`, que é chamada novamente com a versão anterior. `app/ponto/services/cartorio.py:584`.
- Uma impressão anterior à introdução de `sem_adesao`, quando esse marcador agora vale, pode deixar de ser reproduzível. A relavratura já era possível na f20d, cuja proteção alcançava as identidades especiais. O mesmo vale para outros insumos efetivamente alterados. `x_7_delta.patch`, `app/ponto/services/cartorio.py:1440`, `:1530`.

**Efeito sobre `forcar`.** São chamadores reais o comando `processar_cartorio --forcar`, a relavratura posterior à reescrita da célula, a segunda passada do próprio cartório e o comando administrativo de cobrar dia. A proteção ordinária agora prevalece sobre esses chamadores quando a impressão anterior é reproduzível e a competência está entregue. É a alteração expressa em D2 da f21b. `app/ponto/management/commands/processar_cartorio.py:29`, `:69`, `app/ponto/portas/celula.py:547`, `app/ponto/services/cartorio.py:1155`, `app/chamados/services/cobrar_dia.py:41`, `app/ponto/tests/test_intervalo_regressoes_f21.py:279`.

**Ordem das travas.** O lote toma Empresa antes de Colaborador. Na entrada unitária em ordem inversa, a consulta ordinária usa `obrigatoria=False`, enquanto as identidades especiais continuam exigindo adiamento quando necessário. O teste verifica a relavratura dentro do próprio atomic. `app/ponto/services/cartorio.py:1062`, `:1091`, `:1429`, `:1445`, `:2510`, `app/ponto/tests/test_intervalo_regressoes_f21.py:263`.

**FILA 1 — segunda fonte da versão.** A constante `VERSAO_INTERVALO_ESCALAR` declara 6, mas a proteção e a publicação consultam o literal 6. Uma renumeração da regra poderia alterar a declaração sem alterar os dois leitores. Hoje coincidem. `app/ponto/services/cartorio.py:162`, `:1440`, `:1727`.

## 7. Versão da regra e emissão

O dia da competência 10 recebe versão 4 mesmo diante de fato novo. O B5 verifica precisamente a relavratura desse dia sem introduzir a pergunta escalar. O estoque aberto da versão 5, alcançado pela versão 6, também tem RED próprio. `app/ponto/services/cartorio.py:304`, `:1727`, `app/ponto/tests/test_intervalo_regressoes_f21.py:300`, `app/ponto/tests/test_intervalo_regressoes_f20.py:344`.

**BLOQUEIA 1 — duração alterada sem invalidar a impressão.**

Contraexemplo de leitura:

- Comercial previsto das 07:00 às 12:00, com duas batidas às 07:00 e 11:50. Duração cadastrada inicialmente de 295 minutos. A presença de 290 minutos não comporta o desconto escalar. O juiz devolve zero faltas escalares. `app/ponto/juiz_batida.py:262`, `:342`, `:840`.
- O administrador corrige a duração para 60 minutos pela porta de cadastro. Essa edição é persistida. A derivação de `minutos_jornada` apresentada nessa porta é restrita à criação. `app/escala/services/cadastro_tipo.py:240`, `:282`, `:309`.
- A duração cadastrada não integra o DNA produzido nem a impressão. Mantidos os demais campos, a regeneração considera a célula igual. `app/ponto/management/commands/gerar_celulas.py:104`, `app/ponto/portas/celula.py:349`, `app/ponto/services/cartorio.py:515`.
- Com a célula ordinária já julgada na versão 6, a impressão igual permite o pulo antes de consultar novamente o juiz escalar. A falta que agora deveria produzir duas perguntas permanece sem publicação. `app/ponto/services/cartorio.py:1699`, `:1724`.

A mesma lacuna afeta a afirmação de que somente a versão mudou quando a duração é alterada simultaneamente ao bump. A impressão não testemunha esse insumo. `app/ponto/services/cartorio.py:1442`, `:515`, `app/ponto/juiz_batida.py:155`.

## 8. Consumidores da identidade escalar

Todos os leitores diretos encontrados de `_marcos_cobrados` tratam a identidade de forma compatível.

| Leitor | Tratamento |
|---|---|
| `_lampada` | Compara a identidade integral. `app/ponto/services/lastro.py:92` |
| `marcos_inexistentes` | Consulta a identidade e o modo do DNA. `app/ponto/services/lastro.py:123` |
| `marcos_acesos` | Separa escalares antes da leitura nominal. `app/ponto/services/lastro.py:228` |
| `julgar` | Consulta a ata antes do caminho que usa `split(':')`. `app/ponto/services/lastro.py:384`, `:397` |
| `_texto_da_nota` | Usa motivo, tipo e luz escalar. `app/ponto/services/lastro.py:467` |
| `cobra_marcos_da_ata` | Reconhece o escalar antes do leitor nominal. `app/chamados/services/disputa_emissao.py:830` |

Com `intervalo_livre` ausente, `marcos_inexistentes` devolve **False**, pois exige `is False` explícito. O cartório encerra por inexistência em sua lista `_velhos`, e o modelo usa a mesma resposta na guarda de reconciliação. A ausência da chave não autoriza esses dois encerramentos por inexistência. `app/ponto/services/lastro.py:133`, `app/ponto/services/cartorio.py:1944`, `app/chamados/models.py:1398`.

**BLOQUEIA 2 — leitor residual na materialização da pergunta.**

O problema está fora de `_marcos_cobrados`, em outro leitor do mesmo contexto.

- O produtor publica `intervalo_volta`, tipo `E`, `hora=None`. A fábrica cria a pergunta de hora com o chamado-destino. `app/ponto/juiz_batida.py:267`, `app/chamados/services/disputa_emissao.py:924`.
- `entrada_de_marco` rejeita essa entrada porque exige `_mk.get('hora')`. `app/chamados/juizes.py:615`.
- O materializador perde a prova do tipo `E` e consulta o marco nominal mais próximo. `app/chamados/services/materializacao.py:550`, `:568`.
- No próprio cadastro do B3, 07:00–16:00, a resposta correta de retorno do intervalo às 13:00 fica a 180 minutos da saída nominal `S`, dentro da tolerância de 240 minutos. O leitor da grade fornece os marcos das lâmpadas externas. `app/ponto/tests/test_intervalo_regressoes_f20.py:81`, `app/escala/services/leitor_celula.py:204`, `app/chamados/services/declaracao_texto.py:26`.
- Ao tentar materializar a resposta, `_ts_tipo_do_plantio` recebe `S` para uma pergunta de retorno `E` e recusa a batida por suposto marco oposto. A porta real de materialização retorna sem plantar. `app/chamados/services/materializacao.py:729`, `:750`, `:1554`, `:1561`.

É um chamado produzido legitimamente pela obra cuja resposta correta pode ser recusada pela perda da identidade escalar. O B3 insere as batidas posteriores diretamente pelo ORM, portanto não atravessa esse consumidor. `app/ponto/tests/test_intervalo_regressoes_f21.py:174`, `app/ponto/tests/test_intervalo_regressoes_f20.py:268`.

**FILA 2 — identidade perdida na regeneração.** O marcador `orfa_regeneracao` filtra apenas marcos com hora. Um chamado com as duas identidades escalares passa pelo reconhecimento de cobrança órfã, mas não recebe o marcador. A fila correspondente também apresenta `[None, None]` como marcos cobrados. `app/ponto/management/commands/gerar_celulas.py:257`, `app/escala/services/regeneracao.py:148`, `:196`. Consequência adicional sobre fechamento [nao verificado].

## 9. REDs e mutantes

Os REDs financeiros utilizam cadastro, DNA, batidas ORM e apuração por fatia. B1 passa pelo fechamento mensal e consulta `DiaPago` de motor e oráculo. Os demais conferem diretamente motor, rubricas e releitura. `app/ponto/tests/test_intervalo_regressoes_f17.py:29`, `:70`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:264`, `app/ponto/tests/test_intervalo_regressoes_f21.py:28`, `:57`.

Os REDs de ata atravessam `julgar_colab`, `julgar_celula` e `processar_cartorio`. A entrega é representada por uma linha ORM de `ExportacaoDominio`, reconhecida pelo juiz de entrega. `app/ponto/tests/test_intervalo_regressoes_f17.py:61`, `app/ponto/tests/test_intervalo_regressoes_f20.py:69`, `:77`, `app/folha/export.py:668`.

### Mutações da f21b

| Mutante | Mordida conferida pelo código e pelo placar |
|---|---|
| M1 | Batida de saída alterada em cinco minutos sem mover o carimbo de criação. Exige relavratura. `app/ponto/tests/test_intervalo_regressoes_f21.py:246`, `x_4_placar.txt:4` |
| M2 | A perda da proteção quebra as duas fotografias entregues, com e sem `forcar`. `app/ponto/tests/test_intervalo_regressoes_f21.py:235`, `:279`, `x_4_placar.txt:5` |
| M3 | A trava obrigatória impede a lavra ordinária dentro do atomic em ordem inversa. `app/ponto/tests/test_intervalo_regressoes_f21.py:263`, `x_4_placar.txt:6` |
| M4 | `forcar` deixa de preservar a fotografia cujo único delta é a versão. `app/ponto/tests/test_intervalo_regressoes_f21.py:279`, `x_4_placar.txt:7` |

### Demais mutações

| Mutantes | Evidência |
|---|---|
| N1 | Déficit de 60 na folga multipar. `app/ponto/tests/test_intervalo_regressoes_f21.py:28`, `x_4_placar.txt:10` |
| N2, N2b | HE publicada zero, positiva e com previsto zero. `app/ponto/tests/test_intervalo_regressoes_f21.py:83`, `:91`, `:126`, `x_4_placar.txt:11` e `:12` |
| N3, N3b, N3c, N3d | Identidade, testemunha, inexistência e nota. `app/ponto/tests/test_intervalo_regressoes_f21.py:163`, `x_4_placar.txt:13` a `:16` |
| N5 | Fato novo na competência 10. `app/ponto/tests/test_intervalo_regressoes_f21.py:300`, `x_4_placar.txt:9` |
| N6 | Preservação de HE60. `app/ponto/tests/test_intervalo_regressoes_f21.py:126`, `:147`, `x_4_placar.txt:17` |
| N7, N7b | Bloqueio total e preservação da pendência. `app/ponto/tests/test_intervalo_regressoes_f21.py:133`, `x_4_placar.txt:18` e `:19` |
| N8 | Preservação das faixas positivas e demais casos financeiros. `app/ponto/tests/test_intervalo_regressoes_f21.py:91`, `x_4_placar.txt:20` |
| N4b, N9 | Mortes registradas com múltiplos erros e falhas. `x_4_placar.txt:8`, `:21` |

O motivo individual dos mutantes N permanece [nao verificado]. O anexo fornece nomes e contagens, sem os respectivos patches e rastros das asserções.

## 10. Censo dos campos

| Campo ou conjunto | Escritor e leitores conferidos |
|---|---|
| `intervalo_livre`, `marcos`, `dna_versao` | `gerar_celulas.py:104` publica. `juiz_batida.py:342`, `cartorio.py:515`, `:1725` e `lastro.py:133` leem. |
| Duração cadastrada | `escala/services/cadastro_tipo.py:248` grava. `juiz_batida.py:155` lê. A ausência na impressão causa o bloqueio 1. |
| Previsto e intervalo declarado | `escala/utils.py:1789`, `:2411`, `:2498` consomem `duracao_descontada_do_dia`. A autoridade do previsto está registrada em `app/docs/JUIZES.md:136`. |
| `marcos_intervalo_faltantes`, `marcos_intervalo_acesos` | Juiz em `juiz_batida.py:842`, `:849`. Lavra em `cartorio.py:1746`, `:1751`. Leitores em `lastro.py:92`, `chamados/juizes.py:1027`, `:1068`, `:1559`, `relatorios/furos.py:66` e `folha/export.py:1335`. |
| `marcos_faltantes`, `horario_previsto`, `atraso_min` do chamado | Emissão e atualização em `detectar_ausencias.py:560`, `:721`. Fábrica em `disputa_emissao.py:831`, `:980`. Leitores residuais nos bloqueio 2 e fila 2. |
| `impressao`, `julgada_em`, `ata`, `veredito`, `protestos` | Cartório pelas portas de lavra e carimbo em `cartorio.py:2261`, `:2290`, `ponto/portas/celula.py:1646`, `:1817`. Proteção e idempotência em `cartorio.py:1432`, `:1698`. |
| `decisao_intervalo`, `classe`, `classes`, `conservar_main`, `pausas`, `atribuicao`, descontos, déficit e segmentos | Juiz em `juiz_batida.py:226`, `:447`, `:1295`. Motor recebe e publica em `motor_calculo_v2.py:2287`, `:2291`. Leitura financeira em `alimentacao.py:646`, `periodo.py:353`, `regras.py:814`. |
| `valoracao`, `base_financeira_main`, `base_he_comercial`, `regua_noturna`, `base_integral_noturna` | Juiz em `juiz_batida.py:881`, `:920`, `:946`, `:1334`, `:1338`, `:446`. Consumo em `motor_calculo_v2.py:2089`, `:2292`, `:3881`, `:1163`, `alimentacao.py:718`, `regras.py:896`. |
| `parcelas`, `composicao_aberta`, `pendencia_credito`, `parcelas_referencia`, `credito_com_autoridade` | Juiz em `juiz_batida.py:1278`, `:1309`. Motor em `motor_calculo_v2.py:3138`; projeção em `alimentacao.py:630`, `diff_calculador.py:485`. |
| HE50, HE100, dobra e subconjuntos noturnos | Motor em `motor_calculo_v2.py:2074`, `:2209`, `:1163`. Consumo em `alimentacao.py:722`, `regras.py:905`, `periodo.py:821`. |
| `dias_sem_previsto_fora_da_janela`, períodos bloqueados | Motor em `motor_calculo_v2.py:1711`, `:3320`. Identificação e exclusão em `alimentacao.py:45`, `:127`, `:612`, `periodo.py:633`. |
| `periodos_com_decisao_intervalo`, `he_publicada`, `valoracoes_intervalo` | Alimentação em `alimentacao.py:136`, `:722`, `:756`. Rubricas em `regras.py:815`, `:905`. Fechamento em `fechamento.py:1515`, `:1517`. |
| `classes_intervalo`, `respostas_intervalo_f5`, `pendencias_credito` | Projeção em `alimentacao.py:638`, `:768`, `:779`; medição em `diff_calculador.py:485`, `:579`. |
| Pontualidade, tupla com decisão e L-084 | `alimentacao.py:373`, `regras.py:292`, `motor_calculo_v2.py:1170`, `:1862`, `:1880`, `:3318`. |
| `dias_entregues` | Corpo do cartório em `cartorio.py:1448`, `:1742`; seleção da célula retornada à borda em `:1246`. |

O fechamento da cadeia de HE publicada é verificável nos consumidores da f21. A identidade escalar ainda tem um leitor concorrente que perde o tipo do marco, e a impressão omite a duração consumida pelo juiz. Esses são os dois bloqueios deste laudo. O censo exaustivo dos demais leitores transitivos e o alcance na produção permanecem [nao verificado]. [nao verificado]

## 20/12 14:54 · sessao 0383e434032d · O38 · sonda · origem=Code

RESUMO: bloqueia 2 | proximo: completar a medida e corrigir o recibo por pergunta na dz5 | onde: app/chamados/views_cobrar.py:227

## 1. A sonda saiu completa?

**Não.** O envelope registra `completa=0`, 537 erros e cobertura de apenas 247 das 542 disputas em B1 e B2 (45,6%). A autoridade `chamados.juizes.RAMOS_COM_BATIDA` está ausente.

- 91 erros em B1, 445 na etapa disputa e um no lastro da origem.
- 80,53 segundos de execução, nenhuma interrupção e nenhum bloqueio SQL. Prazo estourado [nao verificado].
- Hash efetivamente executado [nao verificado].

A ausência da autoridade compromete a classificação por testemunha de Batida, cuja decisão depende do ramo e do lastro. Os erros impedem tomar os totais de exposição como censo completo ou provar impacto inferior a dez colaboradores. Os registros parciais de guardas conservam seu valor. `app/chamados/juizes.py:751`, `app/docs/CORTES.md:744`.

## 2. Impacto por competência

### B1 — Contagem do par

Dados do envelope, chave `medidas`. A interpretação decorre da validação conjunta e da contagem por iteração. `app/chamados/services/validacao.py:676–689`, `app/chamados/views_cobrar.py:227–232`.

| Competência | Pares admitidos | Perguntas | Colabs | Dias | Minutos previstos |
|---|---:|---:|---:|---:|---:|
| 11/2026 | 2 | 4 | 2 | 2 | 1.320 |
| 12/2026 | 1 | 2 | 1 | 1 | 480 |
| Total parcial | 3 | 6 | 3 | 3 | 1.800 |

Os três pares têm leitura favorável. Se efetivamente validados juntos, projetam três perguntas a menos no contador. A ocorrência real dos três cliques e a confirmação independente das Batidas [nao verificado]. `app/chamados/tests/test_bug_par_projetado.py:108–117`.

### B2 — Repetição de aviso

Dados do envelope, chaves `medidas` e `B2_donas_amostra`. Principais deduplicadas por disputa dentro de cada classe. As recusas por guarda são sustentadas pela porta de escrita, e `invalida` vem da previsão do leitor. `app/chamados/services/materializacao.py:877–894,991–1006,2124–2169`.

| Competência | Evidência | Donas da recusa | Principais | Colabs | Dias | Avisos excedentes projetados | Minutos previstos |
|---|---|---:|---:|---:|---:|---:|---:|
| 09/2026 | Guarda | 9 | 10 | 3 | 5 | 29 | 2.400 |
| 09/2026 | Previsão | 5 | 11 | 3 | 5 | 16 | 2.820 |
| 10/2026 | Previsão | 15 | 27 | 4 | 4 | 84 | 1.860 |
| 11/2026 | Previsão | 1 | 2 | 1 | 1 | 1 | 480 |
| 12/2026 | Guarda | 2 | 43 | 1 | 1 | 84 | 420 |

Das guardas medidas:

- K6, competência 09/2026, oito perguntas donas, dois colaboradores, quatro dias.
- `DATA_EM_DISPUTA`, competência 09/2026, uma pergunta, um colaborador, um dia.
- `DATA_EM_DISPUTA`, competência 12/2026, duas perguntas, um colaborador, um dia.

`app/chamados/services/materializacao.py:2124–2169`.

Deduplicando o envelope inteiro, B2 apresenta **32 perguntas donas, nove colaboradores distintos e 12 colaborador-dias**, parcialmente medidos. Setembro tem quatro colaboradores distintos entre as duas classes. `app/chamados/services/materializacao.py:2376–2384`.

As 204 disputas com múltiplas admitidas representam exposição. Avisos efetivamente repetidos, validações concorrentes desfeitas e minutos financeiros efetivamente alterados [nao verificado]. `app/chamados/services/materializacao.py:2465–2492`.

## 3. Uso real

Registros por **competência atualmente associada à pergunta**, extraídos do envelope.

| Competência | `val_perg_disp` linhas / perguntas distintas | Folga | Folga já existente | Não gravou |
|---|---:|---:|---:|---:|
| 10/2026 | 1.634 / 1.605 | 51 | 35 | 272 |
| 11/2026 | 981 / 978 | 54 | 74 | 106 |
| 12/2026 | 280 / 280 | 5 | 11 | 23 |

`app/chamados/services/validacao.py:572,605,872–889`.

Lotes da prévia, por **mês civil do clique**.

| Mês | Cliques | Pedidas | Validadas no recibo | Recusadas no recibo |
|---|---:|---:|---:|---:|
| Outubro | 60 | 1.158 | 528 | 630 |
| Novembro | 39 | 2.510 | 516 | 1.994 |
| Dezembro | [nao verificado] | | | |

`app/chamados/views_cobrar.py:396–410`.

A auditoria reconheceu 113 registros de lote, dos quais 99 estão discriminados nessa tabela. Também há 1.002 registros `val_perg_disp` em outro formato. A reconciliação integral dos formatos [nao verificado].

O volume demonstra uso frequente da autoridade de validação e do lote. A frequência específica do inline, a competência das perguntas do lote e a probabilidade de ocorrência de cada defeito [nao verificado]. `app/chamados/services/validacao.py:872–876`, `app/chamados/views_cobrar.py:407–409`.

## 4. Decisão pela lei

| Bloqueio | Alcança dez colaboradores? | Competência entregue? | Origem |
|---|---|---|---|
| B1 | Três medidos, total [nao verificado] | [nao verificado] | Preexistente na main |
| B2 | Nove medidos, total [nao verificado] | Sim, dois colaboradores sob guarda K6 na 09 | Regressão de apresentação da dz4 |

**B1 já existe na main.** A porta valida ambas as metades, mas o inline incrementa uma vez por retorno de sucesso. No contraexemplo isolado, a main devolve `validadas=1`, `pendentes=1`. A dz4 corrige as pendências para zero e conserva a contagem incorreta de validações. `app/chamados/services/validacao.py:684–689`, `app/chamados/views_cobrar.py:204–232`, anexo x_1, seção 1.

**B2 é regressão da dz4.** Na main, a casca concatena o aviso, mas o JavaScript apresenta a contagem no sucesso ou somente o primeiro aviso na recusa. A dz4 passa a apresentar múltiplas mensagens, permitindo repetir a mesma dona da recusa. `app/chamados/services/acoes_disputa.py:66–74`, `app/templates/chamados/partials/_lista_chamados.html:156–168`, anexo x_1, seção 1.

O K6 comprova exposição de competência entregue a uma tentativa recusada. Dinheiro exportado incorretamente [nao verificado]. `app/chamados/services/materializacao.py:2124–2131`.

**DECIDIDO PELA LEI — PRINCÍPIO 7b e LACO-MEDE-IMPACTO: continuar com escopo reduzido à entrega obrigatória | contestavel.**

- B1 seria candidato à redução por volume se o censo completo comprovasse o limite. A entrega obrigatória da O38 exige contagem correta.
- B2 deve ser curado pela regra da regressão criada pela volta, independentemente do volume.

`CLAUDE.md:162–167,233–238`, `app/docs/CORTES.md:744`, `app/docs/BACKLOG.md:1499`.

O corte por classe já está presente nesta cópia e manda disparar o laço mesmo com redução do placar quando a classe se repete. `app/docs/CORTES.md:854–857`.

## 5. Contrato da dz5, por item da seção 6 de x_1

| Sítio | Destino |
|---|---|
| `app/chamados/services/validacao.py:684–706,908–913` | **Curar.** Conservar as PKs efetivamente validadas, incluindo a irmã Carolina do par. |
| `app/chamados/services/validacao.py:124–141,916–931` | **Curar.** Consolidar a recusa por dona, preservar causas distintas e erros sem dono. |
| `app/chamados/services/acoes_disputa.py:42–74` | **Curar.** Separar mensagem própria e avisos das irmãs, preservando as respostas do detalhe e do fio. |
| `app/chamados/views_cobrar.py:172,204–232` | **Curar.** Contar por PK selecionada, relida pela composta vigente, e calcular pendências na mesma leitura final. |
| `app/chamados/services/validacao.py:1144–1225` | **Curar.** Usar a mesma unidade no lote, preservando a classe A. A elegibilidade simultânea das duas metades [nao verificado]. |
| `app/templates/chamados/partials/_lista_chamados.html:156–168` | **Curar.** Um toast com contagem e avisos consolidados por dona. |

**Lista ou aviso ao DP:**

- As oito perguntas barradas por K6 devem conservar a competência entregue e seguir para Pauta DP. `app/chamados/services/materializacao.py:877–894`.
- As três perguntas com `DATA_EM_DISPUTA` devem indicar a necessidade de conferência da data. `app/chamados/services/materializacao.py:2135–2169`.
- As 21 recusas previstas como `invalida` entram como lista a conferir. Seu desfecho efetivo [nao verificado].

Os cinco REDs da seção 6 continuam pertinentes ao contrato de contagem e apresentação. A corrida efetiva em produção [nao verificado]. `app/chamados/services/disputa_emissao.py:1801`, `app/chamados/views_cobrar.py:204–232`.

N1 e N3 permanecem dúvidas do laudo. N2 e N4 são lacunas de cobertura descritas no anexo x_1, seção 7. `CLAUDE.md:166–167`.

## 6. Pergunta 25092

O envelope registra para col504, competência 09/2026:

- Disputa 4009 resolvida, K6 entregue e K4 destrancada.
- Validação na coluna e na composta ausentes.
- Materialização em 29/10/2026.
- C6 morta, L-130 não respondida.
- Zero Batidas vinculadas.
- Veto F6 e lastro efetivo [nao verificado].

O estado atual **muda o ponto de partida do caso de origem**. O carimbo de materialização pode corresponder a encerramento sem Batida, conforme o ramo do juiz. `app/chamados/juizes.py:751–810`.

A execução original exigida pelo BACKLOG permanece pendente de prova, com competência trancada e aberta na sombra, examinando mensagem, validação, materialização e Batida. A cura do BO original [nao verificado]. `app/docs/BACKLOG.md:1499`.

## 20/12 14:53 · sessao dab7950dec75 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: curar o split noturno da HE do crédito aberto e testar dias mistos | onde: app/ponto/motor_calculo_v2.py:1148

O placar fornecido registra 21.055 testes verdes e Ruff zero no hash solicitado. Os mutantes pertencem à f21b. `x_5_volta.txt:1`, `x_4_placar.txt`. [nao verificado]

O anexo x_8 termina no título da seção dos bloqueios. A correspondência B1–B7 foi recuperada pelo brief e pelos REDs. O x_9 não consta do material recebido. A confirmação independente do hash permanece [nao verificado].

## 1. Os sete bloqueios

Contas em minutos.

| Bloqueio | Verificação da cura |
|---|---|
| B1 — déficit na folga | **Curado.** T90 + 420 = 510, I60, HE100 = 450, HE100 noturna = 420, noturnas legais = 480. O déficit valorado chega antes da bifurcação. `app/ponto/calculador/regras.py:802-881`, `app/ponto/tests/test_intervalo_regressoes_f21.py:28-40`. |
| B2 — HE multipar | **Curado.** P660, T600 + 150 = 750, I60. Cada período publicou HE0. Os dois leitores conservam esse zero. `app/ponto/calculador/alimentacao.py:720-753`, `app/ponto/calculador/periodo.py:821-896`, `app/ponto/tests/test_intervalo_regressoes_f21.py:83-89`. |
| B3 — lastro escalar | **Curado.** As duas identidades sem hora passam de duas faltas para duas testemunhas, 12:40 e 13:40. A nota identifica motivo e luz. A troca para pausa fixa permite reconhecer a extinção dos marcos anteriores. `app/ponto/services/lastro.py:76-134`, `app/ponto/services/lastro.py:381-402`, `app/ponto/services/lastro.py:467-478`, `app/ponto/tests/test_intervalo_regressoes_f21.py:163-213`. |
| B4 — estoque entregue | **Curado no contrato da f21b.** A guarda reproduz a impressão com versão anterior, mantendo os demais argumentos. Protege a fotografia entregue inclusive com `forcar`. A batida alterada em cinco minutos invalida a proteção. `app/ponto/services/cartorio.py:1432-1450`, `app/ponto/services/cartorio.py:1525-1530`, `app/ponto/services/cartorio.py:1683-1697`, `app/ponto/tests/test_intervalo_regressoes_f21.py:235-287`. |
| B5 — competência anterior | **Curado.** Outubro permanece na versão 4. A condição `>= 6` impede as duas novas faltas escalares, mesmo com fato novo e emissão no horizonte. `app/ponto/services/cartorio.py:1727-1731`, `app/ponto/tests/test_intervalo_regressoes_f21.py:300-319`. |
| B6 — previsto zero | **Curado.** Bruto360 − desconto300 = T60. P0, I0, HE50 = 60 conforme o escritor. `app/ponto/tests/test_intervalo_regressoes_f21.py:103-131`, `app/ponto/calculador/regras.py:905-919`. |
| B7 — bloqueio total | **Curado no caso isolado.** Os 60 trabalhados tornam-se pendência60. T0, I0, HE0 e N0. A decisão anterior fica fora dos consumidores. `app/ponto/motor_calculo_v2.py:1693-1712`, `app/ponto/calculador/alimentacao.py:127-133`, `app/ponto/calculador/periodo.py:633-635`, `app/ponto/tests/test_intervalo_regressoes_f21.py:133-145`. |

A conservação de HE positiva também possui controle com T900, P660, HE240 repartida em 120/120 e 30 minutos noturnos em cada faixa. `app/ponto/tests/test_intervalo_regressoes_f21.py:91-101`.

## 2. Momento da publicação da HE

Nos resultados mensais fechados, a alimentação lê as rubricas após os escritores do motor. A janela antecede a valoração do período, o bloqueio total vem depois e o comercial reapura a HE por dia. A dobra composta possui escritor próprio. `app/ponto/motor_calculo_v2.py:3360-3379`, `app/ponto/motor_calculo_v2.py:3011`, `app/ponto/motor_calculo_v2.py:3820-3908`, `app/ponto/services/fechamento.py:1517`.

O abono posterior atua sobre atraso e os campos da grade. Alteração posterior das cinco rubricas de HE por esse caminho [nao verificado]. `app/ponto/services/fechamento.py:1256-1267`, `app/ponto/services/dia_pago.py:460`.

**BLOQUEIA 1 — HE noturna no portador aberto comercial.**

O motor possui produtor de crédito fechado representado por período aberto. A reapuração comercial grava o excedente no último período do dia e chama `_aplicar_he_noturna`. Essa função retorna imediatamente quando `periodo.saida` é ausente. `app/ponto/motor_calculo_v2.py:3105-3175`, `app/ponto/motor_calculo_v2.py:3899-3908`, `app/ponto/motor_calculo_v2.py:1148-1153`.

Contraexemplo calculado para uma composição reconhecida com uma única parcela creditada:

- Cadastro 16h–22h, pausa60, P300.
- Crédito fechado 16h–23h30, gozo60, T390, I0.
- HE50 = 390 − 300 = 90, integralmente após 22h.
- O portador aberto recebe HE50 = 90 e conserva HE50 noturna = 0. O oráculo publica esse zero. `app/ponto/motor_calculo_v2.py:3830-3835`, `app/ponto/motor_calculo_v2.py:3891-3908`, `app/ponto/calculador/alimentacao.py:722-731`.

O defeito está no escritor mensal. A f21 generaliza o consumo da publicação defeituosa. Reconhecimento dessas batidas específicas pelo pareador e ocorrência em estoque real [nao verificado].

## 3. Períodos mistos

**FILA 1 — mistura de períodos com e sem decisão.** A HE publicada soma todos os períodos normais sobreviventes. Porém, o déficit soma somente os períodos presentes em `periodos_com_decisao_intervalo`. `app/ponto/calculador/alimentacao.py:612-619`, `app/ponto/calculador/alimentacao.py:722-759`, `app/ponto/calculador/regras.py:815-834`.

Contraexemplo na entrada do consumidor. Dois períodos de T420 cada, ambos com I60 no motor, somente um com decisão. Motor I120, oráculo I60. Se existir uma única decisão determinada, a substituição de `mins` pelo período individual também permite perder os 420 minutos do outro período. `app/ponto/calculador/alimentacao.py:658-674`. Produção dessa combinação pelo pareamento e composição de fatias [nao verificado].

Para períodos bloqueados e sobreviventes, a exclusão fecha a soma da HE enquanto o objeto bloqueado conserva HE0. O caso isolado está provado pelo RED B7. A combinação multipar com bloqueio parcial [nao verificado]. `app/ponto/calculador/alimentacao.py:127-133`, `app/ponto/calculador/alimentacao.py:612-731`.

Na mistura normal e FT, há teste de partição com T240 normal, 240 de HE de feriado da FT e HE50 normal de 60. Os números entram juntos em `_rubricas_da_particao_ft`. A utilização integral dessa partição depende do ramo `folga_particionada`. Existência de dia misto classificado como trabalho na entrada de `do_dia` [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:1294`, `app/ponto/calculador/alimentacao.py:425-469`, `app/ponto/calculador/regras.py:802-846`.

## 4. Identidade do período bloqueado

**FILA 2 — identidade insuficiente.** O escritor registra dia, minutos e hora crua em HH:MM. O leitor exige dia, HH:MM e pontas efetivas iguais. Nenhuma identidade individual é conservada por esse casamento. `app/ponto/motor_calculo_v2.py:1693-1712`, `app/ponto/calculador/alimentacao.py:45-56`.

- Falso positivo possível na entrada do consumidor: dois objetos no mesmo dia julgado, entradas 07:00:05 e 07:00:45, ambos colapsados, somente um registrado na pendência. O leitor seleciona os dois. Produção dessa combinação após deduplicação [nao verificado].
- Falso negativo possível se o fuso ativo divergir do fuso da casa. O escritor usa `localizar`, enquanto o leitor usa `timezone.localtime`. Entrada 07:00 UTC−3, leitura em UTC = 10:00. Perde-se o casamento e a decisão de desconto300 do B7 volta à alimentação. Divergência de fuso em caminho de produção [nao verificado]. `app/ponto/motor_calculo_v2.py:73-79`, `app/ponto/calculador/alimentacao.py:55-56`, `app/ponto/calculador/alimentacao.py:658-674`.

## 5. Déficit antecipado e detalhe

Fora da folga particionada, a base continua sendo `_trab_he + _pausa_he` quando falta previsto. Na folga particionada usa-se o trabalhado integral mais a pausa. No intermitente, a seleção continua pelo primeiro caso. Mudança numérica causada exclusivamente pela movimentação do bloco nesses dias [nao verificado]. `app/ponto/calculador/regras.py:798-834`, `x_7_delta.patch`.

**FILA 3 — mudança de sentido do detalhe da HE.** `extra_min` passa a significar a soma publicada das faixas, descontada a dobra. `limite_he_min` continua representando a referência cadastral. `app/ponto/calculador/regras.py:904-919`.

Contraexemplo B2. A antiga explicação diária era T750 − limite720 = 30. A HE publicada é 0. Agora o detalhe contém limite720 e extra0. [nao verificado]

O leitor `--abrir-he50` do DIFF ainda apresenta os campos como componentes da explicação aritmética diária. A mudança atinge essa leitura diagnóstica. Leitor financeiro de `piso_base_min` [nao verificado]. `app/ponto/management/commands/diff_calculador.py:555-575`.

A lavratura do oráculo substitui os valores das rubricas na fotografia própria. A exportação utiliza a versão motor. `app/ponto/services/fechamento.py:1504-1542`, `app/ponto/services/dia_pago.py:354-366`.

## 20/12 14:52 · sessao f5e3a6257635 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: absorver como fatia da DIA-DA-BATIDA-JUIZ-UNICO e provar a corrida da emissão | onde: app/docs/CORTES.md:854-857

## A. Sonda de impacto

Três decisões de medição fundamentam a sonda.

- A vitalidade vem diretamente do C6, inclusive para perguntas com carimbo anterior. A geometria vem de uma chamada explícita a `turnos_do_colab` por colaborador, com instante comum de corte. Os juízes complementares conservam suas consultas internas. `app/chamados/juizes.py:936-977,1595-1679`, `app/ponto/turnos.py:1864-1880`.
- A associação particular exige testemunha. O contexto agregado da disputa oferece PKs candidatos, enquanto o chamado-destino pode identificar a entrada pelo C8. A sonda distingue essas duas forças de evidência. `app/chamados/models.py:3029-3045`, `app/chamados/services/disputa_emissao.py:261-293`, `app/chamados/juizes.py:2457-2465`.
- O nascimento individual é recuperado pela auditoria `pergunta_emitida`. A comparação utiliza `Batida.criado_em`, pois `timestamp` representa o instante da marca. A ordem efetiva dos commits e a geometria vigente no nascimento permanecem [nao verificado]. `app/chamados/models.py:3685-3699`, `app/ponto/models.py:27,84`.

A sonda abaixo foi elaborada para o envelope de x_2. Execução em produção [nao verificado].

```python
import datetime as dt                       # stdlib [nao verificado]
import json                                 # stdlib [nao verificado]
import logging                              # stdlib [nao verificado]
import re                                   # stdlib [nao verificado]
import signal                               # stdlib [nao verificado]
import time                                 # stdlib [nao verificado]

from collections import Counter, defaultdict  # stdlib [nao verificado]
from contextlib import redirect_stdout, redirect_stderr  # stdlib [nao verificado]
from itertools import groupby               # stdlib [nao verificado]
from zoneinfo import ZoneInfo               # stdlib [nao verificado]

from django.db import connection            # Django [nao verificado]
from django.utils import timezone            # Django [nao verificado]

from core.models import LogAuditoria         # app/core/models.py:285

from chamados.models import (                # app/chamados/models.py
    PerguntaDisputa,                         # :3005
    DecisaoPergunta,                         # :4816
)
from chamados.juizes import (                # app/chamados/juizes.py
    _dia_de_turno_da_pergunta,                # :346
    pergunta_viva,                           # :936
    fato_do_marco_no_espelho,                # :1004
    pergunta_respondida,                     # :1745
    motivos_atendidos,                       # :2443
    chave_do_turno,                          # :2457
)
from chamados.reconciliador import (         # app/chamados/reconciliador.py
    MOTIVOS_ORFA,                            # :1352
    _orfas_abertas,                           # :1355
    veredito_orfa,                            # :1372
)
from folha.export import competencia_entregue  # app/folha/export.py:668
from ponto.turnos import turnos_do_colab      # app/ponto/turnos.py:1864
from ponto.janelas import (                  # app/ponto/janelas.py
    corte_da_empresa,                        # :48
    periodo_apuracao_atual,                   # :36
)


TZ = ZoneInfo("America/Sao_Paulo")
PRAZO = 420
MAX_IDS_ERRO = 3000
MAX_IDS = 50
MAX_BYTES = 19500

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
DESDE = AGORA - dt.timedelta(days=14)
INICIO = time.monotonic()


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    """Suprime texto bruto, inclusive de excecoes e juizes."""

    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
cobertura = Counter()
contexto = [0, "inicio"]


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1
    if len(erros_colab) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()
    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        erro(*contexto)
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        erro(*contexto)
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def nova_metrica():
    return {
        "perguntas": set(),
        "colabs": set(),
        "dias": set(),
        "datas": set(),
        "pares": {},
    }


metricas = defaultdict(nova_metrica)
competencias = defaultdict(nova_metrica)
entregas = {}
residuos = []
total_residuos = 0
fim_normal = False
interrupcao = 0


def acumular(m, p, dia, pares=()):
    cid = p.disputa.colaborador_id

    m["perguntas"].add(p.pk)
    m["colabs"].add(cid)

    if dia is not None:
        m["dias"].add((cid, dia))
        m["datas"].add(dia)

    for t in pares:
        if t.entrada is None or t.saida is None:
            continue

        chave = (t.entrada.pk, t.saida.pk)
        # Intervalo bruto entre as pontas devolvidas pelo juiz.
        # app/ponto/turnos.py:43,319-331
        m["pares"][chave] = (
            t.saida.timestamp - t.entrada.timestamp
        ).total_seconds()


def marcar(estrato, chave, p, dia, pares=()):
    acumular(metricas[(estrato, chave)], p, dia, pares)


def resumir(m):
    return [
        len(m["perguntas"]),
        len(m["colabs"]),
        len(m["dias"]),
        len(m["datas"]),
        len(m["pares"]),
        round(sum(m["pares"].values()) / 60, 2),
    ]


def objeto(valor):
    return valor if isinstance(valor, dict) else {}


def pk_valido(valor):
    if type(valor) is int and valor > 0:
        return valor
    if isinstance(valor, str) and valor.isdecimal():
        return int(valor)
    return None


def ids_contexto(p):
    # Evidencia disponivel no agregado atual.
    # app/chamados/detector_anomalias.py:34-53
    # app/api/views.py:640-650
    ctx = objeto(p.disputa.contexto)
    orfao = objeto(ctx.get("orfao_14h"))
    consecutiva = objeto(ctx.get("entrada_sem_saida"))

    ids = {
        pk_valido(objeto(item).get("pk"))
        for item in (orfao.get("entradas_pendentes") or [])
        if isinstance(item, dict)
    }
    ids.add(pk_valido(consecutiva.get("entrada_id")))
    ids.discard(None)
    return ids


def estrato_da_pergunta(p, dia):
    if p.motivo == "saida_sem_entrada":
        return "saida_sem_entrada"

    # Legado S87, tambem emitido como orfao_14h.
    # app/api/views.py:608-632,737-745
    ctx = objeto(p.disputa.contexto)
    sse = objeto(ctx.get("saida_sem_entrada"))

    if sse and (
        not sse.get("data")
        or dia is None
        or sse.get("data") == dia.isoformat()
    ):
        return "orfao_14h_contexto_sse"

    return "orfao_14h"


def carregar_nascimentos(perguntas):
    # Trilha exclusivamente do nascimento real.
    # app/chamados/models.py:3685-3699
    # app/core/models.py:298-309
    registros = defaultdict(list)

    ids = [p.pk for p in perguntas]
    for i in range(0, len(ids), 500):
        qs = LogAuditoria.objects.filter(
            acao="pergunta_emitida",
            modelo="PerguntaDisputa",
            objeto_id__in=ids[i:i + 500],
        ).values_list("objeto_id", "criado_em", "valor_depois")

        for pid, quando, depois in qs:
            registros[pid].append((quando, objeto(depois)))

    return registros


def nascimento(p, registros):
    linhas = registros.get(p.pk, ())
    if len(linhas) != 1:
        return None, {}

    quando, depois = linhas[0]
    if quando > AGORA:
        return None, {}

    return quando, depois


def associar_entrada(p, dia, turnos_do_dia):
    """Classifica a evidencia; o pareamento ja veio do juiz."""

    if dia is None:
        return None, "sem_dia"

    ids = ids_contexto(p)

    candidatos = [
        t for t in turnos_do_dia
        if t.entrada.pk in ids
    ]

    ch = p.chamado_destino

    # C8: identidade particular do turno.
    # app/chamados/juizes.py:2443-2465
    if (
        ch is not None
        and ch.colaborador_id == p.disputa.colaborador_id
        and p.motivo in motivos_atendidos(
            ch.categoria, ch.subcategoria
        )
    ):
        chave = chave_do_turno(ch)
        if chave:
            casam = [
                t for t in turnos_do_dia
                if chave_do_turno(
                    entrada_timestamp=t.entrada.timestamp
                ) == chave
            ]

            if len(casam) == 1:
                t = casam[0]
                if candidatos and all(
                    x.entrada.pk != t.entrada.pk
                    for x in candidatos
                ):
                    return None, "conflito_contexto_destino"
                return t, "destino_C8"

            return None, "destino_sem_correspondencia_unica"

    if len(candidatos) == 1:
        return candidatos[0], "contexto_pk_unico"

    if candidatos:
        return None, "contexto_multiplas_entradas"

    return None, "sem_testemunha_particular"


def medir_nascimento(estrato, p, dia, quando, depois, turno):
    # O log e criado_em sao instantes de escrita.
    # app/chamados/models.py:3693-3696
    # app/ponto/models.py:84
    # Ordem de commits e geometria no nascimento [nao verificado]. [nao verificado]

    if quando is None or quando < DESDE:
        return

    if (
        turno.entrada.criado_em >= quando
        or turno.entrada.timestamp > quando
        or "destino_no_nascimento" not in depois
        or depois["destino_no_nascimento"] != p.chamado_destino_id
    ):
        chave = "14d_cronologia_indeterminada"

    elif (
        turno.saida.criado_em < quando
        and turno.saida.timestamp <= quando
    ):
        chave = "14d_saida_registrada_antes_do_nascimento"

    elif turno.saida.criado_em > quando:
        chave = "14d_saida_registrada_depois_do_nascimento"

    else:
        chave = "14d_cronologia_indeterminada"

    marcar(estrato, chave, p, dia, [turno])


def medir_competencia(estrato, p, dia, turno):
    c = p.disputa.colaborador

    if c.empresa_id is None:
        marcar(
            estrato, "competencia_indeterminada",
            p, dia, [turno],
        )
        return

    # Funcoes reais da janela e do K6.
    # app/ponto/janelas.py:36-63
    # app/folha/export.py:668-708
    fim = periodo_apuracao_atual(
        dia, corte_da_empresa(c.empresa)
    )[1]

    chave = (c.empresa_id, fim.year, fim.month)
    if chave not in entregas:
        entregas[chave] = competencia_entregue(
            c.empresa_id, fim.month, fim.year
        )

    entregue = entregas[chave]

    acumular(
        competencias[chave], p, dia, [turno]
    )

    marcar(
        estrato,
        "competencia_entregue" if entregue
        else "competencia_nao_entregue",
        p, dia, [turno],
    )


def residuo(p, dia, turno, motivo):
    global total_residuos
    total_residuos += 1

    if len(residuos) < MAX_IDS:
        residuos.append([
            p.pk,
            p.disputa.colaborador_id,
            dia.isoformat() if dia is not None else None,
            turno.entrada.pk if turno is not None else None,
            turno.saida.pk if (
                turno is not None and turno.saida is not None
            ) else None,
            motivo,
        ])


def medir_destino(estrato, p, dia, turno, universo_porta):
    # A propria lampada e o proprio predicado do carimbo.
    # app/chamados/juizes.py:1004-1043
    # app/chamados/reconciliador.py:1372-1418
    lampada = fato_do_marco_no_espelho(p)
    veredito = veredito_orfa(p, agora=AGORA)

    if p.celula_id is None:
        chave = "sem_celula"
    else:
        luz = {
            True: "acesa",
            False: "apagada",
            None: "indeterminada",
        }[lampada]
        chave = "com_celula_" + luz + "_" + (
            veredito or "sem_veredito"
        )

    marcar(estrato, chave, p, dia, [turno])

    marcar(
        estrato,
        "com_chamado_destino" if p.chamado_destino_id
        else "sem_chamado_destino",
        p, dia, [turno],
    )

    marcar(
        estrato,
        "pai_aberto" if p.disputa.fechada_em is None
        else "pai_fechado",
        p, dia,
    )

    if "gps_mock" in (p.disputa.motivos or []):
        marcar(estrato, "pai_gps_mock", p, dia)

    respondida = pergunta_respondida(
        DecisaoPergunta.composta(p)
    )
    marcar(
        estrato,
        "respondida" if respondida else "sem_resposta",
        p, dia,
    )

    if p.pk in universo_porta:
        marcar(estrato, "universo_porta_lampada", p, dia)
        if veredito == "encerra":
            marcar(estrato, "elegivel_porta_lampada", p, dia)
            return

    residuo(p, dia, turno, chave)


def medir_pergunta(p, por_dia, registros, universo_porta):
    dia = _dia_de_turno_da_pergunta(p)
    estrato = estrato_da_pergunta(p, dia)
    quando, depois = nascimento(p, registros)

    marcar(estrato, "vivas", p, dia)

    if quando is None:
        marcar(estrato, "nascimento_indeterminado", p, dia)
    elif DESDE <= quando <= AGORA:
        marcar(estrato, "nascidas_14d", p, dia)

    turnos = por_dia.get(dia, ())
    pares = [t for t in turnos if t.saida is not None]
    abertas = [t for t in turnos if t.aberto]

    if pares:
        marcar(estrato, "dia_contem_par", p, dia, pares)

    if abertas:
        marcar(estrato, "dia_contem_aberta", p, dia)

    if estrato != "orfao_14h":
        return

    alvo, evidencia = associar_entrada(p, dia, turnos)

    if alvo is None:
        marcar(estrato, "ambiguas", p, dia)
        marcar(estrato, evidencia, p, dia)
        residuo(p, dia, None, evidencia)
        return

    outra_aberta = any(
        t.entrada.pk != alvo.entrada.pk
        for t in abertas
    )

    if outra_aberta:
        marcar(estrato, "outra_entrada_aberta", p, dia)

    if evidencia != "destino_C8":
        marcar(estrato, "ambiguas", p, dia)

        chave = (
            "contexto_pk_unico_fechado"
            if alvo.saida is not None
            else "contexto_pk_unico_aberto"
        )
        marcar(estrato, chave, p, dia, [alvo])
        residuo(p, dia, alvo, chave)
        return

    if alvo.aberto:
        marcar(
            estrato, "entrada_cobrada_aberta",
            p, dia,
        )
        return

    if alvo.saida is None:
        marcar(estrato, "ambiguas", p, dia)
        residuo(p, dia, alvo, "geometria_indeterminada")
        return

    marcar(
        estrato, "entrada_cobrada_fechada",
        p, dia, [alvo],
    )

    if outra_aberta:
        # A denuncia particular perdeu a premissa,
        # mas outra entrada pode sustentar o marco do dia.
        # app/chamados/models.py:3029-3045
        marcar(
            estrato, "fechada_com_outra_aberta",
            p, dia, [alvo],
        )
        residuo(p, dia, alvo, "outra_entrada_aberta")
        return

    marcar(
        estrato, "indevida_comprovada",
        p, dia, [alvo],
    )

    if quando is None:
        marcar(
            estrato, "indevida_sem_nascimento_conhecido",
            p, dia, [alvo],
        )
    elif DESDE <= quando <= AGORA:
        marcar(
            estrato, "indevida_nascida_14d",
            p, dia, [alvo],
        )

    medir_nascimento(
        estrato, p, dia, quando, depois, alvo
    )
    medir_competencia(estrato, p, dia, alvo)
    medir_destino(
        estrato, p, dia, alvo, universo_porta
    )


def medir_colaborador(cid, perguntas):
    vivas = []

    contexto[:] = [cid, "C6"]
    for p in perguntas:
        cobertura["perguntas_consultadas_C6"] += 1
        try:
            if pergunta_viva(p, agora=AGORA):
                vivas.append(p)
        except Exception:
            erro(cid, "C6")

    cobertura["colabs_consultados_C6"] += 1

    if not vivas:
        return

    c = vivas[0].disputa.colaborador

    contexto[:] = [cid, "geometria"]

    # Uma chamada explicita por colaborador com perguntas vivas.
    # app/ponto/turnos.py:1864-1880,3140-3246
    turnos = turnos_do_colab(c, None, None, ate=AGORA)
    cobertura["colabs_com_geometria"] += 1

    # Deduplica a mesma geometria apresentada mais de uma vez.
    por_dia = defaultdict(dict)
    for t in turnos:
        if t.entrada is None:
            continue
        chave = (
            t.entrada.pk,
            t.saida.pk if t.saida is not None else None,
        )
        por_dia[t.data_turno][chave] = t

    por_dia = {
        dia: list(itens.values())
        for dia, itens in por_dia.items()
    }

    contexto[:] = [cid, "nascimentos"]
    registros = carregar_nascimentos(vivas)

    # Universo real da porta, separado da vitalidade C6.
    # app/chamados/reconciliador.py:1355-1362
    universo_porta = set(
        _orfas_abertas([cid]).values_list("pk", flat=True)
    )

    contexto[:] = [cid, "medidas"]
    for p in vivas:
        try:
            medir_pergunta(
                p, por_dia, registros, universo_porta
            )
            cobertura["perguntas_vivas_medidas"] += 1
        except Exception:
            erro(cid, "medidas")

    cobertura["colabs_medidos"] += 1


def executar():
    # C6 decide a vida. Inclui acervo carimbado e legado.
    # app/chamados/juizes.py:1595-1679
    qs = PerguntaDisputa.objects.filter(
        motivo__in=MOTIVOS_ORFA,
    ).select_related(
        "disputa__colaborador__empresa",
        "celula",
        "chamado_destino__celula",
    ).prefetch_related(
        "decisoes",
    ).order_by(
        "disputa__colaborador_id", "pk"
    )

    for cid, grupo in groupby(
        qs.iterator(chunk_size=100),
        key=lambda p: p.disputa.colaborador_id,
    ):
        contexto[:] = [cid, "colaborador"]

        try:
            medir_colaborador(cid, list(grupo))
        except Exception:
            erro(cid, contexto[1])


signal.signal(signal.SIGALRM, alarme)
signal.setitimer(signal.ITIMER_REAL, PRAZO)

try:
    with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
        with timezone.override(TZ):
            with connection.execute_wrapper(so_select):
                with connection.cursor() as cur:
                    cur.execute(
                        "SELECT current_user, current_schema(), "
                        "current_setting('transaction_read_only')"
                    )
                    role, schema, leitura = cur.fetchone()

                    if (
                        role != "leitor"
                        or schema != "juliani"
                        or leitura != "on"
                    ):
                        raise RuntimeError("Ambiente invalido")

                    cur.execute(
                        "SELECT set_config("
                        "'statement_timeout', '8000', false)"
                    )
                    cur.execute(
                        "SELECT set_config("
                        "'lock_timeout', '2000', false)"
                    )

                executar()
                fim_normal = True

[truncado em 20000 de 27909 caracteres]

## 20/12 14:51 · sessao 47958e3bf9d9 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite, seguido do opus verificador | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:44

Construção concluída e sintaxe conferida. A certificação comportamental permanece [nao verificado].

## 1. Decisões executadas

- **D1.** O comando trava a linha de `falta`, invalida o cache e consulta `em_aberto_permitido('falta')` antes da criação do bot e das travas de empresa e colaborador. A recusa vale também no dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:37-49,57,98-101`
- **D2.** Quando a linha estiver ausente, a consulta da trava retorna uma lista vazia e o catálogo continua respondendo pela duração. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-47`; `app/ponto/catalogo/ausencias.py:193-205,278`
- **D3.** A recusa pertence ao comando. A edição do tipo continua disponível pela porta existente. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-49`; `app/ponto/views_tipos_ausencia.py:76-94`; `app/ponto/services/ausencia.py:1989-2002`
- **D4.** O censo estático encontrou a porta de edição do tipo sem aquisição anterior de trava de empresa ou colaborador. O signal correspondente apenas invalida o catálogo. Os leitores do catálogo fazem consulta comum. Nenhum caminho inverso foi encontrado no censo. Impasse em execução concorrente [nao verificado]. `app/ponto/views_tipos_ausencia.py:57-94`; `app/ponto/services/ausencia.py:1989-2002`; `app/ponto/models.py:1281-1284`; `app/ponto/catalogo/ausencias.py:247-251`

Mensagem da recusa, em `app/ponto/management/commands/marcar_abandono_provisorio.py:48-49`:

> O tipo falta esta cadastrado com fim indeterminado. O lote nao roda. Corrija no cadastro de tipos de ausencia.

## 2. Testes entregues [nao verificado]

Todos os cinco testes usam `freeze_time`, comentário com a resposta da regra e `addCleanup(invalidar_cache)` pelo ajudante comum. `app/ponto/tests/test_abandono_nucleo.py:340-449`

| Teste | Asserção exigida | Onde | [nao verificado]
|---|---|---|
| T1 | Recusa, zero ausências, zero chamadas à porta, à trava de empresa e à criação do bot | `app/ponto/tests/test_abandono_nucleo.py:355-372` |
| T2 | Recusa, rejeitada com fim nulo, linha e trilha íntegras, zero chamadas à porta | `app/ponto/tests/test_abandono_nucleo.py:375-402` |
| T3 | Recusa no dry-run | `app/ponto/tests/test_abandono_nucleo.py:405-410` |
| T4 | Cache aquecido com `por_lei`, alteração por `QuerySet.update` e recusa pelo cadastro atualizado | `app/ponto/tests/test_abandono_nucleo.py:413-421` |
| T5 | `FOR UPDATE` do tipo antecede a primeira trava de empresa e de colaborador | `app/ponto/tests/test_abandono_nucleo.py:424-449` |
| T6 | Cobertura existente de criação e reabertura com duração definida | `app/ponto/tests/test_abandono_nucleo.py:242-249,323-337` |

T5 captura também `FOR NO KEY UPDATE`, utilizado pelas travas existentes. O nome `ponto_tipoausencia` corresponde à declaração do modelo. `app/folha/export.py:610-611`; `app/chamados/models.py:3304`; `app/ponto/apps.py:5`; `app/ponto/migrations/0051_tipoausencia.py:13-31`

## 3. RED-CERTO e mutantes

Motivo previsto dos REDs na BASE, por leitura do código.

- T1 e T2. A guarda pode autorizar 20/10 e alcançar a porta de criação ou reabertura mesmo com falta indeterminada. `app/ponto/management/commands/marcar_abandono_provisorio.py:25,130-141`; `app/ponto/services/ausencia.py:576`; `app/ponto/turnos.py:2922-2933`
- T3 e T4. A BASE não possui a recusa cadastral exigida pelos testes. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-57`
- T5. A BASE não adquire a trava de `TipoAusencia`. `app/ponto/management/commands/marcar_abandono_provisorio.py:97-101`

Execução dos REDs [nao verificado].

| Mutante | Texto antes | Texto depois | Asserção que deve matá-lo |
|---|---|---|---|
| Sem recusa | `if em_aberto_permitido('falta'):` seguido de `raise CommandError(...)` | Suprimir o bloco inteiro | T1, T2, T3 e T4, `assertRaisesRegex`. Linhas 367, 396, 409 e 420 do teste | [nao verificado]
| Sem invalidação | `invalidar_cache()` | Suprimir a chamada | T4, `assertRaisesRegex`. Linha 420 |
| Sem trava | `TipoAusencia.objects.select_for_update().filter(...)` | `TipoAusencia.objects.filter(...)` | T5, `assertTrue(indices, ...)`. Linha 443 |
| Recusa tardia | Bloco `if em_aberto_permitido(...)` antes do bot | Mover o bloco para depois de `travar_entrega(empresa_id)` | T1, `travar.assert_not_called()` e `buscar_bot.assert_not_called()`. Linhas 371-372 |
| Recusa somente no apply | `if em_aberto_permitido('falta'):` | `if opts['apply'] and em_aberto_permitido('falta'):` | T3, `assertRaisesRegex`. Linha 409 |

Originais dos mutantes em `app/ponto/management/commands/marcar_abandono_provisorio.py:44-49,98`. Asserções em `app/ponto/tests/test_abandono_nucleo.py:367-449`. Execução dos mutantes [nao verificado].

## 4. Conferência

- `python3 -m py_compile` com `PYTHONDONTWRITEBYTECODE=1` terminou com código **0**, usando prefixo temporário de bytecode posteriormente removido.
- `git diff --check` passou. O diff contém exclusivamente os dois arquivos autorizados. [nao verificado]
- Suite, confirmação dos REDs, eficácia dos mutantes, concorrência e comportamento em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ponto/management/commands/marcar_abandono_provisorio.py:44, testemunha=ponto.catalogo.ausencias.em_aberto_permitido (app/ponto/catalogo/ausencias.py:198), RED=T1-T5 (app/ponto/tests/test_abandono_nucleo.py:355-449), quem-mais-le=app/ponto/turnos.py:2922, app/folha/export.py:668, app/ponto/tests/test_lost_update_ausencia_c5.py:392 e test_lost_update_ausencia_c7.py:91, juizes novos=0, padrao=o mesmo da volta 1, conforme brief.

Classificação MAO UNICA. Certificação e APROVA-DIFF pendentes [nao verificado].

## 20/12 14:48 · sessao 79fcd495c4c5 · O38 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: rodar a sonda de impacto na main antes da nova volta | onde: app/chamados/views_cobrar.py:230

A sonda mede exposição atual ao B1 e ao B2. Para B2, separa as recusas identificadas pelas guardas anteriores à escrita das previstas pelo leitor de aplicação. O resultado posterior à escrita e a repetição efetiva dos avisos permanecem [nao verificado]. `app/chamados/services/materializacao.py:948–1047,2116–2288`

A presença de cada função na main `4c2c73a30` está [nao verificado]. A cópia não disponibiliza o Git. Os imports abaixo estão referenciados na cópia, e a sonda acusa autoridades ausentes sem substituí-las por regras inventadas.

```python
import datetime as dt
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

# Python e Django externos a copia: [nao verificado].
from django.db import connection
from django.utils import timezone


ANO = 2026
MESES = (9, 10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
PRAZO = 420
MAX_IDS_ERRO = 3000
MAX_IDS = 50
NV = "[nao verificado]"

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


class AutoridadeAusente(Exception):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
cobertura = Counter()
contexto = [0, "inicio"]
faltas_main = set()
bloqueios_sql = 0


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1
    if len(erros_colab) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    global bloqueios_sql

    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()
    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        bloqueios_sql += 1
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        bloqueios_sql += 1
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def exigir(modulo, *nomes):
    ausentes = {
        modulo.__name__ + "." + nome
        for nome in nomes
        if not hasattr(modulo, nome)
    }
    faltas_main.update(ausentes)
    if ausentes:
        raise AutoridadeAusente()


def etapa(cid, nome, funcao, *args):
    contexto[:] = [cid, nome]
    try:
        retorno = funcao(*args)
        cobertura[nome] += 1
        return retorno
    except Exception:
        erro(cid, nome)
        return None


def nova_metrica():
    return {
        "registros": set(),
        "perguntas": set(),
        "disputas": set(),
        "colabs": set(),
        "dias": set(),
        "avisos_projetados": 0,
        "excedentes_projetados": 0,
    }


metricas = defaultdict(nova_metrica)
colaboradores = {}
minutos = {}
universo = Counter()
pares_por_dia = defaultdict(set)
donas_b2 = {}
auditoria = defaultdict(nova_metrica)
formatos_auditoria = Counter()
lote_civil = defaultdict(Counter)
origem = {"pergunta": 25092, "encontrada": NV}
fim_normal = False
interrupcao = 0


def competencia(c, dia):
    if dia is None:
        return "sem_dia"

    fim = janelas.periodo_apuracao_atual(
        dia, janelas.corte_da_empresa(c.empresa)
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.strftime("%Y-%m")
    return "fora"


def registrar(classe, c, dia, registro, did, pids,
              avisos=0, excedentes=0):
    mes = competencia(c, dia)
    m = metricas[(mes, classe)]
    novo = registro not in m["registros"]

    colaboradores[c.pk] = c
    m["registros"].add(registro)
    m["perguntas"].update(pids)
    m["disputas"].add(did)
    m["colabs"].add(c.pk)

    if dia is not None:
        m["dias"].add((c.pk, dia))

    if novo:
        m["avisos_projetados"] += avisos
        m["excedentes_projetados"] += excedentes


def composta(p):
    return CM.DecisaoPergunta.composta(p)


def dia_da(p):
    return J._dia_de_turno_da_pergunta(p)


def estado_aplicacao(d, p):
    return M.estado_aplicacao_pergunta(d, p) or {}


def principais_admitidas(vivas):
    # Guardas reais anteriores ao carimbo da validacao.
    # app/chamados/services/validacao.py:781-819
    exigir(
        V, "_resposta_de_hora", "_e_aceite_de_folga",
        "entrega_que_barra_a_validacao",
    )
    exigir(M, "espera_declarado_x_gravado")
    exigir(J, "motivo_implausivel_validacao")

    admitidas = []

    for p in vivas:
        if p.encerrada_no_desligamento():
            continue
        if composta(p).validada_em is not None:
            continue
        if V._resposta_de_hora(p):
            if M.espera_declarado_x_gravado(p):
                continue
        if J.motivo_implausivel_validacao(p):
            continue
        if V._e_aceite_de_folga(p):
            universo["aceite_folga_porta_propria"] += 1
            continue
        if V.entrega_que_barra_a_validacao(p):
            continue

        admitidas.append(p)

    return admitidas


def cartao_alcancavel(d, perguntas):
    # Mesmo seletor da porta inline.
    # app/chamados/services/fio.py:161-183
    # app/chamados/views_cobrar.py:169-177
    donos = {}

    if d.chamado_id:
        donos[d.chamado_id] = d.chamado.colaborador_id

    for p in perguntas:
        if p.chamado_destino_id:
            donos[p.chamado_destino_id] = (
                p.chamado_destino.colaborador_id
            )

    eleitas = F.disputas_do_chamado_em_lote(list(donos))

    return any(
        eleita.pk == d.pk
        and donos[chid] == d.colaborador_id
        for chid, eleita in eleitas.items()
    )


def medir_b1(d, vivas, admitidas, estados, cartao):
    # Funcao real, sem fornecer ts/tipo.
    # Assim chama _validar_o_par (validacao.py:674).
    exigir(M, "par_do_intervalo")
    ids_vivas = {p.pk for p in vivas}
    ids_admitidas = {p.pk for p in admitidas}
    pares = set()

    for p in vivas:
        q, slot, impede = M.par_do_intervalo(d, p)

        if q is None or slot is None or q.pk not in ids_vivas:
            continue

        par = tuple(sorted((p.pk, q.pk)))
        pares.add(par)
        dia = dia_da(p)

        registrar(
            "B1_par_admitido", d.colaborador,
            dia, par, d.pk, par,
        )

        pares_por_dia[
            (competencia(d.colaborador, dia),
             d.colaborador_id, dia)
        ].add(par)

        if cartao:
            registrar(
                "B1_par_com_cartao", d.colaborador,
                dia, par, d.pk, par,
            )

        if (
            p.pk in ids_admitidas
            and estados.get(p.pk) == "aplicavel"
        ):
            registrar(
                "B1_par_testemunha_favoravel",
                d.colaborador, dia, par, d.pk, par,
            )

    return pares


def causa_catalogo(detalhe, estado):
    # app/chamados/catalogo/recusa.py:95-106
    codigo = R.traduzir_recusa(detalhe)[0]
    return codigo if codigo != "OUTRO" else estado


def recusa_atual(d, p):
    """
    -> (causa, nivel).

    guarda: recusa identificada antes da escrita.
    previsao: testemunha real de aplicacao.
    terminal_possivel: pode sair da fila no primeiro ato.
    incerta: falta testemunha suficiente em leitura.
    """
    exigir(
        M, "_k6_que_barra", "_data_em_disputa",
        "espera_na_escrita", "estado_aplicacao_pergunta",
    )

    # Ordem da unidade real.
    # app/chamados/services/materializacao.py:2148-2186
    k6 = M._k6_que_barra(d.colaborador, (p,))
    if k6:
        return k6[0], "guarda"

    if M._data_em_disputa(p):
        return "DATA_EM_DISPUTA", "guarda"

    if M.espera_na_escrita(d, p):
        return "espera_declarado_x_gravado", "guarda"

    # Guarda de anuencia comum aos tres ramos.
    # app/chamados/services/materializacao.py:1475-1502
    if p.tipo_resposta in ("hora", "data_hora", "escolha"):
        if not J.pergunta_respondida(composta(p)):
            return "sem_anuencia", "guarda"

    if p.tipo_resposta == "data_hora":
        exigir(
            M, "instante_da_resposta_data_hora",
            "_recusa_ancora_do_slot", "_dia_do_plantio",
        )

        # app/chamados/services/materializacao.py:1804-1813
        ts = M.instante_da_resposta_data_hora(p, [])
        if ts is None:
            return "data_hora_invalida", "guarda"

        recusa = M._recusa_ancora_do_slot(
            p, M._dia_do_plantio(p, ts), ts
        )
        if recusa:
            return "ancora_recusada", "guarda"

        # O reuso do chokepoint antecede F6.
        # app/ponto/registro_batida.py:184-212
        if janelas.competencia_fechada(d.colaborador, ts):
            return "COMPETENCIA_APROVADA", "previsao"

        return "data_hora_desfecho_incerto", "incerta"

    if p.tipo_resposta != "hora":
        # app/chamados/services/materializacao.py:1871-1891
        return "fora_da_testemunha_hora", "incerta"

    # O plantio de uma irma ja validada exige que a outra
    # metade tambem esteja validada.
    # app/chamados/services/materializacao.py:1957-1967
    par_real = M.par_do_intervalo

    def par_validado(*args, **kwargs):
        kwargs["irma_validada"] = True
        return par_real(*args, **kwargs)

    with patch.object(M, "par_do_intervalo", par_validado):
        leitura = estado_aplicacao(d, p)

    estado = leitura.get("estado")
    detalhe = leitura.get("detalhe", "")

    if estado == "bloqueada_paridade":
        # Absolvicao por identidade pode retirar a dona
        # da proxima passagem.
        # app/chamados/services/materializacao.py:1661-1686
        exigir(J, "fato_do_marco_no_espelho")

        if J.fato_do_marco_no_espelho(p) is True:
            return "PARIDADE", "terminal_possivel"

        return causa_catalogo(detalhe, estado), "previsao"

    if estado in (
        "bloqueada_data",
        "bloqueada_competencia",
        "bloqueada_competencia_entregue",
        "bloqueada_sem_dia_do_fato",
        "invalida",
        "espera_declarado_x_gravado",
    ):
        return causa_catalogo(detalhe, estado), "previsao"

    if estado in ("aplicavel", "ja_satisfeita"):
        return estado, "favoravel"

    return "desfecho_incerto", "incerta"


def medir_b2(d, admitidas, estados, pares, cartao):
    if not cartao or len(admitidas) < 2:
        return

    # Universo real do materializador, incluindo legado.
    # app/chamados/services/materializacao.py:2401-2409
    exigir(M, "perguntas_prontas_da_disputa")

    universo["B2_disputas_com_multiplas_admitidas"] += 1

    k = len(admitidas)
    favoraveis = sum(
        estados.get(p.pk) in (
            "aplicavel", "ja_satisfeita", "carimbada"
        )
        for p in admitidas
    )

    participantes_par = {
        pid for par in pares for pid in par
    }
    k_sem_par = sum(
        p.pk not in participantes_par for p in admitidas
    )

    recusadas = []

    for p in M.perguntas_prontas_da_disputa(d):
        # Reconferencia feita pelo laco real.
        # app/chamados/services/materializacao.py:2515-2521
        if p.materializada_em is not None:
            continue
        if composta(p).validada_em is None:
            continue

        causa, nivel = recusa_atual(d, p)
        dia = dia_da(p)

        if nivel in ("incerta", "terminal_possivel"):
            registrar(
                "B2_" + nivel,
                d.colaborador, dia, p.pk, d.pk, (p.pk,),
            )
            continue

        if nivel == "favoravel":
            continue

        recusadas.append((p, causa, nivel))

        # Uma passagem por principal, na mesma foto.
        # app/chamados/services/validacao.py:878-879
        # app/chamados/services/materializacao.py:2493-2521
        registrar(
            "B2_" + nivel,
            d.colaborador, dia, p.pk, d.pk, (p.pk,),
            avisos=k, excedentes=k-1,
        )
        registrar(
            "B2_causa_" + nivel + "_" + causa,
            d.colaborador, dia, p.pk, d.pk, (p.pk,),
            avisos=k, excedentes=k-1,
        )

        donas_b2[p.pk] = (
            p.pk, d.pk, d.colaborador_id,
            dia.isoformat() if dia else None,
            competencia(d.colaborador, dia),
            causa, nivel, k, k-1,
            favoraveis, k_sem_par,
        )

    # Causas diferentes na mesma disputa.
    # Causa OUTRO sem discriminacao adicional nao prova
    # identidade entre motivos tecnicos.
    causas = {causa for _, causa, _ in recusadas}
    causas_guardas = {
        causa for _, causa, nivel in recusadas
        if nivel == "guarda"
    }

    if len(causas) >= 2:
        for p, _, _ in recusadas:
            registrar(
                "B2_disputa_causas_distintas",
                d.colaborador, dia_da(p), d.pk,
                d.pk, (p.pk,),
            )

    if len(causas_guardas) >= 2:
        for p, _, nivel in recusadas:
            if nivel == "guarda":
                registrar(
                    "B2_disputa_guardas_distintas",
                    d.colaborador, dia_da(p), d.pk,
                    d.pk, (p.pk,),
                )


def medir_disputa(d):
    exigir(CM.DecisaoPergunta, "composta")
    exigir(J, "pergunta_viva", "pergunta_respondida")
    exigir(F, "disputas_do_chamado_em_lote")

    perguntas = list(
        d.perguntas.select_related(
            "disputa__colaborador__empresa",
            "celula", "chamado_destino",
        ).prefetch_related("decisoes").order_by("pk")
    )

    universo["perguntas_em_disputas_abertas"] += len(perguntas)

    # C6 e L-130, a selecao atual da porta inline.
    # app/chamados/views_cobrar.py:177-181
    vivas = [
        p for p in perguntas
        if J.pergunta_respondida(composta(p))
        and J.pergunta_viva(p)
    ]

    universo["vivas_respondidas"] += len(vivas)
    if len(vivas) < 2:
        return

    cartao = cartao_alcancavel(d, perguntas)
    if not cartao:
        universo["multiplas_sem_cartao_eleito"] += 1

    admitidas = principais_admitidas(vivas)
    estados = {
        p.pk: estado_aplicacao(d, p).get("estado")
        for p in admitidas
    }

    pares = etapa(
        d.colaborador_id, "B1",
        medir_b1, d, vivas, admitidas, estados, cartao,
    )

    if pares is not None:
        etapa(
            d.colaborador_id, "B2",
            medir_b2, d, admitidas, estados, pares, cartao,
        )


def medir_exposicao():
    # Le todas as irmas, inclusive de competencia anterior
    # ou sem dia forte. A disputa pode abranger varios dias.
    # app/chamados/services/validacao.py:915-920
    qs = CM.DisputaSupervisao.objects.filter(
        fechada_em__isnull=True,
    ).select_related(
        "colaborador__empresa", "chamado"
    ).order_by("pk")

    universo["disputas_abertas"] = qs.count()

    for d in qs.iterator(chunk_size=50):
        etapa(
            d.colaborador_id, "disputa",
            medir_disputa, d,
        )


# Escritores conferidos na copia.
# app/chamados/services/validacao.py:898-913,923-927
# app/chamados/services/validacao.py:573-577,606-611
# app/chamados/views_cobrar.py:419-421
RE_VALIDADA = re.compile(
    r"^Pergunta \S+ validada por .+ \(erros=\d+\)"
    r"(?:; hora implausivel confirmada: .*)?$",
    re.DOTALL,
)
RE_FOLGA = re.compile(
    r"^O199 colab=(\d+) dia=(\d{4}-\d{2}-\d{2}):"
)
RE_NAO_GRAVOU = re.compile(
    r"^HX-LOG-VALIDACAO colab=(\d+) "
    r"dia=(\d{4}-\d{2}-\d{2}|None):"
)
RE_LOTE = re.compile(
    r"^lote por .+: (\d+) perguntas pedidas, "
    r"(\d+) validadas, (\d+) recusadas$",
    re.DOTALL,
)

ACOES = {
    "val_perg_disp": RE_VALIDADA,
    "val_perg_folga": RE_FOLGA,
    "val_perg_folga_ja": RE_FOLGA,
    "val_perg_nao_gravou": RE_NAO_GRAVOU,
    "validou_lote_tela": RE_LOTE,
}


def medir_auditoria():
    atos = Counter()

    # Sem corte temporal do ato para atribuir competencia.
    # Um ato posterior pode decidir um fato anterior.
    qs = LogAuditoria.objects.filter(
        modelo="PerguntaDisputa",
        acao__in=ACOES,
    ).values_list(
        "acao", "objeto_id", "descricao", "criado_em",
    ).order_by("pk")

    for acao, pid, descricao, quando in qs.iterator(
        chunk_size=500
    ):
        match = ACOES[acao].match(descricao or "")

        if match is None:
            formatos_auditoria[acao + "_outro_formato"] += 1
            continue

        formatos_auditoria[acao + "_casou"] += 1

        if acao == "validou_lote_tela":
            # Somente mes civil do ato.
            # Este escritor nao grava as refs.
            mes = timezone.localtime(quando, TZ).strftime(
                "%Y-%m"
            )

            if mes in ("2026-10", "2026-11", "2026-12"):
                pedidas, validadas, recusadas = map(
                    int, match.groups()
                )
                lote_civil[mes]["cliques"] += 1
                lote_civil[mes]["pedidas_recibo"] += pedidas
                lote_civil[mes]["validadas_recibo"] += validadas
                lote_civil[mes]["recusadas_recibo"] += recusadas
            continue

        if not pid:
            formatos_auditoria[acao + "_sem_ref"] += 1
            continue

        cid_log = None
        dia_log = None

        if acao != "val_perg_disp":
            cid_log = int(match.group(1))
            texto_dia = match.group(2)
            if texto_dia != "None":
                dia_log = dt.date.fromisoformat(texto_dia)

        atos[(acao, pid, cid_log, dia_log)] += 1

    por_pid = defaultdict(list)
    for (acao, pid, cid_log, dia_log), n in atos.items():
        por_pid[pid].append((acao, cid_log, dia_log, n))

    ids = sorted(por_pid)

    for inicio in range(0, len(ids), 500):
        lote = ids[inicio:inicio + 500]

        perguntas = CM.PerguntaDisputa.objects.filter(
            pk__in=lote
        ).select_related("disputa__colaborador__empresa")

        encontradas = set()

        for p in perguntas:
            encontradas.add(p.pk)
            c = p.disputa.colaborador

            for acao, cid_log, dia_log, n in por_pid[p.pk]:
                if cid_log is not None and cid_log != c.pk:
                    formatos_auditoria[
                        acao + "_dono_divergente"
                    ] += n
                    continue

                dia = (
                    dia_da(p) if acao == "val_perg_disp"
                    else dia_log
                )
                mes = competencia(c, dia)

                m = auditoria[(mes, acao)]
                m["perguntas"].add(p.pk)
                m["colabs"].add(c.pk)
                m["disputas"].add(p.disputa_id)
                m["avisos_projetados"] += n  # linhas do log

                if dia is not None:
                    m["dias"].add((c.pk, dia))

        for pid in set(lote) - encontradas:
            for acao, _, _, n in por_pid[pid]:
                formatos_auditoria[
                    acao + "_sem_pergunta_atual"
                ] += n


def iso(instante):
    return instante.isoformat() if instante else None


def medir_origem():
    p 

[truncado em 20000 de 33816 caracteres]

## 20/12 14:48 · sessao f01cf65996b8 · - · - · origem=Ronald (tmux)

- A identidade persistida de `orfao_14h` é MARCO, por colaborador, motivo, data e instância. `batida_origem` tem contrato de família BATIDA. A presença de um par fechado no dia não comprova a entrada cobrada. `app/chamados/models.py:3029-3045,3424-3437`.
- O detector deixa os PKs em `entradas_pendentes`, enquanto a API pode deixar `entrada_sem_saida.entrada_id`. As datas individuais de `entradas_pendentes` são civis. Cruze PK, colaborador e `Turno.data_turno` retornado pelo juiz. Contexto agregado sozinho não garante associação original. `app/chamados/detector_anomalias.py:34-53`, `app/api/views.py:640-650`, `app/ponto/utils_turno_orfao.py:31-42`, `app/chamados/services/disputa_emissao.py:261-308`.
- O nascimento efetivo registra `LogAuditoria` com ação `pergunta_emitida`, objeto da pergunta e `valor_depois.destino_no_nascimento`. A ausência de trilha é possível, pois a exceção do log é engolida. `app/chamados/models.py:3685-3699`. Use o instante dessa trilha, preservando casos sem nascimento comprovado como indeterminados.
- Compare `saida.criado_em` ao instante do nascimento, pois `timestamp` representa a hora da marca. A ordem de commits e a geometria conforme os insumos vigentes no nascimento ficam [nao verificado]. `app/ponto/models.py:27,84`, `app/ponto/turnos.py:3140-3164`.
- Com a chamada única exigida, o juiz devolve a geometria atual limitada por `timestamp <= ate`, incluindo o dia, entrada, saída e estado aberto. `app/ponto/turnos.py:43,3140-3164`. Uma saída posterior ao nascimento demonstra a cronologia do par atual. A correção jurídica original da cobrança fica [nao verificado] quando os insumos históricos do julgamento não são reconstruídos.

## 20/12 14:48 · sessao 17f310047692 · - · - · origem=Ronald (tmux)

**Vira fatia k/N da DIA-DA-BATIDA-JUIZ-UNICO.** A dona permanece viva e tem mandato explícito sobre a entrada única do juiz, inclusive antes da migração dos 14 sítios do motor. O novo corte exige absorção quando outra obra consome essa entrada ainda em unificação. `app/docs/BACKLOG.md:1929`, `app/docs/CORTES.md:842-845,854-857`.

| Consumidor | Escopo escrito |
|---|---|
| `utils_turno_orfao.py` | Entrada do pareador, abrangida pelo contrato da dona. `app/ponto/utils_turno_orfao.py:20-31`, `app/docs/BACKLOG.md:1929` |
| `detector_anomalias.py` | Consumidor do helper anterior. Seu sítio registrado na catraca civil é E, de exibição. `app/chamados/detector_anomalias.py:29-53`, `app/ponto/tests/test_contract_no_batida_date.py:157-158` |
| `triagem_batida.py` | Entrada do pareador abrangida pelo contrato da dona. Outros sítios registrados são P e E. `app/ponto/services/triagem_batida.py:129-204`, `app/ponto/tests/test_contract_no_batida_date.py:347-349` |
| `disputa_emissao.py` | Consome o juiz e contém dois sítios explicitamente classificados como juízo paralelo J. `app/chamados/services/disputa_emissao.py:276-287,797-812`, `app/ponto/tests/test_contract_no_batida_date.py:172-174` |

O caso 52340 e a garantia concorrente entram na matriz da fatia, observada a precedência registrada de DESLIGADO-PORTA-DO-CHAMADO. `app/docs/BACKLOG.md:3448`. A numeração exata k/N e o conteúdo das cópias em voo estão [nao verificado].

## 20/12 14:47 · sessao cccb4d3bdcd6 · - · - · origem=Ronald (tmux)

- A batida reavalia sincronamente em `post_save`, com possibilidade de retornar antes de tomar a trava de Colaborador. A reavaliação pós-commit demonstrada é financeira. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:726-738`, `app/ponto/services/fechamento.py:2243-2284`.
- Há uma garantia parcial pelo O-OUTBOX. Quando existe evento de célula, o consumidor adquire a trava de Colaborador antes da reavaliação. O nascimento da pergunta atualmente não acorda esse evento. `app/chamados/reconciliador.py:1699-1706,1773-1798`, `app/chamados/signals.py:272-280`.
- A composição mínima proposta é reavaliar após o commit de ambos os atos pela porta existente, garantindo que o último ato confirmado possa observar ambos. Para perguntas com célula, cabe reaproveitar o O-OUTBOX. Cobertura universal das vivas sem célula permanece [nao verificado]. `app/chamados/reconciliador.py:1372-1418,1848-1880,1975-2061`.
- O resíduo da corrida nova ainda bloqueia o PRONTO preventivo. A lista ao DP atende o passivo. `CLAUDE.md:118-121,163-172`, `app/docs/BACKLOG.md:3448`.

## 20/12 14:46 · sessao a2d9eba4ce6c · FILA-LIVRE · sonda · origem=Code

RESUMO: achado | proximo: incorporar o relogio a RC1-6 e emitir aviso Fix A antes do --executar | onde: app/docs/BACKLOG.md:806,1144,1623

## 1. Cobertura

**Sonda completa**, conforme o envelope fornecido.

- O168 — 512/512 colaboradores.
- RAIOX — 5.226/5.226 ocorrências do universo.
- Zero erros de colaboradores, zero erros de ocorrências, nenhuma falha global. `CONCLUIDA`.

O envelope identifica execução pela porta de leitura. `bin/sonda_leitura.sh:4-11`.

## 2. RAIOX-DIAS-DERIVA-FILA

Valores do envelope em **colaboradores/dias-colaborador**. Todos os contadores de objetos são zero. `—` significa ausência de linha na saída.

| Competência | Universo | Docstring HE | Leitura repetida | Legenda | Relógio amanhã | Gate amanhã |
|---|---:|---:|---:|---:|---:|---:|
| 2024-01 a 2025-07 | 2/mês | — | — | — | — | — |
| 2025-08 a 2026-04 | 1/mês | — | — | — | — | — |
| 2026-05 | 615 | — | 104/3120 | — | — | — |
| 2026-06 | 704 | — | 116/3537 | — | — | — |
| 2026-07 | 629 | — | 119/3322 | — | — | — |
| 2026-08 | 618 | — | 181/868 | 9/19 | — | — |
| 2026-09 | 607 | 23/83 | 200/970 | 9/10 | — | — |
| 2026-10 | 684 | 70/237 | 184/796 | 6/19 | — | — |
| 2026-11 | 625 | 7/17 | 234/953 | 6/13 | — | — |
| 2026-12 | 610 | 50/156 | 384/1992 | 15/19 | 430/430 | 154/154 |
| 2027-01 | 87 | — | — | — | — | — |

### Efeito e veredito por item

| Item | Efeito medido | Veredito |
|---|---|---|
| Docstring | HE efetivamente retida, documentação desatualizada. `app/folha/fora_da_folha.py:199,249` | **Lista** de correções documentais. |
| Relógio próprio | 430 colaboradores sensíveis à mudança do dia; 154 com divergência de gate no cenário de amanhã. O juiz depende de `hoje`. `app/folha/export.py:1433,1474-1493` | **Fatia da RC1-6-EXPORT-FILTRO-NO-JUIZ**, absorvendo F5-RELOGIO-DO-EXPORT. `app/docs/BACKLOG.md:806,1144` |
| Leitura repetida | Universo sujeito à segunda leitura. Custo efetivo em produção [nao verificado]. `app/folha/fora_da_folha.py:151,169` | **Fatia da RC1-6**, reaproveitando os dias julgados na classificação. `app/docs/BACKLOG.md:806` |
| Legenda | Rótulo vermelho inadequado em dias com batida apurável. `app/folha/views.py:708,727` e `app/relatorios/furos.py:235-237` | **Lista** de correção da legenda na origem. |
| Dublê | Teste simula sete dias com duas datas. Impacto em produção [nao verificado]. `app/folha/tests/test_raiox_dias_deriva.py:40-46` | **Lista** de correção do teste. |

O relógio supera o limiar de dez colaboradores na simulação pelo juiz real. A divergência ocorrida durante uma exportação e dinheiro incorretamente exportado permanecem [nao verificado]. O defeito já possui registro próprio e toca a autoridade da RC1-6. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:806,1144`.

**Veredito da candidata: fatia de obra existente e lista de ajustes pequenos.** `app/docs/CORTES.md:855`.

## 3. O168-FILA-OPUS

Medidas do item 4 no envelope, em colaboradores/dias-colaborador/objetos.

| Indicador | 2026-11 | 2026-12 |
|---|---:|---:|
| CSF elegível | 2/3/3 | 1/1/1 |
| Exposição Fix A | — | 1/1/1 |
| Chamado com justificativa pendente | — | 1/1/1 |
| Justificativas pendentes | — | 1/1/1 |

Há quatro chamados elegíveis reportados e uma justificativa exposta à rejeição. A rejeição efetiva depende das guardas da transação. `app/ponto/supra_juiz.py:777`, `app/chamados/reconciliador.py:562-606,647-665`.

| Item | Resultado | Veredito |
|---|---|---|
| 1. Pai legado pula gate | Nenhuma ocorrência reportada no envelope. A brecha permanece na cópia, sujeita ao BUG31. `app/chamados/models.py:753-773`, `app/chamados/reconciliador.py:442-459` | **Fecha** a entrada de obra pelo resultado disponível. |
| 2. Conversa em dia trancado | Nenhuma ocorrência reportada. Existe porta de encerramento própria. `app/ponto/supra_juiz.py:723-731`, `app/chamados/services/competencia_trancada.py:188-238` | **Lista ao DP**, vazia nesta saída. |
| 3. Texto sem carimbo | Curado na cópia. `app/chamados/juizes.py:1745-1754`, `app/chamados/services/validacao.py:774,987` | **Fecha**. |
| 4. Fix A | Uma exposição sobre um colaborador na competência 12. Rejeição consumada [nao verificado]. `app/ponto/services/justificativa.py:453-482`, `app/chamados/reconciliador.py:647-665` | **Aviso antes do --executar**. |
| 5. Função removida | Remoção registrada. `app/chamados/juizes.py:2813` | **Fecha**. |
| 6. Referência antiga | Resíduo documental. `app/docs/CORTES.md:587`, `app/docs/CORTES.json:1414` | **Lista documental**. |
| 7. Aval sem registro | Pendência registrada. Conteúdo literal [nao verificado]. `app/docs/BACKLOG.md:1623` | **Lista documental**. |
| 8. Juiz sem linha própria | Juiz registrado, documentação indireta. `app/core/juizes.py:317`, `app/docs/JUIZES.md:118` | **Lista documental**. |

Os itens 1 e 2 não possuem contadores explícitos na saída. Zero absoluto por competência [nao verificado]. Os itens 3 e 5 a 8 têm conclusão de código, com impacto quantitativo [nao verificado].

**Veredito da candidata: lista e aviso.** O impacto medido fica abaixo do limiar de abertura. Dinheiro errado exportado [nao verificado]. `CLAUDE.md:233-238`.

## 4. Aviso antes do `--executar`

Única linha `LISTA_O4` fornecida no envelope, referente à exposição do Fix A. `app/chamados/reconciliador.py:655-661`.

| Colaborador | Data | Chamado | Justificativa |
|---|---|---:|---:|
| col566 | 2026-11-29 | 42052 | 3938 |

## 20/12 14:46 · sessao aa82ab3c7d95 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver os dois conflitos de testes preexistentes e executar o RED-CERTO pelo Code | onde: app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:257

## 1. Cura entregue

- **D1:** `perguntas_corrigiveis` passou a selecionar pela resposta vigente da composta, com pré-filtro pelo texto, prefetch das decisões e preservação do retorno queryset e dos vetos existentes. `app/chamados/juizes.py:1962-1971`
- **D2:** a contagem residual passou a consultar o mesmo juiz sobre a composta. As frases da tela foram preservadas. `app/chamados/views.py:1492-1499`
- **D4:** congelamento integral de `RecobrarQuestionarioTest`, incluindo a preparação das fixtures. O teste exige o prazo vencido correspondente ao instante fixo e a renovação exata de vinte minutos. `app/chamados/tests/test_recobrar_questionario.py:39-105`

`pergunta_sem_lastro_ou_viva` recebe **p**, a instância ORM. Seu ramo de vitalidade precisa acessar os relacionamentos da pergunta, enquanto a composta contém os atributos de estado. O carimbo de materialização utilizado pelo veto conserva a mesma origem. `app/chamados/juizes.py:1595-1614,1694-1698`, `app/chamados/models.py:5150-5163`

## 2. RED-CERTO

Os REDs foram escritos antes da cura. Resultados de execução e morte dos mutantes [nao verificado].

| Testemunha | RED esperado na base |
|---|---|
| A morta, B vigente | `assertEqual(form.campos['corrigiveis_anunciadas'], '1')` encontra `2` nas duas telas. O POST com uma retirada anunciada recebe aviso. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:302-333` |
| Somente A morta | A igualdade da mensagem esperada encontra a recusa por quantidade alterada. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:335-359` |
| Renovação do prazo | `assertEqual(antes, AGORA_RECOBRAR - datetime.timedelta(days=3))` encontra o prazo relativo ao relógio real. `app/chamados/tests/test_recobrar_questionario.py:99` |
| Controle com duas respostas vigentes | Esperado passar na base e na cura, anunciando e retirando duas respostas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:361-385` |

O cenário A+B utiliza a sequência T2/T1 existente, a porta `trancar_periodo` e a resposta de B pela API. Compara a fotografia integral de A e verifica a retirada e autoria da fotografia de B. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:87-99,287-333`

O cenário isolado prepara o container com fato de competência aberta para conservar a disputa acessível após a tranca. Confere a fotografia da pergunta, chamado, disputa, notas, auditoria e ausência de push. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:335-359`

### Mutantes para o Code

- **M1:** retirar `pergunta_respondida(DecisaoPergunta.composta(p)) and` do seletor. A volta indevida de A deve derrubar a asserção da linha 318. `app/chamados/juizes.py:1970`
- **M2:** restaurar somente a contagem residual por `q_nao_respondida()`. Com D1 aplicada, a mensagem passa a ser `Nenhuma pergunta cadastrada nesta disputa.`, derrubando a igualdade da linha 353. `app/chamados/views.py:1492-1499`
- **M3:** remover o decorador de congelamento da classe. A fixture volta ao relógio real e deve derrubar a igualdade da linha 99. `app/chamados/tests/test_recobrar_questionario.py:42`

## 3. Censo dos leitores

| Leitor | Efeito e cobertura existente |
|---|---|
| Porta do colaborador | A seleção inicial e a interseção sob trava passam a excluir respostas retiradas pelo ato. O teste de acervo divergente contém uma expectativa conflitante, descrita abaixo. `app/chamados/models.py:2781-2813` |
| HTML do colaborador | Herda a seleção e a recusa de ausência de resposta corrigível. Há teste HTTP de resposta vigente e consumo do contador. `app/chamados/views.py:1375,1410`, `app/chamados/tests/test_b8_smoke_reabertura.py:47-57` |
| API do colaborador | Herda a seleção e devolve HTTP 400 quando o domínio retorna `sem_resposta_para_corrigir`. O smoke cobre a resposta vigente. `app/api/views.py:2649-2661`, `app/chamados/tests/test_b8_smoke_portas.py:34-51` |
| Anúncio e POST da supervisão | Compartilham o seletor corrigido. O escritor recebe o universo selecionado. `app/chamados/services/acoes_disputa.py:126-148`, `app/chamados/templatetags/chamados_tags.py:258-278`, `app/chamados/views.py:1473-1479`, `app/chamados/services/disputa_emissao.py:1821` |

Cobertura específica do caso T2/T1 com competência trancada pelas duas portas HTTP do colaborador [nao verificado].

## 4. Dois conflitos encontrados fora dos quatro arquivos autorizados

**B1 — expectativa incompatível com D1.**

O teste `test_RED_c1_par_persistido_recusa_e_questionario_reabre_o_mesmo_pk` prepara uma resposta anterior ao ato de REABERTURA e exige que o colaborador consiga retirá-la novamente. [nao verificado]

D1 determina sua exclusão. A asserção existente exige precisamente a operação agora vedada. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:36-38,241-257`

**B2 — dublê C45 incompatível com o novo pré-filtro.**

O ambiente do selo fornece um predicado executável para `q_respondida_com_texto`. A implementação de D1 passa a utilizar `q_texto_da_resposta`, cuja constante regex é calculada e cuja face retorna `Q`. O carregador de constantes do dublê utiliza `ast.literal_eval`, e sua consulta em memória espera predicados chamáveis. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:31,324-336`, `app/chamados/tests/e4_apoio.py:70-77`, `app/chamados/juizes.py:1762-1764,1785-1788`

Ambas as incompatibilidades foram identificadas por leitura. Seus resultados na suíte estão [nao verificado]. Os arquivos desses testes ficam fora do escopo literal desta volta. [nao verificado]

## 5. Prova

- **py_compile:** quatro arquivos aprovados, rc 0, com saída temporária fora da árvore da obra.
- **Ruff:** tentativa retornou rc 127, `ruff: command not found`. Resultado do lint [nao verificado].
- **RED, mutantes e inteira:** [nao verificado]. A execução com banco cabe ao Code.

LEI-AKITA: origem=app/chamados/juizes.py:1962, testemunha=DecisaoPergunta.composta, RED=chamados.tests.test_reabrir_cobra_so_a_pendente e chamados.tests.test_recobrar_questionario, quem-mais-le=app/chamados/models.py:2769, app/chamados/services/acoes_disputa.py:121, app/chamados/templatetags/chamados_tags.py:258, app/chamados/views.py:1375, app/api/views.py:2649, juizes novos=0, padrao=juiz unico.

## 20/12 14:44 · sessao 191e54ca8a78 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: RED concorrente pela porta do emissor e pela reavaliacao existente | onde: app/chamados/services/disputa_emissao.py:743

**DECIDIDO PELA LEI L-001, L-002 e L-123: redesenhar a prevenção na origem.** A primeira fatia deve recuperar a autoridade histórica do pareamento e impedir que a emissão aproveite uma denúncia cuja entrada já foi fechada. O bloqueio restante é a garantia concorrente desse resultado, particularmente para perguntas sem célula. `app/docs/LEIS.md:59-60,146`, `app/docs/BACKLOG.md:3448`, `app/ponto/registro_batida.py:222-229`.

A obra permanece justificada pelos 26 colaboradores e 43 perguntas registrados em 17/12. O impacto atualizado está [nao verificado]. `app/docs/BACKLOG.md:3448`.

## 1. MAPA — por onde nasce a cobrança

| Porta | Pareador ou autoridade que consulta hoje | Achado |
|---|---|---|
| Detector compartilhado | `batidas_apuraveis` seguido de `parear_turnos` sem alimentação histórica dos marcos. | Fonte direta da divergência geométrica. `app/ponto/utils_turno_orfao.py:19-42` |
| Detector de anomalias | Consome o helper anterior, aplica bloqueio e justificativa pendente, escolhe entrada e monta contexto com PKs. | Transforma a divergência em `orfao_14h`. `app/chamados/detector_anomalias.py:29-53` |
| Duas APIs de batida | Consultam o detector antes do registro. Também possuem ramos específicos de S sem E e E precedida de turno aberto, consultando `turno_aberto_de` e o classificador legal. | A premissa pode envelhecer inclusive durante o registro da própria batida da requisição. `app/api/views.py:439-440,608-650,735-760`, `app/api/views_core.py:423-424,597-639,725-749` |
| Emissor principal | Consome motivos e contexto recebidos, agrega a disputa e chama `gerar_perguntas_disputa`. | Deduplica a identidade, mas o caminho não confirma que o PK denunciado continua aberto. `app/chamados/services/disputa_emissao.py:743-783,358-477` |
| Emissão pelos demais dias pendentes | `perguntar_entradas_pendentes` recolhe PKs do contexto persistido, obtém o dia pelo juiz e consulta `classificar_falta`. | Uma segunda via de emissão pode aproveitar denúncia anterior. `app/chamados/services/disputa_emissao.py:261-308` |
| Web de batida | Pareador cru alimentado com os marcos do vínculo de hoje para julgar todo o histórico. | Produz lista de entradas abertas, bloqueio indicativo e chamado `entrada_bloqueada_turno_aberto`. `app/ponto/services/triagem_batida.py:129-204`, `app/ponto/views.py:294-333` |
| Repasse de chamados órfãos | Mapa de categoria para motivo, classificador do dia e guarda específica de par noturno. | Converte chamados de turno aberto, batida ausente e outras categorias em perguntas. `app/chamados/models.py:4624-4640`, `app/chamados/services/disputa_emissao.py:786-812,850-951` |
| Fábrica da célula | Motivos da ata e identidade do fato. | Pode emitir legitimamente `orfao_14h` com contexto contendo somente o dia. `app/chamados/services/fabrica_da_celula.py:139-176` |
| Declaração textual | Instância de marco e motivo, passando pela porta `PerguntaDisputa.abrir`. | Outro produtor legítimo da família MARCO. `app/chamados/services/declaracao_texto.py:45,403,709` |

O ramo web de saída sem entrada já utiliza `turno_aberto_de` e emite o motivo canônico `saida_sem_entrada`. As APIs ainda utilizam também `orfao_14h` como motivo guarda-chuva dessa ocorrência. Essa distinção precisa ser preservada na cura. `app/ponto/services/triagem_batida.py:643-672,739-754`, `app/api/views.py:608-632`.

### Autoridade histórica existente

A porta que responde pela geometria necessária à obra é:

`turnos_do_colab(colaborador, None, None, ate=agora)`

Ela julga o histórico apurável, carregando células, vínculos e DNA históricos. Cada turno traz sua geometria e seu dia. O parâmetro `ate` delimita o instante da consulta. `app/ponto/turnos.py:1864-1880,3140-3246`.

As autoridades complementares já existem.

- Universo de batidas apuráveis, excluindo retratadas — `app/ponto/turnos.py:2992-3021`.
- Dia do turno de determinada batida — `app/ponto/turnos.py:3070-3094`.
- Classificação do marco faltante — `app/escala/servico_jornada.py:280-492`.
- Lâmpada do marco da célula — `app/chamados/juizes.py:996-1043`.
- Identidade da pergunta datada — `app/chamados/models.py:3424-3437`.

## 2. NÚCLEO PREVENTIVO

### Menor conjunto de mudanças

| Sítio | Contrato da mudança |
|---|---|
| `app/ponto/utils_turno_orfao.py:19-42` | Consultar as entradas abertas pela autoridade histórica. Preservar os filtros temporais e de regularização existentes. |
| `app/chamados/detector_anomalias.py:29-53` | Derivar a denúncia e seu dia das entradas efetivamente abertas pelo juiz. |
| `app/chamados/services/disputa_emissao.py:743-757` | Sob a guarda existente da emissão, conferir a premissa particular antes de agregar motivos e criar a disputa. |
| `app/chamados/services/disputa_emissao.py:261-308,769-783` | Alimentar as duas vias de nascimento com a evidência válida do ato corrente. O envelope transitório já existe em `:310-326`. |
| `app/api/views.py:756-760,803-814` e `app/api/views_core.py:745-749,793-803` | Fazer a resposta e os avisos refletirem os motivos efetivamente admitidos pela emissão. |
| `app/ponto/services/triagem_batida.py:129-204` | Migrar a derivação histórica da web à mesma autoridade, abrangendo o chamado produzido em `app/ponto/views.py:294-333`. |

O contexto corrente já fornece os PKs de `entradas_pendentes` e, no ramo de entrada consecutiva, `entrada_id`. Esses elementos permitem verificar a denúncia antes do nascimento. A fábrica da célula e os restantes produtores de marco mantêm suas autoridades próprias. `app/chamados/detector_anomalias.py:34-53`, `app/api/views.py:640-650`, `app/chamados/services/fabrica_da_celula.py:139-176`.

### O contraexemplo concorrente permanece

A intercalação possível na main é:

1. Emissor toma Colaborador e lê a entrada A aberta. `app/chamados/services/disputa_emissao.py:704-715,743-757`.
2. Outra conexão insere e confirma a saída de A. O INSERT da batida pode avançar sem aquela trava de Colaborador. `app/ponto/registro_batida.py:222-229`.
3. Emissor retoma sua execução e cria a pergunta a partir da informação anterior. `app/chamados/services/disputa_emissao.py:769-783`.

Uma releitura imediatamente anterior a `PerguntaDisputa.abrir` reduz essa janela. A confirmação da saída ainda pode ocorrer depois da última leitura. `app/chamados/services/disputa_emissao.py:459-477`, `app/ponto/registro_batida.py:222-229`.

**Não está demonstrado um fechamento estrito dessa corrida na origem que preserve a batida de chão.** A lei exige que a batida siga disponível em runtime. `CLAUDE.md:118-121`.

### Porta existente para a reavaliação

A saída dispara `_reconciliador_post_save_batida`, depois da recomposição do núcleo e do julgamento do cartório. A função chama `reconciliar_chamados_colab`. `app/ponto/signals.py:245-257`.

Esse caminho já utiliza:

- Absolvição de perguntas pela célula. `app/chamados/reconciliador.py:680-788`.
- Reatamento de perguntas órfãs. `app/chamados/reconciliador.py:1975-2091`.
- Retratação de chamados com premissa morta. `app/chamados/reconciliador.py:1848-1923`.
- Encerramento de perguntas órfãs pela lâmpada no evento da célula. `app/chamados/reconciliador.py:1372-1500`.

**A cobertura concorrente integral ainda falta.** A absolvição realiza uma consulta de existência antes de tomar Colaborador. Uma pergunta ainda invisível pode escapar dessa passada. O sinal da batida também pode executar antes de a transação emissora confirmar. `app/chamados/reconciliador.py:726-738`, `app/ponto/signals.py:245-257`.

O menor caminho pós-fato a conferir é a reavaliação pela porta existente após a confirmação dos atos relevantes, aproveitando a forma pós-commit já usada pelo fechamento por evento. A prova precisa demonstrar que o último ato confirmado consegue alcançar a pergunta. `app/ponto/registro_batida.py:230-241,267-277`.

Para perguntas sem célula, permanece a limitação da autoridade descrita no próximo item. A solução concorrente completa por essa composição está [nao verificado].

## 3. PASSIVO — tratamento por grupo

| Grupo | Porta existente e destino |
|---|---|
| Com célula, lâmpada acesa, sem resposta, viva pelo C6 e dia encerrado | `encerrar_orfas_pela_lampada`. Releitura, carimbo, trilha e eventual fechamento da disputa pela porta existente. `app/chamados/reconciliador.py:1372-1500` |
| Com célula, elegível à absolvição | `retratar_perguntas_absolvidas_por_celula`, com suas guardas. `app/chamados/reconciliador.py:680-788` |
| Com célula, dia ainda em curso ou veredito inconclusivo | Aguarda julgamento segundo o teto temporal existente. O vigia permite localizar o saldo. `app/chamados/reconciliador.py:1395-1418,1515-1531` |
| Sem célula, com destino histórico inequivocamente identificável | Porta de reatamento e julgamento do fato. `app/chamados/reconciliador.py:1975-2091` |
| Sem célula, já considerada morta pelo C6 | Pode alcançar a via `lavrar_sem_turno_aberto`, respeitadas as guardas. `app/chamados/reconciliador.py:343-418` |
| Sem célula, viva, sem destino e sem associação individual demonstrada | Lista nominal ao DP. A lâmpada devolve `None` e a via sem turno aberto exige morte pelo C6. `app/chamados/juizes.py:1004-1033,1646-1679`, `app/chamados/reconciliador.py:343-418` |

O caso do pai `gps_mock` sem célula e sem chamado-destino continua especialmente importante. A identidade da pergunta MARCO é por motivo e dia, e o campo `batida_origem` tem contrato da família BATIDA. A existência de associação individual para todo esse passivo está [nao verificado]. `app/chamados/catalogo/motivos.py:34`, `app/chamados/models.py:3038-3045,3424-3437`.

### A retirada automática é necessária?

**A retirada automática geral pode sair do escopo da obra.** O PRONTO registrado é o emissor ler o pareador e o par deixar de gerar pergunta. A ENTRADA-DE-OBRA item 3 e a MENOS-E-MAIS permitem a composição de prevenção na origem, porta existente para os casos elegíveis e lista ao DP para o saldo. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:175-181,233-238`, `app/docs/LEIS.md:124,147`.

A quantidade das 43 perguntas que cada porta efetivamente resolve está [nao verificado]. Também permanece [nao verificado] se o vigia atual sozinho permitiria esgotar todo o passivo com célula.

O passivo anterior e a corrida das **novas emissões** exigem provas distintas. A lista ao DP trata o primeiro. A segunda integra o PRONTO preventivo. `app/docs/BACKLOG.md:3448`, `CLAUDE.md:163-168`.

## 4. ORDEM DE TRAVA NA FOLGA — bloqueio C

**Confirmado por leitura na main.** A inversão existe independentemente da retratação introduzida na or8. `app/chamados/services/validacao.py:756-760`, `app/ponto/services/fechamento.py:2311-2329`, `app/ponto/portas/celula.py:267-279`.

Intercalação completa, para o mesmo colaborador e empresa, com cobrança viva alcançada pela regeneração:

| Passo | A — declaração de folga | B — evento de batida |
|---|---|---|
| 1 | `validar_pergunta` abre o ato e toma Colaborador por `travar_o_ato_do_plantio`. | |
| 2 | Mantém Colaborador. | Registra a batida e agenda fechamento com `serializar=True`. |
| 3 | | `_colaborador_do_evento_travado` toma Empresa e espera Colaborador. |
| 4 | Aceita a folga, escreve sua foto e chama a regeneração. | Mantém Empresa enquanto espera. |
| 5 | A regeneração encontra cobrança viva e solicita Empresa. | Continua esperando Colaborador. |

Referências da sequência:

- Passo 1 — `app/chamados/services/validacao.py:756-760`, `app/chamados/services/materializacao.py:2347-2356`.
- Passo 2 — `app/ponto/registro_batida.py:222-229,267-277`.
- Passo 3 — `app/ponto/services/fechamento.py:2243-2258,2311-2329`.
- Passo 4 — `app/chamados/services/validacao.py:589-597,799-800`, `app/ponto/services/declarar_dia.py:188-209`, `app/escala/folgas.py:353-359`.
- Passo 5 — `app/escala/folgas.py:307-311`, `app/ponto/portas/celula.py:267-279`.

As duas travas são `SELECT FOR NO KEY UPDATE`. Forma-se o ciclo Colaborador → Empresa e Empresa → Colaborador. `app/chamados/models.py:3300-3305`, `app/folha/export.py:599-619`.

A declaração direta também pode tomar Colaborador antes de alcançar a regeneração. `app/ponto/services/declarar_dia.py:188-193`.

### Destino

**Achado estrutural independente do recorte preventivo.** Deve passar pela ENTRADA-DE-OBRA e pela dona da ordem global de travas. Há uma obra registrada `MAPA-TRAVAS`, embora a inclusão desse ciclo específico no seu escopo esteja [nao verificado]. `CLAUDE.md:159-173,233-238`, `app/docs/BACKLOG.md:2215`.

A necessidade de corrigir C dentro da BUG-ORFAO-COM-PAR retornaria caso seu redesenho introduzisse um novo ato participante do ciclo. `CLAUDE.md:163-168`.

Deadlock ocorrido em produção, quantidade de colaboradores e incidência de folgas nessa composição estão [nao verificado].

## 5. CENSO DE ESCRITORES E LEITORES

### Escritores e produtores

A porta de nascimento de pergunta datada é `PerguntaDisputa.abrir`, que passa por `_sob_contrato` e `_nascer`. A identidade e o dedup são responsabilidade dessa porta. `app/chamados/models.py:3424-3488`.

| Família de produtores | Sítios |
|---|---|
| Detector e API | `app/chamados/detector_anomalias.py:29-53`, `app/api/views.py:627-650,757`, `app/api/views_core.py:616-639,746` |
| Emissão principal e multipendentes | `app/chamados/services/disputa_emissao.py:261-308,310-477,720-783,1434` |
| Repasse e âncora | `app/chamados/services/disputa_emissao.py:850-951,1148-1258`, `app/chamados/services/acoes_disputa.py:229`, `app/chamados/services/pergunta_no_app.py:289`, `app/chamados/services/cobrar_dia.py:49` |
| Fábrica, cartório e declaração | `app/chamados/services/fabrica_da_celula.py:139-176`, `app/ponto/services/cartorio.py:850`, `app/chamados/services/declaracao_texto.py:45,403,709` |
| Classificação de motivos | `app/escala/servico_jornada.py:468-492`, `app/ponto/marcos.py:81,97`, `app/chamados/models.py:4624-4640` |
| Varreduras e repasses | `app/ponto/management/commands/processar_alertas_turno.py:375-385`, `app/ponto/management/commands/detectar_ausencias.py:808-830`, `app/ponto/management/commands/processar_alertas_avancados.py:182-192` |
| Emissão retroativa de chamados de turno | `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:68-88,152-180` |

A reabertura administrativa também oferece `orfao_14h` como opção explícita. O encadeamento integral dessa opção até seus escritores está [nao verificado]. `app/templates/chamados/partials/modal_fio.html:431-438`.

### Leitores

| Família | Sítios |
|---|---|
| Catálogo, texto, premissa e identidade | `app/chamados/catalogo/motivos.py:34`, `app/chamados/catalogo/perguntas.py:48`, `app/chamados/catalogo/premissa.py:50-51`, `app/chamados/models.py:4617-4660` |
| Completude, materialização e lâmpada | `app/chamados/juizes.py:438,758,848,998`, `app/chamados/services/materializacao.py:722,2215` |
| Vitalidade, costura e encerramento | `app/chamados/reconciliador.py:335,998-1013,1352-1362,1975-2091`, `app/chamados/signals.py:373` |
| Grade e auditoria | `app/ponto/management/commands/reconciliar_grade.py:375`, `app/chamados/management/commands/auditar_disputas.py:50`, `app/chamados/management/commands/reconciliar_chamados.py:20`, `app/ponto/management/commands/reconciliar_perguntas_orfas.py:21` |
| Migração histórica | `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:54,169-170` |
| Apresentação | `app/chamados/services/verbos.py:69`, `app/colaboradores/services/drawer.py:122`, `app/chamados/templatetags/chamados_extras.py:7-8`, `app/templates/chamados/partials/_card_atendimento.html:274-302`, `app/api/views.py:45`, `app/api/views_core.py:42` |

O inventário textual do motivo e os principais encadeamentos foram conferidos. O fechamento semântico de todos os consumidores indiretos de famílias, mapas e reabertura está [nao verificado].

### Os três escritores de contexto de x_1 A

| Escritor | Chamador real na main |
|---|---|
| `anotar_contexto` — `app/chamados/models.py:2577` | Escalonamento N3 e correção web. `app/ponto/management/commands/escalonar_chamados_supervisao.py:158`, `app/chamados/views.py:1394` |
| `renovar_contexto` — `app/chamados/models.py:2610` | Alerta de disputas pendentes. `app/ponto/management/commands/alertar_disputas_pendentes.py:48` |
| `aparar_motivo_respondido` — `app/chamados/models.py:2422` | Recepção de foto. `app/api/foto_recebida.py:117-129` |

**O bloqueio A perde sua dependência específica nesta obra** quando a prevenção consome somente o envelope corrente e dispensa a evidência agregada para futura retratação. Os escritores continuam pertencendo ao sistema de contexto existente. `app/chamados/services/disputa_emissao.py:310-326,743-783`.

A integridade concorrente geral desse JSON e seu impacto independente permanecem [nao verificado].

## 6. MATRIZ DE CASOS E REDs

Todos os REDs abaixo são especificações para construção. Execução [nao verificado].

| Caso | Resposta pela regra | RED |
|---|---|---|
| Par noturno 19h–07h | Entrada fechada pela geometria histórica. | Reproduzir o caso registrado da pergunta 52340. Detector, emissão e triagem web deixam de cobrar o turno fechado. Mutante com pareador cru volta a cobrar. `app/docs/BACKLOG.md:3448`, `app/ponto/turnos.py:1864-1880` |
| Duas entradas no mesmo dia | A fechada e B aberta conservam suas identidades. B permanece elegível segundo as guardas. | Emitir denúncia de A+B, fechar A e conferir que somente B sustenta a cobrança. `app/chamados/services/disputa_emissao.py:261-308`, `app/ponto/utils_turno_orfao.py:31-64` |
| Saída confirmada antes do nascimento | A premissa deixou de existir. | Duas conexões. Pausar emissor depois da leitura de A, confirmar S e demonstrar sua visibilidade, liberar emissão. Exigir prevenção ou convergência pela porta autorizada. Cobrir com e sem célula. `app/ponto/registro_batida.py:222-229`, `app/chamados/services/disputa_emissao.py:743-783` |
| Saída confirmada depois do nascimento | O evento reavalia a cobrança pela ata, vitalidade e veredito. | Nascer pergunta legítima, registrar S pela porta real, exigir desfecho correspondente à lâmpada e conferir trilha. `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1372-1500` |
| Entrada retratada | Sai do universo de apuração. | Denunciar A, retratá-la antes da emissão e exigir ausência de cobrança sustentada por A. `app/ponto/turnos.py:2992-3021`, `app/docs/LEIS.md:76` |
| Pergunta sem célula | A ausência de célula não demonstra morte do fato. O passivo identificável vai à lista quando a porta existente não resolve. | Pai com outro motivo, pergunta MARCO viva e sem destino. Exigir preservação de perguntas cuja associação individual não foi demonstrada. `app/chamados/juizes.py:1004-1033`, `app/chamados/reconciliador.py:343-418` |
| Competência exportada | A prevenção da cobrança falsa e a leitura do passivo não produzem alteração. | Isolar a denúncia falsa e comparar pergunta, disputa, chamado, célula, decisões e gravado antes/depois. Exigir zero escrita por esse ato. `CLAUDE.md:162-172`, `app/chamados/juizes.py:1599-1613` |

O RED da exportada incide sobre a cura da cobrança indevida. A lei L-113 continua disciplinando os efeitos de fatos novos legítimos e a conservação da fotografia do TXT. `app/docs/LEIS.md:160`.

## 7. CONTRATO DE CONSTRUÇÃO — primeira fatia

**Padrão:** juiz único, conforme o registro da obra e L-123. `app/docs/BACKLOG.md:3448`, `app/docs/LEIS.md:146`.

### ARQUIVOS

| Arquivo | Responsabilidade |
|---|---|
| `app/ponto/utils_turno_orfao.py:9-64` | Detector pela geometria histórica. |
| `app/chamados/detector_anomalias.py:29-53` | Denúncia corrente e dia do turno. |
| `app/chamados/services/disputa_emissao.py:261-326,720-783` | Prevenção no emissor e nas duas vias de geração. |
| `app/api/views.py:756-760,803-814` | Resultado efetivo da emissão. |
| `app/api/views_core.py:745-749,793-803` | Paridade da segunda API. |
| `app/ponto/services/triagem_batida.py:129-204` | Leitor web da mesma autoridade

[truncado em 20000 de 26870 caracteres]

## 20/12 14:44 · sessao bf3c12048185 · - · - · origem=Ronald (tmux)

- B1 pode ser medida pela chamada pura `par_do_intervalo(disputa, p)`, com as duas perguntas vivas e respondidas pela composta, deduplicando o par por PK. O estado `aplicavel` fornece confirmação adicional pelos juízes da tela. `app/chamados/services/materializacao.py:186–252,948–1047`.
- B2 deve partir de `perguntas_prontas_da_disputa` e reconferir o carimbo composto. K6, divergência de data, ausência de anuência e espera são guardas consultáveis antes da escrita. Para `data_hora`, o parser e a guarda da âncora também são consultáveis. `app/chamados/services/materializacao.py:2401–2409,2518–2521,877–895,1475–1502,1782–1813`.
- Recusas de paridade com marco aceso podem encerrar a pergunta. A sonda precisa contabilizá-las separadamente das recusas que permaneceriam pendentes. `app/chamados/services/materializacao.py:1661–1686`.
- A quantidade de avisos efetivamente repetidos e as reprovações posteriores à escrita permanecem [nao verificado]. `app/chamados/services/materializacao.py:2210–2288`.
- A tranca da competência pode ser consultada por `dia_da_pergunta_trancado(colaborador=c,dia=dia)` e a tranca efetiva da pergunta por `dia_da_pergunta_trancado(p)`. `app/chamados/juizes.py:1096–1117`.

_5697 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
