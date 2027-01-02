# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 04:54** · publicado em **02/01/2027 04:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 04:54 · sessao 0aaa690ef8e6 · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: resolver o começo da conta na virada da meia-noite | onde: app/ponto/livro_marcacao.py:66

**1. Decisões do pedido**

V-1, V-3, V-4 e V-5 foram cumpridas. V-2 tem uma falha na garantia de que a primeira chave representa o primeiro toque cronologicamente. Não há alteração nos gravadores no diff fornecido. `app/chamados/management/commands/vigiar_fio_morto.py:218`, `:304`, `:319`, `app/ponto/livro_marcacao.py:66`, `:76`, `app/ponto/tests/test_livro_da_marcacao.py:329`.

**2. BLOQUEIO — um dia inteiro pode ficar sem conferência**

O gravador captura `chegada` antes de construir a linha e entrar na transação de inserção. Duas requisições concorrentes podem ganhar chaves em ordem diferente da chegada. `app/ponto/livro_marcacao.py:24`, `:32`, `:38`.

Contraexemplo por leitura:

- A chega às 23h59 do dia 1 e demora a inserir.
- B chega às 00h01 do dia 2 e recebe a primeira chave.
- A recebe a segunda chave.
- O começo calculado será dia 3, embora exista toque recebido no dia 1.
- Uma batida sem toque no dia 2 será excluída da conta.

A inversão pode produzir falso zero quando atravessa a meia-noite. Dentro do mesmo dia, ela não altera o começo. Pelo critério cronológico de chegada, escolher a primeira chave só pode manter ou adiar esse começo. `app/ponto/livro_marcacao.py:59`, `:66-76`.

O próprio teste cria chegadas fora da ordem das chaves e confirma a escolha pela chave. Falta resolver a divergência entre essa escolha expressa em V-4 e a garantia cronológica de V-2. `app/ponto/tests/test_livro_da_marcacao.py:295-308`.

Ocorrência em produção [nao verificado].

**3. Livro vazio na primeira manhã**

Se ontem houve cinco batidas com canal, por exemplo, o vigia imprime `VFM|BATIDA_SEM_TOQUE=5 (esperado 0); nao alarma`. Isso inclui eventuais batidas anteriores à subida. `app/ponto/livro_marcacao.py:66-76`, `app/chamados/management/commands/vigiar_fio_morto.py:220`.

O ESTADO publica:

> **FORA DO ESPERADO** (carimbo inteiro): `batida_sem_toque` mediu 5 e o carimbo espera 0

O caminho é `bin/fio_estado.py:125`, `:192` → `bin/gerar_estado.py:242`, `:382` → `bin/relato.sh:53`.

É o comportamento deliberado de V-3. O valor efetivo da primeira manhã está [nao verificado].

**4. Alarme e falha da consulta**

Nenhum alarme de negócio novo. O placar também continua comparando somente suas duas chaves específicas. `app/chamados/management/commands/vigiar_fio_morto.py:88-89`, `:225-226`, `app/core/management/commands/pipeline_placar.py:148-149`.

Se a consulta levantar exceção, o vigia abortará antes do carimbo. O elo seguinte poderá ficar esperando o arquivo de fim e atingir seu prazo. Esse tratamento de falha já existia nas demais contas, inclusive na D4, imediatamente anterior à nova. `app/chamados/management/commands/vigiar_fio_morto.py:198-222`, `:293`, `bin/cron_run.sh:20-33`, `app/config/crons.py:1921`, `bin/encadeado.sh:92-97`.

**5. FILA 1 — custo crescente**

Em 365 dias, serão **401.500 toques**.

- A primeira chegada é buscada pela chave primária, com uma linha de resultado. `app/ponto/livro_marcacao.py:66`, `app/ponto/migrations/0084_livro_da_marcacao.py:17`.
- A contagem inteira executa cinco consultas. As duas que selecionam toques do dia podem percorrer a tabela inteira, totalizando até 803 mil linhas examinadas nessas duas passagens, pois o índice disponível começa por `colaborador_id`. `app/ponto/livro_marcacao.py:66`, `:77-98`, `app/ponto/models.py:137`.
- Plano efetivo, duração e impacto no prazo do vigia [nao verificado].

**6. Enxugamento dos testes** [nao verificado]

| Teste retirado | Conferência preservada | [nao verificado]
|---|---|
| Férias nas duas APIs | `app/ponto/tests/test_livro_da_marcacao.py:95-114` |
| Desligado e situação inválida | `app/ponto/tests/test_livro_da_marcacao.py:99-116` |
| Tipo inválido | `app/ponto/tests/test_livro_da_marcacao.py:101-118` |
| Corpo malfeito, ativo e férias | `app/ponto/tests/test_livro_da_marcacao.py:102-118` |
| Contagem normal, tipo trocado, canal nulo e vazio | `app/ponto/tests/test_livro_da_marcacao.py:339-348` |

As retiradas de `_modelo()` também preservam sua conferência pelo caminho de `_toques()`. `app/ponto/tests/test_livro_da_marcacao.py:62-70`, `:250`, `:289`.

A retirada da simulação da migration está correta. A BASE consultava `applied`, independentemente da existência de toques. Com migration registrada, o subcaso de livro vazio exige `comeco=None` e falha. Sem migration registrada, o subcaso seguinte exige um começo definido e falha. O RED permanece por construção. `app/ponto/tests/test_livro_da_marcacao.py:90`, `:329-338`. Execução efetiva na BASE após a retirada [nao verificado].

**FILA 2.** A prova x_5 registra a morte do mutante que escolhe o último toque, enquanto x_4 propunha ordenar por `chegada`. O teste distingue também essa segunda troca, mas sua execução específica está [nao verificado]. Os mutantes de alarme e importação no topo produziram erros, sem a demonstração da asserção específica que os derrubou. `app/ponto/tests/test_livro_da_marcacao.py:295-308`, `app/core/tests/test_fio_mudo_placar.py:165-175`.

**7. Dados pessoais**

Nas saídas novas, somente datas, totais e motivos agregados. Nenhum nome, CPF ou identificador de colaborador. `app/ponto/livro_marcacao.py:89-98`, `app/chamados/management/commands/vigiar_fio_morto.py:220-222`, `:319`.

O carimbo anterior já contém identificadores de colaboradores e datas no bloco `alcance`. Isso precede a peça. `app/chamados/services/vigia_fio.py:635`, `app/chamados/management/commands/vigiar_fio_morto.py:322`.

**8. FILA 3 — mensagem do commit** [nao verificado]

A frase «as contas vão para o estado da casa» é imprecisa. A segunda conta fica no stdout e no bloco informativo do carimbo. O ESTADO publica somente a primeira quando diverge de zero. `app/chamados/management/commands/vigiar_fio_morto.py:221`, `:319`, `bin/fio_estado.py:125`, `:192`.

O aviso de sete dias previsto no aval permanece uma obrigação posterior à subida [nao verificado].

**9. Tetos**

A contagem da sessão é compatível com o diff fornecido.

| Categoria | Conta | Total |
|---|---:|---:|
| Produto | 199 − 2 + 8 | **205/240** |
| Teste | 370 − 20 + 19 | **369/370** | [nao verificado]

Fontes das mudanças: `app/ponto/livro_marcacao.py:66`, `app/chamados/management/commands/vigiar_fio_morto.py:218`, `app/ponto/tests/test_livro_da_marcacao.py:348`, `app/chamados/tests/test_e4a2_c5_memoria.py:146`, `app/chamados/tests/test_o261_vigia_fio.py:1000`, `app/core/tests/test_fio_mudo_placar.py:165`.

A cópia não contém o histórico Git acessível. A recontagem independente contra o estado anterior ao livro está [nao verificado].

Uma janela de leitura do vigia excedeu o limite da dieta, abrangendo as linhas 75 a 233. Nenhum arquivo foi alterado e nenhum teste foi executado. [nao verificado]

## 02/01 04:53 · sessao d4bf24bad630 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: sessão registrar o corte e conferir a trava | onde: bin/tests/test_juiz_novo_tem_corte.sh:81

1. **Decisões do x_1.** L-1 a L-6 cumpridas. L-7 está pendente. O corte foi autorizado no x_2 e consta no código, mas a busca literal no CORTES.md e no CORTES.json não o encontrou. A trava exige esse registro para permitir o pouso. Cabe à sessão completar a documentação. `app/core/juizes.py:361`, `bin/tests/test_juiz_novo_tem_corte.sh:47`, `bin/tests/test_juiz_novo_tem_corte.sh:81`.

2. **As cinco retiradas.** Três participam de decisões operacionais relevantes.

   - `abono_oferecido_no_dia` condiciona a autorização de gravar uma ausência aprovada. `app/ponto/services/veredito_celula.py:552`, `app/ponto/services/veredito_celula.py:654`.
   - `lembrete_fim_turno` condiciona a abertura de chamado e justificativa no marco crítico. `app/ponto/management/commands/processar_alertas_turno.py:118`, `app/ponto/management/commands/processar_alertas_turno.py:316`.
   - `turno_aberto_ha` alimenta a decisão de escalada e nascimento de chamado. `app/ponto/management/commands/processar_alertas_avancados.py:63`, `app/ponto/management/commands/processar_alertas_avancados.py:129`.

   As retiradas foram expressamente autorizadas. Pelo diff do x_3, os leitores operacionais permanecem intactos. Os consumidores da lista geral encontrados são estruturais. A classificação de mão única depende das famílias de fechamento, célula, exportação e holerite, e nenhum dos cinco pertencia a elas. `bin/mao_unica.py:27`, `bin/mao_unica.py:145`, `app/core/mapa/contrato.py:158`.

3. **Veto humano.** Corpo preservado pelo diff do x_3. As cinco ligações existem.

   | Ligação | Prova |
   |---|---|
   | K9 | `app/ponto/services/fechamento.py:2078` |
   | K10 | `app/ponto/services/fechamento.py:2094`, `app/ponto/services/fechamento.py:1905`, `app/ponto/services/fechamento.py:1925` |
   | F6 | `app/ponto/services/fechamento.py:2111` |
   | Janela da competência | `app/ponto/services/fechamento.py:2021`, `app/ponto/services/dia_pago.py:800` |
   | Tranca | `app/ponto/services/fechamento.py:2085` |

   Nenhuma ligação faltante identificada. O selo confere declarações contra as arestas efetivas. `app/core/juizes.py:2072`, `app/core/tests/test_piramide_dos_juizes.py:77`.

4. **Tranca.** Resposta equivalente em todos os estados examinados.

   | Estado | Resposta | Consultas por função |
   |---|---|---:|
   | Sem empresa | Aberta | 0 |
   | Trancada | Trancada | 1 |
   | Reaberta | Aberta | 1 |
   | Trancada novamente | Trancada | 1 |

   A nova tranca limpa `reaberto_em`, exatamente o campo consultado pela autoridade comum. `app/ponto/services/fechamento.py:1797`, `app/ponto/services/fechamento.py:1825`, `app/ponto/services/fechamento.py:1849`. Execução específica da segunda tranca no x_5 [nao verificado].

5. **Limites.** Nenhum ampliado. O limite de F6 caiu de 22 para 11 sítios, de 27 para 14 chamadas. O texto novo corresponde ao ramo que consulta F6 diretamente. Os demais caminhos atravessam o veto agora declarado. `app/core/juizes.py:1911`, `app/core/juizes.py:2078`, `app/core/juizes.py:2178`, `app/chamados/services/materializacao.py:960`. O censo fornecido no x_4 registra 221 → 216 composições, 33 → 32 limites, 254 → 248 arestas e zero ciclos.

6. **Datas.** As perguntas estão corretas. A data declarada vem da chave do catálogo. O dia do fato prioriza a célula e admite outros degraus. Nenhum leitor foi alterado no diff fornecido. `app/core/juizes.py:111`, `app/chamados/catalogo/modulos.py:241`, `app/chamados/juizes.py:92`.

7. **Testes.** O x_5 comprova quedas pelos motivos esperados para consulta duplicada, carimbo errado, camada, retorno dos dois juízes plantados, composição e perguntas antigas. Os controles de `cobranca_orfa` e divisão de auxiliar estão preservados. `app/ponto/tests/test_marco_da_competencia.py:54`, `app/core/tests/test_piramide_dos_juizes.py:52`, `app/core/tests/test_piramide_dos_juizes.py:90`, `app/core/tests/test_piramide_dos_juizes.py:347`. RED efetivamente executado contra a BASE [nao verificado].

8. **Fila 1 — mensagem do commit.** É falsa a generalização de que as cinco funções respondem apenas para uma tela ou aviso. Particularmente, a oferta de abono condiciona a gravação no servidor. Corrigir a descrição, preservando a retirada autorizada. `app/ponto/services/veredito_celula.py:548`.

9. **Tetos.** Pelo numstat do x_3, produto **31/60**, teste **60/60**, excluídos os mapas gerados. Conferência independente do numstat [nao verificado]. [nao verificado]

Impacto efetivo em produção [nao verificado].

## 02/01 04:03 · sessao 9a0f0bbd438f · ENTRADA-LOTE76-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255

Usei o anexo transcrito no pedido. O arquivo `x_1_linhas.md` não estava presente. Hash Git da cópia [nao verificado]. A numeração do BACKLOG está deslocada uma linha após o item 2153.

**Sondas propostas, nenhuma executada.** Para cada competência `(m,a)` em `[(12,2026),(1,2027)]`, usar `universo_da_competencia(m,a)` e, para cada colaborador `c`, `i,f=janela_fechamento(m,a,c.empresa)`. `D` são os dias dessa janela até 02/01/2027. Acumular o conjunto `P` de pares `(colaborador_id,dia)` e retornar `len({p[0] for p in P}),len(P)`. Fonte: `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`. Exemplos hipotéticos abaixo servem para conferir a regra, sem afirmar ocorrência em produção.

## Entrada de obra

- **2153 — LASTRO-FOLGA.** A premissa caiu. Em 17/12, 83 de 89 registros estavam catalogados. Hoje, uma folga em 12/12 às 07h recebe faixa folga. O catálogo vivo suplanta as choices antigas. A LASTRO-FAIXA absorveu a precedência. Teto zero. `app/ponto/models.py:588`, `app/ponto/catalogo/ausencias.py:269`, `app/ponto/precedencia.py:76`, `app/docs/BACKLOG.md:2301`.
  Sonda: `P.update((c.pk,d) for u in _ausencias_da_janela([c.pk],i,f).filter(tipo='folga') for d in D if _cobre_dia(u,d))`. Separar `u.tipo not in vigente(fresco=True)` e `faixa_de(u.tipo)!='folga'`. Janeiro [nao medido]. `app/ponto/precedencia.py:104`, `app/ponto/precedencia.py:291`, `app/ponto/models.py:776`.

- **2282 — REGENERA-TOMA-CELULA.** Ainda erra pelo código. Exemplo em 12/12, vínculo 101 prevê 07h–19h, vínculo 102 prevê 19h–07h. Ambos cobrem o dia. Regenerar pelo 102 pode substituir a célula do 101, embora a juíza privilegie a geradora. Peneira 19/12: novembro 2/54, dezembro 3/31. Lista ao DP. Cruza PIRAMIDE e dado de vínculo. Cura exigiria !. `app/ponto/portas/celula.py:359`, `app/escala/alimentacao.py:248`, `app/docs/BACKLOG.md:2281`, `CLAUDE.md:131`.
  Sonda: para `x in CelulaDia.objects.filter(colaborador=c,data__in=D,origem='gerada')`, obter `E=list(EscalaColaborador.objects.filter(colaborador=c).filter(q_vinculo_cobre_a_data(x.data)))` e `j=vinculo_do_dia(c.pk,x.data,E,{(c.pk,x.data):x})`. Contar quando `j` existe, outro vínculo de `E` difere de `j` e a competência permite regeneração. `regeneracoes__gt=0` e `dna_anterior` permitem examinar regravações. Intenção histórica [nao verificado]. `app/escala/models.py:1130`, `app/escala/models.py:1982`, `app/escala/alimentacao.py:235`, `app/folha/export.py:772`.

- **2283 — FERIADO-PREVISTO-EM.** O trecho antigo mudou. O signal chama `invalidar_previsto`, que protege competências guardadas. Exemplo: marca alterada em 15/12 às 07h, mensal entregue com carimbo de 14/12 às 18h, permanece com esse carimbo. Concorrência com entrega ainda é saldo. Corte PREVISTO-DOIS-INVALIDADORES de 18/12 libera dois invalidadores e manda esperar caso real medido para o restante. Cruza PIRAMIDE, `fechamento.py`; novo toque em competência exportada exige !. `app/escala/signals.py:138`, `app/ponto/services/fechamento.py:2118`, `app/docs/CORTES.md:1097`.
  Sonda: `FechamentoMensal.objects.filter(mes=m,ano=a,previsto_em__isnull=True).select_related('colaborador__empresa')`, separar pelo juiz `competencia_entregue(o.colaborador.empresa_id,m,a)`. Conta pessoas e mensais suspeitas. O campo não identifica os dias nem a causa histórica da invalidação. Dezembro/janeiro [nao medido]. `app/ponto/models.py:479`, `app/folha/export.py:731`.

- **2291 — RAZAO-DA-SOBRA, itens 2–4.** Pousada em `c45e9d33a`. A sobra individual recebe instante e razão. Exemplo: uma marca às 08:05 de 12/12, em folga, recebe `TRABALHO_EM_DIA_SEM_TRABALHO`. Os dois juízes foram autorizados em 03/12. O corte ESPELHO-ONLINE liberou rejulgar competências 11–12, com lista ao DP e sem TXT de reposição. Teto zero. `app/escala/orfa_classe.py:78`, `app/docs/CORTES.md:1016`, `app/docs/CORTES.md:1020`.
  Sonda: `P.update((c.pk,x.data) for x in CelulaDia.objects.filter(colaborador=c,data__in=D) if medir_razoes_sobras([x])['sobras_sem_razao']>0)`. Dezembro/janeiro [nao medido]. `app/ponto/services/cartorio.py:822`, `app/escala/models.py:2081`.

