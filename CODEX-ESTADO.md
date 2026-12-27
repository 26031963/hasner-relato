# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 12:54** · publicado em **27/12/2026 12:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 12:54 · sessao 7e7b4ccd5e87 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · leitura · origem=Code

RESUMO: achado | proximo: corte do Ronald sobre a redução ou encerramento da F2 | onde: CLAUDE.md:280
DECISAO: do Ronald | bloqueiam: B3, B4, B5, B6 | fila: os dois saldos de x_5 | lei: CLAUDE.md:166-173,195-196,280-281

## 1. Os quatro achados

**B3 — Real, nascido na F2.**

- Exige quatro circunstâncias combinadas: gravação do posto ainda pendente, outra tentativa de gravação na gaveta do supervisor recusada por corrida, primeira releitura demorada e segunda releitura chegando antes dela. `_gaveta_posto_script.html:167-189`; `_supervisores_script.html:195-204,783-789`.
- A segunda leitura instala botões habilitados, mas `gravando` continua verdadeiro até terminar a primeira. Os cliques são descartados. A espera de rede tem teto de 60 segundos. `_supervisores_script.html:152,222,623,648`.
- É indisponibilidade temporária de tela. A gravação recusada permanece recusada integralmente. `app/colaboradores/services/estrutura.py:237-245`.

**B4 — Real, com antecedente na BASE.**

- Duas gravações legítimas e sequenciais bastam: dar postos, fechar a gaveta, abrir um posto pela página, transferi-lo e fechar. Não exige rede lenta nem corrida. `_supervisores_script.html:196,259-308,446`; `_gaveta_posto_script.html:241-271,293-295`.
- O Desfazer da página sobrevive à releitura. A conferência dos donos acontece somente na montagem da gaveta do supervisor. `_supervisores_script.html:572-577`.
- O servidor recusa o Desfazer vencido pela última alteração e pelo dono corrente, antes de gravar. `app/colaboradores/services/estrutura.py:248-262`.
- A BASE já tinha aviso persistente e Desfazer na página. A F2 acrescentou a origem desse aviso pela nova gaveta. A existência do mesmo defeito completo na BASE é plausível, mas [nao verificado]. `app/docs/CORTES.md:2217`; `app/docs/BACKLOG.md:3062`.

**B5 — Real, regressão da volta 2.**

- Exige uma gravação pendente e o administrador fechar a gaveta antes da resposta. Um Escape basta. Não exige outra gravação nem recusa. `_drawer_generico.html:88-102`.
- A devolução inicial do foco encontra a página inerte. A devolução final exige uma série de releitura que, nesse percurso, nunca foi emitida. `_supervisores_script.html:162,195-224,336-340,774-779`.
- É perda do foco do teclado após a operação. A gravação continua acompanhada e seu resultado é publicado. `_supervisores_script.html:173-196`. [nao verificado]
- A condição adicional que causa o defeito entrou na volta 2, conforme o diff x_6 em `_supervisores_script.html:224`.

**B6 — Real, nascido na F2.**

- Exige a mesma combinação de B3. Se a segunda leitura retornar 404, acrescenta-se a circunstância de desaparecimento do supervisor. `_supervisores_script.html:195-204,226-229,755-759`.
- Com a segunda leitura boa, os nomes aparecem na gaveta e faltam no aviso da página. Com 404, a gaveta fecha sem publicar os nomes. `_supervisores_script.html:629,758`.
- A recusa integral do servidor continua válida. `_supervisores_script.html:176-178`; `app/core/views_supervisao_campo.py:253-262`.

**Consequência comum:** nenhum dos quatro percursos demonstrados grava dono errado, altera competência exportada ou corrompe silenciosamente o dado. B3 termina com a leitura pendente, B4 e B6 se resolvem pela atualização da tela e B5 pela retomada da navegação. `app/colaboradores/services/estrutura.py:194-245,248-262`; `_supervisores_script.html:222,259-308,336-340`.

Frequência real dos quatro em produção [nao verificado].

## 2. O que bloqueia pela lei

| Achado | Classificação | Regra |
|---|---|---|
| B3 | Bloqueia. Defeito no caminho de gravação e releitura da nova gaveta. | `CLAUDE.md:167-169` |
| B4 | Bloqueia no percurso novo de Dar pela gaveta. A dívida equivalente da página anterior pode ficar registrada separadamente. | `CLAUDE.md:168,172-173`; `app/docs/LEIS-UI.md:40-44` |
| B5 | Bloqueia. Regressão introduzida pela volta e prejuízo à prova por teclado. | `CLAUDE.md:167-168`; `x_1_aval.txt:12` |
| B6 | Bloqueia pela variante 404 que perde os nomes. A divergência isolada entre os dois avisos, quando a gaveta informa corretamente os nomes, pode ficar na fila. | `CLAUDE.md:167-168`; `x_1_aval.txt:10` |

Os dois saldos de x_5 continuam na fila: aviso antigo de falha após recuperação e desaparecimento prematuro de Desfazer numa falha de leitura. `_supervisores_script.html:218,229,622-629,783-788`; `CLAUDE.md:172-173`.

A lei bloqueia também regressão de tela e entrega obrigatória incompleta. A inexistência de dinheiro errado, isoladamente, não libera o pouso. `CLAUDE.md:166-169,195-196`. [nao verificado]

## 3. Quem usa e quanto afeta

- Abre a Gestão de campo e grava supervisão quem possui `gerir_usuarios`. São permissões concedidas por usuário ou setor, além dos superusuários ativos. `app/core/views_painel_campo.py:84-88`; `app/core/views_supervisao_campo.py:249-262`; `app/colaboradores/mixins.py:315-325`.
- O registro de 26/12 informa **27 contas de gestão**, distribuídas em 15 gestor, 6 DP/RH, 3 DP/RH + gestor e 3 admin TI. Essa contagem é de contas elegíveis para ligação. `app/docs/RELATO.md:24104`; `app/colaboradores/services/estrutura.py:325-331`.
- Quantas pessoas distintas abrem essa página, quantas efetivamente gravam postos e quantas tiveram algum desses quatro defeitos [nao verificado].
- O universo registrado é de 216 postos, 211 sem supervisor e 5 com supervisor. `app/docs/BACKLOG.md:3060`.

O impacto declarado no corte é **0 colaboradores, 0 minutos, nenhuma competência**, com autorização expressa de produto. O impacto de utilização efetiva não está medido. `x_1_aval.txt:3`; `CLAUDE.md:250-253`.

## 4. R — Julgamento das remoções

Numeração de x_1 e x_2 a partir da primeira linha de cada aval fornecido. As contagens abaixo são de trechos identificados no código atual. Diff definitivo e quantidade de linhas dos testes [nao verificado]. [nao verificado]

| Remoção | Linhas saem/entram | Resultado |
|---|---:|---|
| Retirar Desfazer da página e da gaveta | 14/0 na remoção dos botões e consumidores imediatos, mais 3/3 para retirar referências órfãs | Elimina B4. Inclui código anterior à F2 e retira funcionalidade expressa. `painel_campo.html:13`; `_supervisor_gaveta.html:12`; `_supervisores_script.html:145-147,201,446,572-577,609,656-657`; `_supervisores_quadros.html:23`. |
| Retirar apenas a restauração do aviso na volta | 2/0 | Perde o aviso inteiro, inclusive seu texto. B4 da página permanece. `_supervisores_script.html:589,662`. |
| Retirar a releitura depois da recusa | 2/0 retirando a chamada e o consumo de seu resultado | Retira G1, mas também a releitura depois do sucesso. A recusa comum sequer contém instrução de F5. `_supervisores_script.html:203-204`; `app/colaboradores/services/estrutura.py:144`. |
| Impedir fechamento por Escape | 1/0 retirando a chamada comum | Afeta todas as gavetas. Fechamento pelo X e pelo fundo continuam possíveis. `_drawer_generico.html:3,7,95-102`. |
| Retirar somente a segunda releitura automática do supervisor | 8/1, com o encaixe do ramo restante | Elimina a concorrência específica de B3 e B6. Preserva a releitura após Dar e a volta do posto, mas perde a atualização automática da gaveta quando termina uma gravação pendente do posto. `_supervisores_script.html:585-595,754-761`. |

**Corte ainda menor para B5:** desfazer a alteração da volta 2 na linha 224, restaurando a condição anterior baseada no número da abertura. Sai 1 linha, entra 1 linha anteriormente existente na fatia. Preserva a proteção contra outra abertura, elimina o defeito descrito e dispensa alterar o Escape da casa. `_supervisores_script.html:224`; x_6, trecho correspondente a `@@ -192,37 +192,41`. A prova no navegador [nao verificado].

### O que Ronald perderia

- **Desfazer:** x_1 exige literalmente “Depois de gravar, o aviso com Desfazer, como hoje”. O item (7) também o preserva pelas portas atuais. Retirá-lo da página ainda alcança comportamento da BASE protegido pelo corte anterior. `x_1_aval.txt:7,11`; `app/docs/CORTES.md:2217`.
- **Releitura depois da recusa:** x_1 exige que a gaveta seja relida, nomeie os postos mudados e conserve somente as marcas válidas. Aviso e F5 eliminariam essa entrega. `x_1_aval.txt:10`.
- **Fechar durante a gravação:** impedir apenas o fechamento pendente seria uma restrição de interação. Implementá-la corretamente exige mudança no controle de fechamento. `_drawer_generico.html:3,7,88-102`.
- **Eliminar G2:** preserva as exigências literais de releitura da recusa e de retorno do posto, mas reduz a recuperação automática contratada e testada. `x_1_aval.txt:8,10`; `app/core/tests/test_smoke_supervisao_campo.py:1307-1312`.

**Conclusão de R:** há remoções pequenas que eliminam classes específicas. A eliminação conjunta dos quatro bloqueios exclusivamente por remoção de código novo, preservando íntegros os cortes, [nao verificado]. Retirar Desfazer ou a releitura da recusa exige decisão do Ronald. `CLAUDE.md:31-32,195-196`; `x_1_aval.txt:7,10`.

## 5. E — Encerrar pela saída existente

A página única que x_2 manda subir já oferece a gestão de supervisores e postos, Dar, Tirar, Excluir, Desfazer, conta válida, busca por colaborador, equipe, turno e Histórico. `app/docs/CORTES.md:2217`; `app/docs/BACKLOG.md:3063`; `x_2_aval_dos_dois_itens.txt:7`.

Encerrando F2, o administrador deixa de receber:

- A página com exatamente dois quadros e a gestão concentrada na gaveta do supervisor. `x_1_aval.txt:5-6`.
- Dar postos com prévia de carga dentro dessa gaveta e retorno direto do posto para o supervisor. `x_1_aval.txt:7-8`.
- A recuperação da recusa com nomes e marcas reconciliadas dentro da gaveta. `x_1_aval.txt:10`.
- As duas curas explicitamente encomendadas por x_2, referentes ao Histórico durante a gravação e à busca pendente por 250 ms. `x_2_aval_dos_dois_itens.txt:6`.

A saída existente é a própria porta do administrador na F1, com registro do saldo no RELATO e BACKLOG. `CLAUDE.md:270-272,282-283`. Pouso efetivo da F1 em produção [nao verificado]. [nao verificado]

## 6. Decisão e pergunta ao Ronald

A lei recomenda **E na ausência de novo corte**. O teto acabou e a redução integral demonstrável retiraria entregas expressas. `CLAUDE.md:232-234,280-281`. O exemplo da LISTA dependeu de um aceite literal e particular de Ronald. `x_7_corte_vizinho_lista.txt:5-6`.

**Pergunta para o PAREI:**

Ronald, sobraram quatro defeitos de tela, todos com proteção do servidor contra gravação indevida. `app/colaboradores/services/estrutura.py:237-258`.  
(a) Reduzir, autorizando retirar Desfazer da gestão e simplificar a recuperação da gaveta. Custo: perder parte do que você pediu. `x_1_aval.txt:7,10`.  
(b) Encerrar a F2 e conservar a página única. Custo: perder a nova gaveta e as duas curas adicionais. `x_1_aval.txt:5-10`; `x_2_aval_dos_dois_itens.txt:6`.  
Recomendo (b) pela lei vigente e pelo teto esgotado. A opção (a) precisa do seu corte expresso. `CLAUDE.md:195-196,280-281`.

**Verificação:** leitura estática da cópia e dos anexos. HEAD independente, reproduções executadas, suíte, mutantes e produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 27/12 12:54 · sessao a586de9b2235 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | commit 428a8af3e191200c34c931ae896be8552d0146f1 | proximo: corrigir B2 | onde: app/chamados/services/foto_e4b.py:326

## BLOQUEIOS

1. **E4B recusa ato legítimo por concorrência.** A fotografia inclui a tabela inteira de avisos. Uma escrita concorrente de outra pessoa pode aparecer entre as duas fotografias e provocar rollback do ato legítimo. `app/chamados/services/foto_e4b.py:126,167,308-326`.
   - Reprodução proposta: executar `backfill_fio_morto_e4b --aplicar` e, entre as fotografias, abrir chamado de pessoa de outra empresa por `ChamadoColaborador.criar`. A cerca encontra aviso de terceiro e desfaz o dia. `app/chamados/management/commands/backfill_fio_morto_e4b.py:505-565`.
   - RED necessário: duas conexões, exigindo commit do fechamento legítimo e preservação do aviso concorrente. Execução [nao verificado]. [nao verificado]

2. **Ato 12 classificado incorretamente no legado.** Validar pergunta respondida cuja resposta ainda não possui linha na sequência acrescenta RESPOSTA e VALIDACAO juntas. O produtor classifica o conjunto como ato 11. `app/chamados/services/validacao.py:165-180`, `app/chamados/models.py:5032-5040,5381-5385`.
   - RED: validar esse legado pela porta real e exigir aviso 12. Ampliar `app/chamados/tests/test_avisos_resolver_chamados.py:191`. Execução [nao verificado].

3. **Ato 13 incompleto na retratação de duplicata.** `retratar_para_canonica` chama `retratar_duplicata`, que grava por `carimbar_identidade`. O receiver emite ato 12, sem emissão própria do 13. `app/chamados/services/fio.py:1985-2028`, `app/chamados/models.py:3986-4024`, `app/chamados/signals.py:302-306`.
   - RED: ampliar R13 para retratar duplicata pela porta real e exigir aviso 13, além da igualdade da projeção. `app/chamados/tests/test_avisos_resolver_chamados.py:212`. Execução [nao verificado].

## FILA

- B2 — Acrescentar RED de remoção isolada de motivo. A escrita efetiva já tem cobertura pelo sinal. `app/chamados/models.py:2602`, `app/chamados/signals.py:133-139`.
- B2 — Exercitar `validar_lote_classe_a` pela entrada pública, incluindo o legado do bloqueio 2. `app/chamados/services/validacao.py:1208-1290`.
- B2 — Agregar INSERTs dos avisos em lote e eliminar redundância por eventos. `app/chamados/models.py:40-47,4099`.
- B2 — Corrigir associação do traceback ao erro efetivamente registrado. `registrar_engolido` usa `exc_info=True` após a saída do `except` interno, podendo capturar exceção exterior. `app/chamados/services/lista_resolver_lavrada.py:374-386`, `app/core/observ.py:73-82`.

