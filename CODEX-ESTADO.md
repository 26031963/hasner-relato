# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 16:49** · publicado em **11/12/2026 16:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 16:49 · sessao 48926961b178 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte PostgreSQL e reaplicar mx1..mx16 | onde: app/escala/models.py:798

**Causa (a).** O `save()` recebe `using`, mas a checagem de unicidade do `full_clean()` consulta pelo manager padrão. Ao criar o tipo em `calendario`, ela encontra o PK e o código já cadastrados em `default`. O CI configura bancos de teste distintos, e o anexo confirma o descarte separado dos dois. `app/escala/models.py:798` · `app/config/settings/ci.py:14` · `x_erro_c59.txt:814` · `x_erro_c59.txt:826` · `x_erro_c59.txt:832`

**Fixture: 1 linha saiu, 2 entraram.** Cada alias agora tem PK e código próprios para `TipoEscala` e segue pelo `create()` real. A comparação da AST confirmou que todas as asserções e a classe irmã foram preservadas. O mutante de reversão restaura `pk=7601` e `codigo='C56-6X1'` nos dois aliases. `app/ponto/tests/test_folha_online_defasagem.py:69` · `app/r.md:11` · `app/r.md:17`

A compilação em memória, `git diff --check` e **74 testes sem banco** passaram. O sandbox estava sem `django.db` e sem `ruff` no PATH. Recorte PostgreSQL e `mx1..mx16` [nao verificado]. [Relatório e mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:14) [nao verificado]

## 11/12 16:47 · sessao 4f534891a79e · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: medir duplicatas por clique e dias-colab atingidos | onde: app/ponto/registro_batida.py:171

OBRA 10 · SAIDA-SIMPLES 31 · MEDIR 14 · total 55. Conteúdo de `r.md`, em só leitura. Hash Git da cópia [nao verificado]. As referências usam a numeração da cópia, como exemplifica o registro de BATIDA-ID-DO-CLIQUE em `app/docs/BACKLOG.md:2672`.

