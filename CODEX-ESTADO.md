# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 18:01** · publicado em **13/12/2026 18:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 18:01 · sessao e8fd87ff8fb3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir o índice aos 138 IDs literais | onde: app/docs/LEIS.md:520

1. **A seta é facultativa para um corte que só aplica lei existente.** A lei viva, o aval e a fila cobram a linha do ID. O selo extrai o primeiro trecho entre crases, cobra cobertura e veta o mesmo ID nos dois blocos. O inventário e o hook de sítio leem a tabela de leis. Os geradores de cortes e do mapa leem `CORTES.json` e `core/juizes.py`, respectivamente. A publicação repassa o texto para raspagem. Nesses leitores, a seta só chega como texto ao leitor humano. `app/docs/LEIS.md:3`, `x_aval.txt:1`, `app/docs/BACKLOG.md:1193`, `bin/tests/test_leis_indice.sh:37–55`, `bin/gerar_inventario.py:231`, `app/folha/tests/_inventario_bateria.py:24`, `app/folha/tests/_inventario_bateria.py:139`, `bin/pre-push.sh:16`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/gerar_cortes.py:23–32`, `bin/gerar_mapa_juizes.py:15`, `bin/relato.sh:226–232`, `bin/raspar_publico.py:28–40`

2. **Falta é fila** quando só falta um atalho para a lei aplicável. **Sobra bloqueia** quando a volta introduz uma atribuição falsa. Uma seta para lei inaplicável manda o leitor à regra errada. Mesmo uma lei aplicável pode falsear a seção. `DST-L2-1800` manda o cartório consultar um juiz existente, mas aparece como se tivesse virado L-002. `CLAUDE.md:162–170`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:522`, `app/docs/CORTES.json:1991`

3. **REDUZIR ESCOPO, opção (i).** Custa retirar as 16 setas e perde atalhos, inclusive os corretos. A opção (ii) barateia a busca, mas perde remissões comprovadas pela tabela, como `E3-V10-QUAL-MAIN`, cuja frase não traz o número. **Continuar** com (iii) custa reaplicar e conferir as sete remissões pedidas e as seis retiradas, ainda preservando aplicações de lei sob “viraram lei”, como `LU-17`. **Redesenhar** custa mudar e provar outro formato ou selo. Os dois laudos repetiram um bloqueio no mesmo arquivo, e o formato mínimo já passa pelo leitor atual. `CLAUDE.md:212–218`, `x_verif_m7.md:1`, `x_verif_m8.md:1–7`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1652`, `app/docs/LEIS.md:151`, `bin/tests/test_leis_indice.sh:37–55`

4. **Regra exata.** Cada um dos 138 acréscimos fica como ``- `<ID literal>` ``, uma vez, sem seta. Dos 16 que perdem seta, cinco ficam em **“viraram lei”** por origem ou alteração expressa da regra: `E3-V10-QUAL-MAIN`, `END-L3-1800`, `CORTE-DESACOPLA-1135-TETO-4-CONSTRUTORES`, `E3-V10-COMPLEMENTO-L129` e `E3-V10-DEGRAU-DONO-E-PORTA`. Os outros 11 passam para **ATO**, junto aos 122 que já estão lá, na ordem do `CORTES.json`. Nenhuma linha ganha seta. O selo aceita ID puro em ambos os blocos. `app/docs/LEIS.md:90`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:397–581`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1525–1533`, `app/docs/CORTES.json:2230`, `x_diff_indice_contra_main.txt:5`, `bin/tests/test_leis_indice.sh:37–55`

5. **Próxima volta.** Cobrar os 138 IDs literais e únicos, a distribuição fechada de 133 em ATO e cinco em “viraram lei”, o diff restrito a essas entradas e os três selos verdes na main. Dispensar nova busca por remissões, seletores, resumos e sucessores. O selo do índice passou na cópia atual. A execução após a redução, a main e a produção ficam [nao verificado]. `x_aval.txt:1`, `bin/tests/test_leis_indice.sh:37–55`, `bin/tests/test_leis_indice.sh:92`, `x_verif_m8.md:11`

## 13/12 18:01 · sessao 5a8802467df7 · - · - · origem=Ronald (tmux)

**RC1-4 — OBRA, na TOLERANCIA-SEM-LEITOR.** O código tolera atraso e saída antecipada até 10 min por marca, cobra o delta integral acima disso e declara 20 min/dia sem consumidor. O teto efetivo de pontualidade é o da L-093, pelo previsto menos o realizado, enquanto HE tem régua própria de 10 min/dia. As condições de CxR da L-084 também permanecem na origem. `app/ponto/motor_calculo_v2.py:47-61`, `:2241-2263`, `:1319-1344`, `:3154-3156`; `app/docs/LEIS.md:113`, `:118`.

O corte posterior manda alimentar atraso e HE pela régua do sindicato com piso 5/10 e dia da jornada. O formulário e o escritor existem, mas `get_motor_cct` ainda deixa os valores fora do motor. As obras foram retomadas após devoluções e a matriz atribui o caso 13 à TOLERANCIA. O aval da deriva anterior mandou repetir o DIFF no Pronto. `app/docs/CORTES.md:537`; `app/docs/PROMPTS.md:3636`, `:3700`, `:3723`, `:3728`, `:3756`, `:3781`; `app/templates/core/config/sindicato_form.html:63`, `:68`; `app/core/views_config.py:274-285`; `app/core/regua_cct.py:352-374`, `:458-479`.

Censo direto dos pontos de cálculo e testemunhas: motor `:2470`, `:3368-3371`, `:3012`, `:3480`, `:3802`; calculador `app/ponto/calculador/regras.py:114`, `:274-285`, `:959`, `app/ponto/calculador/periodo.py:468`, `:839`; pintor `app/escala/utils.py:300-328` e `app/escala/services/leitor_celula.py:116`; retorno de intervalo `app/escala/regua_defesa.py:479-490`; promessa de desconto `app/chamados/rotulos.py:133-170`; envelope do lote do operador `app/chamados/services/validacao.py:1250-1267`; gravado `app/ponto/services/fechamento.py:1241-1242`; export `app/folha/export.py:400-416`, `:465-466`. Toca motor e calculador, que recebem os pares da mesma cadeia. `app/ponto/adaptador_motor.py:36-82` transporta os pares e intervalos, sem mudança direta proposta.

RED com 5/10 cadastrado: 5+5 isentos, 9 min em cada ponta inelegíveis à isenção de marca, 15 min de sobra autorizada com HE. Exercitar segunda régua 10/20, soma elegível que passa de 10 num dia partido, dia da jornada após meia-noite e fallback 5/10. Mutantes correspondentes: `>=5`, manter 10, manter teto HE próprio, ignorar Sindicato, agregar por par, usar `batida.date()` e fallback 10/20. Sonda da comp. 11 pela porta `recalcular_fechamento_mes` em leitura e sombra, mesmo lote e relógio, antes/depois por rubrica, dia da jornada e colab, com rubrica 8069, HE, CxR e hash do TXT. `app/docs/PROMPTS.md:3636`, `:3700`, `:3723`; `app/ponto/services/fechamento.py:627`, `:720`; `app/ponto/services/diff_frota.py:45-98`; `app/ponto/management/commands/diff_calculador.py:414-425`. Impacto e dinheiro exportado [nao verificado].

**RC1-5 — OBRA condicionada à sonda.** Ramo 480 comprovado pelo código e selo existente. `marcos=None` cai em `TipoEscala.marcos_do_dia`, e o juiz volta a descontar `hii/hfi` do template se `pausas_do_dia` da célula estiver vazia. Ramo 540 parcial: a mesma conta devolve o bruto se não tem `hii/hfi`, inclusive em modo duração com pausa positiva. A velha linha 2300 hoje retorna o mapa de alimentação. `app/docs/CORTES.md:538`; `app/escala/models.py:252-259`, `:335-354`, `:1263-1272`, `:1328-1347`; `app/escala/utils.py:2292-2300`, `:2417-2481`; `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:26-43`.

O wizard grava duração `0` explícita e o modelo tem default 60. O leitor de cadastro atual colapsa zero e ausência na resposta, e sua leitura normal de pausa simples pode usar o par escalar mesmo havendo override. A distinção congelada de duração, modo desconhecido e fixo existe em outro leitor. Preservar o piso do cadastro e a R4 do realizado. A L-024 exige uma fonte, a L-032 protege a pausa cadastrada. A saída numérica para turno com template realmente sem informação de pausa permanece [nao verificado]. `app/escala/services/cadastro_tipo.py:240-248`; `app/escala/models.py:98-109`, `:290-317`, `:594-607`; `app/ponto/juiz_batida.py:153-188`, `:407-427`; `app/escala/utils.py:2457-2465`; `app/docs/LEIS.md:71`, `:75`, `:82`; `CLAUDE.md:125-132`.

Censo direto do previsto: `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:539`, `app/escala/folgas.py:744`, `app/ponto/calculador/periodo.py:515`, `app/ponto/calculador/alimentacao.py:604`, `app/ponto/models.py:899`, `app/ponto/services/espelho.py:1191`, `:1318`, `app/ponto/motor_calculo_v2.py:1425`, `app/folha/export.py:1067`, `app/folha/porta_export.py:599`, `app/ponto/management/commands/e6_piso_autopsia.py:113`, `app/ponto/management/commands/diff_calculador.py:480`. Par do intervalo que o previsto já descontou `app/escala/utils.py:2358-2388` e seus consumidores `app/ponto/calculador/periodo.py:516`, `app/ponto/calculador/alimentacao.py:605`, `app/ponto/services/espelho.py:1194`, `app/ponto/motor_calculo_v2.py:1479-1507`, `:2051-2056`, `app/folha/porta_export.py:600`. Ele tem de continuar coerente com o previsto nos ramos tocados.

Escritores e projeções: DNA montado em `app/ponto/management/commands/gerar_celulas.py:73-112`, gravado pelas portas regenerar `app/ponto/portas/celula.py:319`, `:322`, `:342`, `:349`, editar `:726`, `:729`, restaurar foto `:940-942`, gerar/prencher `:1044`, `:1053`. Builder da grade `app/escala/utils.py:28-63`, `:1755-1787`, `:1954`, exceção intermitente `:2219-2227`, modo rollback `:1112-1138`, `:2245-2251`. Cartório lê builder `app/ponto/services/cartorio.py:1370`, escreve número na ATA `:763-774`, invoca lavra `:2183`; leitor prioriza ATA `app/escala/services/leitor_celula.py:525-551`; mensal e diário `app/ponto/services/fechamento.py:1292-1295`, `:1329`, `:1407`, `app/ponto/services/dia_pago.py:320`, `:428`, `:509-515`; folha `app/folha/export.py:329-338`, `:1176-1181`, `:1229`; tela, app e PDF `app/ponto/views.py:162`, `app/api/views.py:1305`, `app/relatorios/pdf_espelho.py:273`.

Medir por par colab/data as células existentes com marcos nulos ou ausentes, distinguindo os casos normais de folga do ramo após `eh_dia_trabalho`, e confrontar valor e fonte da pausa, juiz, ATA, mensal, DiaPago e TXT. `app/ponto/management/commands/gerar_celulas.py:80-93`; `app/escala/utils.py:2417-2481`; `app/docs/CORTES.md:538`. Após sonda, diff mínimo em `app/escala/utils.py` e no selo, fazendo juiz e par exporem a mesma dedução e o builder projetá-la sem mudar pareamento. RED: 08–17 + pausa template 12–13 = 480, zero explícito = 540, duração 60 registrada não autoriza 540, folga = 0, preservar DNA com pausa e exceção intermitente. Mutantes: apagar fallback, fixar 480, tratar duração positiva ou indefinição como zero, deixar o par reportar dedução diferente e contar folga. Motor e calculador são consumidores, e o adaptador é insumo indireto. Dinheiro exportado e números da sonda [nao verificado].

## 13/12 18:01 · sessao bdc00286271d · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir pais legados no gate da O168 e pautas do DP sem prazo | onde: app/chamados/models.py:729

As cinco linhas, na ordem do bloco OBRAS, são **O125, O143, O168-FILA-OPUS, O178 e O181**. Usei `ABERTA` ou `aberta` como estado da linha. O125 e O143 têm esse estado no BACKLOG da cópia, embora estejam ausentes do recorte anexado. A identidade Git da cópia, a execução dos REDs, o alcance atual em produção e o conteúdo dos TXTs entregues ficam **[nao verificado]**. `app/docs/BACKLOG.md:1361`, `app/docs/BACKLOG.md:1406`, `app/docs/BACKLOG.md:1592`, `app/docs/BACKLOG.md:1616`, `app/docs/BACKLOG.md:1626`, `app/docs/BACKLOG.md:1629`

## 1. O125 — R2-A-LISTA-TEM-DE-ALCANCAR

- **Já faz?** O vigia encontra furos lavrados de competências abertas, exclui dias já cobertos e distingue cobrança possível, supervisão sem push e vetos. O passivo chama `julgar_celula` e confere se nasceu chamado vivo. Para CADASTRO, a tela e o PDF usam `cadastro_realidade.lista()`. O vigia do fio lê a mesma lista e só considera entregue à mesa o **dia** explicitamente nomeado. As duas rotas existem. A entrega dos sete casos históricos permanece **[nao verificado]**. `app/ponto/services/furos_sem_cobranca.py:38`, `app/ponto/services/furos_sem_cobranca.py:82`, `app/ponto/services/furos_sem_cobranca.py:117`, `app/escala/views.py:535`, `app/escala/services/cadastro_realidade.py:1245`, `app/chamados/services/vigia_fio.py:192`
- **Quanto afeta?** O registro histórico aponta **sete colaboradores**, dois de BATIDA e cinco de CADASTRO. Dias distintos e alcance atual **[nao verificado]**. Sonda somente leitura, com o mesmo `hoje` e `agora`: extrair `medir(hoje)['itens']`, manter as portas cobraveis e cruzar com os dias de CADASTRO classificados por `InsumosDoDono.dono(dia)` que faltam em `dias_na_lista(lista(...))`. Publicar colaboradores, datas e pares distintos por classe. Para os casos históricos, recuperar primeiro os dias dos sete, que a linha não fornece. Dinheiro errado já exportado **[nao verificado]**. `app/docs/BACKLOG.md:1406`, `app/ponto/services/furos_sem_cobranca.py:108`, `app/ponto/management/commands/e6_oraculo.py:182`, `app/escala/services/cadastro_realidade.py:1245`, `app/folha/models.py:86`
- **Origem e lei.** CADASTRO cabe na lista existente. BATIDA segue o emissor existente, inclusive quando o resultado é supervisão sem push. Um aviso por colaborador sozinho deixaria o dia sem destino. A L-099 encaminha o dado ao admin e a L-061 manda ler a lavra. O comando de passivo exige autorização própria para escrita. `app/docs/LEIS.md:97`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1406`, `app/config/crons.py:1339`
- **Veredito — CADASTRO.** O recorte histórico cabe em encaminhamento pela lista e pelo chamado que já existem. Nenhum diff sustentado pelo número disponível. A sonda pode demonstrar uma lacuna estrutural maior. `CLAUDE.md:233`, `app/docs/BACKLOG.md:1406`, `app/ponto/services/furos_sem_cobranca.py:117`

## 2. O143 — Batida real em dia sem vínculo

