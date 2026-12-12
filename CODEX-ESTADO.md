# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 08:33** · publicado em **12/12/2026 08:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 08:33 · sessao ca4fea4a2617 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 11 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_avais.txt:1

# CONFERE-NOITE-1112-0020 — TOLERANCIA-SEM-LEITOR

**Cinco avais conferidos.** A contagem distingue divergências de texto, contrato e implementação. A cópia fornecida e a c10 são referências distintas. A c10 foi examinada pelo laudo anexo. `x_avais.txt:1–9` · `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

A numeração abaixo usa o LEIS vivo, incluindo as duas linhas novas da L-031. Na cópia do commit, a linha 80 ainda contém a L-032. `x_leis_vivo.md:79–82` · `app/docs/LEIS.md:79–80`

## 1. COMBOIO-PELA-REGRA-1012-2130

**CONFERE — autorização do motor e invariante (a).** O aval libera o motor dentro do escopo e proíbe juiz novo. A emenda da L-126 retirou o motor dos proibidos. A L-002 determina autoridade única e a L-011 condiciona o nascimento de juiz. Os juízes de turno, marco, intervalo e tolerância já estão declarados. `x_avais.txt:1` · `x_leis_vivo.md:60,69,149` · `app/core/juizes.py:215–225`

**DIVERGENCIA 1 — invariante (c), indenização exclusivamente pela flag.**

- Aval 2130 — “indenizacao SO pela flag intervalo_indenizavel”. `x_avais.txt:1`
- L-031 complemento — “qualquer que seja `TipoEscala.intervalo_indenizavel`; a flag decide so o intervalo NAO BATIDO”. `x_leis_vivo.md:80`
- O aval 0015 mantém os quatro invariantes e exige que **60 devidos / 59 batidos pague 1 minuto**. Com flag `False`, as duas formulações dão respostas diferentes. `x_avais.txt:6–9`

**DIVERGENCIA 2 — invariante (d), momento do DIFF e condição de parada.**

- Aval 2130 — “DIFF na sombra e opus final antes do pouso”, com “PAREI so em lei ou !”. `x_avais.txt:1` [nao verificado]
- Corte 529 — “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. `x_cortes_obra.txt:2` · `app/docs/CORTES.md:529`
- A mesma condição consta do item RC1-4-TOLERANCIA-58. O aval 2130 não declara a substituição desse corte. A execução prévia do DIFF está [nao verificado]. `app/docs/BACKLOG.md:798` · `x_verif_c10_r.md:52`

**DIVERGENCIA 3 — invariante (b), data civil e defaults.**

- Aval — “nenhum default fora do juiz, nenhuma data civil como fallback (sem dia julgado = 'nao sei')”. `x_avais.txt:1`
- Cópia — `_dia_turno_juiz.get(entrada_local, entrada_local.date())`, substituição de pares pela data civil e intervalo indisponível convertido em zero. `app/ponto/motor_calculo_v2.py:727–735,1485–1507,2663`
- C10 — o laudo registra **20 minutos de HE50 sem causa** quando falta a decisão de folga, previsto ausente representado por zero, cadastro ausente memorizado como zero e seleção sem turno único. `x_verif_c10_r.md:14–17,44`

A L-085 determina que “A JORNADA PERTENCE AO DIA DE INICIO”. A L-020 preserva dia e marcos congelados. `x_leis_vivo.md:71,119`

**DIVERGENCIA 4 — tolerância cadastrada versus corpo do commit.** [nao verificado]

- Contrato — atraso e HE pela mesma régua do Sindicato, vazio em **5/10**, sem tolerância por turno. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635`
- Cópia — os dois campos constam em `SEM_EFEITO_NO_CALCULO`. O motor declara **10/20**, aplica 10 por marca e multiplica a tolerância semanal de HE pelos dias apurados. `app/core/regua_cct.py:72–87` · `app/ponto/motor_calculo_v2.py:51–61,2259–2263,3462–3465`
- O pintor também importa o 10 fixo. No exemplo semanal do dossiê, **2.655 − 2.640 = 15**, abaixo do limite antigo de 50. Resultado registrado **0**, esperado **15 HE50**. `app/escala/utils.py:300–312` · `x_dossie.md:9–13`

**DIVERGENCIA 5 — contrato do dossiê versus teto da L-093.**

- Dossiê — partido misto exige **8 minutos de atraso e 4 de HE50** nas rubricas finais. `x_dossie.md:30,37,53`
- L-093 — “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. `x_leis_vivo.md:113`
- O próprio exemplo tem **480 − 476 = 4** de teto. O código aplica esse teto após a apuração do partido. A c10 registra **4 de atraso e 0 de HE** para o misto. `app/ponto/motor_calculo_v2.py:1334–1344,3477–3480` · `x_verif_c10_r.md:38`

O comercial misto também exige **6 de atraso e 15 HE50**, embora o saldo trabalhado exceda o previsto em 9 minutos. `x_dossie.md:17` · `x_leis_vivo.md:113`

**CONFERE — escritor único, com lacuna de comprovação.** A exigência de um escritor para `PeriodoCalculo.c9` acompanha a L-007. A classe da cópia não declara esse campo. O escritor da árvore integrada permanece [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208–277` · `x_verif_c10_r.md:19`

**CONFERE — GUARDA_COMPETENCIA e DINHEIRO.** O veto a tocar a guarda coincide com a L-113 × DINHEIRO 2. A cópia guarda **09/2026**, com a retirada de 10 documentada. O laudo declara a guarda inalterada na c10. `x_avais.txt:1` · `x_leis_vivo.md:157–158` · `app/ponto/services/fechamento.py:39–53,1079–1087` · `x_verif_c10_r.md:50`

**CONFERE — ordem de pouso.** TOLERANCIA depois de PAR+INTERVALO consta também do contrato vivo. `x_avais.txt:1` · `x_backlog_linha.txt:1` [nao verificado]

## 2. CCT-INTERVALO-1012-2215

**CONFERE — correspondência documental interna.** As cláusulas 35, 36 e 25, o cadastro de 30/60, os 50%, a periculosidade habitual, a atribuição dos reais ao Domínio e o tratamento próprio do SDF constam do LEIS vivo. `x_avais.txt:2` · `x_leis_vivo.md:80–81`

O conteúdo integral do PDF, inclusive a afirmação de que nada dispõe sobre gozo parcial, está [nao verificado]. O anexo identifica o caminho externo, sem fornecer o documento. `x_avais.txt:2`

**DIVERGENCIA 6 — devido cadastrado versus piso do código.**

- Aval — “devido = o do cadastro (30 ou 60)”. `x_avais.txt:2–3,7`
- Código — `return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))`, salvo precedência do perfil. Acima de 360 minutos, o piso retorna 60. `app/ponto/motor_calculo_v2.py:2077–2084` · `app/escala/models.py:17–21`
- Para **30 cadastrados / 20 batidos**, o complemento manda **10**. Nesse ramo da cópia, sem perfil e com previsto superior a 360, a conta produz **40**. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:3075–3085`

**Ambiguidade associada.** A cópia possui testes de cadastro de **15, 90 e 160 minutos**, além da precedência de `PerfilApuracao`. O aval limita sua descrição a 30 ou 60. O tratamento dos demais valores por esse aval está [nao verificado]. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:56–59,115–141` · `app/ponto/motor_calculo_v2.py:961–968` · `x_avais.txt:2`

## 3. L031-ALINHA-1012-2310

**CONFERE — endereço literal da lei viva.** A linha 80 contém “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. A referência dos avais 2310 e 2315 confere no anexo vivo. `x_avais.txt:3–4` · `x_leis_vivo.md:80`

**DIVERGENCIA 7 — tolerância indenizatória ainda aplicada.** [nao verificado]

- Aval — “suprimido = devido - batido, sem tolerancia”. `x_avais.txt:3`
- Código — `TOLERANCIA_INTRA_MIN = 10`. O 12×36, partido e comercial descartam supressões de até 10 minutos. `app/ponto/motor_calculo_v2.py:66–69,3084–3085,3287–3292,3540–3543`
- **60/50 → 10** pela lei, **0** nesses ramos. Para **60/59**, o laudo da c10 registra **0 indenizado**, frente ao **1** exigido na integração. `x_leis_vivo.md:80` · `x_avais.txt:9` · `x_verif_c10_r.md:23`

**CONFERE — proibição anterior sobre intervalo não batido, expressamente corrigida.** O 2310 proibia mexer nele. O 0015 identifica essa proibição como erro do chat e atribui o núcleo à INTERVALO. A oposição histórica está expressa nos dois textos. `x_avais.txt:3,6–7`

**CONFERE — reais, piso curto, DIFF e opus.** As restrições e a medição das empresas 2, 3 e 4 reaparecem no aval 0015. Execução e resultados [nao verificado]. `x_avais.txt:3,7,9` · `x_verif_c10_r.md:52`

## 4. RESPOSTAS-1012-2315

**CONFERE — item 1, AUDITA-252.** A referência aproximada a `turnos.py:490–504` descreve o caso e a cura de 09/09. O piso efetivo é **15 minutos**. O teste exige **60 indenizados**, em vez dos 58 produzidos pela contagem dos dois minutos. `x_avais.txt:4` · `app/ponto/turnos.py:482,490–505,520–529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87–99`

Quantidade de colaborador-dias excluídos na competência 11 [nao verificado]. `x_avais.txt:4`

**CONFERE — item 2, SDF.** O 2315 segurava a alteração até a leitura da cláusula 25. A lei viva e o 0015 registram **0 minutos indenizados** condicionado ao cadastro próprio, com implantação posterior quando ausente. `x_avais.txt:4,7` · `x_leis_vivo.md:81`

**CONFERE — item 3, B3 ATELA, quanto ao escopo.** O item nomeia ATELA. A autorização não identifica TOLERANCIA como beneficiária. O rearme e os recibos `acc6adcd8` e `a6ed9bbd` estão [nao verificado]. `x_avais.txt:4` · `bin/disjuntor.py:250–251,2458`

## 5. COMBOIO-ESCOPO-1112-0015

**CONFERE — item (a).** Atribuição exclusiva das regras de intervalo à INTERVALO e cálculo da pausa parcial conforme o complemento. Persistem as divergências 1, 6 e 7. `x_avais.txt:6–7` · `x_leis_vivo.md:80`

**DIVERGENCIA 8 — item (b), flag exigida versus condição de cadastro.**

- Aval — `True` indeniza o suprimido e `False` representa pré-assinalado sem indenização. `x_avais.txt:7`
- A L-031 contém essa regra, mas seu ESTADO registra “leitura da flag adiada ate virar cadastro com trilha”. `x_leis_vivo.md:79`
- A cópia declara `default=False`, registra que a flag ainda não constitui cadastro declarado com trilha e mantém teste estrutural contra sua leitura pelo motor. `app/escala/models.py:108` · `app/core/juizes.py:1262–1266` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

O cumprimento da condição de cadastro com trilha está [nao verificado]. `x_leis_vivo.md:79`

**CONFERE — item (c), SDF.** A lei viva diz literalmente “sem esse cadastro a regra nao entra”. A origem nela indicada é o 2335, substituído integralmente pelo 0015, que conserva o conteúdo referente ao SDF. `x_avais.txt:6–7` · `x_leis_vivo.md:81`

**DIVERGENCIA 9 — item (d), alcance da pendência que barra o export.**

- Aval — “pendencia ou cadastro ausente” vira “nao sei” e “a porta do export barra com a lista”. `x_avais.txt:7`
- L-033 — “dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL, e a pergunta ao colab segue aberta sem bloquear”. `x_leis_vivo.md:83`
- A cópia contém isenção expressa para `FURO_PARCIAL` exclusivamente de pausa. O aval não distingue essa pergunta aberta das pendências que barram o export. `app/folha/export.py:1238–1253,1284–1299`

**DIVERGENCIA 10 — item (d), garantia de permanência no mensal e TXT.**

- Aval — “nunca tira o colab do mensal nem do TXT”, citando `folha/views.py:182`. `x_avais.txt:7`
- A linha 182 existe e chama o recálculo. A função usa `propagar_falha=False` por padrão, registra a exceção e executa `continue`. A montagem do TXT recebe os objetos devolvidos. `app/folha/views.py:181–188,234–237` · `app/ponto/services/fechamento.py:627–631,1529–1537`
- A classificação também pode emitir `status='fora'` por `cadastro_zero` ou `furo_espelho`. `app/folha/export.py:1062–1089`
- Na c10, o laudo registra **0,5 h gravada** com `extras_50=None` no leitor e ausência de ligação da lista de pendências ao portão. `x_verif_c10_r.md:11,42–43`

**DIVERGENCIA 11 — escritor exclusivo da pausa versus alterações da TOLERANCIA.**

- Aval — “INTERVALO-PRE-ASSINALADO-CONTRATO = escritor UNICO das regras de intervalo no comboio”. `x_avais.txt:7`
- Contrato da TOLERANCIA — proíbe mexer em `TOLERANCIA_INTRA_MIN` e restringe a obra à régua cadastrada de atraso e HE. `app/docs/PROMPTS.md:3635`
- C10 — o laudo identifica teto novo de HE acionado pela pausa suprimida, mudança do caso de **10/22 para 0/12** e do partido misto de **4 para 0 HE**. `x_verif_c10_r.md:13,31–34,38`
- A base da cópia calcula o limite mediante `min(_supr, self._intervalo_descontado_no_dia(quando))`. `app/ponto/motor_calculo_v2.py:2038–2056,3151–3157`

**CONFERE — divisão da PAR.** O 0015 devolve suas regras de intervalo à base e conserva dia do par, falta/DSR, pendência no partido e publicação sem veredito. A L-085 atribui jornada e DSR ao dia de início. O contraexemplo `verif_c35`, o esperado `600/0/90` e a tabela `verif_c44` estão [nao verificado]. `x_avais.txt:8–9` · `x_leis_vivo.md:119`

## Referências e limites da conferência

| Referência | Conferência |
|---|---|
| `validacao.py:610` do BACKLOG vivo | Endereço deslocado. A linha fecha uma pergunta. A declaração sobre tolerância encontra-se em `app/chamados/services/validacao.py:1240–1253`. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` |
| `BACKLOG.md:797` do dossiê | Endereço deslocado. A linha trata do integrador. O corte de tolerância está na 798. `x_dossie.md:53` · `app/docs/BACKLOG.md:797–798` |
| Cortes 361 e 620 | **CONFERE.** Tratam, respectivamente, da soma do cartão e da medição de tela. Seus vetos à tolerância pertencem a esses contextos. `x_cortes_obra.txt:1,3` · `app/docs/CORTES.md:361,620` |
| Certificação e dinheiro | **CONFERE.** A L-114 separa bateria e impacto. A L-113 × DINHEIRO 2 conserva a guarda e exige publicação prévia do impacto de ato de frota. `x_leis_vivo.md:156–158` |
| Evidência de execução | Brief original, PDF integral, DIFF sombra da competência 11, lista SDF, AUDITA-252, árvore integrada, suíte ORM e opus final [nao verificado]. `x_backlog_linha.txt:1` · `x_avais.txt:2,4,9` · `x_verif_c10_r.md:52` | [nao verificado]

**Resultado — 11 divergências numeradas.** O laudo c10 registra três bloqueios ainda abertos, referentes a pausa, publicação das pendências e seleção/defaults. `x_verif_c10_r.md:1–3`

Relatório apresentado nesta resposta, sem criação de `r.md`, conforme a restrição de somente leitura.

## 12/12 08:33 · sessao f031a4cc328a · PAR-PELO-TURNO · construtor · origem=Code

A p33 corrige os nove apontamentos do anexo em seis pontos. Removi o import sem uso e amarrei as oito capturas por argumentos padrão em cinco lambdas. Os dois imports locais de `marco_no_dia`, os casos de teste, os valores esperados e as asserções foram preservados. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:3) [nao verificado]

Os mutantes consistem em recolocar o import para provocar F401 e retirar, de cada lambda, os argumentos padrão adicionados para provocar B023. O relatório detalha as seis reversões. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:12)

Ruff, suíte, mutantes e equivalência em execução [nao verificado]. A mensagem de commit está no último bloco do relatório. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:23) [nao verificado]

## 12/12 08:28 · sessao aa74378bc8c4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver divergencias ao chat | onde: x_verif_c10_r.md:1

**Base da conferência.** O dado raspado não fornece números de linha para `x_avais.txt`, `x_leis_vivo.md` nem para o código do commit. Assim, a existência literal das leis citadas, sua correspondência com o contrato e as referências do código ficam **[nao verificado]**. O relatório c10 fornece referências de código, mas não substitui a leitura direta desses arquivos. **[nao verificado]** [nao verificado]

| Aval | Veredito e confronto |
|---|---|
| **COMBOIO-PELA-REGRA-1012-2130** | **DIVERGENCIA — invariantes (b) e (c), e escopo do comboio.** O aval exige ausência de defaults sem juiz e afirma que o desconto da pausa segue cadastro/flag, sob as leis citadas. O relatório c10 registra cadastro ausente ainda virando zero sem causa, seleção sem turno único, além de mudança que limita HE pela pausa e que classifica como fora do escopo da obra INTERVALO. `x_verif_c10_r.md:1` `x_verif_c10_r.md:13` `x_verif_c10_r.md:14` `x_verif_c10_r.md:15` **A correspondência literal com L-031/L-032 e o contrato vivo: [nao verificado].** |
| **CCT-INTERVALO-1012-2215** | **DIVERGENCIA — confirmação da fonte e execução.** O aval condiciona a execução à conferência do PDF e prevê cálculo pelo cadastro. A conferência no PDF externo e o conteúdo das cláusulas são **[nao verificado]** no dado raspado. Além disso, o relatório c10 encontra tolerância de 10 minutos ainda aplicada à indenização e mede 0 indenizado no caso de 60 devidos/59 batidos, enquanto o aval espera 1 minuto indenizado nesse caso. `x_verif_c10_r.md:1` `x_verif_c10_r.md:17` **Se a cláusula citada diz o que o aval afirma: [nao verificado].** | [nao verificado]
| **L031-ALINHA-1012-2310** | **DIVERGENCIA — “proibido mexer no intervalo não batido”.** O aval posterior, COMBOIO-ESCOPO, declara que essa proibição foi erro do chat e inclui o intervalo não batido no núcleo desta obra. `x_avais.txt` (posição exata: **[nao verificado]**). O relatório c10 aponta mudança de escopo envolvendo pausa e flag, e alega que o limite de HE pela pausa pertence à obra INTERVALO. `x_verif_c10_r.md:17` **Qual texto do código corresponde a cada cláusula: [nao verificado].** |
| **RESPOSTAS-1012-2315** | **DIVERGENCIA — itens 1 e 4 do aval COMBOIO-ESCOPO.** O aval manda medir o piso de par interno curto sem alterá-lo; o relatório diz que o piso permanece idêntico à base, mas não há medição de frota apresentada. `x_verif_c10_r.md:17` A exigência de que pendência nunca retire o colaborador do mensal/TXT nem impeça sua publicação conflita com o achado de que uma exceção pode fazer o fechamento pular o colaborador e de que a porta do TXT não consome a lista nova de pendências. `x_verif_c10_r.md:1` `x_verif_c10_r.md:22` `x_verif_c10_r.md:23` **Linhas literais do aval, do contrato e do código: [nao verificado].** |

**Ambiguidades que exigiriam decisão do construtor:** como tratar a exceção que pula o colaborador diante da regra de mão única do aval; como conciliar a seleção ainda sem turno único com a exigência de um único juiz; e como aplicar a regra SDF sem cadastro, dado que o aval prevê “próxima fatia” e o relatório não verifica esse cadastro nem a composição final. `x_verif_c10_r.md:14` `x_verif_c10_r.md:15` `x_verif_c10_r.md:23` **Referências literais correspondentes no código e no contrato: [nao verificado].**

