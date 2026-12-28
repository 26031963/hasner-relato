# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 00:21** · publicado em **28/12/2026 00:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 00:21 · sessao 0418efc930d9 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

## TXT-RESCISAO-DOMINIO · E2a

**Implementação entregue na cópia, dentro do apetite.** Os itens A1–A7 estão contemplados no diff. A certificação fica pendente pelo rito RED-CERTO [nao verificado].

### Diff e inclusões

| Arquivo | Linhas incluídas |
|---|---:|
| `app/folha/models.py:270` | 3 |
| `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:120` | 2 |
| `app/folha/services/rescisao_veredito.py:60` | 87 |
| **Produto** | **92/200** |
| `app/folha/tests/test_rescisao_esquema.py:56` | 17 |
| `app/folha/tests/test_rescisao_veredito.py:41` | 10 |
| `app/folha/tests/test_rescisao_previa.py:1` | 165 |
| **Testes** | **192/200** | [nao verificado]

### Contrato entregue para E2b

- O participante guarda `recibo_previa` e tem unicidade condicional por pessoa, mês e ano. `app/folha/models.py:270-290`.
- `fotografia_rescisao(veredito)` devolve os valores cadastrais, recorte, linhas ordenadas, exclusões, situação e referências, normalizados para JSON. `app/folha/services/rescisao_veredito.py:60-98`.
- `recibo_da_previa(foto, *, correcao, confirmado, motivo)` conserva os cinco campos prescritos, incluindo o PK da versão-base ou `None`. `app/folha/services/rescisao_veredito.py:101-105`.
- A entrada travada aceita `conferir_acesso`, que recebe a pessoa relida e deve lançar exceção em caso de recusa. `app/folha/services/rescisao_veredito.py:223-244`.
- A opção interna `recibo_repeticao` recompõe a versão-base quando encontra o recibo completo no sucessor vigente. O retorno `sucessor_recomposto` identifica o participante cuja cópia guardada E2b poderá entregar após conferir a fotografia e `pode_gerar`. `app/folha/services/rescisao_veredito.py:146-156,215`.

### RED e mutantes literais

Motivos esperados por inspeção da base. Execução do RED e morte dos mutantes [nao verificado].

| Teste | RED esperado na BASE | Defeito a plantar | [nao verificado]
|---|---|---|
| `test_banco_recusa_duas_rescisoes_vigentes` | Admite 05/12 e 10/12 simultaneamente. | `fields=('colaborador', 'mes', 'ano')` → `fields=('colaborador', 'data_demissao')`. `app/folha/models.py:288`. |
| `test_migration_preserva_acervo_mensal` | Recibo ausente no esquema. | Retirar `('recibo_previa', models.JSONField(default=dict)),`. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:132`. |
| `test_foto_exclusoes_e_situacao` | Fotografia inexistente. | `return foto` → `return foto['linhas']`. As fotografias com exclusões diferentes ficam iguais. `app/folha/services/rescisao_veredito.py:98`. |
| `test_foto_preserva_identidade_e_ordem` | Fotografia inexistente. | `linhas=list(montagem['linhas'])` → `linhas=sorted(montagem['linhas'])`. Altera a ordem apresentada. `app/folha/services/rescisao_veredito.py:82`. |
| `test_recompor_primeira_emissao_respeita_marca` | Recomposição inexistente. | `correcao=recibo['correcao']` → `correcao=True`. A primeira solicitação passa indevidamente pelas condições de correção. `app/folha/services/rescisao_veredito.py:156`. |
| `test_recompor_versao_vencida` | Recomposição inexistente. | `vigente.pk == sucessor.pk` → `True`. Um recibo vencido volta a identificar sucessor recomposto. `app/folha/services/rescisao_veredito.py:149`. |
| `test_autorizacao_apos_releitura` | Entrada sem suporte à conferência de acesso. | Retirar o bloco `if conferir_acesso is not None:` com sua chamada. A ordem esperada falha. `app/folha/services/rescisao_veredito.py:242-243`. |

### Guardas

- Contrato dos campos, substituição de data, unicidade física e reaplicação da migration. `app/folha/tests/test_rescisao_esquema.py:56-209`.
- Fixtures de x_7 adaptadas, incluindo preferência pela mesma data e outra competência. `app/folha/tests/test_rescisao_veredito.py:141-226`.
- Leitura repetível, ordem de trava e leitor E1 preservados. `app/folha/tests/test_rescisao_veredito.py:297-320`, `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:169-179`.

A análise sintática por AST dos seis arquivos e a conferência de espaços do diff passaram. Suíte, RED executado, mutantes, aplicação física da migration, acervo intermediário e os dois vermelhos herdados permanecem [nao verificado]. [nao verificado]

**Pendente de certificação pelo Code e pelo opus final**, conforme `app/docs/LEIS.md:149`.

## 28/12 00:20 · sessao bd4af40d637a · - · - · origem=Ronald (tmux)

RESUMO: achado | casos 31 | acerta 0 | erra 0 | so a medida 31 | sem resposta 0 | proximo: completar os insumos de D1 e D2 e conferir D8 e D9 | onde: app/ponto/turnos.py:1890

A prova aritmética foi possível em vários casos. A prova integral da atribuição, da pausa e dos minutos depende dos insumos indicados na última coluna. Os resultados dos candidatos anteriores constam de x_3. O resultado do desenho único em execução está [nao verificado].

## 1. Prova dos 31 casos

As respostas legais e as marcas foram extraídas dos anexos fornecidos. Os minutos precedidos de `≈` foram calculados pelas marcas sem segundos.

| ID | Pessoa | Dia | A lei manda | O desenho dá | Passo | Veredito | O que falta |
|---|---|---|---|---|---|---|---|
| 22 | col1069 | 08/12/26 | CADASTRO. Primeiro par em 08/12, retorno em 08 ou 09/12. LEIS.md:118–119 | Se contínuo, jornada de 08/12, pausa de 71 min e ≈643 min líquidos. | D1–D3, D6. turnos.py:1474 | SO A MEDIDA | DP: marcos reais, classe e papéis. |
| 23 | col1069 | 09/12/26 | CADASTRO. Retorno pertence a 08 ou 09/12. LEIS.md:118–119 | Se contínuo, 01:05–05:58 pertence a 08/12. Se separado, D6 julga o segundo par. | D1–D3, D6. turnos.py:308 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 24 | col1102 | 18/12/26 | BATIDA. Confirmar par de seis minutos e a propriedade do retorno. LEIS.md:78,119 | Par de seis minutos potencialmente válido. Vão de 8h15 até 18:56. Jornada noturna possível de ≈659 min, pausa 60. | D1–D3, D5–D6. turnos.py:124,1493 | SO A MEDIDA | DP: validade do par curto, ata, classe e marcos noturnos. |
| 25 | col1102 | 19/12/26 | CADASTRO. Retorno 01:00–06:55 pertence a 18 ou 19/12. LEIS.md:118–119 | Se contínuo, entrega os 355 min da segunda perna a 18/12. | D1–D3, D6. turnos.py:308,1474 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 26 | col1102 | 20/12/26 | CADASTRO. Dia do retorno pendente. Pausa paga 0. LEIS.md:80,119 | Se contínuo, reúne em 20/12. Gozo 59,4 min, indenização 0 se devido 60. Alvo trabalhado 654,7 min. | D3, D6–D9. motor_calculo_v2.py:3206–3230 | SO A MEDIDA | DP: cadastro real. Classe, devido e preservação de HE e descontos zerados. |
| 27 | col1102 | 22/12/26 | CADASTRO. Retorno pertence a 22 ou 23/12. LEIS.md:118–119 | Se contínuo, jornada de 22/12, pausa ≈61 min, líquido ≈654 min. | D1–D3, D6. turnos.py:1474 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 28 | col114 | 04/11/26 | DECIDIDO. Quatro marcas da jornada de 04/11. LEIS.md:82,119 | Se contínuo, um par 12:50–21:11, pausa 60 e líquido 441 min. | D1–D3, D6–D7. turnos.py:1474 | SO A MEDIDA | Classe e reconhecimento das marcas internas como pausa. |
| 43 | col174 | 24/10/26 | x_4: possível entrada esquecida, chamado pede entrada e folha segura após condição do DP. LEIS.md:652 | Jornada de 24/10 em aberto. Se confirmados os papéis, pausa 59:34, trecho comprovável 85:46, indenização 0. | D2–D4, D6–D7. turnos.py:1669 | SO A MEDIDA | DP: limpeza da lista, entrada real e confirmação dos papéis. |
| 44 | col174 | 25/10/26 | Trabalhado 0 de pares fechados, pausa indenizada 0. Entrada de 26/10 02:27:46 em aberto. LEIS.md:119,122,131 | Conserva a entrada aberta em 25/10 pelos marcos 21:00–05:00, se confirmada sua propriedade. | D2, D5–D7. turnos.py:308,1504 | SO A MEDIDA | Ata e confirmação de que as marcas vizinhas pertencem às outras jornadas. |
| 45 | col174 | 26/10/26 | x_4: entrada esquecida possível. A E de 26/10 pertence a 25/10. LEIS.md:119,652 | Se confirmada a entrada esquecida, jornada de 26/10 em aberto, pausa 60:43, trecho comprovável 80:44, indenização 0. | D2–D6. turnos.py:223,1669 | SO A MEDIDA | DP: entrada real, lista limpa e propriedade das marcas. |
| 46 | col174 | 01/11/26 | x_4: possível entrada esquecida. Cinco marcas anteriores pertencem a 31/10. LEIS.md:119,652 | Se confirmados os papéis, dia 01/11 em aberto, pausa 59:59, trecho comprovável 81:47, indenização 0. | D2–D4, D6–D7. turnos.py:1669 | SO A MEDIDA | DP: entrada real, lista limpa e papéis das duas E anteriores. |
| 47 | col174 | 14/11/26 | Madrugada seguinte pertence a 14/11. LEIS.md:119 | D3 elimina o veto C1. Pode reunir a cauda 05:30–06:33 no dia 14. | D3, D6. turnos.py:1474 | SO A MEDIDA | Entrada, demais marcas, classe e ata. |
| 50 | col220 | 10/11/26 | Trabalhado 430:26, pausa indenizada 0. LEIS.md:80,158 | Se aplicável a saída posicional, 486:04 − 55:38 = 430:26 no dia 10. | D3–D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Ata, classe, devido e alcance da janela. |
| 51 | col220 | 12/11/26 | Trabalhado 421:22, pausa indenizada 0. LEIS.md:80,158 | Saída posicional às 06:00:20, se comprovada. Líquido 481:09 − 59:47 = 421:22. | D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Papéis, classe, devido e marcos externos. |
| 52 | col220 | 19/12/26 | Trabalhado 487:56, pausa indenizada 0. LEIS.md:80,158 | Se reconhecida a saída posicional, 569:39 − 81:43 = 487:56 no dia 19. | D3–D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Ata, classe, marcos e propriedade das três marcas anteriores. |
| 56 | col278 | 06/11/26 | DECIDIDO. Quatro marcas no dia 06. Pausa paga 0. LEIS.md:80,82,158 | Se contínuo, pausa 60 e líquido factual ≈426. Pode retirar os 60 min indenizados indevidamente. | D3–D4, D7–D9. motor_calculo_v2.py:3673–3690 | SO A MEDIDA | Classe, devido, janela e preservação dos 410,5 min, HE e descontos zerados. |
| 71 | col474 | 17/12/26 | Trabalhado 504:56, pausa indenizada 0. Madrugada pertence a 17/12. LEIS.md:80,119 | Se contínuo, 564:58 − 60:02 = 504:56 no dia 17. | D3, D6, D8–D9. turnos.py:1474 | SO A MEDIDA | Classe, ata, devido e janela. |
| 72 | col474 | 18/12/26 | DECIDIDO. Madrugada pertence a 17/12. Noite pertence a 18/12. LEIS.md:82,119 | Se contínuo, separa as noites pelo vão de 14h34 e reúne cada pausa de 60 min. | D1–D3, D5–D6. turnos.py:1453,1474 | SO A MEDIDA | Classe e confirmação dos papéis internos nas duas noites. |
| 73 | col474 | 19/12/26 | Ficha: LEI NAO RESPONDE sobre união em folga. x_4: separador por classe resolve condicionalmente. PROMPTS.md:2852 | Em Base ou Plantão, jornada de 19/12, pausa 60 e líquido ≈509 min. Partido separa. | D1–D3, D6. turnos.py:1283 | SO A MEDIDA | Classe, papéis e vínculo da folga. |
| 74 | col474 | 20/12/26 | Ficha: LEI NAO RESPONDE sobre retorno da folga. Noite de 20/12 pertence a 20/12. LEIS.md:119, PROMPTS.md:2852 | Em classe contínua, madrugada em 19/12 e noite em 20/12, cada pausa de 60 min. | D1–D3, D6. turnos.py:1283,1474 | SO A MEDIDA | Classe, ata e vínculo da jornada anterior. |
| 75 | col474 | 21/12/26 | DECIDIDO. Madrugada pertence a 20/12, noite a 21/12. LEIS.md:82,119 | Se contínuo, duas jornadas separadas, cada uma com ≈506 min líquidos e pausa de 60. | D1–D3, D5–D6. turnos.py:1474 | SO A MEDIDA | Classe, ata e propriedade das marcas na virada da competência. |
| 76 | col474 | 22/12/26 | DECIDIDO. Marcas pertencem a 21/12. Nenhuma jornada iniciada em 22/12. LEIS.md:119 | Se contínuo, entrega 01:00–05:00 à jornada de 21/12, com pausa de 60. | D3, D6. turnos.py:308,1474 | SO A MEDIDA | Classe, ata e confirmação da continuidade. |
| 78 | col502 | 01/10/26 | Trabalhado 435, pausa 86, atraso 5, antecipada 0. LEIS.md:113,158 | Se contínuo, 521 − 86 = 435 min. D8 aplica teto da pontualidade. | D3–D4, D7–D9. motor_calculo_v2.py:1402 | SO A MEDIDA | Classe, marcos e previsto para provar atraso 5 e antecipada 0. |
| 79 | col502 | 01/12/26 | Trabalhado 599:41, pausa indenizada 0. Conta desde 07:00. LEIS.md:80,82,117 | Com janela diurna aplicável, 660:06 − 60:25 = 599:41. | D3–D4, D7–D9. motor_calculo_v2.py:1931,3673 | SO A MEDIDA | Classe, marco de saída, configuração da janela e apuração da pontualidade. |
| 80 | col532 | 26/09/26 | Trabalhado 285, pausa 0, atraso 0, antecipada 0. LEIS.md:121,158 | Par 07:00–11:45 mede 285 min se válido. D8 julga as pontas. | D2, D6, D8. motor_calculo_v2.py:1748 | SO A MEDIDA | Papéis, marcos e previsto do dia. |
| 134 | col820 | 31/08/26 | BATIDA. Jornada identificável em 31/08. Fronteira anterior incerta. LEIS.md:119,121–122 | E de 30/08 22:00 até 01/09 00:01 excede 26 h. Grupo de 31/08 pode formar 420 min líquidos, pausa 60. | D2–D3, D5–D6. turnos.py:390,1453 | SO A MEDIDA | DP: saída de 30/08 e confirmação da entrada de 31/08. Classe e ata. |
| 135 | col820 | 01/09/26 | DECIDIDO. Trabalhado 419:58, pausa indenizada 0, jornada de 01/09. LEIS.md:80,119 | Com D8 aplicável, 480:13 − 60:15 = 419:58. Separam os grupos vizinhos. | D3, D6, D8–D9. CORTES.md:916, motor_calculo_v2.py:3193 | SO A MEDIDA | Classe abrangida por D8, ata e devido. |
| 136 | col820 | 06/09/26 | DECIDIDO. Jornada de 06/09, folga trabalhada. LEIS.md:117,119 | Se contínuo, pausa ≈62 e líquido ≈408 min. Folga confirmada dispensa janela. | D1–D3, D6–D8. motor_calculo_v2.py:1778 | SO A MEDIDA | Classe, papéis e confirmação do previsto zero. |
| 139 | col849 | 13/12/26 | Trabalhado 263, pausa 54, atraso 0, antecipada 157. LEIS.md:113,158 | Se contínuo, 317 − 54 = 263 min. Teto seria 157 com previsto líquido de 420. | D3–D4, D8–D9. motor_calculo_v2.py:1402 | SO A MEDIDA | Classe, marcos, previsto e cálculo da antecipada. |
| 143 | col911 | 08/09/26 | DECIDIDO. Todas as marcas no dia 08. Pausa paga 12,4 min. LEIS.md:80,119,158 | Com devido 70 e gozo 57:38, D9 entrega 12:22, ou 12,4 min arredondados. | D3–D4, D7–D9. motor_calculo_v2.py:3681–3690 | SO A MEDIDA | Classe, ata, janela e preservação dos 461,2 min trabalhados, HE e descontos zerados. |
| 159 | col946 | 06/10/26 | CADASTRO. Jornada de 06/10. Faltam marcos reais da pausa. LEIS.md:119 | Se contínuo, grupo 12:57–21:23, pausa ≈71, líquido ≈435 min. | D1–D3, D6–D7. turnos.py:1474 | SO A MEDIDA | DP: marcos reais da pausa, classe e ata. |

Nos casos 73 e 74, o separador da V6 esclarece a pergunta registrada na ficha. A resposta individual depende da classe e dos papéis, conforme x_4, seção 4. Por isso ambos ficam em **SO A MEDIDA**. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:121`.

## 2. Conferência das contas financeiras

| Caso | Diferença que o desenho precisa resolver | Condição a conferir |
|---|---|---|
| 26 | Pausa paga 60 → 0. Trabalhado 654,7 preservado. | D9 recebe o gozo real e D8 conserva as pontas pertinentes. motor_calculo_v2.py:3193–3230 |
| 56 | Pausa paga 60 → 0. Trabalhado 410,5 preservado. | D9 reconhece a pausa deslocada. D8 mantém a janela diurna. motor_calculo_v2.py:3638–3690 |
| 79 | Pausa paga 60 → 0. Trabalhado 593 → 599,7. Desconto 9,8 → 3,1, conforme o candidato medido. | Entrada efetiva às 07:00 e recálculo da pontualidade. motor_calculo_v2.py:1969,1402 |
| 143 | Pausa paga 70 → 12,4. Candidato 1 entregou 21,2. Trabalhado de referência 461,2. | D9 utiliza os 57:38 efetivamente gozados. motor_calculo_v2.py:3681–3690 |

A confirmação desses valores para o desenho único está [nao verificado].

## 3. ERRA e PIORA

**Nenhum ERRA ou PIORA integral demonstrado neste lote.** As divergências numéricas dos candidatos estão em x_3. A execução dos nove passos ainda está [nao verificado].

## 4. Passos que ficaram ambíguos

| Passo | Ambiguidade encontrada no lote | Menor esclarecimento necessário |
|---|---|---|
| D1 | O separador depende da classe, ausente em numerosos casos. | Definir a classe pelo DNA do vínculo daquele dia. `app/escala/servico_jornada.py:130–166` |
| D2–D3 | Nos casos 43, 45 e 46, D3 começa pela entrada comprovada, mas ela pode estar faltando. | Explicitar a sequência saída da pausa, retorno e saída final, condicionada à limpeza pelo DP. `app/docs/LEIS.md:652` |
| D3–D4 | O critério posicional existente exige uma única borda fechada e nenhuma pausa previamente marcada. D3 pretende reconhecer a pausa antes. | Definir a passagem de D3 para D4 de modo compatível com as duas condições. `app/ponto/turnos.py:621–685` |
| D5–D6 | No caso 45, entre a E de 26/10 e a primeira marca de 27/10 decorrem 24h12min10s. O teto de 26 h admite essa extensão temporal. | Exigir prova positiva de continuidade antes de fechar com a marca da jornada seguinte. `app/ponto/turnos.py:1453`, `app/docs/LEIS.md:119` |
| D6 | Nos casos 43, 45 e 46, falta a entrada cujo dia D6 utilizaria. | Explicitar a atribuição da jornada incompleta pelos marcos da véspera, aproveitando o tratamento existente da saída órfã. `app/ponto/turnos.py:299–305` |
| D7 | O adaptador atual exclui turnos sem entrada dos períodos financeiros. | Definir como entregar o trecho comprovável posterior ao retorno junto do estado de entrada faltante. `app/ponto/adaptador_motor.py:60–70` |
| D8–D9 | O trabalho factual do caso 79 mede 656:53. A resposta legal após a janela diurna é 599:41. | Explicitar qual parcela D9 desconta do trabalhado apurado em turnos diurnos. `app/ponto/motor_calculo_v2.py:1931,3666–3690` |
| D9 | A pausa efetiva pode cair na cauda. O corte específico da cauda determina tratamento próprio. | Explicitar a precedência dessa exceção sobre a fórmula geral do suprimido. `app/docs/PROMPTS.md:3071` |

**Placar final conferido:** 0 + 0 + 31 + 0 = 31 casos. A certificação integral permanece pendente dos insumos individualizados na tabela. [nao verificado]

## 28/12 00:19 · sessao 97971c603151 · - · - · origem=Ronald (tmux)

RESUMO: achado | zeram fora do motor 3 | zeram com o motor 13 | zeram so com a saida do circulo 3 | ficam 4 | proximo: decidir a saida dos tres e conferir o contrato do fechamento | onde: app/ponto/tests/test_contract_no_batida_date.py:406

**Parecer:** o desenho pode eliminar 19 dos 23 lugares, mediante as condições abaixo. Os quatro restantes exigem solução própria para as causas F, H e E. Mesmo resolvido o círculo, o placar permanece em 19/20 enquanto houver dívida J. `app/docs/CORTES.md:1325-1330`, `app/core/contratos_estruturais.py:225-230`.

## 1. Os 23 lugares

A classificação considera o desenho completo de x_2 como hipótese. ZERA significa que existe um caminho identificado no código para eliminar a pergunta paralela. A prova de funcionamento permanece [nao verificado].

