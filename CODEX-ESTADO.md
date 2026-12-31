# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 20:30** · publicado em **31/12/2026 20:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 20:30 · sessao fd6d0441918b · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/calculador/he_diaria.py:72

## Entrega O280 — fatia 8

O diff está na cópia indicada, sobre a BASE `666ea5076225258323853893913a2e06229489c0`. A conta diária passou para `he_diaria.py`, consumida pela porta dos julgados. O destino operacional continua sendo o comparador. `app/ponto/calculador/noturno.py:89`, `app/ponto/management/commands/diff_calculador.py:95`.

O caso de origem de 12/12/2026 está escrito com **420 minutos trabalhados, HE50 de 60 minutos, toda noturna, 480 minutos noturnos legais e atraso líquido zero**. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:12`. Resultado executado [nao verificado].

### Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| `calculador/he_diaria.py` | 146 |
| `calculador/noturno.py` | 36 |
| `calculador/pontualidade.py` | 26 |
| `calculador/pausa_janela.py` | 9 |
| `calculador/intrajornada.py` | 4 |
| `diff_calculador.py` | 1 |
| **Produto** | **222/222** |
| `test_v3_he_diaria_dos_julgados.py` | 135 |
| `test_v3_noturno_dos_julgados.py` | 27 |
| `test_s5b_porta_unica.py` | 22 |
| `test_v3_intrajornada_julgada.py` | 5 |
| `test_medida_turno_do_par.py` | 1 |
| **Testes** | **190/190** | [nao verificado]

Contagem pelo `git diff --numstat HEAD`, incluindo separadamente os dois arquivos novos.

## H-1 a H-17

Para as referências abaixo, `C/` corresponde a `app/ponto/calculador/` e `T/` a `app/ponto/tests/`.

| Regra | Entrega no código |
|---|---|
| H-1 | Conta extraída, com retirada de `he_por_periodo`. `C/he_diaria.py:72`, `C/noturno.py:39,89`. |
| H-2 | Declaração realizada e excedente residual calculados sobre trechos distintos. `C/he_diaria.py:114–140`. |
| H-3 | Consulta indisponível, ponta pendente e cota declarada conhecida. `C/he_diaria.py:74,131,146`. |
| H-4 | Tolerância recebida de `p.tolerada`. `C/he_diaria.py:129`, `C/pontualidade.py:143`. |
| H-5 | Degrau de 120 exclusivo da CCT, pela constante existente. `C/he_diaria.py:134`. |
| H-6 | Minutos legais separados dos trechos físicos consumidos. `C/he_diaria.py:35–58,122–141`. |
| H-7 | Folga trabalhada, recusa, pendência e parcela noturna própria. `C/he_diaria.py:84–102`. |
| H-8 | Dobra com retirada do suprimido pelo diurno primeiro. Feriado compensado e exceção cadastral do 12x36 tratados. **Saldo parcial indicado abaixo.** `C/he_diaria.py:25,79–102`. |
| H-9 | Teto sobre todo o trabalho do dia, com classificação recebida por jornada. `C/pontualidade.py:118–154`. |
| H-10 | Retirada da marcação indiscriminada do dia anterior das parciais. HE desvinculada do bloqueio por existência de crédito. `app/ponto/management/commands/diff_calculador.py:96`, `C/he_diaria.py:103`. |
| H-11 | Prioridade da HE100 no empate e rateio da cota combinada. `C/he_diaria.py:37,56–58`. |
| H-12 | Prorrogação condicionada ao trabalho entre 00h e 05h. B19 corrigido para 90 minutos. `C/noturno.py:23`, `T/test_v3_noturno_dos_julgados.py:137`. |
| H-13 | Saída para almoço com motivo explícito de dúvida, pela régua existente. `C/pontualidade.py:109–110`. |
| H-14 | Descanso entre blocos da mesma jornada incorporado à pausa gozada. `C/pausa_janela.py:82`, `C/intrajornada.py:27`. |
| H-15 | Caso escrito para base autorizada curta e folga pendente, com recálculo após autorização. `T/test_v3_intrajornada_julgada.py:96–99`. |
| H-16 | Causas por rubrica, cotas incompatíveis e ausência de intrajornada tratados. `C/he_diaria.py:50,82,142`, `C/noturno.py:50–70`. |
| H-17 | Selo da porta exclusiva com apelidos transitivos e registro no censo do turno. `T/test_s5b_porta_unica.py:66,96,698`, `app/core/tests/test_medida_turno_do_par.py:318`. |

### Saldo em dúvida

- **H-8:** feriado em dobra com múltiplas jornadas e suprimido a distribuir entre elas permanece reservado, com causa explícita. Trabalho e noturno são publicados. `C/noturno.py:78–83`.
- **H-9:** sem classificação atribuída por jornada, as rubricas dependentes permanecem em dúvida. `C/noturno.py:77–83`.
- Folga-feriado no 12x36 com cláusula de dobra continua como aviso cadastral. `C/he_diaria.py:80–81`.

## RED pela regra

Motivos previstos pela leitura da BASE. Execução dos RED [nao verificado].

| Caso | Motivo esperado do RED ou controle | Testemunha |
|---|---|---|
| B01 | A BASE perde a declarada diante do atraso. | `T/test_v3_he_diaria_dos_julgados.py:11` |
| B02 | A declarada pendente de decisão exterior fica reservada. | `T/test_v3_he_diaria_dos_julgados.py:16` |
| B03 | Falta reconhecer a declarada parcial e preservar a recusa exterior. | `T/test_v3_he_diaria_dos_julgados.py:18` |
| B04 | Falha da consulta apaga também a parte conhecida. | `T/test_v3_he_diaria_dos_julgados.py:29` |
| B05 | Controle de tolerância já existente na BASE. | `T/test_v3_he_diaria_dos_julgados.py:37` |
| B06 | Quantificação explícita da ponta pendente passa a integrar a resposta. | `T/test_v3_he_diaria_dos_julgados.py:46` |
| B07 | Excedente CLT acima de 120 fica reservado na BASE. | `T/test_v3_he_diaria_dos_julgados.py:50` |
| B08 | Classes CCT acima de 120 ficam reservadas. | `T/test_v3_he_diaria_dos_julgados.py:50` |
| B09 | Partido em minutos legais fica reservado. | `T/test_v3_he_diaria_dos_julgados.py:57` |
| B10 | Controle com cadastro corrigido para 22h–07h, previsto 480 e HE zero. | `T/test_v3_he_diaria_dos_julgados.py:128` |
| B11 | Controle da devolução da pausa indenizada, já existente. | `T/test_v3_he_diaria_dos_julgados.py:131` |
| B12 | Controle por duração. A variante sem trabalho na madrugada muda pela H-12. | `T/test_v3_he_diaria_dos_julgados.py:132`, `T/test_v3_noturno_dos_julgados.py:118` |
| B13 | Rubrica própria da folga ausente na BASE. | `T/test_v3_he_diaria_dos_julgados.py:64` |
| B14 | Contrato de classificação por jornada ausente na pontualidade e na HE. | `T/test_v3_he_diaria_dos_julgados.py:118` |
| B15 | A BASE reserva a dobra do feriado. | `T/test_v3_he_diaria_dos_julgados.py:69` |
| B16 | A BASE também reserva o feriado compensado do 12x36. | `T/test_v3_he_diaria_dos_julgados.py:76` |
| B17 | Crédito e atraso impedem a publicação da HE declarada. | `T/test_v3_he_diaria_dos_julgados.py:81` |
| B18 | Booleano de compensação reserva a HE diária. | `T/test_v3_he_diaria_dos_julgados.py:87` |
| B19 | Negativa permite zero com mapa de intrajornada ausente. Cota incompatível é controle existente. | `T/test_v3_he_diaria_dos_julgados.py:90` |
| B20 | A ordem de entrada decide o empate das cotas independentes. | `T/test_v3_he_diaria_dos_julgados.py:98` |

Os dois casos obrigatórios de H-14 estão escritos com respostas de 30 minutos indenizados e 30 minutos de HE. A BASE desconsidera o descanso entre os blocos. `T/test_v3_he_diaria_dos_julgados.py:111–117`.

As provas de repetibilidade, ordem das marcas, zero consultas com uma e trinta pessoas e limites da parcela noturna permanecem no teste anterior. `T/test_v3_noturno_dos_julgados.py:67,143,156,166`.

Ficaram sem casos novos exclusivos as variantes de B13 de escala incerta e intermitente, B15 de folga-feriado recusada e B17 de parcial exterior à jornada da madrugada. A cobertura integral dessas variantes [nao verificado].

## Defeitos a plantar

Mutantes descritos para execução pela sessão. Nenhum resultado de mutante foi certificado.

| Defeito | Arquivo, trecho literal e substituição | Teste que deve cair | [nao verificado]
|---|---|---|
| G1 | `C/he_diaria.py:127` — `conhecido = medida(declarada)` → `conhecido = 0` | B01 |
| G2 | `C/he_diaria.py:132` — substituir o tratamento de `negada` por retorno imediato de `_resultado()` | B02/B03 |
| G3 | `C/he_diaria.py:146` — `duvida if pendencia else None` → `duvida if pendencia and not falhou else None` | B04 |
| G4 | `C/pontualidade.py:143` — retirar `max(magnitudes, default=0) <= tm and` | B05 |
| G5 | `C/he_diaria.py:134` — substituir a expressão do degrau por `DEGRAU_HE_100_MIN` para todos os regimes | B07 |
| G6 | `C/he_diaria.py:141` — `fator=fator` → `fator=1` | B09 |
| G7 | `C/he_diaria.py:27` — inverter a ordem de `_fora(trechos,janela)` e `_dentro(trechos,janela)` | B15 |
| G8 | `C/he_diaria.py:79` — `bool(c.feriados and c.cct.feriado_em_dobra)` → `bool(c.feriados)` | B16 |
| G9 | `C/noturno.py:15` — introduzir em `_janela` a captura `f = he_diaria`, seguida de `g = f` e chamada `g()` em ramo falso | `test_MORDE_portas_de_rubrica_v3`, `T/test_s5b_porta_unica.py:66` |
| G10 | `C/he_diaria.py:37` — trocar a chave da ordenação por `lambda p:p[1]`. Variante adicional em `:50`, remover `if falta > 1e-7: return None` | B20 e B19, respectivamente |
| H12 | `C/noturno.py:23` — `((zero,cinco),)` → `((zero-timedelta(hours=2),cinco),)` | B19 da fatia 7, `T/test_v3_noturno_dos_julgados.py:137` |
| H13 | `C/pontualidade.py:110` — substituir `causas.append('saída para almoço: faltou bater ou foi embora')` por `pass` | `test_H13_saida_no_almoco`, `T/test_v3_he_diaria_dos_julgados.py:104` |
| H14 | `C/intrajornada.py:27` — retirar o acréscimo do descanso entre envelopes a `gozo` | `test_H14_pausa_entre_blocos`, `T/test_v3_he_diaria_dos_julgados.py:111` |

## Estado da verificação

A análise sintática dos 11 arquivos Python e `git diff --check` passaram. Suíte, RED executados, mortalidade dos mutantes, consultas em execução e igualdade campo a campo da folha paga [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 31/12 20:22 · sessao 69e6faadcb11 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: 4 bloqueios de produto e 1 lacuna de prova | proximo: pedir | onde: app/ponto/services/intervalo_admin.py:168

Conferi os três blocos de leitura solicitados. Os arquivos `x_1_leitura.md` e `x_2_aval_e_contrato.txt` não existem na cópia. Usei os respectivos anexos fornecidos. A comparação independente com a base Git também ficou [nao verificado].

## 1. Os cinco bloqueios

### B1 — Trava cruzada: verdadeiro, nascido nesta obra

O caminho existente é a recusa de geofence na Resolver, pela porta `app/chamados/urls.py:39`.

| Transação da Resolver | Transação do feriado |
|---|---|
| Adquire Empresa | Adquire Posto |
| Espera Posto | Propaga a mudança ao vínculo |
| Continua esperando Posto | Havendo cobrança viva, espera Empresa |

O ciclo está demonstrado pela ordem das aquisições em `app/chamados/services/fio.py:1025`, `app/chamados/services/acoes_chamado.py:64`, `app/colaboradores/services/feriado_do_posto.py:366`, `app/colaboradores/services/vinculo.py:1019` e `app/ponto/portas/celula.py:299`.

O diff x_3 acrescenta a aquisição antecipada na Resolver. O ciclo específico nasce nessa antecipação, inclusive para uma batida comum. Sua consequência é falha transacional, com possível interrupção da propagação do feriado. Dinheiro incorreto efetivamente persistido [nao verificado].

### B2 — Alcance por empresa: verdadeiro, nascido nesta obra

A autorização para regularizar batidas é concedida à supervisão. Seu alcance por empresa é julgado separadamente em `app/colaboradores/mixins.py:243`, `:348` e `:397`.

A nova porta consulta o objeto diretamente, enquanto o serviço verifica somente a ação autorizada e a consistência das duas marcas. Falta aplicar o alcance do usuário ao colaborador. Existe risco de alteração indevida de batidas, trilha e folha de outra empresa da mesma base. `app/ponto/views.py:3532`, `app/ponto/services/intervalo_admin.py:169`, `:189`, `app/ponto/registro_batida.py:353`.

A porta inteira é nova no x_3. Um caso ocorrido em produção permanece [nao verificado].

### B3 — Competência aprovada: verdadeiro, nascido nesta obra

O caminho é Intervalo → `decidir` → `escrever_intervalo` → cartório → fechamento.

- A competência aprovada sem TXT vigente pode passar pela K10. `app/folha/services/competencia_paga.py:30`.
- A confirmação grava as duas marcas. `app/ponto/registro_batida.py:353`.
- O cartório consulta a guarda com F6 desativada por padrão. `app/ponto/services/cartorio.py:1110`, `app/ponto/services/fechamento.py:2049`.
- O fechamento pode regravar os valores conservando a aprovação. `app/ponto/services/fechamento.py:728`, `:1424`.

A falta da guarda pertence à nova porta. A possibilidade geral de recalcular um mensal aprovado já existia na base. A competência pode ter seus valores alterados sem a reabertura exigida pela F6. Pagamento efetivo incorreto [nao verificado].

### B4 — Regularização externa: verdadeiro, nascido nesta obra

- O colaborador confirma um lote aguardando. O serviço grava `confirmada` antes da materialização. `app/chamados/views_regularizacao.py:202`, `app/chamados/services/regularizacao_ext.py:362`.
- O materializador tenta corrigir ou remover uma ponta confirmada. `app/chamados/services/regularizacao_ext.py:143`, `:159`.
- O novo escritor verifica a competência e lança `Recusa` se paga. `app/ponto/registro_batida.py:388`.
- A exceção escapa do materializador, cuja captura da correção contempla `IntegrityError`. `app/chamados/services/regularizacao_ext.py:166`.
- A interface deixa de receber o resultado estruturado de falha que já sabe apresentar. `app/chamados/views_regularizacao.py:222`.

A sequência de confirmação anterior à materialização já existia. A nova exceção que rompe esse contrato nasce nesta obra. As alterações internas ao atomic são revertidas. O lote pode permanecer confirmado, sem materialização, fora da resposta normal da interface. Dinheiro incorreto persistido [nao verificado].

### B5 — Aceite financeiro: verdadeiro como lacuna de prova

O botão ensaia o vão bruto e a geometria. `app/ponto/services/intervalo_admin.py:98`, `:108`.

O motor calcula a pausa suprimida considerando o gozo dentro da base efetiva. A pausa da cauda pode reduzir o trabalhado e conservar indenização. `app/ponto/motor_calculo_v2.py:3239`, `:3250`, `:3257`.

Consequentemente, a existência de um vão de 60 minutos pode coexistir com indenização residual legalmente devida. O motor já possuía essa regra antes da obra. O novo teste deixa de confrontar suficientemente o resultado financeiro com o mensal. `app/ponto/tests/test_intervalo_admin.py:68`.

Um contraexemplo completo que atravesse a porta do Intervalo e grave dinheiro errado continua [nao verificado].

## 2. Cura na origem

### B1

Desfazer somente as três linhas de `fio.py:1025-1027` é insuficiente. A aquisição posterior em `acoes_chamado.py:389` passaria a ocorrer depois da trava do colaborador.

A menor cura que preserva a possibilidade de retratar um intervalo confirmado é adquirir **Posto → Empresa → Colaborador** nesse caminho.

- Retirar a antecipação em `app/chamados/services/fio.py:1025-1027`.
- Passar a empresa à função `reler_chamado_vivo` somente para a recusa.
- Em `app/chamados/services/acoes_chamado.py:55-71`, adquirir a Empresa imediatamente após o Posto e conferir novamente sua identidade depois da trava do colaborador.

**Conta proposta:** 7 adições, 3 retiradas da peça, saldo +4. Construção [nao verificado].

### B2

A porta de alcance adequada é `get_colaboradores_visiveis(user)`, já consumida em `app/ponto/views_troca_de_plantao.py:49` e `app/ponto/services/par_relampago_na_lista.py:434`.

`empresas_visiveis()`, usado em `app/ponto/views.py:589`, julga a elegibilidade de empresas para apresentação na UI. Seu contrato está em `app/colaboradores/queries.py:76`.

Aplicar o alcance à consulta em `app/ponto/views.py:3534` e conferi-lo no serviço com o colaborador relido sob trava, em `app/ponto/services/intervalo_admin.py:171`.

**Conta proposta:** saldo +3. Construção [nao verificado].

### B3

Reutilizar `motivo_que_barra_ato_humano(..., conferir_f6=True)`, conforme `app/ponto/services/flip_batida.py:50`, `:94` e `app/ponto/views.py:3389`.

Concentrar a proteção no escritor de intervalo, antes de alterar as flags, em `app/ponto/registro_batida.py:348-353`. É preciso contemplar a data da jornada e as competências atingidas pelas duas pontas, conjugando F6 com a K10. A passada deve encaminhar à Pauta DP quando detectar entrega nessas competências. `app/ponto/services/intervalo_admin.py:214`.

Reaproveitar a consulta em lote de competências também na oferta. A cobertura completa dos dias atingidos pela mudança de julgamento exige confirmação pelo ensaio [nao verificado].

**Conta proposta:** saldo +6, aproveitando as guardas já presentes em `app/ponto/services/intervalo_admin.py:55`, `:173`, `:214` e `app/ponto/registro_batida.py:389`.

### B4

O materializador deve tratar a `Recusa`, fora do atomic que materializa o lote, devolvendo seu resultado habitual com `materializada=False` e o motivo da falha. Isso atende à web, às APIs e à retomada das regularizações confirmadas. `app/chamados/services/regularizacao_ext.py:37`, `:217`, `:371`, `app/api/views_core.py:1312`.

A captura deve abranger corrigir e remover, inclusive quando outro item do mesmo lote já foi processado.

**Conta proposta:** 9 adições para a captura externa ao atomic, preservando a implementação do materializador. Construção [nao verificado].

### B5

O admin confirma o fato de que aquelas duas marcas são o intervalo. A duração aproveitada na base e a indenização remanescente pertencem ao julgamento financeiro. `app/docs/CORTES.md:3750`, `app/ponto/motor_calculo_v2.py:3250`.

A cura de produto pode limitar-se a explicitar **vão entre marcas** no rótulo atualmente exibido em `app/templates/colaboradores/partials/_calendario_grade.html:145`. A prova deve cobrar a indenização correta, inclusive quando residual.

**Conta proposta:** saldo zero de produto.

## 3. Troca das provas

Reaproveitaria os seguintes testes, sem acrescentar métodos de teste. Os acréscimos de linhas são reservas para a construção, pois a execução permanece [nao verificado]. [nao verificado]

| Bloqueio | Teste a substituir ou ampliar | Prova exigida | Saldo reservado | [nao verificado]
|---|---|---|---:|
| B1 | `test_resolver_decide.py:135` | Ordem das travas pela Resolver, conservando recusa sem motivo e retratação válida | +12 |
| B2 | `test_intervalo_admin_calendario.py:27` | Supervisão com permissão, alcance negado e controle positivo dentro da empresa. Conservar o caso sem permissão | +9 |
| B3 | `test_intervalo_admin.py:93` | Acrescentar aprovado sem TXT e competência atingida pela virada do corte. Conservar TXT e pagamento externo | +5 |
| B4 | `test_intervalo_admin.py:115` | Exercitar corrigir e remover pela regularização externa, preservando o lote e as marcas diante da recusa | +16 |
| B5 | `test_intervalo_admin.py:68`, `:167` | Conferir rubricas diárias, mensal e reversão, inclusive pausa parcialmente aproveitada na base | +6 |

No teste de origem, corrigir também a montagem de 13:20/14:20 para 13:19/14:19. O resultado exigido continua sendo 440 minutos trabalhados e zero de indenização, conforme `app/docs/CORTES.md:3745` e `app/ponto/tests/test_intervalo_admin.py:38`.

Para confrontar o mensal, reutilizar `soma_da_competencia`, que já agrega os campos lavrados. `app/ponto/services/dia_pago.py:621`.

## 4. Conta após as curas

Há uma redução possível de duas linhas em `app/ponto/services/intervalo_admin.py:150-153`, reunindo as duas recusas que mandam recarregar o dia.

Conservaria a carga conjunta das trilhas de intervalo e de flip em `app/colaboradores/services/calendario.py:870-881`. Sua retirada comprometeria a prova de custo do calendário em `app/colaboradores/tests/test_intervalo_admin_calendario.py:16-23`.

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça atual, conforme x_3 | 368 | 290 |
| Curas propostas | +22 | +48 |
| Redução identificada | −2 | 0 |
| **Teto proposto** | **388** | **338** |
| Teto autorizado | 370 | 290 |
| **Excedente** | **18** | **48** |

A conta é o orçamento explícito das substituições propostas. O numstat de uma peça corrigida permanece [nao verificado].

## 5. Decisão única — pedir novo teto

**Pedir ao dono 388 linhas de produto, 338 de teste, mantendo o limite total de duas voltas.** [nao verificado]

O alcance fornecido para a competência 12 é de 12 colaboradores, 17 dias e 1.040 minutos. Há utilidade para o ato administrativo acima do limite de entrada da obra. `app/docs/CORTES.md:3744`, `CLAUDE.md:268`.

A MENOS-E-MAIS favorece as guardas, os escritores e as provas existentes. A ENTRADA-DE-OBRA item (5) impede consumir um teto excedido por iniciativa do construtor. `CLAUDE.md:183-188`, `:277-281`.

Com os cortes identificados, ainda não consegui demonstrar uma segunda volta completa dentro de 370/290 [nao verificado]. Os quatro bloqueios de produto precisam ser resolvidos antes do pouso. [nao verificado]

Perguntas de lei: 0

## 31/12 20:16 · sessao 090fa9eb8cfb · AEJ-GERADOR · construtor · origem=Code

RESUMO: quatro decisões aplicadas | proximo: Code conferir RED e mutantes | onde: app/templates/core/glossario.html:150

- X-1 — AEJ como obrigação. `app/templates/core/glossario.html:150`
- X-2 — Registro original imutável e acesso ao comprovante. `app/templates/core/glossario.html:150`
- X-3 — Vigência do REP-A e servidor dedicado. `app/templates/core/glossario.html:145`
- X-4 — Conferências ajustadas. `app/core/tests/test_glossario_rep_p.py:9`
- Contagem — 2 linhas de produto substituídas; 3 de teste, totalizando 20 linhas no arquivo. [nao verificado]
- Mutante 1 — Restaurar `gera o AEJ`. Cai `assertContains(resposta, 'deve gerar o AEJ')`. `app/core/tests/test_glossario_rep_p.py:10`
- Mutante 2 — Restaurar `Portaria MTE 671/2021 — REP-C`. Cai `assertNotContains(resposta, '— REP-C')`. `app/core/tests/test_glossario_rep_p.py:13`
- Diff entregue sem commit. RED, mutantes e suíte [nao verificado]. [nao verificado]

## 31/12 20:13 · sessao 5d404e04865b · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a afirmação sobre o AEJ e conferir os mutantes | onde: app/templates/core/glossario.html:150

## 1. Cumprimento do aval

| Exigência do item 5 | Resultado | Onde |
|---|---|---|
| Enquadramento como REP-P | Cumprida | `app/templates/core/glossario.html:144–145` |
| REP-C corretamente identificado | Cumprida | `app/templates/core/glossario.html:145` |
| INPI pendente | Cumprida | `app/templates/core/glossario.html:145` |
| Retirada da antiga alegação de validade legal | Cumprida | `app/templates/core/glossario.html:145` |
| Cinco pendências enumeradas | Cumprida | `app/templates/core/glossario.html:156` |
| Landing mantém somente a CLT | Cumprida | `app/templates/core/landing.html:20` |

O patch fornecido limita-se aos dois textos autorizados e ao teste correspondente. Alterações adicionais na cópia [nao verificado]. [nao verificado]

A busca encontrou REP-C somente na definição correta do glossário e nas asserções negativas do teste. `app/templates/core/glossario.html:145`, `app/core/tests/test_glossario_rep_p.py:12–13`.

As demais referências à Portaria na régua, nos cadastros e no calendário tratam de regras específicas. Nenhuma delas declara conformidade integral do Hasner. `app/core/models.py:45–87`, `app/templates/core/config/sindicato_form.html:50`, `app/templates/colaboradores/partials/_calendario_legenda.html:27`.

## 2. Bloqueio e precisão jurídica

**B1 — A nova frase sobre o AEJ induz a entender que o gerador já existe.**

Sob o título de obrigações do Hasner, consta “O programa que trata o ponto gera o AEJ [...] e o espelho”. A própria tela declara o AEJ pendente. A correção é escrever **“deve gerar”**, conforme a obrigação dos arts. 82–84 descrita no anexo x_5, seção 10. `app/templates/core/glossario.html:149–156`, `app/docs/BACKLOG.md:2938`.

Melhorias de precisão na mesma volta, sem bloqueios adicionais, conforme a seção 10 do anexo x_5:

- Especificar servidor **dedicado** ou nuvem e a vigência do instrumento coletivo do REP-A. `app/templates/core/glossario.html:145`.
- Explicitar que nenhuma alteração pode atingir a marcação original, abrangendo também o sistema. `app/templates/core/glossario.html:150`.
- Mencionar a disponibilização eletrônica do comprovante. `app/templates/core/glossario.html:150`.

A revogação da Portaria 1.510/2009 e a redação legal compilada de 2026 permanecem [nao verificado].

## 3. Fila — quatro pontos preexistentes

1. **Tolerância.** Manual diz 10 minutos por turno e outra seção do glossário omite o limite diário. `app/templates/core/manual.html:378`, `app/templates/core/glossario.html:101`.
2. **Privacidade.** Conferir a afirmação sobre retenção de cinco anos após desligamento. Cumprimento efetivo [nao verificado]. `app/templates/core/privacidade.html:132`.
3. **Espelho.** Conferir a apresentação da referência à Portaria diante das lacunas do art. 84 enumeradas no anexo x_5. `app/templates/relatorios/espelho_pdf_avulso.html:9`.
4. **AFD.** A antiga menção à evidência alternativa merece ressalva sobre a obrigação fiscal de fornecer o arquivo. `app/templates/core/glossario.html:155`.

## 4. Teste [nao verificado]

Por inspeção, os três mutantes indicados pelo construtor seriam detectados.

| Mutante | Assert que falharia |
|---|---|
| Voltar a declarar o Hasner REP-C | `app/core/tests/test_glossario_rep_p.py:9` |
| Restaurar o aviso antigo de pendência | `app/core/tests/test_glossario_rep_p.py:11` |
| Restaurar a conformidade com a Portaria na landing | `app/core/tests/test_glossario_rep_p.py:19–20` |

**Há brecha.** O teste poderia passar restaurando isoladamente o título antigo “Portaria MTE 671/2021 — REP-C” ou o antigo parágrafo de obrigações. As asserções atuais não abrangem esses trechos. `app/templates/core/glossario.html:144,150`, `app/core/tests/test_glossario_rep_p.py:9–13`.

RED, mutantes e suíte executados [nao verificado]. [nao verificado]

## 5. Teto

Contagem dos patches fornecidos nos anexos x_1 e x_2.

| Entrega | Contagem | Teto |
|---|---:|---:|
| Produto | 6 linhas substituídas | 15 |
| Teste novo | 20 linhas | 20 | [nao verificado]

Cabe no teto. Os dois patches fornecidos são iguais. Histórico efetivo das voltas e identidade do commit [nao verificado]. [nao verificado]

## 31/12 20:12 · sessao a6e1b3b895a8 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: leitura pendente [nao verificado] | proximo: curar [nao verificado] | onde: app/ponto/services/intervalo_admin.py:168

Os anexos identificam os cinco bloqueios, mas a conferência dos arquivos da cópia e a recontagem das curas ainda estão [nao verificado]. Não há base suficiente para autorizar a segunda volta dentro do teto.

Perguntas de lei: 0

## 31/12 20:11 · sessao 589357060ec4 · O280 · leitura · origem=Code

RESUMO: a sonda anterior recusava semanas por falta de cotas diárias de HE que não são necessárias para medir o trabalho, e por mudança da carga semanal | proximo: rodar a sonda | onde: app/ponto/calculador/noturno.py:145

- `cadastro_dos_dias` fornece vínculo, ciclo, CCT e carga por posto e data (`app/ponto/calculador/cadastro.py:27-53`).
- `cargas_nas_datas` permite calcular a média dos sete dias, inclusive na transição de dezembro (`app/core/regua_cct.py:316`).
- `noturno_dos_julgados` fornece trabalho e noturno independentemente da disponibilidade das cotas diárias de HE (`app/ponto/calculador/noturno.py:145-161`).
- `carga_dia_e_pares` fornece a decisão vigente utilizada pela L-097, inclusive a recusa do sistema prevista nesse carregador (`app/ponto/calculador/dia_e_pares.py:88-106`).
- `DiaPago`, versão `motor`, fornece as rubricas lavradas. A dobra de feriado já integra HE100 (`app/ponto/services/dia_pago.py:190-197,253-255`).
- `FechamentoMensal` permite conferir os totais gravados das competências envolvidas (`app/ponto/models.py:403-432`).
- A conversão das rubricas pagas pode ser indeterminada quando há redução noturna e rubricas sem separação horária. A sonda identifica esses casos (`app/ponto/services/dia_pago.py:225-241`, `app/ponto/motor_calculo_v2.py:3599-3607`).
- `janela_fechamento` fornece o corte de cada empresa. A competência da semana será a do domingo (`app/ponto/janelas.py:66`).
- O carregamento de escala certa utiliza a autoridade A2/A8 alimentada em lote (`app/ponto/services/esmeril_espelho.py:81`, `app/ponto/turnos.py:3283`).
- O cadastro SDF ainda está pendente nesta árvore. A contagem nominal ficará em lista própria (`app/docs/BACKLOG.md:2980`).
- A PR000573 fora da 12x36 ficará indeterminada quando identificada pela aplicação vigente e registro MTE (`app/core/models.py:46`, `app/core/regua_cct.py:251`, `app/docs/BACKLOG.md:3608`).
- A sonda informa a sobra potencial nas duas unidades. As três colunas de decisão usam minutos legais. Somente `autorizados` representa HE autorizada. [nao verificado]
- `pessoas` e `semanas` contam os casos com sobra após o abatimento. `ja_pago_no_dia` soma as rubricas gravadas nas semanas medidas com sobra bruta. [nao verificado]
- Os 2.850 casos anteriores serão recontados por motivo, no universo comparável da sonda original. Seu desdobramento histórico permanece [nao verificado].
- Os arquivos `x_1` a `x_4` não estavam presentes na cópia. Foram utilizados os anexos fornecidos na mensagem. Execução da nova sonda e números resultantes [nao verificado].

```python
import datetime as dt
import logging
from collections import Counter, defaultdict
from math import isfinite
from unittest.mock import patch

