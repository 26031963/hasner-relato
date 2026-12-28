# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 21:00** · publicado em **27/12/2026 21:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 21:00 · sessao 290954fbde39 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | cabe em uma volta: sim | proximo: sonda isolada da vaga e segunda volta de construcao | onde: bin/acorda.py:483

Confirmo seis bloqueios pelo código. O sétimo tem caminho demonstrado até a liberação da vaga, condicionado à sobrevivência da unidade real após a morte do cliente. Essa sobrevivência está [nao verificado]. O desenho proposto cabe nos sete arquivos autorizados pelo corte. O tamanho e a execução das curas estão [nao verificado]. `app/docs/CORTES.md:2239-2245`

## 1. Os sete bloqueios

| Bloqueio | Ordem que o produz | Cura na origem |
|---|---|---|
| 1. Fechamento perdido | Fotografa registro → unidade fecha → lançador solta travas → ACORDA encontra travas livres e usa fotografia antiga. `bin/acorda.py:487,524-559` | Confirmado. Provar quiescência, reler registro e classificar novamente antes de decidir ausência de abertura ou fechamento. |
| 2. GO confirmado tomado por incerto | Lê `.sucessor.go` → relé publica PID e RC → relé solta trava → ACORDA declara divergência. `bin/acorda.py:425-430,582-589` | Confirmado. Reler resposta depois da trava livre. PID válido comprova GO. |
| 3. Registro ilegível | Leitura falha → sinal global → retorno antecipado do despachante e do juiz. `bin/acorda.py:483-502,621-622; bin/rc_sem_colher.py:997-1016` | Confirmado. Interditar as decisões dependentes do registro e incluir o diagnóstico nas listas normais do juiz. |
| 4. Verde sem sucessor | Volta fecha → sessão arma novo plano sobre seu `r.rc` → reserva histórica intercepta a consulta ao plano novo. `bin/rc_sem_colher.py:450-485; bin/colher_rc.py:106-113` | Confirmado. Separar prova do resultado histórico e pendência da autorização atual. |
| 5. Pausa depois do GO | Titular cria executor → PID publicado → trava global solta → pausa/pulso → `_abre_volta` retorna normalmente. `bin/codex_admissao.py:295-305; bin/acorda.py:419-449,659-660` | Confirmado. Reconhecer a revogação depois do GO, devolver 71 e colher essa recusa mesmo fora da geração corrente. |
| 6. Executor não subiu | Titular responde ERRO → relé publica uma linha → recuperação admite nova tentativa indefinidamente → juiz conserva pendência. `bin/codex_admissao.py:286-300; bin/acorda.py:425-430,529-545; bin/rc_sem_colher.py:473-485` | Confirmado. Aplicar janela de recuperação de 180 s à recusa efetiva e entregar diagnóstico ao vencer. |
| 7. Vaga perdida | Cliente termina → tentativa devolve 90 sem fechamento → titular publica RC → relé fecha pipe → titular libera vaga. `bin/tentativa.py:154-168; bin/acorda.py:427-430; bin/codex_admissao.py:148-176,301-306` | Confirmado condicionalmente. Conservar o relé e a lease até prova do término da unidade. Sobrevivência real [nao verificado]. |

### Regra comum de 1, 2 e 5

**A prova negativa precisa ser posterior à exclusão do escritor que poderia produzir o fato faltante.** A prova positiva de uma abertura íntegra pode servir para vincular uma tentativa ainda viva. `bin/acorda.py:347-368,547-559,582-589`

Lista fechada dos pontos examinados:

- `_passagem_voltas`, fotografia inicial do registro — válida para vinculação positiva. Para ausência, divergência por falta de abertura ou novo despacho, reler sob exclusão. `bin/acorda.py:487,524-546`
- Resposta `INDEFINIDO` — incorreto tratá-la como definitiva antes de conferir o lançador. Ela é publicada antes da resposta efetiva do titular. `bin/acorda.py:419-429,531-533`
- `r.rc` existente sem abertura — reconferir o registro antes de declarar recibo órfão. `bin/acorda.py:529-539`
- Abertura sem fechamento — sondar as duas travas, consultar a unidade e reler o registro após a resposta de unidade encerrada. Falha de consulta não prova encerramento. `bin/acorda.py:347-368,547-559`
- Fechamento e publicação de resultado — a prova positiva vem do registro. Conservar publicação durável antes do recibo e do GO, com fotografia atualizada para avançar. `bin/acorda.py:560-579,592-601`
- GO do sucessor — PID válido pode confirmar abertura. Ausência de resposta e `INDEFINIDO` exigem nova leitura após a trava livre. `bin/acorda.py:582-589`
- `_despacha_volta` — correto adquirir a trava do lançador antes de criar o relé e transferir-lhe o descritor. `bin/acorda.py:459-477`
- `_go_rele` — correto conservar a exclusão até receber a resposta do titular. A publicação intermediária exige a correção acima em seus leitores. `bin/acorda.py:406-430`
- `_abre_volta` — correta a leitura do registro dentro da trava de abertura. Corrigir a prova de pausa/geração sob `lanca.lock`, liberando-a antes de executar a porta. `bin/acorda.py:433-456; bin/suite.sh:417-430`

No juiz da espera:

- Há corrida adicional da mesma classe. A trilha pode ser lida sem resultado, depois a ACORDA publica resultado e `r.rc`, e o juiz lê esse recibo novo contra a reserva antiga. A sessão acorda indevidamente. `bin/rc_sem_colher.py:258-272,337,355,450-457; bin/acorda.py:566-577`
- Colher a fotografia da espera sob `lanca.lock` compartilhado, desde RELATO e planos. Nos chamadores ACORDA e colheita, aproveitar a exclusão já tomada. Se a trava ainda não existir, conferir sua ausência ao final e repetir a fotografia caso tenha surgido. `bin/rc_sem_colher.py:990-1026; bin/acorda.py:607-620; bin/colher_rc.py:155-168`
- Pausa/geração fotografadas e pausa relida posteriormente permitem misturar gerações. Usar a mesma fotografia em toda a decisão. `bin/rc_sem_colher.py:391-404,462-485`
- `colheu` recebe o conteúdo do recibo, mas `vai_consumir` pode abrir novamente o caminho. Reutilizar texto e mtime da fotografia válida, inclusive na preparação da colheita. `bin/rc_sem_colher.py:465-476,494-504; bin/colher_rc.py:94-113`
- Correto: JSON da vaga lido sob a trava meta, seguido da prova do flock. `bin/rc_sem_colher.py:834-862`
- Corretos: recibos e plano lidos com metadata do próprio descritor, evitando combinar conteúdo novo e stat antigo. `bin/rc_sem_colher.py:258-262,371-385,620-628`
- Corretos quanto a essa classe: provas de espera/processo e filtros de lease das listas de paradas e ociosas. A lease é consultada como filtro independente. `bin/rc_sem_colher.py:735-751,865-895,920`
- Correta: a colheita descarta sua preparação preliminar e repete a conferência sob a trava exclusiva antes da publicação. `bin/colher_rc.py:149-168`

## 2. Registro ilegível — B3

| Leitor | Hoje | Curado |
|---|---|---|
| ACORDA | Publica diagnóstico e interrompe também os legados. `bin/acorda.py:488-502,621-635` | Conserva a interdição das voltas e sucessores dependentes. Despacha os passos legados independentes, inclusive os antecedentes de uma volta. |
| Juiz da espera | Retorna antes das listas, inclusive quando o diagnóstico está colhido ou seu ponteiro ainda está ausente. `bin/rc_sem_colher.py:997-1052` | Soma o diagnóstico V6 às listas. Recibos independentes, avais, paradas, sem próxima, ociosas e defeito de raia seguem julgados. |
| Porta de colheita | `vai_consumir` e `colheu` recusam globalmente; candidato legado armado também pode ser recusado. `bin/rc_sem_colher.py:468-469,496-497; bin/colher_rc.py:104-125` | Admite candidatos independentes. Preserva plano de volta vigente e permite marcar V6 do diagnóstico pela porta real, sem mudar esse plano nem liberar a volta. |

A classe inclui falha de abertura e falha durante a leitura. Nenhuma fotografia parcial deve sobreviver ao erro. O tratamento atual começa em `bin/acorda.py:274-299`.

Um diagnóstico por episódio ilegível, com identidade V6 estável enquanto durar. Leitura íntegra encerra o episódio. Nova corrupção recebe nova chave, inclusive no mesmo minuto. O sinal antigo não entra na seleção comum dos recibos. `bin/acorda.py:489-502; bin/rc_sem_colher.py:1000-1015`

O filtro de dependência deve operar pelo recibo/etapa, pois pode existir um vermelho independente na própria obra de uma volta. A corrupção não torna esse vermelho invisível. `bin/rc_sem_colher.py:355-367,581-600`

**B18 passa a cobrar conjuntamente** duas voltas interditadas, um diagnóstico com a linha ilegível, um legado independente despachado, vermelho independente e demais listas preservadas, colheita V6 pela porta real, silêncio apenas daquele diagnóstico e recuperação única após reparo. Hoje a fixture escreve a própria marca e cobra silêncio global. `bin/tests/test_acorda.sh:1169-1187`

## 3. Verde histórico e autorização nova — B4 [nao verificado]

Separar três perguntas no juiz:

1. O `r.rc` corresponde exatamente ao fechamento íntegro da reserva histórica? `bin/rc_sem_colher.py:450-457`
2. A intenção do sucessor daquela reserva foi consumida, permanece pendente ou nunca existiu? `bin/rc_sem_colher.py:458-463`
3. O plano atual autoriza outra etapa usando esse recibo como gatilho? `bin/rc_sem_colher.py:473-485`

A terceira pergunta deve ser alcançada quando o resultado histórico estiver provado e não houver GO antigo incerto. Ajustar conjuntamente `consumiu`, `vai_consumir`, `colheu` e `plano_util`. Preservar a exclusão da abertura original pela identidade da reserva. `bin/rc_sem_colher.py:429-504; bin/acorda.py:507-518`

A porta real precisa aceitar o plano novo e a ACORDA abrir a etapa autorizada uma vez. Recibo adulterado, identidade antiga e GO incerto continuam interditados. `bin/colher_rc.py:106-125; bin/acorda.py:302-327,582-601`

## 4. Recusa persistente do executor — B6

A régua existente é de **180 segundos**. O legado guarda `RESERVADO` antes do lançamento, exclui a pendência durante a janela e deixa de proteger um plano envelhecido. `bin/acorda.py:633-635; bin/rc_sem_colher.py:76-86,158,394-410,483-485`

Aplicação à volta:

- Primeiro `ERRO executor nao subiu (...)` comprovado, sem abertura, inicia janela durável de 180 s.
- Reconsiderar em passagens posteriores dentro da janela, pela admissão existente e com a mesma reserva.
- Ao vencer, persistir a causa e publicar uma divergência única pelo procedimento existente. O juiz acorda a sessão e reconhece V6. `bin/acorda.py:394-404; bin/rc_sem_colher.py:473-479,1027-1035`

O relógio começa no primeiro ERRO confirmado, pois a reserva pode ter passado mais de 180 s esperando vaga legitimamente. Repetições não renovam esse relógio. A reserva continua válida como identidade histórica, com o despacho automático interditado ao vencer a recuperação. `app/docs/CORTES.md:2239; bin/rc_sem_colher.py:473-485`

Distinguir ausência de resposta recuperável de erro explícito pré-executor, GO incerto e recusa 71 comprovada. Uma linha arbitrária de resposta não autoriza repetição. `bin/acorda.py:419-430,529-545; bin/codex_admissao.py:286-306`

## 5. Vaga e unidade — B7

O titular permanece com os descritores da lease quando entrega o RC do executor e entra em `_segura`, que espera pelo pipe. Logo, a continuidade do relé existente basta para proteger a vaga na morte do cliente `systemd-run`. `bin/codex_admissao.py:166-176,254-269,301-306`

**Menor cura:** no relé, conservar pipe e trava do lançador depois do RC e até prova de término da unidade identificada pela reserva. A trava global e a meta continuam liberadas. A consulta passa a distinguir unidade viva, encerrada/ausente e resposta desconhecida, com recuo entre consultas. Fechamento prova resultado; estado terminal prova liberação da vaga. `bin/acorda.py:302-327,347-368,406-430`

A proteção contra morte simultânea dos próprios guardiões da lease está [nao verificado]. A perda do pipe faz o titular matar o grupo executor, enquanto a unidade tem gerenciamento próprio. `bin/codex_admissao.py:139-165; bin/tentativa.py:154-163`

### Ensaio para a sessão na VM, somente em raiz própria

Executar da cópia, com o mesmo gerenciador `--user` da porta real. O ensaio abaixo tem teto de 45 s mais 5 s de encerramento e conserva a evidência em `/tmp`. Execução [nao verificado]. `bin/tentativa.py:139-168`

```bash
timeout -k 5s 45s bash -s -- bin/tentativa.py <<'SH'
set -eu
r=$(mktemp -d /tmp/orq-b7.XXXXXX)
f="$r/logs/tentativas/registro.jsonl"; p=
id() { python3 -B -c 'import json,sys;print(json.loads(open(sys.argv[1]).readline())["tentativa"])' "$f"; }
limpa() {
  if [[ -s $f ]]; then
    timeout 4s systemctl --user stop "tentativa-$(id).service" || echo 'stop: conferir estado'
  fi
  [[ -z $p ]] || kill "$p" 2>/dev/null || echo 'cliente ja terminou'
}
trap limpa EXIT
mkdir "$r/bin"
cp "$1" "$r/bin/tentativa.py"
printf ': > iniciada\nsleep 12\nexit 0\n' > "$r/bin/volta_intermediaria.sh"
python3 -B "$r/bin/tentativa.py" lanca --obra PROVA --passo lease \
  --tipo volta --pasta "$r" --teto 16 -- & p=$!
for i in {1..60}; do [[ ! -f $r/iniciada ]] || break; sleep .1; done
[[ -f $r/iniciada ]]
u="tentativa-$(id).service"
c=$(ps --ppid "$p" -o pid=,comm= | awk '$2=="systemd-run"{print $1}')
[[ $c =~ ^[0-9]+$ ]]; kill -KILL "$c"
rc=0; wait "$p" || rc=$?; p=; echo "RC=$rc"
systemctl --user show -p LoadState -p ActiveState "$u" || echo 'consulta falhou'
cat "$f"
for i in {1..180}; do [[ $(wc -l < "$f") -lt 2 ]] || break; sleep .1; done
systemctl --user show -p LoadState -p ActiveState "$u" || echo 'consulta falhou'
cat "$f"
SH
```

- RC 90, unidade ativa e apenas abertura — demonstra a janela. Exige conservar a lease até a unidade terminar.
- Unidade deactivation/ativa com fechamento já presente — também exige esperar o término.
- Unidade encerrada antes do RC — a janela não foi reproduzida nessa execução. Conservar a prova terminal como condição de soltura.
- Consulta indisponível ou resultado inconclusivo — manter o bloqueio da prova e a vaga até reconciliação. `bin/tentativa.py:164-168; bin/codex_admissao.py:166-176; bin/acorda.py:360-368`

## 6. Fila 1 — folga dos ensaios

| Ponto | Hoje | Proposta |
|---|---:|---:|
| Espera B13/B14 | 2 s | 6 s |
| Limite verde/vermelho | 1,8 s | 5,5 s, contado após consulta inicial comprovada | [nao verificado]
| `communicate` | 5 s | 9 s |
| `aguarda` da unidade | 8 s | 12 s |
| Reconciliação da unidade | 200 × 0,02 s | prazo monotônico de 8 s |

`bin/tests/test_acorda.sh:1267-1273,1321-1323,1379-1394`

Os prazos são máximos, com saída imediata ao satisfazer o predicado. Preservar a cobrança de espera até o teto no verde e saída antecipada com evidência no vermelho. Medir o selo completo na VM, exigindo menos de 60 s. Duração efetiva [nao verificado]. `bin/tests/test_acorda.sh:1391-1394,1401-1428`

## 7. REDs e defeitos plantados

| Caso novo | Selo | Simulação que deve morder esta cópia |
|---|---|---|
| B19_foto_registro | test_acorda.sh | Publicar abertura/fechamento durante a sondagem das travas e após consulta de unidade encerrada. Exigir verde e sucessor único. Incluir fotografia da espera anterior à publicação do resultado. `bin/acorda.py:524-559; bin/rc_sem_colher.py:450-457` |
| B20_foto_go | test_acorda.sh | Publicar PID+RC entre primeira leitura e comprovação de trava livre, inclusive `INDEFINIDO` intermediário. `bin/acorda.py:582-589` |
| B21_registro_isolamento | test_acorda.sh, test_rc_sem_colher.sh, test_colher_rc.sh | Ampliação de B18 conforme seção 2. `bin/tests/test_acorda.sh:1169-1187` |
| B22_plano_apos_volta | test_colher_rc.sh | Volta verde sem sucessor, publicação do novo plano pela colheita, despacho único e controle com recibo adulterado. `bin/tests/test_colher_rc.sh:606-631` |
| B23_pausa_pre_abertura | test_acorda.sh | Prender abertura, confirmar PID, pausar ou pulsar geração, soltar abertura. Exigir RC 71 do executor, diagnóstico com evidência, nenhuma abertura/pedido/repetição. `bin/acorda.py:433-449,659-660` |
| B24_executor_recusado | test_acorda.sh | Resposta real de formato ERRO, recuperação transitória e outra persistente até 179/180 s, inclusive plano antigo por espera de vaga. Controlar relógio. `bin/acorda.py:529-545` |
| B25_cliente_morto | test_acorda.sh | Dublê com unidade em processo separado. Matar somente cliente; flock ocupado durante unidade viva, livre após término, uma abertura/fechamento e nenhuma promoção pelo RC do cliente. `bin/tests/test_acorda.sh:1226-1245,1299-1313` |

Em B23, propagar `_abre_volta` pela saída da CLI, colher `PID… RC 71` depois das travas e publicar `divergencia.rc` com código 71 e evidência do lançador. Trata-se de recusa pré-unidade, sem fabricar um fechamento registrado. `bin/acorda.py:394-404,425-429,659-660`

**x_7:** reescrever necessariamente os trechos de 2, 4, 8, 12 e 18. Reancorar 3, 10, 13, 14 e 16 nas transições resultantes se mudarem de sítio. O 10 conserva a integridade global e passa a ser pego pelo B18 ampliado. O 19 continua cobrando repasse de geração; B23 recebe mutante próprio. `bin/acorda.py:296-299,427-429,516-559,582-601; bin/rc_sem_colher.py:499-504`

Os demais defeitos conservam suas regras. Correspondência literal futura [nao verificado].

```json
[
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"usar a fotografia inicial para decidir ausência após as travas livres","caso":"B19_foto_registro","selo":"test_acorda.sh","regra":"Prova negativa posterior à exclusão. bin/acorda.py:524-559"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"retirar a releitura da resposta GO depois da trava livre","caso":"B20_foto_go","selo":"test_acorda.sh","regra":"Confirmação atual do GO. bin/acorda.py:582-589"},
  {"arquivo":"bin/rc_sem_colher.py","antes":"do codigo curado","depois":"retornar antecipadamente ao encontrar erro global do registro","caso":"B21_registro_isolamento","selo":"test_rc_sem_colher.sh","regra":"Diagnóstico isolado das demais listas. bin/rc_sem_colher.py:997-1026"},
  {"arquivo":"bin/rc_sem_colher.py","antes":"do codigo curado","depois":"retornar o julgamento histórico antes de consultar o novo gatilho","caso":"B22_plano_apos_volta","selo":"test_colher_rc.sh","regra":"Nova autorização sobre resultado histórico válido. bin/rc_sem_colher.py:465-485"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"devolver zero quando a pausa revoga despacho com GO confirmado","caso":"B23_pausa_pre_abertura","selo":"test_acorda.sh","regra":"Recusa 71 após GO. bin/acorda.py:433-449,659-660"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"renovar o instante inicial da recusa a cada novo ERRO","caso":"B24_executor_recusado","selo":"test_acorda.sh","regra":"Janela finita de recuperação sem expirar reserva. bin/acorda.py:529-545"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"encerrar o relé logo após RC do executor mesmo com unidade ativa","caso":"B25_cliente_morto","selo":"test_acorda.sh","regra":"Continuidade da lease até término da unidade. bin/acorda.py:427-430; bin/codex_admissao.py:166-176"}
]
```

## 8. Contagem da segunda volta

Estimativa de linhas que entram, incluindo substituições, e retirada de linhas da primeira volta [nao verificado].

| Arquivo | Entram código | Entram teste | Saem código | [nao verificado]
|---|---:|---:|---:|
| bin/acorda.py | 90–135 | — | 25–40 |
| bin/rc_sem_colher.py | 55–90 | — | 15–30 |
| bin/colher_rc.py | 15–25 | — | 0–5 |
| bin/tests/test_acorda.sh | — | 150–190 | — |
| bin/tests/test_rc_sem_colher.sh | — | 10–25 | — |
| bin/tests/test_colher_rc.sh | — | 35–55 | — |
| bin/tests/test_tentativa.sh | — | 0 | — |
| **Total** | **160–250** | **195–270** | **40–75** |

Retirar os ramos de retorno global, as leituras repetidas do GO e a intercepção incondicional pela reserva histórica. Compartilhar a reconciliação negativa. `bin/acorda.py:529-559,582-589,621-622; bin/rc_sem_colher.py:465-504,997-1016`

## 9. PEDIDO

PAPEL: construir  
OBRA: ESMERIL-DA-FABRICA — orquestrador, fatia 1, segunda e última volta.  
APETITE: uma volta de construção. Curar os sete bloqueios e a fila 1, segundo o teto de `app/docs/CORTES.md:2239,2244`.  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).  
CASO-DE-ORIGEM: volta verde com sucessor armado abre uma vez e a sessão continua esperando; vermelha acorda com evidência. `app/docs/CORTES.md:2237`