```tsv
id	ja_faz	afeta	origem	veredito	prova
RAIA-INTERVALO-1811-1650	PARCIAL — há crivo no plantio. O lote ainda veta por proximidade e a leitura da lâmpada segue em aberto.	COLAB — comp. 11: 52 colabs na preliminar; 14 plantios em 13 colabs no recorte de vizinhança. Exportado errado: nao consta.	NAO: precisa casar a irmã pela pergunta de origem e ler a lâmpada da ata.	OBRA	app/chamados/services/validacao.py:1332; app/docs/BACKLOG.md:2583; app/docs/BACKLOG.md:2865; app/docs/BACKLOG.md:2866; app/docs/BACKLOG.md:2871
BATIDA-ID-DO-CLIQUE	PARCIAL — deduplica por instante e janela de tempo. Falta ID estável por clique.	COLAB [medir] — contar colabs/dias com reenvio do mesmo clique que escapou da deduplicação. Exportado errado: nao consta.	NAO: precisa reconhecer o mesmo clique no cliente e na gravação, inclusive em reenvios.	MEDIR	app/ponto/registro_batida.py:171; app/ponto/registro_batida.py:195; app/docs/BACKLOG.md:2672
ADMIN-FECHA-SEM-MOTIVO	PARCIAL — disputa exige motivo; fechar chamado ainda aceita resolução vazia.	COLAB — 18 dias, 2 colabs na sonda. Exportado errado: nao consta.	validacao na porta humana ChamadoColaborador.fechar, antes da transição, com a trilha já existente.	SAIDA-SIMPLES	app/chamados/models.py:479; app/chamados/models.py:2343; app/docs/BACKLOG.md:2684
CICLO-C-CEL-TEMPLATE	NAO — o caminho do template pede Chamado na regeneração; o fechamento começa pelo Chamado.	COLAB [medir] — contar colabs/dias das transações com espera cruzada nas duas portas. Exportado errado: nao consta.	NAO: precisa alinhar a ordem das travas entre regeneração e fechamento.	MEDIR	app/docs/BACKLOG.md:2790; app/chamados/models.py:304; app/ponto/portas/celula.py:369; app/ponto/management/commands/gerar_celulas.py:264
EFEITO-SEM-FALLBACK-CATALOGO	NAO — exceção na leitura do banco devolve None e o leitor usa o catálogo congelado.	COLAB/DINHEIRO [medir] — cruzar falhas com efeitos divergentes por colab/dia e rubrica. Exportado errado: nao consta.	NAO: precisa distinguir falha de leitura de catálogo vazio no leitor vigente.	MEDIR	app/ponto/catalogo/ausencias.py:240; app/ponto/catalogo/ausencias.py:253; app/ponto/catalogo/ausencias.py:278; app/docs/BACKLOG.md:2792
TRANCA-VIVAS-08-FILA	PARCIAL — o comando publica o residual; a resposta do colab também carimba resgate e o placar segue sem o residual.	COLAB [medir] — 0 vivas resgatadas na sonda; contar colabs/dias por origem do resgate e no residual. Exportado errado: nao consta.	NAO: precisa alinhar o carimbo e seus leitores à origem efetiva do resgate.	MEDIR	app/chamados/services/materializacao.py:1420; app/chamados/management/commands/chamados_em_competencia_trancada.py:22; app/docs/BACKLOG.md:2808
SETNULL-ORFA-DNA	NAO — a FK usa SET_NULL e a limpeza exige a geradora ainda ligada ao vínculo.	COLAB — 0 células com geradora nula em 144.202; 1 divergência em dia passado, lateral. Exportado errado: nao consta.	lista DP de células futuras órfãs na revisão de vínculos. A sonda publicada não encontrou casos para corrigir.	SAIDA-SIMPLES	app/escala/models.py:1704; app/ponto/portas/celula.py:716; app/docs/BACKLOG.md:2812
EMPRESAS-EM-OPERACAO-LE-CADASTRO	PARCIAL — há cron que segue em_rollout; a expansão por empresa ainda usa a tupla fixa.	INSTRUMENTO — expansão do crontab; divergência atual cadastro × tupla [nao verificado]. Exportado errado: nao consta.	validacao na origem: tirar a lista duplicada da expansão e usar diretamente Empresa.em_rollout, campo já cadastrado.	SAIDA-SIMPLES	app/config/crons.py:1842; app/config/crons.py:1936; app/colaboradores/models.py:45; app/docs/BACKLOG.md:2502
ORACULO-E6-43-DEFEITOS	PARCIAL — o E6 mede, mas a rota ainda chama o núcleo por marcas, com corte por vão e pareamento posicional.	INSTRUMENTO — 43 dias de falso alerta: 17 madrugada, 11 pareamento, 3 vão, 12 pausa. Exportado errado: nao consta.	NAO: precisa corrigir as quatro classes no oráculo e preservar sua independência em relação ao espelho.	OBRA	app/ponto/management/commands/e6_oraculo.py:153; app/ponto/calculador/nucleo.py:219; app/docs/GRADE-MESTRA.md:303; app/docs/RELATO.md:24
DESLIGADOS-RETIDOS-UNIVERSO	PARCIAL — conta desligados em furo_espelho e testa um caso; a prova de igualdade do universo ainda é a entrega pedida.	INSTRUMENTO [medir] — comparar os IDs do contador com os desligados retidos pelo export por competência. Exportado errado: nao consta.	NAO: a entrega remanescente é provar igualdade dos conjuntos pelo leitor existente.	MEDIR	app/folha/fora_da_folha.py:160; app/folha/tests/test_lei_desligado_nao_trava.py:172; app/docs/RELATO.md:2081
RAIA-PREPARACAO	SIM — matriz do LASTRO, briefs, triagem e censo dos contratos entregues como leitura.	INSTRUMENTO — 17 interrupções triadas e 66 entradas conferidas. Exportado errado: nao consta.	fecha: ja faz os levantamentos e a triagem registrados no RELATO.	SAIDA-SIMPLES	app/docs/RELATO-ARQUIVO.md:46258; app/docs/RELATO-ARQUIVO.md:46267; app/docs/RELATO-ARQUIVO.md:46269; app/docs/RELATO-ARQUIVO.md:46274
BO-[nome]-1311-ROTEIRO	PARCIAL — roteiro dos 10 casos; faltam declarações ou projeção do retentor.	COLAB — 10 casos, 8 dias-colab retidos medidos; 40 perguntas sem classe. Exportado errado: nao consta.	lista DP: completar o roteiro existente com a declaração e a causa de retenção de cada caso.	SAIDA-SIMPLES	app/docs/BACKLOG.md:803; app/docs/RELATO-ARQUIVO.md:46283; app/docs/RELATO-ARQUIVO.md:46287
TRAVA-MENOS-FILA	PARCIAL — suite inteira exige motivo, e a trava informa o ocupante. Consolidação por obra em 24 h [nao verificado].	INSTRUMENTO — 5 inteiras fora da regra antes da guarda; [medir] espera atual por obra em 24 h. Exportado errado: nao consta.	NAO: a série por obra exige consolidar as esperas da própria trava.	MEDIR	bin/suite.sh:290; bin/suite.sh:340; bin/trava_teste.sh:37; app/docs/BACKLOG.md:965
PADRAO-DE-CIMA	NAO — a trava da segunda reprovação por desenho ficou na cópia; o harness foi reprovado.	INSTRUMENTO — 9 voltas registradas; [medir] repetições por entidade em 24 h evitáveis com a regra. Exportado errado: nao consta.	NAO: o bloqueio automático precisa identificar recorrência pela mesma entidade e provar por que o teste falha.	MEDIR	app/docs/BACKLOG.md:970; app/docs/GRADE-MESTRA.md:1823; app/docs/RELATO-ARQUIVO.md:48167
HX-AUTOR-MUDO-REGEX	PARCIAL — o teste acha atribuições pelo texto e aceita qualquer atribuição ao autor na janela, inclusive None.	INSTRUMENTO — ponto cego verificável no teste; zero efeito de cálculo atribuído. Exportado errado: nao consta.	NAO: precisa verificar o valor atribuído no selo existente, por AST.	OBRA	app/chamados/tests/test_contract_autor_muda.py:25; app/chamados/tests/test_contract_autor_muda.py:53; app/docs/BACKLOG.md:1131
CODEX-CONTEXTO-DA-CASA	NAO — geração com hashes e brief neutro estão documentados numa cópia interrompida.	INSTRUMENTO [medir] — conferir briefs atuais que divergem das fontes ou revelam o achado no texto. Exportado errado: nao consta.	NAO: geração verificável exige conferir fontes e neutralidade na montagem do brief.	MEDIR	app/docs/BACKLOG.md:1190; app/docs/GRADE-MESTRA.md:1812
O98	PARCIAL — o glossário liga termos e sítios. A entrega integral dos termos e do card gerado [nao verificado].	INSTRUMENTO — documentação do domínio. Exportado errado: nao consta.	aviso/edição no GLOSSARIO e no PRIMER: usar os links do glossário e completar os verbetes no documento.	SAIDA-SIMPLES	app/docs/GLOSSARIO.md:9; CLAUDE.md:61; app/docs/BACKLOG.md:1328
O18	SIM — o status mostra as quatro classes e o fabricante varre caídas e verdes em espera.	INSTRUMENTO — 0 sem classe; 8 resíduos removidos e 4 pendentes por permissão, classificados. Exportado errado: nao consta.	fecha: ja faz em bin/esteira_status.sh:121 e bin/fabricante.sh:136.	SAIDA-SIMPLES	bin/esteira_status.sh:121; bin/fabricante.sh:131; app/docs/BACKLOG.md:1466
O31	PARCIAL — o vigia aplica teto, relança e alarma; a meta da esteira e o agrupamento por pergunta [nao verificado].	INSTRUMENTO [medir] — contar pousos por noite e minutos com item livre sem fabricação, junto do teto ativo. Exportado errado: nao consta.	NAO: cumprir o contrato inteiro depende da seleção e dos alarmes do fabricante.	MEDIR	app/core/esteira_vigia.py:377; app/core/esteira_vigia.py:496; app/core/esteira_vigia.py:539; app/docs/BACKLOG.md:1481
O57	PARCIAL — os fluxos usam commit por caminhos; a guarda de caminhos é opcional e a de deleções já existe.	INSTRUMENTO — duas deleções alheias registradas. Exportado errado: nao consta.	validacao no commit: usar a lista explícita de caminhos e a guarda de caminhos que a casa já oferece.	SAIDA-SIMPLES	bin/codex_pergunta.sh:633; bin/commit_so_o_declarado.sh:31; bin/commit_so_o_declarado.sh:42; app/docs/BACKLOG.md:1511
O133	PARCIAL — há handoff e guarda de CLEAR; o vigia que enviaria as teclas foi congelado.	INSTRUMENTO — 9 avisos de CLEAR sem operador em 24 h. Exportado errado: nao consta.	aviso: retirar o lembrete de CLEAR conforme o corte e usar o handoff existente no fecho manual.	SAIDA-SIMPLES	bin/handoff_sessao.sh:29; bin/hook_stop_fila1.py:1506; app/docs/BACKLOG.md:2157; app/docs/BACKLOG.md:2421
O176	NAO — presença do rótulo no título ainda basta para dar a fatia como subida.	INSTRUMENTO — 0 liberações indevidas em 47 rótulos na sonda; [medir] liberar por título sem conteúdo correspondente hoje. Exportado errado: nao consta.	NAO: precisa comparar a identidade/conteúdo da fatia antes de liberar o alvo.	MEDIR	app/core/esteira_vigia.py:306; app/core/esteira_vigia.py:317; app/docs/BACKLOG.md:1615
O192	PARCIAL — os tmpfs cobrem /app. A mesma proteção para a outra raiz continua faltando nesse caminho.	INSTRUMENTO — 19 entradas de root numa cópia, com falha de limpeza; 20 de 31 cópias com entrada de root. Exportado errado: nao consta.	NAO: precisa aplicar isolamento de cache e bytecode às duas raízes na porta de montagem.	OBRA	bin/arvore_do_push.sh:80; app/docs/BACKLOG.md:1631
O279	PARCIAL — o keepalive protege o spinner, mas decide pelo texto do painel e envia mesmo sem sinal explícito de queda.	INSTRUMENTO — 37 ticks como parada legítima em 6 h de esteira parada. Exportado errado: nao consta.	NAO: a retomada automática precisa confirmar queda e consultar a parada legítima no RELATO.	OBRA	bin/keepalive.sh:5; bin/alarme_sessao_ociosa.py:120; app/docs/BACKLOG.md:1749
O296	NAO — a baixa dos comentários na cópia atual [nao verificado]; o BACKLOG registra os sítios e a restrição no motor.	INSTRUMENTO — 10 comentários medidos no marco, 1 na zona inviolável. Exportado errado: nao consta.	lista de revisão: anonimizar os comentários por edição pontual, com o aval registrado para o sítio do motor.	SAIDA-SIMPLES	app/docs/BACKLOG.md:1767
PROTEGE-VAZIA-EM-55-LEIS	PARCIAL — o selo confere sítios preenchidos e pula cada célula PROTEGE vazia.	INSTRUMENTO — 55 leis medidas com sítio no dono e PROTEGE vazio. Exportado errado: nao consta.	validacao na origem: preencher PROTEGE nos casos autorizados em LEIS.md e reutilizar o selo.	SAIDA-SIMPLES	bin/tests/test_lei_protege_sitio.sh:58; bin/tests/test_lei_protege_sitio.sh:78; app/docs/BACKLOG.md:1818
RESIDUO-PREMIG-NO-BIND-MOUNT	PARCIAL — o censo distingue ignorados; a destinação do acervo [nao verificado].	INSTRUMENTO — 64 arquivos medidos, 28 fora de staticfiles/logs/media. Exportado errado: nao consta.	lista dos resíduos para decisão de descarte no bind mount, com a autorização registrada.	SAIDA-SIMPLES	app/docs/BACKLOG.md:1824
ESMERIL-V2	PARCIAL — há vulture, Hypothesis e teste stateful de perguntas; a cobertura do pacote completo [nao verificado].	INSTRUMENTO [medir] — contar invariantes e mutantes do ciclo que passam sem o pacote proposto. Exportado errado: nao consta.	NAO: ampliar a cobertura depende de casos executáveis dos juízes e do ciclo de chamados.	MEDIR	bin/esmeril_da_copia.sh:24; app/chamados/tests/test_pvmuda_carimbo_em_voo.py:181; app/docs/BACKLOG.md:1920
ESMERIL-SEMANTICA	SIM — o inventário já foi publicado; os censos existentes organizam famílias e o BACKLOG aponta as correções.	INSTRUMENTO — 5 classes e cerca de 33 campos. Exportado errado: nao consta.	fecha: ja faz o inventário publicado em app/docs/BACKLOG.md:2266.	SAIDA-SIMPLES	bin/esmeril_familias.py:35; app/docs/BACKLOG.md:2266
HOOK-B3-PAREI-LEGITIMO	PARCIAL — Stop lê as travas por obra, mas PAREI b3 sem ! não entra no juízo de parada.	INSTRUMENTO — 9 bloqueios no episódio de 18/11; o BACKLOG registra uma ocorrência anterior. Exportado errado: nao consta.	NAO: o Stop precisa reconhecer a espera B3 legítima nas travas que já lê.	OBRA	bin/hook_stop_fila1.py:1765; bin/hook_stop_fila1.py:1798; app/docs/BACKLOG.md:2624
RAIA-2-BO-VISIVEL	SIM — sequência, dependência de O169 e condição da regressão do lote já estão escritas.	INSTRUMENTO — ordem de 3 itens na raia. Exportado errado: nao consta.	fecha: ja faz em app/docs/BACKLOG.md:2646.	SAIDA-SIMPLES	app/docs/BACKLOG.md:2646; app/docs/BACKLOG.md:2688
BO-ROTULO-FILA-DA-FORMA	PARCIAL — rótulos compartilham fonte; o seletor GLPI oferece uma mudança que o POST ignora.	INSTRUMENTO — 4 opções inoperantes no detalhe GLPI, na leitura registrada. Exportado errado: nao consta.	validacao na origem: remover o seletor inerte do GLPI e conferir os controles restantes pela matriz existente.	SAIDA-SIMPLES	app/chamados/templatetags/chamados_tags.py:87; app/chamados/views.py:289; app/docs/BACKLOG.md:2679; app/docs/BACKLOG.md:2794
SEGREDO-ARGV-RESIDUO	PARCIAL — a suíte usa env-file; o arranque do banco de teste e o reteste do vigia ainda passam senha em argv.	INSTRUMENTO — exposição de argumento nos caminhos registrados. Exportado errado: nao consta.	validacao na origem: usar o env-file protegido já adotado pela suíte e remover os argumentos com senha.	SAIDA-SIMPLES	bin/suite.sh:834; bin/db_teste.sh:55; app/core/esteira_vigia.py:751; app/docs/LEIS.md:103; app/docs/BACKLOG.md:2734
SOMBRA-CARIMBO-MENTE	PARCIAL — recriar valida a captura; --lavra ainda abre uma escrita avulsa sem invalidar o carimbo nesse ramo.	INSTRUMENTO — caminho de escrita avulsa fica fora da atualização da prova. Exportado errado: nao consta.	NAO: precisa vincular validade do carimbo a todas as mutações da sombra.	OBRA	bin/sombra.sh:136; bin/sombra.sh:537; bin/sombra.sh:594; app/docs/BACKLOG.md:2735
CODEX-2-RAIAS-PORTAO-CPU	SIM — vagas adicionais têm lease, janela e porta de saúde; o limiar de load antigo foi substituído pelo corte posterior.	INSTRUMENTO — admissão de construtores adicionais. Exportado errado: nao consta.	fecha: ja faz em bin/codex_admissao.py:224 e bin/codex_pergunta.sh:711.	SAIDA-SIMPLES	bin/codex_admissao.py:224; bin/codex_pergunta.sh:69; bin/codex_pergunta.sh:711; app/docs/BACKLOG.md:2738
CRONS-MARCA-RELOGIO	SIM — no_prazo lê o relógio em Brasília no ato da chamada, ou recebe hoje.	INSTRUMENTO — vigência da exceção temporária do cron. Exportado errado: nao consta.	fecha: ja faz em app/core/tests/marca_cron15.py:58, chamado por crons.py.	SAIDA-SIMPLES	app/core/tests/marca_cron15.py:58; app/core/management/commands/crons.py:97; app/docs/BACKLOG.md:2766
CORTES-JSON-DEFASADO	PARCIAL — 341 IDs em cada fonte, 0 exclusivos no MD nesta cópia; --conferir ainda não compara as fontes.	INSTRUMENTO — 68 cortes só no MD na medida histórica; 0 IDs exclusivos na leitura atual. Exportado errado: nao consta.	validacao na origem: usar só CORTES.json para editar e recusar perda de linha antes da escrita já existente.	SAIDA-SIMPLES	app/docs/CORTES.json:1; app/docs/CORTES.md:3; bin/gerar_cortes.py:114; bin/gerar_cortes.py:143; app/docs/BACKLOG.md:2788
NAO-LAVRADA-PASSADO	NAO — a célula guarda a ata; falta publicar no ESTADO o contador de dias passados com ata nula.	INSTRUMENTO — 75 células de dias passados sem ata na sonda. Colabs distintos [nao verificado]. Exportado errado: nao consta.	NAO: a falta nasce na lavratura; o vigia precisa tornar o residual visível.	OBRA	app/escala/services/leitor_celula.py:4; bin/gerar_estado.py:232; app/docs/BACKLOG.md:2809
SOMBRA-COM-TETO	NAO — a porta de execução limita CPU, mas não passa limite de memória ao contêiner.	INSTRUMENTO — pico de 8,6 GB RSS com 3 GB livres na VM. Exportado errado: nao consta.	NAO: precisa impor o teto no docker run da porta comum.	OBRA	bin/sombra.sh:182; app/docs/BACKLOG.md:2811
SOMBRA-LEITURA-V3	PARCIAL — há serialização; --rodar ainda usa exclusão, e /sombra é montado com escrita.	INSTRUMENTO — E3 e TIPO rodaram em série; as duas propostas de concorrência foram reprovadas. Exportado errado: nao consta.	NAO: precisa separar leituras concorrentes de escritas e ligar a prova ao conteúdo lido.	OBRA	bin/sombra_trava.sh:21; bin/sombra.sh:190; bin/sombra.sh:619; app/docs/BACKLOG.md:2814
ROTA-DA-PISTA-NO-SUITE	PARCIAL — recortes e pré-opus com --dir vão à pista; a regra posterior também certifica pousos na pista.	INSTRUMENTO — roteamento de suites e espera na trava. Exportado errado: nao consta.	aviso de operação no contrato da suíte: usar --dir para a lateral e seguir a rota de pouso já aprovada.	SAIDA-SIMPLES	bin/suite.sh:397; bin/suite.sh:821; app/docs/BACKLOG.md:2320; app/docs/BACKLOG.md:2629
PISTA-CERTIFICA-POUSO	PARCIAL — compara camadas e prova da execução, limita a estimativa de fila. Paridade no início do job e cancelamento [nao verificado].	INSTRUMENTO [medir] — conferir no lançador jobs com digest/árvore divergentes no início ou vencidos sem cancelar. Exportado errado: nao consta.	NAO: o lançador precisa garantir a paridade antes de executar e cumprir o limite da fila.	MEDIR	bin/pista_certifica.sh:48; bin/suite.sh:546; app/docs/RELATO.md:4759; app/docs/BACKLOG.md:2630
TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO	PARCIAL — já recusa marco oposto em intervalo e avisa admin sem marco; falta aviso para toda troca efetiva de tipo.	COLAB [medir] — contar colabs/dias com tipo trocado no plantio sem mensagem. Exportado errado: nao consta.	aviso no retorno da validação/plantio: exibir o tipo perguntado e o tipo que será gravado.	SAIDA-SIMPLES	app/chamados/services/materializacao.py:759; app/chamados/services/materializacao.py:770; app/docs/BACKLOG.md:805
API-RETIDOS-ROTULO	NAO — a API soma todo status fora em retidos, inclusive rescisão de módulo próprio.	COLAB [medir] — contar rescisões e outras exclusões exibidas sob retidos. Exportado errado: nao consta.	aviso/rotulo na resposta da API: distinguir retenção de exclusão pela classificação já disponível.	SAIDA-SIMPLES	app/api/views_mensageria.py:301; app/docs/BACKLOG.md:807
RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER	PARCIAL — o juiz acha a sobreposição e a porta recusa; faltam detalhes e próximos passos uniformes na tela.	COLAB — 1 colab no caso documentado; [medir] alcance total. Exportado errado: nao consta.	aviso nos retornos de criar, editar e aprovar ausência: mostrar conflito, período, status e ação disponível.	SAIDA-SIMPLES	app/ponto/services/ausencia.py:451; app/ponto/services/ausencia.py:468; app/ponto/views.py:3043; app/docs/BACKLOG.md:823
O122	SIM — barra Atalhos e wizard estão ligados no Plano de Escalas, escopo da etapa 1.	COLAB [medir] — usuários da tela e vínculos consultados. Exportado errado: nao consta.	fecha: ja faz em app/templates/escala/tipos_lista.html:21 e app/escala/views.py:107.	SAIDA-SIMPLES	app/templates/escala/tipos_lista.html:21; app/escala/views.py:107; app/docs/BACKLOG.md:1398; app/docs/BACKLOG.md:1904
O30	SIM — a guia mostra o histórico e o relatório de lote oferece PDF, CSV e ZIP.	COLAB [medir] — pessoas e dias com ausências nos lotes. Exportado errado: nao consta.	fecha: ja faz em app/templates/ponto/partials/painel_ausencia.html:188 e app/relatorios/views.py:386.	SAIDA-SIMPLES	app/templates/ponto/partials/painel_ausencia.html:188; app/templates/relatorios/atestados_lote.html:47; app/relatorios/views.py:386
PDF-UNIAO-HHMM-ENTRE-DATAS	SIM — o aviso de turno a

[truncado em 20000 de 25381 caracteres]

## 11/12 16:47 · sessao 5074a7986d7c · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: medir os residuos em sondas de leitura | onde: app/docs/BACKLOG.md:2360

OBRA 10 | SAIDA-SIMPLES 28 | MEDIR 18 | total 56. Hash da cópia [nao verificado].

```tsv
id	ja_faz	afeta	origem	veredito	prova
O261-E-F5C-PERGUNTA-SEM-ACAO-POSSIVEL	SIM: o Fio retira a ação de pergunta já materializada	COLAB [medir] colabs/dias do Fio, exportado errado: nao consta	A guarda do Fio já resolve no clique	SAIDA-SIMPLES: fecha: ja faz app/chamados/services/raiox.py:177	app/chamados/services/fio.py:539, app/docs/BACKLOG.md:1030
JUIZ-DE-DONO-DO-DIA	PARCIAL: Cadastro x Realidade classifica casos, falta classificar o dia de cada pergunta	COLAB: 394 dias/787 perguntas, distintos [medir], exportado errado: nao consta	NAO: precisa julgar cadastro, batida e estrutura no dia antes de encaminhar	MEDIR: contar colabs distintos nos dias de perguntas sem dono	app/escala/services/cadastro_realidade.py:1180, app/docs/BACKLOG.md:1231, app/docs/CORTES.md:623
VINCULO-LINHA-DO-TEMPO	PARCIAL: a porta recorta vigências, a restrição do modelo só valida a ordem das datas	COLAB: 2 históricos, passivo registrado 0, exportado errado: nao consta	Validar também a reativação na porta de vínculo e listar sobreposições ao DP	SAIDA-SIMPLES: validacao app/colaboradores/services/vinculo.py:53	app/colaboradores/services/vinculo.py:255, app/escala/models.py:1048, app/docs/BACKLOG.md:1278,2216
PLACAR-ESTRUTURAL	SIM: o placar exibe a coerência medida, inclusive os três resultados parciais	INSTRUMENTO: placar. Ele registra ~11,9 h a mais no TXT da 09, sem efeito financeiro do próprio placar	O placar já avisa onde cada resultado diverge	SAIDA-SIMPLES: fecha: ja faz app/core/placar_estrutural.py:701	bin/gerar_estado.py:84, app/docs/BACKLOG.md:342,1324, app/core/placar_estrutural.py:310
O54	PARCIAL: há comparação entre leitores, E6 ainda encontra divergências	COLAB: 4 dias atribuídos no mapa de 06/12 e mais 2 na triagem, frota [medir], erro exportado desses casos: nao consta	NAO: precisa alinhar previsão, turno, fechamento e leitores	MEDIR: contar colabs e dias ainda atribuíveis ao O54, com delta no TXT	app/core/espelho_verdade.py:122,180, app/docs/BACKLOG.md:1508,2360, app/docs/RELATO.md:696
O95	NAO: proximidade do marco pode absorver a saída como pausa sem retorno	COLAB: 1 colab/7 dias, −38,02 h no caso medido, exportado errado: nao consta	Lista DP em Cadastro x Realidade com a escala e as batidas dos 7 dias	SAIDA-SIMPLES: lista DP	app/ponto/turnos.py:1363, app/escala/views.py:515, app/docs/BACKLOG.md:1555
O142	SIM: julga o histórico antes de recortar a janela pedida	COLAB: 33 dias históricos, 22 na 09 exportada, distintos [medir], dinheiro errado exportado: nao consta	A leitura do histórico já resolve a diferença de janela	SAIDA-SIMPLES: fecha: ja faz app/ponto/turnos.py:3233	app/ponto/turnos.py:1933,3237, app/docs/BACKLOG.md:1582
O327	PARCIAL: E6 informa dias comparados, falta publicar cobertura por colab e motivo de recusa	INSTRUMENTO: comp. 10 em sombra, 501/608 avaliados, 107 recusados, exportado errado: nao consta	NAO: o ensaio precisa demonstrar quem conseguiu avaliar e por que se absteve	OBRA	app/ponto/management/commands/e6_oraculo.py:406, app/ponto/services/dia_pago.py:353, app/docs/BACKLOG.md:1847
R1-ESTRUTURA-91	PARCIAL: E6 separa os donos e parte das famílias foi curada, restam divergências do motor e do oráculo	COLAB: 91 dias/38 colabs/444,9 h no censo, 26 dias/16 colabs na sombra da 10 em 24/11, exportado errado: nao consta	NAO: precisa corrigir as divergências de estrutura no cálculo ou no oráculo	OBRA	app/ponto/management/commands/e6_oraculo.py:378, app/docs/BACKLOG.md:1955,2360, app/docs/RELATO.md:4727
MOTOR-LE-O-TURNO	PARCIAL: DiaPago já lê mapa de dias, o motor ainda pode atribuir o dia pelo par anterior	COLAB: 16 dias/12 colabs distintos nas duas medições, exportado errado: nao consta	NAO: cálculo e lavra precisam ler o mesmo par e dia oficiais	OBRA	app/ponto/services/dia_pago.py:128, app/ponto/motor_calculo_v2.py:2691, app/docs/BACKLOG.md:2510, app/docs/RELATO.md:696
FIO-E0-V4-E1-ENTRADAS	SIM: a emissão liga motivo, dia do turno e chamado-destino	COLAB: 0 de 38.326 destinos de outro colab, total de colabs/dias [medir], exportado errado: nao consta	A porta de emissão já liga a pergunta ao fato no nascimento	SAIDA-SIMPLES: fecha: ja faz app/chamados/services/disputa_emissao.py:454	app/chamados/services/disputa_emissao.py:421, app/docs/BACKLOG.md:2528
PRE-MAPA-E4D	PARCIAL: há censo genérico em bin, script específico e matriz na cópia [nao verificado]	INSTRUMENTO: 25 campos, 1.697 leitores, 48 perguntas e 25 portas documentados, exportado errado: nao consta	NAO: a entrega de leitura pede mapa por porta e script reexecutável	MEDIR: conferir se o script específico reproduz o mapa e a matriz	bin/leitores_de_chave.py:748, app/docs/BACKLOG.md:2556, app/docs/RELATO-ARQUIVO.md:48491,48519
ESPURIAS-PRE-MAPA	SIM: medidor no app e leitura registrada, com a segunda sonda registrada para depois	INSTRUMENTO: 94 sítios do medidor, 11 DST-L1, 4 de fixture, exportado errado: nao consta	O registro da leitura atende ao passo autorizado	SAIDA-SIMPLES: fecha: ja faz app/core/medida_turno_do_par.py:447	app/docs/BACKLOG.md:2557, app/docs/RELATO-ARQUIVO.md:48498,48503
RAIZ-DA-DISPUTA	PARCIAL: o fechamento repercute em alguns atos, a regeneração ainda deixa perguntas sem fundamento	COLAB: F4 mediu 77 dias/48 colabs, recontou 52 pares, 66 perguntas pós-regeneração, exportado errado: nao consta	NAO: perguntas e disputa precisam reagir ao mesmo fato na regeneração	OBRA	app/chamados/services/disputa_emissao.py:2037, app/docs/BACKLOG.md:2576,2577,2857
JV1-MERGE-FILA	PARCIAL: o espelho usa janela de feriado, faltam células nas pontas da apuração	DINHEIRO [medir] dias, colabs e rubricas, exportado errado: nao consta	NAO: precisa alimentar as células da borda na apuração	MEDIR: contar dias e colabs afetados nas bordas e somar o delta por rubrica	app/ponto/services/espelho.py:1065, app/ponto/services/fechamento.py:854, app/docs/BACKLOG.md:2774
O168	SIM: o cartório consulta a guarda antes de retratar a cobrança	COLAB [medir] dias e colabs com resposta pendente, exportado errado: nao consta	A guarda do cartório já protege a resposta sem veredito	SAIDA-SIMPLES: fecha: ja faz app/ponto/services/cartorio.py:1341	app/ponto/supra_juiz.py:754, app/docs/BACKLOG.md:1606
O169	SIM: fecha por lastro, conserva a cobrança quando falta medição	COLAB: 11 chamados encerrados com assinatura ainda no dia, 3 colabs no corte de 14 dias, exportado errado: nao consta	O fechamento já depende do fato do dia	SAIDA-SIMPLES: fecha: ja faz app/ponto/services/cluster_espurio.py:78	app/ponto/services/cluster_espurio.py:55,189, app/docs/BACKLOG.md:1608,2721
FIO-E0-V4-E3-LEITORES	PARCIAL: API e vigia leem a tarefa, lista e contador ainda divergem no silêncio vencido	COLAB: 232 pares dia-colab na E3, distintos no resíduo [medir], exportado errado: nao consta	NAO: lista e contadores precisam consultar a mesma tarefa	MEDIR: comparar as projeções e contar colabs/dias divergentes	app/api/views.py:2481, app/chamados/services/painel.py:328, app/docs/BACKLOG.md:2542,2553
E3-CADASTRO-ADMIN	PARCIAL: Cadastro x Realidade lista casos e há sinal de parcial sem período	COLAB: classes P=8 e X3=16 registradas, distintos [medir], exportado errado: nao consta	Lista DP no Cadastro x Realidade para decidir os casos registrados	SAIDA-SIMPLES: lista DP	app/escala/views.py:515, app/chamados/services/disputa_emissao.py:935, app/docs/BACKLOG.md:2548
E3-ENTRADA-ORFA-SEM-TURNO	PARCIAL: espelho encaminha à HE quando há minutos, entrada solta ainda pode gerar pergunta	COLAB [medir] colabs/dias de entrada solta, exportado errado: nao consta	Lista DP no espelho para as entradas soltas, com decisão pela porta existente	SAIDA-SIMPLES: lista DP	app/ponto/views.py:179, app/chamados/services/disputa_emissao.py:289, app/docs/BACKLOG.md:2246, app/docs/RELATO.md:4467
HJ-092	PARCIAL: o marco cobrado prevalece e o Fio já recebe casos ambíguos para decisão	COLAB: 617 ocorrências, 15 com ata certa, colabs [medir], exportado errado: nao consta	Lista DP dos casos ambíguos para decisão no Fio	SAIDA-SIMPLES: lista DP	app/chamados/services/materializacao.py:611, app/chamados/services/fio.py:599, app/docs/BACKLOG.md:804
LANCAR-AUSENCIA-AFASTA-DESLIGADO	SIM: no lançamento de INSS, bloqueia a transição do desligado antes de criar a ausência	COLAB [medir] colabs/dias que acionam a trava, exportado errado: nao consta	A validação e o aviso já existem no lançamento de ausência	SAIDA-SIMPLES: fecha: ja faz app/ponto/views.py:2630	app/ponto/views.py:2663, app/colaboradores/services/colaborador.py:65, app/docs/BACKLOG.md:808
TROCA-DE-POSTO-SEM-VINCULO	PARCIAL: salva o posto cadastral, o vínculo vigente pode conservar outro posto	COLAB: 45 com postos diferentes, exportado errado: nao consta	Aviso em Vincular posto e lista DP dos vínculos divergentes	SAIDA-SIMPLES: aviso app/colaboradores/views.py:329	app/colaboradores/views.py:352, app/escala/alimentacao.py:240, app/docs/BACKLOG.md:880
SILENCIO-VENCIDO-VOLTA	PARCIAL: o contador inclui vencidos, o verbo Histórico ainda os tira da lista	COLAB: 12 chamados vencidos, colabs/dias [medir], exportado errado: nao consta	NAO: lista e contador precisam da mesma leitura no vencimento	MEDIR: contar colabs/dias com cobrança vencida omitida na lista	app/chamados/services/painel.py:190,328, app/chamados/services/verbos.py:51, app/docs/BACKLOG.md:915
PERGUNTA-VIVA-LOGA-PREVISTO-COMO-FALHA	NAO: divergência prevista ainda é registrada como ERROR	INSTRUMENTO: 729 ERROR em 24 h, 125 perguntas, 0 HTTP 500, exportado errado: nao consta	Retirar o ERROR esperado na materialização, manter aviso simples se houver necessidade de trilha	SAIDA-SIMPLES: aviso app/chamados/services/materializacao.py:604	app/core/observ.py:79, app/docs/BACKLOG.md:1138
CAL-CUSTO-NO-MAPA-DE-FUROS	PARCIAL: há carga em lote e o calendário repete carga por card	INSTRUMENTO: consulta por card visível no código, +750/request estimado, exportado errado: nao consta	NAO: precisa reaproveitar a carga nas janelas compatíveis	OBRA	app/relatorios/furos.py:148,185, app/colaboradores/services/calendario.py:354, app/ponto/turnos.py:3330, app/docs/BACKLOG.md:1182
HE-DE-14H-NUM-DIA (col945 12/09)	SIM: causa localizada no par de 24 h, a leitura atual deixa aberto e calcula HE zero	DINHEIRO: 1 colab/dia, indício de 890,29 min HE gravados na 09 exportada, valor no TXT [medir]	Lista DP da folga indefinida e da batida para revisar o caso histórico	SAIDA-SIMPLES: fecha: ja faz app/ponto/turnos.py:1453	app/docs/BACKLOG.md:1254, app/docs/GRADE-MESTRA.md:190
O-JANELA-HE	SIM: pontas passam pelo marco, pela decisão de HE e pelo portão de exportação	DINHEIRO: −226,42 h no ajuste, 72 atos, colabs/valor [medir], exportado errado: nao consta	A conferência cabe na Gestão de HE existente	SAIDA-SIMPLES: fecha: ja faz app/ponto/motor_calculo_v2.py:1966	app/ponto/views.py:528, app/folha/porta_export.py:894, app/docs/BACKLOG.md:1256,1285
O-GEO-DECISAO	PARCIAL: autoriza/retrata e classifica ping, faltam ato único e aviso por episódio	COLAB: 444/480 sem ping, 6.143/6.177 turnos sem ping na janela medida, exportado errado: nao consta	NAO: o cliente precisa emitir sinal confiável antes do aviso por turno	OBRA	app/chamados/services/acoes_chamado.py:171,251, app/ponto/presenca.py:29, app/docs/BACKLOG.md:1316, app/docs/RELATO-ARQUIVO.md:985,989
O101	SIM: Passe Livre exige motivo e grava antes e depois	COLAB: 15 isentos, 2 com trilha no censo, exportado errado: nao consta	O Passe Livre já valida o motivo no ato	SAIDA-SIMPLES: fecha: ja faz app/colaboradores/views.py:170	app/colaboradores/views.py:190, app/docs/BACKLOG.md:1419
O99	PARCIAL: rege­ra TXT com histórico, a correção dos vínculos foi encaminhada ao admin	DINHEIRO: DNA 7 colabs/84 dias, S84 relavrou 12, TXT da 09 não regerado no ato, erro no TXT: nao consta	Lista DP dos vínculos do COL900, conforme corte B	SAIDA-SIMPLES: lista DP	app/folha/management/commands/regerar_txt_dominio.py:123, app/docs/BACKLOG.md:1421, app/docs/RELATO-ARQUIVO.md:1810
O10	PARCIAL: a porta confirma o par com anexos e trilha, falta opção no Resolver dia	DINHEIRO: 16 lançamentos, 12 aprovados, 33,22 h na 0200 antes do TXT 09, erro exportado [nao verificado]	NAO: a confirmação precisa gravar os dois dias no mesmo ato	MEDIR: cruzar as trocas por colab/dia com a rubrica no TXT vigente	app/ponto/portas/celula.py:763, app/docs/BACKLOG.md:1432,2747, app/docs/RELATO-ARQUIVO.md:16325,19789
O28	PARCIAL: o rótulo já explica desconto, a regra congelada ainda suprime	DINHEIRO: 1 dia/300 min sem desconto, frota [medir], exportado errado: nao consta	Cadastrar DESCONTA para saída antecipada em Tipos de Ausência	SAIDA-SIMPLES: validacao app/ponto/views_tipos_ausencia.py:64	app/ponto/catalogo/ausencias.py:91, app/ponto/services/dia_decidido.py:254, app/docs/BACKLOG.md:1478
O58	PARCIAL: registra a emissão de PDF livre, hash livre ainda espera parecer	COLAB: 1.709 de 1.720 espelhos sem hash no censo, distintos [medir], exportado errado: nao consta	NAO: o hash auditável exige geração e verificação do PDF	MEDIR: contar colabs distintos com emissão livre sem hash	app/relatorios/services.py:101,115, app/docs/BACKLOG.md:1512
O175	NAO: o comando recompõe turnos sem travar a competência entregue	COLAB: 998 turnos/402 colabs na 09 exportada, em sombra, dinheiro errado exportado: nao consta	NAO: precisa impedir a escrita conforme a competência de cada turno	OBRA	app/ponto/management/commands/materializar_turnos.py:24, app/ponto/nucleo.py:40,62, app/docs/BACKLOG.md:1614
O213	SIM: a sonda conta divergências e expõe os IDs	COLAB: 213 perguntas divergentes no censo, colabs/dias [medir], exportado errado: nao consta	O censo existente serve de aviso para revisão	SAIDA-SIMPLES: fecha: ja faz app/chamados/management/commands/medir_ramo_slot_celula.py:203	app/chamados/management/commands/medir_ramo_slot_celula.py:214, app/docs/BACKLOG.md:1649
O243	PARCIAL: existem censos por família, faltam revisão e ranking de duração dos testes	INSTRUMENTO: revisão por família, marco registrado 19/20, efeito da lacuna [nao verificado], exportado errado: nao consta	NAO: poda de teste requer prova de que o selo cobre a mesma regra	MEDIR: cronometrar testes e conferir cobertura pelos selos	bin/esmeril_familias.py:32, bin/esmeril_turno_censo.py:3, app/docs/BACKLOG.md:839,1658
INTERVALO-DECLARADO	PARCIAL: a célula cobra a saída e a validação aciona recálculo, efeito exato na indenização [nao verificado]	DINHEIRO: 84 colabs/132 dias/131,4 h de intra na 10, exportado errado: nao consta	NAO: a aprovação precisa atualizar o registro e a indenização do mesmo dia	MEDIR: rastrear saída ausente com retorno batido, da aprovação até a rubrica	app/chamados/services/fabrica_da_celula.py:207, app/chamados/services/validacao.py:811, app/docs/BACKLOG.md:1688
INTERMITENTE-K-FORA-DO-DNA	NAO: réguas antigas ainda leem a largura da pausa no template vivo	COLAB [medir] colabs/dias históricos que dependem do template, exportado errado: nao consta	NAO: a largura histórica precisa sair do DNA do dia	MEDIR: comparar dias antigos antes e depois de uma mudança de pausa em leitura	app/escala/utils.py:1483,1494, app/docs/BACKLOG.md:1712
INTERMITENTE-CONVOCACAO-CADASTRO	NAO: o tipo deixa o dia sem previsão e a leitura infere convocação da batida	COLAB: 1 caso registrado, frota [medir], exportado errado: nao consta	Cadastrar o dia convocado na Grade pela porta de edição do dia	SAIDA-SIMPLES: validacao app/ponto/portas/celula.py:643	app/escala/models.py:820, app/escala/utils.py:1613, app/docs/BACKLOG.md:1713,2554,2747
O275	PARCIAL: há cadastro por vínculo e ato avulso no calendário, falta a regra recorrente no tipo SDF	COLAB [medir] colabs/dias SDF, exportado errado: nao consta	Lista DP no calendário para marcar os feriados avulsos como dias previstos	SAIDA-SIMPLES: lista DP	app/ponto/views.py:3714, app/colaboradores/services/calendario.py:882, app/escala/models.py:1380, app/docs/BACKLOG.md:1745
O277	PARCIAL: motor já corta a dobra intermitente, faltam a regra SDF e seu reflexo no cartão	DINHEIRO: SDF [medir]. Intermitente: 24,60 h pagas a 2 na 09 exportada e 35,64 h a 3 na 10 então aberta	NAO: cálculo e cartão precisam ler a regra SDF do cadastro da O275	MEDIR: cruzar feriados SDF e horas em dobro por colab/dia no TXT	app/ponto/motor_calculo_v2.py:3883,3996, app/docs/BACKLOG.md:1747,2489, app/docs/RELATO-ARQUIVO.md:902,904
CARIMBO-POR-ORIGEM	PARCIAL: há campo auto_now, reabrir grava estado e deixa seu carimbo parado	INSTRUMENTO: 105 sítios censados em 23 modelos, dois defeitos de carimbo registrados, exportado errado: nao consta	NAO: o escritor precisa atualizar estado e carimbo no mesmo ato	OBRA	app/ponto/models.py:482, app/ponto/services/fechamento.py:1615,1620, app/docs/BACKLOG.md:1789
EMPATES-SEM-VIGENCIA	PARCIAL: o juiz filtra vigência, o contador da tela agrupa todas as linhas ativas	COLAB [medir] universo dos grupos marcados em falso, exportado errado: nao consta	Aviso na lista de Aplicações de CCT pela vigência do juiz, retirando a contagem paralela	SAIDA-SIMPLES: aviso app/core/views_config.py:377	app/core/services/aplicacao_convencao.py:51, app/core/regua_cct.py:259, app/templates/core/config/aplicacoes.html:67, app/docs/BACKLOG.md:1792
GRAVADO-NAO-CARIMBA-A-REGUA	PARCIAL: DiaPago carimba por dia, FechamentoMensal sem DiaPago fica sem régua identificável	COLAB: 17 de 17 fechamentos retidos sem régua identificável pelo carimbo, exportado errado: nao consta	NAO: precisa gravar a régua na própria lavra para poder auditar depois	OBRA	app/ponto/models.py:377,401, app/folha/porta_export.py:286, app/docs/BACKLOG.md:1815
JANELA-DO-NOTURNO-CRAVADA	NAO: calcula 22h–05h e trata prorrogação, falta cadastrar os limites da CCT	DINHEIRO [medir] delta da rubrica 25 só pela janela da CCT, exportado errado: nao consta	NAO: o motor precisa consumir os limites cadastrados no cálculo	MEDIR: comparar rubrica 25 por colab/dia mantendo a posição da pausa fixa	app/ponto/motor_calculo_v2.py:82,99, app/core/models.py:72, app/docs/BACKLOG.md:1832, app/docs/RELATO.md:58
TOLERANCIA-SEM-LEITOR	NAO: Sindicato guarda 5/10 configuráveis, a apuração de HE ainda lê constante	DINHEIRO [medir] colabs/dias e rubricas, há caso de teste semanal de 0 a 15 min, exportado errado: nao consta	NAO: atraso e HE precisam consumir a tolerância vigente no cálculo	MEDIR: comparar atraso e HE com as tolerâncias cadastradas por CCT e dia	app/core/models.py:59, app/ponto/motor_calculo_v2.py:3436, app/docs/BACKLOG.md:1834, app/docs/RELATO.md:1165
BO-HE-RECUSAR-LOTE-500	SIM: a decisão do dia é atômica e o lote chama essa mesma porta	COLAB: 71 atos após a cura, 0 erros de HE no relato, distintos [medir], exportado errado: nao consta	A transação já cobre a trava de cada decisão	SAIDA-SIMPLES: fecha: ja faz app/ponto/portas/he.py:177	app/ponto/portas/he.py:215,285, app/docs/BACKLOG.md:1849
LAUDO-col33-0310	SIM: cartório permite rejulgar o dia antigo, universo A aplicado com col33 fora da retenção	COLAB: 13 colabs/18 células no universo A, delta dinheiro 0, exportado errado: nao consta	A porta do cartório já executa o rejulgamento do recorte	SAIDA-SIMPLES: fecha: ja faz app/ponto/services/cartorio.py:2396	app/docs/BACKLOG.md:1908
EFEITO-NONE-UM-LEITOR	PARCIAL: a entrada atual valida o tipo, os leitores ainda divergem para o legado fora do catálogo	COLAB: 6 registros, até 6 colabs, 3 aprovados em entregue e 0 em aberta, dinheiro errado exportado: nao consta	Lista DP dos tipos legados na Central de Ausências, com a validação existente na entrada	SAIDA-SIMPLES: lista DP	app/ponto/services/ausencia.py:326, app/ponto/services/fechamento.py:909, app/ponto/services/dia_decidido.py:523, app/docs/BACKLOG.md:2079
DIA-SEM-TRABALHO-PORTA	SIM: espelho mostra o estado do dia e leva o admin à decisão de HE em folga/feriado	COLAB: 3 dias sem publicação examinados na L1, total de colabs/dias [medir], exportado errado: nao consta	O aviso do espelho já leva à Gestão de HE	SAIDA-SIMPLES: fecha: ja faz app/templates/pon