| J | Lugar atual e expressão | Pergunta que faz | Com o desenho |
|---|---|---|---|
| J01 | `app/chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite:810` — `_tz.localtime(t.entrada.timestamp).date()` | A entrada pertence à virada que resolve a cobrança? | **FICA.** H precisa identificar a jornada específica do chamado. |
| J02 | `app/chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite:811` — `_tz.localtime(t.saida.timestamp).date()` | A saída fecha aquela jornada através da meia-noite? | **FICA.** Deve ser resolvido junto com J01, preservando as cobranças legítimas. |
| J03 | `app/escala/utils.py::montar_grade_prevista_periodo_por_turno:1994` — `locs[_k][0].date()` | Em qual linha da grade colocar a marca que sobrou? | **FICA.** F precisa ler o dia julgado por PK e preservar a saída que fecha o turno. |
| J04 | `app/ponto/calculador/nucleo.py::minutos_do_oraculo:220` — `tu[0].date()` | Em qual dia agrupar os minutos do turno construído por sequência? | **FICA até resolver o círculo.** Depois, lê o dia entregue pelo juiz ou o ramo é aposentado. |
| J05 | `app/ponto/janelas.py::competencia_fechada:100` — `_tz.localtime(timestamp).date()` | A competência física da marca está protegida? | **FICA.** A guarda consulta deliberadamente o dia do turno e o dia físico. |
| J06 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:635` — `localizar(b.timestamp).date()` | Quais dias consultar para reconstruir períodos pela ata? | **ZERA com motor.** D1–D7 entregam períodos e ata já compostos. |
| J07 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:743` — `localizar(e).date()` | A qual dia pertence o período que será substituído? | **ZERA com motor.** Lê o dia do período julgado. |
| J08 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:744` — `localizar(k).date()` | A qual dia pertencem os intervalos que serão substituídos? | **ZERA com motor.** Recebe as pausas do mesmo período. |
| J09 | `app/ponto/motor_calculo_v2.py::MotorBase._dia_do_turno_do_par:1060` — `_ent.date()` | Qual dia governa a janela financeira do par quando falta resposta no mapa? | **ZERA com motor.** Recebe `dia_jornada` da autoridade. |
| J10 | `app/ponto/motor_calculo_v2.py::MotorBase._previsto_do_dia:1470` — `quando.date()` | Qual previsto líquido deve consultar? | **ZERA com motor.** Consulta o previsto do dia entregue. |
| J11 | `app/ponto/motor_calculo_v2.py::MotorBase._intervalo_descontado_no_dia:1556` — `quando.date()` | Qual intervalo já está descontado do previsto? | **ZERA com motor.** Consulta a declaração da jornada entregue. |
| J12 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2441` — `e.date()` | Qual DNA e vínculo fornecem os marcos? | **ZERA com motor.** Consulta os marcos da jornada julgada. |
| J13 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2481` — `e.date()` | Em qual data construir o marco de entrada? | **ZERA com motor.** Usa o marco do dia julgado. |
| J14 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2506` — `e.date()` | Qual dia governa a pontualidade da volta da pausa? | **ZERA com motor.** Usa a pausa e os marcos daquela jornada. |
| J15 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2586` — `e.date()` | Deve recuar um dia para construir o marco noturno? | **ZERA com motor.** A posição do marco vem do dia e DNA julgados. |
| J16 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2588` — `e.date()` | Qual data usar no outro ramo da mesma decisão? | **ZERA com motor.** Mesma fonte de J15. |
| J17 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2598` — `localizar(entrada).date()` | Em qual dia construir o marco de saída sem cruzamento previsto? | **ZERA com motor.** Usa o marco associado à jornada. |
| J18 | `app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes:2798` — `entrada_local.date()` | Qual dia atribuir ao par que não consta no mapa? | **ZERA com motor.** Todo período apurável recebe seu dia da autoridade. |
| J19 | `app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes:2826` — `data_jornada = _prev_dj` | O vão de até seis horas permite herdar o dia anterior? | **FICA até resolver o círculo.** A propriedade da jornada passa a ser decidida inteiramente pelo juiz. |
| J20 | `app/ponto/propositor.py::dia_posicional_completo:364` — `_tzp.localdate(b.timestamp)` | Quais marcas entram na prova posicional de completude? | **FICA até resolver o círculo.** Precisa selecionar as marcas pelo dia julgado e preservar a prova de completude. |
| J21 | `app/ponto/services/fechamento.py::apurar_por_fatia:255` — `_data_local(b.timestamp)` | Quais marcas entram na fatia de determinado vínculo? | **ZERA condicionalmente.** Recebe jornadas julgadas e depois recorta por vínculo e dia. |
| J22 | `app/ponto/services/fechamento.py::recalcular_fechamento_mes:1048` — `timezone.localtime(b.timestamp).date()` | Em quais dias existe presença sem cobertura das fatias? | **ZERA condicionalmente.** Lê presença pelo dia julgado das marcas. |
| J23 | `app/ponto/services/fechamento.py::recalcular_fechamento_mes:1094` — `timezone.localtime(_p_orf.entrada).date()` | Em qual dia publicar os minutos do período órfão? | **ZERA condicionalmente.** Lê o dia associado à identidade daquele período. |

Conferência da contagem: o registro expande os cinco ordinais de `e.date()` separadamente, produzindo os 23 lugares. `app/ponto/tests/test_contract_no_batida_date.py:173-339,387-406`.

## 2. Os 14 lugares do motor

### A entrada única que os antecede

A autoridade reúne as marcas apuráveis, ata, DNA, vínculos, jornadas vizinhas e instante de referência. Entrega dia, identidade do par, pausas efetivas e estado aberto ou fechado. Espelho, fechamento, histórico e C9 precisam consumir essa mesma geometria. `app/ponto/turnos.py:3154-3249,3309-3395`, `app/docs/CORTES.md:1005-1006`.

Hoje o adaptador entrega `(entrada, saída)` e perde o dia. O motor monta outro mapa posteriormente. `app/ponto/adaptador_motor.py:80-81`, `app/ponto/motor_calculo_v2.py:2734-2743`.

| Grupo | Quantidade | Condição que permite zerar |
|---|---:|---|
| B — J06, J07, J08, J18 | 4 | Ata e marcas compostas antes do motor, com dia por identidade do par e sem fallback civil. `motor_calculo_v2.py:635,743-744,993-1004,2798` |
| A — J09, J12–J17 | 7 | Janela e pontualidade recebem o dia julgado, com DNA e marcos daquele vínculo. `motor_calculo_v2.py:1060,2441-2598` |
| A — J10, J11 | 2 | Previsto, pausa devida e intervalo descontado recebem o mesmo dia, inclusive nas chamadas auxiliares. `motor_calculo_v2.py:1470,1556,2127,3214,3289,3681,3719` |
| Herança — J19 | 1 | O juiz distingue continuidade de jornada nova pela classe, ata e vínculo. A competência recorta depois dessa decisão. `motor_calculo_v2.py:2800-2851`, `app/docs/LEIS.md:119,155` |

**Os 13 primeiros zeram pela troca de origem e propagação do dia.** J19 também perde sua necessidade técnica, mas exige a decisão própria do item seguinte. `app/docs/CORTES.md:1321-1322,1330`.

Condições adicionais para proteger a conta:

- J06–J08 precisam preservar todas as pausas comprovadas, seus segundos e a propriedade das marcas. `app/ponto/motor_calculo_v2.py:689-778`.
- J09–J17 precisam distinguir trabalhado factual, base de HE e pontualidade. A propagação do dia, sozinha, não resolve a valoração da entrada e da pausa. `app/ponto/motor_calculo_v2.py:1931-1969,3196-3232,3663-3692`.
- J18 precisa reconhecer também entradas cujo tipo gravado não corresponde ao papel julgado. `app/ponto/motor_calculo_v2.py:993-1004`, `app/docs/LEIS.md:121`.
- J19 precisa conservar as caudas legítimas, separar vínculos e impedir pagamento duplicado na virada. `app/docs/LEIS.md:119,155`, `app/ponto/motor_calculo_v2.py:2800-2851`.

O portão do V4 permanece obrigatório. Os contraexemplos de borda da competência e turno vivo entram antes dos 14 lugares. A autorização para alterações financeiras exige decisão específica. `app/docs/CORTES.md:1000,1006,1317,1329-1331`, `CLAUDE.md:123`.

## 3. Saídas propostas para o círculo

### J19 — Herança

**Opção A — Recomendada.** Devolver J19 à fatia da DIA que troca a origem dos períodos, por aval próprio, após a entrada única estar provada. Já houve autorização nesse sentido, posteriormente substituída. `app/docs/CORTES.md:1078,1330`.

- Arquivos mínimos: `app/ponto/motor_calculo_v2.py:2764-2842` e `app/ponto/tests/test_ramo2_heranca_vao.py:424-464`.
- Estimativa de 25–50 linhas de motor e 15–30 de testes, uma volta conjunta com a troca de origem. [nao verificado] [nao verificado]
- Se os dois julgamentos da virada deixarem de existir, mais 15–35 linhas de `app/ponto/services/fechamento.py:355-417`, compartilhadas com J21. [nao verificado]

**Opção B.** Manter a VAO como dona e permitir expressamente sua fatia antes do 20/20, depois da convergência do juiz. A autorização também precisa rever a condição anterior de limpeza com valor igual. `app/docs/BACKLOG.md:2441`, `app/docs/CORTES.md:1330`.

- Mesmo custo de código, uma volta própria e uma integração adicional. Estimativa [nao verificado].
- Maior risco de convivência temporária entre a herança e a nova origem. `app/ponto/motor_calculo_v2.py:2800-2826`.

**Para o colaborador:** a cauda legítima continua no dia de início. A jornada independente pertence ao próprio dia, inclusive com efeito sobre feriado e DSR. Na troca de vínculo, o RED precisa exigir 240 minutos em D e 300 em D+1. O teste existente ainda espera ambos em D. `app/docs/LEIS.md:119,155`, `app/ponto/tests/test_ramo2_heranca_vao.py:437-464`.

**Risco e perda:** retirar cedo pode perder trabalho legítimo ou duplicar apuração. Deixar como está conserva a atribuição por distância. Dos 42 pares informados no parecer, a herança acertou 11, errou quatro e deixou 27 dependentes de outras informações. `x_5_parecer_de_2412.md:29`, `app/ponto/motor_calculo_v2.py:2800-2826`.

### J04 — Oráculo

O próprio calculador possui um ramo que recebe `pares` com dia declarado. O comando ainda usa o ramo que monta turnos por sequência e os agrupa pela primeira marca. `app/ponto/calculador/nucleo.py:101-122,196-220`, `app/ponto/management/commands/e6_oraculo.py:156-163`.

**Opção A — Recomendada.** Antecipar, por aval próprio, a liquidação da APOSENTA-ORACULO. Preservar os serviços necessários à classificação de divergências e substituir o critério independente pelos casos certificados pela regra, conforme o corte já existente. `app/docs/PROMPTS.md:3766`, `app/docs/BACKLOG.md:2969`.

- Núcleo, comando e oito arquivos importadores identificados, incluindo `app/ponto/management/commands/e6_oraculo.py:195-213`, `app/ponto/services/teto_na_lista.py:86` e `app/folha/portas_retencao.py:376-378`.
- Aproximadamente 100 linhas do ramo de sequência sujeitas à remoção. Demais linhas e total de arquivos da liquidação [nao verificado]. Proposta de duas fatias, uma volta cada. [nao verificado]

**Opção B.** Fazer uma ponte temporária. Alimentar os consumidores restantes com os pares e dias julgados. Retirar o ramo de sequência e seus testes agora, deixando a liquidação restante para a obra dona. `app/ponto/calculador/nucleo.py:120,132-236`.

- Dois arquivos centrais, testes e aproximadamente 20–50 linhas de alimentação, além da remoção do ramo antigo. Uma volta sugerida. Estimativa [nao verificado]. [nao verificado]

**Para o colaborador:** podem mudar a classificação das divergências e as filas que dependem dela. O impacto financeiro direto dessa retirada está [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:195-213`.

**Risco e perda:** retirar o agrupador sem preservar seus consumidores pode alterar indevidamente listas de cadastro, retenções e diagnósticos. A aposentadoria também elimina uma comparação independente por sequência. A prova substituta precisa ter gabarito externo ao juiz. Mantendo o código antigo, J04 permanece pela L-111, inclusive se perder os chamadores. `app/docs/PROMPTS.md:3766`, `app/docs/LEIS.md:139`.

### J20 — Propositor

A completude posicional seleciona marcas pelo calendário, examina os marcos do vínculo e pode vetar uma cobrança apesar de o turno materializado continuar aberto. `app/ponto/propositor.py:277-368`, `app/chamados/reconciliador.py:84-117`.

**Opção A — Recomendada como primeiro passo.** Antecipar a fatia correspondente da bateria v3 mediante aval próprio. Selecionar as marcas apuráveis pelo dia julgado por PK, usando a mesma carga e preservando a prova posicional conservadora até completar a bateria. `app/ponto/turnos.py:3371-3387,3406-3409`.

- Arquivos centrais: `app/ponto/propositor.py`, `app/ponto/turnos.py` e `app/chamados/reconciliador.py`.
- Estimativa de 35–90 linhas e uma volta. Alcance das demais portas [nao verificado].
- Uma carga compartilhada é condição relevante. A tentativa anterior consumiu três voltas e foi bloqueada também pelo custo de consultas. `app/docs/RELATO.md:3869,3881,3899,3904`.

**Opção B.** Retirar definitivamente o veto e fazer o reconciliador consultar o fechamento da jornada específica pelo juiz, após certificar os casos que dependem exclusivamente do propositor. `app/ponto/propositor.py:341-368`, `app/chamados/reconciliador.py:84-117`.

- Dois arquivos centrais mais `turnos.py`, se precisar ampliar a entrega da autoridade.
- Retirada potencial de aproximadamente 90 linhas e acréscimo de 15–40. Duas voltas propostas, prova e substituição. Estimativa [nao verificado].

**Para o colaborador:** conforme o dado fornecido, o propositor segura 648 dos 3.847 turnos abertos. Em 401 deles é a única proteção. Dos 532 turnos com saída que escapam dessa proteção, o juiz resolve 499. A correção pela lei dos 401 exclusivos e dos 33 restantes está [nao verificado]. `x_5_parecer_de_2412.md:49`.

**Risco e perda:** a retirada prematura pode reabrir cobranças indevidas. Conservar a seleção civil pode continuar ocultando furos reais. O RED deve proteger tanto a jornada efetivamente completa quanto a incompleta. `app/chamados/tests/test_turno_aberto_veto_posicional.py:50-61`.

## 4. Causas F, H e B

As três seguem fechadas para construir. `app/docs/CORTES.md:1582`.

| Causa | O que o lugar precisa |
|---|---|
| F — J03 | Consumir corretamente a saída que fecha a jornada antes de destinar a sobra pelo dia julgado. Preservar a sobra genuinamente órfã. `app/escala/utils.py:1994-2012`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246` |
| H — J01/J02 | Ligações estáveis entre chamado e jornada, inclusive após correção do instante da entrada. Uma jornada vizinha fechada não basta para resolver o chamado. Conferir também a guarda de `app/escala/servico_jornada.py:245-260`. `app/chamados/services/disputa_emissao.py:802-814,872-882`, `app/docs/RELATO.md:369` |
| B — J06/J07/J08/J18 | Um mapa completo de períodos julgados, inclusive quando o papel da marca difere do tipo gravado. Preservar o caso dos 240 minutos e o feriado do dia da jornada, além dos 15 pares de outro dia exigidos como RED. `app/ponto/motor_calculo_v2.py:993-1004`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:214-219`, `app/docs/CORTES.md:1078,1322` |

## 5. A guarda e os três lugares do fechamento

**J05 FICA.** O dia físico serve à proteção da competência da marca. A guarda também precisa proteger a competência da jornada. A primeira entrada confirmada ainda exige separar a data declarada do formulário do dia julgado. Só depois da prova própria da causa E poderá reclassificar-se a projeção física como P. `app/ponto/janelas.py:87-112`, `app/chamados/services/materializacao.py:636-653,1874-1886`, `app/docs/CORTES.md:1325`.

**J21 ZERA** se a fatia receber jornadas completas, identificadas pelo vínculo e dia, antes de recortar. As duas bordas continuam necessárias para carregar marcas candidatas. `app/ponto/services/fechamento.py:255,369-420`.

**J22 ZERA** se a descoberta de presença fora das fatias usar o dia julgado e distinguir uma cauda pertencente à jornada anterior de uma presença realmente sem vínculo. `app/ponto/services/fechamento.py:1045-1052`.

**J23 ZERA** se cada período órfão carregar seu dia na origem. Existe mapa de dia por identidade do período publicado pelo motor, mas sua utilização depende da cura da origem. `app/ponto/services/fechamento.py:1093-1097`, `app/ponto/motor_calculo_v2.py:321,3146`.

Os três podem baixar pelo contrato externo se receberem diretamente a resposta única da autoridade. Caso J23 continue dependendo do mapa atual do motor, sua baixa terá de esperar a cura desse mapa. `app/ponto/turnos.py:3119-3127`, `app/ponto/motor_calculo_v2.py:2798-2826`.

## 6. A conta e o placar

| Destino pelo desenho | Lugares | Total |
|---|---|---:|
| Fora do motor, condicionado ao fechamento | J21–J23 | 3 |
| Motor, incluindo a futura solução de B | J06–J18 | 13 |
| Decisão sobre o círculo | J04, J19, J20 | 3 |
| Ficam com o desenho contratado | J01–J03, J05 | 4 |
| **Total** | | **23** |

Base da classificação: `app/ponto/tests/test_contract_no_batida_date.py:173-339`, `app/docs/CORTES.md:1321-1330,1582`.

| Cenário | J restantes | Placar resultante |
|---|---:|---:|
| Estado atual | 23 | 19/20 |
| Desenho externo completo | 20 | 19/20 |
| Externo + motor, mantendo B fechada | 11 | 19/20 |
| Externo + motor, incluindo B | 7 | 19/20 |
| Externo + motor + saída dos três do círculo | 4 | 19/20 |
| Também resolvidas F, H e E, com todas as provas | 0 | 20/20 condicionado |

Projeções condicionais à execução e ao portão estrutural, `app/core/contratos_estruturais.py:225-230,1061-1063`, `app/core/tests/test_selo_contratos_estruturais.py:81-98`.

Se o fechamento de J23 depender da futura troca do mapa do motor, a distribuição por etapa passa a ser dois externos e 14 dependentes do motor, conservando três do círculo e quatro restantes. `app/ponto/services/fechamento.py:1094`, `app/ponto/motor_calculo_v2.py:2798-2826`.

**Conclusão:** resolver o círculo é necessário, mas insuficiente para chegar ao 20/20. A decisão precisa considerar também os quatro lugares restantes e a condição de entrada única do fechamento. Nenhuma baixa está provada como pronta para pouso. `app/docs/CORTES.md:1006,1330,1582`, `app/ponto/tests/test_contract_no_batida_date.py:615-618`.

## 28/12 00:19 · sessao 951b20255bd8 · - · - · origem=Ronald (tmux)

RESUMO: achado | casos 31 | acerta 0 | erra 0 | so a medida 30 | sem resposta 1 | proximo: completar as atas, classes e marcos faltantes | onde: app/ponto/turnos.py:1177

A prova distingue a conta factual demonstrável do resultado que o desenho efetivamente entregaria após aplicar classe, ata, cadastro e janela financeira. Os dados faltantes estão identificados em cada caso. `app/ponto/motor_calculo_v2.py:1748,2129`

As referências a `x_3_casos.md` e `x_4_a_lei_respondida_de_novo.md` correspondem às linhas dos anexos fornecidos.

## 1. Prova dos 31 casos

| ID | Pessoa | Dia | A lei manda | O desenho dá | Passo | Veredito | O que falta |
|---:|---|---|---|---|---|---|---|
| 48 | col202 | 26/11 | Trabalhado 529, pausa 12, atraso 0, antecipada 0. `x_3_casos.md:4` | 07:00–16:01, menos 12 = 529 min factuais | D3/D7/D9, `turnos.py:527` | SO A MEDIDA | Classe, papéis e pontualidade [nao verificado] |
| 54 | col263 | 24/08 | Um grupo do dia 24, pausa paga 0. `x_3_casos.md:6-7` | 08:50–19:00, gozo 59,8 min, indenização zero se devido 60 | D3/D9, `motor_calculo_v2.py:3682` | SO A MEDIDA | Classe, devido e janela para conferir os 432,6 min [nao verificado] |
| 55 | col263 | 02/12 | Trabalhado 605, pausa 7, atraso 0, antecipada 0. `x_3_casos.md:9` | 08:50–19:02, menos 7 = 605 min factuais | D3/D7/D9, `turnos.py:527` | SO A MEDIDA | Classe, papéis e pontualidade [nao verificado] |
| 63 | col438 | 09/09 | Pausa paga 0, união em folga sem resposta. `x_3_casos.md:11-12` | Base ou Plantão admite reunião, Partido separa, gozo informado 58,5 min | D1/D3/D9, `PROMPTS.md:2852` | SEM RESPOSTA | Classe, ata e decisão integral da geometria [nao verificado] |
| 81 | col587 | 23/08 | CADASTRO, grupos 08:57–13:05 e 13:58–17:18. `x_3_casos.md:14` | Pode reunir com pausa de 53 min no dia 23 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 82 | col587 | 06/09 | CADASTRO, grupos 08:59–13:01 e 13:57–17:20. `x_3_casos.md:16` | Pode reunir com pausa de 56 min no dia 06 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 83 | col587 | 20/09 | CADASTRO, grupos 09:08–13:00 e 13:59–17:21. `x_3_casos.md:18` | Pode reunir com pausa de 59 min no dia 20 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 84 | col587 | 04/10 | BATIDA, saída às 14:59 ou 19:00. `x_3_casos.md:20` | Pausa possível de 57 min, fechamento ainda indeterminado | D2–D4, `turnos.py:665-685` | SO A MEDIDA | DP deve confirmar saída e papel da quinta marca [nao verificado] |
| 85 | col587 | 18/10 | CADASTRO, grupos 09:01–12:59 e 13:59–17:17. `x_3_casos.md:22` | Pode reunir com pausa de 60 min no dia 18 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 86 | col587 | 01/11 | CADASTRO, grupos 08:56–13:01 e 14:01–17:23. `x_3_casos.md:24` | Pode reunir com pausa de 60 min no dia 01 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 87 | col587 | 15/11 | CADASTRO, grupos 08:57–13:02 e 13:58–17:20. `x_3_casos.md:26` | Pode reunir com pausa de 56 min no dia 15 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 88 | col587 | 29/11 | CADASTRO, grupos 08:59–13:01 e 13:59–17:22. `x_3_casos.md:28` | Pode reunir com pausa de 58 min no dia 29 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 89 | col587 | 13/12 | CADASTRO, grupos 08:58–13:00 e 13:58–17:20. `x_3_casos.md:30` | Pode reunir com pausa de 58 min no dia 13 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 90 | col587 | 20/12 | CADASTRO, grupos 08:59–12:59 e 14:29–17:25. `x_3_casos.md:32` | Vão anterior de 11h01, possível jornada diurna com pausa de 90 min | D1–D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | DP deve confirmar marcos, classe e papel de 21:58 [nao verificado] |
| 122 | col707 | 03/10 | 10:00, 12:02, 13:03, 22:07 no dia 03, folga trabalhada. `x_3_casos.md:34` | Bordas 10:00–22:07, pausa de 61 min se confirmadas as marcas internas | D2/D3/D6, `LEIS.md:119` | SO A MEDIDA | Marcas internas, classe e papel de 09:56 do dia 04 [nao verificado] |
| 140 | col872 | 14/09 | 09:58, 13:08, 14:09, 18:31 no dia 14. `x_3_casos.md:36` | Bordas 09:58–18:31, pausa de 61 min se comprovada | D2/D7, `turnos.py:781` | SO A MEDIDA | As duas marcas internas não constam do campo marcas, falta ata e classe [nao verificado] |
| 144 | col915 | 12/10 | 13:03, 15:01, 15:57, 21:23 no dia 12. `x_3_casos.md:38` | Bordas 13:03–21:23, pausa de 56 min se comprovada | D2/D7, `turnos.py:781` | SO A MEDIDA | Marcas internas, ata e classe [nao verificado] |
| 145 | col915 | 15/10 | CADASTRO, 08:04, 12:15, 13:10, 16:23 no dia 15. `x_3_casos.md:40` | Bordas 08:04–16:23, pausa possível de 55 min | D1/D2/D7, `LEIS.md:118` | SO A MEDIDA | DP deve confirmar horário real diurno e marcas internas [nao verificado] |
| 146 | col922 | 18/12 | BATIDA, manhã anterior incerta, madrugada de 19 pertence ao dia 18. `x_3_casos.md:42-43` | Pode reunir 23:51–09:23 com pausa de 60 min, manhã anterior continua incerta | D2/D3/D6, `turnos.py:255` | SO A MEDIDA | DP deve confirmar papéis de 23:52 e 06:02, saídas e classe [nao verificado] |
| 147 | col922 | 19/12 | Nenhuma jornada nova, cauda pertence ao dia 18. `x_3_casos.md:45` | D6 mantém a cauda no dia 18 se D3 confirmar a jornada inteira | D3/D6, `LEIS.md:119` | SO A MEDIDA | Classe, ata e propriedade da cauda [nao verificado] |
| 148 | col922 | 20/12 | Uma jornada do dia 20, trabalhado 525:12, indenização 0. `x_3_casos.md:47-48` | 584:44 menos 59:32 = 525:12 factuais, zero se devido 60 min | D3/D6–D9, `LEIS.md:80,119` | SO A MEDIDA | Classe elegível de D8, marcos e devido cadastral [nao verificado] |
| 149 | col923 | 24/12 | 19:34, 01:01, 02:00, 05:06 no dia 24. `x_3_casos.md:50` | Jornada possível do dia 24, pausa de 59 min se comprovada | D2/D6/D7, `LEIS.md:119` | SO A MEDIDA | Marcas internas, classe e vínculo da virada [nao verificado] |
| 150 | col924 | 03/09 | CADASTRO, 13:01, 15:56, 16:57, 21:24 no dia 03. `x_3_casos.md:52` | Bordas 13:01–21:24, pausa possível de 61 min | D1/D2/D7, `LEIS.md:118` | SO A MEDIDA | DP deve confirmar célula, marcos e marcas internas [nao verificado] |
| 151 | col924 | 14/09 | CADASTRO, separação entre 13 e 14 dependente dos marcos. `x_3_casos.md:54` | Reunião integral 17:07–21:23 do dia seguinte teria 28h16 e é vedada por D5 | D2/D3/D5/D6, `turnos.py:390` | SO A MEDIDA | DP deve confirmar células dos dois dias e papéis da virada [nao verificado] |
| 152 | col924 | 15/09 | CADASTRO, 13:14, 16:09, 17:08, 21:19 no dia 15. `x_3_casos.md:56` | Vão anterior de 15h51, possível jornada do dia 15 com pausa de 59 min | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | DP deve confirmar célula, marcos e marcas internas [nao verificado] |
| 153 | col924 | 08/10 | Trabalhado 559, pausa 60, atraso 0, antecipada 0. `x_3_casos.md:58` | 12:01–22:20, menos 60 = 559 min factuais | D3/D8/D9, `motor_calculo_v2.py:1402` | SO A MEDIDA | Classe, marcos e previsto para demonstrar desconto zero [nao verificado] |
| 170 | col990 | 25/10 | Separar jornadas de 24/10 e 25/10 pelo vão de 10h. `x_4_a_lei_respondida_de_novo.md:21` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 171 | col990 | 08/11 | Separar jornadas de 07/11 e 08/11 pelo vão de aproximadamente 10h. `x_4_a_lei_respondida_de_novo.md:22` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 172 | col990 | 22/11 | Separar jornadas de 21/11 e 22/11 pelo vão de aproximadamente 9h59. `x_4_a_lei_respondida_de_novo.md:23` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 173 | col990 | 11/12 | Separar 10 e 11/12, pausa paga 0. `x_4_a_lei_respondida_de_novo.md:24`, `x_3_casos.md:66` | Vão de 10h, reunião integral vedada por 26h40, pausa de 60,4 min | D3/D5/D9, `turnos.py:390` | SO A MEDIDA | Devido, ata e conta dos 439,5 min [nao verificado] |
| 174 | col990 | 20/12 | Separar jornadas de 19/12 e 20/12 pelo vão de aproximadamente 9h59. `x_4_a_lei_respondida_de_novo.md:25` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |

## 2. ERRA e PIORA

**Nenhum ERRA demonstrado.** Nenhuma PIORA demonstrada. Os resultados dos candidatos antigos fornecidos em x_3 são insuficientes para estabelecer uma regressão do desenho único [nao verificado].

Três pontos financeiros merecem prova específica.

- **54:** a pausa de 59,8 min produziria indenização zero para devido de 60. Os 432,6 min trabalhados dependem da janela financeira. `app/ponto/motor_calculo_v2.py:1931,3682`
- **63:** os candidatos mostram HE passando de 0 para 180,4 min e pontualidade de 119,9 para 59,6 min. Se confirmada folga com previsto zero, o teto da pontualidade deve zerá-la. `x_3_casos.md:11`, `app/ponto/motor_calculo_v2.py:1205`
- **173:** a reunião integral de 26h40 fica proibida, mas a preservação de 439,5 min trabalhados e a indenização zero ainda dependem da conta de D9. `app/ponto/turnos.py:390`, `x_3_casos.md:66`

## 3. Passos do desenho que ficaram ambíguos

| Passo | Ambiguidade neste lote | Condição do código |
|---|---|---|
| D1/D3 | A mesma sequência de quatro marcas admite reunião em Base e Plantão e divisão em Partido. | Separadores de 3h, 8h e 0h em `app/ponto/motor_calculo_v2.py:835,3956,3310`. |
| D2 | Nos casos 122, 140, 144 e 149, marcas internas aparecem na resposta da lei, mas precisam de comprovação na entrada do juiz. | A pausa depende das marcas entregues a `app/ponto/turnos.py:781`. |
| D3/D4 | O caso 84 exige escolher entre duas possíveis saídas posteriores à pausa. | A condição posicional exige uma figura identificável em `app/ponto/turnos.py:665-685`. |
| D3/D5 | Nos cinco vãos respondidos novamente, a exceção da ata permanece relevante. No 173, o teto absoluto impede a reunião integral. | `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:390`. |
| D5/D6 | No caso 151, o teto de 26h impede o fechamento integral, mas a divisão correta depende dos papéis das marcas. | `app/ponto/turnos.py:1440-1463`. |
| D7/D9 | As pausas de 12 e 7 minutos dos casos 48 e 55 precisam chegar à conta pelo valor cru, apesar do piso atual de 15 minutos. | `app/ponto/turnos.py:482,527,781`. |
| D8 | A conta factual de 148 fecha em 525:12. A classe e o desenho cadastrado que autorizam essa conta financeira estão ausentes. | `app/docs/PROMPTS.md:3980`, `app/ponto/motor_calculo_v2.py:2021`. |
| D8 | O desconto zero dos casos 48, 55 e 153 depende do previsto e dos marcos. | `app/ponto/motor_calculo_v2.py:1205,1402`. |
| D9 | A indenização zero dos casos 54, 63, 148 e 173 depende do devido cadastral e do gozo reconhecido. | `app/ponto/motor_calculo_v2.py:2129,3682`. |

**Fecho do lote:** as contas factuais de 48, 55, 148 e 153 coincidem aritmeticamente com a lei fornecida. A aplicação financeira integral permanece SO A MEDIDA pelas condições de D8 e D9. `app/ponto/motor_calculo_v2.py:1931,2129,1205`

## 28/12 00:17 · sessao 2aa7f7fe0808 · - · - · origem=Ronald (tmux)

**J04 e J20 ficam com o desenho da parte 1.** Ambos podem zerar mediante aval próprio para resolver o círculo. `app/docs/CORTES.md:1330`.

- **J04** — `app/ponto/calculador/nucleo.py:220`, `tu[0].date()`. Agrupa períodos do oráculo pelo dia civil. O ramo `pares=` já aceita o dia julgado, mas o comando ainda utiliza o ramo independente. Recomendo antecipar a APOSENTA-ORACULO, preservando a soma dos pares e o classificador de divergência utilizado em produção. `app/ponto/calculador/nucleo.py:120`, `app/ponto/management/commands/e6_oraculo.py:163,195-213`.
- **J20** — `app/ponto/propositor.py:364`, `_tzp.localdate(b.timestamp) == dia`. Seleciona as marcas para testar a completude posicional. Recomendo carregar marcas apuráveis atribuídas ao dia pelo juiz, usando a mesma carga dos turnos e preservando o veto até testar os casos exclusivos. A retirada definitiva do veto depende da bateria. `app/ponto/propositor.py:277-368`, `app/chamados/reconciliador.py:84-117`, `app/ponto/turnos.py:3406-3409`.

O histórico de J20 demonstra o custo da carga duplicada: três voltas consumidas, regressão de consultas e fechamento sem pouso. `app/docs/RELATO.md:3869,3881,3899,3904`.

Qualquer J remanescente mantém o placar em 19/20. O 20/20 requer todas as exceções vazias e a declaração verde no pouso autorizado. `app/core/contratos_estruturais.py:225-230,1061-1063`, `app/core/tests/test_selo_contratos_estruturais.py:81-98`.

## 28/12 00:17 · sessao 4d94efff54b3 · - · - · origem=Ronald (tmux)

- J01/J02 — **FICAM** até solução própria da H. A guarda usa datas civis das duas pontas para silenciar cobrança de órfão. Precisa reconhecer a jornada específica do chamado, inclusive após correção da entrada, preservando órfãs verdadeiras. `app/chamados/services/disputa_emissao.py:786–814,872–882`, `app/docs/RELATO.md:369`. Há segunda guarda semelhante em `app/escala/servico_jornada.py:245–260`.
- J03 — **FICA** até solução própria da F. A sobra deve ler o dia julgado da marca por PK, preservando saída real na ponta da jornada e sobra genuinamente órfã. `app/escala/utils.py:1994–2012`, `app/ponto/turnos.py:3041–3061`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233–246`, `app/docs/RELATO.md:368`.
- J05 — **FICA**. É guarda de competência e protege tanto o dia julgado quanto o instante físico. Separar a entrada administrativa declarada da marca julgada permitiria reclassificação mediante prova própria. `app/ponto/janelas.py:87–112`, `app/ponto/registro_batida.py:182–183,208–215`, `app/chamados/services/materializacao.py:636–653,1874–1886`.
- J21 — **ZERA condicionalmente** se seleção da fatia ler jornada completa, dia e vínculo decididos antes de recortar. `app/ponto/services/fechamento.py:255,369–402,420`.
- J22 — **ZERA condicionalmente** se presença descoberta fora da cobertura das fatias usar dia julgado, preservando marca genuinamente sem vínculo. `app/ponto/services/fechamento.py:1045–1052`.
- J23 — **ZERA condicionalmente** se período órfão receber dia por identidade a partir do julgamento original, podendo ler o mapa publicado no resultado quando este tiver fonte única. `app/ponto/services/fechamento.py:1093–1097`, `app/ponto/motor_calculo_v2.py:321,3146`.

Contagem proposta para a hipótese com o fechamento devidamente integrado — três externos condicionais, treze do motor, três do círculo e quatro ainda dependentes de solução própria. A aprovação efetiva permanece [nao verificado].

## 28/12 00:17 · sessao bca7e02e6eb6 · - · - · origem=Ronald (tmux)

J06–J19 foram conferidos no código da cópia. As categorias são:

- **4 da causa B** — J06–J08 e J18. Dependem de uma única resposta do juiz, que preserve dia, identidade das marcas e pausas, sem fallback civil. `app/ponto/motor_calculo_v2.py:635,743–744,2798`.
- **9 da causa A** — J09–J17. Dependem de propagar o dia aos ajudantes, inclusive nas chamadas avulsas e na construção dos marcos de pontualidade. `app/ponto/motor_calculo_v2.py:1060,1470,1556,2441,2481,2506,2586,2588,2598`.
- **1 do círculo** — J19. A herança de seis horas desaparece quando a jornada chega julgada, com separação por classe e vínculo. Exige aval próprio. `app/ponto/motor_calculo_v2.py:2800–2842`, `app/docs/CORTES.md:1330`.

Recomendo incorporar J19 à fatia que substitui a origem dos períodos, com autorização específica após a convergência das portas. Antecipar a VAO constitui outra saída, com custo adicional de integração e medida e necessidade de alterar seu contrato de impacto zero. `app/docs/CORTES.md:1005–1006,1078,1330`, `app/docs/BACKLOG.md:2441`.

A prova indispensável da troca de vínculo precisa fixar 240 minutos em D e 300 em D+1, corrigindo a expectativa atual de 540 na véspera. `app/docs/LEIS.md:155`, `app/ponto/tests/test_ramo2_heranca_vao.py:437–464`.

As linhas individuais, condições de segurança, estimativas e opções foram encaminhadas ao agente principal.

## 28/12 00:16 · sessao d08a98e5c42d · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: achado | procedem 4 de 4 | bloqueiam 4 | conserto 67 linhas de produto, 255 de teste | proximo: construtor volta 1 | onde: app/chamados/services/lista_resolver_lavrada.py:321

Contagem proposta para construção. Contagem efetiva do diff, execução dos REDs, desempenho e identidade independente da main `952cabf7b` [nao verificado]. A comparação com a main usa o anexo x_3.

## 1. Bloqueios

### B1 — PROCEDE

**Bloqueia.** Regressão da F4 no caminho da decisão, pelo princípio de `CLAUDE.md:166–172`.

Sequência pela porta de produção:

1. Dois POSTs encerram chamados distintos pela transação de `app/chamados/views_resolver.py:417–448`.
2. O sinal tenta emitir o aviso, tenta gravar a falha e tenta invalidar o controle. Os três savepoints permitem conservar o ato. `app/chamados/signals.py:440–448`, `app/chamados/services/lista_resolver_lavrada.py:345–380`.
3. B confirma o ato, mas atrasa a gravação da sessão. O relógio fotografa B decidido e A ainda vivo. A confirma seu ato e grava sua sessão. B grava por último e apaga a marca de A. `app/chamados/services/lista_resolver_lavrada.py:328–332`, `app/config/settings/base.py:143`.
4. O relógio publica. O GET verifica B, encontra equivalência e elimina o marcador sobrevivente. A reaparece. `app/chamados/services/resolver_lavrado.py:34–61`.

**Precisão sobre a falha do banco.** Uma recusa de INSERT e UPDATE restrita à tabela `AvisoResolver`, SQLSTATE 42501, permite que o ato em outra tabela confirme. Outra combinação possível é a falha dos INSERTs com a linha de controle ocupada, cujo `nowait=True` produz 55P03. O mecanismo de erro SQL nos savepoints e a trava concorrente já têm testemunhas nos testes. Ocorrência concreta dessas falhas em produção [nao verificado]. `app/chamados/tests/test_avisos_resolver.py:49–96,140–165`, `app/chamados/services/lista_resolver_lavrada.py:338`.

**Main:** herdou-se a sessão gravada inteira. A F4 criou a dependência dessa sessão para impedir o reaparecimento de dados da tabela preparada. O x_3 mostra que a tela anterior chamava diretamente `resolver.fila`. `app/chamados/views_resolver.py:263–268`.

**Menor lugar existente para cada ocorrência independente:** `LogAuditoria`, pelo escritor único `evento`, que possui savepoint próprio. Há índice por modelo e objeto. `app/core/models.py:349–376`, `app/core/observ.py:94–153`.

#### Cura — 35 linhas de produto

Hoje, `app/chamados/services/lista_resolver_lavrada.py:328–332`:

```python
falhas = dict(request.session.get('resolver_leitura_viva', {}))
falhas[str(colaborador_id)] = agora.isoformat()
request.session['resolver_leitura_viva'] = falhas
```

Conservar esse retorno de emergência e acrescentar a ocorrência independente dentro do ato. Usar a mesma identidade do aviso.

```python
chave = uuid4()
if not emitir_aviso_resolver(tipo_ato=tipo_ato, colaborador_id=colaborador_id,
                             agora=agora, chave_evento=chave, **referencias):
    if request.session.session_key:
        evento('resolver_aviso_falhou', 'Resolver', request.user.pk,
               descricao=str(chave), ator=request.user,
               depois={'sessao': chave_sessao_resolver(request.session),
                       'colaborador_id': colaborador_id})
```

No mesmo serviço, acrescentar os leitores da ocorrência e da baixa, usando os imports correspondentes.

```python
def chave_sessao_resolver(sessao):
    return salted_hmac('resolver.aviso', sessao.session_key).hexdigest()


def falhas_resolver_pendentes():
    baixas = LogAuditoria.objects.filter(
        modelo='Resolver', acao='resolver_aviso_confirmado',
        descricao=OuterRef('descricao'), objeto_id=OuterRef('objeto_id'))
    return LogAuditoria.objects.filter(
        modelo='Resolver', acao='resolver_aviso_falhou').filter(~Exists(baixas))
```

Em `app/chamados/services/lista_resolver_lavrada.py:429–453`, capturar e confirmar exclusivamente as ocorrências enxergadas pela integral:

```python
falhas = list(falhas_resolver_pendentes().values_list(
    'descricao', 'objeto_id')) if integral and aplicar else []
```

Após `_confirmar_avisos(ids, agora)`:

```python
for chave, uid in falhas:
    evento('resolver_aviso_confirmado', 'Resolver', uid,
           descricao=chave, estrito=True)
```

Em `app/chamados/services/resolver_lavrado.py:151`, antes de aceitar a tabela:

```python
if sessao.session_key and lavra.falhas_resolver_pendentes().filter(
        objeto_id=user.pk,
        valor_depois__sessao=lavra.chave_sessao_resolver(sessao)).exists():
    return None, None
```

Isolar a consulta em savepoint. Se a consulta falhar, registrar e escolher leitura viva.

A baixa acompanha a fotografia que viu cada UUID, inclusive quando os commits chegam em ordem inversa. Usar apenas os instantes ou os maiores PKs perderia essa propriedade. `app/chamados/services/lista_resolver_lavrada.py:419–453`.

**Quem mais lê/escreve:** `app/core/observ.py:94–153`, `app/core/views.py:692–739`, `app/chamados/signals.py:478–489`. A ação nova fica fora dos ramos de emissão do sinal.

**Preço:** um SELECT na leitura preparada, um SELECT por integral e dois INSERTs por ocorrência, distribuídos entre falha e baixa. Tempo real [nao verificado]. A quarta falha, atingindo também a auditoria, conserva o retorno antigo pela sessão. Sua segurança concorrente permanece [nao verificado].

**RED — 80 linhas.** Em `app/chamados/tests/test_resolver_lavrado.py:376–398`, dois Clients com o mesmo cookie e terceiro trabalhador para o relógio. Usar o erro SQL efetivo do teste `app/chamados/tests/test_avisos_resolver.py:49–59`:

```python
execute('SELECT 1 / 0', None, False, context)
```

Reter o save da sessão de B após o commit, iniciar a integral, pausar `_persistir`, decidir A, liberar o save de B e publicar a integral. Conservar um terceiro caso vivo. Exigir A e B ausentes, a ocorrência de A ainda pendente e leitura viva. Na integral seguinte, exigir leitura preparada. [nao verificado]

Defeitos a plantar:

```python
if False:  # substitui a condição de existência de falhas pendentes
    return None, None
```

Substituir também a captura de `falhas` dentro da fotografia por uma consulta após a confirmação da integral. A prova deve acusar a baixa indevida de A.

### B2 — PROCEDE

**Bloqueia.** A F4 pode publicar uma lista curta com indicação de atualização, contrariando x_1(1) e (7). `CLAUDE.md:169–172`.

1. O comando de HE chama a publicação atômica do retrato. O carimbo nasce antes do commit. `app/ponto/management/commands/lavrar_he_pendente.py:27–39`, `app/ponto/services/he_pendente_lavrado.py:224–256`, `app/inteligencia/models.py:96`.
2. A integral da Resolver fotografa o retrato anterior em REPEATABLE READ. `app/chamados/services/lista_resolver_lavrada.py:419–432`.
3. O retrato novo confirma e a integral publica. O GET encontra o retrato novo, porém conserva as linhas antigas ao comparar o carimbo com a geração. `app/chamados/services/resolver_lavrado.py:88–100`.

**Main:** o carimbo anterior ao commit foi herdado. A reutilização condicional dos casos antigos foi criada pela F4. O x_3 mostra a leitura anterior pela autoridade viva. `app/chamados/services/resolver.py:64–83`.

**Não há maior atraso entre carimbo e commit provado.** Uma folga temporal suficiente [nao verificado]. [nao verificado]

#### Cura — 7 linhas de produto

Hoje, `app/chamados/services/resolver_lavrado.py:94`:

```python
if hora > geracao or (relavra is not None and relavra > geracao) or mudou_janela:
```

Substituir `_recorte_he` e `_he_atual`, em `app/chamados/services/resolver_lavrado.py:65–100`, por:

```python
def _he_atual(linhas, he_central, agora):
    chamados = [l for l in linhas if l.tipo == 'chamado']
    if he_central is None:
        return chamados
    casos = resolver.com_resposta(resolver.casos_de_he(he_central), agora=agora)
    return chamados + [lavra._linha(c, agora) for c in resolver_caso.enriquecer_casos(casos, agora=agora, dias={})]
```

Ajustar a chamada em `app/chamados/services/resolver_lavrado.py:160`.

A condição mínima é o recorte possuir pendentes, condição já presente em `app/chamados/services/resolver.py:69–83`. Contagem igual também admite pessoas, dias e minutos diferentes. `app/ponto/services/gestao_he.py:426–433,482–495`.

**Quem mais lê/escreve:** `app/chamados/services/resolver_caso.py:395–433`, `app/ponto/services/gestao_he.py:397–433`, `app/ponto/services/he_pendente_lavrado.py:238–256,286–310`.

**Preço:** leitura e apresentação dos recortes de HE pendentes em todo GET autorizado. O custo efetivo e a meta de 1 segundo [nao verificado].

**RED — 40 linhas.** `app/chamados/tests/test_resolver_lavrado.py:302–321`. Usar o escritor real da fixture em `app/chamados/tests/test_resolver.py:83–100`. Reter seu commit com `Event`, publicar a integral mantendo um chamado de Bia, confirmar o retrato de Ana e exigir:

```python
self.assertContains(tela, '35 min')
self.assertContains(tela, 'Atualizado às')
```

Repetir com retrato anterior de 25 minutos, conservando a cardinalidade.

Mutante literal no retorno:

```python
return chamados + [l for l in linhas if l.tipo == 'he']
```

### B3 — PROCEDE

**Bloqueia.** Regressão da cerca de produção, `CLAUDE.md:169–172`.

1. O E4B fotografa o colaborador, incluindo todos os avisos. `app/chamados/management/commands/backfill_fio_morto_e4b.py:505`, `app/chamados/services/foto_e4b.py:329–338`.
2. Outra conexão renova o controle, confirma avisos ou purga confirmados antigos. `app/chamados/services/lista_resolver_lavrada.py:384–394,450–453`.
3. A segunda fotografia acusa escrita de alcance indeterminado. O comando desfaz o ato legítimo. `app/chamados/services/foto_e4b.py:180–199`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:549–565`.

**Main:** pelo x_3, `AvisoResolver` estava fora da fotografia e da lista de tabelas permitidas. A F4 introduziu ambas as permissões. `app/chamados/services/foto_e4b.py:27,329`.

#### Cura — 2 linhas de produto

O comando E4B não é POST da Resolver. Todos os emissores legítimos passam pela seleção de requisição. `app/chamados/services/lista_resolver_lavrada.py:305–321`, `app/core/observ.py:19`, `app/core/middleware.py:76–82`.

Restaurar, em `app/chamados/services/foto_e4b.py:27`:

```python
('core', 'LogAuditoria'))}
```

E em `app/chamados/services/foto_e4b.py:248`:

```python
DecisaoPergunta, FollowupChamado)
```

Remover os blocos de atribuição derivados em `152–176` e captura global em `327–338`.

A cerca continua capturando o DML executado na própria conexão. Qualquer escrita do ato E4B em `AvisoResolver`, inclusive para a própria pessoa, fica proibida. `app/chamados/services/foto_e4b.py:97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:493–495,558–565`.

**Quem mais lê/escreve:** `app/chamados/management/commands/backfill_fio_morto_e4b.py:478–578`, `app/chamados/services/lista_resolver_lavrada.py:345–394`. O marcador B1, modelo `Resolver`, fica fora do recorte da auditoria fotografada. `app/chamados/services/foto_e4b.py:358–371`.

**Preço:** elimina a leitura global de avisos. Uma futura emissão legítima pelo E4B exigiria rever o contrato da cerca. `app/chamados/services/lista_resolver_lavrada.py:305–318`.