**Conflito entre avais vigentes:** RESPOSTAS-1012-2315 substitui RESPOSTAS-1012-2305, mas o COMBOIO-ESCOPO-1112-0015 substitui L031-ALINHA-1012-2335 e corrige expressamente a proibição de mexer no intervalo não batido. A cronologia e a vigência literal desses registros em `x_avais.txt` não podem ser confirmadas por linhas do arquivo no dado fornecido. **[nao verificado]**

## 12/12 08:27 · sessao 01da1d729975 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_avais.txt:7

A conferência abaixo usa `x_leis_vivo.md` como o texto vivo fornecido. O arquivo `app/docs/LEIS.md` da cópia é diferente. A cópia não tem metadados Git acessíveis; sua identidade com o hash informado está [nao verificado]. O PDF da CCT não está disponível no caminho indicado; seu conteúdo está [nao verificado]. Não criei `r.md`, conforme a instrução de somente leitura. (`x_avais.txt:2`; `x_leis_vivo.md:80`; `app/docs/LEIS.md:80`)

**DIVERGÊNCIA 1 — flag como condição de toda indenização.** O COMBOIO diz “indenizacao SO pela flag `intervalo_indenizavel`”. O complemento vivo da L-031 diz que a pausa **batida a menor** indeniza o suprimido “qualquer que seja” a flag e que ela decide **só o intervalo não batido**. O escopo posterior também distingue os dois casos. (`x_avais.txt:1`; `x_leis_vivo.md:80`; `x_avais.txt:7`)

**DIVERGÊNCIA 2 — bloqueio do export e furo só de intervalo.** O COMBOIO-ESCOPO diz que pendência ou cadastro ausente vira “não sei” e que “a porta do export barra com a lista”. A L-033 viva diz que o dia com entrada e saída batidas e apenas intervalo faltante é pagável, com a pergunta aberta **sem bloquear**. O aval não distingue expressamente esse furo da pendência que mandou barrar; o construtor teria de decidir o alcance. (`x_avais.txt:7`; `x_leis_vivo.md:83`)

**DIVERGÊNCIA 3 — referência ao complemento no código da cópia.** L031-ALINHA e RESPOSTAS citam `LEIS.md:80` como a L-031 complemento. Ela existe no texto **vivo fornecido**, nessa linha; na cópia, `app/docs/LEIS.md:80` é a L-032, não o complemento. A referência confere para o anexo vivo, não para o arquivo da cópia. (`x_avais.txt:3`; `x_avais.txt:4`; `x_leis_vivo.md:80`; `app/docs/LEIS.md:80`)

**DIVERGÊNCIA 4 — referência do contrato da obra.** O BACKLOG atribui a `chamados/services/validacao.py:610` a declaração de que os campos de tolerância não chegam ao cálculo. Na cópia, essa linha executa `perg.fechar_por_admin(autor)`; uma declaração sobre `tolerancia_marcacao_min` aparece na linha 1240. A afirmação sobre os dois campos no cálculo inteiro não fica provada por essa última linha. (`x_backlog_linha.txt:1`; `app/chamados/services/validacao.py:610`; `app/chamados/services/validacao.py:1240`)

**DIVERGÊNCIA 5 — resultado do dossiê e teto da L-093.** Para o caso misto do partido, o dossiê pede **8 min de atraso e 4 min de HE50** e registra que o teto atual reduziria o atraso para **4 min**. A L-093 viva determina que atraso mais saída antecipada não ultrapassem previsto menos trabalhado; o próprio dossiê informa essa diferença como `480 − 476 = 4`. O dossiê atribui o resultado de 8 a “C”, mas o texto literal de C não foi fornecido para conferir eventual alteração da L-093. (`x_dossie.md:27`; `x_dossie.md:34`; `x_leis_vivo.md:113`; [nao verificado])

**COMBOIO-PELA-REGRA-1012-2130**

- **CONFERE:** a proibição de juiz novo acompanha a trava de nascimento de autoridade; o escritor único de estado acompanha a L-007. A existência e unicidade efetiva do escritor de `PeriodoCalculo.c9` na integração estão [nao verificado]. (`x_avais.txt:1`; `x_leis_vivo.md:60`; `x_leis_vivo.md:64`; `x_verif_c10_r.md:23`)
- **CONFERE:** a proibição de tocar `GUARDA_COMPETENCIA` é compatível com a proteção escrita para as competências nela cadastradas. A ausência de alteração na árvore integrada está [nao verificado]. (`x_avais.txt:1`; `x_leis_vivo.md:151`)
- **CONFERE:** a L-032 diz que o intervalo cadastrado sai da jornada; a ressalva sobre indenização pela flag é a divergência 1. (`x_avais.txt:1`; `x_leis_vivo.md:82`)
- **CONFERE:** DIFF na sombra e opus final antes do pouso são exigidos pelo aval; sua execução está [nao verificado]. As demais condições de dinheiro continuam escritas nas leis aplicáveis. (`x_avais.txt:1`; `x_leis_vivo.md:116`; `x_leis_vivo.md:148`; `x_leis_vivo.md:151`) [nao verificado]

**CCT-INTERVALO-1012-2215**

- **CONFERE no texto vivo:** o complemento da L-031 contém devido pelo cadastro, suprimido igual à diferença, adicional de 50%, periculosidade habitual na base e valor em reais do Domínio. A leitura direta das cláusulas 25, 35 e 36 no PDF está [nao verificado]. (`x_avais.txt:2`; `x_leis_vivo.md:80`; `x_leis_vivo.md:81`)
- **CONFERE quanto à sequência:** o aval inicialmente manda registrar SDF sem mudar o motor; o COMBOIO-ESCOPO posterior descreve sua regra por cadastro e mantém a ausência do cadastro para a próxima fatia. A implementação e a existência desse cadastro estão [nao verificado]. (`x_avais.txt:2`; `x_avais.txt:7`; `x_leis_vivo.md:81`)

**L031-ALINHA-1012-2310**

- **CONFERE no vivo:** devido de 30 ou 60 pelo cadastro, diferença sem tolerância e restrição sobre a base em reais correspondem ao complemento. A referência à cópia tem a divergência 3. (`x_avais.txt:3`; `x_leis_vivo.md:80`)
- **CONFERE quanto à substituição expressa:** o COMBOIO-ESCOPO chama de erro a proibição anterior de mexer no intervalo não batido e designa INTERVALO como escritora dessas regras. (`x_avais.txt:3`; `x_avais.txt:7`)
- **Ponto a devolver ao chat, sem resolver:** o aval mantém o piso para o par de dois minutos, enquanto o complemento formula `devido − batido`; o código exclui pares abaixo de 15 minutos da lista de intervalos. A aplicação conjunta ao par `S01:00/E01:02` depende de saber se “batido” no complemento significa qualquer par de batidas ou apenas intervalo reconhecido pelo juiz. (`x_avais.txt:3`; `x_leis_vivo.md:80`; `app/ponto/turnos.py:520`; `app/ponto/turnos.py:528`)

**RESPOSTAS-1012-2315**

- **CONFERE:** o trecho citado de `turnos.py` descreve o caso `S01:00/E01:02` e a cura do par interno curto; o código aplica o piso de 15 minutos. A quantidade de colab-dias da competência 11 está [nao verificado]. (`x_avais.txt:4`; `app/ponto/turnos.py:488`; `app/ponto/turnos.py:520`)
- **CONFERE quanto à sequência:** a suspensão de mudança para SDF é anterior ao COMBOIO-ESCOPO e à L-031 SDF fornecida como viva. A leitura da cláusula 25 e o estado efetivo de B3 e dos laudos citados estão [nao verificado]. (`x_avais.txt:4`; `x_avais.txt:7`; `x_leis_vivo.md:81`)

**COMBOIO-ESCOPO-1112-0015**

- **CONFERE:** a divisão entre batida a menor e não batido, inclusive `True` e `False`, corresponde aos textos vivos da L-031 e seu complemento. A tensão da instrução geral de export com a L-033 está na divergência 2. (`x_avais.txt:7`; `x_leis_vivo.md:79`; `x_leis_vivo.md:80`)
- **CONFERE:** SDF com zero minutos indenizados, reconhecido por cadastro e sem antecipar a regra quando o cadastro falta, corresponde à L-031 SDF. A existência do cadastro e seu leitor estão [nao verificado]. (`x_avais.txt:7`; `x_leis_vivo.md:81`)
- **CONFERE:** a atribuição exclusiva das regras de intervalo à obra INTERVALO e a retirada desses casos da PAR estão escritas no aval; a conformidade dos diffs e da árvore integrada está [nao verificado]. O verificador fornecido relata bloqueio de escopo na c10, mas essa árvore não está disponível para reprodução nesta cópia. (`x_avais.txt:7`; `x_avais.txt:8`; `x_verif_c10_r.md:2`)
- **CONFERE:** o caso de **60 devidos e 59 batidos = 1 minuto suprimido** acompanha o complemento vivo, para intervalo reconhecido. Na cópia, o motor ainda zera supressão de até 10 minutos: isso é estado anterior à cura, não prova de que o aval autorize mantê-lo. (`x_avais.txt:9`; `x_leis_vivo.md:80`; `app/ponto/motor_calculo_v2.py:3080`; `app/ponto/motor_calculo_v2.py:3084`)
- **CONFERE:** o aval proíbe mudar a base em reais/Domínio e exige verificação, integração, DIFF e opus na sequência declarada; os resultados desses atos estão [nao verificado]. (`x_avais.txt:9`; `x_leis_vivo.md:80`)

Não há, nos trechos conferidos, autorização expressa para reescrever DNA de célula ou criar outro juiz; a conformidade de uma implementação ainda não integrada com célula soberana e escritor único permanece [nao verificado]. (`x_leis_vivo.md:69`; `x_leis_vivo.md:64`; `x_avais.txt:1`)

## 12/12 08:26 · sessao 0771714de304 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 12 | proximo: devolver os 12 achados ao chat antes da proxima volta do construtor | onde: x_avais.txt:7

**CONFERE-NOITE-1112-0020.** Usei o `x_leis_vivo.md` como lei vigente e a linha anexada do BACKLOG como contrato da obra. As citações à c10 indicam resultados da sonda fornecida. A identidade da cópia local com o hash informado e o `brief_c1.md` ficam [nao verificado]. O conteúdo de `r.md` está nesta resposta, conforme a instrução de só leitura. `x_backlog_linha.txt:1` `x_verif_c10_r.md:3`

## COMBOIO-PELA-REGRA-1012-2130

- **CONFERE — escopo, substituição e ordem.** O aval libera o motor dentro do escopo de cada obra e substitui expressamente os itens 1, 2 e 4 do `2110` e o bloco `2120`. A referência histórica a `:2836` no BACKLOG não é uma autorização vigente por linha. Na cópia, `:2836` é a guarda de um par já pago. O contrato anterior também reserva a tolerância “por turno” para outra fatia e põe o pouso depois de PAR+INTERVALO. `x_avais.txt:1` `x_backlog_linha.txt:1` `app/ponto/motor_calculo_v2.py:2836` `app/docs/PROMPTS.md:3635`
- **DIVERGENCIA 1 — (c), alcance da flag.** O aval diz “indenizacao SO pela flag `intervalo_indenizavel`”. A L-031 original dá esse papel à flag para intervalo **não batido**. O complemento manda indenizar o intervalo **batido a menor** qualquer que seja a flag. A L-032 sustenta o desconto do intervalo cadastrado. O corte que remete ao art. 58 §1 fixa 5 min por marca e 10 no dia, e o complemento exclui a tolerância da indenização por pausa curta. `x_avais.txt:1` `x_leis_vivo.md:79–82` `app/docs/CORTES.md:529`
- **DIVERGENCIA 2 — (b), data civil e defaults.** O aval exige “sem dia julgado = ‘nao sei’”. A cópia devolve `_dia_t or _ent.date()` e converte ausência ou erro na leitura da pausa em zero. Na c10, a sonda ainda registra conversão civil nas consultas, 20 min de HE50 sem causa quando falta o estado de folga e a janela está inativa, e previsto ausente que chega como zero. `x_avais.txt:1` `x_leis_vivo.md:119` `app/ponto/motor_calculo_v2.py:1052–1054` `app/ponto/motor_calculo_v2.py:1485–1506` `x_verif_c10_r.md:15–17` `x_verif_c10_r.md:44`
- **DIVERGENCIA 3 — (a), seleção paralela na c10.** O aval exige “nenhum juiz novo”. O juiz de pontualidade já está registrado, e a L-002 exige a mesma autoridade. A sonda registra **dois alinhamentos** num Comercial com turno julgado, um com o turno e outro sem ele para a volta da pausa. Registra também deltas obtidos por posição quando havia dois turnos e nenhum turno único. `x_avais.txt:1` `x_leis_vivo.md:60` `app/core/juizes.py:225` `x_verif_c10_r.md:14`
- **DIVERGENCIA 4 — escritor de `PeriodoCalculo.c9`.** O aval exige um escritor. A declaração de `PeriodoCalculo` na cópia não contém `c9`. A sonda relata que c9 e c10 têm a mesma classe e deixa o campo e seu escritor na integração [nao verificado]. O aval não identifica a porta canônica que o construtor deveria conferir pela L-007. `x_avais.txt:1` `x_leis_vivo.md:65` `app/ponto/motor_calculo_v2.py:208–266` `x_verif_c10_r.md:19`
- **DIVERGENCIA 5 — referência do contrato à ausência de leitor.** O BACKLOG aponta `chamados/services/validacao.py:610` como declaração de que os campos não chegam ao cálculo. Na cópia, essa linha chama `perg.fechar_por_admin(autor)`. A nota sobre a tolerância da CCT está em `:1240`, e o motor ainda aplica a constante em `:2259`. `x_backlog_linha.txt:1` `app/chamados/services/validacao.py:610` `app/chamados/services/validacao.py:1240` `app/ponto/motor_calculo_v2.py:2259–2263`
- **DIVERGENCIA 6 — contrato de tolerância, dossiê e L-093.** O dossiê exige **8 A e 4 HE50** nas rubricas finais do Partido misto. Para o próprio exemplo, o déficit é `480 − 476 = 4`. A L-093 limita **atraso + saída antecipada** a esse déficit, e a cópia aplica o teto. O dossiê atribui os 8 min ao “corte C”, mas o corte fornecido fixa 5/10 e não registra exceção à L-093. A precedência alegada pelo dossiê fica [nao verificado]. `app/docs/PROMPTS.md:3635` `x_dossie.md:30` `x_dossie.md:37` `x_dossie.md:53` `x_leis_vivo.md:113` `app/docs/CORTES.md:529` `app/ponto/motor_calculo_v2.py:1318–1344`
- **CONFERE — (d), Guarda, célula e DINHEIRO.** DIFF na sombra e opus antes do pouso são condições do aval. A L-114 define a bateria como certificado e o DIFF como impacto. A emenda da L-126 libera o motor ao construtor e mantém o opus final. O aval proíbe tocar `GUARDA_COMPETENCIA` e não autoriza apply ou reescrita do DNA congelado. Na c10, a sonda registra a Guarda e as portas de julgamento protegidas iguais à base. DIFF, opus e integração final [nao verificado]. `x_avais.txt:1` `x_leis_vivo.md:71` `x_leis_vivo.md:149` `x_leis_vivo.md:156` `x_leis_vivo.md:158` `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–39` `x_verif_c10_r.md:50–52`

## CCT-INTERVALO-1012-2215

- **CONFERE — regra interna de cálculo.** O complemento da L-031 registra devido de 30 ou 60 pelo cadastro, suprimido igual a devido menos batido, adicional de 50%, periculosidade habitual na base e valor em reais no Domínio. Também registra pré-anotação pela cl. 36 e remete o SDF à regra própria. A íntegra do PDF, o silêncio da CCT sobre gozo parcial e o texto original do `2207` ficam [nao verificado]. A cláusula de conferência antes de executar coincide com o escopo literal da L-004. `x_avais.txt:2` `x_leis_vivo.md:62` `x_leis_vivo.md:80–81`

## L031-ALINHA-1012-2310

- **CONFERE — fórmula, referência e entregas.** `LEIS.md:80` confere **no vivo**. Ali, devido vem do cadastro e o suprimido é integral, sem tolerância. Na cópia, o piso que pode elevar o devido e o corte que zera até 10 min são os dois comportamentos apontados. O aval reserva a base em reais ao Domínio, manda apenas medir o piso curto e pede DIFF por empresa e opus. A execução dessas entregas [nao verificado]. `x_avais.txt:3` `x_leis_vivo.md:80` `app/ponto/motor_calculo_v2.py:2082–2084` `app/ponto/motor_calculo_v2.py:3080–3092`
- **DIVERGENCIA 7 — proibição sobre intervalo não batido.** O `2310` diz “proibido mexer no intervalo nao batido”. O `0015` chama essa proibição de erro e diz que o intervalo não batido “e o nucleo desta obra”, com a flag aplicando a L-031. O cabeçalho do `0015` substitui inteiro o `2335` e o corpo corrige expressamente esse ponto do `2310`. `x_avais.txt:3` `x_avais.txt:6–7` `x_leis_vivo.md:79`

## RESPOSTAS-1012-2315

- **CONFERE — (1), origem e localização do piso.** `turnos.py ~490–504` contém o relato da cura de 09/09 e o exemplo `S01:00/E01:02`. A execução do piso de 15 min está em `:482` e `:525–529`. O aval manda medir os dias retirados da competência 11. O total de `AUDITA-252` [nao verificado]. A fronteira entre esse piso e a fórmula está no achado 8. `x_avais.txt:4` `app/ponto/turnos.py:478–505` `app/ponto/turnos.py:525–529`
- **CONFERE — (2), SDF sob condição.** O `2310` e o `2315` seguram a mudança naquele momento. O vivo e o `0015` especificam zero para SDF reconhecido por cadastro e deixam o cadastro faltante para a fatia seguinte. A existência de cadastro SDF aplicável na integração [nao verificado]. `x_avais.txt:3–4` `x_avais.txt:7` `x_leis_vivo.md:81`
- **CONFERE — (3), alcance do B3.** O item registra o rearme de B3 ATELA e não lhe atribui regra de tolerância. A substituição integral do `2305` está declarada. O texto anterior, o laudo e os recibos `acc6adcd8` e `a6ed9bbd` ficam [nao verificado]. `x_avais.txt:4`

## COMBOIO-ESCOPO-1112-0015

