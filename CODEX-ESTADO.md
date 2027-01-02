# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 22:48** · publicado em **01/01/2027 22:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 01/01 21:37 · sessao be7c61cee2ea · - · - · origem=Ronald (tmux)

Leitura concluída. Linhas do anexo 2890, 2891 e 2905 correspondem a `app/docs/BACKLOG.md:2889`, `:2890` e `:2904`.

- **LASTRO:** mãe pousada em 19/12 (`BACKLOG.md:2301`). A perda do rótulo futuro continua em `api/views.py:1598-1630`; exceções genéricas continuam em `semana_do_posto.py:175-189` e `reconciliar_grade.py:115-120`. A recusa `TipoSemFaixa` já sobe pelo cartório (`cartorio.py:1306-1309`). Impactos atuais [nao medido]. A abertura espera caso real medido (`BACKLOG.md:3558`).
- **Reabrir:** erro ainda presente nas duas telas (`detalhe_local.html:351-375`, `detalhe.html:139-144`, `views.py:329-358`). Exposição medida em 17/12: 29.292 chamados, 977 colaboradores, 26 gestores (`BACKLOG.md:2767`). Cliques [nao verificado]. **ESPERA PALAVRA**, conforme `BACKLOG.md:2890`, `RELATO.md:19554-19560` e `CORTES.md:877`. Literal SMOKES-1211 no CORTES [nao verificado].
- **TRANCA:** mãe pousada em 12/11 (`RELATO-ARQUIVO.md:55737-55743`), prova anterior ao deploy com residual zero em 15 competências (`:55691`). Resgate pelo colaborador é intencional (`materializacao.py:1446-1452`). Comando já publica o residual, placar ainda o omite (`chamados_em_competencia_trancada.py:27`, `bin/placar_code.sh:287-289`). Sem dano adicional demonstrado.

As sondas somente leitura e suas referências foram encaminhadas ao agente principal. Nenhuma construção independente demonstrada.

## 01/01 21:36 · sessao 0f47dbdc0750 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutantes e ressalvas | onde: app/chamados/tests/test_regularizacao_criar_view.py:65

Apliquei integralmente o `x_1_troca.patch`. Os seis hashes resultantes coincidem com os do anexo. Sintaxe Python conferida. Diff entregue na cópia, sem commit. [nao verificado]

### Decisões

| Decisão | Conferência |
|---|---|
| R-1 | Formulário único dentro da casa. `app/templates/colaboradores/regularizar.html:1-7` |
| R-2 | Envelope e juiz existente. `app/colaboradores/views.py:3320` |
| R-3 | Confirmação com nome e dias registrados. `app/colaboradores/views.py:3342-3344` |
| R-4 | Recusa com motivo e campos preenchidos. `app/colaboradores/views.py:3340-3341` |
| R-5 | Captura de data ou hora inválida nas linhas com dia. `app/colaboradores/views.py:3327-3335` |
| R-6 | Permissão e resposta 403 preservadas. `app/colaboradores/views.py:3316-3317` |

### Discordâncias pontuais

- O teste simula como origem o endereço do Painel parcial, que serve uma página sem menu. A gaveta real é aberta por `fetch` a partir da página que a contém. `app/chamados/tests/test_regularizacao_criar_view.py:65`, `app/colaboradores/views.py:3057`, `app/templates/core/_drawer_generico.html:30`.
- A conferência da preservação do envelope usa `assertIn`, que também aceita uma string vazia. A igualdade seria a prova adequada. `app/chamados/tests/test_regularizacao_criar_view.py:106`.

Preservei ambas as linhas conforme a ordem de aplicar a troca literal.

### Teto

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | **39** | 40 |
| Testes | **58** | 70 | [nao verificado]

Contagem conferida, incluindo as oito linhas do template novo.

### RED e mutantes

- `test_RED_abre_e_volta_sempre_dentro_da_casa` — voltar a servir o parcial isolado ou restaurar o redirecionamento fixo ao Painel. `app/chamados/tests/test_regularizacao_criar_view.py:62`.
- `test_RED_recusa_fica_na_pagina_com_o_que_foi_digitado` — descartar os campos na recusa ou retirar o tratamento de `ValueError`. `app/chamados/tests/test_regularizacao_criar_view.py:80`.

Execução dos RED, dos 14 mutantes, da suíte e da conferência visual: [nao verificado]. A certificação permanece com a sessão. [nao verificado]

## 01/01 21:36 · sessao b3fdc95e6426 · - · - · origem=Ronald (tmux)

Nenhuma obra independente elegível entre relógio, vigia e órfãs.

- **2898–2899:** o relógio ainda é relido em caminhos internos. O teto registrado caiu para 39, mas o impacto em pessoas e dias permanece [nao medido]. A consulta ao histórico identifica exposição, sem provar dano. `app/ponto/tests/test_cadastro_futuro_c5e.py:386`, `app/colaboradores/services/vinculo.py:848`.
- **2900:** o vigia continua procurando órfãs pelo dia civil. A correção precisa preservar as sobras realmente civis e respeitar o dia do turno. ESPERA PALAVRA. `app/ponto/services/vigia_pareador_celula.py:111`, `app/escala/utils.py:1996`, `app/docs/CORTES.md:3750`.
- **2909:** a exclusão ainda permite `SET_NULL` sem limpar necessariamente o DNA. O dado de 13/11 registra zero órfãs dessa classe. ESPERA PALAVRA, mantendo o portão do ESPELHO-VERDADE, e `!` para mudança de vínculo. `app/escala/models.py:1989`, `app/colaboradores/services/vinculo.py:1313`, `app/docs/CORTES.md:3701`.

As consultas somente leitura e referências detalhadas foram encaminhadas ao agente principal.

## 01/01 21:33 · sessao deaaa71cb841 · O280 · leitura · origem=Code

RESUMO: achado | proximo: A — manter x_7 e fechar a conta das horas normais na última volta | onde: app/ponto/calculador/ajustes_semanais.py:158

**1. MESMA CLASSE? Não.**

- x_1: “A conta do horista só ocorre quando conservado”. Erro na publicação de uma perda decidida. `ajustes_semanais.py:146-160`.
- x_2: “O cálculo aritmético ignora a edição humana”. Erro na classificação do repouso. `cadastro.py:69`.
- A classe atual é **publicar dúvida onde a perda já determina zero**. `ajustes_semanais.py:146-158`.

**2. LEI.** Sim. D-6 determina a perda e D-9 estabelece a fórmula do descanso conservado. A Lei 605, art. 6, fundamenta também o zero devido no regime antigo. O vínculo misto e a fórmula indisponível não impedem o zero quando a perda está decidida. `app/docs/CORTES.md:4989,4999`, `test_inventario_ausencia.py:35-51`, `test_inventario_folha.py:241-253`.

**3. DECISÃO A.** O corte autoriza a construção dentro do teto. Impacto financeiro declarado zero. Incidência do defeito por competência [nao verificado]. `CLAUDE.md:228-233`, `app/docs/CORTES.md:4987,5004-5005`. Contagem informada de x_7: 74/66, conferência independente [nao verificado].

**4. Censo completo das 72 combinações**, agrupando os três vínculos em cada célula.

Legenda: `N` = None. `B/P` = base/espera calculadas. `F1(v)` = divisão antiga, inclusive dúvida do feriado editado. `F2(v)` = v/6. Ambas devolvem zero se `sobra(v)` for zero. `H` = fórmula do horista. `G` = causas acumuladas da semana, faltas, cadastro e HE pendente. `J` = causa específica do horista. `I` = causa do feriado editado, quando aplicável. `S` = causa da escala excluída. `ajustes_semanais.py:132-161`.

Cada saída representa **(reflexo, pendente; horista [todo, nenhum, misto]; causa)**. Base zero está incluída na base conhecida. Base `None` somente sai na exclusão. `ajustes_semanais.py:133,142`.

| Descanso | Repousos | Base conhecida | Base `None` | Regra |
|---|---|---|---|---|
| Conservado | 1 | F1(B),F1(P); N,N,N; G+I+[J,–,J] | Impossível | D-4/9 conforme, ressalva D-4 abaixo. `ajustes_semanais.py:150-160` |
| Conservado | 2 | F2(B),F2(P); H,N,N; G+[–,–,J] | Impossível | D-3/9, ressalva numérica em H. `ajustes_semanais.py:149-160` |
| Conservado | Ausente | Impossível | Impossível | D-2. `ajustes_semanais.py:145-146` |
| Perdido | 1 | 0,0; 0,N,0; G | Impossível | D-6 conforme x_7. `ajustes_semanais.py:146-148` |
| Perdido | 2 | 0,0; 0,N,0; G | Impossível | D-6 conforme x_7. `ajustes_semanais.py:146-148` |
| Perdido | Ausente | 0,0; 0,N,0; G | Impossível | D-7 conforme x_7. `ajustes_semanais.py:140-148` |
| Nulo | 1 | N,N; N,N,N; G | Impossível | D-7 conforme. `ajustes_semanais.py:145-148` |
| Nulo | 2 | N,N; N,N,N; G | Impossível | D-7 conforme. `ajustes_semanais.py:145-148` |
| Nulo | Ausente | N,N; N,N,N; G | Impossível | D-2/7 conforme. `ajustes_semanais.py:140-148` |
| Fora | 1 | Impossível | N,N; N,N,N; S | D-8. `ajustes_semanais.py:132-134` |
| Fora | 2 | Impossível | N,N; N,N,N; S | D-8. `ajustes_semanais.py:132-134` |
| Fora | Ausente | Impossível | N,N; N,N,N; S | D-8. `ajustes_semanais.py:132-134` |

A classe da perda termina com x_7. Restam estas divergências no censo.