ARQUIVOS: `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/colher_rc.py`, `bin/tests/test_acorda.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_colher_rc.sh`, `bin/tests/test_tentativa.sh` (censo C15). Outro arquivo só mediante motivo demonstrado. `bin/tests/test_tentat

[truncado em 20000 de 22806 caracteres]

## 27/12 20:58 · sessao 3f5510072e5b · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, plantar mutantes e rodar a suite | onde: app/chamados/services/lista_resolver_lavrada.py:345

Construção do bloco 1 entregue na cópia. A conferência é estática, sem certificação dos testes. [nao verificado]

## Decisões

- **D-8:** seleção de avisos pendentes e falhos dentro da fotografia, com confirmação por IDs no mesmo commit. `app/chamados/services/lista_resolver_lavrada.py:378,400`
- **D-9:** retenção de sete dias pela confirmação, com `skip_locked=True`. `app/chamados/services/lista_resolver_lavrada.py:337`
- **D-11:** publicação diferencial, preservando PK e carimbo das linhas iguais e renovando o controle integral. `app/chamados/services/lista_resolver_lavrada.py:229–267`
- **D-12:** resultados distintos `APLICADO`, `SIMULADO`, `OCUPADO` e `ERRO`. `app/chamados/management/commands/reconstruir_lista_resolver.py:60–80`
- **D-13b:** conferência da sessão detentora da advisory e proteção contra reentrada. `app/chamados/services/lista_resolver_lavrada.py:43–87`
- **D-15:** agregação dos diagnósticos sintéticos no comando, preservando as demais operações e o contador original. `app/chamados/management/commands/reconstruir_lista_resolver.py:16–47`
- **D-17:** três tentativas isoladas por savepoints. O produtor retorna `True` quando existe testemunha persistida e `False` quando o chamador precisa indicar leitura viva. `app/chamados/services/lista_resolver_lavrada.py:291–329`
- **D-18:** invalidação concorrente do controle protegida pela serialização do PostgreSQL em `REPEATABLE READ`. `app/chamados/services/lista_resolver_lavrada.py:280–288,368–402`
- **D-19:** simulação padrão preservada. A declaração do relógio fica para o opus. `app/chamados/management/commands/reconstruir_lista_resolver.py:54`
- **D-20:** utilizados os campos e estados existentes. `app/chamados/models.py:5747–5812`
- **D-21:** imports novos agrupados no topo, com os imports de `ponto` locais. `app/chamados/services/lista_resolver_lavrada.py:11–24,352`
- **Censo:** escritores ativos declarados e prova de idempotência vinculada à família chamado. `app/core/tests/test_contract_escritores_estado.py:16–35`, `app/core/contratos_estruturais.py:507–510`

## REDs e defeitos a plantar

Os motivos de RED abaixo são previstos pela leitura do código. Execução na BASE e morte dos mutantes [nao verificado].

| RED | Asserção ou motivo da falha na BASE | Teste | [nao verificado]
|---|---|---|
| 1 | Linha integralmente igual, inclusive carimbo | `app/chamados/tests/test_porta_chamado_e3.py:130` |
| 2 | Somente os IDs alterado e incompatível entram no `bulk_update` | `app/chamados/tests/test_reconstruir_lista_resolver.py:65` |
| 3 | Controle incompleto durante a escrita e aviso confirmado ao final | `app/chamados/tests/test_reconstruir_lista_resolver.py:85` |
| 4 | Primeiro aviso confirmado, segundo pendente e confirmação antiga preservada | `app/chamados/tests/test_reconstruir_lista_resolver.py:108` |
| 5 | Conjunto de UUIDs igual a `{a, b}`. Produtor ausente na BASE | `app/chamados/tests/test_porta_chamado_e3.py:46` |
| 6 | Aviso presente dentro do atomic e ausente após rollback. Produtor ausente na BASE | `app/chamados/tests/test_avisos_resolver.py:40` |
| 7 | Fato persistido e aviso em `('falha', 'inesperado')` | `app/chamados/tests/test_avisos_resolver.py:59` |
| 8 | Fato persistido, controle `('controle_incompleto', None)` | `app/chamados/tests/test_avisos_resolver.py:69` |
| 9 | Retorno falso, fato persistido e três causas registradas | `app/chamados/tests/test_avisos_resolver.py:81` |
| 10 | Aviso falho confirmado e erro limpo | `app/chamados/tests/test_reconstruir_lista_resolver.py:85` |
| 11 | `modo == 'OCUPADO'` com fotografia anterior preservada | `app/chamados/tests/test_reconstruir_lista_resolver.py:332` |
| 12 | Fotografia anterior preservada após queda antes do commit | `app/chamados/tests/test_reconstruir_lista_resolver.py:382` |
| 13 | Somente confirmados antigos e destravados expurgados | `app/chamados/tests/test_avisos_resolver.py:91` |
| 14 | Nenhum lote gravado após perda da advisory ou sessão | `app/chamados/tests/test_reconstruir_lista_resolver.py:141,160` |
| 15 | Um registro agregado com total 8, duas perguntas e duas direções | `app/chamados/tests/test_avisos_resolver.py:156` |
| 16 | Exceção da ata registrada individualmente, resumo emitido e coletor removido | `app/chamados/tests/test_avisos_resolver.py:170` |
| 17 | Publicação incompatível revertida, controle incompleto | `app/chamados/tests/test_reconstruir_lista_resolver.py:122` |

### Mutantes para a sessão plantar

| RED | Trecho vigente → defeito a plantar |
|---|---|
| 1 | `if list(_metadados_invalidos(anterior, linha.lista_lavrada_em)) or next(_campos_divergentes(linha, anterior), None):` → `if True:` |
| 2 | `if linha.versao_lista != VERSAO_LISTA:` → `if False:` |
| 3 | Inverter a ordem de `_persistir(lotes, existentes)` e `_garantir_controle(agora, controle, integral=integral)`. |
| 4 | `filter(pk__in=ids)` → `filter(colaborador_id__in=AvisoResolver.objects.filter(pk__in=ids).values('colaborador_id'))`. A confirmação antiga da mesma pessoa denuncia o alcance indevido. |
| 5 | `chave_evento = uuid4() if chave_evento is None else UUID(str(chave_evento))` → `chave_evento = uuid4()` |
| 6 | Primeiro `AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True)` → `transaction.on_commit(lambda: AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True))` |
| 7 | Primeiro `with transaction.atomic():` do produtor → `with transaction.atomic(savepoint=False):` |
| 8 | Segundo `with transaction.atomic():` do produtor → `with transaction.atomic(savepoint=False):` |
| 9 | `return False` no final do produtor → `return True` |
| 10 | `aviso_estado__in=('pendente', 'falha')` → `aviso_estado='pendente'` |
| 11 | `escrever({}, 'OCUPADO')` → `escrever({}, 'APLICADO')` | [nao verificado]
| 12 | `_confirmar_avisos(ids, agora)` → `transaction.on_commit(lambda: _confirmar_avisos(ids, agora))` |
| 13 | `aviso_confirmado_em__lte=agora - timedelta(days=7)` → `criado_em__lte=agora - timedelta(days=7)` |
| 14 | `conferir()` imediatamente antes de `_persistir(lotes, existentes)` → `pass`. |
| 15 | `grupos[motivo, '/'.join(direcao.groups())][int(pergunta)] += 1` → executar essa linha somente quando a pergunta já existe no coletor ou quando o coletor está vazio. |
| 16 | Primeiro `return True` de `coletar` → `return False`, suprimindo operações individuais. |
| 17 | `cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, ' + modo)` → `cursor.execute('SET TRANSACTION ISOLATION LEVEL READ COMMITTED, ' + modo)` | [nao verificado]

Sítios dos mutantes 1–14 e 17 em `app/chamados/services/lista_resolver_lavrada.py:175–402`, exceto 11, em `app/chamados/management/commands/reconstruir_lista_resolver.py:77–80`. Mutantes 15–16 em `app/chamados/management/commands/reconstruir_lista_resolver.py:21–33`.

Mutantes complementares da trava:

- `if chave not in travadas:` → `if True:`
- Suprimir a conferência `if connection.connection is not sessao or sessao.closed:` de `conferir()`.

Ambos cobrados por `app/chamados/tests/test_avisos_resolver.py:120`.

## Apetite

Linhas que entram, incluindo o arquivo novo.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto e contrato estrutural | 218 | 300 |
| Testes e censo | 349 | 350 | [nao verificado]

Contagem obtida por `git diff --numstat` e pelas 183 linhas de `app/chamados/tests/test_avisos_resolver.py`.

## Conferência pendente

- AST válido nos sete arquivos alterados e `git diff --check` sem ocorrências.
- RED executado, mutantes mortos, suíte inteira e OPUS final [nao verificado]. [nao verificado]
- Comportamento concorrente efetivo em PostgreSQL, duração da publicação e resumo dos 377 registros reais [nao verificado].
- Validação e instalação do cron [nao verificado].

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:345, testemunha=app/chamados/services/resolver.py:128, RED=1–17 acima, quem-mais-le=app/chamados/services/resolver.py:168 e bin/cron_run.sh:19, juizes novos=0, padrao=Single Source of Truth.

## 27/12 20:58 · sessao c1d944c5e1be · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | proximo: construir A CHAVE com o censo ampliado, na vez do aval, depois de declarar a autoridade existente | onde: app/docs/CORTES.md:2871-2882.

# PARTE A — Dossiê

## 1. Regra da fatia

O corte vigente restringe a escrita das permissões e dos dados da conta superusuária, preserva as demais operações e fixa uma volta depois da primeira leitura. `app/docs/CORTES.md:2871`.

Há três classes de operação:

- **Escrita de privilégio:** exige superusuário.
- **Escrita de credencial ou dados de conta:** exige superusuário quando o alvo é superusuário. Para alvo comum, mantém a autorização atual.
- **Operações ordinárias de colaboradores:** conservam as autorizações atuais, inclusive quando produzem alterações derivadas na conta comum.

Fonte das três classes: `app/docs/CORTES.md:2871,2881`.

### Autoridade existente

A casa já responde à pergunta necessária em `tem_acao(user)` sem argumentos. Um usuário autenticado, ativo e superusuário obtém `True`. Uma conta comum obtém `False`, porque o conjunto de ações procuradas fica vazio. O decorador `acao_required()` reutiliza essa função. `app/colaboradores/mixins.py:315-341`.

Essa será a pergunta da chave. Preserva as 33 ações existentes, dispensa um codename novo e evita tocar `mixins.py`, que está na raia da fatia 1. `app/colaboradores/mixins.py:315-325`, `app/docs/CORTES.md:2841,2881`.

A cópia não contém metadados Git utilizáveis. A identidade entre o HEAD e o hash informado, assim como a limpeza da cópia, ficam **[nao verificado]**.

## 2. Censo dos escritores

O censo seguiu escritas de `User`, `Group`, `Permission`, `Setor`, perfil, relações M2M, credenciais e sessões, incluindo serviços, administração e comandos. O contrato estrutural atual já identifica famílias `Colaborador`, `LigacaoConta` e `Setor`, mas sua cobertura precisa ser ampliada para as escritas nativas de autenticação. `app/core/portas.py:458-468`, `app/core/censo_escritas.py:41-76`.

Nas tabelas seguintes:

- **G** significa a autorização atual por `gerir_usuarios`.
- **S** significa `tem_acao(ator)` verdadeiro.
- **A** significa a autorização atual da operação, acrescida de S quando o alvo for superusuário.

A exigência decorre de `app/docs/CORTES.md:2871` e a implementação da pergunta de `app/colaboradores/mixins.py:315-325`.

### 2.1. Contas, setores e quadro

| Porta | Escrita e autorização atual | Exigência |
|---|---|---|
| E01 | Vincular ou desvincular setor de conta. G, com restrição ao próprio usuário. `app/core/views_usuarios.py:191-215` | S, preservada a restrição ao próprio usuário. |
| E02 | Conceder ou retirar direito no quadro. GET e POST usam G. `app/core/views_quadro.py:13-69` | GET continua G. POST exige S. |
| E03 | Criar setor, com semeadura pelo sinal. G. `app/core/views_usuarios.py:239-260` | S. |
| E04 | Renomear setor. G. `app/core/views_usuarios.py:356-373` | S. |
| E05 | Ativar ou desativar setor. G. `app/core/views_usuarios.py:374-380` | S. |
| E06 | Excluir setor. G. `app/core/views_usuarios.py:381-388` | S, com as recusas existentes. |
| E07 | Criar conta da equipe, gravando senha, grupos, `is_staff` e eventualmente `is_superuser`. G. Hoje há restrição adicional apenas para determinados perfis. `app/core/views_usuarios.py:262-321` | S para todos os perfis. |
| E08 | Conceder ou revogar superusuário. Já exige a marca `is_superuser` e impede alteração de si próprio. `app/core/views_usuarios.py:70-89` | S, mantendo as recusas atuais. Nenhuma revogação de produção pela implantação. |
| E09 | Alterar nome, sobrenome e e-mail da conta. G. `app/core/views_usuarios.py:324-340` | A. |
| E10 | Emitir senha provisória de conta da equipe. G. `app/core/views_usuarios.py:341-346`, `app/core/credenciais.py:185-194` | A. |
| E11 | Bloquear ou desbloquear conta da equipe. G. `app/core/views_usuarios.py:347-353`, `app/core/credenciais.py:196-204` | A. |

As portas de escrita acima devem recusar antes de alterar o objeto, relações, senha ou trilha de sucesso. Nas portas JSON, a recusa é HTTP 403 com mensagem. Nas portas HTML e HTMX, usa-se a resposta de ação existente, observando que o 204 de HTMX pode transportar uma mensagem de erro. `app/core/views_quadro.py:13-15`, `app/core/respostas.py:123-180`.

Os antigos endereços de listagem, edição, reset e criação de usuário redirecionam para a tela atual. Devem continuar sem constituir escritores independentes. `app/core/views_usuarios.py:21-32,64-66`, `app/core/urls.py:82-100`.

### 2.2. Cadastro e aplicativo do colaborador

| Porta | Escrita e autorização atual | Exigência |
|---|---|---|
| E12 | Alterar perfil do colaborador e `User.is_staff`. G. `app/colaboradores/views.py:1727-1737`, `app/core/credenciais.py:126-147` | S, inclusive para colaborador sem conta. |
| E13 | Alterar CPF, sincronizando `User.username`. `editar_cadastro`. `app/colaboradores/views.py:1476-1477,1533-1553,1584-1587` | A para a mudança de login. Cadastro ordinário preservado. |
| E14 | Redefinir senha para CPF. G. `app/colaboradores/views.py:1744-1754`, `app/core/credenciais.py:47-64` | A. |
| E15 | Definir senha provisória manual. G. `app/colaboradores/views.py:1827-1846`, `app/core/credenciais.py:67-81` | A. |
| E16 | Bloquear ou desbloquear acesso do colaborador. `toggle_acesso`. `app/colaboradores/views.py:1852-1861`, `app/core/credenciais.py:84-97` | A. |
| E17 | Resetar onboarding, foto, token e dispositivos. G. `app/colaboradores/views.py:1759-1773`, `app/core/credenciais.py:150-182` | A. |
| E18 | Disparar onboarding individual e em massa. G. `app/colaboradores/views.py:1783-1818` | G para comuns. S para alteração de alvo superusuário. No lote, informar alvos protegidos recusados. |
| E19 | Desligar colaborador e bloquear sua conta por dentro. `editar_cadastro`. `app/colaboradores/views.py:1669-1699`, `app/colaboradores/services/desligamento.py:208-232` | Manter desligamento comum. Proteger previamente a alteração de uma eventual conta superusuária vinculada. |
| E20 | Reativar colaborador e liberar a conta. `editar_cadastro`. `app/colaboradores/services/desligamento.py:315-345` | Manter reativação comum. Mesma proteção do alvo superusuário. |
| E21 | Admitir colaborador e criar conta pessoal com senha inicial. `editar_cadastro`. `app/colaboradores/views.py:1334-1335,1415-1446` | Preservar. A conta nasce sem privilégio de equipe. |
| E22 | Trocar a própria senha na web e nos dois caminhos da API. `app/core/views.py:279-323`, `app/api/views.py:2864-2928`, `app/api/views_core.py:1187-1251` | Preservar autenticação do dono, senha atual e tratamento da sessão. |

**Achado adicional de concorrência:** `salvar_inteiro()` e `salvar_reativacao()` fazem `save()` completo. Um objeto carregado antes de uma alteração autorizada de perfil pode regravar o perfil antigo. O escritor deve preservar no banco os campos de privilégio que a operação ordinária não modifica. `app/colaboradores/services/colaborador.py:152-161,184-200`.

A mesma precaução vale para saves completos de `User` nos escritores de senha. `app/core/credenciais.py:54-55,70-71,222-223`.

### 2.3. Ligação da pessoa à conta

A ligação é dado da conta e aceita contas de gestão superusuárias. A associação, hoje, não concede direitos nem troca senha. `app/colaboradores/services/estrutura.py:325-332,396-419`, `app/core/views_supervisao_campo.py:52-65`, `app/colaboradores/tests/test_ligacao_conta.py:214`.

| Porta | Hoje | Exigência |
|---|---|---|
| E23 | Ligar conta livre a uma pessoa. G. `app/core/views_supervisao_campo.py:212-220,253-263`, `app/colaboradores/services/estrutura.py:396-419` | A sobre a conta escolhida. |
| E24 | Desligar ou trocar conta vinculada. G. `app/colaboradores/services/estrutura.py:435-451` | A sobre a conta atual e sobre a substituta. |
| E25 | Excluir supervisor, redistribuindo postos e encerrando ligação. G. `app/core/views_supervisao_campo.py:224-243,253-263` | A sobre a conta que será desligada, antes da primeira alteração de postos. |

A recusa por postos ainda vinculados, a atomicidade da troca e as unicidades permanecem exigidas. `app/colaboradores/services/estrutura.py:340-366,435-451`, `app/colaboradores/models.py:670-690`, `app/docs/CORTES.md:2235`.

A ocorrência concreta de superusuário ligado a colaborador em produção é **[nao verificado]**.

### 2.4. Django Admin

O `/admin/` está montado nas configurações principal, CI e pública. A aplicação instala `django.contrib.auth`. `app/config/urls.py:24`, `app/config/urls_ci.py:6`, `app/config/urls_public.py:7`, `app/config/settings/base.py:10-11`.

O censo da cópia não encontrou substituição própria de `UserAdmin` e `GroupAdmin`. O funcionamento exato dos formulários e das permissões nativas da dependência instalada fica **[nao verificado]**. A árvore declara Django 5.2.14. `app/requirements.txt:13`.

O contrato precisa provar estas portas reais com o Django carregado na cópia de construção:

| Porta | Escrita abrangida | Exigência |
|---|---|---|
| E26 | Adicionar usuário pelo admin. | S para criação administrativa de conta da equipe. |
| E27 | Alterar `groups`, inclusive setor e grupos soltos. | S. |
| E28 | Alterar `user_permissions`, inclusive permissões administrativas nativas. | S. |
| E29 | Alterar `is_staff`. | S. |
| E30 | Alterar `is_superuser`. | S. |
| E31 | Alterar login, e-mail, nome ou outros dados de alvo superusuário. | S. |
| E32 | Alterar senha, inclusive pela página específica de senha do admin. | A. |
| E33 | Alterar `is_active`. | A. |
| E34 | Excluir usuário, individualmente ou em massa. | S quando houver superusuário ou retirada de relações de privilégio. |
| E35 | Criar, editar ou excluir Group, incluindo permissões e membros. | S. |
| E36 | Inline, M2M reversa ou ação em massa que produza qualquer das escritas anteriores. | Mesma exigência do dado escrito. |

Fundamento das exigências: `app/docs/CORTES.md:2871,2881`. Molde local das recusas de escrita no Django Admin: `app/core/admin.py:46-75`.

A abertura das fichas nativas conserva a autorização de leitura já existente. A fatia não concede acesso administrativo a quem hoje não o possui. Os campos protegidos devem aparecer em leitura, e o POST forjado deve ser recusado. `app/core/admin.py:32-75`, `app/docs/CORTES.md:2871,2881`.

Já existe proteção integral de leitura para `ColaboradorAdmin`, incluindo perfil e usuário relacionado. Deve continuar assim. `app/colaboradores/admin.py:47-71`.

### 2.5. Comandos, sinais, automações e cargas

| Porta | Hoje | Exigência |
|---|---|---|
| E37 | `setup_grupos` cria `dp_rh`, `admin_ti`, `gestor` e acrescenta `admin_ti` a todos os staff, sem ator Django. `app/core/management/commands/setup_grupos.py:8-17` | Autenticação explícita de S antes de qualquer escrita. |
| E38 | `suporte_hasner --instalar` cria setor e acrescenta o usuário indicado ao grupo. `--por` identifica um usuário sem comprovar sua autorização. `app/pautas/management/commands/suporte_hasner.py:41-94` | Autor S autenticado, separado do usuário beneficiário. |
| E39 | `diagnostico_login --reset` chama o escritor de senha. `app/colaboradores/management/commands/diagnostico_login.py:23-35` | Manter comuns. Recusar alvo super sem S autenticado. |
| E40 | `regerar_senhas_iniciais --apply` redefine senhas em lote. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-25,40-73` | Mesma proteção por alvo. Informar recusas e preservar o dry-run. |
| E41 | `garantir_user_sistema` cria conta técnica e pode normalizar `is_active`, `is_staff` e `is_superuser` de conta existente. `app/core/management/commands/garantir_user_sistema.py:13-43` | Preservar garantia da conta técnica comum. Recusar normalização que retire superusuário. |
| E42 | `health_crawl` cria sessão diretamente com ID e hash do usuário, escolhendo contas pelos grupos. `app/core/management/commands/health_crawl.py:77-103` | Excluir superusuários da seleção automática e proteger a criação de sessão diretamente. Preservar crawler comum. |
| E43 | Efetivação agendada do desligamento. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45-56` | Manter execução comum e respeitar a autorização do ato original quando houver alvo protegido. |
| E44 | Provisionamento de tenant pela web, criando setores e primeiro superusuário. Já tem guarda de superusuário. `app/tenants/views.py:21,42-67`, `app/tenants/bootstrap.py:13-42` | Conservar guarda e bootstrap atômico. |
| E45 | Provisionamento do tenant vazio pela CLI. `app/tenants/management/commands/criar_cliente.py:7-37`, `app/tenants/bootstrap.py:19-24` | Conservar a inicialização de infraestrutura e a recusa de execução sobre tenant já inicializado. |

Um parâmetro com nome de usuário não autentica o ator do comando. A decisão técnica é reutilizar autenticação Django e entrada protegida da senha, cujo molde de prompt já aparece no provisionamento. `app/api/login_helpers.py:130-165`, `app/tenants/management/commands/criar_cliente.py:21`.

O acesso efetivo de uma conta comum ao shell, ao processo de deploy ou ao banco é **[nao verificado]**. [nao verificado]

#### Escritas derivadas e históricas

- O sinal de `Setor` cria ou atualiza Group, semeia permissões e remove Group na exclusão. Fecha-se a origem que permite a escrita do setor, preservando o sinal como escritor derivado. `app/colaboradores/signals.py:9-43`, `app/colaboradores/mixins.py:347-392`.
- As migrations históricas semeiam permissões e grupos. Algumas reversões excluem permissões. Permanecem intactas. `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:29-50`, `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:22-41`, `app/colaboradores/migrations/0036_acao_ver_relatorios.py:4-14`, `app/colaboradores/migrations/0037_acoes_folha_ferias_comunicados.py:20-38`, `app/colaboradores/migrations/0038_acoes_classe2_residuais.py:24-38`, `app/colaboradores/migrations/0055_acao_autorizar_he.py:28-43`, `app/colaboradores/migrations/0058_acao_gestao_campo.py:5-16`.
- A criação histórica da conta técnica está em `app/core/migrations/0003_user_sistema.py:9-17`.
- A máscara da sombra altera nomes, login e e-mail. Tem verificação do banco configurado e do banco efetivo. Preservar essa delimitação. `bin/sombra_mascara.py:36-39,60-77`.
- A carga semanal grava regras de jornada com `gerir_usuarios`. Não grava conta, setor ou permissão. `app/core/services/carga_semanal.py:24-31,64-132`.
- O copiloto entrega propostas para aplicação pelo usuário autenticado. Seu despachante atual enumera operações de férias, escala, declarações, cobrança, ausência e lote de chamados. Nenhum escritor da chave foi identificado nesse despachante. `app/core/views_ia.py:7-11,159-174`.
- O smoke de chamados cria usuários de teste e exige banco de teste. Preservá-lo. `app/chamados/management/commands/smoke_chamados.py:31-45,69-72`.