- **Já faz?** `vinculo_do_dia` consulta a geradora dentro da vigência. O supra já identifica dia de trabalho sem vínculo válido, e o oráculo classifica a divergência como CADASTRO. A tela tem o C3, com o motivo “nenhum vínculo cobre os dias do período”, para competência **sem dia previsto**. Isso deixa de fora, pelo C3, quem tem outros dias previstos na mesma competência. Há também Pauta DP para passado sem turno, uma por colaborador, criada sem `prazo`. A cobertura integral do dia pela lista e pela Pauta com prazo **[nao verificado]**. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/ponto/supra_juiz.py:211`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/escala/services/previsto_cego.py:66`, `app/escala/services/cadastro_realidade.py:703`, `app/chamados/services/fabrica_da_celula.py:354`
- **Quanto afeta?** O caso registrado tem **20 batidas** depois do fim do vínculo de col882. A contagem é de batidas. Frota, datas e dinheiro errado já exportado **[nao verificado]**. Sonda: por empresa e competência, enumerar `batidas_apuraveis`, agrupar pelo `dia_das_batidas` e selecionar os pares cujo `vinculo_do_dia_carregado` retorna `None`. Cruzar com `dias_na_lista` e `pauta_cadastro_existente` e conferir o prazo da pauta encontrada. Divulgar totais distintos, inclusive a classe com outro dia previsto na competência. Para dinheiro, cruzar o par atingido com a lavra diária e as rubricas do TXT vigente. `app/docs/PROMPTS.md:600`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3036`, `app/escala/alimentacao.py:301`, `app/chamados/services/fabrica_da_celula.py:317`, `app/folha/models.py:86`
- **Origem e lei.** Cabe encaminhar para correção de cadastro com rótulo por data. Exemplo de texto: “Há batida apurável em 07/09 e nenhum vínculo cobre esse dia”. O corte já determina dono CADASTRO, lista e pauta com prazo. O prazo concreto fica **[nao verificado]**. O menor diff, se a sonda provar omissão recorrente, é alimentar a lista existente com o dia julgado e passar `prazo` pela porta da pauta. `app/docs/LEIS.md:124`, `app/docs/CORTES.md:446`, `app/docs/PROMPTS.md:602`, `app/escala/services/cadastro_realidade.py:1245`, `app/pautas/services.py:176`
- **Veredito — CADASTRO.** A causa prevista pelo corte é a falta de vínculo que cubra a data. A lacuna de entrega deve ser medida usando a autoridade do dia, inclusive em competências com cobertura parcial. `app/docs/BACKLOG.md:1592`, `app/docs/PROMPTS.md:602`, `CLAUDE.md:235`

## 3. O168-FILA-OPUS — Guarda de conversa no fechamento

- **Já faz?** `reconciliar` decide e grava no mesmo `atomic`. O gate consulta perguntas de origem e destino, mantém o pai aberto quando há resposta sem veredito e grava a nota correspondente no fio. **O item 1 permanece**: a guarda local retorna antes da consulta para pai legado com categoria diferente de `disputa_supervisao`. As demais guardas ainda podem impedir o fechamento desse pai. **O item 2 permanece como comportamento**: o CSF inclui dia trancado, e a porta da tranca encaminha respostas ao DP. **O item 3 foi superado no juiz**: texto sem instante fica fora da lista de respostas sem veredito e as portas de validar e recusar usam a mesma regra da resposta. **O item 4 ainda tem caminho**: após a retratação bem-sucedida, o Fix A chama a porta canônica que rejeita justificativas ligadas ao chamado. `app/chamados/models.py:669`, `app/chamados/models.py:714`, `app/chamados/models.py:727`, `app/chamados/models.py:756`, `app/ponto/supra_juiz.py:723`, `app/chamados/services/competencia_trancada.py:124`, `app/chamados/models.py:2048`, `app/chamados/services/validacao.py:776`, `app/chamados/services/validacao.py:989`, `app/chamados/reconciliador.py:647`
- **Restante da linha.** O contador do item 5 ainda existe e seu uso direto encontrado está no teste. A chamada indireta em produção fica **[nao verificado]**. O item 6 tem referência envelhecida no corte, enquanto o fluxo atual está explicado no serviço de desligamento. O item 7 tem registro do aval em `PROMPTS.md`, mas a incorporação do corte nominal em `CORTES.md` fica **[nao verificado]**. O item 8 já tem referência ao juiz em `JUIZES.md:118`. `app/chamados/juizes.py:2830`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:497`, `app/docs/CORTES.md:532`, `app/colaboradores/services/desligamento.py:213`, `app/docs/PROMPTS.md:2204`, `app/docs/JUIZES.md:118`
- **Quanto afeta?** O backlog registra quatro no ensaio antigo do item 2 e 345 candidatas no item 4. Colaboradores, dias afetados pelo **bypass** e rejeições efetivas pelo Fix A **[nao verificado]**. Sonda com instante fixo: para pais vivos legados ligados a disputa, cruzar `perguntas_que_seguram_csf(ch, agora=...)` com `ch.reconciliaria(agora=...)`. Contar o subconjunto com conversa pendente que passaria pelo gate e obter o dia pelo `dia_do_fato`. Para o item 2, cruzar o resultado com `dia_da_pergunta_trancado` e com a leitura de `competencia_trancada.medir`. Para o item 4, usar a decisão de `pode_executar_csf` e a seleção de justificativas da porta de rejeição, sem chamar o ato. Dinheiro errado já exportado **[nao verificado]**. `app/docs/BACKLOG.md:1616`, `app/chamados/models.py:686`, `app/chamados/juizes.py:90`, `app/ponto/supra_juiz.py:754`, `app/ponto/supra_juiz.py:777`, `app/chamados/services/competencia_trancada.py:124`, `app/chamados/reconciliador.py:662`
- **Origem, lei e censo do menor diff.** Aplicar a guarda pela relação real com a disputa, inclusive para categoria legada. O corte protege pai e destino quando há resposta sem veredito. L-130 define resposta pelo par instante e texto. Os leitores diretos do predicado de aplicabilidade são o próprio gate, a materialização e a retenção da retratação. O fechamento passa por `reconciliar` → `_gravar_estado`. A recusa escreve a nota pela porta existente. Arquivos da primeira fatia: `app/chamados/models.py` e `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py`. `app/docs/CORTES.md:532`, `app/docs/LEIS.md:153`, `app/chamados/models.py:679`, `app/chamados/models.py:731`, `app/chamados/models.py:748`, `app/chamados/services/materializacao.py:1477`, `app/chamados/reconciliador.py:454`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:250`
- **RED e mutantes.** Pai legado ligado à disputa, resposta com instante e texto, nenhum veredito → permanece aberto e registra a recusa. Mutante: restaurar o filtro de categoria. Mesmo caso com resposta validada → a conversa libera o gate. Mutante: segurar qualquer resposta com texto. Texto sem instante → fora da lista de conversas que seguram. Mutante: aceitar texto isolado. Resposta válida sem veredito em dia trancado → segue protegida e aparece no encaminhamento ao DP. Mutante: remover `ignorar_tranca=True` só do CSF. Para o Fix A, o controle é retratação recusada → justificativa segue pendente. Mutante: chamar a rejeição antes de conferir `fechou`. `app/docs/CORTES.md:532`, `app/docs/LEIS.md:153`, `app/chamados/models.py:756`, `app/ponto/supra_juiz.py:728`, `app/chamados/services/competencia_trancada.py:136`, `app/chamados/reconciliador.py:651`
- **Veredito — OBRA, condicionada à sonda.** O bypass demonstrável é na porta de fechamento. Um aviso deixaria a decisão igual. Os quatro casos antigos e as 345 candidatas não comprovam o alcance do bypass nem liberam sua entrada pelo limiar vigente. `app/chamados/models.py:727`, `app/docs/BACKLOG.md:1616`, `CLAUDE.md:233`

## 4. O178 — Pauta de CADASTRO ou BATIDA sem prazo ou leitura

- **Já faz?** A rota dos discordantes agrupa os dias de CADASTRO e BATIDA e abre pauta para o departamento `dp`. A chamada a `escrever` omite `prazo`. O DP tem leitor na aba Pautas, com lista e contador de não lidas. Só o destinatário marca leitura. O contador existente de atrasadas exclui prazo nulo. O defeito demonstrável é a pauta automática sem prazo, invisível ao contador de atraso. `app/ponto/services/pautas_dos_discordantes.py:38`, `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:201`, `app/pautas/views.py:29`, `app/pautas/services.py:227`, `app/pautas/services.py:382`, `app/templates/core/_copiloto.html:360`
- **Quanto afeta?** O backlog registra **sete pautas de col882** sem leitura, conclusão ou prazo e **759 pautas abertas de 957** no total histórico. O segundo número inclui outras classes. Colaboradores, dias e dinheiro errado já exportado **[nao verificado]**. Sonda: rodar `dias_sem_fio` e `alvo_da_apuracao` por competência e cruzar as chaves com `Pauta.objects.vivas()` usando o marcador e o destino do produtor. Contar separadamente alvo sem pauta, pauta sem prazo, pauta sem leitura e pauta vencida sem leitura. Usar `datas` do alvo para contar dias. Pautas legadas sem correspondência ficam em total separado, com dias **[nao verificado]**. `app/docs/BACKLOG.md:1626`, `app/ponto/services/pautas_dos_discordantes.py:46`, `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:187`, `app/pautas/models.py:57`
- **Origem, lei e censo.** Reusar o destino DP e passar o prazo no produtor. Para o alerta pedido, contar pauta viva vencida **e** sem leitura no lavrador existente. A L-099 define o encaminhamento. A L-062 exige prazo e vigilância quando há silêncio. A duração do prazo para essa classe fica **[nao verificado]**. Produtor: comando `pautas_discordantes` → `sincronizar` → `escrever`. Escritores de leitura e conclusão: `marcar_lida`, `marcar_feita` e `marcar_feita_pelo_sistema`. Leitores: `lavrar`, `nao_lidas`, `views.aba` e o copiloto. Arquivos do recorte proposto: `app/ponto/services/pautas_dos_discordantes.py`, `app/pautas/services.py`, o teste do produtor `app/ponto/tests/test_o320_pauta_dos_discordantes.py` e o teste da aba em `app/pautas/tests/`. `app/docs/LEIS.md:98`, `app/docs/LEIS.md:124`, `app/ponto/management/commands/pautas_discordantes.py:123`, `app/pautas/services.py:176`, `app/pautas/services.py:227`, `app/pautas/services.py:256`, `app/pautas/services.py:279`, `app/pautas/services.py:382`, `app/pautas/views.py:29`, `app/templates/core/_copiloto.html:485`
- **RED e mutantes.** Dois dias de CADASTRO para o mesmo colaborador e competência, com prazo de teste explícito → uma pauta DP com os dois dias e o prazo, inclusive após repetir a entrada. Mutante: omitir `prazo`. Dono ESTRUTURA → zero pauta. Mutante: admitir ESTRUTURA. Pauta viva vencida e sem leitura → entra no alerta. Depois da leitura pelo DP → sai do alerta de leitura. Mutante: remover o filtro de não lida. Abertura pelo remetente → preserva `lido_em` vazio. Mutante: aceitar leitura pelo autor. `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:196`, `app/pautas/services.py:227`, `app/pautas/services.py:382`
- **Veredito — OBRA, condicionada à sonda.** O prazo é um diff no produtor. O alerta de leitura vencida exige um predicado próprio no contador existente. O estoque histórico de pautas abertas não prova que essa classe atinja dez colaboradores. `app/ponto/services/pautas_dos_discordantes.py:205`, `app/pautas/services.py:394`, `CLAUDE.md:235`

## 5. O181 — Trilha nominal do O85

- **Já faz?** O fechamento registra em `INFO` os dois acréscimos, com colaborador, competência e minutos. A configuração SaaS da cópia habilita `INFO` para `ponto` e seus descendentes e grava em arquivo rotativo. O `DiaPago` também persiste os minutos por data nas chaves `o85_dia_sem_vinculo_min` e `folga_sem_escala_min`. O fechamento inclui as horas no total de trabalhadas. A configuração em execução e a disponibilidade do log de um mês atrás ficam **[nao verificado]**. `app/ponto/services/fechamento.py:20`, `app/ponto/services/fechamento.py:1057`, `app/ponto/services/fechamento.py:1218`, `app/ponto/services/fechamento.py:1227`, `app/config/settings/saas.py:160`, `app/config/settings/saas.py:181`, `app/ponto/services/dia_pago.py:275`, `app/ponto/services/dia_pago.py:300`, `app/ponto/services/dia_pago.py:377`
- **Quanto afeta?** Colaboradores e dias atuais **[nao verificado]**. Sonda: consultar só linhas diárias do `DiaPago` da versão usada pelo fechamento, separar as duas chaves positivas de `detalhe` e contar colaboradores, datas, pares e minutos por empresa e competência. Conciliar com o fechamento mensal e com o TXT vigente quando houver rubrica correspondente. Dinheiro errado já exportado **[nao verificado]**. `app/ponto/services/fechamento.py:1429`, `app/ponto/services/dia_pago.py:377`, `app/ponto/models.py:382`, `app/folha/models.py:86`
- **Origem, lei e veredito — FECHA SEM OBRA.** O handler que a linha pede já existe na cópia, e a lavra diária já guarda o motivo em dados estruturados. A L-007 exige trilha da ação crítica. A prova disponível sustenta baixar o defeito específico de `INFO` mudo na configuração versionada. O diff é zero. `app/docs/BACKLOG.md:1629`, `app/docs/LEIS.md:65`, `app/config/settings/saas.py:160`, `app/config/settings/saas.py:181`, `app/ponto/services/dia_pago.py:377`

## Linhas puladas no caminho

Uma linha por candidata que exigiu decisão de triagem. As linhas com baixa ou pouso já declarado saem pelo próprio estado do BACKLOG. `app/docs/BACKLOG.md:1361`, `app/docs/BACKLOG.md:1371`, `app/docs/BACKLOG.md:1396`

- **PAREI-ESTACIONA-SO-A-OBRA** — regra de sessão e hook. `app/docs/BACKLOG.md:1365`
- **PAR-NAO-ADJACENTE** — tratada na p1. `app/docs/BACKLOG.md:1366`
- **O261-E-F2-FILA** — estado `registrado`; o pouso da mãe está anotado em outra linha. `app/docs/BACKLOG.md:1367`, `app/docs/BACKLOG.md:1031`
- **O261-E-F2-FILA-V2** — estado `registrado`; itens de teste e vigia no registro. `app/docs/BACKLOG.md:1368`
- **REABERTURA-RECUSADA-DEDUP** — tratada na p1 e cancelada pelo aval. `app/docs/BACKLOG.md:1369`
- **ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA** — tratada na p1 e registrada para depois dos contratos. `app/docs/BACKLOG.md:1373`
- **O236** — fechada pela conciliação. `app/docs/BACKLOG.md:1377`
- **O238** — tratada na p1. `app/docs/BACKLOG.md:1379`
- **O239** — diagnóstico fechado e ato sujeito a `!`. `app/docs/BACKLOG.md:1380`
- **O242** — fechada pela conciliação, com registro antigo de instrumento. `app/docs/BACKLOG.md:1383`
- **O227** — instrumento, tratado na p1. `app/docs/BACKLOG.md:1384`
- **O218** — saiu da grade. `app/docs/BACKLOG.md:1388`
- **BUG-8792** — complemento da O140 com encaixe no mesmo marco. `app/docs/BACKLOG.md:1399`
- **O121** — atrás da remedição e da O65. `app/docs/BACKLOG.md:1402`
- **O122** — etapa 1 baixada e etapa 2 tratada na p1. `app/docs/BACKLOG.md:1403`
- **O117** — colisão medida em zero, com corte escrito condicionado a `!`. `app/docs/BACKLOG.md:1408`
- **O105** — espera `!` sobre o TXT. `app/docs/BACKLOG.md:1420`
- **O9** — passos de verificação e DIFF registrados. `app/docs/BACKLOG.md:1436`
- **O10** — entrada de medida sobre a rubrica no TXT vigente. `app/docs/BACKLOG.md:1437`
- **GESTAO-HE-FATIA-2-LOTE-E-LIMITE** — espera a troca da S5b. `app/docs/BACKLOG.md:1443`
- **HE-OCORRENCIA-COMO-LINHA** — espera o `!` da troca da S5b. `app/docs/BACKLOG.md:1445`
- **PREVISTO-EM-DUAS-[nome]** — aguarda censo e S5b. `app/docs/BACKLOG.md:1450`
- **LOTE-1-PENDENTES** — leitura, pauta e itens sujeitos a `!`. `app/docs/BACKLOG.md:1453`
- **FOLGA-TRABALHADA-TRES-NUMEROS** — espera `!` de dinheiro. `app/docs/BACKLOG.md:1456`
- **LOTE-ATRASO-ADMITIDO** — registrado para depois da S5b. `app/docs/BACKLOG.md:1458`
- **FECHAMENTO-ZERO-COM-BATIDA** — espera `!` de vínculo. `app/docs/BACKLOG.md:1459`
- **F2** — espera o portão dos contratos estruturais. `app/docs/BACKLOG.md:1478`
- **O28** — espera `!` de dinheiro. `app/docs/BACKLOG.md:1483`
- **O30** — fases seguintes condicionadas ao aceite da fatia anterior. `app/docs/BACKLOG.md:1485`
- **O38** — tratada na p3. `app/docs/BACKLOG.md:1493`
- **O39** — tratada na p1. `app/docs/BACKLOG.md:1494`
- **O40** — premissa original refutada, tripwire no ar e fronteira residual parcialmente absorvida pela O44. `app/docs/BACKLOG.md:1495`
- **O45** — linha de remedição cartão × tela. `app/docs/BACKLOG.md:1500`
- **O50-DESLIGAR-ENCERRA-TUDO** — subvariantes da O50 registradas em sequência, com a cascata de chamados tratada na p4. `app/docs/BACKLOG.md:1506`
- **O50-CELULA-APOS-DESLIGAMENTO** — contrato retirado pelo complemento. `app/docs/BACKLOG.md:1507`
- **ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO** — medida pendente. `app/docs/BACKLOG.md:1508`
- **O50-COMPLEMENTO-LAUDO-1311** — espera a vez e `!` para efeito retroativo. `app/docs/BACKLOG.md:1509`
- **O53** — baixa B registrada e espera os quatro da fila. `app/docs/BACKLOG.md:1512`
- **O58** — espera parecer jurídico. `app/docs/BACKLOG.md:1517`
- **K6-SITIOS-FORA-DO-CARTORIO** — censo após a RAZÃO. `app/docs/BACKLOG.md:1519`
- **UI-RESCISAO-V2** — registrada como complemento da v1. `app/docs/BACKLOG.md:1521`
- **TRAVA-VENCIDA-JUIZ-CEGO-UI-RESCISAO** — registrada para depois da medida. `app/docs/BACKLOG.md:1522`
- **TRAVA-VENCIDA-FONTE** — instrumento. `app/docs/BACKLOG.md:1523`
- **SELOS-GRAVAM-NA-RAIZ** — instr

[truncado em 20000 de 23356 caracteres]

## 13/12 18:00 · sessao f8ba242fabcc · - · - · origem=Ronald (tmux)

### RC1-1 — TEXTO/AVISO

- O autorregistro já aceita o tipo que exige comprovante. `estado_inicial(tipo, False)` retorna `aguardando_documento`, e `criar_ausencia` grava prazo de sete dias. Na PWA, a confirmação mostra o prazo. No app, o POST devolve `ok/id` ou `ja_recebido/id`, e a consulta devolve status e rótulo. A aparência do cliente nativo fica [nao verificado]. O lançamento manual do DP é um ato explícito que passa `status='aprovada'` e prevalece sobre o estado inicial padrão. `app/ponto/services/ausencia.py:475`, `:485`, `:891`, `:926`; `app/ponto/views.py:2631`, `:2766`, `:2785`; `app/api/views.py:1777`, `:1811`, `:1832`.
- O DP pode ver e anexar no drawer. O anexo move a linha para `aguardando_decisao`, e o vencimento sem documento também encaminha ao DP com pauta. O texto do modelo ainda afirma que recusa. A PWA também mostra “obrigatório” pelo indicador de abono, embora permita enviar sem arquivo. `app/templates/ponto/partials/painel_ausencia.html:90`, `:97`; `app/ponto/models.py:587`, `:727`; `app/ponto/services/ausencia.py:1034`, `:1177`; `app/templates/ponto/submeter_ausencia.html:50`, `:83`.
- O menor diff do aval é `app/ponto/models.py:588` e selo em `app/ponto/tests/test_aus_f1_documento_na_porta.py:30` ou teste dedicado de metadado. O cadastro vive em `app/ponto/views_tipos_ausencia.py:70`, `:85`, `:94` → `app/ponto/services/ausencia.py:1759`; o catálogo lê a flag em `app/ponto/catalogo/ausencias.py:249`, `:458`. A tela própria do cadastro usa seu rótulo em `app/templates/ponto/partials/painel_tipo_ausencia.html:36`. A migração histórica guarda a frase antiga em `app/ponto/migrations/0051_tipoausencia.py:20`. Se o escopo incluir a frase visível da PWA, ler `tipos_que_exigem_documento` em `app/ponto/services/ausencia.py:947` e dizer que o documento pode ser enviado depois. O diff textual toca o módulo `models.py` de ausência; preserva os escritores de estado tratados pela LOST (`app/ponto/services/ausencia.py:989`, `:1749`; `app/docs/BACKLOG.md:2665`).
- RED: POST válido de atestado sem arquivo → sucesso, `aguardando_documento`, prazo hoje+7; com PDF válido → `aguardando_decisao`; metadado do campo descreve recebimento e envio posterior. Mutantes: restaurar “Recusa o lançamento” e recusar por falta de arquivo. `app/ponto/tests/test_aus_f1_documento_na_porta.py:30`, `:38`; `app/ponto/models.py:588`; `app/ponto/services/ausencia.py:926`.
- Sonda restante: ler as admissões sem documento por canal e tipo, consultar o juiz `estado_inicial`, expandir pela função `dias_da_ausencia` e deduplicar colaborador/dia; para recusas anteriores, seria necessária a prova da tentativa com motivo. Quantidade e dinheiro exportado [nao verificado]. `app/ponto/services/ausencia.py:926`; `app/ponto/turnos.py:2931`. `app/docs/CORTES.md:534` responde ao recebimento; `app/docs/LEIS.md:528`, `:594` registram conflitos de prazo de CCT, sem alterar esse corte de entrada.

### RC1-2 — FECHA SEM OBRA pelo portão, com divergência no código

- O juiz puro declara vencido quando o limite passou, após avaliar saldo e fim do ciclo. `vencendo` exige `adquirido` pelo juiz e limite até +60 dias. O serviço `periodos_vencendo` lê `status='adquirido'` gravado e aceita qualquer limite até +60, inclusive anterior a hoje. O copiloto agregado mistura os vencidos em “vencendo”, com `ja_vencido`; a ficha individual coloca o atraso no mesmo grupo. `app/ferias/models.py:65`, `:100`, `:255`; `app/ferias/services.py:256`; `app/api/views_mensageria.py:908`, `:951`, `:1053`, `:1103`.
- O chip DP já consulta `vencendo`, ao clicar o resultado repete o SQL antigo. O filtro do PDF de gestão também o repete; o relatório específico tela/CSV já usa o juiz. Os vencidos têm chip próprio e também lista/alerta na inteligência e no cron. A pauta separa as classes, com regra própria de data/saldo. `app/ferias/views.py:37`, `:64`; `app/templates/ferias/lista.html:17`; `app/templates/ferias/_tabela_ferias.html:29`; `app/relatorios/services.py:315`, `:349`; `app/relatorios/views.py:426`; `app/inteligencia/views.py:14`, `:90`, `:268`, `:543`; `app/ferias/management/commands/alertar_ferias_vencendo.py:31`; `app/ferias/situacao.py:192`.
- Foram observados 0 vencidos entre 28 períodos em três empresas na sonda histórica. Colabs e dias atuais, arquivo da sonda citada e dinheiro exportado [nao verificado]. Repetir a sonda no mesmo recorte e também comparar por PK o serviço atual e `vencendo/status_de_periodo` no mesmo dia, preservando empresa/colab, com distintos, saldos e atraso. O backlog só reabre com ≥10 colabs na mesma sonda. `app/docs/BACKLOG.md:769`; `app/docs/CORTES.md:535`; `CLAUDE.md:233`.
- Se reabrir, o menor diff do núcleo é filtrar os candidatos pelo `vencendo` com o mesmo relógio e preservar a interface QuerySet, mais os leitores que repetem SQL para o mesmo pedido (`app/ferias/views.py:64`, `app/relatorios/services.py:318`) e exibição separada de vencidos no JSON (`app/api/views_mensageria.py:951`, `:1103`). Nenhum escritor de período precisa mudar. RED com saldo 10 e ciclo encerrado: limite ontem/status armazenado `adquirido` → só vencido, hoje ou +60 → vencendo, +61 → fora; saldo zero → concedido; ciclo corrente → em curso; `em_curso` armazenado mas `adquirido` pelo juiz entra. Mutante: restaurar filtro SQL velho ou omitir classe de vencido. `app/ferias/models.py:65`, `:255`; `app/ferias/services.py:256`; `app/ferias/test_services_leitura.py:61`. Sem alteração em PAR ou LOST no recorte.

### RC1-3 — FECHA SEM OBRA

- Texto do DP já diz até três frações e uma ≥14. `AgendamentoFerias.clean` consulta o juiz puro, exige uma ≥14 e ≤3 frações ativas. Aceita, por exemplo, 20+10 e, se o restante da porta permite, 14+2. O piso de cinco ficou em outro corte. `app/templates/ferias/agendar.html:10`; `app/ferias/models.py:251`, `:264`, `:357`; `app/ferias/test_frac5_texto_agendar.py:34`; `app/docs/CORTES.md:536`, `:544`.
- Censo do caminho: tela individual `app/ferias/views.py:289`, `:339` e lote `:639` → escritor `app/ferias/services.py:563`, `:588` → `_validar_agendamento` em `app/ferias/views.py:246` → `checar_fracionamento` em `app/ferias/services.py:321` → `clean`. Avisos usam `app/ferias/situacao.py:220`, `:341`, com operador via `app/api/views_mensageria.py:776`, `:794`, `:815`; pedido do colab, ao ser aprovado, materializa com `full_clean` em `app/ferias/services.py:765`, `:802`. Remarcação/correção usa `_trocar_janela`, com verificação de saldo, e o histórico tem porta própria. Esses escritores materializam ausência de férias, mas o RC1-3 encerrado não pede mudanças neles. `app/ferias/services.py:511`, `:537`, `:711`, `:733`, `:743`; `app/ferias/models.py:389`.
- O registro histórico fala em cinco agendados, nenhum <5 dias. Distintos, dias, frota atual e dinheiro exportado [nao verificado]. Sonda read-only por PA, agendamentos `agendado/em_gozo/concluido`, listar as frações pela função real e usar `violacoes_de_fracionamento`; medir também os casos <5, dias desses registros e colaborador/dia, sem interpretar o piso como vigente no juiz. `app/docs/CORTES.md:544`; `app/ferias/situacao.py:115`; `app/ferias/models.py:264`.
- O selo já contém REDs de 20+10 aceito, 13+10 rejeitado, quatro frações rejeitadas, três aceitas e 14+2 sem promessa de cinco na tela. Mutantes: `max` por `min`, `>3` por `>=3`, ressuscitar a frase da menor fração, acrescentar promessa de cinco na tela. `app/ferias/test_frac5_texto_agendar.py:34`, `:43`, `:49`. As CCTs posteriores anotam divergência com a regra genérica por instrumento (PR000573 duas/10 e PR000687 três/14/demais≥5), enquanto o corte do item segue textual. `app/docs/LEIS.md:529`, `:592`; `app/docs/CORTES.md:544`.

## 13/12 17:59 · sessao 114e6cfb1959 · - · - · origem=Ronald (tmux)

**RC1-6 — OBRA.** A montagem já limita o TXT a `aberto` e `aprovado` nas duas origens, mas o juiz ainda pode declarar `entra` para um `FechamentoMensal` com status `exportado`. O PDF conta `entra_set` antes do filtro e o fechamento usa o veredito para o tique. Os dois avisos de tela ainda dizem que o status não decide. [app/folha/export.py:799–840,876–903,965–969](app/folha/export.py), [app/ponto/models.py:402–414](app/ponto/models.py), [app/folha/validacao_pdf.py:65–66,94](app/folha/validacao_pdf.py), [app/ponto/services/fechamento_lista.py:32–41,77](app/ponto/services/fechamento_lista.py), [app/templates/folha/exportar.html:13–19](app/templates/folha/exportar.html), [app/templates/folha/index.html:58–64](app/templates/folha/index.html).

Mover a decisão para `classificar_export`, preservar os itens e as `travas_aprovacao`, e consumir os IDs decididos na ordem atual da montagem. O POST ainda precisa da guarda independente do carimbo. Um motivo de exclusão por status precisa de rótulo, destino no retrato e tratamento no tique. A obra não toca os arquivos paralelos do motor nem os de ausências. [app/docs/CORTES.md:539](app/docs/CORTES.md), [app/folha/export.py:828–843,951–964,1075–1106](app/folha/export.py), [app/folha/views.py:155–172,219–225](app/folha/views.py), [app/folha/retrato_folha.py:241–256](app/folha/retrato_folha.py), [app/templates/ponto/_fech_linha.html:15–20](app/templates/ponto/_fech_linha.html).

Sonda sem escrita na mesma foto por empresa/competência, com gravado e objetos em memória usados pela produção. Medir colaboradores cujo veredito difere das matrículas emitidas, linhas e rubricas, além de dias apenas para os registros de falta. Comparar os bytes canônicos e conferir conteúdo, hash e vigência do acervo 09/10. Dinheiro errado já exportado ou importado [nao verificado]. O corte geral mais recente distinguiu a 09 guardada da 10 sem guarda, enquanto RC1-6 exige que nenhuma das duas mude neste trabalho. [app/folha/views.py:183–188,237](app/folha/views.py), [app/folha/export.py:47,184,224,551–579,851–855](app/folha/export.py), [app/folha/services/vigia_txt.py:207,231–232,287,315](app/folha/services/vigia_txt.py), [app/docs/LEIS.md:160–161](app/docs/LEIS.md), [app/docs/CORTES.md:539](app/docs/CORTES.md).

RED com três fechamentos elegíveis e rubrica homologada, um de cada status, nas duas origens. Só os dois permitidos recebem `entra` e emitem linhas. Com objetos em ordem inversa à nominal, o TXT conserva a ordem original e os bytes. O selo de fronteira acusa reintrodução do filtro no montador, mesmo redundante. O mutante de admissão de `exportado` e o de reordenação também devem cair. O selo antigo exige que o juiz ignore o status e que os três continuem contáveis, por isso muda a primeira expectativa e preserva a segunda. [app/folha/export.py:799–843,898–903](app/folha/export.py), [app/folha/tests/test_classificar_export.py:206–268](app/folha/tests/test_classificar_export.py), [app/folha/tests/test_retrato_folha_quadros.py:315–329](app/folha/tests/test_retrato_folha_quadros.py).

## 13/12 17:57 · sessao 3701598e489a · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: corrigir as remissões do índice | onde: app/docs/LEIS.md:415

**BLOQUEIA — classificação das remissões.** Os 138 IDs são literais, únicos e coincidem com os ausentes da base reconstruída pelo anexo. Os 17 destinos existem. A leitura dos 138 cortes encontrou divergências nos dois sentidos. `x_diff_indice_contra_main.txt:5`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:520`