from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import carregar_aplicacoes, _aplicacao_vigente
from escala import servico_jornada as SJ
from escala.alimentacao import celulas_do_periodo
from escala.services.escala_certa import escala_certa_no_dia
from ponto.calculador.cadastro import cadastro_dos_dias
from ponto.calculador.dia_e_pares import carga_dia_e_pares
from ponto.calculador.intrajornada import intrajornada_dos_julgados
from ponto.calculador import noturno as N
from ponto.calculador import pontualidade as P
from ponto.janelas import janela_fechamento
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import get_motor, MotorTurnoPartido
from ponto.services.esmeril_espelho import _escala_do_colab
from ponto.turnos import _carregar_dias_das_batidas


AGORA = timezone.localtime(timezone.now())
UM = dt.timedelta(days=1)
EPS = 1e-6

ALVO = ((2026, 11), (2026, 12), (2027, 1))
COMPETENCIAS = ((2026, 10),) + ALVO
GRUPOS = ("12x36", "SDF", "OUTRAS", "MISTA")

ESTADOS = ("autorizados", "negados", "sem_decisao", "indisponivel")
DECISAO = {
    "autorizado": "autorizados",
    "nao": "negados",
    None: "sem_decisao",
}

CAMPOS = (
    "horas_extras_50",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_50_noturna",
    "horas_extras_100_noturna",
    "horas_folga_trabalhada",
    "horas_intra_indenizada",
    "horas_noturnas",
)