- Conservado, dois repousos, todo horista. Falta aplicar D-12 a H. Em x_7, substituir o cálculo por `max(0,sobra(s.trabalho,max(s.excedente,base+espera)))/6`, preservando a condição. Mesmo número de linhas. `ajustes_semanais.py:158`, `pontualidade.py:73`.
- Fora, qualquer repouso ou vínculo. SDF misto recebe causa de SDF puro. Em `ajustes_semanais.py:24`, substituir por `return ('SDF: parcela fixa' if all(c.sdf for c in cs if c and c.vinculo) else 'SDF misto com escala semanal') if any(c and c.sdf for c in cs) else None`.
- Conservado, um repouso, feriado editado e extras positivas. Permanece o caso reduzido por x_3. A origem da célula é ambígua. `cadastro.py:69`, `celula.py:799-808,1465-1469`.
- Na bateria de x_7, estender o laço da perda a repousos `(1,2,None)` e aos mapas `js` e `js|{6:FOLGA}`, na mesma linha. `test_v3_ajustes_semanais.py:231-232`.

**5. SEMANA VAZIA E RESTOS.**

- Vazia, todo horista, dois repousos. `(0−0)/6 = 0`, correto. `ajustes_semanais.py:63,94-105,158`.
- Negativo por representação numérica. Trabalho noturno de 77 segundos pode produzir trabalho legal de `1.4666666666666666` contra cota de `1.4666666666666668`. H fica negativo. `noturno.py:76-77`, `he_diaria.py:121-125`, `ajustes_semanais.py:86,158`.
- Resto positivo. Trabalho de 120 minutos e meio segundo, extras de 120 minutos, produz H de 1/12 de segundo. D-12 pede zero. `ajustes_semanais.py:158`, `pontualidade.py:73`.
- Negativo material também é aceito pela expressão se as extras superarem o trabalho. Exemplo aritmético 60−61. Alcance desse estado pela cadeia real [nao verificado]. A troca acima elimina ambos os negativos e o resto inferior a um segundo. `ajustes_semanais.py:158`.

## 01/01 21:25 · sessao 5f28ca9cec1e · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: provar e corrigir a perda do descanso do horista | onde: app/ponto/calculador/ajustes_semanais.py:147

**BLOQUEIO**

- D-9. O cadastro permite intermitente por `tipo_base`, mesmo com ciclo 6x1. Existe teste dessa combinação com cadastro persistido. `test_feriado_um_juiz_porta.py:29-34,364-384`, `regras.py:386-387`. [nao verificado]
- Semana de dois repousos, cinco dias de 480 minutos trabalhados e falta decidida na quinta. Descanso calculável de 2.400/6 = 400 minutos, integralmente perdido. Esperado **zero**. Sai `perdido`, reflexo zero e `horista=None`. A conta do horista só ocorre quando conservado. `ajustes_semanais.py:146-158`, `app/docs/CORTES.md:4989`.
- Incidência em produção e execução desse caso [nao verificado].

**CONTRATO**

- D-1. Cumpre. Nove campos, competência herdada, uma resposta por semana. Teste repete com mapas invertidos. `ajustes_semanais.py:16,129,161-162`, `test_v3_ajustes_semanais.py:53-54`. [nao verificado]
- D-2. Cumpre. Domingo escolhe a fórmula. Cadastro indisponível deixa resposta nula. `ajustes_semanais.py:137-146`, `test_v3_ajustes_semanais.py:213`.
- D-3. Cumpre. 120/6 = 20. `ajustes_semanais.py:149-155`, `test_v3_ajustes_semanais.py:201-202`.
- D-4. Cura anterior conferida. 120×2/5 = 48. Feriado parado, 120×1/5 = 24. Editado ambíguo, reflexo nulo. `cadastro.py:69`, `ajustes_semanais.py:151-155`, `test_v3_ajustes_semanais.py:203`.
- D-5. Gabaritos simples corretos. 60 diários + 120 semanais = 180, reflexo 30. Composição das pendências já encaminhada à 11a. `ajustes_semanais.py:118-144`, `test_v3_ajustes_semanais.py:219-223`.
- D-6. Falta, suspensão e duas faltas produzem uma perda semanal. Reflexo zero. Atraso de seis minutos conserva. `ajustes_semanais.py:135-147`, `test_v3_ajustes_semanais.py:204-207`.
- D-7. Sumiço e turno aberto conservam base conhecida de 120, com descanso e reflexo nulos. Falta decidida prevalece. `ajustes_semanais.py:145-147`, `test_v3_ajustes_semanais.py:207-211`.
- D-8. SDF e ciclos excluídos com causa. `ajustes_semanais.py:19-24,132-134`, `test_v3_ajustes_semanais.py:226-227`.
- D-9. Gabaritos conservados corretos. 2.400/6 = 400 e (2.700−180)/6 = 420. Perda do horista bloqueia conforme acima. `ajustes_semanais.py:156-160`, `test_v3_ajustes_semanais.py:228-232`.
- D-10. Semana vazia conservada, reflexo zero. `ajustes_semanais.py:145-155`, `test_v3_ajustes_semanais.py:210`.
- D-11. Uma resposta adicional por semana, identificada pelo ID. `diff_calculador.py:116-117`, `test_s5b_porta_unica.py:68-91`.
- D-12. Resta a FAMILIA abaixo. `ajustes_semanais.py:119,141,144`.

**ORIGEM, ESPERA E BASE**

- Origem correta nos dois ramos. 120/6 = 20, 120×2/5 = 48. Falta na quinta produz zero em ambos. `test_v3_ajustes_semanais.py:201-205`, `ajustes_semanais.py:146-155`, `motor_calculo_v2.py:3964-3989`.
- Pendência isolada comum de 120 dá 20. Pendência própria de folga ou feriado fica fora. `ajustes_semanais.py:118-144`, `he_diaria.py:88-102`.
- Juntas, deslocando as pendências pelos dias da semana, cinco jornadas de 528, mais 60 comuns e 240 de rubricas próprias: (420−240)/6 = 30. A autorização integral dá (60+120)/6 = 30. `ajustes_semanais.py:94-105,118-144`.
- Contracaso já destinado à 11a. Segunda com 120 pendentes, sexta recusada e sábado previsto de 60 pendentes. Excedente 180. Publica `max(60,120)/6 = 20`. Autorizando as pendências, (120+60)/6 = 30. `ajustes_semanais.py:98-105,144`.
- F12 correto. Dobra de 300 excluída, 150×2/5 = 60. Feriado parado, 150×2/4 = 75. Norma nova, 150/6 = 25. `test_v3_ajustes_semanais.py:215-218`.
- Intervalo indenizado excluído. 2.580−2.520−60 = zero semanal. `ajustes_semanais.py:31-40,95`, `test_v3_ajustes_semanais.py:130-133`.

**DIVISÃO ANTIGA E VIRADA**

- As duas portas ambíguas chegam a `origem='editada'`, `trabalha=False`. Ambas produzem `repouso=None`. `ponto/portas/celula.py:799-808,969-971,1465-1469`, `cadastro.py:69`.
- Folga fixa, marcada e editada em dia comum continuam repouso. Feriado que suprimiu trabalho, gerado ou sem célula, fica fora. `escala/models.py:1094-1120,1598-1609,1655-1660`, `test_v3_cadastro_por_dia.py:120-122`.
- Motivo publicado pelo comando. Semana sem extras e com essa única ambiguidade devolve zero sem causa adicional. `ajustes_semanais.py:154-155,161`, `diff_calculador.py:116-117`. [nao verificado]
- Dia trabalhado e folga trabalhada dividem. Feriado parado em dia previsto fica fora. Domingo originalmente de folga conta. Abono integral em dia previsto fica fora dos dois lados, 120×2/4 = 60. `ajustes_semanais.py:151-155`, `test_v3_ajustes_semanais.py:203,208-209`.
- Admissão e desligamento respeitados pelo filtro. Admissão no meio da semana, 120/4 = 30. `lavratura_dia.py:45-47`, `test_v3_ajustes_semanais.py:212`.
- Campo novo sem consulta adicional. Folgas e feriados chegam carregados. `cadastro.py:21-22,34-45,69`, `escala/models.py:1569-1577,1687-1692`.
- Virada preserva seleção, ordem e composição das linhas diárias. Faltas e abonos carregados desde `lo`. `diff_calculador.py:85-105`, `pontualidade.py:22-68`, `lavratura_dia.py:45-47`.
- `_fora_da_semana` preserva classificação e precedência anteriores. `ajustes_semanais.py:19-24,59-62`, `x_1_peca.patch`.
- Selo captura chamadas diretas e apelidos encadeados. Atribuição anotada escapa. `test_s5b_porta_unica.py:68-100,685-707`.
- Teto informado como **75/75 produto e 66/66 teste**. `x_7_construtor.md:9-19`. Numstat independente [nao verificado], pois a cópia não contém `.git`. [nao verificado]
- Placar fornecido registra 28 defeitos plantados capturados. `x_5_placar.txt:4-32`. Execução independente e igualdade dos pagamentos reais [nao verificado].

**FILA — 7**

1. Mudança de repousos durante a semana. `ajustes_semanais.py:137`.
2. Ordem e competência de várias semanas. `test_v3_ajustes_semanais.py:195-197`.
3. Teste mascara a entrega incorreta dos fatos pelo comando. `test_v3_ajustes_semanais.py:50-54`. [nao verificado]
4. Apelido por atribuição anotada. `test_s5b_porta_unica.py:703-706`.
5. Causa específica de SDF misto. `ajustes_semanais.py:24`.
6. Gabaritos adicionais de férias, afastamento, desligamento, perda pela fórmula antiga e feriado editado sem extras. `test_v3_ajustes_semanais.py:203-213`.

**FAMILIA**

7. Comparações diretas de restos inferiores a um segundo, já encaminhadas à 11a. `ajustes_semanais.py:119,141,144`, `pontualidade.py:73`.

## 01/01 21:25 · sessao c02fcfc671da · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar RED, mutantes e suíte | onde: app/colaboradores/views.py:1174

Troca aplicada integralmente, com os seis hashes de destino iguais aos do anexo. Concordo com todas as linhas. [nao verificado]

- **V-1:** gaveta e ficha consultam `batidas_apuraveis` sem janela. `views.py:1174`, `services/detalhe.py:50`.
- **V-2:** login carregado junto com o colaborador. `views.py:1169,1238`.
- **V-3:** aplicativo julgado por `canal_de_push`, preservando a data da PWA. `views.py:1173,1239`, `painel_colaborador.html:150-152`.
- **V-4:** pendente mensal preservado. `app/core/juizes.py:910-911`.
- **V-5:** censo reduzido de 142 para 141 legítimos. `bin/esmeril_batida_censo_de_hoje.txt:4,66`.