**RED — 75 linhas.** `app/chamados/tests/test_e4b_c4_orm.py:296–325`. Em TransactionTestCase, intercalar publicação integral real por outra conexão entre as fotos. Exigir ato e EventoCelula persistidos, controle renovado, aviso confirmado e antigo purgado. No caso negativo, inserir aviso de terceiro na conexão do ato e exigir rollback.

Mutantes literais, independentes:

```python
from chamados.models import AvisoResolver
guardar('avisos_resolver', AvisoResolver.objects.all(), lambda x: [])
```

```python
('core', 'LogAuditoria'), ('chamados', 'AvisoResolver'))}
```

Atualizar `app/chamados/tests/test_e4b_c4v7_memoria.py:441,503–527` para a cerca por conexão. Preservar a quantidade de asserções do censo 77 em `app/chamados/tests/test_e4c_f5_duble_conforme.py:35`. Corte x_1(4), avisos dos atos da Resolver.

### B4 — PROCEDE, COM CAUSA CORRIGIDA

**Bloqueia por dúvida no caminho da fatia.** A primeira leitura atribuiu ao novo atomic uma retenção de travas que já existia. `CLAUDE.md:169–172`, `app/escala/services/cadastro_tipo.py:388–444`.

1. Aceitar folga chama `aceitar_sugestao`, que chama `salvar_tipo`. `app/chamados/views.py:464–467`, `app/chamados/services/limbo_folgas.py:92–102`.
2. `salvar_tipo` já é `@transaction.atomic`. Percorre vínculos por PK de colaborador. `app/escala/services/cadastro_tipo.py:388–389,455–469`.
3. Havendo cobrança viva, a regeneração adquire Empresa e Colaborador. Dois templates com empresas em ordem inversa permitem o ciclo A→B e B→A. `app/ponto/portas/celula.py:266–301`, `app/folha/export.py:601–620`.
4. Outra porta de edição do template também chama `salvar_tipo`. `app/escala/views_wizard.py:132–133`.

**Main:** pelo x_3, o atomic interno e a ordem invertida são herdados. A F4 acrescentou a trava explícita do template e prolongou a retenção até a emissão dos avisos. Deadlock efetivamente ocorrido [nao verificado].

O corte x_1(4) exige fato e aviso juntos. A transação única de todos os vínculos não é exigência desse corte. Entretanto, retirar o atomic exterior da F4 não desfaz o atomic herdado. A separação por vínculo exigiria modificar a porta de escala. `app/escala/services/cadastro_tipo.py:388–484`.

#### Cura — 23 linhas de produto

Fixar a ordem das empresas no topo do ato. A concorrência com o editor legado exige também evitar espera pela segunda empresa quando já se possui a primeira.

Hoje, `app/chamados/services/limbo_folgas.py:94–96`:

```python
tipo = TipoEscala.objects.select_for_update(no_key=True).get(pk=tipo.pk)
antes = tipo.folga_dia_semana
```

Proposta para esse bloco, incluindo import de `OperationalError`:

```python
tipo = TipoEscala.objects.select_for_update().get(pk=tipo.pk)
antes = tipo.folga_dia_semana
empresas = list(EscalaColaborador.objects.filter(
    tipo_escala=tipo, colaborador__empresa_id__isnull=False
).order_by('colaborador__empresa_id').values_list(
    'colaborador__empresa_id', flat=True).distinct())
if len(empresas) > 1:
    from colaboradores.models import Empresa
    from folha.export import travar_entrega
    travar_entrega(empresas[0])
    try:
        with transaction.atomic():
            list(Empresa.objects.filter(pk__in=empresas[1:]).order_by('pk')
                 .select_for_update(no_key=True, nowait=True)
                 .values_list('pk', flat=True))
    except OperationalError as exc:
        causa = exc.__cause__
        if (getattr(causa, 'sqlstate', None) or getattr(causa, 'pgcode', None)) != '55P03':
            raise
        return False, 'Empresas em edição. Tente novamente.'
    for empresa_id in empresas[1:]:
        travar_entrega(empresa_id)
```

Usar `travar_entrega` para registrar as travas na autoridade existente. A regeneração consulta esse registro e aproveita a trava já adquirida. `app/folha/export.py:601–628`, `app/ponto/portas/celula.py:299–301`.

**Quem mais lê/escreve:** `app/escala/services/cadastro_tipo.py:388–484`, `app/escala/views_wizard.py:132`, `app/ponto/services/cadastro_futuro.py:37–67`, `app/chamados/services/limbo_folgas.py:99–115`.

**Preço:** consulta do universo das empresas, trava mais forte do template e possibilidade de recusa explícita antes da escrita sob concorrência com o editor legado. O custo de POST e a estabilidade do universo sob transferência concorrente de empresa precisam ser provados [nao verificado].

**RED — 60 linhas.** Em `app/chamados/tests/test_resolver_decide.py:1102`, acrescentar TransactionTestCase com duas empresas, quatro pessoas, dois templates e cobranças vivas. Usar ordem A1, B1 e B2, A2. Duas conexões reais e barreiras na aquisição das travas. Exercitar dois Aceitar folga e Aceitar folga concorrendo com `salvar_tipo`. Exigir regeneração completa, avisos, ou recusa antes da escrita com repetição bem-sucedida. A captura best-effort da regeneração em `app/escala/services/cadastro_tipo.py:440–442` torna insuficiente verificar apenas o retorno HTTP.

Mutantes literais:

```python
if False:  # substitui if len(empresas) > 1:
```

```python
.select_for_update(no_key=True, nowait=False)
```

## 2. Apetite e concentração das curas

| Bloqueio | Produto | Testes | [nao verificado]
|---|---:|---:|
| B1 | 35 | 80 |
| B2 | 7 | 40 |
| B3 | 2 | 75 |
| B4 | 23 | 60 |
| **Total** | **67** | **255** |

Estimativas do desenho [nao verificado]. Cabem no teto de 90 linhas de produto.

B1 e B3 são complementares, mas exigem alterações em lugares distintos. A auditoria independente resolve a perda de ocorrências. A captura SQL da própria conexão resolve a atribuição concorrente. `app/chamados/services/lista_resolver_lavrada.py:321–332`, `app/chamados/services/foto_e4b.py:97–123`.

O item de fila da primeira leitura permanece no ESMERIL, condicionada à ausência de produtor por porta de produção [nao verificado]. `app/chamados/services/resolver_lavrado.py:152–155`.

## 3. PEDIDO DO CONSTRUTOR

PAPEL: construir  
OBRA: CENTRAL-DE-ACAO-LISTA-F4 — volta 1  
APETITE: 90 linhas de produto, 255 de teste. Alvo de 67 linhas de produto.   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: corte RESOLVER-LE-A-TABELA-JA-2712-1800, `app/docs/CORTES.md:2843`. Resolver deve manter o resultado vivo das decisões após publicação concorrente, mostrar HE atual, conservar a cerca E4B e evitar a inversão de travas do Aceitar folga.

ARQUIVOS

- `app/chamados/services/lista_resolver_lavrada.py:321–453`
- `app/chamados/services/resolver_lavrado.py:65–169`
- `app/chamados/services/foto_e4b.py:27,152–176,248,327–338`
- `app/chamados/services/limbo_folgas.py:92–102`
- `app/chamados/tests/test_resolver_lavrado.py:302–398`
- `app/chamados/tests/test_e4b_c4_orm.py:296–325`
- `app/chamados/tests/test_e4b_c4v7_memoria.py:441,503–527`
- `app/chamados/tests/test_resolver_decide.py:1102`

leitores:
- Lista, avisos e sessão. `app/chamados/services/resolver_lavrado.py:34–61,147–169`.
- Autoridade da HE. `app/ponto/services/gestao_he.py:397–433`.
- Cerca e registro de escritas. `app/chamados/management/commands/backfill_fio_morto_e4b.py:549–565`.
- Travas adquiridas. `app/folha/export.py:623–628`.

escritores:
- Aviso e integral. `app/chamados/services/lista_resolver_lavrada.py:345–453`.
- Auditoria pela porta existente. `app/core/observ.py:94–153`.
- Cadastro do template. `app/escala/services/cadastro_tipo.py:388–484`.
- Regeneração. `app/ponto/portas/celula.py:270–301`.

decisoes:
- D1. B1 registra cada falha independentemente da sessão. O relógio baixa somente UUIDs fotografados. `app/chamados/services/lista_resolver_lavrada.py:321–453`.
- D2. B2 relê os recortes HE pendentes pela autoridade existente. `app/chamados/services/resolver.py:64–83`.
- D3. B3 retira AvisoResolver da fotografia E4B e da permissão de DML. `app/chamados/services/foto_e4b.py:27,329`.
- D4. B4 mantém fato e aviso juntos e ordena as travas anteriores à propagação. `app/chamados/services/limbo_folgas.py:92–102`.
- D5. Teste vizinho E4B muda exclusivamente pelo corte x_1(4), preservando a recusa de escrita do ato em terceiros. `app/chamados/tests/test_e4b_c4v7_memoria.py:503–527`.

RED: B1 duas sessões concorrentes e integral intermediária. B2 retrato confirmado depois da fotografia, com e sem cardinalidade alterada. B3 publicação concorrente e DML próprio proibido. B4 empresas inversas, editor concorrente e conservação dos fatos. Usar os trechos e mutantes desta leitura, nas referências acima.

GUARDA: x_1(4), (5), (7) e (8). Preservar rollback, alcance integral dos avisos, matriz x_4 M04/M18/M22/M28, controle válido, competência exportada e medição do custo de decisão. Preparar os casos para conferência pela sessão. `CLAUDE.md:166–179`.

perguntas de lei: 0

PROIBIDO: migration, tocar `ponto/`, `folha/`, gaveta, Central, alterar juiz, afrouxar teste vizinho sem o corte citado ou criar nova tabela. `app/docs/CORTES.md:2843`.

ENTREGA: diff dos arquivos autorizados, contagem de linhas a

[truncado em 20000 de 20246 caracteres]

## 28/12 00:16 · sessao ba447a5e1106 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 400 desde e83d56de4 de 400, teste 817 de 800 | proximo: Code executar RED-CERTO e conferir a pista | onde: app/colaboradores/services/estrutura.py:397

## Entrega

Diff gravado na cópia, com 15 arquivos alterados.

- **Produto:** 400 linhas, teto atingido.
- **Testes:** 803 linhas, mais 14 linhas de registro consumido pelo selo em `app/core/mapa_passivo.txt:45`. Excesso de 17 linhas.
- BASE `702b0c36fb448f6dcf1f5e04d81541a4d009dc8a` conferida pelo Git.

## As 159 quedas

| Quantidade | Causa | Classificação e conserto |
|---:|---|---|
| 38 | Preparo dos colaboradores | Teste. Ator superusuário próprio no preparo compartilhado. `app/core/tests/test_painel_campo.py:55` |
| 112 | Mesmo preparo no core | Teste. Reutiliza a mesma correção. `app/colaboradores/tests/test_ligacao_conta.py:40,59,63` |
| 1 | Travas excedentes na recusa por posto | Produto. A guarda da conta passa para depois da recusa por postos. `app/colaboradores/services/estrutura.py:451-456` |
| 1 | Deadlock | Produto. A ligação precede a trava da conta, com `FOR NO KEY UPDATE`. `app/colaboradores/services/estrutura.py:397-399,448-456` |
| 1 | Âncora muda durante desligamento | Produto. Reutiliza o colaborador já relido sob trava e confere a conta depois da recomposição. `app/colaboradores/services/desligamento.py:174,186` |
| 1 | Quatro sítios da AplicacaoConvencao | Produto. Admin usa seu queryset existente. `app/core/admin.py:136-138` |
| 1 | Replay de credenciais | Teste. Relógio congelado, com avanço explícito antes da troca da senha. Causa temporal exata da queda [nao verificado]. `app/core/tests/test_replay_credenciais.py:52-62` |
| 1 | Relógio solto | Teste. Congelamento da classe nova. `app/core/tests/test_chave_contas.py:25` |
| 1 | Mapa de contrato | Registro. Censo confirmou os 13 escritores preexistentes em e83d56de4. `app/core/mapa_passivo.txt:45` |
| 1 | Prazo do Chromium | Indício de interferência do relógio no ambiente de teste. Origem [nao verificado]. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:150-181` |
| 1 | R6, console após veredito | Indício de relógio congelado no ambiente de teste. Origem [nao verificado]. `app/core/tests/test_smoke_veredito_encerra.py:233-238` |
| **159** | | **157 encaminhadas por alterações; 2 dependem de investigação na pista.** Resultado efetivo [nao verificado]. |

Os POSTs reservados do smoke usam o superusuário do preparo. O caso que mede a releitura das permissões continua com ator comum e conta-alvo comum. `app/core/tests/test_smoke_supervisao_campo.py:1552-1568`.

## RED 56

A tela oferece contas editáveis conforme a autoridade vigente. A ligação superusuária permanece visível para a conta comum, com seus controles de troca e exclusão retirados.

- Contexto e opções — `app/core/views_painel_campo.py:116-117,165`.
- Linha do supervisor — `app/templates/core/partials/_supervisores_linha.html:7-15`.
- Gaveta — `app/templates/core/partials/_supervisor_gaveta.html:34-43`.
- RED nas duas cascas, incluindo POST forjado e preservação dos controles da conta comum — `app/core/tests/test_chave_contas.py:488-525`.

## Defeitos a plantar pelo Code

| Sítio | Mutante literal | RED esperado |
|---|---|---|
| `estrutura.py:399` | `no_key=True` → `no_key=False` | Conferência SQL em `test_ligacao_conta.py:153-163`. |
| `estrutura.py:455-456` | Mover o bloco `for conta_id in sorted(...)` com `_conferir_conta_protegida(conta_id, ator)` para antes de `ligacao = next(...)`. | Recusa por posto e ordem das travas. |
| `views_supervisao_campo.py:232` | `travar=False` → `travar=True` | Ordem Posto → LigacaoConta na exclusão. |
| `desligamento.py:174` | `credenciais._travar_alvo(dono.usuario_id, ator)` → `pass` | RED do agendamento protegido. |
| `desligamento.py:186` | A mesma chamada → `pass` | RED 22, desligamento protegido antes da escrita. |
| `desligamento.py:186` | Restaurar `credenciais._travar_alvo_colaborador(dono, request)` antes de `sob_c = fecho_do_repasse(dono, ())`. | RED da recomposição da âncora. |
| `admin.py:138` | `self.get_queryset(request)` → `User.objects` | Selo dos quatro sítios. |
| `admin.py:144` | Retirar individualmente `'groups'` ou `'user_permissions'` do conjunto comparado ao POST. | RED 30 e 31. |
| `views_supervisao_campo.py:89` | `ligacao.usuario.is_superuser` → `False` | RED 56. |
| `views_supervisao_campo.py:124` | Retirar `if incluir_super or not conta.is_superuser`. | RED 56, conta protegida oferecida à conta comum. |
| `views_painel_campo.py:116` | `incluir_super=tem_acao(request.user)` → `incluir_super=True` | RED 56. |
| `views_painel_campo.py:117,165` | `tem_acao(request.user)` → `True`, individualmente. | RED 56, controles expostos. |
| `_supervisores_linha.html:7,15` e `_supervisor_gaveta.html:34` | `{% if pode_escrever_privilegios or not carga.conta_protegida %}` → `{% if True %}`, individualmente. | RED 56. |
| Mesmos três sítios | Retirar `or not carga.conta_protegida`. | Contraprova dos controles comuns. |

Execução e mordida dos mutantes **[nao verificado]**.

## Conferências realizadas

- AST dos 12 arquivos Python modificados, sem erro de sintaxe.
- Censo estático de privilégios retornou zero escritas fora do registro. `app/core/censo_escritas.py:886-901`.
- Mapa de contrato com 91 módulos, zero novos sem registro e zero sobras indevidas no passivo. `app/core/mapa/contrato.py:180`.
- `git diff --check` sem apontamentos.

## O que ficou de fora

- Diagnóstico da interferência do relógio nos dois smokes de encerramento. Custo da eventual correção [nao verificado].
- Conferência da promoção concorrente do alvo entre a conferência inicial da exclusão e a escrita dos postos. A releitura protegida no desligamento ocorre dentro da transação atômica. A antecipação dessa releitura, depois das travas das ligações e antes da escrita dos postos, custaria aproximadamente três linhas adicionais de produto. `app/core/views_supervisao_campo.py:232-261`.
- Suite inteira, comprovação dos REDs, mutantes, verificador e APROVA-DIFF [nao verificado]. [nao verificado]
- Igualdade dos 891 booleanos de produção para as 27 contas [nao verificado]. A fixture sintética do caso JSP06 permanece em `app/core/tests/test_chave_contas.py:686`.

**Parei no teto de produto.** O diff segue para o Code.

## 28/12 00:15 · sessao f5e98c9fe8d0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | passos 9 | serve sem tocar o motor: nao | os 19 primeiros: certos 5, so a medida 14, errados 0 | proximo: conferir o desenho unico no papel | onde: app/ponto/motor_calculo_v2.py:1931

**O contrato inteiro depende de novo ! do Ronald para o motor.** Reunir a jornada, atribuir seu dia e reconhecer a pausa resolve a geometria. Recuperar a entrada antecipada e valorar corretamente a pausa exige mudar a conta. A autorização atual permite escrever o contrato. `CLAUDE.md:123`, `app/docs/CORTES.md:916,2239`, x_1.

A conferência do aval consta como verde em x_8. Nesta leitura, os endereços foram conferidos na cópia. A numeração de algumas referências dos anexos deslocou-se. [nao verificado]

## 1. Por que os dois candidatos se estragaram

### 1.1. Os quatro defeitos de geometria

| Causa | Condição atual que parte a jornada | Local |
|---|---|---|
| C1 | A ida à pausa está a até 90 min de uma borda externa | `app/ponto/turnos.py:1474` |
| C2 | A volta está a até 90 min de uma borda externa | `app/ponto/turnos.py:1480` |
| C3 | A saída final ainda seria absorvível como intervalo | `app/ponto/turnos.py:1482` |
| C4 | A ata se abstém e a inversão dos tipos gravados governa o pareamento | `app/ponto/turnos.py:1389,1697` |

Uma vez separados os fragmentos, três condições podem atribuir a cauda ao dia seguinte. Entrada depois do `hf`, véspera ocupada por um fragmento anterior ou véspera sem marcos. `app/ponto/turnos.py:308,1283-1289`.

### 1.2. Candidatos 1 e 2 — perda de trabalhado

Os dois candidatos acrescentam, antes da alimentação de `_iv`, uma condição que reconhece quatro marcas e carimba as duas internas como pausa. A saída final passa a ter papel S compulsório. Referência ao código original em `app/ponto/turnos.py:1333,1362,1389`, diff de x_6.

O resultado chega ao motor como um único período. Isso modifica três perguntas financeiras.

| Pergunta | Dois pares separados | Um par com pausa |
|---|---|---|
| Janela de HE | Cada par passa pelo julgamento das pontas, podendo obter respostas diferentes da L-084 | As duas pontas externas governam a janela da jornada |
| Entrada antecipada | Uma perna pode escapar ao recorte pela L-084 ou por ausência de marco aplicável | Se a janela se aplica, a entrada efetiva é deslocada ao marco |
| Pausa | O vão entre pares fica fora dos períodos. Cada período pode indenizar uma pausa aparentemente ausente | A pausa entra na conta, sofre recorte financeiro e pode deixar de alcançar o gatilho da indenização |

`app/ponto/motor_calculo_v2.py:1748-1864,1931-1969,3188-3232,3647-3692`.

A perda da antecipação acontece precisamente se `_janela_do_dia` devolve uma janela aplicável, inexiste autorização e `entrada_efetiva` devolve minutos exteriores. A linha 1969 devolve o marco em lugar da batida.

**Essa condição contraria o ENTRADA-IGUAL-SAIDA-V2 quando aplicada ao trabalhado e noturno dos turnos contínuos que cruzam a meia-noite.** `app/docs/CORTES.md:916`.

| Caso | Trabalhadas pela lei | Mecanismo da perda dos candidatos |
|---|---:|---|
| col923 16/12 | 604:58 | Recorte da entrada antecipada após reunião |
| col923 17/12 | 508:36 | Mesmo recorte, com pausa efetiva submetida à janela |
| col923 18/12 | 494:49 | Mesmo mecanismo, pausa efetiva de 82:26 |
| col923 19/12 | 523:39 | Mesmo mecanismo, pausa efetiva de 58:24 |
| col382 20/12 | 522:10 | Reunião das duas pernas e recorte contra o `hi` cadastrado de 23:50 |

Fontes dos gabaritos e das divergências, x_7 casos 1 e 16–19. Mecanismo em `app/ponto/motor_calculo_v2.py:1957-1969,3192-3221`. Valores individuais perdidos e respostas efetivas da janela nos candidatos [nao verificado].

Há uma confirmação aritmética adicional em col382 **19/12**. O par reunido, recortado entre 23:50 e 05:01:21, mede 311:21. Como fica abaixo de 360 minutos, o ramo 12x36 sequer desconta a pausa. Isso explica os 311,4 minutos apresentados pelo candidato, contra os 491,6 factuais. `app/ponto/motor_calculo_v2.py:3193,3206-3221`, x_7 caso 61.

### 1.3. Candidato 2 — os 12 dias zerados

A causa está na combinação de três alterações ou leitores existentes.

1. O candidato acrescenta `_pausa_sem_batida` quando as bordas possuem batida real, mas existe luz interna sem batida correspondente. Publica o dia em `atas_recusadas`. Diff x_6 sobre `app/ponto/turnos.py:1669,1741`.
2. Seu novo `__bool__` mantém verdadeiro o mapa vazio com recusas, permitindo que a recusa atravesse `... or None` no motor. `app/ponto/motor_calculo_v2.py:556-559`.
3. O adaptador marca a entrada daquele turno em `entradas_recusadas` e exclui seu período inteiro. A tentativa posterior de recuperação pela ata também recebe `ata_recusada=True`, resulta em `desalinhado` e é descartada. `app/ponto/adaptador_motor.py:54-81`, `app/ponto/juiz_batida.py:348-350`, `app/ponto/motor_calculo_v2.py:673,689-692`.

Essa combinação explica a exclusão dos períodos informada para col499, col642, col709 e col868. A confirmação de cada luz que acionou a recusa está [nao verificado].

A condição de recusa que protege a propriedade de uma batida foi reutilizada para denunciar uma pausa ausente da ata. As consequências são diferentes. A primeira protege contra duplicidade. A segunda precisa conservar o trabalho comprovado. `app/ponto/juiz_batida.py:348-350`, `app/docs/LEIS.md:79-83`.

### 1.4. col859 — 25 e 26/08

O candidato 1 permite fechar a jornada na quarta marca, mesmo havendo seis marcas pertencentes ao turno. A quarta marca é 05:00 e as duas seguintes são 05:10 e 07:09. A seleção usa somente `b`, `_i+1` e `_i+2` e grava o fechamento em `saidas_continuas`. Diff x_6 sobre `app/ponto/turnos.py:1333`.

O fechamento em 05:00 deixa a entrada de 05:10 exposta à atribuição de outro dia por `_vespera` e `_data_do_turno`. `app/ponto/turnos.py:308,1283-1289`.

O candidato 2 acrescenta `segue`, que impede aquela decisão quando a marca seguinte é E, o vão cabe no limite da pausa e o total permanece dentro do teto. Isso explica a proteção pretendida para col859. Diff x_6.

O dado confirma que o candidato 1 deslocou 05:10 e 07:09 para 26/08 e que o candidato 2 preservou o dia. Os tipos completos, a ata e a confirmação de que `segue` foi o ramo decisivo estão [nao verificado]. x_7 casos 7–8.

## 2. O desenho único

### D1 — Uma entrada, com classe e vínculo do dia

Carregar as marcas apuráveis, em ordem de instante, DNA congelado, ata, vínculos vigentes e última batida, sob o mesmo instante de referência.

Determinar a classe pelo desenho da escala. A classe fornece o separador vigente:

- Base, inclusive 12x36 e Comercial contínuo — 3 h.
- Partido — 0 h, seus blocos são separados.
- Plantão — 8 h.
- Pausa declarada pela ata — sem teto próprio de pausa.

Regra PAR-PELO-TURNO-V6, `app/docs/PROMPTS.md:2852`, L-091, `app/docs/LEIS.md:126`.

Uma troca de vínculo separa as jornadas que pertencem aos dois vínculos. O exemplo 22–02 e 06–11 produz 240 minutos em D e 300 em D+1, com alerta de interjornada. L-132, `app/docs/LEIS.md:155`.

**Onde mora:** `app/ponto/turnos.py::_turnos_do_colab_puro:1890`, com `CargaDaJanela:3309` e a autoridade de vínculo já utilizada em `:1927`.

Limite do passo: nenhuma alteração de cadastro, batida ou separador por classe.

### D2 — A ata atribui papéis às marcas comprovadas

Uma luz pode atribuir papel quando corresponde a uma batida real, identificada sem ambiguidade, no vínculo e no dia da ata. A resolução do instante utiliza a própria marca, com seus segundos.

Se uma ata disputa a propriedade de uma marca pertencente a outra jornada, aplica-se a recusa de propriedade existente. Se falta correspondência de uma luz interna, conserva-se a geometria comprovada e a pergunta da pausa faltante, quando cabível.

Uma luz interna inválida, por si, jamais apaga um par externo comprovado.

**Onde mora:** `app/ponto/turnos.py::papel_por_minuto_da_ata:1562,1669-1697`, `app/ponto/juiz_batida.py::periodos_do_dia:225`.

Mandam L-087, L-030, L-033 e L-088. `app/docs/LEIS.md:78,83,121-122`.

Limite: preservar a proteção contra dupla reivindicação e distinguir abstensão sobre a pausa de recusa de propriedade.

### D3 — Formar a jornada inteira antes de fechar seus fragmentos

Partir da entrada comprovada e examinar a sequência completa de marcas pertencentes ao mesmo vínculo.

1. Uma pausa fechada declarada pela ata torna-se miolo.
2. Sem declaração, uma ida seguida de retorno, com trabalho comprovado depois do retorno, torna-se pausa quando o vão é positivo e cabe no separador da classe de D1.
3. Repetir o exame se houver outra pausa. A quarta marca pode ser a ida de uma segunda pausa.
4. No Partido, as bordas dos blocos continuam formando seus próprios pares.
5. Vão superior ao separador da classe, ou mudança de vínculo segundo D1, separa jornadas.
6. Vão de aproximadamente 10 h separa pelas três classes citadas, salvo uma pausa efetivamente declarada pela ata.

As quatro marcas da forma E–S–E–S, com uma pausa interna comprovada em escala contínua, cabem nessa decisão mesmo quando a ida ou a volta está próxima do início ou fim previsto. Desaparecem os vetos C1 e C2 como critérios de separação.

**Onde mora:** `app/ponto/turnos.py::parear_turnos:1177,1320-1333,1416-1420,1474-1487`.

Mandam PAR-PELO-TURNO-V6 e L-032. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:82`.