RETRATO_DIA = (
    "retrato da competencia exportada: dia da grade sem linha de lavratura"
)

R = defaultdict(lambda: {
    "pessoas": set(),
    "semanas": 0,
    "avaliadas": 0,
    "indeterminadas": 0,
    "minutos": Counter(),
    "motivos": Counter(),
    "exemplos": [],
})

SDF_NOMINAL = defaultdict(set)
SEM_GRUPO = Counter()
X1_MOTIVOS = Counter()
X1_TOTAL = 0
ERROS_EMPRESA = 0
PARCIAIS_EMPREGATICIAS = 0


def datas(ini, fim):
    return [ini + i * UM for i in range((fim - ini).days + 1)]


def rotulo_comp(k):
    if k == "TOTAL":
        return k
    return "%02d/%04d" % (k[1], k[0])


def valido(x):
    return x is not None and isfinite(float(x))


def motivo_seguro(valor):
    # Categorias fixas. Nunca imprime conteúdo bruto de cadastro.
    s = str(valor).lower()
    categorias = (
        ("sem vinculo", "sem_vinculo"),
        ("sem vínculo", "sem_vinculo"),
        ("sem ciclo", "sem_ciclo"),
        ("posto sem municipio", "posto_sem_municipio"),
        ("folga do 6x1", "folga_6x1_indefinida"),
        ("empresa sem regime", "empresa_sem_regime"),
        ("empresa cct, empate", "cct_empate"),
        ("empresa cct,", "cct_sem_aplicacao"),
        ("escala do dia indeterminada", "escala_indeterminada"),
        ("cadastro do dia indeterminado", "cadastro_indeterminado"),
        ("aberto", "turno_aberto"),
        ("orfa", "marca_orfa"),
        ("marca sem par", "marca_sem_par"),
        ("ata recusada", "ata_recusada"),
        ("par relâmpago", "par_relampago"),
        ("previsto mais 4h", "teto_do_turno"),
        ("pausa sem julgamento", "pausa_sem_julgamento"),
        ("pausa não confirmada", "pausa_nao_confirmada"),
        ("pausa por duração", "pausa_sem_atribuicao"),
        ("identidade da jornada", "identidade_indisponivel"),
        ("valoração da volta", "volta_da_pausa_indeterminada"),
        ("decisão indisponível", "decisao_indisponivel"),
        ("falta decisão", "falta_decisao_HE"),
        ("autorização da HE", "autorizacao_HE_indisponivel"),
        ("acima de 120", "cota_HE_acima_120"),
        ("cota", "cota_HE_indisponivel"),
        ("tolerância", "tolerancia_indeterminada"),
        ("devolução", "devolucao_indeterminada"),
        ("l-084", "L084"),
        ("escala incerta", "escala_incerta"),
    )
    for trecho, nome in categorias:
        if trecho in s:
            return nome
    return "outra_pendencia_do_juizo"


def causas_noturno(n, campo):
    causas = (n.nao_decide or {}).get(campo)
    if not causas:
        return {"resposta_noturno_incompleta"}
    if isinstance(causas, str):
        causas = (causas,)
    return {motivo_seguro(c) for c in causas}


def diagnostico_x1(cs, ns, ds):
    causas = set()

    for d in ds:
        c = cs[d]
        if not c.vinculo:
            causas.add("sem_vinculo")
        if not c.ciclo:
            causas.add("sem_ciclo")
        if c.trabalha is None:
            causas.add("escala_indeterminada")
        causas.update(motivo_seguro(x) for x in c.causas)

    if causas:
        return causas

    cargas = {cs[d].parametros.get("carga_semanal_min") for d in ds}

    if None in cargas:
        causas.add("carga_ausente")
    if len(cargas) != 1:
        causas.add("carga_variavel_na_semana")
    if any(x is not None and x <= 0 for x in cargas):
        causas.add("carga_invalida")

    for d in ds:
        n = ns.get(d)
        if n is None:
            continue

        faltantes = [
            campo for campo in N.Noturno._fields[:7]
            if getattr(n, campo) is None
        ]

        for campo in faltantes:
            causas.update(causas_noturno(n, campo))

        if not faltantes:
            rel = n.trabalho_min - n.he50_min - n.he100_min
            not_rel = (
                n.noturno_relogio_min
                - n.he50_noturna_min
                - n.he100_noturna_min
            )
            if min(rel, not_rel) < -EPS or not_rel > rel + EPS:
                causas.add("HE_incompativel_com_trabalho")

    return causas


def tem_sdf_nominal(te):
    campos = (te.codigo, te.descricao, te.apelido, te.template_nome)
    return any("SDF" in (v or "").upper() for v in campos)


def grupo_semana(cs, ds):
    tipos = [
        getattr(cs[d].vinculo, "tipo_escala", None)
        for d in ds
    ]

    conhecidos = {te.pk for te in tipos if te is not None}

    if len(conhecidos) > 1:
        return "MISTA"
    if any(te is None for te in tipos):
        return None
    if all(te.tipo_ciclo == "12x36" for te in tipos):
        return "12x36"
    return "OUTRAS"


def bruto_do_dia(c, n):
    if n is None:
        return (0.0, 0.0), set()

    if not all(valido(x) for x in (
        n.trabalho_min,
        n.noturno_relogio_min,
        n.noturno_legais_min,
    )):
        return None, causas_noturno(n, "trabalho_min")

    tr = float(n.trabalho_min)
    nr = float(n.noturno_relogio_min)
    nl = float(n.noturno_legais_min)

    if min(tr, nr, nl) < -EPS or nr > tr + EPS:
        return None, {"noturno_incompativel_com_trabalho"}

    return (tr, tr - nr + nl), set()


def rubricas(x):
    return {campo: 60 * float(getattr(x, campo)) for campo in CAMPOS}


def retrato_sem_lavratura(x):
    return (x.detalhe or {}).get("o_que") == RETRATO_DIA


def carrega_gravado(ids, comps):
    filtro = Q()
    for ano, mes in comps:
        filtro |= Q(ano=ano, mes=mes)

    fechados = {}
    for x in FechamentoMensal.objects.filter(
        filtro, colaborador_id__in=ids
    ):
        fechados[x.colaborador_id, (x.ano, x.mes)] = rubricas(x)

    dias = {}
    ajustes = set()
    somas = defaultdict(Counter)
    invalidas = set()

    for x in DiaPago.objects.filter(
        filtro, colaborador_id__in=ids, versao="motor"
    ):
        k = (x.colaborador_id, (x.ano, x.mes))

        if x.tipo == DiaPago.TIPO_AJUSTE:
            origem = (x.detalhe or {}).get("o_que", "")
            if not origem.startswith("retrato da competencia exportada"):
                ajustes.add(k)
            continue

        if x.tipo != DiaPago.TIPO_DIA:
            continue

        v = rubricas(x)
        if any(not isfinite(m) or m < -EPS for m in v.values()):
            invalidas.add(k)
            continue

        dias[k[0], k[1], x.data] = x
        somas[k].update(v)

    problema = {}

    for cid in ids:
        for comp in comps:
            k = (cid, comp)

            if k not in fechados:
                problema[k] = "sem_fechamento_gravado"
            elif k not in ajustes:
                problema[k] = "sem_ajuste_de_lavratura"
            elif k in invalidas:
                problema[k] = "rubrica_gravada_invalida"
            elif any(
                abs(somas[k][campo] - fechados[k][campo]) > 0.30001
                for campo in CAMPOS
            ):
                problema[k] = "DiaPago_diverge_do_fechamento"

    return dias, problema