Outras importações externas, fixtures operacionais fora da árvore ou manipulações SQL em produção são **[nao verificado]**.

## 3. O que não muda

| Operação preservada | Sítio em que um corte largo quebraria a operação |
|---|---|
| Lista da equipe, ficha de usuário, ficha de setor e quadro em leitura | Colocar S em `_requer_admin` ou no início de `quadro_setores_api` também fecharia o GET. `app/core/views_usuarios.py:16-17,93-125,148-187,217-236`, `app/core/views_quadro.py:13-69`. |
| Lista de usuários colaboradores | Trocar G por S na leitura da página. `app/colaboradores/views.py:1713-1721`. |
| Dados ordinários, senha e bloqueio de conta comum da equipe | Colocar S antes do despacho inteiro de `ficha_usuario_acao`. `app/core/views_usuarios.py:324-353`. |
| Reset para CPF, senha provisória e bloqueio de conta pessoal comum | Colocar S incondicionalmente em `credenciais.py`. `app/core/credenciais.py:47-123`. |
| Onboarding comum, individual e em massa | Restringir por inteiro as portas atuais de G. `app/colaboradores/views.py:1759-1818`. |
| Admissão e senha inicial do colaborador | Barrar genericamente `User.objects.create_user`. `app/colaboradores/views.py:1415-1446`. |
| Desligamento imediato e agendado | Barrar `definir_acesso` sem considerar alvo e a origem do ato. O desligamento efetivo chama o serviço com `request=None`. `app/colaboradores/services/desligamento.py:231`. |
| Reativação | Barrar `definir_acesso` ou o save de situação. `app/colaboradores/services/desligamento.py:315-345`. |
| Troca da própria senha | Barrar genericamente `set_password`. `app/core/credenciais.py:207-231`. |
| Ligação comum, retirada comum, troca comum e gestão dos postos | Restrição global de G para S na Gestão de campo. `app/core/views_supervisao_campo.py:189-263`. |
| Carga semanal | Redefinir globalmente a resposta de `gerir_usuarios`. `app/core/services/carga_semanal.py:24-31`. |

Na admissão, o escritor cria o login pessoal com CPF e senha inicial, associa o colaborador e marca a troca obrigatória. A chamada exibida não concede grupo, `is_staff` ou `is_superuser`. `app/colaboradores/views.py:1415-1446`.

## 4. Escalada em dois passos

| Caminho | Fechamento |
|---|---|
| Alterar senha de superusuário, autenticar-se com a senha recém-definida | Proteger o alvo em todas as portas de reset, inclusive cadastro e admin. `app/core/views_usuarios.py:341-346`, `app/core/credenciais.py:47-81,185-194`. |
| Alterar e-mail ou login de superusuário, usar recuperação ou autenticação | Proteger ambos os campos, inclusive CPF que sincroniza login. `app/core/views_usuarios.py:334-340`, `app/colaboradores/views.py:1585-1587`. |
| Obter primeiro uma conta pessoal, depois promovê-la | Admissão permanece acessível. A promoção de perfil e `is_staff` exige S. `app/colaboradores/views.py:1415-1446,1727-1737`, `app/core/credenciais.py:126-147`. |
| Conceder a si direito direto ou grupo com permissões administrativas, depois alterar outro usuário | Proteger Group, `user_permissions`, `groups` e flags no admin; testar com permissões nativas de administração já concedidas ao atacante. `app/config/urls.py:24`, `app/docs/CORTES.md:2871`. |
| Obter grupo solto por comando e usar a posição administrativa | Proteger `setup_grupos` e `suporte_hasner --instalar`. `app/core/management/commands/setup_grupos.py:8-17`, `app/pautas/management/commands/suporte_hasner.py:69-94`. |
| Usar sessão comum aberta antes da chave | Perguntar novamente ao ator vigente em cada POST. Uma sessão anterior não dá resposta S. `app/colaboradores/mixins.py:315-325`, `app/config/settings/base.py:57-60`. |
| Produzir sessão de superusuário pelo crawler | Retirar superusuário da seleção e recusar criação direta de sua sessão sem autorização. `app/core/management/commands/health_crawl.py:77-103`. |
| Carregar objeto comum, outro ator promover a conta, salvar objeto antigo por cima | Trava e releitura do alvo antes da escrita protegida, atualização somente dos campos da operação. `app/core/credenciais.py:54-55,70-71,222-223`, `app/colaboradores/services/colaborador.py:152-161`. |

O link WebView encontrado é de autenticação temporária do próprio usuário, com consumo e login. Não é redefinição de senha. `app/api/views.py:2996-3017`, `app/core/views.py:1242-1259`.

Uma porta externa de recuperação de senha por e-mail e sessões superusuárias previamente comprometidas são **[nao verificado]**.

## 5. A tela

A resposta da porta deve alimentar os controles exibidos, usando `tem_acao` como autoridade. `app/docs/LEIS-UI.md:23-25`, `app/colaboradores/mixins.py:315-325`.

| Tela | Para conta comum com G |
|---|---|
| Contas da equipe | Retirar criação de conta e setor. Preservar tabela e gavetas. `app/templates/core/config/usuarios_ad.html:8-42,91-98`. |
| Ficha da conta | Retirar vincular/desvincular setor. Para alvo superusuário, dados em leitura e sem senha provisória ou bloqueio. `app/templates/core/config/_ficha_usuario.html:15-65`. |
| Ficha de setor | Nome, estado, matriz e membros em leitura. Retirar edição, exclusão e alternância do quadro. `app/templates/core/config/_ficha_setor.html:10-39,50-62`. |
| Quadro geral | Manter matriz visível, sem controle editável de direitos. `app/templates/core/config/usuarios_ad.html:361

[truncado em 20000 de 54694 caracteres]

## 27/12 20:57 · sessao dc9b46d79115 · - · - · origem=Ronald (tmux)

Confirmados 1, 2, 5 e 6.

- **1 e 2:** aplicar prova negativa sob `lanca.lock`, sondando as travas pertinentes antes de reler registro/GO, incluindo após consulta de unidade inativa. Vinculação positiva durante execução permanece permitida. `bin/acorda.py:487,524-559,582-589,607-620`
- **5:** distinguir revogação após GO de alteração estrutural do plano. Ler geração e pausa sob trava global, devolver explicitamente 71 pelo executor e pela CLI, recuperar `PID… RC 71` mesmo da geração anterior e publicar recusa pré-unidade com evidência, uma vez. Não fabricar resultado de tentativa. `bin/acorda.py:394-404,425-449,529-545,659-660; bin/codex_admissao.py:295-306`
- **6:** primeira recusa efetiva inicia janela durável de 180 segundos. Reconsiderar dentro desse prazo com a mesma reserva. Vencida, publicar divergência com a causa comprovada e impedir novos GO automáticos. A referência legada é a janela de três passagens de recuperação, sem importar o vencimento de identidade para a volta. `bin/rc_sem_colher.py:76-86,158,394-410,473-485`

Casos e alterações dos mutantes encaminhados ao orquestrador. Execução dos casos e contagem efetiva [nao verificado]. Nenhum arquivo criado, editado ou apagado.

## 27/12 20:57 · sessao 2f7e37757833 · - · - · origem=Ronald (tmux)

**B3 confirmado.** O erro global interrompe a ACORDA antes dos planos legados e o juiz antes das demais listas. A cura deve bloquear exclusivamente decisões dependentes do registro, preservar a avaliação dos recibos independentes e contabilizar o diagnóstico único na saída normal do juiz. A chave especial precisa poder ser colhida pela porta real, preservando o plano da volta. `bin/acorda.py:488-502,621-635; bin/rc_sem_colher.py:355-367,465-504,997-1052; bin/colher_rc.py:104-125`

**B4 confirmado.** A pesquisa da reserva histórica intercepta `vai_consumir` antes da consulta à pendência nova. Separar a prova do fechamento registrado da intenção de despacho atual, permitindo o novo gatilho somente após validar o recibo histórico. Ajustar conjuntamente `consumiu`, `vai_consumir` e `colheu`, mantendo a exclusão por identidade da abertura original. `bin/rc_sem_colher.py:429-504; bin/acorda.py:507-518; bin/colher_rc.py:106-113`

**Corrida adicional no juiz.** A trilha pode ser fotografada antes de gravar o resultado, enquanto a leitura posterior do registro e do recibo encontra o verde recém-publicado. O resultado ausente na fotografia faz o juiz acordar indevidamente. Colher uma fotografia coerente sob a trava compartilhada existente, incluindo o RELATO, sem adquirir novamente a trava nos chamadores que já a detêm. Reutilizar texto e mtime da fotografia do recibo. `bin/rc_sem_colher.py:337,355,258-272,450-457,990-1026; bin/acorda.py:566-577,607-620; bin/colher_rc.py:155-168`

**Controles corretos.** A leitura de JSON das vagas ocorre sob a meta-trava e precede a sondagem das respectivas leases. RC, PROXIMO e recibos de aval usam texto e mtime do mesmo descritor. A colheita repete a preparação sob a trava exclusiva. `bin/rc_sem_colher.py:258-262,371-385,620-628,834-862; bin/colher_rc.py:149-168`

**Testes.** Ampliar B18 com legado despachável, vermelho independente, aval, outras listas, colheita real do diagnóstico e recuperação integral do registro. Acrescentar caso de publicação real de plano novo após volta verde sem sucessor, com controle de recibo adulterado e abertura única. O mutante 18 exige reancoragem. O mutante 10 conserva a regra de integridade global. `bin/tests/test_acorda.sh:1169-1186; bin/tests/test_colher_rc.sh:606-631`

Estimativa de 45–75 linhas novas e 12–25 retiradas no juiz, 4–15 novas na porta se necessário para a chave especial, 60–95 de testes [nao verificado]. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Uma janela de leitura de `bin/rc_sem_colher.py:559-702` ultrapassou o limite solicitado.

## 27/12 20:57 · sessao c8ffffb7d3ef · - · - · origem=Ronald (tmux)

**B7 confirmado como caminho condicional.** O cliente `systemd-run` executa em sessão própria e seu retorno é seguido pela leitura do registro. Sem fechamento, `tentativa.py` retorna 90. O titular colhe o executor, informa RC e aguarda EOF, que ocorre quando o relé termina. Nessa altura a vaga fica livre, mesmo que a unidade sobreviva. A sobrevivência efetiva na VM está [nao verificado]. `bin/tentativa.py:91-96,154-168; bin/codex_admissao.py:148-176,295-306; bin/acorda.py:406-430`.

**Cura mínima:** conservar o relé e a lease depois do RC do lançador, reconciliando a tentativa exclusiva até provar término da unidade. Preservar o lock do lançador e liberar meta/global normalmente. Distinguir unidade viva, finalizada e consulta indisponível, com recuo entre consultas. Fechamento registrado determina o resultado, enquanto ausência ou estado terminal confirmado determina a liberação da vaga. `bin/acorda.py:302-327,347-368,406-430; bin/codex_admissao.py:166-176`.

Manter o executor em `_abre_volta`, substituindo `execv` por supervisão do subprocesso, conserva também o lock de abertura e os descritores herdados. A espera no relé cobre inclusive a morte do executor enquanto o titular sobrevive. A proteção contra morte do próprio relé exigiria outro desenho, pois EOF manda matar o grupo executor. `bin/acorda.py:441-456; bin/codex_admissao.py:139-165,295-306`.

**RED B03_cliente_morto:** dublê com unidade separada, matar apenas `systemd-run`, provar flock ocupado enquanto ela estiver viva e livre após término comprovado. Uma abertura e um fechamento. O mutante novo retira a espera pós-RC. A montagem existente mata somente a ACORDA. `bin/tests/test_acorda.sh:1226-1245,1299-1313,1347`.

O ensaio concreto de VM isolado, enviado ao agente principal, usa cópia de `tentativa.py` em `/tmp`, porta fictícia `sleep 12`, unidade com identificação exclusiva, SIGKILL somente no cliente, consulta de estado e conferência do gancho, com teto externo de 45 segundos.

O corte permite conservar a vaga por essa mecânica existente. Alterar `bin/tentativa.py` implica repetir seus casos na VM. `app/docs/CORTES.md:2239,2242-2245`. Nenhum ensaio executado e nenhum arquivo alterado nesta leitura.

## 27/12 20:54 · sessao 2a6ac6f2be1f · - · - · origem=Ronald (tmux)

Censo A1–A3 entregue ao agente principal, com as referências da árvore e as seguintes contagens:

- 19 perguntas literais a `gerir_usuarios`, correspondentes a 37 sítios funcionais após expandir os dois helpers.
- 33 direitos cadastrados, com 288 pares direito–linha em 279 linhas explícitas distintas. Há também consultas indiretas identificadas.
- 55 linhas leitoras de `is_staff`, agrupadas por finalidade.
- Dois templates consultam permissões RBAC diretamente para liberar ações.
- `ver_escala` singular está ausente do catálogo de migrations.
- A equivalência dos novos direitos deve nascer exclusivamente em `tem_acao`, preservando seu comportamento atual até a virada. `app/colaboradores/mixins.py:315-325`

A relação individual das 27 contas e seus direitos efetivos está [nao verificado]. Nenhum arquivo alterado.

## 27/12 20:54 · sessao c3cb646ce49f · - · - · origem=Ronald (tmux)

### Censo complementar da chave

| Porta | Hoje | Exigência e recusa |
|---|---|---|
| Alterar perfil de colaborador | `gerir_usuarios`; grava perfil e `is_staff`. `app/colaboradores/views.py:1727-1737`, `app/core/credenciais.py:126-145` | Somente superusuário, antes de ambas as gravações. |
| Reset para CPF | `gerir_usuarios`. `app/colaboradores/views.py:1744-1754` | Preservar alvo comum; superusuário como alvo exige ator superusuário. |
| Senha manual | `gerir_usuarios`. `app/colaboradores/views.py:1827-1846` | Mesma proteção por alvo, antes de senha e flag. |
| Bloqueio/desbloqueio | `toggle_acesso`. `app/colaboradores/views.py:1852-1861` | Preservar direito atual para alvo comum; proteger alvo superusuário. |
| CPF que muda login | `editar_cadastro`. `app/colaboradores/views.py:1476-1477`, `1533-1553`, `1585-1587` | Recusar alteração de login de alvo superusuário por comum, antes da transação. |
| Reset onboarding | `gerir_usuarios`. `app/colaboradores/views.py:1759-1773`, `app/core/credenciais.py:150-182` | Preservar fluxo comum e proteger reset de dispositivos/token de alvo superusuário. |
| Admissão | `editar_cadastro`, cria login CPF e senha CPF, sem atribuição de staff/grupos. `app/colaboradores/views.py:1334-1335`, `1415-1446` | Preservar integralmente; promoção posterior somente pelo superusuário. |
| Desligamento e reativação | `editar_cadastro`. `app/colaboradores/views.py:1669-1699`, `app/colaboradores/services/desligamento.py:231,329` | Preservar comuns; alvo superusuário protegido antes dos efeitos da cascata. Cron efetiva intenção vencida em `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`. |
| Ligar conta de gestão | `gerir_usuarios`, conta superusuária também elegível. `app/core/views_supervisao_campo.py:58-59,212-220,255-263`, `app/colaboradores/services/estrutura.py:330-331,396-418` | Preservar contas comuns, somente superusuário liga conta superusuária. |
| Desligar/trocar/excluir supervisor com conta | `gerir_usuarios`. `app/core/views_supervisao_campo.py:207-243,255-263`, `app/colaboradores/services/estrutura.py:435-450` | Proteger conta atual e substituta superusuárias. Manter atomicidade, histórico e recusa de desligar quem ainda tem postos. |
| Administração Django | Dependência Django 5.2.14, `app/requirements.txt:13`; instalada em `app/config/settings/base.py:10-13`; três URLs em `app/config/urls.py:24`, `urls_ci.py:6`, `urls_public.py:7`. Nenhum UserAdmin/GroupAdmin personalizado encontrado; comportamento interno da biblioteca [nao verificado]. | Guardar add/change/delete, alteração de senha, permissões diretas, grupos, flags e ações em massa. Preservar edição de dados comuns e acesso de leitura conforme permissões atuais. |
| `setup_grupos` | Cria grupos soltos e atribui `admin_ti` a todo staff. `app/core/management/commands/setup_grupos.py:8-16` | Somente ator superusuário comprovado, sem execução anônima. |
| `suporte_hasner --instalar` | Cria setor e vincula `--por`, sem verificar privilégio. `app/pautas/management/commands/suporte_hasner.py:41-94` | Separar quem autoriza de quem recebe a conta. Usar autenticação existente, recusar sem ator superusuário. `--fila` do cron permanece leitura, `app/config/crons.py:827`. |
| Resets por comando | `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-25,62-70`, `diagnostico_login.py:23-34`, ambos chamam credenciais com request ausente. | Preservar comuns, nunca resetar/desbloquear superusuário sem autor identificado. |
| Normalização de usuário sistema | Pode desativar e retirar superuser pelo nome `sistema`. `app/core/management/commands/garantir_user_sistema.py:12-41` | Recusar se o registro existente for superusuário, sem retirar privilégio automaticamente. |
| Bootstrap tenant | UI já tem `superuser_required`, `app/tenants/views.py:21,42-61`; cria setores/admin em `app/tenants/bootstrap.py:13-38`. CLI `app/tenants/management/commands/criar_cliente.py:23-30`. | Preservar bootstrap controlado em tenant vazio, que constitui a primeira identidade. Acesso operacional ao shell [nao verificado]. |
| Signal de Setor | Cria, renomeia, semeia e remove Group. `app/colaboradores/signals.py:9-43`, `app/colaboradores/mixins.py:391` | Autorizar na origem, preservar efeito derivado e semeadura. |
| Migrações históricas | `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:37-50`, `0035_catalogo_acoes_rbac_2.py:29-41`, `0036_acao_ver_relatorios.py:9-14`, `0037_acoes_folha_ferias_comunicados.py:27-38`, `0038_acoes_classe2_residuais.py:31-38`, `0055_acao_autorizar_he.py:35-43`, `0058_acao_gestao_campo.py:9-14`; `app/core/migrations/0003_user_sistema.py:8-9`. | Permanecem históricas, sem migração nesta fatia. |
| Máscara da sombra | Altera logins e dados, protegida por nome de banco configurado e real. `bin/sombra_mascara.py:36-40,55-77` | Preservar isolamento do ambiente. |
| Smoke de chamados | Superusuário temporário, banco de teste e rollback obrigatório. `app/chamados/management/commands/smoke_chamados.py:31-45,69-72` | Preservar, sem choque de arquivo necessário. |
| Troca de senha pelo dono | Exige senha atual, em ambos kernels. `app/api/views.py:2864-2880,2915-2928`, `app/api/views_core.py:1187-1203,1238-1251`; web `app/core/views.py:299-309`. | Preservar para o próprio usuário, com trilha e invalidadores existentes. |

**Achado de concorrência.** O `save()` inteiro em `app/colaboradores/services/colaborador.py:152-161` e a reativação em `184-200` podem sobrescrever um perfil anteriormente lido, após o superusuário alterá-lo. Chamadas em `app/colaboradores/views.py:434,1584,1640` e `app/colaboradores/services/desligamento.py:327`. Preservar os campos de autorização vigentes sob trava e acrescentar RED de objeto desatualizado.

**Escalada.** A alteração do CPF de perfil vinculado muda o login; o reset CPF ou manual muda a senha; uma conta comum conseguindo ambos para alvo superusuário alcança o superusuário. `app/colaboradores/views.py:1585-1587,1754,1846`. O token WebView em `app/api/views.py:2996-3017` é emitido para o próprio usuário e consumido em `app/core/views.py:1242-1259`; não encontrei rota de recuperação de senha. Sessão antiga de comum precisa recusar cada porta pela autorização vigente. Sessão de superusuário previamente comprometida [nao verificado].

**Telas.** Perfil seletor em `app/templates/colaboradores/gestao_usuarios.html:33-38`; senha e bloqueio `60-67`; senha/reset/onboarding em `app/templates/colaboradores/editar.html:231,237,253,260`. Gestão de campo `app/core/views_painel_campo.py:107,115`, `app/core/views_supervisao_campo.py:77-96,117-124`; nova conta e troca em `app/templates/core/partials/_supervisores_quadros.html:30-37`, `_supervisores_linha.html:7-15`; POST JS em `_supervisores_script.html:354,388,392`. Manter alvo super legível e retirar seus controles de troca/exclusão de comuns. Não cortar `contas_de_gestao()` global pois `app/colaboradores/services/estrutura.py:340-366` usa a população para julgar elegibilidade de postos.

**Selos.** `app/core/tests/test_bug116_credencial_deixa_trilha.py:156-215` cobre escrita de senha/ativo/dispositivos e trilha de todas as funções públicas. Estender o fechamento para alterações de autorização e admin sem ampliar exceções. Molde de introspecção/admin em `app/core/tests/test_admin_so_leitura.py:70-120,143-150`; testar administrador comum com também as permissões nativas de Django concedidas para evitar falso verde. `app/colaboradores/tests/test_colab_views_s109.py:281-293` tem nome de teste DP promovendo para [nome], mas ator é superusuário na fixture `36-38`; fica verde. `app/pautas/tests/test_suporte_hasner.py:40-42,59` vincula conta comum, deve passar com superusuário comprovado como autor distinto. Preservar testes dos fluxos autorizados `app/colaboradores/tests/test_editar_cpf.py:34-39`, `test_reativar_colaborador.py:41-54`, `test_colab_views_s109.py:54-76,194-229`, `test_ligacao_conta.py:126,148,165,189,206,214,649`.

Não executei testes ou escrevi arquivos. [nao verificado]

## 27/12 20:54 · sessao fe85b5be01ce · - · - · origem=Ronald (tmux)

Leitura A4–A6 concluída e referências enviadas ao agente principal. Destaques obrigatórios:

- `LigacaoConta` conserva unicidade por conta e por colaborador, histórico por intervalo e escritor único. A pessoa externa deve ter nome no próprio registro e nenhuma associação com postos. `app/colaboradores/models.py:670-692`, `app/colaboradores/services/estrutura.py:396-462`.
- Gestão de campo exclui pessoas externas da lista de supervisores, mas considera suas contas ocupadas. Histórico e atos precisam distinguir a autoria externa por ligação. `app/core/views_supervisao_campo.py:70-125`, `app/core/atos_de_gestao.py:565-653`.
- A virada deve cobrir também as credenciais JWT, tokens WebView e SSE. A conexão SSE atual verifica somente a existência e prazo da sessão e permanece aberta sem revalidação. `app/api/credencial.py:105-146,185-199`, `app/core/views.py:1241-1265`, `app/sse_server.py:31-95`.
- Os 34 tipos de chamados foram mapeados para os módulos, respeitando a autoria do catálogo. Áreas antigas sem correspondente explícito nos cinco setores exigem decisão registrada antes da virada. `app/chamados/catalogo/modulos.py:105-198`, `app/chamados/utils.py:24-72`.
- A conta `admin` aparece como autora padrão em três comandos. A identidade efetiva em produção está [nao verificado]. `app/pautas/management/commands/pauta_dia_em_aberto.py:68,82-84`, `app/pautas/management/commands/suporte_hasner.py:50-58`, `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:34-39`.

Leitura realizada sem alteração de arquivos.

## 27/12 20:53 · sessao 92d7d58e776a · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code provar código certo, vizinhos e mutantes | onde: app/chamados/tests/test_avisos_resolver_chamados.py:208

Construção concluída nos sete arquivos autorizados. Conferência estática por AST e `git diff --check` sem erros. Prova dos testes em execução [nao verificado]. [nao verificado]

## Quatro vermelhos

- **R-1:** cobra recusa C6 com `07:00`, aceitação com `17:00` e conserva os avisos 11 e 12 pelo ato pedido. `app/chamados/tests/test_avisos_resolver_chamados.py:239`
- **R-2:** cobra `cobrar/cobrar` inicialmente, `validar/resolver` após a resposta e igualdade integral na correção. Conserva as cobranças da resposta de fato. `app/chamados/tests/test_avisos_resolver_chamados.py:208`
- **R-3:** acrescenta escrita na ata da célula, confere nascimento do aviso e cobra rollback de ambos, além das cobranças existentes. `app/chamados/tests/test_e4b_c4_orm.py:218`
- **R-4:** completa o ambiente da porta real com o dublê do aviso. Conserva o selo da projeção vigente. `app/chamados/tests/test_os6_relogio_memoria.py:112`

## Mutantes para o Code

**R-1 — retirar a recusa C6.** `app/chamados/models.py:3939`

```diff
-            if pergunta_viva(self, **corte):
+            if False:
```

Mordida esperada na recusa de `07:00`. Mutante adicional para a classificação pelo ato. `app/chamados/models.py:3967`

```diff
-                                         tipo_aviso={'validar': 12, 'responder': 11}.get(resposta))
+                                         tipo_aviso=11)
```

Mordida esperada no aviso 12. `app/chamados/tests/test_avisos_resolver_chamados.py:270`

**R-2 — retirar a precedência da validação.** `app/chamados/catalogo/natureza.py:48`

```diff
     if tem_resp_nao_validada:
