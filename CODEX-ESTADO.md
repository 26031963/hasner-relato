# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 14:06** · publicado em **31/12/2026 14:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 14:06 · sessao 68aa364e81ab · O280 · verificador · origem=Code

RESUMO: verde | fila 21 | proximo: certificar a prova dos 69 defeitos e leitura final | onde: app/ponto/calculador/pontualidade.py:57

**1. Empate.** Na escala 07–19, pausa 12–13, previsto 660, os atrasos são 269, 0, 0, 0 e 311 minutos, respectivamente às 12:29, 12:30, 12:31, 13:10 e 13:11. Antecipada zero em todos. `test_o280_bateria_da_lei.py:6844-6848`
- Partido 15:10 → 250; duas pausas 15:20 → 0 e 15:45 → 465; partido com segunda pausa → 305; noturno 02:30 → 210. Nenhuma regressão identificada nesses casos. `test_o280_bateria_da_lei.py:6849-6850`
- Ata sem confirmação continua indeterminada. O dia agora vem do chamador. `pontualidade.py:99-112,127`
 
**2. Destino.** Seguro. A guarda adicional exige um par e uma pausa coincidente com os marcos. O juiz só confirma volta com hfi presente. A cadeia contém E/S/E/S e o alinhamento tem somente entrada e saída ocupadas. O índice 2 existe e está livre. `escala/utils.py:66-81,354-364,551-582`; `regua_defesa.py:480-493`
 
**3. Rateio.** Com brutos (20,20), teto 10 → (5,5); teto zero → (0,0); teto 40 → (20,20). Parcela única recebe todo o teto. A subtração complementar garante partes não negativas e conservação antes do crédito. `pontualidade.py:139-151`
- Após crédito, igualdade binária universal ainda falha em frações de segundo. Exemplo na fila 19. `pontualidade.py:150-151`
 
**4. Três provas noturnas.**
- Noite inteira na pausa → 300 trabalhados, zero noturno. Confere com a exigência de trabalho efetivo para a prorrogação. `test_v3_noturno_dos_julgados.py:168-170`; `test_o280_bateria_da_lei.py:1777-1785`
- Extra declarada de 3 minutos tolerados → HE zero. Confere com a tolerância cadastrada. `test_v3_noturno_dos_julgados.py:172-175`; `core/regua_cct.py:51-52`
- Extra sem marcos → prova defensiva de indeterminação. O cadastro real já declara essa dúvida antes da conta. `test_v3_noturno_dos_julgados.py:177-180`; `cadastro.py:68-70`
 
**5. Fatia 8.** O caso autorizado fica registrado na fila 1. A medida encontrou zero em outubro (8.064 dias), novembro (8.362) e dezembro (8.135). O aval destina o saldo à fatia 8. `x_8_medida.txt:3-5`; `x_4_aval.txt:6`. Registro no BACKLOG [nao verificado].

**6. Isolamento.** O consumidor operacional identificado é o comparador, com saída em stdout. A versão lateral continua pela alimentação anterior. `diff_calculador.py:78-101`; `alimentacao.py:350-363`; `fechamento.py:1526-1555`

**7. Teto e Proibido.** Pontualidade 152 linhas; intrajornada 89; noturno 160; testes respectivos da intrajornada e noturna 169 e 180. A última volta acrescenta 14 linhas às três provas noturnas pedidas. Ampliação expressa do teto anterior de 166 para 180 no aval [nao verificado]. `x_2_so_a_volta.patch:1`; `x_4_aval.txt:6` [nao verificado]
- V2, folha, fechamento, espelho, PDF, TXT e escritores de cadastro estão fora dos caminhos alterados no diff fornecido. Integridade histórica sem metadados Git [nao verificado].
- Juízes existentes reutilizados; versão lateral isolada; nenhuma exceção individual identificada. `pontualidade.py:6-15`; `dia_e_pares.py:33-36,96-105`; `test_s5b_porta_unica.py:65-83`
- Prova campo a campo do dinheiro, desempenho, suíte e mutantes desta volta [nao verificado]. [nao verificado]

**Fila consolidada**

1. **Fatia 8, obrigatória.** 22–06, pausa 02–03, extra declarada 60 autorizada, batidas 23–02/03–07 → HE publicada zero; reconhecer 60 ou reservar a cota. `noturno.py:61-86`; `DOSSIES.md:180-187` [nao verificado]
2. Pausa deslocada invalida tolerância das pontas. `pontualidade.py:132-136`
3. Desvios 3+6 cobram 9; interpretação definitiva [nao verificado]. `pontualidade.py:132-139`
4. Consultas de escala no comparador. `dia_e_pares.py:96-105`
5. Chamadas indiretas escapam do selo. `test_s5b_porta_unica.py:76-83`
6. Frações de minuto na volta única e múltipla. `escala/utils.py:326`; `pontualidade.py:59-60`
7. Entrada antecipada sem decisão. `noturno.py:77`
8. Negativa com feriado, folga ou crédito. `noturno.py:60-65`
9. Régua legal do partido sem decisão. `noturno.py:153`
10. Limite de 120 minutos. `noturno.py:82`
11. Cota incompatível com a base. `noturno.py:101-102`
12. Asserção da HE100 total. `test_v3_noturno_dos_julgados.py:99`
13. Pausa residual. `noturno.py:36-54`
14. Empate de cotas. `noturno.py:90-107`
15. Crédito parcial no dia anterior. `diff_calculador.py:96`
16. Hora simples fora do 12x36. `core/regua_cct.py:501-503`
17. Juízo duplicado do par relâmpago e ausência artificial da intrajornada, respectivamente. `pontualidade.py:104-105`; `noturno.py:123`
18. Ausência artificial do mapa de intrajornada permitindo resultado numérico. `noturno.py:123-159`
19. Após crédito, 82,1 + 7/60 − 35 pode divergir por arredondamento binário da soma das parcelas. `pontualidade.py:150-151`
20. Prova sem marcos pela porta real do cadastro. `cadastro.py:68-70`
21. Confrontar prorrogação com o gabarito F10i, que exige trabalho entre 00h e 05h. `noturno.py:31`; `test_o280_bateria_da_lei.py:1777-1785`

## 31/12 14:06 · sessao 5b69a2f59f0d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 6 | proximo: executar RED-CERTO e suíte | onde: app/chamados/tests/test_smoke_central_limpa.py:259

**1. O ponto anterior vai para a fila.**

- Central: o único produtor de `fio_resumo` extrai os cinco filtros do recorte já renderizado. `painel_gestao.html:301,515-519,555`
- Retorno de contexto e favoritos da Central passam pelo mesmo render. Raio-X usa `abrirFio`; a gaveta de benefícios envia somente `modo=beneficio`. `views.py:853-877`, `painel_gestao.html:479-490,651-656`, `fila_solicitacoes_beneficio.html:119`
- Aplicativo: a porta publicada encaminha gestor à Central e colaborador ao próprio atendimento. `url_perfil.py:14-17`. APK externo à cópia [nao verificado]. [nao verificado]
- A lista calcula Mensagens antes de publicar o recorte. Os seis casos de falha da sonda morrem nessa etapa. `services/painel.py:200,235-242`, `_lista_resumo.html:2-8`, anexo x_7.
- Nenhum produtor alternativo encontrado na cópia. A exceção residual segue para a fila pelo critério de produção do `CLAUDE.md:166-171`.

**2. Quadro Equipe.** O recolhimento saiu integralmente. Os seis números permanecem visíveis e atualizáveis. `painel_gestao.html:41,133-140,366-386`. Desenho igual ao da base apresentada em x_1; conferência no ar [nao verificado]. O ID `quadro-equipe` tem uso no teste (`test_smoke_central_limpa.py:51,60`). Nenhuma sobra do recolhimento encontrada. [nao verificado]

**3. Marca azul.** Cura na origem: `data-aberto` está fora dos atributos restaurados pelo HTMX. `app/static/js/htmx-1.9.10.min.js:1`, `painel_gestao.html:512`.

- Os seletores vencem os fundos brancos em ambas as larguras. O cabeçalho herda o azul do cartão. `_lista_resumo.html:30,46-59`
- As escritas restantes de `style.background` pertencem à Detalhada. `painel_gestao.html:530,600`
- Ordem preservada: medir origem, alterar largura, marcar, compensar rolagem e devolver foco. Ao fechar, mesma sequência inversa. `painel_gestao.html:513-519,537-543,596-601`

**4. Outros estados sujeitos à restauração do HTMX.**

- Detalhada: fundo da linha ao abrir, fechar e passar o mouse; contorno temporário do foco. Preexistentes. `painel_gestao.html:530,600`, `_lista_chamados.html:36-43,148`
- Detalhada: classe `table-sm` da preferência de densidade. Preexistente, condicionada à preferência salva. `_lista_chamados.html:15`, `hasner-table.js:114-120,360-365`. Uso efetivo dessa preferência [nao verificado].
- No Resumo, o negrito fica em elemento sem ID; expansão utiliza `hidden` e `aria-expanded`. `painel_gestao.html:307-309,411-414`, `_lista_resumo.html:81,89`. Nenhum outro estado desta peça identificado com o mesmo defeito.

**5. Testes.** Os dois quadros aguardam a reposição de rolagem responsável pela corrida registrada em x_9. `painel_gestao.html:342`, `test_smoke_central_limpa.py:295`. A fotografia de outro recorte no instante exato da leitura derruba a remoção de `em <= ultimaLeitura`; um microssegundo depois verifica a aceitação legítima. `painel_gestao.html:304`, `test_smoke_central_limpa.py:259-260`. Execução dos mutantes [nao verificado]. [nao verificado]

**6. Teto.** Recontagem das linhas acrescentadas pelo diff integral x_1, que já contém os dois passos: **86/95 produto** (15+13+52+6) e **178/180 teste** (35+139+4). Conferência independente por Git [nao verificado]. [nao verificado]

**Fila**

1. Leitura sobreposta à troca de recorte. `painel_gestao.html:317-318`
2. Carimbos iguais. `painel_gestao.html:304`
3. Falha de transporte após escrita. `painel_gestao.html:580`
4. Recuperar a afirmação das cinco pílulas após leitura. `test_central_rapida.py:164-193`
5. Exceção residual da conta após marcar leitura. `views.py:1037,1047-1052`
6. Estados visuais preexistentes da Detalhada, conforme item 4.

Nenhum arquivo alterado. Uma janela excedeu a dieta solicitada (`painel_gestao.html:351-493`).

## 31/12 14:05 · sessao f7df8a1ab199 · VINCULAR-UI · leitura · origem=Code

RESUMO: 0 bloqueios, 2 provas pendentes | proximo: seguir | onde: app/docs/CORTES.md:4657

**1. Mesma classe? Não.**