**Teto conferido pelo `git diff --numstat HEAD`.**

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto, incluindo registro e censo | 15 | 15 |
| Teste | 24 | 35 | [nao verificado]

**RED e mutantes.** O teste em `app/colaboradores/tests/test_gaveta_da_ficha.py:94-112` cobra login real, aplicativo nativo, PWA ativa, rejeição de assinatura inativa e token vazio, data e total de batidas. Os mutantes correspondentes retiram esses dados ou restauram a contagem crua.

Limite da prova por leitura: restaurar isoladamente a janela 2000–2100 não derrubaria esse caso, cujas batidas são de 2026. `test_gaveta_da_ficha.py:101-114`.

Vincular continua considerando somente PWA (`views.py:120-122`). Quantidade de pessoas afetadas: [nao verificado].

Sintaxe Python e `git diff --check` conferidos. RED, mutantes executados, suíte e prova visual: [nao verificado]. A certificação cabe à sessão. [nao verificado]

Nenhum commit realizado. [nao verificado]

## 01/01 21:22 · sessao 33e86997306c · ENTRADA-LOTE67-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255-283

**ENTRADA-LOTE67-0101 — 01/01/2027**

O anexo foi lido pelo texto fornecido. Na cópia, as 15 linhas do BACKLOG estão deslocadas em −1. Identidade do commit [nao verificado]. Nenhum arquivo gravado, teste executado ou acesso à produção. [nao verificado]

**Critério comum:** menos de 10 pessoas sem dinheiro errado exportado vai à saída existente. Cadastro e batida têm tratamento administrativo. Teto de construção independente deste lote: zero voltas. CLAUDE.md:255-283; app/docs/LEIS.md:124.

### Leitura por item

- **2852 — G2.** Medida concluída em 06/11, 09:2x: 46 casos, 12 para admin, 2 em obras existentes, 32 sem obra. Dos 8 G2, 3 BATIDA, 2 CADASTRO, 3 sem dia. Erro atual [nao verificado]. app/docs/RELATO-ARQUIVO.md:47703-47718.
- **2853 — Empresa 1.** Em 06/11, 09:2x, uma pessoa e 19 dias acusados indevidamente. Hoje o vigia exclui empresa sem `em_rollout`, conforme corte LU2-07 de 16/11. Cruza livro dos toques se alterar o vigia. app/chamados/services/vigia_fio.py:284-295; app/docs/CORTES.md:941.
- **2856 — G1.** Medida de 06/11: cinco casos conferidos, 12/12 datas retentoras com porta, zero defeito. Exemplo registrado: 21/10 retido por 29/10, que oferecia cobrança de cadastro. Horário [nao verificado]. app/docs/RELATO-ARQUIVO.md:47694-47702.
- **2857.1 — Projeção futura.** Correta. Em 19/12, dezembro 0 e janeiro 69 pessoas/2.139 dias. O código permite projeção e invalida quando muda o insumo. Janeiro hoje pode ser competência corrente. app/docs/BACKLOG.md:2856; app/ponto/services/ausencia.py:223-252.
- **2857.2 — Segundo escritor.** Já corrigido. O comando chama a porta que invalida e rederiva. Exemplo hipotético: licença de três dias lançada em 19/12 às 09h ganha fim em 21/12 e invalida a projeção atingida. [nao medido]. app/ponto/management/commands/curar_ausencia_sem_fim.py:29-50; app/ponto/services/ausencia.py:2033-2046.
- **2857.3 — Predicado parcial.** Ainda aparece em quatro sítios, usando o mesmo juiz. Atestado integral de 480 minutos e parcial de 479 minutos têm tratamentos distintos previstos no teste. Dano [nao medido]. Cruza o motor novo em app/ponto/calculador/alimentacao.py:629. app/ponto/services/efeito_ausencia.py:48-55; app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:71-116.
- **2857.4/5 — DIFF.** Ainda exclui resultados indisponíveis e competências guardadas. Alcance [nao medido]. Pertence ao motor novo, no próprio `diff_calculador.py`. Competência 06 sem medida. app/ponto/management/commands/diff_calculador.py:141-197,602-625.
- **2860 — F3.** Rejulgar o mês na transição True→False e reatar somente pai na fila já pousaram em 05/11, 17:5x. Medida anterior: 20 pais/61 dias, 13 silenciados destinados à lista. F4 e conteúdo dos oito itens do opus [nao verificado]. Cruza `vigiar_fio_morto.py`; mudança de escala/vínculo ou exportada exige `!`. app/escala/folgas.py:365-388,570-622; app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54-91; app/docs/RELATO-ARQUIVO.md:55289-55296.
- **2863 — Crons.** Marca retirada. O comando atual lê `timezone.localdate()` na borda. Desapareceu a dependência do relógio importado dos testes. Medida de pessoas/dias inaplicável. app/core/management/commands/crons.py:19-22,41-55; app/docs/BACKLOG.md:891.
- **2866 — Funil.** Em 05/11, 18:2x, 91 procedentes, 30 já cobertos, quatro não verificáveis, 226 não conferidos. Zero bloqueava a fila 1. Cinco itens de S1 tocavam `motor_calculo_v2.py`; F-150 tocava exportada 09. Casos individuais e impacto atual [nao verificado]. app/docs/RELATO-ARQUIVO.md:55325-55331.
- **2867 — G3/G4.** Em 06/11, 19 casos: quatro ESTRUTURA, dois CADASTRO, cinco BATIDA, oito sem dia. Exemplo 16/10: irregular retido com porta de validação; 15/10: irregular, dono BATIDA. Hora [nao verificado]. Um estrutural coberto pelo FIO, três resíduos fechados. app/docs/RELATO-ARQUIVO.md:55475-55493; app/docs/BACKLOG.md:2857.
- **2869.1 — Corrida de férias.** Possível entre períodos aquisitivos distintos. Exemplo hipotético: 02/01 às 09h, duas remarcações concorrentes de dez dias para 20–29/01; podem sobrepor, deveriam impedir a segunda. Em 19/12, 18:43: zero sobreposições em 109 pessoas. app/ferias/services.py:636-658,723-748; app/docs/RELATO.md:7033-7036.
- **2869.2/3 — Órfãs e erro 500.** Já há contador de órfãs e tratamento de `ValidationError`. Em 13/12: 54 pessoas/59 dias sem origem válida e duas pessoas/cinco dias sem ausência correspondente. Lista ao DP. A recusa hoje tem mensagem própria. app/ferias/services.py:135-165; app/ferias/views.py:741-752; app/docs/BACKLOG.md:767.
- **2869.4 — Trilha.** Ainda falta na remarcação. Exemplo hipotético: 02/01 às 09h, remarca dez dias sem registrar edição; a lei exige trilha. [nao medido]. app/ferias/views.py:741-757; CLAUDE.md:27.
- **2869.5/6/7 — Relógio, confirmação, selo.** Relógio misto persiste: se host UTC, 31/12 às 22h local pode retornar 01/01. Confirmação herdada é comportamento intencional testado. Selo AST foi ampliado. Ocorrências reais [nao verificado]. app/ferias/services.py:381,703,743-746; app/ferias/tests/test_remarcar_limpa_janela_f346.py:107-118,150-233.
- F-346 não abriu na entrada de 19/12. Cruza HAIKU em `app/ferias/services.py`, chamado por app/core/intake.py:32-35 e app/core/views_ia.py:746; livro em `vigiar_fio_morto.py:283-286`; PIRÂMIDE pelos juízes de férias em app/core/juizes.py:282-291. app/docs/RELATO.md:7036.
- **2873.1/2 — Toast.** Produto já distingue 200 de 201 caracteres. Exemplo hipotético em 01/01, 10h: HTTP 400 com 200 caracteres exibe corpo, 201 exibe HTTP 400. O selo ainda carece de bordas. O ramo cru `metodo` permanece, mas `require_POST` antecede. [nao medido]. app/templates/core/_dialogo.html:61-74; app/core/tests/test_toast_le_o_motivo.py:25-43; app/escala/views_wizard.py:169-185.
- **2877 — Competência antiga.** Absorvida pela E4CAL-L1-P1. Registro histórico de 02/11, 22:01–22:07: 35.435 status nulos passaram a zero, sem alteração dos demais campos. Hoje dia encerrado, sem lavra, retorna corretamente `sem_certidao`, sem cobrança. app/docs/RELATO-ARQUIVO.md:48100; app/ponto/status_dia.py:298-306; app/relatorios/furos.py:150-153.
- **2878 — Forma.** O homônimo antigo ainda existe, mas o caminho de produção lê `faltas_na_ata` e a autoridade que exclui lâmpada pendente. A métrica classifica preenchimento, contando fatos; a referência histórica de linha ficou velha. Dano atual [nao medido]. app/relatorios/furos.py:39-63; app/ponto/services/lastro.py:120-147; app/inteligencia/calculadores.py:60-70; app/docs/LEIS.md:139.
- **2884 — Dormentes.** Matriz realizada em 04/11: 3.016 registros, 1.332 cutucadas, zero erros registrados. Fase 2 absorvida pelo BACKFILL-UNICO. Sobra sem fato novo destinada a quarentena e arquivo; exportada segue sua guarda. app/docs/RELATO-ARQUIVO.md:47992; app/docs/BACKLOG.md:1115; app/docs/LEIS.md:147.
- **2888 — Faixa.** Campo continua ausente. Juiz recusa tipo desconhecido e há lista administrativa. Em 19/12: novembro 124/304, dezembro 93/148, janeiro [nao medido]. Exemplo hipotético: tipo cadastrado em 12/12 às 09h sem faixa provoca recusa nomeada. Cruza PIRÂMIDE e aparência, pela ficha de tipo. Exige migration e `!`. app/ponto/models.py:582-615; app/ponto/precedencia.py:104-109,309-330; app/docs/BACKLOG.md:2887.
- **2889 — Efeito sem catálogo.** Risco ainda existe. Exemplo hipotético em 12/12 às 09h: treinamento de 480 minutos cadastrado como desconta; após falha de leitura fria, catálogo congelado devolve abona, podendo justificar os 480 minutos indevidamente. Ocorrência real [nao verificado]. Cruza HAIKU e PIRÂMIDE pelos leitores do catálogo. app/ponto/catalogo/ausencias.py:103,240-286; app/core/intake.py:359-373; app/core/juizes.py:1561; app/ponto/management/commands/vigiar_ausencia.py:174-205.