- **CONFERE — (a)–(c), atribuições.** O complemento sustenta a fórmula de pausa curta e o caso de **60 devidos, 59 batidos, 1 indenizado** no comboio integrado. A L-031 sustenta `True` indenizar o suprimido e `False` pré-assinalar, sem HE de intervalo nem indenização, com a pergunta aberta. A L-031 (SDF) sustenta zero batido ou não, mediante cadastro. O critério de valor em reais permanece no Domínio. `x_avais.txt:7` `x_avais.txt:10` `x_leis_vivo.md:79–82`
- **DIVERGENCIA 8 — (a) e piso, fronteira ambígua.** O aval diz “suprimido = devido - batido, sem tolerancia” e também “S01:00/E01:02 segue 60, nao 58”. O complemento usa “batido” sem explicitar o piso. O código marca o par para geometria e o exclui da duração gozada. Se “batido” for a duração registrada, a fórmula dá **58**. Se for a duração aceita pelo piso, dá **60**. O aval fixa esse exemplo e deixa implícita a definição geral do operando. `x_avais.txt:4` `x_avais.txt:7` `x_leis_vivo.md:80` `app/ponto/turnos.py:501–529`
- **DIVERGENCIA 9 — (d), alcance da trava.** O aval diz “pendencia ou cadastro ausente” e manda a porta barrar o export com a lista. A L-033 diz que entrada e saída batidas com furo **só** de intervalo formam dia pagável, com a pergunta aberta “sem bloquear”. A cópia já distingue a pausa apagada de uma ponta em aberto. O aval deixa implícito se o furo isolado entra na lista bloqueante. `x_avais.txt:7` `x_leis_vivo.md:83` `app/folha/export.py:1258–1262` `app/folha/export.py:1274–1281`
- **DIVERGENCIA 10 — (d), mensal e TXT.** `folha/views.py:182` confere como chamada de recálculo em leitura. A chamada usa `propagar_falha=False`, a captura externa pode pular o colaborador e a montagem recebe apenas os objetos devolvidos. A sonda c10 registra que a lista de `pendencias_apuracao` não alimenta a porta de export. Isso diverge de conservar o colaborador e bloquear com lista. Efeito em produção [nao verificado]. `x_avais.txt:7` `app/folha/views.py:181–188` `app/folha/views.py:234–237` `app/ponto/services/fechamento.py:627–630` `app/ponto/services/fechamento.py:1529–1537` `x_verif_c10_r.md:42–43`
- **DIVERGENCIA 11 — (d), publicação do que já foi decidido.** No caso da sonda com dois períodos na mesma faixa diária, há **30 min de HE50 decididos e 0,5 h gravada**, mas o leitor devolve `extras_50=None` por causa da pendência do outro período. O “nao sei” visível apaga a parcela decidida da mesma rubrica na leitura, que a L-095 manda ler da lavratura. `x_avais.txt:7` `x_avais.txt:8` `x_leis_vivo.md:115` `x_verif_c10_r.md:11`
- **DIVERGENCIA 12 — escritor único de intervalo na c10.** O `0015` atribui as regras de intervalo à INTERVALO. A sonda registra que a c10 de TOLERANCIA acrescenta um teto de HE acionado pela pausa suprimida e injeta a tolerância na identificação da volta da pausa. A mudança de **15 para 0 HE50** no caso de 45 min passa por uma condição nova em relação à base. O resultado integrado de **1 min** no caso 60/59 [nao verificado]. `x_avais.txt:7–8` `x_avais.txt:10` `x_verif_c10_r.md:13` `x_verif_c10_r.md:23` `x_verif_c10_r.md:30–31`
- **CONFERE — fronteira com PAR e sequência de integração.** O aval devolve a matéria de intervalo, inclusive os esperados 600/0/90, à INTERVALO e delimita PAR a dia do par, falta/DSR, pendência no partido e publicação sem veredito. A ordem escrita é verificação individual, integração, DIFF sombra por empresa com lista SDF e opus final. O repasse ao construtor e ao verificador, os itens citados de `verif_c35` e `verif_c44`, o DIFF e o opus [nao verificado]. `x_avais.txt:6` `x_avais.txt:8–10` `x_backlog_linha.txt:1` `x_verif_c10_r.md:52`

**Cortes anexos.** O corte de tolerância aplicável registra **5 min por marca, 10 no dia e `PAREI` com número se o DIFF der diferença maior que zero**. O corte do cartão trata da soma das linhas impressas. O corte de tela trata da medição da ESMERIL-V2 e diz expressamente que o check não é porta de pouso. Cumprimento desses controles nesta volta [nao verificado]. `app/docs/CORTES.md:361` `app/docs/CORTES.md:529` `app/docs/CORTES.md:620`

## 12/12 08:24 · sessao 507b91b18aea · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: regularizar o rito da volta e provar a árvore usada | onde: CLAUDE.md:149

**1. Executor.** Os três selos existem. A bateria usa `timeout --foreground -k 5 300` por selo e devolve `1` no primeiro retorno diferente de zero. A volta intermediária chega à bateria por `--volta`. Com motivo final, `volta_intermediaria.sh` chama a bateria antes da inteira. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`, `bin/volta_intermediaria.sh:40–50`, `bin/suite.sh:270–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:275–279`.

**2. Recibos de tempo.** Os três chegaram ao corte de 300 s na rodada avulsa atribuída a `47b0257ab`, com `rc=124` e zero linhas de falha contadas até o corte. O B3 também terminou verde sem teto em **302 s**. Os **2401 s** de `n_vagas` e os **3602 s** de `censo_antes` constam no RELATO raspado, com os recibos primários **[nao verificado]**. O corte avulso rodou os três diretamente na candidata. A bateria canônica roda sob `bwrap` quando a raiz viva existe. A equivalência entre esses ambientes está **[nao verificado]**. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1–3`, `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1`, `app/docs/RELATO.md:17,2494` (anexo), `recibos_v3.md:7–16`, `bin/suite_impacto_host.sh:36–55`.

**3. Alcance do aval.** O `!` do Ronald cabe na lei. Dispensa o efeito bloqueante apenas dos três nomes, nas voltas intermediária e inteira do comboio, quando saem com `rc=124` e zero `FALHA` até o corte. Exige uma prova integral separada e sem teto dos três no SHA de cada pouso. Vermelho nessa prova barra o pouso. Veda mexer em `bin/suite_impacto_host.sh`, mudar teto de outro selo ou pular falha real. Expira no pouso da SELOS-LENTOS com os três verdes abaixo de 300 s ou em 72 h, o que vier primeiro, com limite registrado em **15/12 às 07:15**. O registro no `CORTES.md` vivo, exigido no mesmo turno, está **[nao verificado]**. `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` (anexo), `CLAUDE.md:31–32,180–183,195–202`, `app/docs/LEIS.md:62,67,101`, `app/docs/CORTES.md:3–7`.

**4. SELOS-LENTOS e brief.** O escopo material cabe no aval. O brief limita a escrita aos três selos, preserva casos, controles e mutantes, exige a mesma falha esperada e veda mexer nos tetos. O brief mais recente reserva os recortes curtos para diagnóstico e corrige a referência da régua de `:128` para `:138`. Os três selos são da JUIZ-FECHADA, que exige Opus construtor e Opus final completo. Há uma falha de forma nas duas versões: `CENSO fechado -- ARQUIVOS:` não casa com o campo `ARQUIVOS:` exigido no pedido ao Opus. O pedido efetivo, o Opus final e a prova dos três verdes abaixo de 300 s estão **[nao verificado]**. A v3 atesta a vaga limpa em `c39b68025`. A igualdade exata com `47b0257ab` mais as duas curas citadas no brief fica **[nao verificado]** sem o diff direto entre os SHAs. `logs/SELOS-LENTOS/brief.md:2–8,18,25` (anexo e recibos), `bin/regua.sh:128–144`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:233–238,284–291`, `bin/disjuntor.py:3890–3891,4078–4099`, `recibos_v3.md:79–80`.

**5. Achado da v2.** A v3 responde **qual selo barrou**. Às **07:30**, `test_baixa_diferida_host.sh` ficou vermelho pela falta de `.esteira` no caminho que o selo lê. Às **07:46**, `test_codex_limite.sh` ficou vermelho ao tentar criar temporários sob `logs/` em uma montagem somente leitura. São falhas reais da execução, com causas ambientais visíveis. O aval não cobre nenhum desses selos, e ambos os lançadores saíram com `motivo=SELOS` antes da suíte. `recibos_v3.md:18–29,33–64`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:7–15`, `bin/suite_impacto_host.sh:36–48`.

A v3 responde **parcialmente sobre a árvore**. Os HEADs coincidem e o status da árvore filtrada lista as três exclusões. Falta o status e o diff da candidata, a comparação entre os dois diretórios de trabalho fora dos três selos e o registro dos insumos visíveis no sandbox de cada rodada. O status fornecido exclui ignorados, entre eles `.esteira/` e `logs/`. A equivalência efetiva fica **[nao verificado]**. `recibos_v3.md:33,66–74`, `.gitignore:53–63`, `bin/suite_impacto_host.sh:36–55`.

**6. Uso até aqui.** O desvio que dá **vermelho** é o rito de retomada: o lançador rodou os três fora da bateria canônica, chamou a bateria restante em outra árvore e previu seguir diretamente para `pre-opus`. A lei exige a volta intermediária canônica, com Ruff, disjuntor e `--volta`, e veda mudar esse rito. O `!` só retira o bloqueio dos três timeouts nas condições escritas. `recibos_v3.md:5–22,33–42`, `CLAUDE.md:146–149`, `bin/volta_intermediaria.sh:23–50`, `.claude/skills/suite-e-pistas/SKILL.md:20–25`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`.

Nos atos documentados, os vermelhos dos demais selos barraram as duas tentativas e o corte avulso preservou os **300 s**. Na coleta, o diff do executor vivo contra a main era zero, `c22a2e0ce` estava fora da ancestralidade da main e o recibo registra **nenhum pouso do comboio**. A falta do mutante `#V:enc_limpa` explica por leitura um vermelho integral de `n_vagas` se a execução chegar à checagem. O RELATO atribui esse achado a `47b0257ab`, cuja execução integral fica **[nao verificado]**. Os recibos não mostram dispensa aplicada a uma falha real nem pouso sem a prova integral. As lacunas não mudam o veredito, que decorre do rito observado. `recibos_v3.md:11–16,20–29,39–64,75–78`, `app/docs/RELATO.md:2501` (anexo), `bin/codex_pergunta.sh:638`, `bin/tests/test_codex_n_vagas.sh:1235–1241,1275–1276`.

## 12/12 08:23 · sessao dedbc8d0076b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 16 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_avais.txt:1

**CONFERE-NOITE-1112-0020 · TOLERANCIA-SEM-LEITOR.** As referências à lei viva apontam para `x_leis_vivo.md`. As referências `app/...` apontam para a cópia indicada no pedido. As constatações sobre a c10 vêm do laudo fornecido, que identifica `4bd0a9327`. O vínculo da cópia disponível com o hash Git `effbd15e44a89011d33a5620407b7ad195525e00` ficou [nao verificado]. `x_backlog_linha.txt:1` `x_verif_c10_r.md:3`

### COMBOIO-PELA-REGRA-1012-2130

- **CONFERE — escopo, substituição e fila.** O aval substitui os itens enumerados dos dois blocos anteriores e libera o motor dentro do escopo de cada obra. A L-004 mantém o escopo literal e a L-126 viva registra a emenda que retirou o motor dos proibidos do construtor. O BACKLOG vivo registra a construção em curso e mantém o pouso da TOLERANCIA depois de PAR+INTERVALO. A antiga referência `:2836` aponta para a guarda na cópia, com a chamada três argumentos em `:2838`. A lista de linhas foi substituída pelo aval 2130. `x_avais.txt:1` `x_leis_vivo.md:62` `x_leis_vivo.md:149` `x_backlog_linha.txt:1` `app/ponto/motor_calculo_v2.py:2836` `app/ponto/motor_calculo_v2.py:2838`
- **DIVERGENCIA 01 — invariante (a), seleção em paralelo.** O aval diz “nenhum juiz novo”. A L-002 manda o leitor consumir a mesma autoridade e a L-020 preserva dia e marcos da célula. O laudo c10 relata dois alinhamentos no Comercial, um deles sem o turno já julgado, e deltas por posição com dois turnos no dia sem seleção única. O laudo registra que os arquivos dos juízes permaneceram iguais à base. A divergência está no caminho de seleção. `x_avais.txt:1` `x_leis_vivo.md:60` `x_leis_vivo.md:71` `x_verif_c10_r.md:14` `x_verif_c10_r.md:50`
- **DIVERGENCIA 02 — invariante (b), data civil.** O aval diz “nenhuma data civil como fallback” e “sem dia julgado = ‘nao sei’”. A L-085 atribui a jornada ao dia de início do turno. A cópia devolve a data civil da entrada quando falta a chave do juiz. O laudo c10 registra que consultas de previsto e intervalo ainda podem receber timestamps e convertê-los em data civil, inclusive no limite restaurado. O uso do instante para delimitar fisicamente a janela é distinto da escolha do dia de apuração. `x_avais.txt:1` `x_leis_vivo.md:119` `app/ponto/motor_calculo_v2.py:1054` `app/ponto/motor_calculo_v2.py:1399` `app/ponto/motor_calculo_v2.py:1485` `x_verif_c10_r.md:44`
- **DIVERGENCIA 03 — invariante (b), ausência convertida em número.** O aval veda default fora do juiz. Na c10, o laudo reproduziu **20 min de HE50 sem causa** com folga ausente e janela inativa, e **0 HE50 sem causa** quando a falta de cadastro chega como previsto zero. Também resta zero no memo de intervalo sem colaborador. A lei distingue ausência de resposta de zero declarado, inclusive na L-103 para o realizado sem turno pareado. O piso 5/10 da régua legal está escrito no contrato da obra. `x_avais.txt:1` `x_verif_c10_r.md:15` `x_verif_c10_r.md:16` `x_verif_c10_r.md:17` `x_leis_vivo.md:113` `x_leis_vivo.md:131` `app/escala/utils.py:2394` `app/docs/PROMPTS.md:3635` `app/core/regua_cct.py:45`
- **DIVERGENCIA 04 — invariante (c), alcance da flag.** “Indenizacao SO pela flag `intervalo_indenizavel`” abrange literalmente toda indenização. A L-031 aplica a flag à pausa **não batida**. O complemento manda indenizar a pausa **batida a menor** qualquer que seja a flag, com adicional de 50% e sem tolerância. A L-032 confirma o desconto do intervalo cadastrado e o reconhecimento da pausa dentro do envelope. O art. 58 §1 aparece no corte como régua de marcação **5/10**. `x_avais.txt:1` `x_leis_vivo.md:79` `x_leis_vivo.md:80` `x_leis_vivo.md:82` `app/docs/CORTES.md:529`
- **DIVERGENCIA 05 — invariante (d), condição do DIFF.** O aval exige DIFF na sombra e opus final antes do pouso. O corte específico exige registrar o comportamento atual, medir a competência 11 e, se “diferenca > 0”, registrar “PAREI com numero”. A sequência do aval não explicita o que acontece quando o DIFF mostra a mudança esperada pelo RED. A L-114 dá à bateria pela regra o papel de certificado e ao DIFF o papel de medir impacto. `x_avais.txt:1` `app/docs/CORTES.md:529` `x_leis_vivo.md:156` `x_dossie.md:10` `x_dossie.md:11`
- **DIVERGENCIA 06 — escritor de `PeriodoCalculo.c9`.** O aval exige “um escritor”. A L-007 exige escritor canônico e tripwire. A classe na cópia não declara um campo `c9`. O laudo informa que `PeriodoCalculo` é idêntico entre c9 e c10, cita `nao_decide` e `variacoes_tolerancia` e deixa o campo e seu escritor na árvore integrada sem confirmação. Fica em aberto qual campo o construtor deve tratar como `c9`. `x_avais.txt:1` `x_leis_vivo.md:65` `app/ponto/motor_calculo_v2.py:208` `app/ponto/motor_calculo_v2.py:261` `x_verif_c10_r.md:19`
- **CONFERE — GUARDA_COMPETENCIA e DINHEIRO.** A proibição de tocar a guarda é compatível com a L-113 × DINHEIRO 2. A guarda na cópia lista 09/2026 e o laudo c10 registra identidade com a base. O `!` do aval delimita a construção no motor. O rito para mover o gravado guardado exige `!`, porta própria, DIFF, reversão e prova. Situação efetiva da competência 11 e execução de ato de dinheiro [nao verificado]. `x_avais.txt:1` `x_leis_vivo.md:158` `app/ponto/services/fechamento.py:39` `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` `x_verif_c10_r.md:50` `x_verif_c10_r.md:52`

### CCT-INTERVALO-1012-2215

- **CONFERE — fórmula e base, pelo texto vivo.** A L-031 complemento registra devido de 30 ou 60 pelo cadastro, suprimido igual a devido menos batido, adicional de 50%, salário mais periculosidade habitual e valor em reais no Domínio. Também registra a pré-anotação. Texto integral do PDF, leitura independente das cláusulas 25, 35 e 36 e ausência de cláusula sobre gozo parcial [nao verificado]. A confirmação documental pedida pelo aval permanece [nao verificado]. `x_avais.txt:2` `x_leis_vivo.md:80` `x_leis_vivo.md:81`
- **DIVERGENCIA 07 — estado da decisão SDF nos avais anteriores.** O 2215 registra “Lido no chat” sobre a cl. 25 e adia mudança no motor. O 2310 diz “espera lei” e o 2315 diz “segurado ate o chat ler a cl. 25”. O texto vivo já contém a **L-031 (SDF)** e o 0015 explicita 0 min mediante cadastro, com a fatia seguinte para o cadastro ausente. A divergência é entre os registros da decisão. Existência do cadastro SDF e lista da competência 11 [nao verificado]. `x_avais.txt:2` `x_avais.txt:3` `x_avais.txt:4` `x_avais.txt:7` `x_leis_vivo.md:81`

### L031-ALINHA-1012-2310

- **CONFERE — complemento e endereço no vivo.** `x_leis_vivo.md:80` diz “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. Na cópia, `app/docs/LEIS.md:80` é a L-032. A cópia confirma os dois comportamentos que o aval descreve como alvo da INTERVALO: `max(cadastro, piso)` e supressão de até 10 min zerada. Medição de impacto por empresa e opus final [nao verificado]. `x_avais.txt:3` `x_leis_vivo.md:80` `app/docs/LEIS.md:80` `app/ponto/motor_calculo_v2.py:2084` `app/ponto/motor_calculo_v2.py:3084` `x_verif_c10_r.md:52`
- **DIVERGENCIA 08 — proibição anterior sobre pausa não batida.** O 2310 diz “proibido mexer no intervalo nao batido”. O 0015 chama essa proibição de “erro do chat” e põe a leitura da flag no núcleo da INTERVALO. A L-031 viva diz que o cadastro decide e ainda anota o adiamento anterior da leitura. O 0015 corrige expressamente a instrução anterior. Na cópia, o motor ainda declara que a flag fica fora. `x_avais.txt:3` `x_avais.txt:7` `x_leis_vivo.md:79` `app/ponto/motor_calculo_v2.py:925`
- **CONFERE — base em reais e piso curto.** A vedação de mudar base em reais/Domínio acompanha a L-031 complemento e é repetida no 0015. O piso permanece com a INTERVALO e a AUDITA-252 recebe só a medição. A ressalva SDF está no achado 07. `x_avais.txt:3` `x_avais.txt:7` `x_avais.txt:9` `x_leis_vivo.md:80`

### RESPOSTAS-1012-2315

- **CONFERE — item 1, AUDITA-252.** A fórmula cita o complemento correto no vivo. `turnos.py:490–504` descreve a cura de 09/09 e o caso `S01:00/E01:02`. O piso executável é de **15 min**, declarado em `:482` e aplicado em `:527–529`. O teste espera **60 min** indenizados nesse caso. Quantos colab-dias da competência 11 o piso exclui [nao verificado]. `x_avais.txt:4` `x_leis_vivo.md:80` `app/ponto/turnos.py:482` `app/ponto/turnos.py:490` `app/ponto/turnos.py:527` `app/ponto/tests/test_bug100_intra_da_autoridade.py:97`
- **DIVERGENCIA 07 — item 2, SDF.** A espera registrada aqui é a mesma divergência documental do 2215 perante a L-031 (SDF) e o 0015. `x_avais.txt:2` `x_avais.txt:4` `x_avais.txt:7` `x_leis_vivo.md:81`
- **CONFERE — item 3, B3 ATELA, quanto ao escopo.** O item nomeia ATELA. A regra de B3 vincula a decisão à obra e à árvore aprovada. O rearme efetivo, o `laudo_pouso`, a árvore `acc6adcd8` e o recibo `a6ed9bbd` [nao verificado]. `x_avais.txt:4` `.claude/skills/paradas-e-avais/SKILL.md:20` `.claude/skills/paradas-e-avais/SKILL.md:26` `bin/disjuntor.py:1008`

### COMBOIO-ESCOPO-1112-0015