- **Faltam setas.** `E3-V10-E-A-PROXIMA`, no item substituído, → L-129. `CORTES-F2-F9-1611`, item 7, e `COMPLEMENTO-2-POUSOS-CONDICIONAIS-1611`, item 1, → L-130. `TRAVA-E-SITIO-1911`, item 1, → L-020. `VETO-EC-NONE + JUIZ-MOTIVO-DO-VETO`, na decisão sobre furo, → L-093. `LEIS-AGRUPA-87-0612-1900`, itens 4 e 7, → L-025 e L-085, respectivamente. `app/docs/CORTES.json:1497`, `app/docs/LEIS.md:151`, `app/docs/CORTES.json:1807`, `app/docs/CORTES.json:1855`, `app/docs/LEIS.md:153`, `app/docs/CORTES.json:1815`, `app/docs/LEIS.md:71`, `app/docs/CORTES.json:1757`, `app/docs/LEIS.md:113`, `app/docs/CORTES.json:2530`, `app/docs/LEIS.md:76`, `app/docs/LEIS.md:119`
- **Sobram setas.** `DST-L2-1800`, `JUIZ-TEM-GPS-NASCE`, `LU-22` e `LAUDO-3010-JUIZ-DA-ACAO-DO-ADMIN` declaram uso de autoridade comum. `FIO-E0-V4-E2 (LEI-TRANCA-E2-JUIZ)` cita L-002 e L-051 como base da forma em lote. `NOTURNO-A-JANELA-NO-DIA-DO-TURNO-2411-0210` autoriza a troca da âncora no motor. Pelo critério desta volta, ficam só com o ID. `app/docs/CORTES.json:1991`, `app/docs/CORTES.json:1792`, `app/docs/CORTES.json:1687`, `app/docs/CORTES.json:1771`, `app/docs/CORTES.json:1729`, `app/docs/CORTES.json:2446`
- **Seletores.** O m8 preservou as setas e os seletores do m7. A seta de `E3-V10-COMPLEMENTO-L129` cabe no item 2, que se declara par da lei. O histórico da substituição desse item fica dispensado pelo laço. O ADR 0002 D4 e a lei da cauda das 20:38 são decisões explícitas com fonte na cópia. Seus equivalentes `L-NNN` estão [nao verificado]. `x_diff_m8.txt:51`, `x_laco_m6.md:17`, `app/docs/LEIS.md:531`, `app/docs/LEIS.md:554`, `app/docs/CORTES.json:1525`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1778`, `app/docs/ADR/0002-celula-e-o-dia.md:21`, `app/docs/CORTES.json:2430`, `app/docs/PROMPTS.md:2857`

**Delta e leitores.** Contra a base do anexo, o diff só acrescenta entradas. Texto, números e ordem anteriores conferem. O selo lê o primeiro ID entre crases. Inventário e selo de sítio leem a tabela. Publicação e anexo repassam o texto para raspagem. Esses leitores prescindem das descrições retiradas. `x_diff_indice_contra_main.txt:5`, `bin/tests/test_leis_indice.sh:37`, `app/folha/tests/_inventario_bateria.py:139`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/relato.sh:232`, `bin/raspar_publico.py:28`, `bin/codex_pergunta.sh:880`