## 1. Atos 1 a 15

| Ato | Cobertura encontrada |
|---|---|
| 1 | Herdado de 4/5, pessoa/dia. `app/ponto/portas/celula.py:1758` |
| 2 | Anotação, retratação, restauração e exclusão no atomic, pessoa/dias. `app/ponto/registro_batida.py:391,416-434,463` |
| 3 | Regeneração, edição, troca, permuta e geração, agregado por pessoa. `app/ponto/portas/celula.py:406,810,1401,1482,1604,1730` |
| 4 | Evento, save e bulk_update de insumos, pessoa/dia. `app/ponto/portas/celula.py:1758,1814,2125` |
| 5 | Nascimento pelas duas portas atômicas, chamado/pessoa. `app/chamados/models.py:1024,1182`, `app/chamados/signals.py:216` |
| 6 | Transição efetiva no atomic, chamado/pessoa. `app/chamados/models.py:340-365` |
| 7 | Arquivo e resgate, chamado/pessoa no mesmo atomic. `app/chamados/services/arquivo.py:173-176,216-218` |
| 8 | Contexto, texto e vínculos no atomic, chamado/pessoa. `app/chamados/services/contexto.py:80,108,133,171`, `app/chamados/services/texto.py:38`, `app/chamados/services/vinculos.py:91,105` |
| 9 | Fechamento, reabertura e remoção de motivo pelo save síncrono. `app/chamados/models.py:2433,2602,2665-2706`, `app/chamados/signals.py:139` |
| 10 | Nascimento, inclusive conversa, chamado/pergunta/pessoa. `app/chamados/models.py:3721,4387`, `app/chamados/signals.py:297` |
| 11 | Escritor comum de decisões, inclusive bulk_create, agregado por pessoa. Ressalva do bloqueio 2. `app/chamados/models.py:5366-5385` |
| 12 | Conferência, decisão e descarimbo em lote. Numeração incompleta conforme bloqueio 2. `app/chamados/services/validacao.py:1178`, `app/chamados/models.py:4144-4152,5383` |
| 13 | Costura coberta, retratação de duplicata incompleta conforme bloqueio 3. `app/chamados/services/fio.py:1253-1263,2028` |
| 14 | Relavra individual, lote e via. `app/chamados/veredito_lavrado.py:251-257,298-301`, `app/chamados/services/relavra_via.py:129-132` |
| 15 | Herdado de nascimento e contexto pelos detectores. `app/ponto/management/commands/detectar_ausencias.py:563,705,777`, `app/ponto/management/commands/processar_alertas_turno.py:335` |

## 2 a 9

2. **D-20:** todas as chamadas examinadas convergem no mesmo produtor. INSERT ordinário e sinal de falha têm savepoints independentes. Erro SQL de emissão isolado conserva utilizável a transação exterior. `app/chamados/services/lista_resolver_lavrada.py:360-386`. Falha do próprio logger permanece [nao verificado].

3. **Atomics:** geração de células passa de gravações individuais para transação por pessoa, prolongando as travas e desfazendo as células anteriores dessa pessoa se houver falha intermediária. O agendamento mensal continua posterior. `app/ponto/portas/celula.py:1687-1733`. Arquivo/resgate incluem save e aviso, mantendo a trilha depois do atomic. `app/chamados/services/arquivo.py:173-177,216-219`.

4. **Batida:** zero escrita nova diretamente em `registrar_batida`. Há custo indireto de julgamento e de anexação de selfie, pois esta atravessa `anotar`. Nenhuma recusa nova por falha SQL isolada do aviso foi encontrada. `app/ponto/registro_batida.py:171-241,391,481`, `app/api/views_core.py:762`, `app/chamados/services/lista_resolver_lavrada.py:371-386`.

5. **Repetição:** emissão comum produz um aviso por EventoCelula, mesmo sendo eventos da mesma pessoa. No lote de insumos, N células de P pessoas produzem P avisos e 3P comandos adicionais, além do atomic exterior. Não existe INSERT agregado de P avisos. `app/ponto/portas/celula.py:1758,2125`, `app/chamados/models.py:40-47`, `app/chamados/services/lista_resolver_lavrada.py:371-373`.

6. **Alcances:** ato 8 emite a pessoa/chamado atuais, sem referências anteriores explícitas. O consumidor expande a pessoa inteira. Ato 13 captura destino, pessoa e dia anteriores e atuais na costura. A porta recusa destino de outro colaborador. `app/chamados/services/vinculos.py:81-105`, `app/chamados/services/lista_resolver_lavrada.py:81-106,439`, `app/chamados/services/fio.py:1253-1263,1323-1329`.

7. **E4B:** verifica pessoa, chamado, pergunta, dia e competência. Aviso de terceiro recebe alcance indeterminado. Aviso sem dia depende do delta de negócio para determinar alcance. Há regressão concorrente no bloqueio 1. `app/chamados/services/foto_e4b.py:153-184,308-326`.

8. **REDs:** o auxiliar exige aviso do ato e igualdade com a fonte viva. Vários cenários deixam `mudou=False`, permitindo igualdade sem alteração real da projeção. R16 prova a cerca com emissão direta, sem demonstrar todos os fechamentos. As duas lacunas declaradas são lacunas de teste das portas, com defeito adicional de numeração no legado identificado acima. `app/chamados/tests/test_avisos_resolver_chamados.py:36-48,155,191,255-285`.

9. **Tetos:** há aumento estrutural de SQL em `_gravar_estado` e na batida que fecha furos. Os tetos continuam fixos e existem testes específicos dessas portas. A queda efetiva e o delta medido estão [nao verificado]. `app/chamados/models.py:365`, `app/ponto/tests/test_selo_chokepoint_escrita.py:124,218,254,343-349,435,509-517`.

## NAO VERIFICADO

HEAD por Git, REDs executados, mutantes, selos, concorrência real, tempos de trava, mediana das 200 batidas e produção [nao verificado]. Leitura restrita à cópia e aos anexos fornecidos. Nenhuma execução de suíte. [nao verificado]

## 27/12 12:51 · sessao 1b66298e8ede · TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutante e suite; opus verificar | onde: app/escala/services/cadastro_tipo.py:396

- **D-1:** restaurado `select_for_update()` sem `no_key`. (`app/escala/services/cadastro_tipo.py:396`)
- **D-2:** comentário explica a espera pela FK do vínculo novo. (`app/escala/services/cadastro_tipo.py:395`)
- **D-3:** teste renomeado e exige SQL com `FOR UPDATE` e sem `NO KEY`. (`app/escala/tests/test_cadastro_tipo_service.py:21-27`)
- **D-4:** teste com duas conexões, sincronização por evento, verificação da trava, regeneração do vínculo e DNA final com horário `13:15`. (`app/escala/tests/test_cadastro_tipo_service.py:144-185`)

**Defeito a plantar — mutante comum aos dois REDs**

Antes:
```python
tipo = TipoEscala.objects.select_for_update().get(pk=tipo.pk)
```

Depois:
```python
tipo = TipoEscala.objects.select_for_update(no_key=True).get(pk=tipo.pk)
```

Falhas esperadas no mutante: D-3 rejeita o SQL enfraquecido e D-4 detecta a ausência de espera pela FK. (`app/escala/tests/test_cadastro_tipo_service.py:27,180`) Execução [nao verificado].

**Conferência:** sintaxe AST e `git diff --check` conferidos nos dois arquivos. Teto respeitado, com 3 linhas de produção e 60 de teste, contando inclusões e exclusões. [nao verificado]

**Pendente:** execução dos REDs, mutante, suíte, concorrência efetiva e impacto em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/escala/services/cadastro_tipo.py:396, testemunha=app/colaboradores/services/vinculo.py:324-373, RED=app/escala/tests/test_cadastro_tipo_service.py:21,146, quem-mais-le=app/escala/services/cadastro_tipo.py:455-485, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:50 · sessao 4b310bc404aa · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir base e mutante | onde: app/chamados/tests/test_resolver_lista_autoridades.py:605

- **Alteração:** chamado da Ana apontando para `invalida`, com IDs distintos conferidos e asserções anteriores preservadas. (app/chamados/tests/test_resolver_lista_autoridades.py:605)
- **Base correta por leitura:** a guarda recusa a ausência da Bia. (app/chamados/services/resolver_caso.py:146)
- **RED esperado:** o mutante x_1 remove a comparação de titularidade. A raiz da Ana passa pela segunda guarda, retornando o atestado em vez de “Ausência”, o que derruba a asserção. (app/chamados/services/resolver_caso.py:146,160; app/chamados/tests/test_resolver_lista_autoridades.py:525)

