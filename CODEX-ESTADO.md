# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 12:13** · publicado em **02/01/2027 12:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 12:13 · sessao b8ef24b5254f · SOMBRA-MEMORIA-COMPARTILHADA · leitura · origem=Code

RESUMO: reduz | proximo: fechar os quatro pontos com conferencia assistida e repetir o ensaio | onde: x_3_troca.txt:439

**a/b) Julgamento dos quatro pontos**

1. **Exigência do aval.** “Quais rotinas cairam nesse instante” (x_4_aval.txt:7). A queda na última pergunta já foi ensaiada (x_5_ensaio.txt:11).
   A proposta basta se congelar os segundos e os trechos na saída da vigia, esperar até 900 segundos e entregar à mão a conclusão das rotinas ainda vivas. x_3_troca.txt:169-194,490-496.

2. **Exigência quanto às conferências.** “A proxima batida de verdade gravada” e “roda o vigia das pautas” (x_4_aval.txt:6-7). A recuperação automática de uma segunda exceção é dispensável.
   A proposta basta se a sessão assumir imediatamente as conferências pendentes, inclusive a vigilância do banco e o prazo de reversão. x_3_troca.txt:42-57.

3. **Exigência do aval.** “Se em 2 minutos o banco nao responder, volta o arquivo guardado” (x_4_aval.txt:6).
   Dez segundos ainda antecedem a restauração. A menor troca é restaurar primeiro o arquivo guardado e depois fazer a inspeção limitada a dez segundos. x_3_troca.txt:381-386.

4. **Exigência do aval.** “A unica diferenca e a memoria compartilhada do banco” (x_4_aval.txt:5).
   A proposta basta se incluir a foto final, religando a vigia antes da reversão quando necessário e aguardando sua conclusão. A trava de volta única já existe. x_3_troca.txt:374-395,434-447.

**c) Critério de parada da próxima revisão**

Deve segurar:

- Qualquer violação comprovada das condições, proibições ou entregas obrigatórias do item (1). x_4_aval.txt:2-8,12-13.
- Caminho que deixe configuração indevida, reversão atrasada ou conferência obrigatória esquecida. CLAUDE.md:166-171.
- Ausência do ensaio completo a 256 MB com vigia das pautas, ainda [nao verificado]. x_4_aval.txt:3.

Cabe em aviso e conferência humana:

- Segunda exceção, indisponibilidade da inspeção e rotina ainda viva após a espera, com pendência explícita e responsável presente. x_4_aval.txt:2,5-7.
- Automação adicional para casuísmo sem benefício demonstrado. CLAUDE.md:179-184,272-273.

**d) DECIDIDO PELA LEI — PARADA 3: reduzir a automação do fecho.**

O impacto declarado é zero colaboradores e zero minutos (x_4_aval.txt:11). A medição independente pela função real permanece [nao verificado]. O teto contratual de voltas também está [nao verificado].

Preservar integralmente o ato autorizado e seus requisitos, com os quatro acertos mínimos e recuperação excepcional assistida. MENOS-E-MAIS e o LAÇO sustentam essa redução. CLAUDE.md:179-184,228-233,250-253.

Encerrar as revisões quando esses critérios estiverem satisfeitos e o ensaio obrigatório estiver verde. CLAUDE.md:166-171. [nao verificado]

## 02/01 12:12 · sessao b663b192fb60 · O280 · leitura · origem=Code

RESUMO: respondidas 1 | sem lei 4 | proximo: construir a raiz e devolver as quatro lacunas | onde: app/docs/CORTES.md:4989

### D1 — Extra legal dentro da grade do turno partido

- **Respondida.** L-097: “nenhuma HE nasce sozinha.” Ronald reafirma essa regra incluindo a HE noturna no levantamento de todas as fontes de extra. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:1076`.
- A exceção expressa é “a extra declarada na escala”, que dispensa autorização administrativa. `app/docs/PROMPTS.md:1103`.
- Candidatas insuficientes: o parecer de 29/07 estabelece a unidade legal e o teto de 480 minutos, sem dispensar autorização. L-035 estabelece a prorrogação noturna. O corte de 31/12 trata da autorização semanal. `app/core/regua_cct.py:447-449`, `app/docs/LEIS.md:85`, `app/docs/CORTES.md:5003`.
- Motor novo: pode pagar o excedente legal sem decisão e até com consulta indisponível. Diverge da L-097. `app/ponto/calculador/he_diaria.py:137-155`.
- **Raiz:** pode sair aplicando a lei escrita ao atributo de autorização. `app/ponto/calculador/he_diaria.py:144`.

### D2 — Pausa indenizada e feriado na base normal do horista

- **Nenhuma responde à inclusão na base normal.** `app/docs/CORTES.md:4989,4999`.
- L-031 decide quanto indenizar. L-131 decide em qual período colocar a indenização. A cláusula 35 decide sua base remuneratória. Nenhuma classifica o minuto para o descanso do horista. `app/docs/LEIS.md:80,154,995`.
- REGRA-51-A exclui expressamente a dobra do feriado do **reflexo das extras**, sem decidir sua inclusão nas horas normais. `app/docs/CORTES.md:3883`.
- O corte sobre intermitentes determina “sem feriado-100 automatico”, restringindo a ocorrência do segundo caso. `app/docs/PROMPTS.md:1239`.
- Motor novo: abaixo da carga semanal e sem outras extras, conserva os minutos indenizados e os da dobra na base normal. A fórmula desconta o maior entre o excedente bruto e as extras contabilizadas. `app/ponto/calculador/ajustes_semanais.py:118-124,161`.
- **Pergunta:** horista, quatro dias de 480 min e um dia de grade 08–17, pausa 12–13, batidas 08/12/12:30/17. Os 30 minutos indenizados entram no descanso? **A)** 405 min. **B)** 400 min. `app/docs/CORTES.md:4989`, `app/docs/LEIS.md:80`. Caso sintético [nao verificado].
- Havendo dobra devida, quatro dias de 480 e um feriado de 480: **A)** 400 min. **B)** 320 min. Aplicabilidade a horistas reais [nao verificado].
- Afetados: horistas nessas situações. Quantidade em produção [nao verificado].
- **Raiz:** pode sair com a inclusão atual guardada. A resposta modifica a elegibilidade do trecho para a base normal. `app/ponto/calculador/ajustes_semanais.py:161`.

### D3 — Folga trabalhada, reflexo e parcela noturna

- **Nenhuma responde integralmente.** O adicional noturno já está decidido: “Folga trabalhada paga o adicional noturno das horas trabalhadas, com a HE recusada ou pendente [...] a decisao de HE so decide a HE.” `app/docs/CORTES.md:1036`.
- FOLGA-TRABALHADA-NAO-APAGA-RUBRICA garante o adicional sobre a folga, sem determinar seu reflexo ou a publicação separada da parcela noturna da FT pendente. `app/docs/PROMPTS.md:299`.
- REGRA-51-A exclui especificamente o feriado. A Portaria e o corte de 31/12 definem o reflexo das extras decididas, sem mencionar a FT. `app/docs/CORTES.md:3883,4989`.
- Motor novo: exclui FT do reflexo e mantém o adicional noturno trabalhado. Publica a quantidade total de FT à espera, sem publicar sua parcela noturna separadamente. `app/ponto/calculador/ajustes_semanais.py:118-124`, `app/ponto/calculador/noturno.py:74-77`, `app/ponto/calculador/he_diaria.py:77-79,111-114`.
- **Pergunta 1:** sábado de folga, batidas 08–12, autorizado, descanso conservado. Os 240 min de FT geram reflexo? **A)** zero. **B)** 40 min. `app/docs/CORTES.md:4989`. Caso sintético [nao verificado].
- **Pergunta 2:** folga, batidas 22–00, sem decisão. Mostrar **A)** 120 min de FT pendentes ou **B)** os mesmos 120 min, identificando separadamente os 120 noturnos? O adicional noturno efetivo já é devido nas duas opções. `app/docs/CORTES.md:1036`, `app/ponto/calculador/he_diaria.py:77-79`. Caso sintético [nao verificado].
- Afetados: trabalhadores em folga comum. Quantidade em produção [nao verificado].
- **Raiz:** pode sair preservando a resposta atual, com os atributos de reflexo e parcela noturna da FT disponíveis. `app/ponto/calculador/he_diaria.py:119`, `app/ponto/calculador/ajustes_semanais.py:120`.

### D4 — Adicional do excedente exclusivamente semanal na CCT

- **Nenhuma responde para toda CCT.** `app/docs/CORTES.md:4995-5003`.
- PR000251, cláusula 37, trata da compensação e dos limites da jornada. PR000573, cláusula 9, remete os adicionais à legislação vigente. O percentual mínimo de 50% está documentado, sem imposição do degrau de 120 minutos. `app/docs/LEIS.md:997,1023`, `app/ponto/calculador/periodo.py:163-170`.
- O corte de 31/12 mantém o degrau diário e define a unidade e seleção do excedente semanal, sem estabelecer sua classe. `app/docs/CORTES.md:4995,4997-5003`.
- Há precedente escrito de HE50 na régua semanal de 44 horas, atribuído a Ronald e ao advogado em 29/07. Seu alcance à nova regra semanal convencional permanece sem resposta expressa. `app/ponto/motor_calculo_v2.py:3583-3586,3624-3647`, `app/ponto/tests/test_regua_excedente.py:76-79`.
- Motor novo: calcula a quantidade, mas deixa a classe convencional indeterminada e as rubricas mensais em dúvida. `app/ponto/calculador/ajustes_semanais.py:96-114`, `app/ponto/calculador/fechamento.py:88-95`.
- **Pergunta:** carga de 42h, seg–sex 08–17 com pausa 12–13, sábado 08–13:15 com pausa 10–10:15, batidas nos marcos e decisões autorizadas. Das 45h trabalhadas, sobram 180 min semanais. **A)** 180 a 50%. **B)** 120 a 50% e 60 a 100%. `app/docs/CORTES.md:4995,5003`. Caso sintético [nao verificado].
- Afetados: empregados em CCT com excedente exclusivamente semanal, fora das exclusões 12x36 e SDF. Quantidade [nao verificado]. `app/docs/CORTES.md:5001-5002`.
- **Raiz:** pode sair conservando a classe indeterminada. A resposta posterior classifica os trechos semanais já selecionados. `app/ponto/calculador/ajustes_semanais.py:98-114`.

### D5 — Trabalho recusado acima da carga semanal na base do horista

- **Nenhuma responde à fronteira da carga semanal.** `app/docs/CORTES.md:4989,5003`.
- L-097 determina que a saída tardia continua trabalhada, independentemente da decisão da extra. O corte de 31/12 determina o descanso pelas horas normais e exige decisão para pagar HE. Nenhum explicita a classificação normal do excedente recusado. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:4989,5003`.
- L-093 limita descontos de pontualidade pelo trabalho efetivo. Seu objeto é a pontualidade. `app/docs/LEIS.md:113`.
- Motor novo: mantém o trabalho e impede o pagamento da extra recusada, mas desconta o excedente semanal bruto da base normal. `app/ponto/calculador/ajustes_semanais.py:96-114,161`.
- **Pergunta:** horista, carga 2.520 min, cinco dias de grade 08–17 com pausa 12–13. Um dia sai às 20h, com os 180 minutos recusados. Dos 2.580 trabalhados, 60 ultrapassam a carga. **A)** descanso de 430 min, incluindo o trabalho recusado. **B)** 420 min, excluindo o excedente bruto. O motor dá B. `app/ponto/calculador/ajustes_semanais.py:161`. Caso sintético [nao verificado].
- Afetados: horistas com trabalho recusado acima da carga semanal. Quantidade [nao verificado].
- **Raiz:** pode sair guardando B. A resposta altera a participação dos trechos recusados na base normal. `app/ponto/calculador/ajustes_semanais.py:161`.

**Conclusão:** as quatro lacunas podem permanecer com as respostas atuais identificadas enquanto se constrói a lista única. D1 tem resposta escrita e deve respeitá-la. A separação entre espera, retenção semanal e classificação remuneratória permite corrigir os cinco defeitos da tabela independentemente dessas escolhas. `app/ponto/calculador/he_diaria.py:170-180`, `app/ponto/calculador/noturno.py:107-120`, `app/ponto/calculador/ajustes_semanais.py:31-40,161`.

