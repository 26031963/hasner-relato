# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 07:07** · publicado em **27/12/2026 07:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 07:07 · sessao e475d2389923 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: construir (1) em copia e aguardar a parte A para (2) | onde: x_1_aval.txt:8,11 [nao verificado]
ITENS: 1 verde | 2 verde [nao verificado]

## DIVERGENCIA

Nenhuma encontrada nas regras vivas consultadas. Os cortes expressos do Ronald prevalecem dentro do escopo autorizado. `CLAUDE.md:31-32`.

## OBSERVACAO

**1. Item (1), a:** a cura está expressamente autorizada. Os chamadores de `itens_sem_decisao` são:

- Resolver: `so_acima=True`, limite da empresa e `colab=colab_id`, opcional na lista e preenchido na gaveta. `app/chamados/services/resolver.py:68-69,105,180`.
- Ciência em lote: `so_acima=False`, busca e colaborador opcionais. `app/ponto/views.py:600-603`.
- Autorização por período: `so_acima=True`, busca e colaborador obrigatório. `app/ponto/views.py:671-673`.

**2. Chamadores de `enriquecer`:** `itens_sem_decisao`, com limite e busca (`app/ponto/services/gestao_he.py:429`); calendário da Resolver, com retrato individual, limite e `dono='admin'` (`app/chamados/services/resolver_he.py:30-32`); PDF, com limite, busca, praça, posto, estado e dono (`app/ponto/views.py:817-823`); Gestão de HE, com esses argumentos mais `colab` (`app/ponto/views.py:966-967`).
A Gestão depende do universo inteiro para oferecer praças e postos; os totais seguem o recorte e a ordem é pela maior espiga e nome. O corte em `itens_sem_decisao` preserva esse contrato. `app/ponto/services/gestao_he.py:237-251,378-393`.

**3. Os oito testes existem**, todos pelos nomes citados: [nao verificado]
- `app/ponto/tests/test_o214_item2_autorizar_periodo.py:1`, `app/ponto/tests/test_o214_item4_dia_do_admin.py:1`, `app/ponto/tests/test_o214_ponta_pequena.py:1`, `app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:1`.
- `app/ponto/tests/test_tela_gestao_he_filtros.py:1`, `app/ponto/tests/test_tela_gestao_he_calendario.py:1`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1`, `app/core/tests/test_volta_ao_contexto.py:1`.

**4. Item (1), b:** censo direto completo: `verbos.py:34` recebe `vivo_qs`; `fio.py:756` recebe `_vivos`; `medir_passivo_slot_celula.py:206` recebe `vivos, conferir_vitalidade=True`, todos em `app/chamados/`. Há leitores indiretos adicionais: Resolver, fila, cobrança, arquivamento e ficha do colaborador. `app/chamados/services/resolver.py:39`, `app/chamados/services/fila.py:55`, `app/chamados/views_cobrar.py:85`, `app/chamados/views_arquivar.py:137`, `app/colaboradores/services/ficha.py:155`.

**5. Regra dos créditos:** C6 (`app/core/juizes.py:301`), `q_vivas` como pré-filtro, veredito lavrado e confirmação opcional pelo juiz; destino vivo vence o pai, destino morto ou ausente credita o pai vivo. Resposta exige instante e texto pela L-130. `app/chamados/models.py:4239-4256`, `app/chamados/services/raiox.py:51-175`, `app/chamados/juizes.py:2301-2308`, `app/docs/LEIS.md:153`. Selo de desempenho: `app/core/tests/test_selo_performance.py:280,557-570`, teto de 12 consultas. Selo de invariantes existente: `app/chamados/tests/test_creditos_perguntas_invariantes.py:28-63`.

**6. Item (1), c e d:** medida, alvo, tolerância ao desempenho e duas voltas são decisões expressas. Medição somente leitura respeita `CLAUDE.md:158` e `.claude/skills/cura-e-selos/SKILL.md:18`. O portão das três empresas é `all(competencia_entregue(e, 12, 2026, registro=False) for e in empresas_alvo)`. Cada chamada responde pela tripla empresa, mês e ano. Conta TXT vigente não invalidado. `registro=True` retorna o próprio registro ou `None`. Holerite e pagamento externo são outras perguntas. `app/folha/export.py:670-708`.

**7. Item (1), e e f:** os 37 grupos do estudo entram no censo, mantendo os 31 atos anteriores e o relógio. Os atos adicionais que alteram existência, coluna ou ordem exigem prova; os exclusivos da gaveta ficam documentados. Antecipação e miolo da matriz ficam adiados pelo corte. `x_1_aval.txt:9-10`, `app/docs/CORTES.md:2479,2497-2506`, `app/docs/PLANO-PADROES.md:11`.

**8. Item (2), a, b e c:** `decidir_he` aceita desligado e qualquer data válida, inclusive após desligamento. Confere estado, `autorizar_he`, motivo de autorização com mínimo de 10 caracteres, minutos positivos, idempotência, trava e trilha. Agenda recálculo individual após commit. `app/ponto/portas/he.py:110-125,178-251`.  
A rota nova deve conferir pessoa visível, estado de desligamento, data de início da empresa, janela até desligamento/ontem, total atual do dia, limite e exclusão da GUARDA antes de chamar a porta. A casca existente usa `ver_folha` e `get_colaboradores_visiveis`. `app/folha/views_rescisao.py:51-57`, `app/colaboradores/mixins.py:238-265`, `app/ponto/portas/he.py:297-313`. A L-097 exige a porta de escrita própria, satisfeita pela chamada direta. `app/docs/LEIS.md:117`.

**9. Item (2), a e d:** as quatro funções existem. `posicao` entrega o espelho recortado (`app/folha/services/rescisao.py:91-128`); `pendencias_he_da_janela` retorna uma entrada por ponta, com o total do dia repetido (`app/folha/porta_export.py:157-204`); `acima_do_limite` compara o total diário estritamente acima do cadastro (`app/ponto/portas/he.py:297-313`). Desduplicar por dia, sem somar novamente esse total.
`estado_por_dia` retorna somente estado; os minutos gravados devem ser lidos pela mesma autoridade `DecisaoHE.objects.vigentes()`. São a fotografia da decisão. `app/ponto/services/gestao_he.py:69-95`, `app/ponto/models.py:1315-1358`. O teste confirma que a autorização pode retirar o dia da pendência (`app/ponto/tests/test_he100_dia_sem_previsto.py:125-131`). Comparar decisão vigente e número lavrado cabe na L-002/L-095, preservando a distinção entre minutos decididos e rubricas efetivamente lavradas. `app/docs/LEIS.md:60,115`.

**10. Item (2), e, f e Proibido:** a falha antiga de escopo está expressamente destinada à fila; a busca atual é por PK (`app/ponto/views.py:535-542`). O comando pula TXT idêntico, enquanto a tela registra nova geração. `app/folha/management/commands/regerar_txt_dominio.py:118-129`, `app/folha/views.py:298-302`, `app/folha/models.py:204-218`. Continua obrigatório completar a lista quando o vigente ainda não a possui, conforme x_5, seção das observações de 13:51.

**11. Competência exportada:** PARADA 2 exige `!` para «tocar o GRAVADO de competencia EXPORTADA» (`CLAUDE.md:193`). A regra consolidada determina «exportada SEM linha recalcula pela L-113» (`.claude/skills/dinheiro-e-exportacao/SKILL.md:36-43`, `app/docs/LEIS.md:160-161`). O aval autoriza literalmente «nas outras, mesmo com TXT ja gerado, o clique do DP recalcula so aquela pessoa» (`x_1_aval.txt:18`). Compatível. A porta grava a decisão mesmo quando a guarda barra o recálculo, portanto a rota deve barrar a competência guardada antes da escrita. Hoje a guarda contém 09/2026. `app/ponto/portas/he.py:238-250`, `app/ponto/services/fechamento.py:39-53`. O aviso ao DP permanece exigido e existe no recálculo genérico. `app/ponto/services/fechamento.py:1204-1214,1570-1571`.

**12. Emendas, Proibido e Pronto:** nenhuma cláusula anterior ficou sem dono. Permanecem as 24 comparações, o escritor único, as restrições da matriz, a identidade por cadastro, as travas por pessoa, a vigência própria da rescisão, o teto e o rito integral. `app/docs/CORTES.md:2476-2487,2493-2508,2214-2217`. Atenção à data de início inclusiva do contrato, à remissão no DINHEIRO item 3 e ao registro das duas respostas. `app/docs/CORTES.md:2214-2217`, `.claude/skills/paradas-e-avais/SKILL.md:35-38`. O Pronto exige prova dos casos de origem, igualdade das leituras e testes dos atos existentes. `CLAUDE.md:46-47`.

## NAO VERIFICADO

- O aval atual, os estudos e o topo de 05:28 foram conferidos pelos anexos fornecidos. A identidade Git e a presença desses documentos no commit são [nao verificado]. [nao verificado]
- **Sobreposição:** os arquivos mínimos das curas são `app/ponto/services/gestao_he.py:291-293,429` e `app/chamados/services/raiox.py:65`. A lista tem autorização para mexer em `chamados/`, mas o diff exato permanece [nao verificado]. A gaveta que carrega uma vez tem causa registrada em `_drawer_generico.html`, arquivo distinto (`app/docs/BACKLOG.md:3066`). Parte A da Folha, Gestão de campo, painel da ausência, Copiloto e testes de navegador: interseção dos diffs das cópias vivas [nao verificado].
- Entrega efetiva da 12/2026 nas três empresas, medidas novas, execução dos testes e efeito da autorização sobre o lavrado e o TXT [nao verificado]. [nao verificado]

## 27/12 06:50 · sessao 12d36c11a5d5 · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e Opus verificar APROVA-DIFF | onde: bin/disjuntor.py:1338

### Decisões

- **H-1.** Histórico conserva a data e o recorte único do topo. Contrato da fatia 2 documentado. `bin/disjuntor.py:1321-1339`
- **H-2.** Elegibilidade histórica começa no dia civil local do disparo. `bin/disjuntor.py:1296-1303`
- **H-3.** Fotografia conserva respostas de todas as datas. `bin/disjuntor.py:1415-1417`
- **H-4.** Mantidas as verificações de legibilidade e estabilidade. `bin/disjuntor.py:1327-1337`
- **H-5.** Certificado consulta diários regulares de data válida na árvore Git de main. `bin/tests/test_censo_antes_da_vaga.sh:285-291`
- **H-6.** Isenção histórica acrescentada especificamente para `docs/relato/`. `app/core/tests/test_crons_na_documentacao.py:104-106`
- **H-7.** Inventário permanece com 168 mutantes. `bin/tests/test_censo_antes_da_vaga.sh:34,254-255`

### REDs — motivo previsto da queda na BASE

| RED | Motivo | Testemunha |
|---|---|---|
| R1 | Aceita resposta abaixo da seção ou do segundo cabeçalho | `bin/tests/test_b3_solta_sozinho.sh:440-442` |
| R2 | Aceita resposta da véspera e de 2000-01-01 | `bin/tests/test_b3_solta_sozinho.sh:444-448` |
| R3 | Colheita exclusivamente diária fica invisível ao certificado | `bin/tests/test_censo_antes_da_vaga.sh:730-740` |
| R4 | Horário histórico entra na fiscalização vigente | `app/core/tests/test_crons_na_documentacao.py:126-134` |

Quedas efetivas na BASE [nao verificado].

### Defeitos a plantar

**H-1 — aceitar o corpo do diário.** `bin/disjuntor.py:1338-1339`

Antes:
```python
return [(datetime.date.fromisoformat(p.stem), H.bloco_do_topo(io.StringIO(''.join(linhas), newline=None)))
        for p, linhas, _ in f1[1:]]
```

Depois:
```python
return [(datetime.date.fromisoformat(p.stem), linhas)
        for p, linhas, _ in f1[1:]]
```

**H-2 — eliminar o corte temporal.** `bin/disjuntor.py:1297`

Antes:
```python
resp, aberta = _resposta_b3(obra, inteiro, ((d, bloco) for d, bloco in historico if d >= dia))
```

Depois:
```python
resp, aberta = _resposta_b3(obra, inteiro, historico)
```

**H-3 — restringir indevidamente a fotografia.** `bin/disjuntor.py:1416`

Antes:
```python
_resposta_b3(ob, i, h)
```

Depois:
```python
_resposta_b3(ob, i, ((d, bloco) for d, bloco in h if d >= datetime.datetime.fromtimestamp(agora).date()))
```

**H-4 — aceitar histórico instável.** Mutante existente. `bin/tests/test_b3_solta_sozinho.sh:2343`

Antes:
```python
foto(f1) != foto(f2) or 
```

Depois: remoção literal do trecho.

**H-5 — omitir a colheita diária.** `bin/tests/test_censo_antes_da_vaga.sh:291`

Antes:
```python
relato += "\n" + git(raiz, "cat-file", "blob", m[1].decode()).decode()
```

Depois:
```python
pass
```

Contraprova de leitura do disco, substituindo a mesma linha por:
```python
relato += "\n" + (raiz / os.fsdecode(entrada.split(b"\t", 1)[1])).read_text()
```

**H-6 — retirar a isenção diária.** `app/core/tests/test_crons_na_documentacao.py:104-105`

Antes:
```python
if (caminho.parts[:2] == ('docs', 'relato')
        or any(DOCUMENTOS_HISTORICOS.match(parte) for parte in caminho.parts)):
```

Depois:
```python
if any(DOCUMENTOS_HISTORICOS.match(parte) for parte in caminho.parts):
```

**H-7 — alterar o inventário.** Defeito textual para conferência, sem acrescentar mutante ao selo. `bin/tests/test_censo_antes_da_vaga.sh:34`

Antes: `N_MUT=168`

Depois: `N_MUT=169`

### Diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `bin/disjuntor.py:1228` | 13 | 6 |
| `bin/tests/test_b3_solta_sozinho.sh:411` | 22 | 8 |
| `bin/tests/test_censo_antes_da_vaga.sh:124` | 18 | 0 |
| `app/core/tests/test_crons_na_documentacao.py:7` | 14 | 2 |
| **Total** | **67** | **16** |

Código: 22 adições. Testes: 45 adições. Ambos dentro do teto. [nao verificado]

### Conferência

- Sintaxe Python por AST, sintaxe dos dois selos Bash e `git diff --check` conferidos nos quatro arquivos autorizados.
- Outros selos com isenção nominal do RELATO encontrados na busca: nenhum. Exaustividade [nao verificado].
- Equivalência executada com a base `442d1ab8`, mortes dos mutantes, suíte e comportamento em produção [nao verificado].

LEI-AKITA: origem=bin/disjuntor.py:1338, testemunha=bin/hook_stop_fila1.py:585, RED=R1-R4, quem-mais-le=bin/disjuntor.py:1416 e bin/tests/test_censo_antes_da_vaga.sh:343, juizes novos=0, padrao=n/a (instrumento)

## 27/12 06:49 · sessao a1e175efac53 · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | commit 5c21d011b6020f04f77877b3e0cef59b1023e59e | proximo: bateria de selos, leitura final APROVA-DIFF e pouso | onde: app/escala/views.py:110

## 1. Quem lê o texto renderizado

O bloqueio da leitura final foi corrigido na origem. O texto da carga permanece visível, mas seus dois elementos estão marcados para exclusão da busca. (`app/templates/escala/_tipos_resultado.html:19,45`; `app/escala/views.py:110-143`).

| Consumidor | Resultado do censo | Fonte |
|---|---|---|
| Busca de tipos e pessoas | Exclui o texto marcado | `app/escala/views.py:153-169,270-287` |
| Filtro de carga | Lê o julgamento estruturado | `app/escala/views.py:186-209,290-297` |
| Ordenação | Usa ciclo e código do cadastro, e nome da pessoa | `app/escala/views.py:146-150,213` |
| Contagem | Usa os vínculos encontrados e seus julgamentos | `app/escala/views.py:205-209,345,385` |
| Script de abertura dos grupos | Usa identificadores e atributo `open` | `app/templates/escala/tipos_lista.html:94-140` |
| Filtro JavaScript universal | Nenhuma chamada nas linhas alteradas | `app/static/js/hasner-filter.js:20-52`; `app/templates/escala/tipos_lista.html:69-91` |
| Tabela de cargas semanais | Tem ordenação inicial pelo cadastro | `app/core/services/carga_semanal.py:16-17`; `app/templates/core/config/carga_semanal.html:12-44` |
| Copiar escala | Usa o identificador do tipo | `app/templates/escala/_tipos_resultado.html:52`; `app/escala/views.py:454-461` |
| Teste de propriedade | Tem leitor independente da view | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:88-133,612` |