- Leitura anterior: «Salvar escala depois de fechar» e «Aceite de A durante B». Eram defeitos de comportamento. `x_2_leitura_anterior.md:60-61`.
- Leitura nova: «não encontrei sequência que produza POST tardio» e «O teste atual verifica somente CID divergente». São lacunas de prova. `x_1_leitura_nova.md:25,35`. [nao verificado]

**2. Qual lei manda?**

- O aval manda subir com a lista do que falta quando o achado estiver fora dos bloqueios expressamente enumerados. As duas lacunas entram nessa fila. `app/docs/CORTES.md:4657`.
- O PRINCIPIO exige defeito provado pela porta de produção ou pelo dado real. `CLAUDE.md:166-174`.
- A LEI-AKITA 5 continua valendo. A pista registra RED para conteúdo mantido após fechar e confirmação de outra pessoa. `CLAUDE.md:22-23`, `x_5_prova.txt:23-24`.
- O aval específico decide o bloqueio desta peça. As duas provas adicionais ficam devidas, sem impedir o comboio. `app/docs/CORTES.md:4657`.

**3. Defeito v7**

Não encontrei sequência de cliques que grave depois de fechar com esse mutante isolado. A linha 147 retira o formulário, e o HTMX impede requisição iniciada por elemento desconectado. `_fase_12x36.html:82-87`, `vincular.html:143-147`, `app/static/js/htmx-1.9.10.min.js:1`.

As duas linhas devem ficar. Cancelam explicitamente a intenção e a requisição pendente. São precauções válidas, já autorizadas. `vincular.html:143-146`.

**4. Pergunta de A durante B**

Há dois lugares de proteção, com três condições.

- Cancelamento da pergunta ao fechar. `vincular.html:120-123`, `_dialogo.html:149-158,223-226`.
- Conferência da mesma abertura e do mesmo CID antes de gravar. `vincular.html:229-230`.

O teste atual prova apenas a condição do CID divergente. `test_vincular_gaveta.py:155-157`. [nao verificado]

**5. Teto e legibilidade**

Não encontrei substituição legível de até seis linhas que preserve as provas existentes. Uma divisão concreta dos roteiros propostos, com instruções separadas, pede:

| Linha substituída | Linhas legíveis | Acréscimo |
|---|---:|---:|
| 109 | 20 | 19 |
| 216 | 7 | 6 |
| 147 | 20 | 19 |
| 239 | 2 | 1 |
| Total | 49 | 45 |

Referência: `x_1_leitura_nova.md:26-38`, `test_vincular_gaveta.py:109,147,216,239`. Estimativa de uma implementação, execução [nao verificado].

**6. DECISÃO — (i) Seguir para o comboio como está, com as duas provas na fila.**

A autorização das 12:35 limita a volta às cinco trocas. Nenhuma nova autorização é necessária para seguir conforme o aval. Ampliar o teto posteriormente exige o dono. `x_4_avais.txt:40,51`, `app/docs/CORTES.md:4656-4657`.

A certificação do comboio continua devida. `CLAUDE.md:175-177`.

Os anexos foram lidos pelo texto fornecido. Seus arquivos avulsos estão ausentes na cópia. Execução independente das provas [nao verificado].

DECIDIDO PELA LEI seção 7b, PRINCIPIO, e pelo aval específico da peça 3 (`app/docs/CORTES.md:4657`).

PERGUNTAS DE LEI: 0

## 31/12 14:04 · sessao 6403dc4c4b46 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI**

- Extra declarada e efetivamente trabalhada é autorizada pela escala, ainda sem decisão do administrador. A ponta adicional segue L-097. Atraso equivalente não elimina os 60 minutos de HE declarada. `app/docs/DOSSIES.md:180–189`, `app/docs/LEIS.md:117`.
- CLT paga os 292 minutos de HE integralmente a 50%. CCT com degrau cadastrado em 120 paga 120 a 50% e 172 a 100%. O cadastro ainda precisa nascer. `app/docs/BACKLOG.md:1056,1785`.
- No feriado em dobra, o suprimido integral sai primeiro da parcela diurna, conservando o trabalho integral. `app/docs/PROMPTS.md:2956`, `app/ponto/motor_calculo_v2.py:788–828`.
- Pausa por duração sem horário sai primeiro da base e do trecho diurno. Jornada aberta com crédito recompõe a parte fechada. `app/docs/CORTES.md:1069`.
- Jornada não atravessa troca de vínculo. `app/docs/LEIS.md:155`.

**Perguntas recomendadas**

1. **Teto da pontualidade em dia misto.** L-093 diz trabalhado do dia, mas a inclusão da folga continua pendente. Com previsto 660, normal 630 e folga 420, incluir FT dá teto zero e excluir dá 30. Recomendo decisão explícita. `app/docs/BACKLOG.md:2976`, `app/docs/RELATO.md:2373`.
2. **CCT vigente com degrau não informado.** L-006, L-034 e o corte O280 distinguem a aplicação da convenção e o degrau cadastrado, sem definir a ausência desse campo dentro de CCT válida. Para 180 minutos, piso legal produz HE50 180, HE100 zero, ou se reservam ambas as classes até esclarecer o cadastro. Recomendo distinguir ausência confirmada de cláusula e cláusula ainda não conferida. `app/docs/LEIS.md:64,84`, `app/docs/BACKLOG.md:1056,1785`.
3. **Classificação por jornada em dia misto.** Há juiz do dia de trabalho, mas o contrato da porta nova não entrega a classificação normal/folga por bloco. Com 630 normais e segundo bloco de 420, tudo normal produz excedente 390 sobre previsto 660, enquanto classificação de folga preserva FT420 e normal630. Recomendo exigir atribuição da autoridade, sem derivação pelo calculador. `app/ponto/calculador/dia_e_pares.py:100–106`, `app/ponto/calculador/pontualidade.py:123–126`, `app/docs/LEIS.md:119`.
4. **Cotas independentes que terminam juntas.** Súmula 264 e a regra proporcional do período não determinam qual cota independente consome primeiro a faixa noturna. Com duas cotas de 30 e apenas 30 noturnos, cada ordem dá respectivamente HE50N30 ou HE100N30. Recomendo conservar a origem física e pedir critério explícito para empate verdadeiramente indistinguível. `app/ponto/motor_calculo_v2.py:442–484`, `app/ponto/calculador/noturno.py:88–107`.

A questão do desconto líquido do atraso na extra declarada deve ser conciliada com o teto L-093 e com os testes da fatia 5. Esses testes conservam atraso zero para excedente **não declarado** de igual duração. A HE declarada de 60 minutos já está decidida. `app/docs/LEIS.md:113,117`, `app/docs/DOSSIES.md:180–189`, `app/ponto/tests/test_o280_bateria_da_lei.py:6888–6902` [confere na 5].

## 31/12 14:03 · sessao 0107d23a65c7 · - · - · origem=Ronald (tmux)

A porta exclusiva é `diff_calculador.py:69-101`. A integração cabe nessa rota mediante uma carga em lote e uma função de lavratura em memória, preservando a versão lateral (`fechamento.py:1525-1556`).

Achado central: o realizado da grade tem juiz próprio, distinto dos minutos de trabalho da fatia 3. O intervalo livre sem batida distingue os dois números (`ponto/turnos.py:704-799`, `escala/utils.py:2234-2252`, `ponto/calculador/pausa_janela.py:127-151`). A fatia 10 deve respeitar essa distinção.

O censo de consumidores, os selos de fonte e contagem, contratos dos campos, proposta de carga e estimativa foram enviados ao agente principal. Estimativa de 148–174 linhas de produto e 150–180 de testes [nao verificado]. O teto de testes provavelmente exige revisão. [nao verificado]

## 31/12 14:03 · sessao 52b28b1517db · - · - · origem=Ronald (tmux)

**Fatia 8 recebe das anteriores**

- **Fatia 2:** dia julgado, blocos, pares, abertos, pendências, identidade das jornadas e mapa de PK. `app/ponto/calculador/dia_e_pares.py:15-71`.
- **Fatia 3:** envelope, base autorizada, trabalho real, pausas, minutos fora da janela, duração sem instante, decisão, declaração antes/depois e causas. `app/ponto/calculador/pausa_janela.py:16-19,59-78,115-149`.
- **Fatia 4:** vínculo vigente, ciclo, marcos, dia trabalhado, previsto, intervalo declarado e cadastrado, CCT, calendário e causas. `app/ponto/calculador/cadastro.py:15,40-88`.
- **Fatia 5:** pontualidade, variações por marcação, tolerância diária, crédito e cobertura por interseção temporal. `app/ponto/calculador/pontualidade.py:17,86-151` [confere na 5].
- **Fatia 6:** indenização e devolução de pausa, por jornada e por dia, em minutos de relógio. `app/ponto/calculador/intrajornada.py:7-10,49-89` [confere na 6].
- **Fatia 7:** janela noturna, trabalho, noturno legal e de relógio, cotas de HE50/100 e suas parcelas noturnas. `app/ponto/calculador/noturno.py:11-12,88-108,110-160` [confere na 7].

**Lacunas determinantes**

- Degrau remuneratório ausente do cadastro do Sindicato. O teto de prorrogação legal de 120 minutos responde a outra pergunta. `app/core/models.py:37-77,90-91`; `app/docs/BACKLOG.md:1056,1785`.
- Juiz para atribuir normal/folga individualmente a duas jornadas no mesmo dia [nao verificado]. A autoridade localizada responde pelo dia do vínculo. `app/core/juizes.py:191-218,1345-1350`. A prova anterior injeta a classificação pronta. `app/ponto/tests/test_v3_intra_dia_misto.py:47-70`.
- O crédito parcial precisa conservar sua extensão temporal e alcançar apenas as jornadas com interseção real, como já faz a pontualidade. `app/ponto/calculador/pontualidade.py:82-89,138-151` [confere na 5]. O comando atualmente abrange indiscriminadamente o dia anterior. `app/ponto/management/commands/diff_calculador.py:96`.
- A HE declarada possui autorização própria e previsto inalterado. `app/docs/DOSSIES.md:180-189`; `app/docs/BACKLOG.md:1344`. No caso de trabalho real igual ao previsto, a HE declarada permanece devida. O desconto líquido da pontualidade segue a conta independente da L-093. `app/docs/LEIS.md:113`.
- A régua legal do partido precisa distinguir minutos legais e relógio na atribuição das cotas. `app/core/regua_cct.py:443-445`; `app/ponto/motor_calculo_v2.py:3595-3607`; `app/ponto/calculador/noturno.py:110-111` [confere na 7].

## 31/12 14:03 · sessao 31a951a1ebea · - · - · origem=Ronald (tmux)

Leitura B/G concluída e encaminhada ao agente principal com 20 casos sintéticos, contas em minutos, fronteiras da pontualidade e dez defeitos a plantar.

Achados decisivos:

