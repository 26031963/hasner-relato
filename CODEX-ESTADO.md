# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 11:28** · publicado em **17/12/2026 11:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 11:28 · sessao c64d838abd9b · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | obra abre nao | proximo: fechar as perguntas de lei e medir o estoque em leitura | onde: app/docs/BACKLOG.md:1507

O dossiê pode seguir. A vaga de construtor continua condicionada ao pouso de `competencia_ja_paga`, que a cópia ainda registra na fila. O aval novo determina a ordem de execução: origem, DIFF do passivo pela porta e `!` próprio antes do apply. A dispensa da condição de fila está [nao verificado]. O `RELATO.md:2` desta cópia trata da O10-D. A instrução de estacionar a O155 e preservar a 09 guardada vem do aval colado. `app/docs/GRADE-MESTRA.md:911`, `app/docs/BACKLOG.md:1507`, `app/docs/BACKLOG.md:2006`, `app/docs/RELATO.md:5306`, `x_2_aval.txt:1–2`.

## 1. Mapa

**O gerador da cópia respeita `EscalaColaborador.data_fim`. A brecha é `Colaborador.data_demissao` ficar fora da decisão de nascimento.** O gerador e o regenerador chamam `vinculo_cobre_a_data` antes de calcular e criar. Esse juiz aceita o início e o fim declarados inclusive e exclui o inativo sem fim. O hash foi fornecido como identificação da cópia. A correspondência com a `main` de hoje está [nao verificado]. [app/escala/alimentacao.py:197](/home/ronald/codex_ws/73f009e4d5c9fd536c3526a7921adae86fb7ffd0/app/escala/alimentacao.py:197), [app/ponto/portas/celula.py:1033](/home/ronald/codex_ws/73f009e4d5c9fd536c3526a7921adae86fb7ffd0/app/ponto/portas/celula.py:1033), `app/ponto/portas/celula.py:281–307`, `app/ponto/portas/celula.py:332–352`.

| Caminho | O que a cópia permite |
|---|---|
| Demissão com vínculo sem fim | Um vínculo ainda ativo continua cobrindo o dia. A porta comum já recusa **novo** vínculo de pessoa desligada e pede readmissão. `app/escala/alimentacao.py:197–224`, `app/colaboradores/services/vinculo.py:92–99`. |
| Vínculo começa depois de D | Se já estava cadastrado, `fechar_vinculos_ativos` passa só os ativos e `fechar_vigencia` recusa fechar com `fim < início`. O vínculo futuro pode continuar cobrindo seus dias. `app/colaboradores/services/vinculo.py:619–620`, `app/colaboradores/services/vinculo.py:636–669`, `app/colaboradores/services/vinculo.py:853–863`. |
| A célula já existia no lançamento da saída | O cron preserva o bit passado e vigia as futuras existentes. O suplemento do desligamento alcança as geradas posteriores ao dia civil do ato, a partir do início do efeito. Num desligamento retroativo, pode sobrar célula entre D+1 e o dia do ato. Guardas de lavra e de outra cobertura também podem preservar a linha. `app/ponto/portas/celula.py:303–327`, `app/ponto/portas/celula.py:1047–1064`, `app/ponto/management/commands/gerar_celulas.py:303–325`, `app/colaboradores/services/vinculo.py:650–662`, `app/ponto/services/cadastro_futuro.py:8–34`. |
| Outros | Uma EC com fim declarado posterior a D ainda pode cobrir a célula. No aviso prévio, D já está gravada e a efetivação vem depois. O cron de geração roda às 05:50 e o de efetivação às 06:06. Geradora ausente ou hoje fora de vigência é diagnóstico do estado atual. `app/escala/alimentacao.py:213–224`, `app/ponto/portas/celula.py:1033–1037`, `app/colaboradores/services/desligamento.py:140–187`, `app/config/crons.py:467`, `app/config/crons.py:478–482`, `app/escala/models.py:1831–1841`. |

**O que já está curado.** O evento efetivo encerra vínculos ativos já iniciados e passou a alcançar futuras geradas existentes pela porta. Quando a geradora perdeu cobertura e nenhuma outra cobre, a porta conserva a linha, tira os marcos e o trabalho e, no futuro, limpa a geradora com trilha. A LEI-DESLIGADO já pousou e `esta_desligado` isenta a retenção em qualquer dia da competência. A migração de leitores crus tem entrega própria. O invalidador geral ainda existe no `save` de `encerrar_vinculo`: zera todo `previsto_em` do colaborador sem recorte de competência. O evento em lote usa `update`, que passa por outro caminho. `app/colaboradores/services/desligamento.py:166–187`, `app/colaboradores/services/vinculo.py:639–662`, `app/colaboradores/services/vinculo.py:824–843`, `app/ponto/portas/celula.py:303–327`, `app/docs/BACKLOG.md:739`, `app/docs/BACKLOG.md:747`, `app/folha/export.py:1331–1362`, `app/escala/signals.py:137–151`, `app/ponto/services/fechamento.py:1954–1960`.

**Medidas.** Em 11/11, o registro tem **2.546 células de trabalho, 108 colaboradores, todas geradas**, com 2.110 até aquele dia e 436 futuras. Em 17/12, a entrada informa **2.111 dias nas janelas 09–11/2026 da sombra** [nao verificado]. A distribuição por caminho, a interseção entre os dois recortes e o bit que cada linha tinha no momento da saída estão [nao verificado]. `gerada_em` permite datar a linha, e `regenerada_em` e `dna_anterior` só registram a última reescrita. `app/docs/BACKLOG.md:1507`, `app/escala/models.py:1841–1868`, `app/colaboradores/models.py:577–584`.

## 2. Censo de escrita e leitura

**Escrita do bit.** Quatro operações na porta: geração periódica, regeneração de vínculo ou dia, edição humana ou troca de plantão e reversão de regeneração. A reescrita fora da vigência passa por `salvar_e_emitir`. Enriquecer DNA, lavrar e carimbar escrevem outros campos. O modelo também declara deleção em cascata com o colaborador e `SET_NULL` da geradora. A cópia incremental repõe a janela na sombra por `DELETE` e `COPY`. `app/core/censo_escritas.py:720`, `app/ponto/portas/celula.py:315–352`, `app/ponto/portas/celula.py:725–734`, `app/ponto/portas/celula.py:812`, `app/ponto/portas/celula.py:872`, `app/ponto/portas/celula.py:940–945`, `app/ponto/portas/celula.py:1041–1054`, `app/ponto/portas/celula.py:1114`, `app/ponto/portas/celula.py:1203`, `app/ponto/portas/celula.py:1374–1430`, `app/escala/models.py:1821–1834`, `bin/sombra_incremental.sh:32–82`.

| Quem lê | O que muda se a célula deixar de nascer |
|---|---|
| Precedência, status, calendário e diagnóstico | Perdem o `True` materializado. Sem célula, a precedência cai para a resposta do vínculo ou `None`. Com EC que ainda cobre o dia, o fallback pode continuar devolvendo trabalho e previsto. Semana do posto e vigia de entrada podem perder o dia ou a lâmpada, conforme suas guardas. `app/ponto/precedencia.py:348–414`, `app/ponto/status_dia.py:298–304`, `app/colaboradores/services/calendario.py:642`, `app/ponto/services/dia_do_colab.py:89–141`, `app/escala/models.py:1226–1235`, `app/escala/utils.py:2417–2435`, `app/escala/services/semana_do_posto.py:71–87`, `app/ponto/services/vigia_entrada.py:124–143`. |
| Grade lavrada e seus consumidores | Para desligado efetivo, T4.2 já devolve `fora_vinculo` depois de D antes de ler o bit. Esse ramo alimenta folha, espelho, furos e materialização. O retentor já isenta o desligado e o informativo de rescisão recorta até D. O dinheiro só pode mudar onde o cálculo recebe o dia e as guardas o admitem. `app/escala/services/leitor_celula.py:38–67`, `app/escala/services/leitor_celula.py:513–527`, `app/folha/export.py:338`, `app/folha/export.py:1340–1444`, `app/ponto/services/espelho.py:543`, `app/relatorios/furos.py:155`, `app/relatorios/furos.py:220`, `app/chamados/services/materializacao.py:535`, `app/chamados/services/materializacao.py:585`, `app/ponto/services/fechamento.py:935–951`. |
| Cobrança, fio e vigias | O cartório guarda emissão de falta e parcial pelo juiz do desligado. Fábrica, reconciliação de grade, frota e diagnóstico têm filtros próprios. Célula ausente, `False` e `None` têm consequências distintas: ausência deixa o veto de folga sem resposta, `False` o aciona, e `None` pode cair no limbo que cobra. Uma folga relavrada pode passar ao CSF pelas guardas existentes. `app/ponto/services/cartorio.py:2067`, `app/ponto/services/cartorio.py:2132`, `app/chamados/services/fabrica_da_celula.py:112`, `app/ponto/management/commands/reconciliar_grade.py:106`, `app/relatorios/dia_da_frota.py:37–53`, `app/escala/services/cadastro_realidade.py:291–297`, `app/ponto/services/vigia_de_hora.py:29`, `app/ponto/services/vigia_de_hora.py:167`, `app/ponto/marcos.py:202–210`, `app/chamados/juizes.py:507–522`, `app/chamados/reconciliador.py:1220–1234`, `app/chamados/reconciliador.py:1710–1734`. |
| Contadores | Vigias e diagnósticos mudam quando o dia entra na seleção e perde o bit ou a linha. A O155 continua estacionada até a saída do passivo. O efeito em números por leitor está [nao verificado]. `app/ponto/services/vigia_cadastro_futuro.py:85–88`, `app/ponto/management/commands/tripwire_celulas.py:30`, `app/docs/BACKLOG.md:1601`, `x_2_aval.txt:1`. |

O censo estático fecha em **38 módulos Python de `app`** com consumo literal do campo ou do insumo, incluindo as comparações feitas pelos escritores. Os demais sítios, além da tabela, são os seguintes. Consumidores externos ou acessos dinâmicos fora da cópia [nao verificado].

- **Turno, escala, telas e DP.** `app/escala/models.py:1984`, `app/escala/utils.py:1056`, `app/escala/servico_jornada.py:272`, `app/escala/folgas.py:756`, `app/escala/services/furos_diarios.py:314`, `app/escala/services/propositor.py:474`, `app/colaboradores/services/calendario.py:871`, `app/colaboradores/services/feriado_do_posto.py:429`, `app/pautas/services.py:457`. A prévia lê o payload em `app/templates/escala/plano_folgas.html:162`. As APIs expõem resultados derivados em `app/api/views.py:266`, `app/api/views.py:914`, `app/api/views.py:1551`, `app/api/views_core.py:252`, `app/api/views_mensageria.py:1843`.
- **Fio, auditoria e diagnóstico.** `app/chamados/juizes.py:731`, `app/chamados/services/fila_por_causa.py:202`, `app/ponto/supra_juiz.py:219`, `app/ponto/services/cartorio.py:1375`, `app/ponto/services/flip_auto.py:218`, `app/ponto/services/passivo_s84.py:96`, `app/ponto/services/esmeril_espelho.py:71`, `app/chamados/management/commands/auditar_invariantes_chamados.py:379`, `app/chamados/management/commands/medir_ramo_slot_celula.py:219`.
- **Comandos e selos.** `app/colaboradores/management/commands/corrigir_escala_retroativa.py:118`, `app/escala/management/commands/celulas_contra_o_template.py:29`, `app/ponto/management/commands/censo_fase_12x36.py:393`, `app/ponto/management/commands/dna_x_batida_real.py:59`, `app/ponto/management/commands/plano_b_no_dinheiro.py:142`, `bin/r5_idempotencia_frota.py:53`.

## 3. Lei do fim e perguntas em aberto

| Questão | Resposta escrita |
|---|---|
| `data_fim`, `data_demissao` ou os dois | `data_fim` limita a vigência da EC. A demissão efetiva governa a **exigibilidade** pós-D pelo O66. LU-13 dá a direção para a célula depois de D. São duas autoridades com perguntas próprias. `app/docs/CORTES.md:446`, `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/escala/alimentacao.py:213–224`. |
| Inclusão de D | A vigência inclui seu último dia. LU-13 recorta **depois de D**. O complemento preserva o último dia trabalhado. D sem batida não retém folha e segue o pagamento do dia e da rescisão. `app/escala/alimentacao.py:222–224`, `app/docs/CORTES.md:563`, `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`. |
| Readmissão | O complemento manda preservá-la. A porta de reativação limpa a demissão atual, registra o evento e deixa o novo vínculo para o admin. `app/docs/BACKLOG.md:1509`, `app/colaboradores/services/desligamento.py:273–297`. |
| Plantão noturno | L-085 atribui a cauda ao dia de início. A saída depois da meia-noite fica no turno de D. L-132 separa jornada nova após uma troca real de vínculo. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/ponto/turnos.py:3027–3054`. |
| Dia com batida própria depois da saída | O O66 manda encaminhar cadastro/readmissão ao DP e preservar a batida. LU-13 exclui célula com batida na direção do passivo. `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:563`, `app/docs/LEIS.md:78`. |

1. **No aviso ainda ativo, a previsão deve parar em D desde o agendamento ou só após a efetivação? E qual fonte dá D quando o cadastro já diz desligado e a data está vazia?** O BUG 96 mantém a escala durante o aviso. `esta_desligado` responde pelo estado atual. T4.2 resolve exigibilidade, e o filtro da EC resolve vigência declarada. Nenhum deles fornece a resposta temporal completa para o nascimento. `app/colaboradores/services/desligamento.py:26–53`, `app/colaboradores/services/desligamento.py:140–164`, `app/colaboradores/models.py:325`, `app/escala/services/leitor_celula.py:38–67`, `app/escala/alimentacao.py:213–224`.
2. **Qual evento e qual data distinguem readmissão real de EC futura órfã?** O histórico registra os eventos e a reativação limpa a data atual. `vinculo_do_dia` responde qual EC cobre o dia, e `_outro_vinculo_cobre` aceita outra cobertura declarada. Cobertura, sozinha, também pode vir de uma EC futura que o desligamento recusou fechar. Para a fatia do evento, ainda cabe decidir como cancelar essa EC sem criar `fim < início`; desativá-la mantendo fim declarado pode deixar vigência. `app/colaboradores/models.py:548–584`, `app/colaboradores/services/desligamento.py:273–297`, `app/escala/alimentacao.py:281–298`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/colaboradores/services/vinculo.py:663–669`, `app/colaboradores/services/vinculo.py:754–797`, `app/docs/LEIS.md:72`.
3. **A guarda “com batida” protege o dia ou o colaborador inteiro? Inclui retratada e órfã civil?** L-025 limita a apuração às não retratadas. T4.2 usa qualquer batida apurável após a meia-noite civil de D+1 para classificar a pessoa. O juiz de apresentação mapeia a jornada, a órfã civil e a reapresentação da retratada. LU-13 deixa a escolha do universo da guarda em aberto. `app/docs/CORTES.md:563`, `app/docs/LEIS.md:76`, `app/escala/services/leitor_celula.py:45–59`, `app/ponto/turnos.py:3027–3054`, `app/ponto/turnos.py:3117–3137`.
4. **“Remover com trilha” admite `False` sem marcos ou exige apagar a linha? O passivo alcança D+1 até hoje em desligamento retroativo, com qual trilha?** LU-14 dá a direção. L-020 permite a exceção pela porta e exige que a célula denuncie a reescrita. O ramo atual conserva a linha e só carimba a denúncia por linha se for futura ou houver cobrança viva. O contrato de novembro que tratava dessas bordas foi retirado. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:281–327`, `app/docs/PROMPTS.md:2421`, `app/docs/RELATO-ARQUIVO.md:45457`.
5. **O passivo deve excluir também afastamento no dia?** Para a origem, afastado com vínculo vigente deve ter célula e a ausência cobre o dia. Existe `afastado_hoje(colab, dia=..., para=...)`. A revisão registrou a opção de contexto de cobrança, mas a exclusão adicional do passivo ficou no contrato retirado. Para pago fora, o pré-requisito escrito é `competencia_ja_paga`; K6/K9 cobrem TXT e holerite, e a 09 guardada tem veto explícito no aval. `app/docs/PROMPTS.md:1328`, `app/ponto/turnos.py:2857`, `app/docs/RELATO-ARQUIVO.md:45461`, `app/docs/PROMPTS.md:2421`, `app/docs/PROMPTS.md:2328`, `app/folha/export.py:668–740`, `x_2_aval.txt:1`.

## 4. Contrato de entrada e matriz RED

**Unidade** é `(colaborador, dia do turno)`, única em `CelulaDia`. **Fonte** é a vigência da EC, a demissão e o estado do colaborador, a proveniência da célula e a batida atribuída pelos juízes existentes. A competência é a janela da empresa. **Universo diagnóstico da sonda** é toda célula `trabalha=True` com `data > data_demissao` atual nas competências 09–11/2026, incluindo editadas e agendas ainda não efetivadas para contagem separada. Ficam fora do numerador D, `False`, `None`, vínculo encerrado sem demissão no cadastro e a lacuna histórica de uma readmissão que já limpou D. **Universo de aplicação** fica menor: preservar editadas, com batida, exportadas e 09 guardada, e resolver as bordas acima antes de fechar a lista elegível. `app/escala/models.py:1820–1841`, `app/escala/models.py:1975`, `app/ponto/turnos.py:3099–3103`, `app/ponto/janelas.py:66–75`, `app/colaboradores/services/desligamento.py:145–164`, `app/colaboradores/services/desligamento.py:273–295`, `app/docs/CORTES.md:563–564`, `x_2_aval.txt:1`.

| Transição | RED pela regra |
|---|---|
| D−1 e D cobertos, dia de trabalho pelo ciclo | Preservar o último dia, o DNA e o realizado. D sem marca continua sem retenção. `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`, `app/escala/alimentacao.py:222–224`. |
| D+1 só com cauda de turno iniciado em D | Marca e minutos ficam em D. Zero trabalho novo em D+1 por causa da cauda. `app/docs/LEIS.md:119`. |
| D+1 efetivo, sem batida, EC aberta ou futura órfã | Zero nascimento `trabalha=True` nas duas entradas automáticas. Cadastro de escala e vínculo igual no antes/depois. `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:563`, `app/ponto/portas/celula.py:337–352`, `app/ponto/portas/celula.py:1033–1044`, `x_2_aval.txt:1`. |
| Dia fora do `data_fim` sem demissão ou depois de readmissão comprovada | Zero nascimento pela geradora vencida. O sucessor legítimo gera os próprios dias. `app/escala/alimentacao.py:213–224`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/docs/BACKLOG.md:1509`. |
| Agendado ainda ativo e afastado com EC vigente | Preservar o trecho vigente do aviso e as células do afastado. O RED do horizonte pós-D agendado depende da pergunta 1. `app/colaboradores/services/desligamento.py:140–164`, `app/docs/PROMPTS.md:1328`, `app/docs/CORTES.md:563`. |
| Célula editada, com batida própria, exportada ou 09 guardada | Após o passivo, zero alteração desses registros e da marca. Para a 09, incluir o gravado no selo de igualdade. Caso com marca pós-D segue para DP. `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:161`, `x_2_aval.txt:1`. |
| Gerada existente, elegível no contrato final | Primeiro a origem. Depois, dry e apply devem concordar no conjunto de transições. Segunda passagem dá zero alteração. Trilha e reversão seguem a forma decidida na pergunta 4. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:144`, `x_2_aval.txt:1`. |

## 5. Menor cura na origem

- **Sítio:** uma decisão de nascimento compartilhada pelos dois ramos de `app/ponto/portas/celula.py`, antes do `True` automático do cron e da regeneração. No gerador, `vinculo_cobre_a_data` já responde pela vigência. `esta_desligado` já responde pelo estado. T4.2 `_fora` já responde pela exigibilidade pós-D, porém consulta batida, classifica a pessoa inteira e trata D por fato na ata. A decisão de nascimento pode reutilizar essas autoridades nos seus respectivos sentidos. Um juiz pronto para a combinação temporal com agenda e readmissão está [nao verificado]. Evitar trocar a cobertura geral da EC sem fechar o efeito no SQL e nos leitores de fallback. `app/ponto/portas/celula.py:337–352`, `app/ponto/portas/celula.py:1033–1044`, `app/escala/alimentacao.py:213–237`, `app/escala/alimentacao.py:281–298`, `app/escala/services/leitor_celula.py:38–67`.
- **Tamanho e rito:** dois pontos de chamada e uma decisão compartilhada. Estimativa de **10–20 linhas de produção** para a origem, fora REDs e dry [nao verificado]. O desenho usa os campos existentes e dispensa migration. É **mão única**. A L-126 reserva a porta de célula fora do construtor Codex. A constraint de vigência `NOT VALID` já está na migration 0041 da cópia. `app/escala/models.py:1820–1841`, `CLAUDE.md:159–160`, `bin/mao_unica.py:200–229`, `app/docs/LEIS.md:149`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:14`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:46`.
- **Absorção pelo mesmo sítio:** de DESLIGAR-ENCERRA-TUDO(a) e COMPLEMENTO-LAUDO entram o bloqueio de nascimento pela EC futura órfã e, depois, o passivo da célula já gerada pela porta. Fechar ou cancelar EC, sanear os 62 vínculos, zerar carimbo de previsto, migrar os leitores crus de (b)/(c) e liquidar disputas, perguntas e chamados de (d) têm outros escritores ou aval próprio. `app/docs/BACKLOG.md:1505–1509`, `app/docs/BACKLOG.md:2346`, `app/colaboradores/services/vinculo.py:639–669`, `app/escala/signals.py:137–151`, `x_2_aval.txt:1`.
- **Arquivos em comum, pelo anexo x_3:** `app/ponto/portas/celula.py` cruza **FOLHA-ONLINE-DEFASAGEM**, **FOLHA-MAIS-FERIADO**, **O10-D-PERMUTA*

[truncado em 20000 de 28579 caracteres]

## 17/12 11:27 · sessao 0fe85f29057a · LASTRO-PARTE-2-FILA-OPUS · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e o opus verificar os REDs | onde: app/ponto/services/dia_do_colab.py:154

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A saída civil de `00:00`, casada na véspera, virava órfã na frase | A frase conta `orfas` na ata da célula do dia consultado. [dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/dia_do_colab.py:154) | A saída continua na lista civil com todos os marcos isentos. Uma órfã lavrada aparece na frase mesmo quando outro marco recebeu batida. [test_dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:204) · [teste da órfã lavrada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:238) | A API do dia e a ficha do copiloto. [views_mensageria.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/views_mensageria.py:1993) · [ficha.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/colaboradores/services/ficha.py:282) | [nao verificado]
| Dois serviços decidiam a resposta por lâmpada | `leitura_da_lampada` publica `bateu`, `acendeu_por` e `marcou_as` com a mesma regra nos dois serviços. [lastro.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/lastro.py:401) | Compara as duas saídas e verifica que ambos chamam a função para dispensa, isenção, luz `00:00` e ata legada sem `acesa`. [test_diagnostico_escala.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:194) | Dia do colaborador e diagnóstico da escala. [dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/dia_do_colab.py:40) · [diagnostico_escala.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/diagnostico_escala.py:162) |
| `DuasAutoridadesDiscordandoTest` usava o relógio real | A classe congela o relógio em 19/11/2026 e fixa a data da fixture em 14/11/2026, preservando os cinco dias de diferença. [relógio da classe](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:253) · [data da fixture](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:279) | O teste existente cobra a frase da discordância. A data fixa foi conferida por AST. [teste da discordância](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:294) | A outra classe do arquivo usa o mesmo relógio congelado e uma data explícita. [DiaDoColabTests](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:39) | [nao verificado]

**Padrão literal do GLOSSÁRIO** — `Single Source of Truth / Aggregate Root`, alias `celula soberana / fonte unica`. A frase lê as órfãs lavradas pelo cartório. [GLOSSARIO.md](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/docs/GLOSSARIO.md:11) · [cartorio.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/cartorio.py:780)

**RED local** — Executei os corpos de oito métodos com carga simulada em memória. Os oito passaram na cópia. Na base `50db719b6bb668bc94cc9361d379050fde85870c`, o teste da véspera encontrou a frase indevida, o da órfã lavrada encontrou a frase ausente e o de paridade encontrou zero chamadas à leitura compartilhada. Os 15 mutantes falharam nas asserções indicadas abaixo e passaram individualmente em `git apply --check`. Suíte Django com banco, execução do teste de discordância e produção [nao verificado]. [RED da véspera](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:236) · [RED da órfã lavrada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:250) · [RED da leitura compartilhada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:220)

### Mutantes

Cada bloco é um patch independente sobre a cópia final, com caminhos relativos à raiz do Git.

**`c3_condicao_anterior.patch`** volta à lista civil quando nenhum marco foi batido. Cai no teste da saída da véspera. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:236) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -153,6 +153,5 @@
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    orfas = (cel.ata or {}).get('orfas')
-    if orfas:
+    if batidas and not batidos:
         partes.append('Ha %d batida(s) no dia que nao casaram com marco nenhum.'
-                      % len(orfas))
+                      % len(batidas))
     vivas = [p for p in perguntas if p['ainda_viva']]
```