Não encontrei consumidor de exportação ou cópia automática que interprete o texto novo dessas linhas. (`app/escala/views.py:436-461`; `app/folha/export.py:380`).

O leitor de tela continua recebendo o texto visível, pois a marca é um atributo próprio da aplicação. Comportamento efetivo em tecnologia assistiva [nao verificado]. (`app/templates/escala/_tipos_resultado.html:19,45`).

### Prova por leitura em memória

Extraí o leitor real do arquivo e alimentei dois fragmentos sintéticos, sem Django, banco ou suíte. Comparei a linha anterior, a linha com a carga sem marca e a linha com a marca atual. [nao verificado]

| Termo | Colisão introduzida pela carga | Excluída pela marca |
|---|---|---|
| ana | Semana | Sim |
| ivo | ativos | Sim |
| dias | Mês de 31 dias | Sim |
| mes | Mês | Sim |
| sem | Semana | Sim |
| fora | Fora da regra | Sim |
| teto | teto | Sim |
| h | 44h00, 192h00 | Sim |
| 42, 44, 31, 186, 192 | Valores da carga | Sim |

Nos dois exemplos, o texto pesquisável com a marca ficou literalmente igual ao anterior. A identificação e os números que pertenciam à linha original continuaram presentes. (`app/escala/views.py:94-143`; `app/escala/models.py:57-77`).

A ressalva é a correspondência legítima anterior. Um tipo chamado Semanal continua podendo casar com `ana` ou `sem`. (`app/core/templatetags/hasner_filters.py:103-108`; `app/escala/views.py:273-287`).

## 2. Os três caminhos

**Fechou o bloqueio original.**

- Tela inteira e fragmento compartilham `_pessoas_por_tipo` e o mesmo template de linhas. (`app/escala/views.py:336-341,397,431`).
- A rota de pessoas também chama `_pessoas_por_tipo`, inclusive com `fora_carga=1`. (`app/escala/views.py:436-447`).
- O teste exercita os três caminhos nos dois estados do filtro, conferindo pessoas, painéis e contadores. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:943-992`).

Os dois elementos marcados estão fechados e não envolvem código, horário, contador ou botão. Elementos aninhados e elementos vazios usuais são tratados pelo leitor. (`app/templates/escala/_tipos_resultado.html:19-26,45-51`; `app/escala/views.py:113-140`).

**Fila 1.** Uma marca sem fechamento, ou com fechamento inválido dentro dela, poderia ocultar texto subsequente. Não há produtor desse HTML nos dois pontos atuais. O teste cobre descendentes, irmãos e elementos vazios, mas não HTML malformado. (`app/escala/views.py:126-140`; `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:49-57`).

## 3. Equivalência da busca com a main

Conforme por leitura do diff fornecido e pela cópia atual.

- Código, nome, apelido, pílula, horários e `sistema` permanecem pesquisáveis. (`app/core/templatetags/hasner_filters.py:103-108`; `app/templates/escala/_tipos_resultado.html:6-17,35-43,56`).
- Os contadores antigos continuam fora da marca. (`app/templates/escala/_tipos_resultado.html:24-27,48-51`).
- Números isolados de 0 a 23 continuam passando pela busca de faixa do horário de início. (`app/escala/views.py:172-183,218-219,260-264`).
- A combinação de termos do nome da pessoa com os da escala permanece disponível. (`app/escala/views.py:273-287`).
- A palavra nova `Grupo`, usada quando a raiz serve de contexto para uma filha fora da regra, não entra na renderização usada pela busca. (`app/templates/escala/_tipos_resultado.html:21-22`; `app/escala/views.py:159-164,327`).

Os testes anteriores de equivalência permanecem, juntamente com os novos casos de colisão. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:385-711,943-992`).

Uma comparação independente de toda a árvore da main ficou [nao verificado], pois a cópia disponibilizada não contém `.git`.

## 4. Avisos do vínculo

| Porta | Resultado | Fonte |
|---|---|---|
| Tela HTMX | Ação, nome da escala e aviso | `app/colaboradores/views.py:562` |
| Tela sem HTMX | Pessoa vinculada, nome da escala e aviso | `app/colaboradores/views.py:565` |
| Conversa, prévia | Proposta de troca e aviso | `app/core/views_ia.py:981-998` |
| Conversa, confirmação | Ação concluída e aviso | `app/colaboradores/services/troca_pelo_chat.py:72-79`; `app/core/views_ia.py:1045-1052` |
| Realocação | Destino, data, ação e aviso | `app/escala/regua_defesa.py:311-321` |
| Comando de fase | Imprime a ação, conforme a decisão H-1 | `app/ponto/management/commands/censo_fase_12x36.py:427-431` |

O executor voltou a devolver a ação. Os consumidores que comunicam a troca acrescentam o aviso do mesmo julgamento, uma vez. (`app/colaboradores/services/vinculo.py:183,420`).

A realocação também preserva o aviso nas duas portas da lista e no chamado antigo. (`app/escala/views.py:763-765,784,815-822`; `app/escala/regua_defesa.py:325-334`; `app/chamados/views.py:478-479`).

Nenhuma recusa por carga foi introduzida nessas portas. O aviso é um campo do veredito e não participa da escolha da ação. (`app/colaboradores/services/vinculo.py:149-183`).

**Fila 2.** Os retornos antecipados de `no_op` e `aceite` sem HTMX não apresentam o aviso. O primeiro não grava uma nova troca. O segundo não tem produtor no formulário atual, que envia `modo=direto`. A prévia da conversa também retorna antecipadamente no `no_op`. (`app/colaboradores/views.py:527-542`; `app/templates/colaboradores/partials/_salvar_vinculo.html:4`; `app/core/views_ia.py:985-987`).

## 5. Botão de Configurações

**Cumprido.** A resolução da URL com `as` permite abrir o hub enquanto a rota ainda não existe. Quando existe, o botão é apresentado. (`app/templates/core/config/hub.html:46-49`).

O teste cobre os dois estados e aplica o patch em `django.urls.reverse`. (`app/core/tests/test_carga_semanal.py:354-371`).

O mutante que volta a exigir a rota falhou no teste correspondente, conforme o anexo fornecido. (`x_7_provas.txt:6`). [nao verificado]

## 6. Junção com a main

Nos pontos compartilhados indicados pelo material recebido, encontrei as duas entregas presentes na cópia.

- Os avisos da EC141 estão em `app/colaboradores/views.py:527-565`.
- O tratamento das permissões e opções da gaveta está em `app/colaboradores/views.py:2240-2258`.
- O MAPA contém os totais 211 e 186 registrados na leitura anterior. (`app/docs/MAPA.md:240`).

Não identifiquei perda de comportamento da main nos trechos examinados. A confirmação independente linha por linha entre os dois commits ficou [nao verificado] pela ausência do histórico Git na cópia. [nao verificado]

## 7. Dinheiro

**Nenhuma mudança financeira identificada.**

A régua acrescenta três informações de cadastro. Os parâmetros financeiros anteriores são preservados, e a fábrica do motor solicita explicitamente a régua sem a carga semanal. (`app/core/regua_cct.py:388-432,510`).

O outro leitor financeiro encontrado continua consultando exclusivamente a dobra de feriado. (`app/folha/export.py:380`).

### Prova da sombra fornecida

| Competência | Universo comparado | Dias diferentes | Rubricas diferentes | Linhas TXT diferentes |
|---|---:|---:|---:|---:|
| 12/2026 | 609 | 0 | 0 | 0 |
| 01/2027 | 572 | 0 | 0 | 0 |

O controle plantado produziu 386 diferenças de rubricas na 12 e 186 na 01. A comparação candidata apresentou zero diferenças. (`x_7_provas.txt:20-30`).

Entre `e0630d3cb` e a junção, os cinco arquivos de produção indicados no anexo alteraram avisos, busca e a apresentação da gaveta. Nenhum arquivo de cálculo aparece nessa relação. (`x_7_provas.txt`, seção final; `app/colaboradores/services/vinculo.py:420`; `app/escala/views.py:110-143`; `app/colaboradores/views.py:2240-2258`).

A competência 11 está coberta pela conclusão por leitura de código. Comparação integral na sombra da 11 [nao verificado].

O hash exato da base da prova financeira permanece [nao verificado].

## 8. Aval e Pronto

| Item | Situação | Evidência |
|---|---|---|
| 1. Três vigências e folgas | Cumprido no código | `app/core/migrations/0018_carga_semanal.py:13-27` |
| 2. Soma no tipo, trava na tela e motivo estrito | Cumprido | `app/escala/models.py:1008-1070`; `app/escala/services/cadastro_tipo.py:373-403` |
| 3. Outras portas livres e aviso nos plantões | Cumprido | `app/escala/tests/test_carga_do_tipo.py:416-476` |
| 4. Filtro, contador de ativos e aviso de vínculo | Cumprido no código | `app/escala/views.py:186-209,290-297`; `app/colaboradores/services/vinculo.py:183` |
| 5. Duas medidas pela função real | Entrega registrada | `app/docs/RELATO.md:68,24357-24361` |
| 6. Medida de 05/01 | Pendente pela data | `app/docs/CORTES.md:2313` |
| 7. Rito | Provas fornecidas, selos e leitura final pendentes | `app/docs/CORTES.md:2314`; `x_7_provas.txt:2-30` |

### Listas do item 5

A medida de 26/12 está registrada no RELATO.

- **5(a)** 15 pessoas com semana completa, 3.164 minutos a pagar acima de 42h34, após descontar os pagamentos já considerados. Mais 13 pessoas com batida incompleta.
- **5(b)** Comp. 11, 75 minutos em 2 pessoas e 2 dias. Comp. 12, 33 minutos em 1 pessoa e 2 dias. Comp. 01, 71 minutos em 1 pessoa e 2 dias. Na 12, outros 195 dias com batida incompleta e 36 sem identificação da modalidade de pausa.

Fonte das duas medidas e do registro de entrega dos três arquivos ao DP: `app/docs/RELATO.md:68`. O conteúdo individual dos arquivos e o recebimento pelo DP estão [nao verificado].

### Pronto

- Três vigências e leitura por data implementadas. Instalação no ar pendente. (`app/core/migrations/0018_carga_semanal.py:13-27`; `app/core/regua_cct.py:322-340`).
- Os três casos de origem têm testes próprios. (`app/escala/tests/test_carga_do_tipo.py:203-214`).
- Alteração apenas do nome de tipo antigo tem teste próprio. (`app/escala/tests/test_carga_do_tipo.py:298`).
- **Igualdade entre filtro e sonda do mesmo dia** ainda [nao verificado]. A conferência deverá ocorrer após o pouso, conforme o Pronto. (`app/docs/CORTES.md:2317`).
- As duas medidas da competência 12 têm entrega registrada. (`app/docs/RELATO.md:68`).
- A medida de 05/01 permanece devida. (`app/docs/CORTES.md:2313`).

### Provas do anexo

- Recorte da junção com 1.546 testes, verde. [nao verificado]
- Onze defeitos plantados registrados como detectados.
- RED registrado com as falhas correspondentes.
- Suíte da junção com 22.382 testes, rc 0, 95 pulados e 39 falhas esperadas. [nao verificado]
- Sombra integral com zero diferenças financeiras e controle detectado.

(`x_7_provas.txt:1-30`). Essas execuções são as fornecidas no anexo.

## 9. Escopo, órfãos e fila remanescente

A volta 2 ficou concentrada no leitor do texto, nos avisos, na proteção da URL e nos respectivos testes. A soma nominal continua centralizada em `TipoEscala.carga_nominal`. Não encontrei segunda implementação da regra de carga nem novo número legal solto. (`app/escala/models.py:57-77,1008-1070`; `app/escala/services/cadastro_tipo.py:388-403`; `app/escala/views.py:186-198`).

A máscara inclui os dois campos livres introduzidos pelo cadastro e os campos da trilha de auditoria. (`bin/sombra_regras_pessoais.py:94-100,150`).

Além dos dois saldos identificados nesta leitura, permanecem três da leitura anterior.

- **Fila 3.** Edição sobre tela velha, problema anterior à obra. (`app/docs/RELATO.md:24880`).
- **Fila 4.** Segundo par de pausa em horário próprio. A última medição registrada encontrou zero casos em 409 tipos. (`app/escala/models.py:347-375`; `app/docs/RELATO.md:24788,24880`).
- **Fila 5.** Personalizada com ciclo diferente de sete dias. A edição continua normalizando o ciclo para sete. O dado fornecido informa que as 16 personalizadas atuais já têm ciclo sete. (`app/escala/services/cadastro_tipo.py:184-185`; `x_4_a_volta_2_pedido_e_entrega.md`, decisão W-4).

**Parecer final desta releitura.** O bloqueio de busca que motivou a volta 2 está fechado. Não encontrei outro bloqueio demonstrado por porta de produção. A obra pode seguir aos portões restantes, respeitado o teto de duas voltas. (`app/escala/views.py:110-143`; `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:943-992`; `app/docs/CORTES.md:2314`).

## 27/12 06:45 · sessao 5113226b1863 · - · - · origem=Ronald (tmux)

RESUMO: achado | bloqueia 0 | fila 5 | commit 5c21d011b6020f04f77877b3e0cef59b1023e59e | proximo: bateria de selos e leitura final APROVA-DIFF | onde: app/escala/views.py:110

O bloqueio da volta anterior está curado nas três portas. A cópia não contém `.git`, portanto a identidade do commit e a ancestralidade da junção foram conferidas pelos anexos e pelos hashes dos arquivos disponíveis. A ancestralidade independente permanece [nao verificado]. [nao verificado]

## 1. Quem lê o texto renderizado