- A ausência parcial não abona o dia inteiro. O restante sem batida permanece em dúvida. `app/ponto/services/efeito_ausencia.py:19-24`, `app/escala/utils.py:1365-1385`.
- Crédito com período declarado abate somente a ponta coberta. Crédito sem período abate somente o atraso do próprio dia. `app/ponto/services/credito_parcial.py:34-50,86-96`.
- A suspensão desconta a jornada prevista e retira o descanso semanal. `app/docs/CORTES.md:684`.
- Atraso e saída antecipada aprovados não geram falta desde a competência 12/2026, respeitadas as guardas. `app/docs/CORTES.md:4178-4188`.
- A parcela de DSR do dia obrigatório ainda sem decisão permanece uma questão de lei, diante de `app/docs/LEIS.md:89,119,122` e do comportamento atual de `app/ponto/motor_calculo_v2.py:3058-3076`.

Nenhuma alteração ou execução de testes. [nao verificado]

## 31/12 14:03 · sessao 23b65c5984d0 · - · - · origem=Ronald (tmux)

### C/D. Porta exclusiva e censo

**Proposta:** ampliar `noturno_dos_julgados`, com a classificação por jornada, cadastro efetivo do dia, pontualidade e intrajornada completas. Manter `_cotas` como cálculo interno e `_he` como distribuidor das cotas. Se a complexidade exigir módulo `he_diaria.py`, seu único chamador será essa porta. `noturno.py:56-159`.

- **Chamador de produção único:** `diff_calculador.py:29,95-97`, exclusivamente pelo ramo `--dia-e-pares-v3`, linhas 70,72-102.
- **Testes diretos:** `test_v3_noturno_dos_julgados.py:14,64,148,151`. Indiretos por `cenario_noturno` e `conta_noturno`: `test_o280_bateria_da_lei.py:94,4531-4536`. [nao verificado]
- **Funções privadas:** `_cotas` tem chamador em `noturno.py:154`; `_he`, em :155; `_jornada`, em :143; `_pausa`, em :51,53. Nenhum chamador externo localizado pelo censo literal dessas funções. `Noturno` é escrito em :140,159 e lido nos testes citados. [nao verificado]
- **Selo de porta:** `test_s5b_porta_unica.py:48-87` exige as quatro portas no ramo exclusivo. Generalizar o resolvedor que o teste já possui em :627-690, incluindo captura de atributo e apelido transitivo, com mutante análogo a :1353-1393. [nao verificado]
- **Selo de contagem:** `core/tests/test_medida_turno_do_par.py:314-319` registra `_he` em A2−A1, cuja ocorrência é `cortes.append((de,z))`. Registro por função/ocorrência em :257-310,509-590. Manter a classificação ou recontar caso a forma mude.
- **Outros selos:** `test_o273_recusa_do_sistema_envelhece.py:509-545` limita os dois carregadores excepcionais de decisões, `test_contract_no_batida_date.py:430-452` protege o dia julgado, `test_v3_noturno_dos_julgados.py:67-79,143-158` protege invariantes e zero consultas.

**Contrato:** fatos de `DiaEPares` e `PausaJanela`, por dia julgado e identidade, cadastro por vigência, períodos autorizados, pausa e devolução da intra, tolerância da pontualidade e créditos atribuídos. Resultado diário por rubrica em minutos, distinguindo relógio e legal, HE50, HE100, HE100-feriado como subconjunto, folha de folga, parcelas noturnas e mapa explícito de causas. `dia_e_pares.py:15,41-71,73-106`, `pausa_janela.py:16-20`, `cadastro.py:15,51-88`, `pontualidade.py:17,132-151`, `intrajornada.py:8-10,66-89`, `noturno.py:11-12,110-159` [confere na 5] [confere na 6] [confere na 7].

**Reuso:** `_unir`, recorte por `segmentos_do_par`, janela noturna da jornada e trabalho já julgado. Para a dobra, `motor_calculo_v2.py:788-829` contém conta pura com a retirada diurna antes da noturna. `regras.py:390-396` contém partição pura da folga. Conservar as funções compartilhadas. A adaptação `dia_pago.py:126-145` lê `PeriodoCalculo` antigo. O juiz da escala certa existe em `escala/services/escala_certa.py:20-51`; `dia_e_pares.py:101-106` já consulta e precisa entregar sua resposta estruturada, hoje só refletida em pendências de `pausa_janela.py:57-64`.

**Cadastro do degrau:** falta campo no modelo. `REGUA_LEGAL` tem o teto de prorrogação, que é outra grandeza (`regua_cct.py:45-60,85`, `core/models.py:73,90-91`). O corte `BACKLOG.md:1785` resolve 292 extras em CLT a 50%, enquanto CCT com degrau de 120 resulta em 120/172. Proponho campo opcional no cadastro de sindicato, com tratamento explícito de cláusula ausente e seleção pela mesma aplicação vigente. `core/regua_cct.py:357-447`. Uma opção kw-only exclusiva da v3 preserva o contrato dos outros leitores, `regua_cct.py:541` e `folha/export.py:429,441`. O único novo consumidor será `cadastro.py:51-52`.

O cadastro demanda modelo/migração, formulário existente `core/views_config.py:264-343` e `templates/core/config/sindicato_form.html:49-85`, trilha de :223-259 e ajuste do contrato de efeito. O selo mantém **4 campos que chegam ao motor e 7 sem efeito**, `core/tests/test_contract_parametro_nao_mente.py:105-176`; `test_contract_configuracao_nao_mente.py:57-58` lê as declarações. Novo campo deve declarar efeito exclusivo na v3 e ter leitor provado. CCT vigente e conteúdo da cláusula em produção [nao verificado].

**Teto estimado:** a porta privada, acomodando todos os cruzamentos, mais cadastro completo, selos de exclusividade e testes pela regra, excede 180/130 [nao verificado]. Recomendo submeter a extensão documental ao dono antes da construção. Nenhum arquivo foi alterado. [nao verificado]

## 31/12 14:02 · sessao be345c6f2ab0 · - · - · origem=Ronald (tmux)

### Porta e censo

- A função nova `ajustes_semanais` (proposta) terá uma chamada de produto, dentro de `Command._dia_e_pares_v3`. Há hoje uma definição desse ramo, uma chamada em `handle` e três referências no selo estrutural. Seu acesso exige `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:67–101`, `app/ponto/tests/test_s5b_porta_unica.py:58,62,78`.
- O selo já procura chamadas diretas, por atributo e apelidos de importação. Acrescentar a nova porta ao conjunto de quatro portas exclusivas da V3 e manter a exclusão de todas as demais chamadas de produto. `app/ponto/tests/test_s5b_porta_unica.py:38–44,66–87`.
- O comando tem dois testes comportamentais no caminho anterior e dois mutantes associados ao `handle`. `app/ponto/tests/test_instrumentos_dia_do_turno.py:83–90`, `app/ponto/tests/test_feriado_um_juiz_porta.py:342–353`, `app/ponto/tests/feriado_um_juiz_mutantes.py:532,535`.
- Selos adicionais de fonte e contagem em `app/ponto/tests/test_dia_da_jornada_e_legivel.py:52–86`, `app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:61–119`, `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:180–193,385–412`, `app/core/tests/test_medida_turno_do_par.py:313–323,521–591`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:508–540`.
- A versão lateral usa `insumos_do_calculador`, `rubricas_por_dia` e recebe DSR/banco do fechamento. Manter essa cadeia intacta. `app/ponto/services/fechamento.py:1525–1556`.

### Insumos e lacunas

| Fatia | Entrega existente | Lacuna para calcular a semana |
|---|---|---|
| 2 | Dia, blocos, pares, abertos, pendências, mapa por PK e identidade da jornada. `app/ponto/calculador/dia_e_pares.py:15,42–70` | Expandir janela às semanas completas. |
| 3 | Trabalho, base autorizada, pausas, minutos reais, fora de janela, decisão de HE e causas. `app/ponto/calculador/pausa_janela.py:16–19,115–149` | Classificação final das rubricas pela fatia 8. |
| 4 | Cadastro completo por pessoa/dia, vínculo, ciclo, previsto, carga semanal, repousos, régua, feriados e causas. `app/ponto/calculador/cadastro.py:15,27–89` | Distinguir vigência trabalhista de vínculo de escala. `app/colaboradores/models.py:326–327` |
| 5 | Pontualidade, trabalho real, créditos, tolerância conjunta por marca/dia. `app/ponto/calculador/pontualidade.py:17,86–152` [confere na 5] | A carga atual de créditos exclui falta e ausências sem abono. `app/ponto/calculador/pontualidade.py:20–40`, `app/ponto/turnos.py:2946–2958` |
| 6 | Trabalho, devido, gozado, suprimido, indenizado, devolução e causas. `app/ponto/calculador/intrajornada.py:7–10,49–89` [confere na 6] | Devolução só ajusta limite diário, sem somá-la novamente como trabalho. |
| 7 | Trabalho, noturno relógio/legal, HE50/100 e parcelas noturnas em relógio, causas por rubrica. `app/ponto/calculador/noturno.py:11–12,110–160` [confere na 7] | HE completa depende da fatia 8. O cálculo provisório já declara casos que não decide. `app/ponto/calculador/noturno.py:56–86,147–159` |

Reusar `noturno_dos_julgados` com cotas definitivas por período, na mesma porta exclusiva. `app/ponto/calculador/noturno.py:88–111,147–159`.

Reusar falta descontada pela fonte `app/folha/export.py:149–171,196–213` e encerramento pela autoridade registrada em `app/core/juizes.py:247`. O juiz aceita turnos já julgados com horizonte `agora` e células carregadas. `app/ponto/turnos.py:2228–2277`. A carga V3 atual busca batidas até três dias depois da janela e a última batida sem corte temporal. `app/ponto/calculador/dia_e_pares.py:73–86`, `app/ponto/turnos.py:3161–3167`. A adequação desse contrato para encerramento semanal precisa ser provada.

### Contagem proposta

- Módulo semanal novo: 165 linhas de produto.
- Comando DIFF: 25.
- Alimentação complementar exclusiva da V3: 40–55.
- Testes dos casos e propriedades: 160–180. [nao verificado]
- Selo de exclusividade: 1–6.

Total estimado de **230–245 linhas de produto e 161–186 de teste**, acima do teto em 10–25 e 11–36 respectivamente, condicionado às decisões de lei e entrega da fatia 8. [nao verificado] [nao verificado]

Não há execução de teste, escrita de arquivo ou consulta a produção. [nao verificado]

## 31/12 14:02 · sessao 603dc7e08d45 · - · - · origem=Ronald (tmux)

- **Falta decidida** custa o previsto do próprio dia, observados o rateio do registro e sua vigência. Furo sem decisão permanece em aberto. L-039 e L-088, `app/docs/LEIS.md:89,122`, `app/docs/CORTES.md:654`, `app/folha/export.py:103-170`.
- **Suspensão** conserva a obrigação, desconta a jornada e perde o DSR. O cadastro precisa refletir o corte posterior à semente. `app/docs/CORTES.md:684`, `app/folha/tests/test_falta_coberta_por_abono.py:47`.
- **Abono integral, férias e atestado aprovado** cobrem o previsto ainda descoberto pelo trabalho. Atestado aguardando documento ou decisão não paga. Aprovação sem documento pode decorrer de decisão humana explícita. `app/ponto/services/dia_pago.py:386-421`, `app/ponto/services/ausencia.py:946-964,1080-1130`.
- **Folga trocada confirmada** altera a escala efetiva. Dia cedido tem previsto zero e nenhum desconto, dia assumido tem previsto normal. A permuta deve preservar o DSR. `app/docs/CORTES.md:662`, `app/docs/PROMPTS.md:2015`, `app/ponto/portas/celula.py:870-879`.
- **Crédito parcial** sem período abate atraso no próprio dia. Com período, abate somente a ponta coberta, antes do teto L-093, sem reutilização do excedente. A madrugada segue o dia inicial. `app/ponto/services/credito_parcial.py:36-49,85-96`, `app/docs/PROMPTS.md:3031`, `app/docs/CORTES.md:794,805`.
- **Falta coberta e parcial descontante** seguem os cortes de 28 e 30/12, por competência, desde 12/2026, respeitando guardadas. Atraso e antecipada aprovados não produzem falta. `app/docs/CORTES.md:3347-3355,4178-4188`.
- **Justificativa aprovada** completa o previsto, descontando todo o trabalho realizado, sem perder DSR por essa regra. `app/docs/CORTES.md:890`.
- **Dúvida** deve acompanhar o zero declarado do realizado sem turno. L-103 não autoriza concluir falta ou ausência de pendência. `app/docs/LEIS.md:122,131`.
- **Achado adicional**. A grade converte dia de falta em `tipo_dia='falta'`, porém sua redução de minutos seleciona apenas trabalho e ausência. A mesma redução trata ausência parcial como cobertura integral. `app/escala/utils.py:1335-1386`, `app/ponto/services/dia_pago.py:397-418`.

**Pergunta de lei proposta**. Qual valor abonar quando duração aprovada e período declarado divergem? A porta aceita ambos sem verificar equivalência. `app/ponto/services/ausencia.py:1244-1254`. As leis fixam o previsto, a abrangência da ausência e o abatimento da ponta, mas não solucionam expressamente a divergência da rubrica diária. `app/docs/LEIS.md:75,113,123`, `app/docs/CORTES.md:794,805,890`, `app/docs/PROMPTS.md:3031`.

Exemplo sintético de jornada líquida de 480 minutos, pausa 12h–13h, ausência aprovada de 120 minutos entre 11h e 13h, sem batidas. Recomendo abonar os 60 minutos exigíveis contidos no período, preservando dúvida sobre 420. A alternativa abona os 120 declarados, deixando 360 em dúvida. [nao verificado]

Nenhum arquivo alterado.

## 31/12 14:02 · sessao 6ab5634f3763 · - · - · origem=Ronald (tmux)

## DSR

- Falta injustificada decidida em dia obrigatório elimina o DSR semanal. Furo sem decisão permanece em aberto. `app/docs/LEIS.md:89,122–123`; `app/docs/CORTES.md:654`; `app/docs/RELATO-ARQUIVO.md:48770`.
- Suspensão disciplinar desconta o previsto do dia e perde DSR. `app/docs/CORTES.md:684`.
- Abono inteiro vigente protege a falta coberta desde a competência 12/2026. Justificativa aprovada completa o previsto descoberto, sem provocar perda do DSR. `app/docs/LEIS.md:839`; `app/docs/CORTES.md:890`.
- Atraso e antecipada aprovados deixam de constituir falta desde 12/2026. A consequência específica de uma infração parcial sobre DSR permanece questão de lei. `app/docs/LEIS.md:907`.
- Dobra de feriado fica fora da base do reflexo. Os casos F12 e F12b já constam na bateria, atualmente pela porta antiga. `app/docs/CORTES.md:3851`; `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