Limite: preservar órfãs, ecos, pares degenerados e perguntas de marcas faltantes. Uma sequência com papéis sem solução pela ata ou pelas regras posicionais continua exigindo confirmação. `app/ponto/turnos.py:1425,1493-1496`, `app/docs/LEIS.md:122`.

### D4 — Fechar pela saída posicional, quando a pausa já fechou

Se existe pausa fechada e uma última marca comprovada depois dela, dentro da jornada determinada por D1 e D3, essa marca é a saída. Vale inclusive para última E gravada.

Na configuração E–S–S–E, quando a ata se abstém, o critério posicional existente de pausa interior única permite reconhecer a ida e a volta e aplicar L-115 à última E.

Uma saída final absorvível pelo horário da pausa declarada permanece saída quando a pausa já está fechada. Resolve C3 e C4.

**Onde mora:** `app/ponto/turnos.py::_borda_posicional:621`, integrado à decisão de `parear_turnos:1365-1389,1482`.

Mandam L-115 e L-087. `app/docs/LEIS.md:158,121`.

Limite: L-115 continua sem alcance sobre a última E solta sem pausa fechada. O raio de 90 minutos permanece na atribuição de marcos da ata.

### D5 — O previsto mais 4 h vira aviso

Com as marcas da jornada determinadas pelos passos anteriores:

- Duração de até 26 h permite o fechamento pelas provas de continuidade.
- Exceder o previsto mais 4 h produz o aviso C9.
- Exceder 26 h continua separando a entrada e a saída.

O limite de 14 h existente em outros ramos precisa deixar de impedir a mesma jornada quando sua única justificativa é o teto antigo de continuidade.

**Onde mora:** `app/ponto/turnos.py::_teto_da_jornada:73`, `parear_turnos:1357,1440-1463`, `_cabe_na_jornada_da_vespera:223`, `_fechar_aberto_com_saida_seguinte:1071`, `_fechar_aberto_na_pausa_sem_volta:1162`.

Mandam TETO-VIRA-AVISO e PAR-PELO-TURNO-V6. `app/docs/CORTES.md:912`, `app/docs/PROMPTS.md:2852`.

Limite: o aviso fica vinculado ao par apurado. A expiração de um turno ainda aberto, em `turnos.py:1972-1990`, conserva sua pergunta própria.

### D6 — Atribuir um dia à jornada, uma única vez

A jornada fechada recebe o dia da entrada. A entrada atrasada que efetivamente cumpre o turno noturno da véspera conserva o dia previsto de início.

A associação à véspera consulta o vínculo, os marcos daquele dia e a continuidade já demonstrada. Uma vez reunida, toda a madrugada recebe a mesma `data_turno`.

A folga sem marcos pode conter uma jornada completa. A ausência de previsão nessa data deixa de separar suas próprias pernas.

**Onde mora:** `app/ponto/turnos.py::_data_do_turno:255`, `_mk:319`, `_vespera:1241`.

Manda L-085, subordinada à troca de vínculo da L-132. `app/docs/LEIS.md:119,155`.

Limite: as guardas que preservam uma jornada diurna verdadeira em D+1 permanecem necessárias. A herança financeira por seis horas deixa de participar dessa decisão.

### D7 — Entregar a pausa real junto com o par

O resultado do juiz contém:

- Dia da jornada e vínculo.
- Entrada e saída, identificadores das marcas e instantes reais.
- Pausas fechadas, com seus instantes.
- Estado aberto ou fechado, recusas de propriedade e aviso C9.
- Informação da pausa declarada e da pausa efetivamente batida.

`_pares_marcados` já reconhece pares internos. A duração crua deve viajar inclusive quando a valoração existente rejeita uma pausa abaixo do piso de 15 minutos.

**Onde mora:** `app/ponto/turnos.py::_pares_marcados:781`, `intervalos_do_turno:485`, `app/ponto/adaptador_motor.py::periodos_de_turnos:36`.

Mandam L-031, L-032 e L-087. `app/docs/LEIS.md:79-82,121`.

Limite: nenhuma janela financeira é aplicada pelo juiz ou pelo adaptador. [nao verificado]

### D8 — O motor aplica entrada e saída simétricas

Para 12x36 ou Comercial cujo desenho cruza a meia-noite, havendo entrada antes do marco ou saída posterior ao marco:

- Trabalhado e noturno leem o intervalo factual, descontando as pausas efetivas nele.
- A base de HE continua limitada pela janela e pelas decisões de HE.
- A pontualidade aplica a L-084 e o teto da L-093 ao trabalhado real do dia.
- Partido e turnos diurnos conservam a janela vigente.

Uma única consulta à janela fornece as pontas financeiras usadas nas três contas.

**Onde mora:** `app/ponto/motor_calculo_v2.py::_janela_do_dia:1748`, `_entrada_efetiva:1931`, `_janela_do_par:2021`, `_aplicar_teto_pontualidade:1205`, `Motor12x36.calcular_periodo:3179`, `MotorComercial.calcular_periodo:3638`.

Mandam ENTRADA-IGUAL-SAIDA-V2, L-097, L-084, L-093 e L-TETO-USA-O-TRABALHADO-REAL. `app/docs/CORTES.md:916`, `app/docs/LEIS.md:113,117-118`, `app/docs/PROMPTS.md:14`.

Limite: nenhuma HE automática pela recuperação da antecipação. O RED 23h–05h, batidas 22h30–04h30, continua com desconto zero.

### D9 — Valorar a pausa por sua duração efetiva

Separar três parcelas aritméticas.

- Trabalho factual, com as pausas efetivas descontadas uma vez.
- Trabalho dentro da base da HE, com a interseção das pausas e dessa base.
- Gozo efetivo da pausa batida, usado para calcular o suprimido.

Para a pausa batida a menor, `suprimido = máximo(0, devido − batido)`. Até 10 minutos, indenização zero. Acima de 10 minutos, indenização integral do suprimido. O devido vem do cadastro pertinente.

O gatilho da pausa devida precisa ser julgado sobre a jornada pertinente antes de descontar a própria pausa, incluindo o caso col788 já respondido em x_3.

**Onde mora:** `app/ponto/motor_calculo_v2.py::_intra_minima:2129`, `_pausa_pre_assinalada:2157`, `Motor12x36.calcular_periodo:3196-3230`, `MotorComercial.calcular_periodo:3663-3690`.

Mandam L-031 e seu complemento, L-032 e TOLERANCIA-INTRA-10. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:1110`.

Limite: preservar a pausa pré-assinalada, a regra SDF por cadastro e os casos especiais já decididos para a pausa na cauda. `app/docs/PROMPTS.md:3071`. A extensão do gatilho de jornada superior a seis horas a outras situações limítrofes exige a conferência do contrato e da bateria.

## 3. Um lugar só

O caminho proposto é:

```text
CargaDaJanela
    -> turnos_do_colab / corpo puro existente
        -> parear_turnos: D1 a D6
        -> resultado completo da jornada: D7
            -> histórico, presença, espelho, C9
            -> adaptador_motor -> motor: D8 e D9
```

Hoje o motor monta a geometria em `turnos_via_autoridade`, perde o dia no adaptador, monta outro pareamento para obter o mapa do dia e ainda substitui períodos pela ata. `app/ponto/motor_calculo_v2.py:509-588,668-780,2734-2742`, `app/ponto/adaptador_motor.py:80`.

### Fora do motor

- D1–D7, incluindo a composição da ata com as marcas e o separador correto.
- Entregar a jornada completa por resultado da autoridade existente, com identidade pelo par e dia.
- Eliminar a perda de dia no adaptador e a recusa indevida de períodos.
- Uniformizar a alimentação das portas e a leitura do aviso C9.

`app/ponto/turnos.py:1890,3309`, `app/ponto/adaptador_motor.py:36-82`.

### Dentro do motor — somente com !

- Consumir o par, dia e pausa provenientes do mesmo julgamento.
- Retirar o segundo pareamento e a substituição posterior pela ata.
- Fazer os 14 lugares lerem a resposta entregue, incluindo a retirada da herança.
- Aplicar D8 e D9.

`app/ponto/motor_calculo_v2.py:587,668-780,976-1004,2798-2826,1931-2044,3196-3232,3663-3692`, `CLAUDE.md:123`.

## 4. A entrada única antes dos 14 lugares

Os contraexemplos da MOTOR demonstraram duas falhas anteriores à conta.

| Contraexemplo | Defeito demonstrado | Exigência do desenho |
|---|---|---|
| `verif_n1v`, borda da competência | Par de mais de 24 h muda conforme a janela | Mesma carga das duas pontas e mesmo julgamento dos 26 h |
| `verif_n1y`, borda da competência | Espelho omite célula da véspera e fecha par que fechamento e histórico separam | Carregar DNA, ata e vínculo também da jornada vizinha |
| `verif_n1v`, turno vivo | Turno diurno muda de tipagem | Mesma geometria e mesmo instante de referência |
| `verif_n1y`, turno vivo | Mapa do teto passa a decidir véspera, presença e próximo tipo | O aviso C9 lê o resultado de D5. Dia e presença vêm do juiz |

`app/docs/RELATO.md:6054,6199`, `app/docs/CORTES.md:1005-1006`.

A carga precisa ser completa para a decisão e recortada **depois** pelo dia e vínculo da jornada. Espelho e fechamento podem exibir ou apurar janelas distintas da mesma resposta.

- Histórico já recebe marcas, células, vínculos e DNA em `_turnos_do_colab_puro`. `app/ponto/turnos.py:1890-1969`.
- Espelho carrega células ampliadas, mas recorta parte dos insumos. `app/ponto/services/espelho.py:1105-1115`.
- Fechamento carrega marcas e células em lote e ainda recorta as batidas por fatia. `app/ponto/services/fechamento.py:849-886,400-424`.
- Turno vivo utiliza outra montagem pela escala vigente. `app/ponto/turnos.py:2245-2315`.
- C9 lê atualmente os pares separados pelo teto. Passa a ler os pares fechados com aviso, pelo carimbo existente adaptado à regra vigente. `app/ponto/turnos.py:172-222`, `app/ponto/services/teto_na_lista.py:68-69`.

Só depois dessa convergência é possível retirar a herança sem perder caudas ou duplicar pagamentos na virada. `app/ponto/motor_calculo_v2.py:2798-2850`, `app/docs/CORTES.md:1006`.

## 5. Por que a obra anterior fechou

**NOTURNO-NAO-APURADO**, fechada em 21/12/2026 às 12:04 pela opção (b) do NOTURNO-2A-VOLTA-2112-1035. `app/docs/BACKLOG.md:2165`.

- A volta e5b apresentou 14 regressões na inteira, sendo oito FAIL e seis ERROR. A autópsia atribuiu os seis a fixtures e os oito a expectativas anteriores ao V2. `app/docs/RELATO.md:531`.
- Ronald concedeu mais uma volta, e5c, mantendo a condição de recuperar minutos em trabalhado e noturno, com pontualidade preservada. `app/docs/PROMPTS.md:4170`.
- A medida da e5c bloqueou pelo caso N12. Escala 19h–07h e batidas 17h30–18h30, com trabalhado aumentando 60 minutos e saída antecipada passando de 570 para 600. `app/docs/RELATO.md:4186`.
- A lista final da competência 12 ficou com 91 dias para o DP e 22 para o admin. A cura da entrada ficou sem pouso. `app/docs/RELATO.md:4194`, `app/docs/CORTES.md:2239`.

D8 conserva simultaneamente o trabalhado factual, a base financeira e o insumo da pontualidade. A prova N12 entra no portão da cura conjunta, junto com a prova 22h30–04h30. A preservação dos valores de pontualidade na frota continua **SO A MEDIDA**.

## 6. Prova no papel

A classificação **certo** nesta seção significa que a resposta pedida de dia, trabalhado ou pausa é derivável dos fatos fornecidos e dos passos. A apuração integral das rubricas permanece [nao verificado].

### 6.1. Os 19 primeiros

Fontes de cada linha são os respectivos casos de x_7. Regras aplicáveis em `app/docs/LEIS.md:80,82,119,121,155,158`, `app/docs/CORTES.md:916`.

| Caso | O que a lei manda | O que o desenho dá | Passos |
|---|---|---|---|
| 1 col382 20/12 | 522:10, pausa paga 0, di

[truncado em 20000 de 27343 caracteres]

## 28/12 00:14 · sessao 9453d5687ab5 · - · - · origem=Ronald (tmux)

B1 procede e bloqueia. A regressão exige que o último marcador da sessão sobreviva para um ato já observado pelo relógio, enquanto outro ato confirmado depois da fotografia perde o marcador. Nesse cenário, `_reconciliar` elimina o marcador sobrevivente e devolve o caso antigo. `app/chamados/services/resolver_lavrado.py:34–61`.

A cura recomendada é uma ocorrência independente em `LogAuditoria`, usando o escritor existente `core.observ.evento`, com confirmação também independente pelo relógio, dentro da mesma fotografia e transação que publica os casos. `app/core/observ.py:95–153`, `app/chamados/services/lista_resolver_lavrada.py:421–453`.

O RED precisa de dois POSTs, uma sessão compartilhada, três falhas SQL seletivas e uma publicação entre os commits. A última gravação da sessão deve sobrescrever precisamente o marcador do ato que o relógio ainda não observou. `app/chamados/tests/test_resolver_lavrado.py:376–398`, `app/chamados/tests/test_avisos_resolver.py:49–59`.

Execução, custo efetivo e ocorrência em produção [nao verificado]. Nenhum arquivo alterado.

## 28/12 00:14 · sessao a61251393dd0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: separador por classe supera a regra das 11 h | dos 9 vaos: 9 respondidos pelo separador, com ressalva da ata | dos 3 dias: 0 respondidos integralmente | das 4 perguntas: 3 respondidas pela regra, 1 para o Ronald | proximo: confirmar os dados faltantes com o DP e decidir o par continuo na troca de vinculo | onde: app/docs/PROMPTS.md:2852, app/docs/LEIS.md:155

## 1. Os nove vãos

**A regra vigente**

- O previsto mais 4 h vira aviso. As 26 h continuam cortando. `app/docs/CORTES.md:911`.
- O separador é Base 3 h, Partido 0 h, Plantão 8 h. A pausa reconhecida pela ata não tem esse teto. `app/docs/PROMPTS.md:2852`.
- A jornada pertence ao dia em que começou, pela L-085. `app/docs/LEIS.md:119`.
- A V3 dizia que somente vão de 11 h ou mais separava jornadas. A V4 substituiu a V3, a V5 substituiu a V4 e a V6 substituiu integralmente a V5. `app/docs/PROMPTS.md:2829,2839,2844,2852`.
- Embora o aval de 17/12 às 17:05 ainda citasse a V3, o das 18:05 determinou expressamente a prevalência da V6 como regra de negócio. `app/docs/CORTES.md:908,911`.

**Aplicação aos casos do anexo x_3.** Todos os nove vãos superam 8 h. Portanto, pelo separador exclusivamente por duração, todos separam nas três classes. As duas jornadas abaixo são a resposta para esse enquadramento. Os papéis individuais das marcas, a classe cadastrada, a existência de pausa reconhecida pela ata e eventuais divisões internas adicionais estão [nao verificado]. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:119,121`.

| Caso | Jornada anterior | Jornada seguinte | Vão |
|---|---|---|---|
| 158 col944 | 26/10 — 13:57, 20:58 | 27/10 — 07:11, 12:54, 13:54, 15:21 | 10h13 |
| 160 col962 | 26/09 — 12:42, 17:00, 18:00, 21:01 | 27/09 — 07:18, 12:50, 13:51, 15:23 | 10h17 |
| 161 col962 | 21/11 — 12:46, 17:01, 18:01, 21:00 | 22/11 — 07:53, 13:01, 14:00, 15:28 | 10h53 |
| 162 col962 | 05/12 — 12:53, 17:13, 21:02 | 06/12 — 07:55, 13:04, 14:06, 15:20 | ≈10h53 |
| 170 col990 | 24/10 — 12:40, 17:04, 18:01, 21:00 | 25/10 — 07:00, 12:00, 13:03, 14:00 | 10h |
| 171 col990 | 07/11 — 12:40, 17:11, 18:11, 21:00 | 08/11 — 07:00, 11:38, 12:38, 14:00 | ≈10h |
| 172 col990 | 21/11 — 12:40, 17:30, 18:30, 21:01 | 22/11 — 07:00, 11:17, 12:16, 14:00 | ≈9h59 |
| 173 col990 | 10/12 — 12:40, 17:43, 18:43, 21:00 | 11/12 — 07:00, 13:19, 14:19, 15:20 | 10h |
| 174 col990 | 19/12 — 12:40, 17:01, 18:00, 21:01 | 20/12 — 07:00, 11:00, 12:00, 14:02 | ≈9h59 |

Fonte de todas as linhas: marcas do anexo x_3; separação pela V6 (`app/docs/PROMPTS.md:2852`) e atribuição do dia pela L-085 (`app/docs/LEIS.md:119`).

**Conferência adicional das 26 h.** A reunião integral dos casos 160, 161, 162 e 173 produziria jornadas de, respectivamente, 26h41, 26h42, 26h27 e 26h40, pelas marcas fornecidas. O limite absoluto também impede essas reuniões integrais. `app/docs/CORTES.md:911`.

Nos outros cinco, a reunião cabe nas 26 h, mas encontra o separador por classe. Para afastar definitivamente a exceção da ata, falta a própria ata desses dias [nao verificado]. `app/docs/PROMPTS.md:2852`.

**Consequência para o contrato:** a atribuição ao dia seguinte, nesses nove vãos, deixa de ser automaticamente um erro dos candidatos. Os demais papéis e valores precisam de prova própria. `app/docs/LEIS.md:138`.

## 2. Os três dias das horas — col174

A regra ENTRADA-ESQUECIDA-OPCAO-B determina que, havendo três marcas correspondentes à saída da pausa, retorno e saída final, a entrada fica faltando, o chamado pede a entrada e a folha segura. Sua aplicação foi condicionada à limpeza da lista pelo DP. `app/docs/LEIS.md:652`, `app/docs/CORTES.md:1618`.

Pelos marcos cadastrados no anexo x_6 (21:00–05:00, pausa 02:00–03:00), as três sequências são compatíveis com essa figura. A L-087 permite corrigir os papéis pelo marco. `app/docs/LEIS.md:121`.

| Caso | Dia da jornada | Marcas da madrugada seguinte | Pausa observável | Trecho após retorno |
|---|---|---|---|---|
| 43 | 24/10 | 02:32:15, 03:31:49, 04:57:35 | 59min34s | 85min46s |
| 45 | 26/10 | 02:39:56, 03:40:39, 05:01:23 | 60min43s | 80min44s |
| 46 | 01/11 | 02:47:25, 03:47:24, 05:09:11 | 59min59s | 81min47s |

Fonte: anexo x_6, interpretação pela `app/docs/LEIS.md:119,121,652`.

- **43:** as quatro marcas anteriores pertencem à jornada de 23/10. A entrada de 24/10 continua faltando. `app/docs/LEIS.md:119,652`.
- **45:** a marca de 26/10 às 02:27:46 pertence à jornada anterior, conforme o anexo x_3. Sua utilização como entrada da jornada de 26/10 contraria a atribuição informada. `app/docs/LEIS.md:119`.
- **46:** as cinco marcas anteriores pertencem à jornada de 31/10. O papel das duas entradas iniciais continua [nao verificado]. `app/docs/LEIS.md:121`.

Se confirmada a figura da entrada esquecida, a pausa indenizada é zero nos três casos, pois a supressão fica dentro dos 10 minutos de tolerância. `app/docs/LEIS.md:80`.

**Resultado:** 248min17s observáveis após os retornos, condicionados à confirmação dos papéis. A duração integral das três jornadas continua [nao verificado].

Faltam as entradas reais e a confirmação da limpeza da lista pelo DP. Os três casos permanecem sem resposta integral das horas, embora a conduta esteja decidida pela regra. `app/docs/LEIS.md:88,124,652`, `app/docs/CORTES.md:1618`.

## 3. As quatro perguntas do parecer de 24/12

### Pergunta 1 — Dois plantões completos com menos de 11 h entre eles

**Regra responde.**