-        return 'admin_validar'
+        return 'colab'
```

Mordida esperada na mudança de lado após a primeira resposta. `app/chamados/tests/test_avisos_resolver_chamados.py:220`

**R-3 — permitir a retomada.** `app/chamados/services/foto_e4b.py:64`

```diff
     executar = (
         (signals._becos_post_save_pergunta, '_fechar'),
         (signals._isentos_post_save_colaborador, '_silenciar'),
         (signals._isentos_post_save_chamado, '_silenciar'),
+        (signals.retoma_regularizacoes_ao_fechar_disputa, '_retomar'),
     )
     recusar = (
-        (signals.retoma_regularizacoes_ao_fechar_disputa, '_retomar'),
```

Mordida esperada na cobrança do callback recusado pelo nome. `app/chamados/tests/test_e4b_c4_orm.py:239`

**R-4 — mutante histórico S143.** `app/chamados/tests/test_e4c_f5_volta3_selos.py:79`

Seletor `F5_VOLTA3_MUTANTE=s143_coluna_diverge_do_vigente`.

```diff
+                if validar:
+                    self.validada_em = quando
+                    campos.append('validada_em')
                 DecisaoPergunta.registrar(lote_do_carimbo, projecao=(self, campos),
```

Mordida esperada na igualdade entre coluna gravada e validação vigente. `app/chamados/tests/test_os6_relogio_memoria.py:185`

**R-5 — retirar o aviso do registro bem-sucedido.** `app/chamados/models.py:5385`

```diff
-                avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas),
-                                        ((cid, dia) for _cel, cid, dia in eventos))
+                pass
```

Mordida esperada em `assert_called_once()`. `app/chamados/tests/test_e4_expand.py:446`

A execução e o motivo efetivo de cada RED estão [nao verificado].

## Conta das inclusões

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/chamados/tests/test_avisos_resolver_chamados.py:208` | 0 | 14 |
| `app/chamados/tests/test_e4b_c4_orm.py:218` | 0 | 7 |
| `app/chamados/tests/test_os6_relogio_memoria.py:112` | 0 | 1 |
| `app/chamados/tests/test_e4_expand.py:413` | 0 | 7 |
| `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:37` | 0 | 1 |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:193` | 0 | 1 |
| `app/chamados/tests/test_e4_backfill_porta_c3.py:590` | 0 | 5 |
| **Total medido** | **0/62** | **36/48** |
| **Saldo** | **62** | **12** |

Uma inclusão acima da proposta de 35, dentro do teto.

## Pendências

- Provar os quatro vermelhos, os vizinhos do censo de x_2 e os mutantes na pista [nao verificado].
- Executar os dois selos C12 indicados no brief [nao verificado].
- Abrir a leitura do verificador após as provas. Bloqueio devolve a obra ao Ronald, conforme x_3.

LEI-AKITA: origem=app/chamados/models.py:3966, testemunha=app/chamados/catalogo/natureza.py:44, RED=app/chamados/tests/test_avisos_resolver_chamados.py:208, quem-mais-le=censo x_2, juizes novos=0, padrao=Single Source of Truth.

## 27/12 20:53 · sessao 1d4743f9b285 · - · - · origem=Ronald (tmux)

Conferência final de lei e cruzamentos, somente leitura.

### Correções e observações de x₂/x₃

| Item | Resposta contratual |
|---|---|
| Divergência 1 | Ícone móvel somente na fatia em que Minha equipe ler postos reais. A referência correta na árvore atual é `app/docs/CORTES.md:1674`. |
| Divergência 2 | Virada futura com teto de uma volta após a primeira leitura, conforme x₂ e a exigência de teto em `CLAUDE.md:277-281`. |
| Divergência 3 | O corte literal e posterior autoriza obra de produto, com impacto declarado de zero colaboradores e minutos. Os dados raspados fundamentam a abertura, sem verificação independente da produção. `CLAUDE.md:214-215,255-269`, `app/docs/CORTES.md:2866-2869`. |
| Divergência 4 | JSP06 torna-se o caso obrigatório em cada sombra, com data, competência nenhuma, setor SUP e origem demonstrada de cada módulo. `CLAUDE.md:46-49`, `app/docs/CORTES.md:2869,2873-2875`. |
| Observação 1 | A Chave antecede o restante e cobre credenciais, Django Admin e perfil. `app/docs/CORTES.md:2871`. |
| Observação 2 | Manter `tem_acao` como autoridade, inclusive para equivalências. `app/docs/JUIZES.md:56`, `CLAUDE.md:74-76`. |
| Observação 3 | Declarar as autoridades existentes pelo rito de identidade de predicado e universo. `tem_acao` consta do mapa. Seu registro em `core/juizes.py` não foi encontrado. `.claude/skills/paradas-e-avais/SKILL.md:40-45,62-63`, `app/docs/JUIZES.md:56`. |
| Observação 4 | Período e autoria pela LigacaoConta vigente preservados. Pessoa externa autorizada. `app/docs/CORTES.md:2872,2875`, `app/colaboradores/models.py:670-690`. |
| Observação 5 | Continuar a recusa de desligar conta de pessoa com postos, pelo escritor existente. `app/docs/LEIS.md:766`, `app/docs/CORTES.md:2241,2642`. |
| Observação 6 | Confirmar catálogo e pergunta singular no censo, mantendo a regra expressa da virada. `app/docs/CORTES.md:2873`. |
| Observação 7 | Portas sem dono explícito são atribuídas pelo item 4, registradas no RELATO. `app/docs/CORTES.md:2874`. |
| Observação 8 | Fazer Ponto e Fazer Escala na revisão de batida. Duas respostas de `tem_acao` conjugadas. `app/docs/CORTES.md:2873`, `app/colaboradores/mixins.py:315-325`. |
| Observação 9 | Gestão de campo muda expressamente de direito. Conferir cada entrada da Resolver na virada, pois o corte anterior reservou sua abertura ao Ronald. F5 mantém a autorização vigente. `app/docs/CORTES.md:2242,2872-2873,2932`. |
| Observação 10 | Gaveta, botões condicionais, filtros cumulativos, resposta a erros e smoke das duas cascas. `app/docs/LEIS-UI.md:13-93`, `.claude/skills/front-ui/SKILL.md:15-17`. |
| Observação 11 | Campo mantém contrato das 42 portas, teto de duas voltas, escolha individual e Escala somente leitura. Virada condicionada às três empresas entregues e sim do Ronald. `app/docs/CORTES.md:2398-2406,2841,2870,2877-2878`. |
| Observação 12 | Entrada de produto, corte literal, tetos 1/2/2 e dependências obrigatórias. Dossiê antes da vaga, uma mão, suíte inteira e opus final. `CLAUDE.md:255-281`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`, `.claude/skills/cura-e-selos/SKILL.md:32-57`. |

### UI e prova

- Gaveta existente `app/templates/core/_drawer_generico.html:2-43,88-101`. `abrirDrawer` busca fragmento, processa HTMX e descarta resposta aposentada. Escape fecha a gaveta. As duas cascas incluem o componente em `app/templates/base.html:416` e `app/templates/base_app.html:154`.
- Reaproveitar hub, rotas e componentes em `app/core/views_config.py:37-40`, `app/templates/core/config/hub.html:13,26,46-48,65`, `app/core/urls.py:44,81-100`.
- Teclado pelo botão da coluna e gaveta com opções; arrastar é atalho para o mesmo POST. Padrão anterior de produto exige prova de mouse e teclado, resposta obsoleta recusada e atualização da gaveta. `app/docs/CORTES.md:2640-2643`.
- Smoke e selos existentes `app/core/tests/test_smoke_chromium.py:18,279,292,437`, `app/core/tests/test_selo_modal_nao_nasce_vazio.py:86-98`.
- Padrões da casa `Single Source of Truth`, `Single Writer Principle`, `Parallel Change / Expand-Contract` e `Clock Injection`. `app/docs/GLOSSARIO.md:11-12,19-20`, `app/docs/PLANO-PADROES.md:89-95`. Linha LEI-AKITA no commit obrigatória. `CLAUDE.md:62-70`.

### Cruzamentos

| Obra | Arquivos/fronteira |
|---|---|
| Fatia 1 ESCOPO | `colaboradores/mixins.py`, leitores de escala e IA. Recenso depois do pouso. `app/docs/CORTES.md:2402,2841,2880`. |
| GESTAO-DE-CAMPO-PAGINA-UNICA-F2 | Escritor estrutura, ações de ligação e gaveta/painel de supervisão. Integrar depois da última volta, sem restaurar quadro antigo. `app/docs/CORTES.md:2640-2643,2865,2880`. |
| CENTRAL-DE-ACAO-LISTA-F4 | Views, serviços e templates da Resolver. Preservar a guarda `ver_saude_sistema` até a virada e conferir após o pouso. `app/docs/CORTES.md:2843-2857,2880`. |
| CHAMADOS-NAO-LIDO-FORA-DA-TELA | `chamados/views.py`, `chamados/views_arquivar.py`, API, templates e contadores. Recenso após integração; preservar sigilo do titular. `app/docs/CORTES.md:2286,2291`, `app/docs/BACKLOG.md:3044-3045`. |

### Perguntas de lei

**Zero para Miolo e Tela.** Lei literal já determina os autores, os limites, a origem dos direitos, a retenção das portas de Campo e o portão futuro. As decisões de modelagem, concorrência e reversão são técnicas. A permissão efetiva da Resolver permanece entre os itens que Ronald precisa aprovar na tabela da virada, conforme a decisão já reservada em `app/docs/CORTES.md:2242,2878,2932`. Rito de perguntas `CLAUDE.md:202-207`, `app/docs/LEIS.md:140`, `.claude/skills/paradas-e-avais/SKILL.md:40-45`.

O corte inteiro encontra-se em `app/docs/CORTES.md:2866-2886`. As referências de x₃ a cortes anteriores estão deslocadas em relação à árvore atual. As permissões e pessoas das 27 contas reais, além do caso e exemplos de código presentes no corte, estão [nao verificado]. O desenho HTML fornecido contém exemplos, insuficientes para formar a tabela de produção. Nenhum arquivo foi alterado.

## 27/12 20:53 · sessao 004b33422de8 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: plantar na VM | onde: bin/acorda.py:607

```json
[
  {
    "n": 1,
    "arquivo": "bin/acorda.py",
    "antes": "    with (registro / 'lanca.lock').open('a') as trava:\n        fcntl.flock(trava, fcntl.LOCK_EX)\n        seq = registro / 'geracao'",
    "depois": "    with (registro / 'lanca.lock').open('a') as trava:\n        seq = registro / 'geracao'",
    "caso": "B01",
    "selo": "test_acorda.sh",
    "regra": "Exclusão global da reserva. bin/acorda.py:607-609; bin/tests/test_acorda.sh:1189-1203."
  },
  {
    "n": 2,
    "arquivo": "bin/acorda.py",
    "antes": "                reserva = dict(dados, passo='orq-' + uuid.uuid4().hex)\n                _duravel(trilha, reserva)\n                reservas[identidade] = reserva\n    for identidade, reserva in reservas.items():\n        if reserva.get('divergencia'):\n            _divergencia(raiz, trilha, reserva, reserva['divergencia'])\n            continue\n        em_plano = identidade in declaradas and reserva['obra'] not in impedidas\n        estado, fato = _estado_volta(raiz, reserva, eventos)\n        rc = (raiz/reserva['lanca']).with_name('r.rc')\n        if estado == 'divergencia':\n            _divergencia(raiz, trilha, reserva, fato)\n            continue\n        if estado == 'reservada':\n            resposta = registro / (reserva['passo'] + '.lancador.go')\n            if resposta.is_file() and resposta.read_text().startswith('INDEFINIDO'):\n                _divergencia(raiz, trilha, reserva, 'GO da volta sem confirmacao')\n                continue\n            if not em_plano:\n                continue\n            if os.path.lexists(rc):\n                _divergencia(raiz, trilha, reserva, 'recibo sem abertura da reserva')\n            elif em_plano and not pausada and not _ocupada(raiz, reserva, 'lancador') and not _ocupada(raiz, reserva, 'abertura'):\n                if resposta.is_file() and resposta.read_text().splitlines()[1:]:\n                    _divergencia(raiz, trilha, reserva, 'lancador terminou sem abertura registrada: ' + resposta.read_text().strip().replace('\\n', ' '))\n                    continue\n                env = dict(os.environ, ACORDA_GERACAO=reserva['geracao'], ACORDA_SHA=reserva['sha'])\n                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    if titular is not None:\n                        _despacha_volta(titular, raiz, reserva, filhos, trava_global)\n            continue",
    "depois": "                reserva = dict(dados, passo='orq-' + uuid.uuid4().hex)\n                reservas[identidade] = reserva\n    for identidade, reserva in reservas.items():\n        if reserva.get('divergencia'):\n            _divergencia(raiz, trilha, reserva, reserva['divergencia'])\n            continue\n        em_plano = identidade in declaradas and reserva['obra'] not in impedidas\n        estado, fato = _estado_volta(raiz, reserva, eventos)\n        rc = (raiz/reserva['lanca']).with_name('r.rc')\n        if estado == 'divergencia':\n            _divergencia(raiz, trilha, reserva, fato)\n            continue\n        if estado == 'reservada':\n            resposta = registro / (reserva['passo'] + '.lancador.go')\n            if resposta.is_file() and resposta.read_text().startswith('INDEFINIDO'):\n                _divergencia(raiz, trilha, reserva, 'GO da volta sem confirmacao')\n                continue\n            if not em_plano:\n                continue\n            if os.path.lexists(rc):\n                _divergencia(raiz, trilha, reserva, 'recibo sem abertura da reserva')\n            elif em_plano and not pausada and not _ocupada(raiz, reserva, 'lancador') and not _ocupada(raiz, reserva, 'abertura'):\n                if resposta.is_file() and resposta.read_text().splitlines()[1:]:\n                    _divergencia(raiz, trilha, reserva, 'lancador terminou sem abertura registrada: ' + resposta.read_text().strip().replace('\\n', ' '))\n                    continue\n                env = dict(os.environ, ACORDA_GERACAO=reserva['geracao'], ACORDA_SHA=reserva['sha'])\n                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    if titular is not None:\n                        _despacha_volta(titular, raiz, reserva, filhos, trava_global)\n                if identidade not in ac.trilha.voltas:\n                    _duravel(trilha, reserva)\n            continue",
    "caso": "B02",
    "selo": "test_acorda.sh",
    "regra": "Persistência anterior ao GO. bin/acorda.py:516-546; bin/tests/test_acorda.sh:1020-1040."
  },
  {
    "n": 3,
    "arquivo": "bin/acorda.py",
    "antes": "        if estado == 'aberta':\n            if reserva.get('tentativa') != fato['tentativa']:",
    "depois": "        if estado == 'aberta':\n            from datetime import datetime\n            try:\n                idade = time.time() - datetime.fromisoformat(fato['hora']).timestamp()\n            except (ValueError, OverflowError, OSError):\n                idade = 0\n            if idade > 180 and em_plano and not pausada:\n                _duravel(trilha, dict(declaradas[identidade], passo='orq-' + uuid.uuid4().hex))\n                continue\n            if reserva.get('tentativa') != fato['tentativa']:",
    "caso": "B03",
    "selo": "test_acorda.sh",
    "regra": "Recuperação do passo original mesmo após 180 s da abertura. bin/acorda.py:547-551; bin/tentativa.py:32-34; bin/tests/test_acorda.sh:1042-1050."
  },
  {
    "n": 4,
    "arquivo": "bin/acorda.py",
    "antes": "            elif em_plano and not pausada and not _ocupada(raiz, reserva, 'lancador') and not _ocupada(raiz, reserva, 'abertura'):",
    "depois": "            elif em_plano and not pausada and not _ocupada(raiz, reserva, 'abertura'):",
    "caso": "B02",
    "selo": "test_acorda.sh",
    "regra": "Exclusão do lançador atrasado. bin/acorda.py:538; bin/tests/test_acorda.sh:1033-1040."
  },
  {
    "n": 5,
    "arquivo": "bin/acorda.py",
    "antes": "            any(linhas[0].get(k) != v for k, v in dict(obra=reserva['obra'], passo=passo, tipo='volta',",
    "depois": "            any(linhas[0].get(k) != v for k, v in dict(obra=reserva['obra'], tipo='volta',",
    "caso": "B04",
    "selo": "test_acorda.sh",
    "regra": "Igualdade do passo declarado na abertura, subcaso autorizacao. bin/acorda.py:317; bin/tests/test_acorda.sh:1053-1065."
  },
  {
    "n": 6,
    "arquivo": "bin/acorda.py",
    "antes": "                arvore=reserva['sha'], evidencia=evidencia, teto=reserva['teto']).items()) or",
    "depois": "                evidencia=evidencia, teto=reserva['teto']).items()) or",
    "caso": "B04",
    "selo": "test_acorda.sh",
    "regra": "Igualdade do SHA da abertura, subcaso sha. bin/acorda.py:318; bin/tests/test_acorda.sh:1053-1065."
  },
  {
    "n": 7,
    "arquivo": "bin/acorda.py",
    "antes": "    evidencia = f'logs/{reserva[\"obra\"]}/{passo}/{id_}.out'\n    if (not re.fullmatch(re.escape(passo) + r'-[0-9]{14}-[0-9a-f]{8}', id_) or",
    "depois": "    evidencia = f'logs/{reserva[\"obra\"]}/{passo}/{id_}.out'\n    if (len(linhas) == 1 and linhas[0]['evento'] == 'fechou'\n            and re.fullmatch(re.escape(passo) + r'-[0-9]{14}-[0-9a-f]{8}', id_)\n            and reserva.get('tentativa', id_) == id_):\n        fim = linhas[0]\n        codigo = 0 if T.verde([fim], True) else T.codigo_saida([fim], True)\n        return 'fechada', dict(tentativa=id_, evidencia=evidencia, codigo=codigo, fechamento=fim)\n    if (not re.fullmatch(re.escape(passo) + r'-[0-9]{14}-[0-9a-f]{8}', id_) or", [nao verificado]
    "caso": "B04",
    "selo": "test_acorda.sh",
    "regra": "Obrigatoriedade de abertura anterior ao fechamento, subcaso orfa. bin/acorda.py:314-326; bin/tests/test_acorda.sh:1053-1065."
  },
  {
    "n": 8,
    "arquivo": "bin/acorda.py",
    "antes": "            if viva:\n                continue\n            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}: {_pista(raiz, reserva)}')",
    "depois": "            if viva:\n                if em_plano and not pausada:\n                    _duravel(trilha, dict(declaradas[identidade], passo='orq-' + uuid.uuid4().hex))\n                continue\n            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}: {_pista(raiz, reserva)}')",
    "caso": "B05",
    "selo": "test_acorda.sh",
    "regra": "Unidade viva deve aguardar com o mesmo passo. O mutante permite nova abertura. bin/acorda.py:557-559; bin/tests/test_acorda.sh:1068-1071."
  },
  {
    "n": 9,
    "arquivo": "bin/acorda.py",
    "antes": "            reserva.get('tentativa', id_) != id_ or len(linhas) > 2 or linhas[0]['evento'] != 'abriu' or",
    "depois": "            reserva.get('tentativa', id_) != id_ or\n            (len(linhas) > 2 and not (len(linhas) == 3 and linhas[1]['evento'] == linhas[2]['evento'] == 'fechou')) or\n            linhas[0]['evento'] != 'abriu' or",
    "caso": "B06",
    "selo": "test_acorda.sh",
    "regra": "Fechamento único. O mutante admite dois fechamentos e usa o primeiro. bin/acorda.py:316-326; bin/tests/test_acorda.sh:1074-1082."
  },
  {
    "n": 10,
    "arquivo": "bin/acorda.py",
    "antes": "            except (ValueError, TypeError, KeyError, AttributeError):\n                return {}, f'registro: linha {numero} ilegivel'",
    "depois": "            except (ValueError, TypeError, KeyError, AttributeError):\n                continue",
    "caso": "B18",
    "selo": "test_acorda.sh",
    "regra": "Integridade global do registro. O mutante ignora a linha ilegível. bin/acorda.py:296-299; bin/tests/test_acorda.sh:1169-1186."
  },
  {
    "n": 11,
    "arquivo": "bin/acorda.py",
    "antes": "    fim = linhas[1]\n    codigo = 0 if T.verde([fim], True) else T.codigo_saida([fim], True)\n    return 'fechada', dict(tentativa=id_, evidencia=evidencia, codigo=codigo, fechamento=fim)", [nao verificado]
    "depois": "    fim = linhas[1]\n    go = raiz / 'logs/acorda' / (passo + '.lancador.go')\n    lancador_confirmado = go.is_file() and re.match(r'^PID [0-9]+\\n', go.read_text())\n    codigo = 0 if lancador_confirmado or T.verde([fim], True) else T.codigo_saida([fim], True)\n    return 'fechada', dict(tentativa=id_, evidencia=evidencia, codigo=codigo, fechamento=fim)",
    "caso": "B07",
    "selo": "test_acorda.sh",
    "regra": "Preservação do código original. O mutante toma a resposta PID do lançador como verde, exercitada pela montagem B07-pai. bin/acorda.py:324-327,425-429; bin/tests/test_acorda.sh:1085-1088,1317-1335."
  },
  {
    "n": 12,
    "arquivo": "bin/acorda.py",
    "antes": "            if resposta.startswith('PID '):\n                fim = sai.readline().decode()  # RC da porta, a verdade vem do registro\n                _publica_rc(recibo, resposta + '\\n' + fim)",
    "depois": "            if resposta.startswith('PID '):\n                pai = os.getppid()\n                if pai != 1:\n                    try:\n                        pfd = os.pidfd_open(pai)\n                    except ProcessLookupError:\n                        pfd = None\n                    if pfd is not None:\n                        try:\n                            prontas = select.select([sai, pfd], [], [], reserva['teto'] + 65)[0]\n                            if sai in prontas and pfd not in prontas:\n                                fim = os.read(sai.fileno(), 4096).decode()\n                                _publica_rc(recibo, resposta + '\\n' + fim)\n                        finally:\n                            os.close(pfd)",
    "caso": "B03_lease",
    "selo": "test_acorda.sh",
    "regra": "Continuidade da lease após morte do despachante. O mutante encerra o relé ao detectar a morte do pai, com espera limitada. bin/acorda.py:427-429; bin/codex_admissao.py:148-165,295-306; bin/tests/test_acorda.sh:1299-1310,1347."
  },
  {
    "n": 13,
    "arquivo": "bin/acorda.py",
    "antes": "            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}: {_pista(raiz, reserva)}')",
    "depois": "            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}')",
    "caso": "B08",
    "selo": "test_acorda.sh",
    "regra": "Consulta do ID remoto aceito antes de resolver sem fim. bin/acorda.py:370-389,559; bin/tests/test_acorda.sh:1091-1104."
  },
  {
    "n": 14,
    "arquivo": "bin/acorda.py",
    "antes": "                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    if titular is not None:\n                        _despacha_volta(titular, raiz, reserva, filhos, trava_global)",
    "depois": "                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    _despacha_volta(titular, raiz, reserva, filhos, trava_global)",
    "caso": "B09",
    "selo": "test_acorda.sh",
    "regra": "Despacho condicionado à admissão. bin/acorda.py:543-545; bin/tests/test_acorda.sh:1107-1109."
  },
  {
    "n": 15,
    "arquivo": "bin/acorda.py",
    "antes": "    fim = linhas[1]\n    codigo = 0 if T.verde([fim], True) else T.codigo_saida([fim], True)\n    return 'fechada', dict(tentativa=id_, evidencia=evidencia, codigo=codigo, fechamento=fim)", [nao verificado]
    "depois": "    fim = linhas[1]\n    codigo = 0 if T.verde([fim], True) else T.codigo_saida([fim], True)\n    if codigo == 75:\n        codigo = 1\n    return 'fechada', dict(tentativa=id_, evidencia=evidencia, codigo=codigo, fechamento=fim)", [nao verificado]
    "caso": "B10",
    "selo": "test_acorda.sh",
    "regra": "Preservação de 75. O mutante converte falta de vez em vermelho de prova. bin/acorda.py:325-327; bin/tests/test_acorda.sh:1112-1116."
  },
  {
    "n": 16,
    "arquivo": "bin/acorda.py",
    "antes": "        if 'sucessor' not in reserva:\n            if os.path.lexists((raiz/reserva['depois'][1]).with_name('r.rc')):",
    "depois": "        if reserva.get('sucessor') != 'GO':\n            if os.path.lexists((raiz/reserva['depois'][1]).with_name('r.rc')):",
    "caso": "B11",
    "selo": "test_acorda.sh",
    "regra": "Consumo único após a confirmação LANCADO. bin/acorda.py:582-601; bin/tests/test_acorda.sh:1119-1153."
  },
  {
    "n": 17,
    "arquivo": "bin/acorda.py",
    "antes": "    return bool(depois and _mecanico(raiz, depois[0], reserva['sha']) and _arquivo(raiz / depois[1]))",
    "depois": "    return bool(depois and _arquivo(raiz / depois[1]))",
    "caso": "B12",
    "selo": "test_acorda.sh",
    "regra": "Consulta do juiz mecânico do sucessor, subcaso bloqueada. bin/acorda.py:480; bin/tests/test_acorda.sh:1156-1161."
  },
  {
    "n": 18,
    "arquivo": "bin/rc_sem_colher.py",
    "antes": "        if reserva is not None and Path(caminho).name == 'r.rc':\n            return self._volta_consumiu(reserva, rc_txt)",
    "depois": "        if reserva is not None and Path(caminho).name == 'r.rc':\n            return self._volta_consumiu(reserva, rc_txt) or not _zero(rc_txt)",
    "caso": "B14_espera",
    "selo": "test_rc_sem_colher.sh",
    "regra": "Vermelho registrado deve acordar a sessão. bin/rc_sem_colher.py:269,500-501; bin/tests/test_acorda.sh:1360-1399; bin/tests/test_rc_sem_colher.sh:86-89."
  },
  {
    "n": 19,
    "arquivo": "bin/acorda.py",
    "antes": "                   '--teto', str(reserva['teto']), '--pasta', str(raiz), '--env', 'ACORDA_GERACAO',\n                   '--env', 'ACORDA_SHA', '--', reserva['copia'], reserva['base'],",
    "depois": "                   '--teto', str(reserva['teto']), '--pasta', str(raiz),\n                   '--env', 'ACORDA_SHA', '--', reserva['copia'], reserva['base'],",
    "caso": "B16",
    "selo": "test_acorda.sh",
    "regra": "Repasse de geração para detectar pausa e pulso. bin/acorda.py:452-453; bin/suite.sh:420-425; bin/tests/test_acorda.sh:1351-1353."
  },
  {
    "n": 20,
    "arquivo": "bin/acorda.py",
    "antes": "                   '--env', 'ACORDA_SHA', '--', reserva['copia'], reserva['base'],",
    "depois": "                   '--', reserva['copia'], reserva['base'],",
    "caso": "B17",
    "selo": "test_acorda.sh",
    "regra": "Repasse de SHA autorizado. bin/acorda.py:453; bin/suite.sh:420-421; bin/tests/test_acorda.sh:1356-1358."
  }
]
```