**Caso sintético:** cinco dias trabalhados, dois repousos, HE comum de 150 minutos e dobra de feriado de 300 minutos. Reflexo = 150 ÷ 5 × 2 = 60 minutos. Incluir a dobra produziria 180 minutos. `app/docs/CORTES.md:3851`.

**Questão restante:** semana com quatro dias efetivamente trabalhados, um dia integralmente abonado, dois repousos e HE de 60 minutos. O divisor pelos dias efetivamente trabalhados produz 30 minutos. O divisor pelos dias cumpridos, incluindo o abono, produz 24 minutos. A lei encontrada qualifica o abono como dia cumprido, mas não resolve esse divisor. `app/ponto/catalogo/ausencias.py:9–13`; `app/ponto/tests/test_dsr_reflexo_sumula172.py:2–9`.

## Banco de horas

- Prazo cadastral da praça sem leitor financeiro, retirado da edição. `app/colaboradores/models.py:186`; `app/colaboradores/admin.py:49–54`.
- Compensação sindical tem campos próprios, declarados sem efeito financeiro no v2. A fatia 7 já lê autorização de compensação para declarar dúvida na HE, remetendo à fatia 8. `app/core/models.py:68–72`; `app/core/regua_cct.py:83–84`; `app/ponto/calculador/noturno.py:60–63` [confere na 7].
- O saldo mensal existente tem leitores efetivos em cartão, espelho, painel de fechamento, folha e posição da rescisão. `app/relatorios/cartao_pela_celula.py:111,187`; `app/relatorios/pdf_espelho.py:254,518–521`; `app/templates/ponto/partials/painel_fechamento.html:37–38`; `app/templates/folha/_gestao_pessoa.html:43`; `app/folha/services/rescisao.py:108–123`.
- O TXT não recebe banco nem reflexo de DSR. `app/docs/CORTES.md:1178`; `app/folha/export.py:514–536`.
- As convenções contemplam acordo, prazo e fatores de conversão que o saldo atual não representa. `app/docs/LEIS.md:963,1004–1005,1018,1066–1067,1083`.

**Recomendação:** pedir autorização expressa para adiar a regra 52, mantendo o ajuste informativo como pendência. Ausência de leitor do prazo cadastral não equivale à ausência de leitores do saldo. Um banco convencional completo exige fonte de acordo e critérios que o cadastro atual não demonstra. A pergunta sobre vínculo iniciado no meio da semana já consta sem decisão em `app/docs/RELATO-ARQUIVO.md:45652`.

Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 31/12 14:01 · sessao 2265560614f0 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: conferir os mutantes e a suíte | onde: app/chamados/tests/test_conversa_em_lote.py:215

**1. Relógio da carga mista**

- Às 17:59:59, o carimbo das 18h exclui uma pergunta do lote. Às 18:00:01, a cura esvazia todas as cargas e apaga os memos produzidos pelo lote. `app/chamados/services/fio.py:464-483`.
- Isso acontece antes da seleção dos cartões e da explicação. No cenário plantado pelo RED, todos voltam a julgar depois das 18h. `fio.py:484-503,714-746`.
- O memo apagado cobre inclusive perguntas históricas e externas usadas pelo explicador. São as mesmas instâncias, agrupadas antes do recorte dos cartões. `fio.py:447-464`, `app/chamados/juizes.py:1376-1395`.
- O `viva` volta ao juiz avulso, cuja chave deixa de encontrar o resultado anterior. `app/chamados/models.py:4327`, `app/chamados/juizes.py:991-1004`.

**2. Quando perde o lote**

- Basta uma pergunta sem data, uma pergunta de conversa com data civil, uma projeção temporal divergente ou uma batida apurável futura nas condições da carga. `fio.py:454-483`, `app/chamados/juizes.py:2728-2735`.
- Reabertura administrativa e confirmação de âncora são produtores reais de perguntas com data civil. Até uma pergunta histórica pode provocar a volta completa. `app/chamados/services/acoes_disputa.py:356`, `app/chamados/services/disputa_emissao.py:1558`, `fio.py:447-451`.
- Frequência na frota e perda efetiva de desempenho [nao verificado].

**3. Conta de furos**

- Falhando o segundo de três julgamentos, todos permanecem falsos. A conta é zero e o botão desaparece. `fio.py:807-814,904`, `app/chamados/views.py:1048`, `app/templates/chamados/partials/modal_fio.html:654-667`.
- O registro ERROR conserva operação e traceback. `fio.py:837-841`, `app/core/observ.py:73-84`.
- Pelo código anterior do anexo x_1, o no-ar repetia o julgamento no contador, fora da proteção. Uma falha persistente podia derrubar a abertura. Comportamento efetivo em produção [nao verificado].

**4. Outros leitores**

- O atributo alimenta o desenlace e os dois contextos administrativos. A carga dos cartões também atende aplicativo, detalhe do chamado, correção pelo colaborador e disponibilidade da Resolver, sem os novos parâmetros. `fio.py:578,834,904`, `views.py:256,1048`, `models.py:2750`, `app/chamados/services/janela_colab.py:98`.

**5. REDs**

- Por leitura, os dois mutantes devem cair. O primeiro conserva a explicação anterior às 18h. O segundo deixa um órfão verdadeiro e conta parcial. `app/chamados/tests/test_conversa_em_lote.py:215-227,288-297`. Execução [nao verificado].
- A antiga proibição de cálculo avulso virou exigência de cálculo avulso para todas as instâncias. É coerente com a pergunta sem data do cenário. Permanecem a paridade e a exigência de zero consultas na releitura do memo. `test_conversa_em_lote.py:91-110`.

**6. Teto e Proibido**

- Contagem das entradas do anexo x_2: **7/10 de produto e 30/30 de teste**. Conferência Git [nao verificado]. [nao verificado]
- Pelo aval `app/docs/CORTES.md:4507`, as seguintes restrições estão atendidas no diff desta volta.
  - Validar, cobrar e decidir: preservados. `fio.py:480-483,812-814`.
  - Pílulas e palavra da linha: preservadas. Direitos: preservados. Informações e aparência da lista: preservadas. JS, ponto, folha e migrations: sem entradas no anexo x_2.
  - Aplicativo, Resolver, Gestão de Campo e página comum conservam seus caminhos. `janela_colab.py:98`, `fio.py:578,651-652`, `views.py:713,803`, `app/core/views_gestao_campo.py:175`. Paridade integral do copiloto [nao verificado].

**Fila**