- **2291 — PONTA-PEQUENA, itens 1–3.** Item 1 aplicado em 24/11, +136/+38/+7 decisões, competência 11 com diferença zero no mensal. Itens 2–3 têm K6 e vigia. Exemplo: saída prevista 18h, real 18:09, limite 15 minutos. Após encerramento do turno, a recusa registra 9 minutos. Cruza fechamento e PIRAMIDE. Teto zero. `app/docs/BACKLOG.md:2290`, `app/ponto/portas/he.py:326`, `app/ponto/services/vigia_de_hora.py:88`.
  Sondas: item 1, `DecisaoHE.objects.vigentes().filter(colaborador=c,data__in=D,origem='sistema',estado='nao')`. Itens 2–3, contar `d in D` quando `motivo_de_nao_decidir(c,d,agora) is None` e `0<minutos_do_dia(c,d,agora)<=c.empresa.limite_decisao_he_min`. Isso exclui decisão vigente e turno ainda aberto. Dezembro/janeiro [nao medido]. `app/ponto/models.py:1348`, `app/ponto/services/ponta_pequena.py:39`.

- **2291 — FT, item 3.** Já inclui `periodos_ft` no juiz de turno aberto. Exemplo: FT com entrada 07h de 12/12 e saída ausente, um turno aberto descontada a eventual sobra. A lista nominal exigida em 04/12 [nao verificado]. `app/ponto/services/fechamento.py:1291`, `app/docs/BACKLOG.md:2290`. Sonda: obter `r=autoridade_do_periodo(c,i,f).resultado`, selecionar `p in r.periodos_ft` com `p.turno_aberto`, contar `(c.pk,r.dia_da_jornada[id(p)])`; confrontar com `dia_aberto_descontada_a_sobra` e `FechamentoMensal.turnos_abertos`. `app/ponto/services/espelho.py:1057`, `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/models.py:455`.

- **2317 — ESPURIA-TELA.** Classe, palavra, ícone de quem decidiu e porta da HE já leem o juiz. Restam identificação completa da origem da ausência e card de feriado. Exemplo hipotético em 25/12, 07h, feriado sem batida, previsto ou ausência: classe feriado, mas card pode faltar. Medida antiga 72 ESTRUTURA_DINHEIRO, 200 dias/303 lâmpadas, data exata [nao verificado]. Cruza PIRAMIDE e PILULA, `espelho.py` e `calendario.py`. Saída simples; saldo sem dano atual medido fecha a entrada. `app/ponto/services/espelho.py:304`, `app/templates/ponto/espelho.html:181`, `app/docs/BACKLOG.md:2316`, `app/docs/BACKLOG.md:2533`.
  Sonda: `ds=espelho_do_colab(c,hoje,i,f,agora=agora,modo_gestor=True,periodo_exato=True)['dias']`; chamar `montar_semanas(ds,hoje,colaborador=c,agora=agora)`. Contar dias com `classe_dia` e `not tem_card`, e separadamente `he_estado=='sem_decisao'` com algum `h['sentido']=='dia'` em `he_fora_da_janela`. Para origem, conferir `Ausencia` pelo `ausencia_decidida_id`, `registrado_por_id` e `chamado_origem_id`. Classificação completa da origem [nao verificado]. `app/ponto/services/espelho.py:167`, `app/ponto/services/espelho.py:979`, `app/ponto/models.py:814`.

- **2343 — ESMERIL-SEM-POLITICA.** Ainda diverge. Chamado hipotético silenciado até 14/12 às 12h, às 12:01 entra na fila mas recebe HISTORICO e pode desaparecer da lista padrão. A regra temporária manda retornar à fila. Sem caso real medido, fecha entrada; eventual cura pertence à PIRAMIDE/CENTRAL, sem motor ou migration. `app/chamados/services/painel.py:193`, `app/chamados/services/verbos.py:48`, `app/chamados/models.py:102`, `app/docs/BACKLOG.md:2342`.
  Sonda: `q=qs_na_fila(agora=agora); v=particionar_verbos(q,agora=agora)['mapa']`; contar `(ch.colaborador_id,dia_do_fato(ch))` quando `v[ch.pk]==HISTORICO` e o dia pertence a `D`. Parâmetros `data_ini,data_fim` de `chamados_sem_dia_do_fato` continuam sem consumo; `chamados_sem_dia_do_fato()` conta o universo sem data, portanto dias por competência [nao verificado]. L-111. `app/chamados/services/juizes_do_dia.py:75`, `app/docs/LEIS.md:139`.

- **2363 — ABONO-X-SAIDA-ANTECIPADA.** Principal curado. Teste escrito com saída 15h em 10/10, abono 17h–19h, produz 120 minutos de antecipação devida. Medida de 26/11: novembro 5/9/22,23h; dezembro 2/2/3,74h. Em 03/12, 9 pares adicionais, +1442min; adjudicação final [nao verificado]. Corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO, `app/docs/CORTES.md:922`. O aval ampliado consta em `app/docs/PROMPTS.md:3442`. `app/ponto/motor_calculo_v2.py:1346`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:137`, `app/docs/BACKLOG.md:2362`.
  Sonda da cura: comparar duas leituras de `autoridade_do_periodo(c,i,f).resultado`, a segunda com `patch.object(MotorBase,'_parciais_do_dia',return_value=[])` apenas em memória. Somar `minutos_saida_antecipada` por `dia_da_jornada[id(p)]`, contar diferenças e minutos. Conferir `DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo='dia',versao='motor',data=d)`. Janeiro [nao medido]. `app/ponto/motor_calculo_v2.py:1442`, `app/ponto/models.py:341`.
  Saldo D+1: jornada 19h–07h, saída 01h, abono 01h–03h lançado no dia seguinte. V2 dá 360, devido 240 minutos. Já triado como BO fechado, reabre com caso. Sonda mínima: `Ausencia.objects.filter(colaborador=c,status='aprovada',data__range=(i,f+timedelta(days=1)),hora_ini__isnull=False,hora_fim__isnull=False)`, confrontar as saídas D+1 dos períodos reais com `_minutos_da_ponta_cobertos`. Exatidão da atribuição ao turno [nao verificado]. Destino O280; V2 exigiria !. `app/ponto/credito_parcial.py:29`, `app/ponto/motor_calculo_v2.py:1456`, `app/docs/BACKLOG.md:1358`, `app/ponto/calculador/periodo.py:473`.

- **2441 — CERCA-DO-DEV.** O registro existe nas duas fontes, incluindo CPUs 4–7 e reversão 0–7. Saldo é medição, liberada em 07/12 às 14:33. P95 e recusas [nao medido]. Não há modelo de pessoa/dia para isso. Sonda mínima nos dois intervalos de 24h em torno de 06/12 14:33: série `GET /health/ -> 200`, excluir `ua=hasner-portao-codex`, ordenar latências, colher `n`, elemento `ceil(0.95*n)` e contar recusas `health_lento`. Corte literal no CORTES [nao verificado]. Teto zero, proibição de alterar cerca e containers. `app/docs/INFRA.md:14`, `.claude/skills/infra-operacional/SKILL.md:14`, `bin/codex_pergunta.sh:787`, `app/docs/BACKLOG.md:2440`.

- **2682 — TELA-DIZ, itens i–ii.** Fechada e arquivada em 18/12. Teste escrito: 13/12 às 08:03, toque E, servidor S; tela mostra “Saída registrada às 08:03”. Duplicidade e intervalo mostram o motivo retornado. Teto zero. Cruza AEJ se alterar registro de toque. `app/templates/ponto/bater_ponto_v2.html:167`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:92`, `app/api/views_core.py:802`, `app/docs/BACKLOG.md:2681`.
  Sonda de candidatos em janeiro: `ToqueMarcacao.objects.filter(colaborador_id=c.pk,canal='pwa',hora_lida__isnull=False).filter(Exists(Batida.objects.filter(colaborador_id=OuterRef('colaborador_id'),timestamp_dispositivo=OuterRef('hora_lida')).exclude(tipo=OuterRef('tipo'))))`, contar pela data local de `chegada`. Texto efetivamente exibido e dezembro [nao verificado]. `app/ponto/models.py:120`, `app/ponto/livro_marcacao.py:67`.

- **2688 — RELOGIO-FORA-DA-BORDA.** Há defaults de relógio, mas os chamadores examinados injetam a data. Teste escrito em 10/01/2026 julga 05/01 dentro da janela e 05/06/2025 fora. Erro atual [nao verificado]. Sonda mínima AST e repetição da mesma chamada atravessando meia-noite com instante fixado. Modelo que guarde o relógio usado pela função [nao verificado]. Cruza PIRAMIDE, `chamados/juizes.py:676` e `ponto/turnos.py:2195`. Corte de 29/12 mantém 19/20 e libera auditoria; nova fatia somente com palavra. Teto não concedido. **Ronald autoriza agora a catraca de relógio como instrumento pós-20?** `app/docs/LEIS.md:152`, `app/chamados/tests/test_e4a_relogio_injetado.py:1`, `app/docs/CORTES.md:3746`.

- **2702 — GRADE-MESTRA e PLACAR.** Feita pelo aval GRADE-FONTE-EM-DADOS. A fonte é o JSON e o Markdown deriva dele. Em 13/11, 1.143 linhas = 456 obras + 548 complementos + 139 obsoletas. Correção de 31/12 já materializada para AEJ-GERADOR. Sonda `python3 bin/placar_grade.py --conferir app/docs/GRADE-MESTRA.json`. Pessoas/dias inaplicáveis. Teto zero. `app/docs/PROMPTS.md:3495`, `app/docs/GRADE-MESTRA.md:2`, `app/docs/GRADE-MESTRA.json:471`, `bin/placar_grade.py:520`, `app/docs/CORTES.md:4982`.

- **2746 — MSG-1.** MSG-0 unificou justificativas; abertura web e API ainda têm caminhos distintos. Exemplo hipotético em 16/12 às 09h, uma cobrança viva e novo pedido sobre o mesmo dia: pode nascer outro chamado; regra pede “E sobre isto?”. Sonda `ChamadoColaborador.objects.filter(colaborador=c)` e contar `d=dia_do_fato(ch,fortes=True)` em `D` quando `eh_solicitacao(ch)` e `cobranca_viva_do_dia(c,COBRANCAS_DO_TURNO,d,excluir=ch)`. Intenção da mensagem no instante do envio [nao verificado]. Cruza PIRAMIDE e CENTRAL/Resolver. Corte 25/12 conserva registro, sem abrir construção. **Autoriza MSG-1 após E4C D05 e RAIZ F1, junto à dona?** `app/chamados/views.py:212`, `app/api/views.py:2062`, `app/chamados/juizes.py:2494`, `app/docs/CORTES.md:2056`.

- **2746 — MSG-2.** Pousada em 25/12 na forma Avisos e Chamados. Uma pergunta pendente às 09h gera Avisos 1, com formulário na página. Sonda `consulta_do_app(c)['pendentes']`, contar os dias pelo `_dia_de_turno_da_pergunta`. Histórico de exibição [nao verificado]. Duas voltas autorizadas, teto atual zero. `app/templates/core/dashboard_colaborador_v2.html:70`, `app/chamados/services/pergunta_no_app.py:76`, `app/docs/CORTES.md:2046`.

- **2746 — MSG-3.** Servidor pronto para Android 35, com a mesma conta de Avisos. Android 34 e iPhone foram preservados por corte de 25/12. Exemplo: uma pergunta às 09h, contador servidor 1; apresentação nativa [nao verificado]. Sonda de volume `PerguntaDisputa.objects.filter(colaborador=c,respondida_em__date__in=D).values_list('colaborador_id','respondida_em')`, contar dia local. Uso por versão e dano [nao verificado]. **Autoriza ampliar a fase nativa após confirmar o app 35?** `app/api/painel_do_app.py:40`, `app/chamados/models.py:3062`, `app/docs/CORTES.md:2052`.

- **2746 — MSG-4.** Continua ideia registrada. Transcrição de foto/áudio com confirmação ainda exige decisão de produto. Caso real, horário, número e impacto [nao medido]. Sonda de volume `FollowupChamado.objects.filter(chamado__colaborador=c,autor_tipo='colaborador',criado_em__date__in=D)`; intenção de enviar mídia não registrada. Cruza porta de chamados. **Autoriza iniciar MSG-4 depois de medir os pedidos de mídia?** `app/docs/PROMPTS.md:2105`, `app/chamados/models.py:1892`, `app/docs/BACKLOG.md:2745`.

- **2762 — DATA-EVENTO-CRU.** As duas chaves JSON continuam lendo a data crua. Conversa criada em 12/12 às 09h pode informar 12/12 como fato, enquanto o juiz responde `None`. Medida de 19/12: novembro 1/1, dezembro zero; janeiro [nao medido]. Peneira manda lista ao admin. Cruza PIRAMIDE, `chamados/juizes.py`; teto zero. Registro sem construir de 11/11 no PROMPTS; literal no CORTES [nao verificado]. `app/api/views.py:1175`, `app/api/views_mensageria.py:584`, `app/chamados/juizes.py:373`, `app/docs/PROMPTS.md:2115`, `app/docs/BACKLOG.md:2761`.
  Sonda: `P.update((c.pk,p.data_evento) for p in PerguntaDisputa.objects.filter(colaborador=c,conversa=True,data_evento__in=D) if p.data_evento!=_dia_de_turno_da_pergunta(p))`. Conta candidatos à troca de sentido; consumo efetivo pelos leitores [nao verificado]. `app/chamados/models.py:3030`.

- **2861 — F3-BECO-2.** Item 1 anterior pousado em 05/11. O juiz continua sabendo distinguir cobrança morta e emitir pela porta existente, sujeito aos vetos. Nos colabs 346 e 610, dias 03–04/11, a cobrança virou furo; horário e número total de pares [nao verificado]. Lista ao DP. Cruza cartório e chamados, PIRAMIDE. Nenhuma volta nova. `app/docs/BACKLOG.md:2859`, `app/docs/BACKLOG.md:2860`, `app/ponto/supra_juiz.py:442`, `app/ponto/services/cartorio.py:2085`, `app/docs/PROMPTS.md:1866`.
  Sonda: para `x in CelulaDia.objects.filter(colaborador=c,data__in=D)`, verificar `'FURO_COM_COBRANCA_MORTA' in (julgar_celula(c,x.data,agora=agora,apply_=False,forcar=True) or {}).get('cods',{}).get(x.data,[])`. Separar o veredito guardado com `protestos__contains=['FURO_COM_COBRANCA_MORTA']`. Dezembro/janeiro [nao medido]. `app/ponto/services/cartorio.py:2423`, `app/escala/models.py:2073`.

- **2958 — DATA-DIGITADA.** Pousada em 29/12. O caso de 28/12, oito números digitados e um aceito, recebe o componente comum que espera data válida e saída do campo/Enter. O Salvar espera a projeção. Histórico, Atividades e De/Até da Resolver usam o componente. Teto 60 linhas de produto, 120 de teste e uma volta, consumido. `app/templates/core/_data_digitada.html:1`, `app/templates/colaboradores/partials/_fase_12x36.html:91`, `app/templates/chamados/resolver.html:43`, `app/docs/CORTES.md:3361`, `app/docs/RELATO.md:29658`.
  **Parte 2:** o Dia a dia foi absorvido pela peça 4 da CENTRAL-F5, pousada em 01/01. O campo já chama o componente comum. **Saldo Enter/seta:** em 28/12, digitar 15/12/2026, Enter e seta do mês podia restaurar a data anterior. Reprodução atual [nao verificado]. Corte MANHA-SEIS-RESPOSTAS, item 2, mandou subir sem outra volta e deixar o saldo sem vez. **Autoriza outra volta apenas para o Enter seguido da seta?** `app/templates/core/partials/_painel_campo_dia.html:9`, `app/docs/CORTES.md:3767`, `app/docs/CORTES.md:4873`, `app/docs/RELATO.md:32580`. Sonda de volume: `EscalaColaborador.objects.filter(colaborador=c,data_inicio__in=D).values_list('colaborador_id','data_inicio','data_ancora')`. Teclas e data pretendida não registradas, dano efetivo [nao medido]. `app/escala/models.py:1130`.

- **3123 — HE-DECIDE-SO-DA-EMPRESA.** Falta a conferência de alcance da conta. Em cenário de teste em 12/12 às 18h, uma decisão fora do alcance deveria gerar zero gravações. A porta verifica a ação, mas não confere a empresa. A lista de HE também usa `empresas_visiveis()` sem argumento da conta. Medida 27/12: zero em 1.274 decisões de 90 dias; 26 contas, cinco recortadas. O corte remete à ENTRADA e a decisão cabe ao Ronald. Toca o escritor de HE, que relavra fechamento. `app/ponto/views.py:512`, `app/ponto/views.py:934`, `app/ponto/portas/he.py:206`, `app/docs/CORTES.md:2703`, `app/docs/BACKLOG.md:3122`.
  Sonda do alcance atual: `P.update((c.pk,d.data) for d in DecisaoHE.objects.filter(colaborador=c,data__in=D,origem='admin',decidida_por__isnull=False) if not get_colaboradores_visiveis(d.decidida_por).filter(empresa_id=c.empresa_id).exists())`. A decisão guarda o último autor; o acesso histórico exato [nao verificado]. `app/ponto/models.py:1380`, `app/colaboradores/mixins.py:243`. **Autoriza fechar a porta de decisão pelo alcance da conta?**

## Fecho

| Linha anexo | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 2153 | Folga e faixa | JA FAZ | Faixa correta e catálogo vivo | app/ponto/precedencia.py:76 |
| 2282 | Célula | LISTA AO DP | Três pessoas em dezembro | app/docs/BACKLOG.md:2281 |
| 2283 | Feriado | JA FAZ | Invalidador protege competência guardada | app/ponto/services/fechamento.py:2118 |
| 2283 | Concorrência | FECHAR | Corte exige ocorrência real medida | app/docs/CORTES.md:1097 |
| 2291 | Razão e instante | JA FAZ | Juiz individual pousado | app/docs/CORTES.md:1020 |
| 2291 | Ponta 1 | JA FAZ | Decisões aplicadas | app/docs/BACKLOG.md:2290 |
| 2291 | Ponta 2 | JA FAZ | Recusa pela porta | app/ponto/portas/he.py:326 |
| 2291 | Ponta 3 e FT | JA FAZ | Vigia e juiz de abertos | app/ponto/services/fechamento.py:1291 |
| 2317 | Classe e ícone | JA FAZ | Espelho lê a fonte | app/ponto/services/espelho.py:304 |
| 2317 | Saldos de tela | FECHAR | Dano atual sem medida | app/docs/BACKLOG.md:2316 |
| 2343 | Silenciamento | FECHAR | Sem caso medido, dona identificada | app/chamados/services/verbos.py:48 |
| 2343 | Parâmetros mortos | FECHAR | Dívida sem dano demonstrado | app/docs/LEIS.md:139 |
| 2363 | Abono no dia | JA FAZ | Ponta desconta cobertura aprovada | app/ponto/motor_calculo_v2.py:1346 |
| 2363 | Madrugada D+1 | FECHAR | Triagem anterior encerrou o BO | app/docs/BACKLOG.md:1358 |
| 2441 | Registro e medida | FECHAR | Registro feito, resta leitura | app/docs/INFRA.md:14 |
| 2682 | Tipo, horário e motivo | JA FAZ | Confirmação usa resposta do servidor | app/templates/ponto/bater_ponto_v2.html:167 