[truncado em 20000 de 23892 caracteres]

## 11/12 16:46 · sessao a6e9ad7d642c · - · - · origem=Ronald (tmux)

- **REESCREVE-DOC.** `CLAUDE.md:210-211` cita a obra e `test_oraculo_r1_c33.py` no gatilho inicial 0750. Sai a referência à implantação. O rito geral está em `CLAUDE.md:185-207`. `.claude/skills/estrutural/SKILL.md:14` e `app/docs/ESTRUTURAL.md:34-44` devem retirar R1/ordem/percentual e atualizar o endereço do juiz preservado. `app/docs/LEIS.md:122,154,203` cita comando, selo, cadência e amarelo. Preservar as regras de dono, bateria e invariantes.
- **REESCREVE-DOC.** `app/docs/BACKLOG.md:9,1996` mantém ORACULO/REMEDE na ordem viva. `:830,841-842,1133,1324,1508,1707,2059-2061,2299,2360,2820,2824` registra R1 como atividade, destino ou evidência. Fechar a obra e referências operacionais, preservando medições datadas e bugs de motor. `app/docs/GRADE-MESTRA.json:38,55,244,567-568,713,1241` e sua projeção `app/docs/GRADE-MESTRA.md:73,90,303,728-729,946,1769` repetem ficha dos 43, termômetro, tarefas de placar e O54. A fonte editável é o JSON. `bin/placar_grade.py:56`.
- **MANTEM.** `app/docs/CORTES.md:379,623` e `app/docs/CORTES.json:34-35,2198` são registros literais da implantação e da regra do juiz de dono. O JSON é a fonte do Markdown. `bin/gerar_cortes.py:23,99`. `app/docs/CORTES.md:242,590` e `app/docs/CORTES.json:1926` usam R1 para fila de reserva Codex. `app/docs/CORTES.md:484` e `app/docs/CORTES.json:1195` usam “SOMA/R1” como referência de propriedade de motor. `app/docs/LEIS.md:153,435` registra origem histórica da L-115. `app/docs/LEIS.md:177` refere-se à versão de lavratura de `DiaPago`. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-29` trata do ESPELHO-ONLINE operacional. `app/docs/PLANO-PADROES.md:11,28-34` é O-PROJECOES, aplicado à antiga série de R1 por `app/docs/PROMPTS.md:3609`.
- **MANTEM.** Em `app/docs/TICKETS.md:247,254,260-262,296,314` estão fatos históricos do estrutural e E6. `app/docs/TICKETS.md:502,585,1014`, `app/docs/ARVORE-NAO-COMMITADA.md:235,293` e `eval/README.md:3-4` citam o oráculo do copiloto, implementado independentemente em `eval/oraculo.py:1,120-121` e usado por `eval/harness.py:12,75`. `app/docs/TICKETS.md:840,843,849` usa R1 para LIMBO-PLANO-FOLGAS. `app/templates/chamados/partials/modal_fio.html:423` e `app/chamados/tests/fixtures/rota_b_legacy/modal_fio.html:411` usam R1 para reabertura E4C-F5. `app/docs/PROMPTS.md:203,231,351,353,1110,3516,3582,3606,3609-3611,3623,3626,3647,3658` e `app/docs/RELATO-ARQUIVO.md:339,639,784,862,55766,55768,56563,56853` são atas históricas. Atualização do estado ativo caberia em `app/docs/RELATO.md:1,24`.
- **Pétrea.** `CLAUDE.md:249-259,268-278` e `.claude/skills/codex-e-agentes/SKILL.md:16-30` distinguem censo de construção. `bin/codex_pergunta.sh:283-287` aplica a guarda a `crons.py`, pacote `models/`, `CLAUDE.md`, `.claude/` e `.git*`. `CLAUDE.md:255` distingue `models.py` de `models/`.
- **43 dias.** A ficha lista 17 madrugada, 11 posicional, 3 vão e 12 pausa. `app/docs/GRADE-MESTRA.md:303`. As quatro classes têm leis indicadas em `app/docs/RELATO.md:706`. Os documentos registram dois casos de corte acima de 14 h sem chaves na foto anterior e 43 dos 57 na última classificação, com outros 12 sem nome. `app/docs/BACKLOG.md:2820,2824`. `app/docs/RELATO.md:694` registra ausência de `causas.md` e do aviso 1611. As oito chaves de `app/docs/RELATO.md:696` são de um anexo, e a correspondência com o conjunto original fica em aberto em `app/docs/RELATO.md:4400`. Há três casos sintéticos decididos na L-032, com resultados 480 min, 300 min e 510/90 min. `app/docs/PROMPTS.md:3647`, `app/docs/RELATO.md:32,56`. Correspondência nominal dos 43 [nao verificado].
- **Testes.** `app/docs/BACKLOG.md:2150` anuncia matriz PAR de 29 casos com entrada e cópias externas. Há casos do motor real em `app/ponto/tests/test_ramo2b_turno_que_cruza.py:243-302`, matriz e controle da O280 em `app/ponto/tests/test_o280_bateria_da_lei.py:199,1110,2872`, e regras de madrugada, pausas e posição em `app/ponto/tests/test_bateria_lavratura.py:501,904,1292`. O E2E sintético de competência exercita batidas, apuração e valores literais de gabarito em `app/folha/tests/test_inventario_competencia.py:120-141,288-295`. O FOL-13 existe em `app/folha/tests/test_inventario_folha.py:333-354`. Faz dois POSTs reais, cada qual recalcula em leitura (`app/folha/views.py:181-183`), e compara bytes, total e HE50 esperada. Há uma lavratura explícita inicial via `app/ponto/tests/test_inventario_escala.py:159-162`. Um teste de duas relavraturas persistentes seguidas de comparação do TXT não foi localizado.

## 11/12 16:46 · sessao 773b1403086f · PAR-PELO-TURNO · construtor · origem=Code

**Achado 2.** Corrigi os dois erros de fixture usando `Turno` real. As asserções originais passaram em memória, e cada mutante produziu uma falha de negócio. [Teste da bateria](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_bateria_lavratura.py:1513) · [Mutantes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:19) [nao verificado]

Parei nos dois testes de virada e preservei os gabaritos. O primeiro par vale 240 min e o segundo vale 300 min, após um vão de 4 h. Falta à matriz decidir se, com DNA parcial, os 300 min pertencem a 20/11 ou a 21/11. [Conta e evidências](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:8) [nao verificado]

O recorte Django, a matriz completa e a bateria L-114 seguem [nao verificado]. A execução local parou antes da coleta por falta de `django.core`. [manage.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11)

## 11/12 16:45 · sessao 3390e039aaec · - · - · origem=Ronald (tmux)

O principal bloqueio para apagar `e6_oraculo.py` é `InsumosDoDono`: o objeto de produção ainda executa `minutos_do_oraculo(ts)` sem `pares=` e usa a paridade de `horas` para julgar o dono. A lista Cadastro x Realidade e as pautas consomem essa classificação. O `diff_calculador` também usa a sequência como padrão. [app/ponto/management/commands/e6_oraculo.py:149](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/management/commands/e6_oraculo.py:149), [app/escala/services/cadastro_realidade.py:1076](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/escala/services/cadastro_realidade.py:1076), [app/ponto/management/commands/pautas_discordantes.py:86](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/management/commands/pautas_discordantes.py:86), [app/ponto/management/commands/diff_calculador.py:275](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/management/commands/diff_calculador.py:275).

O registro manual E6 e a autópsia independente saem. No gerador do ESTADO, saem a coleta de data exclusiva do R1, o painel do termômetro e a leitura de `logs/e6_placar.json`. Seguem o placar estrutural principal, as etapas restantes e o publicador do ESTADO. [app/config/crons.py:1082](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/config/crons.py:1082), [app/config/crons.py:1102](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/config/crons.py:1102), [bin/gerar_estado.py:32](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/bin/gerar_estado.py:32), [bin/gerar_estado.py:146](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/bin/gerar_estado.py:146).

`vigiar_txt_dominio` segue contando suas duas perguntas. O comentário do cadastro de crons afirma leitura do juiz do dono, mas a implementação apenas o cita. A tela e o PDF de Cadastro x Realidade seguem exibindo o dono vindo da lista. [app/config/crons.py:2223](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/config/crons.py:2223), [app/folha/services/vigia_txt.py:355](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/folha/services/vigia_txt.py:355), [app/templates/escala/cadastro_x_realidade.html:31](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/templates/escala/cadastro_x_realidade.html:31), [app/escala/services/cadastro_realidade.py:1311](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/escala/services/cadastro_realidade.py:1311).

## 11/12 16:44 · sessao ecc5ca798dc4 · - · - · origem=Ronald (tmux)

Auditoria dos 14 IDs enviada à raiz. O-GEO-DECISAO e O175 têm alcance documentado e lacunas de código. Em O277, as 24,60 h na competência exportada pertencem ao ramo intermitente, já tratado no motor. O ramo SDF segue para medição. [app/docs/RELATO-ARQUIVO.md:985,989,902,904] [app/docs/BACKLOG.md:1614,1747,2489] [app/ponto/motor_calculo_v2.py:3883,3996]

## 11/12 16:44 · sessao b60cc93e591c · - · - · origem=Ronald (tmux)

**(c) Os 43 dias.** Há quatro causas registradas por classe. Madrugada atribuída ao dia do turno, 17 casos, L-085/L-020. Pareamento posicional, 11, L-087/BUG-144/L-115. Corte por vão, 3, L-084. Pausa curta com intervalo pré-assinalado, 12, L-032, col252. A classificação agregada aparece em `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO-ARQUIVO.md:45487–45488` e `app/docs/RELATO.md:706`. A lista original dia a dia [nao verificado]. `app/docs/RELATO.md:694` registra que `causas.md` e o aviso 1611 citados pela GRADE já faltavam em `logs/`. As chaves R32, R47–48 e R63–64 vinculadas a col746/col112 por pareamento e col252 por pausa são candidatas em `app/docs/BACKLOG.md:830`. Os 15 encaminhados em `app/docs/BACKLOG.md:842` e os dois casos noturnos agregados depois em `app/docs/BACKLOG.md:2299` vêm de outros recortes. Identidade desses casos no conjunto original [nao verificado].

Há enunciados de lei prontos para reproduzir. O corte L-032 decide 480 min com duas pausas fixas, uma batida, 300 min com janela de pausa parcialmente atravessada, e 510 min realizados com 90 min de pausa no turno 07–17 com dois intervalos fixos. `app/docs/PROMPTS.md:3647`, `app/docs/RELATO.md:32` e `app/docs/RELATO.md:56`. Para corte, o registro inicial destinou dois casos à bateria sem listar as chaves em `app/docs/RELATO-ARQUIVO.md:45588`. A cópia contém casos nomeados da mesma classe, col109 26/08 e col830 06/09, em `app/ponto/calculador/nucleo.py:171–175`. Para col109, o relato fecha a conta em 704 min, com jornada de 729 min e 25 min de pausa, e explica a saída orfanada pelo corte. `app/docs/RELATO-ARQUIVO.md:4590`, `app/docs/RELATO-ARQUIVO.md:4596–4601`. Col830 tem uma reprodução do sintoma antigo em `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:101–118`. O vínculo nominal desses casos da competência 09 com o lote V0 das competências 10/11 [nao verificado]. `app/ponto/calculador/nucleo.py:16`, `app/docs/RELATO-ARQUIVO.md:45590`.

**(d) Testes existentes.** `test_par_pelo_turno_matriz.py` não foi encontrado na cópia. A matriz RED 22/22 da PAR é registrada fora do main, e o RELATO também registra uma suíte de matriz mais noturno com 39 testes verdes na árvore de trabalho. `app/docs/RELATO.md:704–705`, `app/docs/RELATO.md:824–826`. O motor real já tem os casos de noturno sem cabeça, entrada depois da meia-noite, controles diurnos, feriado no dia do turno e saída após meia-noite, pela chamada de produção a `calcular_mes`. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:147–156`, `:178–193`, `:305–314`, `:438–450`. Há bateria ampla em `app/ponto/tests/test_o280_bateria_da_lei.py:1110` e `:2849`. O Inventário pela Regra contém gabaritos da bateria anexa, batidas sintéticas explícitas e materialização, recálculo, `DiaPago` e rubricas no TXT. `app/ponto/tests/test_inventario_escala.py:1`, `:125–137`, `:159–173`, `app/folha/tests/test_inventario_folha.py:88–106`, `:292–331` e `app/folha/tests/test_inventario_competencia.py:1`, `:85–118`. Competência real de produção com gabarito independente conferido [nao verificado].