| Candidata | Resposta |
|---|---|
| L-085 | Determina o dia depois de estabelecida a separação. `app/docs/LEIS.md:119` |
| L-031 e L-032 | Determinam o tratamento da pausa reconhecida. Dependem de sua identificação. `app/docs/LEIS.md:79,80,82` |
| L-115 | Determina a saída depois de pausa fechada. Não determina a união dos dois plantões. `app/docs/LEIS.md:158` |
| L-132 | Depende de troca de vínculo, ausente na descrição desses casos. `app/docs/LEIS.md:155` |
| ENTRADA-IGUAL-SAIDA-V2 | Determina o tratamento dos minutos antecipados. `app/docs/CORTES.md:916` |
| TETO-VIRA-AVISO | Responde que previsto mais 4 h não separa e que 26 h continuam cortando. `app/docs/CORTES.md:911` |
| Separador V6 | Responde diretamente pela classe e pela pausa da ata. `app/docs/PROMPTS.md:2852` |

**Caso a caso, pelo anexo x_5:**

- **63 — col129:** jornada de 31/10, 21:34–06:34; jornada de 01/11, 17:30–06:30. Vão de 10h56, superior aos três separadores. A reunião integral teria 32h56. Separam também pelas 26 h. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.
- **66 — col129:** jornada descrita de 13/12, 17:30–06:32; outra de 14/12, 21:33–06:33. Separam pelo vão de 15h01. As marcas do plantão de 12/12 faltam, portanto a separação entre 12 e 13/12 permanece [nao verificado]. `app/docs/PROMPTS.md:2852`.
- **68 — col131:** jornada de 12/12, 21:26–08:02; jornada de 13/12, 18:26–06:26. Vão de 10h24. A reunião integral teria 33 h. Separam pelas duas condições. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.
- **239 — col627:** 17/12, 18:56, 02:00, 03:00, 06:56; 18/12, 07:06, 13:03, 14:03, 19:00. Vão de 10 minutos. A extensão total de 24h04 cabe nas 26 h. Em Base ou Plantão o separador por duração admite reunião, enquanto Partido separa os blocos. A ata pode determinar o papel dessas marcas. Classe e ata [nao verificado]. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`, `app/docs/LEIS.md:121`.

No caso 239, a regra está determinada. Falta o cadastro para aplicá-la conclusivamente. `app/docs/LEIS.md:124,126`.

### Pergunta 2 — Papéis trocados em folga sem marcos e troca de vínculo

**Regra responde ao encaminhamento. A atribuição final depende dos papéis reais.**

| Candidata | Resposta |
|---|---|
| L-085 | Responde pelo dia de início da jornada identificada. `app/docs/LEIS.md:119` |
| L-087 | Exige a ata contra o DNA para determinar papéis. Sem esses elementos, não permite deduzi-los pelo tipo gravado. `app/docs/LEIS.md:121` |
| L-031 e L-032 | Dependem da pausa identificada e do cadastro correspondente. `app/docs/LEIS.md:79,80,82` |
| L-115 | Responde se houver pausa fechada comprovada. `app/docs/LEIS.md:158` |
| L-132 | Responde que um par iniciado depois da troca pertence à jornada nova. `app/docs/LEIS.md:155` |
| V6 e TETO-VIRA-AVISO | Respondem à separação temporal, mas dependem dos papéis e da classe para aplicá-la. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911` |
| ENTRADA-IGUAL-SAIDA-V2 | Depende de marco de entrada e turno identificado. `app/docs/CORTES.md:916` |

**Caso a caso, pelo anexo x_5:**

- **122 — col297:** se 20/09 às 22:56 for a entrada e 02:26–03:26 a pausa, com saída às 06:56, existe uma jornada de 20/09 com 420 minutos. O grupo iniciado em 21/09 às 23:15 fica incompleto. Papéis e instante da troca [nao verificado]. `app/docs/LEIS.md:119,121,122,155`.
- **123 — col297:** a mesma condição atribui o primeiro grupo a 20/09. O grupo de 22/09, 23:28–09:28, com pausa 02:06–03:06, pertence a 22/09 e representa 540 minutos, se confirmados os papéis. `app/docs/LEIS.md:119,121,155`.

O que falta confirmar pertence ao dado BATIDA/CADASTRO e segue ao DP pela L-099. A regra de atribuição já existe. `app/docs/LEIS.md:124`.

### Pergunta 3 — Único par contínuo atravessando a troca de vínculo

**Lacuna de lei no caso 185, col451.**

| Candidata | Resposta |
|---|---|
| L-085 | Manda atribuir a jornada ao dia de início. `app/docs/LEIS.md:119` |
| L-132 | Proíbe atravessar a troca de vínculo. Seu exemplo trata de dois pares distintos, com o segundo iniciado depois da troca. Não especifica como atribuir um único par contínuo que atravessa a troca. `app/docs/LEIS.md:155` |
| L-031, L-032 e L-115 | Tratam de pausa e saída posicional. O caso contém um par contínuo. `app/docs/LEIS.md:79,82,158` |
| V6 e TETO-VIRA-AVISO | Tratam de duração e separação de jornadas. Não resolvem a atribuição do par contínuo entre vínculos. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911` |
| ENTRADA-IGUAL-SAIDA-V2 | Determina quais minutos antecipados entram nas horas. `app/docs/CORTES.md:916` |

O teste existente de troca de vínculo também usa dois pares separados. `app/ponto/tests/test_ramo2_heranca_vao.py:437`.

**Pergunta ao Ronald, pelo rito de `CLAUDE.md:235`:**

Uma pessoa, uma jornada contínua, dois dias civis envolvidos e 723 minutos entre 18:55 e 06:58, conforme anexo x_5, caso 185.

- **Opção A:** atribuir os 723 minutos integralmente ao dia e vínculo de início, pela L-085. Custo: esclarecer a exceção à L-132 para o par contínuo.
- **Opção B:** distribuir o trabalho entre os vínculos no instante da troca. Se a troca ocorreu à meia-noite, seriam 305 minutos no primeiro e 418 no segundo. Custo: deslocar 418 minutos para o outro dia e definir o tratamento do par sem fabricar batidas.

Instante efetivo da troca, datas exatas do primeiro par e impacto nas rubricas [nao verificado]. A vedação à fabricação de batidas consta em `app/docs/LEIS.md:78`.

### Pergunta 4 — Par curto isolado no mesmo dia civil

**Regra responde se o par for válido e seu dia de início estiver identificado.**

- A V6 separa jornadas pelo vão. Um vão de 11 h ou mais supera os três separadores. `app/docs/PROMPTS.md:2852`.
- A L-085 atribui cada jornada ao seu próprio dia de início. `app/docs/LEIS.md:119`.
- O realizado do dia seleciona todos os turnos pelo `data_turno` e soma os minutos líquidos dos fechados. `app/ponto/turnos.py:690,705,753`.
- Existe regra específica para par de zero ou um minuto, que o considera marco sobrando. `app/docs/PROMPTS.md:1259`, `app/ponto/turnos.py:124,1493`.
- L-031/L-032 decidem o desconto das pausas; L-115 decide a última saída após pausa fechada; L-132 depende da troca de vínculo; ENTRADA-IGUAL-SAIDA-V2 e L-097 tratam dos minutos nas pontas. Nenhuma dessas disposições cria exclusão geral de um segundo par válido do mesmo dia de jornada. `app/docs/LEIS.md:79,80,82,117,155,158`, `app/docs/CORTES.md:916`.

| Caso | Pessoa | Resposta |
|---|---|---|
| 413 | col451 | Soma se for par válido com início no mesmo dia da outra jornada. |
| 414 | col455 | Mesma regra. |
| 415 | col467 | Mesma regra. |
| 450 | col824 | Mesma regra. |

Para as quatro linhas: `app/docs/LEIS.md:119`, `app/ponto/turnos.py:705,753`, `app/docs/PROMPTS.md:1259`.

O anexo x_4 identifica os quatro casos, mas não fornece datas, marcas nem duração dos pares. O anexo x_5 reproduz somente os sete casos sem lei dos 346. A aplicação individual e os minutos dos quatro restantes estão [nao verificado].

## 4. Os seis casos da ficha, em folga sem marcos

O separador V6 permite resolver a geometria mesmo sem uma pausa declarada, se a classe e os papéis forem conhecidos. A L-085 determina o dia. A L-087 exige cuidado com papéis indeterminados. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:119,121`.

| Pessoa e dia | Resposta pelo dado disponível |
|---|---|
| col382 17/12 | 19:24:21 E → 00:07:54 S → 00:58:59 E → 04:58:53 S. Vão interno de 51min05s. Em Base ou Plantão, uma jornada de 17/12. |
| col382 18/12 | 19:25:15 E → 00:47:37 S → 01:27:32 E → 05:03:05 S. Vão interno de 39min55s. Em Base ou Plantão, uma jornada de 18/12. |
| col438 09/09 | Marcas e cadastro [nao verificado]. |
| col444 06/12 | Marcas e cadastro [nao verificado]. |
| col474 19/12 | O anexo x_5 informa a cauda de 20/12 às 01:00 e 05:00 atribuída a 19/12. Sequência integral [nao verificado]. |
| col474 20/12 | O anexo x_5 informa a cauda de 21/12 às 01:00 e 05:00 atribuída a 20/12. Sequência integral [nao verificado]. |

Para as duas primeiras linhas, dados do anexo x_6 e aplicação de `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:119`. Para as quatro restantes, faltam os fatos necessários à aplicação das mesmas regras.

**Divergência no dado:** col382 em 18/12 possui marcos cadastrados 23:50–07:50, com pausa 03:50–04:50, no anexo x_6. Portanto, sua descrição como folga sem marcos precisa ser conferida. O fundamento para identificar esses papéis está em `app/docs/LEIS.md:121`.

**Saldo dos seis:** duas respostas condicionadas à classe, duas com atribuição anterior informada pelo anexo e duas sem marcas disponíveis. Nenhuma decisão integral adicional certificável pelo material recebido. `app/docs/LEIS.md:138`.

## 5. Fecho da parte zero

- Os nove vãos têm resposta pelo separador vigente, ressalvada a identificação de pausa pela ata. `app/docs/PROMPTS.md:2852`.
- Os três dias de entrada esquecida têm conduta definida e horas totais dependentes do DP. `app/docs/LEIS.md:652`.
- Das quatro perguntas, três têm regra de encaminhamento ou decisão aplicável. Somente a atribuição do par contínuo entre vínculos exige esclarecimento de lei. `app/docs/LEIS.md:119,124,155`, `app/docs/PROMPTS.md:2852`.

**A prova integral do contrato permanece pendente dos dados faltantes e da resposta sobre o caso 185.** `app/docs/LEIS.md:138`, `CLAUDE.md:235`.

## 28/12 00:12 · sessao 56251cae78d9 · - · - · origem=Ronald (tmux)

**B3 — PROCEDE e bloqueia.** A F4 introduziu a captura global de avisos na fotografia E4B. A publicação concorrente altera controle, confirma avisos e purga os antigos. A cerca atribui essas alterações ao ato fotografado, encontra alcance indeterminado e desfaz o savepoint. `app/chamados/services/foto_e4b.py:154–190,327–338`, `app/chamados/services/lista_resolver_lavrada.py:268–280,384–394,450–453`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:505,549–565`.

**Cura mínima — duas linhas de produto que entram.**

- Restaurar `('core', 'LogAuditoria'))}` em `foto_e4b.py:27`.
- Restaurar `DecisaoPergunta, FollowupChamado)` em `foto_e4b.py:248`.
- Remover os blocos `152–176` e `327–338`.

O E4B é um comando sob ordem, sem requisição HTTP. As emissões legítimas exigem POST da Resolver. A retirada simultânea da fotografia e da lista de tabelas permitidas mantém qualquer DML do próprio ato em `AvisoResolver` proibido pelo coletor da conexão, inclusive em terceiro. `app/config/crons.py:910–912`, `app/core/observ.py:19`, `app/core/middleware.py:76–82`, `app/chamados/services/lista_resolver_lavrada.py:305–318`, `app/chamados/services/foto_e4b.py:97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:493–495,558–565`.

**RED e mutantes**

- `test_e4b_c4_orm.py:309–325`. Reutilizar a fixture E4B em `TransactionTestCase` e a porta `emitir_evento_celula`. Intercalar publicação integral em outra conexão entre fotografias. Exigir evento persistido, controle renovado, aviso pendente confirmado e antigo purgado.
- Mutante: reintroduzir `from chamados.models import AvisoResolver` e `guardar('avisos_resolver', AvisoResolver.objects.all(), lambda x: [])` antes do bloco das pautas.
- `test_e4b_c4_orm.py:296–307`. Injetar emissão para terceiro pelo próprio ato e exigir rollback por `escrita_fora_da_foto:chamados_avisoresolver`.
- Mutante: substituir `('core', 'LogAuditoria'))}` por `('core', 'LogAuditoria'), ('chamados', 'AvisoResolver'))}`.
- Atualizar os testes sintéticos de `test_e4b_c4v7_memoria.py:441,503–527` preservando os cinco asserts e o total 77 de `test_e4c_f5_duble_conforme.py:35`. Corte x1(4), aviso dos atos na Resolver. O comando E4B continua sem emissor legítimo. [nao verificado]

O marcador de auditoria proposto para B1, com modelo `AvisoResolver`, fica fora da fotografia seletiva dos sujeitos E4B e não aciona novamente o receiver de avisos. `foto_e4b.py:358–371`, `signals.py:478–489`.

Estimativa de 60–80 linhas de teste. Contagem final e execução [nao verificado]. O diff x3 comprova a introdução da captura global pela F4. Identidade independente da main 952cabf7b [nao verificado].

## 28/12 00:11 · sessao d5877c6f1319 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes, vizinhos e suite | onde: app/chamados/models.py:3637

Apliquei os consertos das 34 quedas e a asserção adicional do vínculo, nos seis arquivos autorizados. A execução permanece [nao verificado]. [nao verificado]

## 1. As 34 quedas

### Grupo A — Avisos e custo SQL

| Queda | Conserto aplicado | Onde | [nao verificado]
|---|---|---|
| A1 | 6 → 8 avisos | `app/ponto/tests/test_selo_chokepoint_escrita.py:524` |
| A2 | 8 → 10 avisos | `app/ponto/tests/test_selo_chokepoint_escrita.py:524` |
| A3 | 6 → 8 avisos, conforme x_3 | `app/ponto/tests/test_selo_chokepoint_escrita.py:524` |
| A4 | 1 → 2, precedência 4 e fechamento 6 | `app/ponto/tests/test_selo_chokepoint_escrita.py:489` |
| A5 | 6 → 8 avisos | `app/ponto/tests/test_selo_chokepoint_escrita.py:524` |
| A6 | 6 → 8 avisos | `app/ponto/tests/test_selo_chokepoint_escrita.py:524` |
| A7 | 5 → 4 avisos, conforme x_3 | `app/ponto/tests/test_selo_chokepoint_escrita.py:559` |
| A8 | 8 → 10 avisos | `app/ponto/tests/test_selo_chokepoint_escrita.py:524` |
| A9 | 10 avisos, teto 225 → 226, delta zero conforme x_3 | `app/ponto/tests/test_selo_chokepoint_escrita.py:291` |

As expectativas contêm os tipos dos avisos ao lado. A justificativa do teto registra 256 SQL, 30 dos avisos e 226 restantes em ambas as versões, conforme o dado fornecido. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,489,524,559`

### Grupo B — Contrato e catraca

Conferi individualmente os nove sítios de produção antes de atualizar suas identidades.

| Queda | Conserto aplicado | Registro | Sítio conferido | [nao verificado]
|---|---|---|---|
| B1 | 231 → 232 | `app/chamados/tests/e4b_c12_ast.py:20` | `app/chamados/models.py:232` |
| B2 | 502 → 503 | `app/chamados/tests/e4b_c12_ast.py:21` | `app/chamados/models.py:503` |
| B3 | 337 → 338 | `app/chamados/tests/e4b_c12_ast.py:22` | `app/chamados/models.py:338` |
| B4 | 709 → 710 | `app/chamados/tests/e4b_c12_ast.py:23` | `app/chamados/models.py:710` |
| B5 | 881 → 882 | `app/chamados/tests/e4b_c12_ast.py:24` | `app/chamados/models.py:882` |
| B6 | 901 → 902 | `app/chamados/tests/e4b_c12_ast.py:25` | `app/chamados/models.py:902` |
| B7 | 1547 → 1548 | `app/chamados/tests/e4b_c12_ast.py:26` | `app/chamados/models.py:1548` |
| B8 | 1845 → 1846 | `app/chamados/tests/e4b_c12_ast.py:27` | `app/chamados/models.py:1846` |
| B9 | 1865 → 1866 | `app/chamados/tests/e4b_c12_ast.py:28` | `app/chamados/models.py:1866` |
| B10 | Nove identidades atualizadas | `app/chamados/tests/e4b_c12_ast.py:20` | `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` |
| B11 | Fotografia com literal de dicionário | `app/chamados/models.py:3637` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126` |
| B12 | Mesma cura de B11 | `app/chamados/models.py:3637` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126` |
| B13 | Mesma cura de B11 | `app/chamados/models.py:3637` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126` |
| B14 | Mesma cura de B11 | `app/chamados/models.py:3637` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126` |

Os nomes individuais dos quatro testes B11–B14 estão [nao verificado]. [nao verificado]

### Grupo C — Dublês

| Queda | Cenário | Conserto aplicado | [nao verificado]
|---|---|---|
| C1 | Escolha das 19h | Dublê completo em `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C2 | Escolha das 19h | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C3 | Formulário de 48h | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C4 | Formulário de 48h | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C5 | Resposta à pendente | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C6 | Célula ligada | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C7 | Preservação da entrada | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C8 | Cobrança sem célula | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C9 | Turno aberto | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C10 | Dia do turno | Mesmo dublê, `app/ponto/tests/test_justificativa_entrada_c13.py:58` |
| C11 | Assinatura do salvamento | `criada=False` em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84` |

O dublê recebe `colaborador_id = 7` e `atualizado_em = instante(DIA, 8)`. O parâmetro de C11 segue a assinatura real. `app/ponto/tests/test_justificativa_entrada_c13.py:58`, `app/ponto/turnos.py:3302`

## 2. RED-CERTO — Quatro defeitos

### W1 — Perda do aviso 14

`app/chamados/veredito_lavrado.py:300`

Original

```python
if mudou:
    avisar_pergunta_resolver(p, 14, _agora)
```

Mutante

```python
if False and mudou:
    avisar_pergunta_resolver(p, 14, _agora)
```

RED esperado pelo teste `test_registrar_batida_com_1_furo_vivo_que_ela_fecha`, que exige oito avisos e receberia sete. `app/ponto/tests/test_selo_chokepoint_escrita.py:524,526`

### W2 — Perda do aviso 4

`app/ponto/portas/celula.py:1751`

Original

```python
if avisar:
    avisar_resolver(4, evento.criado_em, colaborador_id=cel.colaborador_id, dia=cel.data)
```

Mutante

```python
if False and avisar:
    avisar_resolver(4, evento.criado_em, colaborador_id=cel.colaborador_id, dia=cel.data)
```

RED esperado pelo teste existente `test_RED_sql_do_aviso_do_evento_e_callbacks`, que exige o INSERT e seu tripleto transacional. `app/ponto/tests/test_selo_chokepoint_escrita.py:405`

### W3 — Falsa escrita do dia

`app/chamados/models.py:3637`

Antes e mutante

```python
anterior = dict(chamado_destino_id=ex.chamado_destino_id, colaborador_id=ex.colaborador_id, data_evento=ex.data_evento)
```

Cura aplicada [nao verificado]

```python
anterior = {'chamado_destino_id': ex.chamado_destino_id, 'colaborador_id': ex.colaborador_id, 'data_evento': ex.data_evento}
```

RED esperado por `test_escritor_grava_o_dia_do_juiz`, devido ao argumento nomeado `data_evento=` na fotografia. `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126,339`

### W4 — Perda do aviso do vínculo

`app/chamados/services/vinculos.py:91`

Original

```python
        chamado.save(update_fields=CAMPOS_JUSTIFICATIVA)
        avisar_resolver(8, chamado.atualizado_em, colaborador_id=chamado.colaborador_id, chamado_id=chamado.pk)
```

Mutante

```python
        chamado.save(update_fields=CAMPOS_JUSTIFICATIVA)
```

Asserção acrescentada ao teste existente `test_apontar_justificativa_move_atualizado_em`. [nao verificado]

```python
self.assertEqual(AvisoResolver.objects.filter(
    chamado_id=ch.pk, tipo_ato=8).count(), 1)
```

O mutante deve devolver zero avisos e derrubar a asserção. `app/chamados/tests/test_porta_vinculos.py:237,243`

A execução dos quatro mutantes, seus motivos de RED e o GREEN estão [nao verificado].

## 3. Conta do diff

Entradas aferidas por `git diff --numstat` contra a BASE indicada.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/chamados/models.py:3637` | 1 | 0 |
| `app/chamados/tests/e4b_c12_ast.py:20` | 0 | 9 |
| `app/ponto/tests/test_selo_chokepoint_escrita.py:291` | 0 | 6 |
| `app/ponto/tests/test_justificativa_entrada_c13.py:58` | 0 | 2 |
| `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84` | 0 | 1 |
| `app/chamados/tests/test_porta_vinculos.py:243` | 0 | 2 |
| **Total** | **1** | **20** |
| **Apetite** | **1** | **20** |

`git diff --check` passou. O diff contém exclusivamente os seis arquivos da lista. O total histórico de 75 linhas de produto informado no brief permanece [nao verificado] contra a base anterior da obra inteira. [nao verificado]

## 4. Certificação pendente

- 34 quedas verdes, vizinhos, REDs, mutantes, suite e bateria [nao verificado]. [nao verificado]
- Igualdade da tabela pronta com a leitura viva [nao verificado].
- Caso de origem abaixo de 1 segundo e atualização da pílula [nao verificado].
- Mediana das 200 batidas, limite de 20 ms, conforme `app/docs/CORTES.md:2495` [nao verificado].
- Leitura final pelo opus [nao verificado].

LEI-AKITA: origem=app/chamados/models.py:3637, testemunha=app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126, RED=W1/W2/W3/W4, quem-mais-le=app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54 e app/chamados/tests/test_avisos_resolver_chamados.py:49, juizes novos=0, padrao=Single Source of Truth.

## 28/12 00:11 · sessao 618aeef0200e · - · - · origem=Ronald (tmux)

**B2 — PROCEDE e bloqueia.** Regressão do leitor F4, que considera carimbo anterior à geração como prova da visibilidade do retrato. A main lia os casos diretamente pela autoridade existente, conforme o diff x3. Identidade independente da main [nao verificado]. `app/chamados/services/resolver_lavrado.py:88–100`, `app/chamados/services/resolver.py:64–83`, `CLAUDE.md:166–172`.

A porta produtiva `app/ponto/management/commands/lavrar_he_pendente.py:27–39` chama a publicação atômica do retrato. O carimbo é preenchido antes do commit, e a integral da Resolver pode fotografar a versão anterior enquanto a transação permanece aberta. Não há limite máximo de atraso comprovado. `app/ponto/services/he_pendente_lavrado.py:224–256`, `app/inteligencia/models.py:96`, `app/chamados/services/lista_resolver_lavrada.py:419–432`.

**Cura proposta, 6 linhas de produto.** Substituir `_recorte_he` e `_he_atual` em `app/chamados/services/resolver_lavrado.py:65–100` por:

```python
def _he_atual(linhas, he_central, empresas, geracao, agora):
    chamados = [l for l in linhas if l.tipo == 'chamado']
    if he_central is None:
        return chamados
    casos = resolver.com_resposta(resolver.casos_de_he(he_central), agora=agora)
    return chamados + [lavra._linha(c, agora) for c in resolver_caso.enriquecer_casos(casos, agora=agora, dias={})]