| Leitor | Conferência |
|---|---|
| Busca do Plano de Escalas | Lê HTML renderizado, excluindo a carga marcada. `app/escala/views.py:110-170` |
| Filtro e contagem | Trabalham com tipos, vínculos, pessoas e julgamentos, diretamente nos objetos. `app/escala/views.py:186-304` |
| Ordenação | Usa ciclo, código, nome e identificadores. `app/escala/views.py:146-150,213,358-363` |
| Script de abertura dos grupos | Usa `data-grupo-escala`, identificadores e estado de abertura. `app/templates/escala/tipos_lista.html:94-137` |
| Contadores e painel de pessoas | Usam `uso`, identificadores e URLs com o recorte. `app/templates/escala/_tipos_resultado.html:24-28,48-51` |
| Busca do seletor de vínculo | Lê `nome_canonico_dropdown`. `app/escala/views.py:499-541` |
| Busca genérica da tabela de vínculos | Pode ler `textContent`, mas o aviso novo fica no painel lateral, fora das linhas da tabela. `app/static/js/hasner-table.js:230-242`, `app/templates/colaboradores/vincular.html:110-137` |
| Scripts do wizard | Trabalham com campos do formulário e com o tipo do toast. `app/templates/escala/wizard_tipo_escala.html:467-490`, `app/templates/escala/tipos_lista.html:165-170` |
| Cópia de escala | Usa o identificador do tipo e copia pelo serviço. `app/templates/escala/_tipos_resultado.html:52`, `app/escala/views.py:454-465` |
| Testes | Leitores independentes de identificadores, contadores, texto pesquisável e texto marcado. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:62-133` |

Não encontrei exportador que consuma o HTML dessas linhas. O PDF de Cadastro x Realidade tem fonte própria (`app/escala/views.py:835-840`). Consumidores externos da página [nao verificado].

O texto adicional permanece visível e integra o conteúdo do `summary`. Sua leitura efetiva por tecnologia assistiva [nao verificado]. `app/templates/escala/_tipos_resultado.html:4-30`.

### Exercício de colisão

Simulação isolada, em memória, com sete pessoas fictícias, uma linha 5x2 e outra 12x36. Reproduzi o leitor e o casamento por termos, sem Django e sem executar a suíte. `app/escala/views.py:110-143,270-288`.

| Busca | Com a carga pesquisável | Com a marca respeitada |
|---|---:|---:|
| ana | 5 | 2 |
| ivo | 7 | 1 |
| dias | 4 | 2 |
| mes | 3 | 0 |
| sem | 4 | 0 |
| fora | 7 | 0 |
| teto | 7 | 0 |
| h | 7 | 4 |
| 44 | 4 | 0 |
| 42h00 | 4 | 0 |
| 31 | 3 | 0 |
| joao dias | 2 | 1 |
| ana paula | 1 | 0 |

Os quatro resultados restantes de `h` vêm de `filho`, texto anterior à obra. Colisões legítimas com nomes, códigos e palavras como `Semanal` continuam possíveis, como na main. `app/templates/escala/_tipos_resultado.html:6-17`, `app/escala/views.py:273-288`.

## 2. Fechamento do bloqueio anterior

**Curado.**

- Tela inteira e fragmento passam por `_pessoas_por_tipo`. A rota JSON usa a mesma função e o mesmo filtro. `app/escala/views.py:336-341,396-397,431,436-445`.
- A marca está exclusivamente nos dois elementos da carga, na raiz e na filha. Ambos têm fechamento explícito. `app/templates/escala/_tipos_resultado.html:19,45`.
- Descendentes, marcas aninhadas e elementos vazios são tratados pelo contador de profundidade. O texto dos irmãos volta a ser recolhido após o fechamento. `app/escala/views.py:113-143`.
- O teste verifica aninhamento, elementos vazios e preservação dos irmãos. Os testes de integração cobrem os três caminhos, com e sem `fora_carga`. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:49-57,943-992`.

**Fila 1 de 5.** Um elemento marcado sem fechamento ou com fechamento incompatível poderia excluir texto posterior, pois o leitor conta profundidade. Os dois produtores atuais estão balanceados. HTML malformado nessa marca, em produção, [nao verificado]. `app/escala/views.py:125-140`, `app/templates/escala/_tipos_resultado.html:19,45`.

## 3. Igualdade da busca com a main

Conforme por leitura do diff fornecido, sem o filtro novo.

| Conteúdo anterior | Preservado em |
|---|---|
| Código, nome e apelido | `app/templates/escala/_tipos_resultado.html:6-7,36-37`, `app/core/templatetags/hasner_filters.py:101-109` |
| Pílula e desenho | `app/templates/escala/_tipos_resultado.html:8-14` |
| Horários | `app/templates/escala/_tipos_resultado.html:39-42` |
| Número de filhos e pessoas | `app/templates/escala/_tipos_resultado.html:17,24-28,47-51` |
| Sistema | `app/templates/escala/_tipos_resultado.html:16,55` |
| Nome e CPF da pessoa | `app/core/filtro.py:200-203`, `app/escala/views.py:278-288` |

Números isolados de 0 a 23 continuam pesquisando a faixa de início. Números maiores e termos compostos seguem pelo casamento textual. `app/escala/views.py:173-183,219-221,258-288`.

A propriedade da busca conserva os casos anteriores e exige a carga visível e marcada. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:612-707`.

Com `fora_carga`, acrescenta-se deliberadamente o recorte de ativos e tipos irregulares. `app/escala/views.py:214-215,290-298`.

Igualdade sobre toda a população real [nao verificado].

## 4. Avisos do vínculo

| Porta | Resultado |
|---|---|
| Tela HTMX, vínculo direto | Ação, nome da escala e aviso. `app/colaboradores/views.py:560-563` |
| Tela sem HTMX, vínculo direto | Pessoa, escala e aviso. `app/colaboradores/views.py:565` |
| Conversa | Prévia avisa. Confirmação acrescenta uma vez o aviso do julgamento à ação. `app/core/views_ia.py:992-996,1045-1052`, `app/colaboradores/services/troca_pelo_chat.py:72-79` |
| Realocação | Destino, data, ação e aviso. `app/escala/regua_defesa.py:311-321` |
| Realocação pelo chamado | Conserva a mensagem no retorno e na ocorrência. `app/escala/regua_defesa.py:324-334`, `app/chamados/views.py:477-479` |
| Comando de fase | Imprime a ação, conforme H-1. `app/ponto/management/commands/censo_fase_12x36.py:427-432` |

O serviço volta a devolver `acao_msg`. Nas portas diretas examinadas, a carga é acrescentada uma única vez. O julgamento acrescenta o aviso ao veredito, sem veto por carga. `app/colaboradores/services/vinculo.py:91-93,180-183,420`.

Os testes cobrem a frase inteira da tela e da realocação, além da gravação e dos avisos antes e depois da conversa. `app/escala/tests/test_carga_do_tipo.py:513-557`, `app/core/tests/test_haiku_cirurgico.py:221-237`.

**Fila 2 de 5.** Os retornos antecipados de `no_op` e `aceite` acrescentam aviso somente no ramo HTMX. Sem HTMX retornam a linha isolada. O primeiro não realiza nova vinculação e o formulário atual produz `modo=direto`. A resposta antecipada já existia na main. `app/colaboradores/views.py:527-542`, `app/templates/colaboradores/partials/_salvar_vinculo.html:4`.

## 5. Botão de Configurações

**Cumprido.** A resolução da URL usa `{% url ... as %}` e condiciona a exibição do botão ao resultado. `app/templates/core/config/hub.html:46-49`.

O teste abre o hub com a rota disponível e simula `NoReverseMatch` para a rota específica, exigindo novamente a página aberta e a ausência do botão. `app/core/tests/test_carga_semanal.py:354-371`.

O mutante que volta a exigir a rota caiu no teste previsto. `x_7_provas.txt:6`. [nao verificado]

## 6. Junção com a main

Nos arquivos comuns identificados pelo laudo anterior:

- `colaboradores/views.py` conserva as portas da gaveta e os avisos da EC141. `app/colaboradores/views.py:716-843,527-565`.
- O MAPA conserva os totais 211 e 186 da junção. `app/docs/MAPA.md:240`.

Os hashes calculados localmente de oito arquivos de produção coincidem com os blobs finais de `x_6`, inclusive `colaboradores/views.py`, `core/regua_cct.py`, `escala/models.py` e o hub.

Não identifiquei reversão nas mudanças apresentadas. A comparação completa e independente contra a árvore da main `442d1ab8e` [nao verificado], pela ausência dos objetos Git.

## 7. Dinheiro

**Nenhum caminho novo de alteração financeira identificado.**

- As três chaves novas são acrescentadas à régua, preservando as anteriores. `app/core/regua_cct.py:388-432`.
- A fábrica do motor pede `incluir_carga=False`. `app/core/regua_cct.py:510-533`.
- O leitor direto da folha continua consultando a dobra de feriado. `app/folha/export.py:380`.
- A volta 2 altera o leitor de busca, a apresentação dos avisos e o hub, conforme `x_5_o_que_a_volta_2_mudou.diff`.

A sombra fornecida informa:

| Prova | Comp. 12 | Comp. 01 |
|---|---:|---:|
| Universo | 609 | 572 |
| Pessoas financeiras diferentes | 0 | 0 |
| Dias diferentes | 0 | 0 |
| Rubricas diferentes | 0 | 0 |
| Linhas TXT diferentes | 0 | 0 |

O controle plantado produziu 572 diferenças, enquanto a candidata obteve zero. `x_7_provas.txt:20-30`.

**Ressalva da prova.** Os hashes das árvores ao final de `x_7` estão vazios, e o inventário apresentado como diferença entre candidata e junção inclui alterações extensas em `core/regua_cct.py` e `escala/models.py`. Isso não corresponde ao pequeno diff da volta 2. A identidade exata dessas árvores e eventuais alterações independentes da main desde a sombra permanecem [nao verificado].

A competência 11 tem medida do defeito de pausa, mas não comparação integral de sombra fornecida. `app/docs/RELATO.md:68`.

## 8. Aval e Pronto

| Item | Estado |
|---|---|
| (1) Vigências | Cumprido no código. 44h/1 folga, 42h/2 e 40h/2, com limites inclusivos e exceção documental por posto. `app/core/migrations/0018_carga_semanal.py:13-27`, `app/core/regua_cct.py:322-335` |
| (2) Soma e trava | Cumprido. Soma no modelo, exigência na porta de cadastro, evento estrito na transação. `app/escala/models.py:1008-1070`, `app/escala/services/cadastro_tipo.py:372-403` |
| (3) Outras portas | Cumprido. Cópia, admin, escala automática e folga pelo chamado seguem sem a nova trava. `app/escala/services/cadastro_tipo.py:469-527`, `app/chamados/services/limbo_folgas.py:84` |
| (4) Lista e vínculo | Cumprido no caminho principal, ressalvada a fila do item 4 deste laudo. `app/escala/views.py:186-209,290-298`, `app/colaboradores/views.py:562-565` |
| (5) Medidas | Entrega registrada no RELATO. `app/docs/RELATO.md:68,24357-24361` |
| (6) Medida de 05/01 | Pendente pela data prevista no aval. `app/docs/CORTES.md:2313` |
| (7) Rito | RED, mutantes, recorte, suíte inteira e sombra constam nas provas fornecidas. Selos e leitura final pendentes. `x_7_provas.txt:1-30` | [nao verificado]

### Listas do item (5)

- **5(a)** — 15 pessoas com semana completa, 3.164 minutos a pagar, mais 13 pessoas com batida incompleta já sinalizadas anteriormente. `app/docs/RELATO.md:68`.
- **5(b)** — comp. 11: 2 pessoas, 2 dias, 75 minutos; comp. 12: 1 pessoa, 2 dias, 33 minutos; comp. 01: 1 pessoa, 2 dias, 71 minutos. Na comp. 12, 195 dias com batida incompleta e 36 sem informação suficiente sobre o cadastro da pausa. `app/docs/RELATO.md:68`.

As três listas estão registradas em `lista_dp_txt12/`, como DP_1, DP_2 e DP_3. O conteúdo individual e o recebimento pelo DP [nao verificado]. `app/docs/RELATO.md:68`.

### Pronto

- Três vigências por data, implementadas e testadas. Estarem no ar ainda depende do pouso. `app/core/tests/test_carga_semanal.py:80-105`.
- Caso de origem coberto, inclusive pela porta do wizard. `app/escala/tests/test_carga_do_tipo.py:203-215`, `app/escala/tests/test_wizard_views.py:114-131`.
- Alteração apenas do nome de tipo antigo irregular coberta. `app/escala/tests/test_wizard_views.py:153-164`.
- **Filtro igual à sonda do mesmo dia**, [nao verificado]. Falta a conferência do total real após o pouso. `app/escala/views.py:186-209,290-298`.
- Medidas entregues conforme registro acima. Conteúdo das listas [nao verificado]. `app/docs/RELATO.md:68`.

## 9. Escopo, sobras e provas

A volta 2 conserva uma única soma nominal. O catálogo, o wizard, a gravação e o aviso de vínculo consultam `carga_nominal`. O cálculo histórico de `minutos_jornada` continua separado, com sua finalidade anterior. `app/escala/models.py:1008-1070`, `app/escala/views.py:189`, `app/escala/views_wizard.py:253`, `app/escala/services/cadastro_tipo.py:279-303,381-390`, `app/colaboradores/services/vinculo.py:93`.

Não identifiquei novo literal de teto fora da migration, segundo juiz nominal ou recuo genérico acrescentado pela volta 2. `app/core/migrations/0018_carga_semanal.py:13-16`, `app/escala/models.py:52-77`, `app/escala/views.py:110-143`.

A máscara contempla os textos livres da carga e as fotos JSON da auditoria. `bin/sombra_regras_pessoais.py:94-100,147-150`, `bin/tests/test_inventario_pessoal_no_commit.sh:53-64`.

### Fila restante

3. **Personalizada antiga com ciclo diferente de sete dias.** A edição ainda força sete dias. O anexo x_4 informa que as 16 personalizadas medidas usam sete. `app/escala/services/cadastro_tipo.py:184-185`.
4. **Edição sobre tela velha.** Achado anterior à volta 2, já registrado no backlog. `app/docs/RELATO.md:24815,24840`.
5. **Segundo par de pausa no horário próprio.** A autoridade atual não soma esse segundo par ao override. O censo registrado encontrou zero casos em 409 tipos. `app/escala/models.py:347-376`, `app/docs/RELATO.md:24788`.

### Provas fornecidas

- Recorte da junção, 1.546 testes verdes. [nao verificado]
- Dez defeitos plantados detectados.
- RED, 76 falhas e um erro.
- Suíte inteira da junção, 22.382 testes, rc 0. [nao verificado]

`x_7_provas.txt:1-17`.

**Conclusão.** Não encontrei bloqueio concreto remanescente. Seguem a bateria de selos, a conferência da identificação das árvores da sombra e a leitura final independente. O total do filtro contra a sonda do mesmo dia permanece como condição do Pronto após o pouso. `app/escala/views.py:186-209`, `app/docs/CORTES.md:2316-2318`.

## 27/12 06:41 · sessao f9a8dbce9b40 · PAINEL-APROVA-COM-CONFIRMACAO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/tests/test_painel_aprova_com_confirmacao.py:41

### Decisões implementadas

- **P-1.** Consulta à porta única pela raiz. `app/ponto/views.py:2093`
- **P-2.** Motivo, confirmação explícita e botão **Aprovar assim mesmo**. `app/templates/ponto/partials/painel_ausencia.html:325-339`
- **P-3.** Formulário aponta para a raiz e preserva a espera por documento. `app/templates/ponto/partials/painel_ausencia.html:320-345`
- **P-4.** Mensagem literal da porta preservada. O botão Corrigir citado nela inexiste no painel. Existem Editar, Salvar alterações e Rejeitar. `app/ponto/services/ausencia.py:947`, `app/templates/ponto/partials/painel_ausencia.html:147,172,352`
- **P-5.** Aprovação em lote continua exigindo `confirmado=False`. `app/ponto/views.py:2392`

### RED

O teste cobre os cinco cenários solicitados, envia os campos extraídos do formulário renderizado e verifica a aprovação e a trilha gravada. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:41-81`

Na BASE, o RED esperado é a ausência permanecer aguardando decisão após o POST. Execução do RED [nao verificado].

### Mutantes para o Code

**1. Retirar o campo.** `app/templates/ponto/partials/painel_ausencia.html:327`