**`c3_sem_frase.patch`** cala sempre a frase. Cai no teste da órfã lavrada. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:250) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -153,6 +153,2 @@
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    orfas = (cel.ata or {}).get('orfas')
-    if orfas:
-        partes.append('Ha %d batida(s) no dia que nao casaram com marco nenhum.'
-                      % len(orfas))
     vivas = [p for p in perguntas if p['ainda_viva']]
```

**`c3_leitura_propria_dia.patch`** troca a chamada compartilhada por uma leitura própria de `acesa` no dia. Cai na contagem de chamadas do dia. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:220)

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -37,5 +37,9 @@
             vistos.add(hora)
+            from ponto.services.lastro import como_acendeu
+            motivo, luz = como_acendeu(lamp, None) if lamp.get('acesa') else (None, None)
+            campos = {'bateu': motivo == 'batida', 'acendeu_por': motivo,
+                      'marcou_as': luz if motivo == 'batida' else None}
             marcos.append({
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **campos})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`c3_leitura_propria_diagnostico.patch`** faz a mesma troca no diagnóstico. Cai na contagem de chamadas do diagnóstico. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:221)

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -160,4 +160,8 @@
                     continue
+                from ponto.services.lastro import como_acendeu
+                motivo, luz = como_acendeu(lamp, None) if lamp.get('acesa') else (None, None)
+                campos = {'bateu': motivo == 'batida', 'acendeu_por': motivo,
+                          'marcou_as': luz if motivo == 'batida' else None}
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **campos})
         turnos, batidas, tipo_trocado = [], [], []
```

**`c3_hora_dispensa.patch`** publica o motivo da dispensa em `marcou_as` nos dois serviços. Cai no valor esperado da dispensa. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:216)

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -404,3 +404,3 @@
     bateu = acendeu_por == 'batida'
-    return {'bateu': bateu, 'acendeu_por': acendeu_por, 'marcou_as': luz if bateu else None}
+    return {'bateu': bateu, 'acendeu_por': acendeu_por, 'marcou_as': luz if bateu or acendeu_por == 'dispensa' else None}
 
```

#### Mutantes de c2 reescritos

**`d1_bateu.patch`** publica `acesa` como `bateu` no dia. A dispensa sai como batida. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -39,3 +39,3 @@
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **leitura_da_lampada(lamp), 'bateu': bool(lamp.get('acesa'))})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`d2_marcou.patch`** publica `justificativa` em `marcou_as` na dispensa do dia. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:152)

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -37,5 +37,8 @@
             vistos.add(hora)
+            campos = leitura_da_lampada(lamp)
+            if campos['acendeu_por'] == 'dispensa':
+                campos['marcou_as'] = lamp['dispensada']
             marcos.append({
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **campos})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`d3_faltou.patch`**, **`d4_dispensa.patch`** e **`d5_isencao.patch`** incluem a dispensa em `Faltou`, omitem a contagem de dispensas e omitem a contagem de isenções, respectivamente. [Teste de dispensa](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) · [teste de isenção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:169) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -148,3 +148,3 @@
     batidos = [m for m in marcos if m['bateu'] is True]
-    apagados = [m for m in marcos if m['bateu'] is False and m['acendeu_por'] is None]
+    apagados = [m for m in marcos if m['bateu'] is False]
     partes = ['%s. Eram %d marca(s) previstas e %d foi(ram) batida(s).%s'
```

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -124,3 +124,3 @@
                 'esperava nem cobrou marca nenhuma.' % manda)
-    dispensados = sum(m['acendeu_por'] == 'dispensa' for m in marcos)
+    dispensados = 0
     isentos = sum(m['acendeu_por'] == 'isencao' for m in marcos)
```

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -125,3 +125,3 @@
     dispensados = sum(m['acendeu_por'] == 'dispensa' for m in marcos)
-    isentos = sum(m['acendeu_por'] == 'isencao' for m in marcos)
+    isentos = 0
     dispensas_e_isencoes = ''
```

**`d6_apagada.patch`** força `acesa=True` na leitura do dia. A lâmpada legada com apenas `luz` sai como batida. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -39,3 +39,3 @@
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **leitura_da_lampada(dict(lamp, acesa=True))})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`e1_bateu.patch`**, **`e2_marcou.patch`**, **`e3_motivo.patch`** e **`e4_apagada.patch`** alteram o diagnóstico, respectivamente, para publicar `acesa` em `bateu`, publicar `justificativa` em `marcou_as`, apagar `acendeu_por` ou forçar `acesa=True` e voltar a sugerir **Corrigir tipo** para a lâmpada legada. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:147) [nao verificado]

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(lamp), 'bateu': bool(lamp.get('acesa'))})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -160,4 +160,7 @@
                     continue
+                campos = leitura_da_lampada(lamp)
+                if campos['acendeu_por'] == 'dispensa':
+                    campos['marcou_as'] = lamp['dispensada']
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **campos})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(lamp), 'acendeu_por': None})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(dict(lamp, acesa=True))})
         turnos, batidas, tipo_trocado = [], [], []
```

## 17/12 11:25 · sessao 8b924c347efd · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o Retrato com Django e certificar o RED | onde: app/folha/tests/test_retrato_porta_pelo_motivo.py:263

O cadastro passou a devolver os donos por data e os pais LIMBO-FOLGAS vivos. A Folha chama essa resposta e grava a orientação na publicação do dia. A comparação em memória reproduziu as mesmas publicações e gavetas em quatro cenários da base e da cópia. `app/escala/services/cadastro_realidade.py:206` · `app/folha/fora_da_folha.py:224` · `app/folha/fora_da_folha.py:260` · `app/folha/tests/test_bo_deise_destrava.py:185`

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A montagem na Folha importava `pais_limbo_vivos` e rompia a L-129 | `app/escala/services/cadastro_realidade.py:206` e `app/folha/fora_da_folha.py:224` | `test_o_leitor_so_le_a_tarefa` e `test_MORDE`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79` e `:90` | O beco lê os pais em `app/escala/services/cadastro_realidade.py:591`. O Retrato lê a orientação gravada em `app/folha/retrato_folha.py:1042`. |
| A lavra dublada do Retrato chegava ao ORM da escala | `app/folha/tests/test_retrato_porta_pelo_motivo.py:139` | Vínculo, editor, Plano de Folgas, gaveta e parcial, `app/folha/tests/test_retrato_porta_pelo_motivo.py:235`, `:241`, `:248`, `:263`, `:310`, `:313` e `:514` | Botão e fio único compartilham o dublê em `app/folha/tests/test_os6_botao_do_dia.py:19`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:110` e `:524`. O BO executa o cadastro real com fontes em memória em `app/folha/tests/test_bo_deise_destrava.py:138`. |

**Rodada sem banco.** BO 6/6, botão 4/4 e fio único 24/24. Na L-129, o selo executado via `unittest` passou de 2 falhas em 3 testes na base para 3/3 na cópia. `app/folha/tests/test_bo_deise_destrava.py:185` · `app/folha/tests/test_os6_botao_do_dia.py:116` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:202` · `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:78`

**Retrato.** A sonda em memória reproduziu os nove REDs da base ao interceptar a tentativa de consulta ao ORM. Na cópia, oito cenários passaram e o nono chegou à renderização do fragmento. No módulo completo com dublês de Django, foram 18/20. A renderização do fragmento e o teste da view do PDF ficaram `[nao verificado]` porque faltam os componentes de Django neste ambiente. A suíte de 1.393 testes ficou `[nao verificado]`. `app/escala/alimentacao.py:75` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:263` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:412`

**Censo de dublês.** Os pontos adicionais que exercitam a mesma resposta são o botão e as duas lavras do fio único indicados na tabela. Os controles vizinhos de C5 e C6 usam `espelho_furo`, fora do recorte de folga indefinida. A relavra do acervo usa `espelho_cobrado` no caso examinado e ficou `[nao verificado]` em execução. `app/folha/tests/test_os6_botao_do_dia.py:87` · `app/folha/tests/test_os6_botao_do_dia_c5.py:155` · `app/folha/tests/test_os6_botao_do_dia_c6.py:41` · `app/chamados/tests/test_raiz_disputa_acervo.py:444`

### Mutantes

Os sete passaram por `git apply --check` individualmente. Na rodada de 34 testes por mutante, os resultados foram os seguintes. [nao verificado]

| Mutante | Alteração e resultado |
|---|---|
| m1 | Apaga a gravação da orientação. 6 falhas. `app/folha/tests/test_bo_deise_destrava.py:189` |
| m2 | Recoloca a instrução de responder na própria data da folga. 6 falhas. `app/folha/retrato_folha.py:1061` · `app/folha/tests/test_bo_deise_destrava.py:219` |
| m3 | Inclui a parcial e trata todas as candidatas como folga indefinida. 1 falha. `app/folha/tests/test_bo_deise_destrava.py:229` |
| m4 | Abre o Plano de Folgas sem consultar a permissão da tela. 1 falha. `app/folha/retrato_folha.py:1056` · `app/folha/tests/test_bo_deise_destrava.py:210` |
| m5 | Relê o cadastro ao abrir a gaveta. 6 falhas do BO e 4 erros adicionais por ausência de `django.core`. `app/folha/portas_retencao.py:249` · `app/folha/tests/test_bo_deise_destrava.py:253` · `app/folha/tests/test_os6_botao_do_dia.py:116` |
| m6 | Grava a orientação mesmo com folga definida. 2 falhas. `app/folha/tests/test_bo_deise_destrava.py:241` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:245` |
| m7 | Esvazia a resposta de folgas indefinidas, tratando todas como definidas. 6 falhas. `app/escala/services/cadastro_realidade.py:218` · `app/folha/tests/test_bo_deise_destrava.py:189` |

Patches deslocados e m7, para aplicar **um por vez** a partir da raiz da cópia.

**m1**

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -257,10 +257,6 @@
             _data, _f, _acao = (_publicacao[k] for k in ('data', 'fio', 'acao'))
             _datas.append(_data)
             if com_motivos_por_dia:
-                dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
-                    _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
-                        dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
             if _f == 'nao_sei':
```

**m3**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -205,8 +205,7 @@
 
 def folgas_indefinidas_do_mes(colabs, por_colab):
     """Devolve os donos por data de folga indefinida e os pais LIMBO-FOLGAS vivos por colaborador."""
-    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida'
-                       and 'PARCIAL_SEM_PERIODO' not in (d.get('protestos') or ())]
+    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida']
                   for cid, (_, dias) in por_colab.items()}
     candidatas = {cid: dias for cid, dias in candidatas.items() if dias}
     if not candidatas:
@@ -215,8 +214,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = candidatas
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

**m6**

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -258,7 +258,7 @@
             _datas.append(_data)
             if com_motivos_por_dia:
                 dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
+                if True:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
                         dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
```

**m7**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -215,8 +215,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = {}
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

## 17/12 11:25 · sessao ae7d07584b7a · - · - · origem=Ronald (tmux)

**Censo estático do bit `CelulaDia.trabalha`.** O varredor AST da cópia atribuiu oito escritas ORM ao modelo, todas em `app/ponto/portas/celula.py:341,352,725,734,940,1041,1054,1430`. A inspeção encontrou também a escrita indireta `315 → 323 → 1114`. Quatro operações gravam o bit: geração periódica (`1041`), regeneração (`315,341,352`, com delegação do dia em `872`), edição humana e troca de plantão (`725,734,812`) e reversão (`940`). O gerador enriquece apenas DNA no ramo histórico (`1054`). Lavra, carimbos e desfazer julgamento escrevem outros campos (`1203,1303,1374,1398,1413`). A cascata de exclusão de colaborador e o `SET_NULL` de geradora são declarados em `app/escala/models.py:1821,1832`. A cópia incremental lê o campo e repõe a janela só na sombra via `DELETE` e `COPY` (`bin/sombra_incremental.sh:32–37,51–68,70–82`). Procedimento do varredor em `app/core/censo_escritas.py:720–740`.

**Quem pode mudar.** A precedência usa o bit mesmo quando a geradora perdeu a vigência. Se a célula deixar de nascer, a precedência usa o vínculo que responder ou passa a `None`, com efeitos no fato trabalho, status, calendário e diagnóstico (`app/ponto/precedencia.py:348–368,376–414`, `app/ponto/status_dia.py:298,304`, `app/colaboradores/services/calendario.py:642`, `app/ponto/services/dia_do_colab.py:89,95–100,123–141`). A semana do posto perde o dia previsto se a pessoa integrar a semana (`app/escala/services/semana_do_posto.py:71–87,132–144`). Vigia de entrada perde candidatos cujas lâmpadas preenchiam as guardas (`app/ponto/services/vigia_entrada.py:124–143`). `EC.eh_dia_trabalho` cai na aritmética quando falta célula, logo vínculo aberto ou sucessor ainda pode gerar resposta de trabalho nos leitores dessa família; previsto e dinheiro só mudam se a fatia/vínculo e demais guardas os alcançarem (`app/escala/models.py:1226–1235`, `app/escala/utils.py:2417–2435`, `app/ponto/services/fechamento.py:232–241,935–951`). O150 não altera o contador do O155 neste passo; o cadastro do contador registra a opção (b) em `app/docs/BACKLOG.md:1601`; instrução de estacionar está no aval fornecido [nao verificado no disco].

**Quem já recorta.** A grade lavrada testa T4.2 antes do bit e dá `fora_vinculo` nas duas classes pós-demissão quando o cadastro diz desligado. Esse ramo atende folha, espelho, relatórios e consumidores do fio (`app/escala/services/leitor_celula.py:38–60,515–526`, `app/folha/export.py:338`, `app/ponto/services/espelho.py:543`, `app/relatorios/furos.py:155,220`, `app/chamados/services/materializacao.py:535,585`). Retenção e informativo de rescisão separam os públicos e recortam fim em D inclusivo (`app/folha/export.py:1340–1361,1395–1403,1433–1444`). O protesto de cadastro sem vínculo em dia de trabalho já exclui as duas classes (`app/ponto/supra_juiz.py:212–224`). A emissão de falta/parcial no cartório e o vigia de hora guardam com juiz de desligado; fábrica, reconciliação de grade, frota e diagnóstico de jornada filtram ativos nas respectivas entradas (`app/ponto/services/cartorio.py:2067,2132`, `app/ponto/services/vigia_de_hora.py:29,167`, `app/chamados/services/fabrica_da_celula.py:112,201`, `app/ponto/management/commands/reconciliar_grade.py:106`, `app/relatorios/dia_da_frota.py:37,50`, `app/escala/services/cadastro_realidade.py:291,297`). O estado atual é o critério desses filtros. Distribuição entre dados consistentes, inconsistentes e reativados [nao verificado].

**Ausente, `False` e `None` são contratos diferentes.** Veto compartilhado não veta se ausente, veta folga com `False`; falta de célula não absolve no reconciliador, enquanto `False` relavrado é candidato ao CSF, sujeito a guardas; `None` é limbo e pode cobrar (`app/ponto/marcos.py:202–210`, `app/chamados/reconciliador.py:1220–1234,1710–1734`, `app/chamados/juizes.py:507–522`).

**Inventário complementar.** Foram 38 módulos Python de `app` com leitura/consumo literal do campo ou seu insumo, incluindo escritores que comparam, excluindo comentários, testes, migrações e falsos positivos. Os demais sítios do levantamento, além dos acima: [nao verificado]

- Tela, turno e cadastro: `app/escala/models.py:1984`, `app/escala/folgas.py:90,756,766,824`, `app/escala/servico_jornada.py:272,310`, `app/escala/utils.py:1056`, `app/escala/services/furos_diarios.py:314–315`, `app/escala/services/propositor.py:474,485`, `app/colaboradores/services/calendario.py:871–873`, `app/colaboradores/services/feriado_do_posto.py:98,429,457–458`, `app/pautas/services.py:457`. A prévia do plano exibe o valor em JS em `app/templates/escala/plano_folgas.html:162`. A API expõe resultados das autoridades em `app/api/views.py:266,914,1551`, `app/api/views_core.py:252`, `app/api/views_mensageria.py:1843–1844,1992–1993,2096–2100`.
- Fio, mérito e diagnóstico: `app/chamados/juizes.py:731`, `app/chamados/services/fabrica_da_celula.py:228`, `app/chamados/services/fila_por_causa.py:202–210`, `app/ponto/supra_juiz.py:91,345,621,638`, `app/ponto/services/cartorio.py:1375,1469,1609,2451,2510`, `app/ponto/services/flip_auto.py:218–223`, `app/ponto/services/passivo_s84.py:96`, `app/ponto/services/esmeril_espelho.py:71,128,130`, `app/ponto/services/vigia_cadastro_futuro.py:85–88`, `app/ponto/services/vigia_entrada.py:81`.
- Auditoria e medidores: `app/chamados/management/commands/auditar_invariantes_chamados.py:379,1468,1567`, `app/chamados/management/commands/medir_ramo_slot_celula.py:219`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:118`, `app/escala/management/commands/celulas_contra_o_template.py:29,46`, `app/ponto/management/commands/censo_fase_12x36.py:393`, `app/ponto/management/commands/dna_x_batida_real.py:59,65`, `app/ponto/management/commands/plano_b_no_dinheiro.py:142–144`, `app/ponto/management/commands/tripwire_celulas.py:30,98,259,340`, `bin/r5_idempotencia_frota.py:53–56`. Cada medida só muda se o dia integrar sua seleção, e contagens por leitor [nao verificado]. Cobertura de acessos externos ou dinâmicos fora da cópia [nao verificado].

## 17/12 11:24 · sessao 6f1e45ab8b11 · - · - · origem=Ronald (tmux)

**Mapa.** O gerador da cópia já respeita `EscalaColaborador.data_fim` inclusive. Ele percorre os dias de vigência declarada, pergunta `vinculo_cobre_a_data` e só então calcula e cria a célula. O regenerador também pergunta a esse juiz antes de criar. A pergunta temporal ignora `Colaborador.data_demissao`, enquanto `esta_desligado` responde pelo estado atual, sem data. A redação antiga do backlog conflui esses dois fatos. `app/ponto/portas/celula.py:280`, `app/ponto/portas/celula.py:332`, `app/ponto/portas/celula.py:1008`, `app/ponto/portas/celula.py:1033`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:213`, `app/colaboradores/services/desligamento.py:26`, `app/docs/BACKLOG.md:1507`.

- Vínculo ativo sem fim ou com fim ainda cobrindo o dia pode gerar trabalho. O cadastro comum já recusa vínculo novo de desligado, mas o desligamento deixa o vínculo futuro previamente cadastrado, porque `fechar_vigencia` recusa produzir `fim < início`. Um vínculo inativo com fim posterior pode também ser candidato na janela futura. A divisão dos 2.546 casos por caminho é [nao verificado]. `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:619`, `app/colaboradores/services/vinculo.py:636`, `app/colaboradores/services/vinculo.py:663`, `app/colaboradores/services/vinculo.py:853`, `app/ponto/portas/celula.py:1035`, `app/docs/BACKLOG.md:1507`.
- Agendamento grava intenção, com escala viva até a efetivação. A grade roda às 05:50 e o agendado efetiva às 06:06. As duas portas podem calcular um dia futuro coberto pela EC aberta. Incidência desse caminho no dado [nao verificado]. `app/colaboradores/services/desligamento.py:140`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:38`, `app/config/crons.py:467`, `app/config/crons.py:481`.
- A célula anterior ao ato pode sobreviver por período já passado no desligamento retroativo ou por ter ficado fora do suplemento: regenerador protege outra cobertura, editada e lavra. O cron vigia existentes de hoje em diante e preserva o bit passado. `fechar_vigencia` já regenera futuras geradas a partir de `max(hoje + 1, min(fins) + 1)`, sem teto e sem recálculo. No caso coberto pela cura, a porta preserva a linha, retira o trabalho e, no futuro, limpa geradora com trilha. O teste mostra a devolução pela reabertura. `app/colaboradores/services/vinculo.py:639`, `app/colaboradores/services/vinculo.py:650`, `app/ponto/services/cadastro_futuro.py:23`, `app/ponto/services/cadastro_futuro.py:54`, `app/ponto/portas/celula.py:281`, `app/ponto/portas/celula.py:1047`, `app/ponto/tests/test_cadastro_futuro_c4.py:108`.
- Para evidenciar preexistência, compare `CelulaDia.gerada_em` com `HistoricoVinculo.criado_em` do evento efetivo com `data=D`, distinguindo a marca de agendamento. `regenerada_em` e `dna_anterior` registram a última mudança, portanto essa comparação data o nascimento da linha, enquanto a origem histórica do bit pode continuar indeterminada. `app/escala/models.py:1841`, `app/escala/models.py:1853`, `app/colaboradores/models.py:577`, `app/colaboradores/services/desligamento.py:150`, `app/colaboradores/services/desligamento.py:176`.
- LEI-DESLIGADO já pousou e o retentor usa `esta_desligado`, devolve vazio inclusive antes de D, com informativo DP separado. A migração parcial de leitores crus SITUACAO-LEITOR-CRU também pousou. No invalidador, o `update` de `fechar_vigencia` não aciona signals, porém o `save` de `encerrar_vinculo` ainda aciona a regeneração de vigência e o corte de todos os `previsto_em` do colaborador, sem competência. `app/docs/BACKLOG.md:739`, `app/docs/BACKLOG.md:747`, `app/folha/export.py:1331`, `app/colaboradores/services/vinculo.py:639`, `app/colaboradores/services/vinculo.py:824`, `app/escala/signals.py:34`, `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1954`.