### Sondas de leitura para dezembro/2026 e janeiro/2027 — propostas, não executadas

Em todas, repetir para `(m,a)=(12,2026),(1,2027)`. `ini,fim=janela_fechamento(m,a,e)` por empresa; `C(S)=(len({c for c,d in S}),len(set(S)))`, onde `S` contém pares pessoa/dia. app/ponto/janelas.py:22-33,66-69.

- **2852/2867:** `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem CSV. Conta divergências pelo dono real. Reconstrução exata dos grupos históricos G2/G3/G4 [nao verificado]. app/ponto/management/commands/e6_oraculo.py:294-393.
- **2853:** `C((r[1],r[2]) for r in censo_alcance(empresas=[1],agora=agora,competencia=(m,a),limite=10**9)['alcance_dias'] if r[4]=='sem_porta' and r[6]=='sem_pergunta_viva')`. app/chamados/services/vigia_fio.py:526-542,560-564,685-703.
- **2856:** obter `dias_que_seguram(e,m,a,hoje=hoje)['dias']`; para cada pessoa retida, consultar `CelulaDia.objects.filter(colaborador_id=cid,data__range=(ini,fim),status_dia__in=('ok','folga')).exclude(data__in=datas_retencao)`. Contar pares e conferir portas pelo censo anterior. app/folha/fora_da_folha.py:131-187; app/escala/models.py:1978-1982,2115.
- **2857.1:** para cada `f` em `FechamentoMensal.objects.filter(mes=m,ano=a,derivado_em__isnull=False)`, contar `(f.colaborador_id,d)` em sua janela. Separar competência futura pelo início posterior à referência. app/ponto/models.py:410-415,469.
- **2857.2/3:** contar candidatas `Ausencia.objects.filter(dias_corridos__gt=1,data_fim__isnull=True).exclude(status='rejeitada').exclude(tipo__in=set(CAT.EM_ABERTO_VIVOS)|{'ferias'})`, expandindo o intervalo e recortando a janela. Para parciais, ler `ausencias_do_periodo(c,ini,fim,para='folha')` e selecionar `a.tipo in Ausencia.TIPOS_PAGOS and cobre_parte_do_dia(a)`. app/ponto/models.py:690-699,753-774; app/ponto/turnos.py:2745,2807-2824.
- **2857.4/5:** obter IDs de `FechamentoMensal.objects.filter(mes=m,ano=a)`; por ID, `diff_calculador --mes m --ano a --colab ID --pares-da-autoridade --periodos-do-fechamento`, sem CSV. Separar recusados, falhas e dias comparados. Universo exato dos dias omitidos [nao verificado]. app/ponto/management/commands/diff_calculador.py:33-67,165-186,548-554,602-625.
- **2860:** nas competências abertas fora de `competencias_a_lavrar(e,hoje)`, contar pares devolvidos por `dias_folga_nao_definida_sem_porta(e,ini,fim,hoje,agora=agora)` e verificar reata pelo comando em DRY. app/escala/services/cadastro_realidade.py:492-499; app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:97-109.
- **2869.1/2:** consultar `AgendamentoFerias.objects.filter(periodo_aquisitivo__colaborador__empresa=e,status__in=STATUS_QUE_ESPELHAM,data_inicio__lte=fim,data_fim__gte=ini)`. Expandir intervalos recortados, contar pares com multiplicidade maior que um. Para órfãs, usar `ferias_espelho_x_agendamento()` e recortar seus pares por janela. app/ferias/models.py:120,311-331; app/ferias/services.py:135-165.
- **2869.4/5/6:** `LogAuditoria.objects.filter(modelo='AgendamentoFerias',acao='editar',criado_em__date__range=(ini,fim))` mede trilhas existentes. Agendamentos confirmados: `qs.filter(confirmacao='confirmado',confirmado_em__isnull=False)`. Datas de início/fim na virada são candidatas ao relógio misto. Remarcações sem trilha, hora de leitura e erros HTTP históricos [nao verificado]. app/core/models.py:349-371; app/ferias/models.py:314-331.
- **2877/2878:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),status_dia__isnull=True,veredito__isnull=False)`. Contar pares que o `status_dos_dias_lavrados` responde como `sem_certidao`. Para lâmpadas pendentes, sonda sobre `ata` usando `marcos_apagados` da autoridade. app/escala/models.py:2069-2077,2115; app/ponto/services/lastro.py:120-147; app/ponto/status_dia.py:224-306.
- **2884:** selecionar `PerguntaDisputa.objects.filter(conversa=False,colaborador__empresa=e)`, recortar pelo dia de `_dia_de_turno_da_pergunta(p)`, verificar `pergunta_viva(p,agora=agora)` e agrupar pais terminais de `chamado_que_lista(p)` por `recusa_da_reabertura()[0]`. app/chamados/models.py:1424-1470,3038-3063; app/chamados/juizes.py:373-377,963; app/chamados/services/fio.py:100-119.
- **2888:** `C(recusas_de_faixa((c.pk,d) for c in universo_da_competencia(m,a) for d in dias_da_janela_de(c)))`. app/ponto/precedencia.py:309-330; app/ponto/services/fechamento.py:511.
- **2889:** comparar `dict(TipoAusencia.objects.filter(ativo=True).values_list('codigo','efeito'))` com `{k:v[0] for k,v in CAT.CATALOGO.items()}`. Contar pares cobertos por tipos divergentes via `cobertura_ausencia_periodo(...,para='folha')` e ausências parciais. Mede exposição, ocorrência da falha [nao verificado]. app/ponto/models.py:582-614; app/ponto/turnos.py:3001-3024.
- **2863/2866/2869.3/7/2873:** relógio de importação, pareceres agregados, lacunas de teste e respostas HTTP não têm consulta histórica individual demonstrada nos modelos. Sonda mínima: fonte, teste dirigido e registros de resposta quando disponíveis. [nao medido]. [nao verificado]

### Cortes que exigem palavra

- **FAIXA-NO-CADASTRO:** MANHA-1211 autorizou registro, execução pendente mesmo após o contrato 20. Texto específico no CORTES [nao verificado]. CONGELA-O-20 continua exigindo corte para ampliação. **Autoriza criar o campo de faixa e semear a migration pelo mapa vigente?** app/docs/RELATO.md:19562-19568; app/docs/CORTES.md:877.
- **ESMERIL-V2:** desde 29/12, primeiro passo exclusivamente de leitura. Cada construção adicional aguarda palavra. **Autoriza tratar as bordas do toast e retirar o homônimo sem leitor numa fatia do ESMERIL?** app/docs/CORTES.md:3751,3769.
- **BACKFILL-UNICO:** registrado para a fila 1 antes de cair o último horizonte; o alcance retroativo ocorre uma vez. **Autoriza abrir a fatia dos dormentes quando chegar a vez do BACKFILL-UNICO?** app/docs/BACKLOG.md:1115; app/docs/CORTES.md:869.

### Fecho

| BACKLOG anexo | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2852 | G2 | FECHAR | Medida concluída | app/docs/BACKLOG.md:2851 |
| 2853 | Empresa 1 | JA FAZ | Vigia respeita operação | app/chamados/services/vigia_fio.py:294 |
| 2856 | G1 | FECHAR | Retentoras com porta | app/docs/RELATO-ARQUIVO.md:47694 |
| 2857 | Projeção | JA FAZ | Projeção autorizada e invalidável | app/ponto/services/ausencia.py:223 |
| 2857 | Segundo escritor | JA FAZ | Comando usa porta | app/ponto/services/ausencia.py:2033 |
| 2857 | Parcial | FECHAR | Mesmo juiz, dano não medido | app/ponto/services/efeito_ausencia.py:48 |
| 2857 | DIFF | FATIA DE motor novo | Instrumento da dona | app/ponto/management/commands/diff_calculador.py:602 |
| 2857 | Comp. 06 | FECHAR | Sem medida nem caso demonstrado | app/docs/BACKLOG.md:2856 |
| 2860 | Rejulgar | JA FAZ | Transição rejulga mês | app/escala/folgas.py:570 |
| 2860 | Reatar | JA FAZ | Porta restringe aos pais na fila | app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54 |
| 2860 | F4 e opus 1–8 | FECHAR | Dano atual não demonstrado | app/docs/BACKLOG.md:2859 |
| 2863 | Relógio, import e docs | FECHAR | Marca retirada | app/core/management/commands/crons.py:41 |
| 2866 | Procedentes | FECHAR | Triagem agregada sem origem individual | app/docs/RELATO-ARQUIVO.md:55325 |
| 2867 | G3/G4 | FECHAR | Medida e destinos concluídos | app/docs/BACKLOG.md:2866 |
| 2869 | Corrida | FECHAR | Zero sobreposições medidas | app/docs/RELATO.md:7036 |
| 2869 | Órfãs | LISTA AO DP | Contador existente | app/docs/BACKLOG.md:767 |
| 2869 | ValidationError | JA FAZ | Recusa tratada | app/ferias/views.py:741 |
| 2869 | Trilha | FECHAR | Sem dano medido | app/ferias/views.py:741 |
| 2869 | Relógio | FECHAR | Ocorrência não demonstrada | app/ferias/services.py:703 |
| 2869 | Confirmação | JA FAZ | Preservação testada | app/ferias/services.py:743 |
| 2869 | Selo AST | FECHAR | Sem dano medido | app/ferias/tests/test_remarcar_limpa_janela_f346.py:150 |
| 2873 | Bordas do selo | ESPERA PALAVRA | ESMERIL aguarda liberação específica | app/docs/CORTES.md:3751 |
| 2873 | Texto cru | FECHAR | Ramo protegido pelo decorador | app/escala/views_wizard.py:169 |
| 2877 | Competência antiga | JA FAZ | Absorvida pela E4CAL-L1-P1 | app/docs/BACKLOG.md:2876 |
| 2878 | Homônimo | ESPERA PALAVRA | Limpeza registrada no ESMERIL | app/docs/LEIS.md:139 |
| 2878 | Métrica e referência | FECHAR | Métrica lê fatos; referência histórica | app/inteligencia/calculadores.py:60 |
| 2884 | Matriz | FECHAR | Medida entregue | app/docs/RELATO-ARQUIVO.md:47992 |
| 2884 | Cura dos becos | ESPERA PALAVRA | Absorvida pelo BACKFILL-UNICO | app/docs/BACKLOG.md:1115 |
| 2888 | Faixa | ESPERA PALAVRA | Lista administrativa; migration pendente de aval | app/docs/RELATO.md:19562 |
| 2889 | Fallback | FECHAR | Exposição possível, dano real não medido | app/ponto/catalogo/ausencias.py:283 |