```diff
-    <input type="hidden" name="confirmar_desconto" value="1">
```

Detectado pela aprovação esperada na linha 76.

**2. Enviar o campo sempre.** `app/templates/ponto/partials/painel_ausencia.html:327-328`

```diff
-    <input type="hidden" name="confirmar_desconto" value="1">
     {% endif %}
+    <input type="hidden" name="confirmar_desconto" value="1">
```

Detectado pelo controle de aprovação direta na linha 67.

**3. Consultar a filha.** `app/ponto/views.py:2093`

```diff
-    ok, mensagem = gate_aprovacao_ausencia(raiz)
+    ok, mensagem = gate_aprovacao_ausencia(a)
```

Detectado pelo caso da falta com anexo na raiz, linhas 43-44 e 76 do teste. [nao verificado]

**4. Manter o botão antigo.** `app/templates/ponto/partials/painel_ausencia.html:339`

```diff
-      Aprovar{% if aviso_aprovacao %} assim mesmo{% endif %}{% if irmaos.count > 1 %} ({{ irmaos.count }} dias){% endif %}
+      Aprovar{% if irmaos.count > 1 %} ({{ irmaos.count }} dias){% endif %}
```

Detectado pela verificação do rótulo na linha 79 do teste. [nao verificado]

### Entrega

**90 linhas de diff** (89 adições, 1 remoção), sendo 81 linhas de teste. [nao verificado]

- `app/ponto/views.py:2087`
- `app/templates/ponto/partials/painel_ausencia.html:325`
- `app/ponto/tests/test_painel_aprova_com_confirmacao.py:1`

Sintaxe Python conferida por AST e diff sem erros de whitespace. Suíte, RED e execução dos mutantes [nao verificado], conforme o rito atribuído ao Code. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth — `app/ponto/views.py:2093`, `app/ponto/services/ausencia.py:943`.

## 27/12 06:40 · sessao 1d9a32e6f237 · RELATO-ENXUTO-1212-1305 · verificador · origem=Code

RESUMO: bloqueia 8 | fila 6 | commit c088f7616d6f51d3a9b07c498e1a331b811529dc | proximo: corrigir bloqueios, integrar 1D, certificar RED-CERTO, suite inteira e bateria de selos | onde: app/core/esteira_vigia.py:116

## BLOQUEIOS

**1. Compatibilidade incompleta com a pasta ausente.**

- Colheita: preserva âncora, texto escrito e tratamento normal quando o vivo é regular e legível. `bin/colher_rc.py:88-138`
- RC: anteriormente aceitava bytes inválidos por `errors='replace'`. Agora encerra com RC 1. `bin/rc_sem_colher.py:891-904`, `app/core/esteira_vigia.py:123-127`
- B3: duas leituras adicionais podem invalidar uma resposta que passou pela fotografia anterior, mesmo sem diários. `bin/disjuntor.py:1319-1372`
- DESPACHO: passou de leitura tolerante a UTF-8 para leitura estrita e passou a recusar link simbólico no vivo. `bin/disjuntor.py:4173-4183`
- Stop, commit e publicador: o modo histórico passou a recusar UTF-8 inválido e base de dívida ausente. Antes havia leitura tolerante e inicialização da base. `bin/relato_afirma_com_prova.py:95-132`
- Inventário: mantém a resolução normal das referências. A ausência do próprio RELATO agora causa RC 75, enquanto o código anterior admitia documento ausente. `bin/gerar_inventario.py:377-418`
- Deploy agendado: falha do GH antes era silenciosa. Agora produz aviso. `bin/deploy_agendado.sh:46-60,91-92`
- Selos de registro: preservam os quatro nomes na ausência dos diários. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:243-265`

Bloqueia pelo critério explícito de equivalência com pasta ausente. São diferenças condicionais demonstráveis estaticamente. Sua ocorrência em produção [nao verificado].

**Menor correção:** preservar os vereditos anteriores na ausência do acervo ou obter aval específico para as mudanças restritivas.

**2. Marca V6 antiga pode colher outro RC.**

A chave histórica contém obra, caminho e HH:MM. O dia do arquivo desaparece antes do julgamento. `bin/rc_sem_colher.py:190-216`, `bin/colher_rc.py:99-119`

Contraexemplo: um `r.rc` de hoje às 10:00 recebe crédito pela marca de ontem às 10:00, do mesmo caminho. O juiz cala RC SEM COLHER. Uma marca `superado` também cala RC SEM PROXIMA. `bin/rc_sem_colher.py:487-502,576-599,895-909`

Na colheita, o problema alcança qualquer ano do acervo. Uma marca homônima antiga impede a gravação da marca atual ou produz conflito de tipo indevido. `bin/colher_rc.py:113-138`

A janela de 24 horas seleciona arquivos, mas admite todas as marcas dos dias selecionados. O arquivo de ontem pode conter marcas anteriores à janela. `bin/rc_sem_colher.py:895-904`

Bloqueia por calar resultado efetivamente por colher.

**Menor correção:** conservar a origem datada das marcas e conferir sua compatibilidade temporal com o RC, preservando a identidade V6 e a tolerância existente. Acrescentar contraprova de mesmo caminho e HH:MM em dias diferentes.

**3. B3 pode ressuscitar resposta histórica inelegível.**

O vivo entrega apenas o bloco do topo ao reconhecedor. O acervo entrega todas as linhas, inclusive respostas originalmente escritas no corpo histórico. `bin/hook_stop_fila1.py:540-559,585-590`, `bin/disjuntor.py:1235-1247,1332`

Além disso, o ano do aval é inferido pelo instante do disparo. Uma resposta arquivada de outro ano pode adquirir um instante novo, caso seu SHA ainda esteja fora das fotografias e do consumo. `bin/disjuntor.py:1250-1280,1291-1303`

O próprio teste coloca um aval contemporâneo no diário de `2000-01-01.md` e exige que solte. Isso demonstra que a proveniência temporal está descartada. `bin/tests/test_b3_solta_sozinho.sh:410-424`

Bloqueia porque o universo de respostas capazes de soltar B3 cresceu além das respostas anteriormente elegíveis.

**Menor correção:** preservar a proveniência das respostas retiradas do topo e conferir o ano original do aval. Manter as exigências atuais de disparo, reprovação, SHA, consumo e APROVA posterior.

**4. O leitor comum aceita fontes impróprias e fotografias instáveis.**

`Path.open('rb')` segue links simbólicos e não exige arquivo regular. Um diário com nome válido pode apontar para conteúdo externo ou para uma FIFO. O `scandir` também segue uma pasta simbólica. `app/core/esteira_vigia.py:122-155`

A fotografia registra apenas o `fstat` posterior à leitura. Uma substituição do caminho ou alteração durante a leitura pode produzir conteúdo que já não corresponde à fonte. `app/core/esteira_vigia.py:123-128`

A colheita descarta os metadados dos diários e reconfirma somente RC e vivo antes de escrever. `bin/colher_rc.py:113-114,163-173`

O B3 compara duas fotografias, proteção útil, mas aceita links estáveis e arquivos parcialmente gravados que se estabilizaram. `bin/disjuntor.py:1319-1332`

Bloqueia por permitir marcas ou respostas de fonte indevida e por não cumprir integralmente A-2, que exige detectar desaparecimento durante leitura.

**Menor correção:** validar pasta e arquivos regulares, vedar links, comparar identidade e versão antes/depois da leitura e reconfirmar os diários quando a decisão gera escrita ou soltura.

**5. Sobrou leitor histórico no selo CENSO-ANTES-DA-VAGA.**

`certificado()` busca exclusivamente o blob `main:app/docs/RELATO.md` para localizar colheitas de pouso. `bin/tests/test_censo_antes_da_vaga.sh:270-290`

Uma colheita deslocada para diário some do conjunto que vincula pouso, recibos e certificação. A consequência é perder a possibilidade de reutilizar a certificação intermediária. `bin/tests/test_censo_antes_da_vaga.sh:292-345`

Bloqueia por omissão de leitor obrigatório na fatia 1.

**Menor correção:** consultar vivo e diários da mesma árvore Git de `main`, preservando o vínculo com os recibos e o SHA.

**6. O selo dos crons passa a julgar história como documentação vigente.**

A exclusão dos documentos históricos reconhece `RELATO` em maiúsculas. A nova pasta chama-se `relato`. `app/core/tests/test_crons_na_documentacao.py:28,95-105`

Assim, os diários entram na fiscalização de horários atuais. Por exemplo, o registro histórico menciona `sombra das 07:30`, enquanto a consulta de crons registra `00:13`. `app/docs/RELATO.md:3260`, `app/docs/CRONS.md:34`

Bloqueia por deixar incompleta a adaptação dos consumidores antes da movimentação.

**Menor correção:** incluir explicitamente `docs/relato/` na exclusão histórica desse selo.

**7. Publicação deixa cópias antigas fora da higiene.**

Quando a fotografia é válida, o publicador enumera somente os diários presentes nela. Quando retida, enumera os diários do destino público. `bin/relato.sh:209-235`

Um diário anteriormente publicado que desapareça ou mude de nome na origem permanece no destino, sem nova raspagem e fora do pathspec daquele ciclo. `bin/relato.sh:252-263,268-284`

Isso contraria a higiene permanente das cópias publicadas, documentada no próprio publicador. `bin/relato.sh:147-154`

Bloqueia por cumprimento incompleto de E-3. Vazamento efetivo [nao verificado].

**Menor correção:** incluir as cópias públicas existentes na higiene, mesmo em ciclos com fotografia válida, e definir o tratamento dos caminhos desaparecidos sem apagar história.

**8. Renomear diário para nome inválido pode retirar sua prova da fiscalização.**

O commit é disparado por alterações em `app/docs/relato`, inclusive renomes. Porém, a materialização descarta caminhos fora do formato diário e o leitor descarta datas inválidas. `bin/relato_prova_no_commit.sh:8-27`, `app/core/esteira_vigia.py:143-153`

Uma renomeação de diário válido para `2026-12-11-revisado.md` permite que o conteúdo deixe de ser fiscalizado. A alteração é detectada, mas o arquivo desaparece do universo julgado.

Bloqueia por perda da cobrança de PROVA mediante mudança de nome.

**Menor correção:** recusar renomes de diários válidos para caminhos fora do contrato na porta existente, preservando a exclusão de arquivos auxiliares.

## FILA

**F1. Custo crescente — destino 1F/1E.**

O B3 lê o acervo inteiro duas vezes por observação, mesmo antes de saber se existe resposta histórica necessária. Uma transição pode observar novamente o topo. `bin/disjuntor.py:1319-1332,1402,1912`

Isso ocorre em commits, chamadas Codex de verificação, abertura de verificador final e Stop. `bin/disjuntor.py:4374-4409`, `bin/hook_stop_fila1.py:1704`

Cada Stop também fiscaliza todo o histórico, com limite de 60 segundos. `bin/hook_stop_fila1.py:1834-1856`

O RC limita os arquivos lidos, mas enumera todo o diretório a cada chamada. `app/core/esteira_vigia.py:142-155`, `bin/rc_sem_colher.py:895-900`

Correção: leitura histórica sob demanda no B3 e medição do crescimento das demais portas. Tempos futuros [nao verificado].

**F2. Retenção de logs — destino publicador/disco.** [nao verificado]

A retenção já percorre `app/docs` recursivamente e, portanto, encontra os diários automaticamente. Entretanto, ignora fontes ilegíveis e links. Um log citado exclusivamente numa fonte ignorada pode perder sua proteção. `bin/retencao_disco.py:354-382,403,537-540`

Correção: recusar a exclusão de logs quando uma fonte histórica necessária estiver ilegível.

**F3. Gist — destino 1E.**

O gist recebe todos os diários sem passar pelo checador de PROVA ou pelo raspador. `bin/deploy_agendado.sh:49-59`

O teste exige envio inclusive no cenário `sem_prova`, recusando apenas leitura ilegível. `bin/tests/test_grade_publicada.py:624-665`

A rotina anterior já enviava o vivo diretamente. Privacidade do gist e eventual obrigação adicional de PROVA [nao verificado].

Correção: conferir o contrato desse espelho antes de ampliar seu conteúdo histórico.

**F4. Testes e certificação — destino Code.** [nao verificado]

- RC: cobre ontem, exclusão de dia mais antigo, pasta ilegível e PAREI arquivado. Falta colisão temporal V6. `bin/tests/test_rc_sem_colher.sh:283-294,410-419`
- Colheita: comprova idempotência histórica, conflito e erro. Falta RC novo com chave horária antiga, além de troca do diário durante a publicação. `bin/tests/test_colher_rc.sh:225-260`
- Inventário: compara emissão com uma representação simulada da base, sem executar a implementação anterior. `bin/tests/test_grade_fonte_em_dados.py:1125-1147`
- Commit: as contraprovas índice versus árvore são efetivas. Faltam exclusão e renomeação. `bin/tests/test_relato_prova_no_stop.sh:58-67`
- O selo de nomes passou a aceitar os tokens em qualquer dia histórico. Uma ocorrência antiga basta. Essa é a mudança expressa de C-3, cuja adequação depende da conservação do pedido efetivamente aberto. `bin/tests/test_relato_guarda_pedido_de_patch.sh:315-370`
- Os três defeitos m04, m08 e m09 de x_7 têm somente RC agregado e contagem de falhas. Morte pelo motivo correto [nao verificado].

Correção: completar as contraprovas nas portas existentes e apresentar os resultados identificados.

**F5. Lote 1D — destino integração e verificação própria.**

Nesta árvore, o selo de hora continua lendo exclusivamente o vivo. `bin/tests/test_hora_da_secao_nao_e_futura.sh:51-119`

O patch x_6 propõe os diários, preserva o corte temporal e recusa autoria indisponível. Porém:

- A leitura inicial determina os intervalos `-L`, e o blame posterior consulta o arquivo novamente, sem reconfirmar a fotografia. `bin/tests/test_hora_da_secao_nao_e_futura.sh:54-85` (x_6)
- O mutante do terceiro `-C` morre pela comparação dos argumentos. Isso demonstra a forma da chamada, com eficácia sobre títulos repetidos [nao verificado].
- A entrega declarada de 95 linhas excede o teto proposto de 60 em x_2. Certificação desse aumento [nao verificado].

Correção: integrar o 1D, conferir estabilidade e autoria de títulos repetidos e certificar o lote.

**F6. Fatia 2 — destino rotação e aceite do aval.**

Ainda faltam movimentação sem perda, saneamento das perguntas antigas, lista numerada única, reendereçamento das referências e commits documentais em lote. A regra escrita ainda manda arquivar após três dias. `.claude/skills/relato-e-pendentes/SKILL.md:15-18`, `app/docs/LEIS.md:137`, `bin/gerar_inventario.py:399-418`

A rotação deve manter pergunta vigente reconhecível pelo topo, afirmação junto da PROVA e autoria original dos títulos. `bin/hook_stop_fila1.py:540-559`, `bin/relato_afirma_com_prova.py:40-54`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:51-119`

Abaixo de 200 KB, commits antes/depois e 24 horas sem falso RC SEM COLHER dependem do aceite em produção [nao verificado]. [nao verificado]

## Conferência transversal

**Campos e datas**

| Campo do leitor | Consumidores |
|---|---|
| Caminho | Inventário, checador de PROVA, fotografia de publicação. `bin/gerar_inventario.py:385-389`, `bin/relato_afirma_com_prova.py:99-115` |
| Linhas | Todos os consumidores históricos. `bin/colher_rc.py:113-114`, `bin/disjuntor.py:1332,4183`, `bin/rc_sem_colher.py:904-909` |
| `stat` | Colheita do vivo e comparação das fotografias B3. `bin/colher_rc.py:92,168`, `bin/disjuntor.py:1327-1331` |
| Data civil | Derivada do nome para selecionar arquivos, depois descartada. `app/core/esteira_vigia.py:146-154` |