**Repetição do TXT existe.** `FOL-13` fecha uma vez, faz dois POSTs de exportação, compara bytes e totais e confere a HE50 de 60 minutos pela soma lida no TXT. `app/folha/tests/test_inventario_folha.py:97–106`, `:333–354`. Há recálculo repetido separado, conferindo 10 h de falta e uma única linha de fechamento. `app/ponto/tests/test_ferias_dia21.py:122–148`. Um único teste recalculando duas vezes com a mesma entrada e também comparando os dois TXTs [nao verificado].

## 11/12 16:44 · sessao 2318927f190a · - · - · origem=Ronald (tmux)

Auditoria dos 14 IDs enviada em TSV. Para `MOTOR-LE-O-TURNO`, as duas medições documentam 16 dias de 12 colaboradores distintos. O total atual permanece [nao verificado]. app/docs/BACKLOG.md:2510; app/docs/RELATO.md:696

## 11/12 16:43 · sessao dfd3afdddd5b · - · - · origem=Ronald (tmux)

Auditei os 14 IDs atribuídos e enviei o TSV ao agente principal. A proposta soma 1 OBRA, 10 SAÍDA-SIMPLES e 3 MEDIR.

A O169 já fecha chamados de cluster por lastro do dia. O código consulta células dos chamados vivos de qualquer idade e conserva o chamado quando falta medição. O registro histórico aponta 18 chamados, 11 encerrados com a assinatura ainda presente e 3 encerrados pelo sistema aos 14 dias, de 3 colaboradores distintos. [app/ponto/services/cluster_espurio.py:55](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/services/cluster_espurio.py:55) · [app/docs/BACKLOG.md:1608](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/docs/BACKLOG.md:1608)

## 11/12 16:38 · sessao 2ce9e9c407ed · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: conferir divergencias de pouso e destino | onde: app/docs/BACKLOG.md:1515