**Nenhuma obra independente abre.** Sem pedido de construtor neste lote. CLAUDE.md:260-283.

## 01/01 21:21 · sessao 6a3fe538f75b · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: confirmados os três defeitos da gaveta e a página solta | proximo: RED do item (10), seguido do item (8) | onde: app/colaboradores/views.py:1171, app/colaboradores/views.py:1233, app/colaboradores/views.py:3349

## PEÇA 1 — A gaveta da ficha

**1. Origem dos dados errados**

- Login lê `colab_user.username`. PWA / App lê `push_sub` e `push_sub.criado_em`. Último acesso lê `colab_user.last_login`. `app/templates/colaboradores/partials/painel_colaborador.html:130-162`
- A view deixa os dois primeiros objetos fora do contexto. O template cai sempre nos estados negativos. `app/colaboradores/views.py:1233-1254`
- A mesma gaveta atende Colaboradores, Postos, Benefícios, Gestão da Folha, Retrato e Raio-X. `app/templates/colaboradores/partials/_lista_tabela.html:17`, `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/folha/_gestao_lista.html:36`, `app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_retrato_raiox.html:68`

**2. A fonte que já existe**

- Login é a relação `Colaborador.usuario`, facultativa, com `auth.User`. O Vincular e a Gestão de Usuários já exibem essa conta. `app/colaboradores/models.py:353`, `app/colaboradores/views.py:336`, `app/templates/colaboradores/gestao_usuarios.html:47`
- A ficha completa consultada não apresenta um campo de login explícito. `app/templates/colaboradores/detalhe.html:1-191`
- Instalado tem autoridade em `canal_de_push`: token FCM não vazio ou assinatura Web Push ativa. Assinatura inativa e token só de espaços ficam fora. `app/core/canal.py:19-30`, `app/core/tests/test_canal_de_push.py:31-47`
- Acrescentar `usuario` ao `select_related`, buscar uma única vez a assinatura ativa mais recente e alimentar `canal_de_push` com o resultado dessa busca. Mostrar a data da assinatura quando disponível. Para FCM sem assinatura, mostrar Instalado. `app/colaboradores/views.py:335`, `app/colaboradores/views.py:1166`, `app/core/canal.py:19`
- `no_app` responde pelas perguntas e mensagens pendentes. Sua projeção continua sendo chamada uma vez, conforme os selos existentes. `app/chamados/services/pergunta_no_app.py:154-172`, `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:46-58`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:213-225`

**3. Total de batidas**

- Hoje: `total_batidas = Batida.objects.filter(colaborador=colab).count()`. `app/colaboradores/views.py:1171`
- A ficha conta `batidas_apuraveis`, entre 2000 e 2100 UTC, excluindo as retratadas. `app/colaboradores/services/detalhe.py:46-54`, `app/ponto/turnos.py:3126-3159`
- Extrair desse serviço uma função que devolva o mesmo queryset. A ficha usa o queryset para total e GPS. A gaveta usa seu `.count()`. Preservar exatamente a janela existente. `app/colaboradores/services/detalhe.py:49-54`
- O total da ficha alimenta ainda a barra superior e o contexto do detalhe. O da gaveta alimenta o cabeçalho comum. `app/colaboradores/services/detalhe.py:121`, `app/colaboradores/services/detalhe.py:152`, `app/templates/colaboradores/partials/painel_colaborador.html:8`
- `batidas_mes` também consulta o universo cru, mas não encontrei consumidor de produção desse contexto. Seu recorte mensal fica fora desta cura. `app/colaboradores/views.py:1174-1178`, `app/colaboradores/views.py:1249`
- O caso informado de 328 contra 323 é compatível com cinco batidas retratadas. As cinco não foram conferidas em produção. [nao verificado]

**4. Censo e guardas**

- Retirar exatamente a linha de `bin/esmeril_batida_censo_de_hoje.txt:66`:
  `colaboradores/views.py:947  em painel_colaborador()  nao e modulo de apuracao`
- A linha 67 corresponde à outra leitura crua. Atualizar o subtotal de legítimos pela retirada da primeira. `bin/esmeril_batida_censo_de_hoje.txt:4`, `bin/esmeril_batida_censo_de_hoje.txt:67`
- O selo `bin/tests/test_esmeril_batida_censo.sh:38-64` vigia o crescimento de escritas, leituras cruas em apuração e órfãos.
- Atenção ao registro em `app/core/juizes.py:910-911`. A impressão literal desaparecerá. Reancorar em `batidas_mes`, preservando o pendente mensal e ajustando seu motivo. A guarda exige que toda impressão registrada exista. `app/core/tests/test_contract_juiz_tela.py:33-38`
- Preservar os selos de total, GPS, mapa cru e projeção do aplicativo. `app/colaboradores/tests/test_detalhe_total_apuravel.py:48-58`, `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:46-72`

**5. RED e três defeitos plantados**

- Em `test_gaveta_da_ficha.py`, trocar a injeção artificial de login e push pela criação dos registros reais. Hoje o HTML positivo é fabricado no próprio teste. `app/colaboradores/tests/test_gaveta_da_ficha.py:110-114`
- Conferir pela porta real uma pessoa com login e FCM, uma com login e PWA ativa e outra sem nenhum dos dois.
- Criar duas batidas válidas e uma retratada. Exigir total 2 no cabeçalho da gaveta e na ficha, pela mesma pessoa. `app/colaboradores/tests/test_detalhe_total_apuravel.py:33-50`
- Plantar separadamente três defeitos: omitir `colab_user`, considerar apenas PWA e voltar à contagem crua. Cada um precisa derrubar o teste por asserção. `CLAUDE.md:22-24` [nao verificado]

**6. Só registrar — Vincular**

- A pílula Aplicativo usa login, onboarding e presença em `colabs_com_push`, conjunto formado exclusivamente por assinaturas PWA ativas. `app/colaboradores/views.py:61-72`, `app/colaboradores/views.py:118-120`, `app/colaboradores/views.py:130-139`
- Consulta proposta para medir pessoas afetadas:
  - Universo: `Colaborador.objects.filter(situacao='ativo')`.
  - Obter `web = com_webpush(ids)` uma vez.
  - Contar pessoas fora de `web` para as quais `canal_de_push(c, com_webpush=web)` é verdadeiro.
  - Dentro desse grupo, contar aquelas com `usuario_id` e `onboarding_completo`, que passariam de Parcial para OK. `app/core/canal.py:12-30`, `app/colaboradores/views.py:65-72`
- Contagem efetiva de pessoas em produção: [nao verificado].

## PEÇA 2 — A regularização

**7. As três entradas**

| Entrada | Caminho atual |
|---|---|
| Cadastro x realidade | Link GET direto para `/colaboradores/colab/<cid>/regularizar/`. `app/escala/services/cadastro_realidade.py:906`, `app/templates/escala/cadastro_x_realidade.html:31` |
| Diagnóstico da escala | Publica a ação Corrigir tipo com o mesmo endereço, devolvido pela API do diagnóstico. `app/ponto/services/diagnostico_escala.py:221-224`, `app/api/views_mensageria.py:2025-2027` |
| Painel Situacional | O Painel carrega por HTMX. A linha abre a gaveta por `abrirDrawer`, que faz GET por `fetch`. A gaveta revela o formulário embutido, cujo envio é POST normal. `app/templates/colaboradores/partials/botao_painel_situacional.html:33`, `app/templates/core/_drawer_generico.html:29`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:20-24`, `app/templates/colaboradores/partials/_form_regularizar.html:2` |

Todas as saídas atuais da view:

| Condição | Resposta atual |
|---|---|
| Sem autenticação | Desvio de `login_required`. `app/colaboradores/views.py:3307` |
| Sem permissão | 403, texto simples. `app/colaboradores/views.py:3317-3318` |
| Pessoa inexistente | 404. `app/colaboradores/views.py:3319` |
| Categoria inválida | 400, perde o formulário. `app/colaboradores/views.py:3322-3324` |
| Data ou hora inválida | `ValueError` sem tratamento, caminho de erro 500. `app/colaboradores/views.py:3337-3339` |
| Nenhum item | 400, texto simples. `app/colaboradores/views.py:3341-3342` |
| Vínculo encerrado | 400 com o motivo. `app/colaboradores/views.py:3346-3348` |
| Gravado | 302 para o Painel Situacional, que é um parcial sem menu. `app/colaboradores/views.py:3349`, `app/colaboradores/views.py:3057` |
| GET autorizado | Formulário isolado, sem menu. `app/colaboradores/views.py:3350-3353` |

**8. Desenho proposto**