**Prova.** Índice, mapa de juízes e inventário passaram na cópia. Execução na main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`

## 13/12 17:53 · sessao 30bcad1c2916 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e a suíte | onde: app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:260

O verde é da sonda em memória. Na base, o B22 retornou `(0, 0, 0.0)` para abertos, trabalhado e minutos em FT. O motor colocou o aberto de 03/09 em `periodos_ft`, e `leitura()` só contava `periodos`. A cura soma os abertos das duas listas, conforme o corte RAZAO-FT-0412-0840. `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/tests/test_o280_bateria_da_lei.py:175` · `app/docs/PROMPTS.md:3477` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:260`

As três marcas do B22 agora recebem PK por `_b_seg`, com os mesmos horários. O teste usa o `id` da fixture como gabarito e confere se o adaptador publicou `(03/09/2026, 3)`. O diff ficou nos dois arquivos de teste autorizados e preservou os gabaritos numéricos. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:188` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:238` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:261` · `app/ponto/adaptador_motor.py:114`

**Quem mais lê.** B27b, FN1/FN2/FD6 e os três pontos do BOB conservaram a contagem na sonda. A tabela inteira passou. Nas 244 chamadas comparadas da bateria, nenhuma mudou de contagem. Há também importações em S6 Intermitente e Feriado sem limite do suprimido, cujas chamadas alcançadas na sonda conservaram os resultados. A suíte Django integral e os caminhos dependentes de banco ficam [nao verificado]. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:250` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:403` · `app/ponto/tests/test_o280_bateria_da_lei.py:5811` · `app/ponto/tests/test_o280_bateria_da_lei.py:5835` · `app/ponto/tests/test_o280_bateria_da_lei.py:5862` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:144` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:150` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:175` · `app/ponto/tests/test_s6_intermitente_feriado.py:50` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:26`

**Mutante 1.** Volta a contar só `periodos`. Na sonda, o B22 voltou a falhar com `(0, 0, 0.0)` em vez de `(1, 0, 0)`. O diff passou em `git apply --check` na raiz da cópia. `app/ponto/tests/test_o280_bateria_da_lei.py:175` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:260`

```diff
--- a/app/ponto/tests/test_o280_bateria_da_lei.py
+++ b/app/ponto/tests/test_o280_bateria_da_lei.py
@@ -172,7 +172,7 @@
     return {
         'pares': len(ps),
         'ft': len(fts),
-        'abertos': sum(1 for p in ps + fts if getattr(p, 'turno_aberto', False)),
+        'abertos': sum(1 for p in ps if getattr(p, 'turno_aberto', False)),
         'trab': _s('minutos_trabalhados'),
         'ft_min': _s('minutos_trabalhados', fts),
         'intra_indenizada': _s('minutos_intrajornada_indenizada'),
```

**Mutante 2.** Restaura as três marcas sem PK, com os mesmos `id` e horários. Na sonda, a contagem passou e a asserção da anomalia recebeu `[]` em vez de `[(03/09/2026, 3)]`. O diff também passou em `git apply --check`. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:238` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:261`

```diff
--- a/app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py
+++ b/app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py
@@ -235,9 +235,7 @@
         """Os dois casos cuja batida depende do dia escolhido na hora."""
         d = self.dia_de(k)
         if cid == 'B22':
-            return d, [self._b_seg(d, 19, 0, 0, 'E', pk=1, com_pk=True),
-                       self._b_seg(d, 7, 0, 0, 'S', off=1, pk=2, com_pk=True),
-                       self._b_seg(d, 7, 5, 0, 'E', off=1, pk=3, com_pk=True)]
+            return d, _bats(d, (19, 0, 'E'), (7, 0, 'S', 1), (7, 5, 'E', 1))
         if cid == 'B23':
             return d, _bats(d, (19, 0, 'E'), (1, 0, 'S', 1), (2, 0, 'E', 1),
                             (7, 0, 'S', 1), (7, 30, 'E', 1))
```

## 13/12 17:50 · sessao ccb9ad0c5a14 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: corrigir a identidade da transicao e o prazo em voo | onde: bin/colher_rc.py:125

**BLOQUEIA**

1. **K1 — RED pode medir o teste errado.** A suite reconhece `test*.py`, mas a montagem do RED exclui `teste_regra.py` fora de `tests/`. Reproduzi em memória o falso `red_sem_teste`. O `--only` também segue para a pista sem vínculo com os testes enxertados. `bin/suite.sh:319`, `bin/acorda.py:46`, `bin/acorda.py:579`, `bin/acorda.py:614`
2. **K2/K5 — recibo de outra publicação ainda abre fase.** Reproduzi em `_prepara`: uma fase A nova vence sem gatilho e a colheita aceita o recibo da volta antiga com o mesmo SHA. ACORDA exige o trio SHA, publicação e mtime do gatilho. A colheita usa o último `LANCADO` da obra e compara o mtime do recibo com a publicação antiga. A recusa de SHA diferente e o caso do recibo rápido passaram em memória. `bin/colher_rc.py:125`, `bin/colher_rc.py:188`, `bin/acorda.py:337`, `bin/tests/test_acorda_cadeia_v2.sh:169`
3. **K3 — a leitura ainda diverge.** Quebra entre elos é recusada. Com espaço extra antes do primeiro elo, `--confere` saiu 2 e `_plano` aceitou o mesmo valor, pois aplica `strip()` antes do juiz. A colheita usa essa leitura. `bin/acorda.py:168`, `bin/acorda.py:234`, `bin/colher_rc.py:170`
4. **K6 — 180 s limita o GO local.** A fase A pode exceder o prazo: a volta tem registro de 1.359 s, e a espera SSH segue sem o prazo da publicação. A etapa em voo continua após o vencimento e pode terminar mesmo se a colheita trocar o plano. Reproduzi `fase_concluida` com recibo aos 200 s. A trilha pode registrar `DEVOLVIDO` por prazo e depois por conclusão. A espera única lista `OBRA PARADA` quando falta gatilho, mas pode silenciar enquanto vê job ou lease viva. `app/docs/RELATO.md:3374`, `bin/acorda.py:479`, `bin/suite.sh:716`, `bin/acorda.py:353`, `bin/acorda.py:517`, `bin/colher_rc.py:188`, `bin/rc_sem_colher.py:673`
5. **A prova deixa resíduos.** Em saída normal e erro após o `worktree add`, o `finally` remove o worktree e o contexto remove a pasta. Morte por sinal pode deixar ambos. A suite cria `refs/pista/<sha>` e a limpeza da prova não a remove. O censo de disco classifica o prefixo `wt-*` como cópia. O wrapper exige o nome exato, com seis dígitos no fim. `bin/acorda.py:608`, `bin/codex_admissao.py:139`, `bin/suite.sh:636`, `bin/disco_estado.py:121`, `bin/codex_pergunta.sh:660`
6. **K7 — infra ainda pode virar vermelho.** Executei a decisão da volta isolada: 71 e 75 passam com Ruff 0, mas Docker/Ruff 125 junto de suite 71 vira 1. Suite 2 sozinha também vira 1, e o selo exige esse resultado. `bin/volta_intermediaria.sh:35`, `bin/volta_intermediaria.sh:64`, `bin/tests/test_volta_intermediaria_rc.sh:24`

**FILA**

- A trava serializa os disparos da ACORDA, mas dois construtores da mesma obra podem publicar `construindo`. O segundo substitui o primeiro, que pode chegar ao commit antes de descobrir a troca. `bin/acorda.py:497`, `bin/codex_pergunta.sh:616`, `bin/codex_pergunta.sh:1198`
- Cauda sem quebra de linha derruba a passagem inteira e o leitor a ignora. Reproduzi ambos em memória. Se o executor morre após `LANCADO` e antes do recibo, a passagem aguarda até o prazo e não relança. `bin/acorda.py:509`, `bin/rc_sem_colher.py:308`, `bin/acorda.py:337`

**Pista e leitores.** O worktree derivado compartilha o Git comum. A suite publica a ref e pede o SHA derivado à pista. Sem ID válido em nenhuma pista, sai 71 sem VM. A chegada efetiva nesse hash está [nao verificado]. `bin/acorda.py:610`, `bin/suite.sh:564`, `bin/suite.sh:636`, `bin/suite.sh:638`, `bin/suite.sh:829`

A porta escreve os seis campos do `PROXIMO.md` e a colheita instala o candidato. `_le_plano` lê os caminhos relativos à obra e o SHA do commit. O executor escreve `rc=N`. ACORDA lê o primeiro token, a lista extrai o número por regex e a marca V6 usa `HH:MM` do mtime. ACORDA escreve a trilha com hora local, caminhos relativos à raiz, geração e detalhe. A espera usa prova no plano armado e hora inteira no legado. A colheita aplica a regra própria do item 2. `bin/codex_pergunta.sh:602`, `bin/colher_rc.py:225`, `bin/acorda.py:227`, `bin/acorda.py:248`, `bin/acorda.py:365`, `bin/acorda.py:459`, `bin/rc_sem_colher.py:223`, `bin/rc_sem_colher.py:297`, `bin/rc_sem_colher.py:411`, `bin/colher_rc.py:157`

**K4 e selos.** A porta real devolveu 2 com `CODEX_ARMADO nao` e a causa da pergunta ilegível. `JUIZ-FECHADA` e `PROIBIDOS` seguem iguais no delta fornecido. O caso dedicado a mutante 71 saiu, embora RED 71 continue coberto. `hashlib` é usado no digest do patch. Dez casos em memória passaram. Selos completos, pista real, aceite em 2 h, interface, laudo j2, relatório j3 e censo completo de órfãos [nao verificado]. `bin/codex_pergunta.sh:121`, `bin/codex_pergunta.sh:142`, `bin/codex_pergunta.sh:289`, `bin/tests/test_acorda.sh:957`, `bin/acorda.py:648`, `bin/tests/test_acorda_cadeia_v2.sh:113`

## 13/12 17:49 · sessao f4a804bcf6fb · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: corrigir as remissões a leis no índice | onde: app/docs/LEIS.md:491

**BLOQUEIA — remissões ficaram no bloco ATO.** `CORTE-DESACOPLA-1135-TETO-4-CONSTRUTORES` emenda expressamente a L-126. `LU-17` decide o motivo pela L-007. `E3-V10-DEGRAU-DONO-E-PORTA` aplica a L-129 nos itens 1 e 4. As três entradas ficaram só com o ID. `app/docs/LEIS.md:419`, `app/docs/LEIS.md:436`, `app/docs/LEIS.md:491`, `app/docs/CORTES.json:1533`, `app/docs/CORTES.json:1652`, `app/docs/CORTES.json:2230`

**Delta.** Os 138 IDs são exatamente os ausentes da base do anexo, literais e sem duplicatas. As dez setas exibidas têm lastro e destino existente. A m7 preservou essas setas e os seletores de lei anteriores. As referências a itens substituídos que saíram eram histórico dispensado pelo laço. O diff contra a base só acrescenta entradas, preservando texto, numeração e ordem anteriores. `x_diff_indice_contra_main.txt:2`, `x_laco_m6.md:14`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:537`, `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1525`, `app/docs/CORTES.json:1975`

**Leitores.** O selo extrai o primeiro ID entre crases. O inventário e o selo de sítio leem a tabela de leis. A publicação copia o texto para raspagem. Nenhum desses leitores depende das descrições retiradas. `bin/tests/test_leis_indice.sh:37`, `app/folha/tests/_inventario_bateria.py:139`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/relato.sh:232`, `bin/raspar_publico.py:28`