VIVA 30 | POUSADA 11 | ABSORVIDA 9 | RENOMEADA 0 | MORTA 65 | Total 115

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
O303	MORTA	-	2026-10-17	BACKLOG:1774
CITACAO-POR-LINHA-DERIVA	MORTA	-	2026-10-18	BACKLOG:1793
TRAVA-FILA1-STRING-E-TRUTHY	MORTA	-	2026-10-19	BACKLOG:1811
CELULA-DE-ESTADO-TEM-FORMA	MORTA	-	2026-10-19	BACKLOG:1812
PROTEGE-VAZIA-EM-55-LEIS	VIVA	-	2026-11-20	RELATO:5888, RELATO:5646
RESIDUO-PREMIG-NO-BIND-MOUNT	VIVA	-	2026-11-20	RELATO:5880, RELATO:5646
REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO	MORTA	-	2026-10-19	BACKLOG:1826
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	MORTA	-	2026-10-19	BACKLOG:1828
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	MORTA	-	2026-10-19	PROMPTS:1294
O324	MORTA	-	2026-10-22	BACKLOG:1844
O326	MORTA	-	2026-10-22	BACKLOG:1846
BREAKER-COSMETICO-DISPARA-SEM-CONTADOR	MORTA	-	2026-10-22	BACKLOG:1853
PAPEL-PRAZO-CABECALHO	MORTA	-	2026-10-27	BACKLOG:1898
ESMERIL-V2	VIVA	-	2026-12-06	PROMPTS:3611
SELO-FASE-12X36-MEIA-NOITE	MORTA	-	2026-10-27	BACKLOG:1923
DEPLOY-SEM-SOMBRA-SO-NO-1O-ARG	MORTA	-	2026-10-27	BACKLOG:1924 [nao verificado]
FOTOS-SO-A-DE-HOJE-SEM-LEITOR	MORTA	-	2026-10-26	BACKLOG:1934
PASTA-DE-SELOS-NO-PUSH	MORTA	-	2026-10-26	BACKLOG:1941 [nao verificado]
CRONS-DURACAO-CRESCERAM	MORTA	-	2026-10-25	BACKLOG:1953
AUDITOR-ESPELHO	MORTA	-	2026-10-25	BACKLOG:1958
AUDIT-[nome]-0311	MORTA	-	2026-11-04	BACKLOG:1967
VERIFICADOR-EM-FABLE	POUSADA	4377684ae	2026-11-11	4377684ae (item 1), contradiz BACKLOG:2551
CODEX-CONSTRUTOR-NEGOCIO	POUSADA	a1d70f619	2026-11-07	a1d70f619, contradiz BACKLOG:2066
CODEX-BANCO-DIRETO	MORTA	-	2026-11-06	PROMPTS:1903
CONFIG-RAIZ-INERTE-EM-APP	MORTA	-	2026-11-05	PROMPTS:1877
CODEX-PRE-DESENHO-PILOTO	MORTA	-	2026-11-05	PROMPTS:1886
BO-[nome]-0511-CENSO	MORTA	-	2026-11-05	BACKLOG:2078
CODEX-QUEIMA-B	MORTA	-	2026-11-05	BACKLOG:2084
HJ-INGESTAO-0511	MORTA	-	2026-11-05	BACKLOG:2089
ESPURIA-E-O-QUE-E	MORTA	-	2026-11-06	PROMPTS:1909
ESMERIL-SEMANTICA	VIVA	-	2026-11-22	PROMPTS:2804
E-SEM-VIVA-B-VIGIA-POR-DIA	MORTA	-	2026-11-06	BACKLOG:2277
BO-[nome]-0611	ABSORVIDA	BO-[nome]-0611-V2	2026-11-06	BACKLOG:2279, BACKLOG:2278
BUG-DEPLOY-PORTAO-ANTES-DO-MIGRATE	POUSADA	9c07f08a7	2026-11-09	9c07f08a7
DEPLOY-RESPAWN-SEM-PORTAO	MORTA	-	2026-11-09	PROMPTS:1998 [nao verificado]
ATOMICIDADE-DA-PORTA-DIVIDA	MORTA	-	2026-11-08	BACKLOG:2532
SIGPIPE-PRINTF-CAT-GREP-Q	MORTA	-	2026-11-08	BACKLOG:2533
PORTA-QUE-NAO-AGE	ABSORVIDA	MAPA-DO-FIO-MORTO	2026-11-12	PROMPTS:2160, BACKLOG:2580
RESPOSTAS-1211-1230	POUSADA	0a747193e	2026-11-12	0a747193e (item 2), contradiz BACKLOG:2582
HOOK-B3-PAREI-LEGITIMO	VIVA	-	2026-11-19	PROMPTS:2612
RAIA-2-BO-VISIVEL	VIVA	-	2026-11-11	BACKLOG:2646
AUDITORIA-TRAVAS-POS-RESET-PADRAO-NA	MORTA	-	2026-11-10	BACKLOG:2653
BO-ROTULO-FILA-DA-FORMA	VIVA	-	[nao verificado]	[nao verificado]
BRIEF-COM-PROCEDENCIA	ABSORVIDA	AUDITORIA-DE-TRAVAS-2111	2026-11-21	BACKLOG:2045
PLACAR-PNA-ESPERADO-POR-DONO	MORTA	-	2026-11-10	BACKLOG:2701
SELO-MENSAGEM-NO-COMMIT-MSG	MORTA	-	2026-11-09	BACKLOG:2722 [nao verificado]
PAUTA-PREFIXO-IDENTIDADE-NO-TEXTO	MORTA	-	2026-11-10	BACKLOG:2724
ACHADO-POR-CASA-TOKEN-EM-PROSA	MORTA	-	2026-11-09	BACKLOG:2728
AUDITORIA-0911	MORTA	-	2026-11-09	BACKLOG:2733
SEGREDO-ARGV-RESIDUO	VIVA	-	2026-11-30	BACKLOG:2734
SOMBRA-CARIMBO-MENTE	VIVA	-	2026-11-30	BACKLOG:2735
CODEX-2-RAIAS-PORTAO-CPU	VIVA	-	2026-11-21	RELATO:5154, BACKLOG:2042
PECAS-APOSENTAVEIS-NO-ESTADO	ABSORVIDA	ESMERIL-V2	2026-11-30	BACKLOG:2741, PROMPTS:2021
AKITA-MERGE-SEM-LINHA	MORTA	-	2026-11-06	BACKLOG:2754
E-SEM-VIVA-CACA	MORTA	-	2026-11-06	BACKLOG:2757
CRONS-MARCA-RELOGIO	VIVA	-	2026-11-20	BACKLOG:2766
CRIVO-AINDA-VALE	MORTA	-	2026-11-05	PROMPTS:1865
MARCO-DE-CLEAR-NAO-GRAVOU	MORTA	-	2026-11-05	PROMPTS:1873
TOAST-SELO-APELIDO	MORTA	-	2026-11-04	BACKLOG:2784
OTIMIZA-DUPLA	MORTA	-	2026-11-04	PROMPTS:1848, fe7fa8259
CORTES-JSON-DEFASADO	VIVA	-	2026-11-11	BACKLOG:2788
PROPORCAO-FILA-OPUS-V11	ABSORVIDA	AUDITORIA-DE-TRAVAS-2111	2026-11-21	BACKLOG:2045
NAO-LAVRADA-PASSADO	VIVA	-	2026-11-12	BACKLOG:2809
SOMBRA-COM-TETO	VIVA	-	2026-11-12	BACKLOG:2811
SOMBRA-LEITURA-V3	VIVA	-	2026-11-13	BACKLOG:2814
ROTA-DA-PISTA-NO-SUITE	VIVA	-	2026-11-16	BACKLOG:2629 [nao verificado]
PISTA-CERTIFICA-POUSO	VIVA	-	2026-11-21	RELATO:5152 [nao verificado]
TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO	VIVA	-	2026-11-13	PROMPTS:2239
API-RETIDOS-ROTULO	VIVA	-	2026-11-13	BACKLOG:807
RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER	VIVA	-	2026-11-29	PROMPTS:3289
TENTATIVA-DO-ADMIN-VIRA-COBRANCA	MORTA	-	2026-10-27	BACKLOG:911
CAL-RODAPE-E-PDF-SEM-CERTIDAO	MORTA	-	2026-10-30	BACKLOG:1185
O256	POUSADA	914fba409	2026-12-05	914fba409, PROMPTS:3547
AVISO-ENTRADA-ANTECIPADA	MORTA	-	2026-09-28	BACKLOG:1273
AVISO-ESPURIA-JANELA (desenho)	MORTA	-	2026-09-28	BACKLOG:1274
BUG-APP-SESSAO-401	MORTA	-	2026-09-30	66f46a269, BACKLOG:1299
UI-PAINEL-MOSTRA-O-APP	POUSADA	29e201d0c	2026-11-11	29e201d0c, contradiz BACKLOG:1301
AVISO-DO-DONO	MORTA	-	2026-09-28	PROMPTS:225
O223	POUSADA	04392fe41	2026-12-07	04392fe41, BACKLOG:1367
O225	MORTA	-	2026-10-08	BACKLOG:1381
O122	VIVA	-	2026-12-07	BACKLOG:1398
O8	ABSORVIDA	O9	2026-12-07	BACKLOG:1430, PROMPTS:94
F2	MORTA	-	2026-10-03	PROMPTS:357 (VISAO-FALTAS-FERIAS)
O30	VIVA	-	2026-11-28	0f16e9470
O39	MORTA	-	2026-09-25	BACKLOG:1489
UI-RESCISAO	POUSADA	30ed57d31	2026-12-06	30ed57d31, PROMPTS:3606, contradiz BACKLOG:1515
O74	MORTA	-	2026-10-24	1d6cadf34
O148	POUSADA	90bc68d6f	2026-11-20	90bc68d6f (item 1), RELATO:5797, RELATO:5646, contradiz BACKLOG:1586
O161	MORTA	-	2026-10-03	BACKLOG:1599
O206	POUSADA	b5700cbb7	2026-12-07	b5700cbb7, RELATO:968, RELATO:969
O235	MORTA	-	2026-10-10	BACKLOG:1657
O251	MORTA	-	2026-10-12	BACKLOG:1667
FOLGA-CONTESTA-DIZ-MANDAR-PARA-CADASTRO	MORTA	-	2026-10-23	BACKLOG:1705
O274	MORTA	-	2026-10-15	PROMPTS:1235
O308	MORTA	-	2026-10-18	BACKLOG:1779
O310-RAIOX	ABSORVIDA	O310	2026-11-20	RELATO:5845, RELATO:5646
O318	POUSADA	bcc8a8ba9	2026-12-07	bcc8a8ba9, BACKLOG:1798
UI-MARQUE-AS-CAIXAS-E-PDF-POSTO	MORTA	-	2026-10-27	BACKLOG:1912
HOLERITE-SHARE-WEBVIEW	MORTA	-	2026-11-04	BACKLOG:1966
PWA-OFFLINE-APP-SHELL	MORTA	-	2026-11-05	BACKLOG:2074
PDF-UNIAO-HHMM-ENTRE-DATAS	VIVA	-	2026-11-12	BACKLOG:2239
ESPURIA-TELA (+ESPELHO-DECIDIU-ICONE)	VIVA	-	2026-11-23	RELATO:4880, RELATO:4874
APP-MENSAGENS (MSG-1..4)	VIVA	-	2026-11-28	PROMPTS:3276
BO-0611-10-TELA-DA-TROCA	MORTA	-	2026-11-10	BACKLOG:2691
G6-PAGINA	MORTA	-	2026-11-06	BACKLOG:2746
BO-ROTULO-REABRIR-SO-NO-DETALHE	VIVA	-	2026-11-20	RELATO:5807, RELATO:5646
ESPELHO-LE-A-DECISAO-HE	ABSORVIDA	DST-L1	2026-11-18	BACKLOG:2841, BACKLOG:2840
RETRATO-HE-DIZ-A-IDADE	VIVA	-	2026-11-18	BACKLOG:2842, BACKLOG:2840
PDF-MOSTRA-O-PRE-ASSINALADO	ABSORVIDA	INTERVALO-DECLARADO	2026-11-18	BACKLOG:2843, BACKLOG:2840
JORNADA-EXCEPCIONAL-POR-DATA	MORTA	-	2026-10-28	BACKLOG:825
ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA	MORTA	-	2026-10-10	BACKLOG:1368
CARIMBO-QUE-A-CELULA-DESMENTE	MORTA	-	2026-10-19	BACKLOG:1802
PLANO-JANELA-POS-RESET	VIVA	-	2026-11-11	PROMPTS:2082
FUNIL-28-PROCEDENTES	VIVA	-	[nao verificado]	[nao verificado]
AEJ-GERADOR	VIVA	-	2026-11-18	BACKLOG:2844, BACKLOG:2840
```

- `CODEX-CONSTRUTOR-NEGOCIO`, `UI-PAINEL-MOSTRA-O-APP` e `UI-RESCISAO` têm pouso no anexo e seguem com estado aberto no BACKLOG. `a1d70f619`, `29e201d0c`, `30ed57d31`, `BACKLOG:2066`, `BACKLOG:1301`, `BACKLOG:1515`.
- Os pousos de `VERIFICADOR-EM-FABLE`, `RESPOSTAS-1211-1230` e `O148` cobrem o item 1, o item 2 do aval e o item 1, respectivamente. As linhas do BACKLOG ainda trazem etapas abertas. `4377684ae`, `0a747193e`, `90bc68d6f`, `BACKLOG:2551`, `BACKLOG:2582`, `BACKLOG:1586`.
- A grade indica publicação parcial para `BUG-APP-SESSAO-401`, `O30` e `O310-RAIOX`. Merge ou pouso com esses IDs no anexo `[nao verificado]`. `GRADE-MESTRA:496`, `GRADE-MESTRA:504`, `GRADE-MESTRA:516`. [nao verificado]
- `MAPA-DO-FIO-MORTO`, `AUDITORIA-DE-TRAVAS-2111` e `DST-L1` são destinos sem registro próprio na grade. `PROMPTS:2160`, `BACKLOG:2045`, `BACKLOG:2841`, `GRADE-MESTRA:453`, `GRADE-MESTRA:459`, `GRADE-MESTRA:477`, `GRADE-MESTRA:527`.

Conferido contra `x_ids.tsv:1`. O bloco TSV tem exatamente **115 linhas de dados**, com cinco colunas e na ordem do anexo.

## 11/12 16:37 · sessao c451504ddc5b · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: revisar divergencias de estado | onde: app/docs/BACKLOG.md:2523

VIVA 34, POUSADA 18, ABSORVIDA 1, RENOMEADA 0, MORTA 65. Total 118. [x_ids.tsv:2–119, TSV abaixo]

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
AVISO-ATIVO-SEM-VINCULO-NO-DIA	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1161
REABRIR-DISPUTA-ADMIN-IGNORA-RETORNO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1165
CXR-FALHA-CALADA	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1172
COL309-SETEMBRO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1177
CAL-CUSTO-NO-MAPA-DE-FUROS	VIVA	-	2026-11-20	app/docs/RELATO.md:5328, app/docs/BACKLOG.md:2222
ENTRADA-BLOQUEADA-SEM-DATA-TURNO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1198
POSICAO-FALTAS-E-AUSENCIAS	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1200
POSICAO-FERIAS-ATE-A-DATA	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1201
BO2910-ESTRUTURA	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1209
GRADE-DEPENDE-DA-JANELA	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1218
PAUTAS-PREFILTRO-REPETIDO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1220
OUTBOX-EVENTO-DUPLO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1221
JUSTIFICATIVA-ENCERRA-ORIGEM	POUSADA	77eb28ced	2026-10-29	app/docs/BACKLOG.md:1224
BO-ATESTADO-ANDROID-ERRO-AO-ENVIAR	POUSADA	51cc49842	2026-11-16	app/docs/BACKLOG.md:1242 (pouso do item 2)
REABRIR-NAO-DESTROI	POUSADA	0204513c4	2026-11-20	app/docs/RELATO.md:5813, app/docs/RELATO.md:5646, app/docs/BACKLOG.md:1245
HE-DE-14H-NUM-DIA (col945 12/09)	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1254
BUG-ANCORA-NAO-REGENERA	POUSADA	b1da952f4	2026-11-16	app/docs/BACKLOG.md:1269
O-HAIKU-INVESTIGA	MORTA	-	2026-10-05	app/docs/PROMPTS.md:1065, app/docs/BACKLOG.md:1279 (juiz DESVIO-DE-CADASTRO → FAMILIA-FASE-12x36)
O-JANELA-HE	VIVA	-	2026-11-20	app/docs/RELATO.md:5661, app/docs/RELATO.md:5646
CHAMADO-NASCE-EM-EXPORTADA	MORTA	-	2026-09-30	app/docs/BACKLOG.md:1288
COL369-TRES-RESTANTES	MORTA	-	2026-10-01	app/docs/BACKLOG.md:1307
O-GEO-DECISAO	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1316
O146	POUSADA	cfd4ff830	2026-12-07	app/docs/BACKLOG.md:1322
O236	MORTA	-	2026-10-13	app/docs/PROMPTS.md:1211
O121	MORTA	-	2026-10-30	app/docs/PROMPTS.md:1674
O123	MORTA	-	2026-10-03	16aa27929
O118	POUSADA	96beb8035	2026-12-07	app/docs/BACKLOG.md:1402
O101	VIVA	-	2026-11-20	app/docs/RELATO.md:5905, app/docs/RELATO.md:5904
O99	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1421
O10	VIVA	-	2026-11-19	app/docs/PROMPTS.md:2624
HE-OCORRENCIA-COMO-LINHA	MORTA	-	2026-10-02	83cc01c27
LOTE-1-PENDENTES	MORTA	-	2026-10-01	app/docs/BACKLOG.md:1448
LOTE-ATRASO-ADMITIDO	MORTA	-	2026-10-01	app/docs/BACKLOG.md:1453
O28	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1478
O38	MORTA	-	2026-10-02	d21f59f66, app/docs/BACKLOG.md:1489 (item a → O39)
O43	MORTA	-	2026-09-25	app/docs/BACKLOG.md:1493
O58	VIVA	-	2026-12-06	app/docs/RELATO.md:1942
O96	MORTA	-	2026-09-27	app/docs/BACKLOG.md:1556
O144	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1584
O147	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1585
O151	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1589
O157	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1594
O175	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1614
O199	POUSADA	447bb013a	2026-11-16	app/docs/BACKLOG.md:1638
O202	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1641
O204	POUSADA	d2cf66065	2026-12-07	app/docs/BACKLOG.md:1643
O213	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1649
O243	VIVA	-	2026-12-06	app/docs/PROMPTS.md:3611
PORTA-CELULA-EDITADA	MORTA	-	2026-10-23	app/docs/BACKLOG.md:1687
INTERVALO-DECLARADO	VIVA	-	2026-11-18	app/docs/BACKLOG.md:1688, app/docs/PROMPTS.md:2537
REGEN-EXPORTADA-SEM-EFEITO	MORTA	-	2026-10-25	app/docs/BACKLOG.md:1697
INTERMITENTE-BATIDA-SOLTA	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1711
INTERMITENTE-K-FORA-DO-DNA	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1712, app/docs/PROMPTS.md:2410
INTERMITENTE-CONVOCACAO-CADASTRO	VIVA	-	2026-11-19	app/docs/BACKLOG.md:1713
O269	MORTA	-	2026-10-19	app/docs/PROMPTS.md:1286
O270	MORTA	-	2026-10-13	app/docs/BACKLOG.md:1740
O271	POUSADA	7ea7d4028	2026-12-07	app/docs/BACKLOG.md:1741
O273	POUSADA	d9a32f552	2026-12-07	app/docs/BACKLOG.md:1743
O275	VIVA	-	2026-11-20	app/docs/RELATO.md:7611
O277	VIVA	-	2026-11-20	app/docs/RELATO.md:5683, app/docs/RELATO.md:5646
O281	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1752
O282	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1753
O314	MORTA	-	2026-10-18	app/docs/BACKLOG.md:1785
CARIMBO-POR-ORIGEM	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1789, app/docs/PROMPTS.md:2410
EMPATES-SEM-VIGENCIA	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1792, app/docs/PROMPTS.md:2410
EXPIRA-EM-ANDA-COM-HOJE	MORTA	-	2026-10-18	app/docs/BACKLOG.md:1794
FIO-MORTO-NASCE-NO-DIA-21	MORTA	-	2026-10-18	app/docs/BACKLOG.md:1796
GRAVADO-NAO-CARIMBA-A-REGUA	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1815, app/docs/PROMPTS.md:2410
ESCREVER-CORTA-PAUTA-EM-SILENCIO	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1821
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1829
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1830
PERCENTUAL-DO-NOTURNO-SEM-LEITOR	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1831
JANELA-DO-NOTURNO-CRAVADA	VIVA	-	2026-11-20	app/docs/RELATO.md:5693, app/docs/RELATO.md:5646
EXCEDENTE-IGNORA-O-SINDICATO	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1833
TOLERANCIA-SEM-LEITOR	VIVA	-	2026-12-11	5ef852250
INTERVALO-MINIMO-SEM-LEITOR	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1835
TETO-SEMANAL-12X36-INEXISTENTE	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1836
RUBRICA-DE-PRONTIDAO-INEXISTENTE	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1837
FURO-APURADO-FALSE-EM-VEZ-DE-NONE	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1838
TRES-GRAFIAS-DE-HOJE-MENOS-UM	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1839
BO-HE-RECUSAR-LOTE-500	VIVA	-	2026-11-20	app/docs/RELATO.md:5667, app/docs/RELATO.md:5646
SEM-CELULA-11-DEVE-TER-CELULA	POUSADA	a391c6e4e	2026-10-25	app/docs/BACKLOG.md:1850
ORIGEM-DISPUTA-S84-RETRO	MORTA	-	2026-10-25	app/docs/BACKLOG.md:1856
FALTA-EM-FOLGA-VIRA-NUNCA-BATEU	MORTA	-	2026-10-25	app/docs/BACKLOG.md:1861
SILENCIO-SEM-PRAZO	MORTA	-	2026-10-26	app/docs/BACKLOG.md:1890
HE100-SEM-PREVISTO-SOZINHA	MORTA	-	2026-10-27	app/docs/BACKLOG.md:1891
PERIODO-RELER-SEM-CHAMADOR	MORTA	-	2026-10-27	app/docs/BACKLOG.md:1896
ESMERIL-EXIGE-MEMOS-NO-TRY	MORTA	-	2026-10-27	app/docs/BACKLOG.md:1899
LAUDO-col33-0310	VIVA	-	2026-11-20	app/docs/RELATO.md:5732, app/docs/RELATO.md:5646
PRACA-TOLERANCIA-SEM-LEITOR	MORTA	-	2026-10-26	app/docs/BACKLOG.md:1940
RBAC-ESCRITA-POR-PAPEL	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1959
TOAST-CORRIDA-2O-POST	MORTA	-	2026-11-04	app/docs/BACKLOG.md:1970
PEP-REENTRADA-FILA	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2055
EFEITO-NONE-UM-LEITOR	VIVA	-	2026-11-20	app/docs/RELATO.md:5821, app/docs/RELATO.md:5646
SNC2-FILA	MORTA	-	2026-11-05	app/docs/BACKLOG.md:2080
H12H06-SEPARA-E-CRONTAB	MORTA	-	2026-11-05	app/docs/BACKLOG.md:2091
DIA-SEM-TRABALHO-PORTA	VIVA	-	2026-11-20	app/docs/RELATO.md:5659, app/docs/RELATO.md:5646
[nome]-NAO-DESFAZ-O-PAPEL	POUSADA	94bb5c8f4	2026-11-18	app/docs/BACKLOG.md:2833
ESCALA-NAO-DESCREVE	POUSADA	315a4a194	2026-12-05	app/docs/PROMPTS.md:3533
AUSENCIA-UMA-VIGENTE	VIVA	-	[nao verificado]	[nao verificado]
PAINEL-SITUACIONAL-UM-MONTADOR	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2261
ESMERIL-SEM-INSTANTE	POUSADA	db5560789	2026-11-06	19aeede11, app/docs/BACKLOG.md:2267 (fatia 1)
ESMERIL-SEM-BORDA	VIVA	-	[nao verificado]	[nao verificado]
ESMERIL-SEM-DIAS-PREVISTOS	VIVA	-	[nao verificado]	[nao verificado]
V2-BUGS-DO-MOTOR	POUSADA	8ba232561	2026-11-07	ffbda473e, app/docs/BACKLOG.md:2272 (pouso do item 2)
LOTE-VALIDAR-VIRA-JOB	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2276
HJ-090	POUSADA	149d43e86	2026-11-14	0a567a225, app/docs/BACKLOG.md:2284
FRAC5	ABSORVIDA	FRAC5-MINIMO-5	2026-11-14	app/docs/BACKLOG.md:794 (transferência da cura)
JUSTIFICATIVA-PAGA-O-PERIODO	VIVA	-	2026-11-19	app/docs/RELATO.md:6469
HOLERITE-ZIP-MATRICULA	POUSADA	052418abf	2026-12-10	app/docs/PROMPTS.md:3649, app/docs/BACKLOG.md:2523
BO-0611-05	POUSADA	fb9269ea9	2026-11-24	18826e297, app/docs/BACKLOG.md:2570
DECLARADO-X-GRAVADO	VIVA	-	2026-11-18	app/docs/PROMPTS.md:2579
RAIA-INTERVALO-1811-1650	VIVA	-	2026-11-18	app/docs/PROMPTS.md:2569
BATIDA-ID-DO-CLIQUE	VIVA	-	2026-11-11	app/docs/BACKLOG.md:2672
ADMIN-FECHA-SEM-MOTIVO	VIVA	-	2026-11-11	app/docs/BACKLOG.md:2684
G3G4-ESTRUTURA-RESIDUO	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2761
C6-IDENTITY-MAP	MORTA	-	2026-11-05	app/docs/PROMPTS.md:1864
FUROS-EMPRESA-TIMEOUT	MORTA	-	2026-11-04	app/docs/BACKLOG.md:2783
```

- `HOLERITE-ZIP-MATRICULA` contradiz BACKLOG:2523, que mantém `ABERTA`. [052418abf, app/docs/BACKLOG.md:2523]
- `HJ-090` contradiz BACKLOG:2284, que mantém `ABERTA`. [149d43e86, app/docs/BACKLOG.md:2284]
- `[nome]-NAO-DESFAZ-O-PAPEL` contradiz BACKLOG:2833, que mantém a obra em construção com pouso pendente. [94bb5c8f4, app/docs/BACKLOG.md:2833]
- `BO-0611-05` contradiz BACKLOG:2570 para o escopo sem GPS. O aval separou os casos de desligado e férias. [fb9269ea9, app/docs/BACKLOG.md:2570, app/docs/PROMPTS.md:2066]
- `ESMERIL-SEM-INSTANTE` contradiz BACKLOG:2267 quanto à fatia 1, que já pousou. [19aeede11, app/docs/BACKLOG.md:2267]
- `V2-BUGS-DO-MOTOR` tem pouso parcial. O BACKLOG registra o item 2 no ar e os itens 1, 3, 4 e 5 abertos. [ffbda473e, app/docs/BACKLOG.md:2272]
- `FRAC5-MINIMO-5`, destino da cura de `FRAC5`, consta apenas no rescaldo histórico, fora da contagem de obras da Grade. O texto pousou sob `FRAC5-TEXTO`. [app/docs/BACKLOG.md:794, app/docs/GRADE-MESTRA.md:1808, app/docs/GRADE-MESTRA.md:1816, 14b61c124]