- Criar uma página mínima que estenda `base_tpl` e inclua o formulário existente. A casa já escolhe a casca adequada por esse contexto. `app/core/context_processors.py:200-216`
- O formulário compartilhado leva um campo oculto `contexto_volta`, capturado na abertura com `envelope_volta`, `herdar=True` e `da_pagina_pai=True`. Padrão `/`, o Início. `app/core/templatetags/nav_extras.py:60-73`, `app/core/urls.py:21`
- Na gaveta, conservar a abertura interna e o POST normal. A origem é a página que contém o Painel. O parcial do Painel jamais deve ser o destino fixo após gravar. `app/templates/core/dashboard2.html:19-24`, `app/templates/colaboradores/partials/botao_painel_situacional.html:28-37`
- Na recusa, renderizar a página com motivo, categoria, observação e todas as linhas digitadas. Preservar inclusive os valores inválidos em campos que os permitam exibir. `app/core/respostas.py:123-140`, `app/core/respostas.py:195-207`
- Capturar `ValueError` da conversão de data e hora e devolver pela mesma resposta de recusa. `app/colaboradores/views.py:3337-3339`
- Ao gravar, usar `resposta_acao` com `volta_padrao` apontando ao Início, mensagem com número de itens registrados e indicação de confirmação pendente. A casa já entrega a mensagem após redirecionamento. `app/core/respostas.py:178-192`, `app/templates/base.html:328`
- O escritor existente cria regularização, itens e chamado numa transação. A regularização nasce aguardando confirmação. `app/chamados/services/regularizacao_ext.py:234-260`, `app/chamados/models.py:5518`
- Usar `recusas=()` na resposta de validação para evitar introduzir uma nova gravação de recusa crítica. `app/core/respostas.py:164-171`

**9. A entrada de `ponto/`**

É possível cumprir sem tocar esse caminho. O diagnóstico já entrega o endereço publicado correto. Sua visita GET passa a receber a página completa pela alteração na view de Colaboradores. `app/ponto/services/diagnostico_escala.py:43`, `app/ponto/services/diagnostico_escala.py:222`, `app/colaboradores/urls.py:97`

A autoridade `destino_volta` valida o destino interno, aceita a origem da página pai e preserva filtros. Origem ausente ou externa deve resultar no Início. O contexto real de navegação do consumidor do diagnóstico não foi observado. `app/core/respostas.py:51-118`

**10. Os testes existentes** [nao verificado]

- `test_regularizacao_criar_view.py:34-51` prova categoria, chamado, dois itens e permissão. Aceita 200 ou 302 no sucesso e 302 ou 403 no bloqueio. A nova volta 302 é compatível.
- `app/chamados/tests/test_bug138_regularizacao_pela_porta.py:41-69` prova chamado no fio, clique duplo e nota da recusa pela outra porta de regularização. Não exige destino nem código HTTP específico.
- `app/core/tests/test_selo_volta_ao_contexto.py:332-347` reserva a leitura do Referer a `destino_volta`. O teste de diagnóstico em `:555-588` preserva origem e filtros dos links de chamado.
- Transferir `colab_regularizar` de `_PENDENTES_HTTP` para `_MIGRADAS`. O censo continua com 75 identidades e a saída passa pela autoridade. `app/core/tests/test_selo_volta_ao_contexto.py:56-71`, `app/core/tests/test_selo_volta_ao_contexto.py:638-663`
- `app/escala/tests/test_o261_v_fase_na_lista.py:192-203` exige o endereço exato da regularização para o dia de dono BATIDA. Preservá-lo.
- `app/colaboradores/tests/test_j2_politica_dp.py:50-57` exige que a permissão continue barrando o perfil indevido.
- Nenhuma incompatibilidade identificada com essas asserções. Execução dos testes após a cura: [nao verificado]. [nao verificado]

**11. RED e quatro defeitos plantados**

- Ampliar `app/chamados/tests/test_regularizacao_criar_view.py:34` com abertura das três entradas, página com menu, sucesso com destino e mensagem, origem externa ou ausente, recusas preservando os campos, data inválida e hora inválida.
- Exigir zero regularizações novas em cada recusa. Confirmar o gravado pelo objeto real já usado no teste. `app/chamados/tests/test_regularizacao_criar_view.py:39-51`
- Plantar separadamente: servir o parcial isolado, redirecionar ao Painel solto, perder os valores na recusa e retirar o tratamento de `ValueError`. `app/colaboradores/views.py:3324-3353`

**Estimativa de tamanho por arquivo** — [nao verificado] até existir o diff.

| Peça | Arquivo | Linhas acrescentadas previstas |
|---|---|---:|
| 1 | `services/detalhe.py` | 6 |
| 1 | `views.py` | 7 |
| 1 | `painel_colaborador.html` | 2 |
| 1 | `test_gaveta_da_ficha.py` | 30–35 |
| 1 | `core/juizes.py` e censo | 2 + 1 |
| 2 | `views.py` | 24 |
| 2 | `regularizar.html` | 5 |
| 2 | `_form_regularizar.html` | 10 |
| 2 | `services/drawer.py` | 1 |
| 2 | `test_regularizacao_criar_view.py` | 55–65 |
| 2 | `test_selo_volta_ao_contexto.py` | 2 |

Peça 1 estima 15 linhas de produto mais três de registro e censo. Caso estas também contem no teto, será preciso reduzir três linhas antes de pousar. Peça 2 estima 40 de produto e até 67 de teste. [nao verificado] [nao verificado]

As duas são **mão dupla** pelos caminhos propostos, sem alteração em `ponto/` ou `folha/`. `CLAUDE.md:162-177`, `bin/mao_unica.py:233-251`

Conferência visual nas duas cascas, a 1920 e 1366, com mouse e teclado, integra o Pronto informado. A prova nas duas cascas consta também de `.claude/skills/front-ui/SKILL.md:15-18`.

**12. Perguntas de lei**

Zero. As autoridades existentes resolvem os dois desenhos. `app/core/canal.py:19`, `app/colaboradores/services/detalhe.py:49`, `app/core/respostas.py:80`

Nenhum arquivo alterado nesta leitura. Nenhuma consulta ao banco ou teste executado. [nao verificado]

## 01/01 21:21 · sessao c480dcb57f46 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: registrar o aval | onde: app/docs/CORTES.md:5141
a) Nenhuma divergência encontrada nas regras conferidas.
A aprovação responde ao aviso previsto no corte anterior (app/docs/CORTES.md:5141).
A busca de Postos por acento continua somente registrada (app/docs/CORTES.md:5133).
b) O registro descrito cumpre o Pronto e respeita o Proibido, conforme o anexo fornecido [nao verificado na cópia].
O rito anterior permanece válido (app/docs/CORTES.md:5136-5137).
Observação 1 — Dispensa literal do leitor compatível com CLAUDE.md:239-242.
Observação 2 — AVISO das 20:47 e os dois avais posteriores de 01/01 [nao verificado].
Observação 3 — Subida c76 e estado do comboio c77 [nao verificado].

## 01/01 21:21 · sessao 727a3c331884 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: a Central já tem o recorte necessário; falta compartilhar a escolha e transportar o recorte da própria aba | proximo: RED da sessão e dos três caminhos | onde: app/chamados/views.py:850

# Dossiê — CENTRAL-DE-ACAO-LISTA-F5

Escopo dos itens (1) a (7) de x_1_aval.txt, com as emendas dos dois avais anteriores. Sem escrita nesta leitura. O hash informado não pôde ser confirmado por Git, pois a cópia não contém `.git` [nao verificado].

## 1. Como é hoje

- A Central tem Supervisor entre Praça e Urgência. O campo é `f-supervisor`, parâmetro `supervisor_id`, com Todos (`''`), Sem supervisor (`sem`) e nomes em ordem alfabética. app/templates/core/_filtro_campos.html:33; app/chamados/views.py:877.
- O posto considerado é o da ficha da pessoa. Sem posto, posto inativo ou sem dono entra em Sem supervisor. Valor torto ou supervisor sem postos produz lista vazia. app/chamados/services/painel.py:114; app/colaboradores/services/estrutura.py:242,260.
- Valor ausente das opções aparece como Supervisor fora da lista. A página cheia monta as opções; a resposta parcial devolve a lista. app/chamados/views.py:873,881.
- A Central começa em Todos. Resolver e Uniformes ainda não têm esse campo. app/chamados/views.py:864; app/templates/chamados/resolver.html:38; app/colaboradores/views_uniformes.py:96.

**Funções a reaproveitar**

| Função | Local |
|---|---|
| `donos_dos_postos(postos_ids)` | app/colaboradores/services/estrutura.py:242 |
| `recorte_supervisor(valor)` → postos e subconsulta de pessoas | app/colaboradores/services/estrutura.py:260 |
| `postos_e_donos(postos_ids=None)` | app/core/views_supervisao_campo.py:24 |
| `supervisores(linhas, *, com_equipe=False, com_situacao=True)` | app/core/views_supervisao_campo.py:56 |
| `ler(dados, leitor=None)` e `aplicar(linhas, filtro, leitor=None, estados_do_valor=None)` | app/core/filtro.py:74,171 |
| `montar_qs_filtrado(f_urgencia='', f_q='', f_colab='', f_empresa='', f_praca='', f_supervisor='', *, leve=False, recorte=None)` | app/chamados/services/painel.py:114 |

A lista de opções deve continuar incluindo pessoas com conta Campo ativa, mesmo sem posto, e donos de postos sem essa conta. Usar `supervisores` com `com_situacao=False`. app/core/views_supervisao_campo.py:56,86.

## 2. Sessão

- Proposta de função comum `supervisor_da_tela(request, *, link_externo=False)` em `app/core/filtro.py:74`. Chave única `supervisor_escolhido`. Decisão de implementação [nao verificado].
- Ordem de leitura: casca app mantém comportamento atual; supervisor explícito no pedido prevalece, inclusive vazio; link externo direcionado sem supervisor abre em Todos; abertura comum sem supervisor lê a sessão. x_1_aval.txt:5,8.
- Gravar somente na porta da lista, após verificar a permissão existente, quando receber `X-Supervisor-Escolha: 1` com o valor explícito. O campo e o X são os dois emissores. A casa já usa cabeçalhos próprios em app/chamados/views.py:62 e app/templates/chamados/partials/_js_resolver_gaveta.html:113.
- Todos é `supervisor_id=`. Preservar valor cru, pois `cf.ler` descarta `todos` e espaços. Esses valores tortos devem continuar produzindo recorte vazio. app/core/filtro.py:84; app/colaboradores/services/estrutura.py:262.
- Casca nativa: usar `modo_app(request)`, inclusive na Central, que hoje estende diretamente `base.html`. Resolver e Uniformes usam `base_tpl`. app/core/utils.py:84; app/core/context_processors.py:200; app/templates/chamados/painel_gestao.html:1; app/templates/chamados/resolver.html:1; app/templates/colaboradores/uniformes/lista.html:1.
- O logout chama `django.contrib.auth.logout(request)` e redireciona ao login. A eliminação da chave pelo logout deve ser provada pelo teste, pois a implementação interna do Django não está na cópia. app/core/views.py:6,86.
- Motor de sessão DB, idade configurada de 18 horas em produção. Uma escrita de sessão por gesto efetivamente alterado é o orçamento esperado; SQL exato [nao verificado]. app/config/settings/base.py:144; app/config/settings/prod.py:49.
- Outros escritores da sessão: login e credenciais, entrada WebView, comunicados, IA, holerites e confirmação de batidas. app/core/signals.py:84; app/core/credenciais.py:540; app/core/views.py:1281; app/comunicados/views.py:158; app/core/views_ia.py:247,266; app/holerite/views.py:1267,1707; app/ponto/views.py:340; app/ponto/services/triagem_batida.py:496.
- Duas abas implicam concorrência sobre a mesma sessão. Provar que pedidos comuns não escrevem e que uma resposta demorada não restaura escolha antiga. Revisão final no Opus pelo critério de concorrência. CLAUDE.md:175; .claude/skills/cura-e-selos/SKILL.md:57.