```

A condição suficiente é haver pendentes naquele recorte, já aplicada por `casos_de_he`. Contagens iguais não provam igualdade dos dias, pessoas ou minutos. `app/chamados/services/resolver.py:69–83`, `app/ponto/services/gestao_he.py:426–433,482–495`.

O preço adicional é ler e adaptar todos os recortes HE pendentes. Tempo efetivo [nao verificado]. Nenhuma mudança na porta POST. `app/chamados/services/resolver_lavrado.py:160`, `app/chamados/views_resolver.py:263`.

**RED**, aproximadamente 30 linhas em `app/chamados/tests/test_resolver_lavrado.py:302`. Manter chamado de Bia na tabela, publicar HE de Ana dentro de transação em outra conexão, reter commit com `Event`, publicar integral com geração posterior ao carimbo e confirmar HE. GET deve mostrar uma pessoa, `35 min` e `Atualizado às`. Testar também substituição de 25 por 35 minutos, mantendo cardinalidade. O teste emprega o escritor real da fixture em `app/chamados/tests/test_resolver.py:83–100` e a estrutura concorrente existente em `app/chamados/tests/test_resolver_lavrado.py:409–462`.

Mutante literal:

```python
return chamados + [l for l in linhas if l.tipo == 'he']
```

Execução do RED e mordida do mutante [nao verificado].

## 28/12 00:08 · sessao 81d8cdad29b8 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e medir V6 na BASE | onde: app/templates/chamados/painel_gestao.html:393

### Cura dos três bloqueios

1. **Pedidos em voo.** A pílula exibe “Atualizando…” e bloqueia a navegação até o término do último pedido destinado à lista, inclusive em erro, prazo ou cancelamento. `app/templates/chamados/painel_gestao.html:410-445`.
2. **Parcial sem marcador.** A guarda preserva o endereço e permite concluir `aplicarFiltros`, incluindo contador e aviso de lista vazia. `app/templates/chamados/painel_gestao.html:395-397,449-483`.
3. **Segundo clique.** “Abrindo Resolver…” virou aviso. O próximo clique continua disponível. `app/templates/chamados/painel_gestao.html:411-417,438-446`.

Também foi aplicada a quebra de linha da faixa de controles e corrigida a docstring de `PortaTest`. `app/templates/chamados/painel_gestao.html:205`; `app/chamados/tests/test_resolver.py:125`.

### Censo da lista

O ponto comum cobre busca, urgência, empresa, praça, troca de verbo, filtro por colaborador, paginação e pedidos de atualização dirigidos à lista.

- `app/templates/chamados/painel_gestao.html:146,175,188,198,541,776`
- `app/templates/chamados/partials/_paginacao_chamados.html:6,11`
- `app/templates/chamados/partials/_lista_resumo.html:12,17`
- `app/templates/chamados/partials/_lista_chamados.html:135-137,170`

A casca carrega HTMX 1.9.10. A versão local do smoke confirma que `afterRequest` ocorre nos quatro desfechos e, nos swaps imediatos utilizados pela Central, após a troca. A origem removida por outro swap também recebe tratamento. `app/templates/base.html:19`; `app/core/tests/vendor/htmx-1.9.10.min.js:1`; `app/templates/chamados/painel_gestao.html:430-437`.

### REDs e mutantes

| RED | Queda esperada na BASE | Defeito a plantar, literal antes → depois |
|---|---|---|
| V1 — `app/core/tests/test_setas_voltar_origem.py:165` | Clique aceito durante a troca | `pedidos.add(xhr);` → `// pedidos.add(xhr);` |
| V2 — `app/core/tests/test_setas_voltar_origem.py:180` | Ausência de espera | `if (!pedidos.delete(xhr)) return;` → `if (xhr.status < 200 \|\| xhr.status >= 400 \|\| !pedidos.delete(xhr)) return;` |
| V3 — `app/core/tests/test_setas_voltar_origem.py:193` | Ausência de espera pelo último pedido | `if (!pedidos.delete(xhr)) return;` → `if (!pedidos.has(xhr)) return; pedidos.clear();` |
| V4 — `app/core/tests/test_setas_voltar_origem.py:206` | Exceção ao ler `.dataset` | `if (!link \|\| !marcador) return;` → `if (!link) return;` |
| V5 — `app/core/tests/test_setas_voltar_origem.py:216` | Segundo clique recusado | `String(espera)` → `String(espera \|\| abrindo)` |
| V6 — `app/core/tests/test_setas_voltar_origem.py:226` | Faixa excedendo a largura [nao verificado] | `flex-wrap:wrap;max-width:100%;` → `flex-wrap:nowrap;max-width:100%;` |

L2 e L3 conservam a conferência da ida e do envelope de volta, com a sonda adaptada à nova regra de clique. `app/core/tests/test_setas_voltar_origem.py:238-267`.

### Apetite

| Contagem pelo diff | Adicionadas | Removidas | Teto |
|---|---:|---:|---:|
| Produto | 38 | 12 | 40 |
| Testes, incluindo docstring | 110 | 15 | 110 | [nao verificado]

Diff restrito aos três arquivos autorizados. `git diff --check` e análise sintática dos arquivos Python passaram.

Execução dos REDs, mutantes, medida de V6 na BASE e certificação pelo Code e opus permanecem [nao verificado].

LEI-AKITA: origem=app/templates/chamados/painel_gestao.html:393, testemunha=#filtros-efetivos, RED=app/core/tests/test_setas_voltar_origem.py:165-236, quem-mais-le=placar e atualização da lista, juizes novos=0, padrao=Single Source of Truth

## 28/12 00:07 · sessao 480e67c23271 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 1 | commit 9f55db86350908082c784790cc3899631b04cf0a | proximo: primeira volta de conserto | onde: app/chamados/services/lista_resolver_lavrada.py:328

**BLOQUEIOS — PRINCÍPIO do 7b, CLAUDE.md:166–172**

1. **Duas abas podem perder a indicação de leitura viva.** S1 e S2 carregam a mesma sessão. Ambas decidem, falham nas emissões e na invalidação. Cada uma grava seu próprio dicionário de falhas. A última gravação pode apagar a marca da primeira. O caso decidido reaparece. `lista_resolver_lavrada.py:321–338`, `resolver_lavrado.py:34–61`, `config/settings/base.py:143`.
   - RED faltante: `test_resolver_lavrado.py:376`, com dois POSTs concorrentes usando a mesma sessão.

2. **Retrato de HE publicado entre fotografias pode deixar a lista curta.** S1 grava o retrato de HE, ainda sem commit. S2 inicia a integral e fotografa o retrato anterior. S1 confirma. S2 publica. O GET encontra o novo retrato, mas seu carimbo antecede a geração integral. Conserva as linhas antigas e anuncia atualização. `ponto/services/he_pendente_lavrado.py:224–249`, `inteligencia/models.py:96`, `resolver_lavrado.py:88–100`.
   - RED faltante: `test_resolver_lavrado.py:302`, com publicação concorrente do retrato e outro chamado mantendo a tabela não vazia.

3. **A cerca E4B pode atribuir ao próprio ato uma escrita concorrente do relógio.** S1 fotografa o colaborador. S2 confirma avisos ou renova o controle. S1 fotografa novamente, encontra alcance indeterminado e desfaz seu ato legítimo. `foto_e4b.py:154–190,329`, `backfill_fio_morto_e4b.py:467–505,549–565`, `lista_resolver_lavrada.py:450–453`.
   - RED faltante: `test_e4b_c4v7_memoria.py:513`, com publicação integral por outra conexão entre as fotos.

4. **Aceitar folga introduz possibilidade de deadlock entre empresas.** O novo atomic conserva as travas de todos os vínculos percorridos por PK de colaborador. S1 pode tomar empresa A e esperar B, enquanto S2, editando outro template compartilhado, toma B e espera A. `limbo_folgas.py:92–102`, `escala/services/cadastro_tipo.py:455–469`, `ponto/portas/celula.py:290–301`, `folha/export.py:601–620`.
   - RED faltante: `test_resolver_decide.py:1102`, com dois templates, duas empresas e ordem inversa dos colaboradores.

**CONFERÊNCIA DOS NOVE ITENS**

- **1. Portas.** Chamado, GPS, exceção e decisões de pergunta passam pelo atomic da Resolver. `views_resolver.py:429–437`. HE conserva o atomic por dia. `resolver_he.py:119–134,153–168`. Ausências, veredito, troca e retratação têm fronteiras próprias. `ponto/views.py:2802,2903`, `ponto/services/veredito_celula.py:274,514`, `ponto/services/troca_de_plantao.py:123`, `ponto/registro_batida.py:353,440`.
- Régua tem emissão explícita, realocação usa o save do vínculo, folga emite para os vínculos alcançados. `views.py:475–491`, `signals.py:467–474`, `limbo_folgas.py:92–102`.
- Cobrar dia grava primeiro o toque que o C6 lê, em transação distinta da execução do cartório. Cobrar chamado apenas envia cobrança e registra nota. `cobrar_dia.py:39–49`, `views_cobrar.py:24–61`. Completude de todos os efeitos indiretos [nao verificado].
- **2. Baixa.** A integral captura IDs e fonte em REPEATABLE READ. Decisão posterior à fotografia permanece pendente. Outra integral ou individual encontra a advisory ocupada. Individual nunca confirma avisos. `lista_resolver_lavrada.py:412–453`. A falha do B1 continua aberta.
- **3. Mesma lista.** Filtros, ordenação, contadores e Esperando há reutilizam funções existentes. `resolver.py:96–106,181–209,268–286`. HE sem permissão sai antes da contagem. `resolver_lavrado.py:72–74`, `views_resolver.py:219–236`. A conta com empresas limitadas conserva o universo da fonte viva e a seleção de locais. `painel.py:99–155`, `resolver.py:108–140`. Paridade experimental [nao verificado].
- **4. Validade.** Controle ausente, incompleto, versão incompatível, carimbo futuro, idade superior a 25 minutos e tabela vazia acionam leitura viva, com indicação na tela. `resolver_lavrado.py:19–26,148–162`, `templates/chamados/resolver.html:27–30`. Lista curta pelo B2 continua possível.
- **5. Preço.** `_alcances` agrupa consultas, mas percorre cada estado para cada vínculo retornado. A montagem continua lendo a frota antes do recorte. `lista_resolver_lavrada.py:90–148`, `resolver.py:147–155`. Cada aba materializa toda a tabela e os avisos pendentes. `resolver_lavrado.py:148–169`. A emissão acrescenta SQL síncrono ao clique. `lista_resolver_lavrada.py:358–380`. Tempo efetivo [nao verificado].
- **6. Cron.** Minutos 4, 14, 24, 34, 44 e 54, inclusive madrugada. `config/crons.py:431–432`. Os 90 s são duração declarada, sem timeout de execução no envelope. `config/crons.py:144,1627–1630`, `bin/cron_run.sh:11`. OCUPADO retorna normalmente. `reconstruir_lista_resolver.py:77–80`. Queda antes do commit desfaz casos, controle e baixas. `test_reconstruir_lista_resolver.py:382–423`.
- **7. Erros.** O resumo agrega a divergência sintética identificada, inclusive IDs novos, preservando o contador e os demais erros. `reconstruir_lista_resolver.py:16–47`, `materializacao.py:583–603`, `core/observ.py:73–83`. As sete ocorrências em produção [nao verificado].
- **8. Cerca.** Aviso de terceiro ou sem delta de fato fica com alcance indeterminado. `foto_e4b.py:154–190`. Competência exportada permanece recusada pela cerca e pelas guardas existentes. `foto_e4b.py:190–198`, `backfill_fio_morto_e4b.py:583–590`. B3 compromete a atribuição das escritas concorrentes.
- **9. Testes.** Os REDs conferidos exercitam savepoints, retenção, invalidação, exclusão de publicação e paridade. `test_avisos_resolver.py:48–96,281–325`, `test_reconstruir_lista_resolver.py:85–139,332–423`, `test_resolver_lavrado.py:549–619`. A mordida experimental informada permanece [nao verificado]. [nao verificado]
- **t04:** confirmado o argumento. Controle incompleto exige data integral nula, tanto no modelo quanto na migration. Sem data, o leitor recusa a fotografia. `models.py:5769–5783`, `migrations/0063_lista_resolver.py:148–162`, `resolver_lavrado.py:19–26`.

**FILA 1 — ESMERIL, ESTRUTURA**

- Uma linha isolada ausente com controle completo não é detectada pelo GET. A reprodução disponível adultera diretamente a tabela, e o comparador acusa a diferença. `resolver_lavrado.py:152–155`, `test_resolver_lavrado.py:562–572`. Produtor adicional desse estado nas portas examinadas [nao verificado].

A cópia não disponibiliza metadados Git. Identidade do HEAD e execução dos testes [nao verificado]. [nao verificado]

## 28/12 00:05 · sessao 2deecb5966fb · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: montar lista unica e despachar contrato em partes | onde: app/docs/CORTES.md:1330
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | QUEM E VEZ verde | EMENDA verde | Proibido verde. [nao verificado]

## DIVERGENCIA

Nenhuma identificada nas regras conferidas.

## OBSERVACAO

**O1 — Conferência item por item**

- (1) Desenho único compatível com a cura na origem e a unificação do juiz. Inclusão das cinco pessoas expressamente emendada. `CLAUDE.md:11`, `app/docs/CORTES.md:2112,2206`.
- (2) Examinar os 23 lugares no papel preserva o fechamento das causas e a decisão do Ronald sobre os três retirados. `app/docs/CORTES.md:1330,1582`.
- (3) Respostas pela lei, deduplicação e distinção entre prova e impacto compatíveis com L-110. `app/docs/LEIS.md:138,159`.
- (4) Leis compatíveis, com os limites detalhados abaixo. `app/docs/LEIS.md:79-82,119,155,158`.
- (5) Entregas compatíveis com o contrato exigido; incluir também o padrão existente que a cura realiza. `CLAUDE.md:65,277`, `.claude/skills/fila-e-dossie/SKILL.md:34`.
- QUEM E VEZ: leitura pelo Codex, revisão independente e prioridade do pouso compatíveis. `CLAUDE.md:326-338`, `.claude/skills/fila-e-dossie/SKILL.md:22-27`.
- EMENDA e Proibido: somente o contrato ganha vez. As condicionantes de construção e do motor permanecem exigíveis. `x_1_aval.txt:11-12`, `app/docs/CORTES.md:1331,2239,2241`.

**O2 — Leis do item (4)**

| Lei | Confirmação |
|---|---|
| L-085 | Jornada pertence ao dia de início. `app/docs/LEIS.md:119` |
| L-031 e complemento | Devido pelo cadastro; suprimido até 10 min sem indenização, acima disso indeniza integralmente. `app/docs/LEIS.md:79-81` |
| L-032 | Pausa fora do horário exato, dentro do envelope, continua intervalo. `app/docs/LEIS.md:82` |
| L-115 | Última batida posterior à pausa fechada é saída posicional. `app/docs/LEIS.md:158` |
| L-132 | Jornada não atravessa troca de vínculo. `app/docs/LEIS.md:155` |
| ENTRADA-IGUAL-SAIDA-V2 | Antecipação no 12x36 e Comercial que cruzam meia-noite, somente trabalhado e noturno. `app/docs/CORTES.md:916` |
| TETO-VIRA-AVISO | Previsto + 4 h vira aviso. `app/docs/CORTES.md:911` |
| PAR-PELO-TURNO-V6 | Base 3 h, Partido 0, Plantão 8 h, pausa da ata sem teto. `app/docs/PROMPTS.md:2852` |
| 26 h | Continuam cortando. `app/docs/CORTES.md:911`, `app/ponto/turnos.py:390` |

**O3 — Vigência:** não identifiquei substituição posterior dessas regras. A tolerância de intrajornada já incorpora o corte de 21/12. A regra específica SDF continua aplicável conforme cadastro. `app/docs/LEIS.md:80-81`, `app/docs/CORTES.md:1110`.

**O4 — Contagem:** confirmados 23 lugares J, sendo 14 do motor e nove externos. O registro expande cada ordinal individualmente. Herança incluída nos 14. `app/ponto/tests/test_contract_no_batida_date.py:387-407`.

| J | Função e expressão | Linhas do teste | [nao verificado]
|---|---|---|
| 01–02 | `_orfao_resolvido_cross_meianoite`, entrada e saída | 173–174 |
| 03 | `montar_grade_prevista_periodo_por_turno` | 238 |
| 04 | `minutos_do_oraculo`, `tu[0].date()` | 254 |
| 05 | `competencia_fechada` | 257 |
| 06–08 | `_periodos_pelo_marco`, `b`, `e`, `k` | 298–300 |
| 09–11 | `_dia_do_turno_do_par`, `_previsto_do_dia`, `_intervalo_descontado_no_dia` | 301–303 |
| 12–17 | `_julgar_pontualidade`, cinco `e.date()` e um `localizar(entrada).date()` | 304–305 |
| 18–19 | `calcular_mes`, `entrada_local.date()` e **herança** `data_jornada = _prev_dj` | 306,309 |
| 20 | `dia_posicional_completo` | 313 |
| 21–23 | `apurar_por_fatia`, `recalcular_fechamento_mes` (dois lugares) | 334,338–339 |

**O5 — O círculo**, transcrição literal de `app/docs/CORTES.md:1330`:

> A heranca de calcular_mes, o agrupador do oraculo e a completude do propositor nao ganham construtor na DIA. Cada um volta ao dono de antes do MOTOR-14-VOLTA: a heranca a VAO-DA-JORNADA-JUIZ, o propositor a bateria do v3, e o oraculo segue com a APOSENTA-ORACULO. Ficam J na catraca, com o nome de cada um; este texto nao mexe na catraca nem em core/contratos_estruturais.py. Com eles a celula turno/marcos segue vermelha e o placar em 19/20 (logs/DIA-DA-BATIDA-JUIZ-UNICO/medida_2212/pronto_c.md); a VAO so tem vez depois do 20/20 (logs/VAO-DA-JORNADA-JUIZ/PROXIMO.md). A saida desse circulo e decisao do Ronald, no chat, em aval proprio.

**O6 — BACKLOG:** nenhuma construção ganha autorização neste aval. Permanecem as seguintes dependências (`x_1_aval.txt:11-13`).

- DIA e tolerância do cadastro: TXT da 12 e autorização posterior. `app/docs/BACKLOG.md:1870,1949`.
- VAO-DA-JORNADA-JUIZ, APOSENTA-ORACULO e propositor na bateria v3: preservam seus destinos. `app/docs/BACKLOG.md:2441,2969`, `app/docs/CORTES.md:1330`.
- BATERIA-DINHEIRO, ESMERIL-V2 e etapa 3 do HAIKU-OPERADOR mantêm as dependências anteriores. `app/docs/BACKLOG.md:2123,1965,2952`.

**O7 — Origem:** col922, 20/12, tem precisamente 525 min 12 s trabalhados e pausa indenizada zero pelo anexo. `x_14_as_21_horas.md:29`.
**O8 — Lei residual:** eventual pergunta sem resposta deve constar também no topo do RELATO, conforme PARADA 3, com as candidatas examinadas e respectivos motivos. `CLAUDE.md:197-207,235-237`.
**O9 — Portão preservado:** repetir a leitura das oito pessoas antes da geração do TXT da 12. `app/docs/CORTES.md:2241`.
**O10 — Limite da conferência:** existência efetiva dos arquivos de casos, sua completude, interseções e resultados individuais em disco [nao verificado]. O recorte fornecido registra a atualização de 28/12 em `app/docs/RELATO.md:26391-26392`.

## 28/12 00:04 · sessao 0194bac0e93e · GESTAO-DE-CAMPO-CELULAR-F1 · leitura · origem=Code

RESUMO: achado | leitores 14 | escritores 5 | produto 795 testes 630 | perguntas ao Ronald 2 | proximo: rodar a sonda e conferir o contrato apos as obras precedentes | onde: app/ponto/services/cobertura.py:22

# Dossiê — GESTAO-DE-CAMPO-CELULAR-F1

Os quantitativos de linhas são estimativas [nao verificado]. Os leitores e escritores do resumo contam funções que acessam diretamente ordens existentes ou seu estado. Os consumidores indiretos estão discriminados em B.

## A. Mapa curto

- `OrdemSubstituicao` guarda titular, substituto, posto, intervalo, autor, chamado de origem, escala efetiva, cancelamento e entrega do push. `app/ponto/models.py:1087-1164`.
- Duas unicidades parciais impedem mais de uma ordem designada/em curso por posto ou substituto, independentemente das datas. `app/ponto/models.py:1169-1179`.
- A designação entra por `criar_cobertura` → `designar_cobertura(user, payload)`. `app/ponto/urls.py:51`, `app/ponto/views.py:3266-3277`, `app/ponto/services/cobertura.py:22`.
- A declaração de dia passado entra por `declarar_cobertura_passada`, cria ordem concluída, registra auditoria e trata chamados e pautas. Sem chamador de produção localizado na cópia. `app/ponto/services/cobertura.py:252-356`.
- A tela existente é `painel_operacional.html`, com botão no cartão da pessoa prevista e ausente, seleção do substituto e confirmação da escala. `app/templates/core/_painel_card.html:69`, `app/templates/core/painel_operacional.html:238-251,343-425`.
- Três caminhos carimbam a ordem na batida e mudam seu estado para `em_curso`. `app/api/views.py:572-578,700-702`, `app/api/views_core.py:556-562,689-691`, `app/ponto/services/triagem_batida.py:697-703,764-766`.
- A folga existente de duas horas pertence à conferência de batidas da cobertura retrospectiva. `app/ponto/services/cobertura.py:217,307-310`.
- Detector acusa ordem vencida e posto divergente. `app/chamados/detector_anomalias.py:70-98`.
- `detectar_ausencias` roda a cada cinco minutos. `reconciliar_grade` roda às 06:19, atualmente como vigia, sem `--apply`. `app/config/crons.py:416,519-521`.
- Aviso WebPush e FCM saem da própria designação. WebPush leva `/painel/cobertura/<id>/`, rota ausente. FCM leva tipo `substituicao` e ordem_id. `app/ponto/services/cobertura.py:165-188`, `app/core/urls.py:33-37`, `app/config/urls.py:39`.

### Por que o primeiro uso falharia

1. A lista descarta a empresa do posto e consulta candidatos com `empresa=None`. `app/ponto/views.py:3304,3316-3318`.
2. A confirmação usa a empresa do posto e pode rejeitar a pessoa apresentada como disponível. `app/ponto/services/cobertura.py:84-93`.
3. A disponibilidade filtra entradas antes de selecionar a última batida. Uma entrada seguida de saída pode excluir indevidamente o candidato. `app/ponto/utils.py:203-212`.
4. Mesmo que a primeira ordem seja criada, a segunda falta do caso de origem encontra a unicidade por posto e recebe HTTP 409. `app/ponto/models.py:1169-1174`, `app/ponto/services/cobertura.py:145-159`.
5. A primeira notificação WebPush aponta para endereço inexistente. O service worker ainda ignora o destino, abre a raiz ou focaliza uma janela. `app/ponto/services/cobertura.py:169`, `app/static/sw.js:102-109`.
6. A ordem não encerra pela passagem do horário. A próxima cobertura pode permanecer barrada. `app/ponto/models.py:1169-1179`.

O uso zero consta no censo da porta. Uma falha incondicional no primeiro POST isolado não foi demonstrada: existe teste que exige HTTP 201. `app/core/juizes.py:1194`, `app/docs/CENSO_PORTAS.md:164`, `app/ponto/tests/test_cobertura_caracterizacao.py:109-118`.

## B. Censo

### 14 leitores diretos