**Origem e escopo.** A menor fatia deve aplicar uma decisão única de nascimento nas duas entradas automáticas de `ponto/portas/celula.py`, mantendo o juiz temporal de EC e o critério pós-demissão que a lei autorizar. Trocar só o cron deixa o `create` do regenerador. Há um candidato temporal já usado, `_fora` T4.2, que combina `data_demissao`, `esta_desligado` e batidas apuráveis civis de D+1 em diante. Ele classifica a pessoa toda como `POS_DEMISSAO_CURA` ou `POS_DEMISSAO_DP`, não alcança desligamento agendado, e `fora_vinculo` genérico também alcança D quando falta lastro. Portanto evite reutilizar o booleano amplo como filtro de nascimento e confirme a transposição de exigibilidade para previsto. A decisão de abrangência está pendente. São dois ramos e uma decisão compartilhada, sem novos campos ou migration no desenho de origem. Estimativa de linhas [nao verificado]. Mão única e construtor conforme L-126. `app/ponto/portas/celula.py:337`, `app/ponto/portas/celula.py:1033`, `app/core/juizes.py:1331`, `app/escala/services/leitor_celula.py:15`, `app/escala/services/leitor_celula.py:38`, `app/docs/RELATO.md:557`, `app/docs/RELATO.md:562`, `CLAUDE.md:159`, `app/docs/LEIS.md:149`.

- Entra de DESLIGAR-ENCERRA-TUDO(a) e COMPLEMENTO-LAUDO o bloqueio de novos dias pelas ECs futuras indevidas e o tratamento das células já criadas pela mesma porta, em passivo com `!` próprio. A alteração de vínculo pelo evento fica fora do aval atual. `absorver_vigencias_posteriores` fornece o molde para um vínculo futuro que nunca vigeu, mas mantém `data_fim`, então desativar a EC que já tem fim não elimina sua vigência declarada. O censo amplo e sua migração/selo (b/c), a liquidação de chamados (d), os 62 vínculos impossíveis e o invalidador sem recorte seguem separados. `app/docs/BACKLOG.md:740`, `app/docs/BACKLOG.md:1505`, `app/docs/BACKLOG.md:1506`, `app/docs/BACKLOG.md:1508`, `app/docs/BACKLOG.md:1509`, `app/docs/BACKLOG.md:2346`, `app/colaboradores/services/vinculo.py:754`, `app/escala/alimentacao.py:197`, `x_2_aval.txt:1`.
- Na lista x_3, o arquivo mínimo `app/ponto/portas/celula.py` coincide com FOLHA-ONLINE-DEFASAGEM, FOLHA-MAIS-FERIADO, O10-D-PERMUTA e PAR-PELO-TURNO. Ampliar para `escala/alimentacao.py` acrescenta MEDIDA-FOLHA-BASE. Ampliar para os serviços de desligamento/vínculo cruza DESLIGADO-PORTA-DO-CHAMADO, além de FOLHA-ONLINE e WIZARD-FASE em `vinculo.py`. Estado/intensidade do conflito das cópias [nao verificado].
- O padrão literal é **Single Source of Truth / Aggregate Root**, com **Single Writer Principle** e o precedente **Bitemporal data** para cobertura no dia. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:27`, `app/docs/PLANO-PADROES.md:49`.

## 17/12 11:24 · sessao 4838645000d2 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: verde | proximo: registrar a correção e seguir o rito do opus final sobre a junção com a main | onde: x_brief.md:24 [nao verificado]

**Aval e correção.** A correção se sustenta pela PARADA 5 e pela L-081. A opção (a) autoriza o descarte por idade e diz expressamente «código igual». A folga de 1 s restringe os casos em que a idade permite o corte. O brief explicita essa fronteira dentro do aval, conforme a L-004. A decisão cabe no item 2, que o BACKLOG atribui ao opus. x_pergunta.txt:1, x_aval.txt:1–2, x_correcoes.txt:1, x_brief.md:22–24, .claude/skills/paradas-e-avais/SKILL.md:40–46, app/docs/LEIS.md:62,110, app/docs/PROMPTS.md:3641, app/docs/BACKLOG.md:2950.

**Brief e código.** A precisão fecha a divergência anterior. Se `T` é o lançamento mais antigo, um processo vivo, ilegível e comprovadamente nascido antes de `T − 1 s` deixa de impedir o corte por idade. A partir de `T − 1 s`, inclusive no último segundo antes de `T` e depois de `T`, a ilegibilidade persistente mantém `nao sei` e o B1 devolve `disparo=False`. Se falta o horário do pedido, o código usa o menor timestamp válido lido até o resultado da tarefa. É nesse sentido cronológico que leio «primeira linha datada» no brief. A ordem real dos transcripts fica [nao verificado]. x_brief.md:24, x_codigo.txt (candidata, bin/disjuntor.py:582, :602, :607–620, :661–670 e :690–692).

**Notas de rito**

- **B3.** A PARADA 4 exige registrar no topo do RELATO `DESENHO <obra>: lei=<nome válido> pergunta=... -- aval CUSTO-ITEM2-A-1712-1120` e marcar a pergunta `RESPONDIDA` no mesmo ato. Pela via da resposta registrada, o carimbo deve alcançar o disparo e a última reprovação `DESENHO`. O opus independente deve abrir e aprovar depois do aval, com `ERRO-BOBO <obra>` e `arvore=<hex>` no handback. Essa soltura vale para a árvore aprovada, comparada fora de `app/docs/`. Registro, horários e soltura efetiva [nao verificado]. .claude/skills/paradas-e-avais/SKILL.md:20–39, app/docs/PROMPTS.md:3592, app/docs/CORTES.md:644, bin/disjuntor.py:1180–1208, :1995–2008 e :2424–2434.
- **Pétrea e recibo.** `bin/disjuntor.py` está na JUIZ-FECHADA e a obra segue o rito antigo, com opus construtor. Antes do merge, a suíte inteira da árvore da junção precisa estar verde e o novo opus final deve gravar `APROVA-DIFF CUSTO-DE-COORDENACAO-TURNOS-1012-0235 guardado=<sha256>` em `logs/CUSTO-DE-COORDENACAO-TURNOS-1012-0235/final/laudo_*.md`, para o diff que vai pousar, excluído `app/docs/`. O k3 declara ausência de recibo. A exceção de partida cobre só os itens 1 e 3. Árvore da junção, inteira e recibo novo [nao verificado]. bin/codex_pergunta.sh:293–302, CLAUDE.md:293–302, app/docs/CORTES.md:681–682, .claude/skills/cura-e-selos/SKILL.md:50–51, .claude/skills/codex-e-agentes/SKILL.md:28–32, x_laudo.md:4–6, app/docs/PROMPTS.md:3656.
- **Risco aceito.** O laudo registra a reprodução em memória do processo antigo que abre a saída depois. A ausência de produtor em produção fica [nao verificado]. x_aval.txt:1, x_brief.md:23, x_laudo.md:10–18, CLAUDE.md:165–167.

## 17/12 11:24 · sessao 150fb775a315 · - · - · origem=Ronald (tmux)

**Abertura.** O defeito passa pela entrada de obra como problema de origem com impacto medido. A vaga do construtor segue condicionada ao pós-dia 20 e ao pouso de `competencia_ja_paga`. A cópia registra esta última obra travada e carece da definição do juiz em código de produção. O aval fornecido estabelece ordem origem → passivo → `!` por empresa e competência. Dispensa das condições da fila [nao verificado]. `CLAUDE.md:233`, `app/docs/BACKLOG.md:1507`, `app/docs/GRADE-MESTRA.md:911`, `app/docs/RELATO.md:2533`, `app/docs/RELATO.md:5306`.

**Definição vigente.** A cobertura do vínculo é início/fim inclusivos, com recusa ao inativo sem fim. `vinculo_do_dia` escolhe qual vínculo cobre o dia e invalida uma geradora nomeada fora da vigência. A demissão efetiva prevalece para **exigibilidade**, conforme o aval de 5/12. `esta_desligado` entrega o estado atual, sem data. Já existe resposta temporal de exigibilidade em T4.2 `_fora`, declarada para o Cartório, o supra e a grade. Em dia ulterior à demissão efetiva, ela escolhe entre cura e DP com base em qualquer batida apurável a partir da meia-noite civil de D+1, em toda a vida restante. Dia D sem fato na ata recebe dispensa. Esse juiz tem granularidade e dependências próprias do realizado. `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:277`, `app/docs/CORTES.md:533`, `app/colaboradores/services/desligamento.py:26`, `app/docs/PROMPTS.md:3551`, `app/docs/PROMPTS.md:3552`, `app/docs/PROMPTS.md:3570`, `app/escala/services/leitor_celula.py:38`.

O recorte LU-13 começa **depois de D** e resguarda editadas, com batida e exportadas. Preservar último dia de trabalho, readmissão, marcações e cauda noturna é parte do complemento. L-085 atribui a cauda ao dia de início, sem criar nova jornada no D+1, e L-132 separa o par iniciado depois de uma troca de vínculo. O caso com marca própria pós-demissão é DP/readmissão, com preservação das batidas. A reativação apaga a data de demissão atual, registra a reativação e depende de novo vínculo administrativo. `app/docs/CORTES.md:563`, `app/docs/BACKLOG.md:1509`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/docs/PROMPTS.md:3551`, `app/colaboradores/services/desligamento.py:273`.

**Perguntas de lei/desenho que podem alterar a implementação**

1. A previsão de data ulterior à demissão anunciada para um aviso **ainda ativo** deve parar em D, ou só parar quando o evento se efetivar? BUG 96 conserva a escala até D e o RED O66 afirma exigibilidade enquanto a situação ainda é ativa, mas ambos deixam em aberto a célula prevista previamente para depois de D. Há também a lacuna inversa: desligado sem data não oferece D para recorte. `app/colaboradores/services/desligamento.py:143`, `app/chamados/tests/test_o66_classe_c_memoria.py:299`, `app/colaboradores/models.py:325`, `app/docs/CORTES.md:563`.
2. Qual trilha distingue readmissão real de vínculo futuro órfão? `esta_desligado` conhece o estado atual, `vinculo_do_dia` conhece cobertura, o histórico contém eventos e o complemento manda preservar readmissão. Nenhum destes, isolado, declara o pareamento histórico a usar na limpeza. Qual representação cancela o futuro sem `fim < início`? L-021 proíbe esse par e o escritor atual recusa o fechamento. `app/docs/BACKLOG.md:1506`, `app/docs/BACKLOG.md:1509`, `app/colaboradores/services/desligamento.py:273`, `app/colaboradores/models.py:548`, `app/docs/LEIS.md:72`, `app/colaboradores/services/vinculo.py:853`.
3. Na guarda **com batida** do passivo, vale marca apurável no dia do turno, qualquer marca física inclusive retratada, e a proteção é do dia ou de todo o colaborador? A L-025 é sobre apuração, o T4.2 usa batida apurável em qualquer dia ulterior e corte civil, e o juiz do dia da batida oferece cauda, órfã civil e reapresentação pontual. LU-13 dá a direção sem escolher este universo. Manter todos os estratos no censo. `app/docs/CORTES.md:563`, `app/docs/LEIS.md:76`, `app/escala/services/leitor_celula.py:38`, `app/ponto/turnos.py:3024`, `app/ponto/turnos.py:3070`.
4. LU-14 “remover com trilha” admite conservar linha como `trabalha=False` sem marcos, ou exige remoção física? O ramo atual conserva a linha para vínculos de perguntas e denuncia a reescrita futura. Até hoje retém a geradora histórica e só carimba trilha por linha se houver cobrança no dia. Qual alcance e denúncia para retroativo entre D+1 e hoje? O complemento-3 retirou o contrato prévio e o novo aval mantém `!` depois do DIFF. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:281`, `app/docs/PROMPTS.md:2421`, `app/docs/RELATO-ARQUIVO.md:45457`.
5. O contrato retirado levantou também pago fora, afastado e efeito lateral do invalidador. Pago fora depende da autoridade `competencia_ja_paga`, não da leitura de lavra exportada. A lei do INSS já resolve a origem para afastado com vínculo vigente, que deve ter célula. Aplicar `afastado_hoje` como exclusão adicional do passivo [nao verificado]. O `save` do vínculo pode zerar carimbo da competência protegida, e é obra de outro escopo; no passivo, provar proteção inclusive de carimbos. `app/docs/RELATO-ARQUIVO.md:45461`, `app/docs/PROMPTS.md:1328`, `app/docs/PROMPTS.md:2328`, `app/docs/RELATO.md:2533`, `app/docs/BACKLOG.md:1508`, `app/escala/signals.py:145`.

**Contrato e RED.** As fontes são vínculo com vigência, status e data do colaborador, proveniência da `CelulaDia`, marcas dos juízes existentes e competência pela janela da empresa. Unidade dia-colaborador, única no banco, e contagem de pessoas distintas por estrato. `CelulaDia.gerada_em` comparado ao `HistoricoVinculo.criado_em` mede anterioridade da linha onde existe evento, não o estado histórico do bit, pois a regeneração mantém `gerada_em` e só guarda DNA imediatamente anterior. Usar os REDs da regra antes do código. `app/escala/models.py:1821`, `app/escala/models.py:1841`, `app/escala/models.py:1975`, `app/colaboradores/models.py:584`, `app/ponto/services/fechamento.py:1926`, `app/docs/LEIS.md:138`.

| Caso | RED proposto pela regra |
|---|---|
| Vínculo cobre D−1 e D | `trabalha=True` quando é dia do ciclo; preservar último dia. D sem marca não retém. `app/escala/alimentacao.py:213`, `app/docs/PROMPTS.md:3552`, `app/docs/BACKLOG.md:1509` |
| D+1 com cauda de plantão iniciado D | A marca fica em D e zero nova jornada em D+1 pelo resto do plantão. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155` |
| D+1 com desligamento efetivo, vínculo sem fim ou com início posterior | Nenhum `trabalha=True` novo no gerador ou no ramo de criação da regeneração; `EscalaColaborador` e colaborador iguais no antes/depois. `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:67`, `app/ponto/portas/celula.py:334`, `app/ponto/portas/celula.py:1033` |
| Dia depois de fim do vínculo, sem demissão | O vínculo expirado continua sem poder gerar esse dia; o vínculo sucessor válido responde pelos próprios dias. `app/escala/alimentacao.py:213`, `app/ponto/management/commands/gerar_celulas.py:269` |
| Readmissão comprovada | Preservar turno do vínculo novo e último dia/realizado do antigo, sem preencher automaticamente o intervalo sem vigência. `app/docs/BACKLOG.md:1509`, `app/colaboradores/services/desligamento.py:273` |
| Editada, com batida, exportada ou 09 guardada | Contar em estrato próprio e provar zero mudança de célula, batida e gravado; marca do dia pós-D encaminhada ao DP. `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:161` |
| Afastado com vínculo vigente | Continua gerando célula e deixa a ausência cobrir o dia. `app/docs/PROMPTS.md:1328`, `app/ponto/portas/celula.py:996` |
| Existente gerada elegível | Só depois da origem; teste da porta exige trilha/reversão e segunda execução sem mudança, após decisão sobre a forma da remoção. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:144` |

**Padrão literal.** “single source of truth / um juiz por pergunta” e “Bitemporal data | vinculo do dia x vinculo de hoje”. A célula mantém o padrão “Single Source of Truth / Aggregate Root” com exceção formal da regeneração. A intervenção em `ponto/` é mão única e mover a regra para uma autoridade já existente dispensa migration como desenho mínimo, condicionado às perguntas. `app/docs/PLANO-PADROES.md:55`, `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:27`, `CLAUDE.md:159`.

## 17/12 11:24 · sessao 2a257c5dc736 · O155 · verificador · origem=Code

RESUMO: verde | proximo: registrar as correções e conferir o PREPARA da O50 antes de abrir construtor | onde: app/docs/BACKLOG.md:1507

**Correção 1 confirmada.** O aval de 13/11 já atribui à O50, na subvariante **(a)**, encerrar os vínculos vigentes ou futuros no desligamento e tratar as células futuras pela porta. `O50-CELULA-APOS-DESLIGAMENTO` é o registro de 11/11 que essa subvariante absorveu. A correção cabe nesse escopo e preserva a ordem do aval novo. Registre como **DECIDIDO PELA LEI L-001** nas duas passagens do aval sobre o gerador: “O gerador já respeita a vigência declarada. A O50 deve provar e curar o caminho do desligamento que deixa cobertura após a demissão.” A causa de cada célula da sonda fica [nao verificado]. `app/docs/PROMPTS.md:2220`, `app/docs/BACKLOG.md:1506–1509`, `app/docs/LEIS.md:59`, `CLAUDE.md:218–225`, `x_aval.txt:1`, `x_correcoes.txt:1–2`

**O código da cópia confirma a correção.** `gerar_celulas_periodo` consulta `vinculo_cobre_a_data` antes de calcular ou criar a célula. O juiz exige início até o dia e, se houver fim declarado, inclui o próprio dia do fim e exclui os posteriores. Para células já geradas de hoje, o cron só regenera se o juiz do dia devolver vínculo, e o juiz recusa a geradora fora da vigência. Já o desligamento passa `data_demissao` a `fechar_vinculos_ativos`, que seleciona os ativos. `fechar_vigencia` deixa como estão os que começam depois dessa data. Para os fechados, já chama a regeneração das células geradas estritamente futuras. A identidade da cópia com a ponta atual da `main` está [nao verificado]. `app/ponto/portas/celula.py:1026–1044`, `app/escala/alimentacao.py:213–224`, `app/escala/alimentacao.py:281–298`, `app/escala/alimentacao.py:332–370`, `app/ponto/management/commands/gerar_celulas.py:316–325`, `app/colaboradores/services/desligamento.py:185–187`, `app/colaboradores/services/vinculo.py:619–620`, `app/colaboradores/services/vinculo.py:636–669`, `app/colaboradores/services/vinculo.py:853–863`, `app/ponto/services/cadastro_futuro.py:23–27`

**A porta indicada é a certa para o passivo elegível.** `regenerar_celulas_vinculo` põe `trabalha=False` e retira os marcos de célula gerada pelo vínculo corrigido, fora da vigência, quando outro vínculo não cobre o dia e a guarda de lavra permite. A linha é preservada. Para data futura, a porta também retira a geradora e carimba a reescrita. O ramo não filtra batida e o passado sem cobrança não recebe ali os três carimbos da célula. O DIFF deve demonstrar a triagem da LU-13 e a trilha da LU-14 antes do apply. Com batida pós-demissão, o encaminhamento é ao DP. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:171`, `app/ponto/portas/celula.py:281–327`, `app/docs/CORTES.md:563–564`, `app/docs/PROMPTS.md:3551`

**Limite literal do aval.** Sim, a cura **de código da origem da O50** cabe em cópia própria sem o `!` de dado, uma vez cumprido o PREPARA. A sequência é provar e curar a origem, apresentar o DIFF do passivo por empresa e competência, obter o `!` próprio do Ronald para aplicar pela porta e só depois trocar o contador. Sai do limite limpar antes da cura, gravar escala ou vínculo sem esse `!`, aplicar fora do DIFF autorizado, tocar a 09 guardada ou abrir construtor da O155 antes de retirar o passivo. A 09 fica nomeada fora do zero. A fila independente segue. `x_aval.txt:1–2`, `x_lei.txt:1`, `CLAUDE.md:31–34`, `CLAUDE.md:187–192`, `.claude/skills/paradas-e-avais/SKILL.md:40–51`, `app/docs/LEIS.md:161`