## 3. Endereços dos pedidos

Na tabela, **explícito** significa transportar `supervisor_id=A`, `B`, `sem` ou `supervisor_id=` da própria tela. A marca de gravação fica reservada ao campo e ao X. x_1_aval.txt:7-8.

| Tela / pedido | Local | Leva hoje? | Mudança |
|---|---|---|---|
| Central, lista e troca de filtros | app/chamados/views.py:850; app/templates/chamados/painel_gestao.html:385 | Sim | Explícito; marcar mudança do campo |
| Central, pílulas, Mensagens e Equipe | app/chamados/services/painel.py:249,299 | Sim | Usar recorte efetivo |
| Central, paginação resumo/detalhada | app/templates/chamados/partials/_lista_resumo.html:12; app/templates/chamados/partials/_paginacao_chamados.html:6 | Sim | Manter explícito |
| Central, alternar resumo/detalhada | app/templates/chamados/painel_gestao.html:357 | Parcial | Conservar vazio ao montar URL |
| Central, placar automático e ETag | app/templates/chamados/painel_gestao.html:264; app/chamados/views.py:990 | Sim | Sem gravação de sessão |
| Central, fio e atualização após ato | app/templates/chamados/painel_gestao.html:465,498; app/chamados/views.py:1074 | Resumo sim | Transportar também na detalhada e retorno |
| Central, Cobrar TODOS prévia/envio | app/templates/chamados/painel_gestao.html:63; app/chamados/views_cobrar.py:154 | Sim | Preservar valor explícito e envelope |
| Central, arquivar lote | app/chamados/views_arquivar.py:113 | Sim | Preservar |
| Central, Arquivados e Validar em lote | app/chamados/views_arquivar.py:174; app/chamados/views_cobrar.py:456 | Não | Transportar contexto; universos próprios atuais |
| Central, atos individuais por ID | app/templates/chamados/partials/_lista_chamados.html:115; app/templates/chamados/painel_gestao.html:499 | Parcial | Recorte no retorno à lista |
| Resolver, lista, filtros, busca e atualização | app/templates/chamados/partials/_js_resolver.html:120,228 | Não | FormData e URL explícitos |
| Resolver, lados, motivos e Folha já entregue | app/chamados/views_resolver.py:286 | Não | Explícito nas pílulas e no endereço de destino |
| Resolver, página, período e anteriores | app/chamados/views_resolver.py:176,459 | Não | Incluir no recorte assinado |
| Resolver, gaveta e próxima pessoa | app/templates/chamados/resolver.html:116; app/templates/chamados/partials/_js_resolver.html:283,313 | Não | Reusar `busca` efetiva |
| Resolver, caso/dia/pergunta/HE decidida | app/templates/chamados/partials/_resolver_pessoa.html:9,25,41,54 | Não | Transportar na navegação interna |
| Resolver, conversa, calendário, atos e releitura | app/templates/chamados/partials/_resolver_pessoa.html:29,127,154,228; app/templates/chamados/partials/_js_resolver_gaveta.html:105 | Não | Contexto da gaveta no pedido e releitura |
| Resolver, Validar várias | app/chamados/views_resolver.py:347,384 | Não | Oferta assinada com recorte explícito |
| Resolver, Cobrar todos prévia/envio | app/chamados/views_resolver.py:416; app/chamados/views_cobrar.py:154 | Não | Filtros assinados com supervisor |
| Uniformes, lista/barra | app/colaboradores/views_uniformes.py:45,79 | Não | Mesmo filtro cumulativo |
| Uniformes, página e PDF | app/templates/colaboradores/uniformes/lista.html:40; app/colaboradores/views_uniformes.py:100 | Não | `base` inclui explícito |
| Uniformes, Abertos/Histórico/Pedir/Peças | app/colaboradores/views_uniformes.py:86 | Não | `extra` inclui explícito |
| Uniformes, gaveta e foto | app/templates/colaboradores/uniformes/lista.html:23; app/templates/colaboradores/uniformes/_gaveta.html:5 | Não | Contexto explícito |
| Uniformes, Separar/Entregar/Recusar | app/templates/colaboradores/uniformes/_gaveta.html:16,22; app/colaboradores/views_uniformes.py:140 | Não | Preservar na gravação e volta |
| Uniformes, buscar pessoa, tamanho, Pedir e Peças | app/templates/colaboradores/uniformes/_pedir.html:4,9,15; app/templates/colaboradores/uniformes/_pecas.html:4,6,18 | Não | GET/POST e retorno explícitos |

## 4. Links externos e ida e volta

- Central: `colab_id`, `chamado_id`, `pergunta_id`, `foco`, `pauta`, `q` e `_abrir_volta`. Geradores em app/chamados/services/tarefa_do_dia.py:925; app/folha/views.py:788; app/escala/services/cadastro_realidade.py:15; app/templates/ponto/espelho.html:251; app/templates/core/_painel_card.html:45; app/templates/core/_copiloto.html:566.
- Resolver: `pessoa`, `q`, `dia` legado e endereço direto da pessoa com `caso`, `pergunta`, `olhar`, `escala_admin`, `folha`. app/chamados/views_resolver.py:155,435,531; app/colaboradores/views.py:2289.
- Uniformes: `pedido` abre gaveta e `q` busca. A pílula do Painel gera `estado=pedido` e contexto de volta. app/colaboradores/views_uniformes.py:102,127; app/colaboradores/services/uniformes.py:257.
- Proposta de marca na URL `entre_centrais=1`. No botão Resolver, retirar `f-supervisor` do laço e apagar expressamente `volta.searchParams.delete('supervisor_id')`. Marcar os dois endereços, manter `history.replaceState` e os demais filtros atuais. app/templates/chamados/painel_gestao.html:597.
- Conservar a marca nos caminhos internos da Resolver e utilizá-la no Voltar à Central, inclusive com busca. Preservar o mecanismo existente de contexto externo. app/templates/chamados/resolver.html:26; app/core/templatetags/nav_extras.py:42; app/core/respostas.py:80.
- A seta do navegador recupera o endereço da Central sem supervisor. A casa já recarrega páginas restauradas pelo navegador. app/static/pwa.js:467; app/templates/base.html:20.
- A gaveta aberta pela Folha usa a competência própria, sem consultar escolha da sessão. app/chamados/views_resolver.py:538,550; app/templates/folha/_gestao_lista.html:35; app/templates/folha/_gestao_colunas.html:17.

## 5. Resolver — um único recorte

- Autoridade é o posto do caso, apresentado em `apresentar_linhas(casos, *, agora)`. app/chamados/services/resolver.py:59,292.
- Ponto único `no_recorte(casos, entradas, empresa='')` com leitor opcional de supervisor pelo mapa de donos. O mesmo aplicador da casa cruza os demais filtros. app/chamados/services/resolver.py:105; app/core/filtro.py:171.
- Vivo: aplicar antes do cálculo caro do dia e da classificação dos entregues. Lavrado: aplicar ao posto do caso adaptado, antes de separar entregues e vivos. app/chamados/services/resolver.py:151,182; app/chamados/services/resolver_lavrado.py:59,122,146.
- Repassar o mesmo mapa para apresentação, lista, gaveta e HE decidida. app/chamados/views_resolver.py:200,480,560,572; app/chamados/services/resolver.py:312; app/chamados/services/resolver_lavrado.py:182.
- `Validar várias` recebe a oferta das linhas já recortadas e confirma pelas referências assinadas. Manter a identidade e as permissões existentes. app/chamados/views_resolver.py:347,384.
- Cobrança: carregar os donos uma vez antes de `_ids_no_recorte`, passar esse mapa até `_cobrar_pessoa` e usar novamente na releitura sob trava de cada pessoa. app/chamados/views_cobrar.py:56,67,91,182,227.
- Prévia antiga: falta `supervisor_id` dentro de `entradas` nos dois envelopes assinados. Exigir presença inclusive quando vazio. Responder com o JSON existente, “Abra a prévia novamente.”, antes de selecionar ou enviar. app/chamados/views_resolver.py:416,455; app/chamados/views_cobrar.py:168,237.
- Manter o caminho curto de `_ids_no_recorte` para filtros efetivamente vazios, mesmo que o envelope contenha `supervisor_id=''`. app/chamados/views_cobrar.py:57.
- Parâmetros novos opcionais preservam os consumidores da Gestão de campo e da lavra. app/core/views_gestao_campo.py:81; app/chamados/services/lista_resolver_lavrada.py:145.

## 6. Uniformes

Usar o posto gravado no pedido, independentemente do posto atual da ficha. Aplicar supervisor também ao conjunto que alimenta a barra e ao PDF. app/colaboradores/views_uniformes.py:21,47,65,79; app/colaboradores/services/uniformes.py:231.