Conferido: **118 linhas de dados**, cinco colunas por linha e a mesma ordem do anexo. [x_ids.tsv:2–119]

## 11/12 16:36 · sessao 730813a7f7da · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: conferir a marca NO AR do wrapper | onde: app/docs/GRADE-MESTRA.md:334

VIVA 22 · POUSADA 10 · ABSORVIDA 2 · RENOMEADA 0 · MORTA 84 · **Total 118** — contagem do TSV sobre `x_ids.tsv:2–119`.

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
CICLO-C-CEL-TEMPLATE	VIVA	-	2026-11-11	app/docs/BACKLOG.md:2790
EFEITO-SEM-FALLBACK-CATALOGO	VIVA	-	2026-11-12	app/docs/BACKLOG.md:2792
TRANCA-VIVAS-08-FILA	VIVA	-	2026-11-12	app/docs/BACKLOG.md:2808
SETNULL-ORFA-DNA	VIVA	-	2026-11-13	app/docs/BACKLOG.md:2812
EMPRESAS-EM-OPERACAO-LE-CADASTRO	VIVA	-	2026-11-17	app/docs/BACKLOG.md:2502
ORACULO-E6-43-DEFEITOS	VIVA	-	2026-12-11	02f3034b2
DESLIGADOS-RETIDOS-UNIVERSO	VIVA	-	2026-12-03	a1835862a
RAIA-PREPARACAO	VIVA	-	2026-11-13	app/docs/BACKLOG.md:802
BO-[nome]-1311-ROTEIRO	VIVA	-	2026-11-30	app/docs/BACKLOG.md:803
SELOS-CANON-I1	POUSADA	3803e6623	2026-11-09	3803e6623
SELOS-CANON-I3	MORTA	-	2026-11-09	app/docs/PROMPTS.md:2025
SELOS-CANON-I2	MORTA	-	2026-11-08	app/docs/BACKLOG.md:813
ADR-NAS-LEIS	MORTA	-	2026-10-27	app/docs/BACKLOG.md:820
LAUDO-[nome]-COL94-1610	MORTA	-	2026-10-27	app/docs/PROMPTS.md:1549
SOMBRA-X-PROD-COL988-124639	MORTA	-	2026-10-28	app/docs/BACKLOG.md:872
SOMBRA-NAO-CABE-ANTES-DO-VIZINHO	MORTA	-	2026-10-28	app/docs/BACKLOG.md:874
ODOMETRO-DE-REGRAS	MORTA	-	2026-10-31	app/docs/BACKLOG.md:962
TRAVA-MENOS-FILA	VIVA	-	2026-11-11	app/docs/BACKLOG.md:3284
TRAVA-COBERTURA	MORTA	-	2026-10-31	4af418e12
ADR-0003-CELULA-TRES-NATUREZAS	MORTA	-	2026-10-31	app/docs/PROMPTS.md:1747
PADRAO-DE-CIMA	VIVA	-	2026-11-15	app/docs/BACKLOG.md:970
LEI-AKITA-RESIDUO	MORTA	-	2026-10-31	app/docs/BACKLOG.md:972
FASE-CONFLITANTE-VINCULO-DO-DIA	MORTA	-	2026-11-01	app/docs/BACKLOG.md:979
CONTENCAO-QUE-MORDE-V2	MORTA	-	2026-11-01	app/docs/PROMPTS.md:1806
E3-GRADE-POR-TURNO-MEDIR	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1075
RELATO-ESCRITOR-FORA-DO-FLOCK	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1084
E4-S4-ENCERRADOS	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1087
CODS-ORFAO14H-SEM-GATILHO	MORTA	-	2026-11-02	app/docs/BACKLOG.md:1097
ENCADEADO-0111-SEM-CARIMBO	MORTA	-	2026-11-02	app/docs/BACKLOG.md:1098
DEPLOY-RELOAD-RESIDUOS	MORTA	-	2026-11-04	app/docs/BACKLOG.md:1100
REVERSAO-PELA-PORTA	MORTA	-	2026-11-02	app/docs/BACKLOG.md:1106
CODEX-LICOES	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1113
SELO-SETUP-COPIADO-DE-FREEZE	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1130
HX-AUTOR-MUDO-REGEX	VIVA	-	[nao verificado]	[nao verificado]
FIO-ESTADO-LE-O-ALCANCE	MORTA	-	2026-10-31	e3fc551ac + app/docs/BACKLOG.md:1135
ALERTA-DESCARTES-DO-CODEX	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1153
CODEX-ESCREVE-RED-WRAPPER	ABSORVIDA	CCM-OPCAO-A	2026-11-27	app/docs/BACKLOG.md:1154
FIO-DO-ADMIN-NO-ESTADO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1156
VETO-VIGIA-NO-PLACAR	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1160
TESTES-QUE-NAO-PROVAM-[nome]	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1162
TESTE-DESLIGADO-C2-VACUO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1167
SELO-CARIMBO-VIRADA	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1171
CAL-PALAVRA-BANDAID	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1180
CAL-TESTE-HOJE-SEM-PREVISTO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1184
DISJUNTOR-E-CLEAR-RAPIDO	MORTA	-	2026-10-30	48958eea7 + app/docs/RELATO-ARQUIVO.md:48295
SUITE-POR-IMPACTO	POUSADA	08928f59b	2026-12-05	08928f59b + 6d8513b8d
CODEX-CONTEXTO-DA-CASA	VIVA	-	2026-11-15	app/docs/BACKLOG.md:1190
CODEX-ASTRA-NA-VOLTA-FINAL	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1191
CODEX-SONDA-LEITURA	POUSADA	2cc71cc8a	2026-10-29	2cc71cc8a + app/docs/RELATO-ARQUIVO.md:49045
CODEX-PADRAO-PRO	POUSADA	2cc71cc8a	2026-10-29	2cc71cc8a + app/docs/RELATO-ARQUIVO.md:49045
MAIS-CODEX-PLACAR	MORTA	-	2026-10-29	app/docs/PROMPTS.md:1640
ESPERA-SEM-TURNO	POUSADA	bdcad6193	2026-10-29	bdcad6193 + app/docs/BACKLOG.md:1197
CODEX-RETORNO-0511	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1204
SELO-DIA-PELO-SIGNIFICADO	ABSORVIDA	JUIZ-DO-PAR-GRUPO-1	2026-10-29	app/docs/BACKLOG.md:1206 + app/docs/BACKLOG.md:945
PUBLICA-NO-EVENTO	POUSADA	8ea0a691d	2026-10-29	8ea0a691d + app/docs/RELATO-ARQUIVO.md:49085
RELATO-ETAPAS-DO-CUSTO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1217
GATE-EXPORT-10	MORTA	-	2026-10-22	app/docs/BACKLOG.md:1246
FILA-FORA-DO-BLOCO-QUE-O-HOOK-LE	MORTA	-	2026-10-21	app/docs/BACKLOG.md:1247
~~PROVA-DOMINIO~~	MORTA	-	2026-09-28	app/docs/BACKLOG.md:1268
O98	VIVA	-	2026-12-04	app/docs/PROMPTS.md:3509
SUITE-DO-NUCLEO-ENTRA-NA-REGUA	MORTA	-	2026-10-04	cb84a4ac2
SOMBRA_BLOCO_NA_JANELA-SEM-LEITOR	MORTA	-	2026-10-22	app/docs/BACKLOG.md:1333
O234	MORTA	-	2026-10-09	app/docs/BACKLOG.md:1371
O237	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1373
O240	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1376
O241	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1377
O242	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1378
O226	MORTA	-	2026-10-08	app/docs/BACKLOG.md:1380
O212	MORTA	-	2026-10-08	app/docs/PROMPTS.md:1086
HIGIENE-DE-CONTEXTO	POUSADA	d6cb0c06b	2026-11-20	d6cb0c06b + app/docs/RELATO.md:5915 + app/docs/RELATO.md:5904
O18	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1466
O31	VIVA	-	2026-11-20	app/docs/RELATO.md:5854 + app/docs/RELATO.md:5646
O42	MORTA	-	2026-09-25	app/docs/PROMPTS.md:149
O46	MORTA	-	2026-09-25	app/docs/BACKLOG.md:1496
O55	MORTA	-	2026-09-26	app/docs/BACKLOG.md:1509
O57	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1511
O64	MORTA	-	2026-09-26	app/docs/BACKLOG.md:1530
O75	MORTA	-	2026-09-27	app/docs/BACKLOG.md:1546
O79	MORTA	-	2026-09-27	app/docs/BACKLOG.md:1550
O91	MORTA	-	2026-09-27	c5337c0fa + app/docs/BACKLOG.md:1560
O82	MORTA	-	2026-09-27	fb20381f5 + app/docs/BACKLOG.md:1566
O132	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1569
O133	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1570
O137	POUSADA	aa6d4ba7c	2026-12-07	aa6d4ba7c + app/docs/BACKLOG.md:1574
O138	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1576
O150	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1588
O153	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1597
O165	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1603
O173	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1612
O174	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1613
O176	VIVA	-	2026-11-20	app/docs/PROMPTS.md:2698
O187	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1626
O188	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1627
O192	VIVA	-	2026-12-07	app/docs/RELATO.md:1075
O196	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1635
O203	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1642
O205	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1644
O230	POUSADA	e38d4039b	2026-10-23	e38d4039b + app/docs/PROMPTS.md:1366
O233	MORTA	-	2026-10-09	app/docs/BACKLOG.md:1656
RELATO-CURTO-SELO	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1659
O244	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1660
O245	MORTA	-	2026-10-28	app/docs/BACKLOG.md:927
HAIKU-CELULA-E-FOLGA	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1715
PORTAO-FATURAMENTO-A1	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1722
PORTAO-FATURAMENTO-RESTO	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1723
SOMBRA-SH-PROSA-DA-LAVRA	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1724
VIGIA-FIO-BEST-EFFORT-TIPO-MARCO	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1730
O279	VIVA	-	2026-11-18	app/docs/PROMPTS.md:2514
O283	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1754
O285	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1756
O293	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1764
O294	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1765
O296	VIVA	-	2026-11-20	app/docs/RELATO.md:5917 + app/docs/RELATO.md:5904
O297	POUSADA	5fdb03e50	2026-10-24	5fdb03e50 + app/docs/RELATO-ARQUIVO.md:50628
O298	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1769
O299	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1770
O301	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1772
O302	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1773
```

- `CODEX-ESCREVE-RED-WRAPPER` consta como NO AR em `app/docs/GRADE-MESTRA.md:334`. Pouso do ID no anexo [nao verificado]. O destino `CCM-OPCAO-A`, citado em `app/docs/BACKLOG.md:1154`, está ausente como ID da grade.
- `SUITE-POR-IMPACTO` (`08928f59b`) contradiz BACKLOG:1188, que registra a reabertura em 04/12 e o congelamento em 05/12.
- `CODEX-SONDA-LEITURA` e `CODEX-PADRAO-PRO` (`2cc71cc8a`) contradizem BACKLOG:1194 e BACKLOG:1195, que ainda registram ambas em construção.
- `PUBLICA-NO-EVENTO` (`8ea0a691d`) contradiz BACKLOG:1210, que ainda mostra a parte 1 em construção.
- `ESPERA-SEM-TURNO` pousou nos itens 1 e selo (`bdcad6193`). O item 3 segue na fila em `app/docs/BACKLOG.md:1197`.
- `HIGIENE-DE-CONTEXTO` teve pouso parcial (`d6cb0c06b`). O item 5 segue pendente em `app/docs/BACKLOG.md:1436`.
- `O230` teve o pouso 1 (`e38d4039b`). O pouso 2 segue pendente em `app/docs/BACKLOG.md:1654`.
- `O297` teve pouso de complemento (`5fdb03e50`). O vigia segue registrado em `app/docs/BACKLOG.md:1768`.

Conferência final do TSV contra `x_ids.tsv:2–119` — **exatamente 118 linhas de dados**, na ordem do anexo.

## 11/12 16:35 · sessao 0f5851a43112 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: conferir as divergencias da grade contra os hashes e destinos citados | onde: app/docs/GRADE-MESTRA.md:39

VIVA 25 · POUSADA 28 · ABSORVIDA 5 · RENOMEADA 0 · MORTA 60 · total 118 (x_ids.tsv:2, x_ids.tsv:119; r.md:7, r.md:124).

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
PERGUNTA-SEM-SELO	POUSADA	2359b756d	2026-11-08	PROMPTS:1991, classe [5], contradiz BACKLOG:814
JUIZ-DO-PAR-DUAS-ENTRADAS	MORTA	-	2026-10-29	BACKLOG:908
COBERTURA-PARCIAL-UM-JUIZ	POUSADA	97bcb01c3	2026-12-07	RELATO:968 e RELATO:964, contradiz BACKLOG:918
FIO-LE-O-JUIZ	POUSADA	7c9e4c274	2026-10-28	BACKLOG:926 (complemento de FECHAR-PERGUNTA-A-PREMISSA)
CXR-TELA-LE-O-MOTOR	POUSADA	94d41ea56	2026-11-08	94d41ea56
C6-TETO-MARCO-PENDENTE	MORTA	-	2026-10-30	BACKLOG:951
PASSIVO-VALIDADO-K6	MORTA	-	2026-10-30	BACKLOG:952
PROGRAMA-CELULA-E-O-DIA	POUSADA	7da04cc63	2026-10-30	7da04cc63, item 5, contradiz BACKLOG:954
GRADE-FOLGA-JUIZ	POUSADA	6f583cbc2	2026-11-01	6f583cbc2, contradiz BACKLOG:978
A2-RAISE-NO-FUROS	MORTA	-	2026-11-02	BACKLOG:1017
O261-E-F5C-PERGUNTA-SEM-ACAO-POSSIVEL	VIVA	-	2026-11-20	RELATO:5714 e RELATO:5646
E1-PERGUNTA-AO-DP-CONTADOR	MORTA	-	2026-10-31	BACKLOG:1032
V-FASE-AS-OF-CADASTRO-SEM-LINHA	MORTA	-	2026-10-31	BACKLOG:1037
BUG-ENC-CELULAS-FORMA	POUSADA	7825fec5b	2026-11-25	RELATO:4603 e RELATO:4602
MODO-COMUM-OUT-DO-LOTE	POUSADA	fc62165a2	2026-11-05	BACKLOG:1095
BACKFILL-UNICO	MORTA	-	2026-11-04	PROMPTS:1831
ISENTO-PONTO-JUIZ-REGISTRADO	MORTA	-	2026-11-02	BACKLOG:1104
RESPONDIDA-SEM-TEXTO-DUAS-COPIAS	MORTA	-	2026-10-30	BACKLOG:1137
DIA-DA-PERGUNTA-E-O-TURNO	ABSORVIDA	O261	2026-10-30	BACKLOG:1175
O261-VETO-NA-PORTA	POUSADA	af811fe3c	2026-10-30	BACKLOG:1176 (pouso A, complemento de O261)
EXPIRACAO-DA-ABERTA-COPIA-ANTIGA	POUSADA	20fc5accd	2026-12-07	BACKLOG:1226
JUIZ-PERGUNTA-VIVA-MUDA-SEM-FATO	POUSADA	4be784ffb	2026-10-28	BACKLOG:1227
JUIZ-DE-DONO-DO-DIA	VIVA	-	2026-11-20	PROMPTS:2698
VINCULO-LINHA-DO-TEMPO	VIVA	-	2026-11-20	RELATO:5346
O-DIA-PAGO	MORTA	-	2026-09-30	PROMPTS:283
PLACAR-ESTRUTURAL	VIVA	-	2026-12-04	PROMPTS:3477
L111-ORFAOS-DO-MOTOR	MORTA	-	2026-10-15	BACKLOG:1332
O219	POUSADA	374b77123	2026-12-07	BACKLOG:1366
O228	POUSADA	31fce87c5	2026-12-07	BACKLOG:1370
O218	POUSADA	1b6d5d029	2026-12-07	BACKLOG:1383, contradiz BACKLOG:1383
O221	POUSADA	52bfc524b	2026-12-07	BACKLOG:1384
O129	MORTA	-	2026-10-03	BACKLOG:1389
O117	MORTA	-	2026-10-02	626186b16
O105	MORTA	-	2026-09-30	BACKLOG:1415
O44	POUSADA	70d159b9d	2026-12-07	BACKLOG:1494
O54	VIVA	-	2026-12-06	PROMPTS:3611
O95	VIVA	-	2026-12-07	BACKLOG:1555
O92	MORTA	-	2026-10-03	BACKLOG:1559
O136	MORTA	-	2026-10-03	BACKLOG:1573
CHAMADO-EM-RAIA	POUSADA	23450e7e9	2026-10-08	c28d1c15b, contradiz BACKLOG:1578
DOSSIES-DAS-CELULAS	MORTA	-	2026-10-03	PROMPTS:521
O142	VIVA	-	2026-12-07	BACKLOG:1582
O177	MORTA	-	2026-10-04	BACKLOG:1616
O178	MORTA	-	2026-10-04	BACKLOG:1617
O179	MORTA	-	2026-10-04	BACKLOG:1618
O180	MORTA	-	2026-10-04	BACKLOG:1619
O183	MORTA	-	2026-10-04	BACKLOG:1622
O229	MORTA	-	2026-10-08	BACKLOG:1650
O216	MORTA	-	2026-10-08	PROMPTS:1086
SOBRA-NA-BORDA-O-QUE-FICOU	MORTA	-	2026-10-15	BACKLOG:1677
ATA-NAO-DISPENSA-JUSTIFICADA	POUSADA	44e268a89	2026-10-23	da54d3a3e
CONCORDE-PREVISTO-ZERO	MORTA	-	2026-10-23	BACKLOG:1702
ESPELHO-VERDADE-REMEDIDO	MORTA	-	2026-10-24	PROMPTS:1405
C5-LISTA-DE-FROTA	ABSORVIDA	BUG-FERIADO	2026-10-24	BACKLOG:1714
FERIADO-DIA-CHAVE	MORTA	-	2026-10-24	BACKLOG:1717
LISTA-POR-COMPETENCIA	ABSORVIDA	ESCALA-CERTA-DETERMINISTICA	2026-10-24	BACKLOG:1719
REGUA-DO-PERIODO-COMPLEMENTO-19-10	ABSORVIDA	REGUA-DO-PERIODO	2026-11-30	BACKLOG:1819
O327	VIVA	-	2026-11-26	RELATO:4408
RETIFICACAO-DA-10-8069-PRIMEIRO	MORTA	-	2026-10-22	BACKLOG:1852
REABRIR-PERGUNTA-A-PREMISSA	POUSADA	bdfad18fe	2026-10-31	PROMPTS:1705, BACKLOG:1872
LOTE-VAZA-ENTRE-COLABS	MORTA	-	2026-10-27	BACKLOG:1895
PASSADO-SEM-MARCOS-SEM-TETO	MORTA	-	2026-10-27	BACKLOG:1907
LEGADO-51-ACESAS	MORTA	-	2026-10-27	BACKLOG:1910
DIA-DA-BATIDA-JUIZ-UNICO	POUSADA	1bed50241	2026-12-10	3a19d37ec
PERGUNTA-DO-DIA-EM-CURSO	POUSADA	165fee20c	2026-10-27	165fee20c, contradiz BACKLOG:1919
R1-ESTRUTURA-91	VIVA	-	2026-12-04	RELATO:2509
BATERIA-QUEIXAS-ADMIN	MORTA	-	2026-11-05	PROMPTS:1863
TIPO-NA-FONTE	POUSADA	4533b5ae6	2026-12-10	RELATO:1354 e PROMPTS:3649, item 1, contradiz BACKLOG:2100
MOTOR-LE-O-TURNO	VIVA	-	2026-12-10	RELATO:1313 e RELATO:1298
FIO-E0-V4-E1-ENTRADAS	VIVA	-	2026-11-15	BACKLOG:2528
FIO-E0-V4-E4-ESCRITORES	MORTA	-	2026-11-09	PROMPTS:2034
PRE-MAPA-E4D	VIVA	-	2026-11-19	PROMPTS:2633
ESPURIAS-PRE-MAPA	VIVA	-	2026-11-18	83c40f4b1
RAIZ-DA-DISPUTA	VIVA	-	2026-12-06	RELATO:1678
LAVRA-PREMATURA-CONCORDE	MORTA	-	2026-11-10	PROMPTS:2044
RETRATO-POR-EVENTO	MORTA	-	2026-11-09	PROMPTS:2025
JV1-MERGE-FILA	VIVA	-	[nao verificado]	[nao verificado]
O168	VIVA	-	2026-12-07	BACKLOG:1606
O169	VIVA	-	2026-12-07	BACKLOG:1608
FIO-E0-V4-E3-LEITORES	VIVA	-	2026-11-30	BACKLOG:2542 (absorção por 90f3fa66b, ID destino [nao verificado])
E3-CADASTRO-ADMIN	VIVA	-	2026-11-11	BACKLOG:2548
E3-ENTRADA-ORFA-SEM-TURNO	VIVA	-	2026-11-17	BACKLOG:2727
CADEIA-DO-CONTRATO-20	POUSADA	a0311aab1	2026-12-10	PROMPTS:3658, p4, contradiz BACKLOG:2101
FERIADO-ESCALA	ABSORVIDA	FERIADO-USA-A-LEI-DE-1609	2026-11-15	PROMPTS:2327, BACKLOG:736
HJ-092	VIVA	-	2026-11-13	PROMPTS:2239
LANCAR-AUSENCIA-AFASTA-DESLIGADO	VIVA	-	2026-11-13	BACKLOG:808
PILHA-DA-BATIDA-RECALCULO-INLINE	MORTA	-	2026-10-28	BACKLOG:816
O-BITEMPORAL-2	MORTA	-	2026-10-27	BACKLOG:821
IA-DOMINIO-POR-FERRAMENTA	MORTA	-	2026-10-27	PROMPTS:1546
REJULGAR-COMP10-4-REVERTIDOS	MORTA	-	2026-10-28	b9f2bb564
TROCA-DE-POSTO-SEM-VINCULO	VIVA	-	2026-11-16	PROMPTS:2389
LAVRAR-HE-PENDENTE-ESCALA	POUSADA	95544d221	2026-11-04	95544d221
N1-ALIMENTACAO-UNICA	POUSADA	e44d7efad	2026-11-13	PROMPTS:2241, contradiz BACKLOG:906
BO-ADMIN-2710	MORTA	-	2026-10-27	PROMPTS:1553
TRILHA-DO-VINCULO-MENTE	POUSADA	ec00263bb	2026-10-28	BACKLOG:910
REGISTRADO-NAO-E-VIVO	POUSADA	475318fa9	2026-10-27	BACKLOG:912
SILENCIO-VENCIDO-VOLTA	VIVA	-	2026-11-15	BACKLOG:915
FECHAR3-SOBREVIVENTE-NO-RECONCILIAR	MORTA	-	2026-10-28	BACKLOG:929
V-FASE-AS-OF-TRANSFERIDO	MORTA	-	2026-10-31	BACKLOG:1034
V-FASE-AS-OF-PARIDADE-UNIVERSO	MORTA	-	2026-10-31	BACKLOG:1035
V-FASE-AS-OF-CUSTO	MORTA	-	2026-10-31	BACKLOG:1036
DEGRAU-HE-100-CADASTRO	MORTA	-	2026-10-31	BACKLOG:1038
V-FASE-AS-OF-SEM-CELULA	MORTA	-	2026-10-31	BACKLOG:1039
V-FASE-AS-OF-ATRASO	MORTA	-	2026-10-31	BACKLOG:1062
V-FASE-AS-OF-SOBREPOSTA	MORTA	-	2026-10-31	BACKLOG:1064
V-FASE-AS-OF-INTRADIA	MORTA	-	2026-10-31	BACKLOG:1065
PROPOSITOR-JANELA-LONGA	MORTA	-	2026-10-31	BACKLOG:1066
FILA-POR-CAUSA-AS-OF	MORTA	-	2026-10-31	BACKLOG:1067
GRADE-09-PAUTA	MORTA	-	2026-10-31	BACKLOG:1089
NOREVERSE-UI-NO-CORE	POUSADA	499b250b5	2026-11-02	499b250b5, contradiz BACKLOG:1102
ISENTO-FLAG-ATEMPORAL	MORTA	-	2026-11-02	BACKLOG:1105
GRADE-FOLGA-C5	MORTA	-	2026-10-31	BACKLOG:1119
GRADE-FOLGA-GERADOR	MORTA	-	2026-11-01	PROMPTS:1800
P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO	MORTA	-	2026-10-30	BACKLOG:1134
PERGUNTA-VIVA-LOGA-PREVISTO-COMO-FALHA	VIVA	-	2026-11-17	BACKLOG:1138
JUIZ-UNICO-DA-ANCORA	MORTA	-	2026-10-30	BACKLOG:1149
BO-[nome]-DESTRAVA	MORTA	-	2026-10-30	BACKLOG:1152
FIO-DO-ADMIN-LAVRA-VELHA	MORTA	-	2026-10-30	BACKLOG:1157
```