[truncado em 20000 de 21384 caracteres]

## 02/01 04:01 · sessao bc953a7f405b · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os RED na BASE, plantar os seis mutantes e rodar a suíte | onde: app/ponto/livro_marcacao.py:66

Diff entregue na cópia, sem commit. Os seis arquivos passaram pela análise sintática estática e pelo `git diff --check`. RED, mutantes e suíte [nao verificado]. [nao verificado]

## Decisões aplicadas [nao verificado]

- **V-1.** As duas linhas são impressas pelo vigia. O carimbo recebe `batida_sem_toque` com esperado zero e o resultado inteiro em `livro_da_marcacao`. O leitor continua sendo `bin/fio_estado.py:125`. (`app/chamados/management/commands/vigiar_fio_morto.py:115`, `:218`, `:304`, `:319`)
- **V-2.** O começo passa a ser a primeira meia-noite local posterior ao primeiro toque. (`app/ponto/livro_marcacao.py:66`)
- **V-3.** Livro vazio produz `comeco=None` e mede o dia inteiro. (`app/ponto/livro_marcacao.py:67`, `:76`)
- **V-4.** A consulta pede somente a primeira chegada por chave primária. (`app/ponto/livro_marcacao.py:66`)
- **V-5.** Os testes exercitam o livro vazio, a batida das 2h, o primeiro toque das 4h10 e o dia seguinte com uma batida sem toque. (`app/ponto/tests/test_livro_da_marcacao.py:331`)

## Teto

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| `ponto/livro_marcacao.py:66` | 2 | 4 | −2 |
| `chamados/management/commands/vigiar_fio_morto.py:218` | 8 | 1 | +7 |
| `ponto/tests/test_livro_da_marcacao.py:94` | 58 | 74 | −16 |
| `chamados/tests/test_e4a2_c5_memoria.py:146` | 1 | 0 | +1 |
| `chamados/tests/test_o261_vigia_fio.py:953` | 5 | 1 | +4 |
| `core/tests/test_fio_mudo_placar.py:165` | 13 | 2 | +11 |

Com os saldos anteriores fornecidos no brief, o livro inteiro fica em **204/240 linhas de produto e 370/370 de teste**. [nao verificado]

## Conferências preservadas

| Casos | Onde continuam provados |
|---|---|
| Férias, desligado, situação inválida, tipo inválido e corpo malfeito nas duas APIs | `app/ponto/tests/test_livro_da_marcacao.py:94` |
| Repetido, oposto colado, reenvio e chegadas sem hora | `app/ponto/tests/test_livro_da_marcacao.py:121`, `:133`, `:148` |
| Hora da batida e comparação com e sem livro | `app/ponto/tests/test_livro_da_marcacao.py:154`, `:225` |
| Navegador, pendências e todas as confirmações | `app/ponto/tests/test_livro_da_marcacao.py:169`, `:177`, `:189` |
| Falha de gravação, imutabilidade e teto de consultas | `app/ponto/tests/test_livro_da_marcacao.py:235`, `:253`, `:265`, `:283` |
| Hora anterior, confirmação tardia e motivos | `app/ponto/tests/test_livro_da_marcacao.py:296`, `:318` |
| Contagem normal, tipo trocado, canal nulo e vazio | `app/ponto/tests/test_livro_da_marcacao.py:342` |

O enxugamento reuniu quatro testes de recusas em subcasos e incorporou o teste de contagem normal ao caso de origem. Foram retiradas também preparações redundantes da consulta. Os seletores dos testes consolidados passam a ser os indicados acima. [nao verificado]

## RED-CERTO

- **Caso de origem.** A consulta simulada na BASE informa uma migration anterior ao primeiro toque. A regra antiga acusaria a batida das 2h. O teste exige zero naquele dia. (`app/ponto/tests/test_livro_da_marcacao.py:332`, `:339`)
- **Carimbo.** Na BASE falta a chave `batida_sem_toque`. O subcaso exige o par medido/esperado `(2, 0)`, o livro completo e ausência de alarme. (`app/core/tests/test_fio_mudo_placar.py:168`)

Execução dos RED [nao verificado].

## Seis defeitos a plantar

| Trecho literal | Troca | Teste que deve pegar | [nao verificado]
|---|---|---|
| `+ timedelta(days=1)` (`ponto/livro_marcacao.py:67`) | Retirar o acréscimo | Primeiro dia acusa a batida das 2h (`ponto/tests/test_livro_da_marcacao.py:339`) |
| `order_by('pk')` (`ponto/livro_marcacao.py:66`) | `order_by('chegada')` | Chegada anterior gravada com chave posterior altera o começo (`ponto/tests/test_livro_da_marcacao.py:296`) |
| `if primeira_chegada else None` (`ponto/livro_marcacao.py:67`) | `if primeira_chegada else fim` | Livro vazio deixa de contar a batida (`ponto/tests/test_livro_da_marcacao.py:335`) |
| `batida_sem_toque=livro['batida_sem_toque'],` (`chamados/management/commands/vigiar_fio_morto.py:304`) | `batida_sem_toque=0,` | Número medido incorreto (`core/tests/test_fio_mudo_placar.py:169`) |
| `batida_sem_toque=0` (`chamados/management/commands/vigiar_fio_morto.py:115`) | `batida_sem_toque=1` | Esperado incorreto (`core/tests/test_fio_mudo_placar.py:169`) |
| `gritou = [k for k in grita if d[k]]` (`chamados/management/commands/vigiar_fio_morto.py:225`) | `gritou = [k for k in grita if d[k]] + (['batida_sem_toque'] if livro['batida_sem_toque'] else [])` | Alarme indevido (`core/tests/test_fio_mudo_placar.py:165`) |

Morte dos seis mutantes [nao verificado]. A certificação cabe ao Code e ao opus verificador.

**Perguntas de lei** 0.

LEI-AKITA: origem=app/ponto/livro_marcacao.py:63, testemunha=primeiro toque por chave, RED=app/ponto/tests/test_livro_da_marcacao.py:331 e app/core/tests/test_fio_mudo_placar.py:168, quem-mais-le=bin/fio_estado.py:125, juizes novos=0, padrao=n/a (medida).

## 02/01 03:59 · sessao 632d21af775c · - · - · origem=Ronald (tmux)

- **2682 — JA FAZ.** A prova escrita fixa 13/12/2026 às 08:03, toque E, servidor S. A tela confirma «Saída registrada às 08:03». Duplicidade e intervalo mostram o motivo retornado. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:92-166`, `app/templates/ponto/bater_ponto_v2.html:167-185`. A tela nativa e o impacto atual estão [nao verificado]. Teto zero.
- **2688 — ESPERA PALAVRA.** O contrato permanece 19/20, com autorização apenas para auditoria. Pergunta ao Ronald: autoriza a catraca de relógio fora da borda como instrumento pós-20? `app/docs/CORTES.md:3746-3757`. Cruza `app/chamados/juizes.py:676` e `app/ponto/turnos.py:2195`. Falha atual [nao verificado], teto indefinido.
- **2702 — JA FAZ.** A grade e o placar derivam do JSON. O conserto de 31/12 consta em `app/docs/GRADE-MESTRA.json:471`, `app/docs/GRADE-MESTRA.md:266`, `app/docs/CORTES.md:4973-4982`. Consulta somente leitura `python3 bin/placar_grade.py --conferir app/docs/GRADE-MESTRA.json`. Sem impacto de pessoas ou dias.
- **2746 MSG-1 — ESPERA PALAVRA.** As portas web e API ainda abrem por caminhos distintos. A cobrança associada ao dia permanece registrada como fase futura. `app/chamados/views.py:212-231`, `app/api/views.py:2062-2127`, `app/docs/CORTES.md:2056`. Teto zero. Autoriza abrir MSG-1 após E4C D05 e RAIZ F1?
- **2746 MSG-2 — JA FAZ.** Avisos e Chamados substituem o desenho original. `app/templates/core/dashboard_colaborador_v2.html:70-87`, `app/chamados/views.py:665-705`, `app/docs/CORTES.md:2046-2061`.
- **2746 MSG-3 — JA FAZ no servidor Android 35; ESPERA PALAVRA no saldo nativo/iOS.** `app/api/painel_do_app.py:40-55`, `app/docs/CORTES.md:1958-1971`. Autoriza ampliar a fase nativa após confirmar o app 35?
- **2746 MSG-4 — ESPERA PALAVRA.** Registro funcional sem caso ou dano medido, sem intenção de mídia persistida no modelo. `app/docs/PROMPTS.md:2105`, `app/chamados/models.py:1892-1918`. Autoriza abrir MSG-4 após medir os pedidos de mídia?

Consultas ORM e limites de mensuração encaminhados ao agente principal. Nenhuma alteração ou execução de suíte. [nao verificado]

## 02/01 03:59 · sessao ae61689ad238 · - · - · origem=Ronald (tmux)

- **2317 — JA FAZ**, classe do dia, ícone de quem decidiu e porta da HE. Saldos de identificação da origem da ausência e card de feriado ficam registrados, sem medida atual. `app/ponto/services/espelho.py:304`, `app/templates/ponto/espelho.html:181`, `app/docs/BACKLOG.md:2317`.
- **2343 — FATIA DE CENTRAL-DE-ACAO-LISTA-F5/PIRAMIDE-DOS-JUIZES**. Silêncio vencido ainda diverge entre fila, verbo e consulta do colaborador. Parâmetros sem consumo são dívida L-111, sem caso demonstrado. `app/chamados/services/verbos.py:48`, `app/chamados/services/painel.py:193`, `app/chamados/services/janela_colab.py:76`.
- **2363 — JA FAZ** para abono de ponta na data da jornada. Saldo D+1 fica na bateria da O280, já fechado pela triagem mais recente. Pouso c1d registrado, c23 sem pouso confirmado. `app/ponto/motor_calculo_v2.py:1346`, `app/docs/RELATO.md:18012`, `app/docs/BACKLOG.md:1358`.
- **2441 — FECHAR** como entrada independente. Registro da cerca presente nas duas fontes, medição antes/depois [nao verificado]. `.claude/skills/infra-operacional/SKILL.md:14`, `app/docs/INFRA.md:14`, `bin/codex_pergunta.sh:787`.

Sondas, exemplos, medidas históricas e ressalvas encaminhados ao agente principal. Nenhuma obra independente abre dentre os quatro itens.

## 02/01 03:58 · sessao ecc7ea5c33e0 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: conferir RED-CERTO, registrar o corte no CORTES, regenerar mapas e rodar suite | onde: bin/tests/test_juiz_novo_tem_corte.sh:81

Diff entregue na cópia indicada, sobre a BASE `a20a3662fe02237d7083bebb14428b6603d19d7e`.

**As sete decisões foram atendidas no código. O censo estático terminou sem divergências.**

## Decisões

- **L-1.** Retiradas as cinco autoridades do registro, das camadas e das ligações pertinentes. Os dois prazos continuam no cadastro próprio. `app/core/juizes.py:191,748,1333,1517`; `app/config/crons.py:2186`.
- **L-2.** Registrado `motivo_que_barra_ato_humano`, camada 2, com o comentário do corte e cinco composições efetivas. Corpo preservado. `app/core/juizes.py:361,1605,2072`; `app/ponto/services/fechamento.py:2047`.
- **L-3.** `competencia_trancada` passou a devolver `tranca_viva(empresa_id, mes, ano).exists()`. `app/ponto/services/fechamento.py:1862`.
- **L-4.** As duas perguntas estão explícitas. `dia_do_fato` permanece fora do registro. `app/core/juizes.py:111`; `app/chamados/juizes.py:92`.
- **L-5.** Reconciliação concluída pelo censo estático. Nenhum limite novo ou ampliado. `app/core/juizes.py:2108,2180`.
- **L-6.** Acertados os dois selos que repetiam a lista e retirada a linha histórica de `resumo_atestados`. O selo dos prazos permanece, pois consulta o cadastro próprio para decidir. `app/core/tests/test_piramide_dos_juizes.py:152`; `app/escala/tests/test_contract_juiz_escala.py:164`; `bin/tests/juizes_antes_da_trava.txt:43`; `bin/tests/test_papel_prazo_nao_deriva.sh:260`.
- **L-7. Achado.** A busca pelo literal `corte Ronald: juiz motivo_que_barra_ato_humano nasce` não encontrou correspondência no `CORTES.md` nem no `CORTES.json` da BASE. A sessão precisa conferir esse registro e regenerar os mapas. `bin/tests/test_juiz_novo_tem_corte.sh:81`; `bin/tests/test_mapa_juizes.sh:53`; `app/core/tests/test_selo_diagrama_do_codigo.py:44`.

## Censo estático

| Medida | BASE | Diff |
|---|---:|---:|
| Perguntas | 108 | 104 |
| Autoridades distintas | 95 | 91 |
| Composições | 221 | 216 |
| Limites | 33 | 32 |
| Arestas efetivas | 254 | 248 |
| Ciclos | 0 | 0 |
| Pendentes | 236 | 236 |

Fonte da medição em memória: `app/core/management/commands/gerar_diagrama.py:836,1004,1048,1089`; `app/core/juizes.py:1510`.

Saíram 12 arestas e entraram seis. O limite sobrevivente de `tarefa_do_dia → competencia_fechada` diminuiu de 22 para 11 sítios, com multiplicidade de 27 para 14 chamadas. Nenhuma declaração órfã, limite morto ou incerteza nova. `app/core/juizes.py:2180`; `app/core/management/commands/gerar_diagrama.py:1048`.

## Teto

| Linhas que entram | Medido | Teto |
|---|---:|---:|
| Produto | 31 | 60 |
| Teste | 60 | 60 | [nao verificado]

Medição por `git diff --numstat HEAD`. `git diff --check HEAD` sem apontamentos.

## Oito defeitos a plantar

| Nº | Trecho literal e mutação | Teste que deve pegar | [nao verificado]
|---:|---|---|
| 1 | Trocar `return tranca_viva(empresa_id, mes, ano).exists()` pela consulta direta anterior a `PeriodoFechado.objects.filter(...).exists()`. | `app/ponto/tests/test_marco_da_competencia.py:54` |
| 2 | Trocar `reaberto_em__isnull=True` por `ativo=True`. Variantes independentes: retirar o retorno antecipado sem empresa ou executar `.exists()` duas vezes. | `app/ponto/tests/test_marco_da_competencia.py:64,78` |
| 3 | Trocar `if entrega_no_ato:` por `if 'exportacao' in f:`. | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1460` |
| 4 | Apagar a declaração de `um ato humano pode mexer neste dia?`, mudar sua camada de `2` para `1`, restaurar individualmente cada um dos cinco juízes retirados ou apagar uma composição do veto. | `app/core/tests/test_piramide_dos_juizes.py:52,58,77` |
| 5 | Inserir outra chamada `data_turno_do_chamado(chamado)` em `cobranca_orfa` ou duplicar `r = periodos_do_dia(cel, None, com_intervalo=False, vinculos_por_id=vinculos_por_id)`. | `app/core/tests/test_piramide_dos_juizes.py:90,347` |
| 6 | Inserir `classificar_export(None, mes, ano)` em K9 e `competencia_fechada_para_celula(None, mes, ano)` em `classificar_export`. | `app/core/tests/test_piramide_dos_juizes.py:182,417` |
| 7 | Condicionar a prioridade da célula à ausência de `data_turno` no contexto. Variante documental: restaurar o texto anterior de `dia_do_fato`. | `app/chamados/tests/test_c5_regeneracao.py:32`; `app/core/tests/test_piramide_dos_juizes.py:70` |
| 8 | Trocar `.get(m['chave_data'])` por `.get('data_hora')`. Variante documental: restaurar `_C5 = 'qual o dia do chamado?'`. | `app/chamados/tests/test_f4_catalogo.py:51`; `app/core/tests/test_piramide_dos_juizes.py:66` |

RED, mutantes e suíte aguardam certificação pela sessão e pelo verificador **[nao verificado]**. [nao verificado]

**AVISO AO RONALD:** impacto esperado de zero colaboradores, zero minutos e nenhuma competência com valor alterado. `app/ponto/services/fechamento.py:1849,1868,2047`. Impacto efetivo em produção [nao verificado].

## 02/01 03:58 · sessao 3a3bae82e9f6 · - · - · origem=Ronald (tmux)

- **2153 — JA FAZ.** `folga` já pertence à faixa folga e tipo desconhecido gera recusa nomeada (`app/ponto/precedencia.py:76-109`). Medida de 17/12, 83/89 catalogados (`app/docs/BACKLOG.md:2153`). Teto zero.
- **2282 — LISTA AO DP.** Ainda pode tomar célula por outro vínculo (`app/ponto/portas/celula.py:359-381`), embora a juíza privilegie a geradora (`app/escala/alimentacao.py:248-306`). Peneira 19/12, novembro 2/54 e dezembro 3/31 (`app/docs/BACKLOG.md:2281`). Alteração exigiria ! e cruzaria o juiz registrado em `app/core/juizes.py:1343`.
- **2283 — JA FAZ / saldo FECHAR.** O sinal já usa invalidador que exclui competências guardadas (`app/escala/signals.py:138-154`, `app/ponto/services/fechamento.py:2118-2134`). Concorrência residual declarada, ocorrência [nao verificado]. Corte `app/docs/CORTES.md:1097`.
- **2291 — JA FAZ.** Razão individual e identidade da sobra em `app/escala/orfa_classe.py:78-122`, juiz dos abertos incluindo FT em `app/ponto/services/fechamento.py:1291-1297`, K6 e recusa automática em `app/ponto/portas/he.py:326-420`, vigia em `app/ponto/services/vigia_de_hora.py:23-123`. Pouso c45e9d33a documentado em `app/docs/CORTES.md:1020`. Contagens posteriores de dezembro e janeiro [nao medido]. Teto zero.

As consultas de leitura e exemplos foram encaminhados ao agente principal. Nenhuma alteração ou execução de teste. [nao verificado]

## 02/01 03:57 · sessao 234b86774d2d · ENTRADA-LOTE74-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/colaboradores/services/vinculo.py:146