1. Medir frequência do descarte completo e tempo nas 40 conversas. `fio.py:480-483`, `app/docs/CORTES.md:4508`.
2. A virada durante os próprios avulsos continua possível, pela semântica anterior de leitura. A cura fecha a virada entre lote e avulsos. `explicador.py:208-216`, `fio.py:714-746`.
3. Falha persistente na carga das batidas pode repetir consultas por cartão. `fio.py:737-751`.
4. A prova anterior de resposta atrasada continua com ordem adversa de entrega menos garantida. `app/chamados/tests/test_smoke_central_limpa.py:279`, `app/core/tests/navegador_com_portas.py:167-175`.

## 31/12 14:01 · sessao 2f46866df48b · - · - · origem=Ronald (tmux)

**Excedente semanal**

- Regra 17 do mapa precisa considerar as cargas da EC141 por vigência: 2.640, 2.520 e 2.400 minutos e repousos de 1, 2 e 2, respectivamente. Posto de contrato público pode ter carga particular. `app/docs/CORTES.md:2434`, `app/core/migrations/0018_carga_semanal.py:13-25`, `app/core/regua_cct.py:316-354`.
- Semana mista de 14–20/12/2026 tem teto de 42h34 segundo corte escrito. O cálculo proporcional é `(2×2640+5×2520)/7 = 2554,2857`. Critério geral de arredondamento [nao verificado]. `app/docs/CORTES.md:1178`.
- Cobertura integra o trabalho efetivo semanal. Minutos já pagos em HE diária, feriado e folga trabalhada devem ser deduzidos uma vez. `app/docs/PROMPTS.md:3341`, `app/docs/CORTES.md:2438`, `app/docs/BACKLOG.md:2399`.
- A régua `semanal_44` não é escolhida pelo caminho cadastral atual. CLT recebe relógio, CCT recebe `legais`, e o efeito dessa chave está restrito ao turno partido. `app/core/regua_cct.py:45-59,100-113,420-447`. A conta antiga usa semana segunda–domingo, exclui feriados, multiplica tolerância diária pelo número de dias e lança HE50 no último período. Serve para o censo, não como lei. `app/ponto/motor_calculo_v2.py:3583-3653`.
- 12x36, 24x48 e demais ciclos pertinentes dependem da referência mensal da EC141, não de semana fixa de 48h. `app/docs/CORTES.md:1180,2436`. Convenções 12x36 também afastam HE semanal pelo regime. `app/docs/LEIS.md:964,1026,1074`.

**Casos sintéticos**

1. 5x2, 18–22/01/2027, vínculo vigente desde 01/01, CLT, marcos 08–18, pausa 12–13; batidas exatamente nos marcos. `2700−2520=180`, HE diária zero. Semana termina 24/01. Recomendo levar 180 à competência 02/2027 uma única vez, conforme precedente PA10, sujeito à pergunta de generalização. `app/docs/PROMPTS.md:3751`.
2. Mesmo cadastro nos dias 14–18/12/2026, vínculo A termina 15/12, B começa 16/12. `2×540+3×540=2700`; teto misto 2554; HE semanal residual de aproximadamente 146 minutos. Reiniciar a semana por vínculo pode zerar os 146 minutos. A L-132 separa jornadas na troca, mas não define divisão da semana. `app/docs/LEIS.md:155`, `app/docs/CORTES.md:1178`.
3. Semana com trabalho de 2.760 minutos e HE diária de 90 já paga, teto 2.640. `max(0,2760−2640)=120`; `max(0,120−90)=30` residual. Total de HE `90+30=120`. O defeito que paga novamente os 120 dá 210. `app/docs/PROMPTS.md:3341`, `app/docs/CORTES.md:2438`.
4. Em CLT comum, turno iniciado 19/01 às 22:00, encerrado 20/01 às 05:00, efetivamente trabalhados 420 minutos, 480 legais. A jornada inteira pertence ao dia 19. Se o restante da semana já soma 2.100 minutos, teto semanal 2.520, relógio dá HE zero, hora legal dá HE 60. A unidade geral semanal requer decisão. `app/docs/LEIS.md:85,119`, `app/ponto/motor_calculo_v2.py:3624-3653`.

**Questões**

- Generalizar para todas as semanas o corte PA10, conhecido depois do dia 20 paga uma vez na folha seguinte com origem. O corte está escrito para EC141/dezembro. `app/docs/PROMPTS.md:3751`. L-026 e L-090 definem as janelas, sem decidir o destino de ajuste descoberto depois. `app/docs/LEIS.md:77,125`.
- Semana com mudança de posto, escala e/ou vínculo. L-021, L-085, L-132 e EC141 definem dia, vigência e semana mista legal, mas não encontrei regra geral de proporcionalização de vínculos e regimes. `app/docs/LEIS.md:72,119,155`, `app/docs/CORTES.md:1178,2434`.
- Tolerância semanal. TOLERANCIA-PELO-CADASTRO decide os limites por marca e dia, não multiplicador semanal. `app/docs/PROMPTS.md:3636`. Recomendo usar o fato diário já julgado, sem perdão adicional semanal. 
- Unidade e identificação temporal do excedente semanal para adicional noturno. Atribuição ao último período tem precedente pontual em `app/docs/RELATO.md:17657` e `app/ponto/tests/test_motor_partido_dia_do_turno.py:161-166`, mas regra geral quando o último período tem outro turno/vínculo [nao verificado]. A função isolada da fatia 7 aceita cotas por período em minutos de relógio. `app/ponto/calculador/noturno.py:110-165` [confere na 7].

Regra 51 recebeu corte posterior ao mapa. Dobra do feriado não entra na base do reflexo, decisão em `app/docs/LEIS.md:869`, `app/docs/CORTES.md:3851`, `app/docs/PROMPTS.md:4645`. A bateria já contém F12/F12b em `app/ponto/tests/test_o280_bateria_da_lei.py:324-328,1597-1616`. Nenhum arquivo foi alterado e nenhum teste executado.

## 31/12 13:58 · sessao bb403b93196e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e suíte | onde: app/templates/chamados/painel_gestao.html:512

**Decisões implementadas**

- M-1. A marca usa `data-aberto` e CSS, preservando a herança do cabeçalho. `painel_gestao.html:512`, `_lista_resumo.html:47-48`.
- M-2. Lista detalhada preservada. `painel_gestao.html:530,600`.
- M-3. Dois quadros de `requestAnimationFrame` antes da paginação. `test_smoke_central_limpa.py:295`.
- M-4. Fotografias de outro recorte testadas no instante da leitura e um microssegundo depois, com restauração da pílula. `test_smoke_central_limpa.py:259-260`.
- M-5. Afirmações anteriores integralmente preservadas. `test_smoke_central_limpa.py:259-305`.

**`git diff --numstat HEAD`**

```text
3  1  app/chamados/tests/test_smoke_central_limpa.py
1  1  app/templates/chamados/painel_gestao.html
1  0  app/templates/chamados/partials/_lista_resumo.html
```

Teto cumprido. Produto 3 linhas, teste 4 linhas. [nao verificado]

**Três mutantes**

1. `painel_gestao.html:512` — substituir

   ```javascript
   el.toggleAttribute('data-aberto', el.closest('.hx-grp').dataset.colab === String(_fioAberto) && (el.classList.contains('hx-grp') || el.id === 'resumo-chamado-' + fioChamado))
   ```

   por

   ```javascript
   el.style.background = el.closest('.hx-grp').dataset.colab === String(_fioAberto) && (el.classList.contains('hx-grp') || el.id === 'resumo-chamado-' + fioChamado) ? '#eff6ff' : ''
   ```

   RED esperado em `test_decisoes_restauram_retencao_e_marca`, linha 305, pela perda da cor após a decisão.

2. `painel_gestao.html:304` — apagar `em <= ultimaLeitura ||`. RED esperado em `test_leituras_em_ordem_inversa_e_fotografias`, linha 259, pela aceitação da fotografia velha.

3. `painel_gestao.html:304` — trocar `(fotoMensagens.recorte === recorte && em <= fotoMensagens.em)` por `(em <= fotoMensagens.em)`. RED esperado em `test_leituras_em_ordem_inversa_e_fotografias`, linha 260, pela rejeição da fotografia válida de outro recorte.

`git diff --check HEAD` passou. Suíte, navegador, caso de origem e execução dos mutantes [nao verificado]. Diff entregue na cópia, sem commit. [nao verificado]

## 31/12 13:58 · sessao cab8cf838967 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 2 | fila 9 | proximo: devolver ao Ronald as duas provas faltantes, com substituições sem aumentar o teto | onde: app/colaboradores/tests/test_vincular_gaveta.py:137

**1. As cinco trocas**

- **V1 — Curada na origem.** Salvar posto, servidor gravar e devolver 500: aparece a mensagem de incerteza, surge Recarregar, outro salvamento fica impedido e fechar recarrega a lista. `views.py:429-465`, `vincular.html:153-169,221,238`.
- **V2 — Curada no código, sem prova adversarial.** Digitar data, salvar enquanto calcula, fechar: cancela a intenção, aborta a projeção e retira o formulário. Nenhuma escala é gravada. `vincular.html:135-147`, `_fase_12x36.html:82-97`.
- **V3 — Curada no código, prova parcial.** Perguntar aceite de A, fechar, abrir B: Cancelar resolve a pergunta anterior com `false`. A função de gravação também exige a mesma abertura e o mesmo CID. `vincular.html:120-123,229-230`, `_dialogo.html:149-158,223-226`.
- **V4 — Curada na origem.** Adicionar 08:00–12:00, POST bem-sucedido, GET do editor falhar: fica um bloco gravado, horas vazias e erro de releitura. Repetir Adicionar informa que faltam horas. `agenda_edit_dia.html:163-192,217-228`.
- **V5 — Curada na origem.** Toda resposta de gravação recusada ou incerta disponibiliza Recarregar, inclusive quando traz motivo específico. Recusa certa, sem gravação anterior, permite fechar sem recarga automática. `vincular.html:149-156,218-221,237-239`.

**2. Bloco em dobro**

- Adicionar durante a gravação fica impedido em Vincular. Na Folha e no aplicativo, dois cliques antes da primeira resposta ainda podem gerar dois POSTs. É comportamento anterior à peça. `vincular.html:161-165,229-230`, `agenda_edit_dia.html:163-188`.
- Colar, falhar a releitura e repetir Colar também pode duplicar blocos: o DOM antigo desconhece a inclusão anterior. Vale nas três portas que executam esse editor. O serviço cria cada bloco recebido, sem deduplicação. `agenda_edit_dia.html:261-282`, `views.py:2638-2654`, `app/escala/services/agenda.py:21`.

**3. Fechamento, pessoa e recarga**