- **CONFERE — itens (a) e (b), regra e dono.** Pausa batida a menor pelo devido cadastrado, flag para pausa sem batida e pergunta quando falta a batida na pré-assinalação correspondem à L-031 e ao complemento. Para o caso integrado **60 devidos / 59 batidos**, o complemento dá **1 min indenizado**. O laudo c10 registrou **0** na TOLERANCIA isolada e atribuiu o minuto à integração com INTERVALO. Resultado integrado [nao verificado]. `x_avais.txt:7` `x_avais.txt:9` `x_leis_vivo.md:79` `x_leis_vivo.md:80` `x_verif_c10_r.md:23`
- **DIVERGENCIA 09 — itens (c) e (d), qual cadastro falta.** O item (c) diz “sem cadastro = proxima fatia” para SDF, em acordo com a L-031 (SDF). O item (d) diz que “cadastro ausente” vira “nao sei” e barra o export com lista. O texto deixa em aberto se a falta do cadastro identificador de SDF aciona a trava ou se “cadastro ausente” se refere aos insumos da apuração do dia. `x_avais.txt:7` `x_leis_vivo.md:81`
- **DIVERGENCIA 10 — item (d), alcance da trava.** “Pendencia [...] a porta do export barra com a lista” não delimita a exceção da L-033. Com entrada e saída batidas e só a pausa faltando, a lei manda manter o dia pagável e a pergunta aberta sem bloquear. A cópia tem a isenção explícita para o furo só da pausa. `x_avais.txt:7` `x_leis_vivo.md:83` `app/folha/export.py:1284` `app/folha/export.py:1299`
- **DIVERGENCIA 11 — item (d), publicação perde valor decidido.** O aval pede “nao sei” visível no dia. No caso misto da c10, o laudo registrou **30 min de HE50 decididos** e outra HE50 pendente no mesmo dia, com **0,5 h gravada** e `extras_50=None` no leitor. A L-095 manda o leitor ler a lavratura. O resultado oculta uma contribuição decidida da mesma rubrica. `x_avais.txt:7` `x_avais.txt:8` `x_leis_vivo.md:115` `x_verif_c10_r.md:11`
- **DIVERGENCIA 12 — item (d), mensal e TXT.** `folha/views.py:182` confere como chamada do recálculo em leitura. A garantia “nunca tira o colab” não está nessa chamada. Na cópia, a captura do fechamento segue para o próximo colaborador com o default, e a view monta a partir do conjunto devolvido. Na c10, o laudo confirma esse caminho quando falha a leitura do intervalo e registra que a porta existente de HE pendente não consome `pendencias_apuracao`. Permanência do colaborador e trava com a lista pedida não se sustentam nesse caminho. `x_avais.txt:7` `app/folha/views.py:182` `app/folha/views.py:237` `app/ponto/services/fechamento.py:630` `app/ponto/services/fechamento.py:1529` `app/ponto/services/fechamento.py:1537` `x_verif_c10_r.md:42` `x_verif_c10_r.md:43`
- **DIVERGENCIA 13 — escritor único de intervalo, escopo da c10.** O 0015 dá à INTERVALO as regras da pausa e manda voltar à base na PAR. A TOLERANCIA tem escopo de atraso e HE pela régua do cadastro, com `TOLERANCIA_INTRA_MIN` fora da fatia. Segundo o laudo, a TOLERANCIA c10 acrescenta um teto de HE acionado pela pausa curta. No caso de **45 min batidos**, deixa **15 min de indenização** e muda a HE50 de **15 para 0**. É mudança de regra disparada pela pausa em outra obra do comboio. `x_avais.txt:7` `x_avais.txt:8` `app/docs/PROMPTS.md:3635` `x_verif_c10_r.md:13` `x_verif_c10_r.md:38`
- **CONFERE — PAR, dia do par, falta/DSR e intervalo fora da obra.** A L-085 põe jornada, semana e DSR no dia de início. A L-088 mantém o furo em aberto. O aval manda a PAR devolver os casos de intervalo à obra dona, inclusive os esperados `600/0/90`. Contraexemplo do `verif_c35` item 1, transferência dos casos na árvore PAR e publicação integrada [nao verificado]. `x_avais.txt:8` `x_leis_vivo.md:119` `x_leis_vivo.md:122` `x_verif_c10_r.md:52`
- **DIVERGENCIA 14 — ordem de integração e opus final.** O 0015 põe “merge integrado” antes do DIFF e do opus final. O 2130 exige DIFF e opus antes do pouso. A L-126 viva distingue a construção em cópia do merge/pouso pelo Code, e a L-107 trata o merge de raia e o deploy como um ato. O 0015 admite uma integração em cópia, mas não indica se “merge integrado” nomeia essa integração ou o merge de pouso. A tabela do `verif_c44` item 10 e a entrega do texto aos dois papéis [nao verificado]. `x_avais.txt:1` `x_avais.txt:6` `x_avais.txt:9` `x_leis_vivo.md:135` `x_leis_vivo.md:149` [nao verificado]

### Contrato vivo e referências da obra

- **DIVERGENCIA 15 — RED misto do dossiê × L-093.** O dossiê exige **8 min de atraso e 4 min de HE50** nas rubricas finais do Partido. No mesmo caso explicita **480 previstos − 476 trabalhados = 4 min**. A L-093 limita atraso mais saída antecipada a esse déficit. O dossiê dá a resposta de C para o RED, enquanto o texto vivo conserva o teto. O laudo c10 registra outro resultado para o misto, **4 min de atraso e 0 HE50**. `x_dossie.md:30` `x_dossie.md:37` `x_dossie.md:53` `x_leis_vivo.md:113` `app/ponto/motor_calculo_v2.py:1150` `x_verif_c10_r.md:38`
- **DIVERGENCIA 16 — referência literal do BACKLOG.** O BACKLOG atribui a `chamados/services/validacao.py:610` a declaração de que os dois campos não chegam ao cálculo. Na cópia, essa linha chama `perg.fechar_por_admin(autor)`. A declaração dos dois campos sem efeito está em `core/regua_cct.py:72–75`. Os dois campos existem no cadastro. `x_backlog_linha.txt:1` `app/chamados/services/validacao.py:610` `app/core/regua_cct.py:72` `app/core/regua_cct.py:75` `app/core/models.py:59` `app/core/models.py:61`
- **CONFERE — demais cortes anexados.** O corte do cartão manda somar os minutos inteiros das linhas sem aplicar tolerância ao fechamento do cartão. O CHECK-DE-TELA exige medição para árvore que toca leitor de tela e diz expressamente que o check não segura o pouso. O laudo c10 cita alteração no calendário. Linha do check, `DOSSIE/brief_c1.md`, DIFF de frota da competência 11 por empresa, lista SDF e opus final [nao verificado]. `app/docs/CORTES.md:361` `x_cortes_obra.txt:3` `x_backlog_linha.txt:1` `x_verif_c10_r.md:11` `x_verif_c10_r.md:52`

## 12/12 08:20 · sessao 4c045a4dfb79 · - · - · origem=Ronald (tmux)

- A v3 identifica os dois bloqueios. Às 07:30, `test_baixa_diferida_host.sh` recebeu uma árvore sem `.esteira`. Às 07:46, `test_codex_limite.sh` tentou criar seu temporário em `logs/` na montagem somente leitura. São falhas reais da execução, fora dos três nomes. Os lançadores encerraram com `motivo=SELOS` antes da suite. `recibos_v3.md:15–29,39–64`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:7–13`, `bin/suite_impacto_host.sh:38–48`.
- O HEAD coincide e o status da árvore reduzida lista somente as três exclusões. A equivalência das árvores efetivamente usadas fora desses arquivos fica **[nao verificado]**. Falta o status e o diff da candidata, a comparação dos arquivos rastreados das duas árvores e o registro dos insumos ignorados, especialmente a `.esteira` visível no sandbox. O status fornecido explicitamente exclui ignorados, e a segunda chamada menciona copiar `.esteira` para uma wt sem identificar o destino nessa linha. `recibos_v3.md:33,66–74`, `.gitignore:53–63`, `bin/suite_impacto_host.sh:38–48`.
- O corte avulso usou os mesmos 300 s para os três, com `rc=124` e zero linhas de falha. Os três rodaram diretamente na candidata. O ambiente da bateria canônica inclui bwrap, montagem somente leitura, `/tmp` próprio e isolamento de rede e PID. A equivalência do ambiente das medições fica **[nao verificado]**, assim como o verde integral do `n_vagas` em `47b0257ab`. A falta estática do mutante `#V:enc_limpa` foi registrada às 07:21, depois do recibo do corte das 07:19. A guarda obrigatória torna o par da cópia vermelho se chegar a esse ponto. `recibos_v3.md:5–16`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1–3`, `bin/suite_impacto_host.sh:36–55`, `app/docs/RELATO.md:2501` (anexo), `bin/codex_pergunta.sh:638`, `bin/tests/test_codex_n_vagas.sh:1235–1241,1275–1276`.
- À coleta, o recibo informa nenhum pouso do comboio, `c22a2e0ce` fora da ancestralidade da main e zero linhas no diff do executor vivo contra main. A prova integral ainda não era devida a um pouso ocorrido. O histórico completo de alterações do executor na janela fica **[nao verificado]**. A ausência de equivalência e os dois vermelhos impedem dar a volta como verde. Os dois lançadores demonstram que os vermelhos permaneceram bloqueantes. `recibos_v3.md:16–29,40–64,75–78`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`.
- A linha `PAREI: censo-SELOS-LENTOS` é espera específica de censo quando o wrapper correspondente está vivo. Ela não é lida como parada por `!` ou lei. O anexo também informa colheita do censo e despacho do Opus, de modo que uma efetiva parada irregular da sessão fica **[nao verificado]**. A exigibilidade do AVAL-CONFERIDO para abertura tampouco se estabelece sem provar Fila 1 ativa e a âncora de ativação. `app/docs/RELATO.md:2,2500,2502` (anexo), `bin/hook_stop_fila1.py:867–875,965–972,1763–1768`, `CLAUDE.md:214–216`, `bin/disjuntor.py:3273–3286,3761–3775,3787–3805`.

## 12/12 08:18 · sessao 0a64d00bf8ec · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: PAREI, devolver as duas divergencias do aval ao chat antes da proxima volta | onde: x_avais.txt:3

# TOLERANCIA-SEM-LEITOR — Conferência do 0115

**Dois achados da classe AVAL.** A referência à montagem do TXT e o tratamento do DNA sem chave. Os desvios de implementação da c10 ficam separados da contagem. `x_avais.txt:1–3` · `x_verif_c10_r.md:3`

## 1. Divergências do aval

### D01 — A regra (d) nomeia outra função

O aval escreve literalmente “a porta do export (classificar_export/montar_linhas) NAO muda no comboio”. `x_avais.txt:3`

- `classificar_export` existe e classifica os itens da exportação. `app/folha/export.py:869` · `app/folha/views.py:185–188`
- `montar_linhas` existe, mas produz o **retrato da folha**, uma linha por pessoa. `app/folha/retrato_folha.py:1175–1184`
- A montagem do TXT chama `montar_linhas_export`, declarada como autoridade única das linhas do TXT. `app/folha/export.py:795–800` · `app/folha/views.py:231–237`

**DIVERGÊNCIA DE REFERÊNCIA.** A função nomeada pelo aval e a função que monta o TXT são distintas. A proibição de fazer colaborador desaparecer por exceção ou `continue` continua inteligível e seu cumprimento é trabalho do construtor. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1529–1537`

### D02 — DNA sem chave não recebe resposta das referências citadas

O aval determina que “zero declarado e DNA sem chave seguem L-020 e o corte das 11:15”. `x_avais.txt:3`

- A L-020 estabelece “dia + marcos sao DADO com DNA congelado, irretroativo”. Não especifica o valor do intervalo quando falta a chave do modo. `x_leis_vivo.md:71`
- O corte das 11:15 estabelece “DESCONTA -- TipoEscala.intervalo_duracao_min, inclusive o 60 padrao, e pausa declarada sem janela fixa”. Não menciona DNA sem a chave `intervalo_livre`. `app/docs/PROMPTS.md:3651`
- A cópia distingue duração cadastrada, DNA sem modo e dia declarado sem pausa. Esses estados têm respostas e fontes distintas no juiz e nos testes. `app/ponto/juiz_batida.py:399–419` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:105–130,138–155`

**DIVERGÊNCIA DE SUFICIÊNCIA DA CITAÇÃO.** Para DNA sem chave, as duas referências não determinam se o período recebe o desconto cadastrado, conserva o zero identificado pelo juiz ou fica pendente. Essa distinção alcança o tratamento da ausência nos itens 05 e 11. `x_avais.txt:3,5` · `x_verif_c10_r.md:16–17`

## 2. As nove divergências da conferência 0105

| Nº | Veredito no 0115 | Conferência |
|---|---|---|
| 03 | **RESOLVIDO pelo aval — implementação pendente** | “um alinhamento pelo juiz” confere com a autoridade única da L-002. O segundo alinhamento da c10 é trabalho do construtor. `x_confere_0105_r.md:11` · `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO pelo aval — implementação pendente** | “sem data civil” confere com a L-085, que atribui a jornada ao dia de início. Os conversores restantes pertencem à implementação. `x_confere_0105_r.md:12` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO pelo aval quanto à pendência** | “nao sei so no periodo pendente, o lavrado fica” delimita a propagação. Permanecem os defaults da c10. A insuficiência específica do DNA sem chave está contada uma vez em D02. `x_confere_0105_r.md:13` · `x_avais.txt:3,5` · `x_verif_c10_r.md:15–17` |
| 08 | **RESOLVIDO pelo aval — implementação pendente** | “teto de HE por pausa suprimida volta a base (intervalo e da INTERVALO)” resolve a propriedade da alteração. `x_confere_0105_r.md:16` · `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **RESOLVIDO quanto à obrigação anterior** | O 0115 substitui integralmente o 0105, mantém a porta existente e proíbe sumiço por exceção ou `continue`. A exigência anterior de ligar uma nova lista à porta perdeu seu fundamento nesse texto. A referência errada da nova redação está contada em D01. `x_confere_0105_r.md:17` · `x_avais.txt:1,3` · `x_verif_c10_r.md:43` |
| 11 | **RESOLVIDO pelo aval — implementação pendente** | “o lavrado fica” responde ao caso dos 30 minutos de HE50 decididos na mesma rubrica de outro período pendente. A L-095 manda todo leitor ler a lavratura. `x_confere_0105_r.md:19` · `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO pelo aval** | “L-093 vence o dossie (4 min)”. O teto de pontualidade é `480 − 476 = 4`. A L-093 limita atraso e saída antecipada, sem determinar a HE50 dessa fixture. `x_confere_0105_r.md:20` · `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:28–35` · `app/ponto/motor_calculo_v2.py:1334–1344` |
| 13 | **RESOLVIDO pelo aval — correção documental pendente** | “referencia de linha corrigida pelo construtor” atribui a correção. A linha 610 continua sendo `perg.fechar_por_admin(autor)`. A referência ao lote está em 1240 e a declaração dos dois campos em `regua_cct.py`. `x_confere_0105_r.md:21` · `x_avais.txt:5` · `app/chamados/services/validacao.py:610,1240` · `app/core/regua_cct.py:74–75` |
| 14 | **RESOLVIDO pelo aval quanto à lista** | “cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le” identifica a lista interna `tipo_escala.pausas_do_dia(dia)`, inclusive o override de uma pausa. A soberania da célula permanece pela hierarquia. O retorno agregado atual do leitor é questão de implementação. `x_confere_0105_r.md:29` · `x_avais.txt:1,3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:153–176` · `app/escala/models.py:298–308,1184–1219` |

## 3. Itens anteriormente resolvidos

| Nº | Veredito | Evidência |
|---|---|---|
| 01 | **CONFERE** | A L-031 complemento determina devido pelo cadastro, supressão integral sem tolerância e indenização independentemente da flag. `x_avais.txt:3,5` · `x_leis_vivo.md:80` |
| 02 | **CONFERE** | O estado da L-031 registra literalmente “leitura da flag adiada ate virar cadastro com trilha”. A L-032 determina o desconto cadastrado. A flag existe e nasce `False`. `x_avais.txt:3` · `x_leis_vivo.md:79,82` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` |
| 06 | **CONFERE** | “sem campo novo, C9 do juiz” coincide com os cortes do juiz único. `PeriodoCalculo` não declara `c9` e `_turnos_do_juiz` existe. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658,3667` · `app/ponto/motor_calculo_v2.py:208–262,970–985` |
| 07 | **CONFERE** | O corte 529 escreve “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. O 0115 recupera a parada literal. O `0 → 15` semanal do dossiê não concede dispensa. `x_avais.txt:5` · `x_cortes_obra.txt:529` · `x_dossie.md:8–11` · `x_leis_vivo.md:62` |
| 10 | **CONFERE** | A L-033 mantém pagável o dia com E/S e furo exclusivo de intervalo. A porta existente contém a exceção. O corte do miolo mantém a pergunta por lâmpada apagada e a exceção da pausa deslizante. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/folha/export.py:1274–1299` |

## 4. Cláusulas comuns e limites da obra

| Item | Conferência |
|---|---|
| Hierarquia | **CONFERE.** A precedência escrita resolve o conflito entre o RED de atraso do dossiê e a L-093, assim como a prevalência do corte 529 sobre a expectativa de impacto semanal. `x_avais.txt:1,5` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_dossie.md:9,28–35` |
| Contrato da TOLERANCIA | **CONFERE.** Atraso e HE compartilham os dois campos do Sindicato. Ausência de valor da tolerância recebe 5/10. Tolerância por turno pertence a outra fatia. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635` · `app/core/models.py:59–62` · `app/core/regua_cct.py:45–46` |
| Quatro invariantes do 2130 | A existência de quatro invariantes e a liberação do motor no escopo aparecem no BACKLOG vivo. O conteúdo integral e a correspondência individual dos quatro com o 0115 [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_0105_r.md:25` |
| Dia do par e HE | **CONFERE** nas interfaces da obra. L-085 atribui a jornada ao início, L-115 trata a saída posicional após pausa fechada e L-097 disciplina a classificação da HE e a pendência. `x_avais.txt:4–5` · `x_leis_vivo.md:117,119,155` · `app/ponto/turnos.py:255,621` |
| SDF | **CONFERE.** A L-031 SDF exige cadastro com leitor e gera zero de indenização. O aval restringe o uso do nome à lista de homologação. `x_avais.txt:3` · `x_leis_vivo.md:81` |
| Piso e O316 | **CONFERE** para o caso de 60 devidos. O316 exclui pares de zero ou um minuto. O código usa eco de até 60 segundos e piso de gozo de 900 segundos. O exemplo de 120 segundos tem teste que exige 60 indenizados. `x_avais.txt:3` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:137–138,482,527–529` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81–99` |
| Regra (d) | **DIVERGÊNCIA D01** na função citada. A preservação do colaborador e a manutenção da porta são obrigações distintas. `x_avais.txt:3` · `app/folha/views.py:182–188,231–237` |
| Guarda e flag da FOLHA | A guarda de 09/2026 confere. `--motivo-exportada` existe e a ajuda diz “Sem ela, competencia exportada recusa”. A implementação aceita vazio. A diferença entre exigência e execução pertence ao construtor da FOLHA, fora da contagem desta obra. `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–48,733–739` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| Pronto em cada uma | **CONFERE.** Bateria pela regra como certificado, verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4 como medida de impacto e opus final. A parada específica do corte 529 permanece. `x_avais.txt:5,8` · `x_leis_vivo.md:138,149,156` · `x_cortes_obra.txt:529` |
| Pouso | **CONFERE.** O BACKLOG vivo posiciona TOLERANCIA depois do comboio PAR+INTERVALO. A L-105 separa o pouso do instrumento daquele do produto. `x_backlog_linha.txt:1` · `x_avais.txt:7` · `x_leis_vivo.md:133` | [nao verificado]