**Prova na cópia.** Índice e mapa de juízes verdes. Selo do inventário, execução na main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`

## 13/12 17:46 · sessao 412cbcb097c0 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suíte, RED e mutantes, seguido do opus verificador | onde: app/ponto/tests/test_par_pelo_turno_he_c40.py:40

- **F3b.** A releitura pulava a redistribuição no dia só de FT e deixava `480/480/True` nos campos de HE. Agora o período conserva **480 min de FT** e publica **`0/0/False`**. A decisão publicada pelo motor preserva a dobra C9 autorizada de **540 min**. Os leitores do censo são a bateria F3b e o controle C24. `app/ponto/calculador/periodo.py:826` · `app/ponto/motor_calculo_v2.py:2178` · `app/ponto/tests/test_o280_bateria_da_lei.py:4370` · `app/ponto/tests/test_par_pelo_turno_he_c35.py:109`
- **Sombra C9.** A regra legada derivava a HE pelo previsto e ancorava o recorte noturno na base. A alimentação agora soma as faixas já publicadas pelo motor. A antecipação e a cauda com pausa chegam com **2 h de HE50 e 2 h de HE100** cada, inclusive com o desdobramento noturno publicado. Os campos existentes bastaram. A mesma porta atende o fechamento e o DIFF. `app/ponto/calculador/alimentacao.py:116` · `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/regras.py:886` · `app/ponto/motor_calculo_v2.py:1696` · `app/ponto/services/fechamento.py:1533` · `app/ponto/management/commands/diff_calculador.py:416`

**RED-CERTO.** Os dois testes novos falharam antes da cura e passaram depois. Apliquei e reverti os mutantes abaixo com `git apply`. O primeiro restaurou `480/480/True`. O segundo restaurou **3 h de HE100** na antecipação e **0 h de HE50** na cauda. No recorte final, **11 testes passaram** em memória, com substitutos para dependências do Django e sem banco. A suíte integral, o Ruff, as lavras com banco, o TXT e o efeito em produção ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c40.py:54` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:98` · `app/ponto/tests/test_feriado_um_juiz_porta.py:970` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1026`

**Mutante F3b — remove a zeragem do dia só de FT.** `app/ponto/calculador/periodo.py:826`

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -824,14 +824,6 @@
                 if _pt.atraso_min or _pt.antecipada_min:
                     censo.dias_pontualidade += 1
         if not _trabalho:
-            for p, _ in _folga:
-                # F3b (corte de 19/09). A dobra autorizada viaja com a publicação do motor.
-                if (getattr(p, 'c9', None) and getattr(p, 'dobra_do_ciclo', False)) or any(
-                        medida.ponta.decisao == 'autorizado' for medida in getattr(p, 'medidas_das_pontas', ())):
-                    continue
-                p.minutos_extra = p.minutos_extra_50 = p.minutos_extra_100 = p.minutos_extra_100_feriado = 0.0
-                p.minutos_extra_50_noturna = p.minutos_extra_100_noturna = 0.0
-                p.hora_extra_100 = False
             continue
         censo.dias += 1
         if not float(getattr(regua, 'previsto_min', 0) or 0) and any(d.minutos_trabalhados > 0 for _, d in _trabalho):
```

**Mutante C9 — corta o transporte na chamada da regra.** `app/ponto/calculador/alimentacao.py:658`

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -655,7 +655,7 @@
             pontualidade=_pont,
             ausencia_inteira=(dias_com_ausencia_inteira or {}).get(k),
             parciais=(_parciais_com_ponta or {}).get(k), intra_publicada=_intra,
-            he_publicada=_he_publicada)
+            he_publicada=None)
         if _cxr:
             rubrica.detalhe['cadastro_x_realidade'] = _cxr
         if k in _retidos and _he_publicada is None:
```

## 13/12 17:45 · sessao 325f5a2a1509 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar mypy, selo do calendário e suíte integral | onde: app/ponto/tests/test_par_pelo_turno_he_c39.py:33

A sonda registrou 56 consultas no calendário, com teto 55. O `SELECT` de `DecisaoHE` e os dois comandos do savepoint vinham da leitura que `calcular_mes` disparava na entrada. Apliquei a D1 da he_c39 ao instante da foto, que o v5.2 descreve como o início do cálculo. Agora a primeira pergunta carrega a foto e a apuração seguinte começa com o estado limpo. Uma falha passa pelo mesmo savepoint e gera um aviso por dia consultado. O teto continua 55. [x_diagnostico.txt:5, x_contrato_v5_2.md:9, app/ponto/motor_calculo_v2.py:1630, app/ponto/motor_calculo_v2.py:1651, app/ponto/motor_calculo_v2.py:2621, app/core/tests/test_selo_performance.py:257]

**Censo.** O outro leitor em produção é `_dia_sem_previsto_fora_da_janela`, que verifica o mapa na guarda do feriado depois de perguntar pelo dia. Também há leituras diretas nos testes de feriado, herança e falha de consulta. O arquivo de mutantes contém a guarda como texto. [app/ponto/motor_calculo_v2.py:1737, app/ponto/motor_calculo_v2.py:1768, app/ponto/tests/test_feriado_um_juiz_porta.py:859, app/ponto/tests/test_ramo2_heranca_vao.py:114, app/ponto/tests/test_feriado_l097_c11.py:139, app/ponto/tests/test_feriado_l097_c11.py:185, app/ponto/tests/test_feriado_l097_c11.py:193, app/ponto/tests/feriado_um_juiz_mutantes.py:471]

**Tipagem e catracas.** `ultima_por_tipo` recebeu `dict[str, datetime.datetime]` e `marcas_julgadas` recebeu `set[tuple[str, int] | None]`. O medidor encontrou 8 pareadores e 52 derivações de dia, nos limites registrados, com A1/A2 em 5/13 e B1/B2 em 49/169. A composição ficou em 63. Entraram `copiar_batida_para_parear` e `identidade_da_batida`, saíram `folgas_do_periodo` e `_geometria_do_plantao`. Em `A2_menos_A1` entraram `segmentos_do_motor` e `reler`. [app/ponto/motor_calculo_v2.py:1071, app/ponto/adaptador_motor.py:87, app/core/tests/test_medida_turno_do_par.py:138, app/core/tests/test_medida_turno_do_par.py:140, app/core/tests/test_medida_turno_do_par.py:330]

**RED local.** Na base, os três testes novos falharam porque houve uma consulta sem pergunta, o primeiro dia recebeu 240 em vez de 270 minutos, e a consulta com falha ocorreu antes da primeira pergunta. Na cópia curada, passaram 52 testes em memória com interfaces do Django simuladas, incluindo os três novos, as catracas e as regressões do feriado. Mypy nesta cópia, contagem SQL do calendário, rollback em banco e suíte integral ficam [nao verificado]. [app/ponto/tests/test_par_pelo_turno_he_c39.py:23, app/ponto/tests/test_par_pelo_turno_he_c39.py:38, app/ponto/tests/test_par_pelo_turno_he_c39.py:55, app/ponto/tests/test_par_pelo_turno_he_c39.py:86, app/core/tests/test_medida_turno_do_par.py:49, app/ponto/tests/test_feriado_l097_c11.py:185]

**Mutantes.** Cada trecho abaixo é um patch independente para `git apply` a partir da raiz da cópia. Os três passaram em `git apply --check` e produziram, em memória, respectivamente uma consulta sem pergunta, duas consultas na mesma apuração e quatro avisos para dois dias. [app/ponto/tests/test_par_pelo_turno_he_c39.py:38, app/ponto/tests/test_par_pelo_turno_he_c39.py:54, app/ponto/tests/test_par_pelo_turno_he_c39.py:90]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2628,6 +2628,7 @@
         self._he_decisoes_lidas = False
         self._falha_decisoes_he = None
         self._dias_decisao_he_desconhecida.clear()
+        self._carregar_decisoes_he()
         # O89: a partir daqui o motor trabalha na COPIA, nunca na lista do chamador.
         batidas = batidas_apuraveis(None, batidas=self._copia_de_trabalho(batidas))
         resultado = ResultadoMes(colaborador_id=colaborador_id or 0)
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1649,7 +1649,7 @@
             colaborador_id=colaborador_id).only('data', 'estado')}
 
     def _decisao_he_no_dia(self, dia):
-        if self._he_decisoes is None and self._falha_decisoes_he is None:
+        if self._falha_decisoes_he is None:
             self._carregar_decisoes_he()
         if self._falha_decisoes_he:
             if dia not in self._dias_decisao_he_desconhecida:
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1652,7 +1652,7 @@
         if self._he_decisoes is None and self._falha_decisoes_he is None:
             self._carregar_decisoes_he()
         if self._falha_decisoes_he:
-            if dia not in self._dias_decisao_he_desconhecida:
+            if self._falha_decisoes_he is not None:
                 self._dias_decisao_he_desconhecida.add(dia)
                 cid = getattr(self, '_colab_do_calculo', None) or getattr(
                     getattr(self, '_ec', None), 'colaborador_id', None)
```

O mutante das catracas restaura os registros da base. `git diff -R HEAD -- app/core/tests/test_medida_turno_do_par.py | git apply` aplica essa reversão, que derrubou as duas catracas em memória. O mutante de tipagem restaura as duas inicializações sem anotação. O patch abaixo passou em `git apply --check`. Seu RED no mypy fica [nao verificado] nesta cópia. [app/core/tests/test_medida_turno_do_par.py:515, app/core/tests/test_medida_turno_do_par.py:639, x_diagnostico.txt:1]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1068,7 +1068,7 @@
 
         batidas.sort(key=lambda b: (localizar(b.timestamp), identidade_da_batida(b)))
         limpas = []
-        ultima_por_tipo: dict[str, datetime.datetime] = {}
+        ultima_por_tipo = {}
         ultimas_antes_do_instante = {}
         tipo_oposto = {'E': 'S', 'S': 'E'}
         instante_anterior = None
--- a/app/ponto/adaptador_motor.py
+++ b/app/ponto/adaptador_motor.py
@@ -84,7 +84,7 @@
     vistos = set()
     envelopes_registrados = set()
     envelopes_com_blocos = []
-    marcas_julgadas: set[tuple[str, int] | None] = set()
+    marcas_julgadas = set()
     avisadas = set()
 
     def registrar(par, turno, intervalo):
```

## 13/12 17:44 · sessao 118a4c629a28 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: retirar as descrições manuais dos 138 IDs | onde: app/docs/LEIS.md:469

**1. Regra.** Basta o ID literal no bloco cabível, com a seta quando houver remissão a lei. A lei viva e o aval dispensam resumo do corte e histórico de alterações. Na parte anterior às inclusões, a cópia mostra ID puro (`RESPOSTAS-1711-1005`), descrição e substituição (`SIMPLIFICA-V3-2211-1726`), seta simples (`AUTORIZACAO-PREVIA` → L-008) e seta por item (`PLANO-PADROES`, i e ii). `app/docs/LEIS.md:54`, `app/docs/LEIS.md:215`, `app/docs/LEIS.md:225`, `app/docs/LEIS.md:539`, `app/docs/LEIS.md:554`, `app/docs/CORTES.md:3`, `x_aval.txt:1`

**2. Pelo 7b, um bloqueio e três itens de fila.** O bloqueio é a informação incorreta introduzida nesta volta. As três omissões dizem respeito ao histórico de remissões. `CLAUDE.md:162`, `x_verif_m6.md:5`

- **TRAVA-E-SITIO — fila.** A linha aponta para o texto original. A troca da ordem da trava e a revogação da reserva de cota estão registradas. `app/docs/LEIS.md:456`, `app/docs/BACKLOG.md:887`
- **POUSOS-CONDICIONAIS e complemento 1 — fila.** As linhas remetem ao que os cortes registraram. A correção da condição 3 e a exigência de suíte própria do LOTE7 na VM constam do complemento 2. `app/docs/LEIS.md:459`, `app/docs/LEIS.md:460`, `app/docs/CORTES.json:1855`
- **O10-D — bloqueio.** A m6 afirma que o aval de pouso está no corte. O corte autoriza construir e exige um `!` posterior de escala para pousar. `app/docs/LEIS.md:469`, `app/docs/CORTES.json:1921`
- **E3-V10-QUAL-MAIN — fila.** A seta para L-129 continua correta. A linha remete às condições originais. A releitura da condição 1 e a retirada da trava da condição 4 constam dos cortes seguintes. `app/docs/LEIS.md:151`, `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1533`

**3. REDUZIR ESCOPO.** O mesmo arquivo passou de dois bloqueios para quatro no laudo. Continuar custa revisar resumos e sucessores corte a corte. Reduzir custa uma conferência das 138 entradas e perde atalhos de leitura. Redesenhar custa alterar e provar outro formato ou selo. A redução cabe no aval e usa formatos existentes. `CLAUDE.md:212`, `x_verif_m5.md:1`, `x_verif_m6.md:1`, `x_aval.txt:1`, `app/docs/LEIS.md:225`

**4. Forma exata.** Use `` - `<ID literal>` `` para cada ID do `CORTES.json` ausente dos dois blocos do índice na base `96ad814d3`. As setas desses IDs entram na regra. Preserve a seta, o destino e o seletor de item, quando houver. Retire só a descrição manual. A composição exata do conjunto na base Git está [nao verificado]. `app/docs/RELATO.md:3`, `bin/tests/test_leis_indice.sh:37`, `app/docs/LEIS.md:537`, `x_aval.txt:1`

**5. Próxima verificação.** Cobrar os 138 IDs no bloco correto, setas e itens fiéis, diff restrito a essas entradas e os três selos verdes na main. Dispensar resumos, atalhos de implementação e menção a cortes posteriores. O selo do índice passou na cópia. Main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:44`, `bin/tests/test_leis_indice.sh:92`, `x_aval.txt:1`

## 13/12 17:43 · sessao ab713d3ab77c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: contar abertos nas duas listas e dar PK à fixture B22 | onde: app/ponto/tests/test_o280_bateria_da_lei.py:175

### 1. Batidas, escala e resposta do juiz

A fixture usa a N12, escala 12×36 noturna, com marcos de **19:00–07:00**, intervalo previsto de **01:00–02:00** e **660 min previstos**. A âncora é 01/08/2026. A busca começa em 01/09 e, pela fase do vínculo sem foto de folga, encontra **D = 02/09/2026**, dia de trabalho, e **D+1 = 03/09/2026**, folga. `app/ponto/tests/test_o280_bateria_da_lei.py:1119–1123` · `app/ponto/tests/test_o280_bateria_da_lei.py:1213–1225` · `app/escala/models.py:1291–1303`

| Marca da fixture | Resposta do juiz |
|---|---|
| `id=1`, **E 19:00 em D** | Entrada do turno de D, pareada com a marca 2. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:231–235` · `app/ponto/turnos.py:1441–1458` |
| `id=2`, **S 07:00 em D+1** | Saída do mesmo turno, atribuído a D. Fecha **720 min**, sem pausa julgada. O motor indeniza **60 min** de intervalo. `app/ponto/turnos.py:297–320` · `app/ponto/turnos.py:1502–1505` · `app/ponto/motor_calculo_v2.py:3233–3240` |
| `id=3`, **E 07:05 em D+1** | Entrada de outro turno, **aberto em D+1**, sem saída. O adaptador publica a pergunta “Entrada sem saída em 03/09 07:05.” em `anomalias`. `app/ponto/turnos.py:1508–1509` · `app/ponto/adaptador_motor.py:99–115` |

### 2. Listas antes e depois da releitura