- **NO AR na grade, pouso [nao verificado] no anexo** — JUIZ-DO-PAR-DUAS-ENTRADAS, PASSIVO-VALIDADO-K6 e RESPONDIDA-SEM-TEXTO-DUAS-COPIAS (GRADE-MESTRA:39, GRADE-MESTRA:44, GRADE-MESTRA:55). [nao verificado]
- **NO AR na grade, pouso [nao verificado] no anexo** — O142, O177 e PASSADO-SEM-MARCOS-SEM-TETO (GRADE-MESTRA:79, GRADE-MESTRA:80, GRADE-MESTRA:99). [nao verificado]
- **NO AR na grade, pouso literal [nao verificado] no anexo** — FIO-E0-V4-E1-ENTRADAS e O168. Os assuntos trazem `FIO-E0-V4-E1` em `a5df8ed58` e `O168-JUIZ-DO-VEREDITO` em `d33c0a899` (GRADE-MESTRA:107, GRADE-MESTRA:120).
- **NO AR na grade, pouso [nao verificado] no anexo** — PRE-MAPA-E4D e ESPURIAS-PRE-MAPA têm leitura e registro fechados em `aaa4daf76` (GRADE-MESTRA:109, GRADE-MESTRA:110).
- **Pouso com BACKLOG aberto** — PERGUNTA-SEM-SELO, COBERTURA-PARCIAL-UM-JUIZ, PROGRAMA-CELULA-E-O-DIA, GRADE-FOLGA-JUIZ e O218 (BACKLOG:814, BACKLOG:918, BACKLOG:954, BACKLOG:978, BACKLOG:1383). [nao verificado]
- **Pouso com BACKLOG aberto** — CHAMADO-EM-RAIA, PERGUNTA-DO-DIA-EM-CURSO, TIPO-NA-FONTE, CADEIA-DO-CONTRATO-20, N1-ALIMENTACAO-UNICA e NOREVERSE-UI-NO-CORE (BACKLOG:1578, BACKLOG:1919, BACKLOG:2100, BACKLOG:2101, BACKLOG:906, BACKLOG:1102). [nao verificado]
- **Destinos ausentes como IDs na grade** — O261, BUG-FERIADO, ESCALA-CERTA-DETERMINISTICA, REGUA-DO-PERIODO, FERIADO-USA-A-LEI-DE-1609 e FECHAR-PERGUNTA-A-PREMISSA (GRADE-MESTRA.json:2, BACKLOG:1175, BACKLOG:1714, BACKLOG:1719, BACKLOG:1819, BACKLOG:736, BACKLOG:926).

Conferido: o TSV tem exatamente **118 linhas de dados**, na ordem do anexo (r.md:7, r.md:124; x_ids.tsv:2, x_ids.tsv:119).

## 11/12 16:29 · sessao b30720266eff · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Implementei a trava no cadastro e a lista do DP. A validação usa a jornada líquida prevista de cada dia de trabalho, mede todas as pausas e respeita `intervalo_indenizavel`. A lista usa o mesmo veredito, mostra uma linha por tipo vigente e oferece o link do wizard para tipos editáveis. [Cadastro](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/models.py:577) · [Lista do DP](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/relatorios/pendencias.py:135)

O [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md) contém o censo de escrita e cron, os casos RED, o comando de CI e dez mutantes aplicáveis. Eles exercitam a supressão da recusa, a retirada da exceção, o uso da jornada bruta, a perda do minuto na mensagem, a omissão da segunda pausa, o apagamento do zero, a dispensa do override sem pausa, a duplicação por vínculo, a perda da precedência da célula geradora e o desconto de uma única pausa no previsto. [Mutantes](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:59)

A comparação isolada reproduziu o mesmo previsto do HEAD em 20.000 entradas. O runner parou no import de `django.core`. RED, persistência e renderização pelo Django seguem **[nao verificado]** para a certificação do Code e do opus. [Evidências](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:28)

## 11/12 16:21 · sessao 38d811066e52 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Entreguei a F11 com a integração de K10 no fechamento e no fio, o veto compartilhado entre HTML e API, a cobrança individual e a conferência do TXT. O relatório reúne os testes da lavra e do D3, 15 labels existentes e 42 diffs de mutação com as asserções esperadas. [Entrega F11](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1) [nao verificado]

Conferi a aplicação dos 42 diffs sobre o HEAD. As sondas em memória reproduziram o truncamento do TXT e a chamada por alias que escapava ao espião anterior. [RED-CERTO](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:12)

O `manage.py` parou ao importar `django.core`. RED por asserção, candidata e queda dos mutantes no CI **[nao verificado]**. A certificação fica com o Code e o opus. [Falha de importação](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/manage.py:11)

## 11/12 16:17 · sessao 41bee9734de6 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: achado | proximo: completar a guarda existente e ligar a lista do DP, com a exceção SDF dependente do cadastro O275 | onde: app/escala/models.py:578

### A. O motor do HEAD já aplica o piso

**Sim.** `MotorBase._intra_minima` lê o previsto do dia e devolve `max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))`. A tabela já devolve 60 acima de 360 minutos. O teste existente fixa uma jornada prevista de 720 minutos com pausa cadastrada de 15 e espera 60. [app/ponto/motor_calculo_v2.py:2058](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/motor_calculo_v2.py:2058), `app/escala/models.py:17`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:126`.

Os 60 são o **mínimo devido** na apuração. O motor desconta a pausa gozada ao calcular o suprimido. Há uma precedência expressa para `PerfilApuracao`: o teste com perfil de 45 minutos espera 45. O diff antigo em `juiz_batida.py` só muda a leitura da pausa declarada, inclusive quando há uma única pausa no horário daquele dia. O código antigo de pauta consultava o piso existente em outro arquivo. `app/ponto/motor_calculo_v2.py:2082`, `app/ponto/motor_calculo_v2.py:3075`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:105`, `b1de69a69:app/ponto/juiz_batida.py:158`, `b1de69a69:app/chamados/services/fabrica_da_celula.py:412`.

### B. TipoEscala, jornada e exceções

- **Cadastro.** `TipoEscala` guarda `hora_inicio`, `hora_fim`, `minutos_jornada`, até dois pares de pausa fixa, `intervalo_modo`, `intervalo_duracao_min` e `intervalo_indenizavel`, que é `False` por padrão. O comentário da flag cita a previsão de indenização do art. 59-A para 12x36. O wizard recebe as janelas e a duração, mas hoje não recebe a flag de indenização. `app/escala/models.py:24`, `app/escala/models.py:49`, `app/escala/models.py:94`, `app/escala/models.py:106`, `app/escala/views_wizard.py:18`.
- **Jornada diária.** A função que o motor usa é `minutos_previstos_do_dia(colab, data, ...)`. Ela resolve vínculo e dia de trabalho, lê os marcos e desconta as pausas do dia. Em modo duração, o previsto atual vem sem o desconto de `intervalo_duracao_min`. O campo `minutos_jornada` tem uma derivação própria na criação de alguns tipos e pode divergir do previsto diário. Para validar um tipo ainda sem vínculo, a proposta é extrair e compartilhar o núcleo da conta já existente, alimentado por `TipoEscala.marcos_do_dia` e `pausas_do_dia`, preservando a semântica atual do previsto. `app/ponto/motor_calculo_v2.py:1375`, `app/escala/utils.py:2391`, `app/escala/utils.py:2421`, `app/escala/utils.py:2452`, `app/escala/utils.py:2466`, `app/escala/services/cadastro_tipo.py:271`.
- **W6x1 e horários por dia.** Sim, vale por dia de trabalho. `horarios_por_dia` substitui os marcos do dia da semana, inclusive a pausa. A guarda já chama o juiz para cada override, mas usa a duração bruta, aceita `intervalo=None` sem julgar o piso e, no horário padrão fixo, só mede a primeira pausa. A lista e a recusa precisam compartilhar a mesma leitura da jornada e da pausa declarada. `app/escala/models.py:200`, `app/escala/models.py:281`, `app/escala/models.py:326`, `app/escala/models.py:593`, `app/escala/models.py:607`, `app/escala/models.py:667`.
- **SDF.** O HEAD tem dias fixos da semana e `trabalha_em_feriado` no **vínculo**. O corte O277 aponta para o cadastro O275 no **tipo**, cujo pouso consta como retido. O comentário “SDF etc.” do motor descreve dias fixos, sem fornecer uma identificação de SDF. A L-031 viva trata de `intervalo_indenizavel`. Ela responde sobre indenização e não identifica SDF. O anexo 1615 já decide a exceção, e o 0912 veda inferi-la por empresa ou texto. Falta o cadastro com leitor para exercer essa exceção no HEAD. `app/escala/models.py:140`, `app/escala/models.py:896`, `app/ponto/motor_calculo_v2.py:2584`, `app/docs/PROMPTS.md:1239`, `app/docs/BACKLOG.md:1745`, `app/docs/LEIS.md:79`, `x_aval_1615.txt:1`, `x_aval_0912.txt:1`.

### C. Escritas e lugar da validação

A porta canônica é **`app/escala/services/cadastro_tipo.py`**. O mapa registra ali `TipoEscala` e `TipoEscalaBloco`, com selo de escrita fora da porta e allowlist vazia. Estes são os caminhos encontrados na cópia. `app/core/portas.py:467`, `app/escala/tests/test_chokepoint_escala_gate.py:27`, `app/escala/tests/test_chokepoint_escala_gate.py:53`.

| Caminho | Escrita identificada |
|---|---|
| Formulário web | Wizard de criação e edição → `wizard_salvar` → `salvar_tipo` → `tipo.save()`. O preview monta o objeto em memória. `app/escala/urls.py:21`, `app/escala/views_wizard.py:98`, `app/escala/views_wizard.py:226`, `app/escala/services/cadastro_tipo.py:309`. |
| Django admin | `ModelForm` e `save_model` → `salvar_tipo_no_admin` → `tipo.save()`. `app/escala/admin.py:7`, `app/escala/services/cadastro_tipo.py:376`. |
| Outras views | Copiar → `copiar_tipo` → `objects.create()`. Excluir no app → `excluir_tipo` → `delete()`. Aceitar a sugestão de folga grava no template por `salvar_tipo`. `app/escala/views.py:144`, `app/escala/views.py:180`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:415`, `app/chamados/services/limbo_folgas.py:74`. |
| Commands e criação programática | `ajustar_escalas_auto` → `aplicar_no_vinculo` → `derivar_tipo`, que salva um tipo novo e copia os blocos. `diff_reclassificar_partido` → `reclassificar_base` → `save(update_fields=['tipo_base'])` no ensaio. `app/escala/management/commands/ajustar_escalas_auto.py:93`, `app/escala/services/escala_auto_executor.py:61`, `app/escala/services/escala_auto_executor.py:101`, `app/escala/services/cadastro_tipo.py:425`, `app/ponto/management/commands/diff_reclassificar_partido.py:253`, `app/escala/services/cadastro_tipo.py:118`. |
| API, serializer, fixture e migração de dados | Na cópia, a API de escala v2 é GET e a v1 retorna 410. A busca não encontrou serializer gravador, fixture de dados ou migração de dados que escreva `TipoEscala`. A migração de intervalo altera o esquema, e o `get_or_create` do importador AEJ está em arquivo `.disabled`. O censo AST tem limites para chamadas indiretas e exclui migrações e testes. `app/api/views.py:856`, `app/api/views.py:886`, `app/escala/migrations/0018_escala_universal_intervalo.py:12`, `app/ponto/legacy/aej_importer.py.disabled:94`, `app/core/censo_escritas.py:43`. |

**Encaixe:** completar `_validar_intervalo_piso_legal`, chamado por `TipoEscala.clean()`. O `save()` já deriva o modo e chama `full_clean()` antes da escrita. A validação do admin e a do `save()` precisam julgar o mesmo modo efetivo, pois o formulário chega primeiro. A tela apresenta a recusa e a lista usa o mesmo veredito. Isso cobre os caminhos de `save()` acima. Escritas em lote, carga crua e SQL escapam desse ponto, portanto os caminhos operacionais seguem pela porta declarada. Pela AKITA 7 e 12, a exceção SDF depende de cadastro com leitor. `app/escala/models.py:347`, `app/escala/models.py:578`, `app/escala/models.py:776`, `app/escala/services/cadastro_tipo.py:376`, `app/core/portas.py:477`, `CLAUDE.md:26`, `CLAUDE.md:37`.

### D. Mensagem

Já há padrão no próprio `TipoEscala`: `ValidationError` informa intervalo declarado, mínimo, jornada e “Art.71 CLT”. `Sindicato.clean()` também associa mensagens com fundamento legal aos campos. Para 6h01, a mensagem deve preservar o minuto, pois o formato atual usa `jornada // 60` e exibiria 6h. Exemplo de recusa: “Jornada prevista de 6h01 com intervalo de 59 min. O mínimo é 60 min (CLT, art. 71).” O wizard já devolve as mensagens da exceção. `app/escala/models.py:597`, `app/core/models.py:76`, `app/escala/views_wizard.py:107`.