**Notas de regras vivas.** A correção 2 procede. A exceção registrada em 13/11 antecede a condição posterior de 16/11 para este PREPARA: depois de **20/11/2026 e do pouso de `competencia_ja_paga`**. O contrato de cinco condições foi retirado. As dez perguntas seguem para o censo. LU-13 e LU-14 seguem com suas ressalvas, medição de frota e `!` retroativo próprio. A remissão da LU-14 a pergunta de lei pede conferir o que ainda sobra após aplicar o corte e o aval da porta. Antes do construtor, valem dossiê verde, zero pergunta de lei, RED e, quando exigível, reconferência verde com recibo válido ou dispensa literal. Pouso, dossiê, teor e resposta das dez perguntas, recibo e elegibilidade individual ficam [nao verificado]. `app/docs/PROMPTS.md:2221`, `app/docs/PROMPTS.md:2415–2421`, `app/docs/BACKLOG.md:1507`, `app/docs/CORTES.md:563–564`, `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `CLAUDE.md:218–225`, `x_correcoes.txt:3`

**Ajuste à conferência anterior.** A nota sobre a L-126 deve dizer que sua emenda retirou `ponto/portas/celula.py` dos proibidos do construtor Codex. Seguem o rito RED e a verificação final em mão única. `app/docs/LEIS.md:149`, `.claude/skills/codex-e-agentes/SKILL.md:36–44`

**Volta ao Ronald.** A conferência não encontrou lacuna real para devolver agora. O próximo ato que depende dele é o `!` sobre o DIFF do passivo. A foto histórica pareada da 09 fica [nao verificado]. O aval permite seguir com essa pendência nomeada, e o selo geral continua exigindo igualdade para todo colaborador na mesma janela. `x_aval.txt:1–2`, `x_leitura_lei.md`, `app/docs/BACKLOG.md:1601`, `CLAUDE.md:193–203`

## 17/12 11:22 · sessao 5196acfdb0e8 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: vermelho | proximo: alinhar o limiar da decisao 5 com o aval e reconferir | onde: bin/disjuntor.py:602

**1. Aval e regras vivas.** O aval escolhe a opção (a), emenda a decisão 5 e pede novo opus final sobre a junção com a main. Isso cabe no item 2. O rito registrado para a obra é opus construtor, seguido de opus final completo com `APROVA-DIFF`, pois `bin/disjuntor.py` integra a lista pétrea. O aval pode seguir para a conferência desse rito. x_pergunta.txt:1, x_aval.txt:1–2, app/docs/PROMPTS.md:3641, app/docs/BACKLOG.md:2950, app/docs/CORTES.md:681–682, CLAUDE.md:293–302, bin/codex_pergunta.sh:296.

**2. Emenda.** O brief repete a decisão do aval sem ampliar o texto. Usa o lançamento mais antigo como fronteira, preserva `nao sei` para o ilegível posterior e registra o mesmo risco aceito do processo antigo que abre a saída depois. A reprodução em memória consta do laudo. Ausência de produtor em produção [nao verificado]. x_aval.txt:1, x_brief.md:22–23, x_laudo.md:11–20, CLAUDE.md:165–167.

**3. Código.** O trecho anexado implementa uma fronteira diferente. Se o lançamento mais antigo é `T`, o código descarta o ilegível vivo por idade somente quando `nasceu < T − 1 s`. Um processo que nasceu `0,5 s` antes de `T` e segue ilegível mantém `nao sei` e impede o corte. Para quem nasceu depois de `T`, a ilegibilidade persistente também mantém `nao sei` e o B1 devolve `disparo=False`, como manda a emenda. bin/disjuntor.py:582, :602, :607–620 e :690–692 no x_codigo.txt.

O escopo literal exige fechar essa diferença. Para cumprir o texto atual, a comparação deve usar `nasceu < T` quando o lançamento é conhecido. Para cumprir **“código igual”**, o texto precisa de aval explícito para `nasceu < min(saidas.values()) − 1 s`, com `nao sei` na faixa de um segundo e com a primeira linha datada como referência quando falta o `tool_use`. app/docs/LEIS.md:62, x_aval.txt:1, x_brief.md:23, bin/disjuntor.py:582, :602 e :670 no x_codigo.txt.

**Notas de rito, sem divergência**

- **B3.** A PARADA 4 exige registrar a resposta no topo no ato, com `DESENHO <obra>: lei=<nome válido> pergunta=... -- aval CUSTO-ITEM2-A-1712-1120`, e marcar a pergunta `RESPONDIDA`. Na via pela resposta registrada, o carimbo deve alcançar o disparo e a última reprovação `DESENHO`. O opus independente deve abrir e aprovar depois do aval, com `ERRO-BOBO <obra>` e `arvore=<hex>` no handback. A soltura vale para a árvore aprovada, comparada fora de `app/docs/`. Registro, relógios e estado do B3 [nao verificado]. .claude/skills/paradas-e-avais/SKILL.md:20–39, app/docs/CORTES.md:644, app/docs/PROMPTS.md:3592, bin/disjuntor.py:155, :1180, :2004 e :2427.
- **Recibo.** Antes do merge, a inteira da árvore deve estar verde e o opus final deve gravar `APROVA-DIFF CUSTO-DE-COORDENACAO-TURNOS-1012-0235 guardado=<sha256>` em `logs/CUSTO-DE-COORDENACAO-TURNOS-1012-0235/final/laudo_*.md`, com o digest do diff que vai pousar, excluído `app/docs/`. O k3 traz um digest e declara ausência de recibo. A exceção de partida cobre só os itens 1 e 3. Árvore da junção, inteira e recibo novo [nao verificado]. x_laudo.md:4–6, CLAUDE.md:301, .claude/skills/cura-e-selos/SKILL.md:50–51, .claude/skills/codex-e-agentes/SKILL.md:29–32, app/docs/PROMPTS.md:3656.

## 17/12 11:21 · sessao a914e07fffdd · O155 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a premissa da O50 e reconferir o aval | onde: app/ponto/portas/celula.py:1033

**Divergência confirmada na cópia.** O aval diz que “o gerador ignora o fim do vínculo”. `gerar_celulas_periodo` chama `vinculo_cobre_a_data` antes de calcular ou criar a célula. O juiz exige `data_inicio <= dia` e, quando há `data_fim`, `dia <= data_fim`. O ramo do cron que regenera as células de hoje também consulta o vínculo do dia, cuja geradora é recusada fora da vigência. `x_aval.txt:1`, `app/ponto/portas/celula.py:1026–1044`, `app/escala/alimentacao.py:213–224`, `app/ponto/management/commands/gerar_celulas.py:316–325`, `app/escala/alimentacao.py:281–298`

**Correção exata da premissa e do primeiro passo.** “O gerador já respeita a vigência declarada do vínculo. A origem a conferir na O50 é o desligamento que deixa vínculo com cobertura após a demissão. Primeiro provar e corrigir esse caminho. Depois tratar o passivo elegível pela porta existente, com `!` próprio.” O desligamento passa `data_demissao` ao fechamento, que seleciona vínculos ativos e só grava o fim nos iniciados até aquela data. Um vínculo futuro recusado fica como estava e pode continuar dando cobertura. Para os vínculos fechados, já há chamada para regenerar células geradas estritamente futuras. Qual desses caminhos explica cada célula da sonda fica [nao verificado]. `app/docs/LEIS.md:59`, `app/colaboradores/services/desligamento.py:166–187`, `app/colaboradores/services/vinculo.py:619–620`, `app/colaboradores/services/vinculo.py:636–669`, `app/colaboradores/services/vinculo.py:853–863`, `app/ponto/services/cadastro_futuro.py:23–27`

### O que vale para a O50

- **Dona confirmada.** `O50-CELULA-APOS-DESLIGAMENTO` é o registro de 11/11 para essa classe. A execução pertence à subvariante **(a)** de `O50-DESLIGAR-ENCERRA-TUDO`, que absorveu esse complemento. A O155 fica com a mudança do contador e seu selo. `app/docs/BACKLOG.md:1506–1507`, `app/docs/BACKLOG.md:1601`, `app/docs/PROMPTS.md:2220`
- **PREPARA continua condicionado a duas coisas:** depois do dia 20 **e** depois do pouso de `competencia_ja_paga`. O contrato de cinco condições foi retirado pelo Complemento 3. As dez perguntas seguem para o censo do PREPARA, com teor e respostas [nao verificado]. O aval B mantém essas condições. O cumprimento efetivo dos dois marcos fica [nao verificado]. `app/docs/BACKLOG.md:1507`, `app/docs/PROMPTS.md:2415–2421`, `x_aval.txt:1`
- **LU-13 e LU-14 seguem vivas.** A LU-13 dá a direção para dias após D e ressalva exportada, editada e dia com batida. A LU-14 dá a direção de remover com trilha. Ambas exigem medir a frota antes e `!` próprio para o apply retroativo. O BACKLOG ainda manda levar a LU-14 como pergunta de lei. O aval resolve a ordem e indica a porta. O rito manda registrar o que a lei escrita já resolve e levar ao chat só a lacuna residual demonstrada. `app/docs/CORTES.md:563–564`, `app/docs/BACKLOG.md:1507`, `CLAUDE.md:193–225`, `x_aval.txt:1–2`

### Até onde vai o aval

- **Sim, cabe construir a cura de código em cópia sem `!` de dado**, depois da correção da premissa, dos pré-requisitos da O50 e da conferência exigível. O aval escolhe **origem → passivo pela porta, com `!` próprio após DIFF por empresa e competência → contador**. Até lá, a O155 fica sem construtor. A 09 fica intocada, com o selo nomeado fora do zero. A fila independente segue. `x_aval.txt:1–2`, `x_lei.txt:1`, `CLAUDE.md:189–192`, `CLAUDE.md:208–225`, `.claude/skills/paradas-e-avais/SKILL.md:40–51`
- **A porta é a certa para o passivo elegível.** Fora da vigência, `regenerar_celulas_vinculo` pode pôr `trabalha=False` numa célula gerada pelo vínculo corrigido, se outro vínculo não cobrir o dia e a lavra não o barrar. A linha permanece registrada. Para a futura, a porta também retira a geradora e guarda a informação da reescrita. O ramo não testa batida apurável como guarda de elegibilidade. Essa triagem vem antes da chamada, conforme LU-13 e O66. Com batida pós-demissão, o destino é o DP para revisar o cadastro. `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:281–327`, `app/docs/CORTES.md:563–564`, `app/docs/PROMPTS.md:3551`
- **Sai do limite** limpar antes da cura da origem, gravar escala ou vínculo sem o `!` próprio, aplicar antes do DIFF, liberar a lavra para atingir a 09, abrir construtor da O155 agora ou antecipar a troca do contador. `x_aval.txt:1`, `CLAUDE.md:31–34`, `CLAUDE.md:189–192`, `app/docs/LEIS.md:161`

**Notas de regra viva.** A construção segue o dossiê, o censo e o RED do rito aplicável. A L-126 restringe o construtor Codex em `ponto/portas/celula.py`. O selo geral continua exigindo igualdade para todo colaborador na mesma janela. Nomear a 09 fora do zero registra a pendência. `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `.claude/skills/cura-e-selos/SKILL.md:15–19`, `app/docs/LEIS.md:149`, `app/docs/BACKLOG.md:1601`, `x_aval.txt:1`

A associação da cópia à ponta da `main`, o estado da fila e dos recibos, a elegibilidade individual das células e a foto histórica pareada da 09 ficam [nao verificado].

## 17/12 11:18 · sessao c446f85e8b06 · LASTRO-PARTE-2-FILA-OPUS · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a frase, compartilhar a leitura da lâmpada e fechar o selo de relógio | onde: app/ponto/services/dia_do_colab.py:158

O diff corrige os casos carimbados de isenção e dispensa nos dois serviços. A prova fornecida registra `rc=0` em 1.527 testes da candidata. A cópia contém o código do diff nos pontos revisados. A identidade Git do hash, a execução independente da suíte com banco e a incidência em produção ficam [nao verificado]. `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/diagnostico_escala.py:163`, anexo `x_9_red.txt:1`.

## BLOQUEIO

1. **A frase ganha uma afirmação de casamento que a consulta civil não prova.** O novo `not batidos` dispara quando todas as lâmpadas acesas são isentas ou dispensadas. Se a lista civil contém uma saída à meia-noite já casada no turno da véspera, a frase agora diz que ela «não casou com marco nenhum». Reproduzi a saída executando a projeção e a frase da cópia com esse insumo sintético. Na base, a lâmpada isenta entrava em `acesos` e suprimia a frase. A ata já publica `orfas`, e a casa tem uma autoridade para atribuir batidas ao dia do turno. `app/ponto/services/dia_do_colab.py:59`, `app/ponto/services/dia_do_colab.py:152`, `app/ponto/services/cartorio.py:779`, `app/ponto/turnos.py:3036`, anexo `x_1_diff.patch` no hunk de `_veredito_do_dia`.
2. **A nova resposta por marco nasce em dois lugares.** Os dois serviços repetem a guarda do estado lavrado, a chamada a `como_acendeu` e as condições que publicam `bateu` e `marcou_as`. `como_acendeu` responde pelo motivo e pelo valor associado. A decisão de quando confiar nele e de quando publicar uma marcação continua duplicada. A L-061 e a regra da testemunha pedem uma leitura compartilhada. `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/diagnostico_escala.py:163`, `app/ponto/services/lastro.py:385`, `app/docs/LEIS.md:97`, `CLAUDE.md:14`.
3. **A lista de relógio encolheu com um teste ainda no relógio real.** O decorador cobre `DiaDoColabTests`. A outra classe, `DuasAutoridadesDiscordandoTest`, ainda chama `timezone.localdate()` no `setUpTestData`. O selo devolve zero para o arquivo inteiro ao encontrar `freeze_time`, então a retirada da lista passa sem verificar a segunda classe. O diagnóstico tem a classe inteira congelada. `app/api/tests/test_dia_do_colab.py:39`, `app/api/tests/test_dia_do_colab.py:205`, `app/api/tests/test_dia_do_colab.py:230`, `app/core/tests/test_selo_teste_sem_relogio.py:28`, `app/core/tests/testes_sem_relogio.txt:12`, `app/api/tests/test_diagnostico_escala.py:27`.

## FILA

1. **Desconhecido vira falta e o total fica sem uma parcela na frase.** `acesa=None`, inclusive `pendente=True`, e ausência da chave `acesa` saem como `bateu=false` e entram em `Faltou`. A pauta só aponta estado explicitamente `False`, e o lastro pula pendentes. Um marco do DNA sem lâmpada entra no total do dia com `bateu=null`, mas fica fora das parcelas narradas. A própria prova espera cinco previstas, uma batida, uma dispensa e duas faltas. A quinta é `15:00`, visível só no JSON. A identificação do marco ausente também usa somente a hora, o que pode esconder outra ocorrência com a mesma hora. `app/ponto/services/dia_do_colab.py:36`, `app/ponto/services/dia_do_colab.py:50`, `app/ponto/services/dia_do_colab.py:152`, `app/ponto/services/cartorio.py:970`, `app/pautas/services.py:462`, `app/ponto/services/lastro.py:138`, `app/api/tests/test_dia_do_colab.py:150`.
2. **Lâmpada acesa sem origem demonstrável.** `acesa=True` sem `luz` nem carimbo sai como `bateu=true`, `acendeu_por=batida`, `marcou_as=null`. Há fixture do produtor para essa forma. Uma isenção antiga sem carimbo, com luz na hora prevista, também sai como batida. A lavratura documenta que a ata antiga é ambígua. `None` no segundo argumento evita apresentar a hora planejada como marcação no primeiro caso. O julgamento e a nota de marco nominal passam `hora` e recuperam o previsto como fallback. Os caminhos de ponta sem par também passam `None`, e a nota consegue dizer apenas «consta acesa na ata». `app/ponto/tests/test_t40_ata_lampadas.py:10`, `app/ponto/services/cartorio.py:612`, `app/ponto/services/lastro.py:331`, `app/ponto/services/lastro.py:350`, `app/ponto/services/lastro.py:394`, `app/ponto/services/lastro.py:406`, `app/ponto/services/lastro.py:417`.
3. **O diagnóstico ainda deriva o tipo pela primeira batida do mesmo minuto.** `por_hora.setdefault` escolhe a primeira ocorrência de `HH:MM`. Se duas batidas desse minuto têm tipos diferentes, a ação pode usar a outra ocorrência. A ata já carrega `tipo_real` quando conhecido, e o juiz de batida já publica `tipo_divergente`. Em ata legada sem `tipo_real`, a identidade fica [nao verificado] pela hora isolada. `app/ponto/services/diagnostico_escala.py:168`, `app/ponto/services/cartorio.py:740`, `app/ponto/juiz_batida.py:110`.
4. **O dia ainda mistura o recorte civil com a ata da jornada.** A lista civil pode omitir a saída da madrugada que aparece em `marcou_as` na jornada anterior, e seu corte termina em `23:59:59`, deixando de fora frações desse último segundo. A lista do diagnóstico usa `data_turno`. Uma batida retratada sai das duas listas. Enquanto a ata ainda trouxer a luz antiga, os dois leitores continuam publicando `bateu=true`, e o diagnóstico fica sem ação de tipo se nenhuma batida apurável coincidir. A porta agenda a relavra. `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/dia_do_colab.py:59`, `app/ponto/services/diagnostico_escala.py:141`, `app/ponto/services/diagnostico_escala.py:177`, `app/ponto/turnos.py:3026`, `app/ponto/registro_batida.py:377`.
5. **Outros leitores ainda dão sentidos diferentes à luz.** A grade usa o fallback histórico e transporta a luz sintética com o carimbo de isenção. A conferência de resposta e a materialização de chamados leem `luz` para conferir hora sem consultar o carimbo. O status exclui `isencao` e `dispensada` de `n_bat`; a conta correspondente do cartório exclui apenas `dispensada`. São caminhos anteriores ao diff, registrados como divergência da obra original. `app/escala/services/leitor_celula.py:177`, `app/escala/services/leitor_celula.py:199`, `app/chamados/juizes.py:1545`, `app/chamados/services/materializacao.py:471`, `app/ponto/status_dia.py:186`, `app/ponto/services/cartorio.py:1674`, `app/docs/BACKLOG.md:2062`.

## Escrita, leitura e saídas