**ENTRADA-LOTE74-0201.** Usei as 16 linhas do anexo raspado e a cópia disponível. O anexo físico e a confirmação do hash por Git ficaram [nao verificado]. Nenhuma suíte executada, nenhuma escrita. [nao verificado]

**Decisão comum:** menos de 10 pessoas afetadas, sem dinheiro errado exportado, leva à saída simples. Dependência de juiz em obra leva à dona. Teto de construção desta entrada = **0 voltas**. Alteração de escala, vínculo, migration, motor ou exportada exige `!`. CLAUDE.md:255-283; app/docs/LEIS.md:67,124,161.

**Cortes que seguram construção**
- 934 — QUARENTENA, interrompida, depende de desenho e DIFF. Corte de 28/10 define entidade, janela, exceção diária e isentos. app/docs/CORTES.md:855-859; app/docs/BACKLOG.md:934.
- 1322 — AUSENCIAS-UI, registrada em 30/12, libera construção só com outra palavra. **Autoriza abrir a AUSENCIAS-UI?** Conversão HEIC permanece dependente do rebuild e da O30-F3. app/docs/CORTES.md:713,4180; app/docs/BACKLOG.md:1322,2722.
- 1326 — mesmo corte de 30/12, item 5 do QUADRO-DAS-TELAS. **Autoriza abrir a UI-REGULARIZAR-FALA-A-LINGUA-DO-ADMIN?** Teto proposto quando liberada: duas voltas de tela. app/docs/CORTES.md:3075,4180.
- 1342 — seis leitores da DIA-DA-BATIDA guardados pelo corte ESMERIL-V2-DISPARO de 29/12. **Libera os seis leitores guardados depois da troca do motor?** app/docs/CORTES.md:3746-3758.
- O59 — hash por período livre depende do parecer jurídico. **O parecer autoriza gravar o hash desse espelho?** app/docs/BACKLOG.md:1542-1543.

**Medidas B — consultas propostas, somente leitura.** Resultados de ambas as competências **[nao medido]**. Para cada empresa `e` e `(m,a)` em `[(12,2026),(1,2027)]`, usar `i,f=janela_fechamento(m,a,e)`. Contagem `N(S)=(len({c for c,d in S}),len(S))` de pares distintos pessoa/dia. Janeiro tem observação parcial até 02/01. app/ponto/janelas.py:22-36,66-72.

- **B835:** `LogAuditoria.objects.filter(modelo='User',acao__in=['login','logout'],criado_em__date__range=(i,f)).exclude(ip=None).order_by('ip','criado_em').values_list('ip','acao','usuario_id','criado_em')`. Contar trocas entre usuários distintos no mesmo IP. Identificação do navegador e consumo do aviso inexistentes nessa trilha. Contagem exata da ocorrência [nao verificado]. app/core/models.py:349-373.
- **B934:** `S={(ch.colaborador_id,dia_do_chamado(ch)) for ch in qs_na_fila(agora=agora) if ch.colaborador.empresa_id==e.pk and ch.colaborador.isento_ponto and dia_do_chamado(ch) and i<=dia_do_chamado(ch)<=f}`. Estratificar por `modulo_origem`. Repetir para `PerguntaDisputa.objects.filter(colaborador__empresa=e,colaborador__isento_ponto=True,data_evento__range=(i,f))`, usando `p.viva`. app/chamados/models.py:51-115,3047-3056; app/chamados/services/painel.py:192.
- **B934 retorno:** `ChamadoColaborador.objects.filter(status_local__in=COBRANCA,silenciado_ate__lte=agora,colaborador__isento_ponto=False,colaborador__empresa=e)` comparado ao mapa de `particionar_verbos(qs,agora=agora)`. Para flag histórica, consultar `LogAuditoria.objects.filter(modelo='Colaborador',acao='editar',valor_depois__has_key='isento_ponto').order_by('objeto_id','criado_em','pk')`. Janelas manuais de quarentena [nao verificado]. app/chamados/services/verbos.py:43-51; app/colaboradores/views.py:200-224.
- **B1257:** `N({(p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f)).exclude(recusa_motivo='') if traduzir_recusa(p.recusa_motivo)[0]=='ABRE_TURNO'})`. Conta recusas gravadas. O contrafactual do plantio exige geometria depois de plantar e reverter, portanto não é mensurável exatamente nesta leitura. app/chamados/models.py:3195; app/chamados/services/passivo_validado.py:412-422,584-669.
- **B1259:** `N({(a.colaborador_id,d) for a in Ausencia.objects.filter(colaborador__empresa=e,status='aguardando_documento',data__lte=f) if not (a.documento_referencia or a).documento for d in dias_da_ausencia(a.tipo,a.data,a.data_fim,i,f)})`. Anexos concluídos: `LogAuditoria.objects.filter(modelo='Ausencia',acao='documento_anexado',criado_em__date__range=(i,f))`, ligar `objeto_id` à ausência. Tentativas HTTP falhas e origem APK [nao verificado]. app/ponto/models.py:777-840; app/ponto/services/ausencia.py:1231-1237.
- **B1300:** `N({(cid,d) for cid,_,ecs in vigencias_sobrepostas([e.pk]) for d in (i+timedelta(days=k) for k in range((f-i).days+1)) if sum(di<=d and (df is None or d<=df) for _,di,df in ecs)>1})`. app/colaboradores/services/vinculo.py:613-653; app/escala/models.py:1130-1136.
- **B1301:** `tenant_command censo_fase_12x36 --schema=<schema> --mes 12 --ano 2026 --min-plantoes 6`, repetir `--mes 1 --ano 2027`, sem opções de cura. Dias pelo juiz: `N({(c.pk,d) for c in Colaborador.objects.filter(empresa=e,escalas__tipo_escala__tipo_ciclo='12x36').distinct() for d in dias_de_fase_as_of(c.pk,e.pk,i,f,ate=date(2027,1,2))})`. Conferir cobertura da lavra antes de interpretar zero. app/ponto/management/commands/censo_fase_12x36.py:34-51,255-269; app/escala/services/fase_12x36.py:117-148,197-214.
- **B1306:** `q=ChamadoColaborador.objects.filter(status_local__in=VIVOS,colaborador__empresa=e)`; `mp=particionar_verbos(q,agora=agora)['mapa']`. Para `mp[ch.pk]=='cobrar'`, agrupar pares com `dia_do_chamado(ch)` na janela e pela resposta de `muda_a_folha(ch,cache=cache,excluidos=E)`. Sem data fica em grupo separado por `modulo_origem`. app/chamados/services/cobranca_folha.py:25-76; app/chamados/models.py:51-67.
- **B1309:** `r=fora_da_folha(e,m,a,agora=agora,com_motivos_por_dia=True); u=dias_que_seguram(e,m,a,hoje=timezone.localdate(agora))`. Por grupo `g`, `N({(l['colab'],d) for l in r['colabs'] if l['grupo']==g and l['colab'] in set(u['furo']) for d in l['datas']})`. app/folha/fora_da_folha.py:121-190,200-316.
- **B1322:** `N({(a.colaborador_id,d) for a in Ausencia.objects.filter(colaborador__empresa=e,data__lte=f,documento_referencia__isnull=True).exclude(documento='') if a.tipo_real=='heic' for d in dias_da_ausencia(a.tipo,a.data,a.data_fim,i,f)})`. Para a guia Dados, trocar o predicado por `a.tipo_real not in ('pdf',None) and '.pdf' in a.documento.name.lower()`. app/ponto/models.py:886-895.
- **B1326(1):** `N({(c.pk,t.data_turno) for c in Colaborador.objects.filter(empresa=e) for t in turnos_do_colab(c,i,f) if t.aberto and t.entrada and not t.saida})`. Estoque de turnos elegíveis para a ação. app/ponto/turnos.py:43,1993.
- **B1326(2–5):** `q=RegularizacaoItemBatida.objects.filter(regularizacao__colaborador__empresa=e,data__range=(i,f))`. Separar (2) `acao__in=['corrigir','remover']`; (3) `acao='adicionar',intervalo=False,hora_saida__lt=F('hora_entrada')`; (4) `Exists(DisputaSupervisao.objects.filter(colaborador_id=OuterRef('regularizacao__colaborador_id'),aberta_em__lte=OuterRef('regularizacao__criada_em')).filter(Q(fechada_em__isnull=True)|Q(fechada_em__gt=OuterRef('regularizacao__criada_em'))))`; (5) `regularizacao__status='aguardando'`. `N(set(q_filtrado.values_list('regularizacao__colaborador_id','data')))`. São candidatos de exposição, não prova de clique perdido. app/chamados/models.py:1987-2007,5499-5589.
- **B1342:** Percorrer `EscalaColaborador.objects.filter(colaborador__empresa=e,ativa=True,tipo_escala__isnull=False)`, `g=grade_da_celula(ec.colaborador,i,f)` e `ts=turnos_do_colab(ec.colaborador,i-timedelta(days=1),f)`. Para `x` em `g['dias']` de trabalho encerrado com `_teve_batida_na_ata(x,bool(g.get('isento_ponto')))`, contar pessoa/dia quando `realizado_do_dia(ec.colaborador,x['data'],livre=ec.tipo_escala._intervalo_livre(),previsto_min=int(x.get('minutos_previstos') or 0),turnos=ts,intervalo=ec.intervalo_do_dia(x['data'])).sem_turno`. Conferir totais em `bordas_do_realizado(e,i,f)`. app/ponto/services/bordas_realizado.py:23-89.
- **BO59:** `N({(c.pk,c.data_demissao) for c in Colaborador.objects.filter(empresa=e,data_demissao__range=(i,f)) if not RegistroPDFAuditavel.objects.filter(colaborador_id=c.pk,tipo=RegistroPDFAuditavel.ESPELHO_LIVRE,data_inicio=periodo_da_rescisao(c)[0],data_fim=c.data_demissao,arquivo_pdf__isnull=False,filtros_json__origem='rescisao').exists()})`. Hash ausente: mesmo universo com `hash_sha256__isnull=True`. app/colaboradores/models.py:327; app/relatorios/models.py:24-55.
- **B1512/1514/1516/1596:** instrumentos de desenvolvimento, sem população pessoa/dia nos modelos. Sonda mínima seria leitura dos estados de fabricação, `cadeia.done`, fila e história Git nas duas datas. Esses dados [nao verificado]. app/core/esteira_vigia.py:212,1137; bin/refabricar.sh:19; bin/tickets_placar.sh:26.

**Consolidação — A, situação atual e saída por item.** Exemplos sintéticos identificados como tais. Dia, horário ou ocorrência real ausentes do anexo ficam [nao verificado]. A coluna Linha refere-se a `app/docs/BACKLOG.md`.

| Linha | Item | Código, caso e medida histórica | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|---|
| 835 | Aviso | Risco de cookie sobreviver à troca. 27/12 12:03, não reproduzido. Número e horário do vazamento [nao verificado]. B835. | FECHAR | Sem ocorrência comprovada | app/core/views.py:82-91; app/core/respostas.py:184 |
| 934 | 1 Entidade | Viva, interrompida. Falta janela própria e escritor. migration exige `!`. | ESPERA ! | Desenho e DIFF pendentes | app/docs/CORTES.md:855 |
| 934 | 2 Juiz | Ainda usa véu individual. DIFF histórico de 29/10: oito itens sairiam. Cruza PIRAMIDE, CENTRAL e GESTAO-DE-CAMPO. | FATIA DE QUARENTENA | Unificar cobrança por pessoa e dia | app/chamados/services/painel.py:192-194; app/core/views_gestao_campo.py:186 |
| 934 | 3 Desarquivar | Levanta chamado individual. Escopo diário completo [nao verificado]. | FATIA DE QUARENTENA | Falta exceção diária com trilha | app/chamados/services/arquivo.py:140-215 |
| 934 | 4 Tela | Arquivamento por idade existe. Janela e lista de vigentes faltam. Cruza CENTRAL/supervisor. | FATIA DE QUARENTENA | Mesma porta do admin | app/chamados/views_arquivar.py:113-169 |
| 934 | 5 Isento | Sintético 02/01 10h, véu vencido dia 01 às 09h: badge 1, regra quarentena aberta = 0. B934. | ESPERA ! | Flag histórica e migração da janela | app/chamados/services/silencio_isentos.py:20-58 |
| 934 | 6 Desligamento | Filtro de isentos ainda pode incluir `desligamento_revisao`. | FATIA DE QUARENTENA | Exclusão já ordenada | app/chamados/services/silencio_isentos.py:20; app/docs/CORTES.md:855 |
| 934 | 7 Retorno | Sintético, mesmas datas, não isento: badge 1 e lista 0 após vencimento. Regra = ambos 1. Quatro históricos [nao verificado] hoje. | FATIA DE CENTRAL-DE-ACAO-LISTA-F5 | Lista e badge divergem | app/chamados/services/verbos.py:43-51; app/chamados/services/painel.py:355-362 |
| 1257 | Plantio | Fechada 22/10. Seis pessoas, 11 dias. Plantios 61→14, abono perdido 11→0. Fixture de 08/07 08:03: E solto recusado, S às 17:02 fecha. B1257. | JA FAZ | Reversão do ato inteiro pelo pareador | app/chamados/services/passivo_validado.py:584-669; app/chamados/services/materializacao.py:488-516 |
| 1259 | Anexar | Fechada 25/10. Porta existe. Em 18/10, quatro POSTs falharam para uma submissão. B1259. | JA FAZ | POST próprio de anexo | app/api/urls.py:83; app/api/views.py:3052-3110 |
| 1259 | i PWA | Exceção genérica ainda pode responder HTTP 200. Caso e dano atual [nao verificado]. | FECHAR | Sem recorrência medida | app/ponto/views.py:2773-2774; app/core/respostas.py:204-207 |
| 1259 | ii Recusas | Código de recusa possui trilha parcial. Contagem por tipo [nao verificado]. | FECHAR | Falta caso atual de anexo perdido | app/api/views.py:1891-1908 |
| 1300 | Escritor | Fecha anterior em D−1 e absorve posteriores. Linha 53 antiga agora é foto da trilha. | JA FAZ | Escritor de linha do tempo existe | app/colaboradores/services/vinculo.py:53,249-303,656-685 |
| 1300 | Repetição | Sintético 02/01 10h, ECs abertas de 22/12 e 29/12: tela responde já configurada, ficam 2; regra = 1. B1300. | FATIA DE ESMERIL-V2 | No-op pode impedir absorção | app/colaboradores/services/vinculo.py:146-171; app/colaboradores/views.py:520-528 |
| 1300 | Censo e constraint | Aguardando. Passivo zero em 30/09; 19 selos quebrados. EXCLUDE `NOT VALID` inviável. | ESPERA ! | Migration e censo de leitores | app/escala/models.py:1293-1317; app/colaboradores/services/vinculo.py:613-653 |
| 1300 | Adendo a | Wizard agora oferece vínculo que cobre dia errado. EC934, 21/07, em vez de 21/09. | JA FAZ | Leitor usa vigência do dia | app/escala/services/fase_na_tela.py:122-162 |
| 1300 | Adendo b–c | Aplicação histórica consta no BACKLOG. Hash e Pauta DP efetivos [nao verificado]. Setembro segue guardado. | ESPERA ! | Novo ato retroativo exige aval | app/docs/BACKLOG.md:1300; app/docs/LEIS.md:161 |
| 1301 | 1 Censo | Cinco passos históricos concluídos em 30/09. Censo existente por vínculo do dia. B1301. | JA FAZ | Paridade pela autoridade real | app/ponto/management/commands/censo_fase_12x36.py:123-244 |
| 1301 | 2 Cura | Risco residual: seis plantões 21–31/12, 06–18h, proposta oposta 100%, EC 5x2 posterior. Cura pode escolher tipo posterior. Regra manda proposta. Sintético. | ESPERA ! | Cura muda dado de escala | app/ponto/management/commands/censo_fase_12x36.py:403-428 |
| 1301 | 3 Propostas | Abaixo de critério vai à lista. Propostas de 30/09 aguardam aval. | LISTA AO DP | Decisão cadastral pendente | app/ponto/management/commands/censo_fase_12x36.py:255-269 |
| 1301 | 4 Setembro | Porta staff, uma pessoa, hash e trilha. | JA FAZ | Porta especial existente | app/ponto/portas/regen_exportada.py:93-106,186-218 |
| 1301 | 5 DIFF | Publicação histórica declarada. Números atuais [nao medido]. Cruza O280 pelo vínculo do dia. | ESPERA ! | Aplicação futura depende do DIFF | app/docs/BACKLOG.md:1301; app/ponto/calculador/cadastro.py:40 |
| 1306 | Cobrança | Fechada 28/09 17:2x. 1.116→322 chamados, 261→136 pessoas. Prévia e envio excluem sem data e competência paga. B1306. | JA FAZ | Mesmo juiz na prévia e envio | app/chamados/views_cobrar.py:173-237 |
| 1309 | Fora da folha | Fechada 30/09 17:3x. 314 históricos: A6/B176/C54/D78. Hoje também existe grupo E. B1309. | JA FAZ | Ferramenta lê juiz da retenção | app/folha/fora_da_folha.py:100-119,200-316 |
| 1309 | O que segura | Col900, 04/09, chamado 22785. Hora [nao verificado]. Ferramenta retorna dia, veredito, fio e ação. | JA FAZ | Lista ao DP já disponível | app/folha/fora_da_folha.py:327-390 |
| 1322 | 1 Histórico/lista | 30/09: 440 anexos, três HEIC, dois nomeados JPG. Histórico e lista corrigidos. B1322. | JA FAZ | Histórico lê conteúdo; lista abre arquivo | app/templates/ponto/partials/painel_ausencia.html:249-267; app/templates/ponto/ausencias.html:142-145 |
| 1322 | 1 Sobra guia Dados | HEIC nomeado `.pdf` pode ir a iframe. Regra = aviso e abrir/baixar. Cruza PILULA gaveta. | ESPERA PALAVRA | AUSENCIAS-UI somente registrada | app/templates/ponto/partials/painel_ausencia.html:110; app/docs/CORTES.md:4180 |
| 1322 | 2 Conversão | Entrada ainda renomeia HEIC sem converter. Bloqueio de decodificador medido em 30/09 13:1x; imagem atual [nao verificado]. | FATIA DE O30-F3 | Aguarda rebuild e liberação da fase | app/ponto/services/ausencia.py:893-927; app/docs/CORTES.md:713 |
| 1326 | 1 Ação | Painel cria lote vazio. Falta ação preenchida pelo turno sem saída. Col999, dia/hora [nao verificado]. B1326. | ESPERA PALAVRA | Tela registrada, cruza Resolver | app/chamados/services/resolver_caso.py:378-379; app/docs/CORTES.md:4180 |
| 1326 | 2 Linguagem | Ainda pede ID numérico de batida. Seleção pela lista do dia falta. | ESPERA PALAVRA | Mesma tela de regularização | app/templates/chamados/regularizacao_editar.html:43-63 |
| 1326 | 3 Meia-noite | Sintético 22/12 18h→23/12 06h: mesma linha grava S dia 22; regra = 23 às 06h. L085. | ESPERA PALAVRA | Corrigir data civil na entrada | app/chamados/services/regularizacao_ext.py:61-64,184-189 |
| 1326 | 4 Disputa | Aviso ocorre na materialização confirmada. Tela não antecipa aviso. | ESPERA PALAVRA | Avisar antes de confirmar lote | app/chamados/services/regularizacao_ext.py:117-126; app/chamados/views_regularizacao.py:64-73 |
| 1326 | 5 Estado | Já exibe aguardando confirmação do colaborador. Falta indicação literal no app. | ESPERA PALAVRA | Complemento da mesma tela | app/chamados/models.py:5501; app/docs/CORTES.md:4180 |
| 1342 | 1 Medida | 03/10: 122 dias, classes 30/61/31. Contador atual existe. B1342. | JA FAZ | Medição pela geometria | app/ponto/services/bordas_realizado.py:54-89 |
| 1342 | 2 Origem | Cura histórica fechada em 08/10. Novo dia com par e rótulo sem turno [nao verificado]. | JA FAZ | Realizado lê pareador | app/escala/utils.py:2234-2250 |
| 1342 | 3 Contador | Conta ata sem turno com predicado próprio de testemunha. | JA FAZ | Independente da soma removida | app/ponto/services/bordas_realizado.py:23-89 |
| 1342 | 4 Leitores | DIFF histórico publicado segundo BACKLOG. Censo de dezembro/janeiro [nao medido]. | FATIA DE O280 | Leitores atuais do motor | app/docs/BACKLOG.md:1342; app/docs/CORTES.md:3746-3758 |
| 1342 | 5 Soma | L102 manda palavra sem número na tela, L103 declara zero no fechamento. Implementado. | JA FAZ | Soma própria retirada | app/ponto/services/dia_decidido.py:231-241; app/docs/LEIS.md:130-131 |
| 1342 | 6 Placar | Verde 15/20 em 08/10. Hoje célula verde, turno vermelho por DIA-DA-BATIDA. Cruza PIRAMIDE/O280. | ESPERA PALAVRA | Seis leitores guardados por corte | app/core/contratos_estruturais.py:165-169,225-232; app/docs/CORTES.md:3746-3758 |
| 1512 | 1 Quarentena | Arquivada FEITA 18/12. Vermelho de 58min em 24/09. Hoje limiar 15min, dono, 48h e revigia. | JA FAZ | Guarda e prazo existem | app/core/esteira_vigia.py:1137-1178,1214-1243 |
| 1512 | 2 Relance | Segunda queda igual retorna 2 e registra causa. Inserção automática no BACKLOG [nao verificado]. | FECHAR | Instrumento arquivado | bin/refabricar.sh:39-46; app/docs/BACKLOG.md:1512 |
| 1512 | 3 Contador | Mede última cadeia rc=0, prevê push aos 60min. Execução atual [nao verificado]. | FECHAR | Instrumento arquivado | bin/alarme_sem_fatia.sh:70-105 |
| 1512 | 4 Fabricante | Seleção lê itens livres e ordem. Fabricante consta desligado desde 26/09. | FECHAR | Sem uso atual comprovado | bin/fabricante_alvo.py:304-325; app/docs/BACKLOG.md:2277 |
| 1514 | O34 a–c | Arquivada MORTA em 18/12. 24/09 23:5x, 11/14 caídas por âncora. | FECHAR | Escolhas de mecanismo superadas pelo arquivo | app/docs/BACKLOG.md:1514; app/docs/CORTES.md:1094 |
| 1516 | 1 Pronta | 25/09 07h, sete rc=1 de oito prontas falsas. Juiz hoje recusa rc=1. | JA FAZ | Juiz lê resultado da cadeia | app/core/esteira_vigia.py:244-261 |
| 1516 | 2 Enfileirar | Pacote verde aguardava 36h. Varredura chama juiz e verifica portão. | JA FAZ | Reentrada automática na fila | app/core/integrador_lote.py:513-557 |
| 1516 | 3 Trava A | Histórico 8→0. `fabricante.sh` ausente da cópia. | FECHAR | Fabricante desligado | app/docs/BACKLOG.md:1516,2277 |
| 1516 | 4 Push | Em 24/09 21h, rejeição marcava no ar. Hoje rc diferente de zero preserva a fila. | JA FAZ | Confere retorno do push | app/core/integrador_lote.py:728-748 |
| 1516 | 5 Alarme | Vigia gera alarme. Script antigo chama `ev.alarme`, definido internamente em `decidir`. Uso atual [nao verificado]. | FECHAR | Sem caso atual no instrumento | bin/esteira.sh:81; app/core/esteira_vigia.py:406,465 |
| 1516 | 6 Placar | Contador consulta juiz único. | JA FAZ | Contagem por pronta real | app/core/placar_tickets.py:56-88,218-224 |
| 1516 | 7 Selo | Comentário de `trava_teste.sh:11` deixa de acusar. | JA FAZ | Censo exclui comentário puro | bin/selo_espera_por_processo.sh:35-47 |
| 1516 | Filho fabricante seco | Seleção escalonada existe. Execução atual [nao verificado]. | FECHAR | Fabricante desligado | bin/fabricante_alvo.py:312-325; app/docs/BACKLOG.md:2277 |
| 1543 | O59 Emissão | Absorvida pela UI-RESCISAO, pousada. Fixture de 07/10 00h guarda PDF encerrado em 06/10. BO59. | JA FAZ | Emite e recupera documento gravado | app/folha/views_rescisao.py:359-383; app/folha/