- A gravação já enviada pode terminar após o fechamento liberado pelo prazo. Nenhum novo envio pela confirmação aposentada ou projeção cancelada foi encontrado no código atual. `vincular.html:143-147,165-169,229-239`.
- Folha e aplicativo conservam os escritores anteriores, usando diretamente as funções compartilhadas. Mudaram a releitura do editor, a mensagem de falha e as camadas. Equivalência em produção [nao verificado]. `agenda_edit_dia.html:163-228`, `agenda_modal.html:201`, `app/templates/folha/_retrato_o_que_fazer.html:78-86`.
- Foco retorna ao nome antes da eventual navegação. A recarga conserva endereço e posições, respeitando a canonicalização quando a pessoa deixa o filtro. Foco no nome após a navegação [nao verificado]. `vincular.html:76-79,128-150`, `_posicao_volta.html:116-130`.
- A linha permanece azul e marcada durante a abertura. Fecha removendo `ativo`. `vincular.html:11,112-113,142`, `test_vincular_linha.py:84-97`.

**4. As duas provas que faltam**

- **Bloqueio 1.** Sem as duas linhas apontadas pela pista, o cálculo pode terminar depois de fechar, mas o formulário continua retirado pelo seletor da linha 147. O HTMX também recusa iniciar requisição de elemento fora do documento. Portanto, não encontrei sequência que produza POST tardio *somente* com esse mutante. A retirada isolada dessas proteções permanece sem prova exigida pelo rito. `vincular.html:143-147`, `_fase_12x36.html:82-87`, `app/static/js/htmx-1.9.10.min.js:1`, `CLAUDE.md:22`.
- Substituir `test_vincular_gaveta.py:109` pela linha abaixo. O aborto simulado deixa a resposta chegar e permite verificar separadamente a limpeza da intenção.

```javascript
  await abrir(); { um('[name=modo_inicio][value=declarada]').click(); const d=await esperar('declarada',()=>um('[data-inicio-apuracao=declarada] [name=data_declarada]')), form=d.form; d.value='2027-01-04'; d.dispatchEvent(new Event('input',{bubbles:true})); htmx.trigger(d,'data-digitada'); um('#botao-salvar-vinculo-'+f.cid).click(); const xhr=form.projecaoData?.xhr; confere(xhr && form.dataParaSalvar===d.value,'intenção pendente'); let abortou=false; xhr.abort=()=>{abortou=true;}; fecharDrawer(); confere(abortou && form.dataParaSalvar===null && !form.isConnected,'projeção cancelada'); await liberar(); await esperar('resposta tardia',()=>xhr.readyState===4); await pausa(); } await abrir();
```
- Substituir também `test_vincular_gaveta.py:216` pela linha abaixo. A contagem exclui qualquer POST de escala adicional. Execução das substituições [nao verificado].
```python
        pedidos = self.navegar(RASCUNHO, reter=lambda p: p.metodo=='GET' and p.campos.get('data_declarada')=='2027-01-04', liberar=lambda p: p.campos.get('smoke_liberar')=='1'); self.assertEqual([p.rota.rsplit('/',2)[-2] for p in pedidos if p.metodo=='POST'], ['posto','folga','folga','escala'])
```
- **Bloqueio 2.** O teste atual verifica somente CID divergente. Falta provar cancelamento da pergunta real e aposentadoria da função de A. `test_vincular_gaveta.py:155-157`, `CLAUDE.md:22`. [nao verificado]
- Substituir `test_vincular_gaveta.py:239` por `AgendaDia.objects.create(colaborador=self.pessoa, data=date(2027,1,20), status='rascunho'); pedidos = self.navegar(CAMADAS)`, mantendo a indentação. Isso disponibiliza uma pergunta real antes da primeira gravação. Substituir a linha 147 pela seguinte, mantendo a contagem de POSTs da linha 241.
```javascript
  um('[onclick^="abrirModalAgenda("]').click(); await esperar('agenda A',()=>topo('agenda-modal')); const enviarA=enviarAgendaAceiteGo, b=lista.querySelector('.vinc-row:not(#row-'+f.cid+')'), cidB=Number(b.id.slice(4)); um('[onclick^="enviarAgendaAceite"]').click(); confere(!um('#hx-confirma-fundo').hidden,'pergunta A'); fecharDrawer(); confere(um('#hx-confirma-fundo').hidden,'pergunta cancelada'); b.querySelector('.vinc-nome').click(); await esperar('B',()=>um('[data-painel-vinculo="'+cidB+'"]')); um('[onclick^="abrirModalAgenda("]').click(); await esperar('agenda B',()=>topo('agenda-modal')); um('#hx-confirma-sim').click(); await enviarA(f.cid); confere(!resultado(),'nenhuma gravação de A em B'); fecharDrawer(); await abrir(); um('[onclick^="abrirModalAgenda("]').click(); await esperar('agenda',()=>topo('agenda-modal'));
```

**5. Testes, teto e Proibido** [nao verificado]

- Na última volta, as conjunções preservam as condições anteriores. A prova antiga de clique após swap da linha foi retirada na peça 3. `test_vincular_gaveta.py:68-73,110-133`, `test_vincular_linha.py:80-97`, anexo `x_1_peca.patch`.
- Teto informado contra `HEAD~2`: produto 190/190, testes 260/260. Contam entradas, inclusive substituições, sem crédito pelas saídas. As quatro substituições propostas acrescentam zero linhas ao total. Medição independente da base [nao verificado]. `CORTES.md:4656`, anexo `x_3_construtor.md:13-20`. [nao verificado]
- Proibido mudar gravação, recusa ou pergunta: o diff do escritor acrescenta o cabeçalho de confirmação após a transação. `views.py:429-465`.
- Proibido tocar em escala, posto ou folga de alguém: alteração real de cadastro [nao verificado].
- Proibido mudar aparência de outra tela: alteração compartilhada de camadas expressamente autorizada em 3.5. Comparação visual externa [nao verificado]. `CORTES.md:4650`.
- Proibido atualizar lista ou barra por trás: busca abortada e resposta aposentada descartada antes do swap. `vincular.html:114-118,195-228`.
- Proibido tocar `ponto/`, `folha/` ou migrations: nenhum desses caminhos aparece no diff fornecido. Anexo `x_1_peca.patch`.

**Fila 9:** (1) clique duplo na Folha/app, (2) colagem repetida após falha, (3) perda de horas ainda não enviadas ao remover bloco (`agenda_edit_dia.html:163-282`), (4) login injetável em GET de agenda, (5) aviso tardio de abertura aposentada (`agenda_modal.html:220-280`), (6) prazo mistura gravação e releitura (`vincular.html:161-170`), (7) foco inicial e pós-recarga, (8) projeção preservada potencialmente desatualizada (`vincular.html:173-180`), (9) alvo HTMX ainda aponta à linha (`painel_vinculo.html:127-154`).

Suíte inteira, demais mutantes e RED das substituições [nao verificado]. [nao verificado]

## 31/12 13:58 · sessao a628299e701a · O280 · construtor · origem=Code

RESUMO: achado | proximo: certificar RED-CERTO na sessão | onde: app/ponto/calculador/pontualidade.py:58

Diff entregue na cópia, com os três arquivos autorizados.

## P-1 a P-7

- **P-1** — O juiz da casa passa a decidir também quando a entrada ocupa o índice zero, havendo um único par e uma única pausa. `app/ponto/calculador/pontualidade.py:57-62`
- **P-2** — Preservada a consulta anterior para índices positivos, inclusive com múltiplos pares. `app/ponto/calculador/pontualidade.py:58-64`
- **P-3** — No partido, o atraso bruto de 430 minutos recebe o teto de 480 − 230 = **250 minutos**, com antecipada zero exato. `app/ponto/tests/test_o280_bateria_da_lei.py:6849`
- **P-4** — O caso 12:30 substitui o de 12:58, que permanece coberto por `test_i26_E3_a_volta_vence_a_distancia_da_cabeca`. Acrescentados os controles dos dois lados do empate. `app/ponto/tests/test_o280_bateria_da_lei.py:6034-6039,6844-6848`
- **P-5** — Corrigido o rateio na fonte. Uma parcela isolada recebe o total inteiro. Acrescentada a prova de rateio simultâneo, com bruto (20, 20), teto 10 e resultado exato (5, 5). `app/ponto/calculador/pontualidade.py:145-149` e `app/ponto/tests/test_o280_bateria_da_lei.py:6914-6917`
- **P-6** — `_pontas` recebe `dia` do chamador. Eliminada a derivação por `.date()`. `app/ponto/calculador/pontualidade.py:47,59,127`
- **P-7** — Acrescentados os três testes da fatia 7. `app/ponto/tests/test_v3_noturno_dos_julgados.py:168-180`

## Conta à mão

Jornada 07:00–19:00, pausa 12:00–13:00, previsto 660 minutos e saída às 19:00.

| Entrada | Trabalhado | Juiz | Teto | Atraso base → cura |
|---|---:|---|---:|---:|
| 12:00 | 420 | hii | 240 | 240 → 240 |
| 12:15 | 405 | hii | 255 | 255 → 255 |
| 12:29 | 391 | hii | 269 | 269 → 269 |
| 12:30 | 390 | hfi −30 | 270 | **270 → 0** |
| 12:31 | 389 | hfi −29 | 271 | 0 → 0 |
| 12:50 | 370 | hfi −10 | 290 | 0 → 0 |
| 13:10 | 350 | hfi +10 | 310 | 0 → 0 |
| 13:11 | 349 | hfi +11 | 311 | 311 → 311 |

Antecipada zero em todos os casos indenizáveis. Nos correspondentes sem confirmação da ata, permanece a causa `('pausa não confirmada pela ata',)`. Contas por leitura de `app/escala/utils.py:217-251,554-555`, `app/escala/regua_defesa.py:488-493` e `app/ponto/tests/test_o280_bateria_da_lei.py:6844-6859`.

## P-2 — Conferência contra a base

| Caso de dois pares | Base | Cura |
|---|---:|---:|
| B01 — entrada 08:05 | (0, 0) | (0, 0) |
| B02 — entrada 08:06 | (6, 0) | (6, 0) |
| B03 — duas pontas toleradas | (0, 0) | (0, 0) |
| B04 — partido | (6, 5) | (6, 5) |
| B05 — noturno | (6, 0) | (6, 0) |

Conferência estática dos gabaritos. `app/ponto/tests/test_o280_bateria_da_lei.py:6841-6843`

Com duas pausas cadastradas, permanece a decisão anterior, inclusive para a segunda volta. A abertura adicional da guarda exige exatamente um par e uma pausa. `app/ponto/calculador/pontualidade.py:57-64`

## Cinco defeitos para plantar