- **Janela de D.** O par 1–2 entra em `periodos`, com 720 min trabalhados e 60 indenizados. O aberto 3 fica fora da janela pela guarda do fim. `periodos_ft` fica vazia. `app/ponto/motor_calculo_v2.py:2852–2876` · `app/ponto/motor_calculo_v2.py:2913–2939`
- **Janela de D+1.** O par 1–2 fica fora pela guarda do início. O aberto 3 conserva o dia do juiz porque a herança exige que o candidato tenha saída. O 12×36 publica `turno_aberto=True` e zero minutos. O vínculo responde folga, então o ramo de `:2913` marca `folga_trabalhada=True` e o `append` de `:2937` põe o aberto em `periodos_ft`. `periodos` fica vazia. A pergunta já está em `anomalias`, lista própria. `app/ponto/motor_calculo_v2.py:2717` · `app/ponto/motor_calculo_v2.py:2782–2788` · `app/ponto/motor_calculo_v2.py:2852–2871` · `app/ponto/motor_calculo_v2.py:2913–2939` · `app/ponto/motor_calculo_v2.py:3214–3221`
- **Depois de `reler`.** As listas conservam os mesmos períodos. A releitura percorre ambas e, ao encontrar o aberto de D+1, soma **1** em `censo.abertos` e segue adiante. `leitura()` conta abertos só em `periodos` e devolve **`(0, 0, 0.0)`**, contra **`(1, 0, 0)`** na asserção. `app/ponto/tests/test_o280_bateria_da_lei.py:4471–4478` · `app/ponto/calculador/periodo.py:615–622` · `app/ponto/calculador/periodo.py:653–655` · `app/ponto/calculador/periodo.py:847` · `app/ponto/tests/test_o280_bateria_da_lei.py:165–177` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:251–257`

### 3. Regra e primeiro desvio

A **L-088** manda tratar o furo como pergunta em aberto. A **L-115** só dá papel de saída à última batida pela posição quando há **pausa fechada antes dela**. Aqui o intervalo é previsto no cadastro e não foi batido. A E de 07:05 segue aberta. Pelo **R3**, o dia conserva a soma dos pares fechados: **720 em D** e **zero em D+1**, com um aberto em D+1. O corte **RAZAO-FT-0412-0840** manda expressamente contar abertos em `periodos` **e** `periodos_ft`. O primeiro desvio que produz o vermelho é a contagem da bateria em `:175`, que já dá zero antes da releitura. `app/docs/LEIS.md:122` · `app/docs/LEIS.md:158` · `app/docs/PROMPTS.md:376–377` · `app/docs/PROMPTS.md:3477` · `app/ponto/tests/test_o280_bateria_da_lei.py:175`

Há um segundo defeito encoberto pela primeira asserção. `_B` fornece `.id`, enquanto a asserção seguinte lê `b[-1].pk` e o adaptador preenche `batida_id` pelo `pk`. Na fixture atual, acessar `.pk` levanta `AttributeError` e a pergunta sai com `batida_id=None`. Com `pk=id` na fixture B22, a pergunta sai com **`(03/09/2026, 3)`**. `app/ponto/tests/test_o280_bateria_da_lei.py:105–123` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256–257` · `app/ponto/adaptador_motor.py:108–115`

### 4. Onde cabe a cura e o que compartilha o caminho

A cura mínima cabe em **`test_o280_bateria_da_lei.py:175`**, contando abertos nas duas listas, e em **`test_o287_leg2_absurdos_do_esmeril.py:234–235`**, dando PK às marcas do B22. O mesmo leitor atende B19, B23, B32, B-O271b e B-O276. A propriedade `ResultadoMes.turnos_abertos` repete a contagem incompleta. O escritor mensal e o espelho já entregam as duas listas ao juiz do dia aberto, e a prova de tela/PDF injeta um aberto em FT e cobra **1**. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:204–228` · `app/ponto/tests/test_o280_bateria_da_lei.py:2700` · `app/ponto/tests/test_o280_bateria_da_lei.py:2715` · `app/ponto/motor_calculo_v2.py:427–429` · `app/ponto/services/fechamento.py:1282–1288` · `app/ponto/services/espelho.py:357–369` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:333–356`

O ramo de classificação também recebe **FT fechada**, como B32 e C26. Mover abertos para `periodos` mudaria quem entra no crédito de trechos fechados do dia aberto e no laço de DSR. **F3b** passa pela mesma releitura com uma FT **fechada** e cobra outra coisa: zerar campos residuais de HE. Já **C24** exige preservar **540 min de dobra autorizada** em FT. A correção da contagem do B22 preserva esses caminhos. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222–228` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:119–137` · `app/ponto/motor_calculo_v2.py:2961–2965` · `app/ponto/motor_calculo_v2.py:3018–3020` · `app/ponto/tests/test_o280_bateria_da_lei.py:4355–4376` · `app/ponto/tests/test_par_pelo_turno_he_c35.py:109–129`

### 5. Main `07659dc8a`

**O B22 antigo passa na sonda com o gabarito antigo. A exigência atual de um aberto em D+1 falha na main por outro caminho.** O juiz também dá a E de 07:05 a D+1. O motor antigo, porém, aplica a herança de **5 min** mesmo ao candidato sem saída e muda o dia do aberto para D. Na janela de D, os dois períodos caem em `periodos`, com **1 aberto, 720 trabalhados e 60 indenizados**, exatamente o que o teste antigo cobrava. Na janela isolada de D+1, a guarda descarta os dois períodos por estarem atribuídos a D. A pergunta do adaptador ainda traz D+1. A releitura mantém as listas. `07659dc8a:app/ponto/motor_calculo_v2.py:2660–2691` · `07659dc8a:app/ponto/motor_calculo_v2.py:2713–2716` · `07659dc8a:app/ponto/motor_calculo_v2.py:2776–2778` · `07659dc8a:app/ponto/adaptador_motor.py:72–80` · `07659dc8a:app/ponto/calculador/periodo.py:609–615` · `07659dc8a:app/ponto/calculador/periodo.py:647–649` · `07659dc8a:app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:209–214` · `07659dc8a:app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:245–250`

Executei em Python `-B`, em memória e sem gravar arquivos, o juiz, o motor, `reler` e `leitura` nas duas cópias, com cadastro equivalente e consultas substituídas por entradas em memória. Na cópia atual, repeti a sonda contando as duas listas e dando `pk=id` às marcas. As asserções de D, D+1 e do ID 3 passaram nessa sonda. Suíte integral, reprodução por porta de produção e efeito em dinheiro gravado ficam [nao verificado]. O B22 segue como vermelho da bateria, na fila indicada pela triagem. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:245–257` · `x_triagem_he_c35.md:17` · `x_emenda_v3.txt:1`

## 13/12 17:42 · sessao c07f2ea53d58 · - · - · origem=Ronald (tmux)

O contador da bateria perde o aberto em `leitura`, que só conta `periodos`. A releitura passa pelas duas listas e conta o aberto no censo, sem trocar o recipiente. A gravação mensal e o espelho também leem as duas listas pelo juiz do dia aberto. [app/ponto/tests/test_o280_bateria_da_lei.py:165]( /home/ronald/codex_ws/70f0081206ec0b7128ebf13abe25af6c282c8dd1/app/ponto/tests/test_o280_bateria_da_lei.py:165) · `app/ponto/calculador/periodo.py:615`, `app/ponto/calculador/periodo.py:653`, `app/ponto/services/fechamento.py:1282`, `app/ponto/services/espelho.py:357`

A correção mínima da contagem cabe em `app/ponto/tests/test_o280_bateria_da_lei.py:175`. A fixture do B22 também precisa expor `pk=id` localmente para que a asserção seguinte receba a identidade 3. `_B` só oferece `id`, a asserção acessa `.pk` e o adaptador preenche `batida_id` pelo `pk`. Trocar a asserção isoladamente para `.id` perde a anomalia no filtro. `app/ponto/tests/test_o280_bateria_da_lei.py:105`, `app/ponto/tests/test_o280_bateria_da_lei.py:117`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:234`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256`, `app/ponto/adaptador_motor.py:112`

A classificação do motor atende também aos pares fechados em folga de B32, E6 e C26. Mover os abertos de FT para `periodos` também muda os candidatos ao crédito parcial e ao DSR. F3b percorre a mesma releitura como FT fechada e trata de campos monetários residuais. A prova C24 da c35 exige que os 540 de HE autorizada sobrevivam em FT. `app/ponto/motor_calculo_v2.py:2913`, `app/ponto/motor_calculo_v2.py:2962`, `app/ponto/motor_calculo_v2.py:3019`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222`, `app/ponto/tests/test_par_pelo_turno_he_c28.py:145`, `app/ponto/tests/test_par_pelo_turno_he_c26.py:119`, `app/ponto/calculador/periodo.py:784`, `app/ponto/calculador/periodo.py:826`, `app/ponto/tests/test_o280_bateria_da_lei.py:4355`, `app/ponto/tests/test_par_pelo_turno_he_c35.py:109`

Executei em memória `_B`, `_bats`, `leitura` e `dia_aberto_descontada_a_sobra`, carregados por AST em Python 3 `-B`, com um aberto sintético de zero minutos em FT. A bateria devolveu `(0, 0, 0.0)`, o juiz devolveu um aberto e acessar `.pk` levantou `AttributeError`. O efeito na execução integral e em produção permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:105`, `app/ponto/tests/test_o280_bateria_da_lei.py:117`, `app/ponto/tests/test_o280_bateria_da_lei.py:165`, `app/ponto/juiz_dia_aberto.py:12`

## 13/12 17:41 · sessao 9116e53eb365 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir as remissões de pouso e trava | onde: app/docs/LEIS.md:456

**BLOQUEIA**

- `TRAVA-E-SITIO-1911` remete às ordens antigas de trava e cota. O corte seguinte substitui o item 2 e revoga a reserva do item 3. `app/docs/LEIS.md:456`, `app/docs/CORTES.json:1823`, `app/docs/BACKLOG.md:887`
- `POUSOS-CONDICIONAIS` e seu primeiro complemento remetem às condições originais. O segundo complemento corrige a condição 3 e exige suíte própria na VM para o LOTE7. `app/docs/LEIS.md:459`, `app/docs/LEIS.md:460`, `app/docs/CORTES.json:1855`
- `O10-D-CONSTROI-NA-VAGA` diz que o aval de pouso está no corte. O corte libera a construção e exige um `!` posterior para pousar. `app/docs/LEIS.md:469`, `app/docs/CORTES.json:1921`
- `E3-V10-QUAL-MAIN` remete às condições originais como regra de pouso. O complemento relê a condição 1, e o aval seguinte retira o bloqueio da condição 4. `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1533`

**FILA**

- `EXCECAO-NOMINAL-7` pode identificar o estado da cura como histórico e citar o substituto do item 2. `app/docs/LEIS.md:464`, `app/docs/CORTES.json:1884`, `app/docs/CORTES.json:1914`
- `APPLY-DXG-PASSIVO-11` perdeu a menção explícita ao aval na descrição. O BACKLOG registra o aval recebido e a parada na porta. `app/docs/LEIS.md:507`, `app/docs/BACKLOG.md:2606`
- Saíram atalhos do índice, inclusive o da skill de vagas Codex e o de `_portas_da_tarefa` em `LU-01`. A separação dos tetos segue documentada na skill, e a decisão do residual segue no corte. `x_diff_m6.txt:2`, `app/docs/LEIS.md:491`, `.claude/skills/codex-e-agentes/SKILL.md:47`, `app/docs/LEIS.md:420`, `app/docs/CORTES.json:1540`

Conferi **71/71**. As 14 redações literais batem, inclusive os dois bloqueios anteriores. Reconstruí o blob anterior com o diff e conferi os dois blobs. IDs, ordem, números e texto das 101 leis foram preservados. `x_diff_m6.txt:2`, `x_laco_m5.md:10`, `x_laco_m5.md:27`, `app/docs/LEIS.md:404`

O selo lê os IDs do índice. `relato` publica o arquivo inteiro. PROTEGE e inventário leem a tabela. O disjuntor usa o nome do anexo. `bin/tests/test_leis_indice.sh:37`, `bin/relato.sh:232`, `bin/tests/test_lei_protege_sitio.sh:49`, `app/folha/tests/_inventario_bateria.py:139`, `bin/disjuntor.py:2995`

Os três selos passaram na cópia. Commit indicado, main, produção, avais disponíveis só por caminho e RED do construtor [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`

## 13/12 17:37 · sessao c4da3947250f · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o sítio da decisão no DESENHO | onde: app/chamados/models.py:3712

1. `app/chamados/models.py:3700` identifica a colisão. A linha `3701` encaminha as vias de identidade sem colisão para outra porta. A decisão citada no aval está em `3712–3714`, que recusa o carimbo com `RECUSA_SEM_LASTRO` se a lâmpada do próprio marco não retornar `True`. A âncora fica fora dessa guarda (`app/chamados/models.py:3708–3709`, `x_aval.txt:1–2`).
2. A **4a** manda a pergunta ler a lâmpada da célula por marco. O aval D2 já exige `fato_do_marco_no_espelho`, e o código mantém a pergunta viva diante de colisão sem essa prova. A regra do DESENHO confere (`.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`, `app/docs/LEIS.md:97`, `app/docs/PROMPTS.md:2161`, `app/chamados/models.py:3712–3714`).
3. Fora a referência errada, o aval é compatível com a lei lida e preserva a fila vigente. A soltura vale só para `e10c9ea563dce40e300bdd19aff9404bf7ac2dde`, junção da c58 sobre a TELA `9782c400f`. Se a junção mudar, o roteiro recusa o pouso. A nova árvore precisa de novo opus final e inteira verde antes do merge e do deploy (`x_aval.txt:1`, `app/docs/BACKLOG.md:2006`, `x_fatos.txt:2–3`, `x_laudo_c58b.md:3–6`, `x_laudo_c58b.md:14–15`).

**Outros achados**

- A soltura pelo `DESENHO` direto não grava vínculo de árvore no B3. A comparação do índice é a trava descrita no roteiro. Registro efetivo da soltura e inteira verde da junção em produção: [nao verificado] (`bin/disjuntor.py:1903–1918`, `x_fatos.txt:3`, `x_laudo_c58b.md:15–16`).
- Dois textos ainda descrevem colisão como terminal sem a ressalva da lâmpada (`app/chamados/services/validacao.py:260`, `app/chamados/catalogo/recusa.py:28`).

## 13/12 17:36 · sessao 9101d923ce10 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: achado | proximo: Code confere o RED e a suite, depois opus verifica | onde: app/docs/LEIS.md:404

Apliquei as **14 redações literais** e corrigi **57 remissões adicionais**, sendo 6 setas numeradas e 51 descrições. Conferi **138 de 138** entradas acrescentadas em relação a `24802d48a` contra os registros inteiros de `CORTES.json`. Das 124 entradas de D2, 67 dispensaram alteração. Os 138 IDs, a ordem e as 101 linhas de lei numeradas foram preservados. Só `app/docs/LEIS.md` mudou na cópia. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:581`

As sete setas excluídas por D1 ficaram como estavam na referência local, com o número da lei e sem qualificador. Os avais mencionados apenas por caminho em `CORTES.json`, o estado da main atual e produção ficam [nao verificado]. `app/docs/LEIS.md:530`, `app/docs/LEIS.md:536`, `app/docs/CORTES.json:1494`, `app/docs/CORTES.json:1931`

**RED-CERTO na cópia.** Antes da edição, a prova em memória rejeitou 71 de 71 redações anteriores. Depois, aceitou as 71 novas. O mutante restaurou, uma linha por vez, a redação do hash-base, reinstalando o ponteiro antigo, removendo o qualificador da seta ou restaurando a descrição parcial. As 71 restaurações foram rejeitadas. A prova ficou em memória para manter a entrega em um arquivo. `app/docs/LEIS.md:402`, `app/docs/LEIS.md:404`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:581`