def pago_do_dia(x, c, n, bruto, motores):
    """
    Retorna minutos gravados e intervalos possíveis de abatimento
    em relógio e legais. Os intervalos evitam inventar um split.
    """
    if x is None:
        if bruto[0] <= EPS:
            return (0.0, (0.0, 0.0), (0.0, 0.0)), set()
        return None, {"dia_trabalhado_sem_lavratura"}

    if retrato_sem_lavratura(x) and bruto[0] > EPS:
        return None, {"retrato_sem_lavratura"}

    v = rubricas(x)
    h50 = v["horas_extras_50"]
    h100 = v["horas_extras_100"]
    fer = v["horas_extras_100_feriado"]
    split50 = v["horas_extras_50_noturna"]
    split100 = v["horas_extras_100_noturna"]
    split = split50 + split100
    folga = v["horas_folga_trabalhada"]
    pausa = v["horas_intra_indenizada"]
    noite_gravada = v["horas_noturnas"]

    if min(v.values()) < -EPS or fer > h100 + EPS:
        return None, {"rubricas_gravadas_incompativeis"}

    he = h50 + h100
    normal = he - fer

    # A dobra de feriado integra HE100.
    pago = he + folga + pausa

    if pago <= EPS:
        if split > EPS:
            return None, {"split_noturno_sem_HE_gravada"}
        return (0.0, (0.0, 0.0), (0.0, 0.0)), set()

    if n is None or bruto[0] <= EPS or c.cct is None:
        return None, {"rubrica_paga_sem_trabalho_julgado"}

    fator = 1.0 if c.cct.hora_reduzida_afastada else 8 / 7
    ganho = fator - 1.0

    carimbo = (x.versao_motor or "").split("|")
    regua = carimbo[0]
    hr = next((p for p in carimbo if p.startswith("hr=")), "")

    te = c.vinculo.tipo_escala
    partido = motores.get(te.pk)

    # O motor partido pode gravar HE normal em minutos legais.
    he_unidade_incerta = (
        normal > EPS
        and partido is not False
        and regua not in ("relogio", "semanal_44")
        and hr != "hr=1"
        and noite_gravada > EPS
    )

    causas = set()

    if he_unidade_incerta:
        rel_min = pago - normal / 8
        rel_max = pago

        mesma_reducao = (
            regua == "legais"
            and partido is True
            and hr == "hr=0"
            and fator > 1
        )

        if mesma_reducao:
            leg_min = pago
            leg_max = pago + ganho * (fer + folga + pausa)
        else:
            leg_min = rel_min
            leg_max = pago * fator

        causas.add("HE_gravada_em_unidade_legal_sem_inversao_exata")

    else:
        if split50 > h50 + EPS or split100 > h100 + EPS:
            return None, {"split_HE_noturna_incompativel"}

        rel_min = rel_max = pago

        leg_min = pago + ganho * split
        leg_max = leg_min

        if ganho > EPS and folga + pausa > EPS:
            if noite_gravada > EPS or n.noturno_relogio_min > EPS:
                leg_max += ganho * (folga + pausa)
                causas.add("folga_ou_pausa_sem_split_noturno")

    return (
        pago,
        (rel_min, rel_max),
        (leg_min, leg_max),
    ), causas


def estado_do_dia(rs):
    if not rs:
        return "indisponivel"

    if any("decisão indisponível" in r.pendencias for r in rs):
        return "indisponivel"

    estados = {r.decisao for r in rs}
    if len(estados) != 1:
        return "indisponivel"

    return DECISAO.get(next(iter(estados)), "indisponivel")


def atribuir(ds, valores, estados, carga):
    acumulado = 0.0
    resposta = Counter()

    for d in ds:
        antes = max(0.0, acumulado - carga)
        acumulado += valores[d]
        depois = max(0.0, acumulado - carga)

        resposta[estados[d]] += max(0.0, depois - antes)

    return resposta


def apurar(ds, cs, ns, estados, carga, cid, competencia,
           gravadas, problemas, motores):
    causas = set()
    brutos = {}

    for d in ds:
        bruto, motivos = bruto_do_dia(cs[d], ns.get(d))
        if bruto is None:
            causas.update(motivos)
        else:
            brutos[d] = bruto

    if causas:
        return None, causas

    ex_bruto = [
        max(0.0, sum(brutos[d][u] for d in ds) - carga)
        for u in range(2)
    ]

    # Sem sobra bruta, nenhuma rubrica positiva pode gerar sobra.
    if max(ex_bruto) <= EPS:
        return Counter(), set()

    for comp in {competencia[d] for d in ds}:
        erro = problemas.get((cid, comp))
        if erro:
            causas.add(erro)

    if causas:
        return None, causas

    limites = {}
    pago_total = 0.0
    ambiguidades = set()

    for d in ds:
        x = gravadas.get((cid, competencia[d], d))

        pago, motivos = pago_do_dia(
            x, cs[d], ns.get(d), brutos[d], motores
        )

        if pago is None:
            causas.update(motivos)
            continue

        bruto_pago, pago_rel, pago_leg = pago
        pago_total += bruto_pago
        ambiguidades.update(motivos)

        limites[d] = tuple(
            (
                max(0.0, brutos[d][u] - intervalo[1]),
                max(0.0, brutos[d][u] - intervalo[0]),
            )
            for u, intervalo in enumerate((pago_rel, pago_leg))
        )

    if causas:
        return None, causas

    resultados = []

    for u in range(2):
        menor = atribuir(
            ds, {d: limites[d][u][0] for d in ds}, estados, carga
        )
        maior = atribuir(
            ds, {d: limites[d][u][1] for d in ds}, estados, carga
        )

        if any(abs(maior[k] - menor[k]) > EPS for k in ESTADOS):
            causas.update(ambiguidades)
            causas.add("sobra_sem_conversao_exata")

        if maior["indisponivel"] > EPS:
            causas.add("decisao_HE_indisponivel_na_sobra")

        resultados.append(menor)

    if causas:
        return None, causas

    rel, leg = resultados
    total_rel = sum(rel.values())
    total_leg = sum(leg.values())

    return Counter(
        relogio=total_rel,
        legais=total_leg,
        ja_pago_no_dia=pago_total,
        autorizados=leg["autorizados"],
        negados=leg["negados"],
        sem_decisao=leg["sem_decisao"],
        autorizados_rel=rel["autorizados"],
        negados_rel=rel["negados"],
        sem_decisao_rel=rel["sem_decisao"],
        abatido_rel=ex_bruto[0] - total_rel,
        abatido_leg=ex_bruto[1] - total_leg,
    ), set()


def registrar(grupo, comp, cid, seg, numeros, causas):
    for k in (comp, "TOTAL"):
        r = R[grupo, k]

        if numeros is None:
            r["indeterminadas"] += 1
            r["motivos"].update(causas)
            continue

        r["avaliadas"] += 1
        r["minutos"].update(numeros)

        if max(numeros["relogio"], numeros["legais"]) > EPS:
            r["pessoas"].add(cid)
            r["semanas"] += 1

            if k == "TOTAL" and len(r["exemplos"]) < 5:
                r["exemplos"].append((cid, seg))