Originais das convenções em `app/docs/cct` indisponíveis. Conferência convencional limitada ao catálogo de `app/docs/LEIS.md:968-1065`. Incidência em produção e execução dos testes [nao verificado].

## 02/01 12:11 · sessao d6d58fc3d46a · O280 · leitura · origem=Code

RESUMO: achado 4 do novo, 9 do velho | proximo: decidir a origem dos 60 min e fechar d/e | onde: app/ponto/tests/test_o280_bateria_da_lei.py:3764

## 1. Os 13 casos de falha esperada

Contei **13 decoradores executáveis**. Há 15 ocorrências de `unittest.expectedFailure`, duas delas explicativas, nas linhas 50 e 1351. O pino cobra a resposta da lei e tem um gêmeo que caracteriza o defeito. `app/ponto/tests/test_o280_bateria_da_lei.py:50-65`

Referências abreviadas: **B** = `app/ponto/tests/test_o280_bateria_da_lei.py`, **C/** = `app/ponto/calculador/`, **T/** = `app/ponto/tests/`.

`rodar` chama `motor_calculo_v2.get_motor().calcular_mes()`; `v3` e `v3c` chamam o velho e depois `periodo.reler()`. A porta independente mais recente é `fechar_mes_v3`. B:145-172,1307-1314,3704-3719,4924-4946; C/fechamento.py:120-141.

Veredictos abaixo por leitura. Execução dos testes e números individuais na produção [nao verificado]. [nao verificado]

| Teste | Resposta da regra | Quem falha | Novo independente | Destino | [nao verificado]
|---|---|---|---|---|
| `test_F2b_PINADO_o_intervalo_de_15_min_da_faixa_4h_6h_e_suprimido` | 15 min de piso, respeitado o cadastro | VELHO, `rodar` | Faixa implementada, origem do 60 pendente | sai na 13. B:1420; C/intrajornada.py:30-37 |
| `test_F10h_INTERVALO_a_pausa_entre_pares_nao_e_suprimida` | Trabalho 660, intra 0, dobra 660 | VELHO, `rodar` | Sim, se reconhecida a mesma jornada | sai na 13. B:1748; C/intrajornada.py:26-29; C/he_diaria.py:110 |
| `test_F10h_PINADO_a_cauda_do_feriado_leva_a_prorrogacao_da_jornada` | Noturno 480/548,57, dobra 660, HE noturna 480 | VELHO, `rodar` | Prorrogação pela jornada implementada | sai na 13. B:1762; C/noturno.py:16-38 |
| `test_F7g_PINADO_a_prorrogacao_e_da_jornada_nao_do_turno_pareado` | Trabalho 660, noturno 480/548,57 | VELHO, `rodar` | Sim, por identidade da jornada; pode haver dois blocos | sai na 13. B:1997; C/noturno.py:63-76 |
| `test_F7c_PINADO_o_mesmo_dia_no_12x36_paga_a_pausa_como_trabalho` | Trabalho 270, pausa 60, HE 0 | VELHO, `rodar` | Sim, caso equivalente escrito | sai na 13. B:2169,3722-3744; T/test_v3_intrajornada_julgada.py:121-122 |
| `test_A6_PINADO_o_par_alem_do_teto_do_dia_NAO_fecha` | Pino antigo cobra zero aberto; lei vigente manda 1.020 min fechados com aviso | VELHO, `rodar` | Sim, pela lei vigente | sai na 13, corrigindo a expectativa. B:2373,6576; app/docs/CORTES.md:1042 |
| `test_C6c_PINADO_a_lei_pede_que_o_dia_pague_660` | 660 trabalhados, turno fechado pela saída posicional | VELHO, `rodar` | Fecho posicional disponível; fixture exata [nao verificado] | sai na 13. B:3422; C/dia_e_pares.py:34-40; app/ponto/turnos.py:1067-1075 |
| `test_v3_F2b_PINADO_a_faixa_de_4h_6h_espera_a_DECISAO_DE_CADASTRO` | 15 ou maior cadastro | NOVO, `v3/reler` | Aritmética pronta; definição do cadastro pendente | do novo. B:3764; T/test_v3_intrajornada_julgada.py:76-88 |
| `test_v3_F7e_PINADO_o_descanso_que_HOUVE_nao_se_indeniza` | Trabalho 630, descanso 30, intra 30, HE 120 | NOVO, `v3/reler` | Gozo e indenização corrigidos; HE exata [nao verificado] | do novo. B:3962; T/test_v3_he_diaria_dos_julgados.py:121-125 |
| `test_v3_B_I28_PINADO_o_minuto_fora_do_marco_nao_gera_HE` | HE50 zero | NOVO, `v3c/reler` | Recorte dos dois pares pelo dia correto implementado | do novo. B:5457,6754; C/pausa_janela.py:109-120 |
| `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia` | As 24 ordens dão 540 min e um mesmo dia | NOVO, `v3c/reler` | Sim, ordena a entrada; há teste de inversão | do novo. B:5558,6659-6660; C/dia_e_pares.py:22-27 |
| `test_FN2_os_diurnos_que_saem_sao_os_do_DIA_antes_do_noturno_de_qualquer_par` | Trabalho 530, intra 420, HE100 e HE100 noturna 110 | VELHO, `rodar` | Desconto diurno primeiro implementado; fixture integral [nao verificado] | sai na 13. B:6432; C/he_diaria.py:26-34,110 |
| `test_FD6_12x36_o_suprimido_maior_que_o_par_sai_da_dobra_do_DIA` | Trabalho 520, intra 420, dobra 100 | VELHO, `rodar` | Desconto sobre a jornada implementado; fixture integral [nao verificado] | sai na 13. B:6461; C/he_diaria.py:110 |

## 2. Lei dos quatro casos do novo

- **F2b:** INTRA-4H-A-6H-INDENIZA, de 13/10, já manda `max(cadastro, piso)` e tolerância de 10 minutos. A fatia 6 tem testes de 360 minutos com cadastro zero → 15, cadastro 60 → 60. `app/docs/PROMPTS.md:1221`; `app/docs/BACKLOG.md:1775`; T/test_v3_intrajornada_julgada.py:76-88.
- **F7e:** L-031/L-032 e o corte das seis horas respondem à continuidade da jornada e ao descanso efetivamente gozado. `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:3640`.
- **I28:** L-097 responde HE zero fora do marco sem autorização; L-085 determina o dia da jornada. `app/docs/LEIS.md:117,119`.
- **B27:** propriedade P3, independência da ordem das batidas. B:5559-5585; `CLAUDE.md:39-45`.

**Uma pergunta de lei, atingindo um dos quatro casos do novo e seu gêmeo velho.** Os 60 minutos que vieram automaticamente do modelo devem contar como cadastro para O270, ou somente uma duração efetivamente declarada pelo responsável? B:3768-3785; `app/docs/BACKLOG.md:1775`.

Onde nasce o 60:

- Modelo: `TipoEscala.intervalo_duracao_min`, `default=60`. `app/escala/models.py:168`.
- Migration: adicionou o campo com esse mesmo default. `app/escala/migrations/0018_escala_universal_intervalo.py:13-17`.
- Formulário: criar com campo vazio grava 60, editar vazio conserva o valor, digitar zero declara zero. `app/templates/escala/wizard_tipo_escala.html:96-100`.
- Escritor: só substitui a duração quando recebe dígitos. Portanto 60 digitado e 60 herdado chegam ao mesmo campo com o mesmo valor. `app/escala/services/cadastro_tipo.py:243-251`.

Uma janela fixa tem marcos que comprovam a duração. Para duração sem horário, seria necessário registro explícito da origem ou confirmação pelo administrador. A identificação retrospectiva de todos os 60 digitados está [nao verificado]. `app/ponto/juiz_batida.py:152-160`; `app/escala/services/cadastro_tipo.py:329-338,401-425`.

**Outra atualização já decidida:** F7g e F10h têm resposta expressa de Ronald desde 07/11, com prorrogação na mesma jornada. `app/docs/PROMPTS.md:1937`.

## 3. Justificativa aprovada — fatia 10

**Resolve parcialmente. Ainda entra na fatia pequena.**

A lei manda abonar `max(0, previsto − trabalho do dia)`, inclusive no esqueci-saída aprovado sem saída informada. `app/docs/CORTES.md:922`.

- B09: 480 previstos − 120 trabalhados = **360 abonados**, falta e descontos zero. T/test_v3_lavratura_dia.py:66-71.
- Col428, 25/09: 660 − 589 = **71 abonados**. A fórmula existe no novo; reprodução integral [nao verificado]. T/test_v3_justificativa_ate_previsto.py:84-99,113-118; C/lavratura_dia.py:60-87.
- Col789, 11/10: 440 − 0 = **440 abonados**. O novo ainda deixa abono indeterminado quando a saída está aberta. Seu teste B09 aberto afirma expressamente `trabalho=None, abono=None`. T/test_v3_justificativa_ate_previsto.py:60-82,102-111; T/test_v3_lavratura_dia.py:71.

Falta aproveitar a dispensa efetivamente aprovada na ata e somar os pares confirmados para calcular o saldo abonável, inclusive quando não existe par fechado. Preservar o tratamento pendente/rejeitado e as demais dúvidas. C/pontualidade.py:51-57,126-153; C/lavratura_dia.py:59-87; `app/escala/services/leitor_celula.py:134-145`.

Estimativa **8–15 linhas de produto e 15–25 de teste** [nao verificado]. A soma mensal já consome o abono diário. C/fechamento.py:58,114.

## 4. Segunda pausa

**O defeito está localizado.**

- `app/escala/utils.py:2395-2425` lê apenas `hii/hfi` da primeira pausa. As portas antigas do novo ainda usam essa função. C/periodo.py:515-522; C/alimentacao.py:643.
- O cadastro da porta nova já conhece todas as pausas e calcula a duração declarada pelo bruto menos previsto. C/cadastro.py:73-83.
- O defeito remanescente está no `any(batidas)`, que impede examinar a pausa ausente, e na fonte única `batida`, que esconde essa ausência. C/pausa_janela.py:77-94,107-108.
- A intrajornada acaba tratando a diferença inteira como supressão indenizável mesmo com a escala desmarcada. C/intrajornada.py:48-60. Ambas as pendências estão registradas em `app/docs/BACKLOG.md:3597`.

**Menor desenho:** usar os papéis da ata já julgados para identificar qual pausa ocorreu, distinguindo pausa curta de pausa ausente. Havendo segunda pausa faltante e flag False, emitir dúvida específica e reter a diferença de indenização e HE. Com flag True, manter a conta do suprimido. Reutilizar a autoridade atual, sem alterar `escala/utils.py`. `app/ponto/juiz_batida.py:225-274,321-392`; C/intrajornada.py:74-95; `app/docs/LEIS.md:79-80`.

Casos de teste propostos, usando o cadastro existente de 08–19, pausas 12–13 e 16–16:15, previsto 585. B:1219-1225,6731. [nao verificado]

| Caso | Resposta pela L-031 |
|---|---|
| Ambas batidas | Trabalho 585, intra 0, HE 0 |
| Só primeira, marcada | Trabalho 600, intra 15, HE 0 |
| Só segunda, marcada | Trabalho 645, intra 60, HE 0 |
| Uma ausente, desmarcada | Dúvida sobre a pausa ausente, sem afirmar pagamento por ela |
| Uma batida curta e outra ausente | Distinguir a supressão conhecida da ausência em dúvida |
| Uma pausa única de 60, batida de 60/20/50 | Indeniza respectivamente 0/40/0, qualquer flag |

Lastro dos casos: `app/docs/LEIS.md:79-80`; T/test_v3_intrajornada_julgada.py:90-119; C/intrajornada.py:89-95.

Estimativa **18–30 linhas de produto e 35–55 de teste** [nao verificado]. Com a justificativa, subtotal de 26–45 e 50–80 linhas [nao verificado], ainda sujeito ao item (3)c dentro do teto conjunto do aval x_1. [nao verificado]

Col221 é o caso indicado no anexo x_1(3)e. Horários, dias atingidos e minutos individuais [nao verificado].

## 02/01 12:10 · sessao 59957ae588c3 · O280 · leitura · origem=Code

RESUMO: contrato pronto | perguntas 1 | proximo: topo do RELATO | onde: app/docs/RELATO.md:1

# O280 — Contrato da volta no mesmo dia

A fatia 13 permanece fechada. Até a troca, o v2 continua pagando. A volta exige ensaio próprio verde, conforme o aval x_1, item (3) h. `app/docs/CORTES.md:3926`

## 1. O que a troca muda no banco

- `DiaPago`: rubricas diárias, furos, procedência e ajustes mensais de DSR e banco de horas. Hoje convivem as versões `motor` e `oraculo`. `app/ponto/models.py:329-418`
- `FechamentoMensal`: rubricas, previsto, realizado, abonos, inconsistências e motivos de retenção. `app/ponto/services/fechamento.py:1424-1458`
- `RetratoFolha`: quem entra, quem fica retido, motivo, dono e dias da pendência. `app/folha/models.py:389-418`
- `MetricaSnapshot`: pendências de HE, carimbo da porta de exportação e estado da medição. `app/ponto/services/he_pendente_lavrado.py:238-257`, `app/folha/porta_export.py:948-956`
- Escopo inicial: 11 e 12/2026 e 01/2027, por empresa, conforme as competências efetivamente abertas e atingidas no dia da troca. Estado atual [nao verificado]. `app/docs/CORTES.md:1524-1525`
- Competência entregue, trancada, guardada ou com holerite publicado fica fora da escrita da troca e da volta. A 09 está na guarda. `app/docs/CORTES.md:1529`, `app/ponto/services/fechamento.py:39-53`

## 2. O que se fotografa antes

- Todos os campos dos mensais e dos dias pagos, incluindo ambas as versões, ajustes, carimbos e colaboradores ainda sem linha. `bin/snapshot_o263_comp10.py:97-149`
- Retratos de folha, pendências de HE, decisões vigentes e revogadas, carimbos da porta e registros de exportação. `app/folha/models.py:106-141`, `app/ponto/models.py:1378-1424`, `app/folha/models.py:448-474`
- Identidade e trilha dos fatos existentes, incluindo batidas, células, ausências, perguntas, decisões e pautas. `app/chamados/services/foto_e4b.py:258-320`
- Guardar em `logs/O280/volta/`, por tenant, empresa, competência, instante e commit, com arquivo exclusivo e SHA-256. Caminho proposto, baseado em `bin/snapshot_o263_comp10.py:70-73,143-154`.
- **Tamanho:** usando 577 pessoas do anexo x_1 como hipótese para três competências completas de 30/31/31 dias, aproximadamente 109.630 linhas diárias e de ajuste nas duas versões, mais 1.731 mensais. Quantidade efetiva [nao verificado]. `app/ponto/services/dia_pago.py:359-382`
- Conferir hash, leitura integral, campos, chaves únicas, universo inclusive sem mensal e contagens por empresa/competência. Ensaiar a restauração antes da troca. `bin/restore_o263_comp10.py:44-119`
- Guardar também os hashes integrais das competências excluídas e dos TXT entregues. `app/docs/CORTES.md:1530`, `app/folha/models.py:182-188`

## 3. Como se volta

**Escolha: reverter a árvore e recalcular pelo v2 com os fatos vigentes.** A fotografia serve de prova e reserva de recuperação. Restaurá-la cegamente perderia efeitos de atos posteriores. `app/ponto/services/fechamento.py:2322-2336`, `bin/restore_o263_comp10.py:159-169`

| Passo | Dono e execução | Tempo previsto |
|---|---|---|
| 1 | Code e DP suspendem emissão de TXT, rescisões e publicação de holerites no recorte. | 5 min [nao verificado] |
| 2 | Code drena escritores financeiros antigos, confere escopo e fotografa o estado na hora da falha. | 10 min [nao verificado] |
| 3 | Code executa `git revert` do commit da troca (`-m 1` se merge) e `bin/deploy.sh --sem-migrate`. | 10 min [nao verificado]. `CLAUDE.md:174`, `bin/deploy.sh:31` |
| 4 | Code regrava cada empresa/competência aberta com o escritor restaurado. | Cerca de 21 min por competência, incluindo medida da porta. `app/docs/CORTES.md:1524` |
| 5 | Code relavra pendências e retratos, confere fatos intervenientes e mede novamente a porta. | 15 min [nao verificado] |
| 6 | Code publica a prova de frota e DP libera a emissão. | 10 min [nao verificado] |

- Comando de recálculo: `manage.py tenant_command recalcular_fechamento --schema=<tenant> --mes M --ano A --empresa E --apply`, somente para o escopo conferido. `app/ponto/management/commands/recalcular_fechamento.py:111-115,194-218`
- A guarda atual permite recálculo de certas exportadas. Conferir novamente a entrega antes de cada escrita é indispensável. `app/ponto/services/fechamento.py:763-800`
- O deploy recarrega as três cascas por HUP gracioso e prova suas rotas. Os crons em curso sobrevivem ao HUP. `bin/deploy.sh:302-310,330-351,394-397`
- Batidas de chão continuam entrando. Suspender apenas a publicação financeira durante a reconciliação. A contenção dos escritores e a recuperação das batidas concorrentes precisam ser demonstradas no ensaio [nao verificado]. `CLAUDE.md:124-125`
- **Orçamento:** até duas horas para três competências, sujeito à cronometragem integral na sombra [nao verificado]. A troca precisa ocorrer com esse intervalo disponível no mesmo dia.
- Relavrar `lavrar_he_pendente` e `lavrar_retrato_folha` com empresa, mês, ano e `--apply` explícitos. `app/ponto/management/commands/lavrar_he_pendente.py:21-42`, `app/folha/management/commands/lavrar_retrato_folha.py:147-190`
- O restaurador O263 cobre mensal e diário, recusa alterações administrativas e pode excluir mensais nascidos depois da foto. Seu uso fica condicionado à ausência comprovada de fatos intervenientes. `bin/restore_o263_comp10.py:112-176`

## 4. O que nasceu no meio

- **Decisão humana de HE:** conservar autorização, recusa, autoria e minutos decididos. DP revisa eventual diferença no número apresentado. `app/ponto/models.py:1356-1395`
- **Recusa automática de HE:** rejulgar pelo v2 e pelas portas de revogar/recusar, mantendo a trilha. `app/ponto/portas/he.py:326-348,387-421,470-497`
- **Aprovação:** conservar status, autor, data e observação. DP recebe as rubricas alteradas para revisão. `app/ponto/services/fechamento.py:1406-1411,1647-1687`
- **Ajuste ou batida:** conservar o fato, a justificativa aprovada e sua autoria. Recalcular suas consequências e o ajuste mensal. `app/ponto/models.py:27-78,185-197`, `app/ponto/services/dia_pago.py:367-377`
- **Exportação feita durante a janela:** retirar a competência da volta automática, preservar TXT, participantes, conteúdo e hash. DP recebe os dois números e verifica o que chegou ao Domínio. `app/folha/models.py:106-141,182-208`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`
- Eventual retificação segue autorização própria, autoria e motivo registrado. `app/folha/management/commands/regerar_txt_dominio.py:37-62,132-139`

## 5. Ensaio obrigatório da volta

1. Preparar `bin/sombra.sh --refazer` e conferir cobertura das janelas atingidas com `--cobre INI FIM`. `bin/sombra.sh:4-18`
2. Sob uma única trava da sombra, fotografar e calcular a frota pelo v2, com instante fixo. `bin/sombra.sh:587-596`
3. Aplicar a candidata da 13 no mesmo banco de ensaio. Gravar os números novos e simular os cinco tipos de ato interveniente acima. Roteiro dedicado [nao verificado].
4. Executar a volta pelo código e recalcular. Comparar o resultado com uma execução independente do v2 sobre os mesmos fatos finais e instante. `app/docs/CORTES.md:3934`
5. Conferir todas as rubricas, linhas ausentes e duplicadas, soma dia/mês, retratos, pendências, TXT, rescisão, espelho e hashes das excluídas. `CLAUDE.md:39-45`, `app/docs/CORTES.md:1530`
6. Repetir a volta para provar idempotência e cronometrar cada passo. `CLAUDE.md:42-43`

**Vermelho:** perda de fato humano, competência protegida alterada, número diferente do v2 sobre os mesmos fatos finais, falha de lavratura, divergência entre leitores, fotografia inválida ou prazo excedido. `CLAUDE.md:166-171`, `app/folha/porta_export.py:1247-1264`

O ensaio dedicado ainda não está comprovado [nao verificado]. Sem seu verde, a 13 continua fechada, conforme x_1, item (3) h. [nao verificado]

## 6. Até quando vale

Por competência, o primeiro ato de entrega, tranca ou publicação de holerite encerra a possibilidade de regravação automática. `app/docs/CORTES.md:1529`

O v2 e o commit de retorno permanecem disponíveis até o encerramento formal da janela global de volta, conforme x_1, item (3) h. [nao verificado]

## 7. Palavra do Ronald

**1.** A janela global termina com o aceite expresso da prova de frota pelo Ronald, antes de liberar a primeira emissão pelo motor novo? Recomendo esse marco. Prazo global escrito [nao verificado].

**Registro:** somente leitura. Nenhum arquivo alterado, nenhum banco consultado, nenhum ensaio executado.

## 02/01 12:10 · sessao e16adcdfda51 · - · - · origem=Ronald (tmux)

**13 decoradores executáveis, 9 do v2 e 4 da releitura v3.** As outras ocorrências são comentários e documentação. A porta antiga usa `get_motor().calcular_mes()` (bateria:145–172,1307–1314). A releitura usa `periodo.reler()` (bateria:3704–3719,4924–4946).

| Teste, linha | Resposta | Novo independente | Destino | [nao verificado]
|---|---|---|---|
| F2b, 1421 | 15 indenizados | Depende do default 60 e da marca L-031 | sai na 13 |
| F10h_INTERVALO, 1749 | 660 trabalhados, intra 0, dobra 660 | Conta o vão da mesma jornada | sai na 13 |
| F10h_PINADO, 1763 | Noturno 480/548,57; dobra 660, noturna 480 | Janela por jornada | sai na 13 |
| F7g, 1998 | Trabalho 660; noturno 480/548,57 | Janela por jornada, podendo ter dois blocos | sai na 13 |
| F7c, 2170 | Trabalho 270, pausa 60, HE 0 | Prova bateria:3722–3744 | sai na 13 |
| A6, 2374 | Pino antigo 0; regra atual 1020 com aviso | Prova bateria:6576; CORTES:1042 | sai na 13 |
| C6c, 3423 | 660, um turno fechado | Pareador recebe marcos e dispõe de fechamento posicional; fixture exata [nao verificado] | sai na 13 |
| v3 F2b, 3765 | 15 indenizados | Faixa implementada; default impede confirmar 15 | do novo |
| v3 F7e, 3963 | Trabalho 630, gozo 30, intra 30, HE 120 | H14 prova gozo e intra 30; restante [nao verificado] | do novo |
| v3 I28, 5458 | HE50 0 | Janela ancorada no dia julgado; fixture exata [nao verificado] | do novo |
| v3 B27, 5559 | 24 ordens, 540 sempre | Ordena e deduplica a entrada | do novo |
| FN2, 6433 | 530 trabalho, 420 intra, HE100 e noturna 110 | Passada global implementada; fixture 420 [nao verificado] | sai na 13 |
| FD6, 6462 | 520 trabalho, 420 intra, HE100 100 | Idem | sai na 13 |

Fontes do novo em `app/ponto/calculador/`: `intrajornada.py:25–37,51–57`, `noturno.py:16–38,63–76`, `he_diaria.py:26–34,108–119`, `dia_e_pares.py:22–47`, `pausa_janela.py:105–118`; H14 em `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:121–125`.

Dos quatro novos, F7e está respondido por `app/docs/CORTES.md:3640` e L-031/032; I28 pela L-097 (`LEIS.md:117`); B27 pela propriedade P3 (`bateria:5561–5566`). **Uma questão de lei permanece, F2b**, sobre o default 60. `BACKLOG.md:1775` e `escala/models.py:164–168,300–309,987–990`. A faixa já tem prova de 15 sem cadastro e 60 com cadastro em `test_v3_intrajornada_julgada.py:76–86`.

## 02/01 12:10 · sessao 9da05cdbd503 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: registrar ressalvas e liberar | onde: app/chamados/services/fila_por_causa.py:248

1. **Vínculo e praça.** A condição consulta exatamente `feriado_vira_folga`, usando o vínculo da data do fato e o município do posto desse vínculo. `app/chamados/services/fila_por_causa.py:165–182,248`.

2. **Chave do mapa.** Todo par com dia apurado entra no mapa, inclusive quando o vínculo é inexistente, com valor `None`. Chamados sem dia dispensam a indexação. Solicitações continuam na gaveta própria. `app/escala/alimentacao.py:371–379`; `app/chamados/services/fila_por_causa.py:230–242`.

3. **Consultas.** O carregador já traz `tipo_escala` e `posto__municipio` por `select_related`. O predicado recebe um conjunto de feriados, mesmo quando vazio, evitando a consulta individual. `app/escala/alimentacao.py:158–170`; `app/escala/models.py:1666–1695`.

4. **Casos de fronteira.**

   - 12x36 e intermitente seguem para os degraus inferiores.
   - 5x2, 6x1 e semanal dependem de `trabalha_em_feriado`, inclusive aos sábados.
   - Feriado coincidente com folga ordinária ainda pode receber a causa do feriado. É comportamento do predicado autorizado, pois ele desconhece a folga ordinária.
   
   `app/escala/models.py:88,1662–1695`.

   As datas de início e término do vínculo são inclusivas. `app/escala/alimentacao.py:231–233,302–306`.

5. **Partição e leitores.** O diff fornecido preserva a precedência, as chaves, os rótulos e uma inserção por chamado. `app/chamados/services/fila_por_causa.py:96–113,224–295`. Quadro e `toques` conservam seus contratos, assim como placar, robô e os produtores de pauta. `app/chamados/services/fila_por_causa.py:298–355,371–433`; `app/core/management/commands/lavrar_badge_navbar.py:64`; `app/api/views_mensageria.py:1606`; `app/folha/management/commands/pre_fechamento.py:46`; `app/escala/services/fase_12x36.py:268`. A periodicidade diária da pauta da supervisão está [nao verificado].

6. **Passivo.** O diff x_4 retira exclusivamente a linha identificada. O contador permanece derivado da lista, com teto preexistente de 15, e a retirada elimina a isenção do arquivo na varredura de violações. `app/core/juizes.py:482,1495`; `app/ponto/tests/test_contract_juiz_feriado.py:106–118`; `app/ponto/tests/test_contract_juiz_celula.py:48–59`. Comparação independente contra a BASE [nao verificado].

7. **Prova.** O teste cobre o plantão, o vínculo histórico, a escala semanal, a ausência de vínculo, a soma e a igualdade de consultas entre uma e quatro pessoas. Os cinco mutantes foram derrubados segundo x_6. Os três controles de abrangência geográfica permanecem. `app/chamados/tests/test_fila_por_causa.py:185–212,313–341`.

8. **Fila de ressalvas.**

   - **F1 — Contagem.** O diff x_4 contém 8 entradas de produto e 38 de teste, dentro dos tetos. A entrega x_5 informa 39 de teste. O `numstat` independente está [nao verificado]. [nao verificado]
   - **F2 — Imprecisão da mensagem do commit.** A afirmação sobre quem tinha trabalho previsto exige a interpretação do predicado autorizado. O próprio teste cria células com `trabalha=True` que permanecem em `feriado_nao_lido`. Cabe precisar a redação, sem alterar a regra aprovada. `app/chamados/tests/test_fila_por_causa.py:260,329,339`.

Quantidade efetiva de chamados que mudarão de causa em produção [nao verificado].

## 02/01 12:09 · sessao 9ea8e63479e3 · - · - · origem=Ronald (tmux)

- `app/escala/utils.py:2395-2425` lê apenas a primeira pausa, assim como as portas antigas da v3 em `app/ponto/calculador/periodo.py:515-522` e `alimentacao.py:643`. O cadastro da porta nova já contempla ambas, por `cadastro.py:73-83`, usando sua duração acumulada e bruto menos previsto.
- A falha restante está em `pausa_janela.py:77-94,103-104`: encontrar uma pausa batida impede examinar as ausentes e atribui fonte `batida` ao conjunto. `intrajornada.py:48-60` passa a indenizar toda a supressão mesmo com a flag desligada. Registrado em `app/docs/BACKLOG.md:3597`.
- Reutilizar as posições já julgadas da ata (`app/ponto/juiz_batida.py:225-274,321-392`), incluindo pausas abaixo do piso e descansos da mesma jornada (`app/ponto/turnos.py:499-565`, `pausa_janela.py:81-84`). Para duas declaradas e uma efetivamente ausente, flag False gera dúvida específica e retém a diferença de HE e indenização. Flag True mantém a conta de supressão. Preservar a distinção de pausa curta, L-031, `app/docs/LEIS.md:79-80`. A causa já chega à lavratura e retém a diferença pelo caminho `intrajornada.py:74-95`, `he_diaria.py:135-179`, `lavratura_dia.py:107-114`.
- Estimativa de 18–30 linhas de produto e 35–55 de testes [nao verificado]. A função atual do v2 fica intacta. [nao verificado]
- Testes com fixture existente 08–19, pausas 12–13 e 16–16:15 (`app/ponto/tests/test_o280_bateria_da_lei.py:1219-1225,6731`):
  - Ambas batidas, qualquer flag: previsto 585, trabalho 585, indenização e HE zero.
  - Só primeira, flag True: trabalho 600, devido 75, gozado 60, indenização/devolução 15, HE excedente zero.
  - Só segunda, flag True: trabalho 645, gozado 15, indenização/devolução 60, HE excedente zero.
  - Uma ausente, flag False: dúvida, ausência sem HE nem indenização afirmadas.
  - Uma única pausa cadastrada de 60, batida 60/20/50: indenização respectivamente 0/40/0, qualquer flag. Guardas existentes em `app/ponto/tests/test_v3_intrajornada_julgada.py:90-119`.
- O caso real col221 consta do anexo x_1, item (3)e. Batidas e resultado individual [nao verificado].

## 02/01 12:09 · sessao 5e583f75f487 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: concluir a leitura do passo 3 antes da 11a | onde: app/docs/LEIS.md:138

**Conferência do aval e do roteiro**

- **(1)** Lista única, três partes, fontes e donos conferem. O mapa já estava previsto. (app/docs/CORTES.md:3944).
- **(2)** A emenda da porta da troca confere. (x_1_aval.txt:6,20).
- **(3)a)** Pela medida informada, 7 pessoas em novembro, 5 em dezembro, B5 e B8 zerados. Ambos os meses abaixo do limite. Recontagem independente [nao verificado].
- **(3)b)** Prova da extra recusada sem reflexo corretamente incluída. (app/docs/CORTES.md:4989).
- **(3)c–g)** Leituras, condições e cinco casos reais conferem. Confirmadas 13 marcas de falha esperada. (x_1_aval.txt:10–14; app/ponto/tests/test_o280_bateria_da_lei.py:1420–6461).
- **(3)h)** Fotografia, prazo, ensaio e preservação do motor velho conferem. (x_1_aval.txt:15).
- **(4)** Ordem 11b, fatia pequena, 12. Tetos 60/120, duas voltas e guarda com AVISO conferem. (x_1_aval.txt:16).
- **(5)** Ordem corrigida. Leitura da lei antes do construtor, cinco RED, lista única, tetos 280/340, duas voltas e retorno ao Ronald conferem. (app/docs/LEIS.md:138; x_1_aval.txt:17).
- **(6), (7) e Proibido:** integralmente contemplados. (x_1_aval.txt:18–22).

**Observações para a execução**

1. Gravar o mapa no commit do marco. (app/docs/LEIS.md:134).
2. Manter as propriedades fixas e os portões de pouso de cada fatia. (CLAUDE.md:39,166). [nao verificado]
3. Registrar se a recontagem usou mês civil ou competência e os minutos afetados. (app/docs/LEIS.md:125; CLAUDE.md:233).
4. Preservar o teto diário cadastrado e a tolerância consumida pelo noturno e pela HE. Art. 58 §1 integral [nao verificado]. (app/docs/CORTES.md:4640; app/ponto/calculador/noturno.py:72; app/ponto/calculador/he_diaria.py:132).
5. Na segunda pausa, respeitar também a ressalva SDF. (app/docs/LEIS.md:81).
6. Contrato da volta no topo do RELATO. Ensaio verde obrigatório antes da abertura da 13. (x_1_aval.txt:15,23). [nao verificado]
7. Dúvidas sem resposta sobem juntas, numeradas, com candidatas lidas e custos. Preservar a resposta atual enquanto não houver corte. (CLAUDE.md:203–227).
8. Preservar os testes verdes respaldados pela regra. Eventual resposta errada segue a L-110. (app/docs/LEIS.md:138).
9. Explicitar selo LEI-AKITA no commit, B3 e igualdade campo a campo do fechamento, espelho e TXT nas quatro competências. (CLAUDE.md:60; .claude/skills/paradas-e-avais/SKILL.md:21; app/docs/CORTES.md:3934).
10. Conferir a frequência dos AVISOS da 11/12 contra o aval anterior, cujo literal está [nao verificado].

**Referências:** nenhuma renomeação demonstrada. Mapa, tolerância e indenização de 4 a 6 horas confirmados. (app/docs/CORTES.md:3944; app/docs/PROMPTS.md:3636,1221). Peça f11g, logs recentes e avais de janeiro na cópia [nao verificado].

## 02/01 12:09 · sessao eb9fe2dd405f · - · - · origem=Ronald (tmux)

**Item (3) d) — fatia 10 responde parcialmente.**

A regra escrita manda a justificativa aprovada abonar `max(0, previsto − todo trabalho do dia)`, inclusive quando falta a saída informada, sem perda de DSR. `app/docs/CORTES.md:922`

- B09, com trabalho determinado, já responde: 480 − 120 = **360 minutos abonados**, sem falta, desconto de pontualidade ou furo. `app/ponto/tests/test_v3_lavratura_dia.py:66-71,115-118`
- Col428, 25/09: 660 − 589 = **71 minutos**. A fórmula nova existe, mas a reprodução integral desse caso no novo está [nao verificado]. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84-99,113-118`
- Col789, 11/10: 440 − 0 = **440 minutos**. A entrada sem saída continua aberta, e o caso B09 aberto afirma expressamente abono `None`. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:60-82,102-111`; `app/ponto/tests/test_v3_lavratura_dia.py:71`

O defeito restante está em `app/ponto/calculador/noturno.py:51-52,70-72` e `app/ponto/calculador/lavratura_dia.py:60,87`. Trabalho indeterminado deixa o saldo abonável indeterminado, apesar da aprovação.

Proposta para a fatia pequena: aproveitar a dispensa já julgada na ata (`app/escala/services/leitor_celula.py:134-145`) e o trabalho conhecido dos pares fechados (`app/ponto/calculador/pontualidade.py:126-153`). Abonar somente o saldo quando a saída faltante estiver efetivamente dispensada. Preservar dúvida nas demais situações. Estimativa de 8–15 linhas de produto e 15–25 de teste [nao verificado].

A soma mensal já consome o abono do dia. `app/ponto/calculador/fechamento.py:27,58,114`. O DSR não recebe falta descoberta no aberto aprovado, mas pode permanecer indeterminado pelo trabalho semanal desconhecido. `app/ponto/calculador/lavratura_dia.py:111`; `app/ponto/calculador/ajustes_semanais.py:138-149`.

## 02/01 12:07 · sessao 98c117851d34 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 4 | proximo: corrigir os caminhos de fecho e repetir o ensaio | onde: x_3_troca.txt:42-496

**Os quatro pontos da 5ª rodada**

- D1. Parcial. A espera agora recalcula os trechos com a vigia ligada, mas uma queda durante `encerra_vigia()` pode deixar rotinas sem esperar. x_3_troca.txt:174-194,434-447,490-493.
- D2. Fechou. Segundos e rotinas usam `trechos()`. x_3_troca.txt:188,422-447.
- D3. Parcial. Religa a vigia e espera as rotinas, mas permanece um caminho de erro incompleto. x_3_troca.txt:42-57.
- D4. Fechou imediatamente após religar a rede. Permanece uma brecha nas conferências posteriores. x_3_troca.txt:457-460,473-474.

**O que segura hoje**

1. **(e)** D1: uma queda na última pergunta pode provocar a volta e atingir novas rotinas depois da espera de 900 segundos. A lista final não espera essas rotinas terminarem. x_3_troca.txt:490-496.
2. **(d/e)** D3: `caiu()` pode conservar os 512 MB sem conferir serviços, batida ou executar o vigia das pautas. Se o erro original estiver em `quedas()`, o próprio tratamento repete a função defeituosa. x_3_troca.txt:48-57.
3. **(d)** Ao vencerem os 120 segundos, `volta()` ainda espera `foto()`, cujo teto é de 60 segundos, antes de restaurar o arquivo. x_3_troca.txt:33-39,77-80,287-289,381-386.
4. **(c)** D4: diferença de configuração detectada nas conferências posteriores somente produz erro no resultado. Pode deixar o banco novo diferente do autorizado. x_3_troca.txt:439-447,473-474,491-496.

**Demais conferências**

- (a) Reserva, trava e releitura dos impedimentos contempladas. x_6_lancador.txt:10-20; x_3_troca.txt:327-350.
- (b) Duas cópias integrais, conferência, hora e tamanho contemplados. x_3_troca.txt:138-155.
- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. Janela e marca exclusiva contempladas. x_3_troca.txt:168-171,345-350.
- (d/e) Batida verdadeira e vigia pela porta dos crons contemplados no caminho normal. x_3_troca.txt:481-489; bin/cron_run.sh:11-25.

**Observações**

- Ensaio a 256 MB com vigia completo, reserva efetiva e publicação do AVISO [nao verificado].
- Os anexos `x_*` estão ausentes da cópia. Conferência feita pelo dado raspado.
- A revisão vermelha impede a largada. x_6_lancador.txt:8-9.

## 02/01 12:07 · sessao 53edfdf90627 · O280 · leitura · origem=Code

RESUMO: achado 4 do novo, 9 do velho | proximo: confirmar o cadastro dos 60 min, fechar d) e e), reapontar a bateria | onde: app/ponto/tests/test_o280_bateria_da_lei.py:1420

## 1. Os 13 casos

Há **13 decoradores ativos**, entre 15 ocorrências textuais. As outras duas são comentários sobre o funcionamento dos pinos. B:50,1351.

Referências abreviadas: `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`; `C` = `app/ponto/calculador/`.

`rodar` chama o VELHO por `get_motor().calcular_mes()`. `v3` e `v3c` chamam o VELHO e depois `periodo.reler()`. A porta independente atual é `fechar_mes_v3`. B:1307,145,3704,4924; C/fechamento.py:120.

| Teste | Resposta da regra, motor exercido e destino | [nao verificado]
|---|---|
| `test_F2b_PINADO_o_intervalo_de_15_min_da_faixa_4h_6h_e_suprimido` | 15 min no gabarito. VELHO, `rodar`. Novo depende da decisão sobre os 60 de fábrica. **do novo**. B:1420,1450; C/intrajornada.py:36. |
| `test_F10h_INTERVALO_a_pausa_entre_pares_nao_e_suprimida` | Trabalho 660, intra 0, dobra 660. VELHO, `rodar`. Novo soma o descanso entre blocos da mesma jornada. **sai na 13**. B:1748,1710; C/intrajornada.py:26-27. |
| `test_F10h_PINADO_a_cauda_do_feriado_leva_a_prorrogacao_da_jornada` | Noturno 480/548,57 legais, HE100 noturna 480. VELHO, `rodar`. Novo prorroga pela jornada. **sai na 13**. B:1762; C/noturno.py:16-38. |
| `test_F7g_PINADO_a_prorrogacao_e_da_jornada_nao_do_turno_pareado` | Trabalho 660, noturno 480/548,57; VELHO, `rodar`. Novo agrupa pela identidade da jornada. **sai na 13**. B:1997,1965; C/noturno.py:61-77. |
| `test_F7c_PINADO_o_mesmo_dia_no_12x36_paga_a_pausa_como_trabalho` | Trabalho 270, pausa descontada 60, HE zero. VELHO, `rodar`. Novo já tem prova correspondente. **sai na 13**. B:2169,3725,6730. |
| `test_A6_PINADO_o_par_alem_do_teto_do_dia_NAO_fecha` | Gabarito antigo: zero trabalho, turno aberto. VELHO, `rodar`. Lei posterior: 1.020 min com aviso, pois 960 deixou de cortar o par. Novo segue o corte posterior. **sai na 13**, com gabarito atualizado. B:2373; app/docs/CORTES.md:1042,3178; C/dia_e_pares.py:55-57. |
| `test_C6c_PINADO_a_lei_pede_que_o_dia_pague_660` | L-115, trabalho 660, turno fechado. VELHO, `rodar`. Novo tem o leitor da saída posicional. Resultado exato [nao verificado]. **sai na 13**, mediante prova. B:3422; app/ponto/turnos.py:942,1067-1095. |
| `test_v3_F2b_PINADO_a_faixa_de_4h_6h_espera_a_DECISAO_DE_CADASTRO` | 15 min no gabarito. NOVO, `v3` por releitura. Ainda contém o portão de 360; a fatia 6 já o eliminou, mas recebe o cadastro de 60. **do novo**. B:3764; C/periodo.py:329; C/intrajornada.py:36. |
| `test_v3_F7e_PINADO_o_descanso_que_HOUVE_nao_se_indeniza` | Trabalho 630, gozado 30, indenizado 30, HE 120. NOVO, `v3`, com geometria herdada. A fatia 6 soma o vão julgado da mesma jornada. **sai na 13**. B:3962; C/intrajornada.py:26-27; app/docs/CORTES.md:3640. |
| `test_v3_B_I28_PINADO_o_minuto_fora_do_marco_nao_gera_HE` | HE50 zero. NOVO, `v3c`, com janela herdada. Fatia 3 já ancora pelo dia julgado e recorta a base da HE. **sai na 13**. B:5457; C/pausa_janela.py:53-75,111-120. |
| `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia` | 540 min nas 24 ordens. NOVO, `v3c`, com limpeza herdada. Entrada independente ordena as marcas antes do pareamento. **sai na 13**. B:5558; C/dia_e_pares.py:22-41. |
| `test_FN2_os_diurnos_que_saem_sao_os_do_DIA_antes_do_noturno_de_qualquer_par` | Gabarito: trabalho 530, intra 420, dobra 110, HE100 noturna 110. VELHO, `rodar`. Novo acerta a ordem diurno/noturno, mas o gabarito integral precisa de prova. **do novo**. B:6432; C/he_diaria.py:26-34,110. |
| `test_FD6_12x36_o_suprimido_maior_que_o_par_sai_da_dobra_do_DIA` | Gabarito: trabalho 520, intra 420, dobra 100. VELHO, `rodar`. Novo tem a passada integral, mas falta provar os 420 de suprimido. **do novo**. B:6461; C/intrajornada.py:26-49; C/he_diaria.py:110. |

**Destino proposto:** 9 saem na 13 e 4 ficam na conta do novo, incluindo dois pinos do mesmo F2b. A execução integral dos casos na porta independente permanece [nao verificado].

## 2. Lei escrita e pergunta ao Ronald

- **F2b, dois pinos:** INTRA-4H-A-6H-INDENIZA já decide `max(cadastro, piso)` e tolerância de 10 min. A fatia 6 já possui gabaritos de 360 min com cadastro zero → 15 e cadastro 60 → 60, ambos com escala indenizável. app/docs/BACKLOG.md:1775; app/ponto/tests/test_v3_intrajornada_julgada.py:76-88.
- **FN2 e FD6:** a passada por dia está decidida. A ressalva é que os testes injetam 420 pelo perfil antigo e usam vãos superiores a três horas. O novo pode reconhecer esses blocos como uma jornada e computar o descanso no gozo. O valor integral precisa ser conferido pela regra vigente da jornada antes de reapontar os testes. B:6443,6470; app/docs/BACKLOG.md:3003; app/docs/CORTES.md:3640; C/intrajornada.py:26-27.

**Onde nascem os 60 minutos**

- Modelo: `PositiveSmallIntegerField(default=60)`. app/escala/models.py:168.
- Migration: acrescentou o campo com `default=60`. app/escala/migrations/0018_escala_universal_intervalo.py:12-17.
- Formulário: apresenta o valor existente; vazio na criação grava 60, vazio na edição conserva o anterior. app/templates/escala/wizard_tipo_escala.html:96-100.
- Escritor: somente substitui o valor quando recebe dígitos. app/escala/services/cadastro_tipo.py:243-251.
- O modo `duracao` é derivado da ausência dos horários fixos. Ele, sozinho, não comprova digitação. app/escala/models.py:300-310,987.

O inteiro persistido não distingue 60 digitado de 60 herdado. A existência de histórico capaz de recuperar essa origem está [nao verificado].

**Pergunta única de lei, 2 pinos, 1 caso distinto:** Ronald, os 60 minutos herdados automaticamente contam como cadastro para o `max(cadastro, piso)` na faixa superior a 4h até 6h, ou devem aguardar confirmação do DP, prevalecendo os 15 minutos do piso até essa confirmação? A marca de indenização continua decidida pela L-031. B:3764-3790; app/docs/LEIS.md:79-80. Quantidade atual de pessoas atingidas [nao verificado].

## 3. Justificativa aprovada — item d)

**A fatia 10 resolve parcialmente. Ainda precisa de cura.**

- A aprovação entra em `fatos.justificadas`; o abono integral recebe `max(0, previsto − trabalho)`. C/pontualidade.py:55; C/lavratura_dia.py:60-62,87.
- B09, turno fechado: 480 − 120 = **360 abonados**, sem falta, atraso ou antecipada. app/ponto/tests/test_v3_lavratura_dia.py:69.
- B09, turno aberto com justificativa aprovada: o próprio teste ainda exige `trabalho=None`, `abono=None`, embora o realizado seja zero. app/ponto/tests/test_v3_lavratura_dia.py:71.
- É a figura de col789, 11/10: **440 − 0 = 440**. O teste antigo permanece pinado e o gêmeo registra zero abonado. app/ponto/tests/test_v3_justificativa_ate_previsto.py:103-111.
- Col428, 25/09: pelo gabarito de 589 realizados, **660 − 589 = 71**. A fatia 10 tem a fórmula para trabalho conhecido; o resultado exato nessa fixture, com segundos, está [nao verificado]. app/ponto/tests/test_v3_justificativa_ate_previsto.py:114-118.

**Cura proposta:** na lavratura, reconhecer a aprovação com turno aberto e usar somente o trabalho fechado já conhecido, preservando outras dúvidas reais. Completar o saldo sem inventar saída, conforme app/docs/CORTES.md:922. Estimativa de 8–15 linhas de produto e 20–30 de teste [nao verificado].

## 4. Segunda pausa — item e)

A primeira pausa isolada é lida em `app/escala/utils.py:2416-2425`, usada pelo v2 em `app/ponto/motor_calculo_v2.py:1580-1585`. O leitor antigo do calculador também a usa em C/periodo.py:517-522 e C/alimentacao.py:643.

**A fatia 4 atual já lê as duas:** `pausas_do_dia`, soma do cadastro e diferença entre bruto e previsto. C/cadastro.py:72-83. Há teste de 720 − 170 = 550. app/ponto/tests/test_v3_cadastro_por_dia.py:62.

O defeito restante está em dois pontos:

- Uma pausa batida impede a avaliação das demais pausas fixas. C/pausa_janela.py:76-93.
- A fonte global vira `batida`; a intrajornada só pede confirmação quando todas as fontes são `sem pausa julgada`. Uma pausa ausente pode, portanto, ser indenizada mesmo com a escala desmarcada. C/pausa_janela.py:107-108; C/intrajornada.py:51-57.

**Menor desenho:** usar a cadeia existente de todas as pausas e os descansos julgados, identificando a pausa sem registro. Com a marca desligada, publicar dúvida; ligada, aproveitar o cálculo existente de suprimido e devolução. A guarda atua somente quando há mais de uma pausa declarada. C/pausa_janela.py:76-108; C/intrajornada.py:49-60; app/escala/utils.py:354.

Casos propostos sobre a fixture DOIS, 08h–19h, pausas de 60 e 15 min, previsto 585 (B:1219-1224):

| Caso | Resposta esperada pela L-031 |
|---|---|
| Primeira batida, segunda ausente, desmarcada | Dúvida sobre os 15 min, sem indenização ou HE definitiva. |
| Primeira batida, segunda ausente, marcada | Trabalho 600, indeniza 15, devolve 15 ao limite, HE zero. |
| Segunda batida, primeira ausente, marcada | Trabalho 645, indeniza 60, devolve 60, HE zero. |
| Ambas batidas integralmente | Trabalho 585, indenização e HE zero. |
| Primeira de 49 min, segunda de 15 | Indeniza 11, independentemente da marca. |
| Primeira de 50 min, segunda de 15 | Suprimido 10, indenização zero. |
| Dia cadastrado com uma única pausa | Mesmos resultados anteriores. |

Fonte dos gabaritos propostos: app/docs/LEIS.md:79-80; C/intrajornada.py:49-60,96.

**Estimativa total de d) e e):** 28–45 linhas de produto e 65–90 de teste [nao verificado]. Cabe propor a fatia pequena, usando o leitor atual, sem alterar `app/escala/utils.py`. Os horários reais de col221 e o impacto em produção permanecem [nao verificado].

## 02/01 12:05 · sessao e0dccdc72d89 · O280 · leitura · origem=Code

RESUMO: contrato pronto | perguntas 1 | proximo: topo do RELATO | onde: app/docs/RELATO.md:5

# O280 — Contrato da volta no mesmo dia

**Premissa:** a fatia 13 continua fechada. Até a troca autorizada pelo Ronald, quem paga é o v2. (`app/docs/CORTES.md:4985,5011`, anexo x_1)

## 1. O que a troca muda no banco

- **DiaPago:** dinheiro diário, ajuste mensal, rubricas, furos e procedência da versão que paga. (`app/ponto/models.py:319-418`)
- **FechamentoMensal:** valores mensais, previsto, realizado, DSR, banco de horas e motivos de retenção. (`app/ponto/services/fechamento.py:1424-1454`)
- **RetratoFolha:** fotografia das pessoas aptas ou retidas e respectivas causas. (`app/folha/models.py:389-450`)
- **Pendências:** projeções de HE, Cadastro × Realidade, furos e lista Resolver. (`app/ponto/services/he_pendente_lavrado.py:238-265`, `app/ponto/services/cxr_na_lista.py:142-155`, `app/escala/models.py:2183-2196`, `app/chamados/models.py:5652-5718`)
- Escopo: todas as competências abertas atingidas, incluindo 11 e 12/2026 e 01/2027, por empresa. A situação efetiva de cada uma está [nao verificado].
- Ficam intactas as entregues, guardadas, trancadas e com pagamento ou holerite publicado, inclusive os recortes já entregues por rescisão. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:30-45`, `app/folha/services/rescisao_veredito.py:168-225`)
- A guarda genérica é insuficiente para cumprir esse contrato. A L-113 permite recálculo de exportadas fora da guarda específica. A troca tem de delimitar expressamente as abertas. (`app/ponto/services/fechamento.py:755-800`)

## 2. O que se fotografa antes

- Todas as linhas de DiaPago, nas duas versões, FechamentoMensal, retratos e pendências derivadas, incluindo identidades, carimbos e registros ausentes. (`app/ponto/models.py:319-418,424-505`, `bin/snapshot_o263_comp10.py:97-154`)
- Inventário de decisões, aprovações, batidas, ajustes, eventos pendentes e exportações, para identificar atos posteriores à foto. (`app/ponto/models.py:1348-1424`, `app/escala/models.py:2149-2179`, `app/folha/models.py:106-141`)
- Foto em `logs/O280/volta/`, com tenant, empresa, competência, instante, commit, contagem e SHA-256. Segunda cópia durável proposta [nao verificado]. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-22`, `bin/snapshot_o263_comp10.py:196-202`)
- Tamanho indicativo: os 14.819 dias com batida fornecidos equivaleriam a 29.638 linhas em duas versões. Acrescentando ajustes e mensais das 577 pessoas em ambos os meses, aproximadamente 33.100 linhas. (`app/ponto/models.py:319-330`, anexo x_1)
- Incluindo todos os dias civis de novembro a janeiro, sob a mesma hipótese de população, aproximadamente 111 mil linhas, antes das projeções. Contagem real e tamanho em bytes [nao verificado].
- A foto presta se puder ser relida, se as contagens e hashes conferirem, se todas as chaves resolverem e se o ensaio de restauração reproduzir o conteúdo fotografado. (`bin/restore_o263_comp10.py:112-176`)
- O instrumento O263 cobre mensal e diário. Sua extensão aos demais dados da O280 precisa ser provada antes da troca. (`bin/snapshot_o263_comp10.py:97-154`)

## 3. Como se volta

**Escolha: recalcular pelo v2 com os fatos vigentes.** O escritor preserva os atos administrativos e recompõe mensal e diário. A foto integral fica como recurso de emergência, condicionado à ausência de atos posteriores que seriam perdidos. (`app/ponto/services/fechamento.py:1405-1515`, `bin/restore_o263_comp10.py:112-176`)

| Passo | Responsável | Tempo estimado |
|---|---|---|
| Suspender emissões, delimitar abertas, fotografar estado do incidente e drenar escritores em curso | Sessão e DP | 5–10 min [nao verificado] |
| `git revert <commit-da-troca>` e `bin/deploy.sh --sem-migrate` | Sessão | 5–10 min [nao verificado] |
| Regravar competências abertas pelo v2 | Sessão | 21 min/competência nas quatro empresas |
| Relavrar projeções, conferir hashes e liberar a folha | Sessão e DP | 10–15 min [nao verificado] |

Fontes dos passos: `CLAUDE.md:174-176`, `bin/deploy.sh:30-42,302-396`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-35`.

- **Orçamento:** aproximadamente duas horas para três competências. Duração efetiva da volta [nao verificado].
- O commit da troca deve ser reversível isoladamente. O código do v2 permanece na árvore durante toda a garantia. (`CLAUDE.md:174`, anexo x_1, item 3h) [nao verificado]
- Executar `recalcular_fechamento --empresa E --mes M --ano A --apply` para cada recorte autorizado, pelo tenant correspondente. (`app/ponto/management/commands/recalcular_fechamento.py:112-130,194-218`)
- Reconferir entrega antes da escrita. A ausência de `--motivo-exportada` não constitui proteção suficiente. (`app/ponto/services/fechamento.py:755-800`)
- Relavrar retrato e Resolver pelos comandos escopados. HE pendente e CxR exigem prova adicional de escopo e efeitos sobre decisões automáticas. (`app/folha/management/commands/lavrar_retrato_folha.py:147-190`, `app/chamados/management/commands/reconstruir_lista_resolver.py:50-80`, `app/ponto/services/he_pendente_lavrado.py:186-215`)
- Durante a volta, ficam indisponíveis emissão mensal, rescisão e confirmação de números afetados. A recepção de batidas continua. (`CLAUDE.md:124-125`, `app/ponto/registro_batida.py:241-286`)
- O mecanismo de suspensão dos escritores financeiros sem interromper batidas ainda precisa ser demonstrado [nao verificado]. O HUP não interrompe comandos em execução. (`bin/deploy.sh:38-42`)

## 4. O que nasceu no meio

- **Decisão de HE:** conservar decisão, autoria e minutos apresentados. Diferença entre a decisão e a conta v2 vai para revisão do DP. (`app/ponto/portas/he.py:187-199,224-259`)
- **Aprovação:** conservar status, autor, data e observação. Apresentar ao DP os números alterados. (`app/ponto/services/fechamento.py:1405-1454`)
- **Ajuste e justificativa:** conservar o ato aprovado e recalcular suas consequências. (`app/ponto/services/justificativa.py:357-411`)
- **Batida:** conservar todas as marcas recebidas e reconciliar os eventos pendentes antes de liberar a folha. (`app/ponto/registro_batida.py:241-286`, `app/escala/models.py:2149-2179`)
- **TXT ou rescisão já emitidos:** preservar conteúdo, hash e trilha. Excluir o recorte entregue da regravação e apresentar ao DP o exportado e o devido pelo v2. (`app/folha/models.py:182-201`, `app/folha/services/rescisao_emissao.py:94-116`, `app/docs/LEIS.md:127`)

## 5. Ensaio obrigatório na sombra

1. Preparar `bin/sombra.sh --refazer`, com cobertura das competências e semanas de fronteira. (`CLAUDE.md:159`, `bin/sombra.sh:4-29`)
2. Fotografar o estado v2, os recortes protegidos e os resultados dos leitores reais. (`app/ponto/management/commands/recalcular_fechamento.py:64-92`)
3. Exercitar a candidata da troca. Simular uma rodada sem atos novos e outra com HE, aprovação, ajuste, batida e tentativa de exportação. (`CLAUDE.md:22-23`, anexo x_3)
4. Reverter a candidata e recalcular pelo v2 **no mesmo banco**, com o mesmo instante de referência, sem restaurar o banco entre as etapas. (`bin/sombra.sh:587-628`)
5. Comparar cada rubrica, dia, ajuste, mensal, retenção e papel com a resposta v2 para os mesmos fatos. Conferir também a segunda execução, pela idempotência. (`CLAUDE.md:14-16,39-45`)
6. Exigir hashes idênticos dos protegidos, conservação dos atos novos, prova da frota inteira, medida da porta e duração dentro da janela. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-35`)
7. **VERMELHO:** qualquer dinheiro divergente, ato perdido, escrita em entregue, emissão concorrente indevida, lavratura incompleta, leitor divergente ou tempo excedido. (`CLAUDE.md:166-176`)
8. O ensaio certifica a reversão. A certificação do v3 continua pela bateria da regra. Sem ensaio de volta verde, a 13 não abre. (`CLAUDE.md:39-60`, anexo x_1, item 3h) [nao verificado]

## 6. Até quando vale

Proposta: a garantia integral termina na primeira entrega de números do v3, após aceite do Ronald. A partir desse fato, a reversão financeira fica limitada às abertas e as diferenças das entregues seguem ao DP. Marco de encerramento específico [nao verificado]. (`app/folha/export.py:726-764`, `app/docs/LEIS.md:127`)

## 7. Palavra do Ronald

**1.** Confirma que a janela de volta termina com a primeira entrega do v3, reservando duas horas no dia da troca e mantendo as emissões suspensas até seu aceite? Prazo e condição de encerramento [nao verificado].

**Estado:** contrato em papel. Nenhum arquivo alterado. Execução da reversão, tempos reais e ensaio verde [nao verificado]. [nao verificado]

## 02/01 12:05 · sessao 2818126c5a29 · - · - · origem=Ronald (tmux)

- A troca e a volta devem respeitar a fronteira por empresa e competência. Excluir entregues, trancadas, guardadas, holerites publicados e competências pagas externamente. A situação efetiva da 12/2026 está [nao verificado]. `.claude/skills/dinheiro-e-exportacao/SKILL.md:19-34`, `app/folha/export.py:726-798`, `app/folha/services/competencia_paga.py:23-64`, `app/docs/CORTES.md:3407`.
- Conservar atos administrativos, decisões de HE, justificativas, ajustes e batidas. Recalcular pelos fatos vigentes com o v2. O recálculo preserva carimbos de aprovação, e os minutos da decisão de HE constituem fotografia da decisão humana. `app/ponto/services/fechamento.py:1405-1430`, `app/ponto/portas/he.py:187-259`, `app/ponto/services/justificativa.py:357-411`.
- Recepção de batida permanece disponível. A lei veda barrá-la, inclusive quando falha o recálculo. `CLAUDE.md:124-125`, `app/ponto/registro_batida.py:235-284`.
- Refazer projeções `RetratoFolha`, HE e `CasoResolverLavrado`. Atenção ao reconstruir Resolver, cujo filtro expande o recorte para todas as chaves da pessoa, inclusive outras competências. CxR também grava fotografia global. Exigir prova de preservação de segmentos protegidos. `app/folha/management/commands/lavrar_retrato_folha.py:145-192`, `app/ponto/services/he_pendente_lavrado.py:186-265`, `app/chamados/services/lista_resolver_lavrada.py:455-481`, `app/ponto/services/cxr_na_lista.py:142-155`.
- Suspender emissões de TXT mensal e rescisório durante a janela de retorno. A rescisão pode nascer mesmo com a competência mensal aberta. Se escapar um TXT, conservar arquivo, hash e trilha, congelar o recorte entregue e apresentar diferenças ao DP. `app/folha/services/rescisao_veredito.py:168-225`, `app/folha/services/rescisao_emissao.py:94-116`, `app/folha/models.py:106-128,182-199`.
- A trava existente de entrega funciona até o commit de uma transação e serializa revisão de batidas. Uma chave operacional persistente exclusiva para impedir TXT durante a troca está [nao verificado]. `app/folha/export.py:657-677`.
- Propor fim da garantia por aceite expresso de Ronald após a prova final, antes da primeira entrega com números v3. O prazo literal de extinção da volta permanece [nao verificado].

Nenhum arquivo foi alterado e nenhum ensaio executado.

## 02/01 12:05 · sessao f15e6ae225f1 · O280 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: leituras independentes e antecipar as dúvidas de lei da 11a | onde: app/docs/LEIS.md:138

**Divergência no roteiro**

- Item **(5)**, passos 3 e 4: a L-110 exige resolver pela lei ou encaminhar as dúvidas pertinentes antes de construir. O roteiro colocou essa leitura depois da construção. A emenda do aval altera apenas a bateria que abre a troca. (app/docs/LEIS.md:138, x_1_aval.txt:20).

**Conferência dos demais itens**

- (1) Lista única, três partes, donos e fontes corretos. O mapa entra no commit do marco. (app/docs/CORTES.md:3944, app/docs/LEIS.md:134).
- (2) A emenda da porta confere. Explicitar as propriedades fixas e os portões de pouso de cada fatia. (CLAUDE.md:39,166). [nao verificado]
- (3)a) B5, B8, limite mensal e encaminhamento ao DP conferem. A nova contagem está [nao verificado].
- (3)b) Prova da extra recusada sem reflexo incluída corretamente. (app/docs/CORTES.md:4989).
- (3)c) Preservar o teto diário cadastrado, inclusive no turno partido, e a resposta consumida pelo noturno e pela HE. O art. 58 §1 integral está [nao verificado]. (app/docs/PROMPTS.md:3636, app/ponto/calculador/noturno.py:72, app/ponto/calculador/he_diaria.py:132).
- (3)d) Conferir a fatia 10 antes de construir. A regra da justificativa já existe. (app/docs/BACKLOG.md:792).
- (3)e) Aplicar a L-031 à pausa faltante, incluindo a ressalva SDF. Preservar a função antiga. (app/docs/LEIS.md:79–81, app/escala/utils.py:2395).
- (3)f) Os cinco casos e a inclusão dos de outubro conferem. (x_1_aval.txt:13).
- (3)g) Confirmadas 13 marcas de falha esperada. A regra dos dias de 4 a 6 horas existe. (app/ponto/tests/test_o280_bateria_da_lei.py:1420–6461, app/docs/PROMPTS.md:1221).
- (3)h) Falta explicitar o contrato no topo do RELATO e o ensaio de volta verde como condição da 13. (x_1_aval.txt:15,23). [nao verificado]
- (4) Ordem, tetos, duas voltas e guarda com AVISO conferem. (x_1_aval.txt:16).
- (5) Tetos, raiz única, dependências e retorno ao Ronald conferem. Preservar as respostas certas da tabela. Teste eventualmente baseado em resposta errada deve seguir a L-110. (x_1_aval.txt:17, app/docs/LEIS.md:138).
- (6), (7) e todos os proibidos estão contemplados. (x_1_aval.txt:18–22).
- Rito: falta explicitar o selo LEI-AKITA no commit e a permanência do portão B3. (CLAUDE.md:60, .claude/skills/paradas-e-avais/SKILL.md:21).
- Dinheiro: conferir também fechamento, espelho e TXT, campo a campo, nas quatro competências. (app/docs/CORTES.md:3934).
- Referências anteriores confirmadas, sem renomeação demonstrada. A peça f11g, os logs recentes, os avais de 02/01 e a frequência de AVISO da 11/12 na árvore atual ficam [nao verificado].

O item (5) aguarda a correção da ordem indicada. Os demais itens independentes podem seguir. (CLAUDE.md:194–210).

## 02/01 12:05 · sessao cf4b690d4fa6 · O280 · leitura · origem=Code

RESUMO: nao manda | proximo: pedido ao construtor | onde: app/ponto/calculador/pontualidade.py:181-185

**1. Autoridades lidas**

- **CLT, art. 58, §1 — nao manda.** A cópia registra os trechos «nao excedentes de cinco minutos» e «observado o limite maximo de dez minutos diarios». A redação integral do artigo está [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:3452-3454`.
- **L-084 — nao fala.** «entrada E saida, as DUAS, a mais de 3 h dos seus marcos = o TURNO INTEIRO esta em outro horario». «UMA ponta longe desconta normalmente». `app/docs/LEIS.md:118`.
- **L-093 — nao fala.** «`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`». Estabelece o teto do desconto. `app/docs/LEIS.md:113`.
- **TOLERANCIA-PELO-CADASTRO — nao manda.** «atraso e HE leem a MESMA regra do cadastro Sindicato.tolerancia_marcacao_min e tolerancia_dia_min». «Sindicato sem valor = lei (5/10)». `app/docs/PROMPTS.md:3636`.
- Sua reafirmação diz «por marcacao e por dia». `app/docs/CORTES.md:4640`.

**2. Turno partido**

- CLT, L-084 e L-093 não especificam o tratamento das duas pontas intermediárias nos trechos localizados. `app/ponto/tests/test_o280_bateria_da_lei.py:3452-3454`, `app/docs/LEIS.md:113,118`.
- TOLERANCIA-PELO-CADASTRO proíbe expressamente «tolerancia "por turno" (outra fatia)». O limite permanece diário. `app/docs/PROMPTS.md:3636`.
- O aval x_1, item (3)c, resolve expressamente as pontas de cada bloco. O código já reconhece como pontas a saída do primeiro bloco e a entrada do segundo quando o vão cadastrado supera 120 minutos. `app/escala/servico_jornada.py:114,130-157`, `app/ponto/calculador/pontualidade.py:101-107`.

**3. Mecanismo atual e leitores**

- `_pontas` registra todo delta em `variacoes`, antes de distinguir se o marco é ponta ou pausa. `app/ponto/calculador/pontualidade.py:95-108`.
- `pontualidade_dos_julgados` calcula o máximo individual e a soma absoluta de todas as variações. `tolerada=True` esvazia as listas de atraso e antecipada. `app/ponto/calculador/pontualidade.py:180-190`.
- O resultado publica `variacoes` e `tolerada` conjuntamente. `app/ponto/calculador/pontualidade.py:18,205`.
- **Volta da pausa:** `noturno_dos_julgados` usa ambos para remontar o início do trecho trabalhado ao marco cadastrado. Isso altera trabalho e noturno. `app/ponto/calculador/noturno.py:29-38,67-77`.
- **Perdão da HE:** `he_diaria` retorna resultado zerado quando `p.tolerada` e o excesso cabe na soma das variações. `app/ponto/calculador/he_diaria.py:121,148-150`.
- **HE semanal:** `noturno` também publica os trechos tolerados, descontados do excedente semanal. `app/ponto/calculador/noturno.py:107-116`, `app/ponto/calculador/ajustes_semanais.py:32-40,97`.
- **Lavratura:** existe um leitor adicional. A composição do previsto usa `p.tolerada` para reconhecer o saldo perdoado. Sem tratá-lo, o atraso removido pode reaparecer como descoberto/furo. `app/ponto/calculador/lavratura_dia.py:81,92-111`.

**4. Pedido mínimo ao construtor**

- Em `Pontualidade`, acrescentar `variacoes_pontas` e `tolerada_pontas`. Inicializar também nas respostas pendentes e zeradas. `app/ponto/calculador/pontualidade.py:18,128-129`.
- Em `_pontas`, recolher as variações das pontas usando o booleano `ponta` que já existe. Reutilizar o alinhamento atual. `app/ponto/calculador/pontualidade.py:95-108`.
- Aplicar a mesma régua cadastrada às duas coleções. Usar `tolerada_pontas` para o perdão de atraso/antecipada, com um único teto diário. Conservar cobertura, crédito e L-093. `app/ponto/calculador/pontualidade.py:180-205`.
- Preservar `variacoes` e `tolerada` integrais para noturno, HE diária e semanal. `app/ponto/calculador/noturno.py:73,108-116`, `app/ponto/calculador/he_diaria.py:149`.
- Na lavratura, quando somente as pontas forem toleradas, reconhecer o resíduo positivo até os minutos de pontualidade perdoados. Preservar eventual déficit da duração da pausa e o tratamento atual do excedente. `app/ponto/calculador/lavratura_dia.py:92-111`.
- Estimativa para c) de 20–30 linhas de produto e 50–75 de teste [nao verificado]. Aproveitar os cenários de `app/ponto/tests/test_o280_bateria_da_lei.py:6865-6928` e `app/ponto/tests/test_v3_noturno_dos_julgados.py:26-64`.
- Padrão **Single Source of Truth**, reutilizando a classificação existente. `app/docs/GLOSSARIO.md:11`, `app/ponto/calculador/pontualidade.py:101`.

**Testes RED propostos — minutos, régua 5/10** [nao verificado]

| Caso | Resposta esperada |
|---|---|
| col28, 08/11/2026 | Atraso 0, antecipada 0, demais rubricas iguais. Horários exatos [nao verificado]. Anexo x_1, caso de origem. |
| 08:04–12:30 / 13:30–17:00 | 0/0, pontas 4, soma integral 64, trabalho 476. `pontualidade.py:181-190` |
| 08:06–12:00 / 13:00–17:00 | 6/0. `test_o280_bateria_da_lei.py:6911` |
| 08:05–12:00 / 13:00–16:55 | 0/0. `test_o280_bateria_da_lei.py:6912` |
| Partido 08:02–11:58 / 15:02–18:58 | Soma 8, 0/0. `pontualidade.py:101-107,181-185` |
| Partido 08:03–11:57 / 15:03–18:58 | Soma 11, atraso 6, antecipada 5. `test_o280_bateria_da_lei.py:6912` |
| Noturno 22:04–02:30 / 03:30–06:00 | 0/0, trabalho 416, noturno e HE preservados. `noturno.py:29-38,73-77` |

Cenários novos derivados por leitura, execução [nao verificado].

**5. Contraexemplo à alteração do campo compartilhado**

Cadastro 22:00–06:00, pausa 02:00–03:00. Batidas 22:00–02:30 / 03:30–06:00. O trabalho real é 420 minutos. Se apenas a flag compartilhada passar a ignorar a pausa, `retorno` deslocará 03:30 para 03:00, produzindo **450 minutos de trabalho, 30 indevidos**, com reflexo no noturno. `app/ponto/calculador/noturno.py:29-38,73-77`. Execução [nao verificado].

O campo separado é necessário. A prova deve morder tanto a cobrança indevida das pontas quanto a alteração indevida do noturno e da HE. `app/ponto/calculador/pontualidade.py:183-185`, `app/ponto/calculador/he_diaria.py:149`, `app/docs/LEIS.md:138,159`.

## 02/01 12:05 · sessao 7bd523a42436 · - · - · origem=Ronald (tmux)

- A troca alcança `DiaPago` (dia e ajuste, versões e procedência), `FechamentoMensal` (rubricas, prontidão e causas), `RetratoFolha` (retenções) e `CasoResolverLavrado` (pendências e HE). Fontes: `app/ponto/models.py:319-418,424-505`, `app/folha/models.py:389-474`, `app/chamados/models.py:5652-5719`.
- Escopo exclusivo das competências abertas atingidas, sem TXT vigente, tranca, guarda ou holerite publicado. O juiz de entregue é K6. A guarda genérica não basta para proteger todas as entregues. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-45`, `app/folha/export.py:726-798`, `app/ponto/services/fechamento.py:763-784`.
- Foto anterior em `logs/`, por empresa, competência, colaborador, versão, incluindo ausentes, administração, carimbos, retratos, pendências e hashes das entregues. `bin/snapshot_o263_comp10.py:18-26,97-154`. A foto O263 não cobre todas essas tabelas e seu executável exige banco de produção (`:44-67`). Armazenamento durável adicional é necessário planejar, pois logs antigos se perderam (`app/docs/CORTES.md:3800`).
- Hipótese de 577 pessoas em nov/dez, 14.819 dias com batida fornecidos: 29.638 linhas indicativas nas duas versões, mais ajustes e FM. Envelope de 73.856 linhas DP+FM considerando todos os dias civis e ajustes. Para nov/dez/jan, 111.361 linhas sob mesma hipótese. Contagem real, bytes, janelas e universo [nao verificado]. `app/ponto/models.py:319-330`.
- Volta preferencial por recálculo v2 com fatos vigentes e escopo explicitamente revalidado. O escritor conserva aprovação/status/observação e lavra FM/DP no mesmo atomic (`app/ponto/services/fechamento.py:1405-1515`). O restore O263 recusa alterações administrativas, remove FM surgido após fotografia e substitui DP (`bin/restore_o263_comp10.py:112-176`), portanto devolver a foto somente em recorte sem atos supervenientes.
- Comandos escopados `recalcular_fechamento`, `lavrar_retrato_folha`, `reconstruir_lista_resolver`, com `--empresa`, `--mes`, `--ano`, `--apply`. `app/ponto/management/commands/recalcular_fechamento.py:112-130`, `app/folha/management/commands/lavrar_retrato_folha.py:147-190`, `app/chamados/management/commands/reconstruir_lista_resolver.py:50-80`. Dry do primeiro apenas fotografa, não simula (`:23,210`).
- Decisão de HE, aprovação, batida, ajuste, célula editada e eventos sobrevivem. Pendências são rederivadas e divergências levam ao DP. `app/ponto/models.py:27-84,141-203,1348-1424`, `app/escala/models.py:1936-1944,2149-2179`.
- Exportação intermediária não pode ser apagada nem ter hash/conteúdo alterado. `app/folha/models.py:106-141,182-201`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`. Suspender emissão durante janela reversível é proposta. Marco final da reversibilidade requer palavra do Ronald, pois prazo escrito [nao verificado].
- Referência histórica de 21 min por competência nas quatro empresas, incluindo regravação e medida da porta. Aproximadamente 63 min para três competências, além de reverter/deploy/foto/checagens. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-35`. Tempo real [nao verificado].

## 02/01 12:04 · sessao 38213be36c68 · - · - · origem=Ronald (tmux)

- Volta pelo `git revert` do commit exclusivo da troca e `bin/deploy.sh --sem-migrate`, com ensaio do dia verde, três HUP graciosos, confirmação da substituição dos workers e das três rotas. `.claude/skills/raias-e-pouso/SKILL.md:62-64`, `bin/deploy.sh:144-147,302-351,360-396`.
- Regravar por empresa e competência aberta pelo comando `recalcular_fechamento --mes M --ano A --empresa E --apply`. O dry apenas conta. O arquivo JSON produzido depois do apply pode falhar sem desfazer o recálculo, exigindo fotografia independente anterior. `app/ponto/management/commands/recalcular_fechamento.py:108-131,194-246`.
- Atenção: omitir `--motivo-exportada` não protege competência entregue comum. A L-113 revogou essa recusa e a guarda específica atual contém setembro. A F13 precisa provar proteção integral do seu escopo e impedir corrida com exportação. `app/ponto/services/fechamento.py:33-51,709-726,761-800,1123-1158`.
- O orçamento documentado é 21 min por competência nas quatro empresas, incluindo medida da porta. Três competências representam 63 min estimados. Tempo efetivo da volta [nao verificado]. `app/docs/CORTES.md:1524-1528`.
- Preservar entrada de batidas, drenar escritores antigos e conter emissão/aprovação de folha durante a reconciliação. HUP não interrompe comandos em curso. Mecanismo operacional completo [nao verificado]. `app/docs/LEIS.md:78`, `bin/deploy.sh:302-310`, `app/ponto/services/fechamento.py:2390-2437`.
- Ensaio com `--refazer`, `--cobre`, `--conferir`, trava externa `--com-a-sombra` e três árvores indicadas por `SOMBRA_ARVORE` nas chamadas `--rodar`. Mesmo banco e instante. Cada chamada repõe a lavra do esmeril e seu hash deve permanecer igual entre pernas; restaurar o banco entre troca e volta falsearia a prova. `bin/sombra.sh:4-29,136-166,173-195,219-231,587-628`.
- Encerramento da volta plena proposto no primeiro TXT vigente ou holerite entregue produzido pelo V3. Isso exige confirmação de Ronald, pois prazo específico não localizado [nao verificado]. `app/folha/export.py:726-759`, `app/docs/CORTES.md:1524-1532`.

## 02/01 12:03 · sessao 9ff14dd3599c · O280 · sonda · origem=Code

RESUMO: zero | proximo: a 11a segue | onde: app/ponto/calculador/ajustes_semanais.py:161

1. **Horista:** `tipo_ciclo` ou `tipo_base` igual a `intermitente`. `app/ponto/calculador/regras.py:386`
   - Exclui semanas com qualquer ciclo 12x36, 24x48 ou SDF. `app/ponto/calculador/ajustes_semanais.py:19`, `app/escala/models.py:461`
   - A fórmula exige descanso conservado, dois repousos e todos os vínculos da semana horistas. `app/ponto/calculador/ajustes_semanais.py:152–162`

2. **Sonda:** zero pessoas, zero vínculos e zero dias no recorte solicitado. Universo de 895 vínculos, 578 pessoas com batida e 54.772 batidas.
   - Dos 9 vínculos horistas, todos são intermitentes e 8 pessoas têm batida. Fonte: dado raspado. [nao verificado]

3. **Os critérios divergem.** O motor admite o ciclo intermitente no filtro semanal. `app/escala/models.py:461`
   - A sonda aponta uma pessoa com vínculo de outro tipo e batida. Identidade e data da troca [nao verificado].
   - O motor resolve o vínculo pela célula geradora de cada dia. `app/escala/alimentacao.py:289–306`
   - Semana com vínculos horista e não horista impede a fórmula. `app/ponto/calculador/ajustes_semanais.py:148–162`

O zero vale para o recorte do aval. Quantas das oito pessoas efetivamente alcançam a fórmula semanal do motor e em quantos dias [nao verificado].

## 02/01 12:02 · sessao b8ee97cc653f · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: leitura e contagem do item (5) | onde: CLAUDE.md:39 [nao verificado]

**Conferência do aval e ajustes na execução**

1. **Lista:** faltou atribuir dono a cada pendência. O documento entra no mesmo commit do marco, conforme app/docs/LEIS.md:124 e :134.
2. **Porta:** a emenda permite a bateria dos casos que seguram. Permanecem as propriedades fixas e os portões de pouso de cada fatia. (CLAUDE.md:39 e :166). [nao verificado]
3. **(3)a:** explicitar que B5 e B8 seguram se aparecerem em batida real. As demais sobras, até 10 pessoas por mês, saem como dúvida para o DP. (x_1_aval.txt:8, anexo).
4. **(3)b:** faltou inteiramente no roteiro a prova de que a extra recusada não retorna pelo reflexo no descanso. (x_1_aval.txt:9, anexo).
5. **(3)c:** preservar a conta atual do noturno e da HE, inclusive a tolerância diária. Os dois leitores foram confirmados. (app/ponto/calculador/noturno.py:72 e he_diaria.py:132). Texto integral do art. 58 §1 [nao verificado].
6. **(3)d/e/g:** rito correto. A segunda pausa segue a L-031, com a distinção pelo cadastro. Existem 13 marcas de falha esperada. (app/docs/LEIS.md:79; app/ponto/tests/test_o280_bateria_da_lei.py:1420). Classificação na árvore atual [nao verificado].
7. **(3)f:** conservar os cinco casos na bateria da 12, inclusive os de outubro. Inclusão efetiva nos arquivos de casos [nao verificado].
8. **(3)h:** explicitar fotografia anterior, prazo de retorno, ensaio e permanência do motor velho. A 13 exige ensaio de retorno verde. (x_1_aval.txt:15, anexo). [nao verificado]
9. **(4):** ordem e tetos conferem. Faltou guardar com AVISO se estourar e exigir o caso col28 verde com as demais rubricas iguais. (x_1_aval.txt:4, :16 e :23, anexo). [nao verificado]
10. **(5):** as duas saídas conferem. Faltou continuar a tabela de cada minuto por decisão, sem segurar a 11a. A contagem de horistas ainda é [nao verificado]. (x_1_aval.txt:17, anexo).
11. **(6)/(7):** registrar novas pendências na parte posterior à troca e manter a linha diária com os nomes. (x_1_aval.txt:18–19, anexo).
12. **Proibido:** explicitar troca de pagador, abertura da 13, escrita em competência entregue, lei nova, migration, juiz novo e retenção de comboio montado. (x_1_aval.txt:22, anexo).

**Rito:** conferir dinheiro nas quatro competências antes e depois de cada pouso, com o mesmo banco e relógio. O restante do rito apresentado confere. (app/docs/CORTES.md:3934; .claude/skills/suite-e-pistas/SKILL.md:21; .claude/skills/codex-e-agentes/SKILL.md:30).

**Referências:** MAPA-MOTOR-V3 já era entrega prevista (app/docs/CORTES.md:3944). TOLERANCIA-PELO-CADASTRO e INTRA-4H-A-6H-INDENIZA existem (app/docs/PROMPTS.md:3636 e :1221). Nenhuma renomeação demonstrada.

Os três anexos foram lidos pelo texto fornecido. As referências de 02/01, os logs, a peça f11g e a regra de AVISO das fatias 11/12 na árvore mais recente ficam [nao verificado].

## 02/01 12:01 · sessao 76dfc2a2aade · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 4 | proximo: corrigir a vigia e repetir o ensaio | onde: x_3_troca.txt:169-478

**Os seis pontos da 4ª rodada**

1. Fechou a releitura combinada. `processos()` é chamado novamente junto ao ato. x_3_troca.txt:326-335.
2. Fechou o caso ensaiado. A rede voltou no contêiner anterior. x_5_ensaio.txt:20-91.
3. Fechou. A vigia manda voltar independentemente das conferências. x_3_troca.txt:275-288.
4. **Não fechou (D1).** `quedas()` guarda os trechos antes de esperar, mas `visto` é registrado depois. Uma queda durante essa espera pode ficar fora da lista. A segunda espera também ocorre com a vigia desligada. x_3_troca.txt:169-189,470-475.
5. **Não fechou (D2).** As religadas entram na soma dos segundos, mas ficam fora da apuração das rotinas caídas. x_3_troca.txt:172,417-429.
6. **Não fechou (D3).** `caiu` registra os segundos antes da espera das rotinas e termina sem encerrar a vigia. Se a exceção ocorrer após desligá-la, a própria volta fica sem acompanhamento. x_3_troca.txt:42-52,294-300,373-377.

**Demais conferências**

- **(a)** Reserva, trava e impedimentos contemplados. x_6_lancador.txt:10-20; x_3_troca.txt:113-130.
- **(b)** As duas cópias integrais, conferência, hora e tamanho estão contemplados. x_3_troca.txt:133-150.
- **(c) D4.** Se a conferência final detectar configuração diferente da autorizada, o roteiro registra erro, mas pode deixar o banco novo nessa condição. x_3_troca.txt:395-402,453-454,472-478.
- **(d/e)** Batida verdadeira e vigia pela porta dos crons contempladas no percurso normal. x_3_troca.txt:461-469; x_4_alvo.txt:56-58; bin/cron_run.sh:11-25.
- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. Janela e marca exclusiva contempladas. x_3_troca.txt:163-166,314-337.

**Observações**

- O ensaio a 256 MB com vigia completo permanece [nao verificado].
- A dupla recusa de rede deixa comando pronto para recuperação. x_3_troca.txt:345-377.
- Reserva efetiva às 20:30 e publicação do AVISO no RELATO [nao verificado].
- Arquivos `x_*` ausentes da raiz da cópia. Revisão feita pelos anexos raspados.

**A revisão vermelha impede a largada.** x_6_lancador.txt:8-9.

_3604 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