Execução do teste e do mutante: [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/resolver_caso.py:144, testemunha=gaveta:312, RED=app/chamados/tests/test_resolver_lista_autoridades.py:611, quem-mais-le=lista:425, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:49 · sessao 7e5c844f14cd · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e medir delta SQL | onde: app/chamados/tests/test_avisos_resolver_chamados.py:36

## Atos construídos

| Ato | Porta real e aviso | RED |
|---|---|---|
| 1 | Julgamento da célula, `app/ponto/portas/celula.py:1758` | R1, linha 77 |
| 2 | Anotação, retratação, restauração e exclusão, `app/ponto/registro_batida.py:391,463` | R2, linha 92 |
| 3 | Regeneração, edição e permuta, `app/ponto/portas/celula.py:406,810,1401,1482,1730` | R3, linha 300 |
| 4 | Evento, carimbo e lote de insumos, `app/ponto/portas/celula.py:1758,1814,2125` | R4, linha 111 |
| 5 | Nascimento do chamado, `app/chamados/signals.py:216` | R5, linha 121 |
| 6 | `_gravar_estado`, `app/chamados/models.py:365` | R6, linha 127 |
| 7 | Arquivo e resgate, `app/chamados/services/arquivo.py:176,218` | R7, linha 135 |
| 8 | Contexto, texto e vínculos, `app/chamados/services/contexto.py:80,108,133,171`, `texto.py:38`, `vinculos.py:91,105` | R8, linha 145 |
| 9 | Salvamento da disputa, `app/chamados/signals.py:139` | R9, linha 155 |
| 10 | Nascimento da pergunta, `app/chamados/signals.py:297` | R10, linha 173 |
| 11 | Decisão composta, `app/chamados/models.py:5383` | R11, linha 180 |
| 12 | Conferência, decisão e descarimbo, `app/chamados/services/validacao.py:1178`, `app/chamados/models.py:4150,5383` | R12, linha 191 |
| 13 | Costura com alcance anterior e atual, `app/chamados/services/fio.py:1258,1261` | R13, linha 212 |
| 14 | Relavra individual, em lote e por via, `app/chamados/veredito_lavrado.py:255,301`, `app/chamados/services/relavra_via.py:132` | R14, linha 227 |
| 15 | Detecção pelas portas dos atos 5 e 8, `app/chamados/signals.py:216`, `app/chamados/services/contexto.py:171` | R15, linha 237 |

As linhas da coluna RED pertencem a [test_avisos_resolver_chamados.py](app/chamados/tests/test_avisos_resolver_chamados.py).

## RED-CERTO e defeitos a plantar

O motivo esperado de queda na BASE é a ausência do aviso produzido pela porta real. O auxiliar dos REDs exige o aviso do ato, consome a fila e compara os campos lavrados com a fonte viva. A execução dessa queda permanece [nao verificado]. `app/chamados/tests/test_avisos_resolver_chamados.py:36`.

Os seguintes mutantes devem ser plantados separadamente.

| RED | Trecho íntegro | Substituição para plantar o defeito |
|---|---|---|
| R1 | `avisar_resolver(4, evento.criado_em, colaborador_id=cel.colaborador_id, dia=cel.data)` | `pass` |
| R2 | `((cid, dia) for dia in (dias or [None])))` | `())` |
| R3 | `_quatro.values()` | `[next(iter(_quatro.values()))]` |
| R4 | `((cel.colaborador_id, cel.data) for cel in mudou)` | `()` |
| R5 | `if created:` | `if created and instance.celula_id is not None:` |
| R6 | `avisar_resolver(6, agora or self.atualizado_em, colaborador_id=self.colaborador_id, chamado_id=self.pk)` | `pass` |
| R7 | `avisar_resolver(7, ch.atualizado_em, colaborador_id=ch.colaborador_id, chamado_id=ch.pk)` na linha 218 | `pass` |
| R8 | `avisar_resolver(8, chamado.atualizado_em, colaborador_id=chamado.colaborador_id, chamado_id=chamado.pk)` na linha 171 | `pass` |
| R9 | `if campos is None or set(campos) & {'motivos', 'contexto', 'fechada_em', 'resolucao'}:` | `if instance.fechada_em and (campos is None or set(campos) & {'motivos', 'contexto', 'fechada_em', 'resolucao'}):` |
| R10 | `avisar_pergunta_resolver(instance, 10, timezone.now())` | `pass` |
| R11 | `if not estoque and criadas:` | `if False:` |
| R12 | `avisar_pergunta_resolver(p, 12, p.data_conferida_em)` | `pass` |
| R13 | `if anterior != dict(chamado_destino_id=p.chamado_destino_id,` | `if False and anterior != dict(chamado_destino_id=p.chamado_destino_id,` |
| R14 | `if antes.get(p.pk) != p.veredito_lavrado))` | `if False))` |
| R15 | `if created:` na emissão do chamado | `if created and instance.modulo_origem != 'sem_previsao_escala':` |

Os locais de plantio e respectivos testes são os da matriz de atos acima. [nao verificado]

**R16 — E4B.** Na BASE, a fotografia desconhece `AvisoResolver`. O mutante consiste em inserir `return alcance([x.dia])` imediatamente após `def dias_aviso(x):`, suprimindo as verificações subsequentes. Os testes exigem autorização do alcance legítimo e recusa do aviso de terceiro. `app/chamados/services/foto_e4b.py:308`, `app/chamados/tests/test_e4b_c4v7_memoria.py:497`, `app/chamados/tests/test_avisos_resolver_chamados.py:255`.

## Consultas

A contagem abaixo é estrutural. O delta efetivamente medido está [nao verificado].

| Ato | Custo adicional previsto |
|---|---|
| 1 | Zero direto no registro. Custo herdado dos atos 4 e 5. |
| 2 | 3 comandos por aviso, mais eventual leitura dos dias competentes. |
| 3 | 3 por pessoa, mais o atomic da geração quando necessário. |
| 4 | 3 por aviso, mais o atomic do lote quando necessário. |
| 5–6 | 3 por aviso. |
| 7 | 3 por aviso, mais o atomic da escrita e aviso. |
| 8–11 | 3 por aviso. |
| 12 | 3 por aviso, mais uma leitura dos alvos do descarimbo. |
| 13 | Uma leitura da identidade anterior e até 6 comandos pelos dois avisos. |
| 14 | 3 por aviso e uma leitura dos vereditos anteriores no lote. |
| 15 | Custo herdado dos atos 5 e 8. |

Fonte estrutural dos três comandos por aviso, `app/chamados/services/lista_resolver_lavrada.py:360`. Selo de medição acrescentado em `app/ponto/tests/test_selo_chokepoint_escrita.py:389`. Os tetos anteriores continuam sujeitos à medição pelo Code.

## Diff

| Categoria | Inclusões | Exclusões | Total | Teto |
|---|---:|---:|---:|---:|
| Produção | 246 | 72 | 318 | 330 |
| Testes | 353 | 3 | 356 | 360 | [nao verificado]

Conferência local por `git diff --numstat`, incluindo o arquivo novo de testes. A análise sintática dos 17 arquivos e `git diff --check` passaram. [nao verificado]

## Pendências da entrega

- A mudança efetiva da projeção ainda precisa ser demonstrada em todos os cenários que atualmente exigem aviso e igualdade com a fonte viva. `app/chamados/tests/test_avisos_resolver_chamados.py:36`.
- A cobertura específica de remoção isolada de motivo e da entrada `validar_lote_classe_a` permanece incompleta. Os REDs exercitam fechamento/reabertura e o escritor real de decisões em lote. `app/chamados/tests/test_avisos_resolver_chamados.py:155,191`.
- A ausência de avisos redundantes nos caminhos que geram vários `EventoCelula` ainda precisa de conferência. `app/ponto/portas/celula.py:1758`.
- A questão do logger do produtor dentro de um `except` exterior permanece aberta. `app/core/observ.py:73`.
- RED na BASE, mutantes, suíte inteira, concorrência, consultas efetivamente medidas, sombra e produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:360, testemunha=app/chamados/services/resolver.py:42, RED=app/chamados/tests/test_avisos_resolver_chamados.py:36, padrao=Single Source of Truth.

## 27/12 12:48 · sessao ca335b3aaa65 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit 01e20f5e2b5a2c4668e605696c164e1b9caa0cf5 | proximo: devolver ao Ronald, teto de voltas esgotado | onde: app/templates/core/partials/_supervisores_script.html:224

## BLOQUEIOS

**B3 — Cura parcial. A leitura vigente boa ainda pode deixar as ações inoperantes. Mesma classe de B3.**

- Dar com recusa → prender G1 → concluir uma gravação pendente do posto → G2 chega boa. Os botões novos aparecem habilitados, mas seus cliques são descartados enquanto G1 mantiver `gravando` verdadeiro. `_gaveta_posto_script.html:167-189,267-271`; `_supervisores_script.html:203,222,609,648`.
- RED: em `test_smoke_supervisao_campo.py:1278-1286`, tentar abrir a confirmação de Excluir antes de liberar G1. Hoje a prova da operabilidade acontece depois.

**B4 — Cura parcial. O Desfazer da página ainda pode vencer sem desaparecer. Mesma classe de B4.**

- Dar dois postos → fechar a gaveta → abrir um posto pela página → transferi-lo → fechar o posto. A página é relida, mas seu Desfazer permanece disponível. A conferência existe exclusivamente na montagem da gaveta do supervisor. `_supervisores_script.html:259-308,446,572-577,750-789`; `_gaveta_posto_script.html:241-271,295`.
- RED: ampliar `test_smoke_supervisao_campo.py:1351` com esse percurso e exigir o desaparecimento do Desfazer da página. O servidor recusaria o ato vencido em `app/colaboradores/services/estrutura.py:248-258`.

**B5 — Regressão da volta no foco. Mesma classe de B1.**

- Confirmar Dar → prender o POST → fechar pelo Escape → liberar o POST. O fechamento tenta devolver o foco enquanto a raiz está inerte. A gravação termina sem emitir releitura da gaveta, deixando `pedido` diferente de `serieGaveta`. A devolução final também é descartada. `_drawer_generico.html:88-100`; `_supervisores_script.html:162-168,195-206,224,336-340,774-781`.
- RED: ampliar `test_smoke_supervisao_campo.py:1260` com fechamento antes da resposta do POST, exigindo foco no controle de origem ou no quadro após terminar.

**B6 — Os postos mudados podem desaparecer do aviso da página. Mesma classe de B3.**

- Dar com recusa → G1 presa → G2 automática boa. G2 acrescenta os nomes somente ao aviso local. G1 perde autoridade e ninguém publica os nomes na página. Se G2 devolver 404, fecha sem reconciliar os nomes. `_supervisores_script.html:195-204,226-229,628-629,755-759`.
- RED: em `test_smoke_supervisao_campo.py:1282-1297`, exigir exatamente uma ocorrência de Posto Norte em cada aviso e acrescentar a variante G2 com 404.

Os quatro achados atingem o percurso da fatia ou a cura obrigatória da volta. `CLAUDE.md:166-169`.

## FILA

- O aviso de falha de uma releitura isolada pode sobreviver à recuperação por leitura boa, pois seu nó é reaproveitado. `_supervisores_script.html:218,229,622-629`.
- Falha isolada da releitura automática da página retira seu Desfazer mesmo quando os donos continuam iguais. A gaveta conserva sua própria conferência. `_supervisores_script.html:139-148,572-577,783-788`.

## RESPOSTAS

1. **B3 e B4 parcialmente curados.** A autoridade agora impede sucesso, 404 ou erro de rede superados de modificarem a gaveta, nas duas ordens e nos dois chamadores. A leitura vigente decide a substituição ou a falha. Persistem B3, B4 e B6. `_supervisores_script.html:208,534,609-612,755-759`.
2. Entre calcular `pedido` e emitir a releitura não há suspensão assíncrona. Existe caminho sem emissão quando o administrador fecha durante o POST. O resultado é publicado, mas o foco fica sem dono, conforme B5. `_supervisores_script.html:195-229,606-608`. [nao verificado]
3. Os quatro botões são desabilitados na emissão. A falha automática vigente conserva a trava e orienta F5. A leitura boa recria os controles, ressalvado B3. Excluir pendente confere conexão e trava. `_supervisores_script.html:388,572-573,609-629,648,755-759`.
4. Dar guarda os donos esperados de todos os postos. Tirar guarda dono vazio. Excluir não oferece Desfazer. A volta e a releitura automática conferem todos os pares, inclusive postos que não foram visitados. Posto inativo também invalida o ato. Ressalva B4. `_supervisores_script.html:177,201,572-590`; `app/core/views_supervisao_campo.py:23-31`.
5. Na releitura isolada vigente, os nomes são copiados uma vez aos dois avisos. Na concorrente, ocorre B6. Releituras posteriores também podem repetir nomes, pois `contexto.recusa` permanece verdadeiro até outra gravação. `_supervisores_script.html:201,204,226-229,629`.
6. O diff fornecido limita-se ao controlador da Gestão de campo e aos testes. O Cadastro continua consumindo o controlador compartilhado do posto. B5 é regressão da volta. `app/templates/colaboradores/postos.html:61`; `app/templates/core/painel_campo.html:21-22`; `_supervisores_script.html:224`.
7. **Os testes mordem estruturalmente.** R1 cobra autoridade, R2 cobra trava e recuperação, R3/R4 cobram validade do ato e confirmação vencida, R5 cobra foco com página velha. Faltam as quatro reproduções acima. `test_smoke_supervisao_campo.py:1274-1311,1351-1398`. Execução [nao verificado]. [nao verificado]

## NAO VERIFICADO

- HEAD independente e diff medido, pois a cópia não contém `.git`. [nao verificado]
- RED executados, os 30 defeitos plantados, navegador, suíte, pista e produção. [nao verificado] [nao verificado]

## 27/12 12:45 · sessao ac27cd2610f8 · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 4d49ff896fed0806c83a8ff8f24eed828e8fb4ec | proximo: certificar RED e mutantes | onde: app/core/tests/test_copiloto_nao_guarda.py:83

**BLOQUEIOS**

Nenhum demonstrado pelo PRINCIPIO do CLAUDE.md:166-173 nesta primeira leitura.

**FILA**

1. ESMERIL — resposta tardia após encerramento pelo ícone pode repovoar a conversa recém-limpa. Sequência: perguntar, fechar pelo ícone enquanto aguarda, receber resposta, reabrir. Comportamento preexistente pelo diff fornecido. app/templates/core/_copiloto.html:179-192
2. Certificação — a preparação do navegador depende do estado externo da IA. Com módulo indisponível, o botão nasce desabilitado e os testes podem cair por motivo alheio à obra. Determinizar essa precondição. app/core/tests/test_copiloto_nao_guarda.py:83; app/core/context_processors_ia.py:23-33; app/templates/base.html:301-303

**1. Caso de origem**

- Curado na classe para páginas novas. As duas chaves antigas são apagadas sem leitura e cada página possui seu próprio histórico. app/templates/core/_copiloto.html:131-145,168-170
- Sessão vencida: a porta exige autenticação. Depois do novo login, vale a mesma inicialização vazia. app/core/views_ia.py:879-888
- Voltar pelo navegador: o `pageshow` persistido limpa histórico, campo, painel e aviso. app/templates/core/_copiloto.html:194-196
- Duas abas novas possuem históricos independentes. As páginas antigas ainda abertas estão cobertas pelo aceite registrado. app/templates/core/_copiloto.html:143; app/docs/BACKLOG.md:3077
- A limpeza alcança quem só vê Pautas. A casca do colaborador não inclui o copiloto. app/templates/core/_copiloto.html:130-140; app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-40

**2. Proibidos**

- O diff fornecido respeita o corte. O aviso é binário, a conversa reside na página e a porta continua usando a sessão e os escritores existentes. app/templates/core/_copiloto.html:143-170; app/core/views_ia.py:893-905
- Nenhuma alteração de permissão, ferramenta, escritor, Pautas ou migration consta no diff fornecido. Conferência independente do diff pelo Git [nao verificado].
- BACKLOG contém desenho, teto, aceite e independência da RECUSA-DO-ADMIN. app/docs/BACKLOG.md:833,3076-3077

**3. O sim**

- Primeira pergunta com resposta perdida: `respondeu=0` impede a escrita e descarta a proposta. app/templates/core/_copiloto.html:170-180; app/core/views_ia.py:893-899
- Intake e lote pelo chat: resposta recebida corretamente habilita o sim. A proposta continua sujeita aos dez minutos. app/core/views_ia.py:108-126,487-497,893-905
- Lote pelo botão tem confirmação própria, pela porta existente. A consulta da proposta não arma o sim na sessão. app/templates/core/_copiloto.html:217-241; app/chamados/views_cobrar.py:264-335
- Duas perguntas simultâneas na mesma página são impedidas pelo bloqueio do envio. app/templates/core/_copiloto.html:164-181
- Uma resposta anterior bem recebida permite confirmar proposta posterior cuja resposta se perdeu. Isso decorre do aviso cumulativo autorizado pelo corte. app/templates/core/_copiloto.html:143,170-180; app/docs/CORTES.md:2742
- Aba anterior ao pouso envia sem aviso e recebe a recusa prevista no corte. app/core/views_ia.py:895-898; app/docs/CORTES.md:2742

**4. Recusa e ação em curso**

- A proposta é consumida antes da recusa, sem chamar escritor ou IA. O intake pendente conserva seus dados, complemento e lembrete. app/core/views_ia.py:893-899,915-949

**5. Regressões**

- Posição por usuário, aviso de Pautas e abertura pelo botão de Pautas preservados. app/templates/core/_copiloto.html:577-599,629-652; app/templates/base.html:291-297
- A reabertura automática pelo armazenamento sai por decisão expressa do Ronald. app/docs/CORTES.md:2741
- Histórico mantém as últimas seis mensagens, incluindo a pergunta atual. As bolhas continuam usando `textContent`. app/templates/core/_copiloto.html:151-170,207-215

**6. Testes** [nao verificado]

- R1-R6 possuem asserções pertinentes à cura. app/core/tests/test_copiloto_nao_guarda.py:97-188
- R7-R10 cobrem descarte, ausência de escrita, resposta perdida, aplicação única e conservação do intake. app/core/tests/test_copiloto_nao_guarda.py:199-260
- R9 e R10 combinam provas de conservação com as novas recusas. app/core/tests/test_copiloto_nao_guarda.py:218-260
- Relógio congelado para os cenários dependentes de datas. Prazo do Chromium de 120 segundos, orçamento virtual de 6 segundos. app/core/tests/test_copiloto_nao_guarda.py:65,217,238,246; app/core/tests/smoke_processo.py:12; app/core/tests/test_smoke_clique_ia_perguntar.py:144-146

**NAO VERIFICADO**

- Retorno real pelo navegador com resposta ainda em voo após o `pageshow`. R6 exercita o evento sintético após resposta concluída. app/core/tests/test_copiloto_nao_guarda.py:177-188
- Identidade Git da cópia, RED executado na BASE, quinze defeitos plantados, recarga real no Chromium, suíte e produção [nao verificado]. [nao verificado]

## 27/12 12:44 · sessao 4fe601e32fef · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutante | onde: app/chamados/tests/test_resolver_lista.py:316

Acrescentadas três linhas ao teste existente, preservando todas as asserções anteriores (`app/chamados/tests/test_resolver_lista.py:315-319`).

**Mutante x_2:** remover a limpeza de `no_aparelho` em `app/chamados/services/resolver.py:235-236`. A frase preenchida permanecerá após a troca para Resolver, contrariando a nova asserção de valor vazio.

Suite e mutante [nao verificado]. Certificação pendente pelo Code. [nao verificado]

LEI-AKITA: origem=resolver.py:235-236, testemunha=apresentar_linhas, RED=test_resolver_lista.py:316-318, quem-mais-le=views_resolver.py:269,319, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:43 · sessao bdc1ab2e533f · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suite; revisão final opus | onde: app/templates/core/partials/_supervisores_script.html:534

### Construção entregue

- Autoridade da releitura unificada por abertura e série. `_supervisores_script.html:534,611,757`
- Quatro escritores travados durante a releitura, incluindo a confirmação pendente de Excluir. `_supervisores_script.html:388,609`
- Aviso preservado e Desfazer invalidado quando divergem os donos do ato. `_supervisores_script.html:201,572-590`
- Tratamento de 404 e devolução do foco ao quadro. `_supervisores_script.html:213,758`

### RED e mutantes para o Code

Todos os resultados de execução estão **[nao verificado]**.

**R-1** — G2 boa seguida de falha de G1. O teste cobra ações, aviso e foco preservados. `test_smoke_supervisao_campo.py:1282-1286` [nao verificado]

Mutante: retirar a série da autoridade (`_supervisores_script.html:534`).

```javascript
// Cura
const mandaGaveta = (abertura, pedido) => abertura === numeroAberturaDrawer && pedido === serieGaveta;

// Mutante
const mandaGaveta = (abertura, pedido) => abertura === numeroAberturaDrawer;
```

**R-2** — G1 superada e G2 falha. Cobra trava, ausência de segundo POST e recuperação. `test_smoke_supervisao_campo.py:1288-1311`

Mutante: transferir a linha abaixo de `_supervisores_script.html:609` para o tratamento de falha de `gravar`, na linha 218.

```javascript
gavetaSupervisor().querySelectorAll('[data-dar],[data-tirar],[data-excluir],[data-desfazer]').forEach(botao => botao.disabled = true);
```

Mutante adicional da confirmação pendente de Excluir (`_supervisores_script.html:388`).

```javascript
// Cura
if (contexto && (!emCena(contexto) || !linha.isConnected || linha.querySelector('[data-excluir]').disabled)) return;

// Mutante
if (contexto && !emCena(contexto)) return;
```

**R-3** — Transferência de um dos dois postos do ato antes da volta. `test_smoke_supervisao_campo.py:1351-1395`

Mutante: restaurar o aviso depois da conferência (`_supervisores_script.html:589-590`).

```javascript
// Cura
if (local && contexto.aviso) local.querySelector('[data-aviso-gaveta]').replaceWith(contexto.aviso);
montarSupervisor(contexto);

// Mutante
montarSupervisor(contexto);
if (local && contexto.aviso) local.querySelector('[data-aviso-gaveta]').replaceWith(contexto.aviso);
```

**R-4** — Desfazer válido preservado, vencido retirado também automaticamente. `test_smoke_supervisao_campo.py:1365-1380`

Mutante: restringir a conferência à volta do posto (`_supervisores_script.html:574`).

```javascript
// Cura
if (!desfazer.hidden && contexto.vistosAto?.some(visto => !donos.includes(visto))) {

// Mutante
if (contexto.aviso && !desfazer.hidden && contexto.vistosAto?.some(visto => !donos.includes(visto))) {
```

**R-5** — Página velha e gaveta com 404. `test_smoke_supervisao_campo.py:1297`

Mutante: suprimir a linha abaixo (`_supervisores_script.html:213`).

```javascript
if (!paginaRelida) contexto.origem.controle = null;
```

**R-6** — Provas existentes preservadas nas duas cascas. `test_smoke_supervisao_campo.py:1164-1203,1752-1796`

### Diff medido

| Arquivo | Adições | Retiradas | Total | Teto |
|---|---:|---:|---:|---:|
| `_supervisores_script.html` | 28 | 12 | 40 | 40 |
| `test_smoke_supervisao_campo.py` | 99 | 11 | 110 | 110 |

`git diff --check` limpo. AST Python conferida. Verificação sintática JavaScript **[nao verificado]**, pois Node não está disponível.

Consumidores conferidos por leitura em `app/templates/core/painel_campo.html:21-22` e `app/templates/colaboradores/postos.html:61`.

LEI-AKITA: origem=_supervisores_script.html:195, testemunha=_drawer_generico.html:12-54, RED=test_smoke_supervisao_campo.py:1260, quem-mais-le=_supervisores_script.html:750-789, juizes novos=0, padrao=Single Source of Truth.

RED executado, mutantes, navegador, suíte e certificação final **[nao verificado]**. Entrega encaminhada à sessão verificadora. [nao verificado]

## 27/12 12:36 · sessao 9f0710cd7237 · TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit b7e85b4d0ec9d25de1c4923f116eee1d1c8992a5 | proximo: rever D-7 e selar concorrencia real | onde: app/escala/services/cadastro_tipo.py:395

## BLOQUEIOS

**B1 — A trava enfraquecida permite perder uma regeneração de vínculo novo.** Regressão de concorrência, enquadrada em `CLAUDE.md:167-170`.

- B vincula uma pessoa a um tipo ainda sem vínculos, gera suas células e chega ao commit com a trava KEY SHARE da FK, antes de tornar o vínculo visível. [nao verificado]
- A salva novos horários pelo wizard. Com `no_key=True`, pode prosseguir, percorrer a frota ainda vazia e concluir a edição. B confirma o vínculo com células antigas. A trava anterior faria A esperar pelo commit de B nessa ordem de execução. `app/colaboradores/services/vinculo.py:324-373`, `app/escala/services/cadastro_tipo.py:395,454-484`.
- RED proposto com duas conexões, pelas portas `vincular_escala` e `wizard_salvar`, sincronizando a aquisição da FK e conferindo o DNA final. O teste existente verifica somente o SQL emitido. `app/escala/tests/test_cadastro_tipo_service.py:15-21`.
- A reprodução é por leitura estática. Execução efetiva [nao verificado].

## FILA

1. **Lista do admin:** edição pelo Django Admin continua fora da conferência, conforme recorte expresso. `app/escala/admin.py:28`.
2. **ESMERIL:** exclusão entre a primeira leitura e a aquisição da trava pode produzir `DoesNotExist` sem tratamento. Defeito anterior à volta. `app/escala/views_wizard.py:125-144`, `app/escala/services/cadastro_tipo.py:395`.
3. **ESMERIL:** gerador de células pode carregar o tipo antigo, atravessar uma edição e posteriormente criar célula futura com DNA antigo. A leitura antecipada permanece nas duas versões. `app/ponto/portas/celula.py:1658-1694`.

## RESPOSTAS

**1. Caso de origem:** curado pela leitura estática para edições sequenciais. Raiz e filha usam a mesma porta, em gaveta ou página inteira. Criação não recebe marca. Cópia e derivação criam registros próprios. A base permanece preservada na edição. `app/templates/escala/_tipos_resultado.html:16,38`, `app/templates/escala/wizard_tipo_escala.html:19`, `app/escala/services/cadastro_tipo.py:147-188,394-401,503-547`.

**2. Marca:** todos os campos cadastrais editáveis pelo wizard estão cobertos. Horas, listas, HPD vazio/nulo e inteiros recebidos como texto têm normalização. O modo de intervalo é derivado da mesma fonte. Datas, carimbos de regeneração e código ficam fora. `app/escala/services/cadastro_tipo.py:198-273,323-372`.

**3. Ordem:** correta. Relê sob trava, confere antes de `save`, motivo e propagação. A troca da modalidade da trava apresenta B1. `app/escala/services/cadastro_tipo.py:394-442`.

**4. Chamadores:** sem autor e sem visto continuam sem a trava explícita, inclusive o chamado de folga. Com visto e sem autor, passam pela trava e conferência. Com autor e sem visto, mantém-se a releitura com a modalidade de trava alterada. `app/chamados/services/limbo_folgas.py:84`, `app/escala/services/cadastro_tipo.py:394-400`.

**5. Recusa:** folgas, HPD, apelido, horários e motivo retornam pelo formulário reexibido. A marca original permanece. Motivo fica fechado e o aviso aparece na revisão, inclusive na gaveta. `app/escala/views_wizard.py:95-139`, `app/templates/escala/wizard_tipo_escala.html:70,82-106,206-209,235-245,315-362`.

**6. Carga semanal:** nenhuma regressão específica identificada na exigência de motivo. `_foto_cadastro` conserva seu universo e o julgamento continua após a conferência de tela velha. `app/escala/services/cadastro_tipo.py:327-365,400-422`.

**7. Testes:** os casos de origem conferem banco, DNA e ausência de regeneração por A. Clique duplo, reenvio, ausência de visto, motivo e folgas legadas têm asserções pertinentes. O teste da trava é insuficiente para B1. As datas estão fixadas, dentro da vigência de 42 horas. `app/escala/tests/test_wizard_views.py:187-280`, `app/escala/tests/test_cadastro_tipo_service.py:15-21`, `app/core/migrations/0018_carga_semanal.py:13-16`.

## NAO VERIFICADO

- REDs efetivamente executados, nove mutantes, ruff, suíte e comportamento JavaScript no navegador [nao verificado]. [nao verificado]
- Identidade Git da cópia, impacto em produção e concorrência efetiva no PostgreSQL [nao verificado].

## 27/12 12:33 · sessao 5410a08a150a · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: certificação pelo Code (RED, mutantes, ruff e suíte) | onde: app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:49

- **D-1** — O recorte termina na atribuição AST de `_apv`, inclusive, e executa dentro de uma função que devolve `locals()`. O recorte antigo produz `SyntaxError` na compilação estática. O corrigido compila. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:49-61`
- **D-2** — Dublês de `transaction.atomic`, `logging` e `recusou=self.fail`. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:56-58`
- **D-3** — Nome do teste e três conferências preservados integralmente, inclusive `consulta_carimbo.assert_called_once_with([1])`. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:15,63-66`
- **D-4** — Espera por `afterSettle`, sujeita ao prazo existente do Chromium. `app/folha/tests/test_smoke_gestao_folha.py:837`, `app/core/tests/test_smoke_chromium.py:143`
- **D-5** — Censo abaixo. As demais âncoras examinadas continuam localizáveis.

**Defeitos a plantar**

1. Trocar os turnos gravados pelos apurados em `app/folha/views.py:267`.

   Antes:
   ```python
   _abertos_gravados = dict(fechamentos.values_list('colaborador_id', 'turnos_abertos'))
   ```

   Depois:
   ```python
   _abertos_gravados = {f.colaborador_id: f.turnos_abertos for f in _fechs_lido}
   ```

   RED esperado na conferência das travas de aprovação. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:63`

2. Admitir pessoa sem mensal gravado no carimbo em `app/folha/views.py:297`.

   Antes:
   ```python
   if _c in _abertos_gravados and not _travas_txt[_c]
   ```

   Depois:
   ```python
   if not _travas_txt[_c]
   ```

   RED esperado pela consulta com `[1, 3]` em vez de `[1]`. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:66`

3. Perder o texto digitado após falha de rede em `app/templates/folha/gestao.html:73`.

   Antes:
   ```javascript
   busca.defaultValue = busca.value;
   ```

   Depois:
   ```javascript
   busca.defaultValue = '';
   ```

   RED esperado pela divergência do estado após a recusa. `app/folha/tests/test_smoke_gestao_folha.py:832,871`

**D-5 — Censo por leitura estática**

- `app/folha/tests/test_porta_do_export.py:612` — Encontra as três âncoras da porta e sua ordem em `app/folha/views.py:214-233`.
- `app/folha/tests/test_pdf_export_conservacao.py:294` — Encontra `montar_linhas_export` em `app/folha/views.py:308-311`.
- `app/ponto/tests/test_contract_juiz_fechamento.py:117` — Encontra `gerar_dominio_txt` em `app/folha/views.py:168`.
- `app/folha/tests/test_gestao_folha.py:348` — Encontra `_recorte_da_barra` em `app/folha/views_gestao.py:22,145`.
- `app/folha/tests/test_retrato_folha_um_derivador.py:87` — Encontra o módulo dono em `app/folha/retrato_folha.py:25`.
- `app/folha/tests/test_retrato_por_que_por_dia.py:1399,1444` — Encontra o módulo leitor e a função de lavra em `app/folha/retrato_folha.py:1394`.
- `app/chamados/tests/test_e3_r3_c14_sem_banco.py:465-469` — Encontra o comentário, `led_da_linha` e `GRUPOS_PILULA` em `app/folha/retrato_folha.py:200,562,692`.
- `app/chamados/tests/test_e3_r3_c15_sem_banco.py:205,231` — Encontra os dois leitores de frescor em `app/folha/retrato_folha.py:1620,1682`.
- `app/chamados/tests/test_e3_r3_c16_sem_banco.py:128,143` — Encontra `frescor_dos_retratos` e `competencias_do_retrato` em `app/folha/retrato_folha.py:1602,1620`.
- `app/chamados/tests/test_e3_r3_c17_sem_banco.py:72,268` — Encontra `competencias_do_retrato` e sua documentação em `app/folha/retrato_folha.py:1602-1609`.
- `app/chamados/tests/test_e3_degrau_dono_e_porta.py:958-971` — Encontra mapas e funções do recorte em `app/folha/retrato_folha.py:218,268,271,394,422,436,1387,1394`.
- `app/chamados/tests/test_raiz_disputa_col265.py:128-135` — Encontra os mapas e funções solicitados em `app/folha/retrato_folha.py:126,218,394,479,495,511`.
- `app/chamados/tests/e3_portas_apoio.py:139-151` — Encontra mapas e funções de portas em `app/folha/retrato_folha.py:1152-1181`. Consumidores em `app/chamados/tests/test_e3_r3_c11_sem_banco.py:68,346` e `app/chamados/tests/e3_v8_apoio.py:75`.
- `app/chamados/tests/test_e3_r3_c4_sem_banco.py:27-29` e `app/folha/tests/test_ferias_com_batida.py:159` — Encontram o módulo completo para carregamento em memória.
- `app/core/tests/test_medida_turno_do_par.py:393` — Encontra o sítio nomeado `frescor_dos_retratos` em `app/folha/retrato_folha.py:1620`.

**Entrega:** dois arquivos de teste alterados, 9 inserções e 6 remoções. Compilação estática e `git diff --check` conferidos. Resultado dos testes, mutantes, ruff e suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:49, testemunha=app/folha/views.py:256-298, RED=app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:15, quem-mais-le=censo D-5, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:32 · sessao 0641401044dc · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | fila 1 | commit 453e83244fab202a7c1e9617c5623a649033b6f3 | proximo: Ronald decidir sobre reforço do teste x_1 | onde: app/chamados/tests/test_resolver_lista.py:316

- **Lista** — a coluna e a célula existem exclusivamente em Cobrar. `app/templates/chamados/resolver.html:77,93`.
- **Gaveta** — o defeito pode mudar o HTML bruto de `data-primeiro-aparelho`. O JavaScript só lê seu valor quando encontra a célula correspondente. `app/templates/chamados/partials/_resolver_pessoa.html:9`; `app/templates/chamados/partials/_js_resolver.html:449-451`.
- **Caso que muda de lado** — a releitura refaz o recorte pelo lado solicitado e remove a linha se acabarem seus casos nesse lado. `app/chamados/services/resolver.py:240-269`; `app/templates/chamados/partials/_js_resolver.html:436-441`.
- **Cobrar recebe caso vindo de Resolver** — o primeiro caso é recalculado depois do filtro por lado, tanto na lista quanto na gaveta. `app/chamados/views_resolver.py:253,268-270,316-319`.
- **Troca de aba com gaveta aberta** — substitui a tabela inteira, fecha a gaveta e invalida releituras antigas. `app/templates/chamados/partials/_js_resolver.html:79-101,173-184,479`.
- **Outros templates** — `modal_fio.html:165` e `_pergunta_card.html:34`, ambos em `app/templates/chamados/partials/`, leem o atributo da pergunta, produzido independentemente do dicionário da linha. `app/chamados/services/pergunta_no_aparelho.py:59-76`.
- **API, exportação e gravação** — os dois consumidores de `apresentar_linhas` terminam em renderização HTML. Os POSTs seguem suas próprias portas. `app/chamados/views_resolver.py:114,269,288,319,359,393-444`.
- **Comparações** — `test_2_7` compara duas saídas sujeitas à mesma limpeza. `app/chamados/tests/test_resolver_lista.py:257`. O auxiliar `lista()` dos testes de autoridades chama o enriquecimento anterior à limpeza. `app/chamados/tests/test_resolver_lista_autoridades.py:517-520,683-688,702-705`.
- **Fila 1** — `test_2_9` verifica o vazio numa batida sem pergunta emitida. `app/chamados/tests/test_resolver_lista.py:297-316`.

**Menor teste** — acrescentar após `app/chamados/tests/test_resolver_lista.py:315`, reaproveitando a linha de Cobrar cujo valor preenchido já foi confirmado.

```python
self.assertEqual(resolver.apresentar_linhas(
    [dict(linha, lado=resolver.RESOLVER)],
    agora=hora(12, dia=date(2026, 12, 26)))[0]['no_aparelho'], '')
```

Essa asserção detecta diretamente a retirada da limpeza, por leitura de `app/chamados/services/resolver.py:235-237`.

**[nao verificado]** Execução do teste proposto, ocorrência em produção e consumidores externos do HTML bruto. Nenhum efeito funcional adicional encontrado na cópia. [nao verificado]

## 27/12 12:32 · sessao 4f9317fca951 · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: achado | proximo: Code ajustar os dois testes fora de ARQUIVOS e certificar RED, mutantes e suite | onde: app/ponto/tests/test_aviso_abono_dia_trabalhado.py:49

## Construção

Cura entregue na cópia sobre a BASE `9383b4181dba6fabbc861fc6917851ac50c7e170`, dentro do teto. Aval compatível com `app/docs/CORTES.md:2737` e `app/docs/LEIS.md:798`.

| Decisão | Implementação |
|---|---|
| N-1 | Histórico em memória, alimentado pelas duas funções de bolha. Envio das últimas seis mensagens. `app/templates/core/_copiloto.html:143-170,215` |
| N-2 | Retiradas a restauração da conversa e a persistência da abertura. `app/templates/core/_copiloto.html:143-199` |
| N-3 | Remoção das duas chaves antes da guarda de acesso ao painel. `app/templates/core/_copiloto.html:131-134` |
| N-4 | Ícone limpa memória e tela. X apenas oculta. `app/templates/core/_copiloto.html:147-149,188-199` |
| N-5 | `pageshow` persistido fecha o painel e reinicia a conversa e o aviso. `app/templates/core/_copiloto.html:136,194-196` |
| N-6 | `respondeu` inicia em zero e passa a um após HTTP bem-sucedido e leitura do JSON da pergunta. `app/templates/core/_copiloto.html:143,170-180` |
| N-7 | Confirmação sem `respondeu=1` consome a proposta e devolve `proposta_nao_mostrada`, solicitando novo pedido. `app/core/views_ia.py:893-899` |
| N-8 | Caminho existente do intake e da pergunta comum preservado. `app/core/views_ia.py:910-949` |
| N-9 | Preferência de posição por usuário preservada. `app/templates/core/_copiloto.html:580-596` |
| N-10 | Adequados os sete arquivos de testes autorizados, exclusivamente com `respondeu=1`. `app/core/tests/test_ia_cobrar.py:99`, `app/core/tests/test_ia_declarar_dia.py:138`, `app/core/tests/test_ia_escala_com_sim.py:64`, `app/core/tests/test_ia_escreve_com_sim.py:70`, `app/core/tests/test_ia_intake.py:53`, `app/core/tests/test_haiku_cirurgico.py:59`, `app/chamados/tests/test_fila_validar_lote.py:488` |

## Quem mais lê

Dois consumidores de confirmação encontrados fora de ARQUIVOS, declarados para ajuste pelo Code conforme o brief.

- `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:49` envia `sim` diretamente.
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:133` centraliza as perguntas de várias confirmações, inclusive a de `:475`.

O servidor continua consumindo o histórico por `_fio_do_pedido`. A proposta e o escritor permanecem nos sítios existentes. `app/core/views_ia.py:69-86,108-126,155-157,159-193,936`

O BACKLOG já registra o desenho, o teto, o aceite das páginas anteriores e a independência da RECUSA-DO-ADMIN. `app/docs/BACKLOG.md:833,3076-3077`

## RED-CERTO

Todos os testes novos estão em `app/core/tests/test_copiloto_nao_guarda.py`. Motivos do RED identificados por leitura, com execução **[nao verificado]**.

| RED | Motivo esperado na BASE | Teste | [nao verificado]
|---|---|---|
| R-1 | A conversa legada reabre no painel de B e integra o histórico antigo. | `:97` |
| R-2 | As chaves legadas permanecem nas contas com IA e nas contas com Pautas. | `:97,114` |
| R-3 | Perguntar grava novas chaves de conversa. | `:119` |
| R-4 | O comportamento de encerramento e ocultação usa armazenamento e o POST omite `respondeu`. | `:138` |
| R-5 | Os pedidos omitem o aviso. O teste diferencia rede, HTTP 500, JSON inválido, proposta do botão e sucesso. | `:159` | [nao verificado]
| R-6 | A BASE carece do reinício pelo `pageshow` persistido. | `:177` |
| R-7 | A confirmação sem o aviso chega ao escritor do lote. | `:205,218` |
| R-8 | A proposta armada cuja resposta se perdeu pode ser aplicada pelo `sim` seguinte. | `:234` | [nao verificado]
| R-9 | Cobertura de conservação, combinada com R-7 para lote e R-10 para férias. Com `1`, deve escrever uma vez. | `:218,247` |
| R-10 | Exercita intake, lembrete e complemento sem aviso. O RED do mesmo teste ocorre quando o `sim` sem aviso escreve na BASE. | `:247` | [nao verificado]

As asserções de conservação de R-9 e R-10 já correspondem ao comportamento esperado da BASE. Foram incorporadas a testes que também cobram a nova recusa. [nao verificado]

## Defeitos a plantar individualmente

Trechos abaixo são substituições propostas para o certificador. Resultado dos plantios **[nao verificado]**.

**M-1 — Guardar volta a persistir.** `app/templates/core/_copiloto.html:145`

```javascript
historico.push({q:quem,t:texto}); [nao verificado]
```

Para:

```javascript
historico.push({q:quem,t:texto}); [nao verificado]
localStorage.setItem('hxIaFio',JSON.stringify(historico));
```

Cobra R-3, `app/core/tests/test_copiloto_nao_guarda.py:119`.

**M-2 — Limpeza após a saída de quem só vê Pautas.** Mover:

```javascript
try{localStorage.removeItem('hxIaFio');localStorage.removeItem('hxIaAberto');}catch(e){}
```

De `app/templates/core/_copiloto.html:131` para imediatamente depois de:

```javascript
if(!b||!p)return;
```

Cobra R-2, `app/core/tests/test_copiloto_nao_guarda.py:114`.

**M-3 — Limpar uma chave apenas.** `app/templates/core/_copiloto.html:131`

```javascript
try{localStorage.removeItem('hxIaFio');localStorage.removeItem('hxIaAberto');}catch(e){}
```

Para:

```javascript
try{localStorage.removeItem('hxIaFio');}catch(e){}
```

Cobra R-2, `app/core/tests/test_copiloto_nao_guarda.py:114`.

**M-4 — Apagar também a posição.** `app/templates/core/_copiloto.html:131`

```javascript
try{localStorage.removeItem('hxIaFio');localStorage.removeItem('hxIaAberto');}catch(e){}
```

Para:

```javascript
try{localStorage.clear();}catch(e){}
```

Cobra R-2, `app/core/tests/test_copiloto_nao_guarda.py:114-117`.

**M-5 — Histórico sem mensagens da página.** `app/templates/core/_copiloto.html:168`

```javascript
var hist=historico.slice(-6).map(function(m){return {quem:(m.q==='Voce'?'admin':'ia'),texto:m.t};});
```

Para:

```javascript
var hist=[];
```

Cobra R-4, `app/core/tests/test_copiloto_nao_guarda.py:138-155`.

**M-6 — Encerramento limpa somente a tela.** `app/templates/core/_copiloto.html:147-150`

```javascript
function limpar(){
  historico=[];
  fio.innerHTML='';
}
```

Para:

```javascript
function limpar(){
  fio.innerHTML='';
}
```

Cobra R-4, `app/core/tests/test_copiloto_nao_guarda.py:155`.

**M-7 — X encerra a conversa.** `app/templates/core/_copiloto.html:197-199`

```javascript
fec.addEventListener('click',function(){
  p.style.display='none'; b.classList.remove('hx-ia-aberto');
});
```

Para:

```javascript
fec.addEventListener('click',function(){
  p.style.display='none'; b.classList.remove('hx-ia-aberto'); limpar();
});
```

Cobra R-4, `app/core/tests/test_copiloto_nao_guarda.py:138-150`.

**M-8 — Aviso ligado antes da resposta.** `app/templates/core/_copiloto.html:170`

```javascript
fd.append('respondeu',respondeu);
```

Para:

```javascript
respondeu=1; fd.append('respondeu',respondeu);
```

Cobra R-5, `app/core/tests/test_copiloto_nao_guarda.py:173`.

**M-9 — Aviso ligado na falha.** `app/templates/core/_copiloto.html:180`

```javascript
.catch(function(e){bolha('IA-HASNER','Nao consegui falar com o assistente agora ('+e.message+').','#fee2e2');})
```

Para:

```javascript
.catch(function(e){respondeu=1;bolha('IA-HASNER','Nao consegui falar com o assistente agora ('+e.message+').','#fee2e2');})
```

Cobra R-5, `app/core/tests/test_copiloto_nao_guarda.py:173`.

**M-10 — Proposta do botão liga o aviso.** `app/templates/core/_copiloto.html:215`

```javascript
guardar('IA-HASNER',texto);
```

Para:

```javascript
respondeu=1;guardar('IA-HASNER',texto);
```

Cobra R-5, `app/core/tests/test_copiloto_nao_guarda.py:159-173`.

**M-11 — Volta pela memória perde o reinício.** `app/templates/core/_copiloto.html:195`

```javascript
if(e.persisted){p.style.display='none'; b.classList.remove('hx-ia-aberto'); limpar(); txt.value=''; respondeu=0;}
```

Para:

```javascript
if(!e.persisted){p.style.display='none'; b.classList.remove('hx-ia-aberto'); limpar(); txt.value=''; respondeu=0;}
```

Cobra R-6, `app/core/tests/test_copiloto_nao_guarda.py:177-188`.

**M-12 — Servidor aceita aviso ausente.** `app/core/views_ia.py:896`

```python
if request.POST.get('respondeu') != '1':
```

Para:

```python
if request.POST.get('respondeu', '1') != '1':
```

Cobra R-7, `app/core/tests/test_copiloto_nao_guarda.py:209,218-224`.

**M-13 — Recusa conserva a proposta viva.** `app/core/views_ia.py:895-899`

```python
del request.session[PROPOSTA_NA_SESSAO]
if request.POST.get('respondeu') != '1':
    return JsonResponse({'resposta': 'Esta pagina ainda nao mostrou nenhuma proposta. Voce precisa pedir de novo.',
                         'motivo': 'proposta_nao_mostrada'})
resp = _aplicar_proposta(request, proposta)
```

Para:

```python
if request.POST.get('respondeu') != '1':
    return JsonResponse({'resposta': 'Esta pagina ainda nao mostrou nenhuma proposta. Voce precisa pedir de novo.',
                         'motivo': 'proposta_nao_mostrada'})
del request.session[PROPOSTA_NA_SESSAO]
resp = _aplicar_proposta(request, proposta)
```

Cobra R-7, `app/core/tests/test_copiloto_nao_guarda.py:213-215`.

**M-14 — Recusa cai no serviço de IA.** `app/core/views_ia.py:894`

```python
if proposta and _e_um_sim(pergunta):
```

Para:

```python
if proposta and _e_um_sim(pergunta) and request.POST.get('respondeu') == '1':
```

Cobra R-7, `app/core/tests/test_copiloto_nao_guarda.py:210`.

**M-15 — Derruba a ação em curso.** `app/core/views_ia.py:915`

```python
_ik_estado = _intake_vivo(request)
```

Para:

```python
if request.POST.get('respondeu') != '1':
    request.session.pop(INTAKE_NA_SESSAO, None)
_ik_estado = _intake_vivo(request)
```

Cobra R-10, `app/core/tests/test_copiloto_nao_guarda.py:247-254`.

## Teto conferido

| Diff | Adicionadas/alteradas | Removidas | Saldo |
|---|---:|---:|---:|
| Produto | 19 | 27 | 21 de 40 |
| Testes novos | 260 | 0 | 0 de 260 | [nao verificado]
| Adequações N-10 | 23 | 23 | — |

Contagem por `git diff --numstat` e tamanho de `app/core/tests/test_copiloto_nao_guarda.py:1-260`. Os nove arquivos Python passaram pela análise sintática com `ast.parse`.

**Pendências de certificação:** execução do RED na BASE, mutantes, Chromium, suíte e efeito em produção **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/templates/core/_copiloto.html:143,app/core/views_ia.py:894, testemunha=app/templates/core/_copiloto.html:168, RED=app/core/tests/test_copiloto_nao_guarda.py:97,218, quem-mais-le=app/core/views_ia.py:69,app/ponto/tests/test_aviso_abono_dia_trabalhado.py:49,app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:133, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:29 · sessao c4ca71ea7b53 · TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes, ruff e suite | onde: app/escala/services/cadastro_tipo.py:400

Cura e oito testes entregues na cópia. 30 linhas de produto e 129 de teste acrescentadas, com 8 e 1 retiradas, respectivamente. Sintaxe Python conferida. RED, mutantes, ruff e suíte [nao verificado]. [nao verificado]

## Decisões

- **D-1** — Marca SHA-256 da foto normalizada e dos seis campos adicionais. Campo escondido na edição. `cadastro_tipo.py:368`, `wizard_tipo_escala.html:19`.
- **D-2** — Conferência sob trava, antes da gravação e da exigência de motivo. `cadastro_tipo.py:394-404`.
- **D-3** — Envio equivalente ao cadastro atual permitido. `cadastro_tipo.py:400`.
- **D-4** — Ausência de `visto` preserva o comportamento anterior. `cadastro_tipo.py:396`.
- **D-5** — Recusa com o aviso solicitado, formulário preenchido e caixa Motivo fechada. `views_wizard.py:134-139`, `wizard_tipo_escala.html:206-207`.
- **D-6** — Reexibição conserva a marca recebida no POST. `views_wizard.py:102`.
- **D-7** — Trava `select_for_update(no_key=True)`. `cadastro_tipo.py:395`.
- **D-8** — Remoção dos espaços dos dias de folga. `views_wizard.py:106`.

## RED-CERTO — mutantes a plantar

| Regra | Teste que deve detectar | Antes → depois do plantio | [nao verificado]
|---|---|---|
| D-1 | `test_marca_inclui_nome_e_permissao_he`, `test_wizard_views.py:229` | `foto.update(...)` → remover a inclusão dos campos adicionais |
| D-2 | `test_tela_velha_gaveta` e `test_tela_velha_pagina`, `test_wizard_views.py:222-226` | Conferência em `cadastro_tipo.py:400-401` → remover a conferência. Os testes cobram recusa, preservação do cadastro e da célula de B e ausência de regeneração por A. | [nao verificado]
| D-3 | `test_clique_duplo`, `test_wizard_views.py:242` | Condição completa → retirar `and marca_cadastro(tipo) != marca_atual` |
| D-4 | `test_sem_visto_aceita_edicao_legada`, `test_wizard_views.py:252` | `if visto is not None and not criar` → `if not criar` |
| D-5 | Dois testes de tela velha, `test_wizard_views.py:210-212` | `except (MotivoCargaObrigatorio, TelaVelha)` → `except MotivoCargaObrigatorio`. Em mutante separado, retirar `and not tela_velha` do template. | [nao verificado]
| D-6 | `test_motivo_preserva_visto_e_permite_corrigir` e reenvio da tela velha, `test_wizard_views.py:261` e `:208-214` | Marca recebida no POST → recalcular `marca_cadastro(tipo)` na recusa |
| D-7 | `test_edicao_trava_tipo_sem_travar_novo_vinculo`, `test_cadastro_tipo_service.py:15` | `select_for_update(no_key=True)` → `select_for_update()` |
| D-8 | `test_folgas_legadas_com_espaco`, `test_wizard_views.py:273` | `dia.strip()` → `dia` |

Resultados esperados dos mutantes [nao verificado].

## Outros escritores fora da conferência

- Admin Django — `escala/admin.py:28`, `cadastro_tipo.py:488-491`.
- Chamado de folga — `chamados/services/limbo_folgas.py:84`.
- Reclassificação da base — `cadastro_tipo.py:141`.
- Criação por cópia e derivação — `cadastro_tipo.py:505`, `:547`.
- Exclusão — `cadastro_tipo.py:529`.

LEI-AKITA: origem=app/escala/services/cadastro_tipo.py:400, testemunha=app/escala/views_wizard.py:102, RED=app/escala/tests/test_wizard_views.py:222-226, quem-mais-le=app/escala/views_wizard.py:244 e app/escala/tests/test_carga_do_tipo.py, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:28 · sessao ee2d04b464cc · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · leitura · origem=Code

RESUMO: achado | proximo: volta 2, curar a classe inteira | onde: app/templates/core/partials/_supervisores_script.html:204
DECISAO: continuar | mesma classe: sim | lei: «Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia» CLAUDE.md:167-169

## 1. Comparação dos bloqueios

- **B3 — Sim.** B1 conferia uma abertura cuja identidade podia mudar durante a navegação (x_3, `_supervisores_script.html:565,580,630-631`). B3 confere a abertura na falha, mas abertura e série no sucesso. A classe é a mesma: resposta superada ainda manda na gaveta. Também reproduz B2 pela permanência de ações sobre uma fotografia vencida. `_supervisores_script.html:204-215,597-599`.
- **B4 — Sim.** B2 mantinha Dar disponível depois de a fotografia perder validade (x_3, `_supervisores_script.html:190-208`). B4 restaura Desfazer sem conferir a fotografia que acaba de chegar. A classe é a oferta de uma ação cuja condição deixou de valer. `_supervisores_script.html:579,648-651`.

## 2. Pelo PRINCÍPIO

**B3 bloqueia nas duas ordens.** `CLAUDE.md:166-169`.

- G2 boa → G1 falha: a resposta atrasada desabilita Dar, Tirar e Excluir sobre a fotografia nova. O administrador perde ações válidas. Se a falha antiga for 404, pode até fechar a gaveta atual. `_supervisores_script.html:204-215`.
- G1 boa, já superada → G2 falha: a primeira resposta é descartada e a segunda apenas informa a falha. Terminado `gravar`, a fotografia antiga volta a ficar operável. `_supervisores_script.html:218-219,599,740-744`.
- Um novo Dar ou Tirar envia os donos vistos. Se divergirem dos donos atuais, o servidor recusa o lote inteiro. Se coincidirem e o destinatário continuar elegível, a operação pode ser aceita. Não há demonstração de gravação silenciosa de dono errado. `_supervisores_script.html:638-641`, `app/core/views_supervisao_campo.py:165-199`, `app/colaboradores/services/estrutura.py:229-240`.

**B4 bloqueia como regressão da volta 1 e descumprimento de D-5 de x_6.** `CLAUDE.md:167-169`.

- Dar → POST de atribuição → abrir posto → transferir pela mesma porta → voltar → restaurar Desfazer antigo → POST de Desfazer → recusa 409. `_supervisores_script.html:579,638-651`, `_gaveta_posto_script.html:241-264`, `app/core/views_supervisao_campo.py:202-204,253-262`.
- O servidor confere tanto o último ato quanto o dono atual. O administrador perde a confiança na ação oferecida e precisa refazer o percurso. O novo supervisor conserva o posto. `app/colaboradores/services/estrutura.py:248-262`.

## 3. Decisão pela lei viva

- **Impacto:** o dado fornecido registra 216 postos, 211 sem supervisor e cinco com supervisor. `app/docs/BACKLOG.md:3060`. O aval declara impacto de zero colaboradores e zero minutos de folha. Incidência efetiva dos bloqueios em produção [nao verificado].
- **Saída existente:** a própria releitura entrega donos, elegibilidade e postos ativos. Os escritores já recusam conflitos. `app/core/views_painel_campo.py:154-168`, `app/colaboradores/services/estrutura.py:212-238`.
- **DECIDIDO PELA LEI ENTRADA-DE-OBRA (3) e (5): continuar | contestavel.** A cura cabe no controlador existente e preserva o pedido de produto. Resta uma volta autorizada. `CLAUDE.md:270-281`.
- MENOS-E-MAIS favorece reunir as guardas existentes e usar os dados já lidos. `CLAUDE.md:179-184`.

## 4. Menor cura da classe

**Escolho (a).** A opção (b) deixa a falha antiga fechar a gaveta, alterar o aviso ou tomar o foco. `_supervisores_script.html:204-227`.

Antes, existem três condições distintas:

```javascript
if (abertura !== numeroAberturaDrawer || pedido !== serieGaveta) return [];
if (abertura === numeroAberturaDrawer && emCena(contexto) && gavetaSupervisor()) {
if (contexto && emCena(contexto) && gavetaSupervisor()) {
```

`_supervisores_script.html:599,204,223`.

Depois, uma única pergunta para a releitura completa, reutilizando os dois números existentes:

```javascript
const mandaGaveta = (abertura, pedido) =>
  abertura === numeroAberturaDrawer && pedido === serieGaveta;
```

Proposta sobre `_supervisores_script.html:528-529,594-599`.

- Cada chamador captura abertura e série na emissão. Sucesso, falha, fechamento, aviso de releitura e foco consultam a mesma pergunta antes de modificar a gaveta. `_supervisores_script.html:195-227,594-624,740-744`.
- Ao começar a releitura, desabilitar Dar, Tirar, Excluir e Desfazer. A leitura vigente bem-sucedida libera as ações permitidas pela fotografia nova, inclusive o botão Desfazer cujo nó é reaproveitado. `_supervisores_script.html:594-616`, `_supervisor_gaveta.html:10-42`.
- Publicar o resultado do POST na abertura de origem antes de esperar sua releitura. Assim, uma releitura superada pode perder a autoridade sobre a gaveta sem deixar o aviso preso em «Gravando…». A página continua recebendo o resultado do POST. `_supervisores_script.html:164-184,195-227`.

**G2 boa → G1 falha:** G2 libera os botões. G1 perde a autoridade e não altera nada na gaveta.

**G1 superada → G2 falha:** G1 não libera os botões. G2 apresenta a falha e conserva a trava até nova leitura boa. Proposta sobre `_supervisores_script.html:204-215,594-624,740-744`.

## 5. Desfazer

Conservar o aviso e retirar o Desfazer quando algum posto daquele ato já não tiver o dono esperado. O POST já fornece os IDs em `campos.visto` e o destino em `campos.supervisor`, vazio quando se tira um posto. `_supervisores_script.html:370-372,638-643`.

Guardar esses pares juntamente com o último ato. Conferi-los usando `vistos(fotografia(local))` da leitura que entrou. A comparação abrange todos os postos do ato, inclusive os que não foram visitados. `_supervisores_script.html:19,370,558-568`.

Aplicar a mesma conferência à releitura automática, que atualmente também reaproveita o aviso anterior. Se o botão da página corresponder ao mesmo ato comprovadamente vencido, retirar esse botão também. `_supervisores_script.html:442,579,611-612`.

A fotografia de donos não prova a validade integral do ato quando um posto sai e retorna ao mesmo dono entre leituras. Essa decisão permanece na porta de Desfazer. `app/colaboradores/services/estrutura.py:254-258`.

## 6. Item da fila

**Cabe.** Quando o 404 fechar a gaveta e a página não tiver sido relida, retirar o controle específico de `contexto.origem` antes do fechamento. `devolverFoco` já dispõe do quadro correspondente para receber o foco. `_supervisores_script.html:204-220,332-337,758-764`.

O aviso de F5 permanece como saída para a página cuja leitura falhou. `_supervisores_script.html:190-193`.

## 7. Censo da gaveta

Além dos exemplos B3 e B4, a volta precisa fechar:

- Falha automática vigente, inclusive 404, pelo caminho `relerHistorico`. Hoje ela apenas escreve um aviso. `_supervisores_script.html:740-744`.
- Aviso, nomes dos postos mudados e foco publicados por `gravar` depois de uma releitura superada. A leitura nova deve assumir a reconciliação. `_supervisores_script.html:199-227`. [nao verificado]
- Desfazer preservado durante a falha e durante a substituição automática do corpo. `_supervisores_script.html:213,611-612`.
- Excluir com confirmação pendente enquanto entra outra fotografia. Depois da confirmação, conferir também se o corpo de origem continua vigente e operável. `_supervisores_script.html:374-385`.

As demais portas examinadas já possuem proteção pertinente: abertura inicial e volta pela identidade da casa, atividade e Histórico pela abertura, série própria e seção conectada, página pela série de leitura. `_drawer_generico.html:12-54`, `_supervisores_script.html:230-251,574-585,700-725,752-764`.

Execução das reproduções e contagem definitiva da cura [nao verificado]. A cópia não contém metadados Git para confirmar o HEAD [nao verificado].

## 8. Pedido ao construtor

PAPEL: construir
OBRA: GESTAO-DE-CAMPO-PAGINA-UNICA-F2, volta 2 de 2
APETITE: 1 passada, teto de 40 linhas de produção e 110 de teste, somando inclusões e retiradas. [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)
CASO-DE-ORIGEM: administrador recebe recusa com duas releituras concorrentes e depois visita um posto transferido → somente a leitura vigente determina as ações disponíveis e o aviso do ato vencido volta sem Desfazer.
ARQUIVOS: app/templates/core/partials/_supervisores_script.html, app/core/tests/test_smoke_supervisao_campo.py

leitores:
- Identidade da abertura da casa, app/templates/core/_drawer_generico.html:12-54.
- Fotografia dos postos e donos, app/templates/core/partials/_supervisores_script.html:19,130-135.
- Universo da gaveta e resposta 404, app/core/views_painel_campo.py:154-168.
- Disparo de releitura pela gaveta do posto, app/templates/colaboradores/partials/_gaveta_posto_script.html:188,267-271.

escritores:
- Gravar, relerSupervisor, montarSupervisor e carregarSupervisor, app/templates/core/partials/_supervisores_script.html:160-227,558-624.
- Aviso, Desfazer e confirmação de Excluir, app/templates/core/partials/_supervisores_script.html:139-148,374-385,638-651.
- Portas existentes de atribuição, retirada e Desfazer, app/core/views_supervisao_campo.py:189-204,253-262.

decisoes:
- D-1. Unificar a autoridade da releitura pela abertura capturada e série existente. Consultá-la em todos os caminhos que modificam a gaveta, app/templates/core/partials/_supervisores_script.html:204-227,594-624,740-744.
- D-2. Travar os quatro escritores no início da releitura e soltar somente após leitura vigente boa. Tratar também a confirmação pendente de Excluir, app/templates/core/partials/_supervisores_script.html:213,374-385,638-645.
- D-3. Preservar o resultado do POST e atribuir aviso de mudança, falha e foco à releitura vigente. Tratar 404 também pela releitura automática, app/templates/core/partials/_supervisores_script.html:195-227,740-744.
- D-4. Conservar o texto do aviso e retirar o Desfazer cujo posto mudou de dono, inclusive na releitura automática. Usar os pares de posto e dono esperado do ato e a fotografia existente, app/templates/core/partials/_supervisores_script.html:370,579,611-612,638-651.
- D-5. No fechamento por 404 com página velha, devolver foco ao quadro, app/templates/core/partials/_supervisores_script.html:206-220,332-337.
- D-6. Orçamento estimado de produção em 40 linhas, com prioridade para as guardas compartilhadas e reaproveitamento das provas existentes. Diff efetivo [nao verificado]. Ultrapassado o teto, aplicar CLAUDE.md:277-281.

RED:
- R-1. G2 boa, G1 falha depois. Cobrar ações válidas, aviso e foco preservados. Plantar a guarda de falha somente por abertura, app/core/tests/test_smoke_supervisao_campo.py:1260-1310.
- R-2. G1 boa superada, G2 falha. Cobrar nenhum segundo POST, inclusive Excluir, e recuperação por leitura boa. Plantar a trava somente no tratamento da falha de gravar, app/core/tests/test_smoke_supervisao_campo.py:1260-1310.
- R-3. Dar dois postos, visitar um deles e transferir um posto do ato antes da volta. Cobrar texto preservado e Desfazer indisponível. Plantar a restauração integral do aviso, app/core/tests/test_smoke_supervisao_campo.py:921-945.
- R-4. Preservar Desfazer quando os donos do ato permanecem iguais e invalidá-lo também por releitura automática. Plantar a conferência exclusiva na volta do posto, app/core/tests/test_smoke_supervisao_campo.py:921-945,1312-1348.
- R-5. Página falha e gaveta devolve 404. Cobrar foco no quadro. Plantar a devolução ao controle da linha velha, app/core/tests/test_smoke_supervisao_campo.py:1260-1310.
- R-6. Preservar as provas B1/B2 e de atividade atrasada nas duas cascas, app/core/tests/test_smoke_supervisao_campo.py:1164-1202,1664-1708.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, mecanismo novo, rota, campo persistente, migration, escritor novo, segunda conta, CSS novo, alteração da gaveta compartilhada, espera fixa, afrouxar provas existentes, executar suite ou navegador nesta construção, gravar produção ou criar commit. Import novo vai no topo do arquivo. [nao verificado]

ENTREGA: RED e mutantes com trecho literal antes e depois, contagem do diff dentro dos dois tetos, consumidores conferidos, regressões preservadas, resultado e referências no r.md, seguido de verificação final pela sessão. LEI-AKITA com juízes novos=0 e padrão=Single Source of Truth. `CLAUDE.md:175-178,277-281`.

## 27/12 12:28 · sessao 5d85501a675a · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: volta 2, curar a classe inteira | onde: app/templates/core/partials/_supervisores_script.html:204
DECISAO: continuar | mesma classe: sim | lei: CLAUDE.md:166-169,231-234,277-281

## 1. Comparação das classes

- **B3: sim.** B1: «A identidade da abertura é mutável». B3: «A guarda de série protege a resposta bem-sucedida, enquanto o tratamento da falha verifica somente a abertura». É a mesma concorrência, agora dentro de uma abertura. Também reproduz a consequência de B2, deixando ações antigas operáveis. app/templates/core/partials/_supervisores_script.html:204-215,594-599,742-744
- **B4: sim, pela classe de B2.** B2: «Recusa deixa uma gaveta inválida operável». B4: «A volta ressuscita um Desfazer vencido». Nos dois casos, a ação oferecida perdeu sua validade perante o servidor. app/templates/core/partials/_supervisores_script.html:579,648-651; app/colaboradores/services/estrutura.py:237-258

## 2. Bloqueiam pelo PRINCIPIO

**B3 bloqueia.**

- POST do posto fica preso → admin abre supervisor → Dar recebe 409 → começa G1 → POST do posto termina → `postos:mudaram` dispara G2. app/templates/colaboradores/partials/_gaveta_posto_script.html:167-188,267-271; app/templates/core/partials/_supervisores_script.html:195-199,767-774
- G2 boa seguida de G1 falha inutiliza os botões da fotografia nova. Na ordem inversa, G1 superada seguida de G2 falha deixa a fotografia antiga operável. app/templates/core/partials/_supervisores_script.html:213,599,611-616,743
- Um segundo POST com dono divergente recebe 409 integral. Se os donos e demais condições ainda conferirem, o ato pedido pode ser gravado. Não há prova de sobrescrita indevida do dono. O admin perde a possibilidade de trabalhar com uma fotografia confiável. app/core/views_supervisao_campo.py:253-262; app/colaboradores/services/estrutura.py:209-245
- Bloqueia por regressão da volta e descumprimento da recuperação exigida na fatia. CLAUDE.md:166-169

**B4 bloqueia.**

- Dar → entrar no posto → transferir pela mesma porta de supervisão → voltar → restaurar o aviso antigo inteiro → clicar Desfazer. app/templates/colaboradores/partials/_gaveta_posto_script.html:241-264; app/templates/core/partials/_supervisores_script.html:579,642-651
- O servidor compara o último ato e o dono atual de cada posto. Recusa integralmente o Desfazer vencido. O novo supervisor conserva seus postos, mas o admin recebe uma ação inválida. app/colaboradores/services/estrutura.py:248-258; app/core/views_supervisao_campo.py:202-204,258-262
- Bloqueia por regressão introduzida na volta 1 e descumprimento de D-5 fornecido em x_6. CLAUDE.md:166-169

## 3. Decisão pela lei viva

**Continuar a última volta.**

- ENTRADA (2): o corte fornecido declara 0 colaboradores, 0 minutos e nenhuma competência afetada, com pedido explícito de produto. O universo registrado é de 216 postos, 211 sem supervisor. Ocorrências desses defeitos em produção [nao verificado]. app/docs/BACKLOG.md:3060
- ENTRADA (3) e MENOS-E-MAIS: corrigir a pergunta de validade no controlador existente resolve a classe dentro da própria gaveta. CLAUDE.md:179-184,270-272
- ENTRADA (5): resta uma volta. A intervenção proposta é estimada dentro de 40 linhas de produção e 110 de teste. Contagem efetiva [nao verificado]. CLAUDE.md:231-234,277-281 [nao verificado]

## 4. Menor cura

**Escolho (a).** A opção (b) ainda permite que uma falha superada escreva aviso, feche a gaveta ou roube foco. app/templates/core/partials/_supervisores_script.html:204-227,740-744

Antes — app/templates/core/partials/_supervisores_script.html:599:

```js
if (abertura !== numeroAberturaDrawer || pedido !== serieGaveta) return [];
```

Antes — app/templates/core/partials/_supervisores_script.html:204:

```js
if (abertura === numeroAberturaDrawer && emCena(contexto) && gavetaSupervisor()) {
```

Depois, proposta para esses sítios e para o chamador automático:

```js
const manda = (abertura, pedido) =>
  abertura === numeroAberturaDrawer && pedido === serieGaveta;
```

```js
if (!manda(abertura, pedido)) return [];
```

```js
if (manda(abertura, pedido) && gavetaSupervisor()) {
```

Os dois chamadores capturam a série do pedido que iniciaram. A releitura trava Dar, Tirar, Excluir e Desfazer antes do GET. Somente a montagem boa vigente libera essas ações. O resultado do POST entra no aviso antes da releitura, e os complementos e o foco dependem da mesma guarda. app/templates/core/partials/_supervisores_script.html:195-227,594-624,740-744

- G2 boa → G1 falha: permanece a fotografia boa, operável, sem aviso atrasado.
- G1 boa superada → G2 falha: permanece a fotografia antiga, travada, com aviso de recuperação até leitura boa.

Comportamento proposto, execução [nao verificado].

## 5. Desfazer

Guardar o aviso, incluindo Desfazer enquanto válido. Quando algum posto do ato desaparecer ou apresentar dono diferente do resultado do ato, conservar somente o texto e limpar o identificador do Desfazer. app/templates/core/partials/_supervisores_script.html:139-148,370,561-579

Os IDs vêm de `campos.visto`. O dono esperado é o destinatário de Dar ou vazio em Tirar. Comparar com `vistos(fotografia(local))`, já alimentado pelos donos do servidor. Vale também na releitura sem visitar posto. app/templates/core/partials/_supervisores_script.html:370,638-643; app/templates/core/partials/_supervisores_moldes_postos.html:1-2

Uma mudança de dono seguida de retorno ao mesmo dono entre duas leituras continua sendo julgada pela trilha do servidor. app/colaboradores/services/estrutura.py:254-258

## 6. Fila de x_4

**Não cabe a recuperação integral da página.** Sem fotografia válida, a saída existente é F5. Cabe evitar o foco na linha comprovadamente extinta, devolvendo-o ao quadro no fechamento por 404 quando a página falhou. app/templates/core/partials/_supervisores_script.html:186-222,332-337

## 7. Outros caminhos da classe

- **Desfazer durante releitura falha:** a trava atual omite esse botão e o aviso antigo é transplantado na leitura seguinte. app/templates/core/partials/_supervisores_script.html:213,610-612,642-643
- **404 na releitura automática:** hoje apenas apresenta aviso. Deve aplicar o encerramento da gaveta extinta quando vigente. app/templates/core/partials/_supervisores_script.html:740-744
- **Excluir com confirmação pendente:** a releitura pode começar ou substituir a fotografia enquanto a confirmação está aberta. Conferir abertura, série, conexão da linha e trava após a confirmação, antes do POST. app/templates/core/partials/_supervisores_script.html:374-385
- **Aviso e foco tardios de gravar:** também precisam da guarda da releitura. app/templates/core/partials/_supervisores_script.html:223-227
- A abertura inicial e a troca parcial do dia já protegem sucesso e falha pela identidade pertinente. app/templates/core/_drawer_generico.html:25-53; app/templates/core/partials/_supervisores_script.html:700-725

Hash independente, contrato x_2 integral e execução dos testes [nao verificado]. [nao verificado]

## 8. Pedido do construtor

PAPEL: construir
OBRA: GESTAO-DE-CAMPO-PAGINA-UNICA-F2, volta 2 de 2
APETITE: uma passada, teto 40 linhas de produção e 110 de teste, somando inclusões e retiradas. [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: Admin recebe recusa com duas releituras concorrentes → somente a vigente governa a gaveta → visita posto e volta com Desfazer válido apenas enquanto os donos conferem.

ARQUIVOS: app/templates/core/partials/_supervisores_script.html, app/core/tests/test_smoke_supervisao_campo.py

leitores:
- Porta da gaveta e fotografia dos donos. app/core/views_painel_campo.py:154-168
- Releitura automática e evento do posto. app/templates/core/partials/_supervisores_script.html:736-774
- Abertura da casa. app/templates/core/_drawer_generico.html:12-53

escritores:
- Gravar, releitura e montagem da gaveta. app/templates/core/partials/_supervisores_script.html:160-227,558-624
- Excluir após confirmação. app/templates/core/partials/_supervisores_script.html:374-385
- Escritor soberano e recusa integral. app/colaboradores/services/estrutura.py:194-262

decisoes:
- D-1. Uma guarda de abertura e série rege sucesso, falha, fechamento, aviso e foco das releituras. app/templates/core/partials/_supervisores_script.html:204-227,594-624,740-744
- D-2. Travar os quatro escritores da gaveta no começo da releitura, liberando-os somente pela montagem boa vigente. app/templates/core/partials/_supervisores_script.html:213,611-616
- D-3. Conservar texto e Desfazer válido, invalidando o botão por comparação dos postos do ato com os donos relidos, na volta e na releitura comum. app/templates/core/partials/_supervisores_script.html:561-579,610-612,648
- D-4. Aplicar a mesma guarda à confirmação pendente de Excluir e ao 404 automático. app/templates/core/partials/_supervisores_script.html:383-385,742-744
- D-5. Em 404 com página velha, devolver foco ao quadro e conservar aviso de F5. app/templates/core/partials/_supervisores_script.html:186-222,332-337

RED:
- R-1. B3, G2 boa seguida de G1 falha, inclusive 404. Defeito plantado: conferir somente abertura na falha. Cobrar botões, aviso e foco vigentes. app/core/tests/test_smoke_supervisao_campo.py:1260
- R-2. B3, G1 boa superada seguida de G2 falha. Defeito plantado: omitir trava inicial ou liberar por resposta superada. Cobrar nenhum segundo POST e recuperação por nova leitura boa. app/core/tests/test_smoke_supervisao_campo.py:1260
- R-3. B4, transferir um dos postos do ato durante a visita e voltar. Defeito plantado: restaurar aviso integral sem conferir donos. Cobrar texto preservado, Desfazer vencido ausente e Desfazer válido preservado. app/core/tests/test_smoke_supervisao_campo.py:921-945
- R-4. Releitura automática com mudança de dono, 404 vigente e confirmação pendente de Excluir. Defeitos plantados: ignorar validade na releitura comum, omitir encerramento por 404 e aceitar confirmação superada. app/core/tests/test_smoke_supervisao_campo.py:1489,1260

perguntas de lei: 0

PROIBIDO: terceira volta, mecanismo novo, rota, campo, migration, juiz, escritor, consulta ou segunda conta de equipe, alteração da gaveta do posto compartilhada, enfraquecer testes ou ultrapassar o teto. [nao verificado]

ENTREGA: r.md com RESUMO, decisões comprovadas por arquivo:linha, RED na BASE, trecho literal antes e depois de cada defeito plantado, consumidores, contagem do diff, pendências verificáveis e LEI-AKITA com juizes novos=0 e padrao=Single Source of Truth.

## 27/12 12:28 · sessao 49ece109437d · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | commit fd741f3723663e7475aa75b8586505c6b940bb6a | proximo: bloco 2 de 4 | onde: app/chamados/services/lista_resolver_lavrada.py:494

## BLOQUEIOS

Nenhum novo pelo PRINCÍPIO. A cura do B6 preserva a tentativa após o fracasso da publicação. `CLAUDE.md:166-170`, `app/chamados/services/lista_resolver_lavrada.py:494-526`.

## FILA

1. **Bloco 1:** prova da chave negativa e perda da advisory na mesma sessão. `app/chamados/services/lista_resolver_lavrada.py:53-61`.
2. **Blocos 2–3:** logger do produtor dentro de um `except` exterior. `app/core/observ.py:73-82`.
3. **Bloco 4:** diagnóstico quando o orçamento acaba. `app/chamados/services/lista_resolver_lavrada.py:528-538`.
4. **F2/F3:** vinculação automática da prova de idempotência da baixa. `app/core/contratos_estruturais.py:505-510`.
5. **Bloco 4/F4:** garantir que falhas anteriores à reconstrução deixem de impedir a leitura da tabela recuperada. `app/chamados/services/lista_resolver_lavrada.py:334-341`, `app/docs/CORTES.md:2480-2481`.
6. **Bloco 1:** prova de mudança efetivamente gravada entre reserva e fotografia, seguida de recuperação após interrupção. `app/chamados/tests/test_avisos_resolver.py:309-370,466-482`.

## RESPOSTAS

**1. B6 curado na classe, após reserva concluída.** `app/chamados/services/lista_resolver_lavrada.py:443-457,494-526`.

- Orçamento esgotado: tentativa preservada, doente isolado até a quinta corrida e saudável confirmado na sexta.
- Conexão perdida: reserva confirmada sobrevive; perda anterior ao commit da reserva deixa zero tentativas. [nao verificado]
- Linha lavrada presa: mesmo tratamento do orçamento esgotado. Linha do próprio aviso presa é pulada imediatamente, sem consumir tentativa.
- Erro de fonte: tentativa preservada; saudável pode avançar na corrida seguinte, havendo saldo e fonte disponível.

**2. Atomicidade:** publicação e confirmação continuam no mesmo commit. Morte entre transações conserva a tentativa; a quinta reserva pode deixar `falha`. A advisory serializa consumidores do mesmo schema. Aviso novo da mesma pessoa conserva identidade própria e pode provocar outra publicação legítima. Uma linha de aviso permanentemente travada pode permanecer pendente. `app/chamados/services/lista_resolver_lavrada.py:33-75,443-457,494-514`.

**3. Fotografia:** mudança confirmada antes da aquisição da nova fotografia fica visível à fonte. Mudança posterior fica coberta pelo aviso próprio, desde que o produtor o emita. A baixa alcança somente os IDs reservados. `app/chamados/services/lista_resolver_lavrada.py:277-285,494-514`. Produtores dos blocos 2–3 [nao verificado].

**4. Reconstrução:** sucesso zera tentativas. `reconstruir_lista_resolver --apply` continua recuperando a projeção, porém conserva os avisos em `falha`, inclusive suas tentativas. A reabertura automática ainda não existe. Saldo da fila 5. `app/chamados/services/lista_resolver_lavrada.py:334-344,444-457,511-512`.

**5. Simulação:** continua sem gravar no banco. As fotografias são `READ ONLY`, e reserva, persistência, baixa e purga dependem de `aplicar`. `app/chamados/services/lista_resolver_lavrada.py:277-288,309-316,499-512,527-530`.

**6. B1 a B5:** curas preservadas por inspeção estática. Relógio atualizado, alcance dos retratos, conferência da sessão, orçamento SQL e independência dos schemas permanecem cobertos. `app/chamados/services/lista_resolver_lavrada.py:53-61,255-288,427-433,494-526`, `app/chamados/tests/test_avisos_resolver.py:200-247`. Nenhuma regressão nova demonstrada. [nao verificado]

**7. Testes:** mordida esperada por inspeção estática. [nao verificado]

- R1: tentativa sobrevive ao timeout e saudável avança na sexta corrida. `app/chamados/tests/test_avisos_resolver.py:430-464`.
- R2: perda real da sessão antes e depois da reserva, com estados distintos. `app/chamados/tests/test_avisos_resolver.py:309-370`.
- R3: aviso livre confirmado enquanto outro permanece travado. `app/chamados/tests/test_avisos_resolver.py:372-399`.
- R4: contagem progressiva, quinta falha, zeragem no sucesso e simulação intacta. `app/chamados/tests/test_avisos_resolver.py:90-108,162-183`.
- R5: restauração do timeout na mesma conexão. `app/chamados/tests/test_avisos_resolver.py:446-458`.
- R6: corte temporal anterior à seleção e confirmação pelo relógio atualizado. `app/chamados/tests/test_avisos_resolver.py:466-482`.

## NAO VERIFICADO

Identidade Git independente da cópia, execução dos REDs, defeitos plantados, suíte, duração efetiva, dados de produção e portões do pouso. [nao verificado] [nao verificado]

## 27/12 12:22 · sessao d0096ac17d39 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · construtor · origem=Code

RESUMO: achado 5 | proximo: Code certificar RED, mutantes, ruff e suite | onde: app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68

### Decisões

- D-1 — Removido o congelamento duplicado. Mesmos valores de relógio declarados na classe (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68`).
- D-2 — Extraídos `_cadastro_da_tarefa` e `_tranca_da_tarefa`. Removida a atribuição redundante de cadastro (`app/chamados/tests/test_e3_r3_c7_sem_banco.py:220`).
- D-3 — Expressão aceita atributos e tags de template. Preservadas as quatro conferências (`app/holerite/tests/test_selo_barra_drawer.py:399`).
- D-4 — Atualizado exclusivamente `CLASSIFICAR` (`app/core/tests/test_medida_turno_do_par.py:347`).
- D-5 — Censo AST encontrou 40 classes descendentes de `Cena` ou `CenaDaDecisao` e zero outras com decorador `freeze_time` (`app/chamados/tests/test_resolver.py:35`, `app/chamados/tests/test_resolver_decide.py:33`).

### RED e mutantes para certificação

| Teste | Trecho antes → depois | Mutante que deve derrubá-lo | [nao verificado]
|---|---|---|
| Gaveta | `@freeze_time(...)` → `RELOGIO` e `RELOGIO_REAL_ASYNCIO` (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68`) | Duplicar o elemento com `hx-trigger="load"` (`app/templates/chamados/partials/_resolver_pessoa.html:160`). A conferência exige exatamente dois GETs no ciclo (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:143`). |
| Carga | Extração de `_fatos_das_perguntas` → extração também de cadastro e tranca (`app/chamados/tests/test_e3_r3_c7_sem_banco.py:220`) | Retirar `chamado_destino` de `select_related` (`app/chamados/services/tarefa_do_dia.py:598`). Falha esperada na asserção da linha 225 do teste. |
| Namespace | `assertRaisesRegex(NameError, '_fatos_das_perguntas')` → mesma asserção (`app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:83`) | Alterar `sem_extracao` para permitir a extração de `_fatos_das_perguntas`. Falha esperada por ausência de `NameError`. |
| Barra | Regex restrita a `<div style=` → reconhecimento de atributos e tags (`app/holerite/tests/test_selo_barra_drawer.py:399`) | Remover qualquer um dos quatro wrappers (`app/templates/core/_barra_gestao.html:62-66`). A contagem deve falhar com `3 != 4`. |
| Retrato | 126 → 129 entradas de `B2_menos_B1` (`app/core/tests/test_medida_turno_do_par.py:347`) | Retirar a entrada `resolver.py::apresentar_linhas`. Falha esperada na igualdade da linha 630. |

Certificação dos cinco REDs e mutantes pelo Code [nao verificado].

### D-4 — Retrato medido em memória

Entraram em `B2_menos_B1`:

- `chamados/services/resolver.py::apresentar_linhas` — idade da espera (`app/chamados/services/resolver.py:223-232`).
- `chamados/views_resolver.py::_leitura_get` — data civil do período inicial (`app/chamados/views_resolver.py:73`).
- `chamados/views_resolver.py::pagina` — data civil da medição de HE (`app/chamados/views_resolver.py:276`).

Saídas: nenhuma.

Medidos A1=6, A2=15, B1=42, B2=171. Contadores preservados em 9 pareadores e 45 derivações. Composição preservada (`app/core/medida_turno_do_par.py:435-439`). As três entradas são retratos de apresentação ou recorte civil, conforme os sítios acima.

### D-5 — Outras classes

Nenhuma encontrada pelo censo AST local. Referência da classe-base `app/chamados/tests/test_resolver.py:35`.

### Entrega

17 linhas de diff, em quatro arquivos de teste. O quinto teste mantém a asserção existente. Na conferência isolada da expressão da barra, a condição atual e a futura produziram quatro wrappers, e cada retirada individual produziu três (`app/holerite/tests/test_selo_barra_drawer.py:399`).

Suite e ruff [nao verificado]. [nao verificado]

LEI-AKITA: origem=contratos dos cinco testes, testemunha=fontes citadas, RED=anexo x_1 e mutantes descritos, quem-mais-le=D-5, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 27/12 12:22 · sessao a910c5afc689 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: cura escrita | proximo: RED-CERTO pelo Code e verificação opus | onde: app/chamados/services/lista_resolver_lavrada.py:494

## B6 — Cura

- Seleção com corte temporal e `skip_locked` em aplicação. `app/chamados/services/lista_resolver_lavrada.py:443-449`
- Reserva durável da tentativa, com transição para `falha` na quinta. `app/chamados/services/lista_resolver_lavrada.py:453-457,494-501`
- Publicação em transação própria, com saldo conferido, relógio atualizado e zeragem das tentativas na confirmação. `app/chamados/services/lista_resolver_lavrada.py:502-514`
- Interrupção após reserva incompleta ou perda da sessão. `app/chamados/services/lista_resolver_lavrada.py:517-526`

## REDs na BASE

Resultados esperados por inspeção estática. Execução [nao verificado].

| RED | Asserção que deve ficar vermelha na BASE |
|---|---|
| R1 | Doente com uma tentativa após o primeiro esgotamento, em vez de zero. `test_avisos_resolver.py:452` |
| R2 | Após perder a sessão depois do commit da reserva, primeiro aviso com uma tentativa e nenhuma publicação. `test_avisos_resolver.py:363-368` | [nao verificado]
| R3 | Aviso livre confirmado enquanto outro permanece travado. `test_avisos_resolver.py:385-399` |
| R4 | Sucesso após retry com zero tentativas. `test_avisos_resolver.py:165,183` |
| R5 | Restauração do timeout para `17s`, conferida na mesma conexão nas cinco falhas e no sucesso. Caracterização de regra existente, incorporada ao RED de B6. `test_avisos_resolver.py:430-458` |
| R6 | Seleção sem aviso futuro e confirmação pelo relógio atualizado. `test_avisos_resolver.py:466-482` |

## Defeitos plantados para o Code

Antes = código entregue. Depois = mutante proposto. Execução dos mutantes [nao verificado].

**R1 — Contabilização tardia.** `lista_resolver_lavrada.py:499-500,522-523`

Antes, na reserva:

```python
if aplicar:
    _tentar_avisos(ids, instante)
```

Depois, retirar esse trecho da reserva e substituir o `pass` do tratamento posterior ao erro pelo mesmo trecho. Cobra `test_avisos_resolver.py:452`.

**R2 — Reserva dentro da publicação.** `lista_resolver_lavrada.py:499-506`

Antes:

```python
with _fotografia(aplicar, limite=limite, conferir=conferir):
    conferir()
```

Depois, retirando a reserva da primeira transação:

```python
with _fotografia(aplicar, limite=limite, conferir=conferir):
    if aplicar:
        _tentar_avisos(ids, instante)
    conferir()
```

Cobra `test_avisos_resolver.py:364`.

**R3 — Espera pela linha presa.** `lista_resolver_lavrada.py:446`

Antes:

```python
candidatos = candidatos.select_for_update(skip_locked=True)
```

Depois:

```python
candidatos = candidatos.select_for_update()
```

Cobra `test_avisos_resolver.py:390-399`.

**R4 — Dois mutantes independentes.**

- Zeragem em `lista_resolver_lavrada.py:512`:

  Antes: `aviso_erro=None, aviso_tentativas=0`

  Depois: `aviso_erro=None`

  Cobra `test_avisos_resolver.py:165,183`.

- Quinta tentativa em `lista_resolver_lavrada.py:456`:

  Antes: `then=Value('falha')`

  Depois: `then=Value('pendente')`

  Cobra `test_avisos_resolver.py:454`.

**R5 — Timeout de sessão.** `lista_resolver_lavrada.py:258`

Antes:

```python
cursor.execute(f'SET LOCAL statement_timeout = {_saldo_ms(limite)}')
```

Depois:

```python
cursor.execute(f'SET statement_timeout = {_saldo_ms(limite)}')
```

Cobra `test_avisos_resolver.py:450-457`.

**R6 — Retirada do corte temporal.** `lista_resolver_lavrada.py:444`

Antes:

```python
AvisoResolver.objects.filter(aviso_estado='pendente', criado_em__lte=instante)
```

Depois:

```python
AvisoResolver.objects.filter(aviso_estado='pendente')
```

Cobra `test_avisos_resolver.py:479,482`.

## Contagem do diff

| Arquivo | Adições | Remoções | Total | Teto |
|---|---:|---:|---:|---:|
| `lista_resolver_lavrada.py:443` | 22 | 11 | 33 | 40 |
| `test_avisos_resolver.py:12` | 82 | 5 | 87 | 90 |

AST dos dois arquivos e `git diff --check` conferidos.

## Saldo por dono

- **B1:** chave negativa e perda da advisory na mesma sessão. [nao verificado] `lista_resolver_lavrada.py:53-61`
- **B2–B3:** logger dentro de `except` exterior. [nao verificado] `app/core/observ.py:73-84`
- **B4:** diagnóstico sob orçamento esgotado. [nao verificado] `lista_resolver_lavrada.py:528-538`
- **F2/F3:** vinculação automática da prova de idempotência da baixa. [nao verificado] `app/core/contratos_estruturais.py:505-510`

RED, mutantes, suíte, comportamento PostgreSQL e certificação final [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=lista_resolver_lavrada.py:443-526, testemunha=app/chamados/models.py:5761-5832, RED=test_avisos_resolver.py:309-482, quem-mais-le=consumir_avisos_resolver.py:16-25, juizes novos=0, padrao=Transactional Outbox (`app/docs/GLOSSARIO.md:17`).

## 27/12 12:21 · sessao cfddb724c1be · PAINEL-APROVA-COM-CONFIRMACAO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit 56e8c02bbc6a70fdfc3e4bc8c767426dcc4face9 | proximo: encerrar obra sem pouso | onde: app/chamados/services/resolver_caso.py:232

## BLOQUEIOS

- **B1 — Regressão de visibilidade no intervalo legado.** Leitor sem permissão de decidir abre a Resolver de uma raiz com filhas e documento contraditório. Na BASE recebia o aviso. Agora perde essa informação. D-1 mandava preservar a tela legada integralmente. Nasceu na obra. `app/chamados/services/resolver_caso.py:230-243`, lado removido de x_4.
  - RED proposto: adaptar `test_ausencia_exige_editar_ausencias_na_gaveta_e_nas_duas_portas` para exigir o aviso e a ausência do formulário nesse intervalo. `app/chamados/tests/test_resolver_decide.py:924`.
- **B2 — Exposição do nome do documento.** Conta staff com `ver_saude_sistema` e `editar_ausencias`, sem `ver_ausencias`, abre na Resolver uma falta avulsa com anexo. A guarda esconde o documento, mas a identidade textual entrega seu nome no HTML. Nasceu na obra. `app/colaboradores/mixins.py:315`, `app/chamados/views_resolver.py:40`, `app/chamados/services/resolver_caso.py:211-243`, `app/ponto/services/ausencia.py:972-973`, `app/templates/chamados/partials/_resolver_pessoa.html:147`.
  - RED proposto: adaptar o teste de permissões para exigir ausência do nome do arquivo no HTML, preservando o ato autorizado. `app/chamados/tests/test_resolver_decide.py:907-924`.
- Ambos são regressões demonstráveis pelos caminhos de produção e enquadram-se no PRINCÍPIO. `CLAUDE.md:166-169`.

## FILA

- **F1 — Formulário vencido com motivo ainda presente.** A recusa devolve o motivo vigente, mas a gaveta reabilita o mesmo formulário. Falta orientar a reabertura. `app/ponto/views.py:2805-2809`, `app/templates/chamados/partials/_js_resolver.html:569-582`.
- **F2 — Confirmação coletiva e trilha legadas.** Uma confirmação antiga pode abranger filhas sem confirmação própria e registrar aprovação apesar de anexo quando o motivo já desapareceu. Preexistente, preservado pelo recorte do LAÇO. `app/ponto/views.py:2824-2835`.

## RESPOSTAS

**1. D-1 a D-7**

- D-1 — Parcial. Corte estrutural correto, inclusive filha rejeitada e range avulso. B1 viola a preservação da Resolver legada. `app/ponto/services/ausencia.py:970`.
- D-2 — Cumprido. Pergunta compartilhada entre painel, Resolver e porta. `app/ponto/views.py:2100,2805`, `app/chamados/services/resolver_caso.py:233`.
- D-3 — Cumprido quanto aos campos exigidos. A representação introduziu B2. `app/ponto/services/ausencia.py:972-973`.
- D-4 — Cumprido. Comparação sob trava, inclusive motivo desaparecido, com exceção da chegada exclusiva do documento. `app/ponto/views.py:2804-2809`.
- D-5 — Cumprido. Motivo, campo, rótulo e guarda no painel. `app/ponto/views.py:2100`, `app/templates/ponto/partials/painel_ausencia.html:320-338`.
- D-6 — Parcial, pelo B2. O transporte da identidade e o protocolo `1` estão implementados. `app/chamados/services/resolver_caso.py:243`.
- D-7 — Cumprido para registro único. Ressalva legada F2. `app/ponto/views.py:2832-2835`.

**2. Decisão gravada.** Alterações vigentes de tipo, datas, dias, minutos, nome do documento, autor, colaborador, estado ou período invalidam a identidade única. Outro PK também invalida. A chegada exclusiva do documento permite aprovação direta. `app/ponto/services/ausencia.py:964-973`, `app/ponto/views.py:2805-2809`. Se todos os campos retornarem aos valores anteriores, a identidade volta a coincidir. É uma comparação da foto vigente, conforme D-3.

**3. Vários dias.** Range avulso continua elegível e mostra suas datas. Família legada mantém alvo raiz, propagação, estados e período anteriores. A diferença funcional encontrada é B1. `app/templates/ponto/partials/painel_ausencia.html:50-52,323-338`, `app/ponto/views.py:2810-2830`, `app/chamados/services/resolver_caso.py:205-243`.

**4. Trava.** Sim para registro único. `abrir_decisao_individual` relê a mesma instância com `select_for_update` antes da comparação. `app/ponto/services/ausencia.py:128-142,1160-1164`, `app/ponto/views.py:2804-2805`.

**5. Permissões.** O motivo da confirmação fica restrito a quem decide. O leitor da Resolver perde o aviso anterior, contrariando a preservação expressa dos intervalos legados. Há também B2. `app/ponto/views.py:2100`, `app/chamados/services/resolver_caso.py:230-243`.

**6. Trilha.** Confirmação única registra o motivo vigente. Aprovação direta e chegada exclusiva do documento dispensam a trilha de confirmação. Range avulso segue a mesma regra. A família legada conserva F2. `app/ponto/views.py:2805-2809,2824-2835`.

**7. Outros emissores.** Somente testes encontrados além dos dois formulários: `app/ponto/tests/test_lost_update_ausencia_c13.py:44`, `app/ponto/tests/test_lost_update_ausencia_c15.py:36`, `app/ponto/tests/test_lost_update_ausencia_c16.py:75`, `app/chamados/tests/test_resolver_decide.py:829`. O `1` antigo é recusado no registro único. Com motivo vigente, falta a orientação de reabrir. `app/ponto/views.py:2805-2809`.

**8. Testes.** R1–R8 têm cobranças identificáveis. R1 usa o formulário renderizado, R2–R4 exigem linha intacta, R5 aprovação sem confirmação, R6 inclui filha rejeitada, R7 vigia a chamada ao gate, R8 envia o ato da Resolver. Falta cobertura dos dois bloqueios. `app/chamados/tests/test_resolver_decide.py:822-875`.

## NAO VERIFICADO

- Execução dos REDs, nove mutantes, vizinhos, suíte, ocorrência em produção e dinheiro efetivamente afetado [nao verificado]. [nao verificado]
- Teto de 90 linhas informado pelo construtor. A cópia não disponibiliza metadados Git para conferir independentemente o hash e a contagem [nao verificado].

_7543 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