def medir_empresa(empresa):
    global X1_TOTAL, PARCIAIS_EMPREGATICIAS

    janelas = {
        k: janela_fechamento(k[1], k[0], empresa)
        for k in COMPETENCIAS
    }

    competencia = {
        d: k
        for k, (a, z) in janelas.items()
        for d in datas(a, z)
    }

    primeiro = janelas[ALVO[0]][0]
    ultimo = janelas[ALVO[-1]][1]
    seg = primeiro - dt.timedelta(days=primeiro.weekday())

    semanas = []
    while seg + 6 * UM <= ultimo:
        dom = seg + 6 * UM

        if (
            dom < AGORA.date()
            and competencia.get(dom) in ALVO
        ):
            semanas.append(datas(seg, dom))

        seg += 7 * UM

    if not semanas:
        return

    ini = semanas[0][0]
    fim = semanas[-1][-1]

    comps = {competencia[d] for d in datas(ini, fim)}

    pessoas = list(
        Colaborador.objects.filter(empresa=empresa)
        .select_related("empresa")
        .order_by("pk")
    )

    ids = [p.pk for p in pessoas]
    ids_set = set(ids)

    if not ids:
        return

    cad = cadastro_dos_dias(pessoas, ini, fim)
    creditos = P.carga_creditos_v3(ids, ini, fim)
    aplicacoes = carregar_aplicacoes([empresa.pk]).get(empresa.pk, ())

    # Janelas completas para a autoridade de escala certa.
    alim_ini = min(janelas[k][0] for k in comps)
    alim_fim = max(janelas[k][1] for k in comps)

    celulas = celulas_do_periodo(ids, alim_ini, alim_fim)
    turnos = _carregar_dias_das_batidas(ids, alim_ini, alim_fim)

    cels_por_comp = defaultdict(dict)
    turnos_por_comp = defaultdict(Counter)
    batidas_por_comp = defaultdict(Counter)

    for (cid, d), cel in celulas.items():
        k = competencia.get(d)
        if k in comps:
            cels_por_comp[cid, k][d] = cel

    for cid, (ts, _) in turnos.items():
        for t in ts:
            d = t.data_turno
            k = competencia.get(d)

            if k in comps:
                turnos_por_comp[cid, k][d] += 1
                batidas_por_comp[cid, k][d] += len(t.batidas)

    cache_certa = {
        ("colab", p.pk): p for p in pessoas
    }

    for cid in ids:
        for k in comps:
            cache_certa[cid, janelas[k][0]] = _escala_do_colab(
                cels_por_comp[cid,

[truncado em 20000 de 29313 caracteres]

## 31/12 20:07 · sessao ca828010734e · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: devolver ao construtor | onde: app/ponto/services/intervalo_admin.py:168

**Bloqueios**

- **B1 — Trava cruzada.** Recusar geofence na Resolver prende Empresa e espera Posto. Alterar feriado do mesmo posto prende Posto e, havendo cobrança viva, a regeneração espera Empresa. Ciclo demonstrável mesmo sem intervalo confirmado. `app/chamados/services/fio.py:1025`, `app/chamados/services/acoes_chamado.py:64`, `app/colaboradores/services/feriado_do_posto.py:366`, `app/ponto/portas/celula.py:299`.
- **B2 — Porta entre empresas.** A supervisão recebe `regularizar_batida` por padrão, mas sua visibilidade é recortada por empresa. O POST do intervalo consulta a batida diretamente pela PK, sem conferir esse alcance. Uma dupla válida de outra empresa da mesma base passa. `app/colaboradores/mixins.py:197`, `:348`, `:397`, `app/ponto/views.py:3532`.
- **B3 — Competência aprovada.** A confirmação ignora a F6, que exige reabertura da competência aprovada. O cartório consulta a guarda sem `conferir_f6`, e o fechamento permite reescrever os valores conservando a aprovação. `app/ponto/janelas.py:87`, `app/ponto/services/cartorio.py:1110`, `app/ponto/services/fechamento.py:728`.
- **B4 — Regressão na regularização externa.** Alterar uma ponta confirmada em competência paga lança `Recusa`. O lote captura somente `IntegrityError`, após ter gravado seu estado confirmado. A porta de resposta exige estado aguardando. A recusa escapa do tratamento normal do lote. `app/ponto/registro_batida.py:388`, `app/chamados/services/regularizacao_ext.py:166`, `:362`, `app/chamados/views_regularizacao.py:202`.
- **B5 — Aceite financeiro incompleto.** O ensaio verifica geometria e duração bruta. O motor indeniza pela pausa dentro da base efetiva, que pode ser menor que o vão bruto. A confirmação aceita a conclusão da lavratura sem conferir o valor resultante. O teste de origem também não confronta as rubricas do mensal. `app/ponto/services/intervalo_admin.py:98`, `:108`, `:157`, `app/ponto/motor_calculo_v2.py:3248`, `app/ponto/tests/test_intervalo_admin.py:68`. Um contraexemplo financeiro executado permanece [nao verificado].

**Demais verificações**

- **Conta.** Outra rubrica pode mudar pela regra existente. Com 380 minutos previstos, 440 trabalhados e 60 indenizados, retirar a indenização reduz o limite de HE de 440 para 380. A diferença passa a HE. `app/ponto/motor_calculo_v2.py:2126`, `:3894`.
- **Dois serviços.** A união é admitida quando existe uma única dupla elegível. A confirmação humana decide o fato. Não há comparação dos postos ou vínculos das duas jornadas no ensaio. `app/ponto/services/intervalo_admin.py:83`, `:108`.
- **Porta.** Exige usuário ativo com permissão e motivo de dez letras. Dupla de colaboradores diferentes é recusada. Dia diferente precisa satisfazer o julgamento ou corresponder à confirmação vigente. `app/colaboradores/mixins.py:348`, `app/ponto/services/intervalo_admin.py:168`, `app/ponto/services/par_relampago_na_lista.py:189`.
- **Entrega.** TXT vigente e pagamento externo bloqueiam confirmação e desfazer. Na passada, preservam ambas as marcas e geram Pauta DP com trilha, conforme o encaminhamento autorizado. `app/folha/services/competencia_paga.py:30`, `app/ponto/services/intervalo_admin.py:173`, `:214`.
- **Travas.** Confirmação e passada seguem Empresa → Colaborador → Batidas por PK. Anotar, apagar e flip automático condicionam a trava da empresa à marca lida inicialmente. Se a confirmação vencer a corrida, a releitura recusa a alteração sem trava, evitando sobrescrita silenciosa. `app/ponto/services/par_relampago_na_lista.py:176`, `app/ponto/registro_batida.py:388`, `:413`, `:506`, `app/ponto/services/flip_batida.py:29`.
- **Antecipações.** `acoes_chamado`, `fio` e `regularizacao_ext` passam a adquirir Empresa mesmo para batidas comuns. A primeira evita aquisição repetida. A segunda introduz B1. A terceira serializa todo lote. `app/chamados/services/acoes_chamado.py:389`, `app/chamados/services/fio.py:1025`, `app/chamados/services/regularizacao_ext.py:106`.
- **Batida nova.** O registrador não consulta a confirmação. A passada está ligada ao cron de um minuto. Queda, trilha e nascimento do chamado compartilham transação. Falha individual é capturada e a confirmação permanece vigente para nova tentativa. `app/ponto/registro_batida.py:175`, `app/config/crons.py:454`, `app/ponto/services/intervalo_admin.py:199`, `:239`.
- **Alterações posteriores.** Tipo, hora, retratação, restauração e exclusão passam pelas portas examinadas. A derrubada atualiza ambas as marcas. O escritor de Trabalhou conserva suas marcas próprias, conforme teste explícito. `app/ponto/registro_batida.py:353`, `:436`, `:464`, `:476`, `:513`, `app/ponto/services/veredito_celula.py:619`, `app/ponto/tests/test_intervalo_admin.py:163`.
- **Tela.** Oferta na saída, com retorno e duração. Após confirmar, aparece Desfazer na mesma marcação. `app/ponto/services/intervalo_admin.py:142`, `app/templates/colaboradores/partials/_calendario_grade.html:142`.

**Provas e teto**

- Placar fornecido registra suítes verdes e os doze mutantes mortos após substituição do m7 pelo m7b. Execuções independentes e RED anterior à construção [nao verificado].
- Dublês acrescentam `is_intervalo=False`. O selo dos botões fortalece a verificação de localização dentro do painel. `app/ponto/tests/test_feriado_um_juiz.py:171`, `app/ponto/tests/test_resolver_f1a.py:217`, `app/core/tests/test_selo_espelho_sinais.py:118`.
- **Produto** — 2+3+3+3+16+69+5+243+1+17+6 = **368/370**, recontado pelas adições do anexo x_1.
- **Testes** — 1+35+3+2+178+69+1+1 = **290/290**, recontado pelas adições do anexo x_1. Comparação independente com a base Git [nao verificado]. [nao verificado]
- **Proibido do corte** — construção autorizada pelo aval posterior. Cópia de dados pessoais para fora da máquina [nao verificado]. Motor e juiz do turno consumidos pela peça existente. Proteção das competências entregues exige completar B3 e a verificação das competências atingidas. `app/ponto/services/intervalo_admin.py:71`, `:93`, `:173`.

**Fila**

- F1 — Origem reproduz 440 minutos, pausa 1→0 e turnos 2→1, inclusive reversão. A montagem usa 13:20/14:20, enquanto o dado original informa 13:19/14:19. `app/ponto/tests/test_intervalo_admin.py:38`, `:68`.
- F2 — Testar feriado, escala sem pausa cadastrada, todas as rubricas do vizinho e cruzamento do corte da competência. `app/ponto/tests/test_intervalo_admin.py:149`, `:167`.
- F3 — Testar conflito pela porta real do celular. A montagem denominada `app` usa `autoridade_humana=True`. `app/ponto/tests/test_intervalo_admin_eventos.py:20`, `app/ponto/tests/test_intervalo_admin.py:40`.
- F4 — Testar falha numa pessoa seguida de sucesso em outra e cardinalidade dos chamados após repetição. `app/ponto/tests/test_intervalo_admin_eventos.py:29`, `:54`.
- F5 — Custo adicional de até duas consultas sobre a montagem que já contém a nova carga de trilhas. Comparação com o calendário anterior [nao verificado]. `app/colaboradores/tests/test_intervalo_admin_calendario.py:16`.
- F6 — O impedimento conserva o último motivo encontrado entre as duplas rejeitadas, podendo ocultar o encaminhamento DP de uma dupla acima de 120 minutos. `app/ponto/services/intervalo_admin.py:95`.

## 31/12 20:07 · sessao 449ab2b22bf9 · AEJ-GERADOR · leitura · origem=Code

RESUMO: a ideia do livro fica de pé porque a Portaria exige armazenamento fiscal imutável, anterior ao tratamento | proximo: definir o NSR, a captura durável e a contingência | onde: app/ponto/registro_batida.py:171–238
**Ressalva:** as duas cópias fornecidas são não oficiais, de 2021 e 2022. Texto compilado de 2026 e alterações posteriores a 2022 [não verificado].

Os anexos foram consultados pelo texto colado no pedido. Banco, produção, execução dos testes e identidade do hash da cópia [não verificado]. [nao verificado]

## 1. O que a Portaria resolve nos dois dossiês

- **NSR:** Anexo IX, itens 6 e 8, e art. 79, II. A sequência é unitária, por estabelecimento, desde a primeira operação. A leitura conjugada favorece atribuição na gravação fiscal, antes da disponibilização do comprovante. Numeração posterior em lote carece de autorização expressa. `app/ponto/models.py:30`, `app/api/views_core.py:551–559`.
- **Falha de armazenamento:** Anexo IX, itens 6, 7 e 13, exige redundância, confiabilidade e alta disponibilidade. O texto não estabelece procedimento especial para indisponibilidade total. A contingência durável é necessária ao desenho. A proteção existente cobre falha do fechamento depois da gravação. `app/ponto/registro_batida.py:230–259`.
- **Offline:** Anexo IX, itens 4 e 5, admite excepcionalmente a marcação desconectada e exige transmissão na primeira reconexão. A FAQ 52 esclarece que oferecer offline é facultativo. O limite atual de 48 horas para aceitar a data do aparelho carece de fundamento nesses itens. `app/api/hora_do_aparelho.py:63,124–153`.
- **Tipo 4 do AFD:** Anexo IX, item 6.2, exige registrar o ajuste do relógio, data e hora anteriores e posteriores e identificação do responsável. Abrangência dos ajustes automáticos de sincronização e leiaute aplicável do tipo 4 [não verificado]. `app/core/views.py:21–32`.
- **Comprovante e espelho:** os requisitos faltantes estão integralmente enumerados nos arts. 79, 80 e 84, confrontados abaixo.
- **Conformidade integral:** depende também dos arts. 86, 88, 89 e 91 e dos treze itens do novo Anexo IX. A arquitetura proposta é compatível. A implementação permanece incompleta. `app/docs/BACKLOG.md:2938`.

## 2. Anexo IX de 2022, item por item

| Item | Situação na cópia e requisito restante |
|---|---|
| 1 — Identificação | **Cumpre funcionalmente.** Empresa identificada por CNPJ e trabalhador por CPF/cadastro associado ao usuário. `app/colaboradores/models.py:40–43,321–327`, `app/api/views_core.py:390–397`. |
| 2 — HLB ±30 segundos | **Parcial.** Existe relógio do servidor e compensação de defasagem no navegador. Sincronismo efetivo com a HLB e limite de 30 segundos [não verificado]. `app/core/views.py:21–32`, `app/static/pwa.js:83–105`. |
| 3 — Relógio com segundos | **Cumpre na PWA.** Ambas as telas exibem HH:MM:SS e atualizam a cada segundo. Consultam `/hora/` com fallback local. Coletor Android nativo [não verificado]. `app/templates/ponto/bater_ponto.html:207,312–337`, `app/templates/ponto/bater_ponto_v2.html:80,188–200`. |
| 4 — Marcação online | **Cumpre funcionalmente.** Envio à API quando conectado, captura local excepcional. `app/templates/ponto/bater_ponto_v2.html:387–423`. |
| 5 — Sincronização offline | **Parcial.** IndexedDB, envio por ordem temporal, tentativa ao reconectar e abrir a página. Recusas definitivas deixam de ser reenviadas. Segurança e durabilidade completas [não verificado]. `app/static/pwa.js:108–184,356–364,470–478`. |
| 6 — ARP | **Falta demonstrar.** PostgreSQL configurado e armazenamento de `Batida` existente. Redundância, disponibilidade e recuperação do armazenamento fiscal [não verificado]. `app/config/settings/saas.py:83–95`, `app/ponto/models.py:27–84`. |
| 6.1 — Empregador | **Parcial.** Razão social, CNPJ e endereço do posto existem. A porta cadastral grava trilhas de configurações específicas. Falta histórico fiscal completo, responsável e identificação vigente em cada operação. `app/colaboradores/models.py:40–43,221–237`, `app/colaboradores/services/estrutura.py:64–106`. |
| 6.2 — Ajuste de relógio | **Falta provar o registro fiscal.** A compensação de defasagem e a substituição de horários existem, porém não demonstram registro de antes, depois e responsável conforme o item. `app/static/pwa.js:83–105`, `app/api/hora_do_aparelho.py:124–153`. |
| 6.3 — Empregado | **Parcial.** Existem criação, alteração de CPF/nome e desligamento. As portas não demonstram histórico ARP completo de inclusão, alteração e exclusão com responsável. `app/colaboradores/services/colaborador.py:126–224`, `app/colaboradores/views.py:1571–1616`. |
| 6.4 — Eventos sensíveis | **Falta demonstrar.** O healthcheck conta registros. Não comprova armazenamento dos eventos fiscais codificados. `app/tenants/management/commands/cron_healthcheck.py:6–28`. |
| 6.5 — Marcação | **Parcial.** CPF por relacionamento, hora da marcação, hora bruta quando disponível, criação e canal. Faltam NSR fiscal, SHA-256 da marcação, identidade histórica e comprovação dos fusos e coletor fiscal. `app/ponto/models.py:27–32,50–84`. |
| 6, observação — NSR | **Falta.** `sequencia` representa posição na jornada. O NSR fiscal deve abranger todas as operações previstas no item 6. `app/api/views_core.py:551–559`. |
| 7 — Imutabilidade | **Não cumpre usando `Batida` como ARP.** `anotar` modifica registros e `apagar` executa DELETE físico. `app/ponto/registro_batida.py:337–409,431–455`. |
| 8.1 — Identificar trabalhador | **Parcial.** API autenticada e associação inequívoca ao cadastro. Disponibilidade permanente [não verificado]. `app/api/views_core.py:390–397`. |
| 8.2 — Obter hora confiável | **Parcial.** Usa servidor ou hora interpretada do aparelho. A confiabilidade exigida pelo item 2 permanece [não verificado]. `app/api/hora_do_aparelho.py:124–153`. |
| 8.3 — Gravar na ARP | **Não cumpre integralmente.** Descartes antecedem a criação e a tabela é mutável. `app/api/views_core.py:533–550`, `app/ponto/registro_batida.py:189–231`. |
| 8.4 — Comprovante | **Falta.** A confirmação visual não contém os elementos fiscais dos arts. 79–80. `app/templates/ponto/bater_ponto_v2.html:174–185`. |
| 9 — Impressão | Condicional à adoção do comprovante impresso. O desenho aprovado prevê PDF. Características da impressão regulamentar [não verificado]. |
| 10.1–10.8 — Campos | **Parcial.** Falta NSR (10.1). CPF cadastral (10.2), instante (10.3–4) e criação (10.5–6) disponíveis, com ressalva dos fusos originais. Canal/terminal são candidatos a 10.7. SHA-256 fiscal (10.8) falta demonstrar. `app/ponto/models.py:27–32,50–84`. |
| 11 — AFD | **Falta.** Gerador registrado como ausente. `app/docs/BACKLOG.md:2938`. |
| 12 — AFD por intervalo | **Falta.** Depende do gerador e do livro. `app/docs/BACKLOG.md:2938`. |
| 13 — Alta disponibilidade integral | **[Não verificado].** A configuração do banco e a fila local não demonstram disponibilidade de todas as etapas. `app/config/settings/saas.py:83–95`, `app/static/pwa.js:108–184`. |

**Correção do dossiê do livro:** a PWA remove da fila os registros confirmados ou deduplicados. O toque ignorado por proximidade de tipo oposto permanece como recusa local e deixa de ser reenviado. `app/static/pwa.js:152–183`.

## 3. Art. 74 contra o código

- **Caput e inciso I — Mesmo tipo em ±5 minutos:** uma retransmissão comprovadamente idêntica pode reaproveitar o registro. Suprimir dois toques reais pela proximidade temporal contraria a fidelidade exigida. `app/api/views_core.py:533–550`, `app/api/views.py:554–571`.
- **Inciso I — Tipo oposto em 60/300 segundos:** existe restrição temporal explícita, com perda da nova marcação. A exceção por marco próprio não elimina a incompatibilidade. `app/ponto/registro_batida.py:54–77,220–228`.
- **Caput — Férias:** risco direto de impedir o registro de trabalho efetivamente prestado. A Portaria fornecida não cria exceção para férias. Decisão jurídica indispensável. `app/api/views_core.py:411–413`.
- **Caput — Desligamento e situação inválida:** o texto não disciplina essas recusas cadastrais. É defensável exigir vínculo e identificação válidos. O tratamento de cadastro incorreto ou trabalho efetivamente prestado exige decisão jurídica. `app/api/views_core.py:406–416`.
- **Inciso II — Marcação automática:** não identifiquei fabricação de marcação contratual original nas duas APIs. Há inclusões manuais por justificativa e tratamento de pausa pré-assinalada, admissíveis dentro dos limites do art. 82. `app/ponto/services/justificativa.py:424–442`, `app/ponto/motor_calculo_v2.py:2194–2256`.
- **Inciso III — Autorização prévia:** exigir aprovação de HE para pagamento é compatível com registrar primeiro. A porta web ainda dispõe de fluxo de anuência e materialização posterior pelo DP. Se esse fluxo condicionar o registro original, colide com o artigo. `app/docs/LEIS.md:117`, `app/ponto/views.py:360–375`, `app/chamados/services/acoes_chamado.py:98–110`.
- **Inciso IV — Alteração:** substituir tipo ou horário e perder o original, ou modificá-lo posteriormente, esbarra na vedação. Tipo inferido pelo juiz pode existir como tratamento separado. `app/api/views_core.py:511–513,574–604`, `app/ponto/registro_batida.py:337–455`.
- **Geofence e desvio de escala:** registrar e sinalizar para revisão é compatível com o art. 74. `app/api/views_core.py:775–780`, `app/ponto/services/triagem_batida.py:488–507,721–733`.

## 4. Arts. 79 e 80 — comprovante campo a campo

| Exigência | Fonte atual ou lacuna |
|---|---|
| 79, I — Título regulamentar | Falta documento específico. `app/templates/ponto/bater_ponto_v2.html:174–185`. |
| II — NSR | Falta NSR fiscal. `app/ponto/models.py:30`. |
| III — Empregador | `Empresa.razao_social` e `cnpj`. Cadastro CEI/CAEPF/CNO, quando existente [não verificado]. `app/colaboradores/models.py:40–43`. |
| IV — Local | `Posto.endereco`, número, complemento, bairro, cidade e CEP. Preservar o local histórico aplicável. `app/colaboradores/models.py:221–237`, `app/ponto/models.py:93–106`. |
| V — Trabalhador | Nome e CPF cadastrais. Preservar a identificação no instante do registro. `app/colaboradores/models.py:321–322`. |
| VI — Data e horário | `Batida.timestamp`, sujeito à interpretação atual da hora do aparelho. `app/ponto/models.py:28,80–84`, `app/api/hora_do_aparelho.py:124–153`. |
| VII — INPI | Número do registro pendente segundo o aval x_6, item 5. Certificado efetivo [não verificado]. |
| VIII — SHA-256 da marcação | Falta hash fiscal da marcação. `app/ponto/models.py:27–84`. |
| IX — Assinatura do impresso | Obrigatória se adotado esse formato. Implementação [não verificado]. |
| 80, I — PDF assinado | Falta comprovante PAdES conforme art. 88, §1º, de 2022. Existe infraestrutura de PDF auditável reutilizável. `app/relatorios/pdf_base.py:106–136`. |
| II — Acesso após cada marcação | Falta acesso individual ao comprovante, sem solicitação ou autorização prévia. `app/templates/ponto/bater_ponto_v2.html:174–185`. |
| III — Extração das últimas 48h | Falta consulta/download dos comprovantes pelo trabalhador. `app/ponto/urls.py:11–15`. |

A FAQ 40 dispensa emissão física ou geração imediata se houver acesso eletrônico após cada marcação. A entrega durante desconexão e antes da chegada à ARP permanece questão operacional e jurídica [não verificado].

## 5. Art. 84 — espelho

| Inciso | Tela e PDF hoje / lacuna |
|---|---|
| I — Empregador | Tela sem identificação fiscal. PDF apresenta nome fantasia ou razão social, sem CNPJ nem cadastros complementares. `app/templates/ponto/espelho.html:24–33`, `app/relatorios/pdf_espelho.py:410–422`, `app/colaboradores/models.py:165–166`. |
| II — Trabalhador | Tela mostra nome e matrícula. PDF contempla nome, CPF, admissão e cargo, quando preenchidos. `app/templates/ponto/espelho.html:27`, `app/relatorios/pdf_espelho.py:421–422`. |
| III — Emissão e período | Tela mostra intervalo de apuração sem data de emissão. PDF apresenta emissão e período. `app/templates/ponto/espelho.html:24–33`, `app/relatorios/pdf_espelho.py:404,785–792`. |
| IV — Horário e jornada contratual | Tela mostra escala e previsto diário. PDF ainda usa início/fim do tipo global de escala. Faltam jornada contratual diária completa e pausas correspondentes ao vínculo histórico no PDF. `app/templates/ponto/espelho.html:143–144,224–245`, `app/relatorios/pdf_espelho.py:413–416,621–627`. |
| V — Originais e tratadas | Tela e PDF mostram marcas, sobras e retratadas. PDF também indica procedências em observações. Falta lastro de todas as originais, inclusões identificadas sistematicamente e pré-assinalação diária. `app/templates/ponto/espelho.html:248–271`, `app/relatorios/pdf_espelho.py:581–609,666–681`. FAQ 54. |
| VI — Duração realizada | Tela e PDF apresentam horas pagas e rubricas noturnas legais. Falta demonstrar duração integral realizada de cada jornada, com redução noturna aplicável, distinguível do pagamento. `app/templates/ponto/espelho.html:39–60,290–314`, `app/relatorios/pdf_espelho.py:547,563–565,615–632,693`. |

**Parágrafo único:** existe acesso autenticado ao próprio espelho por mês/ano na web e na API. Disponibilização efetiva mensal a todos os trabalhadores [não verificado]. `app/ponto/views.py:100–168`, `app/api/views.py:1350–1380`, `app/templates/core/dashboard_colaborador.html:52–58`.

## 6. Responsabilidades legais

| Dispositivo | Obrigação |
|---|---|
| Art. 81, §2º | Empresa cliente entrega prontamente o AFD quando solicitado pelo Auditor-Fiscal. Hasner deve prover sua geração. |
| Art. 85 | Empresa cliente disponibiliza arquivos e relatórios do tratamento no prazo mínimo de dois dias, a critério do Auditor-Fiscal. |
| Arts. 86 e 88 | Hasner, como desenvolvedora, assina AFD e AEJ em CAdES destacado `.p7s` e comprovante eletrônico em PAdES, com certificado válido ICP-Brasil. FAQs 28–34 e 44. A1 decidido no aval x_6, item 1c. |
| Art. 89, §§1–4 | Hasner fornece Atestado Técnico e Termo de Responsabilidade em PDF/PAdES, conforme modelo do portal gov.br, assinado pelos responsáveis técnico e legal com certificados de pessoa física. Cliente guarda e possui o atestado como condição de utilização. FAQs 43, 45 e 46. |
| Art. 91 | Hasner deve obter certificado de registro do REP-P no INPI e atender ao Anexo IX. Registro concedido [não verificado]. |

A Portaria de 2022 remete os leiautes AFD e AEJ ao portal gov.br e revoga os Anexos V, VI e VII antigos. Especificações físicas atuais dos três documentos [não verificado]. Geradores ainda pendentes em `app/docs/BACKLOG.md:2938`.

## 7. O que muda no desenho

- **Livro:** entra a ARP imutável, com eventos cadastrais, ajustes de relógio, eventos sensíveis e marcações, identidade histórica, NSR e hash. Captura nas duas APIs e POST web antes dos filtros de apuração, depois da identificação do trabalhador. Anexo IX, 6–8. `app/api/views_core.py:392–416`, `app/ponto/views.py:368–375`.
- **NSR:** cursor transacional por estabelecimento, gravação e atualização atômicas, trava curta encerrada antes dos juízes. No offline, atribuição ao ingressar duravelmente na ARP, preservando hora original. Custo de concorrência [não verificado]. Precedente `app/core/services/carga_semanal.py:35–40`. Tetos atuais de 26/62 consultas em `app/ponto/tests/test_selo_chokepoint_escrita.py:110–111`.
- **Contingência:** identidade estável do toque transmitida pelo coletor, fila durável, recuperação idempotente e alerta. Eliminar descarte definitivo de marcação fiscal. `app/static/pwa.js:108–184`. Procedimento para falha de todos os armazenamentos depende do jurídico [não verificado].
- **Tratamento:** preservar a L-025 na apuração. Espelho e AEJ passam a reconciliar originais do livro com tratamentos motivados, inclusive exclusões, inversões e inclusões. `app/docs/LEIS.md:76`, `app/relatorios/pdf_espelho.py:260–273`.
- **AFD/comprovante:** ambos leem a ARP. AEJ lê os fatos originais correspondentes ao AFD e os juízes do tratamento, conforme art. 82. Cadeia SHA-256 e demais detalhes do leiaute indicados no dossiê x_1, §4, dependem da conferência do leiaute oficial [não verificado].
- **Marco zero:** cadastro por empresa e eventos iniciais de identificação. O corte comercial aprovado no aval x_6, item 1b, precisa ser validado juridicamente quanto ao início das obrigações. `app/colaboradores/services/estrutura.py:64–106`.
- **Assinatura:** `cryptography` e ReportLab disponíveis. PAdES/CAdES válidos precisam de prova específica. Certificado externo ao repositório e execução protegida conforme aval x_6, item 1c. `app/requirements.txt:28–32`. Implantação da chave [não verificado].

## 8. Tamanho das fatias

Estimativas de desenho em linhas novas ou alteradas de produto/teste [não verificado]. Contagens dos precedentes obtidas com `wc -l`. [nao verificado]

| Fatia | Produto | Teste | Entrega e dependência | [nao verificado]
|---|---:|---:|---|
| Livro | 620–870 | 800–1.250 | ARP, captura, NSR, eventos e contingência. |
| AFD | 240–380 | 320–500 | Leiaute, exportação, CRC, assinatura CAdES. Depende do livro, leiaute e INPI. |
| Comprovante | 190–320 | 240–400 | PDF/PAdES, titularidade, acesso e 48h. Depende do livro, INPI e assinatura. |
| AEJ | 320–450 | 450–650 | Gerador, fontes e motivos. Depende do livro e juízes concluídos. |
| Complemento do espelho | 100–160 | 150–230 | Adequações do art. 84 junto à fatia AEJ. |
| Arquivos fiscais | 130–220 | 180–300 | Geração e download por estabelecimento/período, com autorização. `app/relatorios/views.py:1215–1321`. |

**Partição do livro:** L1 cadastro, vigência, estrutura ARP e eventos (190–260/200–330). L2 captura, NSR, hash e concorrência (210–280/280–420). L3 offline, relógio e recuperação de falha (220–330/320–500). Precedentes `app/ponto/registro_batida.py` (513 linhas), `app/core/services/carga_semanal.py` (133), `app/ponto/tests/test_f4e_ordem_batida.py` (546) e `app/ponto/tests/test_selo_chokepoint_escrita.py` (576).
**AFD:** comparação com `app/folha/export.py` (1.580 linhas, especialmente 38–50, 327–369 e 614–642), `app/folha/tests/test_haiku_export.py` (175).
**Comprovante:** comparação com `app/relatorios/pdf_base.py` (188 linhas), `app/holerite/comprovante.py` (128) e `app/holerite/tests/test_selo_comprovante.py` (183). Trabalho do cliente Android nativo excluído da estimativa [não verificado].
**Ordem:** livro → AFD → comprovante → AEJ/espelho → Arquivos fiscais. Fundamento no Anexo IX, 8 e 11, e arts. 82–84.

## 9. Juízes de que o AEJ depende

- **DIA-DA-BATIDA-JUIZ-UNICO:** dia da jornada, pares E/S e sobras, inclusive virada de data. Contrato ainda 19/20. `app/docs/BACKLOG.md:1951`.
- **Célula/vínculo diário:** horário contratual, pausas e DNA histórico. Restam dívidas de lastro e trilha. `app/escala/alimentacao.py:248–308`, `app/docs/BACKLOG.md:2998`.
- **O280:** duração contratual/noturna, ausências, DSR e banco de horas datado. Migração ainda em curso segundo BACKLOG. `app/docs/BACKLOG.md:1785`, `app/core/regua_cct.py:511–517`.
- **INTERVALO-PELO-ADMIN:** classificação da saída e retorno efetivamente marcados. Contrato aguardando autorização. `app/docs/BACKLOG.md:2954`.

## 10. Conferência dos textos do glossário

- **Primeiro texto:** revogação da Portaria 1.510/2009 [não verificado] nos artigos fornecidos. Os três tipos estão corretos (arts. 75–78). Precisar REP-C como modelo com certificado de conformidade segundo requisitos do INMETRO (art. 90), REP-A durante a vigência do instrumento coletivo (art. 77) e REP-P em servidor **dedicado** ou nuvem (art. 78).
- O enquadramento pretendido do Hasner como REP-P corresponde ao aval x_6, item 1a. Recomenda-se escrever «O módulo registrador do Hasner WK foi concebido como REP-P e está em adequação aos requisitos legais». INPI pendente conforme aval x_6, item 5. `app/templates/core/glossario.html:144–156`.
- **Segundo texto:** identificação, fidelidade, retenção pelo prazo legal, comprovante e AFD estão corretos em essência. A frase sobre alteração pelo empregado é insuficiente: a proibição alcança qualquer alteração dos originais pelo sistema (art. 74, IV e Anexo IX, 7). O comprovante pode ser d

[truncado em 20000 de 20428 caracteres]

## 31/12 20:05 · sessao c93020193ff4 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutantes | onde: app/core/tests/test_glossario_rep_p.py:6

Diff entregue na cópia, sem commit. [nao verificado]

- **V-1** — Enquadramento como REP-P e registro no INPI pendente. `app/templates/core/glossario.html:144`
- **V-2** — Obrigações atualizadas, preservando tolerância, selfie e GPS. `app/templates/core/glossario.html:149`
- **V-3** — Cinco pendências explicitadas. `app/templates/core/glossario.html:156`
- **V-4** — Conformidade somente com a CLT. `app/templates/core/landing.html:20`
- **V-5** — Dois testes sobre respostas renderizadas, com imports no topo e sem leitura do relógio. `app/core/tests/test_glossario_rep_p.py:1`

**Teto conferido por numstat**

| Arquivo | Adições | Remoções |
|---|---:|---:|
| glossario.html | 5 | 5 |
| landing.html | 1 | 1 |
| test_glossario_rep_p.py (novo, no-index) | 20 | 0 |
| Produto | **6** | **6** |

**Três mutantes para o Code plantar**

| Onde | Trecho literal | Troca | Assert que deve falhar |
|---|---|---|---|
| glossario.html:145 | `O Hasner WK se enquadra como REP-P.` | `O Hasner WK é legalmente válido como REP-C.` | test_glossario_rep_p.py:9 |
| glossario.html:156 | `Pendente: registro no INPI, atestado técnico, AFD, AEJ e comprovante de marcação.` | `Pendente: implementar exportação AFD no formato Portaria 671/2021.` | test_glossario_rep_p.py:11 |
| landing.html:20 | `em conformidade com a CLT.` | `em conformidade com a CLT e a Portaria 671/2021 do MTE.` | test_glossario_rep_p.py:19 |

O RED esperado corresponde às mesmas frases ausentes na base. Execução e certificação de RED, mutantes e suíte [nao verificado]. [nao verificado]

Perguntas de lei: 0.

## 31/12 20:04 · sessao 8550b2c2aa81 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: abrir fatia 8 | onde: app/docs/CORTES.md:3913

**Conferência item por item**

- (1) Confere. Vigência pelo cadastro, semana de segunda a domingo e exclusão da dobra do feriado. A semana mista resulta em 42h34min17s. app/core/regua_cct.py:316; app/docs/CORTES.md:1190 e 3863.
- (2) Confere. F7-N, F5-S, F8-2 e F8-5 respeitam o corte. O cadastro do degrau permanece na obra própria. app/ponto/tests/test_o280_bateria_da_lei.py:1780; app/docs/LEIS.md:113; app/docs/BACKLOG.md:1056.
- (3) Confere. Exclusões da 12x36 e SDF, conforme as cláusulas 38 e 25. HE decidida pela L-097. app/docs/LEIS.md:976,966,117.
- (4) Confere. Medição somente leitura e pela função real. O número corrigido ainda está [nao verificado]. CLAUDE.md:25.
- (5) Confere. A emenda expressa autoriza três voltas, folga de 15% e guarda da fatia. CLAUDE.md:275-280; x_1_aval.txt:21.
- (6) Confere. Mantém prova pela regra, proteção do dinheiro, dependências, vaga e B3. app/docs/CORTES.md:3913-3916; .claude/skills/paradas-e-avais/SKILL.md:20.
- (7) Confere. AVISO único deste bloco, com os cinco conteúdos pedidos. Preserva o AVISO do bloco anterior. x_1_aval.txt:23-24.

**Observações**

1. Art. 8 exige média no mês-calendário. Preservar também o tratamento mensal da 24x48 e demais ciclos previsto no corte anterior. app/docs/CORTES.md:1192,2448.
2. Art. 11, §7, trata de um sexto do **valor** das extras e demais parcelas variáveis. Considerar percentuais diferentes e adicional noturno. O Domínio atualmente calcula esses reflexos. app/folha/export.py:528-534.
3. Art. 11 também contempla repouso já remunerado do mensalista, incorporação de 16,667% para horistas e regimes especiais. Alcance desses regimes na frota [nao verificado].
4. Art. 12 preserva ausências legalmente justificadas e veda acumular repouso e feriado coincidentes. Atraso aprovado convive com o corte da casa. Horário incompleto **injustificado** exige esclarecer a perda do repouso, pois o corte trata das ausências aprovadas. app/docs/CORTES.md:4194-4196.
5. Na fatia 8, preservar também a obrigação da extra declarada, os casos pendentes de pausa e o destino do chamador de `he_por_periodo`. app/docs/RELATO.md:31873; x_4_perguntas_e_medida.md:29-34.
6. Os tetos fecham aritmeticamente, 278−56=222 e 218−28=190. Estimativa original confirmada. A decomposição de 56 e 28 foi informada pela sessão. app/docs/RELATO.md:31876; documentação da decomposição [nao verificado].
7. A condição das 19:42 foi informada como cumprida. Laudos, certificação dos 23.779 testes e commit 666ea50762 [nao verificado].

**Casos de origem:** fecham ambos. 120÷6=20 min, fórmula atual 120÷5×2=48 min, e falta injustificada resulta em um repouso perdido e zero reflexo. x_2_portaria_2041_oficial.txt:5; app/ponto/motor_calculo_v2.py:3963-3990.



## 31/12 20:04 · sessao 092b735a83d8 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: certificação pelo Code | onde: app/core/tests/test_o20_contrato_julga_codigo.py:223

- `test_contract_filtros_painel.py:16,27,65` — importação e aplicação de `markup_sem_prosa`.
- `test_central_filtro.py:9,73,75,98` — remoção do import de `timezone` e substituição das três leituras pelo instante congelado.

**Contagem:** +6 / −6 linhas de teste. Saldo zero. Zero linhas de produto. [nao verificado]

**Mutantes para o Code:** retirar a integração com `censo_fonte` ou restaurar as chamadas de `timezone` nos respectivos arquivos.

Sintaxe conferida, chamadas de asserção idênticas e diff sem erros de whitespace. Censos e execução dos testes [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 31/12 20:03 · sessao 3490a0ca5b99 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code | onde: app/ponto/tests/test_smoke_gaveta_ausencia.py:119

- Linha 4: importados `UTC` e `datetime`.
- Linha 11 original: removido o import de `timezone`.
- Linha 119: `lavrado_em=datetime(2026, 12, 31, 12, tzinfo=UTC)`.

**Contagem:** 2 adições, 3 remoções, saldo −1. Zero linhas de produto.

Mutante para o RED: restaurar `timezone.now()` e seu import. O selo deve acusá-lo (app/core/tests/test_selo_teste_sem_relogio.py:67).

Diff conferido. Suite e RED [nao verificado]. [nao verificado]

## 31/12 20:02 · sessao 5c60faf4747b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: abrir o construtor do acerto | onde: CLAUDE.md:214 [nao verificado]

**Não falta palavra do Ronald.**

- O novo corte autoriza expressamente uma volta nos três arquivos de teste, superando a restrição dos avais anteriores apenas nesse ponto. Zero linha de produto e censos intactos. (x_1_aval.txt:4-6; app/docs/LEIS.md:62)
- O comboio seguinte ao c69 respeita a autorização e a dependência do Vincular sobre a Central. (x_1_aval.txt:4; app/docs/CORTES.md:4658)
- O acerto do quadro segue a fonte autorizada. O congelamento anterior foi revogado. (app/docs/GRADE-MESTRA.md:2; app/docs/PROMPTS.md:3495 e 3520)
- A dispensa do leitor está expressa no aval. As verificações da obra continuam obrigatórias. (x_1_aval.txt:8; .claude/skills/cura-e-selos/SKILL.md:38-57)

**Observações**

1. Preservar o RED evidenciado, os defeitos plantados e a verificação final Codex nas peças de mão dupla. (.claude/skills/cura-e-selos/SKILL.md:50-57; CLAUDE.md:22)
2. Certificar a inteira na árvore exata do pouso, com `pista_certifica.sh`, e manter o APROVA-DIFF da gaveta. (.claude/skills/suite-e-pistas/SKILL.md:47; x_5_aval_da_gaveta.txt:12)
3. Os commits citados, os dois arquivos de teste ausentes na cópia e o resultado experimental do acerto estão [nao verificado]. [nao verificado]
4. O registro atualizado do AEJ-GERADOR, o verde das 19:28, as 190 linhas e a retomada da publicação do RELATO estão [nao verificado]. [nao verificado]

Pode começar dentro da volta concedida. Se ela falhar, vale novamente o limite literal do aval. (CLAUDE.md:31; x_1_aval.txt:4)

## 31/12 20:02 · sessao 0263e1dfc3d5 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar brief dos textos e conferir dossie na janela autorizada | onde: app/templates/core/glossario.html:144

**Não falta outra palavra do Ronald para os dois textos.** O item (5) os autoriza expressamente. A construção das cinco fatias fiscais exige novo aval (CLAUDE.md:29, conforme o anexo fornecido).

- Glossário — corrigir REP-C para REP-P, retirar a declaração de validade legal e listar as cinco pendências (app/templates/core/glossario.html:144–156).
- Entrada — retirar somente a referência à Portaria 671 da declaração de conformidade, preservando a CLT (app/templates/core/landing.html:20).
- O rito e a classificação prevista como mão dupla são compatíveis com a regra viva, sujeitos à confirmação do diff (CLAUDE.md:163; bin/mao_unica.py:254).
- A L-025 e a L-030 continuam aplicáveis (app/docs/LEIS.md:76 e 78).

**Observações**

1. As duas leituras anteriores e o horário de recebimento do aval estão [nao verificado]. Registrar a cronologia informada e respeitar o teto de uma conferência restante.
2. Conferir as duas cópias da Portaria com a ressalva expressa e registrar os documentos oficiais faltantes. Disponibilidade dos arquivos [nao verificado].
3. O BACKLOG e a GRADE-MESTRA ainda registram a espera pelo requisito legal. Cumprir também o registro das fatias e a abertura do PROXIMO previstos no aval (app/docs/BACKLOG.md:2938; app/docs/GRADE-MESTRA.md:266).
4. Preservar a verificação final pelo Codex e a conferência pela sessão na árvore certificada, antes do pouso (.claude/skills/cura-e-selos/SKILL.md:50–57).

O aval foi conferido pelo anexo raspado fornecido. Sua presença em arquivo na cópia está [nao verificado].

## 31/12 19:10 · sessao a71b7a0af9d7 · SMOKE-CONTAS-SETORES-INTERMITENTE · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: encaminhar para leitura final | onde: app/core/tests/test_smoke_contas_setores.py:177

**1. Cobertura dos defeitos**

- Lista permanentemente ocupada estoura o prazo da espera. `app/core/tests/test_smoke_contas_setores.py:177-186`
- Lista sem atualização continua sujeita às conferências de conteúdo e ao `afterSwap` obrigatório. O mutante apresentado falhou nos seis subtestes. `app/core/tests/test_smoke_contas_setores.py:229-231,284-295` `x_4_aval.txt:78`
- Resposta atrasada continua sujeita à conferência da identidade da gaveta e do endereço. `app/core/tests/test_smoke_contas_setores.py:294-295`
- Cliques duplos permanecem consecutivos, com conferência da sequência exata de POSTs e da previsão única. `app/core/tests/test_smoke_contas_setores.py:219,230,244-245,259,329-330`

**2. Resposta atrasada**

- A resposta de `exigir` é retida pelo navegador de teste. As duas esperas com `false` permitem abrir a outra gaveta antes da liberação. `app/core/tests/test_smoke_contas_setores.py:288-292,322-323` `app/core/tests/navegador_com_portas.py:164-176`

**3. Sobreposição de pedidos**

- `gravando` tem espera na entrada e entre conversão, busca, vínculo, desfazer, criação, classificação e recarga. `app/core/tests/test_smoke_contas_setores.py:215-249`
- `continua` tem espera na entrada de cada `gravar`, nas buscas, na redefinição e antes de exigir. O GET da lista nasce na microtarefa da resposta POST. `app/core/tests/test_smoke_contas_setores.py:254-283` `app/templates/core/config/contas_setores.html:173-180`

**4. Conferências e prazo**

- Filtro de console, conferências e prazo preservados. `app/core/tests/test_smoke_contas_setores.py:178-182,316,325-335`
- Placar informado registra 12/12 rodadas verdes e mutante vermelho. `x_4_aval.txt:64-78`

Hash da cópia sem confirmação independente. [nao verificado]

## 31/12 19:08 · sessao 66435b422b52 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: Code validar RED e mutante | onde: app/ponto/tests/test_intervalo_admin.py:167

- **N-1:** escala 12x36, pausa e âncora configuradas conforme a sonda. `app/ponto/tests/test_intervalo_admin.py:168`
- **N-2:** marcas corrigidas, expectativas `(2, 660)` e `(0, 660, 1)`, com preservação do vizinho. `app/ponto/tests/test_intervalo_admin.py:173`
- **N-3:** zero linhas adicionais, máximo de 153 colunas. `app/ponto/tests/test_intervalo_admin.py:167`

**Teto conferido:** 290/290 de teste e 368/368 de produto. [nao verificado]

**Mutante:** substituir `valor = acao == CONFIRMAR` por `valor = False` em `app/ponto/registro_batida.py:348`. RED esperado na afirmação posterior à confirmação [nao verificado].

Sintaxe válida. Diff entregue na cópia. Suíte e RED pendentes de certificação pelo Code. [nao verificado]

## 31/12 19:06 · sessao ad3ab70fc2d5 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: não cabe | proximo: aval curto para A, B e C, seguido de nova certificação | onde: CLAUDE.md:31

**1. A LEI**

- L-004 exige escopo literal. Esgotado o teto, cabe reduzir ou encerrar (app/docs/LEIS.md:62, CLAUDE.md:231-236).
- Central: “a peca segue como esta” e “Proibido [...] mudar outro teste”. O adiamento ao próximo comboio não autoriza novas edições (anexo x_2_aval_central.txt:6-10). [nao verificado]
- Gaveta: “sobe como esta” e “sem mexer na arvore”. A volta excepcional já foi consumida (anexo x_3_aval_gaveta.txt:4-7).
- A inteira verde continua obrigatória. Comboio vermelho se separa (CLAUDE.md:175-176, .claude/skills/raias-e-pouso/SKILL.md:41-46).
- Precedente direto: dois testes derrubados pela junção receberam aval específico para quatro linhas de teste e nova leitura final (app/docs/CORTES.md:3235, app/docs/LEIS.md:824).
- **LACUNA específica:** inexiste regra expressa dispensando a contagem de volta para reparos na inteira após esgotamento do teto. A dispensa existente refere-se à volta intermediária (CLAUDE.md:150-154).

**2. O CONTEÚDO**

- **A resolve:** `markup_sem_prosa` remove comentários Django e HTML. Preserva scripts e comentários JS (app/core/censo_fonte.py:125-133). O import satisfaz o censo dos migrados (app/core/tests/test_o20_contrato_julga_codigo.py:225-231).
- Testes 01 e 02 conservam os oito filtros, quatro disparadores e unicidade dos IDs. O botão ativo plantado com filtro faltante continua vermelho (app/chamados/tests/test_contract_filtros_painel.py:28-47).
- Teste 03 continua encontrando `function atualizarPlacar`. Persiste a fragilidade de aceitar `filtros-efetivos` também em comentário JS (app/templates/chamados/painel_gestao.html:252-264, app/chamados/tests/test_contract_filtros_painel.py:49-58).
- Testes 04 e 05 conservam as exigências de atributos do recorte e autocomplete (app/chamados/tests/test_contract_filtros_painel.py:60-78).
- Confirmação experimental dos cinco testes e dos demais defeitos plantados [nao verificado]. [nao verificado]
- **B e C resolvem:** ambas as cenas já congelam 31/12 às 12h por herança. Usar instante fixo UTC elimina as chamadas acusadas, preservando a fixture (app/chamados/tests/test_resolver.py:42-44, app/chamados/tests/test_central_filtro.py:63-101, app/ponto/tests/test_smoke_gaveta_ausencia.py:104-120).

**3. OUTROS CENSOS**

A leitura executada em memória confirmou ausência de acusações adicionais por empréstimo de setup, lançamento Chromium e cobertura de portas (app/core/tests/test_selo_freeze_setup_nao_emprestado.py:115, app/core/tests/test_selo_smoke_processo.py:2555, app/core/tests/test_contract_smoke_porta.py:38).

Comando sem banco para conferir esses cinco censos conjuntamente, em ambiente com Django instalado [nao verificado]:

```bash
cd app && python -B -c 'from django.conf import settings; settings.configure(); import django, unittest; django.setup(); unittest.main(module=None)' \
  core.tests.test_o20_contrato_julga_codigo.CensoDosContratosTest \
  core.tests.test_selo_teste_sem_relogio.TesteSemRelogioTest \
  core.tests.test_selo_freeze_setup_nao_emprestado.SeloFreezeSetupNaoEmprestadoTest \
  core.tests.test_selo_smoke_processo.SmokeProcessoTest.test_todo_lancamento_de_chromium_passa_pelo_helper \
  core.tests.test_contract_smoke_porta.ContratoSmokePortaTest
```

## 31/12 19:04 · sessao cd4c7135042c · - · - · origem=Ronald (tmux)

A cabe tecnicamente: a limpeza remove apenas comentários Django e HTML, substituindo-os por espaço (`app/core/censo_fonte.py:125–133`). Preserva `<script>` e comentários JavaScript.

- 01 mantém os oito filtros e os quatro disparadores, inclusive rejeitando botão ativo com filtro faltante (`app/chamados/tests/test_contract_filtros_painel.py:28–41`).
- 02 mantém a unicidade dos IDs (`:43–47`).
- 03 continua encontrando `function atualizarPlacar`, a leitura de `filtros-efetivos` e o `.catch(` (`:49–58`, `app/templates/chamados/painel_gestao.html:252–264,297`). O comentário JS também continua presente (`:253–256`).
- 04 conserva os cinco atributos dos dois fragmentos ativos (`app/chamados/tests/test_contract_filtros_painel.py:60–67`, `app/templates/chamados/partials/_lista_chamados.html:2–5`, `_lista_resumo.html:2–5`).
- 05 mantém a exigência de `autocomplete="off"` (`app/chamados/tests/test_contract_filtros_painel.py:69–78`, `app/chamados/views.py:881–884`).

Nenhuma dessas verificações perde conteúdo ativo. A confirmação experimental de todos os defeitos plantados, incluindo os dois mencionados no aval, permanece [nao verificado].

## 31/12 19:04 · sessao b649b4100005 · - · - · origem=Ronald (tmux)

**Não cabe automaticamente.** O teto de linhas comporta A, mas o escopo do aval é literal (CLAUDE.md:31-32, app/docs/LEIS.md:62). Esgotadas as voltas, cabe reduzir ou encerrar (CLAUDE.md:231-236,277-281).

- A regra de retorno ao construtor sem gastar verificador refere-se à volta do meio (CLAUDE.md:150-154). A dispensa para a íntegra após a última volta é **LACUNA**.
- A inteira verde continua obrigatória (CLAUDE.md:175-176, .claude/skills/cura-e-selos/SKILL.md:44-51). Comboio vermelho exige separação (.claude/skills/raias-e-pouso/SKILL.md:41-46).
- Os avais fornecidos limitam expressamente a última volta. Central: “segue como esta”, “Proibido [...] mudar outro teste”. Gaveta: “sobe como esta” e “sem mexer na arvore” (anexos fornecidos; respectivos arquivos físicos [nao verificado]). [nao verificado]
- Precedente direto: dois testes derrubados pela junção receberam aval específico de quatro linhas de teste, releitura e leitura final nova (app/docs/CORTES.md:3235, app/docs/LEIS.md:824).
- A saída é pedir aval curto para os três reparos e recertificar a árvore. O próximo comboio continua condicionado à inteira verde (CLAUDE.md:175-176). [nao verificado]

## 31/12 19:00 · sessao 1171975f38bb · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: achado | proximo: Code rodar as suítes e os mutantes | onde: app/ponto/services/intervalo_admin.py:157

Diff entregue na cópia, sem commit. [nao verificado]

### K-1 a K-9

- **K-1** — Montagem de col990 com as marcas 07:00, 13:20, 14:20 e 15:20. O teste exige 440 minutos trabalhados, pausa indenizada de 60 para zero, dois turnos para um, vizinho preservado e reversão da conta. `app/ponto/tests/test_intervalo_admin.py:33`, `:68`.
- **K-2** — Montagens `aberto`, `duas_longas` e noturna do item 4 incorporadas. A noturna usa escala 6x1, das 22:40 às 07:00, e exige 440 minutos trabalhados. Seu resultado na pista permanece [nao verificado]. `app/ponto/tests/test_intervalo_admin.py:149`, `:157`, `:167`.
- **K-3** — Trava e derrubada condicionadas à marca de intervalo. Flip humano recuperou a trava anterior. A releitura conserva a recusa quando surge uma confirmação sem a trava da empresa. `app/ponto/registro_batida.py:388`, `:413`, `:436`, `:506`, `:512`; `app/ponto/services/flip_batida.py:24`.
- **K-4** — As três antecipações de trava foram examinadas individualmente.
  - `acoes_chamado.py:389` permanece necessária nas chamadas diretas. Dispensa a aquisição repetida quando a empresa já está travada. A batida é lida depois da trava do colaborador, em `:404`.
  - `fio.py:1025` permanece somente para `estado_primeiro`, porque `reler_chamado_vivo` trava o colaborador em `acoes_chamado.py:65`. A leitura das batidas ocorre posteriormente, em `fio.py:1037`.
  - `regularizacao_ext.py:106` permanece porque os alvos são lidos depois das travas, em `:130` e `:135`. Condicionar essas antecipações à marca exigiria leitura adicional ou alteração da ordem existente.
- **K-5** — Dublês completados exclusivamente com `is_intervalo`. `app/ponto/tests/test_feriado_um_juiz.py:171`, `:234`; `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:48`; `app/ponto/tests/test_resolver_f1a.py:217`; `app/chamados/tests/test_fila_validar_lote.py:52`.
- **K-6** — Selo exige três botões na linha e os três dentro do painel. `app/core/tests/test_selo_espelho_sinais.py:114`.
- **K-7** — Leitura das ofertas tolera batidas sem o atributo e exige oferta exclusivamente na saída correta. `app/colaboradores/tests/test_intervalo_admin_calendario.py:23`; `app/ponto/services/intervalo_admin.py:142`.
- **K-8** — O defeito demonstrado pela montagem aberta estava na exigência de lavratura do oráculo. Corrigido pela conclusão efetiva do motor. `app/ponto/services/intervalo_admin.py:157`.
- **K-9** — `relavrar` utiliza `apos_lavra`. Ausência da conclusão ou falha técnica recusa o ato com a frase prevista. Retirada integralmente a passagem acrescentada de `lavras_completas`. `app/ponto/services/intervalo_admin.py:157`; `app/ponto/services/fechamento.py:2323`, `:2367`, `:2382`.

### Teto

Medido por `git diff --numstat 6a41a8ed76`.

| Peça | Adições | Teto |
|---|---:|---:|
| Produto | 368 | 370 |
| Testes | 290 | 290 | [nao verificado]

Análise sintática e `git diff --check` concluídos sem erros. Nenhuma linha Python acrescentada acima de 160 colunas. Suítes, RED e mutantes [nao verificado], conforme o rito solicitado.

### Doze defeitos para plantar

Os mutantes abaixo estão especificados para o Code executar. Todos permanecem [nao verificado] quanto ao resultado da execução.

| Nº | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `turnos = [t for t in antes if t.data_turno == dia]` → acrescentar logo depois `if len(turnos) != 1: return [], 'Exige turno único.'` em `app/ponto/services/intervalo_admin.py:83`. | `test_origem_par_repetir_desfazer`, `test_oferta_e_desfazer_mesma_saida_e_custo_do_mes`. |
| 2 | `Batida.objects.filter(pk__in=dados['pks']).update(is_intervalo=valor)` → usar `dados['pks'] if valor else dados['pks'][:1]` no filtro. `app/ponto/registro_batida.py:353`. | `test_origem_par_repetir_desfazer`. |
| 3 | `if vao < motor._intra_minima(dia, bruto) - TOLERANCIA_INTRA_MIN:` → retirar `- TOLERANCIA_INTRA_MIN`. `app/ponto/services/intervalo_admin.py:65`. | `test_limites_da_pausa_devida`. |
| 4 | `if vao > 120:` → `if vao > 121:`. `app/ponto/services/intervalo_admin.py:63`. | `test_limites_da_pausa_devida`. |
| 5 | `if paga:` e `if competencia_ja_paga(*chave):` → `if False:` nos respectivos pontos. `app/ponto/services/intervalo_admin.py:58`, `:214`. | `test_entregas_recusam_as_duas_acoes`, `test_entrega_entre_batida_e_passada`. |
| 6 | `if gravada.is_intervalo and _derrubar_intervalo(gravada, acao, ator or getattr(request, 'user', None)):` → `if False:`. `app/ponto/registro_batida.py:436`. | `test_alteracao_de_qualquer_ponta_e_foto`, inclusive a confirmação concorrente sem trava. |
| 7 | `if not lavradas:` → `if not lavradas or not linhas_do_periodo(colab, dia, dia, versao='oraculo').get(dia):`. `app/ponto/services/intervalo_admin.py:163`. | `test_termina_em_entrada_e_conserva_pendencia`. |
| 8 | `if len(pares) != 1 or [b.pk for b in pares[0]] != [b.pk for b in bs]:` → trocar `len(pares) != 1` por `not pares`. `app/ponto/services/intervalo_admin.py:187`. | `test_duas_duplas_e_marca_de_trabalhou`. |
| 9 | `if not lavradas:` → `if False:`. `app/ponto/services/intervalo_admin.py:163`. | `test_trilha_e_lavra_falham_atomicamente`, `test_falha_da_passada_tem_retry`. |
| 10 | Retirar `not tem_acao(ator, 'regularizar_batida') or` de `app/ponto/services/intervalo_admin.py:169` e `or not tem_acao(request.user, 'regularizar_batida')` de `app/ponto/views.py:3532`. | `test_competencia_11_e_permissao`, `test_sem_permissao_sem_botao`. |
| 11 | Inserir `return` imediatamente após `relavrar(colab, dia)` e antes de `ch, _ = ChamadoColaborador.abrir(...)`. `app/ponto/services/intervalo_admin.py:223`. | `test_passada_celular_e_manual_entram_na_resolver`. |
| 12 | `if any(nova.colaborador_id == log.objeto_id and ini < nova.timestamp < fim for nova in novas):` → `if True:`. `app/ponto/services/intervalo_admin.py:239`. | `test_passada_sem_conflito_ate_duas_consultas`. |

**Pendente da sessão** — confirmar a montagem noturna, o verde dos testes antigos e novos e a morte dos doze mutantes [nao verificado]. [nao verificado]

_2691 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