[truncado em 20000 de 20711 caracteres]

## 02/01 03:57 · sessao 083489b3753e · ENTRADA-LOTE73-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/chamados/services/fila_por_causa.py:228

## Resultado da entrada

As onze linhas continuam no BACKLOG da cópia, em `app/docs/BACKLOG.md:3403-3413`, duas linhas antes da numeração do anexo.

O dado raspado não contém contagens de produção. Impacto em 12/2026 e 01/2027 permanece [nao medido]. Os exemplos abaixo são casos hipotéticos derivados do código.

**Corte vigente:** PIRAMIDE-VOLTA-3112-0750 autoriza leitura e mantém a P4 fechada. Consertos esperam nova palavra do Ronald. PIRAMIDE-SEM-DATA-3112-1520 retirou somente a espera de 05/01 para a P3. `app/docs/CORTES.md:4693-4714,4828-4832`.

## Os onze lugares

**FERI-01 — LISTA AO DP.** Regra própria viva. Em 25/12/2026, plantão previsto 08h–20h, sem batidas, com os dois plantões vizinhos cumpridos, o sistema manda 1 dia para `feriado_nao_lido`. O juiz mantém trabalho previsto e a gaveta correta é `dia_sem_declaracao`. `app/chamados/services/fila_por_causa.py:97-103,228-248`, `app/ponto/precedencia.py:443-471`, `app/core/juizes.py:323`.
- A família já recebeu saída de lista ao DP em 01/01 às 09h14. Cruza PIRÂMIDE pela precedência. Teto de construção 0 até autorização. Autoriza corrigir a gaveta pela resposta do juiz se a medida confirmar impacto? `app/docs/BACKLOG.md:1143`, `app/docs/CORTES.md:4703`.

**FERI-02 — JA FAZ.** O trecho permanece como aviso. A dobra pergunta `_feriado_dobra_no_dia`. Em 25/12, 08h–12h, ciclo 12x36 sem cláusula concedente, sistema e juiz dão 0 minutos de dobra. A antiga condição isolada daria 240. `app/ponto/motor_calculo_v2.py:1028-1048,3561-3578,3830-3858`.
- Medida antiga de 14/09: zero vínculos 12x36 nessas bases. Cruza O280. Teto 0, qualquer alteração no V2 exige `!`. `app/core/juizes.py:511`, `CLAUDE.md:193-195`.

**FERI-03 — JA FAZ.** O comentário antigo sobre a Súmula 146 continua, mas o cálculo consulta o juiz. Em 25/12, 08h–12h, 6x1, ambos dão 240 minutos de dobra. No 12x36 sem cláusula, ambos dão 0. `app/ponto/motor_calculo_v2.py:3741-3755`, `app/docs/LEIS.md:120` (L-086 emendada).
- Cruza O280 no V2. Teto 0. Mudança exige `!`. `CLAUDE.md:193-195`.

**FERI-04 — JA FAZ.** Absorvido na emissão que lê a rubrica classificada no mensal desde a competência 11/2026. O ramo histórico ainda compara literalmente `12x36`, equivalente ao conjunto do juiz. Em 25/12, 08h–12h, 12x36 sem cláusula: 0 horas de dobra em ambos. `app/folha/export.py:444-458,500,1267-1273`, `app/ponto/motor_calculo_v2.py:4118`.
- Medida de 19/10, competência 10: 609 fechamentos, 41 ciclos corrigidos, zero TXT alterado. Teto 0. Exportação entregue exige `!` para alterar gravado. `app/folha/export.py:412-416`, `CLAUDE.md:193-195`.

**FERI-05 — JA FAZ.** Ainda compara o literal `12x36`. A resposta coincide com `CICLOS_FERIADO_SIMPLES`. Em 25/12, 08h–12h, ambos concedem 240 minutos de dobra quando a cláusula CCT concede, zero quando não concede. `app/core/regua_cct.py:510-512,545-547`, `app/ponto/motor_calculo_v2.py:4118-4189`.
- Cruza diretamente o motor novo, que lê a mesma régua. Teto 0. Eventual unificação pertence à O280. `app/ponto/calculador/cadastro.py:85-87`, `app/ponto/calculador/regras.py:333-341`.

**FERI-06 — ESPERA PALAVRA.** A caixa grava `Ausencia.hora_extra_100`, campo sem leitor de cálculo. Em 01/01, 06h–18h, 12x36 sem cláusula concedente, caixa marcada grava `True`, juiz responde `False` para dobra. O pagamento errado [nao verificado]. `app/ponto/views.py:2562,2614`, `app/ponto/models.py:803`, `app/core/juizes.py:515`.
- Em 22/09 ficaram três opções para Ronald, inclusive retirar a caixa. Resposta posterior [nao verificado]. Cruza PILULA pela gaveta de ausência no mesmo arquivo. Teto 0 até palavra. Autoriza retirar a caixa sem efeito, preservando a coluna? `app/docs/RELATO-ARQUIVO.md:16295`, `app/ponto/views.py:2108`, `app/docs/CORTES.md:4848`.

**FERI-07 — JA FAZ.** A função isolada repete a aritmética sem clamp. Em 28/12, 09h, corte bruto 31, daria 12/2026, contra 01/2027 do juiz. Os três chamadores reais recebem corte normalizado 28 e dão 01/2027. `app/chamados/management/commands/arquivar_competencia_encerrada.py:75-78,178-187,234,255,283`, `app/ponto/janelas.py:48-75`.
- Cruza PIRÂMIDE pelo juiz da competência. Nenhuma cura necessária na porta examinada. Teto 0. `app/core/juizes.py:325,516`.

**FERI-08 — FECHAR.** Com empresa, consulta o juiz. Sem empresa, usa corte comum ou mês civil explicitamente rotulado. Em 02/01, 09h, ausência de 27/12 numa empresa de corte 21: agregado civil conta 0, competência da empresa conta 1. A distinção está prevista na lei viva. `app/api/views_mensageria.py:728-770,892-946`, `app/docs/LEIS.md:186`.
- Existe borda adicional: corte bruto 0 produz corte 2 no agregado e 21 pelo juiz. Caso real [nao verificado]. A consulta por empresa já existe. Cruza PIRÂMIDE em `app/ponto/turnos.py:3602` e `app/ferias/services.py:243`. Teto 0. `app/ponto/janelas.py:36-63`.

**FERI-09 — FECHAR.** Cópia viva no cadastro. Em 02/01, 10h, POST com corte 0 grava 2; juiz devolveria 21. O dia 02/01 passaria de competência 01/2027 para 02/2027. O formulário aceita 1–28 e a porta protege competências entregues. `app/colaboradores/views.py:602-606`, `app/ponto/janelas.py:48-75`, `app/templates/colaboradores/empresa_form.html:53-55`, `app/colaboradores/services/estrutura.py:30-61`.
- Cura descrita em 24/09, dano em produção [nao verificado]. Cruza PILULA no mesmo arquivo de Editar colaborador. Teto 0. `app/docs/RELATO-ARQUIVO.md:16280`, `app/colaboradores/views.py:1513`.

**FERI-10 — JA FAZ.** O SLA da tela e o cron consultam `prazo_estourou`. A linha censada conta o cartão Backlog +7d. Em 02/01, 10h, justificativa `esqueci_entrada` pendente desde 31/12 às 10h: SLA estourado 1, backlog 0, ambos corretos. `app/ponto/views.py:1748-1768`, `app/ponto/catalogo/justificativas.py:21-41`, `app/templates/ponto/fila_justificativas.html:52-55`.
- A cura de 23/09 deixou deliberadamente o indicador separado. Cruza o arquivo da PILULA. Teto 0. `app/docs/RELATO-ARQUIVO.md:16362`, `app/ponto/views.py:2108`.

**FERI-11 — ESPERA PALAVRA.** Regra própria ainda viva, inclusive com hora UTC. Em 25/12/2026 às 10h local, disputa com 240 minutos de atraso, N4 responde 1 e deveria responder 0 se feriado nacional cadastrado. Em 28/12 às 16h local, dia útil, responde 0 e deveria responder 1. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-33,166-180`, `app/config/settings/base.py:95-97`.
- Confirmei a cura descrita em 24/09: hora local e `eh_feriado` nacional. A cópia pronta do lote 3 [nao verificado]. F9 permanece SEM_JUIZ. Teto 0 até palavra. Autoriza integrar essa cura à PIRÂMIDE? `app/docs/RELATO-ARQUIVO.md:16279`, `app/core/juizes.py:378,520`, `app/docs/CORTES.md:4703`.

## Sondas de leitura

Todas abaixo são consultas propostas, sem execução. Para cada competência `(12,2026)` e `(1,2027)`, contar `len({cid for cid,dia in P})` pessoas e `len(P)` pares distintos pessoa-dia. A competência do dia sai do fim retornado por `janela_atual(dia,colaborador.empresa)`. `app/ponto/janelas.py:66-75`.

- **01.** `p=particionar()`; selecionar `c` em `p['gavetas']['feriado_nao_lido']`, `d=p['dias'][c.pk]`, com `fatos_do_dia(c.colaborador,d)['fatos']['feriado_so_no_pagamento']`. Projetar `(c.colaborador_id,d)`. `app/chamados/models.py:52-66`, `app/chamados/services/fila_por_causa.py:139-203`, `app/ponto/precedencia.py:492-496`.
- **02–05.** Universo comum `Q=DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor',horas_trabalhadas__gt=0).select_related('colaborador')`. Por linha `r`, obter `ec=vinculo_do_dia_carregado(r.colaborador_id,r.data)`, sua `tipo_escala` e motor mediante `get_motor_cct` com `feriados_do_colab`. `app/ponto/models.py:341-360`, `app/escala/alimentacao.py:309`, `app/core/regua_cct.py:515-547`.
- **02.** Em `Q`, restringir a `MotorTurnoPartido` e `MotorComercial`; comparar `_feriado_dobra_no_dia(r.data)` com `M.eh_feriado(r.data) and M.feriado_em_dobra`. Contar diferenças. `app/ponto/motor_calculo_v2.py:1048,3561,3830`.
- **03.** Mesma consulta de 02, somente `MotorComercial`. `app/ponto/motor_calculo_v2.py:3748`.
- **04.** Em `Q`, selecionar `horas_extras_100_feriado__gt=0` e `_feriado_no_mensal(m,a,r.colaborador.empresa_id)==False`. Comparar o resultado de `_ciclo_do_colab(r.colaborador,m,a)=='12x36'` com pertinência a `CICLOS_FERIADO_SIMPLES`. `app/folha/export.py:402-458,1267-1273`.
- **05.** Em `Q`, comparar `ciclo=='12x36'` com `ciclo in CICLOS_FERIADO_SIMPLES`, mantendo a cláusula `regua_para(r.colaborador,r.data,tipo_ciclo=ciclo)['feriado_12x36_em_dobra']` igual nos dois lados. `app/core/regua_cct.py:361,510-512`.
- **06.** `Ausencia.objects.filter(hora_extra_100=True,colaborador__empresa=e)`; expandir `tipo,data,data_fim` com `dias_da_ausencia` dentro de `janela_fechamento(m,a,e)`. Conta exposição à caixa sem efeito. `app/ponto/models.py:774-805`, `app/ponto/turnos.py:3056-3073`.
- **07.** `v=list(qs_vivos().filter(silenciado_ate__isnull=True))`; `ds=dias_do_fato(v)`. Para cada chamado, usar `ds[c.pk]` se `Command._regra_de_corte(c)=='dia'`, senão `timezone.localdate(c.criado_em)`. Comparar `Command._competencia(d,_corte_da_empresa(c.colaborador.empresa))` ao mês/ano do juiz. `app/chamados/models.py:52,82,105`, `app/chamados/management/commands/arquivar_competencia_encerrada.py:99-126,178-187`.
- **08.** `cs=set(Empresa.objects.filter(ativa=True).exclude(dia_inicio_competencia__isnull=True).values_list('dia_inicio_competencia',flat=True))`. Comparar `janela_fechamento(m,a,e)` com `periodo_apuracao(m,a,next(iter(cs)))` se corte único, senão mês civil. Fazer diferença simétrica dos pares retornados por `ausencias_do_dp` e `comecam_entre`, filtrados por empresa. Expandir ausências por `dias_da_ausencia`. `app/colaboradores/models.py:40-46`, `app/ponto/turnos.py:3602-3653`, `app/ferias/services.py:243-253`.
- **09.** Triagem `CelulaDia.objects.filter(colaborador__empresa__dia_inicio_competencia__in=(0,2))`, recortada por competência, com `(colaborador_id,data)`. O POST 0 original foi perdido na normalização; contagem exata dos afetados históricos [nao verificado]. `app/escala/models.py:1982-1993`, `app/colaboradores/services/estrutura.py:102-104`.
- **10.** `Justificativa.objects.filter(status='pendente').select_related('colaborador__empresa')`. Comparar `timezone.localdate(j.criado_em)<=hoje-timedelta(days=7)` e `prazo_estourou(j,hoje)`. Projetar `(j.colaborador_id,j.data_turno)`. Mede diferença entre indicadores. `app/ponto/models.py:162-205`.
- **11.** `ChamadoColaborador.objects.filter(area='supervisao',modulo_origem='disputa_supervisao',contexto_json__has_key='escalado_n4_comercial')`. Converter o carimbo para hora local, selecionar dia fora de `seg-sex, 08h–18h, sem feriado nacional`, agrupar pessoa e dia. Push atrasado sem carimbo histórico [nao verificado]. `app/chamados/models.py:52-83`, `app/core/feriados.py:101-105`.