| Campo da ata | Quem escreve e quem lê |
|---|---|
| `acesa` | `lampadas_do_dia` produz `True`, `False` ou `None`. A dispensa pode acender a lâmpada. O teto pode trocar `False` por `None` com `pendente=True`. Os dois serviços leem pela forma estrita de `estado_da_lampada`. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/cartorio.py:979`, `app/ponto/marcos.py:20`. |
| `luz` | O cartório copia a hora da coluna ou do casamento por proximidade. A isenção pode fornecer a hora planejada. A dispensa de dia inteiro ou por justificativa limpa a luz ao acender. `como_acendeu` lê a luz depois dos carimbos. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/escala/utils.py:914`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/lastro.py:394`. |
| `isencao`, `dispensada` | A grade origina o crédito de isenção e a dispensa parcial. O cartório copia os carimbos e também escreve `dispensada=<motivo>` para cobertura integral ou justificativa. `como_acendeu` dá precedência à dispensa se ambos estiverem presentes. O cartório entrega a ata à porta `lavrar_veredito`. `app/escala/utils.py:914`, `app/escala/utils.py:1374`, `app/ponto/services/cartorio.py:621`, `app/ponto/services/cartorio.py:876`, `app/ponto/services/lastro.py:394`, `app/ponto/services/cartorio.py:2183`, `app/ponto/portas/celula.py:1282`. |

- **Saída por marco.** Lâmpada acesa com luz real, inclusive a string `00:00`, dá `(true, batida, HH:MM)`. Dispensa e isenção carimbadas dão `(false, motivo, null)`, com `motivo` igual a `dispensa` ou `isencao`. A causa específica da dispensa volta no segundo retorno de `como_acendeu` e fica fora do JSON. Apagada, indeterminada ou legada só com luz dá `(false, null, null)`. Nesta última forma a base ainda mostrava a luz em `marcou_as`. Ata agregada ou vazia dá `sem_lampada=true` e campos nulos para os marcos recuperáveis pelo DNA no dia do colaborador. No diagnóstico a lista de lâmpadas fica vazia. `app/ponto/services/dia_do_colab.py:32`, `app/ponto/services/diagnostico_escala.py:157`, `app/ponto/services/lastro.py:394`, `app/escala/services/leitor_celula.py:206`, anexo `x_1_diff.patch`.
- **Frase e bordas.** Sem célula, a frase diz que nenhuma marca foi cobrada. Em dia sem trabalho, diz que nenhuma era esperada e agora pode acrescentar dispensas ou isenções da ata. Na discordância, diz que a grade precisa ser corrigida, chama `len(marcos)` de cobradas e `len(batidas)` de batidas, e acrescenta as dispensas e isenções. Essa contagem de batidas é civil e a frase não fecha uma partição de marcos nesse ramo. O endpoint do dia aceita futuro explícito e usa a mesma frase, sem tratamento próprio para dia em curso. O cartório veta lavra futura e pode publicar pendência no dia corrente. O diagnóstico pela API termina em hoje, e seu indicador de trabalho sem turno exclui o último dia da janela. `app/ponto/services/dia_do_colab.py:125`, `app/api/views_mensageria.py:1752`, `app/api/views_mensageria.py:1993`, `app/api/views_mensageria.py:2022`, `app/ponto/services/cartorio.py:970`, `app/ponto/services/cartorio.py:2415`, `app/ponto/services/diagnostico_escala.py:242`.
- **Troca de marco e meia-noite.** Depois da relavra pela porta, uma batida que acendeu o marco novo sai com a hora planejada nova em `marco` e a luz real em `marcou_as`. Nenhum dos serviços recasa a batida para preencher a lâmpada. No diagnóstico, a saída real de `00:00` no turno anterior pode alimentar `tipo_trocado` e **Corrigir tipo**. No dia do colaborador, a mesma lâmpada pode mostrar `00:00` mesmo com a batida fora da lista civil. `app/ponto/portas/celula.py:529`, `app/ponto/services/cartorio.py:744`, `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/dia_do_colab.py:59`, `app/api/tests/test_diagnostico_escala.py:167`.

## Consumidores e provas

As duas APIs publicam os campos. A ficha do copiloto inclui o dia inteiro em `hoje`. Na pasta `mensageria`, `core_client` busca as rotas e `ferramentas` injeta os blocos completos. O prompt manda citar o que bateu e o que faltou usando o veredito pronto, e usa `tipo_trocado` e `acoes` para orientar o admin. Não localizei acesso direto de template a `marcou_as` ou `acendeu_por` [nao verificado]. O calendário de tela lê `grade_da_celula` e a pauta tem leitura própria. No diagnóstico, suprimir um `tipo_trocado` também pode tirar um dia da lista de discordâncias se essa era a única razão para incluí-lo e ele não foi pedido explicitamente. `app/api/views_mensageria.py:1993`, `app/api/views_mensageria.py:2025`, `app/colaboradores/services/ficha.py:282`, `mensageria/nucleo/core_client.py:352`, `mensageria/nucleo/ferramentas.py:1062`, `mensageria/nucleo/copiloto.py:223`, `mensageria/nucleo/copiloto.py:239`, `app/colaboradores/services/calendario.py:463`, `app/pautas/services.py:438`, `app/ponto/services/diagnostico_escala.py:108`, `app/ponto/services/diagnostico_escala.py:234`.

| Teste novo | O que o faz falhar na base | [nao verificado]
|---|---|
| Dia com dispensa | `bateu=true` na dispensa. As asserções também prendem o motivo, a hora, a contagem e `Faltou`. `app/api/tests/test_dia_do_colab.py:137`. |
| Dia com isenção | `bateu=true` na isenção. O teste preserva a batida civil e exige hora nula no marco. `app/api/tests/test_dia_do_colab.py:169`. |
| Dia à meia-noite | A base já aceita `00:00`. O primeiro RED é a ausência de `acendeu_por`. O teste protege a meia-noite contra regressão. `app/api/tests/test_dia_do_colab.py:187`, anexo `x_1_diff.patch`. |
| Diagnóstico com isenção e dispensa | A isenção com luz `17:00` encontra a saída real do mesmo minuto e gera **Corrigir tipo** na base. O teste exige que a saída continue na lista de batidas. `app/api/tests/test_diagnostico_escala.py:146`. |
| Diagnóstico à meia-noite | A base já produz a troca de tipo para a saída `00:00`. O primeiro RED é a ausência de `acendeu_por`. O teste prende a ação e a hora da batida real. `app/api/tests/test_diagnostico_escala.py:167`, anexo `x_1_diff.patch`. |

O anexo registra seis mutantes vermelhos no dia e quatro no diagnóstico. Faltou uma prova em que a saída civil pertence à véspera e todos os marcos da jornada atual são isentos ou dispensados. Ela pegaria o bloqueio 1. Também faltam casos explícitos de lâmpada pendente, dois tipos no mesmo minuto, ata ainda acesa após retratação e troca de marco com relavra. Fixar as datas preserva os cenários relativos já escritos, mas retira a variação de data real dessas classes. Cobertura anterior específica de virada de relógio [nao verificado]. `app/api/tests/test_dia_do_colab.py:56`, `app/api/tests/test_dia_do_colab.py:137`, `app/api/tests/test_diagnostico_escala.py:37`, `app/api/tests/test_diagnostico_escala.py:146`, anexo `x_9_red.txt:2`.

O diff de produção altera leitura e apresentação. As gravações diretas do diff estão nas fixtures. A porta de lavra, o motor, as rubricas e a exportação ficam fora do diff fornecido. Efeito financeiro em produção [nao verificado]. `app/api/tests/test_dia_do_colab.py:141`, `app/api/tests/test_diagnostico_escala.py:149`, `app/ponto/portas/celula.py:1203`, anexo `x_1_diff.patch`.

## 17/12 11:12 · sessao 58337e80ad23 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e os 12 mutantes em PostgreSQL | onde: app/ponto/tests/test_par_escritor_unico.py:137

A cura está na cópia. A sintaxe e o `git diff --check` passaram, e os 12 patches passaram em `git apply --check`. Dos testes existentes de eventos em memória, 45 passaram. Um caso ficou bloqueado pela ausência de `django.db` no ambiente. REDs transacionais, execução dos mutantes e incidência em produção ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_juiz_unico_eventos.py:453` · `app/ponto/tests/test_par_escritor_unico.py:137`

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Dupla lavra do passivo | Empresa antes de Colaborador. A REGEN exige uma lavra bem-sucedida e só então consome o pedido do alvo. Os pedidos vizinhos seguem pelo callback ou outbox. `app/chamados/services/passivo_validado.py:428` · `app/ponto/portas/regen_exportada.py:270` · `app/ponto/services/efeito_mensal.py:23` | Um e dois plantios, vizinha, mensal aberto, veto e falhas na diária e na Pauta. O caso da vizinha injeta o dia na saída do pareador e executa o encaminhamento real até o commit. `app/ponto/tests/test_par_escritor_unico.py:85` · `app/ponto/tests/test_par_escritor_unico.py:137` | Selo do TXT, calendário e cartão. `app/folha/porta_export.py:624` · `app/colaboradores/services/calendario.py:395` · `app/relatorios/cartao_pela_celula.py:418` |
| Recálculo × aprovação | O escritor relê o mensal sob trava e usa a mesma lista de cifras nos dois ramos. A aprovação individual relê sob trava e grava o carimbo e `atualizado_em`. `app/ponto/services/fechamento.py:1199` · `app/ponto/services/fechamento.py:1431` · `app/ponto/services/fechamento.py:1620` | Duas conexões nas duas ordens, aprovação em lote e segunda aprovação individual recusada. `app/ponto/tests/test_par_escritor_unico.py:332` · `app/ponto/tests/test_par_escritor_unico.py:365` · `app/ponto/tests/test_par_escritor_unico.py:380` | Painel e leitores do mensal. `app/ponto/views.py:1015` · `app/ponto/services/fechamento.py:2126` |
| Crédito dobrado por sobreposição | As marcas da jornada são admitidas antes das rubricas na fatia apontada por `vinculo_do_dia`. A REGEN continua registrando a ambiguidade de cadastro. `app/ponto/services/fechamento.py:265` · `app/ponto/services/fechamento.py:432` · `app/ponto/portas/regen_exportada.py:242` | Par de 240 min no mensal, diária e espelho nas duas ordens, com controles de geradora, cobertura única e virada. `app/ponto/tests/test_par_escritor_unico.py:247` · `app/ponto/tests/test_par_escritor_unico.py:275` | Espelho, Gestão HE e selo do TXT. `app/ponto/services/espelho.py:1213` · `app/ponto/services/gestao_he.py:256` · `app/folha/porta_export.py:624` |
| TXT carimbado antes da recusa | Montagem, vazio e layout precedem o carimbo, a trilha e o registro no mesmo `atomic`. O montador aceita aberto e aprovado pelo mesmo filtro. `app/folha/views.py:229` · `app/folha/views.py:247` · `app/folha/export.py:799` | Lote misto com matrícula longa, vazio, falha após inserir o TXT e lote válido com o crivo de aprovação. O POST usa cifras e selo de entrada controlados pelo teste. `app/folha/tests/test_txt_carimba_depois_do_layout.py:41` · `app/folha/tests/test_txt_carimba_depois_do_layout.py:61` | Histórico e download do TXT. `app/folha/views.py:504` · `app/folha/views.py:538` |
| Pauta da 09 comparava o pago consigo | O pago vem da foto. O devido vem do escritor em memória com `somente_leitura=True` e `calcular_devido=True`. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` | A Pauta afirma `1.5 → 0` na fixture, com hashes do mensal, da diária e do TXT conferidos ao redor do ato. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413` | DP pela Pauta e leitores da foto guardada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:194` · `app/ponto/services/fechamento.py:802` |

Na REGEN, a lavra oficial cobre `minutos_abonados`, `minutos_previstos` e `minutos_realizados` pelos mesmos três mapas de `por_dia_da_grade` que o retrato usava. Cobre também `horas_reflexo_dsr` e `saldo_banco_horas` com os valores do mensal, na linha de ajuste. A substituição da diária oficial cobre a remoção dos valores anteriores. A REGEN fica com o plano de células, a foto antes/depois e a trilha do ato. O retrato parcial segue disponível pela porta de manutenção. `app/ponto/services/fechamento.py:1340` · `app/ponto/services/fechamento.py:1451` · `app/ponto/services/dia_pago.py:319` · `app/ponto/services/dia_pago.py:382` · `app/ponto/services/dia_pago.py:497` · `app/ponto/services/dia_pago.py:537` · `app/ponto/portas/regen_exportada.py:290` · `app/ponto/management/commands/lavrar_dias_pagos.py:125`

Uma lavra futura admitida pode corrigir as cifras de mensais abertos ou aprovados, as rubricas e a régua das linhas diárias e as cifras do ajuste onde o mesmo par entrava em duas fatias. O passivo admitido também pode mover essas linhas ao incorporar a batida plantada. Quantidade de linhas afetadas e montantes em produção **[nao verificado]**. A batida de chão tem controle de falha após commit. `app/ponto/services/fechamento.py:432` · `app/ponto/services/fechamento.py:1431` · `app/ponto/services/dia_pago.py:382` · `app/chamados/services/passivo_validado.py:545` · `app/ponto/tests/test_par_escritor_unico.py:185`

### Mutantes

Cada patch parte da cura. Os testes indicados são os que devem matar cada mutante. A execução fica **[nao verificado]**. [nao verificado]

**1. Callback repete o alvo.** Cobra uma única lavra em `app/ponto/tests/test_par_escritor_unico.py:137`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -26,7 +26,7 @@
     from ponto.services.fechamento import competencia_do_fato
 
     fila = transaction.get_connection().run_on_commit
-    encaminhadas = {competencia, *ja_encaminhadas}
+    encaminhadas = set(ja_encaminhadas)
     restantes = []
     for savepoints, callback, robust in fila[inicio:]:
         if isinstance(callback, EfeitosMensaisDaBatida):
```

**2. Competência vizinha calada.** Cobra a lavra vizinha em `app/ponto/tests/test_par_escritor_unico.py:140`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -41,7 +41,7 @@
                 chave = competencia_do_fato(colaborador, efeito.dia)
                 if chave in encaminhadas:
                     continue
-                encaminhadas.add(chave)
+                continue
             restantes.append((savepoints, efeito, robust))
     # Os pedidos remanescentes conservam os savepoints do efeito original.
     fila[inicio:] = restantes
```

**3. Zero lavras aceito como sucesso.** Cobra recusa e rollback em `app/ponto/tests/test_par_escritor_unico.py:146`.

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -325,7 +325,7 @@
 
 def exigir_lavra_do_ato(colaborador, mes, ano, lavrados, barrados):
     """Exige o resultado do escritor para um único colaborador."""
-    if lavrados != 1:
+    if lavrados > 1:
         raise RegenRecusada('Sem lavra de col%s em %02d/%s: %s' %
                             (colaborador.pk, mes, ano, barrados.get(colaborador.pk, 'sem resultado')))
 
```

**4. Consumo antes do sucesso.** Cobra o pedido ainda na fila quando o escritor decide o veto em `app/ponto/tests/test_par_escritor_unico.py:146`.

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -283,13 +283,13 @@
             _n += regenerar_celulas_vinculo(_ec, _de, _ate, autor=autor, motivo=motivo, hoje=hoje,
                                             apesar_da_lavra=motivo, estender_horizonte=bool(_ec.ativa),
                                             apos_julgar=entregar_dias, competencias_no_outbox=no_outbox)
+        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         lavrados, barrados = recalcular_fechamento_mes(
             mes, ano, empresa_id=colaborador.empresa_id, colaborador_ids=[colaborador.pk],
             motivo_exportada=motivo, pauta_dp_propria=pauta_dp_propria,
             propagar_falha=True, retornar_barrados=True,
         )
         exigir_lavra_do_ato(colaborador, mes, ano, lavrados, barrados)
-        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         _regua_depois = regua_das_linhas(colaborador, mes, ano)
```

**5. Save inteiro no escritor.** Cobra os campos escritos no aberto em `app/ponto/tests/test_par_escritor_unico.py:348`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1428,7 +1428,7 @@
                         derivado_em=fechamento.derivado_em,
                     )
                     if fechamento.status == 'aberto':
-                        fechamento.save(update_fields=[*cifras, 'atualizado_em'])
+                        fechamento.save()
                     else:
                         # O save do modelo protege o carimbo de uma linha aprovada.
                         FechamentoMensal.objects.filter(pk=fechamento.pk).update(
```

**6. Save inteiro em aprovar.** Cobra os quatro campos do carimbo e da atualização em `app/ponto/tests/test_par_escritor_unico.py:350`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1626,7 +1626,7 @@
         fechamento.status = 'aprovado'
         fechamento.aprovado_por = por
         fechamento.aprovado_em = timezone.now()
-        fechamento.save(update_fields=['status', 'aprovado_por', 'aprovado_em', 'atualizado_em'])
+        fechamento.save()
     return fechamento
 
 
```

**7. Trava sem releitura.** Cobra a escolha do ramo aprovado após a outra conexão confirmar o carimbo em `app/ponto/tests/test_par_escritor_unico.py:365`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1196,9 +1196,10 @@
                     _ = False
                 else:
                     avisar_dp = not pauta_dp_propria and colab.empresa_id in _exportadas
-                    fechamento, criado = FechamentoMensal.objects.select_for_update().get_or_create(
+                    fechamento, criado = FechamentoMensal.objects.get_or_create(
                         colaborador=colab, mes=mes, ano=ano, defaults={'status': 'aberto'},
                     )
+                    FechamentoMensal.objects.select_for_update().get(pk=fechamento.pk)
                     if avisar_dp:
                         from ponto.portas.regen_exportada import hash_do_gravado, valores_do_gravado
 
```

**8. Segunda admissão do par.** Cobra que só a fatia dona receba os PKs e publique os 240 min em `app/ponto/tests/test_par_escritor_unico.py:247`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -430,8 +430,7 @@
                 if not fatia_ini_busca <= dia <= fatia_fim_busca:
                     continue
                 dono = donos_das_batidas.get(identidade_da_batida(batida))
-                if dono == esc.pk or (dono is None and
-                                      (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)):
+                if dono == esc.pk or dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim:
                     batidas_fatia.append(batida)
             ata_do_ato = nullcontext()
             if isinstance(motor, MotorBase):
```

**9. Carimbo antes do layout.** Cobra o estado do lote misto após a recusa em `app/folha/tests/test_txt_carimba_depois_do_layout.py:61`.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -233,11 +233,6 @@
             from django.urls import reverse
             return resposta_acao(request, ok=False, msg='Nenhum evento a exportar. Verifique se os fechamentos tem dados calculados.', redirect_url=reverse('folha:exportar'))
 
-        _erros_layout = validar_layout_dominio(linhas)
-        if _erros_layout:
-            from core.respostas import resposta_acao
-            from django.urls import reverse
-            return resposta_acao(request, ok=False, msg='Falha de layout no export (%d): %s' % (len(_erros_layout), _erros_layout[0]), redirect_url=reverse('folha:exportar'))
         from .export import conteudo_do_txt
         conteudo = conteudo_do_txt(linhas)
         from .export import nome_canonico
@@ -250,6 +245,12 @@
             registrar_log(request, 'aprovacao_por_geracao', 'FechamentoMensal', 0,
                 'Competencia %02d/%d empresa %s: %d fechamentos aprovados pelo ato de gerar o TXT.' % (
                     mes, ano, empresa.pk, _n_auto))
+
+        _erros_layout = validar_layout_dominio(linhas)
+        if _erros_layout:
+            from core.respostas import resposta_acao
+            from django.urls import reverse
+            return resposta_acao(request, ok=False, msg='Falha de layout no export (%d): %s' % (len(_erros_layout), _erros_layout[0]), redirect_url=reverse('folha:exportar'))
 
         response = HttpResponse(conteudo, content_type='text/plain; charset=utf-8')
         # CAUDA-TRILHA-DO-CARTAO (corte Ronald 17/09): o TXT tambem deixa trilha -- quem, quando, competencia, quantos
```

**10. Vazio esquecido.** Cobra a recusa de `[]` em `app/folha/tests/test_txt_carimba_depois_do_layout.py:69`.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -228,7 +228,7 @@
         # montar a linha a partir do gravado daria um arquivo que o proprio veredito nao descreve.
         linhas, _ = montar_linhas_export(empresa, mes, ano, itens=_itens, fechamentos=_fechs_lido)
 
-        if not linhas:
+        if linhas is None:
             from core.respostas import resposta_acao
             from django.urls import reverse
             return resposta_acao(request, ok=False, msg='Nenhum evento a exportar. Verifique se os fechamentos tem dados calculados.', redirect_url=reverse('folha:exportar'))
```

**11. Devido sem `calcular_devido`.** Cobra uma Pauta com dois valores distintos em `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413`.

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -124,7 +124,7 @@
                 self.stdout.write('col%s: sem FechamentoMensal de %02d/%d -- nao ha PAGO para comparar' % (pk, mes, ano))
                 continue
             dev = recalcular_fechamento_mes(
-                mes, ano, colaborador_ids=[pk], somente_leitura=True, calcular_devido=True,
+                mes, ano, colaborador_ids=[pk], somente_leitura=True,
             ).get(pk)
             if dev is None:
                 sem_devido.append(pk)
```

**12. Batida de chão derrubada pela falha.** Cobra o disparo após commit e a permanência da batida em `app/ponto/tests/test_par_escritor_unico.py:185`.

```diff
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -254,6 +254,11 @@
 def _fechamento_por_evento(colaborador, quando, motivo, *, batida, criada=False, data_turno=None, dias_lavrados=()):
     # Entrega também o dia julgado que saiu da competência da batida.
     # O passivo confirma somente o efeito da competência que lavrou no ato.
+    if criada:
+        from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
+
+        mes, ano = competencia_do_fato(colaborador, quando)
+        recalcular_fechamento_mes(mes, ano, colaborador_ids=[colaborador.pk], propagar_falha=True)
     with _proteger_fechamento_por_evento(batida):
         from ponto.services.fechamento import recalcular_por_evento
         from ponto.turnos import dias_do_salvamento
```

## 17/12 11:12 · sessao 6547c752da8b · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e conferir os REDs, Opus verificar | onde: app/colaboradores/tests/test_fase_12x36_tela.py:392

O diff está na cópia sobre `ec22a8e301f98981cbef7fa13ba05b7f1a7461ea`, sem commit. Os três bloqueios foram tratados nos quatro arquivos do brief. `app/colaboradores/services/vinculo.py:88` · `app/escala/services/fase_na_tela.py:176` · `app/escala/models.py:1515` · `app/colaboradores/tests/test_fase_12x36_tela.py:392`

- **Relógio.** A porta usa `timezone.localdate()` no piso e na cópia das folgas. O teste força `date.today()` da porta a enxergar 15/10 e envia no POST os campos do GET no mesmo instante. Às 22h de 14/10 em São Paulo, ambos aceitam D = 14/09. À 01h de 15/10, ambos recusam. O relógio do processo é explícito no teste, então o congelamento não pode apagar a divergência. `app/colaboradores/services/vinculo.py:72` · `app/colaboradores/services/vinculo.py:181` · `app/colaboradores/tests/test_fase_12x36_tela.py:392`
- **Zero.** O caso com foto no mês exige a ausência do aviso, mesmo com a mesma paridade. Foto só no mês vizinho permite o aviso. A contagem também fica `None` se salvar puder copiar o calendário padrão ou reaproveitar outro vínculo com início em D. O controle sem calendário e sem foto continua exigindo zero. `app/escala/services/fase_na_tela.py:241` · `app/colaboradores/tests/test_fase_12x36_tela.py:539` · `app/colaboradores/tests/test_fase_12x36_tela.py:546` · `app/colaboradores/tests/test_fase_12x36_tela.py:559` · `app/colaboradores/tests/test_fase_12x36_tela.py:578`
- **Feriado.** O lote entrega o conjunto ao juiz na instância original. A elegibilidade para carregar feriados vem do mesmo método que o juiz usa. Células `True` e `False` vencem, e lote e leitura diária concordam com `trabalha_em_feriado` nos dois estados. `app/escala/services/fase_na_tela.py:198` · `app/escala/models.py:1231` · `app/escala/models.py:1515` · `app/colaboradores/tests/test_fase_12x36_tela.py:617`

**Consultas do lote por GET, por leitura de código.** Antes eram duas com vínculo ativo, uma de células e uma de folgas, mais uma se o vínculo pudesse folgar em feriado. Depois, o único acréscimo é uma consulta às datas de início de outros vínculos quando o ativo é 12x36 e o mês não tem foto. Nesse caso passa de **2 para 3**. As três opções compartilham o lote. Sem ativo, o lote continua em zero. Total de SQL do GET e latência [nao verificado]. `app/colaboradores/views_fase.py:99` · `app/escala/services/fase_na_tela.py:182` · `app/escala/alimentacao.py:75` · `app/escala/alimentacao.py:94`

Com consultas, relógio e renderização simulados em memória, **22 testes passaram na candidata**, os **6 novos falharam sobre a base** e os **15 mutantes abaixo falharam por asserção**. Cada patch passou individualmente em `git apply --check`. O Python local falhou no import de `django.contrib`. Suíte Django, HTML renderizado pelo Django e navegador [nao verificado]. `app/colaboradores/tests/test_fase_12x36_tela.py:16` · `app/colaboradores/tests/test_fase_12x36_tela.py:392`

## Patches independentes e motivos do RED

**Relógio do piso.** Às 22h, o GET oferece Salvar e o POST recusa D pelo piso de 15/09. `app/colaboradores/tests/test_fase_12x36_tela.py:392`

```diff
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -86,5 +86,5 @@
     modo = (post.get('modo') or 'direto').strip()

-    piso = piso_do_inicio_do_vinculo(colaborador, hoje=timezone.localdate())
+    piso = piso_do_inicio_do_vinculo(colaborador, hoje=datetime.date.today())
     recusa_piso = recusa_do_piso_do_vinculo(data_inicio, piso)
     if recusa_piso:
```

**Relógio da foto.** A cópia pede janeiro e fevereiro quando o mês local ainda é dezembro. `app/colaboradores/tests/test_fase_12x36_tela.py:432`

```diff
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -179,5 +179,5 @@
     ec.folga_calendario = cal
     ec.save(update_fields=['folga_calendario'])
-    hoje = timezone.localdate()
+    hoje = datetime.date.today()
     prox = (hoje.year + 1, 1) if hoje.month == 12 else (hoje.year, hoje.month + 1)
     gerar_foto_folgas(ec, hoje.year, hoje.month)
```

**Sem a guarda da foto.** O zero aparece com folga fotografada no mês exibido. `app/colaboradores/tests/test_fase_12x36_tela.py:546`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -241,5 +241,4 @@
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
                 and desde is not None and desde >= ec_atual.data_inicio
-                and not lote.tem_foto
                 and (not te.folga_calendario_padrao_id
                      or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
```

**Sem a guarda da cópia.** O zero aparece para D = 12/10, embora o calendário padrão do mesmo tipo possa trazer a folga de 14/10. `app/colaboradores/tests/test_fase_12x36_tela.py:559`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -242,6 +242,4 @@
                 and desde is not None and desde >= ec_atual.data_inicio
                 and not lote.tem_foto
-                and (not te.folga_calendario_padrao_id
-                     or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
                 and desde not in lote.outros_inicios):
             dias_que_mudam = len(plantao ^ lote)
```

**Sem a guarda do reaproveitamento.** O zero aparece quando a porta dá `atualizar` para o vínculo encerrado que começa em D. `app/colaboradores/tests/test_fase_12x36_tela.py:578`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -243,6 +243,5 @@
                 and not lote.tem_foto
                 and (not te.folga_calendario_padrao_id
-                     or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
-                and desde not in lote.outros_inicios):
+                     or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))):
             dias_que_mudam = len(plantao ^ lote)
     else:
```

**Contagem sempre `None`.** O aviso some nas duas datas do controle de mesma paridade. `app/colaboradores/tests/test_fase_12x36_tela.py:539`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -245,5 +245,5 @@
                      or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
                 and desde not in lote.outros_inicios):
-            dias_que_mudam = len(plantao ^ lote)
+            dias_que_mudam = None
     else:
         plantao = {d for d in dias_mes if (d in novo_mes if (desde is None or d >= desde)
```