## 5. TRABALHO DO CONSTRUTOR — fora da contagem

- **03 — Alinhamento.** Eliminar o segundo julgamento da volta e a seleção por posição sem turno único. `x_verif_c10_r.md:14` · `app/ponto/motor_calculo_v2.py:2370–2372` · `app/escala/utils.py:440–441`
- **04 — Dia do turno.** Retirar os retornos à data civil nas consultas e no mensal. `x_verif_c10_r.md:44` · `app/ponto/motor_calculo_v2.py:1054,1485,2663`
- **05 — Folga.** Tratar os 20 minutos de HE50 sem causa registrados fora da janela ativa. `x_verif_c10_r.md:15`
- **05 — Previsto.** Distinguir cadastro incompleto, ausência de resposta e zero efetivamente declarado. `x_verif_c10_r.md:16` · `app/escala/utils.py:2417–2432` · `x_leis_vivo.md:113,131`
- **05 — Intervalo.** Eliminar o zero produzido pela ausência de colaborador ou pela falha de leitura, observado o impedimento D02. `x_verif_c10_r.md:17` · `app/ponto/motor_calculo_v2.py:1490–1506`
- **08 — Escopo.** Devolver à base o teto de HE introduzido pela pausa suprimida. `x_verif_c10_r.md:13` · `app/ponto/motor_calculo_v2.py:3151–3156`
- **09 — Mensal/TXT.** Impedir que a exceção propagada pela obra termine no `continue` que omite o colaborador. `x_verif_c10_r.md:43` · `app/ponto/services/fechamento.py:630,1529–1537`
- **11 — Leitura.** Preservar os 30 minutos de HE50 lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11` · `x_leis_vivo.md:115`
- **12 — RED misto.** Adequar a expectativa de atraso ao teto de quatro minutos e conferir separadamente a HE50 que a c10 alterou de quatro para zero. `x_avais.txt:5` · `x_verif_c10_r.md:38` · `x_leis_vivo.md:113`
- **13 — Referência documental.** Corrigir a indicação de `validacao.py:610` no diagnóstico. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610,1240` · `app/core/regua_cct.py:74–75`
- **14 — INTERVALO.** Consumir individualmente as pausas do dia, considerando a diferença existente entre a lista lida e o retorno agregado do leitor. `app/ponto/juiz_batida.py:159–176,367` · `app/escala/models.py:298–308`
- **Integração INTERVALO.** A cópia ainda usa `max(cadastro, piso)` e tolerância indenizatória de dez minutos. `app/ponto/motor_calculo_v2.py:2084,3084–3085,3289–3290` · `x_leis_vivo.md:80`

## 6. Limites da conferência

A c10 é identificada como `4bd0a9327` pelo BACKLOG e pelo laudo anexado. Seus resultados foram considerados evidência daquela revisão. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

Identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00`, brief integral, texto integral do 2130, caso c44, composição final do comboio, bateria integrada, DIFF sombra por empresa, população efetiva do TXT e opus final [nao verificado].

**Veredito: PAREI somente pelas duas divergências do texto do 0115.** Os demais desvios relacionados acima permanecem na classe trabalho do construtor. `x_avais.txt:2–3`

## 12/12 08:17 · sessao 03b94cf4782d · - · - · origem=Ronald (tmux)

O `!` cabe na lei como dispensa temporária e literal dos três selos nomeados, somente para `rc=124` e zero `FALHA` até o corte. A prova integral separada, sem teto, uma vez por SHA de pouso continua obrigatória e qualquer vermelho nela barra o pouso. A dispensa termina quando pousar a SELOS-LENTOS com os três verdes abaixo de 300 s ou em 72 horas, com limite registrado em 15/12 às 07:15. `CLAUDE.md:31–32,180–183,195–202`, `app/docs/LEIS.md:62,67,101`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` (anexo).

A aplicação diverge do rito canônico. O lançador executa os três diretamente, os demais em outra árvore e prevê a suíte `pre-opus` diretamente na candidata. A volta intermediária exige `bin/volta_intermediaria.sh` com Ruff, disjuntor e `--volta`, e a bateria normal usa a candidata montada com `bwrap`. O literal dispensa apenas o efeito bloqueante dos três timeouts. As duas tentativas saíram antes da suíte ao receber vermelho dos demais selos. Os recibos não mostram um pouso nem alteração do teto. `CLAUDE.md:146–149`, `bin/volta_intermediaria.sh:23–50`, `bin/suite_impacto_host.sh:13–16,36–55`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/lanca.sh:3–18`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_b/r.rc:1`, `recibos_v3.md` [nao verificado quanto a eventos posteriores].

Os bloqueios foram `test_baixa_diferida_host.sh` pela falta de `.esteira` na primeira tentativa e `test_codex_limite.sh` por escrita em sistema somente leitura na segunda. O aval não os dispensa. Os HEADs idênticos e o status apenas da árvore filtrada mostram as três deleções observadas, mas não provam igualdade das árvores de trabalho e do estado consumido pelos selos. `.esteira` e `logs` são ignorados e o primeiro selo exige `.esteira`. Falta status/diff dos dois lados e recibo dos insumos efetivamente montados em cada rodada. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/selos.log:1–2`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_b/selos.log:1–25`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:6–15`, `.gitignore:53–54,63`.

`CORTES.md` exige registro no mesmo turno. O ID está ausente da cópia de `CORTES.md` e seu JSON fonte. O registro no CORTES vivo permanece [nao verificado], pois o recorte fornecido não o inclui. A lacuna sozinha não sustenta vermelho. `app/docs/CORTES.md:3–7`.

## 12/12 08:14 · sessao 11fd5227df62 · SELOS-GRAVAM-NA-RAIZ · construtor · origem=Code

RESUMO: achado | proximo: sessão executar os cinco selos na montagem e conferir o RED | onde: bin/tests/test_furo_encadeado_ao_cartorio.sh:23

A cura ficou nos cinco selos autorizados. Cada fixture nasce em `mktemp -d` sob `${TMPDIR:-/tmp}`, tem limpeza por `trap` e identifica falha de alocação. Conferi `bash -n` nos cinco arquivos, `git diff --check` e a presença de exatamente uma ocorrência de cada âncora do encadeado. A execução dos casos, os REDs e a limpeza efetiva na montagem ficam [nao verificado]. `bin/tests/test_furo_encadeado_ao_cartorio.sh:23` `bin/tests/test_rc_sem_colher_trava_vencida.sh:6` `bin/tests/test_selo_nao_nasce_vazio.sh:54` `bin/tests/test_suite_pista_c16.sh:5` `bin/tests/test_suite_pouso_na_pista.sh:5` `bin/encadeado.sh:37,78`

**Encadeado ao cartório.** A cópia de `encadeado.sh` recebe a raiz e o lock da fixture após conferir as duas âncoras. O dublê de `cron_run.sh` registra a chamada efetiva, com os argumentos. A ordem e o teto exercitam a mesma cópia. Antes e depois, os quatro casos são o carimbo do envelope, o furo declarado sem minuto próprio, a ordem com três carimbos e chegada tardia do terceiro, e a ausência de carimbos com rc `2` e `ALARME`. O código da base passava `CRON_RUN_FAKE` e emitia `furo-rodou` após qualquer retorno. O auxiliar efetivamente chama `cron_run.sh` e usa o lock derivado de `_echo_teste`. `bin/tests/test_furo_encadeado_ao_cartorio.sh:23,34,44,50,56,71,93` `6d4b3f3:bin/tests/test_furo_encadeado_ao_cartorio.sh:18,55` `bin/encadeado.sh:78,101`

**Trava vencida.** Mudou a alocação. Antes e depois, os 24 casos são `inventario`, `so-c15`, `pousada`, `pousada-sem-pasta`, `pouso-com-volta-passada`, `pouso-composto`, `aberta-sem-volta`, `nada`, `prosa-sem-id`, `prosa-com-id`, `id-parcial`, `job-vivo`, `ja-listada`, `lease-viva`, `encerrada`, `autocitacao`, `autocitacao-pouso`, `c15-antes-de-c15b`, `c15b-depois-de-c15`, `c15b-antes-de-c16`, `c16-depois-de-c15b`, `c9-antes-de-c10`, `outra-serie` e `volta-em-arquivo`. Permanecem `--sem-mutantes` e os três mutantes `ramo-c-desligado`, `ordem-invertida` e `pouso-aceita-autocitacao`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:6,117,152,174`

**Selo vazio.** Antes e depois, os três casos são módulo rastreado de zero bytes, módulo rastreado sem `def test` e reconhecimento do arquivo vazio plantado. As duas varreduras continuam na candidata, conforme a linha específica do anexo. O plantio usa um repositório descartável com metadados em `$T/repositorio`, o mesmo caminho relativo, `git add -N` e o mesmo filtro de `git ls-files`. `bin/tests/test_selo_nao_nasce_vazio.sh:24,37,48,54,59,68`

**Pista C16.** Mudou a alocação. Antes e depois, os 15 casos são `recusa_nua`, `recusa_com_cabecalho`, `historico_cabecalho`, `historico_inicio`, `historico_fim`, `historico_sem_amostra`, `meio_segundo`, `parcial`, `parcial_com_oom`, `oom_duplo`, `oom_sumiu`, `vermelho_oom_ausente`, `vermelho_oom_duplo`, `vermelho_oom_um` e `vermelho_chromium`. Permanecem os modos históricos `--red-c14` e `--red-base`, com os mesmos mutantes e motivos esperados. `bin/tests/test_suite_pista_c16.sh:5,254,262,265,272,301,317`

**Pouso na pista.** Mudou a alocação. Os modos `--red-base`, os mutantes e os motivos esperados permanecem. Antes e depois, os 53 casos são `caso_rota`, `caso_recibo_parcial`, `caso_imagem_com_tab`, `caso_recibo_antes_da_queda`, `caso_recibo_sem_sucesso`, `caso_recibo_mais_novo`, `c_255_com_saida_contraditoria`, `caso_perde_oom`, `caso_releitura_rc71`, `caso_releitura_sha`, `caso_releitura_identica`, `caso_releitura_identica_2x`, `caso_releitura_retorna`, `caso_releitura_duplicada`, `caso_releitura_cr`, `caso_releitura_vt`, `caso_releitura_ff`, `caso_cabecalho_cr`, `caso_cabecalho_vt`, `caso_cabecalho_ff`, `caso_cabecalho_legado`, `caso_oom_contraditorio`, `caso_parcial_255`, `caso_legado_cabecalho`, `caso_legado_oom`, `caso_legado_imagem_de_outro`, `caso_legado_rc_contraditorio`, `caso_estimativa_brancos`, `caso_estimativa_duplicada`, `caso_estimativa_inicio_repetido`, `caso_estimativa_fim_repetido`, `caso_certificacao`, `caso_fora`, `caso_vermelho`, `caso_raiz_limpa`, `caso_sha_log`, `caso_sha_vm`, `caso_infra`, `caso_limites`, `caso_recibo_misto`, `caso_imagem_de_outro`, `caso_verde_outro_job`, `caso_vermelho_outro_job`, `caso_ignorado_no_log`, `caso_ignorado_na_trava`, `caso_recorte_por_metodo`, `caso_edicao_ao_montar`, `caso_esparsa`, `caso_ignorado_fora_pouso`, `caso_sem_ok_verde`, `caso_sem_ok_vermelho`, `caso_oom_no_cabecalho` e `caso_outra_raiz`. `bin/tests/test_suite_pouso_na_pista.sh:5,879,890,900,1015,1034`

**RED a conferir.** Nos cinco selos, o mutante que restaura a escrita na candidata deve falhar na montagem. São `logs/` no encadeado, o arquivo plantado e o índice da candidata no selo vazio, e o `mktemp` sob `bin/` nos três restantes. Para a ordem do encadeado, o mutante que retorna `0` depois da espera sem chamar `cron_run.sh` deve produzir apenas `cartorio-terminou` e falhar pela asserção de ordem. Esses resultados ficaram [nao verificado]. `bin/tests/test_furo_encadeado_ao_cartorio.sh:23,84,87` `bin/encadeado.sh:99,104` `bin/tests/test_selo_nao_nasce_vazio.sh:54,68` `bin/tests/test_rc_sem_colher_trava_vencida.sh:6` `bin/tests/test_suite_pista_c16.sh:5` `bin/tests/test_suite_pouso_na_pista.sh:5`

## 12/12 08:13 · sessao 36922b8b0e22 · SELOS-GRAVAM-NA-RAIZ · construtor · origem=Code

RESUMO: achado 3 | proximo: sessao provar os seis selos na montagem | onde: bin/tests/test_esmeril_celula_censo.sh:38

Os seis selos agora criam uma pasta privada com `mktemp -d` sob `${TMPDIR:-/tmp}` e a limpam por `trap`. A leitura limpa e as leituras com plantio usam a mesma cópia. Falhas de preparo saem com `VERMELHO` e o nome da etapa. A cópia exclui `.git`, `logs/`, `media` e `staticfiles`. [Preparo dos censos que copiam árvores](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:22) · [Preparo de famílias](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:12)

| Selo | O que mudou | Casos antes e depois |
|---|---|---|
| Batida | Cópia de `app/`, do censo e do auxiliar. Os dois plantios ficam em `app/ponto/services/` da fixture. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:16) | Base de escrita, leitura crua e órfãos. Plantios de escritor por construtor e de órfão via módulo extra. [Base](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:32) · [Plantios](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:68) |
| Célula | Cópia de `app/`, `bin/` e `scripts/`. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:22) | Base de sítios sem chamador e plantio de um órfão via módulo extra. [Base](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:34) · [Plantio](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:52) |
| Chamado | Cópia de `app/`, do censo e do auxiliar. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:21) | Bases de escritores fora da porta e órfãos sem dono. O plantio exige um órfão e dois escritores novos, por atributo e por ORM. [Bases](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:33) · [Plantio](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:65) |
| Famílias | Cópia do contador, dos censos e de `contratos_estruturais.py`. A checagem lê o `placar_code.sh` original. [Preparo e placar](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:12) | Formato `N/M`, chamada do contador pelo placar, recusa de família inválida e aumento do numerador pela primeira família válida faltante, quando houver. [Casos](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:22) |
| Turno | Cópia de `app/`, `bin/` e `scripts/`. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:29) | Bases de sítios sem chamador, juízes declarados sem chamador externo e literais de teto. Plantios de órfão via módulo extra e de `30 * 3600`. [Bases](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:42) · [Plantios](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:85) |
| Vínculo | Cópia de `app/`, do censo e do auxiliar. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_vinculo_censo.sh:17) | Comparação com a base e, quando há igualdade, plantio de leitor que escolhe o vínculo por ordem de `data_inicio`. [Casos](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_vinculo_censo.sh:27) |

**Divergências medidas na cópia.** Célula tem **7 contra 6** sítios sem chamador. Chamado tem **2 contra 0** escritores fora da porta e também **2 contra 0** sítios sem chamador e sem dono, contagem ausente do resumo do anexo. Turno tem **5 contra 3** sítios sem chamador e **12 contra 13** literais de teto, redução que aciona `OK e ENCOLHEU`. [Base de célula](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_celula_censo_de_hoje.txt:5) · [Base de escritores de chamado](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_chamado_censo_de_hoje.txt:2) · [Base de órfãos de chamado](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_chamado_censo_de_hoje.txt:29) · [Base de órfãos de turno](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_turno_censo_de_hoje.txt:5) · [Base de tetos](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_turno_censo_de_hoje.txt:30) · [Veredito de encolhimento](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:79)

Na batida, o primeiro plantio contém uma leitura crua, como diz o comentário. A asserção dessa rodada mede apenas o escritor por construtor. Preservei essa asserção. [Plantio e comparação](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:78)

**RED-CERTO.** O RED esperado na base é a recusa da escrita do plantio na raiz somente leitura. O mutante de cada selo troca `$T` por `$RAIZ` apenas no destino do plantio, conservando o caminho relativo e o censo na fixture. O resultado esperado é `rc=1` com o diagnóstico do preparo daquele plantio. Para célula, chamado e turno, a mensagem distingue a regressão de caminho do vermelho já produzido pela comparação limpa. [Batida](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:70) · [Célula](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:55) · [Chamado](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:66) · [Famílias](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:20) · [Turno](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:36) · [Vínculo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_vinculo_censo.sh:46)

`bash -n` e `git diff --check` passaram. A comparação com a base confirmou os mesmos plantios, predicados e mensagens de veredito nos seis arquivos listados. Para cada selo, a execução na montagem, a limpeza efetiva por `trap` e o RED com o mutante ficam com a sessão **[nao verificado]**.

## 12/12 08:11 · sessao f62b87881ab7 · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: identificar o selo que barrou a volta e conferir a prova integral no SHA do pouso | onde: logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1

**1. Executor — confere.** Os três selos existem na cópia. `selos_host()` percorre `test_*.sh`, aplica `timeout --foreground -k 5 300` a cada selo e devolve `1` no primeiro retorno diferente de zero. O `124` do selo aparece nos recibos individuais. A volta intermediária chega à bateria por `suite.sh --volta` e `suite_impacto.py`; a volta com motivo final chama a bateria diretamente. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`, `bin/volta_intermediaria.sh:40–50`, `bin/suite.sh:270–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:275–279`.

**2. Medidas de 12/12 — os três atingiram o teto na rodada anexada.** `recibos.md` atribui a rodada a `47b0257abc443e3f72142c0280c70472aae87fa8`. O lançador usou os mesmos 300 s e contou as linhas de falha emitidas até o corte. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/lanca.sh:3–11`.

| Selo | Recibo |
|---|---|
| `test_codex_n_vagas.sh` | `rc=124`, `falhas=0`, 07:19:13. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1` |
| `test_censo_antes_da_vaga.sh` | `rc=124`, `falhas=0`, 07:24:13. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:2` |
| `test_b3_solta_sozinho.sh` | `rc=124`, `falhas=0`, 07:29:14. A rodada separada de 03:58 terminou verde sem teto em 302 s. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:3`, `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1` |

Os 2401 s de `n_vagas`, os 3602 s de `censo_antes` e a atribuição do vermelho das 03:51 exclusivamente ao B3 vêm do RELATO **do anexo**. Os recibos correspondentes a essas três afirmações ficam **[nao verificado]**. `app/docs/RELATO.md:17`, `app/docs/RELATO.md:2494–2497`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5/r.rc:1`.

**3. Lei e aplicação — o `!` cabe no escopo literal, mas a volta ficou vermelha.** A PARADA 2 e a L-009 exigem `!` para o atalho. A LEI-AKITA 9 e a L-004 limitam a autorização à condição escrita. Aqui ela vale só para os três nomes nas voltas intermediária e inteira do comboio, com `rc=124` e zero `FALHA` até o corte. Exige prova integral, separada e sem teto, uma vez no SHA de cada pouso. Vermelho nessa prova barra o pouso. É proibido alterar `bin/suite_impacto_host.sh`, mudar o teto de outro selo ou pular falha real. Expira no pouso que deixar os três verdes abaixo de 300 s ou em 72 h, o que vier primeiro. O BACKLOG do anexo registra **15/12 às 07:15**. `CLAUDE.md:31–32`, `CLAUDE.md:180–183`, `CLAUDE.md:195–202`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:67`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` (anexo).