Os três selos passaram na cópia. `test_leis_indice` contou 101 leis, `test_inventario_gerador` passou 30 casos e `test_mapa_juizes` encontrou 78 referências em 6 famílias. A certificação fica com o Code e o opus. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`

### 14 trocas literais de D1

| Linha | Motivo | Corte |
|---|---|---|
| `app/docs/LEIS.md:404` | O corte reúne o recebimento sem comprovante e a correção do texto. | `app/docs/CORTES.json:1417` |
| `app/docs/LEIS.md:406` | O corte reúne a fração de 14 dias, a correção do template e a conferência do mínimo nas demais frações. | `app/docs/CORTES.json:1431` |
| `app/docs/LEIS.md:420` | O corte reúne dono admin, chamado e rota para o residual `decidir`. | `app/docs/CORTES.json:1536` |
| `app/docs/LEIS.md:421` | O corte registra o efeito de histórico e `None` sobre dono e porta. | `app/docs/CORTES.json:1543` |
| `app/docs/LEIS.md:424` | O corte institui o balde da Folha e substitui o mapeamento O261. | `app/docs/CORTES.json:1564` |
| `app/docs/LEIS.md:425` | A partição do app cobre uma cláusula. O corte também destina a resposta sem texto à cura no escritor. | `app/docs/CORTES.json:1571` |
| `app/docs/LEIS.md:426` | O corte registra qual porta a rota do dono deve alcançar. | `app/docs/CORTES.json:1578` |
| `app/docs/LEIS.md:428` | O corte registra a identificação por episódio e o efeito da foto fora do prazo. | `app/docs/CORTES.json:1592` |
| `app/docs/LEIS.md:440` | O corte explicita o reinício e o registro de cada recobrança. | `app/docs/CORTES.json:1676` |
| `app/docs/LEIS.md:452` | O corte reúne a leitura do status, o escritor único e a distinção antes do encerramento. | `app/docs/CORTES.json:1774` |
| `app/docs/LEIS.md:479` | O corte define a extensão do botão à proposta do proponente. | `app/docs/CORTES.json:1994` |
| `app/docs/LEIS.md:524` | O corte registra a entrada imediata, a aplicação a novas obras e as duas exceções de transição. | `app/docs/CORTES.json:2601` |
| `app/docs/LEIS.md:528` | A L-002 dá o lastro. O corte determina a chamada do cartório ao juiz. | `app/docs/CORTES.json:1987` |
| `app/docs/LEIS.md:529` | A L-002 dá o lastro. O corte define a semântica de GPS, os leitores e o escopo da migração. | `app/docs/CORTES.json:1788` |

### 57 correções encontradas em D2

| Linha | Motivo | Corte |
|---|---|---|
| `app/docs/LEIS.md:402` | A sucessão cobre a medida do predicado. A declaração e a pergunta vigente estão no corte. | `app/docs/CORTES.json:1403` |
| `app/docs/LEIS.md:410` | O sucessor retira o horário. As guardas do aval original estão no corte. | `app/docs/CORTES.json:1459` |
| `app/docs/LEIS.md:411` | Além do responsável, o corte define registro, prova e andamento da fila. | `app/docs/CORTES.json:1466` |
| `app/docs/LEIS.md:412` | O aval dos seis hashes inclui o push e a cura do hook. | `app/docs/CORTES.json:1473` |
| `app/docs/LEIS.md:413` | A suspensão também exige registro e medição para E3-RESTO-R2. | `app/docs/CORTES.json:1480` |
| `app/docs/LEIS.md:414` | O limite ao template vem com relato e guarda da cura. | `app/docs/CORTES.json:1487` |
| `app/docs/LEIS.md:415` | A substituição trata de P13/P14/P19. O corte indica o aval para os demais termos. | `app/docs/CORTES.json:1494` |
| `app/docs/LEIS.md:416` | A liberação de B3 inclui parada se o opus reprovar. | `app/docs/CORTES.json:1501` |
| `app/docs/LEIS.md:417` | A suite e o opus vêm com parada em caso de reprovação. | `app/docs/CORTES.json:1508` |
| `app/docs/LEIS.md:418` | O sucessor substitui o item 2. O corte conserva os demais itens. | `app/docs/CORTES.json:1522` |
| `app/docs/LEIS.md:432` | A direção B também define o que é futuro e suas exceções. | `app/docs/CORTES.json:1620` |
| `app/docs/LEIS.md:433` | A remoção com trilha depende de medição e aval próprio para retroativo. | `app/docs/CORTES.json:1627` |
| `app/docs/LEIS.md:441` | O encerramento das voltas também define guarda, matriz e efeito na fila. | `app/docs/CORTES.json:1690` |
| `app/docs/LEIS.md:443` | O estacionamento define os insumos da F1, sua posição na fila e o estado do B3. | `app/docs/CORTES.json:1704` |
| `app/docs/LEIS.md:444` | As condições de restart vêm com roteiro e prazo de três horas. | `app/docs/CORTES.json:1711` |
| `app/docs/LEIS.md:445` | A exceção também disciplina selo, histórico e conduta pós-HOOKMSG. | `app/docs/CORTES.json:1718` |
| `app/docs/LEIS.md:446` | A declaração e a forma em lote vêm com a migração do C6 e provas. | `app/docs/CORTES.json:1725` |
| `app/docs/LEIS.md:447` | A migração dos emissores também envolve predicado, supra e guardas. | `app/docs/CORTES.json:1732` |
| `app/docs/LEIS.md:448` | A unidade do corte anterior dá origem ao juiz. Predicado, leitores e selos estão neste corte. | `app/docs/CORTES.json:1739` |
| `app/docs/LEIS.md:455` | O registro das oito respostas vem com regras dos REDs e ordem de pouso. | `app/docs/CORTES.json:1802` |
| `app/docs/LEIS.md:456` | O brief da BUG-PAR recebe sítio e RED. As prioridades de trava e cota estão no corte. | `app/docs/CORTES.json:1810` |
| `app/docs/LEIS.md:457` | Os sucessores tratam da rota de aceite. O corte guarda a regra de uso e medição original. | `app/docs/CORTES.json:1818`, `app/docs/PROMPTS.md:2853`, `app/docs/PROMPTS.md:3435` |
| `app/docs/LEIS.md:458` | A dependência mais restritiva é uma cláusula. Há outros critérios de RED e decisões sobre posto e app. | `app/docs/CORTES.json:1826` |
| `app/docs/LEIS.md:459` | O corte também manda fazer o handoff e registra guardas próprias por lote. | `app/docs/CORTES.json:1834` |
| `app/docs/LEIS.md:460` | A ordem vem com condições de comboio e comparação entre VM e pista. | `app/docs/CORTES.json:1842` |
| `app/docs/LEIS.md:461` | O registro do juiz vem com provas de pouso, correção de condição e conduta para bloqueios. | `app/docs/CORTES.json:1850` |
| `app/docs/LEIS.md:462` | Os itens 1–3 pedem leitura além do registro. O item 4 tem condições e posição na fila. | `app/docs/CORTES.json:1858` |
| `app/docs/LEIS.md:463` | O pagamento registrado também exige cadastro em tela, trilha e medição. | `app/docs/CORTES.json:1874` |
| `app/docs/LEIS.md:464` | A exceção de um hash vem com selo e guarda do histórico. O registro também informa o estado da cura. | `app/docs/CORTES.json:1882` |
| `app/docs/LEIS.md:465` | A autoridade de `em_rollout` vem com tela, migração do vigia e guardas. | `app/docs/CORTES.json:1889` |
| `app/docs/LEIS.md:466` | A extensão a cinco fatias preserva a ordem e exige reconferência. | `app/docs/CORTES.json:1896` |
| `app/docs/LEIS.md:467` | A antecipação das leituras vem com medição e limite de tentativas da sonda. | `app/docs/CORTES.json:1903` |
| `app/docs/LEIS.md:468` | O corte também fixa os controles do RED e destina a cura do hook ao pré-desenho. | `app/docs/CORTES.json:1910` |
| `app/docs/LEIS.md:469` | O aval de construção inclui cruzamento de arquivos, provas e aval de pouso. | `app/docs/CORTES.json:1917` |
| `app/docs/LEIS.md:471` | O sucessor cobre os itens 2–4. O corte indica o aval para o restante. | `app/docs/CORTES.json:1931`, `app/docs/PROMPTS.md:2460` |
| `app/docs/LEIS.md:472` | A descrição nomeava o ensaio e a auditoria. O roteiro está no aval indicado. | `app/docs/CORTES.json:1938`, `app/docs/PROMPTS.md:2461` |
| `app/docs/LEIS.md:473` | A rota é a do pré-opus da espinha. Os itens 1, 2, 4 e 5 seguem pelo aval indicado. | `app/docs/CORTES.json:1945`, `app/docs/PROMPTS.md:2462` |
| `app/docs/LEIS.md:474` | Série, contador e folha são os assuntos. As decisões estão no aval indicado. | `app/docs/CORTES.json:1952`, `app/docs/PROMPTS.md:2463` |
| `app/docs/LEIS.md:481` | A janela também restringe quais pousos ficam suspensos. | `app/docs/CORTES.json:2015` |
| `app/docs/LEIS.md:482` | O ato fixa executor e horário, além da competência. | `app/docs/CORTES.json:2022` |
| `app/docs/LEIS.md:483` | A espera é do pouso. O corte determina que a preparação prossiga. | `app/docs/CORTES.json:2029` |
| `app/docs/LEIS.md:491` | O corte histórico fixa 1 opus e 3 Codex. A ordem citada trata do teto de opus. | `app/docs/CORTES.json:2225`, `app/docs/PROMPTS.md:3243` |
| `app/docs/LEIS.md:496` | O corte fixa a leitura do estado anterior ao ato e o destino da opção B. | `app/docs/CORTES.json:2353` |
| `app/docs/LEIS.md:499` | A reordenação vem com caso de prova e condição para o teto de jornada. | `app/docs/CORTES.json:2377` |
| `app/docs/LEIS.md:502` | O aval posterior substitui integralmente o limite da v5. | `app/docs/CORTES.json:2401`, `app/docs/PROMPTS.md:2853` |
| `app/docs/LEIS.md:504` | Além do censo de F6 e de M1, o corte aceita a leitura de M2. | `app/docs/CORTES.json:2417` |
| `app/docs/LEIS.md:506` | A via escolhida vem com guardas, migration e provas. | `app/docs/CORTES.json:2433` |
| `app/docs/LEIS.md:507` | O registro decide a prevalência da hora declarada e documenta o impedimento do apply. | `app/docs/CORTES.json:2449` |
| `app/docs/LEIS.md:517` | A retomada vem com ordem, pousos autorizados e prova do despacho. | `app/docs/CORTES.json:2545` |
| `app/docs/LEIS.md:521` | A limpeza é condicionada a censo de leitores, guardas e aceite. | `app/docs/CORTES.json:2577` |
| `app/docs/LEIS.md:522` | A retirada e o fechamento da cura vêm com lista de sítios, guardas e aceite. | `app/docs/CORTES.json:2585` |
| `app/docs/LEIS.md:574` | A L-129 registra dono e fio único. As condições de pouso estão no corte. | `app/docs/LEIS.md:151`, `app/docs/CORTES.json:1515` |
| `app/docs/LEIS.md:576` | A L-002 dá lastro ao juiz único. Porta, leitores e RED são específicos deste corte. | `app/docs/LEIS.md:60`, `app/docs/CORTES.json:1767` |
| `app/docs/LEIS.md:577` | A L-130 dá lastro à regra da resposta. O corte registra o nascimento do juiz e identifica a face SQL. | `app/docs/LEIS.md:153`, `app/docs/CORTES.json:1866` |
| `app/docs/LEIS.md:579` | A L-097 dá lastro à janela de HE. O corte fixa escopo da âncora, guardas e provas. | `app/docs/LEIS.md:117`, `app/docs/CORTES.json:2441` |
| `app/docs/LEIS.md:580` | A L-002 dá lastro ao juiz único. A classificação das sobras e seus leitores estão no corte. | `app/docs/LEIS.md:60`, `app/docs/CORTES.json:2481` |
| `app/docs/LEIS.md:581` | A L-002 dá lastro ao juiz único. O predicado do dia aberto descontada a sobra e seus leitores estão no corte. | `app/docs/LEIS.md:60`, `app/docs/CORTES.json:2489` |

## 13/12 17:29 · sessao c7dce332667f · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir as remissões ao que cada destino sustenta | onde: app/docs/LEIS.md:404

1. **Regra.** O índice exige uma entrada por corte e origem fiel. A remissão ao próprio corte basta quando ele contém a decisão. Um destino apresentado como regra inteira precisa cobrir todas as cláusulas. Se uma `L-NNN` dá só o lastro, a linha deve explicitar isso. O aval autoriza editar o índice dos 138 IDs e preserva o texto das leis. O selo confere presença e estrutura. `app/docs/LEIS.md:3`, `app/docs/LEIS.md:140`, `app/docs/CORTES.md:3`, `app/docs/BACKLOG.md:899`, `x_aval.txt:1`, `bin/tests/test_leis_indice.sh:34`, `bin/tests/test_leis_indice.sh:65`, `x_verif_m5.md:5`

2. **REDUZIR ESCOPO.** Os bloqueios passaram de 1 para 2 no mesmo arquivo. **Continuar** com ponteiros de implementação preserva o atalho para o código, mas custa conferir cláusula por cláusula e deixa de fora o que o ponteiro omite. **Reduzir** custa revisar só as remissões abaixo e abre mão dos atalhos de implementação. **Redesenhar** custa mudar e provar o formato ou o selo, deixando a entrega imediata dependente de outro trabalho. A redução cabe no aval e mantém os 138 IDs. `CLAUDE.md:212`, `x_verif_m4.md:1`, `x_verif_m5.md:1`, `x_aval.txt:1`

3. **Texto exato das 12 remissões a substituir.** `app/docs/LEIS.md:404`, `app/docs/LEIS.md:524`, `app/docs/CORTES.md:534`, `app/docs/CORTES.md:536`

```markdown
- `RESPOSTAS-COERENCIA-1.1` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `RESPOSTAS-COERENCIA-1.3` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-01` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-02` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-05` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-06` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-07` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-09` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-21` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `E3-STATUS-JUIZ (ADR 0002 D4)` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `END-L1-1800` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `PETREA-CODEX-JA-1212-0950` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
```

4. **Fora dos 32.** Li as entradas de 106 IDs e confrontei as 11 setas numeradas com seus destinos. Nove setas dão lastro parcial. Por exemplo, L-130 trata da resposta, enquanto `CORTE-RESSUSCITAR-TEM-DONO` decide também quem recebe a pergunta e quando ela vai ao DP. As duas setas para L-131 e L-132 já declaram o item. A conferência cláusula por cláusula das demais entradas fica [nao verificado]. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:538`, `app/docs/LEIS.md:153`, `app/docs/CORTES.md:606`

```markdown
- `DST-L2-1800` -> **L-002** (lastro; decisao especifica no proprio corte)
- `JUIZ-TEM-GPS-NASCE` -> **L-002** (lastro; decisao especifica no proprio corte)
- `COMPLEMENTO-1-CORTE-U163-NO-K6` -> **L-092** (lastro; decisao especifica no proprio corte)
- `CORTE-U163-NO-K6` -> **L-092** (lastro; decisao especifica no proprio corte)
- `CORTE-BUG-PAR-FORA163` -> **L-092** (lastro; decisao especifica no proprio corte)
- `F5-L1-VALE-L130-1811` -> **L-130** (lastro; decisao especifica no proprio corte)
- `CORTE-RESSUSCITAR-TEM-DONO` -> **L-130** (lastro da resposta; dono e destino no proprio corte)
- `RESPOSTAS-1711-1050` -> **L-130** (lastro da ressuscitacao; demais decisoes no proprio corte)
- `CORTE-F2-RESSUSCITAR-GRAVA-ATO` -> **L-130** (lastro da resposta; ato e guardas no proprio corte)
```

5. **Fecho.** O próximo verificador deve cobrar os 138 IDs preservados, textos e numeração de lei intactos e cada remissão conferida contra o corte inteiro. Destino parcial deve declarar seu alcance e apontar para o corte. O pronto da obra exige os três selos verdes na main. Hash Git, main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:42`, `x_verif_m5.md:15`, `x_aval.txt:1`