**Conferência e pendências**

- 20/20 trechos escritos. Cada ANTES ocorre exatamente uma vez e cada DEPOIS compilou isoladamente em memória, nos sítios citados.
- O defeito 13 retira a consulta obrigatória. A repetição efetiva do pedido remoto permanece [nao verificado]. `bin/tests/test_acorda.sh:1091-1104`.
- A identidade literal com os mutantes históricos de x_5 permanece [nao verificado].
- A queda pelo motivo certo dos 20 casos permanece [nao verificado]. A execução dos selos exige criação de arquivos nas montagens.
- Nenhum arquivo criado, editado ou apagado durante esta leitura.

## 27/12 20:52 · sessao 01f092454f33 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: cura na segunda volta, defeitos plantados em paralelo, nova verificacao | onde: bin/acorda.py:547

## Bloqueios

### 1. Uma volta verde pode virar divergência durante a recuperação [nao verificado]

Ordem possível pelas portas de produção:

1. A ACORDA fotografa o registro com uma abertura ainda sem fechamento. `bin/acorda.py:487,524`
2. A unidade termina verde, o gancho grava o fechamento e o lançador termina. `bin/tentativa.py:83-88,154-168`
3. A ACORDA encontra as travas livres e a unidade encerrada, usando a fotografia anterior. `bin/acorda.py:547-558`
4. Publica divergência por ausência de fechamento e a conserva nas passagens seguintes. `bin/acorda.py:559,520-522`

O sucessor fica impedido e a sessão recebe uma divergência apesar do fechamento válido. A mesma corrida existe quando a fotografia antecede a abertura e o lançador termina antes da conferência das travas. `bin/acorda.py:529-541`

### 2. GO confirmado do sucessor pode virar GO incerto

A primeira leitura em `bin/acorda.py:583` pode ocorrer antes da publicação do PID. Entre essa leitura e a conferência da trava, o relé pode publicar PID e RC e terminar. A segunda condição encontra a trava livre e declara divergência, embora o sucessor tenha sido efetivamente aberto. `bin/acorda.py:425-430,582-589`

O verde deixa de ser reconhecido pelo juiz da espera. `bin/rc_sem_colher.py:450-459`

### 3. Registro ilegível cala as demais obras

Uma escrita incompleta tem produtor real no registro. `bin/tentativa.py:32-41`

Depois de colhida a divergência do registro, o juiz devolve zero antecipadamente. Todas as demais listas ficam sem avaliação, inclusive recibos vermelhos de outras obras, avais, obras paradas e defeitos das raias. A ACORDA também deixa de despachar os planos legados. `bin/rc_sem_colher.py:997-1026; bin/acorda.py:621-622`

B18 demonstra a persistência desse silêncio global após a marca V6. `bin/tests/test_acorda.sh:1180-1187`

É regressão desta fatia.

### 4. Uma volta verde sem sucessor imediato não consegue armar o próximo passo pela colheita [nao verificado]

O plano admite volta sem sucessor. O fechamento verde gera o recibo convencional e fica para a sessão. `bin/acorda.py:253-267,574-590`

Quando a sessão apresenta um novo plano armado sobre esse `r.rc`, a porta de colheita constrói a fotografia do candidato e exige seu reconhecimento pelo juiz. `bin/colher_rc.py:106-113`

`vai_consumir` encontra a reserva histórica, entra no tratamento especial e devolve falso porque a identidade do plano anterior está ausente do candidato. A pendência legítima do novo plano sequer chega a ser consultada. A publicação é recusada. `bin/rc_sem_colher.py:460-485,656; bin/colher_rc.py:112-113`

A porta real de colheita fica impedida de dar continuidade à obra.

### 5. Pausa depois do GO pode terminar sem recusa 71

O titular publica PID após criar o executor. O relé libera `lanca.lock` após receber a indicação de resposta. A pausa pode então adquirir a trava antes que o executor chamado faça sua conferência. `bin/codex_admissao.py:295-301; bin/acorda.py:419-425; bin/pausar.sh:33-41,74-91`

Nesse intervalo, `_abre_volta` encontra a pausa ou geração alterada e retorna normalmente, sem abrir tentativa, sem registrar 71. A passagem seguinte ignora a reserva fora da geração corrente. `bin/acorda.py:433-449,534-535`

B16 começa a pausa depois do início da unidade simulada e deixa essa janela descoberta. `bin/tests/test_acorda.sh:1300-1318`

### 6. Recusa efetiva do lançador pode deixar uma reserva indefinidamente calada

O titular possui um retorno real `ERRO executor nao subiu`, produzido quando a abertura do executor falha. `bin/codex_admissao.py:286-300`

O relé publica essa resposta em uma única linha. A recuperação trata como divergência `INDEFINIDO` ou resposta com linhas adicionais. Uma recusa persistente de uma linha fica sujeita a repetição, sem diagnóstico próprio para a sessão. `bin/acorda.py:425-430,529-545`

Enquanto isso, o juiz continua considerando o gatilho a consumir, sem vencimento da reserva. O aviso de obra ociosa alcança somente cabeças de raia. `bin/rc_sem_colher.py:473-485,898-925`

Existe, portanto, caminho de produção para uma reserva que permanece sem abertura e sem aviso específico.

### 7. A lease pode acabar antes da unidade registrada

A continuidade da lease depende de `tentativa.py` permanecer como executor do titular. Se o cliente `systemd-run --wait` terminar enquanto a unidade continua ativa, `tentativa.py` relê o registro, devolve 90 na ausência de fechamento e termina. O relé encerra o protocolo e o titular libera a lease. `bin/tentativa.py:154-168; bin/acorda.py:427-430; bin/codex_admissao.py:148-165,301-306`

A recuperação, ao encontrar a unidade ativa, apenas espera. Não há continuidade comprovada da lease nesse estado. `bin/acorda.py:547-558`

O comportamento efetivo da unidade real após a morte desse cliente está [nao verificado]. A possibilidade de perder a vaga durante uma volta ainda viva deixa dúvida material sobre a entrega obrigatória. `CLAUDE.md:166-171`

## Conferência dos nove pontos

| Ponto | Veredito |
|---|---|
| Caso de origem | O caminho nominal publica o código do registro e despacha o sucessor somente no zero. O vermelho chega à espera com tentativa e evidência. Os bloqueios 1 e 2 quebram a garantia do verde. `bin/acorda.py:564-601; bin/rc_sem_colher.py:1027-1035` |
| Uma vez só | A reserva durável, a exclusão global, a exclusão da abertura e o GO persistido protegem contra repetição na mesma autorização. Nenhuma abertura dupla demonstrada. Recuperação falha nos bloqueios 1, 2 e 6. `bin/acorda.py:441-477,507-559,582-620` |
| Verde falso | Abertura órfã, SHA divergente, identidade incompatível, duplicidade e código diferente de zero são recusados. A consulta à pista não promove tentativa a verde. `bin/acorda.py:302-327,369-392,570-594` |
| Demais passos | Os planos legados continuam passando por `_passo` e pela admissão existente, porém sofrem as regressões dos bloqueios 3 e 4. `bin/acorda.py:125-143,621-635` |
| Pausa e SHA | As duas variáveis são nomeadas na chamada do registro e repassadas por `--setenv`. A suite confere SHA, pausa e geração, recusando 71. Resta a janela do bloqueio 5. `bin/acorda.py:450-456; bin/tentativa.py:160; bin/suite.sh:417-430` |
| Proibidos | O diff fornecido toca os três arquivos de código e os quatro selos autorizados. Não aparece novo cron, timer permanente, alteração do wrapper, Stop, registro ou suite. A admissão e as decisões existentes são reutilizadas. `bin/acorda.py:120-123,184-223,450-477` |
| Prova real | Ver seção abaixo. |
| Selos | Ver conferência abaixo. |
| Classes anteriores | O código da porta prevalece pelo fechamento do supervisor. Permanecem um escritor da trilha e o juiz da espera existente. As corridas de confirmação e o silêncio global reprovam esta entrega. `bin/tentativa.py:73-96,116-126; bin/acorda.py:146-151,329-331; bin/rc_sem_colher.py:997-1017` |

O acesso efetivamente realizado pela sessão construtora à árvore viva está [nao verificado].

## B01 a B18

Os seis selos completos retornaram zero na VM para o hash informado, conforme `x_6_selos_na_vm.txt:1-7`. O RED individual e os defeitos plantados continuam sujeitos à conferência.

| Caso | O que o selo efetivamente exercita |
|---|---|
| B01 | Exclusão da reserva e dois despachantes reais na fixture. `bin/tests/test_acorda.sh:1189-1205` |
| B02 | Queda antes do GO e lançador atrasado sob trava. `bin/tests/test_acorda.sh:1020-1040` |
| B03 | Recuperação após abertura e continuidade da lease com dublê. `bin/tests/test_acorda.sh:1042-1051,1299-1313` |
| B04 | Recibo antigo, SHA incompatível, abertura ausente e passo incompatível. `bin/tests/test_acorda.sh:1053-1066` |
| B05 | Unidade viva e ausente por resposta simulada. Consulta real ao systemd [nao verificado]. `bin/tests/test_acorda.sh:1068-1072` |
| B06 | Aberturas e fechamentos duplicados. `bin/tests/test_acorda.sh:1074-1083` |
| B07 | Código 1 preservado apesar de descendente verde. `bin/tests/test_acorda.sh:1085-1089,1242-1244` |
| B08 | Consulta ao ID aceito com SSH simulado retornando 255. `bin/tests/test_acorda.sh:1091-1105` |
| B09 | Admissão recusada e liberada por dublê. A ocupação efetiva da vaga nesse caso está [nao verificado]. `bin/tests/test_acorda.sh:1107-1109` |
| B10 | Preservação dos códigos 75, 1, 3 e 71. `bin/tests/test_acorda.sh:1112-1117` |
| B11 | Interrupções da publicação e do GO. Falta a corrida entre as leituras do GO confirmada no bloqueio 2. `bin/tests/test_acorda.sh:1119-1153` |
| B12 | Obra encerrada e sucessor interditado por dublê do juiz mecânico. `bin/tests/test_acorda.sh:1156-1162` |
| B13 | Verde nominal e espera até o teto. As corridas dos bloqueios 1 e 2 ficam descobertas. `bin/tests/test_acorda.sh:996-1007,1360-1398` |
| B14 | Vermelho com código, tentativa e evidência na espera. `bin/tests/test_acorda.sh:1010-1018,1360-1399` |
| B15 | Pausa anterior à reserva. `bin/tests/test_acorda.sh:1164-1167` |
| B16 | Pausa e pulso de geração depois do início da unidade. `bin/tests/test_acorda.sh:1315-1318,1351-1354` |
| B17 | SHA incompatível e controle autorizado, usando a função extraída da suite. `bin/tests/test_acorda.sh:1246-1253,1356-1358` |
| B18 | Registro truncado e diagnóstico único. Confirma também o comportamento que origina o bloqueio 3. `bin/tests/test_acorda.sh:1169-1187` |

### Fila 1

B13/B14 da espera usam teto de dois segundos e corte de 1,8 segundo. Máquina suficientemente lenta pode produzir RED por duração, independentemente do resultado funcional. Os ensaios de unidade também possuem prazos finitos de oito segundos e aproximadamente quatro segundos para recuperação. `bin/tests/test_acorda.sh:1267-1273,1321-1323,1379-1394`

## Prova real e tamanho

O systemd real pode revelar diferenças no término do cliente, na sobrevivência da unidade, na execução do `ExecStopPost` e no repasse do ambiente. `bin/tentativa.py:154-168`

A ausência isolada dessa execução real fica para a conferência prevista no aval. O bloqueio 7 decorre da janela concreta de perda da lease, além da limitação do dublê. `x_2_aval.txt:5,12`

O volume de código excede a estimativa inicial do dossiê, mas o aval fixa expressamente o teto em voltas de construção. A quantidade efetiva de voltas realizadas e a contagem independente do diff estão [nao verificado]. `x_2_aval.txt:5; bin/acorda.py:250-603; bin/rc_sem_colher.py:338-504`

## Próximo

- Segunda volta de construção para os sete bloqueios, conforme o teto do aval. `x_2_aval.txt:5,10`
- Defeitos plantados, junção, suite inteira, bateria de host, leitura final com APROVA-DIFF, semana de uma porta e pouso seguem como portões posteriores. `x_2_aval.txt:9-10` [nao verificado]

Resultado desses portões e comportamento observado em produção [nao verificado].

## 27/12 20:51 · sessao 9f664b9cecb0 · - · - · origem=Ronald (tmux)

**Resumo da lei e dos contratos**

- O corte vigente autoriza a chave imediatamente, sem migration, e mantém o teto de uma volta. A autorização, a mão única, a precedência e a entrega constam de `app/docs/CORTES.md:2871,2879-2882`.
- `tem_acao(user)` sem argumentos já distingue o superusuário autenticado e ativo. Para conta comum, o conjunto de ações fica vazio e a resposta é falsa. `acao_required()` reutiliza essa avaliação e a recusa existente. É possível preservar integralmente as 33 respostas sem criar outro juiz. `app/colaboradores/mixins.py:315-341`.
- O mapa reconhece `tem_acao` como autoridade de permissão de tela. A declaração formal da autoridade existente obedece ao rito JUIZ ANTES DO SÍTIO, com a intervenção da sessão prevista na PARADA 5. `app/docs/JUIZES.md:56`, `.claude/skills/paradas-e-avais/SKILL.md:40-44,62-63`, `bin/tests/test_juiz_novo_tem_corte.sh:24-44`.
- Usar o escritor existente para credenciais e a mesma pergunta de autorização nas portas e no contexto das telas. O selo de credenciais já detecta escritas fora do chokepoint e funções públicas sem trilha. Estendê-lo às novas exigências. `app/core/tests/test_bug116_credencial_deixa_trilha.py:157-215`.
- No Django Admin, aproveitar o molde de recusa de add/change/delete e readonly derivado do modelo, com a condição do superusuário aplicada especificamente a usuários e grupos. O selo existente demonstra como detectar uma classe registrada sem proteção. `app/core/admin.py:43-75`, `app/core/tests/test_admin_so_leitura.py:83-156`.
- A documentação da entrega deve conter fonte, unidade, universo, exclusões, escala, escritores, leitores, RED, padrão e conflitos de arquivos. `.claude/skills/fila-e-dossie/SKILL.md:32-35`. Padrão existente `fonte unica`, `app/docs/GLOSSARIO.md:11`.
- Preservar o trabalho da fatia 1, da Gestão de campo F2 e da Central F4, respectivamente `app/docs/CORTES.md:2841,2632-2645,2843-2852`. O uso atual de `tem_acao` sem argumentos permite evitar modificações em `mixins.py` e `app/escala/`. A Gestão de campo mantém `gerir_usuarios` em `app/core/views_painel_campo.py:86,153,168`, e a ligação de conta preserva a recusa relativa aos postos em `app/colaboradores/services/estrutura.py:435-450`.

**Prova após o pouso** [nao verificado]

Executar em leitura, sobre as mesmas contas ativas da equipe aglutinadas pelo seletor `app/core/views_usuarios.py:98`, com identificação interna estável e pseudônimos na publicação. Chamar individualmente `tem_acao(user, acao)` para as 33 ações. Havendo as 27 contas informadas pelo aval, serão 891 respostas em cada fotografia. Conferir igualdade do universo, do catálogo e dos booleanos, além de publicar o total de divergências, esperado zero. `app/colaboradores/mixins.py:315-325`, migrations `0034:8-16`, `0035:6-12`, `0036:9`, `0037:6-10`, `0038:6-14`, `0055:21` e `0058:9`. Dado efetivo e resultado depois do pouso [nao verificado].