## Fecho

| BACKLOG (anexo) | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 3405 | FERI-01 | LISTA AO DP | Gaveta errada; família já encaminhada ao DP | `app/docs/BACKLOG.md:1143` |
| 3406 | FERI-02 | JA FAZ | Dobra consulta o juiz | `app/ponto/motor_calculo_v2.py:3561` |
| 3407 | FERI-03 | JA FAZ | Comentário antigo, cálculo unificado | `app/ponto/motor_calculo_v2.py:3748` |
| 3408 | FERI-04 | JA FAZ | Emissão lê rubrica mensal | `app/folha/export.py:455` |
| 3409 | FERI-05 | JA FAZ | Predicado equivalente ao juiz | `app/core/regua_cct.py:510` |
| 3410 | FERI-06 | ESPERA PALAVRA | Decisão pendente sobre caixa sem efeito | `app/docs/RELATO-ARQUIVO.md:16295` |
| 3411 | FERI-07 | JA FAZ | Chamadores normalizam o corte | `app/chamados/management/commands/arquivar_competencia_encerrada.py:75` |
| 3412 | FERI-08 | FECHAR | Recorte disponível; dano não comprovado | `app/docs/LEIS.md:186` |
| 3413 | FERI-09 | FECHAR | Divergência restrita a POST inválido | `app/docs/RELATO-ARQUIVO.md:16280` |
| 3414 | FERI-10 | JA FAZ | SLA já unificado | `app/ponto/views.py:1748` |
| 3415 | FERI-11 | ESPERA PALAVRA | Cura descrita; P4 fechada | `app/docs/CORTES.md:4693-4703` |

**Nenhuma obra independente abre.** Não há pedido de construtor a emitir pela ENTRADA-DE-OBRA. `CLAUDE.md:255-283`.

## 02/01 03:57 · sessao 2201ec165dea · ENTRADA-LOTE75-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: bin/arvore_do_push.sh:99, app/docs/BACKLOG.md:2277

**ENTRADA-LOTE75-0201 — 02/01/2027.** Usei o anexo incorporado ao pedido. O arquivo separado e os metadados Git não estavam disponíveis. Conferência independente do hash [nao verificado].

**Regra geral:** cadastro e batida vão ao admin, divergência exportada ao DP, obra dependente integra sua dona. Motor, exportada, escala e vínculo exigem `!`. Teto de novas voltas deste lote: zero. CLAUDE.md:255-283, app/docs/LEIS.md:67,124,160, app/docs/CORTES.md:1208.

**Convenção das sondas B:** executar separadamente para `(mes,ano)=(12,2026),(1,2027)`, por empresa, com `ini,fim=janela_competencia(emp,mes,ano)`. Para cada conjunto `S` de pares `(colaborador_id,data)`, contar `len({c for c,d in S})` pessoas e `len(set(S))` dias-colab. Usar horário local. Nenhuma consulta executada. Resultados atuais [nao medido]. app/folha/export.py:51, CLAUDE.md:127.

### Leitura dos 17 registros

- **O99 (1)** — Cadastro fechado em 16/11. Em 30/09, 7 pessoas/84 dias: 61 células certas com template errado, regenerar fabricaria 300 minutos de atraso/dia; 10 regeneráveis, 13 sem batida. Dias e horários individuais [nao verificado]. Lista admin, 61 esperam `!` para vínculo. B: `python manage.py censo_col900 --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem `--json`. Cruza PIRÂMIDE e AEJ pelo vínculo/célula. app/docs/BACKLOG.md:1451, app/ponto/management/commands/censo_col900.py:66-175.
- **O99 (2),(4)** — Cura S84 aplicada 30/09 19:2x: 114 batidas/12 pessoas, 65h de folga trabalhada retiradas, 9 inconsistências a menos; FOLGA zerada no escopo. Restaram 536 TRABALHO, 243 SEM CÉLULA, 40 SEM TURNO. B: `S={(i['colaborador_id'],i['dia']) for i in classificar() if i['competencia']==comp and i['classe']==classe}`, usando `ponto.services.passivo_s84`. SEM TURNO sem competência fica separado. Marcação visível atual [nao verificado]. app/docs/BACKLOG.md:1451, app/ponto/services/passivo_s84.py:38-106.
- **O99 (3)** — DIFF, reversão e prova registrados no ato de setembro. A lei atual L-113 permite recalcular; o TXT anterior permanece guardado. Os 333 da S5b seguem sem causa provada. Sem novo apply. app/docs/BACKLOG.md:1451, app/docs/LEIS.md:160, app/ponto/services/fechamento.py:1910-1943.
- **O100** — Já faz nome canônico, versão vigente, histórico, hash e Haiku. A regra da tela mudou em 29/12: agora permite consultar tentativas. B: `L=ExportacaoDominio.objects.filter(empresa=emp,mes=mes,ano=ano)`; selecionar registros com `nome_arquivo!=nome_canonico(emp,mes,ano)` ou `hash_sha256!=hash_do_txt(conteudo)`; contar participantes distintos em `ExportacaoDominioParticipante.objects.filter(arquivo_id__in=ids)`. Dias individuais do TXT mensal [nao verificado]. Caso horário/número de erro atual [nao verificado]. app/folha/export.py:597,631, app/folha/models.py:106,160,248, app/folha/haiku_export.py:59-158, app/docs/CORTES.md:3839-3847.
- **O131** — Fechada 03/10 06:12: 533 ativos, 64 turnos abertos, resultado igual. RED: candidato alheio 7 entrava em `[1,7]`, correto `[1]`. Hoje plural agrupa pelo proprietário e singular delega. B: por dia, `L=escalas_do_periodo_por_colab(ids,d,d,mais=geradoras)`; contar `(cid,d)` onde `any(e.colaborador_id!=cid for e in L.get(cid,()))`. Comparar ainda `turnos_abertos_de(ids,t)[cid]` com `turno_aberto_de(cid,t)`, às 12h locais. Cruza PIRÂMIDE. app/docs/BACKLOG.md:1603, app/escala/alimentacao.py:111-195, app/ponto/turnos.py:2557-2584.
- **O141 K1** — Curado 12/10. Botão, aprovação individual e TXT leem `classificar_export`. B: `A={i['colaborador_id'] for i in classificar_export(emp,mes,ano) if trava in i['travas_aprovacao']}`; por `turno_aberto`, contar os respectivos `t.data_turno` de `turnos_do_colab(c,ini,fim)` com `t.aberto`. Conta vazia e âncora são causas de cadastro. Horário e dano atual [nao verificado]. app/ponto/views.py:1191-1205,1321-1338,1557-1567, app/folha/views.py:262-302.
- **O141 K4/K6** — Conforme L-113. Recalcular usa sua porta, competência entregue lê TXT vigente. B: `x=marcos_da_competencia(emp.pk,mes,ano)` e `S=CelulaDia.objects.filter(colaborador__empresa=emp,data__range=(ini,fim)).values_list('colaborador_id','data')`, estratificando `x['trancada']` e `x['exportada']`; exposição, não dano. Cruza PIRÂMIDE/fechamento. app/ponto/services/fechamento.py:654-731,1910-1943, app/folha/export.py:731-804, app/docs/CORTES.md:1225-1230.
- **O160 (a),(b)** — Já faz as duas guardas. Em 03/10 20:25:09–20:25:33 houve 502, cinco workers, aproximadamente 30s. Hoje conflito recusa antes da migration e casca importa ambos URLconfs. B: `git ls-files -u -- app` e `rg -n '^(<<<<<<< |>>>>>>> )' app -g '*.py' -g '*.html'`; pessoas/dias atingidos não recuperáveis pelo dado. L-107. bin/deploy.sh:101, bin/arvore_sem_conflito.sh:19-35, bin/prova_de_casca.py:53-85, app/docs/BACKLOG.md:1633.
- **O166** — Já faz papel prazo. Registro histórico de 27 varreduras, tupla atual zero. B: `len(juizes_por_varredura())`; métrica de rotinas, sem dimensão pessoa/dia. Exemplo de erro atual [nao verificado]. L-101, corte de 03/10 cumprido. app/config/crons.py:2193-2258,2520-2529, app/docs/LEIS.md:129,203, app/docs/CORTES.md:743.
- **O168 (1),(2)** — Gate ainda específico de `disputa_supervisao`; sem caso novo do legado. Retenção por tranca permanece, quatro casos históricos, lista vazia em 20/12. B1: chamados vivos com disputa vinculada, `not ch.tem_guarda_de_conversa_no_reconciliar()` e `perguntas_que_seguram_csf(ch)`; contar pelo `dia_do_fato(ch)`. B2: `competencia_trancada.medir(emp.pk,mes,ano)['decidir_pelo_dp']`, consultar `PerguntaDisputa` pelos IDs, campos `colaborador_id,data_evento`. app/chamados/models.py:755-765,3047-3077, app/ponto/supra_juiz.py:759,785, app/chamados/services/competencia_trancada.py:66-139.
- **O168 (3)** — L-130 resolveu o critério: texto e instante são exigidos pelo juiz. B: `PerguntaDisputa.objects.filter(data_evento__range=(ini,fim),respondida_em__isnull=True)` e `not texto_vazio(p.resposta_colab)`; contar `(p.colaborador_id,p.data_evento)`. Caso atual [nao verificado]. app/docs/LEIS.md:153, app/chamados/models.py:3520, app/chamados/juizes.py:1772.
- **O168 (4)** — Fix A permanece. Caso 29/11, col566, chamado 42052, justificativa 3938: rejeição automática merece aviso antes do executar. Horário [nao verificado]. B: chamados vivos de `FURO_MODULES`, célula do `dia_do_fato(ch,fortes=True)`, selecionar `pode_executar_csf(ch,cel,agora=agora,janelas_regen=lambda:janelas_de_regeneracao(ch.colaborador_id)) and pendentes_do_vinculo([ch])`. Contar pessoas/dias. app/docs/BACKLOG.md:1642, app/chamados/reconciliador.py:657-663,1813-1846, app/ponto/services/justificativa.py:501-531.
- **O168 (5)-(8)** — Função morta retirada em 17/12; referência antiga documental; aval do item 4 registrado no relato, linha própria em CORTES [nao verificado]; juiz registrado e citado no mapa. Sonda documental: `rg -n 'pais_segurados_pela_conversa|desligamento.py:141|O168-ITEM4-FORA-POR-NOME|respostas_sem_veredito' app`. Sem medida de pessoas/dias. Cruza PIRÂMIDE se tocar autoridades. app/chamados/juizes.py:3041, app/docs/CORTES.md:880, app/docs/RELATO-ARQUIVO.md:46406, app/core/juizes.py:319, app/docs/JUIZES.md:118.
- **O170 C1/C2** — Absorvida. Quatro admins somente leitura; `abrir` usa transação e trava por pessoa. B2: agrupar chamados por `colaborador_id,modulo_origem,subcategoria,celula_id`, ordenar `criado_em`, selecionar pares separados por até 1s e contar pelo `dia_do_fato`. É suspeita de duplicação. app/ponto/admin.py:38, app/escala/admin.py:32, app/colaboradores/admin.py:58,73, app/chamados/models.py:930-1005.
- **O170 C3/C4/D** — Cartório precede reconciliador; outbox separa processamento. A migração posterior absorveu os 12 ganchos, cuja ordem individual [nao verificado]. B: `EventoCelula.objects.filter(data__range=(ini,fim),processado_em__isnull=True).values_list('colaborador_id','data').distinct()`. Em 04/10: clusters vivos >14d=0, CSF retratado=5, degrau 2=0/1298, intervalo pendente=0/568. Cruza AEJ/models e PIRÂMIDE. app/docs/BACKLOG.md:1644,1725, app/ponto/signals.py:169,246-257, app/escala/models.py:2149-2175, app/docs/CORTES.md:858,1094.
- **O176** — Critério frágil continua: outro commit com mesmo rótulo retorna `True`. Em 04/10 02:5x havia 26 títulos TICKETS, 47 rótulos de pacotes e zero liberações indevidas. Decisão posterior de 20/11 mantém opção A; volta à pauta quando fabricante religar. Texto do item 6 em CORTES [nao verificado]. B: comparar `ja_esta_no_git(d,titulos)` com arquivos `declarados(d)` e conteúdo do commit; identidade inequívoca ainda [nao verificado]. Sem dimensão pessoa/dia. app/core/esteira_vigia.py:273-319, bin/fabricante_alvo.py:141-168, app/docs/BACKLOG.md:1650,2277.
- **O190** — Achado permanece, maior que o descrito: nesta cópia a porta do núcleo não existe e o archive extrai somente `app`. Os 515 testes dizem respeito à raia cert-ast, fechada naquela raia. B: `rg -n 'suite_nucleo|mensageria|LABELS=' bin/vigia_arvore.sh bin/arvore_do_push.sh bin/regua.sh bin/pre-push.sh`. Dano de produção [nao medido]. Fechar independente; eventual retorno pertence à porta do núcleo. L-105, instrumento próprio. app/docs/BACKLOG.md:1353,1664, bin/arvore_do_push.sh:99-103, bin/vigia_arvore.sh:75-91, app/docs/CORTES.md:745.
- **O191 (a),(b),(c)** — Pousada 05/10, 88 dias, 15 mudariam, 73 permaneceriam, TXT 09 intacto. Hoje sem turno aparece palavra e zero declarado. Exemplo col250, 29/09: E 02:00:10, S 06:00:15 na madrugada seguinte, o zero antigo virou 240min pela cura da geometria. B: `G=montar_grade_prevista_periodo_por_turno(c,list(batidas_apuraveis(c)),dias=(fim-ini).days+1,ref=fim,agora=agora)`; contar dias `g['realizado_sem_turno'] is True and g['minutos_realizados']!=0`, data `fim-timedelta(days=i)` para cada `i,g` em `enumerate(G['dias'])`. Cruza PIRÂMIDE e calendário PILULA. app/docs/LEIS.md:130-131, app/escala/utils.py:2230-2248, app/escala/tests/test_montador_realizado_pela_autoridade.py:175-205, app/ponto/services/dia_decidido.py:232-241.
- **O193** — Já faz. Em 01/10 16:00, segunda ocorrência acionava cura apesar da pausa com dono; zero reversões. Hoje `decidir` consulta a mesma variável e encerra o alarme. B: conferir ocorrências `vigia_sem_efeito` e `cura_sem_efeito` no histórico de instrumentos, [nao medido]; sem modelo pessoa/dia. L-062/L-079. app/core/esteira_vigia.py:521-535,589-601, app/docs/BACKLOG.md:1667.
- **O207 (1),(2)** — Pousada 10/10. Col948, 05/10 10:41, início declarado 28/09, previsão de furos 3→1. A terceira opção funciona sem depender de batida. B: por pessoa `dias_de_fase_as_of(c.pk,c.empresa_id,ini,fim)`; contar dias devolvidos. app/colaboradores/views_fase.py:79-98, app/escala/services/fase_12x36.py:117-143, app/docs/CORTES.md:749, app/docs/LEIS.md:162.
- **O207 (3),(4)** — Piso vigente; tranca administrativa deixou de impedir cadastro por corte posterior. Mesma fase, âncora e data retornam `no_op`. B: `EscalaColaborador.objects.filter(colaborador__empresa=emp,data_inicio__range=(ini,fim)).values('colaborador_id','data_inicio','tipo_escala_id','data_ancora_colaborador').annotate(n=Count('pk')).filter(n__gt=1)`; intenção de tentativa não persistida [nao verificado]. app/colaboradores/services/vinculo.py:75-118,149-166, app/escala/models.py:1248-1278, app/docs/CORTES.md:856.
- **O207 (5),(6)** — Sobreposição encerra D−1; exemplo ec1228 terminava 30/09, novo desde 28/09, correto 27/09. Guarda de célula lavrada continua e informa dias barrados. B: por dia `EscalaColaborador.objects.filter(colaborador__empresa=emp).filter(q_vinculo_cobre_a_data(d)).values('colaborador_id').annotate(n=Count('pk')).filter(n__gt=1)`; para guarda, `competencia_fechada_para_celula(emp.pk,mes,ano,c.pk)`, universo potencial. Cruza Editar colaborador/PILULA, PIRÂMIDE e dado de vínculo; novo apply exige `!`. app/colaboradores/services/vinculo.py:263-304,370-386, app/ponto/portas/celula.py:497-505, app/escala/alimentacao.py:235-245.
- **O215** — Arquivada SEM PROVA 18/12. Col382, 20/09 versus 21/09, 389min e rubricas de hora zero; horário [nao verificado]. B: `F=recalcular_fechamento_mes(mes,ano,empresa_id=emp.pk,somente_leitura=True,retornar_objeto=True,calcular_devido=True)`; `l,ids=montar_linhas_export(emp,mes,ano,fechamentos=list(F.values()))`; comparar `agregar_export_dominio(l)` e conteúdo da exportação vigente pela mesma função. Dias de rubricas mensais [nao verificado]. Retorna somente com caso real; cruzaria PIRÂMIDE/fechamento. app/docs/BACKLOG.md:1686, app/docs/CORTES.md:1094, app/ponto/services/fechamento.py:654-681, app/folha/export.py:371,871-941.
- **O217** — Absorvida pela O218, pousada. Col146, 28/09 21:30–06:31, 0→541min; 29/09 21:25–06:30, 894→545min. Sombra 07/10 18:45 estabilizou na segunda leitura. Hoje pareador recebe ata da montagem corrente. B: `G=grade_espelho_janela(c,list(batidas_apuraveis(c)),ini,fim,agora=agora)`; comparar `CelulaDia.ata['minutos_realizados']` com `G['dias'][índice]`, por data. Contar divergentes; ponto fixo estrito requer bateria em sombra. Cruza PIRÂMIDE/turnos e calculador. app/docs/BACKLOG.md:1405,1688, app/escala/utils.py:2034-2078,2521-2541, app/ponto/tests/test_bateria_lavratura.py:153-214.
- **O249** — Absorvida pela O258; corte corrigido em 12/10 20h, juiz nasceu e ambas portas delegam. Retratação automática retirada posteriormente. B: para cada pessoa, `pares_relampago(c,fim,(fim-ini).days)` filtrando `par_completo(c,E,S,agora=agora,com_dia=True)==d`; unir dias de `varrer_pares_embutidos(c,fim,(fim-ini).days,agora=agora)`. Caso individual, horário e dano atual [nao verificado]. Cruza PIRÂMIDE/turnos. app/docs/CORTES.md:754,758, app/core/juizes.py:248-253, app/ponto/management/commands/detectar_par_relampago.py:18,153-218,245.
- **O263** — Fechada 13/10. Escritor único desconta intervalos nos três motores e na HE noturna. Col843, 26/08, E18:55/S23:00/E00:00/S07:00 mantém 359,41min noturnos. Oráculo: 191 elegíveis, 190 dentro de 0,05h, uma divergência. B: por pessoa `R=autoridade_do_periodo(c,ini,fim,competencia=(ano,mes))`; para cada `p` em `periodos_do_resultado(R.resultado,ft=False)`, selecionar motor comercial/partido e intervalo noturno positivo, comparar noturno do período com `calcular_noturnas(p.efetivo_entrada,p.efetivo_saida,p.intervalos_do_motor)`. Conferir valores gravados em `DiaPago`, versões `motor/oraculo`, por `colaborador_id,data`, campos `horas_noturnas,horas_extras_50_noturna,horas_extras_100_noturna`. Cruza O280/calculador; motor exige `!`. app/ponto/motor_calculo_v2.py:442-480,1100-1158,3279,3386,3739, app/ponto/calculador/regras.py:66-89, app/ponto/models.py:341-358, app/docs/BACKLOG.md:1767.

### Fecho

| BACKLOG.md | Item | Saída | Motivo | Prova |
|---:|---|---|---|---|
| 1451 | O99.1 | LISTA AO DP | Dado de cadastro | app/docs/LEIS.md:124 |
| 1451 | O99.1 — 61 dias | ESPERA ! | Vínculo exige autorização | app/docs/BACKLOG.md:1451 |
| 1451 | O99.2 | JA FAZ | Cura S84 aplicada | app/ponto/services/passivo_s84.py:62 |
| 1451 | O99.3 | FECHAR | Prova anterior registrada | app/docs/BACKLOG.md:1451 |
| 1451 | O99.4 | JA FAZ | Passivo julho/agosto tratado | app/docs/BACKLOG.md:1451 |
| 1450 | O100 — TXT | JA FAZ | Versão vigente | app/folha/models.py:160 |
| 1450 | O100 — nome | JA FAZ | Fonte única | app/folha/export.py:597 |
| 1450 | O100 — Haiku | JA FAZ | Histórico disponível | app/folha/haiku_export.py:59 |
| 1603 | O131 | JA FAZ | Carregador único | app/escala/alimentacao.py:111 |
| 1614 | O141 K1 | JA FAZ | Crivo único | app/folha/export.py:960 |
| 1614 | O141 K4 | JA FAZ | Recalcular conforme L-113 | app/docs/LEIS.md:160 |
| 1614 | O141 K6 | JA FAZ | Entrega pelo TXT | app/folha/export.py:731 |
| 1633 | O160.a | JA FAZ | Recusa conflito | bin/deploy.sh:101 |
| 1633 | O160.b | JA FAZ | Importa rotas | bin/prova_de_casca.py:64 |
| 1639 | O166 | JA FAZ | Varreduras zeradas | app/config/crons.py:2193 |
| 1642 | O168.1 | FECHAR | Sem caso legado provado | app/docs/BACKLOG.md:1642 |
| 1642 | O168.2 | LISTA AO DP | Retenção prevista | app/ponto/supra_juiz.py:759 |
| 1642 | O168.3 | JA FAZ | Juiz de resposta | app/chamados/juizes.py:1772 |
| 1642 | O168.4 | LISTA AO DP | Aviso antes do ato | app/docs/BACKLOG.md:1642 |
| 1642 | O168.5 | FECHAR | Função removida | app/chamados/juizes.py:3041 |
| 1642 | O168.6 | FECHAR | Referência documental | app/docs/CORTES.md:880 |
| 1642 | O168.7 | FECHAR | Registro documental | app/docs/RELATO-ARQUIVO.md:46406 |
| 1642 | O168.8 | FECHAR | Juiz registrado | app/core/juizes.py:319 |
| 1644 | O170 C1 | JA FAZ | Admin protegido | app/core/admin.py:72 |
| 1644 | O170 C2 | JA FAZ | Trava por pessoa | app/chamados/models.py:930 |
| 1644 | O170 C3 | JA FAZ | Ordem corrigida | app/ponto/signals.py:246 |
| 1644 | O170 C4 | FECHAR | Absorvida pela O-OUTBOX | app/docs/CORTES.md:858 |
| 1644 | O170 D | FECHAR | Absorvida pelas varreduras | app/docs/BACKLOG.md:1725 |
| 1650 | O176 | FECHAR | Decisão posterior mantém critério | app/docs/BACKLOG.md:2277 |
| 1664 | O190 | FECHAR | Sem dano provado; depende da porta | app/docs/BACKLOG.md:1353 |
| 1665 | O191.a | JA FAZ | Palavra sem número | app/ponto/services/dia_decidido.py:232 |
| 1665 | O191.b | JA FAZ | Zero declarado | app/escala/utils.py:2230 |
| 1665 | O191.c | FECHAR | Cura aplicada | app/docs/BACKLOG.md:1665 |
| 1667 | O193 | JA FAZ | Respeita pausa com dono | app/core/esteira_vigia.py:589 |
| 1681 | O207.1 | JA FAZ | Terceira opção | app/colaboradores/views_fase.py:79 |
| 1681 | O207.2 | JA FAZ | Independe de batida | app/colaboradores/services/vinculo.py:106 |
| 1681 | O207.3 | JA FAZ | Piso vigente; lei emendada | app/docs/CORTES.md:856 |
| 1681 | O207.4 | JA FAZ | No-op | app/colaboradores/services/vinculo.py:149 |
| 1681 | O207.5 | JA FAZ | Vigências ordenadas | app/colaboradores/services/vinculo.py:263 |
| 1681 | O207.6 | JA FAZ | Guarda informa bloqueio | app/ponto/portas/celula.py:497 |
| 1686 | O215 | FECHAR | Arquivada sem prova | app/docs/CORTES.md:1094 |
| 1688 | O217 | FECHAR | Absorvida pela O218 | app/docs/BACKLOG.md:1405 |
| 1700 | O249 | JA FAZ | Autoridade existente e lida | app/core/juizes.py:248 |
| 1767 | O263 | JA FAZ | Escritor único de noturno | app/ponto/motor_calculo_v2.py:1125 |

**Nenhum pedido de construtor abre.** A pendência explícita dos 61 dias da O99 permanece: **Ronald, autoriza corrigir os vínculos dos 61 dias identificados no COL900?** app/docs/BACKLOG.md:1451.

## 02/01 03:55 · sessao 955a5af616b9 · - · - · origem=Ronald (tmux)

- **1300** — Porta de escrita e correção do wizard existem. A repetição pela tela apresenta um risco residual de sobreposição, pois retorna `no_op` antes do executor. `app/colaboradores/services/vinculo.py:146-171`, `:249-303`, `app/colaboradores/views.py:520-528`. Tripwire continua pendente, exige migration e `!`. `app/escala/models.py:1293-1317`. Produção atual [nao verificado].
- **1301** — Censo, cura e propostas já existem. A cura pode selecionar o tipo de escala do vínculo posterior, mesmo quando diferente do vínculo julgado pelo censo. `app/ponto/management/commands/censo_fase_12x36.py:143-213`, `:255-269`, `:403-428`. Produção atual [nao verificado]. Propostas dependem do `!`.
- **1342** — Soma própria removida, contador corrigido e palavra implementada. `app/escala/utils.py:2234-2250`, `app/ponto/services/bordas_realizado.py:54-89`, `app/ponto/services/dia_decidido.py:231-241`. A matriz de turno voltou ao vermelho pela dívida da DIA-DA-BATIDA, com destino O280 ou espera de palavra segundo `app/docs/CORTES.md:3746-3758`.

Sondas de leitura e referências detalhadas enviadas ao agente principal. Nenhum arquivo gravado, nenhuma suíte executada. [nao verificado]

## 02/01 03:55 · sessao 875afcc7caa4 · - · - · origem=Ronald (tmux)

O99 fica em lista ao DP/admin. Qualquer correção dos 61 dias que exigem mudança de vínculo depende de `!`. O100, O141 e O263 já têm as autoridades correspondentes no código. O100 teve a regra da UI emendada em 29/12, permitindo o histórico das tentativas. O217 foi absorvida pela O218. O215 permanece fechada sem prova de dano atual.

Enviei ao agente principal as referências, os números históricos, os cortes e as consultas somente leitura para 12/2026 e 01/2027. Os resultados dessas competências permanecem [nao verificado].

## 02/01 03:54 · sessao 932ad14dbaeb · - · - · origem=Ronald (tmux)

**FERI-01 — ESPERA PALAVRA.** Vivo em `app/chamados/services/fila_por_causa.py:228`. Exemplo hipotético em 25/12, plantão previsto das 08h às 20h, sem batidas, com ambos os plantões vizinhos trabalhados. Sistema encaminha 1 dia como `feriado_nao_lido`; juiz mantém trabalho previsto, devendo seguir para `dia_sem_declaracao` (fila:97–103,228–248; `app/ponto/precedencia.py:439–471`). [nao medido] nas competências pedidas. A sonda deve usar `particionar()` e selecionar os dias em `gavetas['feriado_nao_lido']` cujo `fatos_do_dia(... )['fatos']['feriado_so_no_pagamento']` seja verdadeiro, agrupados por `janela_atual(dia,c.colaborador.empresa)[1]`, pessoas distintas e pares únicos pessoa/dia. `app/chamados/models.py:52–66`. Outra entrada da mesma família fechou como lista ao DP em 01/01 09:14 (`app/docs/BACKLOG.md:1143`). Cruza Pirâmide pelo juiz; aguarda palavra, conforme `app/docs/CORTES.md:4693–4703`. Autoriza a fatia da Pirâmide após a sonda confirmar impacto?

**FERI-02 e 03 — JA FAZ.** O texto antigo ainda existe, mas os ramos de pagamento consultam `_feriado_dobra_no_dia` em `app/ponto/motor_calculo_v2.py:3563–3578,3748–3755,3837–3858`. O juiz usa `feriado_em_dobra` e o feriado do início do turno (:1028–1048), determinado pelo ciclo (:4118,4188–4189). Exemplo em 25/12 08h–12h, 12x36 sem CCT concedente, 240 minutos trabalhados, dobra de feriado 0; ciclo 6x1, dobra de 240 minutos. L-086 emendada em `app/docs/LEIS.md:120`. Medida antiga de 14/09, zero vínculos 12x36 nessas bases (`app/core/juizes.py:511`). Teto zero, eventual mudança do motor exige ! (`CLAUDE.md:123,193–195`).

**FERI-04 — JA FAZ.** Desde competência 11/2026, a emissão lê o feriado classificado no mensal, preservando o ramo histórico para competências guardadas (`app/folha/export.py:444–458,1267–1273`). Literal antigo (:500) coincide com `CICLOS_FERIADO_SIMPLES={'12x36'}` do juiz; nenhum caso divergente entre esses predicados no código atual. Medida antiga do ciclo da competência, 609 fechamentos, 41 alterações de ciclo e nenhum TXT alterado (:412–416). Para 12/2026 e 01/2027, [nao medido]. Teto zero.

**FERI-05 — JA FAZ.** Cópia estrutural existente em `app/core/regua_cct.py:510–512`, porém equivalente ao singleton do juiz. Para 25/12 08h–12h, o 12x36 recebe 0 minutos de dobra sem cláusula e 240 com cláusula concedente, em ambos os predicados. A fábrica e o motor novo leem a régua (`app/core/regua_cct.py:545–547`, `app/ponto/calculador/cadastro.py:85–87`), e o motor novo usa a lista do juiz (`app/ponto/calculador/regras.py:333–341`). [nao medido]. Teto zero.

**Sonda 02–05** — `DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor',horas_trabalhadas__gt=0).select_related('colaborador')` por competência, campos em `app/ponto/models.py:341–360`. Para cada dia usar `vinculo_do_dia_carregado`, `get_motor_cct`, `feriados_do_colab` (caminhos em `app/escala/alimentacao.py:309`, `app/core/regua_cct.py:515–547`, `app/core/feriados.py:135`). Em 02, comparar só `MotorTurnoPartido` e `MotorComercial`; em 03 só `MotorComercial`: o predicado atual coincide com `M.eh_feriado(d.data) and M.feriado_em_dobra`. Em 04 selecionar dias com `horas_extras_100_feriado__gt=0` e competência no ramo histórico; comparar o ciclo da competência literal com a lista do juiz. Em 05 comparar os predicados literal e lista na cláusula da régua. Contar pares distintos pessoa/dia e pessoas distintas.