## 13/12 17:25 · sessao dd16e58ea193 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: remeter os dois cortes de coerência ao próprio texto | onde: app/docs/LEIS.md:404

**BLOQUEIA**

- `RESPOSTAS-COERENCIA-1.1`: `estado_inicial` cobre o recebimento sem anexo. O corte também manda corrigir o texto do modelo, que ainda diz que o lançamento é recusado. `app/docs/LEIS.md:404`, `app/docs/CORTES.json:1421`, `app/ponto/services/ausencia.py:926`, `app/ponto/models.py:587`
- `RESPOSTAS-COERENCIA-1.3`: `violacoes_de_fracionamento` cobre a regra dos 14 dias. O corte também manda corrigir o aviso da tela, cuja redação já foi ajustada no template. A remissão cobre só o predicado. `app/docs/LEIS.md:406`, `app/docs/CORTES.json:1435`, `app/ferias/models.py:264`, `app/templates/ferias/agendar.html:10`

**FILA**

- O leitor do selo aceitou `LU-15` dentro de comentário no teste em memória. `bin/tests/test_leis_indice.sh:37`
- Reproduzi em memória a segunda âncora HTML sem aspas ignorada e a pergunta duplicada da FILA reduzida à última ocorrência. Existência de produtor atual [nao verificado]. `app/folha/tests/_inventario_bateria.py:41`, `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:131`

**Conferido.** `LU-15` e `LEI-RESOLVER-COM-PERGUNTA-ABERTA` foram curados. Abri os 12 destinos mantidos e encontrei as duas remissões parciais acima. As 20 trocas retiraram endereços de código, alguns ausentes do próprio corte, como `folga_trabalhada_no_6x1` e `escopo_host`. As decisões seguem nos cortes. `app/docs/LEIS.md:404`, `app/docs/LEIS.md:524`, `app/docs/LEIS.md:434`, `app/docs/LEIS.md:492`, `app/docs/CORTES.json:2005`, `app/docs/CORTES.json:2571`

Os blobs do diff conferem. IDs, textos, números e ordem foram preservados. O selo passou com 101 leis e continua conferindo a presença dos IDs e a estrutura da tabela. `app/docs/LEIS.md:397`, `bin/tests/test_leis_indice.sh:37`, `bin/tests/test_leis_indice.sh:65`

O `relato` publica o arquivo inteiro. O selo de proteção e o inventário leem a tabela de leis. O disjuntor controla o anexo pelo nome. `bin/relato.sh:232`, `bin/tests/test_lei_protege_sitio.sh:49`, `app/folha/tests/_inventario_bateria.py:139`, `bin/disjuntor.py:2995`

Main, produção, demais selos e o RED do construtor [nao verificado].

## 13/12 17:21 · sessao d932dbfa67c9 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e os mutantes, depois opus verificar | onde: app/docs/LEIS.md:434

Das 32 entradas do anexo, 20 passaram a remeter ao próprio corte no formato de `CORTE-CADERNO-1330-3-DONO-DO-DIA`, e 12 conservaram a referência original. O diff tem apenas essas 20 substituições. Todos os IDs, textos e números de lei foram preservados. Entrega sem commit. [app/docs/LEIS.md:397](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-171700/app/docs/LEIS.md:397), [app/docs/LEIS.md:487](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-171700/app/docs/LEIS.md:487) [nao verificado]

### Censo das 32 entradas

| Linha | ID | Veredito e motivo |
|---|---|---|
| `app/docs/LEIS.md:397` | `PROPORCAO-POR-RISCO` | **Próprio corte.** `main` classifica o diff e rejeita B indevida. O corte também determina a sequência de verificações e o smoke. `bin/selo_proporcao.py:163`, `app/docs/CORTES.json:1372` |
| `app/docs/LEIS.md:398` | `PROPORCAO-POR-RISCO-B3-RESPOSTA` | **Próprio corte.** `motivo_b` classifica um caminho com a lista recebida. O corte exige que todos os arquivos da obra passem e condiciona a ampliação da lista a novo corte. `bin/selo_proporcao.py:110`, `bin/selo_proporcao.py:151`, `app/docs/CORTES.json:1379` |
| `app/docs/LEIS.md:399` | `PROPORCAO-POR-RISCO-DOCS-E-PWA` | **Próprio corte.** `motivo_b` aplica listas recebidas. O corte nomeia a inclusão de `app/docs/*.md` e as três exceções de PWA. `bin/selo_proporcao.py:110`, `app/docs/CORTES.json:1386` |
| `app/docs/LEIS.md:403` | `O168-JUIZ-DO-VEREDITO` | **Próprio corte.** O método lista respostas sem veredito. O corte também determina que o CSF use esse predicado para decidir sobre o pai ou destino seguro. `app/chamados/models.py:2022`, `app/ponto/supra_juiz.py:728`, `app/docs/CORTES.json:1414` |
| `app/docs/LEIS.md:404` | `RESPOSTAS-COERENCIA-1.1` | **Mantém.** `estado_inicial` recebe ausência sem anexo em `aguardando_documento` quando o tipo exige o comprovante. `app/ponto/services/ausencia.py:926`, `app/docs/CORTES.json:1421` |
| `app/docs/LEIS.md:405` | `RESPOSTAS-COERENCIA-1.2` | **Próprio corte.** `vencendo` só aceita períodos adquiridos na janela. A classe `vencido` e sua exibição separada também fazem parte do corte. `app/ferias/models.py:255`, `app/ferias/views.py:37`, `app/docs/CORTES.json:1428` |
| `app/docs/LEIS.md:406` | `RESPOSTAS-COERENCIA-1.3` | **Mantém.** O juiz cobra uma fração de pelo menos 14 dias pelo máximo da lista. As demais frações entram na contagem, sem mínimo individual nesse predicado. `app/ferias/models.py:251`, `app/ferias/models.py:264`, `app/docs/CORTES.json:1435` |
| `app/docs/LEIS.md:419` | `E3-V10-DEGRAU-DONO-E-PORTA` | **Próprio corte.** `_portas_da_tarefa` escolhe dono e rota a partir de ações e ofertas já apuradas. O corte também fixa o juiz do vencimento e manda contar os dias sem porta. `app/chamados/services/tarefa_do_dia.py:790`, `app/docs/CORTES.json:1533` |
| `app/docs/LEIS.md:420` | `LU-01` | **Mantém.** `_portas_da_tarefa` seleciona a porta do chamado e publica o dono do residual `decidir` pela escada de verbos. `app/chamados/services/tarefa_do_dia.py:839`, `app/chamados/services/tarefa_do_dia.py:864`, `app/chamados/juizes.py:1917`, `app/docs/CORTES.json:1540` |
| `app/docs/LEIS.md:421` | `LU-02` | **Mantém.** Residuais históricos ou `None` ficam fora da seleção. Sem outra ação alcançável, a rota fica vazia. `app/chamados/services/verbos.py:18`, `app/chamados/services/tarefa_do_dia.py:833`, `app/docs/CORTES.json:1547` |
| `app/docs/LEIS.md:422` | `LU-03` | **Próprio corte.** A função publica a ação direta do admin como porta. O corte também manda o vigia ler o juiz para preencher seus baldes. `app/chamados/services/tarefa_do_dia.py:852`, `app/chamados/services/vigia_fio.py:644`, `app/docs/CORTES.json:1554` |
| `app/docs/LEIS.md:424` | `LU-05` | **Mantém.** `DONO_DO_FIO` põe `ninguem` no balde próprio `sem_acao_disponivel` da Folha. `app/folha/retrato_folha.py:228`, `app/docs/CORTES.json:1568` |
| `app/docs/LEIS.md:425` | `LU-06` | **Mantém.** O corte nomeia `particao_do_app` como regra única e remete a cura de resposta sem texto a outro corte. A partição lê o juiz da resposta. `app/chamados/services/pergunta_no_app.py:106`, `app/docs/CORTES.json:1575` |
| `app/docs/LEIS.md:426` | `LU-07` | **Mantém.** `_portas_da_tarefa` publica `porta_app` quando o dono é o colaborador. `app/chamados/services/tarefa_do_dia.py:844`, `app/docs/CORTES.json:1582` |
| `app/docs/LEIS.md:428` | `LU-09` | **Mantém.** O fluxo seleciona a pergunta pela `batida_origem` e trata a foto mesmo fora do prazo. `app/api/foto_recebida.py:38`, `app/api/foto_recebida.py:99`, `app/docs/CORTES.json:1596` |
| `app/docs/LEIS.md:434` | `LU-15` | **Próprio corte.** `q_dos_fatos` filtra perguntas por motivo, data e marco. O corte define a identidade do chamado pela chave do catálogo e pelo dia do fato. `app/chamados/models.py:3283`, `app/docs/CORTES.json:1638` |
| `app/docs/LEIS.md:440` | `LU-21` | **Mantém.** `recobrar_questionario` renova o prazo do chamado e registra a recobrança na auditoria. `app/chamados/services/disputa_emissao.py:1872`, `app/chamados/services/disputa_emissao.py:1889`, `app/docs/CORTES.json:1680` |
| `app/docs/LEIS.md:449` | `GRADE-FOLGA-JUIZ (GRADE-v5)` | **Próprio corte.** O predicado julga uma folga candidata. O corte também fixa o universo da pessoa e nomeia o juiz que seleciona a folga do dia. `app/ponto/precedencia.py:206`, `app/ponto/precedencia.py:212`, `app/docs/CORTES.json:1750` |
| `app/docs/LEIS.md:450` | `VETO-EC-NONE + JUIZ-MOTIVO-DO-VETO` | **Próprio corte.** `motivo_do_veto` devolve a razão do veto. O corte abrange cinco módulos, o efeito de cadastro e a passagem do ato humano com trilha. `app/ponto/services/furos_vetados.py:30`, `app/docs/CORTES.json:1757` |
| `app/docs/LEIS.md:452` | `E3-STATUS-JUIZ (ADR 0002 D4)` | **Mantém.** `status_do_dia_lavrado` delega ao mesmo juiz em lote a decisão entre o estado lavrado e o anterior ao encerramento. `app/ponto/status_dia.py:201`, `app/docs/CORTES.json:1778` |
| `app/docs/LEIS.md:453` | `FIO-E0-V4 (FIO-COM-ASSENTO-E0)` | **Próprio corte.** `tarefa_do_dia` responde por ações, donos e portas. O corte também condiciona a existência do juiz à retirada certificada dos cinco respondedores anteriores. `app/chamados/services/tarefa_do_dia.py:1240`, `app/docs/CORTES.json:1785` |
| `app/docs/LEIS.md:479` | `END-L1-1800` | **Mantém.** `botao_da_proposta` decide a oferta a partir da proposta e do vínculo, inclusive para propostas fora da C7. `app/escala/services/cadastro_realidade.py:907`, `app/docs/CORTES.json:1998` |
| `app/docs/LEIS.md:480` | `END-L2-1800` | **Próprio corte.** O predicado identifica o 6x1 com A2 ou A8. A ação no Plano de Folgas e a supressão do botão de troca são decididas pelos consumidores. `app/escala/services/cadastro_realidade.py:795`, `app/escala/services/cadastro_realidade.py:886`, `app/escala/services/cadastro_realidade.py:922`, `app/docs/CORTES.json:2005` |
| `app/docs/LEIS.md:492` | `LEI-RESOLVER-COM-PERGUNTA-ABERTA-2311-1306` | **Próprio corte.** `veredito_celula` executa o ato sob trava. O calendário decide a oferta do botão, que também faz parte do corte. `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`, `app/docs/CORTES.json:2326` |
| `app/docs/LEIS.md:500` | `RESPOSTA-LEI-C20-PURO-2311-1450` | **Próprio corte.** A função confere a trava e relê o dono. O corte também muda o que o C20 consulta e situa a entrega depois da F5. `app/chamados/services/trava_do_colaborador.py:87`, `app/chamados/juizes.py:1174`, `app/docs/CORTES.json:2390` |
| `app/docs/LEIS.md:508` | `PARCIAL-BORDA-V2-2511` | **Próprio corte.** A função julga a borda da batida real pela direção. O corte também preserva a regra inclusiva do marco previsto e determina o uso do juiz pelo suprajuiz. `app/ponto/turnos.py:2743`, `app/docs/CORTES.json:2459` |
| `app/docs/LEIS.md:511` | `FOLGA-ALCANCA-O-DIA-0312-0950` | **Próprio corte.** `alterar_folga` é uma das portas. O corte abrange também `lancar_folga`, o DIFF antes da gravação e a decisão por competência. `app/escala/folgas.py:318`, `app/escala/folgas.py:422`, `app/docs/CORTES.json:2499` |
| `app/docs/LEIS.md:513` | `ESPELHO-ONLINE-0312-1810` | **Próprio corte.** O skill registra a premissa da folha on-line e os efeitos para o DP. O corte também decide três aplicações concretas, incluindo aviso e trilha no caso 8. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`, `app/docs/CORTES.json:2515` |
| `app/docs/LEIS.md:514` | `TELA-JUIZ-DESTINO-0312-2200` | **Próprio corte.** `destino_volta` valida o destino. O corte também manda todas as portas de volta e a ponte WebView consultarem o juiz. `app/core/respostas.py:80`, `app/core/views.py:1231`, `app/api/views.py:3007`, `app/docs/CORTES.json:2522` |
| `app/docs/LEIS.md:520` | `SELO-SO-QUANDO-MUDA-1212-0840` | **Próprio corte.** `escopo_host` decide o alcance da bateria intermediária. O corte também fixa a bateria completa no pouso e manda retirar a segunda execução do disjuntor. `bin/suite_impacto.py:199`, `app/docs/CORTES.json:2571` |
| `app/docs/LEIS.md:523` | `PETREA-CODEX-1212-0945` | **Próprio corte.** A cláusula atual incorpora a antecipação da reescrita pelo aval das 09:50. O prazo original das 09:45 fica registrado no próprio corte. `CLAUDE.md:293`, `CLAUDE.md:303`, `app/docs/CORTES.json:2595`, `app/docs/CORTES.json:2603` |
| `app/docs/LEIS.md:524` | `PETREA-CODEX-JA-1212-0950` | **Mantém.** A cláusula declara vigência imediata, aplica o marco de abertura das obras e cita DIETA-CODEX e HOOK-STOP-9G no rito anterior. `CLAUDE.md:297`, `CLAUDE.md:303`, `app/docs/CORTES.json:2603` |

### RED e verificações locais

- A checagem em memória acusou as 20 remissões na base e passou com a edição. Cada mutante restaurou, em uma cópia em memória, a antiga remissão `regra viva em ...` de uma única linha, preservando seu ID e as outras 19 correções. Cada mutante fez a checagem acusar exatamente a linha restaurada. Não há arquivo de teste novo na cópia. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:434`, `app/docs/LEIS.md:492`, `app/docs/LEIS.md:523`
- Passaram na cópia `test_leis_indice`, `test_inventario_gerador` (28 + 2 testes) e `test_mapa_juizes`. O selo do índice verifica os IDs e por isso também passou na base. `bin/tests/test_leis_indice.sh:34`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`
- Certificação pelo Code e pelo opus, execução na main e dados de produção [nao verificado].

_3072 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