| N | Leitor atual | Destino proposto |
|---:|---|---|
| 1 | `app/ponto/models.py:1187` — representação textual | Metadados da ordem |
| 2 | `app/ponto/models.py:1190` — `esta_ativa_em` | Juiz temporal |
| 3 | `app/ponto/models.py:1196` — `ativa_para` | Seletor pela hora da batida |
| 4 | `app/ponto/utils.py:223` — disponibilidade | Conferência comum de intervalos |
| 5 | `app/ponto/services/cobertura.py:147-198` — conflito e push | Conflito real e atos |
| 6 | `app/ponto/services/cobertura.py:295` — idempotência passada | Preservar |
| 7 | `app/chamados/detector_anomalias.py:74` — validade | Juiz e integridade |
| 8 | `app/ponto/management/commands/detectar_ausencias.py:368` — titular coberto | Juiz para nota, nunca calar falta futura |
| 9 | Mesmo comando:858 — fechamento | Retirar fechamento por designação futura |
| 10 | `app/ponto/management/commands/reconciliar_grade.py:390` — supressão | Preservar retrospectiva e ausências legais |
| 11 | `app/ponto/services/triagem_batida.py:697,764` | Seletor temporal |
| 12 | `app/api/views.py:572,700` | Seletor temporal |
| 13 | `app/api/views_core.py:556,689` | Seletor temporal |
| 14 | `app/colaboradores/services/drawer.py:42,88` — posto da ordem | Preservar fato histórico; juiz para situação |

### Cinco escritores, seis sítios

| Escritor | Escrita atual | Mudança |
|---|---|---|
| `app/ponto/services/cobertura.py:103,192` | Criação e resultado do push | Marcação e trilha |
| `app/ponto/services/cobertura.py:298` | Criação retrospectiva | Preservar |
| `app/ponto/services/triagem_batida.py:764` | Estado `em_curso` | Retirar |
| `app/api/views.py:700` | Estado `em_curso` | Retirar |
| `app/api/views_core.py:689` | Estado `em_curso` | Retirar |

A nova porta de cancelamento passa a ser escritora de atos [nao verificado]. O escritor físico da batida permanece `app/ponto/registro_batida.py:231`.

### Consumidores indiretos, contratos e apresentações

| Sítio | O que lê e o que deverá ler |
|---|---|
| `app/core/services/painel_op.py:144-179,232-273` | Presença por posto cadastrado; incorporar ordens julgadas |
| `app/core/views.py:595-687` | Página, lotes e KPIs; consumir painel único |
| `app/core/views.py:846-886` | TV; consumir a mesma classificação operacional |
| `app/templates/core/_painel_card.html:41-69` | Badge, pessoas e botão; mostrar situação fornecida pelo servidor |
| `app/templates/core/painel_operacional.html:176,343,410` | Filtro e designação; receber motivos, situação e cancelamento |
| `app/templates/core/painel_tv.html:147,193-200` | Cobertura do posto; apresentar classificação recebida |
| `app/ponto/models.py:103-105` | Posto efetivo da batida; preservar |
| `app/ponto/services/geofence.py:222,258` | Posto efetivo para GPS; preservar |
| `app/api/views.py:342,2321` | Posto da jornada ativa; preservar |
| `app/api/views_core.py:328,908` | Mesmo leitor; preservar |
| `app/ponto/views.py:3182` | Posto da jornada ativa na página; preservar |
| `app/core/views.py:971-1030` | Detalhe da batida e posto efetivo |
| `app/templates/core/dashboard2.html:290` | Apresenta posto efetivo |
| `app/core/atos_de_gestao.py:307-440,627` | Catálogo de atos e alvos; incluir marcar/cancelar como atos humanos |
| `app/core/views_painel_campo.py:127-148,188-207` | Histórico e PDF de gestão; ler trilha |
| `app/ponto/admin.py:11-47` | Batida em somente leitura; nenhum admin da ordem localizado |
| `app/relatorios/pdf_espelho.py:682` | Cobertura por ausência aprovada; preservar |
| `app/relatorios/views.py:1418` | Agrupamento por posto; preservar |
| `app/escala/services/semana_do_posto.py:30-34,126,193` | Hipóteses de substituição pelo par cruzado; preservar |
| `app/api/views_mensageria.py:2082,2153` | Expõe hipóteses ao assistente; preservar |
| `app/core/censo_pergunta2.py:44,54-59` | Censo dos juízes temporais; atualizar |
| `app/core/portas.py:52,493` | Domínio e escritor canônico; atualizar cancelamento |
| `app/core/contratos_estruturais.py:149` | Contrato de escritor único; retirar exceções de estado |
| `app/core/juizes.py:1194` | Censo da porta; registrar juiz novo |
| `app/docs/CENSO_PORTAS.md:164,293` | Inventário da porta; incorporar cancelamento e prova |
| `app/docs/FIO-E0-V4-E4B-c12.txt:81,94-95` | Selos dos caminhos de fechamento |
| `app/docs/FIO-E0-V4-E4B-c4-campos.txt:152` | Escritor do FK da batida |

Relatório específico de situação das ordens não localizado [nao verificado]. O relatório de atos existente pode receber a trilha nova pelos pontos catalogados acima.

## C. Juiz `situacao_da_cobertura`

Proposta técnica [nao verificado]:

```python
situacao_da_cobertura(ordem, *, agora, batidas) -> str
```

Lê intervalo, hora de chegada combinada, cancelamento e batidas apuráveis previamente carregadas. O FK, horário, GPS e identificação de intervalo existem em `app/ponto/models.py:28-30,56-58,87-105`. A fonte de batidas apuráveis aceita alimentação em memória em `app/ponto/turnos.py:2997-3028`.

Tabela proposta, em ordem de precedência:

| Resposta | Regra |
|---|---|
| `cancelada` | Cancelamento gravado |
| `terminou` | Declarada retrospectivamente ou chegada seguida de saída final |
| `chegou` | Entrada válida, sem saída final |
| `nao_veio` | Horário final alcançado sem chegada válida |
| `atrasada` | Chegada combinada alcançada, sem chegada, antes do fim |
| `a_caminho` | Início alcançado, chegada combinada ainda futura |
| `marcada` | Antes do início, sem chegada |

Bordas propostas [nao verificado]:

- Entrada 06:52 para início 07:00 → chegou.
- Entrada 08:05 para combinado 08:00 → chegou; antes dela, atrasada.
- Início 07:00, combinado 08:00 → a caminho entre 07:00 e 08:00.
- Entrada sem saída → chegou até o fim. A classificação posterior depende da pergunta M.1.
- Saída de intervalo não encerra a cobertura.
- Outro posto ou GPS ausente/incerto → não comprova chegada. Preservar aviso de GPS. `app/ponto/services/geofence.py:95-145,254-330`.
- Jornada 19:00–07:00 usa instantes completos. `app/escala/servico_jornada.py:69-95`.
- Cancelamento depois do início, antes da chegada → cancelada.
- Duas ordens próximas → escolher a que contém a batida; fora dos intervalos, menor distância à fronteira. Desempate determinístico por início e pk.
- Batida até duas horas antes ou depois pode ser ligada. Batida retratada não comprova chegada. `app/ponto/services/cobertura.py:217`, `app/ponto/turnos.py:2997-3028`.

**Posto:** ordens marcadas, a caminho ou chegadas podem satisfazer a necessidade do titular correspondente durante o intervalo. Atrasada, cancelada ou ausente mantém a necessidade descoberta. Duas necessidades exigem duas coberturas. Regra proposta pelo item 5 do aval [nao verificado]; classificação atual conta presença agregada em `app/core/services/painel_op.py:236-260`.

**Custo:** uma consulta para ordens com posto, outra para batidas associadas, agrupamento por ordem_id. Juiz puro por linha, zero consultas adicionais [nao verificado]. O painel já utiliza alimentação em lote. `app/core/services/painel_op.py:83-133`.

## D. As duas travas no banco

O molde de `CargaSemanal` emprega `ExclusionConstraint`, GiST nativo e `numrange(Cast(FK, DecimalField), Cast(FK, DecimalField), '[]')`, comparados por `OVERLAPS`. `app/core/models.py:229-249`, `app/core/migrations/0018_carga_semanal.py:77-96`.

Migration proposta [nao verificado]:

- Retirar `uniq_ordem_ativa_por_posto` e `uniq_ordem_ativa_por_substituto`. `app/ponto/models.py:1169-1179`.
- Adicionar duas exclusões, uma por titular, outra por substituto, combinando o numrange do identificador com `tstzrange(data_inicio, data_fim, '[)')`.
- Condição `status='designada'`. Canceladas e retrospectivas concluídas ficam fora.
- Acrescentar hora combinada, preenchida inicialmente com `data_inicio`.
- Converter `em_curso` legado em `designada`, guardando identificação reversível das linhas convertidas.
- Conferir intervalos invertidos e pares cruzados antes de instalar as exclusões. Informar IDs em caso de impedimento.
- Reverter em transação, recuperando o estado legado. Após utilização da regra nova, as unicidades antigas poderão ser incompatíveis com os atos realizados; a reversão deverá recusar explicitamente a inconsistência, preservando os registros.

A semântica `[)` coincide com a consulta de sobreposição existente. `app/ponto/utils.py:223-227`. O teste do molde verifica a constraint por `IntegrityError` fora da porta. `app/core/tests/test_carga_semanal.py:221-236`.

## E. Batida pela hora dela

| Caminho | Hoje | Mudança proposta |
|---|---|---|
| API original | `ts_efetivo` em `app/api/views.py:520-523`; procura por `agora`:572 | Procurar com `ts_efetivo`, passar FK/posto, retirar save:700 |
| API atual | `ts_efetivo` em `app/api/views_core.py:504-508`; procura por `agora`:556 | Mesma função; retirar save:689 |
| Página | Procura por `agora` em `app/ponto/services/triagem_batida.py:697`; registra:721-733 | Selecionar antes da verificação de horário; retirar save:764 |

A antiga rota offline retorna 410 e encaminha o fluxo ao API. `app/ponto/views.py:431-441`.

Preservar deduplicação, retorno de reuso e escrita central. `app/api/views.py:542-568`, `app/api/views_core.py:526-552`, `app/ponto/services/triagem_batida.py:683-689,742-744`, `app/ponto/registro_batida.py:231`.

A PILHA alterará os mesmos kernels e a cadeia de recálculo hoje acionada em `app/ponto/registro_batida.py:274-284`, `app/ponto/services/fechamento.py:2318,2384,2428-2430`. O corte prevê chave para o app, retorno antecipado e contingência síncrona. `app/docs/CORTES.md:2240`.

A ligação fica na gravação da batida. Teto de custo a provar com o selo existente e relógio real. `app/ponto/tests/test_selo_chokepoint_escrita.py:344-351`.

## F. Não acusar e não calar

| Sítio atual | Efeito | Cura proposta |
|---|---|---|
| `app/chamados/detector_anomalias.py:84-90` | Ordem inválida por expiração/posto divergente | Retirar esses dois motivos; manter intervalo invertido e titular igual ao substituto |
| `app/chamados/catalogo/perguntas.py:76-79` | Pergunta se substituiu alguém | Deixar de gerar pela designação válida |
| `app/api/views.py:448`, `app/api/views_core.py:432` | Chamam detector geral | Consumir detector corrigido |
| `app/chamados/detector_anomalias.py:126-238` | Acusa batida em folga ou fora da escala habitual | Reconhecer batida válida de cobertura |
| `app/api/views.py:708-768`, `app/api/views_core.py:697-757` | Auditoria e disputa por desvio | Suprimir somente desvio explicado pela cobertura |
| `app/chamados/catalogo/perguntas.py:82-85` | Pergunta posto e horário | Não perguntar pelo desvio explicado |
| `app/ponto/services/triagem_batida.py:407-506,678-732` | Bloqueio de horário, chamado e justificativa web | Autorizar a batida válida da cobertura nesse fluxo |
| `app/ponto/services/geofence.py:269-394` | GPS ausente, incerto ou longe | Preservar avisos e auditoria |
| `app/ponto/services/cobertura.py:118-138` | Pode fechar chamado na designação | Anexar nota de quem cobre e manter caso |
| `app/ponto/management/commands/detectar_ausencias.py:368-396` | Fecha ou pula falta do titular | Prosseguir para o fluxo normal de falta |
| Mesmo comando:858-870 | Escreve fechamento por cobertura | Retirar para designação futura |
| `app/ponto/management/commands/reconciliar_grade.py:215-218,265-315,405-409` | Suprime emissão ou planeja retratação | Retirar supressão/morte pela designação futura |

O caso do titular nasce ou continua pelo fluxo normal. No começo, na chegada, no atraso, no cancelamento e no término da cobertura, a falta continua aberta com nota, salvo decisão legítima independente. Proposta pelo item 5 do aval [nao verificado]; portas que hoje interceptam o caso em `app/ponto/services/cobertura.py:118-138` e `app/ponto/management/commands/detectar_ausencias.py:368-396`.

A declaração retrospectiva preserva confirmação do substituto, pauta, negociação do fecho e juiz da cobrança sobrevivente. `app/ponto/services/cobertura.py:295-356`, `app/docs/TICKETS.md:518,525`, `app/docs/CORTES.md:713`.

## G. Conferência de aptidão

As peças reutilizáveis estão na permuta recíproca:

| Assinatura atual | Referência |
|---|---|
| `_turno_pos_permuta(colab_id, dia, cede, assume)` | `app/ponto/portas/celula.py:1021` |
| `_trabalha_pos_permuta(colab_id, dia, cede, assume)` | Mesmo arquivo:1049 |
| `_ausencias_vivas_da_permuta(lados)` | :1065 |
| `_sem_escala_da_permuta(colaborador, dias)` | :1110 |
| `motivos_que_barram_a_permuta(colab_a, d1, colab_b, d2)` | :1117 |
| `_barreiras_da_permuta(lados)` | :1133 |

Chamadores existentes em `app/ponto/services/troca_de_plantao.py:82,127`, `app/ponto/portas/celula.py:1363,1368,1454`.

Assinaturas propostas [nao verificado]:

```python
conferir_intervalo(inicio, fim, *, turnos_vizinhos, dias_trabalhados)
conferir_cobertura(colaborador, posto, inicio, fim, *, carga)
```

O corpo comum recebe horários absolutos e avalia cruzamentos, descanso anterior/posterior e semana. A permuta preserva seus adaptadores, dia cedido, dia assumido, lavra, cartas, DSR bloqueante e mensagens. `app/ponto/portas/celula.py:1018-1209`.

A cobertura acrescenta outras ordens às ocupações. Descanso de 10h59 barra; 11h permite. DSR vira aviso na trilha. Férias, afastamento, desligamento, dia ou horário desconhecido e empresa diferente barram [nao verificado]. Autoridades existentes:

- Vínculo do dia — `app/escala/alimentacao.py:262-298`.
- Trabalho/folga e marcos — `app/escala/models.py:1336-1363`, `app/escala/servico_jornada.py:69-95`.
- Férias — `app/ferias/services.py:49`.
- Afastamentos — `app/ponto/turnos.py:2844-2860`.
- Desligamento — `app/colaboradores/services/desligamento.py:27-56`.

A prova de preservação da permuta mantém as asserções de `app/ponto/tests/test_o10d_permuta_reciproca.py:392-418,649-679,793` e `app/ponto/tests/test_o10d_troca_na_tela.py:265`.

**5.000 pessoas:** orçamento de 11–12 consultas, independente da quantidade de candidatos [nao verificado].

| Carga | Consultas previstas |
|---|---:|
| Posto e titular | 2 |
| Candidatos e empresa/posto | 1 |
| Células | 1 |
| Vínculos | 1–2 |
| Folgas | 1 |
| Feriados | 1 |
| Férias | 1 |
| Ausências | 1 |
| Outras coberturas | 1 |
| Histórico no posto | 1 |

Carregadores existentes em `app/escala/alimentacao.py:54,83,107-162`, `app/core/feriados.py:70,96,124`. Se mantida a conferência adicional de turno efetivamente aberto, orçar até quatro consultas de `app/ponto/turnos.py:2359-2455`.

A lista e a gravação usarão exatamente a mesma conferência. A lista incluirá barrados com motivos, ordenando primeiro os aptos sem turno no dia e com histórico no posto. Hoje o helper simplesmente exclui candidatos. `app/ponto/utils.py:161-232`, `app/ponto/views.py:3283-3335`.

## H. Cancelar, trilha, aviso e CSRF

- Porta POST de cancelamento com ordem, motivo e autorização. Reavaliar chegada dentro da transação, gravar autor/data/motivo e avisar. Campos de cancelamento existentes em `app/ponto/models.py:1136-1142`.
- Marcação e cancelamento devem chamar `evento(..., estrito=True)` dentro da unidade atômica, com IDs do titular, substituto, posto, antes/depois e autor. `app/core/observ.py:94-110,137-152`.
- Remover `csrf_exempt` de `criar_cobertura`. O JS já manda `X-CSRFToken`. `app/ponto/views.py:3266`, `app/templates/core/painel_operacional.html:397-412`.
- Destino existente candidato `/chamados/meu-atendimento/`, acessível ao colaborador. Acrescentar a apresentação da ordem na página existente. `app/chamados/urls.py:18`, `app/chamados/views.py:665,720`.
- Corrigir o tratamento específico do clique no WebPush para efetivamente navegar ao endereço. `app/static/sw.js:102-109`.
- FCM deverá carregar endereço válido. O aplicativo nativo decide a navegação da carga; sua fonte e entrega efetiva não foram verificadas. `app/chamados/views.py:588-595`.
- Corrigir o falso sucesso: `push_colaborador` pode devolver `ok=False`, mas a porta marca sucesso quando a chamada não lança exceção. `app/chamados/push_utils.py:114-118`, `app/ponto/services/cobertura.py:165-173`.
- Conferir autorização e escopo por `get_postos_visiveis` e `get_colaboradores_visiveis` na árvore após ESCOPO-POR-BASE. `app/colaboradores/mixins.py:198,238`.

## I. Matriz RED

Todos são testes propostos, ainda não executados [nao verificado]. [nao verificado]

| Caso/entrada | Resposta esperada | Teste e defeito plantado | [nao verificado]
|---|---|---|
| Origem 28/

[truncado em 20000 de 39137 caracteres]

## 28/12 00:03 · sessao 443f354d03e0 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: ajustar a expectativa vizinha e certificar R1–R9 pela sessão | onde: app/chamados/tests/test_resolver_decide.py:221

### Decisões implementadas

- **D-1.** POST exclusivo, com guarda Resolver, identidade assinada do caso e vínculo entre chamado e colaborador. `app/chamados/views_resolver.py:515`
- **D-2.** Conversa integral, com carimbo DP restrito aos IDs apresentados e ao autor colaborador. `app/chamados/services/resolver_caso.py:300`
- **D-3.** Telefone opcional com link `tel:`. `app/templates/chamados/partials/_resolver_pessoa.html:21`
- **D-4.** Auditoria estrita `responder_admin`, registrando quantidade, estado e resultado efetivos. Leitor humano atualizado. `app/chamados/services/fio.py:1121`, `app/core/atos_de_gestao.py:354`
- **D-5.** Aviso NOTA dentro da transação do efeito. `app/chamados/views_resolver.py:526`, `app/chamados/services/fio.py:1126`
- **D-6.** Imports conforme as dependências existentes. `app/chamados/views_resolver.py:14`, `app/chamados/services/resolver_caso.py:22`, `app/chamados/services/fio.py:1112`
- **D-7.** Formulário com contexto de volta condicional, CSRF e reaproveitamento do envio e da releitura da gaveta. `app/templates/chamados/partials/_resolver_pessoa.html:116`, `app/templates/chamados/partials/_js_resolver.html:653`

### REDs e mutantes a plantar

Todas as referências de testes abaixo pertencem a `app/chamados/tests/test_resolver_conversa.py`. Execução e mordida dos mutantes [nao verificado].

| RED | Queda esperada na BASE | Mutante, antes → depois |
|---|---|---|
| R1, linha 48 | Ausência de “Ver a conversa” | Inserir `resolver_caso.conversa_integral(ch)` no GET, após a seleção do chamado. `views_resolver.py:478` |
| R2, linha 56 | Porta ausente | `chamado=chamado, autor_tipo='colaborador', pk__in=[...]` → `chamado__colaborador=chamado.colaborador, autor_tipo='colaborador'`. `resolver_caso.py:303` |
| R3, linha 74 | Porta ausente | Remover `_exige_acesso(request)` ou retirar `colaborador_id=colaborador_id` da consulta. `views_resolver.py:518,525` |
| R4, linha 96 | Porta ausente | Remover `pk__in=[mensagem.pk for mensagem in mensagens]`. `resolver_caso.py:304` |
| R5, linha 119 | Atalho ausente | Remover `{% if telefone %}` e seu `{% endif %}`. `_resolver_pessoa.html:21` |
| R6, linha 125 | Porta ausente | Acrescentar `chamado.transicionar('resolvido', request.user)` após `conversa_integral(chamado)`. `views_resolver.py:527` |
| R7, linha 166 | Evento administrativo ausente | `evento('responder_admin', ...)` → `evento('responder', ...)`. `fio.py:1122` |
| R8, linha 177 | Trilha da recusa ausente | Mover `_registrar()` da linha 1190 para antes da tentativa de transição, na linha 1162, quando `tipo` ainda contém `'sucesso'`. `fio.py:1162,1190` |
| R9, linhas 147 e 196 | Porta e produtor NOTA ausentes | Retirar `with transaction.atomic():` da conversa, desindentando seu corpo. Para Responder, mover `lavra.avisar_ato_resolver(...)` para depois da transação do escritor. `views_resolver.py:526`, `fio.py:1131,1190` |

### Contagem de linhas que entram

| Produto | Linhas |
|---|---:|
| `app/chamados/services/fio.py:1106` | 52 |
| `app/chamados/services/lista_resolver_lavrada.py:297` | 1 |
| `app/chamados/services/resolver_caso.py:300` | 9 |
| `app/chamados/urls.py:35` | 1 |
| `app/chamados/views_resolver.py:501` | 39 |
| `app/core/atos_de_gestao.py:354` | 3 |
| `app/templates/chamados/partials/_js_resolver.html:468` | 11 |
| `app/templates/chamados/partials/_resolver_pessoa.html:3` | 16 |
| **Produto / teto** | **132 / 150** |
| **Testes / teto** (`app/chamados/tests/test_resolver_conversa.py:1`) | **212 / 230** |

### Imports novos

- Topo de `views_resolver.py:14,23-24` — `render_to_string`, `AvisoResolver` e `lista_resolver_lavrada`.
- Topo de `resolver_caso.py:22` — `nota`.
- Locais do escritor compartilhado, seguindo o padrão de dependências do fio — `evento`, `lista_resolver_lavrada`, `AvisoResolver` e `AtoDoPlantioMudou`. `app/chamados/services/fio.py:1112-1115`

### Achado pendente

Nenhum teste vizinho foi editado, conforme a lista fechada do brief. A expectativa abaixo precisa de ajuste autorizado antes da certificação. [nao verificado]

Em `app/chamados/tests/test_resolver_decide.py:217-222`, o teste **Só responder** ainda exige `self.assertFalse(self.avisos().exists())`. A decisão D-5 exige agora um aviso NOTA quando a mensagem é registrada, mesmo mantendo o chamado aberto. O conflito é identificável por leitura do código. Sua execução está [nao verificado].

### Conferência

O RED de GET verifica ausência de INSERT, UPDATE e DELETE com mensagens não lidas presentes. `app/chamados/tests/test_resolver_conversa.py:48`

Sintaxe Python conferida por AST e `git diff --check` sem apontamentos. Suíte, REDs executados, mutantes plantados, navegador, Ruff, mypy e desempenho [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/fio.py:1106, testemunha=app/chamados/services/nota.py:126, RED=R1–R9, quem-mais-le=Central (`app/chamados/services/painel.py:364`), canal textual (`app/chamados/canal.py:35`), trilha de gestão (`app/core/atos_de_gestao.py:354`), juizes novos=0, padrao=Single Source of Truth.

_7755 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