| Nº | Trecho literal → mutante | RED esperado |
|---|---|---|
| 1 | `if idx or (idx == 0 and len(pares) == 1 and pausa_unica):` → `if idx:` | I26-E3, 12:30, volta a cobrar 270. `app/ponto/tests/test_o280_bateria_da_lei.py:6848` |
| 2 | Restaurar `atraso *= teto/(atraso+antecipada)` e `antecipada = total-atraso` | Partido, volta a produzir `(250.00000000000003, -2.8e-14)`. `app/ponto/tests/test_o280_bateria_da_lei.py:6849` |
| 3 | `_dentro(trabalho, ((zero-timedelta(hours=2),cinco),))` → `(inicio < cinco and fim > zero)` | `test_noite_inteira_na_pausa`, produz 120 minutos noturnos em vez de zero. `app/ponto/tests/test_v3_noturno_dos_julgados.py:168` |
| 4 | Apagar `not (p and p.tolerada) and` | `test_extra_declarada_com_variacao_tolerada`, transforma HE zero em dúvida. `app/ponto/tests/test_v3_noturno_dos_julgados.py:172` |
| 5 | `not cadeia or` → `cadeia and` | `test_extra_declarada_sem_marcos`, perde a causa da extra declarada na escala. `app/ponto/tests/test_v3_noturno_dos_julgados.py:177` |

Contas da fatia 7:

- **a:** 180 + 120 = 300 minutos trabalhados, todos diurnos.
- **b:** 483 − 480 = 3 minutos tolerados, HE zero.
- **c:** 240 minutos diurnos, HE indeterminada com causa da escala.

`app/ponto/calculador/noturno.py:31,61,75-80`

## Diff

`git diff --numstat HEAD`

```text
9   9   app/ponto/calculador/pontualidade.py
7   7   app/ponto/tests/test_o280_bateria_da_lei.py
14  0   app/ponto/tests/test_v3_noturno_dos_julgados.py
```

Tamanhos finais respectivos de **152, 6939 e 180 linhas**. `git diff --check HEAD` sem ocorrências.

Suíte, execução dos mutantes e certificação RED-CERTO [nao verificado], conforme o rito solicitado. [nao verificado]

## 31/12 13:57 · sessao e274ce7864cf · SDF-CADASTRO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir migration, perda da marca e aviso da tela | onde: app/escala/migrations/0046_tipoescala_sdf.py:9

**1. Decisões**

- S-1 cumprida. Booleano positivo, padrão `False`. `app/escala/models.py:165`
- S-2 cumprida. Chave somente no trabalho marcado, DNA versão 2 conservada. `app/ponto/management/commands/gerar_celulas.py:16,132`
- S-3 cumprida. A célula existente é autoridade inclusive quando a chave está ausente. `app/escala/models.py:1511`
- S-4 cumprida. Tupla compatível, alimentação em lote, CLT e cadastro por jornada respeitados. `app/ponto/calculador/cadastro.py:15,88`, `app/ponto/calculador/intrajornada.py:71`
- S-5 cumprida literalmente. Caixa, prévia e POST parcial implementados. A promessa da ajuda é incorreta na folha atual. `app/templates/escala/wizard_tipo_escala.html:117`, `app/templates/escala/_wizard_preview.html:12`, `app/escala/views_wizard.py:67`
- S-6 cumprida. Cópia e guarda do assistente incluem a marca. `app/escala/services/cadastro_tipo.py:374,525`
- S-7 cumprida. Reutiliza a propagação existente. `app/escala/services/cadastro_tipo.py:441,448`
- S-8 cumprida. Dispensa limitada ao piso de 60. `app/escala/models.py:657`

**2. Portas de cadastro**

- Assistente, inclusive personalizada, grava a marca e conserva na edição parcial. `app/escala/services/cadastro_tipo.py:185,256`
- Molde filho novo herda ciclo e base. SDF exige declaração própria, começando desmarcado. Mesmo tratamento de `permite_hora_extra` e extra fixa. `app/escala/services/cadastro_tipo.py:180,254,263`
- Cópia explícita leva SDF. Os campos de HE continuam omitidos nessa cópia, defeito anterior. `app/escala/services/cadastro_tipo.py:510,525`
- Personalização individual automática clona o registro integral, incluindo SDF e HE. O comando usa essa porta. `app/escala/services/cadastro_tipo.py:542,552`, `app/escala/management/commands/ajustar_escalas_auto.py:95`
- Admin grava o formulário do modelo, propagando somente futuras. Correção de folga conserva a marca omitida. `app/escala/admin.py:24`, `app/escala/services/cadastro_tipo.py:493`, `app/chamados/services/limbo_folgas.py:121`
- Edição coletiva de tipos não localizada [nao verificado]. Lote de folgas usa as portas existentes. `app/escala/folgas.py:627`
- Importação AEJ desativada. Sincronização externa via banco permanece [nao verificado]. `app/ponto/views.py:61`
- **B1 — Perda silenciosa pela tela antiga.** POST completo legado sem `visto` e sem o novo campo desmarca SDF. Admin também aceita formulário antigo com checkbox ausente, sem guarda de concorrência. `app/escala/views_wizard.py:42,60`, `app/escala/services/cadastro_tipo.py:400`, `app/escala/tests/test_wizard_views.py:252`, `app/escala/admin.py:8,24`

**3–4. DNA e regeneração**

- Fora de regeneração, dia passado conserva ausência da marca. Pelo assistente, células geradas são refeitas desde o início da competência anterior ou do vínculo, o maior deles, até hoje. Futuras existentes também são refeitas. `app/escala/models.py:1521`, `app/escala/services/cadastro_tipo.py:461,489`
- Troca de posto e demais regenerações de geradas usam o cadastro vigente. Editadas são preservadas na regeneração, inclusive na troca de posto. Nova edição humana recalcula DNA. Folga perde a chave deliberadamente. `app/ponto/portas/celula.py:364,372,786,803`
- Exportação e holerite publicado protegem o dia na regeneração. `app/ponto/management/commands/gerar_celulas.py:137`, `app/ponto/portas/celula.py:358`
- Comparação integral do DNA detecta SDF. Lâmpadas e impressão dos insumos leem marcos específicos. `app/ponto/management/commands/tripwire_celulas.py:30`, `app/ponto/services/cartorio.py:518,653`

**5–6. Conta e piso**

- Caso de origem, devido 60, gozado 20, suprimido 40. Comum indeniza 40; SDF indeniza zero; CLT marcada indeniza 40. SDF sem pausa indeniza zero quando julgada sem pendências. Comum com 49 gozados indeniza 11. `app/ponto/calculador/intrajornada.py:35,40,72,82`
- Empresa declarada CCT sem convenção aplicável gera dúvida de cadastro. `app/core/regua_cct.py:434`, `app/ponto/calculador/cadastro.py:60`
- A lista do DP consulta o mesmo juiz. O piso de 15 continua exigível. `app/relatorios/pendencias.py:139`, `app/escala/models.py:659,892`

**7–8. Bloqueios restantes**

- **B2 — Promessa falsa na tela.** V2 continua indenizando pausa batida a menor acima da tolerância. Sem batida, pode indenizar 60 ou reconhecer pré-assinalação e pagar zero, conforme a regra atual, independentemente de SDF. `app/ponto/motor_calculo_v2.py:2194,2216,3255,3269`
- Frase correta: “Zera a indenização no motor novo, ainda fora da folha.” `app/ponto/calculador/intrajornada.py:72`
- **B3 — Migration incompatível com escritor antigo.** `default=False` é padrão do ORM, sem `db_default` persistente. Após a migration, INSERT do processo antigo omite a coluna NOT NULL e falha. O deploy migra antes do HUP. SQL efetivo [nao verificado]. `app/escala/migrations/0046_tipoescala_sdf.py:9`, `app/requirements.txt:13`, `bin/deploy.sh:295,302`

**9–10. Fila, provas e teto**

1. Dia passado sem célula usa o cadastro vivo. Geração tardia também pode congelar a marca atual em data passada. `app/escala/models.py:1522`, `app/ponto/portas/celula.py:1694,1706`
2. `DNA_CHAVES` permanece fechado e não contém SDF. Testes antigos só exercitam DNA comum. Censo de diferenças vê apenas marcos. `app/ponto/management/commands/gerar_celulas.py:17`, `app/escala/tests/test_celula_dia.py:121`, `app/ponto/management/commands/censo_col900.py:118`
3. Ajuste automático A4 ainda impõe 60/15 por conta própria. Uma duração SDF de 30 pode virar 60 nessa porta. `app/escala/services/escala_auto_executor.py:78`
4. Falta prova integrada de SDF sem pausa quando a confirmação pela ata está pendente. Essa causa interrompe a conta antes da dispensa. `app/ponto/calculador/pausa_janela.py:134`, `app/ponto/calculador/intrajornada.py:23`
5. Selo negativo do V2, DNA comum, seis consultas e casos comuns já passam isoladamente na base por inspeção. Os testes agrupados contêm asserções novas que devem falhar. Nenhum teste antigo foi enfraquecido no patch. RED e mutantes executados [nao verificado]. `app/escala/tests/test_sdf_cadastro.py:47,103`, `app/ponto/tests/test_v3_cadastro_por_dia.py:34,147`
- **Teto dentro:** 49/90 linhas de produto e 157/170 de teste, pelas adições do anexo `x_1_peca.patch`. Comparação Git independente [nao verificado]. [nao verificado]
- Quantidade efetiva de escalas SDF e indenização atual por empresa e competência [nao verificado]. Dado fornecido não discrimina esses resultados.

## 31/12 13:57 · sessao 5e83bfdcf33d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutantes e suíte | onde: app/chamados/services/fio.py:480

**V-1.** Carga mista esvaziada e `_pv_memo` invalidado. O julgamento guardado poderia sobreviver à troca de horizonte porque sua chave coincide com a leitura avulsa. `fio.py:475-483`, `juizes.py:991-994`.

**V-2.** Todos os resultados são calculados antes da atribuição aos cartões. A falha intermediária preserva os valores iniciais falsos e o registro do erro. `fio.py:808-839`.

**Teto conferido por Git**

| Arquivo | Entradas | Teto |
|---|---:|---:|
| `fio.py:480` | 7 | 10 |
| `test_conversa_em_lote.py:215` | 30 | 30 |

**Defeitos para plantar**

1. V-1, remover integralmente o trecho de `fio.py:480`:

   ```python
   if cargas is not None and any(p.pk not in cargas for p in perguntas_do_fio):
       cargas.clear()
       for p in lote:
           p.__dict__.pop('_pv_memo', None)
   ```

   RED esperado em `test_RED_carga_mista_rele_a_conversa`, `test_conversa_em_lote.py:215`.

2. V-2, substituir o trecho de `fio.py:812`:

   ```python
   orfaos = [_orf(ch, turnos_por_dia=turnos_por_dia) for ch in chamados]
   for ch, regularizavel in zip(chamados, orfaos):
       ch.orfao_regularizavel = regularizavel
   ```

   Por:

   ```python
   for ch in chamados:
       ch.orfao_regularizavel = _orf(ch, turnos_por_dia=turnos_por_dia)
   ```

   RED esperado em `test_RED_orfaos_sem_contagem_parcial`, `test_conversa_em_lote.py:288`.

A prova de carga completa foi preservada em `test_conversa_em_lote.py:197-209`.