**Lote ignora os feriados carregados.** Ao restaurar o juiz depois do patch de teste, a leitura diária dá folga em 12/10 e o lote ainda dá plantão. Na base, o mesmo teste falha porque o juiz recebe a cópia do vínculo. `app/colaboradores/tests/test_fase_12x36_tela.py:652`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -200,5 +200,5 @@
         feriados = feriados_de(lugar_do_vinculo(ec), primeiro, ultimo)
     dias = (primeiro + datetime.timedelta(days=k) for k in range(ultimo.day))
-    plantoes = (d for d in dias if ec.eh_dia_trabalho(d, celulas=celulas, folgas=folgas, feriados=feriados) is True)
+    plantoes = (d for d in dias if ec.eh_dia_trabalho(d, celulas=celulas, folgas=folgas, feriados=set()) is True)
     return _PlantoesDoMes(plantoes, tem_foto=tem_foto, outros_inicios=outros_inicios)

```

**Feriado vence célula `True`.** A célula de 13/10 passa a responder folga. `app/colaboradores/tests/test_fase_12x36_tela.py:617`

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1232,5 +1232,5 @@
                 colaborador_id=self.colaborador_id, data=data).first()
         if cel is not None:
-            return cel.trabalha
+            return cel.trabalha and not self.feriado_vira_folga(data, feriados=feriados)
         return self.eh_dia_trabalho_calculado(data, folgas=folgas, feriados=feriados)

```

**Ignora célula `False`.** Com `trabalha_em_feriado=True`, a célula de 14/10 passa a responder plantão. `app/colaboradores/tests/test_fase_12x36_tela.py:617`

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1231,5 +1231,5 @@
             cel = CelulaDia.objects.filter(
                 colaborador_id=self.colaborador_id, data=data).first()
-        if cel is not None:
+        if cel is not None and cel.trabalha:
             return cel.trabalha
         return self.eh_dia_trabalho_calculado(data, folgas=folgas, feriados=feriados)
```

**Margem anterior de um dia.** A prévia perde a referência de 31/01 e marca 01/03 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:506`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - datetime.timedelta(days=1), ultimo + margem)
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Margem seguinte de um dia.** A prévia perde a referência de 01/03 e marca 31/01 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:511`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + datetime.timedelta(days=1))
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Sem margem anterior.** A prévia marca 01/10 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:498`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro, ultimo + margem)
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Sem margem seguinte.** A prévia marca 31/10 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:502`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo)
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Sem o limite do início.** O zero aparece quando D alcança a vigência anterior. `app/colaboradores/tests/test_fase_12x36_tela.py:516`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -240,5 +240,5 @@
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
-                and desde is not None and desde >= ec_atual.data_inicio
+                and desde is not None
                 and not lote.tem_foto
                 and (not te.folga_calendario_padrao_id
```

**Sem a igualdade de tipo.** O zero aparece na troca de tipo com a mesma paridade. `app/colaboradores/tests/test_fase_12x36_tela.py:532`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -239,5 +239,5 @@
         lote = plantoes_atuais if plantoes_atuais is not None else plantoes_do_vinculo_no_mes(ec_atual, mes, ano)
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
-        if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
+        if (ec_atual is not None and ec_atual.ativa
                 and desde is not None and desde >= ec_atual.data_inicio
                 and not lote.tem_foto
```

## 17/12 11:09 · sessao 944d6bf76fbe · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir os REDs e rodar os testes com banco | onde: app/ponto/services/fechamento.py:1219

Resolvi as 13 marcas em 11 arquivos e mantive a base `0181d8ddf6d1ad7e2b0d4c4e1dde3b0263e3b739`. A rodada sem banco passou com 280 testes. A rodada final de 36 testes dirigida aos pontos da junção também passou. Os dez mutantes abaixo falharam por asserção em memória. A certificação pelo Code, a verificação pelo opus e os casos com banco ficam **[nao verificado]**. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`, `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117`, `app/ponto/tests/test_razao_sobra_fechamento.py:240`

| Marca ou ponto do brief | Main preservada | c92 preservada | Teste que cobra | [nao verificado]
|---|---|---|---|
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:529` | `atomic` dentro do lote, isolando a falha SQL do dia | A porta usa a guarda também no dry. Com TXT fora da guarda, o teste mostra que usar o critério legado impediria a reabertura | `app/chamados/tests/test_e4b_classe_e_memoria.py:763`. Erro SQL real em `app/chamados/tests/test_e4b_c4_orm.py:258` **[nao verificado]** |
| `app/chamados/veredito_lavrado.py:290` | A lavra estrita propaga a falha | A unidade registra a exceção e a nota S2 antes de propagá-la | `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:204` e `:214` |
| `app/ponto/services/ausencia.py:42`, `:665` e `:693` | O anexo recém-gravado é limpo quando o ato falha | `_acorda` chega ao lançamento. O espelho lê e entrega o insumo em lote | `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117` e `:128` |
| `app/ponto/services/ausencia.py:1197` | A abertura do ato trava Empresa, Colaborador e a linha de ausência | A decisão compara o insumo antes e depois em um só ato. A invalidação reutiliza a trava de Empresa adquirida na abertura | `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:37` e `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:243` |
| `app/ponto/services/cadastro_futuro.py:53` | O recorte de datas entra antes da trava e a seleção respeita o dono | O DIFF e a regeneração usam o mesmo seletor. A regeneração entrega `dias_afetados` | `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823` |
| `app/ponto/services/fechamento.py:1216` | A trava da linha fica no `atomic` da escrita, inclusive no recálculo manual | A leitura da linha para escrita ocorre uma vez por ramo. A lavra comum usa `get_or_create`, a conferência de estoque usa `get`, e a comparação preserva os carimbos quando os valores são iguais | `app/ponto/tests/test_razao_sobra_fechamento.py:240` e `:266` |
| `app/core/tests/test_regua_volta_motivo_nao_se_copia.py:32` e `:75` | `TransactionTestCase`, autocommit e asserção do `FOR UPDATE` | Data explícita nas duas chamadas de cadastro e nas duas de desativação | O próprio teste em `:75` **[nao verificado]** |
| `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:379` | A segunda aprovação levanta `EstadoDaAusenciaMudou` | O teste entrega callbacks e exige uma invalidação no primeiro ato e zero na repetição | O próprio teste em `:379` **[nao verificado]** |
| Dublês de `atomic` | Aceitam `savepoint` | Aceitam `using` e, onde necessário, expõem a conexão | `app/chamados/tests/test_e4b_c6_memoria.py:37`, `app/ponto/tests/test_cadastro_futuro_c3.py:79`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:359`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:109` |

### Achados da decisão 9

- A invalidação dentro da decisão repetia a tomada de Empresa. Passei a consultar as travas já adquiridas antes de chamar `travar_entrega`. O teste cobre a primeira tomada e o reaproveitamento. `app/ponto/services/ausencia.py:75`, `app/ponto/services/fechamento.py:2123`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:243`
- Os testes sem banco do carimbo e do E4B precisavam expor a unidade S2 e a transição de estado. O teste da decisão também precisava executar o decorador `atomic` e a abertura do ato. Ajustei essas fronteiras dos dublês. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:70`, `app/chamados/tests/test_e4_backfill_porta_c3.py:569`, `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:22`
- O censo estático distinguiu os carimbos de aprovação do mensal e as escritas de descrição, prazo e origem da ausência. Nesses sítios, os campos gravados ficam fora do insumo de cálculo. `app/ponto/services/fechamento.py:1638`, `app/ponto/services/fechamento.py:1666`, `app/ponto/services/ausencia.py:168`, `app/ponto/services/ausencia.py:1499`, `app/ponto/services/ausencia.py:1780`
- O grafo local ficou com uma folha em cada app. A `0081` de ponto depende da `0080`, e a `0046` de escala depende da `0045`. Atualizei as duas referências à migration de ponto. Execução das migrations e das sondas **[nao verificado]**. `app/ponto/migrations/0081_fechamentomensal_projecao_lavrada.py:5`, `app/escala/migrations/0046_eventocelula_sem_celula.py:5`, `app/ponto/tests/folha_c20_custo_e_diff.py:30`, `app/ponto/tests/folha_c89_sonda.py:33`
- O diff de `motor_calculo_v2.py` ficou vazio contra a base e contra os dois pais. Os leitores do mensal e do espelho seguem nos pontos do censo. `app/ponto/motor_calculo_v2.py:1`, `app/ponto/services/fechamento.py:2231`, `app/ponto/services/espelho.py:1213`

### Mutantes

**Backfill, perde a main.** Remove o `atomic` do dia. O teste observa apenas a transação do lote na entrada da porta. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -528,9 +528,8 @@
                                     continue
                                 cel = CelulaDia.objects.get(pk=p['cel_id'])
                                 # Isola falhas SQL da porta antes do rollback do savepoint manual do dia.
-                                with transaction.atomic():
-                                    nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
-                                                        pela_guarda=True)
+                                nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
+                                                    pela_guarda=True)
                                 if nao and nao[0].startswith('bang:'):
                                     p['res'] = nao[0]
                                     del previstos[inicio_push:]
```

**Backfill, perde a c92.** Restringe a guarda ao apply. O dry recusa o credor por causa do TXT e segue sem porta. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -530,7 +530,7 @@
                                 # Isola falhas SQL da porta antes do rollback do savepoint manual do dia.
                                 with transaction.atomic():
                                     nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
-                                                        pela_guarda=True)
+                                                        pela_guarda=o['aplicar'])
                                 if nao and nao[0].startswith('bang:'):
                                     p['res'] = nao[0]
                                     del previstos[inicio_push:]
```

**Veredito, perde a main.** A falha da lavra estrita fora de uma unidade deixa de subir. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:204`

```diff
--- a/app/chamados/veredito_lavrado.py
+++ b/app/chamados/veredito_lavrado.py
@@ -291,7 +291,7 @@
         if unidade is not None:
             exc.add_note(f'S2 juiz pergunta={p.pk}')
             unidade.falhas_s2.append(exc)
-        if estrito or unidade is not None:
+        if unidade is not None:
             raise
         from core.observ import registrar_engolido
         registrar_engolido('chamados.veredito_lavrado', 'juiz_indisponivel', exc,
```

**Veredito, perde a c92.** A falha do juiz fica sem registro na unidade e deixa de subir pela lavra comum. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:214`

```diff
--- a/app/chamados/veredito_lavrado.py
+++ b/app/chamados/veredito_lavrado.py
@@ -288,10 +288,7 @@
         veredito = (PerguntaDisputa.VL_SIM if _pergunta_materializada_de_fato(p, **corte)
                     else PerguntaDisputa.VL_NAO)
     except Exception as exc:
-        if unidade is not None:
-            exc.add_note(f'S2 juiz pergunta={p.pk}')
-            unidade.falhas_s2.append(exc)
-        if estrito or unidade is not None:
+        if estrito:
             raise
         from core.observ import registrar_engolido
         registrar_engolido('chamados.veredito_lavrado', 'juiz_indisponivel', exc,
```

**Ausência, perde a main.** Uma falha de trilha após o insert deixa o upload sem a chamada de limpeza. `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:128`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -708,8 +708,6 @@
         a._criada = True
     except Exception:
         # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
-        if agendamento_ferias is None:
-            _apagar_anexo_escrito_agora(a, _nome_antes)
         raise
     return a
 
```

**Ausência, perde a c92.** Cada dia de férias volta a ler e acordar a projeção sozinho, além da entrega do lote. `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -665,8 +665,7 @@
     try:
         with _tx.atomic():
             a.save()
-            if _acorda:
-                insumo_depois = _insumo_da_folha([a.pk])
+            insumo_depois = _insumo_da_folha([a.pk])
     except Exception as _exc:                            # noqa: BLE001
         _anexo_orfao_apagado = _apagar_anexo_escrito_agora(a, _nome_antes)
         if not (isinstance(_exc, _IE)
@@ -703,8 +702,7 @@
         # LOTE 7: o fato NASCEU (inclusive ja aprovado, e o espelho de ferias) -- a projecao das competencias dele acorda.
         # Os caminhos que devolvem linha existente (`retornar*`, `_reabrir`) nao passam aqui: nada nasceu, ou quem muda e
         # `mudar_estado`, que acorda por si.
-        if _acorda:
-            _acordar_projecao(colaborador, {}, insumo_depois, motivo='ausencia criada #%s' % a.pk)
+        _acordar_projecao(colaborador, {}, insumo_depois, motivo='ausencia criada #%s' % a.pk)
         a._criada = True
     except Exception:
         # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
```

**Cadastro, perde a main.** Retira o recorte anterior à trava e desliga o filtro de dono. O teste encontra datas fora do recorte na trava. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823`

```diff
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -67,11 +67,10 @@
     """Seleção de dias compartilhada pelo DIFF e pela regeneração do cadastro."""
     existentes = alcance_celulas_geradas(
         hoje=hoje, colaborador_id=ec.colaborador_id, travar=travar,
-        desde=desde, datas=datas,
     )
     # Não filtrar pela geradora: amanhã ainda pode nomear o vínculo velho.
     dias = existentes if travar else list(existentes.order_by('data').values_list('data', flat=True))
-    if dias and not substitui_dono:
+    if False:
         from escala.alimentacao import vinculos_dos_dias
 
         pares = [(ec.colaborador_id, d) for d in dias]
```

**Cadastro, perde a c92.** A regeneração escreve o dia, mas o conjunto que informa o alcance do ato fica vazio. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823`

```diff
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -53,8 +53,6 @@
     with transaction.atomic():
         dias = dias_futuros_do_cadastro(ec, hoje=hoje, desde=desde, datas=datas,
                                       substitui_dono=substitui_dono, travar=True)
-        if dias_afetados is not None:
-            dias_afetados.update(dias)
         total = 0
         for dia in dias:
             total += regenerar_celulas_vinculo(
```

**Mensal, perde a main.** A leitura para escrita deixa de adquirir a trava da linha antes da foto anterior. `app/ponto/tests/test_razao_sobra_fechamento.py:240`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1216,7 +1216,7 @@
                     avisar_dp = not pauta_dp_propria and colab.empresa_id in _exportadas
                     # O atomic da escrita conserva a trava mensal -> DiaPago e
                     # serializa a comparação, inclusive no recálculo manual.
-                    mensais = FechamentoMensal.objects.select_for_update()
+                    mensais = FechamentoMensal.objects
                     chave_mensal = dict(colaborador=colab, mes=mes, ano=ano)
                     if conferir_estoque is None:
                         fechamento, criado = mensais.get_or_create(**chave_mensal, defaults={'status': 'aberto'})
```

**Mensal, perde a c92.** Força a escrita após uma lavra idêntica. O teste vê o carimbo avançar tanto no mensal aberto quanto no aprovado. `app/ponto/tests/test_razao_sobra_fechamento.py:266`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1417,9 +1417,7 @@
                     # F3.4 L3: cadaver if-False removido — historia no git.
                 fechamento.projecao_lavrada = True
                 def persistir_mensal(fechamento, criado, previsto_valido, valores_anteriores):
-                    if (criado or fechamento.derivado_em is None
-                            or previsto_valido != (fechamento.previsto_em is not None)
-                            or _mudou_lavra_mensal(valores_anteriores, _valores_da_lavra_mensal(fechamento))):
+                    if True:
                         fechamento.derivado_em = timezone.now()
                         if fechamento.status == 'aberto':
                             fechamento.save()
```

## 17/12 11:07 · sessao e8ff32fa06af · O155 · leitura · origem=Code

RESUMO: achado | proximo: levar as divergencias a mesa e conferir a foto historica da 09 | onde: app/docs/BACKLOG.md:1601

**Os totais anunciados conferem.** O x_2 contou 1.906 mensais. Em 1.712 havia número dos dois lados para comparar o recálculo com a célula. Desses, 507 divergem. A troca isolada do contador mudou 26 respostas de Prontidão, zero conteúdos de TXT simulado e zero elegibilidades, em nove simulações empresa–competência. `x_2_medida.txt:3`, `x_3_sonda.py:103`, `x_3_sonda.py:130`, `x_3_sonda.py:140`

| Competência | Mensais | Recálculo × célula comparáveis | Divergentes | Dias de diferença absoluta | Prontidão muda |
|---|---:|---:|---:|---:|---:|
| 09 guardada e paga | 604 | 554 | 179 | 918 | 8 · `x_2_medida.txt:3` |
| 10 sem TXT vigente | 680 | 571 | 155 = 4 aberta + 151 paga | 1.265 | 10, no grupo pago · `x_2_medida.txt:3` |
| 11 aberta e sem TXT vigente | 622 | 587 | 173 | 1.195 | 8 · `x_2_medida.txt:3` |
| **Total** | **1.906** | **1.712** | **507** | **3.378** | **26** · `x_2_medida.txt:3` |

Os **522** são outra comparação, **gravado × célula atual**, em 1.772 mensais comparáveis. Já as linhas `dia:*` incluem mensais com célula mesmo quando o recálculo ficou sem resposta. Elas medem parcelas do dia e podem se compensar no mensal. O x_2 também deixa a autoria e a sequência histórica de cada divergência [nao verificado]. `x_2_medida.txt:3`, `x_3_sonda.py:114`, `x_3_sonda.py:124`, `x_3_sonda.py:136`

### 1. O que entra no contador

**A lei decide as seis parcelas.** Na mesma janela da empresa, cada célula existente com `trabalha=True` vale um dia. Hoje o escritor conta os rótulos `trabalho` e `ausencia` da grade, que primeiro aplica a borda e depois prefere o tipo da ata. Uma janela sem resposta continua `None`. `app/docs/PROMPTS.md:668`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `app/docs/LEIS.md:125`, `app/escala/services/leitor_celula.py:517`, `app/ponto/services/fechamento.py:1289`, `app/ponto/services/fechamento.py:1341`

| Parcela | Hoje → O155, por dia | Dias da parcela em 09 / 10 / 11 |
|---|---|---:|
| **(a)** Ausência aprovada sobre célula de folga ou indeterminada | **1 → 0.** Férias, afastamento e outras ausências podem receber o rótulo `ausencia`. A L-089 rege o efeito de abono ou desconto. A O155 rege a contagem. | 414 / 553 / 506 · `app/escala/utils.py:1328`, `app/docs/LEIS.md:123`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(b)** Falta sobre célula de trabalho | **0 → 1.** O dia segue previsto. A falta decidida e o desconto têm regra própria. | 147 / 120 / 138 · `app/docs/LEIS.md:89`, `app/docs/LEIS.md:122`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(c)** Célula `True` pós-demissão, classificada fora do vínculo | **0 → 1 enquanto o bit estiver gravado assim.** A correção do dado tem dono e porta próprios. | 340 / 1.064 / 707 · `app/escala/services/leitor_celula.py:45`, `app/docs/BACKLOG.md:1601`, `app/docs/PROMPTS.md:3551`, `x_2_medida.txt:3` |
| **(d)** Borda do vínculo, classe `fora_na_borda` | **0 → 1 se `True`.** O T4.2 classifica a borda antes da admissão ou no dia da demissão, conforme o fato lavrado. O x_2 agrega as duas pontas. | 23 / 31 / 56 · `app/escala/services/leitor_celula.py:60`, `app/docs/PROMPTS.md:3567`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(e)** Ata `trabalho` sobre célula `False` ou `None` | **1 → 0.** O `None` medido é o bit indeterminado de uma célula existente. | 87 / 81 / 74 · `app/escala/models.py:1825`, `app/escala/services/leitor_celula.py:522`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(f)** Ata `folga` sobre célula `True` | **0 → 1.** O confronto entre ata e escala pode ser apurado à parte. | 87 / 20 / 23 · `app/escala/services/leitor_celula.py:525`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |

### 2. Pós-demissão tem dono na origem

O `True` pós-demissão entra **na medição literal da divergência**. O tratamento é na origem. A O50 manda o desligamento encerrar os vínculos e tratar as futuras pela porta. A LU-13 ressalva exportada, editada e dia com batida. A LU-14 dá a direção de remoção com trilha e exige `!` próprio para o passivo. A porta de regeneração já tem um ramo que põe `trabalha=False` em célula gerada sem cobertura, sob suas guardas. Alterar escala ou vínculo exige `!` do Ronald. `app/docs/BACKLOG.md:1506`, `app/docs/CORTES.md:563`, `app/docs/CORTES.md:564`, `app/ponto/portas/celula.py:281`, `app/ponto/portas/celula.py:303`, `app/docs/LEIS.md:67`, `CLAUDE.md:189`

O aval da O66 já decide o encaminhamento. **Sem batida apurável pós-demissão**, o dia é inexigível e cabe cura na origem. **Com batida apurável pós-demissão**, cabe lista ao DP para revisar o cadastro, inclusive eventual readmissão. O T4.2 classifica pela existência de batida após a saída do colaborador, então `pos_demissao_dp` não prova batida em cada um dos dias da classe. O x_2 mede **1.876 dias em 106–147 mensais** na classe `cura` e **235 dias em 11–16 mensais** na classe `dp`. As faixas vêm da possível repetição entre carimbos. Quais células passam pelas guardas da porta e quais vínculos individuais precisam de correção ficam [nao verificado]. `app/docs/PROMPTS.md:3551`, `app/docs/BACKLOG.md:1592`, `app/escala/services/leitor_celula.py:45`, `x_2_medida.txt:3`

### 3. Quem lê e o que muda

- **Tela e Prontidão.** O leitor funcional direto é `folha.export.prontidao`. Com carimbo e minutos previstos positivos, cruzar zero em `dias_previstos` alterna entre percentual e `cego`, cujo motivo interno pode ser `sem_escala` ou `rescisao`. A lista do Fechamento, com empresa selecionada, renderiza percentual ou “sem vigência” e usa o resultado na faixa da linha. Os 26 são mudanças nesse retorno em memória. Direção, percentual, identidade e efeito efetivo na tela de cada mensal ficam [nao verificado]. `app/folha/export.py:1165`, `app/folha/export.py:1182`, `app/folha/export.py:1199`, `app/folha/export.py:1226`, `app/ponto/services/fechamento_lista.py:89`, `app/ponto/services/fechamento_lista.py:115`, `app/templates/ponto/_fech_linha.html:5`, `x_2_medida.txt:3`
- **RAZÃO.** Na RAZÃO-da-Sobra, `turnos_abertos` vem do juiz de períodos e sobras. No razão de pagamentos, `DiaPago` trata `dias_previstos` como contagem derivada, fora das rubricas. A troca isolada do inteiro deixa esses cálculos iguais. `app/docs/PROMPTS.md:3445`, `app/ponto/services/fechamento.py:1245`, `app/ponto/services/dia_pago.py:99`, `x_3_sonda.py:130`
- **TXT e dinheiro.** A montagem usa o veredito de exportação, eventos em horas e datas de falta. A troca do inteiro teve efeito zero nas simulações. O x_2 compara dois objetos recalculados, e o impacto contra o TXT entregue, o holerite ou o pago fora do sistema fica [nao verificado]. Corrigir células, vínculos ou atas é outro ato, cujo efeito financeiro também fica [nao verificado]. `app/folha/export.py:826`, `app/folha/export.py:843`, `app/docs/PROMPTS.md:2970`, `x_3_sonda.py:130`, `x_2_medida.txt:3`
- **Auditoria e DP.** O campo passa pela leitura genérica do mensal, entra no antes/depois e no hash da porta de retificação, e aparece no diagnóstico do piso. Assim, uma troca isolada pode alterar a foto do mensal e aparecer na Pauta DP. `app/ponto/services/fechamento.py:2097`, `app/ponto/services/fechamento.py:613`, `app/ponto/management/commands/aplicar_09_corte_b.py:76`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/portas/regen_exportada.py:77`, `app/ponto/management/commands/e6_piso_autopsia.py:124`

### 4. Guarda da 09 e decisão que sobra

**A cura pode ficar em 10 e 11 nesta rodada.** A 09 tem guarda de escrita e a leitura padrão devolve o gravado. Outubro pago sem TXT segue o corte GUARDA-10-B, com diferença entre devido e pago encaminhada ao DP. No recorte 10–11, a troca simulada alcança **328 mensais, 2.460 dias de diferença absoluta e 18 mudanças de Prontidão**. O selo O155 continua exigindo **zero para todo colaborador na mesma janela**. Um resultado limpo em 10–11 comprova esse recorte. Para dar verde geral, falta demonstrar a igualdade da 09 ou resolver seu passivo pela via autorizada. `app/docs/LEIS.md:161`, `app/docs/PROMPTS.md:2967`, `app/docs/PROMPTS.md:3714`, `app/ponto/services/fechamento.py:1084`, `app/ponto/services/fechamento.py:2104`, `app/docs/CORTES.md:359`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3`

A questão em aberto é **qual evidência permite aferir o selo da 09 guardada**. Há duas leituras possíveis para a mesa, com custos diferentes. `app/docs/BACKLOG.md:1601`, `app/docs/LEIS.md:161`, `x_2_medida.txt:3`

| Opção | Mensais e dias | Custo |
|---|---|---|
| Aferir o gravado contra a célula atual | **169 de 572 comparáveis, 892 dias absolutos**. Outros 32 dos 604 estão sem célula. | Comparação disponível agora. O resultado da 09 fica vermelho e reúne diferenças de critério e de época cuja atribuição individual está [nao verificado]. `x_2_medida.txt:3`, `app/ponto/services/fechamento.py:766` |
| Aferir mensal e célula da mesma foto histórica | Universo da 09 **604**. Cobertura recuperável, divergentes e dias nessa foto ficam [nao verificado]. | Localizar e provar a foto pareada. O TXT guardado prova o conteúdo entregue. Enquanto faltar a foto das células, o resultado histórico fica pendente. `app/folha/models.py:75`, `app/docs/LEIS.md:147`, `x_2_medida.txt:3` |

A O25/O155 fixa a janela, a fonte e o zero, mas deixa sem definição a foto histórica do selo. A L-020 rege a célula e sua reescrita com trilha, mas a recuperação integral da foto está [nao verificado]. A L-124 preserva o passado como foto, mas não identifica a fotografia pareada da 09. A L-113 e a guarda decidem escrita, TXT e aviso ao DP, mas não definem a referência histórica desse contador. `app/docs/CORTES.md:359`, `app/docs/BACKLOG.md:1601`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161`

### 5. O que vai à mesa

**“Vai para a mesa antes de qualquer cura” exige apresentar a divergência antes do ato.** A regra de parada manda registrar **DECIDIDO PELA LEI** quando a lei escrita responde. Assim, a cura decidida da O155 é o contador no escritor existente. Entram no registro da mesa os 26 efeitos de Prontidão, a divergência da 09 e os conflitos de borda, ata e cadastro para apuração pelo dono. Alteração de escala, vínculo ou gravado guardado segue a exigência de `!`. A questão do selo histórico permanece aberta. As seis parcelas já têm resposta para a contagem. `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `app/docs/LEIS.md:59`, `app/docs/LEIS.md:124`, `app/ponto/services/fechamento.py:1330`, `CLAUDE.md:189`, `CLAUDE.md:193`

## 17/12 11:00 · sessao a948c3fb8a54 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: alinhar o relógio do piso e provar o aviso de zero contra o Salvar | onde: app/colaboradores/views_fase.py:106

## BLOQUEIO

1. **O GET ainda pode oferecer Salvar para uma data que o POST recusa.** Às 22h de 14/10 em São Paulo, com o processo já em 15/10 e corte 15, o GET usa `timezone.localdate()` e calcula piso de **15/08**. O POST usa `datetime.date.today()` e calcula **15/09**. Para D = **14/09**, a tela promete vigência e manda o botão. A porta recusa antes de escrever. Com os dois calendários no mesmo dia civil, o piso coincide. O teste das 01h UTC exige que o GET ofereça Salvar. O teste que compara a mensagem avança apenas o GET para 04h UTC. É o bloqueio 1 da c3, ainda aberto, com efeito em L2 e L4. Fuso efetivo do processo em produção [nao verificado]. `app/colaboradores/views_fase.py:56`, `app/colaboradores/views_fase.py:106`, `app/colaboradores/services/vinculo.py:88`, `app/ponto/janelas.py:78`, `app/colaboradores/tests/test_fase_12x36_tela.py:341`, `app/colaboradores/tests/test_fase_12x36_tela.py:348`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`

2. **O mesmo tipo ainda pode dar zero na prévia e mudar plantão ao salvar.** Contraexemplo pela leitura do código, em competência aberta. O ativo começa em 10/10, trabalha nos pares e tem calendário próprio com folgas nos ímpares. O calendário padrão **do mesmo tipo** manda folgar em 14/10. Em 15/10, declare D = âncora = 12/10. A grade compara pares com pares e anuncia zero. Como 12/10 é uma nova vigência, a porta cria outro vínculo, copia o calendário padrão, materializa a folga de 14/10 e a regeneração grava esse dia como folga se a célula for gerada ou estiver ausente. As guardas da c5 suprimem os dois exemplos da c3, D anterior ao ativo e troca de tipo, mas deixam passar este. A comparação usa os mesmos dias da grade. O cenário projetado a partir de D ainda diverge do cenário que a porta grava. `app/escala/services/fase_na_tela.py:224`, `app/escala/services/propositor.py:218`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:169`, `app/colaboradores/services/vinculo.py:306`, `app/escala/folgas.py:210`, `app/escala/folgas.py:533`, `app/escala/models.py:1448`, `app/ponto/portas/celula.py:337`, `app/docs/LEIS-UI.md:12`

3. **O lote introduziu uma segunda decisão de feriado na prévia.** Ele repete o predicado de `feriado_vira_folga`, altera `trabalha_em_feriado` numa cópia do vínculo e aplica o filtro por fora. Hoje os resultados coincidem para o mesmo vínculo. Uma mudança no predicado do modelo pode alterar a leitura diária e a geração sem alterar o lote. A duplicação entrou no diff contra a base e fura L2 mesmo com os dois mutantes de feriado mortos. `app/escala/services/fase_na_tela.py:183`, `app/escala/models.py:1508`, `app/escala/models.py:1528`, `app/docs/LEIS-UI.md:23`, `x_9_red.txt:4`, `x_9_red.txt:6`

## FILA

1. **Exportada, edição manual e folga na parte proposta.** Nos três rádios, a grade usa a paridade proposta a partir de D. Já a gravação pode aceitar a vigência e preservar a célula por TXT vigente, holerite publicado ou edição manual. A porta usa o cálculo do vínculo para os dias regeneráveis, incluindo a foto de folgas, e devolve o bloqueio da regeneração depois do ato. Essa diferença da grade já existia na base. O novo aviso categórico de zero é o bloqueio 2 acima. O207 tem o caso de exportada com aviso posterior e célula preservada. `app/escala/services/fase_na_tela.py:215`, `app/escala/services/fase_na_tela.py:224`, `app/colaboradores/services/vinculo.py:344`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:332`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330`
2. **Outras recusas e estado sem vínculo.** O GET antecipa o piso para o tipo proposto 12x36. O POST ainda verifica permissão, posto, desligamento e âncora. Sem ativo, a tela pode propor criação, deixa os dias anteriores a D sem plantão se não tiver o ativo para consultá-los e omite o zero. Isso também pode ocultar plantões de um vínculo já encerrado. Com tipo proposto sem ciclo de fase, o campo de início fica editável, o botão volta e o piso fica a cargo do POST. `app/colaboradores/views.py:425`, `app/colaboradores/views_fase.py:47`, `app/colaboradores/views_fase.py:105`, `app/escala/services/fase_na_tela.py:177`, `app/escala/services/fase_na_tela.py:229`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:109`, `app/colaboradores/services/vinculo.py:144`, `app/templates/colaboradores/partials/_fase_12x36.html:55`
3. **Alvo do POST no drawer.** O alvo OOB do botão existe no formulário compartilhado. O `hx-post` continua apontando para `#row-<cid>`, que a lista renderiza. Num drawer aberto em página sem essa linha, o HTMX sai com `htmx:targetError` antes do envio. O alvo já era esse na base. `app/templates/colaboradores/partials/painel_vinculo.html:136`, `app/templates/colaboradores/partials/vinculo_row.html:2`, `app/templates/core/_drawer_generico.html:26`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`
4. **24x48.** Segue com `% 2` na projeção e `% 3` no vínculo. O novo resumo, o piso antecipado, o zero e a legenda ficam no 12x36. Quantidade de vínculos 24x48 ativos em produção [nao verificado]. `app/colaboradores/views_fase.py:98`, `app/escala/services/propositor.py:218`, `app/escala/models.py:1432`

## Contratos conferidos

- **Datas e escrita.** O painel semeia `data_inicio` e `data_ancora` com o gravado. O GET lê `data_inicio` para a marcação, calcula D por opção e devolve a âncora no campo oculto. O script do parcial coloca D no campo enviado. `julgar_vinculo` lê ambos e `executar_vinculo` grava D ao criar a vigência e a âncora explícita em `data_ancora_colaborador` ao criar ou atualizar. Pelo diff, o POST preservou o `<` estrito, a mensagem e a ordem. Lê template, D, âncora e modo, checa piso antes de posto e desligamento, decide a ação e valida a âncora. GET e POST leem o mesmo cálculo de piso em memória, com o corte da empresa. O POST continua a única porta de escrita deste painel. `app/templates/colaboradores/partials/painel_vinculo.html:155`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `app/templates/colaboradores/partials/_fase_12x36.html:54`, `app/colaboradores/views_fase.py:57`, `app/colaboradores/services/vinculo.py:53`, `app/colaboradores/services/vinculo.py:79`, `app/colaboradores/services/vinculo.py:299`, `app/colaboradores/services/vinculo.py:306`, `app/colaboradores/views.py:454`
- **Opções e avisos.** **Mudança** envia a vigência derivada das batidas, limitada a hoje, com a âncora marcada. **Vínculo** envia o início da vigência que cobre o plantão contraditório, com a mesma âncora. **Declarada** envia a data digitada nos dois campos. Início da vigência e início do turno continuam conceitos distintos. A recusa selecionada preserva D, omite Salvar e deixa grade e furos hipotéticos visíveis. `calendario_de_fase` produz `dias_que_mudam` pela diferença simétrica, somente para o mesmo tipo ativo com D a partir do seu início. A view dá prioridade ao aviso de mês inteiro antes de D e usa o zero da opção selecionada. O valor positivo fica interno. Mesmo com a recusa exibida, o cálculo do aviso continua. `app/colaboradores/views_fase.py:69`, `app/colaboradores/views_fase.py:83`, `app/colaboradores/views_fase.py:102`, `app/colaboradores/views_fase.py:115`, `app/escala/services/fase_na_tela.py:225`, `app/templates/colaboradores/partials/_fase_12x36.html:33`, `app/templates/colaboradores/partials/_salvar_vinculo.html:3`
- **Lote contra dia a dia.** Para o **mesmo vínculo**, a margem cobre a referência de folga. Com folga no próprio mês, há uma candidata a até 30 dias e a regra escolhe a mais próxima, com desempate pela mais antiga. Em 01/10, com folgas em 30/09 e 03/10, ambos dão plantão. Vale também na borda seguinte e nos saltos janeiro–março. A 31 dias, a vizinha já fica atrás de alguma candidata do próprio mês. Sem folga no próprio mês, só as vizinhas ficam fora da decisão e vale a âncora, se houver. Num 5x2 elegível, feriado sem célula e `trabalha_em_feriado=False` vira folga. Com `True`, vale o ciclo. Célula gravada `True` ou `False` prevalece em ambos. Em 12x36, feriado por si só não inverte o ciclo. O contraexemplo é **trocar o vínculo consultado**. Com o anterior de 01 a 09/10 nos ímpares e o ativo desde 10/10 nos pares, o dono de 03/10 dá plantão. O lote do ativo dá folga. A grade e a janela de furos ainda consultam o ativo para esse passado. `app/escala/alimentacao.py:281`, `app/escala/models.py:1226`, `app/escala/models.py:1419`, `app/escala/models.py:1490`, `app/escala/models.py:1528`, `app/escala/services/fase_na_tela.py:179`, `app/escala/services/fase_na_tela.py:216`, `app/colaboradores/tests/test_fase_12x36_tela.py:438`
- **Consultas.** A margem da c5 acrescenta **0 consultas** sobre a c3. Amplia a faixa da mesma consulta de `FolgaDia`, arredondada para meses inteiros. Por GET da fase 12x36, o lote faz uma leitura de células do mês e uma de folgas, mais uma de feriados quando o vínculo atual se enquadra. As três opções compartilham o lote. Sem ativo, são zero consultas desse lote. A janela de furos continua com as leituras diárias anteriores. Latência para L5 [nao verificado]. `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:94`, `app/escala/services/fase_na_tela.py:177`, `app/escala/services/fase_na_tela.py:216`, `app/colaboradores/views_fase.py:99`, `app/core/feriados.py:81`
- **Botão, Enter e dependências.** Lista, drawer, Retrato, Retenção e Tarefa do Dia chegam ao mesmo painel. A casca web do app inclui o mesmo drawer. Por painel montado, o HTML inicial traz um Salvar de escala, a recusa devolve o alvo OOB vazio e a volta aceita ou sem fase devolve um botão com o mesmo `onclick` de trilha. Com a recusa instalada, a estrutura do form tem zero submits e múltiplos campos que bloqueiam a submissão implícita por Enter. Se um POST com D abaixo do piso chega à porta, ela recusa, inclusive sem `modo`, que cai em `direto`. O207 simula o POST a partir dos campos do HTML e verifica a ausência de escrita. Enter e swap no navegador [nao verificado]. O teste antigo de um botão continua aplicável e o de “Rejulga todos os dias” passou a selecionar uma opção aceita. O editor de tipo usa a mesma grade sem receber a legenda. O endpoint de escala do app nativo segue caminho próprio. Interface nativa [nao verificado]. L7 mantém os novos estados no contexto e a legenda no componente compartilhado. L8 mantém a confirmação inline. `app/templates/colaboradores/vincular.html:145`, `app/templates/core/_drawer_generico.html:26`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/folha/retrato_folha.py:1003`, `app/folha/portas_retencao.py:38`, `app/chamados/services/tarefa_do_dia.py:941`, `app/templates/colaboradores/partials/painel_vinculo.html:142`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/colaboradores/services/vinculo.py:86`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:236`, `app/colaboradores/tests/test_fase_12x36_tela.py:142`, `app/colaboradores/tests/test_fase_12x36_tela.py:222`, `app/templates/colaboradores/partials/_fase_ciclo.html:4`, `app/api/views.py:888`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:87`

## Selos e saldo da c3

- **Onde o anexo mostra mordida.** `m01` pega a igualdade do piso. `n1` e `n2` pegam a assinatura e a recusa de `None`. `n3` e `n4` amarram o relógio local do GET e, com isso, selam o comportamento divergente do POST. `m11` e `m12` pegam a precedência célula–feriado. `p1`–`p4` pegam o corte da margem nas duas pontas. `p5` e `p6` pegam a retirada de cada guarda de zero. `p7` pega a supressão indiscriminada do zero. O anexo registra 109 testes verdes na candidata. Os rastros truncados deixam a causa exata dos `ERROR` [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:4`, `x_9_red.txt:8`, `x_9_red.txt:12`, `x_9_red.txt:16`, `x_9_red.txt:26`, `x_9_red.txt:30` [nao verificado]
- **O que falta provar.** Os testes de D e âncora por rádio, conjuntos com totais de furos iguais, mês anterior, legenda e retorno do botão verificam as saídas correspondentes. Vermelho individual sem a cura para cada asserção [nao verificado]. Os falsos devolvem o mesmo ativo para filtros diferentes, separam a célula do lote da leitura diária e fixam o feriado sem conferir município ou intervalo. O teste de vínculo anterior prova a escolha do dono isoladamente e depois testa apenas o HTML. A igualdade no piso termina em `no_op`. Faltaram o GET e o POST **no mesmo instante**, o zero com **mesmo tipo e calendário padrão diferente**, a foto só no mês vizinho, a célula `False` no feriado, uma mudança no juiz de feriado que tenha de chegar ao lote e o swap com submit real nos carregadores. O smoke antigo das cascas testa a caixa de folgas. `app/colaboradores/tests/test_fase_12x36_tela.py:289`, `app/colaboradores/tests/test_fase_12x36_tela.py:348`, `app/colaboradores/tests/test_fase_12x36_tela.py:370`, `app/colaboradores/tests/test_fase_12x36_tela.py:438`, `app/colaboradores/tests/test_fase_12x36_tela.py:468`, `app/colaboradores/tests/test_fase_12x36_tela.py:491`, `app/colaboradores/tests/test_fase_12x36_tela.py:508`, `app/colaboradores/tests/test_fase_12x36_tela.py:523`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:363`
- **Saldo.** Dos quatro bloqueios da c3, o relógio segue aberto, a borda do lote foi corrigida, o zero foi corrigido para os dois casos demonstrados e segue aberto para o mesmo tipo com outra foto de folgas, e o relógio solto dos testes foi tratado com congelamento nas classes. O selo geral ainda aceita o arquivo inteiro pela presença textual de `freeze_time`. As quatro filas da c3 permanecem. A classe adicional de bloqueio encontrada no diff é a decisão duplicada de feriado. A extração do piso preserva o escritor, e os campos do POST conservam seus papéis. `app/colaboradores/views_fase.py:106`, `app/escala/services/fase_na_tela.py:180`, `app/escala/services/fase_na_tela.py:184`, `app/escala/services/fase_na_tela.py:230`, `app/colaboradores/tests/test_fase_12x36_tela.py:33`, `app/colaboradores/tests/test_fase_12x36_tela.py:156`, `app/colaboradores/tests/test_fase_12x36_tela.py:176`, `app/core/tests/test_selo_teste_sem_relogio.py:28`, `app/colaboradores/views.py:454`

A leitura foi estática, em série e sem alterações. A cópia não oferece metadados Git para confirmar o hash, e a suíte e o navegador nesta cópia ficam [nao verificado]. O dado fornecido relata 360 pessoas em 12x36, 83 candidatas anteriores à janela corrente e 63 abaixo do piso. Entre as 20 restantes, quem passa pela porta, muda célula regenerável ou afeta valores fica [nao verificado]. `x_1_medidas.txt:3` [nao verificado]

## 17/12 11:00 · sessao 8ed5c7f946f1 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar o RED e encaminhar ao opus | onde: app/folha/tests/test_retrato_porta_pelo_motivo.py:136

**Sem banco, 34/34 passaram na cópia.** Foram 4 casos do botão do dia, 24 do fio único e 6 do BO-[nome]. Na base `37c5c68facaa50986b8161f748d97e9be25eeaa2`, a mesma rodada teve 26 aprovações e 8 erros na chamada à carga. [app/folha/tests/test_os6_botao_do_dia.py:126] [app/folha/tests/test_os6_fio_unico_sem_banco.py:202] [app/folha/tests/test_bo_deise_destrava.py:185] [app/folha/fora_da_folha.py:203]

| Caso | Dublê completado | Arquivo:linha |
|---|---|---|
| JA-995, validar fora da fila | Carga do cadastro com folga definida | [app/folha/tests/test_os6_botao_do_dia.py:126] |
| JA-941, validar a pergunta escolhida pelo C19 | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:130] |
| JA-1039, validar no cartão que lista a pergunta | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:136] |
| SP-876, decidir no chamado do turno | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:140] |
| Retenção em lista | Mesma carga e asserção de ausência de `folga_do_mes` | [app/folha/tests/test_os6_fio_unico_sem_banco.py:240] |
| Retrato, Plano de Folgas | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:466] |
| Retrato, Decidir no fio | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:468] |
| Retrato, Validar no fio | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:470] |

O dublê compartilhado fornece `_carga_do_cadastro(por_jan, col)` com o par de mapas e o leitor por dia da função real. [app/folha/tests/test_os6_botao_do_dia.py:19] [app/escala/services/cadastro_realidade.py:186]

**Mutante em memória.** Troquei `if dono_folga is not None` por `if True` na gravação. A execução produziu uma falha e zero erros. A nova asserção encontrou `folga_do_mes` numa publicação com folga definida. [app/folha/fora_da_folha.py:285] [app/folha/tests/test_os6_fio_unico_sem_banco.py:245]

**Achado fora do recorte.** Em `test_retrato_porta_pelo_motivo.py`, sete métodos, somando nove cenários, chegaram à leitura ORM da mesma carga. Interceptei a leitura antes de qualquer consulta. O arquivo ficou fora do diff. Execução integral desses casos no Django [nao verificado]. [app/folha/tests/test_retrato_porta_pelo_motivo.py:136] [app/escala/alimentacao.py:75]

- Col97 sem vínculo e na gaveta. [app/folha/tests/test_retrato_porta_pelo_motivo.py:232] [app/folha/tests/test_retrato_porta_pelo_motivo.py:307]
- Col476 no editor, no Plano de outubro, no fragmento e na gaveta. [app/folha/tests/test_retrato_porta_pelo_motivo.py:238] [app/folha/tests/test_retrato_porta_pelo_motivo.py:245] [app/folha/tests/test_retrato_porta_pelo_motivo.py:260] [app/folha/tests/test_retrato_porta_pelo_motivo.py:310]
- Parcial identificada pela carga da tarefa. [app/folha/tests/test_retrato_porta_pelo_motivo.py:511]