O RC e a colheita usam `localtime`; o B3 usa o fuso local do processo; o selo de hora fixa `America/Sao_Paulo`. `bin/rc_sem_colher.py:896-897`, `bin/colher_rc.py:99`, `bin/disjuntor.py:1259-1267`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:33`

A coincidência desses fusos em produção e a data atribuída pelo futuro escritor dos diários [nao verificado].

**Ordem e numeração.** Vivo primeiro, diários decrescentes. O RC usa conjuntos e máximos temporais, B3 ordena pelo instante do aval, DESPACHO procura existência. O inventário usa número físico por fonte e a PROVA é julgada separadamente por arquivo. `app/core/esteira_vigia.py:155`, `bin/rc_sem_colher.py:201-203,597-599`, `bin/disjuntor.py:1300-1303,4184-4189`, `bin/gerar_inventario.py:413-418`, `bin/relato_afirma_com_prova.py:109-123`

**Erros.** Pasta ilegível, arquivo selecionado que desaparece antes da abertura e UTF-8 inválido propagam pelo leitor. Colheita recusa, RC retorna 1, B3 impede soltura por resposta, DESPACHO nega, inventário retorna 75, Stop e commit bloqueiam, publicador retém e os selos históricos falham. `app/core/esteira_vigia.py:122-155`, `bin/colher_rc.py:185-190`, `bin/rc_sem_colher.py:900-903`, `bin/disjuntor.py:1322-1326,1294-1295,4179-4182`, `bin/gerar_inventario.py:385-391`, `bin/hook_stop_fila1.py:1856-1862`, `bin/relato_prova_no_commit.sh:29-30`, `bin/relato.sh:70-79`

Arquivo estável gravado pela metade é indistinguível de texto completo pelo leitor atual. Vale o bloqueio 4. `app/core/esteira_vigia.py:122-128`

**Índice.** A fotografia usa os OIDs do índice e funciona com alteração exclusivamente diária, exclusão de diário e renomeação entre nomes válidos. A exclusão é julgada pelo conteúdo remanescente. A conservação histórica ainda depende da fatia 2. `bin/relato_prova_no_commit.sh:8-30`

**Censo restante.** Stop, handoff, ESPERANDO, PAREI, disco, vigia e SEUS-CORTES permanecem corretamente no vivo. `bin/hook_stop_fila1.py:518-590`, `bin/handoff_sessao.sh:94-135`, `bin/rc_sem_colher.py:766-780,915`, `bin/disco_estado.py:423-446`, `app/core/esteira_vigia.py:862-979`, `bin/gerar_cortes.py:117-136`

`gerar_estado` consulta a trilha e a fotografia do disco. O timer existente continua chamando o publicador. `bin/gerar_estado.py:276-303`, `bin/hasner-relato.service:15`

Em `.claude`, a atualização da instrução documental pertence à fatia 2. Implementações externas de verordem, vercode, verpouso, vercota e instalação efetiva do pre-commit [nao verificado]. [nao verificado]

## Divergências das entregas x_3

A-2 não garante a estabilidade declarada. A-3 e F-1 descartam a data necessária à identidade histórica. E-3 não mantém a higiene de todas as cópias anteriores. F-3 amplia a elegibilidade temporal e textual das respostas. F-5 permite a fuga por renome inválido. Correspondem aos bloqueios 2, 3, 4, 7 e 8.

Os reparos de montagem do 1G estão presentes nos dois selos informados. `bin/tests/test_hook_stop_borda.sh:619-621`, `bin/tests/test_orcamento_contexto.sh:816-823`

O diretório recebido não contém metadados `.git`. A identidade do HEAD e o diff diretamente contra a base estão [nao verificado]. A conferência utilizou a árvore disponível e os anexos fornecidos.

Suíte inteira e bateria completa ainda pendentes, conforme x_7. Isso permanece no próximo passo, sem contar como bloqueio. Nenhum selo foi executado nesta leitura. [nao verificado]

## 27/12 06:36 · sessao f846eaa1a62f · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs e mutantes | onde: app/core/tests/test_copiloto_conversa_por_sessao.py:66

**Cura implementada.**

- C-1. Marca HMAC de 32 caracteres vinculada à sessão, conta e permissões. `app/core/context_processors_ia.py:32-39`
- C-2. Reutilização das permissões, com tratamento específico para superusuário. Teste de contagem preparado. `app/core/tests/test_copiloto_conversa_por_sessao.py:116`
- C-3. Leitor e escritor únicos para `hxIaFio`. `app/templates/core/_copiloto.html:139-160`
- C-4. Descarte do histórico incompatível antes da verificação do botão da IA. `app/templates/core/_copiloto.html:149-152`
- C-5. Bloqueio da gravação e do histórico de abas desatualizadas. `app/templates/core/_copiloto.html:157,188`
- C-6. Continuidade entre páginas, fechamento pelo ícone e ocultação pelo X. `app/templates/core/_copiloto.html:162-220`

**Quem mais lê:** `restaurar`, `enviar`, `bolha`, `bolhaAcao` e `_fio_do_pedido`. `app/templates/core/_copiloto.html:166,180,188,238`; `app/core/views_ia.py:69-85`

**Mutantes a executar**

| Defeito | Trecho original → mutante | RED |
|---|---|---|
| Marca fixa | `marca = salted_hmac('core.copiloto', repr((sessao, user.pk, acoes)), algorithm='sha256').hexdigest()[:32]` → `marca = '0' * 32` | teste:73 | [nao verificado]
| Marca sem permissões | `repr((sessao, user.pk, acoes))` → `repr((sessao, user.pk))` | teste:78 | [nao verificado]
| Leitura sem comparação | `h.marca===MARCA&&` → remover | teste:73 | [nao verificado]
| Legado preservado | `gravar([]);localStorage.removeItem(CHAVE_ABERTO);` → `if(!localStorage.getItem(CHAVE))gravar([]);localStorage.removeItem(CHAVE_ABERTO);` | teste:86 | [nao verificado]
| Gravação sem comparação | `var h=ler(); if(!MARCA||!h)return;` → `var h=ler()||[]; if(!MARCA)return;` | teste:96 | [nao verificado]

Trechos em `app/core/context_processors_ia.py:38` e `app/templates/core/_copiloto.html:142,150,157`. Mutantes descritos, execução [nao verificado].

**Diff:** 40 linhas de produto (+30/−10), 128 de teste. Três arquivos autorizados. `git diff --check` e AST Python conferidos. [nao verificado]

**Pendente:** Node indisponível no ambiente. Suite, REDs, mutantes e contagem efetiva de consultas [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/core/_copiloto.html:139, testemunha=app/core/context_processors_ia.py:38, RED=app/core/tests/test_copiloto_conversa_por_sessao.py:73, juizes novos=0, padrao=Single Source of Truth.

## 27/12 06:28 · sessao 1bc66edfd725 · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite, RED e mutantes | onde: bin/tests/test_hook_stop_borda.sh:619, bin/tests/test_orcamento_contexto.sh:819

**Decisões**

- G-1. Ambos os selos copiam `app/core/esteira_vigia.py` de `R`, preservando o caminho relativo. (`test_hook_stop_borda.sh:619`, `test_orcamento_contexto.sh:819`)
- G-2. Dos quatro pontos de `test_hook_stop_borda.sh`, apenas `:614` precisa da cópia. O ponto `:169` testa `backlog_estado.py`; `:224` e `:351` testam o handoff, que usa funções do gancho sem executar seu `main`. (`backlog_estado.py:56`, `handoff_sessao.sh:53`)
- G-3. Erros de montagem produzem FALHA nomeada antes da execução do mutante. (`test_hook_stop_borda.sh:620`, `test_orcamento_contexto.sh:817`, `:820`)
- G-4. Censo abaixo. Outras quedas efetivas [nao verificado].

**Censo de `bin/tests/`**

| Selo | Leva o módulo? |
|---|---|
| `test_disjuntor.sh:1991` | Sim |
| `test_b3_solta_sozinho.sh:2251` | Sim |
| `test_rc_sem_colher.sh:97` | Sim |
| `test_rc_sem_colher_trava_vencida.sh:59` | Sim, por import transitivo |
| `test_relato_prova_no_stop.sh:50` | Sim |
| `test_mao_unica.sh:286` | Sim |
| `test_censo_antes_da_vaga.sh:3042` | Sim, na montagem principal; cópias auxiliares `:2562` e `:2574` usam leitores parciais |
| `test_agente_no_modelo.sh:494` | Sim, nos mutantes; cópias auxiliares `:202`, `:204`, `:206` sem módulo |
| `test_wrapper2_lista_fechada.sh:245` | Sim, na casa principal; `:210` sem módulo, exercita `aprovacao_do_guardado` |
| `test_git_b3_direto.sh:180` | Não, exercita `_git_b3` |
| `test_verificador_grava_so_laudo.sh:148`, `:163`, `:182` | Não, exercita PreToolUse |
| `test_handoff_sessao.sh:175` | Não, exercita handoff |
| `test_hook_esperando_com_prova.sh:201` | Não, cópia para handoff; Stop executado da origem (`:25`, `:67`) |
| `test_disco_estado.sh:575` | Não, cópia para handoff |

**Defeito 1 — `bin/tests/test_hook_stop_borda.sh:619`**

Antes:

```bash
  fi
  if [ -n "$2" ]; then
```

Depois:

```bash
  fi
  ( cd "$R" && cp --parents app/core/esteira_vigia.py "$M" ) || {
    _falha "$1" "nao montou app/core/esteira_vigia.py"; return
  }
  if [ -n "$2" ]; then
```

Mutante a plantar: retirar o bloco acrescentado. RED esperado `controle-casos_borda`, conforme x_1 [nao verificado nesta execução].

**Defeito 2 — `bin/tests/test_orcamento_contexto.sh:816`**

Antes:

```bash
  rm -rf "${d:?}"; mkdir -p "$d"; cp -r "$R/bin" "$d/bin"
```

Depois:

```bash
  if ! rm -rf "${d:?}" || ! mkdir -p "$d" || ! cp -r "$R/bin" "$d/bin"; then
    _falha "mutante-$1" "nao montou a copia de bin/"; return
  fi
  ( cd "$R" && cp --parents app/core/esteira_vigia.py "$d" ) || {
    _falha "mutante-$1" "nao montou app/core/esteira_vigia.py"; return
  }