O inventário identifica 02–05 como portão humano (`app/docs/BACKLOG.md:5,3404–3407`), o corte de 31/12 veda construir curas do mapa sem nova palavra (`app/docs/CORTES.md:4703`). Não há obra nova entre estes cinco itens.

## 02/01 03:54 · sessao 224e163e8637 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: RED, mutantes, suíte e sombra | onde: app/folha/export.py:91

## 1. Decisões do pedido

| Decisão | Resultado | Prova |
|---|---|---|
| A-1 | Cumprida. Oito delegações, autoridade intacta conforme x_3. | `app/ponto/turnos.py:3012` |
| A-2 | Cumprida. Filtros particulares, efeitos e ordenações preservados. | `app/ponto/turnos.py:2733,2752,2771,2973,3084,3615` |
| A-3 | Cumprida. A seleção adicional produz expansão vazia. | `app/folha/export.py:91,113,115` |
| A-4 | Cumprida. Tipo sem permissão de permanecer aberto continua valendo pelo dia inicial. | `app/ponto/turnos.py:3016` |
| A-5 | Cumprida pelo diff fornecido. Nenhum juiz novo. | `app/core/juizes.py:199,200` |
| A-6 | Cumprida. Preservado o corte Ronald sobre desempate. | `app/ponto/turnos.py:2748,2758,2761,3610` |

## 2. Equivalência dos oito leitores

Sejam `S` o início da ausência, `E` seu fim, `I` e `F` as pontas da janela, e `O` a condição de ausência indeterminada sem fim.

O predicado central é:

`S <= F AND (S >= I OR E >= I OR O)`

Sete predicados antigos são algebricamente equivalentes a ele. A Folha exigia adicionalmente fim nulo no ramo `S >= I`. A diferença ocorre exatamente quando **`I <= S <= F` e `E < I`**, conforme x_3 e `app/ponto/turnos.py:3016`, `app/folha/export.py:91`.

Na tabela, `=` significa resposta preservada, `Δ` significa seleção nova, e `—` indica janela incompatível com a interface do leitor.

| Leitor | Dia único | Fim válido | Indeterminado | Invertida | Janela de um dia | Janela invertida |
|---|---|---|---|---|---|---|
| `ausencias_do_periodo` | = | = | = | = | = | = |
| `ausencia_cobre` | = | = | = | = | = | — |
| `afastamentos_no_dia` | = | = | = | = | = | — |
| `ausencias_sobrepostas` | = | = | = | = | = | = |
| `ausencias_vigentes` | = | = | = | = | = | = |
| `ausencias_na_janela` | = | = | = | Δ | Δ se `S=I=F` e `E<I` | = |
| `_ausencias_da_janela` | = | = | = | = | = | = |
| `absenteismo` | = | = | = | = | = | — |

Provas das linhas e respectivos consumidores:

| Consulta | Consumidor |
|---|---|
| `app/ponto/turnos.py:2752` | Efeito da ausência, `app/ponto/services/efeito_ausencia.py:47` |
| `app/ponto/turnos.py:2771` | Cobrança, `app/chamados/juizes.py:566` |
| `app/ponto/turnos.py:2973` | Afastados, `app/colaboradores/services/situacao_exibida.py:49` |
| `app/ponto/turnos.py:3084` | Portas de lançamento, `app/ponto/services/ausencia.py:578` |
| `app/ponto/turnos.py:3615` | Lista e robô, `app/ponto/views.py:2244`, `app/api/views_mensageria.py:754` |
| `app/folha/export.py:91` | Parcelas e dias da Folha, `app/folha/export.py:151,225` |
| `app/ponto/precedencia.py:295` | Calendário e recusas, `app/ponto/precedencia.py:321,348` |
| `app/relatorios/views.py:206` | Agregação do absenteísmo, `app/relatorios/views.py:212-224` |

Particularidades verificadas:

- Sem fim, `afastamento_inss` pertence ao conjunto indeterminado do catálogo padrão. Os demais tipos seguem sua classificação vigente, inclusive maternidade. `app/ponto/catalogo/ausencias.py:89-104,435`
- Na janela invertida (`I>F`), um intervalo fechado ainda pode ser selecionado se `S<=F` e `E>=I`. Um indeterminado pode ser selecionado se `S<=F`. Isso já ocorria antes. `app/ponto/turnos.py:3016`
- A Folha já selecionava registros invertidos cujo fim fosse igual ou posterior ao início da janela. A mudança alcança somente o subconjunto demonstrado acima. `app/folha/export.py:91`, x_3.

## 3. Caminho da Folha

Existem dois consumidores diretos de `ausencias_na_janela`. Ambos passam por `datas_no_periodo`. `app/folha/export.py:151,155,225,226`