**Perguntas de lei: 0.** O corte específico posterior já estabelece as permissões de escrita, a preservação das leituras, a ausência de novo juiz e os limites temporais. `app/docs/CORTES.md:2871,2880-2882`. A antiga RBAC-ESCRITA-POR-PAPEL foi encerrada sem alteração. `app/docs/BACKLOG.md:2005`.

## 27/12 20:51 · sessao ec70d050e2dd · - · - · origem=Ronald (tmux)

Censo de Core entregue ao agente principal, com portas, UI, comandos, testes afetados e selos. [nao verificado]

Achados adicionais relevantes:

- O decorador `superuser_required` já existe em `app/tenants/views.py:21`.
- `setup_grupos` concede `admin_ti` a todos os usuários staff sem verificar um autor (`app/core/management/commands/setup_grupos.py:8-17`).
- `suporte_hasner --instalar` cria setor e vincula usuário sem verificar superusuário (`app/pautas/management/commands/suporte_hasner.py:69-94`).
- `health_crawl` cria sessões autenticadas diretamente e seleciona contas por grupos (`app/core/management/commands/health_crawl.py:77-103`). É chamado pelo cron (`app/config/crons.py:461`).
- O contrato das portas exclui explicitamente API e Django Admin (`app/core/tests/test_contract_portas.py:32-43`). O contrato de credenciais cobre apenas parte das escritas que a chave deve alcançar (`app/core/tests/test_bug116_credencial_deixa_trilha.py:156-213`).
- A ligação de uma pessoa a uma conta é gravada pelo escritor estrutural, que aceita contas superusuárias elegíveis e preserva a troca atômica e a recusa quando ainda há postos (`app/colaboradores/services/estrutura.py:325-332,396-451`).

Nenhum arquivo alterado. [nao verificado] quanto ao estado de produção.

## 27/12 20:50 · sessao d1b38a0d52cc · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code conferir suite e mutantes e sessao resolver teto | onde: app/colaboradores/services/estrutura.py:14

**Decisões**

- D-1. Import localizado em `get_postos_visiveis`. `estrutura.py` restaurado byte a byte conforme o commit indicado, com identidade de blob conferida. [mixins.py:207](app/colaboradores/mixins.py:207), [estrutura.py:14](app/colaboradores/services/estrutura.py:14).
- D-2. Seleção da seção pelo atributo correspondente, preservando a conferência e a mensagem de erro. `app/templates/core/partials/_supervisores_script.html:727`.
- D-3. Teste das quatro portas com 403 nos dois sentidos, conferindo células, cartas, fotos e trilha. Preservado o teste de visibilidade com ANA, perfil `colaborador` e permissões individuais, cujo alcance é somente ela própria. `app/ponto/tests/test_o10d_troca_na_tela.py:499`, `:524`, `app/colaboradores/mixins.py:263`, `:322`.

**R-1 — Mutante da escala**

Em `app/colaboradores/mixins.py:332`, antes:

```python
    permitidas = alvo & user.get_all_permissions()
    if 'colaboradores.rbac_editar_escalas' in permitidas and recortado_por_posto(user):
        permitidas.remove('colaboradores.rbac_editar_escalas')
    return bool(permitidas)
```

Depois:

```python
    permitidas = alvo & user.get_all_permissions()
    return bool(permitidas)
```

RED esperado em `test_P04_supervisor_de_posto_nao_troca_nem_desfaz`, na comparação com 403. `app/ponto/tests/test_o10d_troca_na_tela.py:510`. [não verificado por execução]

**R-2 — Mutante da gaveta**

Em `app/templates/core/partials/_supervisores_script.html:727`, antes:

```javascript
const nova = new DOMParser().parseFromString(html, 'text/html').querySelector(manterFormulario ? '[data-painel-campo-historico]' : '[data-painel-campo-dia]');
if (!nova?.matches(manterFormulario ? '[data-painel-campo-historico]' : '[data-painel-campo-dia]'))
  throw new Error('a atividade voltou diferente');
```

Depois:

```javascript
const nova = new DOMParser().parseFromString(html, 'text/html').querySelector('section');
if (!nova)
  throw new Error('a atividade voltou diferente');
```

Nenhum teste de navegador identificado que mate esse mutante. Os casos de falha examinados simulam HTTP 500. `app/core/tests/test_smoke_supervisao_campo.py:1273`, `:1520`, `:1524`. [não verificado por execução]

**Linhas que entram**

| Arquivo | Produção | Teste | [nao verificado]
|---|---:|---:|
| `colaboradores/mixins.py:207` | 1 | 0 |
| `colaboradores/services/estrutura.py:14` | 6 | 0 |
| `templates/core/partials/_supervisores_script.html:727` | 1 | 0 |
| `ponto/tests/test_o10d_troca_na_tela.py:499` | 0 | 24 |
| **Total** | **8** | **24** |

**Achado de teto.** A restauração literal exigida por D-1 contabiliza seis entradas no diff. Com os demais ajustes, são oito entradas de produção frente ao teto de três. Preservei a restauração expressa. `app/colaboradores/services/estrutura.py:14`.