```

Mutante a plantar: retirar o segundo bloco. RED esperado `mutante-M3-sem-pop-da-troca`, conforme x_1 [nao verificado nesta execução].

**Entrega:** dois arquivos, +9/-1, 10 linhas de diff. `git diff --check` e `bash -n` passaram. Suite, RED e morte dos mutantes reservados ao Code [nao verificado]. [nao verificado]

LEI-AKITA padrao=n/a (instrumento)

## 27/12 06:28 · sessao ce4e218c11dc · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: vermelho | proximo: encerrar a reducao no teto e encaminhar a cura do historico do copiloto | onde: CLAUDE.md:231-234

## 1. Mesma classe?

**Não, em relação ao bloqueio imediatamente anterior.**

- x_3, B3 — “A mensagem manda abrir a ausência para confirmar, mas o formulário disponível não envia a confirmação que o gate exige.” `app/templates/ponto/partials/painel_ausencia.html:322-336`
- x_1, B1 — “O histórico persistente do copiloto pode exibir os fatos administrativos da ausência depois da perda da permissão de leitura.” `app/templates/core/_copiloto.html:141-166`

O bloqueio atual pertence à classe de exposição de dados do B1 anterior, por outro leitor. `app/core/views_quadro.py:43-45`

## 2. PRINCIPIO — bloqueia esta obra?

| Critério de CLAUDE.md:166-171 | Julgamento |
|---|---|
| Dinheiro errado | Não demonstrado. [nao verificado] |
| Competência exportada | Não demonstrado. [nao verificado] |
| Dado misturado em silêncio | Sim. A chave compartilhada mistura conversas de contas diferentes. `app/templates/core/_copiloto.html:141-156` |
| Sem volta | Uma informação já revelada não pode ser recuperada mediante reversão do código. `app/templates/core/_copiloto.html:146-165` |
| Regressão criada pela volta | O armazenamento compartilhado é anterior à obra. A ampliação dos fatos expostos está no diff x_4. `app/templates/core/_copiloto.html:141` |
| Bug provado no caminho da fatia | Há caminho concreto pela porta `/ia/perguntar/`. Reprodução executada da exposição [nao verificado]. `app/core/urls.py:18` |
| Entrega obrigatória | Bateria de selos, junção e prova do caso de origem pendentes de confirmação. [nao verificado] |

**Bloqueia o pouso do diff atual**, inclusive pela cláusula “Duvida bloqueia”. `CLAUDE.md:166-171` [nao verificado]

A cópia examinada contém as frases antigas. Os acréscimos abaixo foram conferidos textualmente em x_4. Identidade da cópia com o commit do laudo [nao verificado]. `app/core/views_ia.py:959-962,1017-1020`

### Quanto aumenta a exposição?

| Porta | Acréscimo |
|---|---|
| Prévia — “Nao da para lancar assim” | Número, período completo, situação, presença de documento e ação recomendada. `app/core/views_ia.py:960-963` |
| Confirmação — “Nao lancou” | Os mesmos fatos, quando a criação recusa por sobreposição. `app/core/views_ia.py:1018-1023` |
| Declaração de falta | Os mesmos fatos, transportados pelo Resolver até a resposta do copiloto. `app/ponto/services/veredito_celula.py:628-634`, `app/ponto/services/declarar_dia.py:243-279`, `app/core/views_ia.py:796-807` |

O formatador acrescentado em x_4 produz estas frases, conforme o caso. `app/ponto/services/ausencia.py:90-107`:

- “Já existe a ausência nº {pk} desta pessoa”, com tipo, período, situação e documento.
- “Peça ao DP para corrigir o agendamento na Gestão de Férias.”
- “Confira a nº {pk} na tela de Ausências. Peça ao DP para corrigir.”
- “Abra a nº {pk} na tela de Ausências: corrija as datas dela, ou rejeite/cancele a que estiver repetida.”
- Na constraint, tipo e data com orientação para conferir na tela de Ausências.

São três caminhos produtores de texto enriquecido para o mesmo armazenamento. Até 40 mensagens são guardadas e até seis são reenviadas no próximo pedido. `app/templates/core/_copiloto.html:141-188`

O acréscimo é factual e qualitativo. A quantidade de registros pessoais efetivamente expostos permanece [nao verificado].

## 3. Destino do defeito do copiloto

**É defeito de ESTRUTURA, candidato a obra própria de cura na origem.** `app/docs/LEIS.md:124`, `CLAUDE.md:10-12`

**(1) Já faz ou é produção?** O escritor persiste texto pessoal em chave comum. A porta de logout existe, porém não elimina esse armazenamento. `app/templates/core/_copiloto.html:141-146,237-242`, `app/core/views.py:82-87`

**(2) Quanto afeta?** A medida fornecida registra, em oito dias:

- 21 de 2.481 pares IP+navegador associados a múltiplas contas (0,85%). `x_2_medida.txt:1-6`
- Sete respostas HTTP 200 do copiloto, quatro contas usuárias e um dos quatro pares associados a múltiplas contas (25%). `x_2_medida.txt:1-6`
- Colaboradores, dias, minutos por competência, trocas efetivas de conta no mesmo navegador e exposições consumadas [nao verificado].

Quatro contas usuárias não equivalem a quatro colaboradores afetados. O limite de dez colaboradores não foi demonstrado e não dispensa os bloqueios vigentes. `CLAUDE.md:251-254,262-267`

**(3) Cabe em saída existente?** Lista ao DP e aviso simples não corrigem o armazenamento compartilhado. A menor cura está no escritor da conversa. `app/templates/core/_copiloto.html:142-147`, `CLAUDE.md:268-270`

**(4) Depende de juiz em obra?** Não identifiquei dependência de juiz de ausência ou de cálculo. A IA-DOMINIO-POR-FERRAMENTA tem escopo de autorização das ferramentas. O defeito aqui está na persistência do histórico. `app/docs/BACKLOG.md:832`, `app/core/ia_acoes.py:24-68`. Cruzamento com outras obras vivas [nao verificado].

**(5) Apetite proposto:** uma fatia, teto de duas voltas, com RED pela porta real e teste adversarial entre contas. `CLAUDE.md:21-24,277-281` [nao verificado]

### Cura na origem

Eliminar a persistência global de texto de `guardar()`. Vincular a conversa à sessão autenticada e ao contexto vigente de permissões, usando a autoridade do servidor. Descartar a chave antiga, inclusive para quem já perdeu acesso à IA. `app/templates/core/_copiloto.html:137-156`, `app/core/views_ia.py:94-98`, `app/colaboradores/mixins.py:322-331`

| Alternativa | Cobertura e lacunas |
|---|---|
| Chave por conta | Separa a restauração normal entre contas. Preserva histórico após expiração, retorno da mesma conta e revogação de permissões. Abas antigas podem continuar enviando texto. `app/templates/core/_copiloto.html:141-188` |
| Apagar no logout | Cobre a saída explícita. Deixa descobertas a expiração, abas antigas e respostas pendentes capazes de escrever novamente. `app/core/views.py:82-87`, `app/templates/core/_copiloto.html:182-190` |
| Histórico vinculado à sessão e autorização | Cobre troca de conta, expiração e mudança de autorização, desde que leitura e envio sejam validados pelo servidor. Exige descartar o legado e barrar abas desatualizadas. `app/core/views_ia.py:74-87,881-887` |

A chave antiga não contém identificação do proprietário. Seu conteúdo deve ser descartado, pois atribuí-lo à conta corrente pode reproduzir a mistura. `app/templates/core/_copiloto.html:141-146`

**Censo:** `guardar()` escreve; `bolha()` e `bolhaAcao()` alimentam o escritor; `restaurar()` e `enviar()` leem; `_fio_do_pedido()` transporta o histórico recebido à mensageria. `app/templates/core/_copiloto.html:142-178,225-228`, `app/core/views_ia.py:74-87,931-933`

Testes existentes que alcançam o componente: [nao verificado]

- Contrato de dataset e rodapés — `app/core/tests/test_contract_copiloto_dataset.py:34,83-88,163-169`
- RBAC e fechamento em JavaScript — `app/core/tests/test_ia_perguntar_rbac.py:175-209`
- Smoke do envio — `app/core/tests/test_smoke_clique_ia_perguntar.py:175-203`
- Casca administrativa — `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-53`
- Navegação e pautas — `app/core/tests/test_selo_volta_ao_contexto.py:370,618`, `app/pautas/tests/test_selo_janela.py:44-69`, `app/pautas/tests/test_selo_p2b_render.py:47-156`

**LEI-AKITA 6:** a cura vem antes da ampliação da exposição. A abertura formal precisa registrar a medida disponível, a limitação da sonda e a reprodução pela porta real. `CLAUDE.md:24-25,169-171,257-267`

LEI-AKITA: origem=app/templates/core/_copiloto.html:142, testemunha=app/colaboradores/mixins.py:322, RED=troca de conta/expiração/revogação/duas abas/chave antiga (proposto), quem-mais-le=restaurar/enviar/_fio_do_pedido, juizes novos=0, padrao=Single Source of Truth. `CLAUDE.md:62-70`, `app/docs/GLOSSARIO.md:11`

## 4. Decisão do laço pelo teto

| Saída | Custo e saldo |
|---|---|
| Pousar como está | Menor trabalho imediato. Amplia o conjunto de fatos expostos pelo histórico compartilhado. Vedado. `CLAUDE.md:166-171` |
| Curar o copiloto dentro desta obra | Resolve a origem, mas excede teto e arquivos autorizados por x_5. `CLAUDE.md:30-31,231-234` |
| Reduzir novamente, retirando o enriquecimento das portas do copiloto | Exige alterar `views_ia.py`, `checar_ausencia.py` e o caminho indireto do Resolver. Excede o recorte literal de x_5 e deixa essas portas com a orientação antiga. `CLAUDE.md:30-31,277-281` |
| Encerrar a tentativa e conservar a saída administrativa existente | Não amplia a exposição. Deixa pendentes a mensagem enriquecida e a cura estrutural do histórico. `CLAUDE.md:268-270,280-283` |

**DECIDIDO PELA LEI CLAUDE.md:231-234,277-283: encerrar a tentativa de redução no teto esgotado, guardar o trabalho e encaminhar a cura do copiloto como entrada própria | contestavel.**

A saída existente é a recusa com orientação ao DP. O pedido original de identificar detalhadamente a ausência permanece pendente. `app/docs/BACKLOG.md:833`, `app/docs/CORTES.md:687`

## 5. Ordem

**Só depois da cura, para o diff enriquecido atual.** A LEI-AKITA 6 dá precedência ao bug no caminho, e o PRINCIPIO impede o pouso com bloqueio aberto. `CLAUDE.md:24-25,166-171` [nao verificado]

Um pouso conjunto seria admissível com as duas entregas devidamente autorizadas e verificadas na árvore final. O contrato atual não comporta essa ampliação. `CLAUDE.md:30-33,277-281` [nao verificado]

## 6. Pergunta de lei nova

**Nenhuma.** O PRINCIPIO responde pelo bloqueio, a LEI-AKITA 1 e 6 pela cura, a ENTRADA-DE-OBRA pelo teto e a PARADA 3 pela decisão. `CLAUDE.md:10-12,24-25,166-171,197-206,257-283`

As lacunas de medição são factuais. Permanecem [nao verificado]. `CLAUDE.md:203-206`

## 27/12 06:23 · sessao a10a5a56db44 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit d7cd284851b12179b5d9808f17dc0c154780d481 | proximo: encaminhar bloqueio pelo teto, bateria de selos e leitura final da junção | onde: app/templates/core/_copiloto.html:141

## 1. Os três lotes

**Verde por comparação textual.** Os diffs fornecidos em x_3 e x_6 mostram a restituição dos três lotes ao comportamento da base. [nao verificado]

| Porta | Comportamento restituído | Onde |
|---|---|---|
| Aprovar | Primeira recusa, mensagem antiga do gate e contadores | `app/ponto/views.py:2370–2421` |
| Rejeitar | Primeira recusa e contadores | `app/ponto/views.py:2425–2456` |
| Cancelar | Primeira recusa e contadores | `app/ponto/views.py:2460–2498` |

Os auxiliares `_resumo_recusas_lote` e `_detalhe_recusa_lote` desapareceram. O import de `mensagem_recusa_admin` conserva quatro consumidores na view. O RED substituto verifica as mensagens e os JSON dos três lotes. `app/ponto/views.py:26,2605,2768,2855,3048` · `app/ponto/tests/test_recusa_diz_o_que_fazer.py:84–103`

A igualdade byte a byte com a base e a identidade Git da cópia estão [nao verificado]. A cópia não contém metadados Git.

## 2. As portas que ficam

| Porta | Origem da ausência citada | Onde |
|---|---|---|
| Criar | `_veta`, escolhida por `linha_que_veta` | `app/ponto/services/ausencia.py:671–677` |
| Criar reabrindo | `_veta_r`, escolhida pela autoridade existente | `app/ponto/services/ausencia.py:616–638` |
| Precedência | A própria linha escolhida pelo juiz | `app/ponto/precedencia.py:550–558` |
| Editar | `_outra`, devolvida por `ausencia_sobrepoe` | `app/ponto/services/ausencia.py:850–857` |
| Prévia | `conflito`, devolvido por `linha_que_veta` | `app/ponto/services/checar_ausencia.py:37–40` |
| Confirmação | A exceção proveniente da criação | `app/core/views_ia.py:1017–1023` |
| Resolver dia | A exceção proveniente da criação | `app/ponto/services/veredito_celula.py:625–633` |

A constraint informa somente tipo e data comprovados pela duplicidade. `app/ponto/services/ausencia.py:90–92,775–786`

### Ações indicadas

- Abrir pelo número da ausência existe na pesquisa e na abertura automática do painel. `app/templates/ponto/ausencias.html:76,220–222` · `app/ponto/views.py:2222–2225`
- Corrigir datas existe para quem possui `editar_ausencias`. `app/ponto/views.py:2105–2106` · `app/templates/ponto/partials/painel_ausencia.html:145–174`
- Rejeitar existe para ausência aberta. Cancelar existe pela seleção individual na lista. `app/templates/ponto/partials/painel_ausencia.html:320,344–350` · `app/templates/ponto/ausencias.html:123–124,148–153`
- Férias encaminham ao DP e à Gestão de Férias. `app/ponto/services/ausencia.py:102–103,214–225`

**F1 — Fila.** Permanece a ressalva das ausências legadas vinculadas a uma raiz. O botão Rejeitar aponta para `raiz.pk`, embora sua disponibilidade seja julgada pelo estado da dependente. A existência atual dessas linhas divergentes em produção está [nao verificado]. `app/ponto/views.py:2897–2909` · `app/templates/ponto/partials/painel_ausencia.html:320,344`

A reabertura explícita e a aprovação individual preservam suas recusas reais anteriores. O serviço de reabertura explícita consulta estado e motivo, e a aprovação consulta estado, documento e período. `app/ponto/services/ausencia.py:1295–1329,1584–1608`

## 3. Quem recusa

**Verde por leitura.** As alterações transportam o registro escolhido como atributo da exceção. Os vetos e seus códigos continuam nas mesmas condições. `app/ponto/services/ausencia.py:72–76,638,677,732,786,857` · `app/ponto/precedencia.py:95–97,550–558`

- A API continua devolvendo HTTP 409 para `sobreposicao`. `app/api/views.py:1818–1836`
- A edição conserva `X-Campo-Erro` e o mapeamento de sobreposição para `data`. `app/ponto/views.py:3033–3050`
- Os três lotes conservam a expressão de `ok`, inclusive o caso preexistente de somente bloqueadas pelo gate. `app/ponto/views.py:2390–2392,2411–2421,2450–2456,2493–2498`
- O Resolver conserva a condição de rollback e a contabilização dos dias recusados. `app/ponto/services/veredito_celula.py:631–634` · `app/ponto/views.py:3636–3677`

Execução da bateria de selos e regressão contra a main atual [nao verificado].

## 4. Sem `ver_ausencias`

**Equivalência na resposta direta das portas.**

| Porta | Frase anterior preservada | Onde |
|---|---|---|
| Criar | Sim | `app/ponto/services/ausencia.py:84–88,674–677` |
| Editar | Sim | `app/ponto/services/ausencia.py:854–857` |
| Reabrir | Sim | `app/ponto/services/ausencia.py:635–638` |
| Aprovar individual | Sim | `app/ponto/views.py:2806–2807,2855` |
| Prévia | Sim | `app/ponto/services/ausencia.py:84–87` |
| Confirmação | Sim | `app/core/views_ia.py:1021–1023` |
| Resolver | Sim | `app/ponto/services/veredito_celula.py:631` |

A sonda x_8 informa 745 contas ativas, 26 com as permissões examinadas e zero dessas sem `ver_ausencias`. A conferência independente e a distribuição das demais permissões estão [nao verificado].

**O consumidor persistente do copiloto permite contornar essa proteção**, conforme o bloqueio da seção seguinte.

## 5. Quem lê o texto

### B1 — Bloqueio por exposição dos fatos no histórico do copiloto

Existe um caminho concreto pelo qual o novo texto administrativo pode ser exibido a quem perdeu a permissão ou entrou com outra conta no mesmo navegador e origem.

1. A prévia ou confirmação devolve número, período, situação e presença de documento. `app/core/views_ia.py:960–963,1021–1023` · `app/ponto/services/ausencia.py:94–107`
2. O navegador recebe `d.resposta` e grava a conversa em `localStorage`, na chave fixa `hxIaFio`, compartilhada entre contas. `app/templates/core/_copiloto.html:141–146,158–166,188`
3. A saída da conta executa logout e redireciona para o login. `app/core/views.py:82–87`
4. A porta de permissões permite retirar `rbac_ver_ausencias` conservando outras ações. O copiloto continua disponível com qualquer ação de leitura mapeada. `app/core/views_quadro.py:22–45` · `app/core/ia_acoes.py:24–48,64–68`
5. Ao carregar novamente o copiloto, `restaurar()` lê o histórico e exibe integralmente as mensagens armazenadas, sem consultar a permissão sobre aquela ausência. `app/templates/core/_copiloto.html:153–166,204–205`

A persistência compartilhada precede a obra. O número, o período completo, o estado e a informação documental acrescentados nesta obra passam agora por esse leitor. A ocorrência efetiva em navegadores de produção está [nao verificado].

O caminho tem produtor, armazenamento, porta de alteração de permissões e leitor concretos.

### Demais consumidores

| Consumidor | Comportamento | Onde |
|---|---|---|
| Criação | Exibe mensagem recebida | `app/templates/ponto/lancar_ausencia.html:7–9` |
| Edição | Lê mensagem, tipo e campo culpado | `app/templates/ponto/ausencias.html:270–280` |
| Lotes | Leem `msg` e `ok` | `app/templates/ponto/ausencias.html:318–322` |
| API | Código de máquina, com fallback antigo por substring | `app/api/views.py:1824–1836` |
| PWA | Consome `str(e)` | `app/ponto/views.py:2721–2723` |
| Push da API | Consome a frase antiga e deduplica pelo código | `app/api/views.py:1919–1928` |
| Log de recusas | Registra o texto enriquecido, contador por porta, data e usuário | `app/core/respostas.py:164–166,199–201` · `app/core/recusa_critica.py:80–84,108–123` |
| Declaração de falta | Transporta a recusa do Resolver | `app/ponto/services/declarar_dia.py:245–248,277–279` |

Outros consumidores externos e scripts de produção [nao verificado].

## 6. Segunda regra

**Verde.** O formatador consulta as autoridades existentes. [nao verificado]

- Sobreposição e absolvição por `ausencias_sobrepostas` e `linha_que_veta`. `app/ponto/turnos.py:2946–2994` · `app/ponto/precedencia.py:170–182`
- Situação aberta por `esta_aberta`. `app/ponto/models.py:716–725`
- Permissões por `tem_acao`. `app/colaboradores/mixins.py:322–331`
- Período aberto e documento por atributos da ausência. `app/ponto/services/ausencia.py:94–100`

**F3 — Fila.** A leitura tardia de `documento_referencia` continua merecendo demonstração após rollback. A criação oferece um savepoint externo ao lançamento, e a confirmação formata antes de marcar seu rollback. O caminho ordinário está coerente por leitura. `app/ponto/services/ausencia.py:534–555,98` · `app/core/views_ia.py:1015–1023`

**F4 — Fila.** O conselho antigo de confirmar aprovação continua presente no gate individual e voltou ao lote pela redução autorizada. A confirmação ainda carece do respectivo campo no formulário. `app/ponto/services/ausencia.py:978–996` · `app/ponto/views.py:2414,2791` · `app/templates/ponto/partials/painel_ausencia.html:322–336`

## 7. Testes [nao verificado]

| Decisão | RED correspondente |
|---|---|
| Criação e rótulo vigente | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46–55` |
| Identificação do verdadeiro veto | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:57–69` |
| Edição e campo culpado | `app/ponto/tests/test_aus_salvar_erro.py:59–72` |
| Reabertura pela criação | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:71–82` |
| Prévia e confirmação | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:105–113` |
| Permissão e API | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:115–162` |
| Período aberto e documento referenciado | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:164–173` |
| Constraint | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:175–181` |
| Resolver | `app/ponto/tests/test_veredito_view.py:61–79` |
| Restituição dos lotes | `app/ponto/tests/test_recusa_diz_o_que_fazer.py:84–103` |