A regra geral de volta e pouso continua exigindo a volta canônica e a suite verde da árvore que pousa. A L-074 mantém o veredito no `rc` do processo; a contagem por `grep` no anexo é evidência do que foi emitido até o corte. `CORTES.md` prevê o registro do aval no mesmo turno. A entrada desse aval no `CORTES.md` vivo está **[nao verificado]**. `CLAUDE.md:146–149`, `CLAUDE.md:162–165`, `app/docs/LEIS.md:101`, `app/docs/LEIS.md:131`, `app/docs/CORTES.md:5–7`, `.claude/skills/suite-e-pistas/SKILL.md:20–25`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`.

**Vermelho comprovado:** após os três cortes, o lançador chamou a bateria restante em `wt-volta-sem3-0715`, recebeu `rc=1 motivo=SELOS` às 07:30:34 e saiu antes da suite `pre-opus`. A equivalência dessa segunda árvore à candidata fora dos três selos, o selo que falhou e a prova integral dos três no SHA de algum pouso estão **[nao verificado]**. Na cópia, o selo do alarme ainda chama `crontab -l` diretamente, sem ler `SELOS_HOST_CRONTAB`, portanto o `export` do lançador sozinho não comprova a correção do alarme. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/lanca.sh:4–18`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1`, `bin/tests/test_alarme_vigia_a_sessao.sh:30–35`.

**4. SELOS-LENTOS — o brief corrigido cabe no aval.** Restringe a escrita aos três selos, veda mudar qualquer teto, pular, amostrar ou fundir casos e exige a mesma lista de casos, controles e mutantes, com a mesma falha esperada. Os três selos nomeiam arquivos da JUIZ-FECHADA, o que confirma o despacho de construção para Opus. `logs/SELOS-LENTOS/brief.md:2–8` (recibos), `CLAUDE.md:284–291`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_codex_n_vagas.sh:27`, `bin/tests/test_censo_antes_da_vaga.sh:25`, `bin/tests/test_b3_solta_sozinho.sh:23`.

- **`n_vagas`:** `_roda` grava o retorno em `RC`, `_prende` grava `rc_<obra>` e `_solta_todas` busca `cap_*`. Isso explica a espera de até 300 pausas de 0,1 s pela marca errada. A guarda `#V:enc_limpa` existe e a tabela da cópia carece desse mutante. O diff anexado de `c39b68025` acrescenta caso e mutante e troca a amostra pontual de M5 pela transição preso → solto. O verde integral de `c39b68025` está **[nao verificado]**. `bin/tests/test_codex_n_vagas.sh:233–253`, `bin/tests/test_codex_n_vagas.sh:1235–1241`, `bin/codex_pergunta.sh:638`, `recibos.md` (`git show c39b68025`).
- **B3 e censo:** `_arv()` recria repositório e árvores no B3. O censo roda famílias em série e declara 168 mutantes, com arquivos temporários e escritor compartilhados na versão atual. Os ganhos de reutilizar o esqueleto ou isolar lotes estão **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:37–62`, `bin/tests/test_censo_antes_da_vaga.sh:1630–1670`, `bin/tests/test_censo_antes_da_vaga.sh:1980–1986`.
- **MAQUINA e referências:** `SO_CASOS` existe nos dois endereços citados na cópia e roda sem mutantes. B3 não tem esse seletor. Seu argumento de caminho roda a lista de casos e sai antes dos mutantes. `bin/regua.sh:138` é o laço dos selos; `:128` trata do pre-push. Os demais endereços do censo do brief batem na cópia. O diff final e os três verdes abaixo de 300 s estão **[nao verificado]**. `logs/SELOS-LENTOS/brief.md:8–22` (recibos), `bin/tests/test_codex_n_vagas.sh:1138–1142`, `bin/tests/test_censo_antes_da_vaga.sh:1624–1629`, `bin/tests/test_b3_solta_sozinho.sh:1637–1647`, `bin/regua.sh:128–144`, `bin/disjuntor.py:171,3343,3755`, `bin/hook_stop_fila1.py:612`, `bin/tests/test_codex_pergunta.sh:155`.

**5. `c22a2e0ce` — registro para decisão.** O `git show` anexado data o commit às 01:06:34 e mostra a leitura do crontab no host e sua montagem no sandbox, com os 300 s preservados. O blob da cópia coincide com o lado anterior do diff. Enquanto o aval vigorar, pousar esse diff sob o `TETO-HOST-1212-0715` contraria o literal **“Proibido: mudar bin/suite_impacto_host.sh”**. A data anterior do commit e a preservação do teto não dão autorização para esse pouso. A ancestralidade e o estado atual no Git vivo estão **[nao verificado]**. `recibos.md` (`git show c22a2e0ce`), `bin/suite_impacto_host.sh:13`, `bin/suite_impacto_host.sh:36–58`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/LEIS.md:62`.

Conferência somente leitura. Os registros de 12/12 citados vieram do recorte fornecido. A cópia não tem metadados Git para autenticar o HEAD `50a0afb5…` informado em `anexo.md:1` **[nao verificado]**.

## 12/12 08:09 · sessao 0ab7e7eedda8 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver as duas ambiguidades ao chat antes da proxima volta | onde: x_avais.txt:4

**Conferência do texto do aval**

1. **DIVERGÊNCIA — item 04, data civil.** O aval diz apenas “sem data civil”, sem dizer o que fazer quando falta o mapa do dia. Isso deixa uma decisão para o construtor e não explicita o “sem mapa = ‘não sei’” apontado na conferência anterior. A L-085 atribui a jornada ao dia de início do turno; o trecho fornecido não estabelece essa resposta para o caso sem mapa. `x_avais.txt:4` · `x_confere_0105_r.md:18` · `x_leis_vivo.md:119`

2. **DIVERGÊNCIA — leitor do devido por pausa.** O aval manda usar a lista que `intervalo_cadastrado` já lê, mas não define como obter o devido de cada pausa quando há várias pausas ou um override do dia com uma única pausa. A conferência anterior aponta que o leitor pode devolver um total e que `periodos_do_dia` o chama sem informar o dia no ramo geral. Isso deixa ambíguo qual valor aplicar por pausa. `x_avais.txt:2` · `x_confere_0105_r.md:55` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80`

**Demais itens da classe AVAL e divergências anteriores**

- **Hierarquia e itens comuns:** a hierarquia declarada é LEIS vivo > corte > dossiê/BACKLOG/brief. A sequência “bateria pela regra → verificador sem bloqueio → DIFF sombra da comp. 11 por empresa (2, 3, 4) → opus final” está explícita. Os itens comuns não acrescentam divergência textual nesta conferência. `x_avais.txt:1` · `x_avais.txt:6–7` · `x_leis_vivo.md:133` · `x_leis_vivo.md:135` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156`

- **Resolvidos pelo aval:** 01 pela L-031 complemento; 02 pela flag adiada e L-032; 03 pela instrução de um alinhamento pelo juiz; 05 e 11 pela regra de “não sei” no período pendente e preservação do lavrado; 06 sem campo novo, C9 do juiz; 07 pelo corte 529 literal; 08 com teto de HE devolvido à base e pausa atribuída à INTERVALO; 09 com a porta do export preservada e proibição de sumir colaborador por exceção ou `continue`; 10 pela exceção de furo só de intervalo; 12 pela prevalência da L-093, com 4 minutos; 13 pela indicação de que a referência de linha será corrigida pelo construtor. `x_avais.txt:2–4` · `x_confere_0105_r.md:8–53` · `x_confere_0105_r.md:55–65` · `x_leis_vivo.md:80` · `x_leis_vivo.md:83` · `x_leis_vivo.md:113` · `x_leis_vivo.md:115`

- **Segue aberto da conferência anterior:** 04 permanece ambíguo quanto ao caso sem mapa; o achado 14 permanece ambíguo quanto ao devido individual por pausa. `x_avais.txt:2` · `x_avais.txt:4` · `x_confere_0105_r.md:18` · `x_confere_0105_r.md:55`

**Trabalho do construtor — código ainda fora da regra do aval**

- Aplicar o alinhamento único pelo juiz nas portas ainda apontadas. `x_confere_0105_r.md:16` · `x_verif_c10_r.md:14`
- Implementar o tratamento de data do turno sem mapa, conforme o texto do aval vier a esclarecer. `x_confere_0105_r.md:20` · `x_verif_c10_r.md:44`
- Separar ausência de dado de zero declarado nos caminhos de cálculo descritos. `x_confere_0105_r.md:22` · `x_verif_c10_r.md:15–16`
- Remover o efeito da pausa sobre o teto de HE na obra TOLERÂNCIA. `x_confere_0105_r.md:30` · `x_verif_c10_r.md:13`
- Ligar a garantia de pendências à porta de exportação e assegurar que exceções não omitam colaborador. `x_confere_0105_r.md:32` · `x_verif_c10_r.md:43`
- Preservar a contribuição decidida na leitura quando outro período da mesma rubrica está pendente. `x_confere_0105_r.md:36` · `x_verif_c10_r.md:11`
- Corrigir a referência de linha do diagnóstico no BACKLOG. `x_confere_0105_r.md:40` · `x_backlog_linha.txt:1`
- Definir e implementar a leitura do devido de cada pausa, inclusive com override de uma pausa. `x_confere_0105_r.md:55` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:367` · `app/ponto/juiz_batida.py:409`

A execução da composição final, do DIFF sombra e do opus final permanece **[não verificado]**. `x_avais.txt:6–7`

## 12/12 08:08 · sessao 5b016482f380 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: devolver a referencia da porta ao chat antes da proxima volta | onde: x_avais.txt:3

**Divergência da classe AVAL — referência à montagem do export.** A regra (d) chama a porta de `classificar_export/montar_linhas`. Na porta de TXT da cópia, a classificação é `classificar_export`, mas a montagem chamada pela view é `montar_linhas_export`; existe outra função `montar_linhas` em `retrato_folha.py`. O nome citado deixa incerto qual função o construtor deve considerar protegida pela ordem de não mudar a porta. `x_avais.txt:3` · `app/folha/views.py:185` · `app/folha/views.py:231` · `app/folha/export.py:795` · `app/folha/export.py:869` · `app/folha/retrato_folha.py:1175`

**Limite da conferência:** o BACKLOG registra quatro invariantes do 2130, mas seu texto integral não está no dado fornecido; a correspondência integral dos quatro com o novo aval fica **[nao verificado]**. A identidade Git da cópia também fica **[nao verificado]**: `git rev-parse HEAD` não encontrou repositório no diretório informado. `x_backlog_linha.txt:1`

### Conferência dos achados anteriores

A tabela distingue a resposta **no texto do novo aval** da implementação ainda devida. As referências ao aval abaixo são do texto integral fornecido nesta solicitação. `x_avais.txt:1`

| Item anterior | Veredito sobre o aval | Fundamento |
|---|---|---|
| 01 | **RESOLVIDO** | Repete devido cadastrado, `devido − batido`, sem tolerância para a pausa batida a menor, como na L-031 complemento. `x_avais.txt:3` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO** | Mantém adiada a leitura da flag e determina o desconto cadastrado, com zero indenizado no não batido. O adiamento consta do estado da L-031; a L-032 manda descontar o cadastrado. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` |
| 03 | **RESOLVIDO no aval; trabalho do construtor** | O texto determina um alinhamento pelo juiz. Os dois alinhamentos registrados na c10 são desvio de implementação, não contradição do novo texto. `x_avais.txt:5` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO no aval; trabalho do construtor** | O texto determina “sem data civil”; a L-085 atribui a jornada ao dia de início. Os conversores remanescentes são trabalho de implementação. `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO no aval; trabalho do construtor** | O texto restringe o “não sei” ao período pendente e preserva o lavrado. A distinção entre ausência de resposta e zero declarado ainda precisa chegar às portas apontadas pela c10. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_leis_vivo.md:131` · `x_verif_c10_r.md:15` |
| 06 | **RESOLVIDO** | “Sem campo novo, C9 do juiz” mantém a decisão anterior sem exigir `PeriodoCalculo.c9`. A integração efetiva de C9 fica **[nao verificado]**. `x_avais.txt:5` · `x_confere_0105_r.md:13` |
| 07 | **RESOLVIDO** | O novo texto abandona a ressalva anterior e determina literalmente `diferença > 0 no DIFF = PAREI com número`, como o corte 529; a explicação pelo chat não elimina a parada. `x_avais.txt:5` · `x_cortes_obra.txt:529` |
| 08 | **RESOLVIDO no aval; trabalho do construtor** | O teto de HE acionado pela pausa suprimida volta à base; o intervalo pertence à obra INTERVALO. A c10 ainda registra o teto novo. `x_avais.txt:5` · `x_verif_c10_r.md:13` |
| 09 | **RESOLVIDO quanto à regra contra sumiço; trabalho do construtor**, com a divergência de referência da porta contada acima | O aval proíbe criar colaborador sumido por exceção ou `continue`; a c10 registra esse risco no recálculo. A identificação textual da função de montagem permanece o achado desta conferência. `x_avais.txt:3` · `x_verif_c10_r.md:43` · `app/ponto/services/fechamento.py:1529` |
| 10 | **RESOLVIDO pela lei** | O novo texto não repete a frase anterior, mas não revoga a L-033: entrada e saída batidas com furo só de intervalo continuam pagáveis, com pergunta aberta. `x_avais.txt:1` · `x_leis_vivo.md:83` |
| 11 | **RESOLVIDO no aval; trabalho do construtor** | O texto agora diz expressamente que o “não sei” vale só no período pendente e que o lavrado fica, respondendo ao caso da mesma rubrica. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO** | O aval nomeia a L-093 e dá a ela precedência sobre o dossiê: no exemplo, o teto final é 4 min, não os 8 min pedidos pelo dossiê. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:37` |
| 13 | **RESOLVIDO no aval; correção é trabalho do construtor** | O aval manda corrigir a referência da linha; a anterior apontava para `validacao.py:610`, enquanto o diagnóstico referido aparece em outros pontos. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |
| 14 | **RESOLVIDO no aval; trabalho do construtor** | A instrução agora identifica a **mesma lista** que `intervalo_cadastrado` já lê e manda julgar cada pausa do dia por ela. A função atual soma várias pausas e usa marcos padrão no caso restante; adaptar seu consumo por pausa é implementação, não uma escolha de outra autoridade pelo construtor. `x_avais.txt:3` · `app/ponto/juiz_batida.py:153` · `app/ponto/juiz_batida.py:162` · `app/ponto/juiz_batida.py:169` |

### Demais pontos comuns conferidos

- **Hierarquia e escopo:** o aval declara `LEIS.md vivo > corte > dossiê/BACKLOG/brief` e separa contradição do aval de código ainda fora da regra. A prevalência da L-093 sobre o resultado do dossiê aplica essa hierarquia. `x_avais.txt:1` · `x_avais.txt:2` · `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:53`
- **Intervalo e SDF:** as referências às linhas 79–82 do LEIS vivo correspondem ao adiamento da flag, ao complemento da pausa curta, ao reconhecimento SDF por cadastro e à pré-assinalação. A permissão de usar nome de escala está limitada à lista de homologação; a lei exige cadastro com leitor para o cálculo. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `x_leis_vivo.md:82`
- **Par de dois minutos:** O316 trata par de até 60 segundos; o piso de 15 minutos para contar descanso é outro filtro. Para devido de 60 minutos, o exemplo do aval resulta em zero de gozo e 60 indenizados. `x_avais.txt:3` · `app/ponto/turnos.py:92` · `app/ponto/turnos.py:104` · `app/ponto/turnos.py:520` · `x_leis_vivo.md:80`
- **Dia do par e pendência de HE:** a L-085 dá à jornada o dia de início; a L-115 trata a saída posicional após pausa fechada; a L-097 mantém a decisão de HE pendente. O resultado integrado do comboio fica **[nao verificado]**. `x_avais.txt:4` · `x_leis_vivo.md:119` · `x_leis_vivo.md:135` · `x_leis_vivo.md:117`
- **Pronto em cada uma:** o aval ordena bateria pela regra, verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4 e opus final. A L-114 distingue certificado de impacto; a L-126 exige opus final. Os resultados dessa sequência ficam **[nao verificado]**. `x_avais.txt:8` · `x_leis_vivo.md:149` · `x_leis_vivo.md:135`

### Trabalho do construtor identificado no laudo

- Eliminar os alinhamentos adicionais e os defaults que produzem resposta sem decisão do juiz. `x_verif_c10_r.md:14` · `x_verif_c10_r.md:15`
- Retirar o teto de HE novo ligado à pausa suprimida. `x_verif_c10_r.md:13`
- Preservar o valor decidido quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11`
- Impedir que exceção no recálculo faça colaborador desaparecer antes da classificação do TXT. `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182`
- Corrigir as referências do diagnóstico e implementar o julgamento de cada pausa pela lista indicada. `app/chamados/services/validacao.py:1240` · `app/ponto/juiz_batida.py:159`

## 12/12 08:06 · sessao 93320a279591 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 6 | proximo: devolver os seis achados ao chat antes da próxima volta de TOLERANCIA-SEM-LEITOR | onde: x_avais.txt:3

Conferência do aval 0115 em modo só leitura, entregue aqui como `r.md`. Identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00`, íntegra do aval 2130, laudos c36 e c44, brief c27, execução em produção, DIFF sombra e opus final [nao verificado].

## Divergências do AVAL

| Nº | Cláusula | Divergência |
|---|---|---|
| 1 | INTERVALO (a), devido por pausa | **Segue aberto o 14 do 0105.** “Mesma lista que `intervalo_cadastrado` já lê” identifica `TipoEscala.pausas_do_dia`, a lista do template. Para um dia com DNA congelado, `EscalaColaborador.pausas_do_dia` lê a célula soberana. Se o override do dia difere do DNA, o texto aponta para a lista do template, enquanto a L-020 dá autoridade ao DNA. A mudança de “leitor” para “lista” esclarece como obter cada janela, mas deixa aberta a fonte que prevalece nesse caso. `x_avais.txt:3` · `x_confere_0105_r.md:29` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:298` · `app/escala/models.py:1184` |
| 2 | INTERVALO (b), zero declarado e DNA sem chave | A L-020 fixa a autoridade do DNA. O corte das 11:15 manda descontar a duração cadastrada, inclusive o padrão de 60 e a pausa sem janela fixa. Nenhuma das duas referências citadas fixa a resposta para DNA sem a chave de modo. A L-103 trata do zero declarado **do realizado sem turno**, e a cópia distingue “dna sem modo de intervalo” de “dia sem pausa no dna”. O aval deixa ao construtor decidir se o zero cobre ambos e com qual efeito. `x_avais.txt:3` · `x_leis_vivo.md:71` · `x_leis_vivo.md:131` · `app/docs/PROMPTS.md:3651` · `app/ponto/juiz_batida.py:412` |
| 3 | INTERVALO (d), referência à porta | `classificar_export` existe. A outra função citada como `montar_linhas` se chama `montar_linhas_export`, e é essa que a view importa e chama. O achado é o endereço no aval. O caminho que pode perder um colaborador está no trabalho do construtor. `x_avais.txt:3` · `app/folha/export.py:795` · `app/folha/export.py:869` · `app/folha/views.py:187` · `app/folha/views.py:237` |
| 4 | PAR, “publicação sem veredito pela L-097” | A frase deixa em aberto o que se publica sem veredito. A L-097 prevê exibir a ponta pendente e bloquear o TXT quando a trava de HE se aplica. A regra (d) preserva a porta, mas a frase de PAR não distingue publicar a pendência da publicação do TXT. Essa diferença muda o resultado para uma ponta de HE sem decisão. `x_avais.txt:3` · `x_avais.txt:4` · `x_leis_vivo.md:117` · `app/folha/porta_export.py:894` |
| 5 | TOLERANCIA 07 e “Pronto em cada uma” | O 0115 recupera corretamente “diferença > 0 = PAREI com número”. O mesmo corte 529 pede o relato do comportamento atual e o DIFF sombra **antes de curar**. A sequência de pronto põe seu DIFF **depois** da bateria verde e do verificador. O texto não diz se exige as duas medições ou se desloca a do corte 529. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` | [nao verificado]
| 6 | FOLHA, TXT fora da guarda | “Sem TXT de reposição” tem suporte literal no corte posterior ESPELHO-ONLINE. A entrada **L-113 x DINHEIRO 2** do índice vivo ainda diz que, fora da guarda, “o TXT novo substitui e o anterior fica guardado”. Como o próprio 0115 põe o índice vivo acima do corte, sobra uma contradição textual sobre o TXT no caminho genérico. A guarda exclusiva de 09/2026 e o aviso ao DP conferem. `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `app/ponto/services/fechamento.py:39` |