- O PDF deve receber o nome pelo mesmo mapa de opções e conservar os números do recorte. app/colaboradores/views_uniformes.py:55,65; app/core/relatorio_pdf.py:64.
- Preservar supervisor em `base` e no `extra` navegável, inclusive vazio. O `extra` do formulário continua sem duplicar o campo select. `_voltar` conserva a escolha ao reabrir pedido ou Peças. app/colaboradores/views_uniformes.py:77,96,127.
- Pílula Uniformes do Painel mantém sua contagem atual. Meus permanece fora. app/colaboradores/services/uniformes.py:255; app/colaboradores/views_uniformes.py:214.

## 7. Aviso e X

- Central, junto ao título, atualizar pelo `dataset` do recorte publicado pela lista após o swap. Uma escolha pendente ainda não deve alterar o aviso. app/templates/chamados/painel_gestao.html:13,311,337; app/chamados/tests/test_central_supervisor.py:63.
- Resolver, junto ao título da resposta reconciliada com a lista. app/templates/chamados/partials/_js_resolver.html:75.
- Uniformes, junto ao título, incluído na troca OOB. app/templates/colaboradores/uniformes/lista.html:7,9.
- O X esvazia o select e dispara sua mudança marcada. Sem supervisor apresenta “Vendo só: sem supervisor”. Todos esconde o aviso. O Limpar comum conserva supervisor. app/core/filtro.py:239,306; app/chamados/views_resolver.py:508; x_1_aval.txt:9.
- Opt-in no componente compartilhado e no aplicador. Usar `supervisor_id` cru. Retirar o chip duplicado do supervisor em Uniformes, mantendo seu nome no PDF. app/templates/core/_filtro_campos.html:33,90; app/templates/core/_filtro_ativos.html:15; app/core/filtro.py:37,252.
- LEIS-UI cobra mesmo universo de lista/contador/ação, filtro cumulativo, PDF padrão e mudança visual autorizada. app/docs/LEIS-UI.md:12,23,69,95,203.
- Contrato cobra opt-in, AND, X isolado, preservação do foco, OOB e zero consultas no aplicador. app/core/tests/test_contract_filtro_universal.py:110,148,216,290,331,350.

## 8. Consultas

Orçamento de SELECTs adicionais, estimado estaticamente [nao verificado]. O mapa é local ao pedido HTTP.

| Caminho | Aumento esperado |
|---|---|
| Central cheia | 0; eliminar a segunda leitura de donos com `recorte` já disponível |
| Central parcial, placar e cobrança | 0; já recortam supervisor |
| Resolver lista cheia | Até +3 (mapa, ligações Campo e contas); em lista não vazia, +2 |
| Resolver gaveta | 0 com casos; até +1 se precisar do mapa para recorte vazio |
| Resolver Cobrar | +1 com supervisor ativo por prévia/envio inteiro; 0 em Todos |
| Uniformes lista, barra e PDF | Até +4 fixos; um mapa atende tudo |
| Uniformes gravações | 0 consultas novas de supervisor; transportar valor no contexto |

Fontes: app/core/views_supervisao_campo.py:24,56; app/colaboradores/services/estrutura.py:242,465; app/chamados/services/painel.py:209; app/chamados/services/resolver.py:294.

Atenção ao perfil legado `supervisor_posto`: Uniformes já pode ler donos duas vezes pela autorização. Para cumprir uma leitura total na lista, repassar o mapa aos leitores existentes de visibilidade, conservando exatamente seus predicados. app/colaboradores/mixins.py:225,263; app/colaboradores/services/uniformes.py:60; app/colaboradores/tests/test_uniformes.py:230.

## 9. Censo de provas

**Seis exigidos pelo aval, mais a volta**

- app/chamados/tests/test_contract_filtros_painel.py:21,43,77 — nove campos, disparadores, placar e recorte efetivo.
- app/chamados/tests/test_central_supervisor.py:33,63,80,93 — combinações, inválido, ETag, custo, arquivar e navegador.
- app/chamados/tests/test_resolver_lista.py:119,187,360,416 — limpar, filtros, somas, autoridade e consultas; atualizar expectativa do mapa único.
- app/chamados/tests/test_resolver_cobrar_massa.py:100,145,317 — prévia, mudança de recorte, releitura sob trava, concorrência e reserva.
- app/colaboradores/tests/test_uniformes.py:230,254,327,371 — permissão, custo, PDF, barra e cascas.
- app/core/tests/test_contract_filtro_universal.py:36,110,148,232,350 — campo opcional e contrato compartilhado.
- app/chamados/tests/test_smoke_central_abre_resolver.py:56,85 — trocar exigência antiga por marca e retorno com escolha atual.
- app/chamados/tests/test_resolver_mais_portas.py:300,337,353 — manter URLs das portas, autoridade, contexto e retorno.

**Demais provas relacionadas localizadas**

- Central: app/chamados/tests/test_central_filtro.py:53,106; test_central_rapida.py:253; test_e5b_cobrar_massa.py:105,129; test_smoke_central_limpa.py:212,383; test_painel_gestao_caracterizacao.py:58,187; test_profile_placar_rodinha.py:81 — filtros, hashes, rede, contadores e custo.
- Selos Central: app/chamados/tests/test_selo_painel_oferece_cobrar.py:237,321; test_fila_validar_lote.py:417; test_contract_juiz_chamado.py:63; test_contract_origem_do_catalogo.py:50; test_badge_topo_coerente.py:61; test_aceite_placar_vivo.py:16; test_ui_fatia0.py:27; test_ui_fatia2_taxonomia.py:66 — portas, JS, rótulos, números e controles.
- Resolver: app/chamados/tests/test_resolver.py:147,196,364,612; test_resolver_lavrado.py:51,390; test_resolver_lavrado_leitura_pagina.py:94,184; test_resolver_gaveta.py:118,224; test_resolver_validacao_lote.py:88,363; test_resolver_atos.py:736; test_resolver_conversa.py:53; test_porta_chamado_e3.py:148 — equivalência, caso, HE, validação, autoridade e ausência de escrita indevida.
- Navegador Resolver: app/core/tests/test_smoke_resolver.py:358; test_smoke_resolver_lista.py:229,622; test_smoke_resolver_espera.py:117,251; test_smoke_resolver_proxima_guardada.py:101; test_smoke_resolver_portas.py:250; test_largura_cheia_campo_resolver.py:71 — navegação, gavetas, cache, rede e largura.
- Uniformes: app/colaboradores/tests/test_smoke_uniformes.py:111,175; test_smoke_uniformes_pessoa.py:29; test_uniformes_pessoa.py:52; test_chokepoint_cadastro_gate.py:92 — gravações, cascas, Meus e escritores.
- Selos compartilhados: app/core/tests/test_contract_busca.py:44; test_tripwire_contagem_de_pendencia.py:87; test_medida_turno_do_par.py:352,382; test_selo_volta_ao_contexto.py:349,689; test_tripwire_modo_app.py:50; test_modelo_da_casa.py:103; test_pilula_uma_medida.py:136; test_contract_template_bem_formado.py:162 — busca, autoridade, relógio, contexto, casca e estrutura.
- A contagem congelada de ligações inclui `montar_qs_filtrado → recorte_supervisor → donos_dos_postos → esta_desligado`, uma ligação em cada trecho. Registrar diferença somente se efetivamente mudar e conferir a guarda. app/core/juizes.py:2424,2434; app/core/tests/test_piramide_dos_juizes.py:59,137.

Exaustividade dos testes que chegam indiretamente a essas funções [nao verificado]. [nao verificado]

## 10. RED, Pronto e defeitos plantados

| Caso / entrada | Resposta e prova | Defeito a plantar |
|---|---|---|
| 1. Escolher A na Central; abrir as outras telas | Ambas em A; navegador, 1920/1366, mouse/teclado. x_1_aval.txt:4,23 | Ignorar sessão em uma tela |
| 2. Trocar para B na Resolver; Voltar e seta | Central em B mesmo com `q`; testar os dois caminhos. app/templates/chamados/painel_gestao.html:597 | Deixar A na URL de volta |
| 3. X; sair e entrar | Três telas em Todos; repetir para Sem supervisor. x_1_aval.txt:6,9 | Manter chave antiga |
| 4. A na Resolver, casos A/B/sem dono | Lista, motivos, entregues, próxima pessoa e Validar várias coerentes; vivo/lavrado/HE decidida. app/chamados/services/resolver.py:105 | Omitir o filtro na lavra |
| 5. Cobrar A, inclusive prévia antiga | Somente A; mudar posto entre prévia/envio; captura de envio e recusa da prévia antiga. app/chamados/views_cobrar.py:56,168 | Retirar recorte da releitura |
| 6. B guard

[truncado em 20000 de 23926 caracteres]

## 01/01 21:20 · sessao efd7522c2a33 · - · - · origem=Ronald (tmux)

- **2863 CRONS** — FECHAR. Marca retirada, borda usa `timezone.localdate()` e não importa testes. Sem medida individual aplicável. `app/core/management/commands/crons.py:41-55`, `app/docs/BACKLOG.md:891`.
- **2866 FUNIL** — FECHAR entrada agregada. Em 05/11 foram conferidos 91 procedentes, nenhum travava fila 1. Cinco itens de motor exigem `!`. Catálogo individual e impacto atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:55325-55331`.
- **2869 F-346** — Não abriu em 19/12, com zero sobreposições em 109 pessoas. Contador de órfãs e tratamento de `ValidationError` já existem. Corrida entre ciclos, trilha, relógio e lacunas de selo não têm dano atual provado. Confirmação preservada intencionalmente pelo teste existente. `app/docs/RELATO.md:7033-7036`, `app/ferias/services.py:135-165`, `app/ferias/views.py:741-757`, `app/ferias/test_remarcar_limpa_janela_f346.py:107-118`.
- **2873 TOAST** — Produto implementa fronteira de 200 caracteres. Selo ainda incompleto. Ramo `metodo` protegido previamente por `@require_POST`. ESPERA PALAVRA para fatia ESMERIL, conforme corte vigente. `app/templates/core/_dialogo.html:61-74`, `app/core/tests/test_toast_le_o_motivo.py:25-43`, `app/escala/views_wizard.py:168-185`, `app/docs/CORTES.md:3751`.

Consultas, exemplos e cruzamentos foram encaminhados ao agente principal. Nenhum desses itens abre obra independente.

_3209 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