O placar x_5 informa a queda dos defeitos correspondentes e baterias de 162 e 450 testes verdes. A execução independente está [nao verificado]. [nao verificado]

A retirada dos testes dos lotes eliminou verificações específicas dos detalhes introduzidos naquela versão. As verificações de não gravação, preservação do campo culpado, contagem e registro da recusa continuam presentes. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:118–122` · `app/ponto/tests/test_aus_salvar_erro.py:59–72` · `app/ponto/tests/test_aviso_abono_portas_f2.py:447–466`

**F5 — Fila.** Faltam REDs específicos para o conselho de férias e para o leitor com `ver_ausencias` sem `editar_ausencias`. A reabertura explícita está coberta mediante exceção simulada. `app/ponto/services/ausencia.py:102–105` · `app/ponto/tests/test_recusa_diz_o_que_fazer.py:75–80,115–141`

O RED da proteção por permissão verifica a resposta direta. O histórico persistente descoberto no B1 carece de RED próprio. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:115–141` · `app/templates/core/_copiloto.html:141–166`

## 8. O bloqueio é da mesma classe do B3 anterior?

**Não.**

Trecho do laudo anterior, x_7:

> A mensagem manda abrir a ausência para confirmar, mas o formulário disponível não envia a confirmação que o gate exige.

Trecho deste laudo:

> O histórico persistente do copiloto pode exibir os fatos administrativos da ausência depois da perda da permissão de leitura.

`app/templates/core/_copiloto.html:141–166,204–205` · `app/core/views_quadro.py:43–45`

O bloqueio atual é da classe de exposição de dados, correspondente ao B1 anterior, por outro leitor.

## Próximo

Encaminhar o bloqueio conforme o teto já esgotado. A bateria de selos e a leitura final da junção com CENTRAL-DE-ACAO-GAVETA permanecem pendentes [nao verificado].

Fila de quatro itens: F1, F3, F4 e F5.

## 27/12 06:20 · sessao af9db1051246 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutante e suite | onde: app/core/tests/test_smoke_drawer_resposta_atrasada.py:115

**S-1.** Import e montagem migrados para `sonda_resolver(GESTOS, dados)`. O import de `json` continua necessário na linha 140. (`app/core/tests/test_smoke_drawer_resposta_atrasada.py:14,115,140`)

**S-2.** Censo estático da cópia inteira concluído, sem outro import da SONDA crua da Resolver ou marcador de sonda sem substituição. Sítios conferidos abaixo.

**S-3.** Gestos, cascas e asserções preservados. (`app/core/tests/test_smoke_drawer_resposta_atrasada.py:17,126-141,145-164`)

### Censo

- `app/core/tests/test_smoke_resolver_portas.py:85-88,99,178` — três marcadores substituídos pela função comum.
- `app/core/tests/test_smoke_drawer_resposta_atrasada.py:14,115` — leitor migrado.
- `app/ponto/tests/test_o10d_troca_no_navegador.py:18,229-230` — importa a folga e substitui ambos os marcadores da sua própria sonda.
- `app/core/tests/test_smoke_resolver.py:111-112,337-338`
- `app/core/tests/test_smoke_painel_campo.py:96-97`
- `app/core/tests/test_smoke_supervisao_campo.py:347-349`
- `app/core/tests/test_smoke_gaveta_do_posto.py:202-204`
- `app/core/tests/test_largura_cheia_campo_resolver.py:55-56`
- `app/folha/tests/test_smoke_gestao_folha.py:158-159`
- `app/chamados/tests/test_atalho_he_na_central.py:620-622`

Os sete últimos sítios substituem todos os marcadores das respectivas sondas antes do envio.

### RED e mutante

O anexo `x_1_a_queda.txt` registra `ReferenceError: __PRAZO_ETAPA_MS__ is not defined` nas duas cascas. A asserção que captura essa falha permanece na linha 140.

**Antes** (`app/core/tests/test_smoke_drawer_resposta_atrasada.py:14,115`)

```python
from core.tests.test_smoke_resolver_portas import SONDA
```

```python
        sonda = SONDA.replace('__DADOS__', json.dumps(dados)).replace('__GESTOS__', GESTOS)
```

**Depois** (mesmas linhas)

```python
from core.tests.test_smoke_resolver_portas import sonda_resolver
```

```python
        sonda = sonda_resolver(GESTOS, dados)
```

Mutante a plantar pelo Code: restaurar literalmente os dois trechos anteriores, reproduzindo o marcador de prazo sem substituição.

**Diff** — 2 inserções, 2 remoções, 1 arquivo. Dentro do teto de 8 linhas.

**[nao verificado]** Execução do RED, morte do mutante e suite após a cura. A execução cabe ao Code. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_smoke_drawer_resposta_atrasada.py:115, testemunha=app/core/tests/test_smoke_resolver_portas.py:85-88, RED=app/core/tests/test_smoke_drawer_resposta_atrasada.py:140, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth

## 27/12 06:16 · sessao 737cf2fda26b · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suite | onde: app/folha/tests/test_smoke_gestao_folha.py:722

- H-1. Importada `confere_erros_console` e declarado o par literal ordenado `htmx:afterRequest`, `htmx:sendAbort`, com casca e largura no resumo. (app/folha/tests/test_smoke_gestao_folha.py:15,722-723)
- H-2. Preservadas as outras seis cobranças de console vazio do arquivo. (app/folha/tests/test_smoke_gestao_folha.py:632,647,666,753,798,1149)
- H-3. O modo `replace` dispara `htmx:abort`, que chama `xhr.abort()`. O `onabort` emite exclusivamente o par esperado, nessa ordem. `onerror` emite `sendError`, `ontimeout` emite `timeout` e o sucesso usa `ce` sem declarar erro. Cada ocorrência entra no console, portanto dois cancelamentos produziriam quatro registros e falhariam na igualdade de quantidade. (app/core/tests/vendor/htmx-1.9.10.min.js:1; app/core/tests/smoke_feriado_chromium.js:185-187; app/core/tests/test_smoke_chromium.py:184-192)

**RED de origem:** quatro quedas informadas no anexo x_1_a_queda.txt:4-14.

**Mutante a plantar** — app/templates/folha/gestao.html:7.

Antes:

```html
<div class="hx-view-full" id="tela-folha" hx-history="false" hx-sync="this:replace" hx-indicator="#gestao-carregando">
```

Depois:

```html
<div class="hx-view-full" id="tela-folha" hx-history="false" hx-indicator="#gestao-carregando">
```

O R15 deve derrubar o mutante pela perda da garantia de que vence o último motivo ou pela ausência do par obrigatório. (app/folha/tests/test_smoke_gestao_folha.py:536-549,722-723)

**Diff:** 1 arquivo, +3/-2, total de 5 linhas alteradas.

**Pendente:** execução do teste corrigido, mutante e suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/tests/test_smoke_gestao_folha.py:722, testemunha=app/core/tests/test_smoke_chromium.py:184, RED=test_R15_recolher_abrir_e_voltar_nas_duas_cascas, quem-mais-le=app/core/tests/test_smoke_resolver_portas.py:189 e app/core/tests/test_smoke_supervisao_campo.py:353, juizes novos=0, padrao=Single Source of Truth.

## 27/12 06:14 · sessao a62540a6ff8b · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: achado | proximo: fatia curta no painel de ausência | onde: app/templates/ponto/partials/painel_ausencia.html:323

### 1. O que acontece hoje

| Tela | Comportamento |
|---|---|
| Painel | Envia Aprovar sem `confirmar_desconto`. A porta recusa, redireciona e mostra a mensagem de erro. `app/templates/ponto/partials/painel_ausencia.html:320-337`; `app/ponto/views.py:2790-2806,2852-2857` |
| Lista | Abre o mesmo painel e herda o defeito. `app/templates/ponto/ausencias.html:223-246` |
| Lote | Envia somente os IDs. A porta força `confirmado=False`, pula os bloqueados e pode mostrar mensagem verde mesmo com bloqueios. `app/templates/ponto/ausencias.html:317-338`; `app/ponto/views.py:2387-2419` |
| Calendário da pessoa | O chip da ausência leva ao painel pela lista. `app/templates/colaboradores/partials/_calendario_grade.html:110`; `app/templates/ponto/ausencias.html:218-235` |
| Gaveta da Resolver | Mostra o motivo e **Aprovar assim mesmo**, enviando `confirmar_desconto=1`. A recusa aparece na própria gaveta. `app/chamados/services/resolver_caso.py:177-187`; `app/templates/chamados/partials/_js_resolver.html:351-360` |
| Fio do chamado | A decisão fica no registro de ausência, acessível pelo detalhe do chamado. `app/templates/chamados/detalhe_local.html:202-220`; `app/chamados/views.py:1630-1654` |
| Ficha | Exibe resumo das ausências recentes. `app/templates/colaboradores/detalhe.html:63-82` |

**O botão Corrigir citado na recusa inexiste no painel.** Existem Editar/Salvar alterações, Anexar/Substituir e Rejeitar. Em `somente_decisao=1`, a edição fica indisponível. `app/templates/ponto/partials/painel_ausencia.html:90-102,147-172,344-351`; `app/ponto/views.py:2105`.

A confirmação pela Resolver já existe, mas seu acesso exige `ver_saude_sistema`. `app/chamados/views_resolver.py:38-42`; `app/docs/BACKLOG.md:3052`.

### 2. A regra escrita

- **HX-GATE-ANEXO-DESCONTA, 18/08:** “Anexo + tipo que desconta so passa com confirmacao explicita do humano”. `app/ponto/services/ausencia.py:925-948`.
- **HX-APROVA-EXIGE-DOC, 20/08:** “a APROVACAO sem lastro e que exige confirmacao explicita”. `app/ponto/services/ausencia.py:949-960`.
- **A4:** em `aguardando_documento`, a aprovação fica impedida deliberadamente. No D+7 sem documento, o caso passa ao DP para decidir. `app/ponto/models.py:737-746`; `app/ponto/services/ausencia.py:1376-1387`.
- **Corte de 28/10:** exige “O QUE FAZER, como acoes da propria tela”. `app/docs/CORTES.md:687`.
- **Corte da Resolver:** prevê expressamente aprovação “com a confirmacao de desconto e o periodo parcial que elas pedem”. `app/docs/CORTES.md:2066`.

**A regra manda permitir a confirmação quando o caso aguarda decisão do DP.** Os testes escritos contemplam as duas confirmações. `app/ponto/tests/test_exige_doc_colab.py:21-39`; `app/ponto/tests/test_gate_anexo_desconta.py:32-38`.

### 3. Quanto afeta — x₂

- **92/228 raízes abertas (40,4%)**, envolvendo 58 colaboradores, encontram a recusa do gate. Das 92, **84 aguardam decisão** (80 sem documento e 4 faltas com anexo) e 8 aguardam documento. `x_2_medida_em_producao.txt:3-14` (anexo fornecido).
- Das 84, 65 aparecem com mês entre julho e novembro e 19 em dezembro. Tempo efetivo na fila, tentativas frustradas e quantidade de pessoas distintas nesses 84 casos [nao verificado].
- Das 2.170 aprovadas desde 16/09, nenhuma pediria confirmação hoje. A trilha fornecida de confirmações está vazia. `x_2_medida_em_producao.txt:15-17` (anexo fornecido).

**Falta medir:** tentativas reais por `linhas_do_arquivo` e `ler_linha`, filtrando `aprovar_ausencia`, motivo e `aid`, e deduplicando raízes. Idade da espera pela última transição A4. O lote não registra esses bloqueios pela mesma trilha. `app/core/recusa_critica.py:89-123`; `app/ponto/services/ausencia.py:1204-1207`; `app/ponto/views.py:2388-2391,2413-2419`.

### 4. Menor conserto na origem

O painel deve consultar o **mesmo `gate_aprovacao_ausencia`**, mostrar sua mensagem e oferecer o mesmo gesto explícito **Aprovar assim mesmo** da Resolver. O escritor já recebe a confirmação. `app/chamados/services/resolver_caso.py:177-187`; `app/ponto/views.py:2790-2806`.

Um aviso sozinho deixaria o DP sem confirmação. Um link exclusivo para a Resolver dependeria de permissões e da futura abertura da tela. `app/docs/BACKLOG.md:3052-3054`.

### 5. Dependências

- **RECUSA-DO-ADMIN:** coordenar a alteração de `app/ponto/views.py` com a obra viva, pelo arquivo compartilhado. A fatia atua no leitor do painel. `app/ponto/views.py:2084-2122`; `app/docs/BACKLOG.md:833`.
- **CENTRAL-DE-ACAO-LISTA, GAVETA-CARREGA e GESTAO-DE-CAMPO:** nenhuma dependência funcional se a cura ficar no painel de ponto e consumir o gate existente. `app/docs/BACKLOG.md:3053,3063,3066`; `app/ponto/services/ausencia.py:943`.

### 6. Pedido de construção proposto

**TETO: 1 lote, 2 voltas.**

- **ARQUIVOS** — `app/ponto/views.py:2084`, `app/templates/ponto/partials/painel_ausencia.html:320`, testes de aprovação em `app/ponto/tests/test_exige_doc_colab.py:21` e `app/ponto/tests/test_gate_anexo_desconta.py:32`.
- **D1.** Leitor do painel consulta o gate da raiz, exibe motivo e oferece confirmação explícita quando exigida. RED para atestado sem documento e falta com anexo. Defeito a plantar — omitir `confirmar_desconto`. `app/ponto/services/ausencia.py:943-960`.
- **D2.** Preservar permissão, estado, período parcial e aprovação dos irmãos. Escritores existentes `aprovar_ausencia` e `decidir`. RED de clique real aprovando o caso, recusa sem confirmação e recusa em `aguardando_documento`. Defeito a plantar — confirmar automaticamente qualquer aprovação. `app/ponto/views.py:2786-2831`; `app/ponto/services/ausencia.py:1260-1288`.
- **PROIBIDO** — segundo gate, confirmação coletiva, novo escritor, mudança de regra ou permissão e migration. `app/docs/LEIS.md:59-60`; `app/ponto/views.py:2388-2391`.
- **PRONTO** — os dois casos de origem terminam pelo painel no navegador, com confirmação e trilha pela porta real. `app/ponto/views.py:2804-2831`.

### 7. Pergunta de lei

**Nenhuma.** L-001, L-002, L-120, L4 da UI, HX-GATE-ANEXO-DESCONTA, HX-APROVA-EXIGE-DOC e o corte de 28/10 respondem ao caso. `app/docs/LEIS.md:59-60,143`; `app/docs/LEIS-UI.md:39-47`; `app/ponto/services/ausencia.py:943-960`; `app/docs/CORTES.md:687`.

## 27/12 06:13 · sessao 9a5ce07b3a63 · - · - · origem=Ronald (tmux)