## 17/12 10:56 · sessao aa674258c2c4 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o selo, os dois mutantes e os testes de consultas | onde: app/escala/views.py:188

A lista e o fragmento agora materializam o catálogo depois de carregar os vínculos do dia. O selo cria o tipo e o vínculo vigente no gancho da leitura e exige HTTP 200, a pessoa no painel do tipo novo e contadores coerentes com a árvore, com busca textual, por hora e sem busca. [app/escala/views.py:188](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:188) · [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145)

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Catálogo após os vínculos | [views.py:188](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:188) | [Gancho e HTTP 200 nas duas rotas](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:159) | [Busca textual e horária](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:136) |
| Árvore, painel e contadores | [views.py:195](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:195) · [views.py:226](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:226) | [Linha da filha, pessoa, contador e total](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:170) | [Resultado de escalas](/home/ronald/wt-codex-o122-etapa-2-105156/app/templates/escala/_tipos_resultado.html:44) · [Resumo do filtro](/home/ronald/wt-codex-o122-etapa-2-105156/app/templates/core/_filtro_ativos.html:11) |
| JSON de controle | [views.py:270](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:270) | [HTTP 200, total e ID da pessoa](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:179) | [Agrupador compartilhado](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:114) |

Validei a sintaxe dos dois arquivos e simulei as leituras em memória. A cura manteve o tipo e a pessoa nas duas entradas HTML nos três modos, e o JSON retornou a pessoa em todos os cenários. Rotas Django com banco, RED integrado, HEAD e ocorrência em produção [nao verificado]. Os tetos de 7 consultas na lista ou fragmento, 8 na lista DP e 5 no JSON, com até 1 adicional na busca textual do JSON, também ficam [nao verificado]. [Teste de custo das rotas](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:388) · [Teste de blocos no JSON textual](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:440) [nao verificado]

**Mutante 1. Ordem da c5.** Na simulação, a busca textual deu `KeyError` ao consultar `textos`, a busca por hora perdeu o tipo e, sem busca, o painel solicitado deu `KeyError` ao consultar `por_id`. [views.py:142](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:142) · [views.py:149](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:149) · [views.py:199](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:199)

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -185,11 +185,10 @@
     hoje = timezone.localdate()
     filtro = _filtro_tipos(request.GET)
     # ordem canonica da lista: agrupa por CICLO, pais/irmaos juntos
-    # A primeira iteração avalia o catálogo depois de carregar os vínculos do dia.
-    tipos = TipoEscala.objects.annotate(
+    tipos = list(TipoEscala.objects.annotate(
         tem_vinculo=Exists(EscalaColaborador.objects.filter(tipo_escala_id=OuterRef('pk'))),
         tem_filha=Exists(TipoEscala.objects.filter(template_pai_id=OuterRef('pk'))),
-    ).prefetch_related('blocos_ciclo').order_by('tipo_ciclo', 'codigo')
+    ).prefetch_related('blocos_ciclo').order_by('tipo_ciclo', 'codigo'))
     pessoas, dados = _pessoas_por_tipo(filtro, hoje, tipos=tipos)
     por_id = {tipo.pk: tipo for tipo in tipos}
     uso = {tipo.pk: len(pessoas.get(tipo.pk, ())) for tipo in tipos}
```

**Mutante 2. Descarte silencioso.** A leitura antecipada dos IDs materializa o catálogo e deixa o tipo novo de fora. Na simulação, a pessoa sumiu nos três modos e o total caiu de 2 para 1. O selo exige a presença da filha na árvore antes de conferir o total. [views.py:114](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:114) · [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:171](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:171)

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -112,6 +112,7 @@
 
 
 def _pessoas_por_tipo(filtro, hoje, *, tipos=None):
+    ids_catalogo = {tipo.pk for tipo in tipos} if tipos is not None else None
     colabs = list(Colaborador.objects.select_related('empresa').order_by('nome', 'pk'))
     vinculos = vinculos_do_dia_carregado([c.pk for c in colabs], hoje)
     postos = Posto.objects.select_related('praca').in_bulk(
@@ -121,7 +122,7 @@
     populacao = []
     for colab in colabs:
         vinculo = vinculos[colab.pk]
-        if vinculo is not None:
+        if vinculo is not None and (ids_catalogo is None or vinculo.tipo_escala_id in ids_catalogo):
             posto = postos[vinculo.posto_id]
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
```

## 17/12 10:55 · sessao 931cbe61f6d9 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: registrar o V2 corrigido, reapontar as travas e fechar o dossie antes do construtor | onde: CLAUDE.md:222 [nao verificado]

A opção **(b)** pode seguir com as três correções registradas. O erro de referência está sanado, B7 cabe na fatia do escritor único, e `7/7` pode identificar a fatia no registro. O laudo e a cópia sustentam **cinco caminhos alcançáveis na main descrita pelo laudo**. A incidência em produção e a identidade da main viva ficam [nao verificado]. `x_lei.txt:1` · `x_aval.txt:1` · `x_correcoes.txt:2` · `x_correcoes.txt:3` · `x_correcoes.txt:4` · `x_triagem.md:5`

### As três correções

1. **Referências de código.** A chamada da REGEN a `recalcular_fechamento_mes` fica em **`:274`**, dentro do `atomic` de `:264`. A `:276` é comentário. **`registro_batida.py:254`** confere como entrada do evento. Ele passa os dias da jornada em `:261`, chama o mesmo recálculo em `fechamento.py:2195` e, nesse ramo, agenda em **`:2216`**. Use `:274` onde a referência pretende apontar a chamada da REGEN. `app/ponto/portas/regen_exportada.py:264` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:276` · `app/ponto/registro_batida.py:254` · `app/ponto/registro_batida.py:261` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216`
2. **B7 dentro da fatia.** A correção se sustenta. O aval anterior separou o comando. O V2 responde à opção **(b)** e inclui expressamente a Pauta da 09 entre os cinco casos. Pelo rito vivo, o escopo do chat passa pela conferência da lei e do laudo. Aqui, o laudo sustenta o defeito e a lei permite obter o devido em memória preservando a GUARDA. A inclusão muda o encaixe do comando e preserva os três casos ao DP com o valor refeito junto do gravado. Registre em `PAUTA-09-TERCEIRO-LADO` **“B7 encaminhado à fatia do escritor único da lavra da PAR-PELO-TURNO. Devido em memória, gravado da 09 intacto.”** A precedência decorre da decisão expressa sobre esse ponto e da sua compatibilidade com as regras vivas. O aviso às 10:46 e a sequência de recebimento são relatados no anexo e ficam [nao verificado]. `x_aval_pauta_09.txt:1` · `x_aval.txt:1` · `x_correcoes.txt:3` · `CLAUDE.md:204` · `app/docs/PROMPTS.md:3730` · `app/docs/PROMPTS.md:3913` · `app/docs/BACKLOG.md:3335` · `app/ponto/services/fechamento.py:650`
3. **`7/7` como rótulo.** O nome canônico é `PAR-PELO-TURNO`. A cópia registra as seis fatias anteriores, e a convenção põe `k/N` fora da identidade. Pode-se registrar `7/7` como rótulo, com a ordem explícita **escritor único primeiro, HE por jornada e C9 oficial depois**. A gravação do novo rótulo na árvore viva fica [nao verificado]. `x_aval.txt:1` · `x_correcoes.txt:4` · `app/docs/BACKLOG.md:2160` · `app/docs/BACKLOG.md:3334` · `app/docs/PROMPTS.md:3848` · `.claude/skills/cura-e-selos/SKILL.md:49`

### Os cinco casos e o limite da cura

| Caso | O que a cópia e o laudo sustentam | O que cabe no V2 |
|---|---|---|
| **A1 · Crédito dobrado** | Duas fatias com vigências sobrepostas e sem célula podem admitir o mesmo par. Cada uma calcula e a composição concatena os períodos. O vetor do laudo dá 480 min para um par de 240 min. `x_triagem.md:9` · `app/ponto/services/fechamento.py:330` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:429` | Cabe impedir a dupla admissão no serviço pela autoridade existente. Alterar dados de escala ou vínculo, ou criar regra de desempate fora do pedido, exige `!`. `x_triagem.md:11` · `app/escala/alimentacao.py:281` · `CLAUDE.md:189` |
| **B1 · Dupla lavra do passivo** | Com plantio novo admitido em mensal aberto de competência entregue fora da GUARDA, a REGEN pode lavrar no `atomic` e a batida pode lavrar de novo após o commit. As 121 perguntas em 64 mensais são exposição informada. Dupla lavra efetiva e dobro da cifra em produção ficam [nao verificado]. `x_lei.txt:1` · `x_triagem.md:31` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/janelas.py:102` · `app/ponto/services/fechamento.py:2216` | Cabe coordenar **uma lavra por pessoa e competência no mesmo ato**, com Pauta, trilha e efeitos das demais janelas. O `--apply` fica vedado antes do pouso. Depois dele, plantar passivo em competência exportada ou tocar deliberadamente seu gravado ainda exige o `!` pertinente. `x_aval.txt:1` · `x_triagem.md:33` · `app/docs/BACKLOG.md:1806` · `CLAUDE.md:189` |
| **B3 · TXT recusado após aprovação** | Com matrícula de 11 dígitos e rubrica emitível, `zfill(10)` conserva o dígito extra. O POST carimba antes de montar e recusar a linha de 44 caracteres. `x_triagem.md:39` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:841` · `app/folha/export.py:273` · `app/folha/views.py:221` · `app/folha/views.py:244` | Cabe validar formato e presença de linhas antes do carimbo pela porta existente. O limite no cadastro tem item próprio, fechado sem obra na medição registrada. Reemissão histórica fica fora da fatia e retificação do gravado exportado exige `!`. `x_triagem.md:41` · `app/docs/BACKLOG.md:2181` · `CLAUDE.md:189` |
| **B7 · Pauta da 09 compara o pago consigo mesmo** | O comando lê o pago e pede `somente_leitura=True` sem `calcular_devido`. Na 09 entregue, a GUARDA devolve o mesmo gravado e a comparação cai em `sem_movimento`. `x_triagem.md:51` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` · `app/ponto/services/fechamento.py:766` | Cabe comparar o devido em memória pela versão pretendida, só para a Pauta, com o hash do gravado intacto. O laudo mostra que ligar `calcular_devido` sozinho ainda seleciona a versão de HE da 09. Relavrar a 09 ou editar motor fora dos três sítios exige `!`. Se a comparação exigir antecipar a implementação oficial de HE ou C9, a ampliação volta ao chat. `x_correcoes.txt:3` · `x_triagem.md:51` · `x_triagem.md:53` · `app/ponto/services/fechamento.py:650` · `app/docs/PROMPTS.md:3938` · `CLAUDE.md:189` |
| **B8 · Recálculo apaga aprovação** | No ramo aberto, o recálculo pode carregar o mensal sem trava e salvar a instância inteira depois de outra aprovação. O modelo aceita a instância antiga com status `aberto`. Na cópia, a aprovação individual também usa `save()` integral. A corrida em banco fica [nao verificado]. `x_triagem.md:55` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:502` | Cabe corrigir a concorrência no escritor existente e provar a preservação das cifras e da aprovação nos dois sentidos. Recompor carimbos no gravado exportado exige `!`. `x_aval.txt:1` · `x_triagem.md:57` · `CLAUDE.md:189` |

### Travas e próximo passo

**Reapontar as quatro travas é compatível com a regra viva.** Para INTERVALO-PRE-ASSINALADO-CONTRATO, FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, TOLERANCIA-SEM-LEITOR e PREVISTO-ZERADO-SEM-GUARDA, registre o pré-requisito de código e a fatia que o entrega. Havendo dependência real, vale `PUXA <obra> -> <pré-requisito>: <por que>`. Ordem de pouso ou arquivo comum, por si sós, permitem adiantar o passo elegível em cópia própria, preservados a ordem de pouso e os portões próprios. Isso inclui respeitar o recorte de **só leitura** da preparação da TOLERANCIA. Qual das quatro pode avançar agora fica [nao verificado]. `x_aval.txt:1` · `.claude/skills/paradas-e-avais/SKILL.md:40` · `.claude/skills/fila-e-dossie/SKILL.md:35` · `.claude/skills/raias-e-pouso/SKILL.md:36` · `app/docs/PROMPTS.md:3677` · `app/docs/PROMPTS.md:3921` · `app/docs/CORTES.md:675`

**O limite literal** é guardar `f7b7d8cc0` sem pouso, recortar em cópia da main viva e preparar o mapa curto e a matriz dos cinco casos antes do construtor. Reabrir a candidata para construção ou pouso, abrir o construtor antes do dossiê, antecipar HE/C9, aplicar o passivo antes do pouso ou mexer no motor fora dos três sítios ultrapassa o aval. A lei escrita que resolver uma divergência orienta a correção e o registro. Lacuna real ou ampliação volta ao chat. `x_aval.txt:1` · `x_aval.txt:2` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:63` · `CLAUDE.md:222` · `app/docs/PROMPTS.md:3938`

**Notas de regras herdadas.** Seguem o dossiê completo de mão única, o censo, a matriz com população fixa e testes classificados, os REDs com mutante, a prova transacional, a inteira verde, o opus final, o B3 quando aplicável e a reconferência com recibo válido quando exigível. A L-113 mantém a relavra ordinária por fato novo fora da GUARDA, com trilha e aviso ao DP quando houver mudança. A 09 segue guardada. Estado dos portões, guarda material da candidata e execução dos atos ficam [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:34` · `.claude/skills/cura-e-selos/SKILL.md:38` · `.claude/skills/cura-e-selos/SKILL.md:50` · `app/docs/PROMPTS.md:3937` · `CLAUDE.md:223` · `app/docs/LEIS.md:160` · `app/docs/LEIS.md:161` · `app/docs/CORTES.md:671` · `app/ponto/services/fechamento.py:39`

## 17/12 10:55 · sessao e0443954b4c0 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: vermelho | proximo: Code completar os dublês dos dois módulos antigos, rodar a suíte e encaminhar ao opus | onde: app/folha/tests/test_os6_botao_do_dia.py:87

A lavra grava `folga_do_mes` em `tarefas_retencao` da própria data. A gaveta mostra “Definir a folga do mês no cadastro”, oferece o Plano do mês civil pelo portão existente e orienta o encaminhamento ao administrador quando o perfil não pode editar. Na linha mista, a resposta do colaborador fica na data em que é devida. [app/folha/fora_da_folha.py:284] [app/folha/retrato_folha.py:1054] [app/colaboradores/views.py:991]

Usei `cadastro_do_dia` pela carga de janela existente. Ele compartilha a apuração do defeito com `cadastro_do_dia_carregado`, que carrega um dia por chamada. Pelo código, uma lavra com candidatas acrescenta 2 a 3 consultas em lote, mais 1 para o LIMBO quando há folga indefinida. A verificação de `FolgaDia` ainda custa 1 consulta por vínculo 6x1 sem folga semanal e por mês civil, com cache na janela. Contagem em banco [nao verificado]. [app/escala/services/cadastro_realidade.py:186] [app/escala/alimentacao.py:107] [app/ponto/supra_juiz.py:190] [app/ponto/supra_juiz.py:221] [app/escala/models.py:1380] [app/chamados/services/limbo_folgas.py:214]

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Veredito por data, Plano do mês civil e referência ao LIMBO vivo | `app/folha/fora_da_folha.py:190`, `app/folha/portas_retencao.py:289` | `test_admin_recebe_plano_do_mes_civil_da_data` em `app/folha/tests/test_bo_deise_destrava.py:185` | Montagem do retrato em `app/folha/retrato_folha.py:1253` |
| Encaminhamento para DP sem edição | `app/folha/retrato_folha.py:1054` | `test_dp_recebe_encaminhamento_sem_link_de_edicao` em `app/folha/tests/test_bo_deise_destrava.py:210` | Portão em `app/colaboradores/views.py:991` e partial em `app/templates/folha/_retrato_o_que_fazer.html:93` |
| Resposta devida na linha mista | `app/folha/portas_retencao.py:259`, `app/folha/retrato_folha.py:1117` | `test_linha_mista_mantem_resposta_na_data_devida_quando_admin_pode_validar` em `app/folha/tests/test_bo_deise_destrava.py:219` | Gaveta em `app/colaboradores/views.py:1079` |
| Período parcial, falta de vínculo e LIMBO encerrado | `app/folha/fora_da_folha.py:192`, `app/folha/fora_da_folha.py:204` | `test_outras_indefinidas_mantem_portas_e_limbo_encerrado_fica_fora` em `app/folha/tests/test_bo_deise_destrava.py:229` | Portas da indefinida em `app/folha/portas_retencao.py:14` |
| Foto anterior à chave e relavra | `app/folha/portas_retencao.py:249`, `app/folha/retrato_folha.py:1122` | `test_foto_antiga_abre_com_fio_gravado_e_relavra_acrescenta_orientacao` em `app/folha/tests/test_bo_deise_destrava.py:243` | Lavrador em `app/folha/management/commands/lavrar_retrato_folha.py:77` |
| Abertura sem consultar cadastro, juiz, espelho ou motor para a orientação | `app/folha/retrato_folha.py:1042` | `test_abrir_le_a_orientacao_gravada_sem_cadastro_juiz_espelho_ou_motor` em `app/folha/tests/test_bo_deise_destrava.py:253` | Sonda em `app/folha/management/commands/sondar_botoes_do_retrato.py:69` |

**RED-CERTO.** Os seis testes novos passaram com a cura e falharam na base por falta da orientação na data ou da frase de resposta na linha mista. O mutante que apaga a chave derrubou os seis. Os testes executam a view registrada na URL e o comando de lavra, com persistência, cargas e renderização em memória. [app/folha/tests/test_bo_deise_destrava.py:34] [app/folha/tests/test_bo_deise_destrava.py:164] [app/folha/tests/test_bo_deise_destrava.py:185] [nao verificado]

A rodada sem banco teve 135 casos, com 123 aprovados, 4 pulados e 8 erros. Os erros estão em dois módulos antigos cujos dublês não fornecem a carga de cadastro. Em uma segunda execução, os 28 casos desses módulos passaram com o cadastro sem defeito fornecido em memória. Os dois arquivos ficam fora do recorte autorizado. Suíte com banco, HTML renderizado pelo Django e perfil DP na sombra [nao verificado]. [app/folha/fora_da_folha.py:203] [app/folha/tests/test_os6_botao_do_dia.py:87] [app/folha/tests/test_os6_fio_unico_sem_banco.py:130] [app/folha/tests/test_os6_fio_unico_sem_banco.py:526] [nao verificado]

### Mutantes rejeitados

**1. Chave não gravada.** Os seis testes perderam a orientação gravada ou a frase devida na linha mista. [app/folha/tests/test_bo_deise_destrava.py:185] [nao verificado]

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -281,10 +281,6 @@
             _data, _f, _acao = (_publicacao[k] for k in ('data', 'fio', 'acao'))
             _datas.append(_data)
             if com_motivos_por_dia:
-                dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
-                    _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
-                        dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
             if _f == 'nao_sei':
```

**2. Frase pelo fio mensal.** O teste da linha mista encontrou a frase de resposta na data da folga. [app/folha/tests/test_bo_deise_destrava.py:219] [nao verificado]

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1058,8 +1058,8 @@
                 planos.append(plano)
             else:
                 dias[data] = estado_da_data(data, 'sem_portao', rotulo=f'{DEFINIR_FOLGA_DO_MES}. {ENCAMINHAR_FOLGA}')
-        if folgas:
-            for data in sorted(datas_de_resposta_gravadas(linha, folgas)):
+        if folgas and fio == 'colab':
+            for data in sorted(folgas.keys() | datas_de_resposta_gravadas(linha, folgas)):
                 dias[data] = estado_da_data(data, 'sem_acao_exigivel', rotulo=DESTRAVA['colab'])
         if somente_estados:
             return [], dias
```

**3. Toda indefinida vira cadastro de folga.** O teste das demais causas encontrou Plano de Folgas no dia de ausência parcial. [app/folha/tests/test_bo_deise_destrava.py:235] [nao verificado]

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -189,8 +189,7 @@
 
 def _folgas_do_mes(colabs, por_colab):
     """Lê o mesmo cadastro de `cadastro_do_dia_carregado` com carga de janela."""
-    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida'
-                       and 'PARCIAL_SEM_PERIODO' not in (d.get('protestos') or ())]
+    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida']
                   for cid, (_, dias) in por_colab.items()}
     candidatas = {cid: dias for cid, dias in candidatas.items() if dias}
     if not candidatas:
@@ -201,8 +200,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = candidatas
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

**4. Link sem portão.** O teste de DP recebeu o link de edição. [app/folha/tests/test_bo_deise_destrava.py:214] [nao verificado]

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1053,7 +1053,7 @@
             dias[data] = estado_da_data(data, 'sem_acao_exigivel')
         planos = []
         for data, plano in folgas.items():
-            if pode_abrir(plano['tela']):
+            if plano:
                 dias[data] = estado_da_data(data, 'com_botao', rotulo=DEFINIR_FOLGA_DO_MES)
                 planos.append(plano)
             else:
```

**5. Gaveta recalcula o veredito.** O teste de abertura interceptou a consulta de cadastro após a lavra. [app/folha/tests/test_bo_deise_destrava.py:253] [nao verificado]

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -248,11 +248,18 @@
 
 def folgas_do_mes_gravadas(linha):
     """Orientações de folga que chegaram do cadastro na lavra."""
+    from datetime import date
+    from ponto.management.commands.e6_oraculo import dono_da_divergencia
+    from ponto.supra_juiz import cadastro_do_dia_carregado
+
     folgas = {}
     for registro in linha.get('tarefas_retencao') or ():
-        folga = registro.get('folga_do_mes') or {}
-        if registro.get('data') and folga.get('dono_divergencia') == 'CADASTRO':
-            folgas[registro['data']] = folga['plano_folgas']
+        folga = registro.get('folga_do_mes')
+        if registro.get('data') and folga:
+            dia = date.fromisoformat(registro['data'])
+            insumo = cadastro_do_dia_carregado(linha['colab'], dia)
+            if dono_da_divergencia((), False, folga_nao_definida=insumo['folga_nao_definida']) == 'CADASTRO':
+                folgas[registro['data']] = folga['plano_folgas']
     return folgas
 
 
```

_3728 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