Diff entregue na cópia, sem commit. Execução dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

## 31/12 13:04 · sessao 1935aa16c5f0 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: falha adicional da conversa com produtor alcançável | proximo: trocar | onde: app/chamados/views.py:1049

**1. Mesma classe? Não.**

- Anterior: «0, certo 1». Número incorreto após duas leituras da mesma pessoa (`x_2`, anexo, seção 2).
- Nova: «A exceção interrompe a conversa antes do render». Regressão de disponibilidade (`x_1`, anexo, seção 4; `views.py:1047-1090`).

**2. Segura o pouso? Sim.** O PRINCIPIO exige prova pela porta de produção ou dado real. Reprodução em memória só vira saldo quando demonstrada a ausência de produtor. Dúvida bloqueia (`CLAUDE.md:166-171`). [nao verificado]

- Empresa, praça e pessoa: `isdigit()` aceita caracteres que `int()` recusa. Confirmei o `ValueError` no Python local. Uma sequência decimal excessivamente longa também falhou (`services/painel.py:125-130`). Reprodução HTTP [nao verificado].
- Busca e urgência: filtros pelo ORM. Caractere nulo pode falhar na consulta PostgreSQL (`services/painel.py:116-124`, `app/config/settings/saas.py:83-92`). Execução dessa consulta [nao verificado].
- Chamado sem data: campo obrigatório e cálculo protegido por `if criado_em else 0` (`models.py:82`, `services/verbos.py:57`).
- A tela envia os cinco filtros. O endereço também permite fornecê-los diretamente (`painel_gestao.html:301,555`, `views.py:1049-1052`).
- O placar compartilha a conta, mas pode devolver o lavrado ou 304 (`views.py:978-1017`). O dado raspado registra 141 respostas 200, quatro 304 e 39 modais 200 (`x_5`, anexo). Quantos executaram a conta, pessoas afetadas e minutos [nao verificado].

**3. Hoje no ar:** sim, pelo caminho anterior mostrado em `x_3`. As duas escritas antecediam o render. A configuração da cópia não contém `ATOMIC_REQUESTS` (`views.py:1037,1047,1090`, `services/nota.py:138-139`, `models.py:1205-1206`, `app/config/settings/saas.py:83-92`). Comportamento efetivamente observado no ar [nao verificado].

A peça acrescenta uma causa independente de interrupção, inclusive por parâmetros exclusivos da nova conta (`views.py:1049-1052`).

**4. Menor cura proposta:** proteger a origem dos filtros (`services/painel.py:113-132`).

Hoje:
```python
if str(f_colab).isdigit():
    chamados_qs = chamados_qs.filter(colaborador_id=int(f_colab))
if f_empresa.isdigit():
    chamados_qs = chamados_qs.filter(colaborador__empresa_id=int(f_empresa))
if f_praca.isdigit():
    chamados_qs = chamados_qs.filter(colaborador__posto__praca_id=int(f_praca))
```
Novo, acrescentando a guarda de texto antes dos filtros e substituindo os três `if`:
```python
if '\x00' in (f_q or '') or '\x00' in (f_urgencia or ''):
    return chamados_qs.none() if leve else _ordenar_lista(chamados_qs.none())

for campo, valor in (('colaborador_id', str(f_colab)),
                     ('colaborador__empresa_id', f_empresa), ('colaborador__posto__praca_id', f_praca)):
    if valor.isdigit():
        if not valor.isdecimal() or any(int(d) for d in valor[:-19]):
            chamados_qs = chamados_qs.none()
        else:
            n = int(valor[-19:])
            chamados_qs = chamados_qs.filter(**{campo: n}) if n < 2**63 else chamados_qs.none()
```
São **10 linhas de produto**, total 95/95 pela medida informada. A conta continua após a escrita. Falha operacional genérica continua possível. Proposta ainda sem teste [nao verificado]. [nao verificado]

**5. Fila:** nenhuma das quatro apresenta bloqueio adicional demonstrado. Troca de recorte, carimbos iguais e transporte já encontram limitações no caminho anterior (`x_3`, anexo; `painel_gestao.html:302-318,579`).
A quarta cabe. Ao final de `test_R1_pilulas_e_recortes`, abrir A com `fio_resumo=1`, conferir o cabeçalho `1` e acrescentar `self.pilulas(self.get(), (1, 1, 1, 1, 1))` ocupa duas linhas (`test_central_rapida.py:67-81`). Outras duas permitem testar os filtros inválidos pela porta do modal. Execução [nao verificado].

**6. DECISÃO (ii). DECIDIDO PELA LEI seção 7b, PRINCIPIO e ENTRADA-DE-OBRA (5).** Trocar dentro de 95/180. A volta única de 12:35 já foi construída e verificada. Outra volta pede palavra do dono, embora caiba nas linhas (`x_4`, anexo; `CLAUDE.md:277-281`). A cura técnica dispensa nova lei e `!` (`CLAUDE.md:193-196`, `.claude/skills/paradas-e-avais/SKILL.md:41-46`).

Abri os arquivos da cópia. Os anexos não existem como arquivos locais e a cópia não contém histórico Git. Usei os anexos transcritos no pedido. Teto independente e suite verde [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 13:03 · sessao c23c0a698726 · SDF-CADASTRO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus verificar | onde: app/escala/models.py:165

## Entrega

| Decisão | Implementação |
|---|---|
| S-1 | Campo booleano com `default=False`. `app/escala/models.py:165`, `app/escala/migrations/0046_tipoescala_sdf.py:9` |
| S-2 | DNA recebe `sdf=True` somente no dia de trabalho marcado. `app/ponto/management/commands/gerar_celulas.py:132` |
| S-3 | Leitor do vínculo respeita a célula congelada e consulta o tipo na ausência dela. `app/escala/models.py:1511` |
| S-4 | `CadastroDia.sdf`, alimentação em lote e aplicação da regra conforme o regime trabalhista. `app/ponto/calculador/cadastro.py:88`, `app/ponto/calculador/intrajornada.py:72` |
| S-5 | Checkbox, prévia e conservação no POST parcial. `app/templates/escala/wizard_tipo_escala.html:117`, `app/templates/escala/_wizard_preview.html:12`, `app/escala/views_wizard.py:67` |
| S-6 | Cópia e guarda de tela velha. `app/escala/services/cadastro_tipo.py:374`, `app/escala/services/cadastro_tipo.py:525` |
| S-7 | Regeneração pela porta existente. `app/escala/services/cadastro_tipo.py:441` |
| S-8 | Dispensa SDF no piso de 60 minutos pelo juiz existente. `app/escala/models.py:659` |

## Teto

Linhas adicionadas contra a BASE, incluindo os dois arquivos novos.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/escala/models.py` | 17 | |
| `app/escala/migrations/0046_tipoescala_sdf.py` | 12 | |
| `app/escala/services/cadastro_tipo.py` | 5 | |
| `app/escala/views_wizard.py` | 2 | |
| `app/templates/escala/wizard_tipo_escala.html` | 6 | |
| `app/templates/escala/_wizard_preview.html` | 1 | |
| `app/ponto/management/commands/gerar_celulas.py` | 2 | |
| `app/ponto/calculador/cadastro.py` | 3 | |
| `app/ponto/calculador/intrajornada.py` | 1 | |
| `app/escala/tests/test_sdf_cadastro.py` | | 107 |
| `app/ponto/tests/test_v3_intrajornada_julgada.py` | | 30 |
| `app/ponto/tests/test_v3_cadastro_por_dia.py` | | 20 |
| **Total** | **49/90** | **157/170** |

## Oito mutantes para o Code

Falhas esperadas, com execução pendente [nao verificado].

| # | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `default=False` → `default=True` (`app/escala/models.py:166`) | `app/escala/tests/test_sdf_cadastro.py:103` |
| 2 | `if trabalha is True and getattr(te, 'intervalo_pago_na_parcela_sdf', False):` → `if getattr(te, 'intervalo_pago_na_parcela_sdf', False):` (`app/ponto/management/commands/gerar_celulas.py:132`) | DNA na folga. `app/escala/tests/test_sdf_cadastro.py:47` |
| 3 | `return (cel.dna or {}).get('sdf') is True` → `return self.tipo_escala.intervalo_pago_na_parcela_sdf` (`app/escala/models.py:1521`) | Retroatividade indevida. `app/ponto/tests/test_v3_cadastro_por_dia.py:21` |
| 4 | `(dia, celulas=celulas)` → `(dia)` (`app/ponto/calculador/cadastro.py:88`) | Teto de seis consultas. `app/ponto/tests/test_v3_cadastro_por_dia.py:34` |
| 5 | `else c.sdf if c else None` → `else None` (`app/ponto/calculador/intrajornada.py:72`) | SDF com 20 minutos indeniza indevidamente 40. `app/ponto/tests/test_v3_intrajornada_julgada.py:51` |
| 6 | `False if empresa and empresa.regime_trabalhista == 'clt' else c.sdf if c else None` → `c.sdf if c else None` (`app/ponto/calculador/intrajornada.py:72`) | CLT marcada perde indevidamente a indenização. `app/ponto/tests/test_v3_intrajornada_julgada.py:51` |
| 7 | Retirar `'intervalo_pago_na_parcela_sdf'` da tupla de `marca_cadastro` (`app/escala/services/cadastro_tipo.py:374`) | Tela velha aceita alteração. `app/escala/tests/test_sdf_cadastro.py:60` |
| 8 | `self.intervalo_indenizavel or self.intervalo_pago_na_parcela_sdf` → `self.intervalo_indenizavel` (`app/escala/models.py:659`) | Escala SDF com pausa de 30 minutos recusada. `app/escala/tests/test_sdf_cadastro.py:92` |

## Testes antigos sensíveis [nao verificado]

- Vocabulário do DNA e compatibilidade com a extra declarada. `app/escala/tests/test_celula_dia.py:113`, `app/escala/tests/test_t2_lampadas.py:28`, `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402`.
- Consultas em lote e construção posicional de `CadastroDia`. `app/ponto/tests/test_v3_cadastro_por_dia.py:138`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:57`.
- Intrajornada comum e SDF explícito por jornada. `app/ponto/tests/test_v3_intrajornada_julgada.py:90`, `app/ponto/tests/test_v3_intrajornada_julgada.py:185`.
- Tela velha e piso legal. `app/escala/tests/test_wizard_views.py:229`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:45`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:371`.

**LEI-AKITA:** origem=`app/escala/models.py:165`, testemunha=`app/escala/models.py:1511`, RED=`app/escala/tests/test_sdf_cadastro.py:47`, quem-mais-le=`app/ponto/calculador/intrajornada.py:72`, juízes novos=0, padrão=Single Source of Truth.

Diff entregue na cópia. Certificação da suíte, RED e mutantes pendente, conforme o rito solicitado [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_2542 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