- **Painel** — Aprovação visível apenas em `aguardando_decisao`. POST para a raiz, sem `confirmar_desconto`. Recusa volta à lista, com toast vermelho por 10 segundos. Existe **Editar / Salvar alterações**, Anexar/Substituir e Rejeitar, sem botão literal Corrigir. `app/ponto/models.py:737`, `app/templates/ponto/partials/painel_ausencia.html:90,147,172,320-351`, `app/ponto/views.py:2790,2804,2855`, `app/core/respostas.py:160-191`, `app/templates/core/_dialogo.html:26-55`.
- **Lista** — Abre o mesmo painel, e o badge `ANEXO!` recomenda conferir e corrigir. `app/templates/ponto/ausencias.html:149,161,223-246`.
- **Lote** — Confirma genericamente quantidade, envia somente IDs. Gate fixado em `False`, pula os bloqueados, e mensagem indevidamente atribui todo bloqueio a anexo com tipo descontado. Pode exibir toast de sucesso mesmo com bloqueios, pois `ok` desconsidera `bloq`. `app/templates/ponto/ausencias.html:317-338`, `app/ponto/views.py:2387-2394,2410-2419`.
- **Calendário da pessoa** — Inclui pendentes e abre a lista com `?registro=id`, que abre o mesmo painel. Resolver dia é outra ação. `app/colaboradores/services/calendario.py:714-720,883-893`, `app/templates/colaboradores/partials/_calendario_grade.html:110,152-159`, `app/ponto/views.py:2221-2223`, `app/templates/ponto/partials/_veredito_dia.html:37-60`.
- **Ficha do perfil** — Lista apenas data e tipo das ausências recentes. `app/templates/colaboradores/detalhe.html:63-82`.
- **Regra expressa de origem** — “a validacao NAO acontece dentro do chamado -- ela mora em /ponto/ausencias/, um lugar so.” `app/chamados/views.py:1630-1654`. O caminho do chamado redireciona ao painel defeituoso, corroborando corrigir o painel.
- **Medir tentativas** — `core/recusa_critica.py:70-84,88-123` registra e lê porta, objeto e motivo. Usar `ler_linha` para distinguir o motivo e deduplicar ausências, `contar` para totais por dia/porta. O lote pula o envelope de recusa. `app/ponto/views.py:2387-2394,2410-2419`. Tentativas efetivas em produção [nao verificado].

## 27/12 06:13 · sessao 3114ac408ecb · - · - · origem=Ronald (tmux)

- **x₂:** 92 de 228 raízes abertas recusariam hoje, em 58 colaboradores. Dessas, 84 aguardam decisão, 80 sem documento e 4 faltas com anexo. Outras 8 aguardam documento. São 65 casos de julho a novembro e 19 de dezembro. Fonte: x₂ fornecido, `app/ponto/services/ausencia.py:943-961`.
- O estado `aguardando_decisao` atribui o caso ao DP. A expiração do prazo também pode produzir esse estado sem documento. O mês do fato não demonstra a idade da espera nem tentativa frustrada. `app/ponto/services/ausencia.py:1355-1388`, `:1440-1449`, `app/ponto/models.py:755-756`, `:828-829`.
- Medir a entrada em espera pelas transições A4 em `LogAuditoria`, cruzando raízes e respectivos registros. `app/ponto/services/ausencia.py:1204-1207`, `app/core/models.py:285-316`.
- Medir tentativas frustradas pelo leitor existente `linhas_do_arquivo` e `ler_linha`, filtrando `aprovar_ausencia`, motivo do gate e `aid`, com contagem de tentativas e raízes distintas. `app/core/recusa_critica.py:58-123`, `app/core/respostas.py:163-166`, `app/ponto/views.py:2852-2855`, `app/ponto/urls.py:72`. O lote devolve JSON sem registrar individualmente os bloqueios desse gate. `app/ponto/views.py:2388-2391`, `:2413-2420`.
- A sonda registra zero aprovações desde 16/09 que hoje pediriam confirmação e nenhuma confirmação explícita na trilha fornecida. A trilha de confirmação é gravada com sucesso pela aprovação individual. `app/ponto/views.py:2828-2831`. Tentativas históricas, alterações posteriores dos casos e abrangência temporal dos logs [nao verificado].
- O corte já manda oferecer ações na própria tela e reaproveitar os juízes existentes. `app/docs/CORTES.md:687`. Alterar a apresentação do ponto permite preservar as obras em chamados, gaveta e gestão de campo. Qualquer mudança em `app/ponto/views.py` deve ser coordenada com RECUSA-DO-ADMIN. `app/docs/BACKLOG.md:833`, `:3053`, `:3063`, `:3066`. O conteúdo das cópias em voo [nao verificado].

## 27/12 06:12 · sessao 223969350251 · - · - · origem=Ronald (tmux)

As regras escritas resolvem o caso sem pergunta de lei.

- **HX-GATE-ANEXO-DESCONTA (18/08)** exige confirmação explícita do humano quando um documento acompanha tipo que desconta. Corrigir permite reclassificar. O gate consulta o efeito vigente do cadastro, conforme O137 (03/10). `app/ponto/services/ausencia.py:925-948`.
- **HX-APROVA-EXIGE-DOC (20/08)** determina que “a APROVACAO sem lastro e que exige confirmacao explicita”, para ausência do próprio colaborador cujo tipo exige documento. `app/ponto/services/ausencia.py:949-960`.
- Ambas as confirmações são previstas nos testes existentes. `app/ponto/tests/test_exige_doc_colab.py:21-39`; `app/ponto/tests/test_gate_anexo_desconta.py:32-38`.
- A espera deliberada ocorre em `aguardando_documento`. A aprovação aparece apenas em `aguardando_decisao`. `app/ponto/models.py:737-746`. Vencido o prazo documental, o caso passa à decisão humana, para declarar falta ou abonar. `app/ponto/services/ausencia.py:1376-1387,1440-1447`.
- O corte de 14/11 manda receber a ausência sem comprovante em `aguardando_documento`. `app/docs/CORTES.md:724`; `app/docs/BACKLOG.md:776`.
- O corte de 28/10 exige indicar “O QUE FAZER, como acoes da propria tela”, estendendo a forma às demais recusas, sem novo predicado. `app/docs/CORTES.md:687`. O BACKLOG registra saída simples em 23/12. `app/docs/BACKLOG.md:833`.
- O corte da Resolver de 25/12 prevê expressamente aprovação “com a confirmacao de desconto e o periodo parcial que elas pedem”. `app/docs/CORTES.md:2066`. A etapa mantém os demais caminhos existentes. `app/docs/LEIS.md:750`.
- L4 da UI determina “Sem acao, sem botao” e exige que o clique tenha efeito. `app/docs/LEIS-UI.md:39-47`. L-001 exige cura na origem, L-002 exige autoridade única e L-120 proíbe travas sem saída por defeito do sistema. `app/docs/LEIS.md:59-60,143`.

Reaproveitar a decisão do gate e a confirmação explícita na tela de origem satisfaz essas regras. Um link exclusivo para a Resolver depende de `ver_saude_sistema` e da decisão futura sobre sua abertura aos demais perfis. `app/docs/BACKLOG.md:3052-3054`.

## 27/12 06:06 · sessao 8b78b9942c49 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/services/resolver.py:182

**Decisões**

- F-1. Aplicada a face `q_respondida_com_texto()`, mantendo os dois vínculos e a decisão pela leitura composta. `resolver.py:182-185`. [nao verificado]
- F-2. A consulta dos dias da gaveta permanece integral, pois precisa das perguntas pendentes. `resolver.py:247-252`.
- F-3. Preservados os três campos da resposta, a escolha da mais recente e a âncora. `resolver.py:186-201`.

**RED e defeitos a plantar**

`test_resolver_lista_autoridades.py:39` contém os quatro estados pedidos.

1. **Retirar a face** (`resolver.py:182`).

   Antes
   ```python
   q_respondida_com_texto() & (Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids))
   ```
   Depois
   ```python
   Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids)
   ```
   RED esperado: quatro perguntas chegam à composta, contra uma esperada na linha 54.

2. **Filtrar somente pelo instante** (`resolver.py:182`).

   Antes `q_respondida_com_texto()`

   Depois `Q(respondida_em__isnull=False)`

   RED esperado: a pergunta com espaços também chega à composta, na linha 54 do teste. [nao verificado]

3. **Ler a coluna crua** (`resolver.py:183`).

   Antes `vigente = DecisaoPergunta.composta(p, agora=agora)`

   Depois `vigente = p`

   RED esperado: ausência de chamada à composta na linha 54 e resposta indevida antes do instante da resposta na linha 59.

4. **Filtrar os dias da gaveta** (`resolver.py:247`).

   Antes
   ```python
   Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids)
   ```
   Depois
   ```python
   q_respondida_com_texto() & (Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids))
   ```
   RED esperado no teste existente `GavetaTest.test_o_caso_de_varios_dias_lista_os_outros`, em `app/chamados/tests/test_resolver.py:548`, pela perda de `VESPERA`.

**Diff:** 25 inserções, 3 remoções, total de 28 linhas nos dois arquivos autorizados. Sintaxe AST e `git diff --check` conferidos.

**Pendente de certificação:** RED na base, execução dos quatro mutantes, suíte e desempenho após a cura [nao verificado]. [nao verificado]

LEI-AKITA: origem=resolver.py:182, testemunha=juizes.py:1769 e :1801; models.py:5157, RED=test_resolver_lista_autoridades.py:39, quem-mais-le=views_resolver.py:268 e resolver.py:253, juizes novos=0, padrao=CQRS com projecoes reconstruiveis.

## 27/12 06:03 · sessao 76d0d861abd8 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar base e RED nas duas cascas | onde: app/core/tests/test_smoke_supervisao_campo.py:979

- T-1. Cobra destino padrão vazio, escolha de Bruno e sua preservação após a primeira releitura (`:993-1009`, `:1080`).
- T-2. Cobra Bruno antes da última releitura e destino vazio após sua saída (`:1049-1052`, `:1075-1081`).
- T-3. Todas as expectativas anteriores foram preservadas (`:1079-1087`).

**Mutante** em `app/templates/core/partials/_supervisores_script.html:254-256`.

Antes:
```js
    const seletorDestino = um('[data-destino]');
    if (Array.from(seletorDestino.options).some(opcao => opcao.value === destino)) seletorDestino.value = destino;
    const buscaEmCurso = manterCriacao && buscaPessoas.trim();
```

Depois:
```js
    const seletorDestino = um('[data-destino]');
    const buscaEmCurso = manterCriacao && buscaPessoas.trim();
```

RED esperado em `destino_relido`, nas duas cascas (`:1009`, `:1080`) [nao verificado].

Diff: **9 inserções, 0 exclusões, 1 arquivo**. `git diff --check` limpo.

Base, suíte e mutante pendentes de certificação [nao verificado]. [nao verificado]

LEI-AKITA: origem=_supervisores_script.html:255, testemunha=test_smoke_supervisao_campo.py:1009, RED=test_releitura_da_gaveta_preserva_estado_rolagens_e_foco, quem-mais-le=_supervisores_script.html:118, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:50 · sessao b370bdfa3ce7 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/views.py:2370

- **R-1:** três lotes restaurados byte a byte, conferidos contra o blob `e0f4c8cb3`. Auxiliares removidas. `app/ponto/views.py:2370–2498`
- **R-2:** o diff contra o blob anterior à obra contém somente o import e as quatro chamadas administrativas ao formatador. `app/ponto/views.py:26,2605,2768,2855,3048`
- **R-3:** removidos quatro testes exclusivos do texto dos lotes. Mantidos os três arquivos de testes antigos. [nao verificado]
- **R-4:** acrescentado teste dos três lotes, com comparação literal da mensagem, HTTP e todos os contadores. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:84–103`

### R-3 — Testes [nao verificado]

| Teste | Decisão | [nao verificado]
|---|---|
| R5, B3, B2 e `test_RED_outros_lotes_tambem_identificam_as_recusas_de_ferias` | Removidos, conforme BASE `app/ponto/tests/test_recusa_diz_o_que_fazer.py:78–169`. |
| `test_RED_lote_com_recusa_so_conta_a_recusa_real` | Mantido. Testa o Resolver dia. `app/ponto/tests/test_aviso_abono_portas_f2.py:447` |
| `test_01_sobreposicao_diz_qual_e_aponta_a_data` | Mantido. Testa edição. `app/ponto/tests/test_aus_salvar_erro.py:45` |
| `test_RED_R2_sobreposicao_diz_o_periodo_inteiro_e_mantem_o_campo` | Mantido. Testa os fatos da sobreposição. `app/ponto/tests/test_aus_salvar_erro.py:59` |
| `test_MUTANTE_ausencia_invalida_nao_deixa_afastado` | Mantido. Testa criação. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:107` |

O teste existente de reabertura foi complementado com a recusa injetada na porta explícita, preservando o caso real de relançamento. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:71–82`

### RED e defeitos a plantar

**M1 — Reintroduzir o conselho do lote**, `app/ponto/views.py:2415`.

```diff
- _msg += f' {bloq} bloqueada(s): anexo com tipo que desconta - aprovar uma a uma (Corrigir ou confirmar).'
+ _msg += f' {bloq} bloqueada(s): anexo com tipo que desconta - aprovar uma a uma (Corrigir ou confirmar). Abra a ausência para confirmar.'
```

RED esperado pela igualdade literal em `app/ponto/tests/test_recusa_diz_o_que_fazer.py:102`.

**M2 — Criação**, `app/ponto/views.py:2605`.

```diff
- msg=mensagem_recusa_admin(e, request.user)
+ msg=str(e)
```

RED esperado em `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46–55`.

**M3 — Edição**, `app/ponto/views.py:3048`.

```diff
- msg=f'Nao salvou: {mensagem_recusa_admin(e, request.user)}'
+ msg=f'Nao salvou: {e}'
```

RED esperado em `app/ponto/tests/test_aus_salvar_erro.py:59–72`.

**M4 — Reabertura**, `app/ponto/views.py:2768`.

```diff
- msg=mensagem_recusa_admin(e, request.user)
+ msg=str(e)
```

RED esperado em `app/ponto/tests/test_recusa_diz_o_que_fazer.py:77–80`, pelo tratamento da exceção injetada.

### Diff e conferência

- Frente à BASE: **2 arquivos, 33 inserções, 119 remoções**.
- `views.py` frente ao blob anterior à obra: **5 inserções, 4 remoções**.
- AST dos dois arquivos e `git diff --check` conferidos.
- Motivo do RED na BASE, execução dos mutantes, suite e situação em produção: [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/views.py:2370, testemunha=app/ponto/services/ausencia.py:79, RED=app/ponto/tests/test_recusa_diz_o_que_fazer.py:84, quem-mais-le=app/templates/ponto/ausencias.html:318, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:49 · sessao 5267b67eef2e · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, suite e mutantes; Opus final e APROVA-DIFF | onde: bin/rc_sem_colher.py:894

**Construção F-1 a F-6 entregue.** [Relatório r.md](/tmp/tmp.GdovLA4SHA/r.md)

- Código: **116 linhas**, teto 180.
- Testes: **168 linhas**, teto 170. [nao verificado]
- Os 17 defeitos a plantar estão descritos no relatório, com trechos literais antes e depois.
- Conferências estáticas concluídas. Vereditos da suíte, REDs e mutantes [nao verificado]. [nao verificado]

Certificação pendente pelo Code e Opus final, conforme `CLAUDE.md:348-354`.

LEI-AKITA: padrao=Single Source of Truth.

_7395 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