**Conferência.** AST dos três arquivos Python e `git diff --check` passaram. Carga Django, suíte, navegador e execução dos mutantes [não verificado], conforme o rito solicitado. [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=Single Source of Truth. `app/colaboradores/mixins.py:322`, `app/ponto/services/troca_de_plantao.py:32`.

## 27/12 20:50 · sessao 4791d7b3c55a · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | acoes 64 | sem citacao 10 | proximo: Ronald decidir o destino das 10 linhas sem citacao e construir sobre a F4 | onde: app/docs/CORTES.md:2931
**Critério da comparação**
- Contagem por ação distinta oferecida em cada tela, incluindo links para fluxos de gravação, alterações de estado e efeitos de gravação ao abrir uma gaveta. A gaveta `modal_fio.html` pertence à Central, que a abre em `app/templates/chamados/painel_gestao.html:563`.
- A conta inclui os links para outras telas de trabalho uma vez por entrada. Os atos internos dessas outras telas estão identificados nas respectivas linhas.
- Nas tabelas, os caminhos começam em `app/`. As referências x_1, x_2 e x_3 correspondem aos anexos fornecidos e aos cortes registrados em `app/docs/CORTES.md:2927`, `:2059` e `:2079`, respectivamente.
- **Gestor** significa staff ou integrante dos grupos gestores, conforme `chamados/views.py:31,42`. **Área** significa a autorização contextual do departamento responsável, incluindo gestor geral e a compatibilidade legada prevista em `chamados/utils.py:37-80`.
- A Resolver exige também `ver_saude_sistema`, conforme `chamados/views_resolver.py:40`.
**1. TABELA 1 — Ações que gravam, enviam ou levam a um ato**
| Ação | Tela e arquivo:linha | Rota, view e escritor | Permissão da porta | Resolver hoje | Destino |
|---|---|---|---|---|---|
| C01. Validar em lote as N coerentes / Validar estas | Central, `templates/chamados/painel_gestao.html:17`, `partials/_lote_preview.html:21,27` | `chamados/urls.py:45-47`, `views_cobrar.py:410` → `services/validacao.py:1206` | Login, gerir_chamados e supervisão, `views_cobrar.py:370` | FALTA | x_1(2), x_2(2) |
| C02. Cobrar TODOS | Central, `templates/chamados/painel_gestao.html:60-85,102` | `chamados/urls.py:41`, `views_cobrar.py:69` → push e nota `:137-149` | Login, gerir_chamados e área de cada chamado, `:72,100` | FALTA | x_1(3,6) |
| C03. Validar respostas pendentes deste chamado | Central, `templates/chamados/partials/_lista_chamados.html:82-83,152` | `chamados/urls.py:43`, `views_cobrar.py:159` → `acao_validar_pergunta`, `:239` | Login, gerir_chamados e área, `:164-175` | Parcial. Confirma uma pergunta, `services/resolver_caso.py:114-119` | **SEM CITACAO** para validar todas as respostas do chamado num clique |
| C04. Enviar push de cobrança | Central, `templates/chamados/partials/_lista_chamados.html:85`, `_js_cobranca.html:51` | `chamados/urls.py:35`, `views_cobrar.py:24` → push e nota `:50-65` | Login, gerir_chamados e área, `:25-33` | `services/resolver_caso.py:361-366` | x_1(3,6) |
| C05. Resgatar | Central, `templates/chamados/partials/_lista_chamados.html:86,127` | `chamados/urls.py:37`, `views_arquivar.py:57-102` → reabrir, levantar arquivo e nota | Login, gerir_chamados e área, `:59-66` | FALTA | FICA NA CENTRAL, x_1 EMENDA |
| C06. Nova solicitação | Central, `templates/chamados/painel_gestao.html:17` | `chamados/urls.py:12`, `views.py:151-223` → abertura local ou para colaborador, `:76-145,198` | Login, gerir_chamados para terceiro, `views.py:88` | FALTA | FICA NA CENTRAL, x_1 QUEM, x_2(5) |
| C07. Comunicados | Central, `templates/chamados/painel_gestao.html:104-105` | `comunicados/urls.py:8-13`, `views.py:105,139-207` → criar, encerrar, grupos e sininho | `_staff`, `comunicados/views.py:88` | FALTA | FICA NA CENTRAL, x_1 QUEM, x_2(5) |
| C08. HE / Gestão de HE | Central, `templates/chamados/painel_gestao.html:116-125`, `partials/_he_da_central.html:19` | `ponto/urls.py:18,20,22,25-26` → `ponto/portas/he.py:178,254`, autorização de período em `ponto/views.py:736` | Ver folha para consultar e autorizar_he para decidir, `chamados/views.py:846-858`, `ponto/views.py:508,556` | `chamados/views_resolver.py:428`, `services/resolver_he.py:91` | x_2(1,4), x_3(3). Autorizar período continua na Gestão de HE |
| C09. Abrir fio, marcando mensagens lidas | Central, `templates/chamados/partials/_lista_chamados.html:43`, `_lista_resumo.html:54,61`, `painel_gestao.html:563` | `chamados/urls.py:49`, `views.py:971-982` → `nota.marcar_lidas`, `services/nota.py:126` | Gestor, `views.py:975` | Conversa existe em `services/resolver_caso.py:345-355`. FALTA o carimbo de leitura pelo DP | **SEM CITACAO** para esse carimbo específico |
| C10. Escolher praça no Painel Situacional | Central, `templates/colaboradores/partials/botao_painel_situacional.html:3,30` | `colaboradores/urls.py:81`, `views.py:2865,2879-2883` → `PreferenciaUI.set_pref`, `models.py:212-217` | `ver_painel_situacional`, `views.py:2871` | FALTA a persistência dessa preferência | **SEM CITACAO** |
| C11. Painel Situacional, entrada para diagnóstico e regularização | Central, `templates/chamados/painel_gestao.html:17`, `templates/colaboradores/partials/_drawer_diagnostico.html:20-25` | `colaboradores/urls.py:81,86-87`, `views.py:2865,3242,3255` → `criar_regularizacao_externa`, `chamados/services/regularizacao_ext.py:234` | Ver painel, abrir calendário, pessoa visível e regularizar_batida nas respectivas portas | Espelho compartilhado em `chamados/views_resolver.py:353`. FALTA esse fluxo situacional | **SEM CITACAO**. x_1(5) nomeia outra entrada, `regularizacao_painel` |
| M01. Aplicar escala | Gaveta Central, `templates/chamados/partials/modal_fio.html:50-56` | `chamados/urls.py:49`, `views.py:1049` → `services/fio.py:881` → `proposta_no_fio.py:124` | Gestor e editar_escalas | `services/resolver_caso.py:292` | x_2(3), x_3(6) |
| M02. Recusar proposta de escala | Gaveta Central, `modal_fio.html:57-66` | Mesma rota → `services/proposta_no_fio.py:158` | Gestor e editar_escalas | `services/resolver_caso.py:293` | x_2(3), x_3(6) |
| M03. Confirmar a troca | Gaveta Central, `modal_fio.html:94`, `templates/ponto/partials/_troca_de_plantao_conferencia.html:8` | `ponto/urls.py:62`, `views_troca_de_plantao.py:92` → `services/troca_de_plantao.py:107` | Editar escalas, editar ausências e pessoas visíveis, `views_troca_de_plantao.py:38-49` | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| M04. Desfazer a troca | Gaveta Central, `modal_fio.html:94`, `templates/ponto/partials/_troca_de_plantao.html:12-19` | `ponto/urls.py:63`, `views_troca_de_plantao.py:114` → `portas/celula.py:1407` | Mesma porta de permissão da troca | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| M05. Aplicar HH:MM e validar | Gaveta Central, `modal_fio.html:141-147` | `chamados/urls.py:49`, `services/fio.py:952` → `acoes_disputa.py:13` → `declaracao_texto.py:670` | Gestor e área | FALTA | x_1(4) |
| M06. Conferir data | Gaveta Central, `modal_fio.html:178-183` | `chamados/urls.py:21`, `views.py:1398` → `services/validacao.py:1125` | Login e gerir_chamados | FALTA | x_1(4) |
| M07. Validar assim mesmo | Gaveta Central, `modal_fio.html:302-313` | `chamados/urls.py:49`, `services/fio.py:972-1021` → `acoes_disputa.py:19` | Gestor, área, justificativa | `services/resolver_caso.py:114-117` | x_2(1), x_3(5) |
| M08. Validar resposta, com rótulo conforme caso | Gaveta Central, `modal_fio.html:322-328` | Mesma rota → `services/acoes_disputa.py:19` | Gestor e área | `services/resolver_caso.py:119` | x_2(1), x_3(5) |
| M09. Rejeitar resposta | Gaveta Central, `modal_fio.html:335-344` | `chamados/urls.py:49`, `services/fio.py:1027-1046` → `acoes_disputa.py:84` | Gestor, área, motivo | `services/resolver_caso.py:125-127` | x_2(1), x_3(5) |
| M10. Corrigir resposta | Gaveta Central, `modal_fio.html:346-358` | Mesma rota → `services/acoes_disputa.py:368` | Gestor, área, hora e motivo | `services/resolver_caso.py:122` | x_2(1), x_3(5) |
| M11. Cobrar resposta | Gaveta Central, `modal_fio.html:394-396` | `chamados/urls.py:35`, `views_cobrar.py:24-65` | Login, gerir_chamados e área | `services/resolver_caso.py:362` | x_1(3,6) |
| M12. Regularizar disputa e fechar | Gaveta Central, `modal_fio.html:398-405` | `chamados/urls.py:49`, `services/fio.py:1050-1104` → `materializar_perguntas_validadas_da_disputa` | Gestor e área | FALTA botão | x_1(4) |
| M13. Reabrir questionário | Gaveta Central, `modal_fio.html:413-421` | `chamados/urls.py:23`, `views.py:1489-1596` → reabrir para correção ou recobrar | Gestor e gerir_chamados OU área, `:1510-1529` | FALTA | x_1(4) |
| M14. Confirmar reabertura | Gaveta Central, `modal_fio.html:437-462` | `chamados/urls.py:49`, `services/fio.py:937-970` → `acoes_disputa.py:265` → `models.py:2637` | Staff ou admin_ti, além da guarda contextual do fio | FALTA | x_1(4) |
| M15. Aceitar a batida | Gaveta Central, `modal_fio.html:551-561` | `chamados/urls.py:49`, `services/fio.py:905-925` → `acoes_chamado.py:221` | Gestor e área | `services/resolver_caso.py:184-194` | x_2(1), x_3(4) |
| M16. Aceitar com advertência | Gaveta Central, `modal_fio.html:562-572` | Mesma rota → `acoes_chamado.py:238-259` | Gestor e área | `services/resolver_caso.py:194-195` | x_2(3), x_3(4) |
| M17. Recusar a batida | Gaveta Central, `modal_fio.html:573-584` | Mesma rota → `acoes_chamado.py:301-340` | Gestor, área, batida pertencente e motivo | `services/resolver_caso.py:196-198` | x_2(3), x_3(4) |
| M18. Aceitar folga | Gaveta Central, `modal_fio.html:596-603` | `chamados/urls.py:16`, `views.py:447-452` → `services/limbo_folgas.py:66` | Gestor e área | `services/resolver_caso.py:270` | x_2(3), x_3(6) |
| M19. Confirmar cadastro errado | Gaveta Central, `modal_fio.html:612-619` | `chamados/urls.py:16`, `views.py:456-464` → `escala/regua_defesa.py:648` | Gestor e área | `services/resolver_caso.py:276` | x_2(3), x_3(6) |
| M20. Realocar para o destino sugerido | Gaveta Central, `modal_fio.html:621-628` | `chamados/urls.py:16`, `views.py:476-480` → `escala/regua_defesa.py:324` | Gestor, área e destino aceito pela porta | `services/resolver_caso.py:280` | x_2(3), x_3(6) |
| M21. Aprovar exceção e registrar batida | Gaveta Central, `modal_fio.html:644-651` | `chamados/urls.py:16`, `views.py:443-444` → `services/acoes_chamado.py:56` | Staff, gestor ou admin_ti, mais área, `views.py:48-52,435` | `services/resolver_caso.py:338-341` | x_2(3), x_3(5) |
| M22. Perguntar ao colaborador | Gaveta Central, `modal_fio.html:673-680` | `chamados/urls.py:49`, `services/fio.py:928` → `acoes_disputa.py:241` → `disputa_emissao.py:1148` | Gestor na porta atual | FALTA | x_1(4) |
| M23. Pedir confirmação ao colaborador, âncora | Gaveta Central, `modal_fio.html:689-694` | `chamados/urls.py:49`, `services/fio.py:893` → `acoes_disputa.py:209,228` | Gestor, chamado do colaborador e condições da âncora | FALTA | FICA NA CENTRAL até resolver os dois casos legados, x_2(4) |
| M24. Enviar | Gaveta Central, `modal_fio.html:702-725` | `chamados/urls.py:49`, `services/fio.py:1106-1173` → nota e push | Gestor e área | `services/resolver_caso.py:200-202` | x_1(6), x_3(7), comunicação permanece na Central por x_2(5) |
| M25. Mover para | Gaveta Central, `modal_fio.html:712-721` | Mesma rota → `services/fio.py:1152-1155`, `transicionar_com_pauta` | Gestor e área | Responder e encerrar, `services/resolver_caso.py:200-202` | FICA NA CENTRAL até etapa 3, x_2(4) |
| F01. Liberar | Fio, `templates/chamados/fio_colaborador.html:216-219` | `chamados/urls.py:51`, `views.py:1113` → `services/vinculos.py:139` | Gestor e área | FALTA | FICA NA CENTRAL até etapa 3, x_2(4), retirada prevista por baixo uso |
| F02. Assumir | Fio, `fio_colaborador.html:224-227` | Mesma rota → `services/vinculos.py:121` | Gestor e área | FALTA | FICA NA CENTRAL até etapa 3, x_2(4) |
| F03. Enviar | Fio, `fio_colaborador.html:261-282` | `chamados/urls.py:24`, `views.py:750-766` → `services/fio.py:1106-1173` | Gestor e área | `services/resolver_caso.py:200-202` | x_1(6), x_3(7) |
| F04. Assumir a apuração / Encerrar / Encerrar e arquivar | Fio, `fio_colaborador.html:270-277`, `services/verbos.py:132-146` | Mesma rota → `services/fio.py:1152-1155` | Gestor e área | Encerrar, `services/resolver_caso.py:202` | FICA NA CENTRAL até etapa 3, x_2(4) |
| F05. Disputas → Encerrar perguntas marcadas com motivo | Fio, `fio_colaborador.html:13`, `templates/chamados/disputa_admin.html:16,35` | `chamados/urls.py:25-26`, `views_disputa_admin.py:63` → `models.py:2418` | Staff ou admin_ti, `views_disputa_admin.py:38-40` | FALTA | x_1(4) |
| F06. Regularizar batidas | Fio, `fio_colaborador.html:19` | `chamados/urls.py:58-64`, `views_regularizacao.py:26,42` → `services/regularizacao_ext.py:313,351` | Gestor e supervisão, `views_regularizacao.py:21-22` | FALTA | x_1(5), entra em Mais |
| D01. Confirmar a troca | Detalhe local, `templates/chamados/detalhe_local.html:45` | `ponto/urls.py:62`, `views_troca_de_plantao.py:92` → `services/troca_de_plantao.py:107` | Editar escalas, editar ausências e pessoas visíveis | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| D02. Desfazer a troca | Detalhe local, `detalhe_local.html:45` | `ponto/urls.py:63`, `views_troca_de_plantao.py:114` → `portas/celula.py:1407` | Mesma guarda da troca | `templates/chamados/partials/_resolver_pessoa.html:153` | x_2(1), x_3(6) |
| D03. Responder em Meu Atendimento | Detalhe local, `detalhe_local.html:58` | `chamados/views.py:227-244` → `urls.py:20`, `views.py:1337-1394` → `responder_pergunta_disputa_core` | Titular da pergunta viva, vínculo e formato válido | FALTA, ato do titular | FICA NO DETALHE DO COLABORADOR, x_2(7) |
| D04. Sim, confirmo a escala | Detalhe local, `detalhe_local.html:144-146` | `chamados/urls.py:16`, `views.py:490-491` → `services/acoes_chamado.py:177-220` | Titular, chamado aberto de aceite de escala | FALTA, ato do titular | FICA NO DETALHE, x_2(7) |
| D05. Não, recuso a escala | Detalhe local, `detalhe_local.html:150-152` | Mesma porta → reversão do vínculo, `colaboradores/services/vinculo.py:1103` | Titular, aceite de escala pendente | FALTA | FICA NO DETALHE, x_2(7) |
| D06. Sim, aceito a agenda | Detalhe local, `detalhe_local.html:181-186` | `chamados/urls.py:16`, `views.py:487-488` → `services/acoes_chamado.py:134` → `escala/services/agenda.py:39` | Titular da agenda proposta | FALTA | FICA NO DETALHE, x_2(7) |
| D07. Não, recuso a agenda | Detalhe local, `detalhe_local.html:190-195` | Mesma porta → `escala/services/agenda.py:45` | Titular da agenda proposta | FALTA | FICA NO DETALHE, x_2(7) |
| D08. Abrir registro e validar | Detalhe local, `detalhe_local.html:214-216` | GET `chamados/urls.py:54`, `views.py:1630-1654` → `chamado.analisar`, `models.py:893-902`, nota | `ver_ausencias` | Aprovar/rejeitar ausência existe em `services/resolver_caso.py:244-256`. Ciência automática no chamado [nao verificado] | **SEM CITACAO** para a ciência gravada pelo GET |
| D09. Aprovar exceção e registrar batida | Detalhe local, `detalhe_local.html:235-242` | `chamados/urls.py:16`, `views.py:443-444` → `services/acoes_chamado.py:56-133` | Staff, gestor ou admin_ti e área | `services/resolver_caso.py:338-341` | x_2(3), x_3(5) |
| D10. Autorizar sem advertência | Detalhe local, `detalhe_local.html:266` | `chamados/urls.py:16`, `views.py:565-566` → `services/acoes_chamado.py:221-285` | Gestor e área | `services/resolver_caso.py:184-194` | x_2(1), x_3(4). Batida sem localização permanece acessível na Central |
| D11. Autorizar e emitir advertência | Detalhe local, `detalhe_local.html:267` | Mesma porta, `acoes_chamado.py:238-259` | Gestor e área | `services/resolver_caso.py:194-195` | x_2(3), x_3(4) |
| D12. Recusar a batida | Detalhe local, `detalhe_local.html:268` | `chamados/urls.py:16`, `views.py:568-569` → `services/acoes_chamado.py:301` | Gestor, área e motivo | `services/resolver_caso.py:196-198` | x_2(3), x_3(4) |
| D13. Validar assim mesmo | Detalhe local, `templates/chamados/partials/_pergunta_card.html:81-91` | `chamados/urls.py:16`, `views.py:506-523` → `services/acoes_disputa.py:19` | Gestor, área, pergunta do cartão e motivo | `services/resolver_caso.py:114-117` | x_2(1), x_3(5) |
| D14. Validar resposta / atraso / saída antecipada | Detalhe local, `_pergunta_card.html:110-115`, `chamados/rotulos.py:140,161,167` | Mesma porta → `services/validacao.py:708` | Gestor, área e pergunta do cartão | `services/resolver_caso.py:119` | x_2(1), x_3(5) |
| D15. Rejeitar | Detalhe local, `_pergunta_card.html:129-137` | `chamados/urls.py:16`, `views.py:525-545` → `services/acoes_disputa.py:84` | Gestor, área, pergunta do cartão e motivo | `services/resolver_caso.py:125-127` | x_2(1), x_3(5) |
| D16. Regularizar disputa e tirar colaborador do limbo | Detalhe local, `detalhe_local.html:296-308` | `chamados/urls.py:16`, `views.py:494-500` → `services/acoes_disputa.py:161` | Gestor, área, disputa aberta do chamado e resolução escrita | FALTA | x_1(4) |
| D17. Reabrir questionário para o colaborador | Detalhe local, `detalhe_local.html:326-334` | `chamados/urls.py:23`, `views.py:1489-1595` | Gestor e gerir_chamados OU área | FALTA | x_1(4) |
| D18. Gerar e anexar espelho | Detalhe local, `detalhe_local.html:348-366` | `relatorios/urls.py:25-26`, `views.py:1029-1074` → `services.py:51-98` | `ver_relatorios`, `relatorios/views.py:22-25` | FALTA anexar | FICA NA CENTRAL, x_1 QUEM, x_2(5) |
| D19. Responder / Enviar | Detalhe local, `detalhe_local.html:385-408` | `chamados/urls.py:16`, `views.py:571-572` → `services/acoes_chamado.py:342-391` | Gestor e área ou titular | `services/resolver_caso.py:200-202`, pela porta do fio | x_2(1), emendado por x_3(7) |
| D20. Alterar status ao enviar | Detalhe local, `detalhe_local.html:385-408` | Mesma rota → `services/acoes_chamado.py:370-388` | Gestor e área | Encerrar em `services/resolver_caso.py:202` | FICA NA CENTRAL até etapa 3, x_2(4) |
| G01. Responder em Meu Atendimento | Detalhe GLPI, `templates/chamados/detalhe.html:50` | `chamados/urls.py:20`, `views.py:1337-1394` → resposta tipada | Titular | FALTA, ato do titular | FICA NO DETALHE, x_2(7) |
| G02. Responder / Enviar no GLPI | Detalhe GLPI, `detalhe.html:127-147`, alcançado pelo fio em `fio_colaborador.html:291-293` e pela gaveta em `modal_fio.html:735` | `chamados/urls.py:14`, `views.py:301-334` → `glpi_client.py:219-230`, POST de followup ao GLPI | Login, gestor ou titular autorizado | FALTA a porta GLPI. Responder da Resolver usa a porta local | **SEM CITACAO** para o escritor GLPI |
**Fechamento da conta da Tabela 1**
| Tela | Linhas | Total |
|---|---|---:|
| Central, controles próprios e entradas de trabalho | C01–C11 | 11 |
| Central, gaveta do fio | M01–M25 | 25 |
| Fio completo | F01–F06 | 6 |
| Detalhe local e parciais | D01–D20 | 20 |
| Detalhe GLPI | G01–G02 | 2 |
| **Total** | | **64** |
Dois controles adicionais não entram nas 64 ações porque não têm escritor. **Aplicar correção sugerida** e **Apagar a pergunta cega**, em `templates/chamados/partials/modal_fio.html:193-206`, caem em “Nada a fazer”, `chamados/services/fio.py:1174`. Ficam até a retirada prevista em x_2(4), `docs/CORTES.md:2065`.
A entrada C11 alcança também estes atos do calendário situacional compartilhado. **Validar hora**, **Trabalhou**, **Faltou**, **Justificado** e suas variantes em lote passam por `ponto/views.py:3580-3674` e `ponto/services/veredito_celula.py:261,494`. **Cobrar este dia** passa por `chamados/views_cobrar.py:340`. **Inverter tipo**, **Retratar** e **Desfazer retratação** passam por `ponto/views.py:3493,3510,3522`. **Trocar/desfazer plantão** passa por `ponto/urls.py:60-63`. **Tornar dia de trabalho** passa por `ponto/views.py:3700-3741`. A Resolver já utiliza o calendário compartilhado em `chamados/views_resolver.py:343-353`, conforme x_3(8). O atalho adicional **DP**, para abrir Pauta, aparece fora da gaveta em `templates/colaboradores/partials/_calendario_grade.html:161`. A necessidade de reproduzir o atalho situacional inteiro na Resolver está sem citação, registrada em C11.
**2. TABELA 2 — Leituras e controles da Central sem equivalente integral na Resolver**
| Ação | Tela e arquivo:linha | Rota, view e leitor | Permissão | Resolver hoje | Destino |
|---|---|---|---|---|---|
| L01. Inconsistências por posto | `templates/chamados/painel_gestao.html:17` | `colaboradores/urls.py:84`, `views.py:3326-3343` | `ver_inconsisten

[truncado em 20000 de 45573 caracteres]

## 27/12 20:48 · sessao 2026e10e1688 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | itens 173 | sem citacao 16 | proximo: incorporar leituras omitidas e conferir as condições dos atos antes de construir | onde: app/docs/CORTES.md:2960
**TABELA 1 — Comparação das telas**
Referências da tabela: x1 = aval da etapa 3, em `app/docs/CORTES.md:2948-2964`; x2 = aval da etapa 2 fornecido; x3 = aval da etapa 1 fornecido. Os nomes abreviados de templates abaixo são relativos a `app/templates/`. Os caminhos de módulos Python e JavaScript são relativos a `app/`.
**Convenções:** L = leitura; P = leitura que pode gravar a preferência de empresa existente; G = gravação no servidor; PL = gravação de preferência no navegador. O destino FALTA significa que a funcionalidade específica ainda não está na nova.
A preferência P usa `_recorte_da_barra`, `folha/views_retrato.py:159-165`, e `PreferenciaUI.set_pref`, `colaboradores/models.py:212-216`. O retrato exige `ver_folha`, conforme `folha/views_retrato.py:296-305`. A nova usa o mesmo recorte, conforme `folha/views_gestao.py:142-145`.
**Retrato — 75 itens**
| Nº e nome na tela | Tela e arquivo:linha | Visibilidade | Leitura/gravação | Onde está na nova | Destino |
|---|---|---|---|---|---|
| R01 Competência anterior | folha/_retrato_barra.html:15 | Visível | P | folha/_gestao_barra.html:3 | x3(2) |
| R02 Competência atual | folha/_retrato_barra.html:17 | Visível | L | folha/_gestao_barra.html:4 | x3(2) |
| R03 Competência seguinte | folha/_retrato_barra.html:18 | Visível | P | folha/_gestao_barra.html:5 | x3(2) |
| R04 Atualizado | folha/_retrato_barra.html:23 | Se há atualização e não há aviso | L | folha/_gestao_barra.html:6 | x3(2) |
| R05 Aviso de retrato desatualizado | folha/_retrato_barra.html:23 | Se frescor_aviso | L | folha/_gestao_barra.html:6 | x1(4), x3(2) |
| R06 PDF | folha/_retrato_barra.html:51 | Se há href | P, retrato_pdf, folha/urls.py:37, views_retrato.py:374-402 | folha/_gestao_barra.html:7 | x3(5) |
| R07 Raio-X | folha/_retrato_barra.html:72-75 | Se há href | P, retrato_raiox, folha/urls.py:41, views_retrato.py:522-551 | folha/_gestao_barra.html:8-11 | x2(A2) |
| R08 Tela anterior | folha/_retrato_barra.html:93-95 | Visível | L | FALTA | x1(5) |
| R09 Folha — total | folha/retrato_folha.py:1017-1019 | Visível, moldura | L | folha/retrato_folha.py:1099 | x3(3) |
| R10 Entram | folha/retrato_folha.py:998-1004 | Visível inclusive zero | P | folha/retrato_folha.py:1090-1093 | x3(3) |
| R11 Bloqueados | folha/retrato_folha.py:998-1004 | Visível inclusive zero | P | Falta resolver, folha/retrato_folha.py:1091 | x3(3) |
| R12 Rescisão | folha/retrato_folha.py:1000-1004 | Visível inclusive zero | P | folha/retrato_folha.py:1093 | x3(3) |
| R13 Admin | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098 | x3(3) |
| R14 Colab | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | Colaborador, folha/retrato_folha.py:1049,1097 | x3(3) |
| R15 Hoje | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098, se positivo ou ativo | x3(3) |
| R16 Sem ação disponível | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098, se positivo ou ativo | x3(3) |
| R17 Sem leitura (sistema) | folha/retrato_folha.py:230,1024-1031 | Visível inclusive zero | P | folha/retrato_folha.py:1097-1098, se positivo ou ativo | x3(3) |
| R18 1 dia | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R19 2 a 5 | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R20 6 ou mais | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R21 Cadastro | folha/retrato_folha.py:312-313,1022-1031 | Só com Bloqueados | P | folha/retrato_folha.py:1103-1107 | x2(A2) |
| R22 Tipo | folha/retrato_folha.py:692-707 | Filtro por endereço, oculto na barra por GRUPOS_BARRA | P | Motivo, folha/retrato_folha.py:1035-1044,1080-1089 | x3(3) |
| R23 Legenda das cores | folha/_retrato_barra.html:132; folha/retrato_folha.py:350-359 | Visível | L | folha/_gestao_barra.html:14 | x2(A2) |
| R24 Empresa / Todas as empresas | folha/retrato_folha.html:39-47 | Visível | P | folha/_gestao_empresa.html:1-6 | x3(2) |
| R25 Dias que seguram, de | core/_filtro_campos.html:33-49 | Visível | P | folha/gestao.html:22, mesmo parcial | x3(2) |
| R26 Dias que seguram, até | core/_filtro_campos.html:50-54 | Visível | P | folha/gestao.html:22 | x3(2) |
| R27 Nomes de A a Z, de | core/_filtro_campos.html:57-69 | Visível | P | folha/gestao.html:22 | x3(2) |
| R28 Nomes de A a Z, até | core/_filtro_campos.html:66-73 | Visível | P | folha/gestao.html:22 | x3(2) |
| R29 Praça | core/_filtro_campos.html:75-83 | Visível | P | folha/gestao.html:22 | x3(2) |
| R30 Posto | core/_filtro_campos.html:85-93 | Visível | P | folha/gestao.html:22 | x3(2) |
| R31 Escala | core/_filtro_campos.html:95-103 | Visível | P | folha/gestao.html:22 | x3(2) |
| R32 Nome ou CPF | core/_filtro_campos.html:105-111 | Visível | P | folha/gestao.html:22 | x3(2) |
| R33 Número do total filtrado | core/_filtro_ativos.html:11 | Visível | L | folha/gestao.html:22 | x3(2) |
| R34 Filtro ativo e × | core/_filtro_ativos.html:12-19 | Se há filtro | P | folha/gestao.html:22 | x3(2) |
| R35 Sem filtro | core/_filtro_ativos.html:20-22 | Se não há filtro | L | folha/gestao.html:22 | x3(2) |
| R36 Limpar filtros | core/_filtro_ativos.html:24-29 | Se há filtro | P | folha/gestao.html:22 | x3(2) |
| R37 Sem retrato lavrado | folha/_retrato_lista.html:17-21 | Se não há retrato | L | folha/_gestao_lista.html:1-2 | x3(2) |
| R38 Coluna LED | folha/_retrato_lista.html:26,47 | Visível | L | folha/_gestao_lista.html:38 | x3(4), x2(A2) |
| R39 Clique no LED que filtra pelo dono ou balde | folha/_retrato_lista.html:47; folha/retrato_folha.py:676-683 | Visível quando há href | P | FALTA, folha/views_gestao.py:36 e folha/_gestao_lista.html:38 | **SEM CITACAO** |
| R40 Colaborador | folha/_retrato_lista.html:27,60-62 | Visível | L | folha/_gestao_lista.html:25,34 | x3(4) |
| R41 Nome abre gaveta | folha/_retrato_lista.html:60-62 | Visível; porta exige ver_cadastro | L, colaboradores/urls.py:48, views.py:1144-1147 | folha/_gestao_lista.html:34, somente se ver_cadastro | x3(4) |
| R42 Posto | folha/_retrato_lista.html:28,63 | Visível | L | folha/_gestao_lista.html:35 | x3(4) |
| R43 Escala | folha/_retrato_lista.html:29,64 | Visível | L | folha/_gestao_lista.html:36 | x2(A2) |
| R44 Por quê | folha/_retrato_lista.html:30,65 | Visível | L | folha/_gestao_lista.html:37,49 | x2(A1) |
| R45 Dias que seguram | folha/_retrato_lista.html:31,66 | Visível | L | folha/_gestao_lista.html:39 | x3(4) |
| R46 Nenhuma pessoa no recorte | folha/_retrato_lista.html:69 | Recorte vazio | L | folha/_gestao_lista.html:3-4,53 | x3(2) |
| R47 Ordem por balde, saldo e desempate | folha/retrato_folha.py:868-887; folha/views_retrato.py:239 | Ordem inicial | L | folha/views_gestao.py:76-83 | x2(A1) |
| R48 Total no Raio-X | folha/_retrato_raiox.html:28-29 | Gaveta aberta | L | Mesmo parcial, folha/views_gestao.py:178 | x2(A2) |
| R49 Ontem × hoje | folha/_retrato_raiox.html:31-33 | Gaveta aberta | L | Mesmo parcial | x2(A2) |
| R50 Enviadas hoje | folha/_retrato_raiox.html:41 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R51 Enviadas 7d | folha/_retrato_raiox.html:41 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R52 Abertas hoje | folha/_retrato_raiox.html:42 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R53 Abertas 7d | folha/_retrato_raiox.html:42 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R54 Respondidas hoje | folha/_retrato_raiox.html:43 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R55 Respondidas 7d | folha/_retrato_raiox.html:43 | Recorte Colab | L | Mesmo parcial | x2(A2) |
| R56 Tipo e quantidade | folha/_retrato_raiox.html:54-55 | Se há grupo | L | Mesmo parcial | x2(A2) |
| R57 LED do Raio-X | folha/_retrato_raiox.html:67 | Se há linha | L | Mesmo parcial | x2(A2) |
| R58 Nome abre gaveta | folha/_retrato_raiox.html:68-72 | Se há linha | L | Mesmo parcial | x2(A2) |
| R59 Motivo e detalhe | folha/_retrato_raiox.html:74 | Se há linha | L | Mesmo parcial | x2(A2) |
| R60 Dias | folha/_retrato_raiox.html:74 | Se há dias | L | Mesmo parcial | x2(A2) |
| R61 Nenhuma pessoa | folha/_retrato_raiox.html:79-80 | Se não há grupos | L | Mesmo parcial | x2(A2) |
| R62 O que fazer · folha, competência | folha/_retrato_o_que_fazer.html:28 | Bloco da pessoa | L | Mesma gaveta, folha/_gestao_lista.html:34 | x3(4) |
| R63 Por quê | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1326 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R64 Depende de | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1332 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R65 O que destrava | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1334 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R66 Tipo | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1336 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R67 Dias | folha/_retrato_o_que_fazer.html:33-39; folha/retrato_folha.py:1338 | Bloco da pessoa | L | Mesma gaveta | x3(4) |
| R68 Datas | folha/_retrato_o_que_fazer.html:44-50 | Se há datas | L | Mesma gaveta | x3(4) |
| R69 Sem porta | folha/_retrato_o_que_fazer.html:47 | Se há dia sem porta | L | Mesma gaveta | x3(4) |
| R70 Sem leitura | folha/_retrato_o_que_fazer.html:47 | Se há dia sem leitura | L | Mesma gaveta | x3(4) |
| R71 Sem batida (rescisão) | folha/_retrato_o_que_fazer.html:57-61 | Se há informativo | L | Mesma gaveta | x3(4) |
| R72 Links por dia, data e motivo | folha/_retrato_o_que_fazer.html:67-87 | Se há porta e acesso, colaboradores/views.py:1117-1140 | L | Mesma gaveta | x3(4) |
| R73 Estado do dia e rótulo | folha/_retrato_o_que_fazer.html:92-94 | Se há rótulo | L | Mesma gaveta | x3(4) |
| R74 Legenda da gaveta | folha/_retrato_o_que_fazer.html:102 | Bloco da pessoa | L | Mesma gaveta | x2(A2) |
| R75 Folha/Exportação do menu preservando o recorte | folha/retrato_folha.html:28-29; base.html:259,346-356 | Menu, conforme acesso | L | Menu existe, FALTA transmitir o recorte de gestao-form, folha/gestao.html:1-25 | **SEM CITACAO** |
As sete entradas da legenda R23/R74 são Entram, Rescisão, Admin, Colab, Hoje, Sem ação disponível e Sem leitura (sistema). Constituem uma legenda de leitura sem interação própria, conforme `app/folha/retrato_folha.py:350-359,1343-1359` e `app/templates/folha/_retrato_legenda.html:25-29`.
Os controles gerais da gaveta, incluindo Dados, Espelho, Mensagens, Férias, Perfil, Editar, Reativar e Vincular, continuam no painel comum das duas telas, em `app/templates/colaboradores/partials/painel_colaborador.html:26-46,147-174`. As linhas R62–R74 contabilizam o bloco particular do retrato.
**Tela anterior — 98 itens**
| Nº e nome na tela | Tela e arquivo:linha | Visibilidade | Leitura/gravação | Onde está na nova | Destino |
|---|---|---|---|---|---|
| A01 Fechamento Mensal | ponto/fechamento.html:36 | Visível | L | folha/gestao.html:9, Folha | x3(1) |
| A02 Voltar | ponto/fechamento.html:8-10 | Com contexto e sem app | L | folha/gestao.html:8, mesmo mecanismo, rótulo diferente | **SEM CITACAO** |
| A03 Painel de Gestão | ponto/fechamento.html:11-12 | Sem contexto | L | folha/gestao.html:8, fallback diferente | **SEM CITACAO** |
| A04 Competência anterior | ponto/fechamento.html:37-45 | Visível | L | folha/_gestao_barra.html:3 | x3(2) |
| A05 Mês/ano atual | ponto/fechamento.html:46 | Visível | L | folha/_gestao_barra.html:4 | x3(2) |
| A06 Competência seguinte | ponto/fechamento.html:47-48 | Visível | L | folha/_gestao_barra.html:5 | x3(2) |
| A07 Empresa / Todas as empresas | ponto/fechamento.html:50-58 | Visível | L | folha/_gestao_empresa.html:1-5 | x3(2) |
| A08 Filtrar | ponto/fechamento.html:59 | Visível | L | folha/_gestao_empresa.html:1, automático | x3(2) |
| A09 Total, clique limpa filtro | ponto/fechamento.html:69,118-134 | Visível | L | FALTA total do universo anterior | **SEM CITACAO** |
| A10 Aprovados | ponto/fechamento.html:70 | Visível inclusive zero | L | FALTA | x1(2) |
| A11 Turno aberto | ponto/fechamento.html:77 | Visível inclusive zero | L | FALTA | x1(2) |
| A12 Sem ancora | ponto/fechamento.html:78 | Se positivo e empresa escolhida | L | FALTA | x1(2) |
| A13 Sem escala | ponto/fechamento.html:79 | Se positivo | L | FALTA situação | x1(2) |
| A14 † Rescisao | ponto/fechamento.html:80 | Se positivo | L | Balde da nova, folha/retrato_folha.py:1093 | x3(3) |
| A15 Sem calculo | ponto/fechamento.html:81 | Se positivo | L | FALTA | x1(2) |
| A16 Folha / Exportar | ponto/fechamento.html:88 | Visível | L | FALTA link para página | x1(5) |
| A17 Raio-X da competencia | ponto/fechamento.html:89 | Empresa escolhida | L | FALTA raiox_export | x1(5) |
| A18 Quem cobrar | ponto/fechamento.html:90 | Empresa escolhida | L | FALTA | x1(5) |
| A19 Reavaliar vazios | ponto/fechamento.html:91-98 | Visível, confirmação | G, POST ponto/urls.py:36, reavaliar_vazios, ponto/views.py:1411,1420, editar_folha | FALTA | x1(5), pela Tela anterior |
| A20 Recalcular | ponto/fechamento.html:102-111 | Visível, confirmação | G, POST ponto/urls.py:32, recalcular_fechamento, ponto/views.py:1254-1257, editar_folha | FALTA | x1(5), pela Tela anterior |
| A21 Total, card | ponto/fechamento.html:170-173 | Oculto por display:none:167 | L | FALTA total do universo anterior | **SEM CITACAO** |
| A22 Ativos | ponto/fechamento.html:171 | Oculto:167 | L | FALTA | **SEM CITACAO** |
| A23 Deslig. na janela | ponto/fechamento.html:171 | Oculto:167, se positivo | L | FALTA esta partição | **SEM CITACAO** |
| A24 Afast./ferias | ponto/fechamento.html:171 | Oculto:167, se positivo | L | FALTA | **SEM CITACAO** |
| A25 Aprovados, card | ponto/fechamento.html:174-177 | Oculto:167 | L | FALTA | x1(2) |
| A26 Pendentes, card | ponto/fechamento.html:178-181 | Oculto:167 | L | FALTA, contador antigo tem outra definição | x1(2), pela etiqueta |
| A27 Buscar... | ponto/fechamento.html:185-187 | Oculto:167 | L | Busca universal, folha/gestao.html:22,29 | NAO VEM — busca antiga, x1(6) |
| A28 Todos | ponto/fechamento.html:189 | Oculto:167 | L | FALTA lista completa daquele universo | x1(1)-(2) |
| A29 Pendente | ponto/fechamento.html:190 | Oculto:167 | L | FALTA | x1(2) |
| A30 T. Aberto | ponto/fechamento.html:191 | Oculto:167 | L | FALTA | x1(2) |
| A31 Aprovado | ponto/fechamento.html:192 | Oculto:167 | L | FALTA | x1(2) |
| A32 Com Inc. | ponto/fechamento.html:193,339-347 | Oculto:167 | L | FALTA | NAO VEM — filtro inconsistência, x1(6) |
| A33 <50% | ponto/fechamento.html:196 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A34 50–79 | ponto/fechamento.html:197 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A35 80–99 | ponto/fechamento.html:198 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A36 ✓ 100% | ponto/fechamento.html:199 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A37 Cego | ponto/fechamento.html:200 | Oculto:167, só empresa | L | FALTA | NAO VEM — faixas, x1(6) |
| A38 Recalcular, duplicado | ponto/fechamento.html:204-213 | Oculto:167 | G, POST ponto/urls.py:32, recalcular_fechamento, ponto/views.py:1254-1257, editar_folha | FALTA | x1(5), pela Tela anterior |
| A39 ⚠ Sem cálculo | ponto/fechamento.html:215-217 | Oculto:167, se positivo | L | FALTA | x1(2) |
| A40 ⚠ Sem escala | ponto/fechamento.html:218-220 | Oculto:167, se positivo | L | FALTA | x1(2) |
| A41 Fechar período | ponto/fechamento.html:223-234 | Oculto:167; empresa, pode_aprovar e sem tranca | G, POST ponto/urls.py:33, aprovar_fechamento, ponto/views.py:1285-1288, editar_folha | FALTA | NAO VEM — fechar mês, x1(6) |
| A42 Período fechado | ponto/fechamento.html:236-237 | Oculto:167, se trancado | L | FALTA | NAO VEM — bloco fechar/reabrir mês, x1(6) |
| A43 Motivo (obrigatório) | ponto/fechamento.html:244-245 | Oculto:167, se trancado | Campo do POST A44 | FALTA | NAO VEM — reabrir mês, x1(6) |
| A44 Reabrir período | ponto/fechamento.html:238-248 | Oculto:167, se trancado | G, POST ponto/urls.py:37, reabrir_periodo, ponto/views.py:1548-1565, reabrir_periodo | FALTA | NAO VEM — reabrir mês, x1(6) |
| A45 Mensagens e avisos do ato | ponto/fechamento.html:251-255 | Se há mensagem | L | base.html:338, retorno dos atos ainda FALTA | x1(4) |
| A46 Colaborador, nome e clique na linha | ponto/fechamento.html:263; ponto/_fech_linha.html:2-4 | Visível | L | folha/_gestao_lista.html:25,29-34 | x3(4), x2(A1) |
| A47 Caixa de seleção | ponto/_fech_linha.html:4 | Fechamento aberto | L, seleção local | FALTA | NAO VEM — aprovar selecionados, x1(6) |
| A48 † Data do desligamento | ponto/_fech_linha.html:4 | Se rescisão | L | FALTA selo e data na linha | **SEM CITACAO** |
| A49 Prontidao, %, barra e horas previstas/apuradas | ponto/fechamento.html:264; ponto/_fech_linha.html:5-13,28 | Valor quando medido; estados alternativos | L | FALTA | x1(1),(3) |
| A50 ✓ entra, espelho, sem cod, cód. inválido, rescisao, não medido | ponto/_fech_linha.html:14-26 | Conforme veredito | L | FALTA coluna do veredito | x1(1) |
| A51 Link HE sem decisão, dia e minutos | ponto/_fech_linha.html:29-32 | Se HE retida | L | FALTA link direto no detalhe, folha/_gestao_lista.html:49 | **SEM CITACAO** |
| A52 Posto | ponto/fechamento.html:265; ponto/_fech_linha.html:34 | Visível | L | folha/_gestao_lista.html:35 | x3(4) |
| A53 Escala e A definir | ponto/fechamento.html:266; ponto/_fech_linha.html:40-46 | Visível | L | folha/_gestao_lista.html:36 | x2(A2) |
| A54 Causa provavel, com evidência | ponto/fechamento.html:267; ponto/_fech_linha.html:35-39 | Valor quando há causa | L | FALTA | x1(1),(3) |
| A55 Trabalhadas | ponto/fechamento.html:268; ponto/_fech_linha.html:49 | Visível | L | folha/_gestao_lista.html:44, na pessoa aberta | x1(1), x2(A2) |
| A56 Noturnas | ponto/fechamento.html:269; ponto/_fech_linha.html:50 | Visível | L | folha/_gestao_lista.html:45, na pessoa aberta | x1(1), x2(A2) |
| A57 Extras | ponto/fechamento.html:270; ponto/_fech_linha.html:51 | Visível | L | folha/_gestao_lista.html:46, na pessoa aberta | x1(1), x2(A2) |
| A58 DSR | ponto/fechamento.html:271; ponto/_fech_linha.html:52 | Visível | L | folha/_gestao_lista.html:47, na pessoa aberta | x1(1), x2(A2) |
| A59 T.Ab. | ponto/fechamento.html:272; ponto/_fech_linha.html:53-57 | Visível | L | FALTA | x1(1) |
| A60 Status — Aprovado, T. Aberto, Pendente, Sem dados | ponto/fechamento.html:273; ponto/_fech_linha.html:58-76 | Visível | L | FALTA | x1(1),(3) |
| A61 Reabrir pessoa | ponto/_fech_linha.html:61-68 | Aprovado e sem periodo_fechado no contexto | G, POST ponto/urls.py:35, reabrir_colaborador, ponto/views.py:1462-1468, editar_folha | FALTA | x1(4) |
| A62 Nenhum colaborador | ponto/fechamento.html:278-280 | Lista vazia | L | folha/_gestao_lista.html:3-6,53 | x2(A1) |
| A63 Carregando mais N | ponto/fechamento.html:281; ponto/_fech_lote.html:9 | Se há próximo lote | L, ponto/urls.py:30 | folha/_gestao_lista.html:55-60, paginação manual | x1(1), x2(A1) |
| A64 Ordem pior para melhor | ponto/services/fechamento_lista.py:138-143 | Ordem inicial | L | FALTA visão em colunas | x1(1) |
| A65 Ordenar pelas 11 colunas | ponto/fechamento.html:263-273; static/js/hasner-table.js:192-219 | Clique no cabeçalho | PL, localStorage:46-50,73-85, sem rota | FALTA | x1(1) |
| A66 Redimensionar coluna e ajuste por duplo clique | static/js/hasner-table.js:131-190 | Cabeçalhos sem data-fixed | PL, localStorage:46-50, sem rota | FALTA alças nos cabeçalhos novos | **SEM CITACAO** |
| A67 ← Página | static/js/hasner-table.js:318-319 | Se mais de uma página | L | folha/_gestao_lista.html:58 | x2(A1) |
| A68 Página N de N, N registros | static/js/hasner-table.js:320 | Se mais de uma página | L | folha/_gestao_lista.html:59 | x2(A1) |
| A69 → Página | stati

[truncado em 20000 de 50221 caracteres]

## 27/12 20:47 · sessao 5451cae25a04 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: A e B construídas na cópia da base `18015247e5ecd22d23f2297ad891266997065820`. REDs preparados. Certificação pendente [nao verificado].

# A — Correções do passo 2

## Decisões

- A1. O titular gestor recebe e carimba as próprias mensagens, inclusive no detalhe GLPI. A autorização reutiliza `chamados_do_colab` e o escritor `nota.marcar_lidas`. `app/chamados/views.py:248,291,586`
- A2. A abertura e ambas as gavetas compartilham `url_detalhe_chamado`. Os links das gavetas passam pelo `next_para`. `app/chamados/utils.py:4`, `app/chamados/views.py:220`, `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/templates/chamados/partials/_busca_arquivados.html:42`

## REDs e mutantes independentes

Os motivos de queda abaixo são esperados por inspeção. Execução e morte dos mutantes [nao verificado].

**A-R1 — Titular gestor pelas duas rotas**

Teste `test_gaveta_abre_local_e_ticket_com_origem`. Na BASE, o titular gestor abre o detalhe local e o carimbo permanece nulo. No GLPI, também falta a mensagem local no HTML. `app/chamados/tests/test_chamado_interno_colab.py:282`

Mutante 1, em `app/chamados/views.py:249`.

```diff
-    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado:
+    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado and not _is_gestor(request.user):
```

Mutante 2, em `app/chamados/views.py:291`.

```diff
-    followups_locais = []
-    if local and colaborador and (
-        not gestor or chamados_do_colab(colaborador).filter(pk=local.pk).exists()
-    ):
-        followups_locais = list(local.followups.select_related('autor_user').order_by('criado_em'))
+    followups_locais = [] if gestor else list(local.followups.select_related('autor_user').order_by('criado_em'))
```

O primeiro deve cair na conferência do carimbo. O segundo, na presença da mensagem no HTML.

**A-R2 — Guardas de leitura**

Teste `test_so_get_do_titular_autorizado_carimba`. Exercita os seis internos, gestores, POST isolado, exceção durante a renderização e resposta 503. A queda esperada na BASE é a leitura positiva pelo titular gestor ao final do teste. `app/chamados/tests/test_chamado_interno_colab.py:448`

Mutantes independentes em `app/chamados/views.py:249-253`.

```diff
-            chamado__in=chamados_do_colab(colaborador).filter(pk=chamado.pk), autor_tipo='dp_rh')
+            chamado=chamado, autor_tipo='dp_rh')
```

```diff
-    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado:
+    if resposta.status_code == 200 and colaborador and chamado:
```

```diff
-    if request.method == 'GET' and resposta.status_code == 200 and colaborador and chamado:
+    if request.method == 'GET' and colaborador and chamado:
```

Devem cair respectivamente nos carimbos proibidos de internos/alheios, POST e resposta 503.

**A-R3 — Chegada concorrente**

Teste `test_detalhes_carimbam_apenas_fotografia_inclusive_com_chegada_concorrente`. Exercita os dois detalhes com titular comum e titular gestor. Na BASE, o escritor deixa de ser chamado no caso gestor. `app/chamados/tests/test_chamado_interno_colab.py:405`

Mutante em `app/chamados/views.py:251`.

```diff
-            lado='colaborador', pk__in=[fu.pk for fu in followups],
+            lado='colaborador',
```

Deve cair porque a segunda mensagem, criada imediatamente antes do escritor, recebe carimbo indevido.

**A-R4 — Redirecionamento da abertura GLPI**

Testes `test_glpi_ok_carimba_ticket` e `test_glpi_morto_chamado_vive`. O primeiro deve cair na BASE ao abrir o destino 404, inclusive com colisão entre ticket e PK local. O segundo é o controle do detalhe local sem GLPI. `app/chamados/tests/test_abrir_chamado_caracterizacao.py:107,118`

Mutante em `app/chamados/views.py:220`.

```diff
-        return resposta_acao(request, ok=True, msg=_registrado(local), redirect_url=url_detalhe_chamado(local.pk, local.ticket_id_glpi))
+        from django.urls import reverse
+        return resposta_acao(request, ok=True, msg=_registrado(local), redirect_url=reverse('chamados:detalhe_local', args=[local.pk]))
```

**A-R5 — Arquivados administrativo**

Teste `test_portas_dos_partials_de_chamados_preservam_a_origem`, ampliado para os dois tipos de chamado nas duas gavetas. Na BASE, o link administrativo do ticket aponta para o detalhe local. `app/core/tests/test_selo_volta_ao_contexto.py:504`

Mutante em `app/templates/chamados/partials/_busca_arquivados.html:44`.

```diff
-{% next_para detalhe herdar=True da_pagina_pai=True origem=origem_arquivo %}
+{% next_para 'chamados:detalhe_local' c.pk herdar=True da_pagina_pai=True origem=origem_arquivo %}
```

# B — Confirmação da fotografia entregue

## Decisões

- B1/B7. O GET nativo reutiliza os followups pré-carregados, recolhe os IDs DP/RH serializados e chama o escritor depois de construir a resposta. `novo` e `nao_lidos` descrevem a fotografia entregue. `app/api/views.py:1009,1117,1178`
- B2/B3. As duas portas exigem POST e compartilham a interpretação de `followup_ids`, com valores separados por vírgula ou repetidos. A unitária também restringe pelo chamado da URL. `app/chamados/views.py:1242-1270`
- B4/B5/B6. Cada caixa de mensagem nova publica seu ID. O navegador abre a aba antes do POST e retira o identificador somente após confirmação HTTP e JSON. `app/templates/chamados/partials/_card_atendimento.html:62`, `app/templates/chamados/meu_atendimento.html:156-191`

## REDs e mutantes independentes

**B-R1 — GET entrega M1**

Teste `test_get_app_carimba_so_fotografia_sem_desfazer_carimbos`. Na BASE, a leitura global anterior à serialização perde a novidade de M1 e carimba mensagens ausentes da resposta. `app/chamados/tests/test_chamado_interno_fatia2.py:210`

Mutante em `app/api/views.py:1034,1182`.

Retirar o escritor posterior:

```python
_nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab),
                  pk__in=followup_ids, autor_tipo='dp_rh')