| Destino | Prova de que a ausência invertida nada acrescenta |
|---|---|
| TXT | A expansão vazia não produz parcelas nem datas para o bloco de falta. `app/folha/export.py:115,236,924-929` |
| Fechamento | O mapa de minutos permanece vazio. `app/ponto/services/fechamento.py:1182-1184` |
| Espelho | Os dias decididos e faltas saem das parcelas expandidas. `app/relatorios/cartao_pela_celula.py:335,339,430` |
| PDF | Consome o espelho e seus totais. `app/relatorios/pdf_espelho.py:240,292,479` |
| Prévia | Consome a classificação do export, cujo teste de falta usa `datas_falta`. `app/folha/previa.py:45`, `app/folha/export.py:1174,1253` |
| Telas | O espelho aplica os mesmos totais da Folha. `app/ponto/services/espelho.py:1402`, `app/ponto/views.py:166` |
| DSR | O fechamento recebe o DSR do resultado do motor. `app/ponto/services/fechamento.py:1381-1383` |

Nenhum consumidor direto encontrado transforma a nova linha selecionada em um dia, minutos, DSR ou texto adicional. A expansão termina vazia em `app/ponto/turnos.py:3051-3057`.

## 4. Consultas, ordem e efeitos

A construção de `Q` continua composável. A chamada singular mantém `first()` e desempate por `-data,-pk`. A sobreposição mantém `data,pk`. A Folha e a precedência mantêm `data`. Nenhum `distinct` foi removido no diff fornecido. `app/ponto/turnos.py:2751,2772,3084`, `app/folha/export.py:91`, `app/ponto/precedencia.py:296`

Os efeitos de aprovação para folha e de ausência não rejeitada para cobrança continuam em `app/ponto/turnos.py:2733-2742`.

Não há consulta adicional introduzida pela delegação. A quantidade efetivamente executada permanece [nao verificado].

## 5. Plano da consulta

O índice `ausencia_data_idx` continua disponível, assim como a restrição parcial de unicidade por colaborador, tipo e data. O limite `data__lte` permanece presente e passa a ser uma conjunção explícita fora do `OR`. `app/ponto/models.py:867-876`, `app/ponto/turnos.py:3016`

Índice efetivamente escolhido, custo e tempo de execução [nao verificado].

## 6. Os três lugares fora da conta

| Lugar | Pergunta |
|---|---|
| `app/ponto/services/cartorio.py:414` | Houve fato novo na ausência dentro de determinado intervalo de tempo? O recorte ignora indeterminadas iniciadas anteriormente. **Fila 1**, divergência preexistente na seleção. |
| `app/ponto/services/dia_decidido.py:618` | Houve decisão humana naquele dia, inclusive rejeitada? A expansão considera o fim ou o próprio dia inicial. Pergunta distinta. `app/ponto/services/dia_decidido.py:598,624-629` |
| `app/ponto/services/vigia_ausencia_veredito.py:48` | Pré-seleção de candidatas para auditoria. Aceita qualquer ausência sem fim e depois confirma pelo juiz. Exclui uma invertida no próprio dia inicial. **Fila 2**, divergência preexistente na pré-seleção. `app/ponto/services/vigia_ausencia_veredito.py:48,53-55` |

Os três ficaram fora dos nove endereços enumerados expressamente no aval x_2.

## 7. RED e relógio

| Teste | Motivo esperado da falha na BASE | [nao verificado]
|---|---|
| Sete leitores | Os filtros antigos ignoram o juiz substituído por `Q(pk__in=[])`. `app/ponto/tests/test_ausencias_vigentes.py:96-104` |
| Absenteísmo | A consulta antiga continua encontrando a ocorrência com o juiz substituído. `app/folha/tests/test_falta_coberta_por_abono.py:279-287` |
| Registro invertido | A BASE exclui a linha de 25/12 com fim em 20/12 da competência iniciada em 21/12. `app/folha/tests/test_r8_datas_invariantes.py:57-67`, `app/colaboradores/models.py:46` |
| Matriz | Caracterização das respostas preservadas e das duas bordas inclusivas. `app/ponto/tests/test_ausencias_vigentes.py:106-132` |

Os testes de relatório e de registro invertido congelam o relógio. O teste de delegação usa datas fixas. A preparação preexistente da classe ainda aciona sinais que consultam o relógio, sem dependência demonstrada nas asserções novas. `app/folha/tests/test_falta_coberta_por_abono.py:28`, `app/folha/tests/test_r8_datas_invariantes.py:55`, `app/ponto/tests/test_ausencias_vigentes.py:20,96,106`, `app/ponto/signals.py:158`

Resultados reais dos RED e mutantes [nao verificado].

## 8. Mensagem do commit [nao verificado]

Nenhuma frase falsa demonstrada no escopo dos oito leitores. A exceção descrita corresponde à seleção adicional da Folha, cuja expansão é vazia. `app/folha/export.py:91,113-115`, `app/ponto/turnos.py:3051-3057`

Igualdade financeira em produção [nao verificado].

## 9. Tetos

Recontagem das entradas do diff x_3:

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/turnos.py:2745` | 9 | |
| `app/folha/export.py:86` | 3 | |
| `app/ponto/precedencia.py:43` | 2 | |
| `app/relatorios/views.py:203` | 2 | |
| `app/ponto/tests/test_ausencias_vigentes.py:86` | | 56 |
| `app/folha/tests/test_r8_datas_invariantes.py:55` | | 21 |
| `app/folha/tests/test_falta_coberta_por_abono.py:279` | | 11 |
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:154` | | 1 |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1266` | | 1 |
| **Total** | **16/40** | **90/90** |

**Fila 3.** O x_4 apresenta contagem detalhada inexata e omite dois arquivos de suporte de testes, adicionais à lista do pedido. As duas alterações preservam a avaliação dos predicados nos simuladores, sem retirar asserções. O total permanece dentro do teto. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:154`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`

**Pendente para o pouso:** suíte, mutantes, comparação em sombra e quantidade de registros invertidos em produção [nao verificado]. [nao verificado]

## 02/01 03:54 · sessao a163ef6a52de · - · - · origem=Ronald (tmux)

- **FERI-06 — FECHAR.** A opção ainda grava `Ausencia.hora_extra_100`, sem leitor de cálculo da ausência. Exemplo hipotético, 01/01/2027, 06h–18h, ciclo 12x36: checkbox marcado grava `True`, juiz da dobra responde `False`. Dano financeiro [nao verificado]. `app/ponto/views.py:2562,2614`, `app/core/juizes.py:324,515`, `app/ponto/motor_calculo_v2.py:1028,4118,4189`. Teto 0 voltas.
- **FERI-07 — JA FAZ.** A cópia sem clamp existe, mas os três chamadores passam pelo clamp do juiz. Em 28/12/2026 às 09h, corte bruto 31, a função isolada daria 12/2026, juiz e porta real dão 01/2027. `app/chamados/management/commands/arquivar_competencia_encerrada.py:75,178,234,255,283`, `app/ponto/janelas.py:48–74`. Teto 0.
- **FERI-08 — JA FAZ no caso declarado.** Os dois endpoints entregam o fallback civil explicitamente rotulado, preservado pelo consumidor. `app/docs/LEIS.md:186`, `app/api/views_mensageria.py:739–770,900–946`, `mensageria/nucleo/ferramentas.py:1095–1106,1127–1138`. Borda possível com corte bruto zero, ou empresa inativa de corte divergente incluída no agregado. Caso real [nao verificado]. Teto 0 até medida.

As sondas ORM de leitura, modelos e distinção entre datas de início e dias cobertos foram enviadas ao responsável pela consolidação. Todos os impactos de dezembro e janeiro permanecem [nao medido].

## 02/01 03:54 · sessao 010cb257c5f7 · - · - · origem=Ronald (tmux)

- **934 — QUARENTENA:** desenho vigente permanece pendente. O código silencia chamados individualmente por 30 dias, sem janela de quarentena por colaborador. Vencido o véu, o badge inclui o chamado e a lista pode excluí-lo como histórico. FATIA DA CENTRAL/PIRÂMIDE, com ESPERA ! para entidade e migration. `app/docs/CORTES.md:855-859`, `app/chamados/services/painel.py:192-194`, `app/chamados/services/verbos.py:43-51`, `app/chamados/services/silencio_isentos.py:20-58`.
- **1257 — JA FAZ:** o dia inteiro passa pela guarda de geometria e sofre rollback se aumentarem turnos sem par. A recusa indica a porta existente de lançar o par completo. `app/chamados/services/passivo_validado.py:584-669`, `app/chamados/catalogo/recusa.py:78-84`.
- **1306 — JA FAZ:** prévia e envio consultam a mesma função, que exclui competência paga e chamado sem data. `app/chamados/views_cobrar.py:173-237`, `app/chamados/services/cobranca_folha.py:39-76`.
- **1309 — JA FAZ:** ambas as ferramentas existem e consultam os juízes. Os grupos atuais incluem E, sem leitura; comparar diretamente com os quatro grupos históricos produziria números incompatíveis. `app/folha/fora_da_folha.py:100-119`, `:200-316`, `:327-390`.

Sondas detalhadas e medidas históricas encaminhadas ao agente principal. Produção 12/2026 e 01/2027 [nao medido].

## 02/01 03:54 · sessao 1c7530f29dfa · - · - · origem=Ronald (tmux)

- **FERI-09 — FECHAR.** Cópia viva em `app/colaboradores/views.py:602-606`. POST inválido `0`, em 02/01 às 10h, grava corte 2. O juiz devolveria 21, logo 02/01 seria competência 01/2027 em vez de 02/2027 (`app/ponto/janelas.py:48-75`). A tela só aceita 1–28 (`app/templates/colaboradores/empresa_form.html:53-55`). A porta protege competências entregues (`app/colaboradores/services/estrutura.py:30-61,88-105`). Cura já descrita em 24/09 (`app/docs/RELATO-ARQUIVO.md:16280`). Impacto [nao medido], POST original não é recuperável depois do clamp. Triagem `Colaborador.objects.filter(empresa__dia_inicio_competencia=0)` (`app/colaboradores/models.py:46,323`). Teto 0. Cruza PIRÂMIDE e arquivo da PILULA (`app/core/juizes.py:518`, `app/docs/CORTES.md:5130`, `app/colaboradores/views.py:1513`).
- **FERI-10 — JA FAZ.** O SLA segue o juiz e o cron também (`app/ponto/views.py:1748-1760`, `app/ponto/management/commands/alertar_justificativas_sla.py:10,18-20`). O trecho restante conta outro indicador, Backlog +7d (`app/ponto/views.py:1765-1768`, `app/templates/ponto/fila_justificativas.html:52-55`). Justificativa de esquecimento de entrada de 31/12 às 10h, em 02/01 às 10h, tem SLA estourado=1 e backlog=0, ambos corretos (`app/ponto/catalogo/justificativas.py:21-41`). Cura de 23/09 deixou expressamente o backlog como pendência TT3 (`app/docs/RELATO-ARQUIVO.md:16362`). Impacto [nao medido]. Sonda `Justificativa.objects.filter(status='pendente').select_related('colaborador__empresa')`, estratificando pela `janela_atual(j.data_turno,j.colaborador.empresa)[1]`, contando pessoas e pares pessoa-data em cada conjunto de prazo e backlog (`app/ponto/models.py:162-205`). Teto 0.
- **FERI-11 — FATIA DE PIRÂMIDE / ESPERA PALAVRA.** Ainda vivo e decide sozinho, `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-26,33,166-180`. F9 segue SEM_JUIZ (`app/core/juizes.py:378,520`). Cura documentada em 24/09: hora local e feriados nacionais pelo juiz `eh_feriado`, sem município (`app/docs/RELATO-ARQUIVO.md:16279`, `app/core/feriados.py:101-105`). Cura física no lote 3 [nao verificado]. Em 25/12 às 10h local, 240 minutos de atraso, hoje N4=1, cura=0 se feriado nacional cadastrado. Em 28/12 às 16h local, se não feriado, hoje N4=0, cura=1, pois UTC=19h (`app/config/settings/base.py:95-97`). Impacto [nao medido]. Sonda `ChamadoColaborador.objects.filter(area='supervisao',modulo_origem='disputa_supervisao',contexto_json__has_key='escalado_n4_comercial').select_related('colaborador__empresa')`; converter o carimbo com `timezone.localtime(datetime.fromisoformat(...))`, selecionar competência por `janela_atual`, contar pessoas e pares pessoa-data cujo carimbo não satisfaz `weekday()<5 and 8<=hour<18 and not eh_feriado(date())` (`app/chamados/models.py:52-83`). Atrasos sem carimbo histórico não são integralmente verificáveis. Corte PIRAMIDE-VOLTA-3112-0750 mantém P4 fechada e exige palavra para consertos (`app/docs/CORTES.md:4693-4714`), emenda só retira data do reset da P3 (`app/docs/CORTES.md:4828`). Pergunta: autoriza integrar a cura já descrita de janela comercial à PIRÂMIDE? Teto 0 até palavra.

## 02/01 03:54 · sessao 2431615d7cda · - · - · origem=Ronald (tmux)

- **O131 — JA FAZ.** Carregador único, singular e lote, com seleção pelo vínculo do dia. `app/escala/alimentacao.py:111-195`, `app/ponto/turnos.py:2557-2584`. 
- **O191 — JA FAZ.** Palavra sem número e zero declarado. O caso col250 de 29/09 foi posteriormente corrigido na geometria para 240 minutos. `app/ponto/services/dia_decidido.py:232-241`, `app/escala/utils.py:2230-2248`, `app/escala/tests/test_montador_realizado_pela_autoridade.py:175-205`.
- **O207 — JA FAZ.** Terceira opção declarada, idempotência e fechamento de sobreposição pela porta existente. A tranca deixou de barrar o ato de cadastro, permanecendo o piso e a guarda da regeneração lavrada. `app/colaboradores/views_fase.py:79-98`, `app/colaboradores/services/vinculo.py:75-98`, `:149-166`, `:263-304`, `app/ponto/portas/celula.py:255-258`.

Teto zero para os três. Medições atuais de produção [nao verificado]. Consultas e referências detalhadas encaminhadas ao agente principal.

## 02/01 03:54 · sessao dc18eafd30fe · - · - · origem=Ronald (tmux)

- **O166 — JA FAZ.** L-101 e corte do papel prazo (`app/docs/LEIS.md:129`, `app/docs/CORTES.md:743`). Dívida histórica 27, tupla atual vazia (`app/config/crons.py:2193-2258`). Sonda `len(juizes_por_varredura())` (`:2520`), pessoas/dias inaplicáveis. Prazo de arquivo de 30 dias é carimbo futuro (`app/chamados/catalogo/motor.py:84`, `app/chamados/services/arquivo.py:118`).
- **O168(1) — FECHAR.** Guarda ainda específica de pais `disputa_supervisao` (`app/chamados/models.py:755-765`), sem dano novo provado. Sonda de pais de outras categorias com `perguntas_que_seguram_csf(ch)` (`app/ponto/supra_juiz.py:785`) e disputa vinculada.
- **O168(2) — LISTA AO DP.** Guarda mantém `ignorar_tranca=True` (`app/ponto/supra_juiz.py:759`). Quatro casos históricos, lista vazia em 20/12 pelo anexo. Sonda real `competencia_trancada.medir(empresa_id,mes,ano)['decidir_pelo_dp']` (`app/chamados/services/competencia_trancada.py:66-139`).
- **O168(3) — JA FAZ.** L-130 exige instante e texto (`app/docs/LEIS.md:153`), juiz `app/chamados/juizes.py:1772`, validadores `app/chamados/services/validacao.py:785,1046`. Sonda de `PerguntaDisputa` com `respondida_em__isnull=True`, `not texto_vazio(p.resposta_colab)` e `data_evento` no mês (`app/chamados/models.py:3047-3077`).
- **O168(4) — LISTA AO DP.** Fix A permanece (`app/chamados/reconciliador.py:657-663`). 345 julgadas em 13/11, nominal col566 29/11 #42052/justificativa #3938 no anexo. Aviso antes do ato. Sonda chamados vivos de `FURO_MODULES` com célula do fato, `pode_executar_csf(...)` e `pendentes_do_vinculo([ch])` (`app/chamados/reconciliador.py:1813-1846`, `app/ponto/services/justificativa.py:501-531`). Horário [nao verificado].
- **O168(5–8) — FECHAR.** Função removida (`app/chamados/juizes.py:3041`, L-111); referência documental antiga (`app/docs/CORTES.md:880`), leitor atual (`app/colaboradores/services/desligamento.py:310`); aval item4 no relato (`app/docs/RELATO-ARQUIVO.md:46406`), linha própria em CORTES [nao verificado]; autoridade do veredito registrada (`app/core/juizes.py:319`) e citada em `app/docs/JUIZES.md:118`.
- **O170 — absorvida.** C1 admin somente leitura (`app/core/admin.py:72-79`, `app/ponto/admin.py:38`, `app/escala/admin.py:32`, `app/colaboradores/admin.py:58,73`). C2 atomic e trava por pessoa (`app/chamados/models.py:930-1005`); 04/10, quatro grupos e 13 chamados em até 1s. C3 cartório antes do reconciliador (`app/ponto/signals.py:169,246-257`). C4 outbox (`app/escala/models.py:2149-2175`, `app/chamados/reconciliador.py:1654`), corte `app/docs/CORTES.md:858`. Sonda pendências `EventoCelula.objects.filter(data__range=(a,b),processado_em__isnull=True).values_list('colaborador_id','data').distinct()`. Os 12 ganchos foram absorvidos na migração de varredura (`app/docs/BACKLOG.md:1644,1725`, `app/config/crons.py:2193-2258`), ordem literal individual [nao verificado].
- **O249 — JA FAZ.** Corte corrigido 12/10 (`app/docs/CORTES.md:758`), juiz declarado (`app/core/juizes.py:248-253`), ambas as portas delegam (`app/ponto/management/commands/detectar_par_relampago.py:178,245`). Retratação automática aposentada (`:215-218`), lista do admin reconfere pelo juiz (`app/ponto/services/par_relampago_na_lista.py:229-255`). Sonda `pares_relampago(c,b,(b-a).days)` com `par_completo(...,com_dia=True)` e união com `varrer_pares_embutidos(c,b,(b-a).days,agora=agora)` (`detectar_par_relampago.py:18,153-192`), distinguindo pessoas/dias. Número atual e horário [nao verificado].

Nenhuma obra independente desses itens abre. Teto zero voltas, cruzamentos de eventual cura com PIRAMIDE-DOS-JUIZES em `app/core/juizes.py`, `app/chamados/juizes.py`, `app/ponto/turnos.py` e AEJ/turnos. Corte de arquivo 18/12 determina retorno dos sem prova apenas com caso real (`app/docs/CORTES.md:1094`).

_3401 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