## Conferência item a item

| Item | Veredito e evidência |
|---|---|
| Hierarquia e 2130 | **Confere na parte verificável.** O BACKLOG vivo registra “motor livre no escopo, 4 invariantes”, `_d_a` sem fallback civil e pouso depois do comboio. O 0115 preserva o dia do juiz, a autoria da pausa pela INTERVALO e a porta de exportação. A correspondência literal dos quatro invariantes, um a um, [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_avais.txt:3` · `x_avais.txt:4` · `x_avais.txt:5` · `x_backlog_linha.txt:1` | [nao verificado]
| INTERVALO (a) e (b) | **Confere** o cálculo `cadastrado − batido`, sem tolerância, pela L-031 complemento à linha 80 do vivo. A linha 79 registra a flag adiada. A L-032 à linha 82 manda descontar o cadastrado. O corte do miolo prevê pergunta quando falta uma ponta, indenização sem resposta ou com recusa, e ressalva da pausa deslizante. A equivalência do noturno por duração com a base da volta [nao verificado]. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:82` · `app/docs/CORTES.md:424` |
| INTERVALO (c) e piso de (d) | **Confere.** A linha 81 do vivo exige cadastro com leitor para reconhecer SDF e fixa zero indenizado. O aval restringe o uso do nome à lista de homologação. O316 registra o corte de 0 ou 1 minuto, o código fixa o eco em 60 s e o piso da pausa em 15 min. `S01:00/E01:02` fica entre os dois limites, com zero de gozo e 60 min indenizados **quando o devido é 60 min e a regra SDF não se aplica**. `x_avais.txt:3` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `app/docs/PROMPTS.md:1259` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/turnos.py:482` · `app/ponto/turnos.py:527` |
| INTERVALO (d), comportamento | **Confere** preservar o critério da porta e impedir que o comboio faça alguém sumir por exceção ou `continue`. A L-033 mantém pagável o dia com E/S batidas e furo só de intervalo, com a pergunta aberta. A exceção existe no exportador da cópia. A reprodução específica da c44 [nao verificado]. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/folha/export.py:1274` · `app/folha/export.py:1299` · `app/ponto/services/fechamento.py:1529` |
| PAR, dia e escopo | **Confere** usar o dia de início do turno, inclusive para DSR, pela L-085. A L-115 trata da saída posicional após pausa fechada e remete a ponta de HE à L-097. A falta decidida tem regra própria na L-088. A ordem de devolver o intervalo à base é expressa. Os três resultados atribuídos à c36 e a leitura de D+1 na integração [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122` · `x_leis_vivo.md:155` |
| TOLERANCIA, contrato da régua | **Confere** manter a régua cadastrada de marcação e de dia para atraso e HE, com 5/10 na falta de valor e tolerância por turno em outra fatia. O “não sei” do 0115 é do período pendente. O cadastro vazio da régua tem o padrão expresso de 5/10. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635` · `app/core/regua_cct.py:45` |
| FOLHA, escopo e comando | **Confere** restringir a obra à competência não exportada e indicar o caminho genérico para a exportada fora da guarda, pela L-113. A opção `--motivo-exportada` existe e a ajuda diz “Sem ela, competencia exportada recusa”. O aval faz dessa recusa um requisito explícito. O serviço tem publicação ao DP quando detecta mudança no gravado. `x_avais.txt:6` · `x_leis_vivo.md:157` · `x_leis_vivo.md:158` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/services/fechamento.py:613` |
| ORACULO | **Conferem as referências de domínio.** L-085 rege o dia do turno, L-087 o papel da batida pela ata, L-115 a saída posicional, L-034 a precedência do regime, L-032 o desconto cadastrado e L-020 o DNA congelado. O pouso próprio do instrumento depois do produto confere com a L-105. A correspondência de cada lei aos itens numerados 3–5 [nao verificado]. `x_avais.txt:7` · `x_leis_vivo.md:71` · `x_leis_vivo.md:82` · `x_leis_vivo.md:84` · `x_leis_vivo.md:119` · `x_leis_vivo.md:121` · `x_leis_vivo.md:133` · `x_leis_vivo.md:155` | [nao verificado]
| Pronto em cada uma | **Confere quanto aos papéis.** A bateria verde pela regra certifica pela L-114. O DIFF por empresa 2, 3 e 4 mede impacto, e o opus final é exigido pela L-126, cujo ciclo inclui a suíte inteira. O verificador sem bloqueio consta do rito do aval. O conflito de ordem com o corte 529 está no achado 5. `x_avais.txt:8` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` · `x_cortes_obra.txt:529` | [nao verificado]

## Retorno dos achados do 0105

| Item | Situação no 0115 |
|---|---|
| 01 | **RESOLVIDO pelo aval.** “Devido = cadastrado, suprimido = devido - batido, sem tolerancia” aplica a L-031 complemento. `x_avais.txt:3` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO pelo aval.** “Flag segue adiada” e “L-032 desconta o cadastrado, 0 indenizado” mantêm o adiamento e a pré-assinalação. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` |
| 03 | **RESOLVIDO no texto.** “Um alinhamento pelo juiz” fixa a autoridade. O alinhamento repetido segue aberto como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO no texto.** “Sem data civil” e o dia do par pelo juiz fecham a regra. Os conversores da cópia e da c10 seguem como trabalho do construtor. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO no texto.** “‘Nao sei’ so no periodo pendente, o lavrado fica”. A perda da distinção entre ausência e zero nos caminhos da c10 segue como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16` |
| 06 | **RESOLVIDO pelo aval.** “Sem campo novo, C9 do juiz” mantém a decisão anterior sobre a fonte. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658` · `app/docs/PROMPTS.md:3667` |
| 07 | **RESOLVIDO quanto ao limiar.** “Diferenca > 0 no DIFF = PAREI com numero, o chat explica pela lei.” **SEGUE ABERTO** o momento do DIFF, achado 5. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| 08 | **RESOLVIDO no texto.** “Teto de HE por pausa suprimida volta a base” e “intervalo e da INTERVALO”. O teto introduzido na c10 segue como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **RESOLVIDO no texto quanto ao sumiço.** “A porta do export [...] nao muda” e “o comboio nao pode criar colab sumido por excecao ou continue”. O salto na cópia segue como trabalho do construtor. A referência incorreta a `montar_linhas` é o achado 3. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1537` · `app/folha/views.py:237` |
| 10 | **RESOLVIDO pelo aval.** “A porta do export [...] nao muda” preserva a exceção existente da L-033 para furo só de intervalo. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/folha/export.py:1299` |
| 11 | **RESOLVIDO no texto.** “‘Nao sei’ so no periodo pendente, o lavrado fica” cobre o caso misto. A ocultação dos 30 min decididos na mesma rubrica segue como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO pelo aval.** “L-093 vence o dossie (4 min)”. O teto do desconto é `480 − 476 = 4 min`, ante os 8 min de atraso pedidos no dossiê. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:53` |
| 13 | **RESOLVIDO no aval quanto ao encaminhamento.** “Referencia de linha corrigida pelo construtor”. O endereço incorreto segue aberto no BACKLOG como trabalho do construtor. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74` |
| 14 | **SEGUE ABERTO.** A lista hoje lida por `intervalo_cadastrado` vem do template. Falta resolver no texto qual lista vale se ela divergir do DNA congelado, achado 1. `x_confere_0105_r.md:29` · `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` |

## Trabalho do construtor

- **03.** Reutilizar o alinhamento do juiz na volta da pausa do Comercial e nas portas apontadas no laudo da c10. `app/ponto/motor_calculo_v2.py:2370` · `x_verif_c10_r.md:14`
- **04.** Eliminar a data civil como substituta do dia julgado na apuração avulsa e mensal, inclusive nas consultas de previsto e intervalo apontadas pela c10. `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44`
- **05.** Conservar a causa da apuração pendente nos caminhos em que folga ou previsto ausente viram número. `app/escala/utils.py:2417` · `app/escala/utils.py:2427` · `app/escala/utils.py:2431` · `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16`
- **08.** Retirar da TOLERANCIA o teto novo de HE acionado pela pausa suprimida e devolver a regra de intervalo à obra que a detém. `x_avais.txt:5` · `x_verif_c10_r.md:13`
- **09.** Impedir o sumiço no recálculo que abastece o TXT. A captura por colaborador pode seguir com `continue`, e a view monta o arquivo com os objetos retornados. `app/ponto/services/fechamento.py:1529` · `app/ponto/services/fechamento.py:1537` · `app/folha/views.py:182` · `app/folha/views.py:237`
- **11.** Preservar no leitor os 30 min de HE50 já lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11`
- **13.** Corrigir a referência do BACKLOG. A linha 610 fecha uma pergunta, a linha 1240 fala da marcação no lote, e a declaração dos dois campos está na régua CCT. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` · `app/core/regua_cct.py:75`
- **INTERVALO.** Aplicar o devido cadastrado e a supressão sem tolerância na obra dona. A cópia ainda usa `max(cadastro, piso)` e a tolerância de 10 min na indenização. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084`
- **FOLHA.** Fazer a recusa de motivo vazio valer no caminho declarado. Hoje o comando omite o argumento nesse caso e o serviço registra “sem motivo declarado”. `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/management/commands/recalcular_fechamento.py:132` · `app/ponto/services/fechamento.py:733` · `app/ponto/services/fechamento.py:739`
- **ORACULO.** Os itens 3–5 estão encaminhados ao construtor pelo aval. Sua execução [nao verificado]. `x_avais.txt:7`

## 12/12 08:03 · sessao 430f0c666b8d · CODEX-UPDATE-1212-0750 · leitura · origem=Code

RESUMO: bloqueia 13 | proximo: isolar as escritas nos próprios selos, com Opus nos dois da lista fechada | onde: bin/tests/test_codex_limite.sh:9

## 1. Escritas na raiz da cópia

A lista tem **13 selos com escrita necessária ao preparo ou a um caso de teste**, mais **dois com escrita condicional de linha de base**. O runner executa os selos sem argumentos, sob `timeout --foreground -k 5 300`, e para no primeiro retorno diferente de zero. A cópia está somente leitura tanto pelo caminho original quanto pelo alias `/home/ronald/saas-hasner`. `/tmp` recebe o tmpfs e `TMPDIR=/tmp`. O total descreve os selos examinados individualmente, pois uma rodada do runner pode parar antes de chegar aos demais. `bin/suite_impacto_host.sh:7–16,26–54`

Usei esta varredura nos 136 `test_*.sh`, seguida da leitura das atribuições, do diretório corrente, das funções e dos auxiliares chamados para resolver os destinos. A busca textual captura também comentários e comandos usados como dados. Expansões, caminhos relativos, código em heredoc e escritas feitas por Python, Git ou scripts chamados exigem rastreamento adicional. O plantio via variável e `cd` do selo de arquivo vazio é um exemplo. `bin/suite_impacto_host.sh:7,13,48`; `bin/tests/test_selo_nao_nasce_vazio.sh:20–21,48–61`; `bin/tests/test_furo_encadeado_ao_cartorio.sh:55,68`

```sh
rg -n --no-heading \
  -e '\b(mkdir|mktemp|cp|rm|touch|ln)\b' \
  -e '\bsed\b.*[[:space:]]-[[:alnum:]]*i\b' \
  -e '\bgit\b.*\bworktree\b' \
  -e '(^|[^<])>>?' bin/tests/test_*.sh
```

| Selo e destino | A falha da escrita é fatal? |
|---|---|
| `bin/tests/test_codex_limite.sh:9,11–15,41–42` — cria `logs/.selo.*` e grava dentro dele. | **Sim, pelas asserções.** O `mktemp` falha sem abortar o shell e deixa `T` vazio. A contagem de sete corresponde às asserções de rc, log e ESTADO quando `HEAD` e a constante `LIMITE` passam pelas verificações iniciais. A execução que produziu sete falhas fica `[nao verificado]`. `bin/tests/test_codex_limite.sh:6–12,28–52` |
| `bin/tests/test_codex_sonda.sh:12,18–46,56–59` — cria `logs/.selo.*`, repo, dublês e artefatos dentro dele. | **Sim, pelas asserções.** A alocação falha e o shell continua com `T` vazio. O cenário perde o repo, a captura e o registro de chamadas. `bin/tests/test_codex_sonda.sh:9–19,47,71–94,276–297` |
| `bin/tests/test_esmeril_batida_censo.sh:17,63–65,80,89–93` — planta e remove dois módulos em `app/ponto/services/`. | **Sim.** Sem os plantios, os contadores de escritor por construtor e de órfão deixam de subir. `bin/tests/test_esmeril_batida_censo.sh:78–100` |
| `bin/tests/test_esmeril_celula_censo.sh:23,48,58` — planta e remove um módulo em `app/ponto/`. | **Sim.** Exige pelo menos um sítio novo sem chamador. `bin/tests/test_esmeril_celula_censo.sh:56–66` |
| `bin/tests/test_esmeril_chamado_censo.sh:22,59–60,74` — planta e remove um módulo em `app/chamados/`. | **Sim.** Exige um sítio sem chamador e dois escritores novos, por atributo e por ORM. `bin/tests/test_esmeril_chamado_censo.sh:66–90` |
| `bin/tests/test_esmeril_familias.sh:13–14,22,31,39` — planta, reescreve e remove `bin/esmeril_zz_selo_tmp_censo.py`. | **Sim.** Sem o plantio, o censo intacto aceita a primeira rodada e o selo acusa que a família inválida passou. A segunda rodada exige subida do numerador quando há família faltante. `bin/tests/test_esmeril_familias.sh:21–41` |
| `bin/tests/test_esmeril_turno_censo.sh:30–31,83,91,95` — cria, acrescenta e remove um módulo em `app/ponto/`. | **Sim.** Exige aumento nos contadores de sítio sem chamador e literal de teto. `bin/tests/test_esmeril_turno_censo.sh:92–109` |
| `bin/tests/test_esmeril_vinculo_censo.sh:38–47` — planta e remove um leitor em `app/core/`. | **Sim.** Na fase de plantio, o contador precisa superar a base. `bin/tests/test_esmeril_vinculo_censo.sh:44–51`; `bin/esmeril_vinculo_censo_de_hoje.txt:2` |
| `bin/tests/test_furo_encadeado_ao_cartorio.sh:17–22,48–56,64–76` — cria e limpa carimbos em `logs/fim/` e usa `logs/encadeado/` para ordem e alarme. O auxiliar também escreve ali pelo caminho absoluto montado. | **Sim em cópia limpa, pelas asserções de ordem e alarme.** O `mkdir` sozinho não aborta e o `wait` descarta os retornos dos filhos. Um log preexistente pode contaminar o veredito se a limpeza falhar. `bin/tests/test_furo_encadeado_ao_cartorio.sh:48–83`; `bin/encadeado.sh:37,74–99`; `.gitignore:53` |
| `bin/tests/test_rc_sem_colher_trava_vencida.sh:3–9` — cria `bin/tv1b-fixture.*` e grava árvores e mutantes lá. | **Sim, imediato**, por `set -e` no `mktemp`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:3–7,141–168` |
| `bin/tests/test_selo_nao_nasce_vazio.sh:20–21,50–58` — cria e remove `app/core/tests/test_zz_morde_vazio_tmp.py` e tenta alterar o índice com `git add -N` e `git rm --cached`. | **Sim, pela asserção.** Sem um arquivo vazio presente e reconhecido pelo índice, `achou` não chega a `1`. `bin/tests/test_selo_nao_nasce_vazio.sh:50–66` |
| `bin/tests/test_suite_pista_c16.sh:3–12` — cria `bin/selo-c16.*` e monta a fixture ali. | **Sim, imediato**, por `set -e` no `mktemp`. `bin/tests/test_suite_pista_c16.sh:3–7` |
| `bin/tests/test_suite_pouso_na_pista.sh:4–12` — cria `bin/selo-pouso.*` e monta a fixture ali. | **Sim, imediato**, pelo `exit 1` do `mktemp`. `bin/tests/test_suite_pouso_na_pista.sh:4–6` |

**Escritas condicionais, sem falha fatal própria.** `test_dinheiro_nao_le_jornada_lixo.sh` tenta criar `bin/tests/dinheiro_le_jornada_lixo.txt` se faltar e sai `0` mesmo se o redirecionamento falhar. `test_juiz_novo_tem_corte.sh` faz o mesmo se faltar `bin/tests/juizes_antes_da_trava.txt`, e tenta reescrevê-lo quando autoridades saem do registro. A falha da reescrita também não entra no veredito. No material lido, as duas bases existem e a comparação de `SUMIRAM` ficou vazia. `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:21,37–42`; `bin/tests/dinheiro_le_jornada_lixo.txt:1`; `bin/tests/test_juiz_novo_tem_corte.sh:20,28–34,47–65`; `bin/tests/juizes_antes_da_trava.txt:1`

**Dois limites do recorte.** A escrita de `test_claude_md_regras_preservadas.sh` requer `--escrever-linhas`, argumento que o runner não passa. Já `test_suite_uma_vez_por_arvore.sh` chama `arvore_hash.sh` na própria candidata. O índice temporário fica em `/tmp`, mas `git add` e `git write-tree` ainda podem precisar escrever objetos. Na worktree ligada, o runner redireciona o Git comum a `/tmp/selos-git`, também somente leitura. Se a candidata tiver `.git` como diretório, a tentativa pode cair em `.git/objects` na própria raiz e é fatal se o hash deixar de sair. `bin/tests/test_claude_md_regras_preservadas.sh:131–139`; `bin/suite_impacto_host.sh:13,38–48`; `bin/tests/test_suite_uma_vez_por_arvore.sh:57–75`; `bin/arvore_hash.sh:20–28`

## 2. Por que os dois selos do Codex usam `$R/logs`

O wrapper calcula `R` a partir de `BASH_SOURCE[0]`, um nível acima de `bin/`. `_raiz_logs` exige que `<realpath de R>/logs` seja um diretório real, canônico e sem symlink. `_saidas_sob_logs` confere o `LOGD` resolvido e o diretório real, já existente, da resposta. Os sidecars usam o mesmo diretório preso da resposta, com os nomes e symlinks conferidos ali. `CODEX_LOGD` escolhe um caminho sujeito à guarda. `CODEX_VIVO` escolhe o repo do commit, e `CODEX_WS_BASE` escolhe onde materializar esse commit. A guarda de saída vale para todos os papéis e o `LOGD` é conferido novamente na criação. `bin/codex_pergunta.sh:109–110,130–139,167,223–253,568–569,759–794,853–869`

- **Limite** executa o wrapper da árvore por padrão e entrega resposta e `LOGD` dentro de `T`. **Sonda** executa o wrapper da árvore com um repo Git falso em `$T/vivo`, mas resposta e `LOGD` também ficam dentro de `T`. Por isso os dois põem `T` em `$R/logs`. O repo falso da sonda resolve o commit sem mudar a raiz de saída. `bin/tests/test_codex_limite.sh:7–9,24–25`; `bin/tests/test_codex_sonda.sh:10–12,17–19,57–59`
- **`test_codex_pergunta.sh`** cria `T` com `mktemp -d`, copia o wrapper para `$T/root/bin/`, cria `$T/root/logs/r`, prepara o repo `$T/vivo` e executa o wrapper copiado com resposta em `$T/root/logs/r/resp`. **`test_wrapper2_lista_fechada.sh`** delega os casos executáveis do wrapper ao primeiro selo via `SO_CASOS`. Seus outros casos criam raízes e repo próprios sob `$_tmp`, inclusive a cópia de `bin/` que recebe o mutante. `bin/tests/test_codex_pergunta.sh:15–19,78–86,100–110,149–160`; `bin/tests/test_wrapper2_lista_fechada.sh:14,65–83,101–117,186–206`

## 3. Cura na origem

O mesmo preparo deve rodar nos dois ambientes, com uma pasta privada sob `/tmp` e falha explícita se ela não nascer. As mudanças abaixo são nos selos. O ponto de referência para a montagem e o teto continua sendo `bin/suite_impacto_host.sh:13,38–48`.

| Selo | Mudança mínima que preserva a prova |
|---|---|
| `test_codex_limite.sh` | Copiar para a raiz temporária o **wrapper selecionado por `CODEX_PERGUNTA_ALVO`**, `recursos.sh`, `raspar_publico.py` e `nome_no_texto.py`. Criar resposta e `LOGD` em subpastas distintas de `logs/` dessa raiz. Manter o `HEAD` do repo candidato, o dublê, os três retornos e a prova do ESTADO. `bin/tests/test_codex_limite.sh:7–25,28–50`; `bin/codex_pergunta.sh:791–794,837–849,1021`; `bin/raspar_publico.py:15–16` |
| `test_codex_sonda.sh` | Usar a mesma disposição temporária para o wrapper e auxiliares, com o repo falso que o selo já cria. Preservar a inspeção do wrapper original e todos os casos de raspagem, recusa, argv e `chamadas.log`. Para o opt-in real, copiar também a prova sob `bin/tests/` da raiz temporária e apontar a cópia do commit para `/tmp`. A prova real exige duas chamadas que terminem com rc `0`. Se elas dependem de rede externa, `--unshare-net` impede tratá-las como caso equivalente dentro do runner. Execução desse opt-in sob a montagem `[nao verificado]`. `bin/tests/test_codex_sonda.sh:17–19,49–115,276–295`; `bin/tests/prova_codex_pergunta_real.sh:16–17,177–198`; `bin/suite_impacto_host.sh:47` |
| `test_esmeril_batida_censo.sh`, `test_esmeril_chamado_censo.sh`, `test_esmeril_vinculo_censo.sh` | Copiar o `app/` corrente, o censo correspondente e `esmeril_comum.py` para uma raiz temporária. Fazer a leitura limpa e as leituras com plantio na mesma cópia, com os mesmos nomes relativos e as mesmas asserções. Preservar, respectivamente, os dois plantios de batida, o plantio de atributo mais ORM e órfão, e o leitor por ordem de vínculo. `bin/tests/test_esmeril_batida_censo.sh:61–100`; `bin/tests/test_esmeril_chamado_censo.sh:58–90`; `bin/tests/test_esmeril_vinculo_censo.sh:36–51`; `bin/esmeril_comum.py:25–39` |
| `test_esmeril_celula_censo.sh`, `test_esmeril_turno_censo.sh` | Fazer o mesmo, preservando também o conteúdo de `bin/` e `scripts/` que os censos examinam para contar chamadores. Manter a porta de módulo extra, o órfão nos dois e o literal de teto no turno. `bin/tests/test_esmeril_celula_censo.sh:45–66`; `bin/tests/test_esmeril_turno_censo.sh:78–109`; `bin/esmeril_celula_censo.py:176–192`; `bin/esmeril_turno_censo.py:160–170,284–300` |
| `test_esmeril_familias.sh` | Copiar o contador, o conjunto `bin/esmeril_*_censo.py` e `app/core/contratos_estruturais.py` na mesma topologia temporária. Plantar ali a família inválida e a primeira válida faltante. Manter a checagem do consumidor no `placar_code.sh` original. `bin/tests/test_esmeril_familias.sh:16–39`; `bin/esmeril_familias.py:19,30–40` |
| `test_furo_encadeado_ao_cartorio.sh` | Executar uma cópia do `encadeado.sh` com a atribuição literal de raiz e o caminho do lock reapontados e conferidos no preparo. Dar à fixture um dublê de `cron_run.sh` que registre a invocação efetiva. A prova de ordem deve ler esse registro. Hoje a marca `furo-rodou` vem depois de qualquer retorno, e o comando de produção continua no auxiliar chamado pelo encadeado. Preservar os três carimbos, a chegada tardia, a declaração em `crons.py` e o par rc `2` mais `ALARME`. `bin/tests/test_furo_encadeado_ao_cartorio.sh:24–76`; `bin/encadeado.sh:37,74–104`; `bin/cron_run.sh:5–13,22–35` |
| `test_rc_sem_colher_trava_vencida.sh` | Mudar só a pasta da fixture para `/tmp`. A fonte e o caminho dos imports já vêm do `bin` original, e cada medição já passa `--raiz` explicitamente. Preservar o carregamento do original, `--sem-mutantes` e os três mutantes. `bin/tests/test_rc_sem_colher_trava_vencida.sh:5–9,24–28,107–109,141–176` |
| `test_selo_nao_nasce_vazio.sh` | Manter as duas leituras de arquivos rastreados na candidata. Executar o caso que morde num repo descartável em `/tmp`, com o mesmo caminho relativo, `git add -N` e o mesmo filtro de `git ls-files`. Conferir o preparo antes de julgar o resultado. `bin/tests/test_selo_nao_nasce_vazio.sh:20–45,48–66` |
| `test_suite_pista_c16.sh`, `test_suite_pouso_na_pista.sh` | Mudar só a alocação de `T` para `/tmp`. A árvore exercitada, os dublês e as mutações já derivam de `T`, enquanto `R` fornece a fonte e, nos modos históricos, os blobs do Git. `bin/tests/test_suite_pista_c16.sh:4–12,158–168,262–311`; `bin/tests/test_suite_pouso_na_pista.sh:4–12,344–360,898–906,1006–1028` |

Para os **dois selos de linha de base**, emitir a base candidata em `/tmp` e sinalizar a ausência ou a necessidade de atualização da referência versionada. Manter a comparação de leitores e, no selo de juiz, o caso do juiz sem corte. O efeito de atualizar a referência versionada exige uma operação explícita fora da bateria. Para o **caso Git** de `test_suite_uma_vez_por_arvore.sh`, a mudança local é dar às chamadas reais um diretório de objetos gravável em `/tmp`, com os objetos originais como fonte de leitura, e manter as duas observações do índice real sem atualização opcional. `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:37–64`; `bin/tests/test_juiz_novo_tem_corte.sh:31–65`; `bin/tests/test_suite_uma_vez_por_arvore.sh:57–75`; `bin/arvore_hash.sh:20–28`

**JUIZ-FECHADA.** Executei o predicado do próprio wrapper em memória sobre o texto dos selos. Entre os 13, fecham **`test_codex_limite.sh`** e **`test_codex_sonda.sh`**. No caso Git adicional, fecha também **`test_suite_uma_vez_por_arvore.sh`**, por nomear `pre-push.sh`. A regra lê o texto da candidata e o da base em uso pelo inventário. A atribuição de construção ao Opus está na cláusula pétrea. `bin/tests/test_codex_limite.sh:5,8`; `bin/tests/test_codex_sonda.sh:2,11,108`; `bin/tests/test_suite_uma_vez_por_arvore.sh:77–79`; `bin/codex_pergunta.sh:293–302,347–357`; `CLAUDE.md:284–293`

## 4. Contraexemplos

- **`$R/logs` pode passar e `/tmp` pode falhar.** Mover apenas `T` para `/tmp`, com o wrapper ainda em `$R/bin`, dá rc `2` pela guarda de `LOGD` ou de resposta. O selo do wrapper exercita as duas recusas com a pasta existente e fora da raiz permitida. `bin/codex_pergunta.sh:228–237`; `bin/tests/test_codex_pergunta.sh:525–537`
- **`/tmp` pode passar e `$R/logs` pode falhar.** Uma raiz de fixture em `/tmp` com `logs/` real satisfaz a guarda e permite a escrita sob a montagem. O mesmo preparo sob a candidata somente leitura falha ao criar a pasta. Mesmo em árvore gravável, `logs/` como symlink dá rc `2`, condição que o selo do wrapper exercita. O verde de ponta a ponta dos selos após a mudança fica `[nao verificado]`. `bin/suite_impacto_host.sh:38–48`; `bin/tests/test_codex_limite.sh:9`; `bin/tests/test_codex_pergunta.sh:78–83,544–555`; `bin/codex_pergunta.sh:228–237`

A auditoria foi só de leitura. Rodei apenas os censos de leitura, sem plantar arquivos. Eles já mostram divergências independentes da montagem no material entregue: célula **7 contra 6**, chamado **2 escritores contra 0** e turno **5 sítios sem chamador contra 3**. A execução da bateria sob `bwrap` e a correspondência do material com o hash informado ficam `[nao verificado]`. `bin/tests/test_esmeril_celula_censo.sh:24–37`; `bin/esmeril_celula_censo_de_hoje.txt:5`; `bin/tests/test_esmeril_chamado_censo.sh:23–31,44–50`; `bin/esmeril_chamado_censo_de_hoje.txt:2`; `bin/tests/test_esmeril_turno_censo.sh:32–51`; `bin/esmeril_turno_censo_de_hoje.txt:5`

## 12/12 08:03 · sessao cfbc6410e124 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver o aval ao chat e segurar esta obra antes da próxima volta | onde: x_avais.txt:3

## Divergências do aval

1. **Intervalo (a), fonte do devido por pausa — nº 14 segue aberto.** “Mesma lista que `intervalo_cadastrado` já lê” esclarece que o julgamento usa as janelas individuais. Essa lista vem de `TipoEscala.pausas_do_dia`, que lê o cadastro do tipo. Para um dia com célula, `EscalaColaborador.pausas_do_dia` lê os marcos do DNA congelado. Quando as duas listas divergem, a instrução literal aponta para o cadastro do tipo e a L-020 dá autoridade aos marcos congelados. `x_avais.txt:3` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/ponto/juiz_batida.py:153` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` · `app/escala/models.py:1200`
2. **Regra (d), endereço da montagem do TXT.** `classificar_export` é o classificador chamado pela porta. O outro nome citado, `montar_linhas`, existe no retrato da folha. A porta do TXT chama `montar_linhas_export`. A referência do aval deixa impreciso qual função está protegida pela ordem de preservar a porta. `x_avais.txt:3` · `app/folha/views.py:187` · `app/folha/views.py:237` · `app/folha/export.py:795` · `app/folha/export.py:869` · `app/folha/retrato_folha.py:1175`
3. **FOLHA, TXT fora da guarda.** O aval manda seguir ESPELHO-ONLINE “sem TXT de reposição”. O corte traz essa frase, mas a linha 158 do LEIS.md vivo diz expressamente “o TXT novo substitui e o anterior fica guardado”. A hierarquia declarada no próprio 0115 põe essa linha acima do corte. A guarda exclusiva de 09/2026, o caminho genérico fora dela e o aviso ao DP conferem. `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:613`
4. **“Pronto em cada uma”, momento do DIFF.** O item 07 reafirma o corte 529 literal, que põe o DIFF sombra da competência 11 “antes de curar”. O rito de pronto põe o DIFF da mesma competência depois da bateria verde e do verificador. O texto deixa em aberto se há uma medição anterior à cura e outra posterior à verificação, embora a L-114 mande rodar o DIFF de impacto uma vez antes do apply. O gatilho `diferença > 0 = PAREI com número` está explícito. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` · `x_leis_vivo.md:156` [nao verificado]

## Conferência do 0105, item por item

| Nº | Veredito no 0115 |
|---|---|
| 01 | **RESOLVIDO.** “Devido = cadastrado, suprimido = devido - batido, sem tolerância” reproduz a L-031 complemento. A fonte da lista por pausa é o achado nº 1 acima. `x_avais.txt:3` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO.** “Flag segue adiada” consta do estado da L-031. O desconto do cadastrado segue a L-032, com zero indenizado no recorte pré-assinalado do aval. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` |
| 03 | **TRABALHO DO CONSTRUTOR.** “Um alinhamento pelo juiz” confere com a autoridade única da L-002. O segundo alinhamento é desvio da implementação. `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **TRABALHO DO CONSTRUTOR.** “Sem data civil” confere com o dia de início da L-085. As conversões remanescentes são do código. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO no texto.** “‘Não sei’ só no período pendente” delimita a ausência de resposta. O zero declarado do realizado e o teto zero de pontualidade continuam nos recortes expressos da L-103 e da L-093. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` · `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16` |
| 06 | **RESOLVIDO.** “Sem campo novo, C9 do juiz” confere com o corte anterior. `PeriodoCalculo` e `MotorBase.calcular_mes` existem na cópia. `x_avais.txt:5` · `app/docs/PROMPTS.md:3667` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` |
| 07 | **RESOLVIDO quanto ao gatilho.** “Diferença > 0 no DIFF = PAREI com número” restaura o literal do corte. A ordem da medição fica no achado nº 4 acima. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| 08 | **TRABALHO DO CONSTRUTOR.** “Teto de HE por pausa suprimida volta à base” atribui a alteração de intervalo à INTERVALO. O teto adicional está na c10. `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **TRABALHO DO CONSTRUTOR quanto à omissão.** “O comboio não pode criar colab sumido por exceção ou continue” trata o resultado exigido. O endereço da montagem no novo texto é o achado nº 2 acima. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182` · `x_verif_c10_r.md:43` |
| 10 | **RESOLVIDO.** O furo apenas de intervalo continua pagável com a pergunta aberta pela L-033. O corte do miolo sustenta indenização sem resposta ou com recusa e preserva a pausa deslizante. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/folha/export.py:1299` |
| 11 | **RESOLVIDO no texto.** “‘Não sei’ só no período pendente, o lavrado fica” preserva os 30 min decididos mesmo se a pendência estiver na mesma rubrica. A perda dos 30 min no leitor da c10 é trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO.** “L-093 vence o dossiê (4 min)” fecha o teto do desconto em `480 − 476 = 4 min` no caso misto. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:53` |
| 13 | **TRABALHO DO CONSTRUTOR.** “Referência de linha corrigida pelo construtor” atribui a correção. O BACKLOG ainda aponta para `fechar_por_admin`. A declaração dos dois campos fica em `regua_cct.py`. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |
| 14 | **SEGUE ABERTO.** O 0115 identifica a lista individual. A precedência entre essa lista e a célula congelada segue no achado nº 1 acima. `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` |

## Demais cláusulas conferidas

- **Hierarquia e 2130.** A precedência `LEIS.md vivo > corte > dossiê/BACKLOG/brief` resolve o nº 12. O contrato conserva os dois campos do Sindicato, 5/10 na falta de valor e tolerância “por turno” em outra fatia. O BACKLOG registra “motor livre no escopo” e quatro invariantes. O texto integral do 2130 e a correspondência literal dos quatro invariantes [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635`
- **Dia do par e publicação.** A L-085 dá a falta e o DSR ao dia de início do turno. A L-115 dá papel posicional à última batida depois da pausa fechada. A L-097 preserva o trabalhado e o noturno da cauda, mantém a HE pendente e trava o TXT com HE pendente. Resultado integrado do c36 e passagem de D+1 pelo juiz [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:117` · `x_leis_vivo.md:119` · `x_leis_vivo.md:155`
- **Intervalo, SDF e par curto.** O corte das 11:15 manda descontar a duração cadastrada, inclusive o 60 padrão e a pausa sem janela fixa. A L-020 protege o DNA congelado. O resultado integrado para DNA legado sem chave [nao verificado]. A L-031 SDF exige cadastro com leitor no motor e o aval limita o uso do nome à lista de homologação. O par de dois minutos supera os 60 s da O316 e fica abaixo do piso de 15 min de gozo. Os 60 min indenizados correspondem ao exemplo com 60 min devidos. `x_avais.txt:3` · `app/docs/PROMPTS.md:3651` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:137` · `app/ponto/turnos.py:527`
- **Flag, oráculo e pronto.** `--motivo-exportada` existe e a ajuda diz que sem a opção a exportada recusa. A execução com vazio é trabalho do construtor. A L-034 trata do regime por empresa, com o regime vazio indo ao piso legal conforme o próprio estado da lei. Os itens 3–5 do brief do ORÁCULO e o brief c27 [nao verificado]. O instrumento tem pouso próprio pela L-105. A bateria é o certificado da L-114, e o opus final é exigido pela L-126. Bateria, verificador, DIFFs das empresas 2, 3 e 4 e opus da próxima volta [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_avais.txt:8` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `x_leis_vivo.md:84` · `x_leis_vivo.md:133` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156`

## Trabalho do construtor

- **03.** Consumir o alinhamento do juiz também na volta da pausa e na seleção com dois turnos. `app/ponto/motor_calculo_v2.py:2370` · `x_verif_c10_r.md:14`
- **04.** Remover as atribuições de dia civil nas portas apontadas. `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44`
- **05.** Preservar a causa quando folga ou previsto estão sem resposta. A c10 reproduziu 20 min de HE50 sem causa e zero de HE50 sem causa nos casos respectivos. `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16`
- **08.** Retirar da TOLERÂNCIA o teto de HE acrescentado para pausa suprimida. `x_verif_c10_r.md:13`
- **09.** Corrigir o caminho que pula o colaborador e conferir a chegada da causa à porta existente. `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182` · `x_verif_c10_r.md:43`
- **11.** Preservar no leitor os 30 min de HE50 lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11`
- **13.** Atualizar a referência do BACKLOG. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74`
- **INTERVALO.** A cópia ainda usa `max(cadastro, piso)` e zera supressões de até 10 min. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084`
- **FOLHA.** O comando omite o motivo vazio ao chamar o serviço, que pode seguir com a trilha “sem motivo declarado”. A recusa exigida pelo aval ainda precisa ser aplicada. `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:733` · `app/ponto/tests/test_o80_selo_l092.py:140`

A c10 `4bd0a9327` é a revisão identificada pelo BACKLOG e pelo laudo. A identidade Git do diretório `effbd15e44a89011d33a5620407b7ad195525e00`, a integração final do comboio e o comportamento em produção [nao verificado]. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

## 12/12 07:59 · sessao fd25a93af52f · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a cura e o censo em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O propositor pula a carga de células e vínculos quando faltam marcas vivas para preencher os marcos. Com marcas suficientes, usa as PKs do mesmo juiz e reaproveita a leitura das batidas. [propositor.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/propositor.py:360)

A projeção é **233 → 224 consultas** com três passagens pelo veto posicional. A frequência efetiva, o teto pós-cura e a execução dos REDs ficam **[nao verificado]**. [Censo e soma esperada](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:13)

- O mutante 01 remove o retorno antecipado. O RED esperado é `assert_not_called` na leitura das células. [Mutante 01](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_19/01-julga-com-marcas-insuficientes.patch:27) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a3.py:198) [nao verificado]
- O mutante 02 restaura a leitura das batidas por PK após o julgamento. O RED esperado é `assert_called_once`, com duas leituras. [Mutante 02](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_19/02-rele-batidas-por-pk.patch:34) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a3.py:206) [nao verificado]

## 12/12 07:55 · sessao 311cfbce3f20 · CODEX-UPDATE-1212-0750 · construtor · origem=Code

RESUMO: verde | proximo: nenhum | onde: app/prova_codex_0177.txt:1

Criei [prova_codex_0177.txt](/home/ronald/wt-codex-codex-update-1212-0750-075439/app/prova_codex_0177.txt:1) e conferi as quatro linhas por comparação direta. A linha 3 registra `batidas_apuraveis` com o número 3001 (`app/ponto/turnos.py:3001`), e a linha 4 contém `FIM` (`app/prova_codex_0177.txt:4`).

_12598 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