```

Restaurar antes da serialização:

```python
_nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab), autor_tipo='dp_rh')
```

**B-R2 — Falha e concorrência no GET**

Teste `test_get_app_falha_na_resposta_e_chegada_concorrente`. Na BASE, uma falha na construção da resposta ocorre depois do carimbo global. `app/chamados/tests/test_chamado_interno_fatia2.py:230`

Mutante 1, em `app/api/views.py:1182`.

```diff
-    _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab),
-                      pk__in=followup_ids, autor_tipo='dp_rh')
+    _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colab),
+                      autor_tipo='dp_rh')
```

Mutante 2, mover a chamada original do escritor para imediatamente antes de `resposta = Response({` em `app/api/views.py:1178`.

Devem cair respectivamente pelo carimbo concorrente e pelo carimbo após falha de montagem.

**B-R3 — Unitária**

Testes `test_lido_unitario_interno_404_comuns_carimbados_e_carimbos_antigos_preservados` e `test_17_marcar_lido`. Na BASE, GET responde 200 onde a regra exige 405. `app/chamados/tests/test_chamado_interno_fatia2.py:162`, `app/chamados/tests/test_views.py:210`

Mutantes independentes em `app/chamados/views.py:1248,1255`.

```diff
-@require_POST
```

```diff
-    _nota.marcar_lidas(lado='colaborador', chamado=chamado,
-                      pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
+    _nota.marcar_lidas(lado='colaborador', chamado=chamado, autor_tipo='dp_rh')
```

O primeiro deve cair pelo GET 405 e o segundo pelas mensagens omitidas indevidamente carimbadas.

**B-R4 — Lote misto e idempotência**

Teste `test_lido_lote_misto_conta_so_comuns_preserva_internos_e_carimbos_antigos`. Na BASE, o POST com `followup_ids` devolve `n=0`, quando deve devolver `n=3`. `app/chamados/tests/test_chamado_interno_fatia2.py:179`

Mutantes independentes em `app/chamados/views.py:1266`.

```diff
-    n = _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colaborador),
-                          pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
+    n = _nota.marcar_lidas(lado='colaborador',
+                          pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
```

```diff
-    n = _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colaborador),
-                          pk__in=_followup_ids_entregues(request), autor_tipo='dp_rh')
+    n = _nota.marcar_lidas(lado='colaborador', chamado__in=chamados_do_colab(colaborador),
+                          autor_tipo='dp_rh')
```

Mutante do escritor canônico em `app/chamados/services/nota.py:138`, somente para a sessão verificar.

```diff
-    return FollowupChamado.objects.filter(**filtro, **{campo + '__isnull': True}).update(
+    return FollowupChamado.objects.filter(**filtro).update(
```

Devem cair pela quantidade alterada, pelas notas externas à fotografia ou pela alteração dos carimbos anteriores.

**B-R5 — Fotografia vazia e chave legada**

Teste `test_fotografia_vazia_ou_ids_legados_nao_carimbam_mesmo_com_pks_iguais`. Na BASE, a unitária sem fotografia carimba a mensagem. `app/chamados/tests/test_chamado_interno_fatia2.py:199`

Mutante em `app/chamados/views.py:1243`.

```diff
-    return [int(valor) for campo in request.POST.getlist('followup_ids')
+    return [int(valor) for campo in (request.POST.getlist('followup_ids') or request.POST.getlist('ids'))
```

Deve cair porque um PK legado de chamado coincide com o PK da mensagem.

**B-R6 — Navegador, segunda mensagem e repetição**

Teste `test_leitura_por_fotografia_recarrega_e_repete_apos_falha`. Na BASE, o navegador publica IDs de chamados e conserva a deduplicação por chamado em `chamLidos`. O esperado é confirmar M1, depois M2 no mesmo cartão, repetindo após falha HTTP, de transporte, de JSON e recusa. `app/core/tests/test_tela_do_colab_navegador_chromium.py:266`

Mutante 1, reintroduzir independentemente a deduplicação persistente por chamado, em `app/templates/chamados/meu_atendimento.html:173`.

```diff
-      var ids = [];
+      var vistos = JSON.parse(localStorage.getItem('chamLidos') || '[]');
+      caixas = Array.prototype.filter.call(caixas, function(el) {
+        return vistos.indexOf(el.closest('[data-chamado-id]').dataset.chamadoId) === -1;
+      });
+      var ids = [];
```

E na confirmação:

```diff
-              caixas.forEach(function(el) { el.removeAttribute('data-followup-id'); });
+              caixas.forEach(function(el) {
+                vistos.push(el.closest('[data-chamado-id]').dataset.chamadoId); [nao verificado]
+                el.removeAttribute('data-followup-id');
+              });
+              localStorage.setItem('chamLidos', JSON.stringify(vistos));
```

Deve cair porque M2 deixa de gerar POST.

Mutante 2, mover `caixas.forEach(function(el) { el.removeAttribute('data-followup-id'); });` de dentro da confirmação para antes de `fetch`. Deve cair na repetição após erro de transporte ou HTTP.

Mutante 3, em `app/templates/chamados/meu_atendimento.html:172`.

```diff
-      var caixas = document.querySelectorAll('#aba-' + aba + ' [data-followup-id]');
+      var caixas = document.querySelectorAll('[data-followup-id]');
```

Deve cair pelo envio de mensagens da aba fechada.

Mutantes adicionais de confirmação, independentes, em `app/templates/chamados/meu_atendimento.html:182,184`.

```diff
-            if (r.ok) return r.json();
+            return r.json();
```

```diff
-            if (dados && dados.status === 'ok') {
+            if (dados) {
```

Devem cair respectivamente no HTTP recusado e no JSON com status de erro.

# Testes vizinhos alterados de propósito [nao verificado]

| Teste | Frase do aval que autoriza a alteração | [nao verificado]
|---|---|
| Detalhes e gaveta do gestor titular | “abrir a conversa marca como lida”. `app/chamados/tests/test_chamado_interno_colab.py:282,405,448` |
| Abertura GLPI e origem de Voltar | “chamado com ticket e chamado encerrado, se contam e onde abrem”. `app/chamados/tests/test_abrir_chamado_caracterizacao.py:107,118`, `app/core/tests/test_selo_volta_ao_contexto.py:504` |
| Unitária, lote e navegador | “mensagem nova em chamado ja visto na lista tambem marca”. `app/chamados/tests/test_chamado_interno_fatia2.py:162,179,199`, `app/chamados/tests/test_views.py:210`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:266` |
| GET nativo | “o carimbo do GET do app valer so para o que ele entregou”. `app/chamados/tests/test_chamado_interno_fatia2.py:210,230` |

A fixture do serializador passou a devolver diretamente os followups em memória, acompanhando a reutilização da carga prévia. A prova da disputa alheia continua presente. `app/folha/tests/test_os6_botao_do_dia_c6.py:313-326`

# Apetite

Contagem medida pelo `git diff --numstat`, separando os hunks de A e B.

| Parte | Produção entra | Produção sai | Testes entram | Testes saem | [nao verificado]
|---|---:|---:|---:|---:|
| A | 27 / 45 | 12 | 81 / 110 | 42 |
| B | 47 / 160 | 36 | 162 / 270 | 14 |
| Total | 74 | 48 | 243 | 56 |

A e B cabem nos tetos de linhas introduzidas. Os arquivos e seus sítios estão discriminados nas seções anteriores.

`git diff --check` passou. RED-CERTO, mutantes, navegador, tetos de consultas, volta intermediária, suíte inteira e efeitos em produção [nao verificado]. A certificação cabe à sessão e ao verificador. [nao verificado]

**LEI-AKITA:** origem=`app/chamados/views.py:248`, `app/api/views.py:1032`, `app/templates/chamados/meu_atendimento.html:156`; testemunha=`chamados_do_colab`, `nota.marcar_lidas`; RED=A-R1–A-R5 e B-R1–B-R6; quem-mais-le=gavetas, detalhes, GET nativo e abas de Meu Atendimento; juízes novos=0; padrão=Single Source of Truth e Single Writer Principle. `app/chamados/services/janela_colab.py:49`, `app/chamados/services/nota.py:132`

**Perguntas de lei: 0.** `app/docs/CORTES.md:2279-2281`

## 27/12 20:46 · sessao b58d8e2f13a7 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 13 | proximo: tabela da comparacao so leitura | onde: CLAUDE.md:263-269 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde | ENTRADA-DE-OBRA (2) verde (app/docs/CORTES.md:2948-2964; CLAUDE.md:263-269).

**DIVERGENCIA**

Nenhuma. As três correções resolvem D1, D2 e D3 (CLAUDE.md:213-242,263-269).

**OBSERVACAO**

- Correção 1 verde. O cálculo disparado pelo clique respeita o escopo autorizado (app/docs/CORTES.md:2953-2955; CLAUDE.md:213-215).
- Correção 2 verde. Preserva a guarda por competência e empresa (.claude/skills/dinheiro-e-exportacao/SKILL.md:36-45; app/ponto/services/fechamento.py:1951-1963).
- Correção 3 verde. A função citada é efetivamente a autoridade do universo da tela anterior (app/ponto/views.py:1137-1141,1163-1179).
- 12/2026: 609 colaboradores, 30 dias, 0 minutos alterados no pouso (x_6_texto_corrigido.txt:10-12). [nao verificado]
- 11/2026: 661 colaboradores, 31 dias, 0 minutos alterados no pouso (x_6_texto_corrigido.txt:11-12). [nao verificado]
- As duas somas por empresa fecham. A população afetada corresponde ao universo integral do juiz, com medição também na competência anterior. O limite de dez colaboradores foi superado (x_6_texto_corrigido.txt:9-14; CLAUDE.md:263-269).
- Nenhuma divergência nova. As 13 observações da x_7 seguem integralmente para o dossiê e o contrato (.claude/skills/fila-e-dossie/SKILL.md:32-35).
- Tetos de 3 e 1 voltas preservados (app/docs/CORTES.md:2960; CLAUDE.md:277-283).

**NAO VERIFICADO**

- Execução independente da sonda, cortes efetivos por empresa e identificação das três empresas do portão de entrega, diante das quatro empresas da medição [nao verificado].
- Permanecem os pontos de produção e as provas futuras indicados na x_7 e na x_8 [nao verificado].

_7653 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