### E. Vigência e lista única do DP

`escala_vigente` carrega e pergunta a `vinculo_do_dia`. A geradora da célula prevalece dentro das datas do vínculo. Sem geradora, entram os vínculos que cobrem a data, inclusive encerrados com fim declarado. O desempate é por `ativa` e depois pelo início mais recente. `app/escala/servico_jornada.py:15`, `app/escala/servico_jornada.py:38`, `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:281`.

**Um lugar: Relatórios → Pendências de cadastro.** A tela staff já apresenta motivo e ação corretiva, inclusive ocorrências vindas de outra autoridade de cadastro. Proponho incluir ali uma seção com **uma linha por `TipoEscala.pk`**, dias afetados, minutos declarados e devidos, e link para o wizard quando o tipo for editável. O recorte atual é por colaborador e tem uma triagem de apuração. A seção de escalas deve receber o resultado da guarda compartilhada, pois um cadastro abaixo do piso pode continuar apurável. `app/relatorios/urls.py:38`, `app/relatorios/views_pend.py:54`, `app/relatorios/views_pend.py:75`, `app/relatorios/pendencias.py:120`, `app/templates/relatorios/pendencias_cadastro.html:31`, `app/templates/escala/tipos_lista.html:58`, `app/ponto/motor_calculo_v2.py:2084`.

### F. Primeira linha do contrato da ABRANGÊNCIA

Hoje há `Sindicato` com vigência e campos de cláusula, e `AplicacaoConvencao` ligando sindicato à empresa e à praça. A régua lê a vigência do sindicato. Já existe `Sindicato.intrajornada_minima_min`, inclusive com referência ao art. 611-A, mas o campo está marcado como sem efeito no cálculo. O cadastro único de cláusulas por vigência, com referência pela empresa e pela escala e sobrescrita explícita, é o contrato futuro do anexo 0915. `app/core/models.py:34`, `app/core/models.py:63`, `app/core/models.py:143`, `app/core/regua_cct.py:253`, `app/core/regua_cct.py:72`, `x_aval_0915.txt:1`.

A **primeira linha é documental**: “CLT art. 71 — jornada acima de 6h exige intervalo de ao menos 60 min no cadastro da escala, com as exceções expressas de indenização e SDF.” A linha deve ser registrada no contrato da ABRANGÊNCIA, no item do BACKLOG que o aval indica, com `app/docs/cct/` como endereço previsto. Na cópia, o item existe, o diretório está ausente e a linha do contrato não consta no item. O registro documental cabe no escopo do 1615. A construção do cadastro fica com a ABRANGÊNCIA. `x_aval_1615.txt:1`, `x_aval_0915.txt:1`, `app/docs/BACKLOG.md:1827`, `app/docs/BACKLOG.md:1830`.

### G. Worktree antiga, por arquivo

Referências em `b1de69a69`, no recorte a partir de `f02977b26`. A reutilização é dos casos de cadastro e das autoridades de leitura que eles exercitam. `b1de69a69:app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:136`, `x_aval_1615.txt:1`.

| Arquivo na wt antiga | Destino |
|---|---|
| `app/ponto/juiz_batida.py:136` | Aproveitar o caso de uma pausa única declarada no dia. O diff de leitura fica fora da obra. |
| `app/chamados/services/fabrica_da_celula.py:377` | Sai o enxerto inteiro de emissão, travas, K6 e pauta. Aproveitar a referência ao previsto diário e ao piso em `:391`. |
| `app/chamados/reconciliador.py:1613` | Saem o acionamento por eventos e o tratamento de falhas da pauta por data. |
| `app/pautas/services.py:303` | Saem o reacendimento, o fecho local e o parâmetro de trilha acrescentado em `:423`. |
| `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:31` | Sai a suíte de reacendimento. |
| `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:136` | Reescrever como casos de cadastro e lista: molde 590, pausa fixa válida, override com pausa única e previsto líquido de 360 (`:202`). Saem os testes de emissão, reabertura e entrega (`:281`, `:350`). |
| `app/chamados/tests/test_os6_relogio_memoria.py:656` | Sai o mock da emissão. |
| `app/core/tests/test_medida_turno_do_par.py:353` | Sai a entrada da emissão no censo de leitores. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:202` | Sai o mock da emissão. |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:483` | Sai o mock da emissão. |

### H. Casos RED para a entrega

| Caso | Resultado esperado |
|---|---|
| 8h previstas, pausa 30, sem exceção | Recusa com valores e art. 71. `app/escala/models.py:17`, `x_aval_1615.txt:1`. |
| 8h, pausa 30, `intervalo_indenizavel=True` | Salva se o restante do cadastro estiver válido. A guarda atual ainda não lê a flag. `x_aval_1615.txt:1`, `app/escala/models.py:108`, `app/escala/models.py:593`. |
| 8h, pausa 30, SDF declarado | Salva quando o cadastro SDF com leitor estiver disponível. O caso depende do O275 no HEAD. `x_aval_1615.txt:1`, `app/docs/BACKLOG.md:1745`, `app/docs/PROMPTS.md:1239`. |
| 6h exatas **previstas**, pausa 15 | Salva. Montar o caso pelo previsto líquido para detectar o uso indevido do bruto pela guarda atual. `app/escala/tests/test_w6x1_horario_por_dia.py:29`, `app/escala/utils.py:2391`, `app/escala/models.py:607`. |
| 6h01 previstas, pausa 59 | Recusa e identifica 6h01 na mensagem. `app/escala/models.py:17`, `app/escala/models.py:597`. |
| 157, `pk=590`, 720 min e pausa 0 no dado fornecido | Recusa uma edição que mantenha a infração, inclusive se mudar apenas o nome. Salva a correção válida. Isso decorre do corte de cadastro e do `full_clean()` no ato de salvar. Flags e editabilidade reais da 157 [nao verificado]. `x_aval_0912.txt:1`, `x_aval_1615.txt:1`, `app/escala/models.py:798`, `app/escala/services/cadastro_tipo.py:147`. |
| Lista com 157 vigente e vários vínculos que a apontam | Devolve a 157 uma vez. Exclui escalas válidas, escalas que atendam às exceções e tipos sem vínculo vigente. Um override longo sem pausa deve aparecer mesmo se o horário padrão for válido. `x_aval_1615.txt:1`, `app/escala/alimentacao.py:213`, `app/escala/models.py:298`, `app/escala/models.py:595`. |

### I. Consulta para a função real

Para a lista, carregar em lote os vínculos dos colaboradores ativos do recorte do DP, com a data de referência da tela, `tipo_escala` e as geradoras das células dessa data. Usar `escalas_do_periodo_por_colab(ids, hoje, hoje, mais=geradoras)` e `vinculo_do_dia` para selecionar quem responde. Em seguida, deduplicar por `tipo_escala_id` e chamar a mesma validação do cadastro para os horários de trabalho que o tipo declara, incluindo os overrides. O teste de insuficiência fica na autoridade do cadastro, fora de filtros SQL por `minutos_jornada` ou `intervalo_duracao_min`. `app/relatorios/views_pend.py:14`, `app/escala/alimentacao.py:107`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:281`, `app/escala/models.py:281`, `app/escala/models.py:326`, `CLAUDE.md:29`.

A 157 é o caso indicado no dado fornecido. A lista efetiva de produção, a vigência e as flags atuais da 157 ficam **[nao verificado]**. A exceção SDF já foi decidida no corte. O que falta é o cadastro que a identifica, uma dependência de implementação sob a L-117. `x_aval_1615.txt:1`, `app/docs/BACKLOG.md:1745`, `app/docs/LEIS.md:138`.

## 11/12 16:15 · sessao 81da5e6931c3 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Implementei a cura D2. O Resolver entrega a contribuição do próprio plantio à quitação granular antes do callback do beco, mesmo com outra pergunta pronta. C7 decide o fechamento e `DisputaSupervisao.fechar` persiste a resolução. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:896) · [models.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/models.py:2323)

**65 testes sem banco passaram.** No HEAD, o novo teste da colisão terminal recebeu `HX-BECO` em vez da resolução granular com `0`. Os três mutantes estão em diffs aplicáveis. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9) [nao verificado]

- **m1** restaura o desvio quando há outra pergunta pronta e volta a produzir `HX-BECO`. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:37)
- **m2** restaura a assinatura antiga do dublê e reproduz o `TypeError` no repasse das opções. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:64)
- **m3** zera só a contribuição do Resolver. A batida continua gravada e o selo falha porque `fechar` recebe `0` em vez de `1`. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:83)

O selo Django usa a recusa e a lâmpada injetadas. A execução Django, a suíte inteira e a produção ficam [nao verificado]. O comando para o Code e a mensagem de commit estão no relato. [Selo Django](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_a27_recusa_com_dono.py:387) · [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:16) [nao verificado]

## 11/12 16:07 · sessao 8234d6036776 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**C59 implementada. A validação PostgreSQL fica com o Code.** O CI declara `calendario` com banco de teste próprio, sufixo `_ato` e `MIGRATE=False`. As duas classes exigem ambos os aliases. A contagem no código encontrou 24 selos, incluindo o de contenção. [Configuração do CI](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/config/settings/ci.py:8) · [Contagem dos selos](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:6) [nao verificado]

Os **74 testes sem banco passaram**. As sondas em memória distinguiram sete mutantes. O recorte PostgreSQL, a contenção real de `mx14` e os vereditos ORM dos oito mutantes ficam **[nao verificado]**. [Verificação local](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:33) [nao verificado]

O `app/r.md` está fora do índice e contém a asserção de negócio de cada sobrevivente, os 20 labels exatos e a mensagem de commit. [Entrega c59](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:1)

## 11/12 16:06 · sessao dd0994d258b7 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a quitacao do Resolver com outra pergunta pronta e restaurar os selos | onde: app/chamados/services/validacao.py:896

### 1. Bloqueio do c11 e controles do c10

**O bloqueio do lote direto foi resolvido para o callback da própria disputa.** O c12 mantém um `atomic` por pergunta, retém o beco pelo ID da disputa e entrega `n_mat` à quitação antes de liberar os callbacks. O `TransactionTestCase` exige autocommit, pai resolvido, uma única batida vinculada, recibo `(1, 0, True)` e resolução granular com `1`. O controle de colisão sem terminal observa a cauda antes do beco tanto no dia aberto quanto no trancado. `app/chamados/services/materializacao.py:2493–2527` · `app/chamados/services/validacao.py:720–742` · `app/chamados/signals.py:242–255` · `app/chamados/tests/test_a27_recusa_com_dono.py:341–385,432–464`

Os controles do c10 continuam cobrindo hora avulsa e âncora com `1`, âncora mais lote com `2`, par com `2` e materialização por terceiro com `0` e zero chamadas ao plantio. A concorrência com duas conexões reais fica [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:250–325,356–368,387–400` · `app/chamados/tests/test_bug_par_projetado.py:137–166` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:788–817`

**Bloqueio 1 — o Resolver perde a resolução granular com outra pergunta pronta.** Com a colisão terminal isolada, o teste confirma `fato_ocupado`, zero batidas e resolução com `0`. Com pai resolvido e outra pergunta respondida, validada e ainda pronta, a existência dessa pergunta pula a cauda do Resolver. A validação da outra pergunta também a exclui das duas guardas de C7. No commit, o callback fica livre para fechar a disputa. Reproduzi em memória o mesmo carimbo e zero batidas, com `HX-BECO` no lugar da resolução granular. O S128 também pode assumir esse fechamento pelo mesmo fluxo. A reprodução com banco fica [nao verificado]. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:740–746` · `app/chamados/services/validacao.py:799,896–899` · `app/chamados/models.py:2072–2086` · `app/chamados/juizes.py:1617–1620` · `app/chamados/services/becos.py:25–35,56–61` · `app/chamados/services/disputa_emissao.py:2303–2313`

### 2. Contrato do carimbo

O escritor canônico exige `fato_do_marco_no_espelho(self) is True` e veda `fato_ocupado` pela porta de identidade. O A8 verifica autor e uma única ocorrência após repetir a mesma colisão. Os controles com `False` e `None` preservam a batida alheia, a resposta e o motivo, com devolução da validação. A combinação de lâmpada `True` com colisão produzida pelo registrador real fica [nao verificado]: o A8 injeta o motivo e o teste do Resolver injeta a recusa no ramo de hora. `app/chamados/models.py:3683–3697,3810` · `app/chamados/tests/test_selo_a8_autor.py:59–79` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–89,102–121` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:663–675`

A cauda e o beco entregam a resolução a `DisputaSupervisao.fechar`, que a persiste no mesmo `save` do fechamento. A recusa normal do escritor preserva o motivo e só gera ocorrência se ele mudar. A falha de escrita sobe pela lavra estrita, restaura a instância e reverte o par. Os testes conferem a mesma exceção e comparam perguntas, atos, ocorrências e batidas com o estado anterior. `app/chamados/services/materializacao.py:1923–1948,2263–2266,2319–2324` · `app/chamados/services/becos.py:59–61` · `app/chamados/models.py:2323–2334,3767–3780` · `app/chamados/veredito_lavrado.py:272–282` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:179–191` · `app/chamados/tests/test_bug_par_projetado.py:1087–1114`

### 3. Escopo

O delta de produção do c12 trata da ordem do beco e da contagem do Resolver. O acumulado fornecido deixa D1, leitores D2, D3 e `vigia_fio` fora. A cura reutiliza a lâmpada, C7 e o mesmo retorno da unidade. O `except` consolidado mantém o tratamento anterior para os demais erros e relança falhas do carimbo. O fallback legado da lavra continua nos demais usos. O patch isolado também remove o relato anterior `app/r.md`. O delta acumulado de `app/docs` fica [nao verificado], pois foi excluído do patch fornecido. Os blobs alterados conferem com os índices dos patches. A identidade Git integral da cópia fica [nao verificado]. `diff_c12_so.patch:1` · `diff_c12.patch:1` · `app/chamados/services/materializacao.py:2263–2283,2493–2527` · `app/chamados/services/validacao.py:896–899` · `app/chamados/models.py:3692–3697` · `app/chamados/veredito_lavrado.py:263–282`

### 4. Chamadores e defaults

Regularizar, Fio e backfill entram sem plantio prévio, portanto os defaults `0` e `None` servem a esses chamadores. A validação direta passa a contribuição já feita e exclui a âncora já tentada. O signal encaminha pelo ID da disputa. A irmã e o passivo leem o retorno da unidade como booleano. O passivo mantém sua própria contagem por pergunta e por disputa. O Resolver entra com `somente_pergunta=True` e tem o desvio do bloqueio 1. `app/chamados/services/acoes_disputa.py:146` · `app/chamados/services/fio.py:941` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:233–235` · `app/chamados/services/materializacao.py:1985–2000,2448–2449` · `app/chamados/services/validacao.py:882–908` · `app/chamados/signals.py:245–255` · `app/chamados/services/passivo_validado.py:476–483,609–625` · `app/ponto/services/veredito_celula.py:310–315`

**Bloqueio 2 — o dublê de `test_validar_diz_o_seu` ficou incompatível com a porta.** Ele aceita só `(d, autor)`, enquanto a validação direta de hora encaminha `materializadas_antes_do_lote`. Reproduzi o `TypeError` sem banco com a mesma assinatura. O dublê precisa aceitar e repassar as opções para que os testes cheguem às asserções do recibo. A execução desse módulo com Django fica [nao verificado]. `app/chamados/tests/test_validar_diz_o_seu.py:42–55` · `app/chamados/services/validacao.py:882–883,908`

### 5. Mutantes e certificação

A cópia passou nos **76 testes sem banco** que executei. Reapliquei os três mutantes em memória no módulo D2. Cada um produziu uma falha de negócio e zero erros. M1 preservou o recibo `1` e trocou a resolução do lote por `HX-BECO`. M2 fez a mesma troca na âncora. M3 registrou `1` onde o Resolver deveria registrar `0`. O recorte fornecido registra **207 OK** na candidata e **4, 2 e 1 falhas** nos mutantes. As caudas mostram essas mesmas divergências. A atribuição das falhas adicionais, a suíte inteira e o estado em produção ficam [nao verificado]. `app/chamados/tests/e4_catracas.py:1–8` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:740–758,776–783` · `x_red_c13.txt:1–4` · `CLAUDE.md:158–161`

**Bloqueio 3 — falta selar o total positivo do Resolver.** Troquei somente a contribuição do Resolver por `n_mat=0`. Os 76 testes sem banco continuaram verdes. No controle existente de saída declarada, inspecionei a chamada a `fechar`: a candidata passou resolução granular com `1` e o mutante passou `0`, ambos com a batida gravada no espelho simulado. O teste atual confere a batida e deixa o texto da quitação escapar. O resultado desse mutante no recorte Django fica [nao verificado]. `app/chamados/services/validacao.py:896–899` · `app/ponto/tests/test_resolver_f1a.py:88–90,283–289`

_11998 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
